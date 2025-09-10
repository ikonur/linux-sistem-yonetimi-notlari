# Linux Sistem Yönetimi 1. Düzey – Gün 8 Notları

Bugün **disk yönetimi, SSH ile dosya transferi, rsync, disk kullanım ölçümü ve shell operatörleri** konuları işlendi.

---

## 1. Disk Yönetimi

- `fdisk -l` → Diskleri listeler.  
- `fdisk /dev/sdb` → Yeni disk üzerinde bölümleme işlemi başlatır.  
- `sudo mkfs.ext4 /dev/sdb1` → Bölümü ext4 dosya sistemiyle biçimlendirir.  
- `mount /dev/sdb1 /mnt/disk1/` → Diski `/mnt/disk1` dizinine bağlar.  
- `du -sh dosya` → Dosya/dizinin toplam boyutunu gösterir.  

---

## 2. SSH ile Dosya Transferi

- `scp id_ed25519.pub user1@sunucuip:/home/user01/.ssh/authorized_keys` → `scp` ile dosya kopyalama.  

### SSH Dosyalarının varsayılan İzinleri bu şekilde olmalı
- `.ssh/` → **700**  
- `.ssh/authorized_keys` → **600**  
- `.ssh/pubkey` → **644**  
- `.ssh/privatekey` → **600**  
- `.ssh/config` → **600**  

---

## 3. rsync

rsync, dosya ve dizinleri hızlı, güvenli ve senkronize şekilde kopyalamak için kullanılan bir araçtır.
Kaynak ile hedef arasındaki sadece değişiklikleri aktarır → bu sayede çok daha hızlı çalışır.
Yerel sistemler arasında ya da SSH üzerinden uzak sistemlere dosya transferi yapabilir.

- `rsync dosya user01@sunucuip:`  
  - `-a` → arşiv modu (izinleri, tarihleri korur)  
  - `-v` → ayrıntılı çıktı (verbose)  
  - `-h` → insan okunabilir boyutlar  
  - `-z` → transfer sırasında sıkıştırma  

---

## 4. Shell Operatörleri

- `komut1 && komut2` → `komut1` başarılı olursa `komut2` çalışır.  
- `komut1 || komut2` → `komut1` başarısız olursa `komut2` çalışır.  
- `komut1 ; komut2` → Hata durumuna bakmadan her iki komutu da çalıştırır.  

---

👉 Bugün disk ekleme/biçimlendirme, SSH anahtar yönetimi, rsync ile dosya transferi ve shell operatörleri öğrenildi.
