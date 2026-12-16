# A.8.5 Kontrol Uygulama Açıklaması: Uzaktan ve yönetici erişimlerinde çok etkenli kimlik doğrulama

**Doküman kodu:** YVB-KUA-009  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.5 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.5
- **Kuruluşa özgü kontrol adı:** Uzaktan ve yönetici erişimlerinde çok etkenli kimlik doğrulama
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-004, RSK-003
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-004 (tedarikçi hesabının ele geçirilmesi, doğal 15), RSK-003 (oltalama, doğal 12)

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | VPN ile bağlanan tüm hesaplar (BİM ve tedarikçi) ve tüm etki alanı yönetici hesapları MFA kullanır; e-posta için MFA 2027'de planlı. |
| Rol | Sistem ve Ağ Yöneticisi MFA kaydını ve politikayı yönetir; BGYS Yöneticisi çeyreklik kapsam raporunu inceler. |
| Teknik ayar | VPN geçidinde zaman tabanlı tek kullanımlık kod (TOTP) zorunlu; yönetici hesapları ayrı ve yalnızca yönetim istasyonlarından kullanılır. |
| Sıklık | Sürekli; çeyreklik kapsam raporu. |
| Üretilen kayıt | MFA yapılandırma özeti (KAN-017), MFA kapsam raporu (KAN-018). |

## Kanıtlar

KAN-017, KAN-018 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.8.5_Test_Formu.md` (test tarihi 26.11.2026, sonuç: **Etkili**)
