# A.8.8 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-010  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 18.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.8 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.8
- **Kuruluşa özgü kontrol adı:** Teknik zafiyet ve desteği bitmiş sistem yönetimi
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-009, RSK-001
- **SoA durumu:** Kısmen
- **Test tarihi:** 18.11.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.8.8_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Ağdaki tüm sistemlerin envanterde kayıtlı, destekli ve yamalarının güncel olduğunu doğrulamak.
- **Yöntem:** Yeniden uygulama (iç ağ taraması) ve tarama sonuçlarının varlık envanteriyle mutabakatı.
- **Örneklem:** Sunucu ağı ve DMZ'nin tamamı (31 sunucu/cihaz); kullanıcı ağından rastgele 30 bilgisayar.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Taramada bulunan tüm sunucular envanterde kayıtlı | KAN-019 | 31 sunucudan 30'u kayıtlı. 1 fiziksel sunucu envanterde yok: Windows Server 2008 R2, eski ruhsat arşiv sorgu uygulaması. Uygun değil. |
| 2 | Üretici desteği bitmiş işletim sistemi yok | KAN-019 | 1 adet (aynı sunucu; üretici desteği 2020'de bitmiş). Uygun değil. |
| 3 | Kritik yamalar 30 gün içinde uygulanmış | KAN-019 | Sunucularda %97, örneklem bilgisayarlarda 30/30. Uygun. |

## Değerlendirme

**Sonuç:** Kısmen etkili

**Gerekçe:** Yama süreci etkin. Ancak envanter dışında kalmış ve desteği bitmiş bir sunucu, kontrolün 'tüm varlıkları kapsama' amacına ulaşamadığını gösterdi. Anlık düzeltme: sunucu test günü yalıtılmış VLAN'a alındı. 09.12.2026'da veriler VAR-005'e taşındı, sunucu kapatıldı ve diski imha edildi (KAN-020).

**Bulgu veya düzeltici faaliyet:** DUF-001 açıldı (kök neden: hizmet ve sistem sonlandırma süreci yok; envanterde destek bitiş bilgisi tutulmuyor). Benzer durum araması A.8.20 testiyle yapıldı. Etkinlik kontrolü Mart 2027 taramasında.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 18.11.2026 |
| Kontrol sahibi | B. Çelik, Sistem ve Ağ Yöneticisi (hayali) | Sonuç kabul edildi | 18.11.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 18.11.2026 |
