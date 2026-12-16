# Akademik360 – Üniversite Akademik Yönetim ve Analiz Sistemi

## Proje Hakkında

Akademik360, üniversitelerdeki akademik süreçlerin yönetilmesini ve analiz edilmesini sağlayan MySQL ve Flask tabanlı bir web uygulamasıdır.

Proje kapsamında öğrenci, akademisyen ve yönetici rollerine göre farklı işlemler gerçekleştirilebilmektedir. Sistem; ders kayıtları, sınav notları, devamsızlık bilgileri, akademik başarı takibi ve yönetim işlemlerini tek bir platform üzerinden sunmayı amaçlamaktadır.

## Kullanılan Teknolojiler

- **Backend:** Python, Flask
- **Veritabanı:** MySQL 8.0
- **Frontend:** HTML5, CSS3, JavaScript, Bootstrap 5
- **Veritabanı Yönetimi:** MySQL Workbench
- **Veritabanı Bağlantısı:** mysql-connector-python
- **Güvenlik:** Flask-WTF CSRF koruması, Werkzeug parola hashleme, Flask session yönetimi

## Kullanıcı Rolleri

### Öğrenci
- Kişisel akademik bilgilerini görüntüleme
- Ders kayıt işlemlerini gerçekleştirme
- Kayıtlı derslerini görüntüleme ve iptal etme
- Sınav notlarını görüntüleme
- Devamsızlık bilgilerini takip etme
- GANO ve akademik istatistiklerini görüntüleme

### Akademisyen
- Kendisine atanmış dersleri görüntüleme
- Derslerine kayıtlı öğrencileri görüntüleme
- Sınav notu girme ve güncelleme
- Ders ve öğrenci bilgilerini takip etme

### Yönetici
- Kullanıcı oluşturma ve hesap durumlarını yönetme
- Öğrenci ve akademisyen profillerini yönetme
- Ders ve ders açılışlarını yönetme
- Dönem bilgilerini takip etme
- Akademik başarı raporlarını görüntüleme

## Veritabanı Özellikleri

Projenin veritabanı MySQL 8.0 kullanılarak tasarlanmıştır.

Veritabanında toplam **13 temel tablo** bulunmaktadır:

1. Roller
2. Kullanicilar
3. Fakulteler
4. Bolumler
5. Ogrenciler
6. Akademisyenler
7. Dersler
8. Donemler
9. DersAcilislari
10. DersKayitlari
11. Sinavlar
12. Notlar
13. Devamsizliklar

## Gerçekleştirilen Veritabanı Çalışmaları

- İlişkisel veritabanı ve EER model tasarımı
- Primary Key ve Foreign Key kullanımı
- UNIQUE ve NOT NULL kısıtlamaları
- 8 adet CHECK constraint
- Veri bütünlüğünü sağlayan 4 adet trigger
- Sorgu performansını destekleyen indeksler
- EXPLAIN ile sorgu planı incelemesi
- 6 adet VIEW
- 2 adet Stored Procedure
- 2 adet User Defined Function
- Kullanıcı rolleri ve yetkilendirme çalışmaları
- E-posta bilgilerinin maskelenmesini sağlayan görünüm

## Normalizasyon ve Veri Bütünlüğü

Veritabanı tasarımında veri tekrarını azaltmak, tutarlılığı sağlamak ve ilişkisel yapıyı korumak amacıyla normalizasyon ilkeleri dikkate alınmıştır.

- Tablolar, temsil ettikleri varlıklara göre ayrıştırılmıştır.
- Tablolar arasında Primary Key ve Foreign Key ilişkileri kurulmuştur.
- Tekrarlı veri girişini önlemek için UNIQUE kısıtlamaları kullanılmıştır.
- Zorunlu alanlar NOT NULL kısıtlamalarıyla korunmuştur.
- Alanların geçerli değer aralıklarında kalması için CHECK kısıtlamaları uygulanmıştır.
- İlişkisel veri bütünlüğünü korumak amacıyla Foreign Key kısıtlamalarından yararlanılmıştır.

Veritabanı tasarımında birinci, ikinci ve üçüncü normal form ilkeleri dikkate alınarak veri tekrarının azaltılması ve veri tutarlılığının korunması hedeflenmiştir. Tabloların birbirinden ayrıştırılması ve ilişkilerin anahtarlar üzerinden kurulması bu yaklaşımın temelini oluşturmaktadır.

