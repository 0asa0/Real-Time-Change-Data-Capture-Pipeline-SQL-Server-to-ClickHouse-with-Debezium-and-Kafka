1. Debezium offset açıklamasına Exactly-Once istisnası ekle
Bölüm 3.1'deki 4. madde, offset.flush.interval.ms davranışını genel kural gibi anlatıyor. Bu, varsayılan At-Least-Once çalışma için doğru; fakat Source Exactly-Once etkinleştirildiğinde kaynak kayıtları ve offset'ler Kafka transaction mekanizmasıyla birlikte ele alınır. İki çalışma biçimini ayırmalısın.

Mevcut cümle:
Kafka Connect Worker, log konumlarını dağıtık modda connect-offsets topic'ine offset.flush.interval.ms (varsayılan 60.000 ms) aralığıyla yazar; bu ayar her mesaj için anlık offset kaydı garantisi vermez.

Önerdiğim hâli:
Varsayılan At-Least-Once modunda Kafka Connect Worker, kaynak log konumlarını dağıtık modda connect-offsets topic'ine offset.flush.interval.ms (varsayılan 60.000 ms) aralığıyla kalıcılaştırır; bu ayar her mesaj için anlık offset kaydı garantisi vermez. Source Exactly-Once etkinleştirildiğinde ise kaynak kayıtları ile ilgili offset'ler Kafka transaction mekanizması kapsamında birlikte commit edilir. Bu iki çalışma biçiminin hata kurtarma davranışları birbirinden farklıdır.

Debezium'un Exactly-Once desteği PostgreSQL ve Oracle connector'larını kapsıyor; ancak Kafka Connect'in dağıtık modda çalışması ve worker/connector ayarlarının birlikte yapılması gerekiyor. 
Debezium+1

2. Flink CDC'nin paralel snapshot açıklamasını sürüm ve connector bağlamında sınırla
Bölüm 3.3'teki Flink CDC açıklaması genel olarak doğru; ancak “Flink CDC paralel incremental snapshot” ifadesi bütün connector'larda aynı özellik seti varmış gibi okunabilir. Özellikle PostgreSQL Pipeline ve Flink Source connector dokümantasyonlarını birbirinden ayırmalısın. PostgreSQL Source dokümanı, incremental snapshot'ın paralel okuyuculara bölünmesini ve chunk seviyesinde checkpoint alınmasını açıkça anlatıyor. 
Apache Flink CDC+2


Mevcut cümle:
Flink CDC Paralel Incremental Snapshot: Ek Signal Table gerektirmeden yerleşik çalışır. Source Coordinator tabloyu split'lere böler; paralel Reader'lar Low/High Watermark koordinasyonuyla snapshot verisini eş zamanlı log değişiklikleriyle birleştirir ve tamamlanan chunk'ları checkpoint state'ine kaydeder.

Önerdiğim hâli:
Flink CDC Incremental Snapshot: Destekleyen Source connector'larında ek Signal Table gerektirmeden yerleşik çalışır. PostgreSQL CDC Source, Source Coordinator aracılığıyla tabloları chunk/split'lere böler ve bunları paralel Reader'lara dağıtır. Low/High Watermark koordinasyonu ile snapshot sırasında oluşan log değişiklikleriyle tutarlılık sağlanır; tamamlanan split'lerin ilerlemesi checkpoint state'inde saklanır. Paralel snapshot ve checkpoint davranışının ayrıntıları connector'a ve kullanılan API'ye göre doğrulanmalıdır.

3. Debezium PK güncellemesi cümlesinde küçük ama önemli bir netleştirme yap
Mevcut açıklamanın ana fikri doğru: Debezium PK değişikliğini eski anahtar için DELETE, tombstone ve yeni anahtar için CREATE olaylarına dönüştürür. Fakat bu davranışın Kafka'daki partition sıralamasıyla ilişkisini daha açık yazmalısın. Eski ve yeni anahtar farklı partition'lara gidebilir; dolayısıyla iki olayın hedefe uygulanma sırası garanti edilemez. 
Debezium+1


Önerdiğim hâli:
Primary Key Güncellemesi (UPDATE users SET id = 200 WHERE id = 100): Debezium PostgreSQL Connector, PK değişikliğini tek bir UPDATE olayı olarak değil; eski anahtarla DELETE, eski anahtar için tombstone ve yeni anahtarla CREATE olayları olarak üretir. Eski ve yeni anahtarlar farklı Kafka partition'larına yönlendirilebileceğinden bu olayların farklı tüketiciler tarafından farklı zamanlarda işlenmesi mümkündür. Bu nedenle yalnızca Sink paralelliğini 1'e düşürmek tek başına sıralama garantisi sağlamaz. Hedef tabloda ikincil unique constraint bulunuyorsa yeni kaydın eski kayıt silinmeden uygulanması Unique Constraint Violation hatasına neden olabilir. PK değişiklikleri için transaction sınırlarını dikkate alan veya açık sıralama/idempotency mantığı kullanan bir hedef yazım stratejisi tasarlanmalıdır.

4. publish_via_partition_root ifadesini koşullu hâle getir
Bölüm 5.2'de şu ifade biraz fazla kesin:
Publication'da publish_via_partition_root = true ayarlanmalıdır.

Bu ayar her partition'lı tablo için zorunlu değildir. Değişikliklerin partition'ın kendi kimliği yerine partition root tablo kimliğiyle yayımlanmasını istediğin mimaride kullanılmalıdır.

Önerdiğim hâli:
Partition kimliği: Değişikliklerin alt partition adı yerine üst/parent tablo kimliğiyle yayımlanması ve hedefte tek tabloya yönlendirilmesi isteniyorsa Publication'da publish_via_partition_root = true ayarlanmalıdır. Bu tercih, kaynak ve hedef tablo eşleştirmesiyle birlikte test edilmelidir.

5. PostgreSQL slot invalidation açıklamasını biraz daha kesinleştir
max_slot_wal_keep_size ve idle_replication_slot_timeout ayarlarından sonra “Limit aşılırsa slot invalidated olur” diyorsun. Burada iki farklı invalidation nedeni var: WAL sınırının aşılması ve slotun uzun süre boşta kalması. Ayrıca PostgreSQL 19 görünümünde wal_status = lost ve invalidation_reason ayrı alanlar olarak açıklanıyor. 
PostgreSQL+1


Mevcut cümle:
Limit aşılırsa slot invalidated olur ve yeniden snapshot gerekir.

Önerdiğim hâli:
max_slot_wal_keep_size sınırı nedeniyle gerekli WAL kayıtları silinirse slot kullanılamaz hâle gelebilir; idle_replication_slot_timeout ise belirlenen süre boyunca kullanılmayan slotu checkpoint sırasında geçersizleştirebilir. Bu durumlarda pg_replication_slots.wal_status ve invalidation_reason alanları kontrol edilmeli; kayıp WAL veya gerekli eski satır bilgileri geri getirilemiyorsa yeniden snapshot ya da kontrollü backfill planlanmalıdır.




# CDC Platformu Değerlendirme Raporu: Apache Flink CDC vs. Debezium

**Değerlendirme tarihi:** 7 Aralık 2026

## 1. Kapsam, Varsayımlar ve Kavramsal Çerçeve

### 1.1. Kapsam ve Hedef Senaryolar
Bu doküman, kurumsal veri mimarilerindeki iki temel veri aktarım ihtiyacı için **Apache Flink CDC 3.7.0** ve **Debezium 3.7.1.Final** yaklaşımlarının çalışma mekanizmalarını, üretim risklerini, sınır durumlarını ve işletim maliyetlerini karşılaştırmak amacıyla hazırlanmıştır:

