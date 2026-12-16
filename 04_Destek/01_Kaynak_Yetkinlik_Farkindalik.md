# Kaynak, Yetkinlik ve Farkındalık Planı

**Doküman kodu:** YVB-PLN-002  
**Sürüm:** 1.1  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 26.10.2026  
**Gözden geçirme tarihi:** 26.10.2027 veya YGG kaynak kararında  
**ISO 27001 ilişkisi:** 7.1, 7.2 ve 7.3

## Amaç

BGYS için gereken insan, bütçe ve araç kaynaklarını, rollerin yetkinlik gereksinimlerini ve tüm personelin farkındalık konularını planlar.

> Sentetik senaryo kaydıdır. Kişi adları hayalidir.

## Kaynak planı

| İhtiyaç | Mevcut durum | Boşluk | Eylem | Sorumlu | Tarih |
|---|---|---|---|---|---|
| BGYS'yi koordine edecek personel | BİM'de bir uzman BGYS Yöneticisi olarak görevlendirildi (zamanının %50'si) | Merkezi log izleme ve bulut geçişi ek iş yükü getiriyor | Siber güvenlik uzmanı norm kadro talebi (YGG-004) | İK ve Eğitim Müdürü | 30.06.2027 |
| Değiştirilemez yedekleme | Tek NAS, Aralık 2026'dan itibaren izole ağda | Değiştirilemez kopya yok | İkinci NAS alımı (YGG-001) | Bilgi İşlem Müdürü | 31.03.2027 |
| Sistem odası soğutması | Tek klima, sıcaklık alarmı var | Yedek klima yok | Yedek klima alımı (YGG-002) | Destek Hizmetleri Müdürü | 31.03.2027 |
| İkincil çalışma ortamı | Yok | 7/24 hizmetler için RTO karşılanamıyor | Yurt içi bulut ikincil ortam (YGG-003) | Bilgi İşlem Müdürü | 30.09.2027 |
| Zafiyet tarama ve log yazılımı | Açık kaynak tarayıcı kullanılıyor | Merkezi log ve alarm yok | Açık kaynak merkezi log sistemi kurulumu (RIP-015) | Sistem ve Ağ Yöneticisi | 30.04.2027 |
| Eğitim | Eğitim salonu ve BİM'in hazırladığı içerik | Uzaktan eğitim platformu yok | Mevcut kaynakla yüz yüze; e-öğrenme 2027'de değerlendirilecek | İK ve Eğitim Müdürü | Sürekli |

## Yetkinlik matrisi

| Rol | Gerekli bilgi ve beceri | Mevcut kanıt | Boşluk | Gelişim eylemi |
|---|---|---|---|---|
| BGYS Yöneticisi (Z. Arslan) | ISO 27001 gereklilikleri, risk yönetimi, Bilgi ve İletişim Güvenliği Rehberi, olay yönetimi | Bilgisayar mühendisliği lisans; ISO 27001 temel eğitimi (2025) | Baş tetkikçi düzeyinde bilgi; olay müdahale uygulama deneyimi | ISO 27001 uygulayıcı eğitimi (Mart 2027); yılda iki tatbikat |
| Sistem ve Ağ Yöneticisi (B. Çelik) | Güvenlik duvarı, sanallaştırma, yedekleme, sıkılaştırma, zafiyet yönetimi | 12 yıl deneyim; üretici sertifikaları | Log analizi ve saldırı tespiti | Merkezi log kurulumunda tedarikçiden eğitim (Nisan 2027) |
| Uygulama ve Veri Tabanı Destek Uzmanı (H. Şahin) | BBYS modülleri, veri tabanı yönetimi, yetki yapısı | 8 yıl deneyim | Veri tabanı güvenliği ve denetim kaydı yapılandırması | Tedarikçi ile ortak çalışma ve çevrim içi kurs |
| BT Destek Teknisyenleri (2) | Kullanıcı hesap işlemleri, uç nokta güvenliği, olay kaydı | Meslek yüksekokulu, iç eğitim | Olay sınıflandırma | Olay prosedürü eğitimi (Kasım 2026, tamamlandı) |
| İç Denetçi (K. Yıldız) | Tetkik teknikleri, ISO 27001 gereklilikleri | Kamu iç denetçi sertifikası; ISO 27001 iç tetkikçi eğitimi (2026) | BT kontrol testleri | TET-002 öncesi BT denetimi eğitimi |
| KVKK İrtibat Kişisi (N. Öztürk) | KVKK, ihlal bildirimi, Kurul kararları | Hukuk lisans, KVKK eğitimleri | — | Kurul duyurularının takibi |
| Birim müdürleri (risk sahibi olarak) | Risk metodolojisi, yetki gözden geçirme | Ekim 2026 risk çalıştayı katılımı | — | Yıllık çalıştay |
| Tüm personel | Politika, olay bildirimi, oltalama, parola, temiz masa | EGT-001 | %19 eğitimi tamamlamadı | Ocak 2027 telafi oturumları |

**Kilit kişi bağımlılığı (RSK-013):** Kritik sistemlerin her biri için en az iki yetkin kişi hedeflenmiştir. Çapraz eğitim ve işletim prosedürleri (KAN-032) RIP-013 ile izlenmektedir.

## Farkındalık konuları

Tüm personel aşağıdaki konuları bilmelidir (EGT-001 içeriği):

1. Bilgi güvenliği politikası ve belediyenin vatandaş verisini neden koruduğu
2. Kişinin BGYS'ye katkısı: temiz masa, ekran kilidi, güçlü parola, MFA
3. Oltalama e-postalarını tanıma ve "Bildir" düğmesi
4. Olay ve zayıflık bildirimi: dahili 4444, bilgiguvenligi@ adresi; bildirim yapan cezalandırılmaz
5. Kişisel verilerin (özellikle sosyal yardım dosyalarının) yalnızca görev amacıyla kullanılması; KPS sorgularının kaydedildiği
6. Politikaya uyulmamasının sonuçları: disiplin süreci, KVKK yaptırımları, vatandaşın zarar görmesi

Role özel konular: BİM için güvenli yapılandırma ve değişiklik kuralları; vezne personeli için ekran ve evrak gizliliği; İK için personel hareket bildirimi (DUF-002).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 22.10.2026 |
| Gözden geçiren | D. Aydın, İK ve Eğitim Müdürü (hayali) | Uygun | 24.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 26.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 22.10.2026 | İlk taslak | Z. Arslan |
| 1.0 | 26.10.2026 | Onay | Z. Arslan |
| 1.1 | 11.12.2026 | YGG kaynak kararları (YGG-001…004) işlendi | Z. Arslan |
