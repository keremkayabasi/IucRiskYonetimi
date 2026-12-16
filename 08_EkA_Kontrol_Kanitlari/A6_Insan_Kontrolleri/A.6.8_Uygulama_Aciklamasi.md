# A.6.8 Kontrol Uygulama Açıklaması: Personelin güvenlik olaylarını bildirmesi

**Doküman kodu:** YVB-KUA-006  
**Sürüm:** 1.0  
**Sahip:** Z. Arslan, BGYS Yöneticisi  
**Onaylayan:** E. Aksoy, Bilgi İşlem Müdürü (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.6.8 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.6.8
- **Kuruluşa özgü kontrol adı:** Personelin güvenlik olaylarını bildirmesi
- **Kontrol sahibi:** Z. Arslan, BGYS Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-011, RSK-003
- **SoA durumu:** Uygulanabilir, Uygulandı (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-011, RSK-003, GRK-11 (çalışanların bildirim kanalı beklentisi)

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Tek bildirim kanalı: BİM destek hattı (dahili 4444), bilgiguvenligi@ adresi ve e-posta istemcisindeki bildirim düğmesi; bildirimde bulunan personel cezalandırılmaz. |
| Rol | Tüm personel bildirir; BT destek teknisyeni kaydeder; BGYS Yöneticisi önceliklendirir. |
| Teknik ayar | Bildirim düğmesi tüm Outlook istemcilerine dağıtıldı; destek hattı mesai dışında nöbet telefonuna yönlenir. |
| Sıklık | Sürekli; eğitimde ve çeyreklik duyuruyla hatırlatılır. |
| Üretilen kayıt | Bildirim kanalı duyurusu ve ekran görüntüsü (KAN-011), olay kaydı OLY-001 (KAN-012). |

## Kanıtlar

KAN-011, KAN-012 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.6.8_Test_Formu.md` (test tarihi 05.12.2026, sonuç: **Etkili**)
