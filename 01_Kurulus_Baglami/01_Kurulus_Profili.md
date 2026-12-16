# Kuruluş Profili

**Doküman kodu:** YVB-DOC-001  
**Sürüm:** 1.0  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 12.10.2026  
**Gözden geçirme tarihi:** 12.10.2027  
**ISO 27001 ilişkisi:** 4.1

## Amaç

Yeşilvadi Belediyesi'nin ne iş yaptığını, hangi bilgileri işlediğini ve BGYS'nin amaçlanan sonuçlarını etkileyen koşulları tanımlar. Bu belge kapsam, varlık ve risk çalışmalarının başlangıç girdisidir.

> **Senaryo notu:** Yeşilvadi Belediyesi ders projesi için kurgulanmış **hayali** bir kuruluştur. Kişi adları, sistem adları, tedarikçiler ve olaylar sentetiktir; gerçek bir belediyeye ait bilgi, IP adresi, kimlik bilgisi veya güvenlik açığı içermez. Kuruluşun ISO 27001 belgesi olduğu veya standarda tam uyduğu iddia edilmemektedir.

## Kuruluş kimliği

- **Kuruluş adı:** Yeşilvadi Belediyesi (kısa kod: YVB)
- **Gerçek veya hayali:** Hayali
- **Sektör:** Kamu yönetimi, yerel yönetim (ilçe belediyesi)
- **Hizmet verilen nüfus:** 80.000
- **Çalışan sayısı:** Yaklaşık 430 (memur, sözleşmeli personel ve işçi); bilgi sistemi kullanıcısı yaklaşık 240
- **Bilgi İşlem Müdürlüğü (BİM):** 7 kişi (müdür, BGYS yöneticisi, sistem ve ağ yöneticisi, uygulama ve veri tabanı destek uzmanı, 2 BT destek teknisyeni, 1 idari personel)
- **Yerleşkeler:**
  - Ana Hizmet Binası: Başkanlık, mali hizmetler, imar, yazı işleri, BİM ve **sistem odası (bodrum, -1 kat)**
  - Ek Hizmet Binası (yaklaşık 2 km): Fen İşleri, Zabıta, Park ve Bahçeler; metro ethernet hattıyla bağlı
  - 2 semt hizmet noktası (Çamlık ve Yukarıvadi): vezne ve başvuru masası; IPsec VPN ile bağlı
- **Uzaktan çalışma modeli:** Genel olarak yerinde çalışma. Yalnızca BİM personeli nöbet ve acil müdahale için VPN ve çok etkenli kimlik doğrulama (MFA) ile uzaktan bağlanabilir.
- **Temel hizmetler:** Emlak vergisi, çevre temizlik vergisi (ÇTV), ilan ve reklam vergisi tahakkuk ve tahsilatı; imar durumu, yapı ruhsatı ve iskân; işyeri açma ve çalışma ruhsatı; nikâh işlemleri; zabıta denetimleri; sosyal yardım başvuruları; vatandaş talep ve şikâyet yönetimi.

## İş modeli ve kritik süreçler

Belediye, gelirlerinin önemli kısmını öz gelirlerden (emlak vergisi, ÇTV, harçlar) ve merkezi yönetim paylarından elde eder. Bilgi güvenliği açısından kritik süreçler şunlardır:

| Süreç | Neden kritik | Sahip birim |
|---|---|---|
| Gelir tahakkuk ve tahsilat (vezne ve online) | Gelir kaybı, mali kayıtların bütünlüğü, Sayıştay denetimi | Mali Hizmetler Müdürlüğü |
| e-Belediye ve online ödeme | Vatandaşa doğrudan hizmet, itibar, erişilebilirlik | BİM / Mali Hizmetler |
| İmar ve ruhsat işlemleri | Yasal süreler, yüksek değerli kararlar, bütünlük ve izlenebilirlik | İmar ve Şehircilik Müdürlüğü |
| Resmî yazışma (EBYS, KEP) | Yasal geçerlilik, e-imza, kayıtların saklanması | Yazı İşleri Müdürlüğü |
| Sosyal yardım | Özel nitelikli kişisel veriler (sağlık, gelir durumu) | Sosyal Yardım İşleri Müdürlüğü |
| Kimlik doğrulama ve KPS sorguları | Kişisel veri, kamu kurumları arası protokol yükümlülüğü | BİM |
| Personel ve bordro | Çalışanların kişisel verileri, ödeme bütünlüğü | İnsan Kaynakları ve Eğitim Müdürlüğü |

