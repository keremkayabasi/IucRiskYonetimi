# A.5.18 Kontrol Uygulama Açıklaması: İşe giriş, görev değişikliği ve ayrılışta erişim haklarının yönetimi

**Doküman kodu:** YVB-KUA-002  
**Sürüm:** 1.0  
**Sahip:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.18 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.18
- **Kuruluşa özgü kontrol adı:** İşe giriş, görev değişikliği ve ayrılışta erişim haklarının yönetimi
- **Kontrol sahibi:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü (hayali)
- **Bağlantılı riskler:** RSK-008
- **SoA durumu:** Uygulanabilir, Uygulandı (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-008 (ayrılan personel hesaplarının açık kalması, doğal 12), iç tetkik bulgusu BUL-001 ve DUF-002

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Ayrılış ve görev değişikliği İK tarafından EBYS iş akışına girilir; iş akışı otomatik olarak BİM'e görev açar. Hesap en geç 1 iş günü içinde kapatılır veya yetkiler yeni göreve göre düzenlenir. |
| Rol | İK personel işlemleri sorumlusu bildirimi girer; BT destek teknisyeni uygular; Sistem ve Ağ Yöneticisi aylık mutabakatı yapar. |
| Teknik ayar | EBYS 'Personel Hareket Bildirimi' iş akışı (02.12.2026'da devreye alındı); etki alanında devre dışı hesaplar 'Ayrılanlar' birimine taşınır. |
| Sıklık | Olay bazlı; her ayın ilk iş günü İK aktif personel listesi ile etki alanı hesap mutabakatı; çeyreklik ayrıcalıklı hesap gözden geçirmesi (KPI-01). |
| Üretilen kayıt | EBYS iş akışı kayıtları (KAN-003), aylık hesap mutabakat raporu (KAN-004). |

## Kanıtlar

KAN-003, KAN-004 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.5.18_Test_Formu.md` (test tarihi 10.12.2026, sonuç: **Etkili**)
