# CDC Platformu Değerlendirme Raporu: Apache Flink CDC vs. Debezium

**Değerlendirme tarihi: 7 Aralık 2026**

Bu doküman, kurumsal veri mimarilerinde sıkça karşılaşılan iki temel veri aktarım ihtiyacı için Apache Flink CDC 3.7.0 ve Debezium 3.7.1.Final yaklaşımlarının teknik iç mekanizmalarını, üretim ortamındaki kırılma noktalarını, sınır durumlarını (edge-case) ve operasyonel maliyetlerini karşılaştırmak amacıyla hazırlanmıştır:

1. **Tek Seferlik Veritabanı Geçişi ve Canlı Kesinti Olmadan Yön Değiştirme (Migration & Cutover):** Oracle veritabanından PostgreSQL'e tam veri taşıma, canlı değişikliklerin yakalanması ve geçiş tamamlandıktan sonra Oracle ortamının kapatılması.
2. **Sürekli Değişiklik Yakalama (Continuous CDC):** Hem yüksek eşzamanlılık içeren OLTP hem de toplu ETL/batch işlemlerinin yoğun olduğu DWH (analitik) iş yüküne sahip PostgreSQL veritabanlarından StarRocks analitik platformuna kesintisiz veri aktarımı.

Bu değerlendirme, belirtilen tarihte yayımlanmış kararlı sürümleri esas alır. Sürüm numarası tek başına üretim uyumluluğu veya destek taahhüdü anlamına gelmez; özellikle veritabanı major sürümü, connector artifact'i, Flink/Kafka Connect runtime'ı ve hedef StarRocks sürümü birlikte doğrulanmalıdır. Apache Flink CDC 3.7.0, 10 Ekim 2026'da; Debezium 3.7.1.Final ise 6 Kasım 2026'da yayımlanmıştır. Debezium 3.8.0.Alpha2, 19 Kasım 2026 tarihli bir önizleme sürümüdür; kararlı üretim sürümü olarak değerlendirilmemiştir. PostgreSQL 19.0, 19 Kasım 2026'da yayımlanmıştır. PostgreSQL'in sunduğu logical replication özellikleri ile CDC connector'larının bu özellikleri destekleme düzeyi ayrı değerlendirilmelidir. Debezium 3.7 dokümantasyonundaki test matrisi PostgreSQL 14–18 ve Oracle 19c–26ai sürümlerini listeler; PostgreSQL 19 bu matriste yer almadığından resmi olarak desteklendiği varsayılmamalıdır. Flink CDC 3.7 belgeleri PostgreSQL 18/19 için ayrı bir test matrisi yayımlamadığından bu sürümler gerçek dağıtım üzerinde POC ile doğrulanmalıdır.

---

# Yönetici Özeti ve Mimari Felsefe Farkı

İki teknoloji de veritabanlarının transaction loglarını okuyarak satır bazlı değişiklikleri (INSERT, UPDATE, DELETE) yakalamayı hedefler; ancak sistem tasarımları iki farklı mimari modele dayanır:

- **Debezium + Kafka (Dağıtık Log / Event Bus Merkezli Mimari):** Veriyi kaynaktan okuma (Source Connector), kalıcı ve bölümlenmiş (partitioned) disk günlüğünde saklama (Apache Kafka) ve hedefe yazma (Sink Connector) katmanlarını birbirinden ayırır.
- **Apache Flink CDC (Akış İşleme / Compute Merkezli Mimari):** Veriyi okuma, dönüştürme, durum yönetimi (state) ve hedefe yazma adımlarını tek bir dağıtık akış işleme motoru (Apache Flink) üzerinde, ağ kanalları ve periyodik dağıtık checkpoint mekanizması üzerinden yürütür.

**Önemli mimari ayrım:** Flink CDC'nin bazı kaynak connector'ları (örneğin PostgreSQL ve Oracle CDC bileşenleri), kaynak veritabanı loglarını okumak ve çözümlemek için Debezium'un log okuyucu ve veri çözümleme kütüphanelerinden yararlanır. Ancak Flink CDC, Debezium Embedded Engine'in yalnızca bir sarmalayıcısı (wrapper) değildir. İlk yükleme (snapshot) koordinasyonu, paralel parça (split/chunk) dağıtımı, checkpoint yönetimi, state yönetimi ve downstream işleme mekanizmaları Flink CDC/Flink mimarisi tarafından yönetilir. Dolayısıyla iki sistemin kaynak loglarını çözümleme aşamasında ortak bileşenleri bulunsa da uçtan uca çalışma mekanizmaları birbirinden farklıdır. Flink CDC 3.7 Oracle connector'ının gömülü Debezium tabanlı bileşenleri bağımsız Debezium 3.7.1.Final ile aynı sürüm ve özellik seti olarak kabul edilmemelidir.

# Bölüm 1: Çalışma Mekanizmaları ve İç Mimari

## 1.1. Debezium Çalışma Mekanizması

Standart kurumsal üretim kurulumunda Debezium, Apache Kafka Connect çalışma zamanı üzerinde koşan bir Source Connector çerçevesidir. Kafka kümesi kurmadan çalışabilen tekil JVM uygulaması **Debezium Server** seçeneği de vardır. Ancak Debezium Server ile Kafka Connect'in dağıtık worker ölçeklemesi, Kafka Connect Sink ekosistemi ve Kafka tabanlı DLQ/offset altyapısı aynı şey değildir. Yüksek hacimli ve çoklu tüketicili mimarilerde yaygın desen Kafka Connect + Kafka kümesidir.

### Bileşenler ve veri akış sırası

- **Kafka Connect Worker Kümesi:** Source ve Sink Connector görevlerini (Task) çalıştıran dağıtık JVM süreçleridir.
- **Apache Kafka Broker Kümesi:** Yakalanan değişiklik olaylarının tablo bazlı topic'lerde disk üzerinde kalıcılaştırıldığı katmandır.
- **Schema Registry (opsiyonel — Confluent Schema Registry / Apicurio):** Avro, Protobuf veya JSON Schema gibi şema tabanlı serileştirme formatları kullanıldığında mesaj şemalarını versiyonlayarak saklar. Schema Registry standart Debezium + Kafka Connect mimarisinin zorunlu bileşeni değildir; JsonConverter gibi Registry gerektirmeyen formatlar da kullanılabilir.
- **Sink Connector (Kafka Connect):** Kafka topic'lerini tüketerek hedef sisteme (PostgreSQL veya StarRocks) batch halinde yazan bağımsız tüketici süreçleridir.

### Uçtan uca çalışma adımları

1. Debezium Source Connector ilk yükleme (snapshot) ve transaction log okuma aşamalarını yönetir. PostgreSQL ve Oracle connector'larında streaming log okuma görevi genellikle tek Kafka Connect task'ı tarafından yürütülür; `tasks.max` değerini artırmak tek bir veritabanı log akışını otomatik olarak paralel hale getirmez. Bununla birlikte Debezium 3.7 ilişkisel connector'larında `snapshot.max.threads` ve `snapshot.max.threads.multiplier` ayarlarıyla chunk tabanlı paralel initial snapshot özelliği bulunur. Bu snapshot thread paralelliği, Kafka Connect task paralelliğinden farklıdır. Özellik incubating durumundadır; Primary Key bulunmayan ve snapshot select override kullanılan tablolar tek chunk/tek thread ile işlenir.
2. Okunan her satır değişikliği Kafka Connect'in dahili Struct nesnesine (`before`, `after`, `source`, `op`, `ts_ms`) dönüştürülür.
3. Yapılandırılmış Converter (örneğin AvroConverter) bu Struct nesnesini serileştirir. Schema Registry entegrasyonu yapılandırılmışsa şema ilk kez kullanıldığında veya uyumlu bir değişiklik gerçekleştiğinde yeni bir şema versiyonu kaydedilebilir ve mesaja ilgili Schema ID eklenir. Registry kullanılmayan converter'larda serileştirme doğrudan mesaj payload'ı üzerinden yapılır.
4. Mesajın Key alanı genellikle tablonun Primary Key (PK) değeridir. Kafka Producer, bu anahtarın hash'ini kullanarak mesajı topic'in belirli bir partition'ına gönderir. Aynı PK'ya sahip kayıtlar, partitioner ve topic yapılandırması değişmediği sürece aynı partition'a yönlendirilir.
5. Kafka Producer, yapılandırılmış `acks` politikasına göre mesajın broker tarafından kabul edilmesini bekler. Üretimde `acks=all` kullanılması, mevcut In-Sync Replica (ISR) kümesindeki replikaların onayını bekler. Ancak tek başına `acks=all` yeterli değildir. Örneğin `replication.factor=3`, `min.insync.replicas=2` ve producer idempotence ayarları birlikte ele alınmalıdır. Dayanıklılık, broker replikasyon politikası ve donanım/arıza varsayımlarıyla birlikte değerlendirilmelidir.
6. Kafka Connect Worker, kaynak connector tarafından bildirilen log konumlarını kendi offset depolama mekanizması üzerinden periyodik olarak kalıcılaştırır. Dağıtık Kafka Connect kurulumunda bu bilgiler genellikle `connect-offsets` adlı kompaktlanmış topic'te tutulur. `offset.flush.interval.ms` parametresi Kafka Connect'in offset kaydetme aralığını belirler (varsayılan 60.000 ms). Bu ayar, kaynak verisinin Kafka'ya gönderilme aralığı veya her mesaj için ayrı ayrı offset kaydetme garantisi anlamına gelmez.
7. Offset bilgisi kalıcılaştırıldıktan sonra Debezium, kaynak connector'ın desteklediği mekanizmaya göre log pozisyonunun ilerletilmesini sağlayan geri bildirimleri yapar. PostgreSQL'de replication slot geri bildirimi `confirmed_flush_lsn` değerinin ilerlemesini sağlar. Ancak PostgreSQL'in WAL temizleme kararı yalnızca `confirmed_flush_lsn` değerine değil, `restart_lsn`, diğer slotlara ve checkpoint gereksinimlerine de bağlıdır.
8. Sink Connector, Kafka topic'lerini `poll()` ederek alır, gerekirse Single Message Transform (SMT) zincirinden geçirir ve hedef sisteme yazar.

### Sınır durumu (edge-case) analizi: Debezium

**Kafka'ya yazım ile offset commit'i arasında worker çökerse ne olur?**

Varsayılan At-Least-Once çalışma biçiminde worker yeniden başladığında son kalıcılaştırılmış offset pozisyonundan devam eder. Kafka'ya yazılmış ancak source offset'i henüz kalıcılaştırılmamış olaylar kaynaktan yeniden okunup ikinci kez üretilebilir. Bu tekrarların hedefte tutarsızlık yaratmaması için Sink tarafında Primary Key üzerinden idempotent yazım uygulanmalıdır.

**Source Exactly-Once seçeneği:** Kafka Connect'in Source Exactly-Once desteği (KIP-618), desteklenen connector'ların ürettikleri kayıtlarla source offset'lerini Kafka transaction'ı içinde atomik olarak commit etmesini sağlar. Kafka Connect worker seviyesinde `exactly.once.source.support=enabled`, connector seviyesinde ise `exactly.once.support=required` yapılandırması gerekir. Kafka Connect sürümü, broker sürümü, connector implementasyonu ve dağıtım topolojisi birlikte uyumlu olmalıdır. Debezium 3.7.1.Final'in Kafka Connect 4.3.1 ile derlenip test edildiği dikkate alınmalı; farklı Connect sürümlerinde destek varsayılmamalıdır. Bu garanti yalnızca Source → Kafka katmanını kapsar; Kafka'dan hedef veritabanına yazan Sink Connector'ın teslimat semantiğini tek başına Exactly-Once yapmaz. Transactional kayıtların tüketici tarafından görünürlüğü için `read_committed` tüketim semantiği de önemlidir.

