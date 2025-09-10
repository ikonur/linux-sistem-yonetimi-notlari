# Linux Sistem Yönetimi 1. Düzey – Gün 5 Notları

Bugün **grep, cut, awk, wildcard (globbing), paket yönetimi** gibi konular işlendi.

---

## 1. Pipe Kullanımı (`|`)

- `history | more` → `history` çıktısını sayfa sayfa gösterir.  
- `|` operatörü bir komutun çıktısını başka bir komuta **girdi** olarak verir.  

---

## 2. grep Komutu

- `grep root /etc/passwd` → `root` geçen satırları listeler.  
- `grep -i bolu /etc/passwd` → Büyük/küçük harf farkı olmadan `bolu` geçen satırları bulur.  
- `grep -v bolu /etc/passwd` → `bolu` içermeyen satırları bulur.  
- `grep ^te /etc/passwd` → `te` ile başlayan satırları bulur.  
- `grep bash$ /etc/passwd` → `bash` ile biten satırları bulur.  
- `cat /etc/passwd | grep root` → Aynı işlevi görür (ancak doğrudan `grep` kullanmak daha verimlidir).  
- `grep bash$ /etc/passwd | grep ^k` → `bash` ile biten ve `k` ile başlayan satırları bulur.  
- `ls -l | grep -i aug` → Ağustos ayında oluşturulmuş dosyaları listeler.  
- `ls -l | grep ^d` → Dizileri listeler (`d` ile başlayan satırlar dizindir).  
- `grep -w muh DOSYA` → İçinde tam olarak `muh` kelimesi geçen satırları bulur.  

---

## 3. seq Komutu

- `seq 100` → 1’den 100’e kadar sayıları yazar.  
- `seq 100000 | paste -s -d+ | bc` → 1’den 100000’e kadar olan sayıların toplamını hesaplar.  

---

## 4. cut Komutu

- `cut -d: -f1,3 /etc/passwd` → `:` ile ayrılmış satırlardan **1. ve 3. sütunu** alır.  
- `tail -5 /etc/passwd | cut -d: -f-3` → Son 5 satırın ilk 3 sütununu alır.  
- `tail -5 /etc/passwd | cut -d: -f3-` → Son 5 satırın 3. sütundan sonrasını alır.  
- `ls -l | cut -c2-10` → Çıktıdaki 2. ile 10. karakterler arasını alır.  
- `ls -l | cut -d" " -f4` → Boşluklara göre ayırıp 4. sütunu alır (genelde kullanıcı grubu).  

---

## 5. tr Komutu

- `ls -l | tr -s " "` → Birden fazla boşluğu **tek boşluğa indirir**.  
  - `-s` (squeeze) parametresi yinelenen karakterleri teke düşürür.  

---

## 6. awk Komutu

`awk` güçlü bir metin işleme aracıdır.  

- `awk '/kamp/' /etc/passwd` → `grep kamp /etc/passwd` ile aynı işlev.  
- `awk -F: '/kamp/ {print $6}' /etc/passwd` → `kamp` geçen satırların 6. sütununu yazar.  
- `awk -F: '$3 > 999' /etc/passwd` → 3. sütunu 999’dan büyük olan satırları yazar.  
- `awk -F: '$3 > 999 && $3 < 9999' /etc/passwd` → 3. sütunu 1000–9999 arası olan satırlar.  
- `awk -F: '$3 > 999 && $3 < 9999 || $3 == 0' /etc/passwd` → UID 1000–9999 arası veya 0 olan satırlar.  
- `awk '$2 ~ /muh/' DOSYA` → 2. sütununda `muh` geçen satırları yazar.  
- `awk '{print $3,$NF}' DOSYA` → 3. sütun ve son sütunu (`$NF`) yazar.  

---

## 7. Wildcards (File Globbing)

- `ls -l *.txt` → `.txt` dosyalarını listeler.  
- `a*k` → `a` ile başlayan, `k` ile biten dosyalar.  
- `???` → İsmi 3 karakterden oluşan dosyalar.  
- `[Aa].pdf` → `A.pdf` veya `a.pdf`.  
- `[Ad]*.pdf` → `A` veya `d` ile başlayan PDF dosyaları.  
- `[^a-zA-Z0-9]*` → Harf veya sayı ile başlamayan dosyalar.  
- `[a-zA-Z0-9]*` → Harf veya sayı ile başlayan dosyalar.  
- `?[0-5][a-f].png` → İsminin 2. karakteri 0–5 arası, 3. karakteri a–f arası olan 3 harfli `.png` dosyaları.  

---

## 8. Sistem Bilgisi ve Filtreleme

- `lshw` (list hardware) → Sistem donanımı hakkında ayrıntılı bilgi verir.
- `lshw | grep -i Network -A10` → `lshw` çıktısında `Network` geçen yerden sonraki 10 satırı getirir.  

---

## 9. Dosya İndirme

- `wget <link>` → İnternetten dosya indirir.  

---

## 10. Paket Yönetimi (APT)

- `apt update` → Paket listelerini günceller.  
- `apt install <paket>` → Paket yükler.  
- `apt upgrade` → Yüklü paketleri günceller.  
- `apt list` → Paketleri listeler.  
- `apt remove <paket>` → Paketi kaldırır.  
- `apt autoremove` → Artık kullanılmayan bağımlılıkları temizler.  

👉 Bugün `grep`, `cut`, `awk`, `tr`, wildcard kullanımı, `wget` ve paket yönetimi (`apt`) konuları işlendi.
