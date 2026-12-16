# A.6.3 Kontrol Uygulama Açıklaması: Bilgi güvenliği farkındalık eğitimi ve oltalama simülasyonu

**Doküman kodu:** YVB-KUA-005  
**Sürüm:** 1.0  
**Sahip:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.6.3 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.6.3
- **Kuruluşa özgü kontrol adı:** Bilgi güvenliği farkındalık eğitimi ve oltalama simülasyonu
- **Kontrol sahibi:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü (hayali)
- **Bağlantılı riskler:** RSK-003
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-003 (oltalama ile kimlik bilgisi çalınması, doğal 12), HDF-02, GRK-11

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Tüm personel için yılda bir 45 dakikalık yüz yüze eğitim; yeni personel için işe girişte; BİM için yıllık teknik eğitim. |
| Rol | İK eğitimi planlar ve kayıt tutar; BGYS Yöneticisi içeriği hazırlar ve eğitimi verir; Sistem ve Ağ Yöneticisi oltalama simülasyonunu yürütür. |
| Teknik ayar | Açık kaynak oltalama simülasyon aracı (iç ağda), e-postalarda 'şüpheli e-postayı bildir' düğmesi. |
| Sıklık | Eğitim yıllık; simülasyon çeyreklik. |
| Üretilen kayıt | Eğitim kaydı EGT-001 ve imzalı katılım listesi (KAN-009), simülasyon raporları (KAN-010). |

## Kanıtlar

KAN-009, KAN-010 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.6.3_Test_Formu.md` (test tarihi 12.12.2026, sonuç: **Etkili**)