**Hedef sistem saatlerce erişilemez olursa kaynak etkilenir mi?**

Hedef sistem erişilemediğinde Debezium Source Connector Kafka'ya veri yazmaya devam edebildiği sürece Sink Connector'dan bağımsız çalışır. Olaylar Kafka diskinde birikir ve hedef ayağa kalktığında Sink Connector kendi consumer offset'inden devam eder. Ancak Kafka'nın kendisi erişilemez hale gelirse, Kafka disk kapasitesi dolarsa veya Source Connector Kafka'ya yazamazsa kaynak log okuması da durabilir; PostgreSQL `pg_wal` veya Oracle archive log birikimi yaşanabilir. Kafka, kaynak WAL birikimini koşulsuz olarak ortadan kaldırmaz; yalnızca Kafka sağlıklı ve yeterli kapasitede olduğu sürece kaynak ve hedef arasındaki hız farklarını ve hedef kesintilerini arabelleğe alır.

**Tek kaynak veritabanında yüksek değişiklik hacmi varsa `tasks.max` artırılabilir mi?**

PostgreSQL ve Oracle Debezium connector'larında tek bir kaynak log akışının streaming okuması genellikle tek task tarafından yürütülür. Ölçekleme gerektiğinde tablolar mantıksal gruplara bölünerek birden fazla bağımsız connector tanımlanabilir; ancak her connector'ın ayrı bir PostgreSQL Replication Slot veya Oracle log mining oturumu açabileceği, ek CPU/I/O tüketebileceği ve aynı kaynak değişikliklerini birden fazla kez okuyabileceği unutulmamalıdır. Bu yaklaşım slot sayısı, log saklama ve transaction tutarlılığı bakımından tasarlanmalıdır.

## 1.2. Apache Flink CDC Çalışma Mekanizması

Apache Flink CDC 3.7.0, Apache Flink 1.20.x ve 2.2.x uyumlu dağıtık veri entegrasyonu ve akış işleme çerçevesidir. Kafka veya Kafka Connect gibi ara katmanlar gerektirmez; ancak Kafka bir Pipeline Sink hedefi olarak kullanılabilir.

### Arayüz katmanı ve mimari etkileri

Flink CDC üç farklı geliştirme ve kullanım arayüzü sunar; bunlar yalnızca aynı mekanizmanın farklı yazım biçimleri değildir, connector desteği ve çalışma yetenekleri açısından ayrılırlar.

- **YAML Pipeline API (Flink CDC 3.x):** Kod yazmadan deklaratif `.yaml` dosyaları üzerinden kaynak, hedef, route ve transform kurallarını tanımlayan arayüzdür.
  - **Kritik kısıt:** Flink CDC 3.7 Pipeline Sink kataloğunda StarRocks, Doris, Iceberg, Paimon, Kafka, Elasticsearch, OceanBase, MaxCompute, Fluss ve Hudi bulunur; standart PostgreSQL/JDBC Pipeline Sink connector'ı bulunmaz. Bu nedenle Oracle → PostgreSQL geçişinde doğrudan YAML Pipeline kullanılamaz; uygun JDBC Sink için Flink Table/SQL API veya DataStream API üzerinden entegrasyon kurulmalıdır. PostgreSQL → StarRocks sürekli CDC akışında YAML Pipeline doğrudan kullanılabilir.
- **Flink Table / SQL API:** `CREATE TABLE ... WITH (...)` DDL tanımları ve `INSERT INTO ... SELECT ...` sorgularıyla akışı kurar. JDBC Sink dahil Flink connector ekosistemiyle ve SQL dönüşümleriyle çalışır. Çok sayıda tablo içeren ortamlarda DDL ve statement yönetimi gerekir.
- **DataStream API (Java/Scala):** CDC olaylarının programatik işlenmesini, tablo bazlı yönlendirmeyi (demultiplexing), özel hata yönetimini ve birden fazla Sink entegrasyonunu sağlar. Çoklu tablo okumalarında tek replication slot kullanılıp kullanılmayacağı, kullanılan kaynak connector'ın tasarımına bağlıdır. Flink CDC PostgreSQL Pipeline Connector tek veritabanına bağlanır; farklı veritabanları için ayrı kaynak bağlantıları/job'lar gerekir.

### Bileşenler ve veri akış sırası

- **JobManager:** İş koordinasyonu, checkpoint tetikleme, snapshot split dağıtımı ve şema evrimi koordinasyonundan sorumludur.
- **TaskManager'lar:** Source Reader, dönüştürme (Transform) ve Sink Writer görevlerini çalıştıran JVM işçi düğümleridir.
- **State Backend:** Flink operatörlerinin kurtarma için ihtiyaç duyduğu durum bilgilerini (örneğin split ilerlemeleri, pencere/join durumları) yönetir. Yapılandırmaya bağlı olarak JVM heap veya EmbeddedRocksDBStateBackend üzerinde tutulabilir.
- **Checkpoint Storage:** State Backend verilerinin kurtarma amacıyla kalıcı checkpoint görüntüsü olarak saklandığı harici depolama alanıdır (S3, MinIO veya HDFS). State Backend ile Checkpoint Storage birbirinden farklı bileşenlerdir.

### Uçtan uca çalışma adımları

1. Flink Source Operator, başlangıçta tabloları paralel parçalara (split/chunk) böler; snapshot tamamlandığında transaction log okuma aşamasına geçer.
2. Okunan kayıtlar Flink'in dahili veri temsilleri üzerinden ağ tamponları aracılığıyla downstream operatörlere aktarılır.
3. JobManager, yapılandırılan checkpoint aralığına göre checkpoint sürecini başlatır. Source operatörleri veri akışının içine Checkpoint Barrier işaretleri enjekte eder.
4. Barrier'lar operatörlerden geçerken Flink'in barrier alignment mekanizması, birden fazla giriş kanalına sahip operatörlerde tutarlı bir durum görüntüsü oluşturulmasını sağlar. Unaligned checkpoint kullanımı bu davranışı ve kaynak tüketimini değiştirebilir.
5. Her operatör kurtarma için gerekli state görüntüsünü oluşturur. Source state'i LSN/SCN ve split ilerlemesini; ara operatörler kendi state'lerini; Sink ise connector implementasyonuna bağlı kurtarma/transaction bilgilerini kapsar. Verinin hedefe flush edilmesi veya transaction'ın commit edilmesi Sink connector'ın checkpoint entegrasyonuna bağlıdır.
6. Gerekli operatörlerin snapshot işlemlerini tamamlamasıyla checkpoint `COMPLETED` durumuna geçer.
7. Checkpoint tamamlandığında Flink ilgili operatörlere `notifyCheckpointComplete` bildirimi iletir. PostgreSQL CDC Source connector'ı checkpoint ve offset entegrasyonuna bağlı olarak kaynak log pozisyonunu/replication slot geri bildirimini ilerletebilir. LSN ilerletme davranışı connector'ın kendi implementasyonuna bağlıdır.

### Sınır durumu (edge-case) analizi: Flink CDC

**Hedef sistem yavaşlarsa veya uzun süre erişilemez olursa ne olur?**

Flink CDC doğrudan hedefe bağlandığında arada Kafka gibi bağımsız ve kalıcı bir disk arabelleği bulunmaz. Hedef sistem yazmayı kabul etmediğinde Sink operatörünün tamponları dolar ve Flink'in Credit-Based Backpressure mekanizması devreye girer. Geri basınç upstream operatörlere yayılır; Source operatörünün kaynak veritabanından okuma hızı düşebilir veya okuma durabilir.

Okuma durduğunda kaynak replication slot ilerlemesi yavaşlar ve PostgreSQL `pg_wal` veya Oracle archive log birikimi oluşabilir. Backpressure, checkpoint barrier'larının operatörlerden geçişini yavaşlatarak checkpoint süresini uzatabilir. Süre `execution.checkpointing.timeout` değerini aşarsa checkpoint başarısız olur. Uzun süreli hedef kesintilerinde job davranışı restart stratejisine ve Sink connector'ın retry/hata yönetimine bağlıdır. Slot büyüklüğü, checkpoint başarısızlıkları ve backpressure metrikleri birlikte izlenmelidir.

**Checkpoint sırasında TaskManager çökerse ne olur?**

Flink, son başarıyla tamamlanmış checkpoint'teki Source ve operatör state bilgilerini kullanarak job'ı yeniden başlatır. Snapshot aşamasında tamamlanmış split/chunk bilgileri son başarılı checkpoint'e dahil edilmişse bu parçalar tekrar okunmaz; checkpoint'e kaydedilmemiş veya yarım kalmış parçalar yeniden işlenebilir. Hedefte yinelenen yazımların önlenmesi Sink connector'ın teslimat semantiğine bağlıdır.

## 1.3. İlk Yükleme (Snapshot) Mekanizmalarının Karşılaştırması

Büyük tablolarda ilk tam yüklemenin üretim veritabanını aşırı zorlamadan ve kesinti halinde sıfırdan başlama maliyeti yaratmadan tamamlanması kritik öneme sahiptir.

### Debezium snapshot mekanizmaları

**Initial Snapshot (`snapshot.mode=initial`):**

Debezium yapılandırılan snapshot moduna göre izlenen tabloların tutarlı başlangıç görüntüsünü okur. Debezium 3.7 ilişkisel connector'larında `snapshot.max.threads` ve `snapshot.max.threads.multiplier` ayarlarıyla chunk tabanlı paralel initial snapshot desteği bulunur. `snapshot.max.threads` varsayılanı 1'dir; paralellik açıkça artırılmalıdır. Özellik incubating durumundadır ve ileride değişebilir. Primary Key bulunmayan tablolar ile snapshot select override kullanılan tablolar tek chunk ve tek thread ile işlenir. Chunk boyutu, JDBC fetch davranışı ve bellek tüketimi connector/driver sürümüyle gerçek yük altında test edilmelidir.

Snapshot tutarlılığı connector'a özgü transaction isolation, exported snapshot (PostgreSQL) veya SCN tabanlı tutarlı okuma (Oracle) mekanizmalarıyla sağlanır. Kilit ve kurtarma davranışı connector sürümüne ve `snapshot.locking.mode` gibi yapılandırmalara bağlıdır. Debezium 3.7.1.Final için yalnızca sürüm numarasından hareketle Oracle snapshot kilitlerinin tüm snapshot boyunca tutulduğu şeklinde genel bir breaking change varsayılmamalıdır; kullanılacak Oracle connector dokümantasyonundaki güncel kilit semantiği ve gerçek ayarlar doğrulanmalıdır.

**Incremental Snapshot (Signal-Based):**

Kaynak veritabanındaki Signal Table veya Kafka Signal Channel üzerinden tetiklenebilir. Tabloyu Primary Key aralıklarına (chunk) bölerek normal CDC akışı devam ederken okur; watermark işaretleri kullanarak snapshot verisi ile eş zamanlı değişiklikleri birleştirir. Uzun süreli global tablo kilidi gerektirmez ve chunk state'i sayesinde hata sonrasında devam edebilir. Snapshot sorguları kaynak veritabanında ek CPU, I/O ve bağlantı yükü oluşturur.