Veritabanında PRIMARY KEY, FOREIGN KEY, UNIQUE, NOT NULL ve CHECK olmak üzere farklı türlerde bütünlük kısıtlamaları kullanılmaktadır.

## CHECK Constraint Örnekleri

Veri bütünlüğünü sağlamak amacıyla toplam 8 adet CHECK constraint tanımlanmıştır:

- Öğrenci GANO değerinin 0–4 arasında olması
- Öğrenci sınıfının 1–8 arasında olması
- Sınav puanının 0–100 arasında olması
- Ders kontenjanının geçerli olması
- Kayıtlı öğrenci sayısının geçerli olması
- Devamsızlık ders saatinin pozitif olması
- Dönem başlangıç ve bitiş tarihlerinin tutarlı olması
- Sınav etki oranının geçerli aralıkta olması

## Trigger Yapıları

Veri bütünlüğünü ve iş kurallarını korumak amacıyla 4 adet trigger kullanılmıştır:

- `trg_ders_kaydi_sube_kontrol`
- `trg_ders_kaydi_sube_guncelleme`
- `trg_not_ders_kontrol`
- `trg_not_ders_guncelleme_kontrol`

Bu trigger yapıları, öğrencinin aynı dersin farklı şubelerine kayıt olmasını önleme ve notların ilgili ders açılışıyla uyumunu kontrol etme gibi işlemleri desteklemektedir.

## Stored Procedure, View ve Function Yapıları

### Stored Procedure

- `sp_BolumBasariRaporu`
- `sp_OgrenciDonemDersleri`

### View

- `vw_akademisyendersleri`
- `vw_bolumogrenciistatistik`
- `vw_dersbasari`
- `vw_ogrencidetay`
- `vw_ogrencidevamsizlik`
- `vw_ogrencigizlibilgiler`

### User Defined Function

- `fn_BasariDurumu`
- `fn_HarfNotu`

Bu yapılar sayesinde akademik raporlama, öğrenci bilgilerinin görüntülenmesi, başarı durumlarının hesaplanması ve dönem bazlı ders bilgilerinin elde edilmesi sağlanmaktadır.

## Sorgu Performansı ve Optimizasyon

Veritabanında sorgu performansını iyileştirmek amacıyla aşağıdaki stratejiler uygulanmıştır:

- Sık kullanılan sorgu alanlarında indeksler oluşturulmuştur.
- Foreign Key alanları ve benzersiz olması gereken alanlar için uygun indekslerden yararlanılmıştır.
- Öğrenci ve ders kayıtları arasındaki sorguları desteklemek amacıyla bileşik UNIQUE indeks kullanılmıştır.
- EXPLAIN komutuyla sorguların yürütme planları incelenmiştir.
- Sorguların indekslerden yararlanıp yararlanmadığı ve tahmini satır tarama miktarları kontrol edilmiştir.

Örnek olarak DersKayitlari tablosunda OgrenciID alanı üzerinden gerçekleştirilen sorguda `uq_ogrenci_dersacilis` indeksi kullanılmaktadır.

## EER Diyagramı

Akademik360 veritabanının tablolarını, alanlarını ve aralarındaki ilişkileri gösteren EER diyagramı aşağıda sunulmuştur.

![Akademik360 EER Diyagramı](docs/akademik360_eer.png)

## Güvenlik ve Yetkilendirme

Uygulama ve veritabanı seviyesinde güvenlik önlemleri uygulanmıştır.

- Parolalar Werkzeug kullanılarak hashlenerek saklanmaktadır.
- Flask session yönetimi kullanılmaktadır.
- Rol tabanlı erişim kontrolü uygulanmaktadır.
- POST formlarında CSRF koruması bulunmaktadır.
- Oturum çerezlerinde HttpOnly ve SameSite ayarları kullanılmaktadır.
- Veritabanı bağlantı bilgileri `.env` dosyasında tutulmaktadır.
- Hassas yapılandırma dosyaları GitHub deposuna eklenmemektedir.

### Veritabanı Yetkilendirme ve Maskeleme

Uygulama seviyesinde öğrenci, akademisyen ve yönetici rolleri için rol tabanlı erişim kontrolü uygulanmıştır.

