# 📘 C++ Encryption Tool — Resmi Wiki ve Teknik Dokümantasyon

**C++ Encryption Tool** dokümantasyon sayfasına hoş geldiniz! Bu rehber; uygulamanın nasıl kullanıldığını, arka planda çalışan kriptografik güvenlik mimarisini ve paket formatlarını detaylı olarak açıklar.

---

## 📌 İçindekiler
1. [Uygulama Hakkında](#-1-uygulama-hakkında)
2. [Adım Adım Kullanım Kılavuzu](#-2-adım-adım-kullanım-kılavuzu)
3. [Kriptografik Mimari ve Güvenlik Standartları](#-3-kriptografik-mimari-ve-güvenlik-standartları)
4. [Sürümlenmiş Çıktı Paketi Formatları](#-4-sürümlenmiş-çıktı-paketi-formatları)
5. [Sıkça Sorulan Sorular (SSS)](#-5-sıkça-sorulan-sorular-sss)
6. [Gelecek Yol Haritası (Roadmap)](#-6-gelecek-yol-haritası-roadmap)

---

## 🛡️ 1. Uygulama Hakkında

**C++ Encryption Tool**, Windows (x64) işletim sistemi üzerinde çalışan, harici ağır framework'lere (Qt, .NET, Electron vb.) ihtiyaç duymadan doğrudan **Native C++17**, **Win32 API** ve **OpenSSL 3.x** kütüphanesi ile geliştirilmiş yüksek güvenlikli bir metin şifreleme aracıdır.

Temel amacı; hassas metinleri modern simetrik şifreleme algoritmalarıyla şifrelemek ve veri bütünlüğü (Authentication) korunmuş **Base64** paketleri üretmektir.

---

## 🚀 2. Adım Adım Kullanım Kılavuzu

1. **Şifrelenecek Metni Girin:**
   - *"1. Şifrelenecek Metin"* alanına gizlemek istediğiniz metni yazın veya yapıştırın. Çok satırlı metinleri ve tüm Unicode (Türkçe/Emoji vb.) karakterleri tam destekler.
2. **Şifreleme Algoritmasını Seçin:**
   - *"2. Şifreleme Algoritması"* listesinden kullanmak istediğiniz standardı seçin:
     - `AES-256-GCM` *(Önerilen modern AEAD standardı)*
     - `AES-256-CBC` *(Encrypt-then-MAC / HMAC-SHA256 korumalı blok şifreleme)*
3. **Parola Belirleyin:**
   - *"3. Şifreleme Anahtarı (Parola)"* kutusuna güçlü bir parola girin. Dilerseniz *"Parolayı Göster"* kutucuğunu işaretleyerek yazdığınız parolayı kontrol edebilirsiniz.
4. **Metni Şifreleyin:**
   - **`🔒 Metni Şifrele`** butonuna tıklayın.
5. **Çıktıyı Kopyalayın:**
   - Oluşturulan Base64 formatındaki şifreli paketi **`📋 Şifreli Metni Panoya Kopyala`** butonuyla tek tıkla kopyalayıp istediğiniz yerde güvenle saklayabilir veya paylaşabilirsiniz.

---

## 🔐 3. Kriptografik Mimari ve Güvenlik Standartları

Uygulama, amatör şifreleme araçlarında sıkça yapılan güvenlik hatalarını (sabit IV kullanımı, parolanın doğrudan anahtar yapılması, doğrulamasız CBC kullanımı vb.) önlemek için endüstri standardı kriptografik kurallar uygular:

### 🔑 A. Güvenli Anahtar Türetimi (PBKDF2-HMAC-SHA256)
Kullanıcının girdiği parola **asla doğrudan AES anahtarı olarak kullanılmaz**. 
- Her şifreleme işleminde OpenSSL `RAND_bytes()` ile kriptografik olarak güvenli **128-bit (16 bayt) rastgele Salt** üretilir.
- Parola ve Salt, **100.000 iterasyonlu PBKDF2-HMAC-SHA256** fonksiyonundan geçirilerek 256-bit (veya CBC+HMAC için 512-bit) anahtar materyali elde edilir.

### ⚡ B. AES-256-GCM (Galois/Counter Mode)
- **Anahtar Boyutu:** 256-bit (32 bayt)
- **Nonce / IV:** Her işlemde rastgele üretilen 96-bit (12 bayt)
- **Bütünlük Doğrulama:** 128-bit (16 bayt) **GCM Authentication Tag**
- Hem şifreleme hem de veri bütünlüğü doğrulamasını (AEAD) donanım hızlandırmalı olarak tek adımda gerçekleştirir.

### 🧱 C. AES-256-CBC (Encrypt-then-MAC Yaklaşımı)
AES-CBC modu tek başına kullanıldığında veri bütünlüğünü garanti etmez (Padding Oracle saldırılarına açıktır). Bu nedenle uygulamamızda **Encrypt-then-MAC** mimarisi uygulanmıştır:
- **Bağımsız Çift Anahtar:** PBKDF2 ile türetilen 512-bit materyalin ilk 256-bit'i **AES-256 Şifreleme Anahtarı**, ikinci 256-bit'i ise bağımsız **HMAC-SHA256 Anahtarı** olarak ayrılır.
- **IV ve Dolgu:** 128-bit (16 bayt) kriptografik rastgele IV ve **PKCS#7 Padding** uygulanır.
- **HMAC-SHA256:** Şifreleme tamamlandıktan sonra tüm paket başlığı, Salt, IV ve Ciphertext üzerinden **256-bit (32 bayt) HMAC-SHA256** etiketi hesaplanarak pakete eklenir.

### 🧹 D. RAM (Bellek) Güvenliği
Şifreleme işlemi tamamlandığı anda, bellekte (RAM) bulunan düz metin, kullanıcı parolası ve türetilen anahtar kopyaları Windows `SecureZeroMemory` ve OpenSSL `OPENSSL_cleanse` fonksiyonları ile sıfırlanarak bellek dökümü (Memory Dump) saldırılarına karşı korunur.

---

## 📦 4. Sürümlenmiş Çıktı Paketi Formatları

Üretilen Base64 metinleri, şifre çözme (Decryption) aşamasında hangi sürüm ve algoritmayla üretildiğini kendi içinde taşıyan ikili (binary) bir paket yapısına sahiptir:

### 1️⃣ AES-256-GCM Paket Yapısı
```text
+---------------+---------------+---------------+---------------+---------------+--------------------+
| Sürüm (1 Bayt)| AlgoID (1Bayt)| Salt (16 Bayt)| Nonce(12 Bayt)|  Tag (16 Bayt)|     Ciphertext     |
|     0x01      |     0x01      |  PBKDF2 Salt  |   GCM 96-bit  |  GCM Auth Tag |  (Değişken Boyut)  |
+---------------+---------------+---------------+---------------+---------------+--------------------+