### Flink CDC paralel incremental snapshot

Flink CDC, desteklenen kaynak connector'larında (Oracle ve PostgreSQL dahil) yerleşik incremental snapshot algoritması sunar. Bu yaklaşım Debezium incremental snapshot'tan farklı bir koordinasyon ve state yönetimi kullanır; kaynakta Debezium Signal Table oluşturma zorunluluğu yoktur.

**Algoritmanın çalışma mantığı:**

1. Source Coordinator, tabloyu PK/chunk key aralıklarına göre split'lere böler ve paralel çalışan Source Reader task'larına dağıtır.
2. Reader her chunk okuması öncesinde ve sonrasında Low Watermark ve High Watermark koordinasyon işaretlerini kullanarak snapshot verisi ile eş zamanlı streaming log akışı arasındaki tutarlılık penceresini belirler.
3. Snapshot okuması sırasında aynı chunk aralığındaki satırlarda oluşan UPDATE ve DELETE olayları, connector'ın backfill ve chunk state mekanizmasıyla snapshot sonuçlarıyla birleştirilir.
4. Tamamlanan chunk'lar Flink checkpoint state'ine kaydedilir; böylece ilerleme kurtarma sırasında korunabilir.

### Sınır durumu (edge-case) analizi: Snapshot

**Primary Key yoksa veya Composite/UUID Primary Key varsa ne olur?**

- **Primary Key yoksa:** Incremental snapshot'ın paralel bölümlendirme mekanizması sınırlanır. Connector'ın desteklediği `chunk.key-column` veya eşdeğer ayara göre benzersiz ve indeksli bir sütun seçilmesi gerekebilir. Primary Key bulunmaması CDC okumayı her durumda imkânsız kılmaz; ancak satırların benzersiz tanımlanması, UPDATE/DELETE olaylarının hedefe doğru uygulanması ve paralel snapshot tutarlılığı açısından ek tasarım gerektirir.
- **Composite PK / UUID PK varsa:** Chunk bölümlendirmesi her connector'da otomatik olarak ilk sütun üzerinden çalışmaz; desteklenen anahtar tiplerine ve aralık üretim algoritmasına bağlıdır. Yanlış chunk key seçimi veya eşit dağılmayan UUID/string aralıkları Source Reader'lar arasında data skew ve bellek baskısı oluşturabilir. Yalnızca chunk boyutunu küçültmek yeterli değildir; chunk key, kaynak indeks, aralık dağılımı ve paralellik birlikte tasarlanmalıdır.

## 1.4. Teslimat Garantileri (Delivery Semantics) ve Sıralama (Ordering)

Üretim CDC hatlarında teslimat garantisi Source, işleme motoru ve Sink katmanlarının birleşimiyle belirlenir.

### Kaynak ve iç işleme

Flink CDC, tamamlanmış checkpoint'ler üzerinden kaynak konumunu ve operatör state'ini geri yükleyerek tutarlı işleme sağlar. Ancak harici hedefe Exactly-Once yazım garantisi Sink connector'ın transaction ve checkpoint entegrasyonuna bağlıdır. Debezium ise varsayılan olarak At-Least-Once teslimat sağlar. Kafka Connect Source Exactly-Once özelliği etkinleştirildiğinde desteklenen connector'lar kaynak olaylarını Kafka'ya atomik transaction'larla aktarabilir. Bu, Kafka'dan hedef veritabanına yazan Sink Connector'ın da Exactly-Once olduğu anlamına gelmez.

### Hedef (Sink) katmanı

- **JDBC Sink (Oracle → PostgreSQL):** Standart JDBC Sink implementasyonları batch tabanlı INSERT, UPDATE, DELETE veya hedef veritabanına özgü upsert (`INSERT ... ON CONFLICT DO UPDATE`) yöntemlerini kullanabilir. Varsayılan olarak XA / Two-Phase Commit (2PC) garantisi sunmazlar. Tekrarlanan olayların veri tutarsızlığı yaratmaması için Primary Key üzerinden idempotent yazım ve doğru DELETE eşlemesi gerekir. Debezium JDBC Sink kullanılıyorsa `insert.mode=upsert`, uygun `primary.key.mode` ve DELETE için `delete.enabled=true` gibi ayarlar hedef davranışına göre yapılandırılmalıdır.
- **StarRocks Sink:** StarRocks Flink Connector, StarRocks Transaction Stream Load arayüzüyle `sink.semantic=exactly-once` desteği sunar. Resmi connector dokümantasyonuna göre bunun için StarRocks 2.4+ ve Flink Connector 1.2.4+ gerekir; StarRocks 2.5+ önerilir. Connector 1.2.8+ için `sink.label-prefix` tanımlanması önerilir. Prepared transaction zaman aşımı, label saklama süresi ve job'ın uzun süre kapalı kalması gibi koşullar da Exactly-Once garantisinin korunması için ayarlanmalıdır. Flink CDC StarRocks YAML Pipeline Sink'in teslimat semantiği, SQL/DataStream API ile kullanılan bağımsız StarRocks Flink Connector'ın `sink.semantic` seçeneğiyle aynı kabul edilmemelidir. Pipeline Sink'in retry/checkpoint davranışı ve PK tablolarındaki idempotency ayrıca doğrulanmalıdır.
- **StarRocks Kafka Connector:** Kafka üzerinden gelen olayları Stream Load ile yükler. PK tablolarında tekrarların etkisini azaltan idempotent upsert/delete tasarımı yapılabilir; ancak Kafka consumer offset'i ile StarRocks transaction'ının atomik commit edildiği varsayılmamalıdır. Uçtan uca semantik kullanılan connector sürümü ve yapılandırmasıyla doğrulanmalıdır.

### Sınır durumu: Primary Key güncellemesi ve sıralama

Kaynakta bir satırın Primary Key değeri değiştirilirse (örneğin `UPDATE users SET id = 200 WHERE id = 100`) olayın hedefe nasıl yansıtıldığı connector'ın event modeline bağlıdır.

PostgreSQL logical replication protokolünde UPDATE mesajı yeni satır değerlerini ve uygun replica identity yapılandırmasında eski anahtar bilgisini taşır. Debezium PostgreSQL Connector bu değişikliği event modelinde eski anahtar için DELETE, tombstone ve yeni anahtar için CREATE olayları olarak temsil edebilir. Flink CDC'nin bunu downstream'e nasıl yansıttığı kullanılan connector ve API'nin olay modeline bağlıdır; Debezium'un üç olaylı temsili Flink CDC'ye doğrudan genellenmemelidir.

Kafka tabanlı mimaride eski anahtar (`id=100`) ve yeni anahtar (`id=200`) farklı partition'lara yönlendirilebilir; partition sıralaması bu iki olay arasında tek başına sıralama garantisi sağlamaz.

**Üretim riski:** Hedef tabloda `email` veya `tc_kimlik_no` gibi Secondary Unique Constraint varsa ve yeni anahtarın eklenmesi eski kaydın silinmesinden önce uygulanırsa hedefte Unique Constraint Violation oluşabilir.

**Çözüm:** Eski anahtarın silinmesi ve yeni anahtarın eklenmesi arasında gerekli sıralama ve işlem bütünlüğü korunmalıdır. Kafka'da yalnızca Sink paralelliğini 1'e düşürmek farklı partition'lardaki olaylar için kesin çözüm değildir. Transaction bazlı işleme, açık sıralama/idempotency mantığı ve hedef kısıtlarının geçiş planına göre yönetilmesi gerekir.

# Bölüm 2: Oracle'dan PostgreSQL'e Geçiş (Migration & Cutover) Dinamikleri

Oracle kaynaklı tek seferlik geçişlerde hedef şemasının hazırlanması, Oracle log okuma maliyetlerinin yönetilmesi ve kesintisiz cutover adımları ana mühendislik odağını oluşturur.

## 2.1. Oracle Log Okuma Adaptörleri: LogMiner, XStream ve OpenLogReplicator

Debezium Oracle Connector; LogMiner, XStream ve OpenLogReplicator (OLR) seçeneklerini destekler. Flink CDC Oracle Pipeline connector'ı ise kendi gömülü Debezium tabanlı entegrasyonunu kullanır; bağımsız Debezium 3.7.1.Final ile aynı sürüm/özellik setine sahip değildir. Flink CDC 3.7 Oracle connector'ı, bağımsız Debezium 3.7 yerine gömülü Debezium 1.9.8.Final tabanlı bir entegrasyon ve proje tarafından taşınan yamalar kullanır. Bu nedenle Debezium 3.7'deki Oracle özellikleri Flink CDC 3.7'de otomatik olarak var kabul edilmemelidir. Flink CDC 3.7 Oracle Pipeline connector'ında LogMiner ve XStream yapılandırmaları kullanılabilir; OLR yerleşik Pipeline seçeneği olarak sunulmaz. Oracle Database Free ve Oracle AI Database 26ai gibi sürümler için connector preflight kontrolleri ve destek koşulları dağıtım üzerinde ayrıca doğrulanmalıdır.

| Adaptör | Çalışma mekanizması ve olgunluk | Lisans ve yetki gerçekleri | Oracle üzerindeki operasyonel etki |
|---|---|---|---|
| **LogMiner** | Oracle'ın yerleşik `DBMS_LOGMNR` paketini kullanarak redo/archive log kayıtlarını `V$LOGMNR_CONTENTS` üzerinden çözümler. Debezium Oracle Connector'ın varsayılan yaklaşımıdır. | Oracle'ın yerleşik özelliğidir; kullanılabilirlik, sürüm, edition, lisans koşulları ve DBA yetkileri kurumsal Oracle sözleşmesi üzerinden kontrol edilmelidir. | Oracle sunucusunda CPU, PGA belleği ve redo/archive log I/O tüketir. Yük, redo hacmi ve mining stratejisine göre değişir. |
| **XStream** | Oracle XStream Out OCI API'si üzerinden değişiklik akışı sağlar. | Oracle GoldenGate lisans gereksinimleri ve destek koşulları Oracle sözleşmesi üzerinden kontrol edilmelidir. Outbound Server yapılandırması gerekir. | LogMiner'dan farklı bir aktarım mekanizması kullanır ve bazı ortamlarda log mining yükünü azaltabilir. CPU/I/O tüketiminin her ortamda daha düşük olacağı garanti edilemez. |
| **OpenLogReplicator (OLR)** | Harici C++ daemon redo ve archive log dosyalarını doğrudan okuyup çözümler. Debezium entegrasyonu ayrıca değerlendirilmelidir. | AGPLv3 lisanslı üçüncü taraf açık kaynak projedir. Debezium'un OLR entegrasyonunu incubating olarak işaretlemesi OLR projesinin tamamının olgunluk etiketi değildir. | DB içi SQL tabanlı LogMiner sorgu yükünü ortadan kaldırabilir; ancak Oracle dosya sistemi/ASM erişimi, OS yetkilendirmesi ve ayrı daemon işletimi gerektirir. Sürüm uyumluluğu, redo/archive erişimi ve hata kurtarma POC ile test edilmelidir. |

### Debezium LogMiner stratejileri (`log.mining.strategy`)