## Bilgi ve teknoloji ortamı

Belediye, **bulut hizmeti kullanmamakta**, kritik uygulamalarını Ana Hizmet Binası'ndaki sistem odasında **lokal sunucularda** işletmektedir.

- **Kritik bilgi türleri:** Mükellef ve vatandaş kimlik/iletişim bilgileri, tapu ve emlak bilgileri, tahakkuk ve tahsilat kayıtları, imar ve ruhsat dosyaları, sosyal yardım dosyaları (özel nitelikli veri içerir), personel ve bordro kayıtları, resmî yazışmalar.
- **Uygulamalar:**
  - Belediye Bilgi Yönetim Sistemi (BBYS): gelir, muhasebe, imar-ruhsat, zabıta, nikâh ve sosyal yardım modülleri. Tedarikçi: Anadolu Kent Yazılım A.Ş. (hayali)
  - e-Belediye vatandaş portalı (DMZ'de); online ödeme bankanın 3D Secure ödeme sayfasına yönlendirilir, kart verisi belediye sistemlerinde tutulmaz
  - Elektronik Belge Yönetim Sistemi (EBYS), e-imza ve KEP entegrasyonu
  - Kimlik Paylaşım Sistemi (KPS) ve e-Devlet Kapısı entegrasyonları
  - Kent Rehberi / Coğrafi Bilgi Sistemi (CBS)
- **Altyapı:** 3 sunuculu sanallaştırma kümesi ve ortak depolama ünitesi, veri tabanı sunucusu, etki alanı denetleyicileri, dosya ve e-posta sunucuları, yedekleme sunucusu ve NAS, UTM güvenlik duvarı, 5651 kayıt (log) sistemi, kablosuz ağ (personel ve misafir ayrı), yaklaşık 240 masaüstü/dizüstü bilgisayar, 25 yazıcı/tarayıcı.
- **Enerji ve çevre:** Sistem odasında 30 dakikalık UPS, binada Destek Hizmetleri Müdürlüğü'nün işlettiği jeneratör ve **tek bir küçük split klima (yedeği yok)**. Sistem odasında sıcaklık alarmı bulunmamaktadır.
- **Dış hizmetler:** Uygulama bakım ve destek (uzaktan erişimli), sanal POS hizmeti, internet ve metro ethernet hattı, donanım bakım, klima/UPS bakım ve evrak imha hizmetleri.

## Güvenlik varsayımları

Senaryoda proje başlangıcında (Eylül 2026) mevcut olduğu kabul edilen durum:

- Etki alanında merkezi kullanıcı yönetimi, antivirüs, UTM güvenlik duvarı ve 5651 kapsamında log kaydı vardır.
- Bilgi ve İletişim Güvenliği Rehberi uyum çalışması 2025'te başlamış, ancak tamamlanmamıştır.
- Yedekler büyük ölçüde **sistem odasının içindeki** NAS'ta tutulmaktadır; bina dışına haftalık harici disk taşınması düzenli yapılmamaktadır.
- Tedarikçi firmanın uzaktan erişimi sürekli açık bir VPN hesabı üzerinden sağlanmaktadır.
- Sistem odası bodrum katta, dere yatağına yakın bir binadadır; geçmişte (hayali) 2023 taşkınında otoparkı su basmıştır.
- Felaket kurtarma (ikincil sistem odası) yoktur.
- Sistem odasının soğutması tek klimaya bağlıdır; klima arızalanırsa sıcaklık artışını haber verecek bir alarm yoktur.
- Bilinmeyenler: Kullanıcı bilgisayarlarının ve sunucuların yama düzeyi tam olarak raporlanamamaktadır. Varlık envanterinin eksiksiz olduğu henüz doğrulanmamıştır; bu durum risk değerlendirmesinde ve A.8.8 kontrol testinde dikkate alınmıştır.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 05.10.2026 |
| Gözden geçiren | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Uygun | 08.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 12.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 05.10.2026 | İlk taslak | Z. Arslan |
| 1.0 | 12.10.2026 | Komite onayı ile yayın | Z. Arslan |
