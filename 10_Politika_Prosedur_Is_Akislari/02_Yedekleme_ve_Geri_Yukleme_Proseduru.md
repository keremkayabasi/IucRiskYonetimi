# Yedekleme ve Geri Yükleme Prosedürü

**Doküman kodu:** YVB-PRC-002  
**Yönetim sistemi:** BGYS  
**Sürüm:** 1.1  
**Süreç sahibi:** Sistem ve Ağ Yöneticisi  
**Onaylayan:** Bilgi İşlem Müdürü  
**Yayın tarihi:** 05.11.2026  
**Gözden geçirme tarihi:** 05.11.2027  
**Üst politika:** YVB-POL-001  
**İlgili standart maddeleri:** Ek A A.8.13, A.8.22, A.5.30, A.7.10, A.8.24

## Amaç ve kapsam

Kritik ve önemli sistemlerin verilerinin, fidye yazılımı ve fiziksel felaketlere karşı **yalıtılmış, bina dışında ve geri yüklenebilir** biçimde yedeklenmesini sağlar (RSK-002, RSK-005, HDF-03). Prosedür, varlık envanterinde "Kritik" ve "Önemli" sınıftaki tüm sistemleri kapsar. "Düşük" sınıftakiler haftalık yedeklenir.

## Tanımlar ve girdiler

| Terim veya girdi | Açıklama | Kaynak |
|---|---|---|
| Yedekleme ağı | Yalnızca yedekleme sunucusunun yedek protokolüyle erişebildiği, kullanıcı ve sunucu ağından ayrı VLAN | KAN-021 |
| Bina dışı kopya | Şifreli harici diskte haftalık kopya; Ek Hizmet Binası kilitli dolabı | KAN-021 |
| Değiştirilemez kopya | Belirlenen süre boyunca silinemeyen/değiştirilemeyen yedek (ikinci NAS, YGG-001) | Planlı |
| RTO / RPO | Hizmet kritikliğine göre kurtarma süresi ve kabul edilebilir veri kaybı | YVB-PLN-004 |

## Roller

| Rol | Sorumluluk | RACI değeri |
|---|---|---|
| Sistem ve Ağ Yöneticisi | Yedek işleri, bina dışı kopya, geri yükleme testleri | R |
| Bilgi İşlem Müdürü | Prosedürün işletilmesinden hesap verir | A |
| Uygulama ve Veri Tabanı Destek Uzmanı | Veri tabanı geri yüklemesinin doğrulanması | C |
| BGYS Yöneticisi | Aylık raporun incelenmesi, KPI-02 | I |

## Prosedür adımları

| No | Sorumlu | Girdi veya tetikleyici | Yapılacak işlem | Kontrol veya karar ölçütü | Çıktı | Kanıt veya kayıt |
|---|---|---|---|---|---|---|
| 1 | Sistem ve Ağ Yöneticisi | Her gece 01:00 | Kritik ve önemli sistemlerin yedeği; veri tabanı işlem günlüğü saatlik | Yedek işi başarılı mı? Başarısızsa aynı gün tekrar ve olay kaydı | Yedek seti | Yedek yazılımı raporu |
| 2 | Sistem ve Ağ Yöneticisi | Sürekli | Yedek depolamanın izole yedekleme ağında kalması; etki alanı üyeliği olmaması; MFA'lı ayrı yönetici hesabı | Çeyreklik erişim testi: kullanıcı ve sunucu ağından erişim engellenmeli | Yalıtım | KAN-021 |
| 3 | Sistem ve Ağ Yöneticisi | Her cuma | Şifreli harici diske kopya; kilitli çantayla Ek Hizmet Binası'na; dönüşümlü 4 disk | Taşıma kaydı imzalı mı? Disk şifreli mi? | Bina dışı kopya | Taşıma defteri |
| 4 | Sistem ve Ağ Yöneticisi + Uygulama Uzmanı | **Her ayın üçüncü haftası** | **Aylık geri yükleme testi:** dönüşümlü olarak (a) BBYS veri tabanının test ortamına geri yüklenmesi ve kayıt tutarlılığı kontrolü veya (b) farklı birimlerden rastgele en az 20 dosyanın geri yüklenmesi | Geri yükleme başarılı ve RTO içinde mi? Başarısızsa olay kaydı ve kök neden | Test kaydı | KAN-022, KPI-02 |
| 5 | Sistem ve Ağ Yöneticisi | Her çeyreğin son ayı | **Tam sistem geri yükleme:** bir kritik sistemin (ör. BBYS uygulama sanal makinesi) yalıtılmış test ağında tamamen ayağa kaldırılması | RTO 4 saat içinde mi? | Test kaydı | KAN-022 |
| 6 | BGYS Yöneticisi | Ayın ilk iş günü | Yedek ve test raporunun incelenmesi, KPI-02 hesaplanması | Sapma var mı? | Aylık rapor | İzleme ölçme planı |
| 7 | Sistem ve Ağ Yöneticisi | Disk ömrü dolduğunda | Yedek disklerin imhası | İmha tutanağı | — | A.7.14 kaydı |

## İstisna ve eskalasyon

Arka arkaya iki gece başarısız yedek veya başarısız bir geri yükleme testi "Yüksek" öncelikli olay olarak kaydedilir ve Bilgi İşlem Müdürüne bildirilir. Bakım nedeniyle atlanan aylık test aynı ay içinde telafi edilir. Telafi edilemezse Komiteye raporlanır. Yedek ağı yalıtımının geçici olarak kaldırılması (ör. donanım değişimi) yalnızca Bilgi İşlem Müdürü onayıyla ve en fazla 4 saat süreyle yapılabilir.

## Performans ölçütleri

| Ölçüt | Hesaplama veya değerlendirme yöntemi | Hedef | Sıklık | Sorumlu |
|---|---|---|---|---|
| KPI-02 Geri yükleme testi başarısı | Başarılı test / yapılan test | %100 | Aylık | Sistem ve Ağ Yöneticisi |
| Gece yedek başarı oranı | Başarılı iş / toplam iş | ≥ %99 | Aylık | Sistem ve Ağ Yöneticisi |
| Bina dışı kopyası olan kritik sistem oranı | Kopyası olan / toplam kritik sistem | %100 (31.03.2027) | Aylık | Sistem ve Ağ Yöneticisi |

## İlgili dokümanlar ve kayıt saklama

| Doküman veya kayıt | Kod | Saklama süresi | Saklama yeri | Erişim yetkisi |
|---|---|---|---|---|
| Yedek raporları | — | 1 yıl | Yedek yazılımı | BİM |
| Geri yükleme test kayıtları | KAN-022 | 5 yıl | BGYS deposu | BİM, Komite |
| Taşıma defteri | — | 2 yıl | BİM | BİM |
| Süreklilik planı | YVB-PLN-004 | — | BGYS deposu | Komite |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik özeti | Hazırlayan | Onaylayan |
|---|---|---|---|---|
| 1.0 | 05.11.2026 | İlk yayın; aylık geri yükleme testi kuralı | B. Çelik (hayali) | E. Aksoy (hayali) |
| 1.1 | 07.12.2026 | İzole yedekleme ağı, etki alanından çıkarma ve çeyreklik erişim testi | B. Çelik (hayali) | E. Aksoy (hayali) |
