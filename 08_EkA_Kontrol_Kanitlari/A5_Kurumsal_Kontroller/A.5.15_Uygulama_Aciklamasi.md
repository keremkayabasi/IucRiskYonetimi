# A.5.15 Kontrol Uygulama Açıklaması: Rol bazlı erişim kontrolü ve yetki matrisi

**Doküman kodu:** YVB-KUA-001  
**Sürüm:** 1.0  
**Sahip:** E. Aksoy, Bilgi İşlem Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.15 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.15
- **Kuruluşa özgü kontrol adı:** Rol bazlı erişim kontrolü ve yetki matrisi
- **Kontrol sahibi:** E. Aksoy, Bilgi İşlem Müdürü (hayali)
- **Bağlantılı riskler:** RSK-007, RSK-010
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-007 (sosyal yardım verisine yetkisiz erişim, doğal 12), RSK-010 (KPS amaç dışı sorgu, doğal 12), GRK-01, GRK-07 (KPS protokolü)

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Erişim Kontrolü Politikası (YVB-POL-002): bilmesi gereken ve en az yetki ilkesi; yetki talebi birim müdürünün EBYS onayıyla yapılır. |
| Rol | Birim müdürü yetkiyi talep eder ve onaylar; Uygulama ve Veri Tabanı Destek Uzmanı BBYS'de tanımlar; Sistem ve Ağ Yöneticisi etki alanı gruplarını yönetir. |
| Teknik ayar | BBYS'de modül bazlı roller (ör. Sosyal Yardım - İnceleyici, Sosyal Yardım - Karar); KPS sorgu yetkisi ayrı rol; etki alanında birim grupları. |
| Sıklık | Talep anında tanımlama; çeyreklik yetki gözden geçirmesi (birim müdürü imzalı); KPS için aylık log incelemesi. |
| Üretilen kayıt | Rol-yetki matrisi (KAN-001), çeyreklik erişim gözden geçirme tutanağı (KAN-002), EBYS yetki talep kayıtları. |

## Kanıtlar

KAN-001, KAN-002 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.5.15_Test_Formu.md` (test tarihi 25.11.2026, sonuç: **Kısmen etkili**)
