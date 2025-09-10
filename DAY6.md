# Linux Sistem Yönetimi 1. Düzey – Gün 6 Notları

Bugün **süreç yönetimi, servisler, sıkıştırma/arsivleme, dosya arama ve sıralama** konuları işlendi.

---

## 1. Süreç (Process) Yönetimi

- `top` → Anlık çalışan işlemleri gösterir.  
        - `h` tuşuna basıldığında kullanılabilecek kısayollar listelenir.  
- `uptime` → Sistemin ne kadar süredir çalıştığını ve yük ortalamasını gösterir.  
- `free` → Bellek (RAM) kullanımını gösterir.  
- `ps -aux` → Anlık çalışan işlemleri listeler.  
- `htop` → `top`’un daha okunabilir ve etkileşimli sürümü.  
- `btop` → Daha görsel ve okunaklı bir işlem izleyici.  
- `kill -l` → Bir sürece gönderilebilecek tüm sinyalleri listeler.  
- `kill -15 PID` → Belirtilen PID numaralı süreci sonlandırır (SIGTERM).  
- `pkill processName` → Süreci ismiyle sonlandırır.  
- `xkill` → Grafik arayüzde fare ile seçilen pencereyi kapatır.  
- `pstree` → Süreçleri ağaç yapısında gösterir.  

---

## 2. Servis Yönetimi

- `/etc/init.d/` → Servislerin çalıştırma betiklerinin bulunduğu dizin.  
- `sudo service apache2 status` → Apache servisi çalışıyor mu diye kontrol eder.  
  - `start`, `stop`, `restart` parametreleriyle servis yönetilir.  
- `sudo systemctl status apache2.service` → Systemd üzerinden servis durumu.  
- `sudo systemctl` → Çalışan servisleri listeler.  
- `systemctl get-default` → Varsayılan açılış hedefini gösterir (ör. graphical.target).  
- `systemctl enable service` → Servisi sistem açılışında otomatik başlatır.  
- `systemd-analyze` → Sistem açılış süresini ölçer.  
- `systemd-analyze blame` → Açılışta en çok geciktiren servisleri listeler.  
- `systemd-analyze critical-chain` → Açılıştaki kritik bağımlılık zincirini gösterir.  
- `loginctl` → Kullanıcı oturumlarını yönetir.  
  - `loginctl show-user user1` → Kullanıcı hakkında bilgi.  
  - `loginctl kill-user user1` → Kullanıcının oturumunu sonlandırır.  
  - `loginctl list-sessions` → Aktif oturumları listeler.  

---

## 3. Dosya Sıkıştırma ve Arşivleme

### gzip
- `gzip dosya` → Dosyayı sıkıştırır (orijinali siler).  
- `gzip -d dosya.gz` → Geri açar.  
- `gzip -k dosya` → Dosyayı silmeden sıkıştırır.  
- `gzip -k dosya -c > yeniad.gz` → Farklı bir adla kaydeder.  
- `gzip -1` ila `-9` → Sıkıştırma seviyesi (1 hızlı, 9 en yüksek sıkıştırma).  

### bzip2
- `bzip2 -k dosya` → Dosyayı silmeden sıkıştırır. (Parametreler gzip ile benzer.)  

### xz
- `xz -k dosya` → Dosyayı silmeden sıkıştırır. (Parametreler gzip ile benzer.)  

### tar
Tar dosyaları paketler (birden fazla dosyayı tek arşive koyar).  

- `tar -cvf arsiv.tar dosyalar` → Yeni arşiv oluştur.  
- `tar -tvf arsiv.tar` → İçeriğini görüntüle.  
- `tar -rvf arsiv.tar dosya` → Arşive yeni dosya ekle.  
- `tar -xvf arsiv.tar` → Arşivi bulunduğun dizine çıkar.  
- `tar -xvf arsiv.tar -C /hedef/klasor` → Belirtilen dizine çıkar.  
- `tar -czvf arsiv.tar.gz dosyalar` → gzip ile sıkıştırılmış tar arşivi.  
- `tar -cjvf arsiv.tar.bz2 dosyalar` → bzip2 ile sıkıştırılmış tar arşivi.  
- `tar -cJvf arsiv.tar.xz dosyalar` → xz ile sıkıştırılmış tar arşivi.  

---

## 4. Dosya Arama (find)

- `find /etc/ -name "dosya"` → Dosya adına göre arar.  
- `find /etc/ -name "*.txt"` → `.txt` dosyalarını bulur.  
- `find . -iname "dosya"` → Büyük/küçük harfe duyarsız arama.  
- `find . -size +2M` → 2 MB’tan büyük dosyaları bulur.  
- `find . -user kullanici` → Belirli kullanıcıya ait dosyaları bulur.  
- `find . -perm 707` → Belirli izinlere sahip dosyaları bulur.  
- `find . -mtime -1 -type f` → Son 1 günde değiştirilmiş dosyalar.  
- `find . -atime -1 -type f` → Son 1 günde erişilmiş dosyalar.  
- `find . -ctime -1 -type f` → Son 1 günde izin/sahipliği değişmiş dosyalar.  
- `find . -iname "*.txt" -exec cp -v '{}' /tmp/ \;` → Bulunan dosyaları `/tmp` dizinine kopyalar.  
- `find /tmp -iname "*.txt" -exec rm -v '{}' \; 2>/dev/null` → `/tmp` altındaki `.txt` dosyalarını siler.  
- `find . -iname "a*" -o -iname "b*"` → İsmi `a` veya `b` ile başlayan dosyalar.  

---

## 5. Diğer Komutlar

- `stat dosya` → Dosyanın erişim/değiştirilme zamanlarını gösterir.  
- `sort` → Metinleri sıralar.  

---

## 6. Uygulama Örnekleri

1. `/var/` dizininde en büyük 3 dosyayı bulma:  
   ```bash
   sudo find /var/ -type f -exec du -h '{}' \; | sort -h -r | head -3
   ```

2. Kernel mesajlarını 50–70. satır arasında listeleme:  
   ```bash
   sudo dmesg | cat -n | head -70 | tail -21
   ```

3. `/etc` dizininde `l*.conf` dosyalarını bul, `gzip` ile sıkıştır ve `/tmp/conflar` dizinine kopyala. Ardından `tar.xz` arşivi oluştur:  
   ```bash
   find /etc/ -iname "l*.conf" -type f -exec cp '{}' /tmp/conflar \;
   tar -cJf conflar.tar.xz /tmp/conflar
   ```
---

👉 Bugün süreç yönetimi, servis kontrolü, sıkıştırma/arsivleme yöntemleri ve `find` komutunun güçlü kullanımları öğrenildi.
