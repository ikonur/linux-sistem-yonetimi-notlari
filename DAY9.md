# Linux Sistem Yönetimi 1. Düzey – Gün 9 Notları

Bugün **WordPress kurulumu** adımları uygulandı.

---

## 1. Veritabanı Kurulumu (MariaDB)

- `apt install mariadb-server` → MariaDB sunucusunu kurar.  
- `systemctl status mariadb` → Servis durumunu kontrol eder.  
- `systemctl start mariadb` → Servisi başlatır.  

📌 MariaDB, **MySQL’in bir forkudur** (aynı komutlarla çalışır).  

### MariaDB’de Yapılan İşlemler
- Veritabanı oluşturma  
- Kullanıcı oluşturma  
- Kullanıcıya yetkilendirme verme  

---

## 2. Web Sunucusu Kurulumu (NGINX)

- `apt install nginx-full nginx-extra` → NGINX kurulumu.  
- `systemctl status nginx` → NGINX durumunu kontrol.  
- `systemctl start nginx` → Servisi başlatır.  

📌 NGINX konfigürasyonu `/etc/nginx/sites-available` altında yapılır.  

---

## 3. PHP Desteği

NGINX yalnızca web trafiğini yönlendirir, **dinamik içerik çalıştırmak için PHP-FPM** gerekir.  

- `apt install php-fpm` → PHP-FPM kurulumu.  

---

👉 Bugün MariaDB, NGINX ve PHP-FPM kurularak WordPress için temel altyapı hazırlandı.
