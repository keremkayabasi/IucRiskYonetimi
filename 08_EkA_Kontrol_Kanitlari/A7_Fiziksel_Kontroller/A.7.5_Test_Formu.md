# A.7.5 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-007  
**Sürüm:** 1.0  
**Sahip:** R. Polat, Destek Hizmetleri Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 20.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.7.5 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.7.5
- **Kuruluşa özgü kontrol adı:** Sistem odasının taşkın ve su baskınına karşı korunması
- **Kontrol sahibi:** R. Polat, Destek Hizmetleri Müdürü (hayali)
- **Bağlantılı riskler:** RSK-005
- **SoA durumu:** Kısmen
- **Test tarihi:** 20.11.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.7.5_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Su baskını erken uyarısının çalıştığını ve ekipmanın zemin seviyesindeki suya karşı korunduğunu doğrulamak.
- **Yöntem:** Yeniden uygulama (sensöre kontrollü su teması) ve gözlem.
- **Örneklem:** 2 sensörün ikisi de; 6 kabinin tamamı.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Sensör su temasından sonra 2 dk içinde 3 alıcıya SMS gönderir | KAN-013 | Sensör 1: 50 sn, sensör 2: 1 dk 10 sn; 3/3 alıcıya ulaştı. Uygun. |
| 2 | Tüm kabinler zeminden en az 15 cm yüksekte | KAN-014 | 6/6 kabin 15 cm platform üzerinde. Uygun. |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Erken uyarı ve yükseltme önlemleri tasarlandığı gibi çalışıyor. Sistem odasının bodrumda olması yapısal bir risk olarak devam ediyor; bu risk RSK-005 kapsamında Komite tarafından kabul edildi ve RIP-018 ile ikincil ortam planlandı.

**Bulgu veya düzeltici faaliyet:** Yok (yapısal risk RSK-005/RIP-018 ile izleniyor).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 20.11.2026 |
| Kontrol sahibi | R. Polat, Destek Hizmetleri Müdürü (hayali) | Sonuç kabul edildi | 20.11.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 20.11.2026 |
