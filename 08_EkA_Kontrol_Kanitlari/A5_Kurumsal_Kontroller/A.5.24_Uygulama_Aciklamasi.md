# A.5.24 Kontrol Uygulama Açıklaması: Olay müdahale hazırlığı ve Kurumsal SOME

**Doküman kodu:** YVB-KUA-004  
**Sürüm:** 1.0  
**Sahip:** Z. Arslan, BGYS Yöneticisi  
**Onaylayan:** E. Aksoy, Bilgi İşlem Müdürü (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.24 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.24
- **Kuruluşa özgü kontrol adı:** Olay müdahale hazırlığı ve Kurumsal SOME
- **Kontrol sahibi:** Z. Arslan, BGYS Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-011, RSK-002
- **SoA durumu:** Uygulanabilir, Uygulandı (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-011 (olayın geç tespiti ve yasal bildirim süresinin kaçırılması, doğal 12), GRK-04 (KVKK 72 saat), GRK-06 (7545 sayılı Kanun, SOME)

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Olay Müdahale Prosedürü (YVB-PRC-003): 4 öncelik seviyesi, bildirim karar ağacı (KVKK ve Siber Güvenlik Başkanlığı/USOM), yetkili makam iletişim listesi. |
| Rol | BGYS Yöneticisi Kurumsal SOME sorumlusudur; Sistem ve Ağ Yöneticisi ve Uygulama Uzmanı SOME üyeleridir; KVKK İrtibat Kişisi bildirim kararına katılır. |
| Teknik ayar | 7/24 nöbet telefonu, olay kayıt şablonu (05_Isletim/04_Olay_Kaydi.csv). |
| Sıklık | Yılda iki masa başı tatbikat; prosedürün yıllık gözden geçirilmesi. |
| Üretilen kayıt | SOME görevlendirme onayı ve prosedür (KAN-007), tatbikat raporu (KAN-008). |

## Kanıtlar

KAN-007, KAN-008 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.5.24_Test_Formu.md` (test tarihi 27.11.2026, sonuç: **Etkili**)
