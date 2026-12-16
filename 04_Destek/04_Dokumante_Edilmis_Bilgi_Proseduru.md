# Dokümante Edilmiş Bilginin Kontrolü Prosedürü

**Doküman kodu:** YVB-PRC-001  
**Sürüm:** 1.1  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 12.10.2026  
**Gözden geçirme tarihi:** 12.10.2027  
**ISO 27001 ilişkisi:** 7.5

## Amaç

BGYS belgelerinin ve kayıtlarının oluşturulmasını, onaylanmasını, erişimini, korunmasını, değiştirilmesini, saklanmasını ve imhasını düzenler.

## Tanımlama ve biçim

- **Kodlama:** `YVB-<TÜR>-<NO>`. Türler: DOC (bağlam belgesi), POL (politika), PRC (prosedür), WFL (iş akışı), MET (metodoloji), PLN (plan), AUD (tetkik), MGT (yönetimin gözden geçirmesi), KUA/KTF (kontrol uygulama ve test formu). Kayıt kimlikleri: VAR, RSK, RIP, KAN, HDF, KPI, EGT, ILT, RDG, OLY, TED, TET, BUL, YGG, DUF, IYL, DGS.
- **Sürüm:** 0.x taslak, 1.0 ilk onaylı yayın; içerik değişikliği alt sürümü (1.1), kapsam veya yapı değişikliği ana sürümü (2.0) artırır.
- **Başlık bilgileri:** Her belgede kod, sürüm, sahip, onaylayan, yayın ve gözden geçirme tarihi ile ilgili ISO 27001 maddesi bulunur.
- **Sınıflandırma:** Genel, Hizmete özel, Gizli, Özel nitelikli. BGYS belgeleri varsayılan olarak "Hizmete özel"dir.
- **Biçim:** Belgeler Markdown (.md), kayıtlar UTF-8 ve noktalı virgülle ayrılmış CSV olarak tutulur. Resmî onaylı kopyalar EBYS'de e-imzalı olarak saklanır.

## Oluşturma ve onay

| Adım | Sorumlu | Çıktı |
|---|---|---|
| 1. Taslak hazırlanır, sürüm 0.1 | Belge sahibi | Taslak |
| 2. Teknik ve içerik gözden geçirmesi | Onay matrisindeki gözden geçiren (10_Politika_Prosedur_Is_Akislari/05_Onay_Matrisi.csv) | Yorumlar |
| 3. Onay | Onay matrisindeki onaylayan | EBYS e-imza |
| 4. Yayın ve duyuru | BGYS Yöneticisi | Doküman envanteri güncellemesi, iletişim planı kaydı |

## Erişim ve dağıtım

- BGYS deposuna yazma yetkisi yalnızca BGYS Yöneticisi ve Bilgi İşlem Müdüründedir; diğer belge sahipleri değişikliği BGYS Yöneticisi üzerinden yapar.
- Politikalar tüm personele EBYS üzerinden okuma yetkisiyle açılır. Risk kaydı, kanıtlar ve yapılandırma özetleri yalnızca Komite üyelerine açıktır.
- Dış taraflarla (tedarikçi, denetçi) paylaşım Bilgi İşlem Müdürü onayıyla ve kayıt altına alınarak yapılır.
- Saldırı için kullanılabilecek ayrıntılar (IP adresleri, açık listeleri, kural adları) depoya konmaz; kanıtta özetlenir.

## Değişiklik kontrolü

Değişiklik talebi belge sahibine iletilir. Onaylanan değişiklik yeni sürüm olarak yayımlanır ve 09_Ekler/03_Degisiklik_Gecmisi.csv dosyasına işlenir. Önceki sürüm EBYS'de "Geçersiz" olarak işaretlenip arşivlenir. Önemli BGYS değişiklikleri 6.3 değişiklik planıyla (YVB-PLN-001) yönetilir. BUL-002 sonrasında, doküman envanterindeki sürümün EBYS sürümüyle aylık karşılaştırılması eklenmiştir.

## Saklama ve imha

| Belge/kayıt türü | Saklama süresi | Ortam | Koruma | İmha | Sahip |
|---|---|---|---|---|---|
| Politika ve prosedürler | Yürürlükten kalkıştan sonra 5 yıl | EBYS + BGYS deposu | Erişim yetkisi, yedek | EBYS imha süreci | BGYS Yöneticisi |
| Risk kaydı, SoA, RIP | Her sürüm 5 yıl | BGYS deposu | Komiteyle sınırlı erişim | Güvenli silme | BGYS Yöneticisi |
| Tetkik raporları, YGG tutanakları | 10 yıl | EBYS | e-imza, yedek | EBYS imha süreci | İç Denetçi / BGYS Yöneticisi |
| Olay kayıtları ve delil | En az 5 yıl; hukuki süreç varsa sonuçlanana kadar | BGYS deposu, delil için şifreli arşiv | Gizli, erişim kaydı | Güvenli silme | BGYS Yöneticisi |
| 5651 log kayıtları | Mevzuatın öngördüğü süre | Log sistemi | Zaman damgası, bütünlük | Otomatik silme | Sistem ve Ağ Yöneticisi |
| Eğitim kayıtları | Personelin ayrılışından sonra 5 yıl | İK | Hizmete özel | İK imha süreci | İK ve Eğitim Müdürü |
| Yedekler | Günlük 30 gün, aylık 12 ay, yıllık 5 yıl | NAS, bina dışı disk | İzole ağ, şifreleme | Disk imhası (A.7.14) | Sistem ve Ağ Yöneticisi |

## Dış kaynaklı dokümanlar

TS ISO/IEC 27001:2022 ve tadili, Bilgi ve İletişim Güvenliği Rehberi, KVKK ve ikincil mevzuat, 7545 sayılı Kanun, KPS protokolü ve tedarikçi sözleşmeleri dış kaynaklı doküman listesinde tutulur. KVKK İrtibat Kişisi ve BGYS Yöneticisi güncelliği aylık kontrol eder. Lisanslı standart metni depoya kopyalanmaz.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 03.10.2026 |
| Gözden geçiren | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Uygun | 08.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 12.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 03.10.2026 | İlk taslak | Z. Arslan |
| 1.0 | 12.10.2026 | Onay | Z. Arslan |
| 1.1 | 25.11.2026 | BUL-002 sonrası aylık sürüm karşılaştırması eklendi | Z. Arslan |
