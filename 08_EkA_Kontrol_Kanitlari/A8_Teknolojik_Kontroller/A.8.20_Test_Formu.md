# A.8.20 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-012  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 02.12.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.20 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.20
- **Kuruluşa özgü kontrol adı:** Güvenlik duvarı kural gözden geçirmesi ve dış port denetimi
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-009, RSK-012
- **SoA durumu:** Kısmen
- **Test tarihi:** 02.12.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.8.20_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** İnternete yalnızca onaylı servislerin açık olduğunu ve kuralların sahipli ve güncel olduğunu doğrulamak.
- **Yöntem:** Yeniden uygulama (internet tarafından port taraması) ve kural tabanının tam incelemesi.
- **Örneklem:** Belediyenin genel IP bloğunun tamamı; 47 güvenlik duvarı kuralının tamamı.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Dışarıya yalnızca onaylı listedeki portlar açık | KAN-023 | Onaylı 2 servisin yanında, onaylı listede olmayan 1 dosya aktarım (FTP) portu açık. 2025'te sonlandırılan toplu tahakkuk aktarım hizmetine ait NAT kuralı kaldırılmamış. Uygun değil. |
| 2 | Her kuralın sahibi ve amacı tanımlı | KAN-023 | 47 kuraldan 41'i uygun; 6 kuralın açıklaması veya sahibi boş. Uygun değil. |
| 3 | Kural değişiklikleri değişiklik kaydıyla yapılmış | KAN-024 | Son 3 aydaki 5 değişikliğin 5'i kayıtlı. Uygun. |

## Değerlendirme

**Sonuç:** Kısmen etkili

**Gerekçe:** Değişiklik kaydı disiplini var. Ancak sonlandırılan bir hizmetin kuralı açık kalmış ve kural sahipliği eksik. Anlık düzeltme: FTP kuralı test günü devre dışı bırakıldı (KAN-024), 6 kuralın sahibi 09.12.2026'ya kadar tamamlandı.

**Bulgu veya düzeltici faaliyet:** DUF-001'e eklendi: A.8.8 bulgusuyla ortak kök neden (hizmet ve sistem sonlandırma süreci yok). Hizmet ve Sistem Sonlandırma İş Akışı (YVB-WFL-001) hazırlandı.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 02.12.2026 |
| Kontrol sahibi | B. Çelik, Sistem ve Ağ Yöneticisi (hayali) | Sonuç kabul edildi | 02.12.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 02.12.2026 |
