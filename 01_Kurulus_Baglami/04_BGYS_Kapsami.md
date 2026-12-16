# BGYS Kapsamı

**Doküman kodu:** YVB-DOC-002  
**Sürüm:** 1.0  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkanı  
**Yayın tarihi:** 12.10.2026  
**Gözden geçirme tarihi:** 12.10.2027 veya kapsamı etkileyen önemli değişiklikte  
**ISO 27001 ilişkisi:** 4.3

## Amaç

BGYS'nin sınırlarını, nerede uygulandığını, dış taraflarla arayüzlerini ve kapsam dışı bırakılan unsurların gerekçesini tanımlar. Kapsam kararı; kuruluş profiline (YVB-DOC-001), iç ve dış hususlara (YVB-DOC-003) ve ilgili taraf gereksinimlerine (03_Ilgili_Taraflar_ve_Gereksinimler.csv) dayanır.

## Kapsam bildirimi

> Yeşilvadi Belediyesi Bilgi İşlem Müdürlüğü'nün, Ana Hizmet Binası sistem odasında barındırdığı ve işlettiği bilgi sistemleri aracılığıyla sunulan **gelir tahakkuk ve tahsilat, e-Belediye ve online ödeme, imar ve ruhsat, elektronik belge yönetimi, sosyal yardım ve kimlik doğrulama (KPS) hizmetlerine** ilişkin bilgi güvenliği yönetimi. Kapsam; bu hizmetleri destekleyen sistem odası, ağ ve sunucu altyapısını, kullanıcı bilgisayarlarını, Ana Hizmet Binası, Ek Hizmet Binası ve iki semt hizmet noktasındaki kullanıcıları ve bu hizmetlere dış kaynaklı destek sağlayan tedarikçi arayüzlerini kapsar.

## Planlı kapsam değişikliği

10.12.2026 tarihli yönetimin gözden geçirmesinde (YGG-003), vatandaşa 7/24 hizmet veren kritik yazılımlar (e-Belediye portalı, online ödeme, BBYS) için **yurt içinde, kurum kontrolündeki yerli bir bulut hizmet sağlayıcıda ikincil çalışma ortamı** kurulmasına karar verilmiştir (RSK-018, GRK-14). Bulut ortamı devreye alındığında teknolojik sınırlar ve arayüzler tablosu bu belgenin 2.0 sürümünde güncellenecek, değişiklik 6.3 değişiklik planıyla yönetilecektir. Bu sürüm onay tarihindeki durumu yansıtır.

## Kapsam kararının gerekçesi

- Vatandaş ve mükellef verilerinin büyük kısmı bu hizmetlerde işlendiği için KVKK açısından en yüksek risk buradadır (GRK-01, GRK-03).
- Bilgi ve İletişim Güvenliği Rehberi ve 7545 sayılı Kanun yükümlülükleri bu bilgi sistemlerine doğrudan uygulanır (GRK-05, GRK-06).
- Belediyenin kendi sistem odası ve lokal sunucuları kullanılması, fiziksel ve çevresel kontrollerin de kapsama girmesini zorunlu kılar (iklim değerlendirmesi, GRK-12).
- BİM'in 7 kişilik kaynağıyla yönetilebilir, denetlenebilir bir başlangıç kapsamı oluşturur. Kapsamın ilerleyen yıllarda genişletilmesi yönetimin gözden geçirmesinde değerlendirilecektir.

## Fiziksel sınırlar

| Lokasyon | Kapsamdaki unsurlar |
|---|---|
| Ana Hizmet Binası | Sistem odası (bodrum, -1 kat), BİM ofisi, Mali Hizmetler veznesi, İmar, Yazı İşleri, Sosyal Yardım ve İnsan Kaynakları birimlerinin kullanıcıları, kâğıt arşivin BİM tarafından yönetilen kısmı (yedek medya ve sistem dokümanları) |
| Ek Hizmet Binası | Kullanıcı bilgisayarları, ağ dolabı, haftalık harici yedek diskin saklandığı kilitli dolap |
| Çamlık ve Yukarıvadi semt hizmet noktaları | Vezne bilgisayarları, VPN cihazları, yazıcılar |
| Uzaktan çalışma | Yalnızca BİM personelinin VPN ve MFA ile yaptığı acil müdahale ve nöbet bağlantıları |

## Teknolojik sınırlar

- **Uygulamalar:** BBYS (gelir, muhasebe, imar-ruhsat, zabıta, nikâh ve sosyal yardım modülleri), e-Belediye portalı, EBYS, KPS ve e-Devlet entegrasyonları, Kent Rehberi/CBS
- **Altyapı:** Sanallaştırma kümesi, ortak depolama, veri tabanı sunucusu, etki alanı denetleyicileri, dosya ve e-posta sunucuları, yedekleme sunucusu ve NAS, UTM güvenlik duvarı, 5651 log sistemi, yerel ağ ve kablosuz ağ, binalar arası metro ethernet ve VPN bağlantıları
- **Ortamlar:** Üretim ortamı ve tedarikçinin değişiklikleri denediği test ortamı (sanallaştırma kümesinde ayrı ağ bölümünde)
- **Uç noktalar:** Yaklaşık 240 kurum bilgisayarı, yazıcı ve tarayıcılar

