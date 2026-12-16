# A.5.15 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-001  
**Sürüm:** 1.0  
**Sahip:** E. Aksoy, Bilgi İşlem Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 25.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.15 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.15
- **Kuruluşa özgü kontrol adı:** Rol bazlı erişim kontrolü ve yetki matrisi
- **Kontrol sahibi:** E. Aksoy, Bilgi İşlem Müdürü (hayali)
- **Bağlantılı riskler:** RSK-007, RSK-010
- **SoA durumu:** Kısmen
- **Test tarihi:** 25.11.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.5.15_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Sosyal yardım modülü ve KPS yetkilerinin onaylı rol-yetki matrisiyle uyumlu olduğunu doğrulamak.
- **Yöntem:** Kayıt incelemesi ve örnekleme. BBYS'den alınan kullanıcı-rol listesi matrisle karşılaştırıldı.
- **Örneklem:** Sosyal yardım modülündeki 18 kullanıcının tamamı; 12 KPS yetkili kullanıcının tamamı.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Rol-yetki matrisi güncel ve Komite onaylı | KAN-001 | Matris 05.11.2026 tarihli, onaylı. Uygun. |
| 2 | Sosyal yardım modülündeki tüm kullanıcılar matristeki rollerde | KAN-001 | 18 kullanıcıdan 16'sı uygun. 2 kullanıcı (İmar Müdürlüğü'ne geçmiş personel) eski 'İnceleyici' yetkisini korumuş. Uygun değil. |
| 3 | KPS yetkili kullanıcıların tamamı için güncel taahhütname ve görev gerekçesi var | KAN-002 | 12/12 uygun. |
| 4 | Ekim ayı KPS sorgu logu incelenmiş ve imzalı | KAN-002 | İnceleme yapılmış, amaç dışı sorgu bulunmamış. Uygun. |

## Değerlendirme

**Sonuç:** Kısmen etkili

**Gerekçe:** Kontrol tasarımı uygun ve KPS tarafı etkin. Ancak görev değişikliğinde eski birim yetkisinin kaldırılmaması nedeniyle 2 kullanıcıda fazla yetki bulundu. Yetkiler test günü kaldırıldı (anlık düzeltme). Kök neden, görev değişikliği bildiriminin BİM'e ulaşmamasıdır; bu, iç tetkikte bulunan BUL-001 ile aynı nedendir.

**Bulgu veya düzeltici faaliyet:** DUF-002 (görev değişikliği ve ayrılış bildirim iş akışı) kapsamına alındı. Sosyal yardım rol yeniden tasarımı RIP-007 ile sürüyor (28.02.2027).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 25.11.2026 |
| Kontrol sahibi | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Sonuç kabul edildi | 25.11.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 25.11.2026 |