Veritabanı seviyesinde Flask uygulamasının kullandığı `akademik360_app` servis hesabına gerekli izinler verilmiştir:

- SELECT
- INSERT
- UPDATE
- DELETE
- EXECUTE

Bu hesap, `akademik360` veritabanı üzerinde uygulamanın ihtiyaç duyduğu işlemlerle sınırlandırılmıştır.

Hassas öğrenci bilgilerinin doğrudan görüntülenmesini önlemek amacıyla `vw_ogrencigizlibilgiler` görünümü oluşturulmuştur. E-posta adresleri bu görünüm üzerinden kısmen maskelenerek gösterilmektedir.

Uygulamadaki öğrenci, akademisyen ve yönetici erişimleri ayrıca Flask oturumları ve rol tabanlı erişim kontrolleriyle yönetilmektedir.

## Kurulum

### 1. Projeyi Klonlayın

```bash
git clone https://github.com/sumeyyekarabulut06/Akademik360-Veritabani-Projesi.git
cd Akademik360-Veritabani-Projesi
```

### 2. Sanal Ortam Oluşturun

```bash
python -m venv venv
```

**Windows CMD:**

```bash
venv\Scripts\activate.bat
```

**Windows PowerShell:**

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Gerekli Paketleri Yükleyin

```bash
pip install -r requirements.txt
```

### 4. MySQL Veritabanını Oluşturun

MySQL Workbench üzerinden `akademik360.sql` dosyasını çalıştırarak veritabanı şemasını oluşturun.

SQL dosyası aşağıdaki yapıları içerir:

- Tablolar ve ilişkiler
- Primary Key ve Foreign Key tanımları
- CHECK, UNIQUE ve NOT NULL kısıtlamaları
- View yapıları
- Stored Procedure yapıları
- User Defined Function yapıları
- Trigger yapıları

**Not:** SQL dosyası veritabanı yapısını ve programlanabilir nesneleri içerir. Örnek kullanıcı ve demo verileri ayrıca oluşturulmalıdır.

### 5. Ortam Değişkenlerini Yapılandırın

Proje ana dizininde `.env` isimli bir dosya oluşturun.

Örnek yapılandırma:

```env
SECRET_KEY=guclu_ve_gizli_bir_anahtar
MYSQL_HOST=localhost
MYSQL_USER=akademik360_app
MYSQL_PASSWORD=veritabani_sifresi
MYSQL_DATABASE=akademik360
MYSQL_PORT=3306
```

Bu değerler örnektir. Kendi MySQL kullanıcı bilgilerinizi ve güvenli bir SECRET_KEY değerini kullanın.

**Önemli:** `.env` dosyasını GitHub deposuna yüklemeyin.

### 6. MySQL Kullanıcı ve Yetkilerini Yapılandırın

Uygulamanın veritabanına bağlanabilmesi için `config.py` dosyasında belirtilen ortam değişkenleriyle uyumlu bir MySQL servis hesabı oluşturulmalıdır.

`akademik360_app` servis hesabına uygulamanın çalışması için gerekli veritabanı izinleri verilmelidir.

Uygulamadaki öğrenci, akademisyen ve yönetici yetkileri Flask oturumları ve rol tabanlı erişim kontrolü aracılığıyla yönetilmektedir.

### 7. Uygulamayı Çalıştırın

```bash
python app.py
```

Uygulamaya tarayıcı üzerinden aşağıdaki yerel adresle erişebilirsiniz:

```text
http://127.0.0.1:5000
```

## Proje Yapısı

```text
Akademik360/
│
├── app.py
├── config.py
├── requirements.txt
├── .gitignore
├── README.md
├── akademik360.sql
│
├── docs/
│   └── akademik360_eer.png
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
│
└── templates/
    ├── login.html
    ├── student_dashboard.html
    ├── academic_dashboard.html
    └── admin_dashboard.html
```

## Geliştirici

**Sümeyye Karabulut**

Bu proje akademik eğitim ve bireysel proje çalışması kapsamında geliştirilmiştir.

## GitHub Deposu

[Akademik360 – Üniversite Akademik Yönetim ve Analiz Sistemi](https://github.com/sumeyyekarabulut06/Akademik360-Veritabani-Projesi)

## Lisans

Bu proje akademik eğitim ve bireysel proje çalışması kapsamında geliştirilmiştir.