## Kurumsal sınırlar

- **Kapsamda:** Bilgi İşlem Müdürlüğü (BGYS'nin işletiminden sorumlu birim); kapsamdaki hizmetlerin süreç sahibi birimler olan Mali Hizmetler, İmar ve Şehircilik, Yazı İşleri, Sosyal Yardım İşleri ve İnsan Kaynakları ve Eğitim müdürlükleri (kullanıcı ve süreç sahibi olarak); Destek Hizmetleri Müdürlüğü (bina güvenliği, enerji ve iklimlendirme); Hukuk İşleri Müdürlüğü (KVKK irtibat); İç Denetim Birimi (iç tetkik)
- **Yönetim:** Belediye Başkanı (üst yönetim), Bilgi Güvenliği Komitesi (Başkan Yardımcısı başkanlığında)

## Arayüzler ve bağımlılıklar

| Dış veya iç taraf | Arayüz | Bağımlılık | Güvenlik sorumluluğu |
|---|---|---|---|
| Anadolu Kent Yazılım A.Ş. (TED-001, hayali) | Talep üzerine açılan uzaktan bakım erişimi, sürüm teslimi | BBYS hata giderme ve güncellemeler | Tedarikçi: kendi personelinin erişim güvenliği ve gizlilik; Belediye: erişimin açılması, izlenmesi ve kapatılması |
| Sanal POS hizmeti veren banka (TED-002) | Portaldan bankanın 3D Secure ödeme sayfasına yönlendirme | Online tahsilat | Banka: kart verisinin işlenmesi; Belediye: yönlendirme bağlantısının ve portal bütünlüğünün korunması |
| İnternet ve metro ethernet servis sağlayıcı (TED-003) | İnternet çıkışı, binalar arası hat | Tüm online hizmetler ve semt noktaları | Sağlayıcı: hat sürekliliği (SLA); Belediye: trafik şifreleme (VPN) ve güvenlik duvarı |
| NVİ Genel Müdürlüğü (KPS) | Kurumsal web servis bağlantısı | Kimlik doğrulama ve adres sorgusu | NVİ: servis; Belediye: protokol şartları, yetkili kullanıcı ve sorgu kaydı |
| e-Devlet Kapısı | e-Belediye entegrasyonu | Vatandaşın e-Devlet üzerinden borç sorgulama ve ödeme yapması | Belediye: entegrasyon servisinin güvenliği |
| Destek Hizmetleri Müdürlüğü (iç taraf) | Jeneratör, bina enerji dağıtımı, güvenlik görevlileri, kartlı giriş | Sistem odası enerji, soğutma ve fiziksel güvenlik | Destek Hizmetleri: bina altyapısı; BİM: sistem odası içi |
| Büyükşehir/il su ve kanalizasyon idaresi (kapsam dışı kurum) | Bilgi paylaşımı yok, sadece taşkın uyarıları | İklim kaynaklı taşkın erken uyarısı | Belediye: uyarıların izlenmesi |

## Kapsam dışı unsurlar

| Kapsam dışı unsur | Gerekçe | BGYS sonucunu zayıflatmama gerekçesi |
|---|---|---|
| Yeşilvadi Belediyesi iştiraki YVB İnşaat ve Hizmet A.Ş. (hayali) | Ayrı tüzel kişilik; kendi bilgi sistemleri ve ağı var | Belediye ağına bağlantısı yoktur; veri paylaşımı EBYS üzerinden resmî yazıyla yapılır |
| Kent güvenlik kameraları | Emniyet Müdürlüğü tarafından işletilir, belediye ağında değildir | Belediye sistemleriyle fiziksel ve mantıksal bağlantısı yoktur |
| Belediye kurumsal sosyal medya hesapları | Basın Yayın Müdürlüğü'nce yönetilen, kişisel veri işlenmeyen tanıtım kanalları | Bir sonraki kapsam genişletmesinde değerlendirilecek; erişimde MFA kullanımı genel politika gereği zorunludur |
| Kâğıt arşivin Yazı İşleri tarafından yönetilen kısmı | Ayrı arşiv yönetmeliğine tabi; bu dönemde elektronik sistemlere odaklanıldı | Kâğıt üzerindeki kişisel veriler KVKK politikası kapsamında korunur; arşiv imhası evrak imha tedarikçisi (TED-006) üzerinden kontrollü yapılır |

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 06.10.2026 |
| Gözden geçiren | S. Demir, Başkan Yardımcısı ve Bilgi Güvenliği Komitesi Başkanı (hayali) | Uygun | 09.10.2026 |
| Onaylayan | M. Kaya, Belediye Başkanı (hayali) | Onay | 12.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 06.10.2026 | İlk taslak | Z. Arslan |
| 1.0 | 12.10.2026 | Başkan onayı ile yayın | Z. Arslan |
