# A.6.3 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-005  
**Sürüm:** 1.0  
**Sahip:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 12.12.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.6.3 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.6.3
- **Kuruluşa özgü kontrol adı:** Bilgi güvenliği farkındalık eğitimi ve oltalama simülasyonu
- **Kontrol sahibi:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü (hayali)
- **Bağlantılı riskler:** RSK-003
- **SoA durumu:** Kısmen
- **Test tarihi:** 12.12.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.6.3_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Eğitimin hedef kitleye ulaştığını ve davranışta ölçülebilir iyileşme sağladığını doğrulamak.
- **Yöntem:** Kayıt incelemesi ve iki simülasyonun sonuçlarının karşılaştırılması.
- **Örneklem:** Bilgisayar kullanan 240 personelin tamamı.

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Eğitim tamamlama oranı 31.12.2026 ara hedefi olan %80'e ulaşmış | KAN-009 | 194/240 = %81. Uygun. |
| 2 | İkinci simülasyonda tıklama oranı ilkine göre en az %25 düşmüş | KAN-010 | %27'den %14'e (%48 düşüş). Uygun. |
| 3 | Şüpheli e-posta bildirme oranı artmış | KAN-010 | %3'ten %19'a. Uygun. |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Ara hedefler karşılandı. Yıllık hedefler (%95 eğitim, %10'un altında tıklama) için süreç devam ediyor; SoA durumu bu nedenle 'Kısmen'.

**Bulgu veya düzeltici faaliyet:** Eğitime katılmayan 46 kişi için Ocak 2027 telafi oturumları (HDF-02).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 12.12.2026 |
| Kontrol sahibi | D. Aydın, İnsan Kaynakları ve Eğitim Müdürü (hayali) | Sonuç kabul edildi | 12.12.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 12.12.2026 |
