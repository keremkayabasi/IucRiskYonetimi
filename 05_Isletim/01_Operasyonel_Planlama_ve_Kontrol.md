# Operasyonel Planlama ve Kontrol

**Doküman kodu:** YVB-PLN-003  
**Sürüm:** 1.1  
**Sahip:** Bilgi İşlem Müdürü  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 26.10.2026  
**Gözden geçirme tarihi:** 26.10.2027  
**ISO 27001 ilişkisi:** 8.1, 8.2, 8.3

## Amaç

Risk işleme planlarının ve BGYS süreçlerinin planlandığı gibi yürütülmesini, planlı ve beklenmeyen değişikliklerin kontrolünü ve dış kaynaklı süreçlerin yönetimini tanımlar.

## Operasyonel kriterler

| Süreç | Kriter | Sorumlu | Kayıt | Sapma halinde eylem |
|---|---|---|---|---|
| Risk işleme planlarının yürütülmesi | Her RIP hedef tarihinde tamamlanır; gecikme 30 günü aşarsa Komiteye raporlanır | BGYS Yöneticisi | 04_Risk_Isleme_Plani.csv (Durum sütunu) | Komite kararıyla yeni tarih veya ek kaynak |
| Risk değerlendirmesi (8.2) | Yılda bir ve metodolojideki tetikleyicilerde | BGYS Yöneticisi | RDG kaydı | Tetikleyiciden 15 gün içinde gözden geçirme |
| Kullanıcı hesap yönetimi | Ayrılışta 1 iş günü içinde kapatma; aylık mutabakat | BT destek, İK | KAN-003, KAN-004 | DUF açılır (DUF-002 örneği) |
| Yedekleme | Günlük yedek başarı oranı %100; aylık geri yükleme testi | Sistem ve Ağ Yöneticisi | Yedek raporu, KAN-022 | Başarısız yedek aynı gün tekrar; test başarısızsa olay kaydı |
| Yama yönetimi | Kritik yama 30 gün içinde | Sistem ve Ağ Yöneticisi | KPI-03 | İstisna Komite onayıyla ve telafi edici önlemle |
| Tedarikçi erişimi | Talep, süre, MFA | Bilgi İşlem Müdürü | KAN-006 | Erişim kapatılır, tedarikçiye yazılı bildirim |
| Sistem odası ortam izleme | Sıcaklık 27 °C altında, su sensörü normal | Destek Hizmetleri | Ortam izleme kayıtları | Alarmda kritik olmayan sunucuları kapatma sırası; olay kaydı |
| Hizmet ve sistem sonlandırma | YVB-WFL-001 kontrol listesinin tüm adımları tamamlanır | Sistem ve Ağ Yöneticisi | Doldurulmuş kontrol listesi | Eksik adım tamamlanmadan envanterde "Pasif" yapılmaz |

## Planlı değişiklikler

Altyapı ve uygulama değişiklikleri değişiklik kaydı (DK numarası) ile yapılır. Üretim değişiklikleri test ortamında denenir, Bilgi İşlem Müdürü tarafından onaylanır ve mesai dışı bakım penceresinde uygulanır. YGG-006 ile 01.01.2027'den itibaren her üretim sürümü için **yazılı geri dönüş planı ve test ortamı provası** zorunludur. BGYS'yi etkileyen önemli değişiklikler (kapsam, rol, tedarikçi modeli, bulut geçişi) 6.3 değişiklik planıyla yönetilir: DGS-PLN-001 (tedarikçi erişim modeli, tamamlandı) ve RIP-018/YGG-003 (bulut ikincil ortam, planlı).

## Beklenmeyen değişiklikler

Beklenmeyen bir değişiklikte (acil yama, arıza sonrası yapılandırma değişikliği, OLY-001 gibi sürüm geri alma) önce zarar sınırlandırılır. Acil değişiklik Bilgi İşlem Müdürünün telefon onayıyla yapılabilir. Değişiklik kaydı en geç ertesi iş günü tamamlanır (KAN-024 örneği). Ardından etki analizi yapılır ve gerekiyorsa risk gözden geçirmesi tetiklenir (RDG-002).

## Dış kaynaklı süreçler

| Dış kaynaklı süreç | Tedarikçi | Kontrol yöntemi |
|---|---|---|
| BBYS ve portal geliştirme ve bakımı | TED-001 | Sözleşme eki (KAN-005), talep üzerine erişim, kabul testi, yıllık değerlendirme |
| Online ödeme | TED-002 | Kart verisinin bankada işlenmesi, yönlendirme bütünlüğü |
| İnternet ve hat | TED-003 | SLA, kesinti kayıtları, DDoS hizmeti (planlı) |
| Donanım, klima/UPS bakımı | TED-004, TED-005 | Refakatli çalışma, bakım raporu |
| İmha | TED-006 | Gözetimli imha ve sertifika |
| Küçük uygulamalar | TED-007 | Düşük kritiklik; sözleşme yenilemesinde eklenecek ek |
| Bulut ikincil ortam (planlı) | Belirlenecek (yurt içi, kurum kontrolündeki yerli sağlayıcı, GRK-14) | Şartname gereksinimleri (KAN-034), A.5.23 |

Tedarikçilerin değerlendirmesi 05_Isletim/06_Tedarikci_Degerlendirme.csv dosyasında tutulur.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Taslak tamamlandı | 22.10.2026 |
| Gözden geçiren | Z. Arslan, BGYS Yöneticisi (hayali) | Uygun | 24.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 26.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 1.0 | 26.10.2026 | İlk yayın | E. Aksoy |
| 1.1 | 15.12.2026 | YGG-006 sürüm kuralı, sonlandırma iş akışı ve bulut planı eklendi | E. Aksoy |