- **`online_catalog`:** Oracle'ın mevcut canlı data dictionary bilgisini kullanır. `redo_log_catalog` yaklaşımına göre daha az ek redo üretimi ve daha düşük operasyonel yük sağlayabilir. DDL değişikliklerinin mining sırasında nasıl ele alınacağı dikkatle planlanmalı; mümkünse migration süresince DDL Freeze uygulanmalıdır.
- **`redo_log_catalog`:** Data dictionary bilgisini redo loglara yazarak archive log üretimini artırabilir. Güncel Debezium sürümlerinde deprecated olarak işaretlenmiştir; 3.7 serisinde hâlâ mevcut olması, yeni kurulumlarda tercih edilmesi gerektiği anlamına gelmez.
- **`hybrid`:** Şema değişikliklerinin izlenmesi gereken senaryolarda değerlendirilebilir. `lob.enabled=true` ile birlikte kullanımı desteklenmez. CLOB, BLOB veya XML verilerinin streaming yoluyla yakalanması gerekiyorsa desteklenen LogMiner stratejisi ve LOB ayarları connector sürümünün dokümantasyonuna göre seçilmelidir. Edition-Based Redefinition ve özel Oracle şema senaryoları ayrıca test edilmelidir.

## 2.2. Şema Çevirisi, Ön Hazırlık ve Veri Tipi Uyumsuzlukları

Ne Debezium ne de Flink CDC tek başına kapsamlı bir Oracle → PostgreSQL şema dönüştürme aracı değildir. İndeksleri, Foreign Key'leri, Check Constraint'leri, View'ları, Sequence nesnelerini, Trigger'ları ve PL/SQL mantığını otomatik ve eksiksiz biçimde taşıdıkları varsayılmamalıdır.

### Doğru geçiş mimarisi

1. Şema iskeletinin dönüştürülmesi için ora2pg veya özelleştirilmiş DDL çeviri betikleri kullanılarak PostgreSQL DDL'leri oluşturulur.
2. Büyük statik veya yalnızca ekleme (append-only) tablolar ora2pg ile toplu aktarılabilir.
3. Canlı trafik alan tablolar için CDC ile ilk yükleme ve sürekli delta yakalama çalıştırılır.
4. İndeks, constraint, sequence, trigger ve uygulama mantığı ayrı geçiş iş paketleri olarak ele alınır.

### İlk yükleme ile CDC başlangıç noktasının tutarlı eşleştirilmesi

İlk yükleme ve değişiklik yakalama iki ayrı araçla yürütülecekse (örneğin toplu veri için ora2pg, canlı değişiklikler için Debezium veya Flink CDC), en kritik konu snapshot ile CDC başlangıç konumunun aynı tutarlı veri anını temsil etmesidir. Aksi halde export sırasında commit edilmiş değişiklikler atlanabilir veya hem snapshot hem CDC tarafından uygulanarak yinelenebilir.

- **Connector tarafından yönetilen snapshot:** Debezium veya Flink CDC'nin kendi snapshot + log streaming akışı kullanılıyorsa connector'ın snapshot koordinasyon mekanizması ve checkpoint/offset yönetimi tercih edilmelidir. Snapshot tamamlanmadan bağımsız bir CDC başlangıç konumuna geçilmemelidir.
- **Harici bulk export + CDC:** Oracle tarafında tutarlı bir SCN belirlenmeli; bulk export bu SCN'e karşılık gelen tutarlı görüntüden alınmalı ve CDC akışı aynı SCN'den itibaren gerekli redo/archive logları okuyabilecek biçimde başlatılmalıdır. Kullanılacak connector sürümünün dışarıdan belirlenen SCN ile başlatmayı desteklediği açıkça doğrulanmalıdır. Desteklenmiyorsa bu iki adımı birbirine eşdeğer kabul etmek yerine connector-managed snapshot veya özel bir koordinasyon tasarımı kullanılmalıdır.
- **Log saklama:** Export ve hedefe yükleme sürerken CDC'nin ihtiyaç duyacağı archive loglar RMAN tarafından silinmemelidir. En uzun export + yükleme + kesinti + toparlanma süresi için yeterli retention ve disk kapasitesi ayrılmalıdır.
- **Mutabakat:** Tablo bazında satır sayısı tek başına yeterli değildir. PK aralıkları, alan hash'leri, delete/PK update senaryoları ve iş kuralları karşılaştırılmalı; duplicate ve gap kontrolü yapılmalıdır.

Bu nedenle “ora2pg ile snapshot al, ardından Debezium'u başlat” sıralaması tek başına güvenli bir migration algoritması değildir. Snapshot SCN'i, CDC başlangıç SCN'i, archive log retention ve hedefe uygulama sırası birlikte tasarlanmalıdır.

### Veri tipi ve karakter seti tuzakları

- **NULL Byte (`0x00` / `CHR(0)`) kontrolü:** PostgreSQL metin tipleri (`VARCHAR`, `TEXT`) string içinde `0x00` karakterini kabul etmez. Oracle kaynaklı metin verilerinde `CHR(0)` bulunup bulunmadığı geçiş öncesi taranmalı; varsa hedefe yazmadan önce temizlik veya uygun dönüşüm uygulanmalıdır.
- **Encoding ve Türkçe karakterler (`TR8MSWIN1254` / `WE8ISO8859P9` → UTF8):** Oracle'da `VARCHAR2(N BYTE)` tanımlı alanlar UTF-8'de çok baytlı karakterler nedeniyle bayt sınırını aşabilir. PostgreSQL'de sütun tanımları karakter uzunluğu ve uygulama beklentisine göre `VARCHAR(N)` veya `TEXT` olarak doğru karşılanmalıdır.
- **Oracle DATE ve NUMBER eşlemesi:** Oracle DATE tipi saat-dakika-saniye bileşenlerini içerir; PostgreSQL'de yanlışlıkla DATE açılırsa saat bilgisi kaybolur. Uygun eşleme genellikle `TIMESTAMP(0)` olur. Hassasiyet belirtilmemiş NUMBER ve büyük `NUMBER(p,0)` alanları için decimal handling ve `NUMERIC/DECIMAL` eşlemeleri finansal yuvarlama/taşma olmayacak şekilde test edilmelidir. Flink CDC 3.7.0 sürüm notlarında `NUMBER(p,0)` ve p ≥ 19 eşlemesi için FLINK-39832 düzeltmesi bulunur; bu düzeltme Oracle → PostgreSQL uçtan uca tip uyumluluğunun tüm durumlarını otomatik garanti etmez.

## 2.3. Oracle Üretim Riskleri

### SUPPLEMENTAL LOGGING yükü ve eksikliği

CDC için veritabanı seviyesinde minimal ve izlenen tablolarda gerekli sütunları kapsayan supplemental logging açılmalıdır. Bu ayar redo/archive log hacmini artırabilir. RMAN arşiv disk kapasitesi buna göre planlanmazsa arşiv alanı dolarak Oracle işlemlerini etkileyebilir ve `ORA-00257` hatası oluşabilir.

### Uzun süren commit edilmemiş transaction'lar ve bellek baskısı

LogMiner okuma sürecinde henüz COMMIT edilmemiş açık transaction olayları COMMIT veya ROLLBACK gelene kadar CDC tarafındaki transaction buffer'da tutulabilir. Saatlerce açık kalan büyük Oracle batch işlemi bellek tüketimini artırarak JVM OOM riskine yol açabilir.

**Çözüm:** Debezium Oracle Connector'da `log.mining.buffer.type` üzerinden desteklenen disk/off-heap buffer seçenekleri (örneğin uygun bağımlılıklarla Infinispan veya Ehcache) değerlendirilebilir. Parametre ve bağımlılıkların tam adı/uyumluluğu kullanılan Debezium dağıtımının dokümantasyonundan doğrulanmalıdır. Flink CDC Oracle connector'ına pass-through yapılan `debezium.log.mining.buffer.type` ayarlarının gömülü Debezium sürümüyle uyumu ayrıca test edilmelidir.

### Archive log silinmesi (`ORA-01291`)

RMAN archive log silme süresi ilk snapshot süresinden veya olası CDC kesinti süresinden kısaysa LogMiner ihtiyaç duyduğu SCN'e ait archive logu bulamayabilir. Geçiş penceresinde archive log retention süresi, en uzun snapshot + kesinti + kurtarma süresini karşılayacak şekilde planlanmalıdır.

### Gece redo burst'leri ve RAC sınırları

Oracle RAC ortamlarında çoklu redo thread'leri ve yüksek hacimli gece batch işlemleri LogMiner sorgularının CPU/I/O maliyetini artırabilir. LOB mining, izlenen tablolar dışındaki yoğun işlemler ve redo hacmi de etkili olabilir. CDC gecikmesi ve Oracle kaynak tüketimi temsilî batch yükleriyle ölçülmelidir.

## 2.4. PostgreSQL Hedefine Yazım ve Kesintisiz Cutover Protokolü

### JDBC batch performansı (`reWriteBatchedInserts=true`)

PostgreSQL JDBC sürücüsünde `reWriteBatchedInserts=true`, uygun batch INSERT işlemlerini çoklu değerli INSERT sorgularına dönüştürerek ağ ve sorgu yürütme maliyetini azaltabilir. Ancak `ON CONFLICT DO UPDATE` içeren upsert sorgularındaki etkisi JDBC sürücüsü sürümüne ve SQL yapısına göre gerçek donanım üzerinde ölçülmelidir.

### İndeks, Foreign Key ve Trigger yönetimi

Yoğun taşıma sırasında PK dışındaki ikincil indekslerin ve Foreign Key kısıtlarının sonradan oluşturulması yazma maliyetini azaltabilir; ancak hız kazanımı veri dağılımına, yazım paralelliğine ve sonradan indeks oluşturma maliyetine bağlıdır.

Paralel yazım sırasında Parent/Child kayıtlarının sıra farkı nedeniyle FK hatası alınmaması için CDC yazım oturumunda `session_replication_role='replica'` kullanımı değerlendirilebilir. Ancak bu ayar varsayılan davranışta çalışan trigger ve rule mekanizmalarını devre dışı bırakır; Foreign Key kontrolleri de bundan etkilenir. Parametreyi değiştirmek için superuser yetkisi veya PostgreSQL 15+ sürümlerinde uygun `GRANT SET ON PARAMETER` yetkisi gerekir. Yönetilen PostgreSQL servislerinde ek kısıtlar olabilir. Yalnızca gerekli CDC oturumlarıyla sınırlandırılmalı ve geçiş sonunda tüm kısıtlar ayrıca doğrulanmalıdır.

### Cutover adımları

