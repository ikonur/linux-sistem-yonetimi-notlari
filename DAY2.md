# Linux Sistem Yönetimi 1. Düzey – Gün 2 Notları

Bugün temel dosya/dizin işlemlerine ek olarak sistem bilgisi alma, dosyalara çıktı yönlendirme, ve `.bashrc` düzenlemeleri üzerinde çalışıldı.

---

## 1. Yardım ve Sistem Bilgisi Komutları

- `ip a` → Ağ arabirimlerini ve IP adreslerini listeler.  
- `free`, `free -h` → Bellek kullanımını gösterir. `-h` insan okunabilir format.  
- `lscpu` → CPU hakkında ayrıntılı bilgi.  
- `lspci` → PCI aygıtlarını listeler.  
- `lsusb` → USB aygıtlarını listeler.  
- `df`, `df -h` → Disk bölümlerinin kullanımını gösterir.  
- `du` → Dizinlerin disk kullanımını gösterir.  
- `sudo dmdecode` → Donanım hakkında düşük seviye bilgi.  
- `watch <komut>` → Belirtilen komutu sürekli tekrar çalıştırarak güncel çıktıyı gösterir. Örn: `watch free`.  
- `hostname` → Bilgisayarın adını gösterir.  
- `whoami` → Kullanıcı adını gösterir.  
- `top` → Çalışan süreçleri canlı takip etme.  

---

## 2. Dizin ve Dosya Yönetimi

- `mkdir arabalar` → `arabalar` dizini oluşturuldu.  
- Alt dizinler:   
  - `toyota/a, b, c, d`    
  - `mercedes/k, l, m, n`  
- `mkdir corolla`
- `mv corolla/ ../toyota/` → `corolla` klasörü `toyota` dizinine taşındı.  
- `rm -r ../toyota/` → `toyota` dizini silindi.  
- `rm -i`, `rm -v`, `rm -r -v` → silme işlemlerinde onay veya detaylı çıktı almak için kullanılan seçenekler.  

---

## 3. Çıktı Yönlendirme ve Dosya İşlemleri

- `history >> arabalar/mercedes/gecmis` → Komut geçmişini dosyaya ekler.  
- `cat dosya` → Dosya içeriğini görüntüler.  
- `wc dosya` → Dosyanın satır, kelime, byte sayılarını gösterir.  
- `wc dosya1 > dosya2` → dosya1 bilgilerini dosya2 içine baştan yazar.  
- `date` → Tarih ve saat.  
- `date >> bilgiler` → Tarih/saat bilgisini `bilgiler` dosyasına ekler.  
- `echo "metin" >> bilgiler` → Dosyaya yazı ekleme.  
- `df -h >> bilgiler` → Disk bilgilerini dosyaya ekler.  
- `free -h >> bilgiler` → Bellek bilgisini dosyaya ekler.  
- `hostname >> bilgiler` → Bilgisayar adını dosyaya ekler.  
- `whoami >> bilgiler` → Kullanıcı adını dosyaya ekler.  
- `nano bilgiler` → Dosya üzerinde düzenleme.  

**Örnek:** `bilgiler` dosyasında sistem bilgileri (tarih, disk, bellek, kullanıcı adı vb.) toplandı.  

---

## 4. Bashrc Düzenlemeleri

**Bashrc** Nedir?

`.bashrc`, her yeni bash oturumu (terminal) açıldığında çalıştırılan bir yapılandırma dosyasıdır.

      - Kullanıcıya özel ayarları tutar.
      - Alias tanımlamaları, ortam değişkenleri, renk ayarları vb. yapılabilir.
      - Dosyada yapılan değişiklikler hemen geçerli olsun istenirse:

- `nano .bashrc` → Kullanıcının bash ayarlarını düzenlemek için.  
- `source .bashrc` → Yapılan değişiklikleri hemen uygulamak için.  

---

## 5. Önemli Notlar

- `rm` ile çalışırken yanlışlıkla önemli dosyalar silinebilir → dikkat!  
- `history` çıktısı bir dosyaya kaydedilip sistem günlüğü gibi kullanılabilir.  
- `.bashrc` üzerinde değişiklik yaparken dikkat edilmeli, aksi takdirde terminal başlatma hataları oluşabilir.  

---

👉 Bu gün sistem komutları (CPU, bellek, disk), çıktı yönlendirme (`>`, `>>`), ve `.bashrc` özelleştirmeleri işlendi.
