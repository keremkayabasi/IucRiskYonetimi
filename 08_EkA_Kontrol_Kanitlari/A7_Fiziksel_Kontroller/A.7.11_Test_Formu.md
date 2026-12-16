# A.7.11 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-008  
**Sürüm:** 1.0  
**Sahip:** R. Polat, Destek Hizmetleri Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 19.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.7.11 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.7.11
- **Kuruluşa özgü kontrol adı:** Sistem odası soğutma ve enerji altyapısının sürekliliği
- **Kontrol sahibi:** R. Polat, Destek Hizmetleri Müdürü (hayali)
- **Bağlantılı riskler:** RSK-006
- **SoA durumu:** Kısmen
- **Test tarihi:** 19.11.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.7.11_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Soğutma veya enerji kesintisinde sistem odasının hizmeti sürdürebildiğini doğrulamak.
- **Yöntem:** Yeniden uygulama: kontrollü elektrik kesme testi ve klimanın 30 dakika kapatılması (mesai dışı, onaylı plan).
- **Örneklem:** Tek test senaryosu; ölçümler 1 dakikalık aralıklarla.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Şebeke kesildiğinde jeneratör 2 dk içinde devreye girer; UPS kesintisiz besler | KAN-016 | Jeneratör 40 sn'de devreye girdi. Uygun. |
| 2 | Sıcaklık 27 °C'yi geçtiğinde 5 dk içinde SMS alarmı gelir | KAN-015 | Eşik aşıldıktan 1 dk sonra 3/3 alıcıya SMS geldi. Uygun. |
| 3 | Klima arızasında oda sıcaklığı 30 dk boyunca 32 °C'nin altında kalır | KAN-015 | Klima kapatıldıktan 20 dk sonra 31 °C, 26. dk'da 32,5 °C. Test güvenlik eşiğinde durduruldu. Uygun değil. |

## Değerlendirme

**Sonuç:** Kısmen etkili

**Gerekçe:** Enerji sürekliliği ve alarm etkin. Ancak yedek klima olmadığı için soğutma kaybı yarım saat içinde donanımı riske sokuyor. Bu durum uygunsuzluk değil, risk işleme planında (RIP-006) zaten tanımlı ve henüz kaynak bekleyen bir eylemdir.

**Bulgu veya düzeltici faaliyet:** Yedek klima alımı için bütçe kararı YGG-002 (10.12.2026) alındı; kurulum ve tekrar testi 31.03.2027. Bu arada sıcaklık alarmında kritik olmayan sanal sunucuları kapatma sırası prosedüre eklendi.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 19.11.2026 |
| Kontrol sahibi | R. Polat, Destek Hizmetleri Müdürü (hayali) | Sonuç kabul edildi | 19.11.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 19.11.2026 |
