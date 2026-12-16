# İç Tetkik Planı ve Raporu

**Doküman kodu:** YVB-AUD-001 (RAP-001)  
**Sürüm:** 1.0  
**Sahip:** İç Denetçi  
**Onaylayan:** Belediye Başkanı  
**Yayın tarihi:** 30.11.2026  
**Gözden geçirme tarihi:** TET-002 (Mayıs 2027)  
**ISO 27001 ilişkisi:** 9.2

## Amaç

BGYS'nin hem kuruluşun kendi gerekliliklerine hem de TS ISO/IEC 27001:2022'ye uygun olup olmadığını ve etkin uygulanıp uygulanmadığını tarafsız kanıtlarla değerlendirir.

> Sentetik senaryo kaydıdır. Kişi adları hayalidir.

## Tetkik bilgileri

- **Tetkik ID:** TET-001 / Rapor RAP-001
- **Tarih:** 23-24.11.2026
- **Kapsam:** BGYS madde 4-10; Ek A'dan A.5.15, A.5.18, A.5.19, A.5.24, A.6.3, A.7.2, A.7.11, A.8.13. Tetkik edilen birimler: Bilgi İşlem, Mali Hizmetler, Sosyal Yardım İşleri, İnsan Kaynakları ve Eğitim, Destek Hizmetleri.
- **Kriter:** TS ISO/IEC 27001:2022; YVB-POL-001, YVB-MET-001, YVB-PRC-003 ve SoA (v1.0)
- **Tetkikçi ve tarafsızlık gerekçesi:** K. Yıldız, İç Denetçi (hayali). İç Denetim Birimi doğrudan Belediye Başkanına bağlıdır. Tetkikçi BGYS'nin kurulmasında ve işletiminde görev almamıştır ve tetkik edilen hiçbir kontrolün ya da riskin sahibi değildir. Tetkikçinin ISO 27001 iç tetkikçi eğitimi sertifikası İK'da kayıtlıdır (hayali).
- **Örnekleme yöntemi:** Risk temelli yargısal örnekleme. Yüksek ve kritik doğal riskleri olan alanlara (RSK-002, RSK-006, RSK-008, RSK-009) öncelik verildi. Kayıt popülasyonlarından örnek sayısı: 10'dan az kayıtta tamamı, 10-50 kayıtta en az 5, 50'den fazla kayıtta en az 10.

## Tetkik planı

| Gün / saat | Konu | Görüşülen rol | İncelenecek kanıt |
|---|---|---|---|
| 23.11 09:00 | Açılış toplantısı | Başkan Yardımcısı, Bilgi İşlem Müdürü, BGYS Yöneticisi | Tetkik planı |
| 23.11 09:30 | Bağlam, kapsam, ilgili taraflar, liderlik (4, 5) | BGYS Yöneticisi, Başkan Yardımcısı | YVB-DOC-001…004, YVB-POL-001, RACI, Komite tutanağı |
| 23.11 11:00 | Risk değerlendirme ve işleme, SoA, hedefler (6) | BGYS Yöneticisi, 2 risk sahibi | YVB-MET-001, risk kaydı, RIP, SoA, hedefler |
| 23.11 14:00 | Erişim yönetimi (A.5.15, A.5.18) | İK personel işlemleri, BT destek, Sosyal Yardım Müdürü | Ayrılış kayıtları, etki alanı hesap listesi, rol-yetki matrisi |
| 23.11 16:00 | Tedarikçi erişimi (A.5.19) | Bilgi İşlem Müdürü | Sözleşme eki, erişim talepleri |
| 24.11 09:00 | Destek: yetkinlik, eğitim, iletişim, doküman kontrolü (7, A.6.3) | İK ve Eğitim Müdürü, BGYS Yöneticisi | EGT-001, iletişim planı, doküman envanteri |
| 24.11 10:30 | Sistem odası, fiziksel giriş, soğutma (A.7.2, A.7.11) | Destek Hizmetleri Müdürü, Sistem ve Ağ Yöneticisi | Kartlı giriş kayıtları, alarm testi, bakım kayıtları; yerinde gözlem |
| 24.11 13:30 | Yedekleme ve olay yönetimi (A.8.13, A.5.24, 8) | Sistem ve Ağ Yöneticisi, BGYS Yöneticisi | Yedek raporları, geri yükleme kaydı, OLY-001, prosedür |
| 24.11 15:00 | İzleme-ölçme, DUF-001 durumu (9.1, 10.2) | BGYS Yöneticisi | KPI plan, A.8.8 test formu, DUF kaydı |
| 24.11 16:30 | Kapanış toplantısı | Açılıştaki katılımcılar | Bulgu özeti |

## Bulgular