1. Geçiş süresince kaynak Oracle'da DDL Freeze uygulanır.
2. Kesinti penceresinde uygulama trafiği durdurulur; açık Oracle transaction'larının commit/rollback olması beklenir.
3. CDC lag'ının sıfıra yaklaştığı ve hedef PostgreSQL'e tüm olayların uygulandığı doğrulanır. Yalnızca connector lag metriğine değil, kaynak SCN/LSN ve hedef doğrulama sorgularına da bakılır.
4. **Sequence senkronizasyonu:** CDC araçları Oracle Sequence nesnelerini ve değerlerini otomatik olarak PostgreSQL'e taşımaz. Her sequence için Oracle'daki son tahsis edilmiş değer, hedef tablodaki maksimum anahtar, başlangıç değeri, artış yönü, cycle ve cache davranışı birlikte kontrol edilmelidir. Hedef sequence yoksa oluşturulmalı; varsa kontrollü biçimde ilerletilmelidir. Dolu hedef için genellikle `setval(sequence, hedef_değer, true)`, boş hedefte başlangıç değerinin ilk `nextval()` çağrısında aynen üretilmesi isteniyorsa `setval(sequence, başlangıç_değeri, false)` kullanılır. Eşzamanlı uygulama yazımları durdurulmadan yapılan hesaplama yarış koşulu yaratabilir. PostgreSQL 19'un native sequence logical replication özelliği PostgreSQL→PostgreSQL senaryosuna yöneliktir; Oracle→PostgreSQL geçişindeki sequence nesnelerini otomatik taşımaz.
5. Ertelenen ikincil indeksler, Foreign Key ve Check Constraint'ler oluşturulur/doğrulanır. `CREATE INDEX CONCURRENTLY` normal bir transaction block içinde çalıştırılamaz; `NOT VALID` ile eklenen desteklenen constraint'ler daha sonra `VALIDATE CONSTRAINT` ile doğrulanabilir. Kilit seviyesi, yazma trafiği ve başarısız DDL sonrası temizleme prosedürü önceden planlanmalıdır.
6. Trigger'lar ve uygulama bağlantıları etkinleştirilir; sayım, checksum/iş kuralı doğrulamaları ve smoke test tamamlanır.

### İleriye dönük CDC hazırlığı

PostgreSQL 18 ve önceki sürümlerde `wal_level=logical` değişikliği sunucu yeniden başlatması gerektirir. PostgreSQL 19 belgelerinde `wal_level=replica` iken ilk logical replication slot oluşturulduğunda `effective_wal_level` değerinin otomatik olarak `logical` seviyesine yükselebileceği açıklanır. Bu davranış PostgreSQL 19'a özgü yeni bir operational kolaylık olarak değerlendirilmelidir; sürüm ve gerçek konfigürasyon üzerinde doğrulanmalıdır. Ayrıca `wal_level` ayarının kalıcı yapılandırma değeri ile `effective_wal_level` çalışma zamanı değeri birbirinden farklıdır.

# Bölüm 3: PostgreSQL'den StarRocks'a Sürekli CDC (OLTP ve DWH İş Yükleri)

## 3.1. PostgreSQL Logical Replication Mekanizması ve İş Yükü Farkları

PostgreSQL CDC akışı, WAL kayıtlarının logical decoding mekanizmasıyla çözümlenmesi ve değişikliklerin tüketiciye aktarılması üzerine kuruludur.

- **pgoutput:** WAL kayıtlarını PostgreSQL'in logical replication protokolüne uygun mesajlara dönüştüren yerleşik output plugin'dir.
- **Publication:** Hangi tabloların ve hangi işlem türlerinin (INSERT, UPDATE, DELETE, TRUNCATE) yayımlanacağını belirler.
- **Replication Slot:** Tüketicinin ilerleme konumunu takip ederek ihtiyaç duyulabilecek WAL kayıtlarının erken silinmesini önler.
- **LSN:** WAL içindeki konumları ve tüketici ilerlemesini ifade eder.

Bu bileşenler ardışık bağımsız aşamalardan ziyade birlikte çalışan mekanizmalardır.

Aynı PostgreSQL CDC teknolojisi iki farklı iş yükü profilinde farklı davranır:

- **OLTP iş yükü:** Saniyede yüksek sayıda ama küçük (1–10 satırlık) ve milisaniyeler içinde commit edilen transaction'lar üretir. Akış genellikle süreklidir.
- **DWH / analitik iş yükü:** Saatlik/günlük ETL/ELT batch işleri tek transaction içinde milyonlarca satırı değiştirebilir. Standart logical decoding akışında değişiklikler genellikle COMMIT sonrasında tüketiciye sunulur. PostgreSQL 14+ streaming logical decoding desteğiyle büyük transaction'lar commit öncesinde parçalı aktarılabilir; bunun kullanılması output plugin/protokol sürümüne ve connector yapılandırmasına bağlıdır. Streaming kapalıysa commit anında büyük burst, açıksa uzun transaction süresince parçalı yoğun akış görülebilir. Her iki durumda da büyük transaction'lar okuyucunun bellek/kuyruk limitleri, checkpoint süreleri ve StarRocks yazım hızı üzerinde baskı yaratır.

## 3.2. PostgreSQL Üretim Riskleri

### 1. Replication Slot şişmesi (WAL bloat ve disk dolma riski)

**Mekanizma (`restart_lsn` vs. `confirmed_flush_lsn`):** Logical Replication Slot'un tüketicinin ihtiyaç duyabileceği en eski WAL konumu `restart_lsn` üzerinden izlenir. PostgreSQL bu konumdan itibaren gerekli olabilecek WAL kayıtlarını temizleyemez. `confirmed_flush_lsn` tüketicinin veriyi aldığını onayladığı son LSN değerini gösterir. Bu iki alan aynı anlama gelmez. WAL saklama açısından `restart_lsn`, `pg_wal_lsn_diff()` ve slotun diğer alanları birlikte izlenmelidir.

**Koruma ve bedeli:** PostgreSQL 13+ sürümlerinde `max_slot_wal_keep_size` varsayılan olarak `-1` (sınırsız) değerindedir; disk kapasitesi ve kesinti toleransına göre ayarlanmalıdır. PostgreSQL 18+ sürümlerinde `idle_replication_slot_timeout` uzun süre pasif kalan slotları geçersiz kılmak için ek koruma sağlar. Bu limitler disk dolmasını sınırlandırmaya yöneliktir; limit aşıldığında slot invalidated olabilir ve CDC devam edemez. Bu durumda yeniden snapshot veya kontrollü backfill gerekebilir. PostgreSQL 19'da `pg_replication_slots` görünümündeki `wal_status`, `safe_wal_size`, `invalidation_reason`, `failover` ve `synced` gibi alanlar operasyonel teşhiste kullanılmalıdır.

### 2. Düşük trafikli tablolarda sessiz WAL şişmesi ve heartbeat

**Mekanizma:** Aynı PostgreSQL cluster'ındaki başka veritabanları veya izlenmeyen tablolar yoğun WAL üretirken CDC'nin izlediği tablolarda günlerce değişiklik olmayabilir. Connector yalnızca izlenen tablolara ait olayları işlerse slotun onaylanan LSN'i ilerlemeyebilir ve `restart_lsn` geride kalabilir.

**Çözüm:** Debezium'da `heartbeat.interval.ms` ile heartbeat olaylarının sıklığı belirlenebilir; gerektiğinde yardımcı tabloya periyodik yazma yapan `heartbeat.action.query` kullanılarak izlenen akışta WAL ilerlemesi tetiklenebilir. Yardımcı tablonun publication ve connector filtreleri açısından doğru yapılandırılması gerekir. Flink CDC 3.7 PostgreSQL Pipeline Connector'da ayrıca `heartbeat.interval` (varsayılan 30 saniye) seçeneği bulunur; bu seçenek en son kullanılabilir WAL offset'ini izlemek için heartbeat event üretir. Ancak bu, Debezium'un yardımcı tabloya SQL yazan `heartbeat.action.query` mekanizmasıyla aynı değildir. Flink tarafında `scan.lsn-commit.checkpoints-num-delay` gibi LSN commit/checkpoint ayarları da doğrulanmalı; sessiz WAL senaryosu POC ile test edilmelidir. Her iki sistemde de `pg_replication_slots` üzerinden `restart_lsn` ve `confirmed_flush_lsn` ilerlemesi izlenmelidir.

### 3. Autovacuum engellenmesi (`xmin` vs. `catalog_xmin`)

Replication slot, ihtiyaç duyduğu eski transaction sürümlerinin temizlenmesini engelleyebilir.

- **`xmin`:** Slotun kullanıcı tablolarındaki eski tuple'ları korumak için ihtiyaç duyduğu en eski transaction ID sınırıdır. Geride kalması VACUUM'un kullanıcı tablolarındaki dead tuple'ları temizlemesini engelleyerek tablo/indeks bloat oluşturabilir.
- **`catalog_xmin`:** Sistem kataloglarındaki eski tuple'ların korunması için kullanılan transaction ID sınırıdır. Geride kalması sistem kataloglarında birikmeye neden olabilir.

Kullanıcı tablolarındaki bloat riski açıklanırken `xmin` ile `catalog_xmin` birbirinin yerine kullanılmamalı; ikisi de `pg_replication_slots` üzerinden ayrı izlenmelidir.

### 4. REPLICA IDENTITY ve TOAST sütun tuzakları

**Primary Key olmayan tablolar:** Varsayılan `REPLICA IDENTITY DEFAULT` ayarında WAL'a eski satırın anahtar bilgisi olarak PK sütunları yazılır. PK yoksa UPDATE/DELETE için eski satırın tanımlanması mümkün olmayabilir; connector olay üretimi ve hedefte doğru eşleme kısıtlanır. Gerekirse `REPLICA IDENTITY USING INDEX` veya WAL hacmini artıracağı bilinerek `REPLICA IDENTITY FULL` değerlendirilmelidir.

**TOAST sütunları (`TEXT`, `JSONB`, `BYTEA`):** PostgreSQL büyük değişken uzunluklu alanları TOAST ile ana tablo dışında saklayabilir. UPDATE sırasında TOAST sütunu değişmediyse logical decoding yeni değer yerine unavailable placeholder gönderebilir. Sink bu placeholder'ı gerçek veri gibi hedefe yazarsa StarRocks'taki mevcut değer ezilebilir.

**Güncel çözüm ve uyarı:** `REPLICA IDENTITY FULL` eski satır görüntüsünü genişletir; ancak değişmeyen TOAST değerinin yeni görüntüde her durumda yeniden gönderileceğini garanti etmez. Debezium tarafında `reselect`/ReselectColumnsPostProcessor gibi yeniden sorgulama mekanizmaları ve desteklenen cache seçenekleri sürüme göre değerlendirilebilir. Sink'in partial update desteği de alternatif olabilir. Kullanılan Debezium 3.7.1.Final konfigürasyonu ve StarRocks sink davranışı gerçek UPDATE senaryolarıyla test edilmelidir. Flink CDC için Debezium'a özgü `reselect.cache.enabled` ayarının otomatik olarak geçerli olduğu varsayılmamalıdır.

### 5. Partition'lı tablolar (DROP / DETACH PARTITION) ve TRUNCATE

**Partition root:** Publication oluşturulurken `publish_via_partition_root` davranışı bilinçli seçilmelidir. Root üzerinden yayın yapılmazsa alt partition'lar ayrı fiziksel tablo adlarıyla görülebilir ve hedef tablo eşlemesi etkilenebilir.

**DROP PARTITION / DETACH PARTITION:** PostgreSQL partition'ı DROP veya DETACH edildiğinde satır bazlı DELETE olayları üretilmesi beklenmemelidir. Bu veriler StarRocks'ta kalabilir. StarRocks tarafında tarih bazlı partition silme/temizleme job'ı veya DDL senkronizasyon mekanizması tasarlanmalıdır.

**TRUNCATE:** PostgreSQL Publication yapılandırmasına bağlı olarak TRUNCATE olayları yayımlanabilir. Ancak olayın hedefe uygulanması CDC Source ve Sink connector'larının uçtan uca desteğine bağlıdır.

