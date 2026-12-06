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