| Bulgu ID | Tür | Gereklilik | Nesnel kanıt | Etki | Sorumlu | Termin |
|---|---|---|---|---|---|---|
| BUL-001 | **Uygunsuzluk** | A.5.18 ve Erişim Kontrolü Politikası (ayrılışta hesabın 1 iş günü içinde kapatılması) | Eylül-Kasım 2026'da ayrılan 8 personelin tamamı incelendi. 2 personelin etki alanı hesabı ayrılıştan 34 ve 41 gün sonra hâlâ aktifti. Bu hesaplarla ayrılış sonrasında oturum açıldığına dair kayıt bulunmadı. İK'nın yazılı ayrılış bildirimi BİM'e ulaşmamış, BİM'de ilgili kayıt yok. | Ayrılan kişinin veya hesabı ele geçirenin yetkisiz erişimi (RSK-008) | İK ve Eğitim Müdürü | 31.12.2026 → DUF-002 |
| BUL-002 | Gözlem | 7.5.2 ve 7.5.3 (doküman kontrolü) | Doküman envanterinde 3 belgenin sürümü (YVB-DOC-002 v0.1) EBYS'de yayımlanan sürümle (v1.0) uyuşmuyor. Tetkik sırasında düzeltildi. | Eski sürümün kullanılma ihtimali | BGYS Yöneticisi | Düzeltildi (24.11.2026) |
| BUL-003 | Gözlem | 9.1 (izleme ve ölçme) | KPI-03'te bilgisayar yama oranı semt hizmet noktaları nedeniyle düşük; analiz yapılmış ancak eylem tanımlanmamış | Hedefin sürekli kaçırılması | Sistem ve Ağ Yöneticisi | YGG'ye girdi |
| BUL-004 | **İyileştirme fırsatı** (IYL-001) | A.5.30 ve A.8.14; RSK-005, KPI-05 | Vatandaşa 7/24 hizmet veren portal, online ödeme ve BBYS tek sistem odasına bağımlı. RTO 4 saat hedeflenmesine karşın ikincil çalışma ortamı yok. Su baskını, şifreleme veya küme arızasında kurtarma günler alabilir. Tetkikçi ikincil ortam seçeneklerinin (ek bina veya yurt içi, kurum kontrolündeki bulut) yönetimce değerlendirilmesini önermektedir. Karar yetkisi tetkikçide değildir. | Uzun süreli hizmet kesintisi | Bilgi İşlem Müdürü | YGG (10.12.2026) |
| BUL-005 | Uygunluk | 6.1.2 (risk değerlendirmesi) | 5 risk (RSK-002, 005, 006, 008, 014) metodolojiyle yeniden puanlandı; sonuçlar kayıtla aynı. Kabul kararları metodolojideki yetkilerle uyumlu (RSK-005 Komite Başkanı). | — | — | — |
| BUL-006 | Uygunluk | A.5.19 | Tedarikçi erişim talepleri (5 örnek) onaylı, süreli ve MFA'lı | — | — | — |
| BUL-007 | Uygunluk | A.7.11 ve 10.2 | A.7.11 testinin "kısmen etkili" sonucu gizlenmemiş, RIP-006 ve YGG gündemine bağlanmış. DUF-001 açılmış, kök neden analizi sürüyor. | — | — | — |

## Sonuç

Tetkik edilen kapsamda BGYS, kuruluşun bağlam ve risklerine uygun biçimde **kurulmuş ve işletilmeye başlanmıştır**. Risk değerlendirmesi tekrarlanabilir. Kontrol testlerinde bulunan zayıflıklar açıkça kaydedilmiş ve iyileştirmeye bağlanmıştır. Bir uygunsuzluk (BUL-001), ayrılış süreci ile erişim yönetimi arasındaki bağlantının fiilen çalışmadığını göstermektedir. Bu, RSK-008'in doğal puanının (12) gerçekleştiğine dair kanıttır ve düzeltici faaliyet gerektirmektedir. İki gözlem ve bir iyileştirme fırsatı yönetimin gözden geçirmesine girdi olarak sunulmuştur.

Bu tetkik bir belgelendirme denetimi değildir ve standarda tam uygunluk beyanı içermez.

## Takip

- BUL-001 için DUF-002 açılmıştır. Kök neden analizi ve düzeltici faaliyet İK ve Eğitim Müdürü sorumluluğundadır. Etkinlik, A.5.18 kontrol testiyle (Aralık 2026) ve 3 aylık veriyle TET-002'de (Mayıs 2027) doğrulanacaktır.
- BUL-004 (IYL-001) yönetimin gözden geçirmesinde karara bağlanmıştır (YGG-003).
- DUF-001'in etkinliği TET-002'de yeniden incelenecektir.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | K. Yıldız, İç Denetçi (hayali) | Rapor tamamlandı | 27.11.2026 |
| Gözden geçiren | S. Demir, Başkan Yardımcısı (hayali) | Bulgular kabul edildi | 29.11.2026 |
| Onaylayan | M. Kaya, Belediye Başkanı (hayali) | Onay | 30.11.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 25.11.2026 | Taslak rapor | K. Yıldız |
| 1.0 | 30.11.2026 | Başkan onayı | K. Yıldız |