- Flink CDC 3.7 StarRocks Pipeline Sink, `TruncateTableEvent` üzerinden hedef tabloya TRUNCATE uygulanmasını destekler. Ancak PostgreSQL Source'un ilgili TRUNCATE olayını üretip downstream'e iletmesi kullanılan connector sürümünde doğrulanmalıdır. Çok tablolu TRUNCATE işlemlerinde transaction kapsamı ve olay sırası da test edilmelidir.
- Debezium PostgreSQL Connector'da truncate olaylarının varsayılan atlanma davranışı ve `skipped.operations` yapılandırması kullanılan sürüm dokümantasyonundan kontrol edilmelidir. Olay Kafka'ya alınsa bile StarRocks Kafka Sink'in `op: "t"` olayını hedefte TRUNCATE DDL olarak uyguladığı varsayılmamalıdır. `AddOpFieldForDebeziumRecord` ve `ExtractNewRecordState` gibi SMT zincirleri satır bazlı upsert/delete dönüşümü içindir; hedef DDL senkronizasyonu ayrı tasarlanmalıdır.

DWH ETL job'ları `TRUNCATE + INSERT` paterni kullanıyorsa StarRocks hedefinde truncate/temizlik adımı ETL orkestrasyonuna eklenmelidir.

### 6. Standby okuma ve Primary failover (HA)

PostgreSQL 15 ve öncesinde logical replication slot yalnızca Primary üzerinde açılabilir. PostgreSQL 16 ile hot standby üzerinde logical decoding desteği eklenmiştir. PostgreSQL 17 ve sonraki sürümlerde failover-enabled logical replication slot senkronizasyonu desteklenir.

Bunun için logical slot `failover=true` ile oluşturulmalı, standby üzerinde `sync_replication_slots=true` ve `hot_standby_feedback=on` yapılandırılmalı, primary üzerinde `synchronized_standby_slots` uygun physical replication slot'larını gösterecek şekilde ayarlanmalıdır. Bu mekanizma otomatik ve yapılandırmasız failover garantisi değildir. Failover öncesinde standby üzerindeki slotun senkronize ve geçerli olduğu kontrol edilmelidir. PostgreSQL 19 `pg_replication_slots` görünümündeki `synced`, `invalidation_reason` ve `slotsync_skip_reason` alanları teşhis için kullanılabilir. Failover sonrasında tüketicinin bağlantısı yeni Primary'ye yönlendirilmeli ve slot kullanılabilirliği doğrulanmalıdır. Aksi halde yeniden snapshot gerekebilir.

## 3.3. StarRocks Hedef Yazım Mekanizması ve Üretim Riskleri

### Primary Key Modeli ve Stream Load

StarRocks Primary Key Table modeli, Primary Index kullanarak güncellemeleri ve silmeleri sorgu anında sürekli birleştirmeye (Merge-on-Read) ihtiyaç duymadan yönetir. Bu, yazma ve silme işlemlerinin maliyetsiz olduğu anlamına gelmez; Primary Index erişimi, delete bitmap güncellemesi, disk yazımı ve arka plan compaction maliyetleri devam eder.

StarRocks Flink Connector ve StarRocks Kafka Connector verileri SQL INSERT yerine StarRocks'ın HTTP tabanlı Stream Load protokolü üzerinden yükleyebilir. FE yönlendirmesiyle BE/CN düğümlerine veri aktarılır. Primary Key tablolarında silme ve güncelleme işlemleri connector'ın beklediği payload/operation alanlarıyla iletilir. `__op` alanının 0=UPSERT ve 1=DELETE eşlemesi kullanılan connector sürümünün formatına göre doğrulanmalıdır.

### Debezium vs. Flink CDC StarRocks entegrasyonu

- **Debezium + Kafka:** StarRocks Connector for Apache Kafka kullanılır. Debezium'un zarf (`before`, `after`, `op`) yapısının StarRocks'ın beklediği düz formata çevrilmesi için uygun SMT zinciri, örneğin `AddOpFieldForDebeziumRecord` ve `ExtractNewRecordState`, yapılandırılabilir. DELETE handling ve tombstone kayıtlarının doğru ele alınması gerekir. Tombstone (`value=null`) kayıtları yanlış işlenirse Sink hatası veya silme semantiğinde bozulma görülebilir. SMT özellikleri ve sırası kullanılan connector sürümünün dokümantasyonuyla doğrulanmalıdır.
- **Flink CDC:** YAML Pipeline kullanıldığında Flink CDC StarRocks Pipeline Sink; SQL/DataStream API kullanıldığında bağımsız StarRocks Flink Connector kullanılabilir. Bağımsız Flink Connector'ın `sink.semantic=exactly-once` özelliği, StarRocks Transaction Stream Load ve Flink checkpoint entegrasyonuna dayanır. Bu özellik için StarRocks 2.4+ ve Flink Connector 1.2.4+ taban gereksinimleri bulunur; kullanılan sürümün güncel gereksinimleri ayrıca kontrol edilmelidir. YAML Pipeline Sink ile bağımsız connector'ın konfigürasyon seçenekleri ve teslimat garantileri birbirine karıştırılmamalıdır.

### StarRocks üretim riskleri

**Tablet version patlaması (Too many versions):**

Her Stream Load isteği ilgili tabletlerde yeni veri versiyonları (rowset) üretebilir. Flush aralığı aşırı kısa tutulur ve çok sayıda tablo eş zamanlı micro-batch yüklerse BE/CN arka plan compaction süreci yetişemeyebilir; tablet version limiti dolarak yeni yazmalar reddedilebilir. Flush aralığı, batch boyutu, yükleme paralelliği ve tablet sayısı yük testleriyle dengelenmelidir. StarRocks Flink Connector'da `sink.buffer-flush.max-bytes` gibi parametrelerin varsayılanı connector sürümüne göre değişebilir; belirli bir varsayılan değeri tüm sürümlere genellemek yerine kullanılan artifact dokümantasyonundan kontrol edilmelidir. 5–15 saniye flush aralığı veya 32–128 MB batch büyüklüğü yalnızca test edilecek başlangıç örnekleridir; genel geçer varsayılan değildir.

**Primary Index kaynak tüketimi:**

Primary Index geleneksel olarak bellekte tutulur. `enable_persistent_index=true` indeksin SSD/NVMe üzerinde tutulmasını sağlayarak RAM tüketimini azaltabilir; ancak disk I/O ve indeks erişim maliyetlerini ortadan kaldırmaz. Geniş composite string PK'lı milyar satırlık tablolarda BE/CN donanımı dikkatle boyutlandırılmalıdır.

**Otomatik tablo oluşturmada bucket/replikasyon riski:**

Otomatik tablo oluşturma büyük analitik tablolar için uygun olmayan BUCKETS sayısı veya dağıtım anahtarı seçebilir. Kritik büyük tabloların DDL'leri doğru `DISTRIBUTED BY HASH` anahtarı, bucket sayısı, partition stratejisi ve persistent index ayarlarıyla önceden hazırlanmalıdır.

# Bölüm 4: Şema Değişiklikleri, Hata Yönetimi ve Operasyonel Yaşam Döngüsü

## 4.1. PostgreSQL DDL ve Şema Evrimi (Schema Evolution) Gerçekleri

PostgreSQL `pgoutput` logical decoding protokolü ALTER TABLE SQL cümlelerini doğrudan DDL olayı olarak yayınlamaz. Bunun yerine tablo yapısı değiştikten sonraki ilgili DML olayları öncesinde güncel sütun metadata'sını içeren Relation mesajları gönderebilir.

**Debezium davranışı:** Relation mesajları üzerinden şema değişimini algılar ve olay şemasını günceller. Schema Registry kullanılıyorsa uyumlu şema versiyonu kaydedilebilir. Ancak bu işlem hedef StarRocks veritabanında otomatik ALTER TABLE çalıştırmaz. StarRocks Kafka Connector'ın otomatik şema evrimi desteği bulunduğu varsayılmamalıdır; hedef DDL'ler manuel veya harici otomasyonla uygulanmalıdır.

**Flink CDC davranışı:** Flink CDC 3.7 PostgreSQL Pipeline Connector'da `schema-change.enabled: true` açıldığında (varsayılan `false`) ve `decoding.plugin.name: pgoutput` kullanıldığında Relation mesajları önbellekteki şemayla karşılaştırılarak sütun ekleme, silme, yeniden adlandırma ve veri tipi değiştirme olayları çıkarılabilir. Pipeline seviyesindeki `schema.change.behavior` politikası (örneğin `evolve`, `try_evolve`, `lenient`, `ignore`, `exception`) uygulanır. Bu özellik ve desteklenen değişiklik kapsamı connector sürümünde doğrulanmalıdır. StarRocks Sink'in DDL uygulama yetenekleriyle sınırlıdır; uyumsuz tip dönüşümü, tip küçültme, NOT NULL ekleme veya Primary Key değişikliklerinde manuel ALTER TABLE, bakım veya backfill gerekebilir. TRUNCATE gibi tablo olaylarının uçtan uca desteği ayrıca test edilmelidir.

## 4.2. Poison Pill (Zehirli Kayıt) ve Hata İzolasyonu

**Debezium + Kafka Connect:** Yerleşik Dead Letter Queue (DLQ) mekanizması (`errors.tolerance=all`, `errors.deadletterqueue.topic.name`) desteklenen serileştirme, dönüştürme (SMT) ve kayıt işleme hatalarını ana akıştan ayırabilir. Ancak DLQ hedef veritabanına yapılan yazım sırasında oluşan tüm hataları otomatik olarak izole etmez. Bağlantı kopması, transaction başarısızlığı, hedef tablo şema/bütünlük hataları gibi durumlarda Sink Connector'ın retry ve hata yönetimi belirleyicidir; task durabilir. StarRocks Kafka Connector'ın kayıt bazlı DLQ yönlendirme desteği bulunduğu varsayılmamalı; kullanılan sürümün özellikleri kontrol edilmelidir.

**Flink CDC:** Operator task'ı işlenmeyen exception fırlattığında task başarısız olur ve yapılandırılan restart stratejisine göre job son checkpoint'ten yeniden başlatılır. Hatalı kayıt aynı LSN'de aynı şekilde yeniden işlenirse job tekrarlayan başarısızlık döngüsüne girebilir; bu sırada kaynak PostgreSQL slot'unda WAL birikebilir. Üretimde kritik tablolar farklı job'lara bölünebilir veya DataStream API üzerinde özel exception handling/SideOutput ile hatalı kayıt ayıklama tasarlanabilir. Hatalı kaydı atlamak veri kaybına yol açabileceğinden karantina, yeniden oynatma ve mutabakat prosedürü tanımlanmalıdır.

## 4.3. Tekil Tablo Re-Snapshot ve Çoklu Tüketici (Fan-Out)

**Tekil tablo re-snapshot:** Debezium Incremental Snapshot, çalışan streaming akışını ve diğer tabloları durdurmadan Signal Table veya Kafka Signal Channel üzerinden gönderilen `execute-snapshot` komutuyla tek tabloyu yeniden senkronize etmeyi destekler. Hedefte mevcut verilerin temizliği veya idempotent güncellenmesi planlanmalıdır. Flink CDC Pipeline API'de bunun birebir aynı sinyal tabanlı karşılığı bulunduğu varsayılmamalıdır; mevcut job state/filtre yapısı veya sorunlu tablo için geçici izole job ile yeniden yükleme tasarlanabilir.

