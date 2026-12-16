# A.7.11 Kontrol Uygulama Açıklaması: Sistem odası soğutma ve enerji altyapısının sürekliliği

**Doküman kodu:** YVB-KUA-008  
**Sürüm:** 1.0  
**Sahip:** R. Polat, Destek Hizmetleri Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.7.11 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.7.11
- **Kuruluşa özgü kontrol adı:** Sistem odası soğutma ve enerji altyapısının sürekliliği
- **Kontrol sahibi:** R. Polat, Destek Hizmetleri Müdürü (hayali)
- **Bağlantılı riskler:** RSK-006
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-006 (tek klima ve enerji kesintisi nedeniyle aşırı ısınma, doğal 16), İH-09, iklim değerlendirmesi, GRK-12

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Sistem odası sıcaklığı 27 °C'yi geçerse SMS alarmı; UPS ve jeneratör 6 ayda bir yük altında test edilir; klima yıllık bakımlı; yedek klima (N+1) YGG-002 ile onaylandı. |
| Rol | Destek Hizmetleri Müdürlüğü klima, UPS ve jeneratörden; Sistem ve Ağ Yöneticisi alarm alıcılarından ve kontrollü kapatma sırasından sorumludur. |
| Teknik ayar | Ortam izleme cihazına sıcaklık sensörü (11.11.2026); UPS kapasitesi 30 dk; jeneratör otomatik transfer. |
| Sıklık | Sürekli izleme; 6 ayda bir test; yıllık bakım. |
| Üretilen kayıt | Sıcaklık alarm testi ve klima arızası simülasyon kaydı (KAN-015), UPS-jeneratör test tutanağı (KAN-016). |

## Kanıtlar

KAN-015, KAN-016 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.7.11_Test_Formu.md` (test tarihi 19.11.2026, sonuç: **Kısmen etkili**)
