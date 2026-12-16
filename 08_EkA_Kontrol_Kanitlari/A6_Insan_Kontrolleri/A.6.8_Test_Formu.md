# A.6.8 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-006  
**Sürüm:** 1.0  
**Sahip:** Z. Arslan, BGYS Yöneticisi  
**Onaylayan:** E. Aksoy, Bilgi İşlem Müdürü (hayali)  
**Yayın tarihi:** 05.12.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.6.8 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.6.8
- **Kuruluşa özgü kontrol adı:** Personelin güvenlik olaylarını bildirmesi
- **Kontrol sahibi:** Z. Arslan, BGYS Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-011, RSK-003
- **SoA durumu:** Uygulandı
- **Test tarihi:** 05.12.2026
- **Test eden:** E. Aksoy, Bilgi İşlem Müdürü (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.6.8_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Bildirim kanallarının erişilebilir olduğunu ve bildirimlerin zamanında kayda alındığını doğrulamak.
- **Yöntem:** Gözlem ve yeniden uygulama (test bildirimi) ile kayıt incelemesi.
- **Örneklem:** 3 kanalın her birinden 1 test bildirimi; Kasım ayındaki gerçek bildirimler (OLY-001 dahil 7 bildirim).

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Üç kanal da çalışıyor; mesai dışı çağrı nöbet telefonuna gidiyor | KAN-011 | 3/3 kanal çalıştı; mesai dışı test çağrısı 1 dk'da yanıtlandı. Uygun. |
| 2 | Bildirimler 1 saat içinde kayda alınmış | KAN-012 | 7/7 bildirim 1 saat içinde kaydedildi (OLY-001: 20 dk). Uygun. |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Kanallar erişilebilir ve bildirimler hedef sürede kaydediliyor.

**Bulgu veya düzeltici faaliyet:** Yok.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Test tamamlandı | 05.12.2026 |
| Kontrol sahibi | Z. Arslan, BGYS Yöneticisi (hayali) | Sonuç kabul edildi | 05.12.2026 |
| Onaylayan | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Onay | 05.12.2026 |
