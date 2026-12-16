# A.5.19 Kontrol Uygulama Açıklaması: Tedarikçi uzaktan erişiminin ve güvenlik şartlarının yönetimi

**Doküman kodu:** YVB-KUA-003  
**Sürüm:** 1.0  
**Sahip:** E. Aksoy, Bilgi İşlem Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.19 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.19
- **Kuruluşa özgü kontrol adı:** Tedarikçi uzaktan erişiminin ve güvenlik şartlarının yönetimi
- **Kontrol sahibi:** E. Aksoy, Bilgi İşlem Müdürü (hayali)
- **Bağlantılı riskler:** RSK-004
- **SoA durumu:** Uygulanabilir, Uygulandı (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-004 (tedarikçi VPN hesabının kötüye kullanımı, doğal 15), GRK-08, DH-08 (tek tedarikçiye bağımlılık)

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | Kritik tedarikçiler (TED-001, TED-002, TED-003) yıllık değerlendirilir. TED-001 erişimi yalnızca EBYS talep formuyla, en fazla 8 saat süreli açılır. Sözleşmeye bilgi güvenliği eki eklenmiştir: gizlilik, 24 saat içinde olay bildirimi, alt yüklenici onayı, denetim hakkı. |
| Rol | Tedarikçi yetkilisi talep eder; Bilgi İşlem Müdürü onaylar; BİM nöbetçisi hesabı açar ve kapatır; BGYS Yöneticisi aylık kayıt incelemesi yapar. |
| Teknik ayar | Tedarikçi personeline kişiye özel VPN hesabı ve MFA; hesaplar varsayılan olarak devre dışı; yalnızca BBYS sunucularına erişim kuralı. |
| Sıklık | Talep bazlı açma ve kapatma; aylık kayıt incelemesi; yıllık tedarikçi değerlendirmesi. |
| Üretilen kayıt | İmzalı sözleşme eki (KAN-005), uzaktan erişim talep ve oturum kayıtları (KAN-006), tedarikçi değerlendirme kaydı. |

## Kanıtlar

KAN-005, KAN-006 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.5.19_Test_Formu.md` (test tarihi 15.12.2026, sonuç: **Etkili**)