1. **Tek Seferlik Geçiş ve Kesintisiz Cutover (`Oracle → PostgreSQL`):** Tam veri taşıma, canlı değişikliklerin aktarımı ve geçiş tamamlandıktan sonra Oracle ortamının kapatılması.
2. **Sürekli Değişiklik Yakalama (`PostgreSQL → StarRocks`):** Yüksek eşzamanlılıklı **OLTP** ve toplu ETL/batch yoğunluklu **DWH (analitik)** iş yüklerine sahip PostgreSQL veritabanlarından StarRocks'a kesintisiz veri aktarımı.

### 1.2. Kapsam Dışı Konular
Kuruma özgü ağ topolojisi/firewall kuralları, bulut sağlayıcıya özel yönetilen servis kısıtları (ör. RDS/Aurora/Cloud SQL parametre sınırları), uygulama kaynak kodu değişiklikleri ve donanım fiyatlandırması kapsam dışındadır.

### 1.3. Sürüm Referansı ve Uyumluluk İlkeleri
Bu değerlendirmede aynı anlama gelmeyen dört kavram birbirinden ayrılır: **dokümante edilmiş** (resmi dokümanda yer alan), **test edilmiş** (proje test matrisinde bulunan), **destekleniyor** (üretici/topluluk tarafından taahhüt edilen) ve **üretimde doğrulanmış** (hedef kurum veri/yük profilinde POC ile kanıtlanmış).

* **Apache Flink CDC `3.7.0`** (10 Ekim 2026): Flink `1.20.x` ve `2.2.x` ile uyumludur. Pipeline Source kataloğunda PostgreSQL ve Oracle yer alır; ancak Flink Source `postgres-cdc` uyumluluk tablosu PostgreSQL `9.6–14`, `oracle-cdc` uyumluluk tablosu ise Oracle `11, 12, 19, 21` sürümlerini listeler. PostgreSQL `18/19` ve Oracle `26ai`/Free sürümlerinde uyumluluk POC ile doğrulanmalıdır.
* **Debezium `3.7.1.Final`** (6 Kasım 2026): Kafka Connect `4.3.1` ile derlenip test edilmiştir. Resmi test matrisinde PostgreSQL `14–18` ve Oracle `19c–26ai` bulunur. PostgreSQL `19` bu matriste yer almadığından resmi destek varsayılmamalıdır. `Debezium 3.8.0.Alpha2` (19 Kasım 2026) önizleme sürümüdür ve değerlendirme dışındadır.
* **PostgreSQL `19.0`** (19 Kasım 2026) ve **`18.7`**; **StarRocks Flink Connector** (`1.2.4+` / `1.2.8+` Transaction Stream Load) ve **StarRocks Kafka Connector** (`1.0.6`).

### 1.4. Terimler Sözlüğü
* **Technology Preview / Incubating:** Kullanıma açılmış ancak API, yapılandırma veya kararlılık açısından değişebilen, üretim öncesi dikkatli test gerektiren özellikler (ör. Debezium `snapshot.max.threads`, Debezium `olr` adaptörü).
* **Experimental:** Açık kaynak projede yeni eklenmiş ve gelecek sürümlerde davranışı değişebilen özellikler (ör. Flink CDC PostgreSQL `schema-change.enabled`).
* **Deprecated:** Hâlâ çalışabilen ancak yeni kurulumlarda önerilmeyen ve gelecek majör sürümlerde kaldırılacak özellikler (ör. Debezium Oracle `redo_log_catalog`).

---

## 2. Yönetici Özeti ve Mimari Felsefe Farkı

* **Debezium + Kafka (Dağıtık Log Merkezli Mimari):** Kaynak okuma (Source Connector), bölümlenmiş disk günlüğünde kalıcılaştırma (Apache Kafka) ve hedefe yazma (Sink Connector) katmanlarını birbirinden ayırır.
* **Apache Flink CDC (Akış İşleme Merkezli Mimari):** Okuma, dönüştürme, durum yönetimi (state) ve yazma adımlarını tek bir dağıtık akış motorunda (Apache Flink), ağ kanalları ve Chandy-Lamport checkpoint mekanizması üzerinden yürütür.

**Kritik Mimari Ayrım:** Flink CDC'nin PostgreSQL ve Oracle kaynak connector'ları, log okuma ve değişiklik olaylarının çözülmesi için Debezium bileşenlerinden yararlanır; PostgreSQL Pipeline Connector dokümantasyonunda Debezium Embedded Engine kullanımı ve `debezium.*` özelliklerinin aktarılması açıkça belirtilmiştir. Ancak Flink CDC yalnızca Embedded Engine'i çalıştıran basit bir sarmalayıcı değildir: split koordinasyonu, paralel snapshot, checkpoint state yönetimi ve downstream işleme Flink CDC/Flink mimarisi tarafından yürütülür. Ayrıca **Flink CDC `3.7.0`'ın kullandığı Debezium bileşenleri (ör. Oracle tarafında gömülü `1.9.8.Final` tabanlı entegrasyon ve proje yamaları) bağımsız Debezium `3.7.1.Final` ile aynı sürümde değildir**; Debezium `3.7` özellikleri Flink CDC `3.7`'de otomatik olarak var kabul edilmemelidir.

---

## 3. Çalışma Mekanizmaları ve İç Mimari

### 3.1. Debezium Çalışma Mekanizması

