# İç ve Dış Hususlar

**Doküman kodu:** YVB-DOC-003  
**Sürüm:** 1.0  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 12.10.2026  
**Gözden geçirme tarihi:** 12.10.2027 veya önemli değişiklikte  
**ISO 27001 ilişkisi:** 4.1 ve ISO/IEC 27001:2022/Amd 1:2024

## Amaç

BGYS'nin amaçlanan sonucunu etkileyebilecek iç ve dış koşulları, bilgi güvenliğine etkilerini ve nasıl izleneceklerini kaydeder. Burada tehdit olarak işaretlenen hususlar risk kaydına (03_Planlama/03_Risk_Kaydi.csv) girdi olarak aktarılmıştır.

## Değerlendirme yöntemi

Dış hususlar **PESTLE** (politik, ekonomik, sosyal, teknolojik, yasal, çevresel) başlıklarıyla; iç hususlar ise **yapı, kaynak, süreç, teknoloji ve kültür** başlıklarıyla değerlendirilmiştir. Çalışma 29.09.2026 tarihinde BİM, Mali Hizmetler, Hukuk İşleri ve Destek Hizmetleri temsilcilerinin katıldığı bir atölyede yapılmıştır. Her husus bir sahibe atanır ve yıllık ya da önemli bir değişiklik olduğunda gözden geçirilir.

## İç hususlar

| No | Husus | Bilgi güvenliği etkisi | Fırsat veya tehdit | Sahip | İzleme | Risk bağlantısı |
|---|---|---|---|---|---|---|
| İH-01 | BİM 7 kişilik küçük bir ekip; kilit bilgiler 1-2 kişide toplanmış | Kilit kişi ayrılırsa sistemler yönetilemez; görev ayrılığı zor | Tehdit | Bilgi İşlem Müdürü | Yıllık yetkinlik matrisi | RSK-013 |
| İH-02 | Kritik uygulamalar lokal sistem odasında; ikincil merkez yok | Veri üzerinde tam kontrol (fırsat), ancak tek noktadan arıza riski | Fırsat ve tehdit | Sistem ve Ağ Yöneticisi | Çeyreklik kapasite ve süreklilik raporu | RSK-005, RSK-006 |
| İH-03 | Yedekler çoğunlukla sistem odası içinde tutuluyor | Fidye yazılımı veya fiziksel felakette yedekler de kaybolabilir | Tehdit | Sistem ve Ağ Yöneticisi | Aylık yedek raporu (KPI-02) | RSK-002, RSK-005 |
| İH-04 | Personelin bilgi güvenliği farkındalığı düşük; oltalama e-postalarına tıklama örnekleri var | Kimlik bilgisi çalınması, zararlı yazılım | Tehdit | İnsan Kaynakları ve Eğitim Müdürü | Oltalama simülasyonu (KPI-04) | RSK-003 |
| İH-05 | Seçim dönemlerinde yönetim ve personel değişikliği | Ayrılan personelin hesapları açık kalabilir; yetkiler birikir | Tehdit | İnsan Kaynakları ve Eğitim Müdürü | Ayrılış bildirim kontrolü | RSK-008 |
| İH-06 | BT bütçesi yıllık ve ihale süreçlerine bağlı | Güvenlik yatırımları gecikebilir | Tehdit | Mali Hizmetler Müdürü | Bütçe gerçekleşme raporu | RSK-005, RSK-006 |
| İH-07 | Üst yönetim Bilgi ve İletişim Güvenliği Rehberi uyumunu öncelikli hedef ilan etti | Kaynak ve kararlarda destek | Fırsat | Başkan Yardımcısı | Yönetimin gözden geçirmesi | — |
| İH-08 | Kullanıcı bilgisayarlarında ve sunucularda yama düzeyi tam izlenemiyor; envanterin eksiksizliği doğrulanmamış | Bilinen açıklarla saldırı; desteği bitmiş ve envantere girmemiş sistemler gözden kaçabilir | Tehdit | Sistem ve Ağ Yöneticisi | Aylık yama raporu (KPI-03), çeyreklik ağ taraması | RSK-009 |
| İH-09 | Sistem odası soğutması yedeği olmayan tek klimaya bağlı | Klima arızasında donanım aşırı ısınır, tüm hizmetler kesintiye uğrar | Tehdit | Destek Hizmetleri Müdürü | Bakım kayıtları, sıcaklık ölçümleri | RSK-006 |

## Dış hususlar

