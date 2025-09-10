# Linux Sistem Yönetimi 1. Düzey – Gün 3 Notları

Bugün **kullanıcı ve grup yönetimi** üzerinde çalışıldı. Kullanıcı oluşturma, parola atama, grup işlemleri ve yetkilendirme konuları işlendi.

---

## 1. Kullanıcı Oluşturma

- `sudo` → (superuser do), normal kullanıcıların root yetkisi ile komut çalıştırmasını sağlar.
- `sudo useradd user01` → Yeni kullanıcı oluşturur (varsayılan olarak **home dizini oluşturmaz**).  
- `sudo useradd -m user02` → Kullanıcıyı oluşturur **ve home dizini** (`/home/user02`) açar.  
- `sudo adduser user01` → `useradd` komutuna benzer, ancak daha interaktif çalışır. Kullanıcıyı oluştururken **home dizini ve varsayılan ayarlarla** birlikte gelir.  

**Not:** `adduser`, `useradd`’in üstünde çalışan bir betiktir, dağıtıma göre farklılık gösterebilir.  

---

## 2. Önceki Komutu Tekrarlama

- `sudo !!` → Son yazılan komutu **sudo ile tekrar çalıştırır**.  

---

## 3. Parola İşlemleri

- `sudo passwd user01` → Kullanıcıya parola atar veya değiştirir.  
- `sudo cat /etc/shadow` → Kullanıcı şifre özetlerinin tutulduğu dosya (şifreler hash’lenmiş halde).  

---

## 4. Kullanıcı Değiştirme

- `su user02` → Kullanıcıyı değiştirir ama mevcut dizinde kalır.  
- `su - user02` → Kullanıcıyı değiştirir **ve yeni kullanıcının home dizinine geçer**.  

---

## 5. Kullanıcı Bilgilerini Görme

- `w` → Sistemde aktif olarak oturum açmış kullanıcıları listeler.  
- `cat /etc/passwd` → Kullanıcıların temel bilgilerini gösterir (kullanıcı adı, UID, GID, shell, home dizini).  
  - Buradan bir kullanıcının shell türü değiştirilebilir (örn. `/bin/sh` yerine `/bin/bash`).  
- `/etc/skel` → Yeni kullanıcı oluşturulduğunda home dizinine kopyalanacak **varsayılan dosyaları** içerir (örneğin `.bashrc`, alias ayarları).  

---

## 6. Kullanıcı Durumu ve Kilitleme

- `usermod -L user01` → Kullanıcıyı kilitler (giriş yapamaz).  
- `usermod -U user01` → Kullanıcıyı tekrar açar (kilidi kaldırır).  
- `sudo chage -l user01` → Kullanıcının parola süresi ve hesap durumunu gösterir.  

---

## 7. Grup Yönetimi

- `sudo addgroup muhasebe` → Yeni grup oluşturur.  
- `sudo groupadd muhasebe` → Aynı işlevi görür, dağıtıma göre değişebilir.  
- `sudo usermod -aG muhasebe user01` → Kullanıcıyı gruba ekler.  
- `cat /etc/group` → Sistemdeki grupları ve üyelerini listeler.  
- `sudo gpasswd -d user01 muhasebe` → Kullanıcıyı gruptan çıkarır.  

---

## 8. Yetkilendirme

- `sudo visudo` → Kullanıcıya root yetkisi veya belirli komut izinleri vermek için **sudoers dosyasını güvenli şekilde** düzenler.  

---

## Önemli Notlar

- `/etc/passwd` → Kullanıcı bilgileri.  
- `/etc/shadow` → Şifre özetleri.  
- `/etc/group` → Grup bilgileri.  
- `/etc/skel` → Yeni kullanıcıların başlangıç dosyaları.  
- `usermod`, `passwd`, `adduser`, `groupadd` gibi komutlar **kullanıcı ve grup yönetiminin temelini oluşturur**.  

---

👉 Bugün kullanıcı yönetimi, grup yönetimi ve yetki verme işlemleri üzerinde duruldu.
