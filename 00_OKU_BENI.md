# Yeşilvadi Belediyesi ISO 27001 BGYS Proje Deposu

**Ders:** Bilgi Güvenliği ve Risk Yönetimi (BGYS) - TS ISO/IEC 27001:2022 tabanlı uygulama ve kanıt dosyası  
**Kuruluş:** Yeşilvadi Belediyesi (YVB): **hayali** ilçe belediyesi, 80.000 nüfus  
**Çalışma biçimi:** Bireysel (klasör adında grup numarası yerine öğrenci numarası kullanılmıştır)  
**Hazırlayan:** Kerem KAYABAŞI (Öğrenci No: 4801260175)  
**Depo sürümü:** 1.0 (15.12.2026)

> **Önemli uyarılar**
> - Yeşilvadi Belediyesi, kişiler (baş harfli adlar), tedarikçiler, olaylar ve tüm kanıtlar **sentetiktir**. Gerçek bir kuruma ait bilgi, IP adresi, parola, anahtar, kişisel veri veya sömürülebilir açık ayrıntısı içermez.
> - Bu çalışma bir belgelendirme denetimi değildir. Kuruluşun ISO 27001 belgeli olduğu veya standarda tam uyduğu iddia edilmemektedir.
> - Lisanslı standart metni ve Ek A kontrol açıklamaları depoya kopyalanmamıştır. Kaynaklar ve yapay zekâ desteği: `09_Ekler/04_Kaynakca.md`.

## Senaryo özeti

Belediye, vatandaşa sunduğu gelir tahsilatı, e-Belediye, imar-ruhsat, EBYS, sosyal yardım ve KPS hizmetlerini **Ana Hizmet Binası'nın bodrum katındaki kendi sistem odasında, lokal sunucularda** işletmektedir. Çok sayıda tedarikçi yazılımı kullanılmaktadır; bunların bir kısmı 7/24 kritik, bir kısmı düşük önemdedir. 7 kişilik Bilgi İşlem Müdürlüğü, Eylül 2026'da BGYS kurmaya başlamıştır. Depo, Eylül-Aralık 2026 arasındaki ilk BGYS döngüsünü (planla, uygula, kontrol et, önlem al) kanıtlarıyla gösterir.

## Klasör yapısı

| Klasör | İçerik | ISO 27001 |
|---|---|---|
| `01_Kurulus_Baglami` | Profil, iç/dış hususlar (iklim dahil), 10 ilgili taraf / 14 gereksinim, kapsam, süreçler | 4 |
| `02_Liderlik` | Bilgi güvenliği politikası, RACI | 5 |
| `03_Planlama` | Risk metodolojisi, 25 varlık, 18 risk, risk işleme planı, 93 satırlık SoA, 3 hedef, değişiklik planı | 6 |
| `04_Destek` | Kaynak ve yetkinlik, eğitim kaydı, iletişim planı, doküman kontrolü | 7 |
| `05_Isletim` | Operasyonel kontrol, risk gözden geçirmeleri, olay prosedürü ve olay kaydı, süreklilik planı, tedarikçi değerlendirmesi | 8 |
| `06_Performans_Degerlendirme` | 6 KPI, iç tetkik programı ve raporu, yönetimin gözden geçirmesi | 9 |
| `07_Iyilestirme` | 2 düzeltici faaliyet, 3 iyileştirme kaydı | 10 |
| `08_EkA_Kontrol_Kanitlari` | 12 kontrolün uygulama açıklaması ve test formu, 34 kayıtlı kanıt indeksi, sentetik kanıtlar | Ek A |
| `09_Ekler` | Terimler, Komite tutanağı, değişiklik geçmişi, kaynakça, teslim kontrol listesi | — |
| `10_Politika_Prosedur_Is_Akislari` | Erişim kontrolü politikası, yedekleme prosedürü, hizmet sonlandırma iş akışı | 5.2, 7.5, 8.1 |

## İzlenebilirlik zinciri ve kimlikler

**Husus / GRK → VAR → RSK → RIP → SoA (A.x.y) → KAN → kontrol testi / KPI → BUL → DUF / IYL → YGG → güncellenen RSK ve SoA**

