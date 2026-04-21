# Oracle SQL Çalışma Notları

Oracle SQL Developer ve Oracle Veritabanı üzerine temel komutlar, mimari kavramlar ve performans optimizasyonu notları.

## Veritabanı ve Kullanıcı İşlemleri

### Kullanıcı ve Şema Yönetimi
Oracle’da bir db kurulur. Her bir proje için bir `CREATE_USER` (yeni bir şema) oluşturulur.

```sql
-- Oracle’da db silme (Tüm tabloları beraberinde siler)
DROP user serhat_user CASCADE;

-- Kullanıcı oluşturma
CREATE user serhat identified by sifre123;

-- Şifre güncelleme
ALTER user serhat identified by yeni_sfire;

-- Rol ve Yetkilendirme
Create role developer_role;
GRANT CREATE TABLE, CREATE VIEW TO developer_role;
GRANT developer_role to serhat;

-- Yetki mirası (Inheritance)
GRANT role1 to role2;
```

### Tablo Listeleme
- **Sadece sana ait tablolar:** `Select table_name from user_tables;`
- **Yetkin olan tüm tablolar:** `select table_name from all_tables;`
- **Db deki tüm tablolar:** `select table_name from dba_tables;`

---

## Tablo ve Veri İşlemleri (DML & DDL)

### Tablo Oluşturma ve Güncelleme
```sql
CREATE TABLE ürünleri (
    id NUMBER PRIMARY KEY,
    ad varchar2(100),
    fiyat number(10,2)
);

-- Column güncelleme
ALTER TABLE urunler MODIFY ad varchar2(200);

-- Column ekleme
ALTER TABLE urunler ADD adet NUMBER;

-- Identity Column
GENERATED AS IDENTITY
```

### Veri Manipülasyonu
```sql
-- Kayıt ekleme
INSERT INTO ürünleri (id,ad,fiyat) values (1, 'LA', 45000);

-- Güncelleme
UPDATE urunler SET fiyat = 50000 where id=1;

-- Silme
DELETE from urunler where id=1; 

-- ÖNEMLİ: UPDATE/Delete işlemlerinden sonra COMMIT komutu çalıştırılmalıdır. (PostgreSQL'de bu otomatiktir)
```

### Veri Tipleri (Data Types)
- **CLOB:** Büyük metinler (GB’larca)
- **BLOB:** Dosya/Resim
- **VARCHAR2:** 4000 karakter sınırı

### Kısıtlamalar (Constraints)
- **PK tanımlama:** `ALTER TABLE urunler add constraint pk_urun_id PRIMARY KEY (id);` (Not Null otomatik)
- **FK tanımlama:** `ALTER TABLE siparişler add constraint fk_urun_id FOREIGN KEY (urun_id) REFERENCES ürünleri(id);` (Null olabilir)
- **Not Null ekleme:** `ALTER TABLE calisanlar MODIFY (isim NOT NULL);`

---

## Sorgulama Teknikleri

### Satır Sınırlama ve Sayfalama
```sql
-- İlk 5 satır (LIMIT yerine)
Select * from customers order by customer_id FETCH FIRST 5 ROWS only;

-- Offset kullanımı (İlk 20 satırı atla, sonraki 10 satırı getir)
Select * from ürünleri OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY;
```

### String Fonksiyonları
- `UPPER('metin')`
- `SUBSTR('Istanbul', 1,3)`
- `CONCAT(s1, s2)`

### Join İşlemleri
Birden fazla veriyi tek veri seti haline getirir.
- **INNER JOIN:** Kesişim kümesi
- **LEFT JOIN:** Eşleşme yoksa null döner
```sql
Select u.ad, k.kategori_ad 
from urunler u 
INNER JOIN kategoriler k ON u.kategori_id = k.id;
```
- **Self Join:** Tablonun kendisiyle birleşmesi. (Örn: Çalışan ve yönetici aynı tabloda ise)
  ```sql
  Select e.name as calisan, m.name as Yönetici 
  from employees e 
  left join employees m on e.manager_id = m.id;
  ```
- **Natural Join:** Aynı isimli kolonlar üzerinden otomatik birleşme.

### Union ve Gruplama
- **Union:** İki sorgu sonucunu birleştirir ve mükerrer kayıtları eler. (Sort işlemi maliyetlidir)
- **Union All:** Tüm kayıtları olduğu gibi birleştirir. Daha hızlıdır, eleme yapmaz.
- **Having vs Where:** 
  - `Where`: Satırlar gruplanmadan önce filtreleme yapar.
  - `Having`: `GROUP BY` işleminden sonra gruplar üzerinden işlem yapar.
```sql
SELECT Country, COUNT(CustomerID) AS [Number of Customers]
FROM Customers
GROUP BY Country
HAVING COUNT(CustomerID) > 5
ORDER BY COUNT(CustomerID) DESC;
```

### Window Functions
- **OVER clause:** Tabloyu gruplandırmadan her satır için hesaplama yapar.
- **Rank:** Aynı değerlere aynı sırayı verir, sonraki sırayı atlar.
- **Dense Rank:** Sıralamaya ardışık devam eder.

---

## Mimari ve Performans

### ACID ve MVCC
- **ACID Sağlama:** Redo log (Durability), Undo Segment (Atomicity ve Consistency).
- **Undo Data:** Değişiklikleri geçici alanda tutar, geri alma durumunda veriyi eski haline getirir.
- **MVCC (Multi-Version Concurrency Control):** Hem okuma hem yazma aynı anda yapılabilir. Deadlock önler, yüksek concurrency sağlar. Okuma işlemi Undo Tablespace kullanılarak önceki versiyonda yapılır.