**Çoklu tüketici (Fan-Out):** Debezium + Kafka mimarisinde kaynak değişiklikleri bir kez Kafka topic'lerine yazıldığında StarRocks dışında eklenecek tüketiciler (Iceberg, OpenSearch veya mikroservisler) bağımsız consumer group'larla aynı veriyi kaynak DB'de yeni replication slot açmadan tüketebilir. Doğrudan Flink CDC mimarisinde ikinci bağımsız sistem için ayrı job açıldığında kaynak DB üzerinde ek replication slot ve decoding yükü oluşabilir. Tek job içinde çoklu Sink bağlamak ise hedeflerin backpressure ve hata etkilerini birbirine bağlayabilir.

## 4.4. Gözlemlenebilirlik ve Kritik Üretim Metrikleri

| İzleme alanı | Debezium / Kafka Connect | Apache Flink CDC |
|---|---|---|
| Kaynak gecikmesi | PostgreSQL/Oracle connector JMX metrikleri; örneğin `MilliSecondsBehindSource` Oracle tarafında ve connector sürümüne özgü streaming lag metrikleri | Connector'a özgü `currentFetchEventTimeLag`, `currentEmitEventTimeLag` gibi metrikler |
| PostgreSQL slot | `pg_replication_slots`: `restart_lsn`, `confirmed_flush_lsn`, `xmin`, `catalog_xmin`, `active`, `wal_status`, `safe_wal_size`, `invalidation_reason` | Aynı PostgreSQL slot sorguları; ayrıca checkpoint ve source offset ilerlemesi |
| Bellek/state | Oracle: `NumberOfEventsInBuffer`, `NumberOfActiveTransactions`, `NumberOfCommittedTransactions` gibi sürüme özgü metrikler ve JVM Heap. PostgreSQL: queue kapasitesi ve kullanım metrikleri | TaskManager JVM/Managed Memory, RocksDB state/compaction metrikleri ve backpressure |
| Akış sağlığı | Connector/Task FAILED durumu, Consumer Group Lag, DLQ mesaj sayısı | `lastCheckpointDuration`, failed checkpoint sayısı, `backPressuredTimeMsPerSecond`, restart sayısı |
| StarRocks hedefi | Stream Load HTTP hata oranları, BE compaction score, tablet version sayıları | Aynı StarRocks metrikleri; eşikler donanım, compaction kapasitesi ve tablet sayısına göre belirlenmelidir |

Metrik adları connector sürümleri arasında değişebileceğinden dashboard'lar gerçek dağıtımda JMX/REST üzerinden doğrulanmalıdır.

# Bölüm 5: Kapsamlı Karşılaştırma Matrisi ve Mimari Seçim Rehberi

## 5.1. Karşılaştırma matrisi

| Kriter | Apache Flink CDC 3.7.0 | Debezium 3.7.1.Final + Kafka |
|---|---|---|
| Bileşen ve işletim yükü | Flink kümesi + checkpoint storage (S3/MinIO/HDFS) | Kafka Broker (KRaft) + Kafka Connect + opsiyonel Schema Registry |
| PostgreSQL 18/19 uyumluluğu | PostgreSQL Pipeline Source mevcut; 18/19 için ayrı resmi test matrisi olmadığından POC gerekir | Resmi test matrisi PostgreSQL 14–18'i listeler; PostgreSQL 19 desteklendiği varsayılmamalıdır |
| İlk yükleme | Yerleşik paralel incremental snapshot ve checkpoint split state yönetimi | Initial snapshot; 3.7'de `snapshot.max.threads` ile incubating chunk-based parallel initial snapshot; ayrıca Signal tabanlı incremental snapshot |
| Yüksek hacimli burst (DWH) | Backpressure kaynağı yavaşlatabilir; uzun kesintide WAL birikimi ve checkpoint timeout riski | Kafka diski sağlıklı ve yeterli kapasitede olduğu sürece kaynak ve hedef hızlarını birbirinden izole eder |
| Teslimat semantiği | Checkpoint ile iç state tutarlılığı; harici Exactly-Once Sink connector entegrasyonuna bağlı. Bağımsız StarRocks Flink Connector Exactly-Once destekler | Varsayılan At-Least-Once; desteklenen Kafka Connect Source Exactly-Once ile kaynak→Kafka atomik olabilir. Hedef Sink semantiği ayrıca değerlendirilir |
| In-stream dönüşüm (ETL) | Flink SQL/DataStream ile stateful JOIN, filtreleme ve aggregation | SMT'ler çoğunlukla kayıt bazlıdır; karmaşık işlemler ek Kafka Streams/Flink katmanı gerektirir |
| Hata izolasyonu / DLQ | Varsayılan olarak job restart; özel DataStream kodu veya job izolasyonu gerekir | Kafka Connect DLQ desteklenen kayıt/dönüşüm hatalarını ayırabilir; hedef DB yazım hatalarının tümünü izole etmez |
| Tekil tablo re-snapshot | Yerleşik Debezium Signal eşdeğeri yok; izole job/state yaklaşımı gerekir | Signal Table veya Kafka Signal Channel üzerinden desteklenir |
| Çoklu tüketici (Fan-Out) | Ek bağımsız job'lar yeni slot açabilir; tek job'da çoklu Sink backpressure paylaşır | Bir kez DB okuma ile Kafka üzerinden bağımsız consumer group'lara doğal dağıtım |
| PostgreSQL şema evrimi ve TRUNCATE | `schema-change.enabled: true` ve pgoutput ile belirli Relation değişikliklerini çıkarabilir; Sink desteğiyle sınırlıdır. TRUNCATE uçtan uca doğrulanmalı | Relation mesajları şema metadata'sını günceller; StarRocks Sink otomatik DDL/TRUNCATE uyguladığı varsayılmamalı |
| Oracle log okuma | Gömülü Debezium tabanlı Oracle connector üzerinden LogMiner/XStream; bağımsız Debezium özellikleriyle aynı kabul edilmemeli | LogMiner, XStream ve Debezium entegrasyonu incubating olan OpenLogReplicator |
| Oracle → PostgreSQL uygunluğu | YAML Pipeline'da standart JDBC/PG Sink yok; Flink SQL veya DataStream + JDBC Sink ile tasarlanır | Debezium Oracle Source + JDBC Sink kullanılabilir; upsert, PK ve delete ayarları açıkça yapılmalıdır |

## 5.2. Mimari karar rehberi

### 1. Oracle'dan PostgreSQL'e tek seferlik geçiş

Tek seferlik geçişte yalnızca bu süreç için kalıcı büyük bir Kafka altyapısı kurmak şart değildir. Karar ekip yetkinliği, mevcut altyapı, veri hacmi, hedef teslimat semantiği ve operasyonel gereksinimlere göre verilmelidir.

**Ortak zorunlu temel:** Şema, veri tipleri, indeksler, constraint'ler ve sequence tanımları ora2pg veya eşdeğer araçlarla hazırlanmalıdır.

**Canlı veri ve cutover:**

- Çok büyük aktif tablolarda paralel snapshot, checkpoint'ten devam etme ve Flink tabanlı dönüşüm ihtiyacı ağır basıyorsa Flink CDC (SQL/DataStream + JDBC Sink) değerlendirilebilir.
- Mevcut Kafka Connect altyapısı varsa veya Oracle tarafında XStream/OLR gibi adaptör seçenekleri önemliyse Debezium tercih edilebilir.
- Her iki yaklaşımda CHR(0) taraması/temizliği, hedef indeks/FK yönetimi, JDBC batch ayarlarının ölçülmesi, Oracle transaction buffer kapasitesi, archive log retention ve cutover anında sequence senkronizasyonu planlanmalıdır.
- Tam yükleme ve CDC delta akışı arasında tutarlılık, duplicate handling, PK değişiklikleri, LOB'lar ve büyük transaction'lar için uçtan uca test yapılmalıdır.

### 2. PostgreSQL'den StarRocks'a sürekli CDC

İki ana mimari seçenek öne çıkar.

#### Seçenek A — Debezium + Kafka (izolasyon ve fan-out odaklı)

**Ne zaman seçilmeli?**

DWH kaynaklı büyük batch patlamalarının yaşandığı, StarRocks bakım/kesinti süreçlerinde kaynak PostgreSQL disklerinin (`pg_wal`) korunmasının öncelikli olduğu, tekil tablo re-snapshot operasyonlarının sık gerektiği ve aynı veritabanı akışının gelecekte başka analitik hedeflere veya mikroservislere dağıtılacağı yapılarda tercih edilmelidir.

**Alınması gereken önlemler:**

- StarRocks Kafka Connector için tombstone, DELETE handling ve SMT sırası gerçek event örnekleriyle test edilmelidir.
- Hata/retry politikaları ve şema/DDL ile TRUNCATE işlemlerinin harici otomasyonu kurulmalıdır.
- DROP PARTITION / DETACH PARTITION için StarRocks temizlik orkestrasyonu tasarlanmalıdır.
- Kafka retention, replication, ISR, disk kapasitesi ve consumer lag alarm eşikleri belirlenmelidir.
- Kafka'nın kaynak WAL birikimini yalnızca Kafka'ya yazım devam ettiği sürece izole ettiği unutulmamalıdır.

#### Seçenek B — Apache Flink CDC 3.7 (yalın topoloji ve in-stream dönüşüm odaklı)

**Ne zaman seçilmeli?**

Kafka altyapısı işletilmek istenmediğinde, StarRocks'a yazmadan önce stream üzerinde SQL tabanlı zenginleştirme/filtreleme/join gerektiğinde ve yerleşik paralel snapshot ile YAML Pipeline sadeliği hedeflendiğinde tercih edilebilir.

**Üretim önlemleri:**

1. Tüm tabloları tek job'a toplamak yerine domain bazlı izole job'lara bölmek; hata izolasyonu, kaynak slot sayısı ve PostgreSQL decoding kapasitesini birlikte gözetmek.
2. PostgreSQL tarafında `max_slot_wal_keep_size` belirleyerek slot kaynaklı WAL birikimini sınırlandırmak. Bu ayarın slot invalidation ve yeniden snapshot maliyeti doğurabileceği hesaba katılmalıdır.
3. PostgreSQL 18+ için `idle_replication_slot_timeout` seçeneğini de değerlendirmek; bunun aktif fakat geride kalmış slotları değil, uzun süre kullanılmayan slotları hedeflediğini dikkate almak.
4. DWH kaynaklı DROP PARTITION / DETACH PARTITION işlemlerinin StarRocks hedefinde karşılığını oluşturmak için harici temizlik orkestrasyonu tasarlamak.
5. TRUNCATE için Pipeline Sink desteği ile PostgreSQL Source'un olayı üretip iletmesini ayrı ayrı doğrulamak. SQL/DataStream API kullanılacaksa ilgili Sink connector'ın tablo olaylarını desteklediği canlıya geçmeden önce POC ile kontrol edilmelidir.
6. Backpressure, checkpoint süresi, failed checkpoint, slot `restart_lsn`, WAL disk kullanımı ve StarRocks compaction/version metrikleri için alarm ve runbook hazırlamak.


## 5.3. Üretime Geçiş Öncesi Doğrulama Planı (POC / Acceptance Criteria)

