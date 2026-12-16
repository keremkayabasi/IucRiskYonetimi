# A.8.8 Kontrol Uygulama Açıklaması: Teknik zafiyet ve desteği bitmiş sistem yönetimi

**Doküman kodu:** YVB-KUA-010  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.8 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.8
- **Kuruluşa özgü kontrol adı:** Teknik zafiyet ve desteği bitmiş sistem yönetimi
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-009, RSK-001
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-009 (yamasız, desteği bitmiş veya unutulmuş sistemler, doğal 16), İH-08

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Çeyreklik iç ağ taraması (mesai dışında, onaylı planla); kritik yamalar 30 gün içinde; desteği bitmiş sistem üretimde tutulamaz, istisna yalnızca Komite onayıyla ve yalıtılmış ağda. |
| Rol | Sistem ve Ağ Yöneticisi taramayı ve yamaları yürütür; varlık sahipleri yama penceresini onaylar; BGYS Yöneticisi sonuçları envanterle karşılaştırır. |
| Teknik ayar | Açık kaynak zafiyet tarayıcısı; merkezi yama yönetimi; varlık envanterinde 'Destek_Bitis_Tarihi' alanı (DUF-001 sonrası). |
| Sıklık | Tarama çeyreklik; yama aylık; envanter mutabakatı her taramada. |
| Üretilen kayıt | Tarama özet raporu (KAN-019), sunucu kapatma ve disk imha tutanağı (KAN-020), aylık yama raporu (KPI-03). |

## Kanıtlar

KAN-019 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.8.8_Test_Formu.md` (test tarihi 18.11.2026, sonuç: **Kısmen etkili**)