| Önek | Kayıt | Dosya |
|---|---|---|
| İH-, DH- | İç / dış husus | 01_Kurulus_Baglami/02_Ic_Dis_Hususlar.md |
| IT-, GRK- | İlgili taraf, gereksinim | 01_Kurulus_Baglami/03_Ilgili_Taraflar_ve_Gereksinimler.csv |
| VAR- | Varlık | 03_Planlama/02_Varlik_Envanteri.csv |
| RSK-, RIP- | Risk, risk işleme planı | 03_Planlama/03_Risk_Kaydi.csv, 04_Risk_Isleme_Plani.csv |
| A.x.y | Ek A kontrolü | 03_Planlama/05_Uygulanabilirlik_Bildirgesi.csv |
| HDF-, KPI- | Hedef, gösterge | 03_Planlama/06_BGYS_Hedefleri.csv, 06_Performans_Degerlendirme/01_Izleme_Olcme_Plani.csv |
| KAN- | Kanıt | 08_EkA_Kontrol_Kanitlari/01_Kanit_Indeksi.csv |
| EGT-, ILT- | Eğitim, iletişim | 04_Destek |
| OLY-, RDG-, TED- | Olay, risk gözden geçirme, tedarikçi | 05_Isletim |
| TET-, BUL-, YGG- | Tetkik, bulgu, YGG kararı | 06_Performans_Degerlendirme |
| DUF-, IYL- | Düzeltici faaliyet, iyileştirme | 07_Iyilestirme |
| YVB-<TÜR>-<NO> | Belge kodu | 00_Dokuman_Envanteri.csv |

Tutarlılık, teslim öncesinde betikle kontrol edilmiştir: her RIP kontrolü SoA'da "Evet" ve aynı risk kimliğini içeriyor; tüm KAN kimlikleri indekste; risk kabulleri metodolojideki yetkilerle uyumlu; CSV sütun sayıları tutarlı; yer tutucu kalmadı.

## Sunum için öne çıkan zincirler

| Konu | Zincir |
|---|---|
| **En önemli 3 risk** | RSK-002 fidye yazılımı (20, kritik); RSK-006 yedeksiz klima (16); RSK-009 desteği bitmiş ve unutulmuş sistemler (16). Ayrıca RSK-018 tek sistem odasına bağımlılık (15) |
| **Kontrol kararları** | RSK-002 → A.8.13 + A.8.22 (izole yedek ağı, aylık geri yükleme testi); RSK-006 → A.7.11 (sıcaklık alarmı, yedek klima); RSK-009 → A.8.8 + A.8.20 + A.5.9 |
| **Bir kontrol testi** | A.8.13 (yedek ağına erişim engelleniyor, geri yükleme 2 sa 10 dk → etkili) veya A.8.8 (envanter dışı Windows Server 2008 R2 → kısmen etkili) |
| **Bir tetkik bulgusu** | BUL-001: ayrılan 2 personelin hesabı 34 ve 41 gün açık → DUF-002 → A.5.18 testi etkili |
| **Bir iyileştirme kararı** | DUF-001: 2008 R2 sunucusu ve açık FTP portu → ortak kök neden → Hizmet ve Sistem Sonlandırma İş Akışı; veya IYL-001 → YGG-003: yurt içi bulut ikincil ortam, SoA'da A.5.23'ün "Hayır"dan "Evet"e dönmesi |

## Proje rolleri (bireysel çalışma)

| Rol | Sorumluluk | Üstlenen |
|---|---|---|
| Proje sorumlusu | Kapsam, takvim, sürüm ve teslim bütünlüğü | Kerem KAYABAŞI |
| BGYS yöneticisi | Madde eşleştirmesi, politika ve doküman kontrolü | Kerem KAYABAŞI |
| Risk analisti | Varlık, risk yöntemi, risk kaydı ve işleme planı | Kerem KAYABAŞI |
| Kontrol ve kanıt sorumlusu | SoA, kontrol uygulamaları, kanıt indeksi ve testler | Kerem KAYABAŞI |
| İç tetkikçi | Tarafsızlık, tetkik planı, örnekleme ve bulgular | Kerem KAYABAŞI; senaryoda bağımsız İç Denetim Birimi (K. Yıldız, hayali) |
| Gözden geçiren | Teslim öncesi tutarlılık kontrolü | Kerem KAYABAŞI; tutarlılık betikleriyle desteklendi |

Bireysel çalışmada tetkikçinin tarafsızlığı senaryo içinde sağlanmıştır: iç tetkiki, BGYS'nin işletiminde görev almayan ve doğrudan Belediye Başkanına bağlı İç Denetim Birimi yapmıştır.

## Okuma sırası

`01` → `02` → `03` (önce metodoloji, sonra risk kaydı ve SoA) → `08` (testler) → `06` → `07` → `04` / `05` / `10` → `09/05_Teslim_Kontrol_Listesi.md`
