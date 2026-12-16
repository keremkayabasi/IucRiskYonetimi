# A.5.19 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-003  
**Sürüm:** 1.0  
**Sahip:** E. Aksoy, Bilgi İşlem Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.12.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.19 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.19
- **Kuruluşa özgü kontrol adı:** Tedarikçi uzaktan erişiminin ve güvenlik şartlarının yönetimi
- **Kontrol sahibi:** E. Aksoy, Bilgi İşlem Müdürü (hayali)
- **Bağlantılı riskler:** RSK-004
- **SoA durumu:** Uygulandı
- **Test tarihi:** 15.12.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.5.19_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Tedarikçi erişimlerinin yalnızca onaylı taleplerle, süre sınırında ve MFA ile yapıldığını doğrulamak.
- **Yöntem:** Kayıt incelemesi. VPN oturum kayıtları ile EBYS talep kayıtları karşılaştırıldı.
- **Örneklem:** 15.11-14.12.2026 arasındaki tüm tedarikçi VPN oturumları (11 oturum).

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Sözleşme bilgi güvenliği eki iki tarafça imzalı | KAN-005 | 13.11.2026 tarihli ek imzalı. Uygun. |
| 2 | Her VPN oturumu için onaylı talep kaydı var | KAN-006 | 11/11 oturumun talebi var. Uygun. |
| 3 | Oturumlar talep süresi içinde kapatılmış | KAN-006 | 11/11 uygun; en uzun oturum 5 sa 40 dk. |
| 4 | Kalıcı açık tedarikçi hesabı yok | KAN-006 | Test günü tüm tedarikçi hesapları devre dışı. Uygun. |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Talep, süre ve MFA kurallarının tamamı örneklemde sağlandı.

**Bulgu veya düzeltici faaliyet:** Yok. Diğer tedarikçilerin sözleşme eki yenileme döneminde eklenecek (SoA A.5.20 kısmen).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 15.12.2026 |
| Kontrol sahibi | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Sonuç kabul edildi | 15.12.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 15.12.2026 |