### Transaction Kontrolü
```sql
UPDATE hesaplar SET bakiye = bakiye - 100 WHERE id=1;
SAVEPOINT s1;
UPDATE hesaplar SET bakiye = bakiye + 100 WHERE id=2;

-- Hata varsa
ROLLBACK TO s1; -- veya tamamen ROLLBACK
-- Sorun yoksa
COMMIT;
```

### İndeksleme (Indexing)
`SELECT` hızlanır, `INSERT/UPDATE` yavaşlar (indeks güncellendiği için diskte yer kaplar).
```sql
CREATE INDEX idx_urun_ad ON urunler(ad);
```
- **B-Tree:** Standart (id, email gibi veri çeşitliliği yüksek alanlar için).
- **Bitmap:** Cinsiyet, medeni durum gibi sınırlı seçenekli kolonlar için.
- **Function-Based:** `UPPER(ad)` gibi fonksiyonlar üzerinde tanımlanır.
- **Partition Index:** Çok büyük tablolar için.

### Optimizasyon ve Explain Plan
- **EXPLAIN PLAN:** Sorgunun maliyetini ve izleyeceği yolu gösterir (`SQL TRACE`).
- **DBMS_STATS:** Tablo istatistiklerini günceller.
- **Hints:** Gerektiğinde `/*+ INDEX(t idx_name) */` gibi yönlendirmeler yapılır.
- **Partitioning:** Çok büyük tablolarda veriyi bölerek tarama alanını daraltır.

---

## Görünümler ve Geçici Tablolar

### View ve Materialized View
- **VIEW:** Karmaşık sorguları basitleştirir, veri güvenliği sağlar (ana tablo gizlenir). Veri tutmaz, sorgu anında ana tabloya gider.
- **Materialized View:** Veri diske yazılır, okuma hızı çok yüksektir. Nadir değişen büyük raporlarda kullanılır.
  ```sql
  -- Manuel yenileme
  EXEC DBMS_MYVIEW.REFRESH('MV_ADİ');
  -- ON_COMMIT: Her veri değiştiğinde yenilenir.
  ```

### Common Table Expressions (CTE)
`WITH` ile başlar, geçici sonuç kümesi oluşturur. Karmaşık sorguları okunabilir kılar.
```sql
WITH toplam_satis AS (
    Select urun_id, SUM(miktar) as Miktar from satislar group by urun_id
)
SELECT * from toplam_satis where miktar > 100;
```

---

## PL/SQL: Programlanabilir Nesneler

### Stored Procedures
DB'de saklanan, parametre alabilen ve business logic yürüten bloklardır. `DML` işlemleri için tercih edilir.
```sql
CREATE OR REPLACE PROCEDURE personel_zam_yap(p_id IN NUMBER, p_oran IN NUMBER) IS  
BEGIN
    UPDATE employees SET salary = salary * (1 + p_oran/100) WHERE employess_id = p_id;
    COMMIT;
END;
```

### Functions
Mutlaka bir return değeri döner. SQL içinde doğrudan çağrılabilir.
```sql
CREATE OR REPLACE FUNCTION get_emplooyees_name(p_id IN NUMBER) RETURN VARCHAR2 IS 
    v_name VARCHAR2(100); 
BEGIN
    SELECT first_name into v_name from employees where employee_id = p_id;
    RETURN v_name;
END;
```

### Triggers
Başka bir olay gerçekleştiğinde otomatik çalışır. Loglama/Audit için kullanılır.
```sql
CREATE OR REPLACE TRIGGER trg_maas_log 
BEFORE UPDATE ON employees FOR EACH ROW
BEGIN
    INSERT INTO maas_gecmisi(emp_id, eski_maas) values (:OLD.employee_id, :OLD.salary);
END;
```

---

## Gelişmiş Özellikler

### JSON Desteği
- `IS JSON` check constraint (BLOB veya VARCHAR2).
- Oracle 21c ile yerel `JSON` veri türü.
- **JSONB:** Binary format, daha az yer kaplar ve daha hızlıdır.

### Partitioning (Bölümleme)
Büyük tabloları fiziksel olarak parçalara böler (Performans ve bakım kolaylığı).
- **Range Partitioning:** (Örn: Tarih bazlı)
```sql
CREATE TABLE satislar (id NUMBER, tarih DATE) 
PARTITION BY RANGE (tarih) (
    PARTITION p2025 values less than (TO_DATE('01-01-2026', 'DD-MM-YYYY')), 
    PARTITION p2026 values less than (MAXVALUE)
);
```

### Full Text Search
`LIKE` operatörüne göre daha hızlıdır, anahtar kelime araması yapar. `CONTAINS` ile kullanılır.

---

## Tasarım Senaryoları ve Çözümler

### Performans Sorunları (Milyonluk Tablo)
- **Partitioning:** Sipariş tarihine göre interval partitioning. Eski veriler farklı tablespace'e taşınabilir.
- **Indexing:** Local partitioned index kullanımı.
- **Sıkıştırma:** Eski bölümler `read only` yapılarak sıkıştırılabilir.

### Concurrency ve Deadlock
- İşlemlerin sıralı yapılması sağlanır.
- `Lock table` yerine iyileştirilmiş index tasarımı ve kısa süreli transaction yönetimi tercih edilir.

### Microservice Tutarlılığı
- **Saga Pattern** veya **Oracle GoldenGate** ile verilerin merkezi bir Reporting DB'de birleştirilmesi sağlanır.
