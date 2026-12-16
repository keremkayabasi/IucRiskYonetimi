# A.8.5 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-009  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 26.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.5 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.5
- **Kuruluşa özgü kontrol adı:** Uzaktan ve yönetici erişimlerinde çok etkenli kimlik doğrulama
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-004, RSK-003
- **SoA durumu:** Kısmen
- **Test tarihi:** 26.11.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.8.5_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Kapsamdaki tüm hesaplarda MFA'nın zorunlu olduğunu ve atlatılamadığını doğrulamak.
- **Yöntem:** Yapılandırma kontrolü ve yeniden uygulama (MFA'sız oturum açma denemesi).
- **Örneklem:** 9 VPN hesabının tamamı (7 BİM, 2 tedarikçi); 6 yönetici hesabının tamamı.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Tüm VPN hesaplarında MFA kaydı var | KAN-018 | 9/9. Uygun. |
| 2 | MFA kodu olmadan VPN oturumu açılamaz | KAN-017 | Deneme reddedildi. Uygun. |
| 3 | Yönetici hesapları MFA'lı ve günlük işlerde kullanılmıyor | KAN-018 | 6/6 MFA'lı; son 30 günde yönetici hesabıyla e-posta oturumu yok. Uygun. |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Test edilen kapsamda (VPN ve yönetici hesapları) kontrol etkin. E-posta MFA'sı henüz kapsam dışı olduğundan SoA durumu 'Kısmen'.

**Bulgu veya düzeltici faaliyet:** E-posta MFA'sı RIP-003 kapsamında (30.06.2027).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 26.11.2026 |
| Kontrol sahibi | B. Çelik, Sistem ve Ağ Yöneticisi (hayali) | Sonuç kabul edildi | 26.11.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 26.11.2026 |
