# Bilişim Sistemleri Altyapı ve Teknolojileri
## Dönem Ödevi – Bilişim Kulübü Sunucusu

**Ad Soyad:** Beyza Turan  
**İşletim Sistemi:** Ubuntu (WSL)  
**Web Sunucusu:** Nginx  
**Port:** 8045

### Adım 1 – Makineyi Tanıma
Linux sisteminin donanım ve ağ bilgileri incelendi. Bellek, disk kullanımı, işlemci çekirdeği ve IP adresleri görüntülendi.

### Adım 2 – Kulüp Klasörü
Kulüp isimli grup oluşturuldu ve kullanıcı bu gruba eklendi. `/srv/kulup` klasörü oluşturularak sahiplik ve erişim izinleri düzenlendi.

### Adım 3 – Web Sunucusu
Nginx kuruldu ve yapılandırıldı. Sunucunun 8045 portunda çalışması ve `/srv/kulup` klasöründen yayın yapması sağlandı.

### Adım 4 – Duyuru Betiği
Duyuruları HTML sayfasına dönüştüren `duyuru.sh` betiği oluşturuldu. Cron kullanılarak betiğin her 5 dakikada bir otomatik çalışması sağlandı.

### Adım 5 – Ağ Kontrolü
Sunucunun 8045 portunu dinlediği kontrol edildi. Curl komutuyla HTTP yanıtı test edildi ve tarayıcıdan web sayfasına erişildi.

### Adım 6 – Sistem Günlükleri
Nginx servis günlükleri ve erişim günlükleri incelendi. Sunucuya gelen HTTP istekleri kontrol edildi.

### Adım 7 – Yedekleme
`/srv/kulup` klasörünün tarihli ve sıkıştırılmış yedeği oluşturuldu. Arşiv içeriği kontrol edildi.

### Yapay Zekâ Kullanımı
Yapay zekâdan Linux komutlarını anlamak, karşılaşılan hataları gidermek ve uygulama adımlarını öğrenmek amacıyla yararlanılmıştır. Komutlar kullanıcı tarafından çalıştırılmış ve çıktıları kontrol edilmiştir.

