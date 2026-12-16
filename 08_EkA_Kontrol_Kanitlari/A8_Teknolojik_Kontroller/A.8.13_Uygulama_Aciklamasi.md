# A.8.13 Kontrol Uygulama Açıklaması: İzole yedekleme ağı ve aylık geri yükleme testi

**Doküman kodu:** YVB-KUA-011  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.13 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.13
- **Kuruluşa özgü kontrol adı:** İzole yedekleme ağı ve aylık geri yükleme testi
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-002, RSK-005, RSK-016
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-002 (fidye yazılımı, doğal 20 - kritik), RSK-005, HDF-03

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Yedekleme ve Geri Yükleme Prosedürü (YVB-PRC-002): kritik sistemlerde günlük yedek ve saatlik veri tabanı işlem günlüğü; yedek depolama izole yedekleme ağında; haftalık şifreli bina dışı kopya; her ay geri yükleme testi (örneklem), her çeyrekte tam sistem geri yüklemesi. |
| Rol | Sistem ve Ağ Yöneticisi yedekleri ve testleri yürütür; Uygulama Uzmanı veri tabanı geri yüklemesinin doğruluğunu kontrol eder; BGYS Yöneticisi aylık raporu inceler. |
| Teknik ayar | Yedek NAS 07.12.2026'da ayrı VLAN'a taşındı; erişim yalnızca yedekleme sunucusundan; NAS etki alanından çıkarıldı, ayrı MFA'lı yönetici hesabı var. |
| Sıklık | Yedek günlük; bina dışı kopya haftalık; geri yükleme testi aylık. |
| Üretilen kayıt | Yedekleme yapılandırma özeti ve ağ erişim testi (KAN-021), geri yükleme test kayıtları (KAN-022). |

## Kanıtlar

KAN-021, KAN-022 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.8.13_Test_Formu.md` (test tarihi 14.12.2026, sonuç: **Etkili**)
