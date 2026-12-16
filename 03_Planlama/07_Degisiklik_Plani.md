# BGYS Değişiklik Planı

**Doküman kodu:** YVB-PLN-001  
**Sürüm:** 1.1  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 28.10.2026  
**Gözden geçirme tarihi:** Değişiklik kapanışında  
**ISO 27001 ilişkisi:** 6.3

## Amaç

BGYS'de yapılacak değişikliklerin amacını, etkisini, kaynaklarını ve sistemin bütünlüğünü bozmadan nasıl uygulanacağını planlar. Bu belge, risk işleme planından doğan ve birden fazla birimi etkileyen bir değişikliği kayıt altına alır.

## Değişiklik talebi

- **Değişiklik ID:** DGS-PLN-001
- **Talep eden:** Bilgi İşlem Müdürü E. Aksoy (hayali)
- **Amaç:** BBYS tedarikçisinin (TED-001) uzaktan bakım erişimini sürekli açık, tek etkenli bir VPN hesabından **talep üzerine açılan, süreli, MFA'lı ve kayıt altına alınan** bir erişim modeline geçirmek.
- **Gerekçe:** RSK-004 doğal puanı 15 (yüksek). Tedarikçi hesabının ele geçirilmesi BBYS veri tabanına yönetici erişimi sağlar (GRK-08, RIP-004).

## Etki değerlendirmesi

| Etki alanı | Etki | Risk | Gerekli eylem |
|---|---|---|---|
| Kapsam | Kapsam değişmez; tedarikçi arayüzü yeniden tanımlanır | Yok | YVB-DOC-002 arayüz tablosu güncellendi |
| Roller | BİM nöbetçisi erişimi açma ve kapatmadan sorumlu olur; tedarikçide yetkili 2 kişi belirlenir | Acil arızada erişim gecikebilir | Acil durumda telefonla onay ve 15 dakika içinde açma kuralı; RACI güncellemesi |
| Dokümanlar | Tedarikçi sözleşmesine bilgi güvenliği eki; erişim talep formu | Sözleşme değişikliği tedarikçinin onayını gerektirir | Hukuk İşleri ile ek protokol (KAN-005) |
| Kontroller | A.5.19, A.5.20, A.8.5, A.8.2 kontrolleri güçlenir; SoA'da uygulama durumu güncellenir | Geçiş sırasında hizmet kesintisi | Geçiş 1 hafta paralel çalıştırma ile yapılır |
| Hizmet sürekliliği | Arıza müdahale süresi en fazla 15 dakika uzayabilir | Kritik arızada gecikme | Tedarikçi ile hizmet seviyesi yeniden teyit edildi |

## Uygulama ve geri dönüş

| Adım | Faaliyet | Sorumlu | Tarih | Kanıt |
|---|---|---|---|---|
| 1 | Tedarikçiye değişikliğin yazılı bildirimi ve sözleşme eki taslağı | Bilgi İşlem Müdürü, Hukuk İşleri | 01.11.2026 | EBYS yazısı |
| 2 | Tedarikçi personeli için bireysel hesaplar ve MFA kaydı | Sistem ve Ağ Yöneticisi | 05.11.2026 | KAN-017 |
| 3 | Erişim talep formu ve onay iş akışının EBYS'de tanımlanması | BGYS Yöneticisi | 07.11.2026 | KAN-006 |
| 4 | Paralel çalıştırma (eski ve yeni yöntem birlikte) | Sistem ve Ağ Yöneticisi | 08-14.11.2026 | Değişiklik kaydı |
| 5 | Eski sürekli açık hesabın devre dışı bırakılması | Sistem ve Ağ Yöneticisi | 15.11.2026 | KAN-006 |
| 6 | İlk ay erişim kayıtlarının gözden geçirilmesi | BGYS Yöneticisi | 15.12.2026 | KAN-006 |

**Geri dönüş koşulu:** Yeni modelde ilk iki hafta içinde kritik bir arızaya 1 saat içinde müdahale edilemezse eski hesap Komite Başkanı onayıyla en fazla 7 gün süreyle yeniden etkinleştirilir. Bu durum risk kaydına işlenir. (Uygulamada geri dönüş gerekmemiştir.)

**İletişim:** Değişiklik, BİM personeline ve Mali Hizmetler, İmar ve Sosyal Yardım müdürlüklerine EBYS duyurusuyla bildirilmiştir (iletişim planı ILT-004).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 26.10.2026 |
| Gözden geçiren | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Uygun | 27.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 28.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 26.10.2026 | İlk taslak | Z. Arslan |
| 1.0 | 28.10.2026 | Komite Başkanı onayı | Z. Arslan |
| 1.1 | 15.12.2026 | Uygulama sonuçları eklendi; geri dönüş gerekmedi | Z. Arslan |
