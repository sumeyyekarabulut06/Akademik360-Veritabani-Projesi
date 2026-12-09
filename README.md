# Akademik360 – Üniversite Akademik Yönetim ve Analiz Sistemi

## Proje Hakkında

Akademik360, üniversitelerdeki akademik süreçlerin yönetilmesini ve analiz edilmesini sağlayan MySQL ve Flask tabanlı bir web uygulamasıdır.

Proje kapsamında öğrenci, akademisyen ve yönetici rollerine göre farklı işlemler gerçekleştirilebilmektedir.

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

Veritabanında 13 temel tablo bulunmaktadır:

- Roller
- Kullanicilar
- Fakulteler
- Bolumler
- Ogrenciler
- Akademisyenler
- Dersler
- Donemler
- DersAcilislari
- DersKayitlari
- Sinavlar
- Notlar
- Devamsizliklar

### Gerçekleştirilen Veritabanı Çalışmaları

- İlişkisel veritabanı ve EER model tasarımı
- Primary Key ve Foreign Key kullanımı
- UNIQUE ve NOT NULL kısıtlamaları
- 8 adet CHECK constraint
- Veri bütünlüğünü sağlayan trigger yapıları
- Sorgu performansını destekleyen indeksler
- EXPLAIN ile sorgu planı incelemesi
- 6 adet VIEW
- 2 adet Stored Procedure
- 2 adet User Defined Function
- Kullanıcı rolleri ve yetkilendirme çalışmaları
- E-posta bilgilerinin maskelenmesini sağlayan görünüm

### EER Diyagramı

Akademik360 veritabanının tablolarını, alanlarını ve aralarındaki ilişkileri gösteren EER diyagramı:

![Akademik360 EER Diyagramı](docs/akademik360_eer.png)

## Güvenlik

- Parolalar hashlenerek saklanmaktadır.
- Flask oturum yönetimi kullanılmaktadır.
- Rol tabanlı erişim kontrolü uygulanmaktadır.
- POST formlarında CSRF koruması bulunmaktadır.
- Veritabanı bağlantı bilgileri `.env` dosyasında tutulmaktadır.
- Hassas yapılandırma dosyaları GitHub deposuna eklenmemektedir.

## Kurulum

### 1. Projeyi klonlayın

```bash
git clone https://github.com/sumeyyekarabulut06/Akademik360-Veritabani-Projesi.git
cd Akademik360-Veritabani-Projesi
```

### 2. Sanal ortam oluşturun

```bash
python -m venv venv
```

Windows CMD:

```cmd
venv\Scripts\activate.bat
```

### 3. Gerekli paketleri yükleyin

```bash
pip install -r requirements.txt
```

### 4. MySQL veritabanını oluşturun

MySQL Workbench üzerinden `akademik360.sql` dosyasını çalıştırarak veritabanı şemasını oluşturun.

**Not:** SQL dosyası tablo, ilişki, VIEW, Stored Procedure, Function ve Trigger yapılarını içerir. Örnek kullanıcı ve demo verileri ayrıca eklenmelidir.

### 5. Ortam değişkenlerini yapılandırın

Proje klasöründe `.env` dosyası oluşturun. Veritabanı bağlantı bilgilerini ve uygulamanın gizli anahtarını `config.py` dosyasının beklediği değişkenlere göre tanımlayın.

**Not:** `.env` dosyasını GitHub'a yüklemeyin.

### 6. Uygulamayı çalıştırın

```bash
python app.py
```

Uygulamaya tarayıcı üzerinden yerel Flask adresinden erişebilirsiniz.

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

## Lisans

Bu proje akademik eğitim ve bireysel proje çalışması kapsamında geliştirilmiştir.
