# A.8.20 Kontrol Uygulama Açıklaması: Güvenlik duvarı kural gözden geçirmesi ve dış port denetimi

**Doküman kodu:** YVB-KUA-012  
**Sürüm:** 1.0  
**Sahip:** B. Çelik, Sistem ve Ağ Yöneticisi  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 15.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.8.20 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.8.20
- **Kuruluşa özgü kontrol adı:** Güvenlik duvarı kural gözden geçirmesi ve dış port denetimi
- **Kontrol sahibi:** B. Çelik, Sistem ve Ağ Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-009, RSK-012
- **SoA durumu:** Uygulanabilir, Kısmen (03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv)

## Seçim dayanağı

RSK-009 (unutulmuş servisler, doğal 16), RSK-012; DUF-001 benzer durum araması

## Uygulama tasarımı

| Unsur | Yeşilvadi Belediyesi'ndeki uygulama |
|---|---|
| Kural | İnternete açık portlar yalnızca 'Onaylı Dış Servis Listesi'ndekilerdir (portal HTTPS ve VPN). Her güvenlik duvarı kuralının sahibi, amacı ve bitiş tarihi olur. Kurallar çeyreklik gözden geçirilir ve dışarıdan port taraması yapılır. |
| Rol | Sistem ve Ağ Yöneticisi kuralları yönetir; Bilgi İşlem Müdürü kural değişikliklerini onaylar; BGYS Yöneticisi gözden geçirmeye katılır. |
| Teknik ayar | UTM'de kural açıklama alanı zorunlu; kural değişiklikleri değişiklik kaydına bağlı. |
| Sıklık | Çeyreklik gözden geçirme ve dış tarama; her hizmet sonlandırmada (YVB-WFL-001). |
| Üretilen kayıt | Kural gözden geçirme ve dış tarama özeti (KAN-023), kural devre dışı bırakma değişiklik kaydı (KAN-024). |

## Kanıtlar

KAN-023, KAN-024 (01_Kanit_Indeksi.csv)

## Etkinlik testi

Test formu: `A.8.20_Test_Formu.md` (test tarihi 02.12.2026, sonuç: **Kısmen etkili**)
