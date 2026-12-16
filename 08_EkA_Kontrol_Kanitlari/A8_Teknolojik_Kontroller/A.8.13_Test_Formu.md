# A.8.13 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-011  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 14.12.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.13 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.13
- **Kuruluşa özgü kontrol adı:** İzole yedekleme ağı ve aylık geri yükleme testi
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-002, RSK-005, RSK-016
- **SoA durumu:** Kısmen
- **Test tarihi:** 14.12.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.8.13_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Yedeklerin saldırgandan yalıtıldığını ve gerçekten geri yüklenebildiğini doğrulamak.
- **Yöntem:** Yeniden uygulama (kullanıcı ve sunucu ağından yedek ağına erişim denemesi) ve geri yükleme kayıtlarının incelenmesi.
- **Örneklem:** Erişim denemesi 2 kaynak ağdan; Kasım ve Aralık geri yükleme testlerinin ikisi.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Kullanıcı ağından ve sunucu ağından NAS yönetim ve paylaşım portlarına erişilemez | KAN-021 | İki ağdan da erişim engellendi. Uygun. |
| 2 | NAS etki alanı hesaplarıyla yönetilemez; yönetici hesabında MFA var | KAN-021 | Etki alanı hesabıyla giriş reddedildi; MFA aktif. Uygun. |
| 3 | Aylık geri yükleme testi yapılmış ve başarılı | KAN-022 | Kasım: BBYS veri tabanı test ortamına geri yüklendi, 2 sa 10 dk, tutarlılık kontrolü başarılı. Aralık: rastgele 20 dosya, 20/20 başarılı. Uygun. |
| 4 | Kritik sistemlerin bina dışı kopyası var | KAN-021 | 10 kritik sistemden 7'si (%70). Hedef 31.03.2027'de %100. Gözlem. |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Yalıtım ve geri yüklenebilirlik doğrulandı. Bina dışı kopyanın kapsamı henüz tamamlanmadı ve HDF-03 ile izleniyor; SoA durumu bu nedenle 'Kısmen'.

**Bulgu veya düzeltici faaliyet:** Kalan 3 sistemin bina dışı kopyası Ocak 2027 (RIP-002). İlk çeyreklik tam sistem geri yüklemesi Mart 2027.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 14.12.2026 |
| Kontrol sahibi | B. Çelik, Sistem ve Ağ Yöneticisi (hayali) | Sonuç kabul edildi | 14.12.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 14.12.2026 |