| No | PESTLE | Husus | Bilgi güvenliği etkisi | Fırsat veya tehdit | Sahip | İzleme | Risk bağlantısı |
|---|---|---|---|---|---|---|---|
| DH-01 | Politik | Kamu kurumlarına yönelik siber saldırıların ve fidye yazılımı olaylarının artması | Hizmet kesintisi, veri sızıntısı, itibar kaybı | Tehdit | BGYS Yöneticisi | USOM duyuruları, sektör haberleri | RSK-001, RSK-002 |
| DH-02 | Yasal | 7545 sayılı Siber Güvenlik Kanunu ve Siber Güvenlik Başkanlığı düzenlemeleri | Olay bildirimi, SOME yapılanması ve denetim yükümlülükleri | Tehdit (uyumsuzlukta yaptırım) | BGYS Yöneticisi | Mevzuat takibi (aylık) | RSK-011 |
| DH-03 | Yasal | Bilgi ve İletişim Güvenliği Rehberi (güncel sürüm) uyumu ve yıllık denetim | Asgari tedbirlerin uygulanması ve kanıtlanması | Fırsat (ISO 27001 ile ortak çalışma) | BGYS Yöneticisi | Yıllık uyum denetimi | Tümü |
| DH-04 | Yasal | 6698 sayılı KVKK, Kurul kararları ve ihlal bildirimi yükümlülüğü | Veri ihlalinde idari para cezası ve itibar kaybı | Tehdit | KVKK İrtibat Kişisi | Kurul kararları (aylık) | RSK-001, RSK-007, RSK-010 |
| DH-05 | Yasal | KPS ve e-Devlet entegrasyon protokollerinin güvenlik şartları | Şartlara uyulmazsa erişim askıya alınabilir | Tehdit | Uygulama ve Veri Tabanı Destek Uzmanı | Protokol yenileme takvimi | RSK-010 |
| DH-06 | Ekonomik | Döviz kuruna bağlı donanım ve lisans maliyet artışı | Donanım yenileme ve yedek parça alımı gecikir | Tehdit | Mali Hizmetler Müdürü | Bütçe dönemi | RSK-006 |
| DH-07 | Sosyal | Vatandaşların online hizmet beklentisinin artması | Portal kesintisi doğrudan şikâyete ve itibar kaybına yol açar | Tehdit ve fırsat | Bilgi İşlem Müdürü | Portal erişilebilirliği (KPI-05) | RSK-012 |
| DH-08 | Teknolojik | Tek bir uygulama tedarikçisine bağımlılık ve sürekli açık uzaktan erişim | Tedarikçi hesabı ele geçirilirse tüm BBYS etkilenir | Tehdit | Bilgi İşlem Müdürü | Tedarikçi değerlendirmesi (yıllık) | RSK-004 |
| DH-09 | Teknolojik | Yerli ve açık kaynak güvenlik çözümlerinin yaygınlaşması | Düşük maliyetle log ve izleme yeteneği | Fırsat | Sistem ve Ağ Yöneticisi | Yıllık teknoloji değerlendirmesi | RSK-015 |
| DH-10 | Çevresel | İklim değişikliğine bağlı ani taşkınlar, aşırı sıcaklar ve uzun enerji kesintileri | Bodrumdaki sistem odasında su baskını, soğutma yetersizliği, kesinti | Tehdit | Destek Hizmetleri Müdürü | Meteoroloji uyarıları, sıcaklık sensörü kayıtları | RSK-005, RSK-006 |

## İklim değişikliği değerlendirmesi

**İklim değişikliği, BGYS'nin amaçlanan sonucuna ulaşma kabiliyetini etkiliyor mu: Evet**

**Gerekçe:**

1. **Taşkın:** Ana Hizmet Binası Yeşilvadi Deresi'ne yaklaşık 300 m uzaklıktadır ve sistem odası bodrum katındadır. 2023'teki (hayali) ani taşkında bina otoparkını su basmış, sistem odasına su girmemiştir. Şiddetli yağış olaylarının sıklaşması, **kullanılabilirlik** ve **bütünlük** için doğrudan bir tehdittir.
2. **Aşırı sıcaklık:** Yaz aylarında dış sıcaklık 40 °C'yi geçmektedir. Sistem odasında yedeği olmayan tek bir küçük klima vardır ve sıcaklık alarmı yoktur. Klima arızalanır ya da yetersiz kalırsa oda sıcaklığı kısa sürede kritik düzeye çıkar. Bu durum donanım arızasına ve hizmet kesintisine yol açabilir.
3. **Enerji kesintileri:** Fırtına ve aşırı yük kaynaklı uzun kesintilerde UPS süresi 30 dakikayla sınırlıdır ve jeneratör devreye girmezse sistemler düzensiz kapanır.
4. **İlgili taraf boyutu:** Belediye Meclisi'nin kabul ettiği (hayali) Yeşilvadi İklim Uyum Eylem Planı, belediyenin kritik altyapılarının taşkın riskine karşı değerlendirilmesini istemektedir. Bu gereksinim ilgili taraflar kaydına GRK-12 olarak alınmıştır.

**Bağlantılı riskler:** RSK-005 (sistem odasında su baskını veya fiziksel felaket), RSK-006 (soğutma ve enerji kesintisi kaynaklı hizmet kesintisi).  
**Bağlantılı kontroller:** A.7.5 (fiziksel ve çevresel tehditlere karşı koruma), A.7.11 (destekleyici altyapı), A.8.13 (yedekleme), A.5.30 (iş sürekliliği için BİT hazırlığı).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 05.10.2026 |
| Gözden geçiren | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Uygun | 08.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 12.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 30.09.2026 | Atölye çıktılarıyla ilk taslak | Z. Arslan |
| 1.0 | 12.10.2026 | İklim değerlendirmesi eklenerek yayın | Z. Arslan |
