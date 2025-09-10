# Linux Sistem Yönetimi 1. Düzey – Gün 4 Notları

Bugün **dosya izinleri, sahiplik değişiklikleri ve ACL (Access Control List)** konuları işlendi.

---

## 1. Dosya ve Dizin İzinlerini Görüntüleme

- `ls -l` → Dosya ve klasörlerin izinlerini listeler.  
  Örn:  
  ```
  -rwxr-xr-x  1 user group   0 Sep 3 12:00 dosya
  ```  
  Buradaki sıralama:  
  - **Kullanıcı (owner)**  
  - **Grup (group)**  
  - **Diğerleri (others)**  

---

## 2. İzin Türleri

- `r` = okuma (read) → değer: **4**  
- `w` = yazma (write) → değer: **2**  
- `x` = çalıştırma (execute) → değer: **1**  

Kısaltmalar:  
- `u` = user (dosya sahibi)  
- `g` = group (dosya grubundaki kullanıcılar)  
- `o` = other (diğer kullanıcılar)  
- `a` = all (hepsi)  

Örn:  
- `chmod u+rx bilgiler` → `bilgiler` dosyasına kullanıcı için okuma ve çalıştırma yetkisi ekler.  

---

## 3. Sayısal İzinler

- `chmod 777 dosya` → Tüm kullanıcı, grup ve diğerlerine **tam yetki (rwx)** verir.  
- `chmod 705 dosya` → Kullanıcıya `rwx`, gruba hiç yetki, diğerlerine `rx` verir.  

> Not: Sayısal izinler hesaplanırken `r=4, w=2, x=1` değerleri toplanır.  

---

## 4. Varsayılan İzinler (umask)

- `umask` → Yeni oluşturulan dosya/dizinlerin varsayılan izinlerini gösterir.  
- `umask <sayı>` → Varsayılan izinleri değiştirir.  
- Hesaplama mantığı: **777’den umask değeri çıkarılarak** yeni dosya izinleri belirlenir.  

---

## 5. Sahiplik Değiştirme

- `chown user02 dosya` → Dosyanın sahibini değiştirir.  
- `chown user02:user02 dosya` → Hem sahibi hem de grubunu değiştirir.  

---

## 6. ACL (Access Control List)

ACL, dosya ve dizinlere standart izinlerin dışında ek yetkilendirme sağlar.

- `getfacl dosya` → Dosyanın ACL izinlerini listeler.  
- `setfacl -m u:user02:rwx deneme/` → `user02` kullanıcısına `rwx` yetkisi verir.  
- `setfacl -m g:muhasebe:rwx deneme/` → `muhasebe` grubuna `rwx` yetkisi verir.  

Kısaltmalar:  
- `-mu` → modify user  
- `-mg` → modify group  

Örnek `getfacl` çıktısı:  
``` 
# file: deneme/
# owner: user01
# group: user01
user::rwx
user:user02:rwx
group::rwx
group:muhasebe:rwx
mask::rwx
other::r-x
```

---

## 7. Özel İzinler (Special Permissions)

- **SUID (s)** → Dosyayı, sahibi root ise, kullanıcı çalıştırdığında root yetkisiyle çalıştırır. (`4` bit)  
- **Sticky bit (t)** → Ortak dizinlerde (örn. `/tmp`) kullanıcıların **kendi dosyaları dışındaki dosyaları silememesini** sağlar. (`1` bit)  

---

## 8. Diğer

- `mount` → Harici disk/USB gibi cihazları sisteme bağlamak için kullanılır.  

---

👉 Bugün dosya izinleri (chmod), sahiplik (chown), ACL kullanımı ve özel izinler (SUID, sticky bit) üzerinde çalışıldı.