Kurumsal üretimde Debezium, **Apache Kafka Connect** çalışma zamanı üzerinde koşar. *(Tekil JVM uygulaması Debezium Server Kafka gerektirmez; ancak çoklu worker ölçeklemesi, Sink ekosistemi ve Kafka tabanlı DLQ/offset altyapısını sunmadığı için yüksek hacimli üretimlerde standart desen Kafka Connect + Kafka'dır.)*

#### Bileşenler ve Veri Akışı
* **Kafka Connect Worker Kümesi:** Source ve Sink Connector görevlerini (Task) yürüten dağıtık JVM süreçleridir.
* **Apache Kafka Broker Kümesi:** Değişiklik olaylarının tablo bazlı topic'lerde disk üzerinde kalıcılaştırıldığı katmandır.
* **Schema Registry (Opsiyonel — Confluent / Apicurio):** Avro, Protobuf veya JSON Schema kullanıldığında mesaj şemalarını versiyonlar. Zorunlu değildir; `JsonConverter` ile Registry olmadan da çalışılabilir.
* **Sink Connector:** Topic'lerden okuyup hedef sisteme (PostgreSQL veya StarRocks) batch halinde yazan bağımsız tüketici süreçleridir.

1. Source Connector ilk yükleme (Snapshot) ve transaction log okumasını yönetir. PostgreSQL ve Oracle connector'larında streaming okuma genellikle tek task (`tasks.max = 1`) ile yürütülür. İlk yükleme aşamasında ise `snapshot.max.threads` (varsayılan `1`) ve `snapshot.max.threads.multiplier` ile chunk tabanlı paralel initial snapshot (Technology Preview) kullanılabilir; PK olmayan ve `snapshot.select.statement.overrides` tanımlı tablolar tek chunk/tek thread ile işlenir.
2. Satır değişiklikleri Kafka Connect `Struct` nesnesine (`before`, `after`, `source`, `op`, `ts_ms`) çevrilip yapılandırılmış Converter tarafından serileştirilir.
3. Mesajın Key alanı genellikle tablonun Primary Key (PK) değeridir; Kafka Producer anahtarın hash'ine göre mesajı ilgili partition'a gönderir. Üretimde veri kalıcılığı için `acks=all`, `replication.factor=3`, `min.insync.replicas=2` ve producer idempotence birlikte yapılandırılmalıdır.
4. Varsayılan At-Least-Once modunda Kafka Connect Worker, kaynak log konumlarını dağıtık modda `connect-offsets` topic'ine **`offset.flush.interval.ms`** (varsayılan `60.000 ms`) aralığıyla kalıcılaştırır; bu ayar her mesaj için anlık offset kaydı garantisi vermez. Source Exactly-Once etkinleştirildiğinde ise kaynak kayıtları ile ilgili offset'ler Kafka transaction mekanizması kapsamında birlikte commit edilir. Bu iki çalışma biçiminin hata kurtarma davranışları birbirinden farklıdır.
5. Offset kalıcılaştırıldıktan sonra PostgreSQL replication slotuna `confirmed_flush_lsn` geri bildirimi yapılır; ancak WAL temizliği `restart_lsn`, diğer slotlar ve checkpoint gereksinimlerine bağlıdır.
6. Sink Connector topic'leri `poll()` ederek alır, gerekirse Single Message Transform (SMT) uygular ve hedefe yazar.

#### Sınır Durumları: Debezium
* **Worker Çökmesi ve Source Exactly-Once:** Varsayılan At-Least-Once modunda, mesaj Kafka'ya yazıldıktan sonra ancak `connect-offsets` kaydedilmeden worker çökerse olaylar kaynaktan yeniden okunup tekrar üretilebilir. Debezium `3.7.1.Final` (PostgreSQL ve Oracle dahil), Kafka Connect'in dağıtık modunda `exactly.once.source.support=enabled` (worker) ve `exactly.once.support=required` (connector) ayarlarıyla Source Exactly-Once (KIP-618) teslimatına katılabilir (tüketiciler `isolation.level=read_committed` kullanmalıdır). Ancak bu garanti yalnızca `Source → Kafka` arasını kapsar; Sink yazımında PK tabanlı idempotency her zaman gereklidir.
* **Hedef Kesintisi:** Hedef sistem erişilemez olduğunda Source Connector, Kafka'ya yazabildiği sürece kesintiden etkilenmez ve olaylar Kafka diskinde birikir. **Ancak** Kafka kümesi erişilemez hale gelirse veya diski dolarsa Source okuması da durur ve kaynak veritabanında WAL/Archive Log birikimi başlar.
* **Ölçekleme:** Streaming log okuma `tasks.max = 1` ile sınırlı olduğundan yüksek hacimde tablolar mantıksal gruplara bölünerek birden fazla bağımsız connector açılabilir; her ek connector kaynakta ayrı Replication Slot veya Oracle log mining oturumu oluşturur.

### 3.2. Apache Flink CDC Çalışma Mekanizması

Apache Flink CDC `3.7.0`, Apache Flink (`1.20.x` ve `2.2.x`) üzerinde çalışır. Ara mesajlaşma katmanı gerektirmez; ancak istenirse Kafka bir Pipeline Sink hedefi olarak kullanılabilir.

#### 3 Arayüz Katmanı
1. **YAML Pipeline API:** Kod yazmadan `.yaml` üzerinden kaynak, hedef, route ve transform tanımlar. **Kritik Kısıt:** Flink CDC `3.7` Pipeline Sink kataloğunda StarRocks, Doris, Iceberg, Paimon, Kafka, Elasticsearch, OceanBase, MaxCompute, Fluss ve Hudi yer alır; **standart PostgreSQL/JDBC Pipeline Sink bulunmaz**. Oracle → PostgreSQL geçişinde YAML Pipeline kullanılamaz; Flink Table/SQL API veya DataStream API ile JDBC Sink entegre edilmelidir. PostgreSQL → StarRocks akışında ise YAML Pipeline doğrudan kullanılabilir.
2. **Flink Table / SQL API:** DDL tanımları ve `INSERT INTO ... SELECT ...` sorgularıyla çalışır; JDBC Sink dahil tüm Flink connector ekosistemini destekler ancak çoklu tablolarda tablo bazlı DDL yönetimi gerektirir.
3. **DataStream API (Java/Scala):** Programatik tablo yönlendirme (demultiplexing), özel hata yönetimi ve çoklu sink entegrasyonu sağlar. Flink CDC PostgreSQL Pipeline Connector tek veritabanına bağlanır; farklı veritabanları için ayrı kaynak bağlantıları/job'lar gerekir.

#### İç Yürütme, Checkpoint ve Backpressure
* **State Backend vs. Checkpoint Storage:** Operatör durumları (split ilerlemeleri, join/pencere state'i) JVM Heap veya `EmbeddedRocksDBStateBackend` üzerinde tutulur. Kurtarma kopyaları ise harici **Checkpoint Storage**'a (S3, MinIO veya HDFS) yazılır.
* **Chandy-Lamport ve Geri Bildirim:** JobManager'ın gönderdiği Checkpoint Barrier'lar operatörlerde hizalanır (barrier alignment). Tüm operatörler snapshot'ı tamamladığında checkpoint `COMPLETED` olur ve `notifyCheckpointComplete` iletilir. Flush/commit davranışı Sink connector'a; PostgreSQL LSN ilerletme geri bildirimi ise Source connector'ın checkpoint/offset entegrasyonuna bağlıdır.
* **Hedef Kesintisi ve Backpressure:** Doğrudan hedef yazımında arada disk arabelleği olmadığı için hedef yavaşlar veya erişilemezse Sink tamponu dolar ve **Credit-Based Backpressure** Source okumasını durdurur. Bu durum kaynak PostgreSQL slotunda WAL birikmesine, checkpoint barrier'larının gecikmesine ve `execution.checkpointing.timeout` aşımıyla checkpoint hatalarına yol açar.

### 3.3. İlk Yükleme (Snapshot) Mekanizmalarının Karşılaştırması

* **Debezium Initial Snapshot (`snapshot.mode=initial`):** `snapshot.max.threads > 1` (Technology Preview) ile tablo/chunk bazlı paralel okuma yapabilir. Snapshot tutarlılığı PostgreSQL'de transaction isolation/exported snapshot, Oracle'da SCN (Flashback Query) tabanlı okumayla sağlanır; kilit davranışı `snapshot.locking.mode` ayarına bağlıdır. *(Chunked parallel path'te `snapshot.fetch.size` ayarının JDBC sürücüsüne etkisi kullanılan sürümde test edilmelidir.)*
* **Debezium Signal-Based Incremental Snapshot:** Signal Table veya Kafka Signal Channel üzerinden tetiklenir. Tablolar Primary Key aralıklarına göre chunk'lara bölünür; snapshot devam ederken normal log streaming işlemi de sürer ve watermark mekanizmasıyla eş zamanlı değişiklikler snapshot verisiyle tutarlı biçimde birleştirilir. Bu özellik, initial snapshot için sunulan `snapshot.max.threads` tabanlı paralel chunk okuma ile karıştırılmamalıdır. Kesintide tamamlanmış chunk'lardan devam edebilir ancak kaynakta ek CPU/I/O yükü üretir.
* **Flink CDC Incremental Snapshot:** Destekleyen Source connector'larında ek Signal Table gerektirmeden yerleşik çalışır. PostgreSQL CDC Source, Source Coordinator aracılığıyla tabloları chunk/split'lere böler ve bunları paralel Reader'lara dağıtır. Low/High Watermark koordinasyonu ile snapshot sırasında oluşan log değişiklikleriyle tutarlılık sağlanır; tamamlanan split'lerin ilerlemesi checkpoint state'inde saklanır. Paralel snapshot ve checkpoint davranışının ayrıntıları connector'a ve kullanılan API'ye göre doğrulanmalıdır.
* **PK Olmayan / Composite / UUID Tablolar:** PK yoksa paralel bölümlendirme sınırlanır (benzersiz ve indeksli `chunk.key-column` seçilmeli veya tek parça okunmalıdır). Composite veya dengesiz dağılımlı UUID PK'larda yanlış chunk key seçimi Reader'larda veri skew ve bellek baskısı yaratır; yalnızca chunk boyutunu küçültmek yeterli değildir, chunk key ve indeks seçimi birlikte planlanmalıdır.

### 3.4. Teslimat Garantileri ve Sıralama (Ordering)

* **Kaynak ve İç İşleme:** Flink CDC tamamlanmış checkpoint'lerle iç state tutarlılığı sağlar; harici hedefe Exactly-Once yazım Sink entegrasyonuna bağlıdır. Debezium varsayılan olarak At-Least-Once çalışır (`exactly.once.source.support` açıldığında `Source → Kafka` atomik olabilir, Sink hariç).
* **Hedef Yazım Semantiği:**
  * **JDBC Sink:** Batch `INSERT`/`UPDATE`/`DELETE` veya veritabanına özgü upsert (`INSERT ... ON CONFLICT DO UPDATE`) kullanır; varsayılan olarak XA/2PC sunmaz. PK üzerinden idempotent yazım (`insert.mode=upsert`, `delete.enabled=true`) zorunludur.
  * **StarRocks:** Bağımsız `StarRocks Flink Connector` (SQL/DataStream: StarRocks `2.4+`, Connector `1.2.4+`; `sink.label-prefix` için `1.2.8+`), Transaction Stream Load üzerinden **`sink.semantic = exactly-once`** sunar. Buna karşılık **Flink CDC StarRocks YAML Pipeline Sink** ve **`StarRocks Kafka Connector` (`1.0.6`)** Primary Key tablosu üzerinden idempotent güvenceli **At-Least-Once** modeliyle çalışır.
* **Primary Key Güncellemesi (`UPDATE users SET id = 200 WHERE id = 100`):** Debezium PostgreSQL Connector, PK değişikliğini tek bir `UPDATE` olayı olarak değil; eski anahtarla `DELETE`, eski anahtar için tombstone ve yeni anahtarla `CREATE` olayları olarak üretir. Eski ve yeni anahtarlar farklı Kafka partition'larına yönlendirilebileceğinden bu olayların farklı tüketiciler tarafından farklı zamanlarda işlenmesi mümkündür. Bu nedenle yalnızca Sink paralelliğini `1`'e düşürmek tek başına sıralama garantisi sağlamaz. Hedef tabloda ikincil unique constraint bulunuyorsa yeni kaydın eski kayıt silinmeden uygulanması `Unique Constraint Violation` hatasına neden olabilir. PK değişiklikleri için transaction sınırlarını dikkate alan veya açık sıralama/idempotency mantığı kullanan bir hedef yazım stratejisi tasarlanmalıdır.

---

## 4. Oracle'dan PostgreSQL'e Geçiş (Migration & Cutover)

### 4.1. Oracle Log Okuma Adaptörleri

Debezium `3.7.1.Final` Oracle Connector **LogMiner**, **XStream** ve **OpenLogReplicator (OLR)** seçeneklerini destekler ve test matrisinde Oracle `19c–26ai` bulunur. Flink CDC `3.7.0` ise gömülü `Debezium 1.9.8.Final` üzerinden **LogMiner ve XStream** yapılandırmalarını sunar (yerleşik OLR Pipeline desteği yoktur). Flink CDC `3.7.0` Oracle uyumluluk tablosunda Oracle `11, 12, 19 ve 21` listelenmektedir; Oracle `26ai` ve `Oracle Database Free` bu listede belirtilmediğinden desteklenen sürümler olarak kabul edilmemeli ve başlatma, LogMiner uyumu, yetki ile veri tipi eşlemeleri POC ile test edilmelidir.

| Adaptör | Çalışma Mekanizması ve Olgunluk | Lisans ve Yetki Gerçekleri | Oracle Üzerindeki Operasyonel Etki |
|---|---|---|---|
| **LogMiner** | `DBMS_LOGMNR` ve `V$LOGMNR_CONTENTS` üzerinden JDBC ile redo/archive log okur. Varsayılan adaptördür. | Oracle'ın yerleşik özelliğidir; sürüm, edition ve DBA yetkileri kurumsal Oracle sözleşmesine göre teyit edilmelidir. | Oracle sunucusunda yüksek CPU, PGA belleği ve log I/O tüketir. |
| **XStream** | Oracle XStream Out OCI API'si üzerinden akış sağlar. | **Oracle GoldenGate lisansı** ve sunucu tarafında Outbound Server kurulumu gerektirir. | Bazı ortamlarda log mining yükünü azaltabilir; ancak her ortamda LogMiner'dan düşük CPU/I/O tüketeceği garanti edilemez. |
| **OpenLogReplicator** | Redo/archive logları dosya sisteminden/ASM'den doğrudan okuyan harici C++ daemon'ıdır (AGPLv3). | Debezium entegrasyonu **`incubating`** olarak işaretlenmiştir; LogMiner/XStream ile aynı üretim olgunluğunda kabul edilmemelidir. | DB içi SQL sorgu yükünü kaldırır; ancak OS/ASM dosya erişimi, ayrı daemon yönetimi ve kurtarma POC'si gerektirir. |

**Debezium LogMiner Stratejileri (`log.mining.strategy`):**
* **`online_catalog` (Varsayılan):** Canlı data dictionary kullanır ve daha hızlıdır; migration süresince DDL Freeze uygulanması önerilir.
* **`redo_log_catalog` (Deprecated):** Dictionary bilgisini redo loga yazarak archive log hacmini artırır; gelecek majör Debezium sürümünde kaldırılacaktır (`3.7.1.Final`'de hâlâ mevcuttur).
* **`hybrid`:** Şema değişikliklerini takip eder; ancak **`lob.enabled=true` ile birlikte desteklenmez (connector başlamaz)**. LOB streaming gerekiyorsa `online_catalog` veya `redo_log_catalog` seçilmelidir.

### 4.2. Şema Hazırlığı, Tutarlı Başlangıç ve Veri Tipi Tuzakları

CDC araçları indeksleri, Foreign Key'leri, Check Constraint'leri, View'ları, Sequence'ları ve PL/SQL nesnelerini taşımaz; şema iskeleti **`ora2pg`** ile hazırlanmalıdır.

* **Snapshot + CDC Başlangıç Noktası Eşleştirmesi:** İki ayrı araç kullanılacaksa (`ora2pg` bulk export + CDC delta), *"önce export al, sonra CDC başlat"* sırası veri kaybı veya tekrarına yol açar. Export tutarlı bir Oracle SCN'inden alınmalı, kullanılacak CDC connector'ının o dış SCN'den başlayabildiği doğrulanmalı, export boyunca archive logların silinmemesi sağlanmalı ve sonunda PK/hash mutabakatı yapılmalıdır; aksi durumda connector-managed snapshot tercih edilmelidir.
* **NULL Byte (`0x00` / `CHR(0)`):** PostgreSQL metin tipleri `0x00` kabul etmez; kaynak veride varsa hedefe yazmadan önce temizlenmelidir.
* **`VARCHAR2(N BYTE)` vs. PostgreSQL `VARCHAR(N)`:** Bu iki tip aynı uzunluk semantiğine sahip değildir. Oracle BYTE semantiğinde sınır kaynak karakter setindeki bayt sayısına göre uygulanırken, PostgreSQL `VARCHAR(N)` karakter sayısını sınırlar. Özellikle `TR8MSWIN1254`/`WE8ISO8859P9 → UTF8` geçişinde hedef sütun uzunluğu gerçek veri profili ve karakter seti dikkate alınarak belirlenmeli; byte sınırının korunması gerekiyorsa PostgreSQL'de `octet_length()` tabanlı `CHECK` constraint uygulanmalıdır.
* **Oracle `DATE` ve `NUMBER`:** Oracle `DATE` saat içerdiğinden PostgreSQL'de `TIMESTAMP(0)` yapılmalı; `NUMBER(p,0)` ($p \ge 19$) ve hassasiyetsiz `NUMBER` alanlarında yuvarlama/taşma kontrolü yapılmalıdır *(Flink CDC `3.7.0`, `FLINK-39832` ile `NUMBER(p,0)` $p \ge 19$ eşlemesini düzeltmiştir)*.

### 4.3. Oracle Üretim Riskleri ve Cutover Protokolü

1. **`SUPPLEMENTAL LOGGING` & `ORA-01291`:** Supplemental logging redo/archive log üretimini artırır; RMAN disk alanı ve retention süresi snapshot + kesinti süresini karşılamazsa DB kilitlenebilir (`ORA-00257`) veya LogMiner SCN bulamayıp kırılır (`ORA-01291`).
2. **Uzun Transaction'lar ve OOM:** Commit edilmemiş büyük batch'ler varsayılan `memory` buffer'da JVM OOM yaratabilir. Debezium Oracle'da `log.mining.buffer.type` ile disk/off-heap seçenekleri (`infinispan_embedded`, `infinispan_remote`, `ehcache`) kullanılmalıdır. Flink CDC'de `debezium.log.mining.buffer.type` pass-through ayarlarının gömülü `1.9.8.Final` ile uyumu ayrıca test edilmelidir.
3. **PostgreSQL Hedef Yazımı:** `reWriteBatchedInserts=true` batch `INSERT` maliyetini düşürebilir (`ON CONFLICT DO UPDATE` etkisi ölçülmelidir). FK hatalarını önlemek için **`session_replication_role = 'replica'`** kullanılabilir; bu ayar varsayılan trigger/rule davranışlarını kapatır ve **`superuser` veya PostgreSQL `15+` `GRANT SET ON PARAMETER session_replication_role`** yetkisi gerektirir.
4. **Cutover Adımları:** DDL Freeze → Uygulama yazmalarının durdurulması, açık Oracle transaction'larının kapanması ve kaynak SCN/hedef mutabakatı → **`setval()`** ile tüm PostgreSQL Sequence'larının güncellenmesi (dolu hedefte `setval(seq, max_deger, true)`, boş hedefte başlangıç değeri için `false`; PostgreSQL `19` native sequence replication Oracle'dan çalışmaz) → `CREATE INDEX CONCURRENTLY` ve `NOT VALID` + `VALIDATE CONSTRAINT` ile indeks/FK aktivasyonu → Trigger'ların açılması ve doğrulama.
5. **İleriye Dönük CDC Hazırlığı:** Hedef PostgreSQL sonradan CDC kaynağı olacaksa, **PostgreSQL `18` ve öncesinde** `wal_level = logical` restart gerektirdiği için kurulumda ayarlanmalıdır. **PostgreSQL `19+`** sürümünde `wal_level = replica` iken ilk logical replication slot açıldığında `effective_wal_level` dinamik olarak `logical` seviyesine yükselebilir.

---

## 5. PostgreSQL'den StarRocks'a Sürekli CDC (OLTP ve DWH İş Yükleri)

### 5.1. PostgreSQL Logical Replication Bileşenleri ve İş Yükü Farkları

PostgreSQL CDC birlikte çalışan dört bileşenden oluşur: **WAL / Logical Decoding**, **`pgoutput`** (yerleşik output plugin), **Publication** (yayınlanacak tablolar ve `INSERT`/`UPDATE`/`DELETE`/`TRUNCATE` işlemleri), **Replication Slot ve LSN** (tüketici konumunu izleyip gereken WAL kayıtlarını korur).

* **Publication Yönetimi:** `FOR ALL TABLES` yerine kontrollü tablo listesi kullanılacaksa tablo ekleme/çıkarma operasyonları süreçleşmelidir. Ayrıca Debezium otomatik publication oluşturduğunda `skipped.operations` filtresi connector katmanında uygulanır; publication yine de tüm işlem tiplerini WAL üzerinden yayınlamaya devam edebilir.
* **OLTP vs. DWH:** OLTP saniyede çok sayıda küçük commit üretirken, DWH ETL işleri tek transaction'da milyonlarca satırı değiştirebilir. PostgreSQL `14+` streaming decoding desteğiyle büyük transaction'lar commit öncesi parçalı aktarılabilir (connector yapılandırmasına bağlıdır); ancak dev DWH transaction'ları bellek kuyruğu, checkpoint süresi ve StarRocks yazımında ani yük patlamaları yaratır.

### 5.2. PostgreSQL Üretim Riskleri

1. **`restart_lsn` vs. `confirmed_flush_lsn` ve WAL Bloat / Slot Invalidation:**
   Slotun diskte tuttuğu en eski WAL konumu **`restart_lsn`** ile izlenir; **`confirmed_flush_lsn`** ise tüketicinin onayladığı son LSN'dir. WAL saklama açısından temel gösterge `restart_lsn`dir. Disk dolmasını önlemek için PostgreSQL `13+`'ta **`max_slot_wal_keep_size`** ve PostgreSQL `18+`'ta pasif slotlar için **`idle_replication_slot_timeout`** ayarlanmalıdır. `max_slot_wal_keep_size` sınırı nedeniyle gerekli WAL kayıtları silinirse slot kullanılamaz hale gelebilir; `idle_replication_slot_timeout` ise belirlenen süre boyunca kullanılmayan slotu checkpoint sırasında geçersizleştirebilir. Bu durumlarda `pg_replication_slots.wal_status` (`lost`) ve `invalidation_reason` (`wal_removed`, `idle_timeout` vb.) alanları kontrol edilmeli; kayıp WAL veya gerekli eski satır bilgileri geri getirilemiyorsa yeniden snapshot ya da kontrollü backfill planlanmalıdır.
2. **Düşük Trafikli Tablolarda Heartbeat:** İzlenmeyen tablo/veritabanları WAL üretirken izlenen tablolar sessiz kalırsa `restart_lsn` ilerlemez. Debezium'da `heartbeat.interval.ms` + `heartbeat.action.query` (yardımcı tabloya periyodik yazma) kullanılmalıdır. Flink CDC `3.7` PostgreSQL Pipeline Connector'da `heartbeat.interval` (varsayılan `30s`) bulunur ve son kullanılabilir WAL offset'ini izleyen heartbeat event'i üretir; bu, SQL çalıştıran `heartbeat.action.query` ile aynı değildir. PostgreSQL Pipeline Connector `debezium.*` prefix'iyle Debezium özelliklerini Embedded Engine'e aktarabilir; ancak `debezium.heartbeat.action.query` gibi kaynak veritabanında SQL çalıştıran ayarların Flink CDC Pipeline üzerindeki kullanımı connector sürümüyle birlikte ayrıca doğrulanmalıdır (`scan.lsn-commit.checkpoints-num-delay` ile birlikte `pg_replication_slots` izlenmelidir).
3. **Autovacuum Engellenmesi (`xmin` vs. `catalog_xmin`):** **`xmin`** slotun **kullanıcı tablolarındaki** eski tuple'ları korumak için tuttuğu en eski transaction ID'dir; geride kalması `VACUUM` işlemini engelleyerek özellikle OLTP kullanıcı tablolarında bloat oluşturur. **`catalog_xmin`** ise **sistem katalogları** içindir; geride kalması sistem kataloglarında birikmeye yol açar.
4. **`REPLICA IDENTITY` ve `TOAST`:** PK olmayan tablolarda `REPLICA IDENTITY DEFAULT` eski anahtar vermez (`REPLICA IDENTITY USING INDEX` veya `FULL` gerekir). Güncellenmeyen TOAST sütunları (`TEXT`, `JSONB`, `BYTEA`) WAL'da placeholder (`unavailable.value.placeholder`) olarak gelebilir; Sink gerçek veri gibi yazarsa mevcut veri ezilir. `REPLICA IDENTITY FULL` yalnızca `before` görüntüsünü genişletir, değişmeyen TOAST verisinin yeni görüntüde gelmesini garanti etmez. Debezium'da `ReselectColumnsPostProcessor` (`reselect`) veya Sink partial update desteği kullanılmalıdır (`reselect.cache.enabled` Flink CDC'de geçerli değildir).
5. **Partition'lı Tablolar (`DROP`/`DETACH PARTITION`) vs. `TRUNCATE`:**
   * **Partition kimliği:** Değişikliklerin alt partition adı yerine üst/parent tablo kimliğiyle yayımlanması ve hedefte tek tabloya yönlendirilmesi isteniyorsa Publication'da **`publish_via_partition_root = true`** ayarlanmalıdır. Bu tercih, kaynak ve hedef tablo eşleştirmesiyle birlikte test edilmelidir *(ayrıca `publish_via_partition_root = true` iken doğrudan alt partition üzerinde çalıştırılan `TRUNCATE` işlemlerinin yayımlanmadığı dikkate alınmalıdır)*.
   * **`DROP PARTITION` / `DETACH PARTITION`:** WAL'da satır bazlı `DELETE` üretmez; StarRocks'ta yetim veri kalmaması için harici temizlik orkestrasyonu zorunludur.
   * **`TRUNCATE`:**
     * **Flink CDC `3.7` StarRocks Pipeline Sink** `TruncateTableEvent` uygulamasını destekler; **ancak** YAML Pipeline'ın varsayılan **`schema.change.behavior: lenient` modu `TruncateTableEvent` ve `DropTableEvent` olaylarını varsayılan olarak göndermez**. `TRUNCATE` gerekiyorsa `evolve` kullanılmalı; ancak otomatikleştirilen `evolve` modunda `DROP COLUMN`, `DROP TABLE` ve tip daraltma gibi veri kaybı riski taşıyan işlemlerin koşulsuz uygulanmaması için **`include.schema.changes` ve `exclude.schema.changes`** ile izin verilen event türleri açıkça sınırlandırılmalıdır.
     * **Debezium:** Debezium PostgreSQL Connector'da **`skipped.operations` varsayılanı `t`dir (truncate olaylarını varsayılan olarak atlar)**; `TRUNCATE` yayımı için `skipped.operations=none` gerekir. `StarRocks Kafka Connector` (`1.0.6`) `op: "t"` olayını DDL olarak çalıştırmaz. **`Debezium 3.7 JDBC Sink`** ise StarRocks diyalekti ve `truncate.enabled` (varsayılan `false`) sunar; ancak `truncate.enabled=true` olması kaynağın olayı ürettiği anlamına gelmediğinden, `skipped.operations=none` → Kafka → JDBC Sink akışı uçtan uca test edilmelidir.
6. **Standby ve Failover (`synced = true`):** PG `15` ve öncesinde slot yalnızca Primary'de açılır; PG `16+` standby decoding destekler. PG `17–19` failover slot senkronizasyonunda (`failover = true`, standby'da `sync_replication_slots = true` ve `hot_standby_feedback = on`, primary'de `synchronized_standby_slots`), failover öncesi standby'da **`pg_replication_slots.synced = true`** olduğu doğrulanmalı (PG `19`'da `invalidation_reason` ve `slotsync_skip_reason` izlenmeli; gerektiğinde `pg_sync_replication_slots()` kullanılmalı) ve failover sonrasında tüketici yeni Primary'ye yönlendirilmelidir.

### 5.3. StarRocks Hedef Yazım Mekanizması ve Üretim Riskleri

* **Primary Key Modeli, PK Güncelleme Maliyeti ve Stream Load:** Primary Index sorgu anındaki merge maliyetini kaldırır; ancak yükleme anında indeks erişimi, delete bitmap güncellemesi ve compaction maliyetleri sürer. Sık PK güncellemeleri (`DELETE + INSERT`) delete bitmap ve compaction yükünü artırır; **`enable_persistent_index = true`** ile indeks SSD/NVMe diske taşırıldığında RAM kullanımı azalsa da disk I/O gecikmesi ölçülmelidir. `StarRocks Kafka Connector` (`1.0.6`) ve Flink StarRocks connector'ları HTTP **Stream Load** (`__op`: `0=UPSERT`, `1=DELETE`) üzerinden yazar. Debezium + `StarRocks Kafka Connector` zincirinde `AddOpFieldForDebeziumRecord` + `ExtractNewRecordState` SMT sırası ve Tombstone (`value = null`) yönetimi doğru yapılandırılmalıdır *(ayrıca Debezium `3.7` Connect worker'larının `Java 17+` gerektirmesi nedeniyle `StarRocks Kafka Connector 1.0.6`'nın aynı Java 17/21 + Kafka Connect `4.3.1` worker'ında çalıştığı POC ile doğrulanmalıdır)*.
* **Tablet Version Patlaması (`Too many versions`):** Aşırı kısa flush aralıklarıyla paralel micro-batch yükleme BE/CN compaction kuyruğunu doldurur ve yazmaları reddeder. Flush aralığı, batch boyutu, paralellik ve tablet sayısı yük testleriyle dengelenmelidir (`5–15s` veya `32–128 MB` gibi değerler yalnızca test başlangıç örnekleridir). Kritik büyük tabloların DDL'leri doğru `DISTRIBUTED BY HASH`, bucket sayısı ve partition stratejisiyle önceden oluşturulmalıdır.

---

## 6. Şema Evrimi, Çapraz Mimari Konular ve Gözlemlenebilirlik

### 6.1. DDL ve DML Koordinasyonu (Schema Evolution)
PostgreSQL `pgoutput` DDL SQL cümleleri yayınlamaz; değişiklik sonrası DML öncesinde **`Relation` mesajları** gönderir:
* **Debezium:** `Relation` mesajlarıyla şema metadata'sını ve (varsa) Schema Registry'yi günceller; ancak **`StarRocks Kafka Connector` (`1.0.6`) otomatik şema evrimini desteklemediği için** hedef DDL değişikliği ile Kafka tüketimi arasında sıralama/uyum koordinasyonu gerekir.
* **Flink CDC `3.7`:** PostgreSQL Pipeline Connector'ında `schema-change.enabled: true` (varsayılan `false`, `@Experimental`) açıldığında `Relation` mesajlarından sütun ekleme/silme/yeniden adlandırma/tip değişimi çıkarılıp `schema.change.behavior` ve `include.schema.changes` / `exclude.schema.changes` kurallarıyla veri akışıyla koordine biçimde StarRocks'a uygulanabilir. Kırıcı DDL'lerde manuel `ALTER TABLE` veya backfill gerekir.

### 6.2. Poison Pill, Re-Snapshot ve Çapraz Operasyonel Gereksinimler

* **Hata İzolasyonu (DLQ):** Kafka Connect DLQ (`errors.tolerance=all`) dönüşüm/SMT hatalarını ayırır; ancak **`StarRocks Kafka Connector` (`1.0.6`) load hatalarını DLQ'ya yönlendirmez** (`Debezium 3.7 JDBC Sink`'te retry ve DLQ mevcuttur). Flink CDC'de işlenmeyen hatalar job'ı restart döngüsüne sokar; domain bazlı job izolasyonu veya DataStream `SideOutput` ile karantina tasarlanmalıdır.
* **Tekil Tablo Re-Snapshot:** Debezium Signal Table / Kafka Signal Channel (`execute-snapshot`) ile diğer tabloları kesmeden tek tablo yenilenir. Flink CDC Pipeline API'de yerleşik sinyal eşdeğeri yoktur; izole job veya state düzenlemesi gerekir.
* **Transaction Sınırlarının Korunması:** Çok tablolu veya çok satırlı bir transaction Kafka partition'larına veya paralel Flink task'larına dağıldığında hedefte atomik (tek seferde görünür) uygulanması garanti edilmez; raporlama tutarlılığı açısından ara anlık tutarsızlık penceresi kabul edilmeli veya uygulama katmanı idempotent/zaman damgalı okumalıdır.
* **Kafka Topic Partition Tasarımı:** PK bazlı sıralama gereksinimi ile throughput/tüketici paralelliği dengelenmelidir; compaction etkinleştirilmiş topic'lerde tombstone saklama (`delete.retention.ms`) Sink tüketim gecikmesinden kısa tutulmamalıdır.
* **Veri Mutabakatı (Reconciliation):** İlk yükleme sonrasında ve düzenli aralıklarla yalnızca satır sayısı değil; PK aralıkları, sütun bazlı hash/checksum ve finansal/iş kuralı toplamları kaynak ile StarRocks/PostgreSQL arasında karşılaştırılmalıdır.
* **Güvenlik:** Oracle ve PostgreSQL CDC kullanıcıları en az yetki ilkesiyle (`REPLICATION`, kısıtlı `SELECT` veya minimum LogMiner/XStream rolleri) açılmalı; JDBC/Kafka/Stream Load trafiğinde TLS, secret vault entegrasyonu ve Kafka SASL/ACL yetkilendirmesi uygulanmalıdır.
* **Kapasite Planlaması:** Günlük WAL üretim hızı + kesinti retention bütçesi, Kafka broker disk/retention kapasitesi, Flink TaskManager RocksDB + S3/MinIO checkpoint büyümesi ve StarRocks BE/CN disk ile compaction headroom'u birlikte boyutlandırılmalıdır.

### 6.3. Kritik Üretim Metrikleri

| İzleme Alanı | Debezium / Kafka Connect | Apache Flink CDC |
|---|---|---|
| **Kaynak Gecikmesi** | Oracle/PG JMX lag metrikleri (`MilliSecondsBehindSource`) | `currentFetchEventTimeLag`, `currentEmitEventTimeLag` |
| **PostgreSQL Slot** | `pg_replication_slots`: `restart_lsn`, `confirmed_flush_lsn`, `xmin`, `catalog_xmin`, `active`, `wal_status`, `safe_wal_size`, `invalidation_reason`, `synced` | Aynı PostgreSQL sistem görünümü metrikleri ve source offset ilerlemesi |
| **Bellek / Kuyruk / State** | **Oracle:** `NumberOfEventsInBuffer`, `NumberOfActiveTransactions`, `NumberOfCommittedTransactions`, JVM Heap.<br>**PostgreSQL:** `QueueTotalCapacity`, `QueueRemainingCapacity`, `CurrentQueueSizeInBytes`, `MaxQueueSizeInBytes` | TaskManager JVM/Managed Memory, RocksDB state/compaction metrikleri |
| **Akış Sağlığı** | Connector/Task `FAILED`, Consumer Group Lag, DLQ sayısı | `lastCheckpointDuration`, failed checkpoint, `backPressuredTimeMsPerSecond`, restart sayısı |
| **StarRocks Hedefi** | Stream Load HTTP hataları, BE `compaction_score`, tablet version sayıları (`Too many versions`) | Aynı StarRocks metrikleri (eşikler donanım ve tablet sayısına göre belirlenir) |

---

## 7. Karşılaştırma Matrisi, POC Planı ve Mimari Karar Rehberi

### 7.1. Karşılaştırma Matrisi

| Kriter | Apache Flink CDC `3.7.0` | Debezium `3.7.1.Final` + Kafka |
|---|---|---|
| **Bileşen Yükü** | Flink kümesi + Checkpoint Storage (S3/MinIO/HDFS) | Kafka Broker (KRaft) + Kafka Connect + (opsiyonel) Schema Registry |
| **PG `18/19` Uyumu** | Pipeline Source mevcut; `postgres-cdc` tablosu `9.6–14` listelediğinden `18/19` POC gerektirir | Resmi matris PG `14–18`'i listeler; PG `19` desteği varsayılmamalı ve POC ile test edilmelidir |
| **İlk Yükleme** | Yerleşik paralel incremental snapshot (`postgres-cdc` split/watermark/checkpoint state) | `snapshot.max.threads` (Technology Preview) paralel initial snapshot + Signal-based Incremental Snapshot |
| **DWH Burst & İzolasyon** | Backpressure kaynağı durdurabilir; uzun kesintide WAL birikir ve checkpoint timeout riski doğar | Kafka sağlıklı ve yeterli kapasitede olduğu sürece kaynak ve hedef hızlarını izole eder |
| **Teslimat Semantiği** | İç state checkpoint tutarlı; bağımsız StarRocks Flink Connector `exactly-once` destekler (Pipeline Sink PK idempotent at-least-once) | Varsayılan At-Least-Once; `exactly.once.source.support` ile `Source → Kafka` atomik olabilir, Sink idempotency gerekir |
| **In-Stream Dönüşüm** | Flink SQL/DataStream ile stateful JOIN, filtreleme ve aggregation | SMT'ler kayıt bazlıdır; karmaşık işlemler ek Kafka Streams/Flink gerektirir |
| **Hata İzolasyonu / DLQ** | Job restart; domain bazlı job izolasyonu veya DataStream `SideOutput` gerekir | Connect DLQ dönüşüm hatalarını ayırır; `StarRocks Kafka Connector 1.0.6`'da load-error DLQ eksiktir (`3.7` JDBC Sink'te mevcuttur) |
| **Tekil Re-Snapshot** | Yerleşik sinyal komutu yok; izole job/state yaklaşımı gerekir | Signal Table veya Kafka Signal Channel üzerinden desteklenir |
| **Fan-Out** | Ek job'lar yeni slot açar; tek job'da çoklu sink backpressure paylaşır | 1 kez DB okuma ile N consumer grubuna doğal dağıtım |
| **PG Şema Evrimi & TRUNCATE** | `schema-change.enabled: true` (`@Experimental`) ile sütun değişimlerini aktarabilir (`lenient` mod `TRUNCATE`/`DROP` atlar; `evolve` için `include/exclude.schema.changes` önerilir) | `Relation` ile metadata günceller; PG `skipped.operations` varsayılanı `t`dir; `StarRocks Kafka 1.0.6` otomatik DDL/TRUNCATE uygulamaz (`3.7` JDBC Sink `truncate.enabled` içerir) |
| **Oracle Log Okuma** | Gömülü `1.9.8.Final` üzerinden LogMiner/XStream; uyumluluk tablosu Oracle `11, 12, 19, 21` listeler (`26ai`/Free POC gerektirir) | Oracle `19c–26ai` üzerinde LogMiner (`online_catalog`/`hybrid`/deprecated `redo_log_catalog`), XStream ve `incubating` OLR |
| **Oracle → PostgreSQL** | YAML Pipeline'da PG/JDBC Sink yoktur; Flink SQL/DataStream + JDBC Sink ile kurulur | Debezium Oracle Source + JDBC Sink ile doğrudan kurulur |

### 7.2. Üretime Geçiş Öncesi Doğrulama Planı (POC Kabul Kriterleri)

| Test Alanı | Uygulanacak Senaryo | Kabul Ölçütü / Kanıt |
|---|---|---|
| **İlk Yükleme & Tutarlılık** | PK, composite PK, UUID ve PK'siz büyük tablolar; snapshot sırasında INSERT/UPDATE/DELETE ve PK güncellemesi | Kaynak CPU/I/O, süre, bellek; kayıp/çift kayıt olmaması ve PK/hash mutabakatı |
| **Kaynak / Hedef Kesintisi** | DB/worker/TaskManager restart; hedefin kontrollü süre kapatılması / yavaşlatılması | Toparlanma süresi; Debezium Kafka lag/disk vs. Flink backpressure/checkpoint; `restart_lsn` limitinin aşılmaması |
| **Büyük Transaction (DWH)** | Temsili milyon satırlık ETL transaction'ı ve uzun açık Oracle batch | Buffer/heap, checkpoint süresi, StarRocks yazım/compaction kararlılığı |
| **Veri Semantiği & DDL** | `NULL`, `NUMBER`, TZ, JSONB, TOAST/LOB, `CHR(0)`, `VARCHAR2(N BYTE)` + `octet_length()`; `ADD/DROP/RENAME/TYPE`, `TRUNCATE`, `DROP PARTITION` | Alan bazlı karşılaştırma; placeholder kalmaması; `lenient`/`evolve` ve harici temizlik doğrulaması |
| **HA / Failover & Güvenlik** | PG primary failover (`synced = true`), Kafka/Flink düğüm kaybı, TLS/ACL/en az yetki | Slot/offset kurtarma, yeni Primary'ye yönlendirme, RPO/RTO ve yetki doğrulaması |

### 7.3. Canlı Operasyon Runbook Başlıkları

1. **PostgreSQL Slot/WAL Alarmı:** `restart_lsn` geriliği, `pg_wal` doluluğu, `safe_wal_size`, `wal_status`, `invalidation_reason`, `xmin` ve `catalog_xmin`.
2. **Oracle Archive Log Alarmı:** Archive destination doluluğu, en eski gerekli SCN ve RMAN retention uyumu.
3. **Platform Alarmları:** Kafka disk/ISR/under-replicated partition/lag/DLQ; Flink checkpoint süresi/hataları/backpressure/Storage; StarRocks Stream Load hata oranı/compaction score/tablet version/Primary Index kullanımı.
4. **Kurtarma ve Rollback:** Slot invalidation, `ORA-01291`, retention aşımı veya schema drift sonrası backfill adımları; Oracle → PostgreSQL cutover sonrası geri dönüş gerekirse PostgreSQL'de oluşan yeni yazımların Oracle'a geri taşınma planı.

### 7.4. Mimari Karar Özeti

#### 1. Oracle → PostgreSQL Tek Seferlik Geçiş
Şema, indeks, constraint ve sequence tanımları **`ora2pg`** ile hazırlanmalıdır. Mevcut Kafka Connect altyapısı varsa veya Oracle `26ai` / XStream / OLR esnekliği gerekiyorsa **Debezium `3.7.1.Final` + JDBC Sink**; Kafka kurulumu istenmiyorsa ve büyük tabloların paralel/resumable snapshot'ı öncelikliyse **Flink CDC `3.7.0` (SQL/DataStream + JDBC Sink)** değerlendirilmelidir (`ora2pg` + ayrı CDC başlatılacaksa SCN eşleştirmesi zorunludur; cutover'da `lag=0` tek başına yeterli olmayıp açık transaction, `setval()` ve mutabakat doğrulanmalıdır).

#### 2. PostgreSQL (OLTP ve DWH) → StarRocks Sürekli CDC (3 Mimari Seçenek)

| Mimari Seçenek | Güçlü Yönleri | Zayıf Yönleri ve Zorunlu Önlemler |
|---|---|---|
| **A. Debezium + Kafka + StarRocks Sink** *(Kafka Connector `1.0.6` veya Debezium `3.7` JDBC Sink)* | Kaynak okuma ve hedef yazma bağımsız ölçeklenir; Kafka sağlıklı olduğu sürece DWH burst'lerini ve hedef kesintilerini tamponlar; ek slot açmadan fan-out sağlar; Signal-based tekil re-snapshot sunar. | İşletim karmaşıklığı daha yüksektir; `StarRocks Kafka Connector 1.0.6`'da Tombstone/SMT sırası, Java 17+ / Connect `4.3.1` uyumu, harici DDL/`TRUNCATE` yönetimi ve load-error DLQ eksikliği için retry/karantina ayrıca tasarlanmalıdır. |
| **B. Flink CDC Pipeline → StarRocks** | En yalın topolojidir (Kafka gerektirmez); yerleşik paralel snapshot, `schema-change.enabled` + `include/exclude.schema.changes` ile kontrollü şema evrimi ve tek adımda route/transform sunar. | Backpressure doğrudan kaynağa yansır; Pipeline Sink `at-least-once` + PK idempotency temellidir (bağımsız StarRocks Flink Connector `exactly-once` ile karıştırılmamalıdır); domain bazlı job izolasyonu ve `max_slot_wal_keep_size` zorunludur. |
| **C. Debezium + Kafka + Flink + StarRocks** *(Bağımsız StarRocks Flink Connector)* | Kafka'nın kaynak WAL izolasyonu ve fan-out avantajını korurken, Flink ile stateful JOIN/aggregation/dönüşüm ve `StarRocks Flink Connector` üzerinden `exactly-once` yazım sağlar. | Hem Kafka hem Flink kümesi işletildiğinden en yüksek altyapı ve operasyon maliyetine sahiptir; yalnızca hem güçlü arabellek/fan-out hem de karmaşık stateful akış dönüşümü birlikte gerektiğinde tercih edilmelidir. |

**Ortak Zorunluluk:** DWH kaynaklı `DROP PARTITION` / `DETACH PARTITION` işlemleri tüm seçeneklerde StarRocks tarafında harici temizlik orkestrasyonuyla senkronize edilmelidir.

---

## 8. Kaynaklar

1. Apache Flink CDC 3.7.0 Release Announcement: https://flink.apache.org/2026/10/10/apache-flink-cdc-3.7.0-release-announcement/
2. Apache Flink CDC 3.7 Pipeline Connectors Overview: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/overview/
3. Apache Flink CDC 3.7 PostgreSQL Pipeline Connector: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/postgres/
4. Apache Flink CDC 3.7 Oracle Pipeline Connector: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/oracle/
5. Apache Flink CDC 3.7 StarRocks Pipeline Sink: https://nightlies.apache.org/flink/flink-cdc-docs-release-3.7/docs/connectors/pipeline-connectors/starrocks/
6. Debezium 3.7 Release Series & Notes: https://debezium.io/releases/3.7/release-notes.html
7. Debezium 3.7 PostgreSQL Connector Documentation: https://debezium.io/documentation/reference/3.7/connectors/postgresql.html
8. Debezium 3.7 Oracle Connector Documentation: https://debezium.io/documentation/reference/3.7/connectors/oracle.html
9. Debezium 3.7 JDBC Sink Connector Documentation: https://debezium.io/documentation/reference/3.7/connectors/jdbc.html
10. Kafka Connect Source Exactly-Once Support: https://kafka.apache.org/documentation/#connect_exactlyonce
11. PostgreSQL 19 `pg_replication_slots`: https://www.postgresql.org/docs/19/view-pg-replication-slots.html
12. PostgreSQL 19 Replication Configuration & `CREATE PUBLICATION`: https://www.postgresql.org/docs/19/sql-createpublication.html
13. PostgreSQL 19 Logical Replication & Sequence Synchronization: https://www.postgresql.org/docs/19/logical-replication-sequences.html
14. StarRocks Flink Connector Sink Documentation: https://github.com/StarRocks/starrocks-connector-for-apache-flink/blob/main/docs/content/connector-sink.md
15. StarRocks Kafka Connector Documentation: https://docs.starrocks.io/docs/integrations/streaming/kafka/Kafka-connector-starrocks/
