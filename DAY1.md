# Linux Sistem Yönetimi 1. Düzey – Gün 1 Notları

Bu derste temel Linux komutları ve dosya/dizin yönetimi üzerinde çalıştık. Aşağıdaki komutlar terminal history üzerinden açıklamalarıyla derlenmiştir.

---

## 1. Yardım Alma

- `man man` → `man` komutunun kendisi hakkında yardım alır.  
- `man -k copy` → "copy" kelimesi geçen tüm man sayfalarını arar.  
- `cp --help` → `cp` komutu için kısa yardım.  
- `man ls` → `ls` komutunun kullanımını gösterir.  
- `man pwd`, `man cp`, `man mv`, `man cat`, `man mkdir`, `man rm`, `man wc`, `man head`, `man dd` → ilgili komutların ayrıntılı açıklamalarını verir.

---

## 2. Dizinler Arası Gezinme

- `cd` <dosya/dizin> → dizin değiştirme .  
- `ls` → dizin içeriklerini görüntüleme.  

---

## 3. Dosya ve Dizin İşlemleri

- `ls`, `ls -l`, `ls -a`, `ls -A`, `ls -lh`, `ls -S`, `ls -s` → dosya/dizin listeleme çeşitleri.  
- `pwd` → mevcut dizini gösterir.  
- `cd <dizin>` → dizin değiştirme.  
- `mkdir <dizin>` → yeni dizin oluşturur.  
- `mkdir -p a/b/c` → iç içe dizinleri tek komutla oluşturur.  
- `rmdir <dizin>` veya `rm -r <dizin>` → dizin silme.  
- `touch belge` → boş dosya oluşturur.  
- `rm <dosya>` → dosya silme.  
- `rm -f <dosya>` → dosyayı onay sormadan siler.  
- `rm -i <dosya>` → dosya silerken onay ister.  

---

## 4. Dosya Görüntüleme ve Düzenleme

- `echo "metin"` → terminale metin yazar.  
- `echo "metin" > dosya` → metni dosyaya yazar (üzerine yazar).  
- `echo "metin" >> dosya` → metni dosyanın sonuna ekler.  
- `cat dosya` → dosya içeriğini görüntüler.  
- `cat -n dosya` → satır numaraları ile görüntüler.  
- `cat -s dosya` → boş satırları birleştirerek görüntüler.  
- `nano dosya` → dosyayı nano editörde açar.  
- `tail -5 dosya` → dosyanın son 5 satırını gösterir.  
- `head -5 dosya` → dosyanın ilk 5 satırını gösterir.  
- `tail -5 dosya >> kullanici` → dosyanın son 5 satırını başka bir dosyaya ekler.  
- `cat /etc/passwd` → sistemdeki kullanıcıların bilgilerini gösterir.  
- `wc -w dosya` → dosyadaki kelime sayısını verir.
- `history` → tüm çalıştırılan komutların geçmişi listeler.    

---

## 5. Alternatif Komutlar

- `/usr/bin/ls` → `ls` komutunun tam yolu ile çalıştırılması.  
- `ll` → çoğu dağıtımda `ls -l` için alias.  

---

## 6. Önemli Notlar

- **/etc/passwd** dosyası kullanıcı bilgilerini içerir (şifreler `/etc/shadow`’da tutulur).  
- `rm` kullanırken dikkatli olun; özellikle `rm -rf` yanlış kullanıldığında sistem dosyalarını silebilir.  
- `echo`, `cat`, `tail` gibi komutlarla yönlendirme (`>`, `>>`, `| tee`) çok sık kullanılır.  

---

👉 Bu ilk gün temel olarak **dosya/dizin yönetimi**, **yardım alma** ve **dosya görüntüleme** komutlarına odaklanıldı.