Bir CDC çözümünün yalnızca normal akışta veri kopyalaması yeterli değildir. Üretime geçiş kararı, aşağıdaki senaryoların gerçek kaynak/hedef sürümleri ve temsili veri hacmiyle test edilmesinden sonra verilmelidir. Testlerde kullanılan connector JAR'ları, JDBC sürücüleri, JVM, Flink/Kafka Connect ve StarRocks sürümleri sabitlenip sonuçlarla birlikte kaydedilmelidir.

| Test alanı | Uygulanacak senaryo | Kabul ölçütü / kanıt |
|---|---|---|
| İlk yükleme | Küçük, orta ve en büyük tablolar; PK, composite PK, UUID ve PK'siz tablo örnekleri | Snapshot süresi, kaynak CPU/I/O, reader/task paralelliği, bellek, satır sayısı ve checksum karşılaştırması |
| Snapshot + CDC tutarlılığı | Snapshot sırasında INSERT/UPDATE/DELETE, büyük transaction ve PK değişikliği | Snapshot ile log akışı arasında kayıp veya çift uygulanmış kayıt kalmaması; hedef mutabakat raporu |
| Kaynak kesintisi | DB bağlantısını kesme, connector/job restart, worker/TaskManager kaybı | Son checkpoint/offset'ten toparlanma; slot/SCN geçerliliği; tekrarların hedefte idempotent olması |
| Hedef kesintisi | StarRocks/PostgreSQL hedefini kontrollü süre kapatma veya yazmayı reddettirme | Debezium'da Kafka lag/disk büyümesi; Flink'te backpressure/checkpoint davranışı; kaynak WAL/archive log limitlerinin aşılmaması |
| Büyük transaction | Temsili ETL transaction'ı ve uzun süre açık transaction | Transaction buffer, heap/off-heap, checkpoint süresi ve hedefe uygulanma süresi kabul edilebilir sınırda |
| Şema değişikliği | ADD/DROP/RENAME/TYPE, NOT NULL, PK değişikliği | Source event/schema davranışı ve hedef DDL prosedürünün belgelenmesi; desteklenmeyen değişiklikte kontrollü duruş |
| Veri semantiği | NULL, decimal precision, timestamp/time zone, JSONB, TOAST/LOB, Unicode, CHR(0) | Alan bazlı karşılaştırma; kayıp, yuvarlama, truncation ve placeholder kalmaması |
| Silme ve truncate | DELETE, tombstone, TRUNCATE, partition detach/drop | Hedefte beklenen satır/tablo/partition etkisinin doğrulanması; olay sırası ve çok tablolu transaction testi |
| HA / failover | PostgreSQL primary failover, Kafka broker kaybı, Flink JobManager/TaskManager kaybı | Slot/offset kurtarma, tekrar/kayıp analizi, runbook'un uygulanabilirliği |
| Kapasite | Normal yük, pik yük ve hedefin yavaşlatıldığı senaryo | Kaynak CPU, WAL/archive büyümesi, Kafka disk/lag veya Flink backpressure, StarRocks compaction ve tablet version trendi |
| Mutabakat | Kaynak ve hedef satır sayısı, PK aralıkları, hash/checksum, iş kuralı toplamları | Farkların açıklanması ve düzeltme/backfill prosedürünün başarıyla uygulanması |

**Önemli:** Kabul eşikleri sayısal olarak iş sahibi ve DBA/SRE ekipleriyle belirlenmelidir. Örneğin “lag düşük olmalı” tek başına kabul kriteri değildir; maksimum kabul edilebilir gecikme, en uzun hedef kesintisi, maksimum WAL/archive log bütçesi, RPO/RTO ve geri dönüş süresi açıkça yazılmalıdır.

## 5.4. Canlı Operasyon İçin Runbook Başlıkları

Canlıya geçmeden önce en az aşağıdaki operasyon prosedürleri hazırlanmalıdır:

1. **Slot/WAL alarmı:** Slot başına `restart_lsn` geriliği, `pg_wal` disk doluluk oranı, `safe_wal_size`, `wal_status`, `invalidation_reason`, `xmin` ve `catalog_xmin` için uyarı eşikleri.
2. **Oracle archive log alarmı:** Archive destination doluluk oranı, en eski gerekli SCN, RMAN silme politikası ve connector'ın ihtiyaç duyduğu logların korunması.
3. **Kafka alarmı:** Broker disk kullanımı, ISR küçülmesi, under-replicated partition, producer error/retry, consumer lag, topic retention ve DLQ büyümesi.
4. **Flink alarmı:** Checkpoint başarısızlığı/süresi, restart sayısı, backpressure, source lag, TaskManager heap/managed memory ve checkpoint storage kapasitesi.
5. **StarRocks alarmı:** Stream Load hata oranı, transaction timeout, BE/CN compaction, tablet version sayısı, Primary Index bellek/disk kullanımı ve partition/bucket dağılımı.
6. **Kurtarma prosedürü:** Slot invalidation, archive log kaybı, Kafka topic retention aşımı, bozuk checkpoint/savepoint, schema drift ve hedefte kısmi yazım durumlarında yeniden snapshot/backfill adımları.
7. **Geri dönüş (rollback):** Cutover sonrası uygulamanın tekrar Oracle'a döndürülmesi gerekecekse PostgreSQL üzerinde oluşan yeni yazımların Oracle'a nasıl geri taşınacağı önceden tasarlanmalıdır. Tek yönlü CDC kurulumu tek başına rollback mekanizması değildir.

## 5.5. Karar Özeti ve Önerilen Mimari Yaklaşım

Bu rapordaki iki ana CDC senaryosu farklı optimizasyon hedeflerine sahiptir. Bu nedenle tek bir teknolojiyi tüm iş yükleri için “daha iyi” ilan etmek doğru değildir.

| Senaryo | İlk değerlendirme | Kararı değiştirebilecek koşullar |
|---|---|---|
| Oracle → PostgreSQL tek seferlik migration | Mevcut Kafka Connect ekosistemi ve Oracle connector özellikleri kullanılabiliyorsa Debezium Source + uygun JDBC Sink pratik bir adaydır. Kafka kurulumu istenmiyorsa Flink CDC Source + Flink JDBC Sink değerlendirilebilir. | Çok büyük snapshot, dönüşüm ihtiyacı, Oracle sürüm/edition, XStream lisansı, LOB/DDL karmaşıklığı, hedefe yazım semantiği ve mevcut operasyon yetkinliği |
| PostgreSQL OLTP → StarRocks | Düşük topoloji karmaşıklığı ve doğrudan StarRocks yazımı öncelikliyse Flink CDC Pipeline POC ile başlanabilir. | Backpressure'ın OLTP kaynağına etkisi kabul edilemiyorsa veya fan-out ihtiyacı varsa Kafka ara katmanı lehine karar değişebilir. |
| PostgreSQL DWH → StarRocks | Büyük ETL burst'leri, hedef bakım pencereleri ve kaynak WAL izolasyonu önemliyse Debezium + Kafka güçlü adaydır. | Kafka işletim maliyeti kabul edilmiyor, veri hacmi/lag bütçesi Flink backpressure ile yönetilebiliyor ve basit topoloji öncelikliyse Flink CDC seçilebilir. |

**Önerilen karar yöntemi:** Önce OLTP ve DWH kaynaklarını ayrı iş yükleri olarak ölçün. Her kaynak için transaction boyutu dağılımı, günlük WAL hacmi, pik saatler, en büyük transaction, tablo/PK profili, kabul edilebilir CDC gecikmesi ve StarRocks yükleme kapasitesi çıkarılmalıdır. Ardından aynı veri kümesiyle Debezium + Kafka ve Flink CDC POC'leri yürütülmeli; yalnızca throughput değil, hedef kesintisinde kaynak veritabanının ne kadar süre güvenli kalabildiği, toparlanma süresi, operasyonel efor ve mutabakat başarısı karşılaştırılmalıdır.

**Cutover için ayrıca:** Uygulama trafiği durdurulmadan “lag = 0” görmek tek başına cutover kanıtı değildir. Açık transaction'lar, son kaynak SCN/LSN, hedefe uygulanmış son olay, sequence değerleri, FK/unique constraint durumu ve iş kuralı kontrolleri birlikte onaylanmalıdır. Rollback gereksinimi varsa hedef PostgreSQL'de cutover sonrasında oluşacak yazımların geri taşınma yöntemi de karara bağlanmalıdır.

---

# Kaynaklar ve sürüm doğrulaması

Aşağıdaki resmi dokümanlar, rapordaki sürüm ve davranış kontrolleri için temel alınmalıdır. Connector ayarları ve özellikleri patch sürümleriyle değişebileceğinden canlıya geçişte kullanılan artifact sürümüne ait dokümantasyon ayrıca kontrol edilmelidir.

1. Apache Flink CDC 3.7.0 Release Announcement: https://flink.apache.org/2026/10/10/apache-flink-cdc-3.7.0-release-announcement/
2. Apache Flink CDC 3.7 Pipeline Connector Overview: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/overview/
3. Apache Flink CDC 3.7 PostgreSQL Pipeline Connector: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/postgres/
4. Debezium 3.7 Release Notes: https://debezium.io/releases/3.7/release-notes.html
5. Debezium 3.7 Release Series: https://debezium.io/releases/3.7/
6. Debezium PostgreSQL Connector Documentation: https://debezium.io/documentation/reference/stable/connectors/postgresql.html
7. Debezium Oracle Connector Documentation: https://debezium.io/documentation/reference/connectors/oracle.html
8. PostgreSQL 19 `pg_replication_slots`: https://www.postgresql.org/docs/19/view-pg-replication-slots.html
9. PostgreSQL 19 Replication Configuration: https://www.postgresql.org/docs/19/runtime-config-replication.html
10. PostgreSQL 19 WAL Configuration: https://www.postgresql.org/docs/19/runtime-config-wal.html
11. StarRocks Flink Connector Sink Documentation: https://github.com/StarRocks/starrocks-connector-for-apache-flink/blob/main/docs/content/connector-sink.md
12. StarRocks Kafka Connector Documentation: https://docs.starrocks.io/docs/integrations/streaming/kafka/Kafka-connector-starrocks/
13. Debezium PostgreSQL Connector — Snapshot, heartbeat and replication slot options: https://debezium.io/documentation/reference/3.7/connectors/postgresql.html
14. Apache Flink CDC 3.7 PostgreSQL Pipeline Connector — `heartbeat.interval`, LSN commit delay and schema-change options: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/postgres/
15. Debezium Oracle Connector — LogMiner, XStream, OpenLogReplicator and snapshot options: https://debezium.io/documentation/reference/3.7/connectors/oracle.html
16. Debezium JDBC Sink Connector — Upsert and delete configuration: https://debezium.io/documentation/reference/3.7/connectors/jdbc.html
17. Kafka Connect Source Exactly-Once Support: https://kafka.apache.org/documentation/#connect_exactlyonce
18. PostgreSQL 19 Logical Replication: https://www.postgresql.org/docs/19/logical-replication.html
19. PostgreSQL 19 Replication Slots: https://www.postgresql.org/docs/19/logicaldecoding-explanation.html
20. PostgreSQL 19 Sequence Synchronization: https://www.postgresql.org/docs/19/logical-replication-sequences.html
21. Apache Flink CDC 3.7 Oracle Pipeline Connector: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/oracle/
22. Apache Flink CDC 3.7 StarRocks Pipeline Sink: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/starrocks/
