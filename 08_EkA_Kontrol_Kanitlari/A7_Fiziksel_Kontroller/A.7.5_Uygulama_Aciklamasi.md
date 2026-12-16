# A.7.5 Kontrol Uygulama Açıklaması: Sistem odasının taşkın ve su baskınına karşı korunması

**Doküman kodu:** YVB-KUA-007  
**Sürüm:** 1.0  
**Sahip:** R. Polat, Destek Hizmetleri Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.7.5 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.7.5
- **Kuruluşa özgü kontrol adı:** Sistem odasının taşkın ve su baskınına karşı korunması
- **Kontrol sahibi:** R. Polat, Destek Hizmetleri Müdürü (hayali)
- **Bağlantılı riskler:** RSK-005
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-005 (sistem odasında su baskını, doğal 15), iklim değerlendirmesi (YVB-DOC-003), GRK-12 (iklim uyum eylem planı)

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Sistem odasında su sensörü, sensör alarmında 3 kişiye SMS; tüm kabinler zeminden en az 15 cm yükseltilmiş; meteoroloji turuncu/kırmızı uyarısında Destek Hizmetleri nöbetçisi drenaj pompalarını kontrol eder. |
| Rol | Destek Hizmetleri Müdürlüğü sensörlerin ve drenajın bakımından; BİM alarm alıcılarının güncelliğinden sorumludur. |
| Teknik ayar | 2 adet su sensörü (kabin önü ve kapı eşiği), ortam izleme cihazı üzerinden SMS. |
| Sıklık | Sensör testi 6 ayda bir; drenaj bakımı yıllık ve yağış mevsimi öncesi. |
| Üretilen kayıt | Sensör test tutanağı (KAN-013), kabin yükseltme tutanağı ve fotoğrafı (KAN-014). |

## Kanıtlar

KAN-013, KAN-014 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.7.5_Test_Formu.md` (test tarihi 20.11.2026, sonuç: **Etkili**)
