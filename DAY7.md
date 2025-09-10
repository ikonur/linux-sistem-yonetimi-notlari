# Linux Sistem Yönetimi 1. Düzey – Gün 7 Notları

Bugün **ağ (network) temelleri, sed kullanımı, link oluşturma ve cron (zamanlanmış görevler)** konuları işlendi.

---

## 1. OSI Katmanları

OSI (Open Systems Interconnection) modeli, bilgisayar ağlarında iletişimin nasıl gerçekleştiğini katmanlara ayırarak açıklayan teorik bir modeldir.

- **Application** → Uygulama (örn: web tarayıcı, e-posta)  
- **Presentation** → Sunum (örn: JPEG, RAR, TXT gibi format dönüşümleri)  
- **Session** → Oturum yönetimi  
- **Transport** → Verinin taşınması  
  - **TCP** = güvenli veri iletimi (örn: WhatsApp mesajları)  
    - 3-way handshake: SYN → SYN-ACK → ACK  
  - **UDP** = güvenli olmayan, hızlı iletim (örn: IP üzerinden sesli görüşme)  
- **Network** → Router katmanı  
- **Data Link** → Switch’ler  
- **Physical** → Fiziksel katman (kablolar)  

---

## 2. Ağ Komutları

- `ping 8.8.8.8` → Google DNS’e ping atma (ağ bağlantısını test eder).  
- `nslookup alanadi` → Bir alan adının IP adresini gösterir.  
- `traceroute site` → Hedef siteye giden ağ yolunu gösterir.  
- **DHCP** → 
	DHCP (Dynamic Host Configuration Protocol), bilgisayarlara otomatik olarak IP adresi, ağ maskesi, gateway ve DNS bilgileri atayan protokoldür.
	El ile IP ayarı yapmak yerine, DHCP sunucusu bu bilgileri dağıtır.
	Örn: Bilgisayarını Wi-Fi’ye bağladığında IP adresi, modem/router’daki DHCP sunucusundan gelir.

- `telnet host port` → Belirli port üzerinden bağlantı testi.  
- `tcping host port` → TCP bağlantısını test etmek için.  

---

## 3. sed

   - sed (stream editor), dosya veya komut çıktısı üzerinde satır bazlı metin düzenlemeleri yapmaya yarayan güçlü bir komuttur.
   - Girdi akışını okur, belirtilen kurallara göre değiştirir ve çıktıyı ekrana basar (veya dosyaya kaydedebilir).
   - Kalıcı değişiklik için -i parametresi kullanılır.

- `sed 's/eski/yeni/' dosya` → İlk eşleşmeyi değiştirir.  
- `sed 's/eski/yeni/g' dosya` → Satırdaki tüm eşleşmeleri değiştirir.  
- `sed 's/eski/yeni/i' dosya` → Büyük/küçük harf fark etmeksizin değiştirir.  
- `sed 's/eski/yeni/c' dosya` → Kontrollü değişim.  
- `sed '/aranan/d' dosya` → Aranan kelimeyi içeren satırları siler.  
- `sed -e '/aranan/d' -e 's/root/yonetici/' dosya` → -e ile aynı anda birden fazla işlem yapar.  
- `sed '/roman/s/bash/false/g' /etc/passwd` → `roman` geçen satırlarda `bash` → `false` dönüşümü yapar.  
- `sed 's/[a-f]/(&)/g' /etc/passwd` → a–f arası harfleri parantez içine alır.  
- `sed 's/[a-z]/\U&/g' /etc/passwd` → Küçük harfleri büyük harfe çevirir.  
- `sed 's/^/# /g' /etc/passwd` → Satır başına `#` ekler (yorum satırı gibi).  
- `sed -i'.snl' 's/eski/yeni/' dosya` → Dosya üzerinde değişiklik yapar, `.snl` uzantısıyla yedek oluşturur.  

---

## 4. Linkler

- `ln -s hedef linkadi` → **Soft link (sembolik link)** oluşturur.  
- `ln hedef linkadi` → **Hard link** oluşturur.  
- `unlink linkadi` → Linki siler.  

---

## 5. Cron (Zamanlanmış Görevler)

- `crontab -e` → Kullanıcının cron tablosunu düzenler.  
- `crontab -l` → Kullanıcının cron görevlerini listeler.  
- Cron işlerinin örneğini görmek için: [crontab.guru](https://crontab.guru)  

Örnek: Her gün test.log dosyasını `tar` arşivine alıp tarih ekleyerek yedeklemek:  
```bash
tar -cvf /home/vboxuser/abc/test-$(date +"%Y-%m-%d").tar /home/vboxuser/abc/test.log
```

👉 Bugün OSI modeli, temel ağ test komutları, sed kullanımı, sembolik ve hard linkler ile crontab üzerinden zamanlanmış görevler işlendi.
