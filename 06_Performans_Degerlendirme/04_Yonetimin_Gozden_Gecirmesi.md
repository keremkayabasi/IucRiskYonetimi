# Yönetimin Gözden Geçirmesi Tutanağı

**Doküman kodu:** YVB-MGT-001  
**Sürüm:** 1.0  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkanı  
**Yayın tarihi:** 11.12.2026  
**Gözden geçirme tarihi:** Bir sonraki YGG (Haziran 2027)  
**ISO 27001 ilişkisi:** 9.3

## Amaç

Üst yönetimin BGYS'nin uygunluğunu, yeterliliğini ve etkinliğini planlı aralıklarla değerlendirdiğini ve gerekli kaynak ve değişiklik kararlarını aldığını kanıtlar.

> Sentetik senaryo kaydıdır. Kişi adları hayalidir.

## Toplantı bilgileri

- **Tarih:** 10.12.2026, 14:00-16:30, Başkanlık toplantı salonu
- **Başkan:** M. Kaya, Belediye Başkanı (hayali)
- **Katılımcılar:** S. Demir (Başkan Yardımcısı, Komite Başkanı), E. Aksoy (Bilgi İşlem Müdürü), Z. Arslan (BGYS Yöneticisi), T. Koç (Mali Hizmetler Müdürü), N. Öztürk (Hukuk İşleri Müdürü, KVKK İrtibat), D. Aydın (İK ve Eğitim Müdürü), R. Polat (Destek Hizmetleri Müdürü); bilgi vermek için K. Yıldız (İç Denetçi) (hepsi hayali)
- **Gözden geçirme dönemi:** BGYS'nin kurulduğu Eylül-Aralık 2026 (ilk YGG)

## Girdiler

| Girdi | Sunulan bilgi ve eğilim | Kaynak/kanıt |
|---|---|---|
| Önceki kararların durumu | İlk YGG'dir; Komite'nin Ekim kararları (politika, kapsam, metodoloji onayı) tamamlandı | Komite tutanağı (KAN-026) |
| İç ve dış husus değişiklikleri | Kasım'da yerel taşkın uyarısı (turuncu) verildi, sistem odası etkilenmedi; 7545 sayılı Kanun kapsamında ikincil mevzuat bekleniyor; tedarikçi erişim modeli değişti | YVB-DOC-003, DGS-PLN-001 |
| İlgili taraf gereksinimleri | Yeni gereksinim GRK-14 (bulut kullanılırsa yalnızca kurum kontrolündeki yerli sağlayıcı); iklim uyum planı gereksinimi (GRK-12) devam ediyor | İlgili taraflar kaydı |
| Uygunsuzluk ve düzeltici faaliyet | DUF-001 (desteği bitmiş sunucu ve açık kalan port, ortak kök neden): eylemler tamamlandı, ara doğrulama etkili. DUF-002 (ayrılan personel hesapları): eylemler tamamlandı, A.5.18 testi etkili. | 07_Iyilestirme/01_Uygunsuzluk_ve_Duzeltici_Faaliyet.csv |
| İzleme ve ölçme | 6 KPI'dan 2'si hedefte (KPI-01, KPI-02); 4'ü hedefin altında ama iyileşme eğiliminde (KPI-03 bilgisayar yaması %94, KPI-04 oltalama %14, KPI-05 portal %99,2, KPI-06 olay kapatma %83) | 01_Izleme_Olcme_Plani.csv |
| Tetkik sonuçları | TET-001: 1 uygunsuzluk (BUL-001), 2 gözlem, 1 iyileştirme fırsatı (IYL-001, tek sistem odasına bağımlılık) | RAP-001 |
| Kontrol testleri | 12 kontrolden 8'i etkili, 4'ü kısmen etkili (A.5.15, A.7.11, A.8.8, A.8.20); kısmen etkili sonuçların tamamı DUF veya RIP'e bağlı | 08_EkA_Kontrol_Kanitlari |
| Hedeflerin durumu | HDF-01 %99,2 (hedef %99,5, 2027 sonu); HDF-02 eğitim %81, tıklama %14 (hedef Haziran 2027); HDF-03 bina dışı yedek %70 (hedef Mart 2027) | 06_BGYS_Hedefleri.csv |
| İlgili taraf geri bildirimi | OLY-001 sonrası 3 vatandaş şikâyeti (portalda başka mükellefin adı görüntülendi); KVKK'ya bildirim yapıldı, Kurul'dan ek bilgi talebi gelmedi | OLY-001 |
| Risk ve işleme planı | 18 risk; 1 kritik (RSK-002, doğal 20) ve 14 yüksek doğal risk. Risk işleme planlarının 5'i tamamlandı, 10'u sürüyor, 3'ü planlı. Kaynak bekleyen eylemler: RIP-002 (ek NAS), RIP-006 (yedek klima), RIP-018 (ikincil ortam) | Risk kaydı, RIP |
| İyileştirme fırsatları | IYL-001 (ikincil ortam), IYL-002 (iletişim listesinin periyodik doğrulanması), IYL-003 (e-posta MFA'sının öne çekilmesi) | 02_Surekli_Iyilestirme_Kaydi.csv |
| Kaynak yeterliliği | BİM 7 kişi; kilit bilgiler 2 kişide (RSK-013); merkezi log ve bulut geçişi ek iş yükü getiriyor | Yetkinlik matrisi |

## Değerlendirme

Yönetim, BGYS'nin kuruluşun bağlamına **uygun** olduğunu ve ilk dört ayda **işletilmeye başlandığını** değerlendirmiştir. Kontrol testlerinin ve tetkikin zayıflıkları gizlemeden ortaya koyması olumlu bulunmuştur. Bununla birlikte, kullanılabilirlik riskleri (RSK-002, RSK-005, RSK-006, RSK-018) mevcut altyapıyla kabul edilebilir seviyeye indirilememektedir ve kaynak kararı gerektirmektedir. BGYS **yeterli ancak henüz tam etkin değildir**. 2027'nin ilk yarısında kaynak gerektiren eylemlerin tamamlanması önceliklidir.

## Kararlar ve çıktılar

| Karar ID | İyileştirme veya değişiklik | Sorumlu | Kaynak | Termin | İzleme |
|---|---|---|---|---|---|
| YGG-001 | **Kaynak:** Değiştirilemez (immutable) yedekleme destekli ikinci NAS alımı; bina dışı kopyanın tüm kritik sistemlere genişletilmesi | Bilgi İşlem Müdürü | 2027 bütçesi, doğrudan temin | 31.03.2027 | RIP-002, HDF-03, KPI-02 |
| YGG-002 | **Kaynak:** Sistem odası için yedek klima (N+1) alımı ve kurulumu; kurulum sonrası A.7.11 testinin tekrarlanması | Destek Hizmetleri Müdürü | 2027 bütçesi, Destek Hizmetleri ödeneği | 31.03.2027 | RIP-006, A.7.11 testi |
| YGG-003 | **Değişiklik:** IYL-001 üzerine, vatandaşa 7/24 hizmet veren e-Belediye portalı, online ödeme ve BBYS için **yurt içinde, kurum kontrolündeki yerli bir bulut hizmet sağlayıcıda ikincil çalışma ortamı** kurulması. İlk aşamada felaket kurtarma, ikinci aşamada portalın birincil olarak taşınması. Şartnameye veri konumu, şifreleme anahtarının belediyede kalması, Rehber ve KVKK uyumu, olay bildirimi, denetim hakkı ve çıkış stratejisi şartları girecek. SoA'da A.5.23 uygulanabilir hale getirilecek, kapsam belgesi güncellenecek (6.3). Ek binada ikincil sistem odası seçeneği, maliyet ve aynı taşkın havzasında bulunması nedeniyle tercih edilmedi. | Bilgi İşlem Müdürü | 2027 yatırım bütçesi | Şartname 31.03.2027; DR ortamı 30.09.2027 | RIP-018, RSK-018, KAN-034 |
| YGG-004 | **Kaynak:** BİM'e bir siber güvenlik uzmanı kadrosu için norm kadro talebi; geçici olarak tedarikçiden 6 aylık log izleme desteği | İK ve Eğitim Müdürü | Norm kadro, 2027 bütçesi | 30.06.2027 | RSK-013, RSK-015 |
| YGG-005 | **Risk kabulü:** RSK-018 artık riskinin (mevcut 15) bulut geçişine kadar en fazla 12 ay süreyle kabul edilmesi onaylandı. RSK-005'in Komite Başkanınca kabulü (artık 10) teyit edildi. | Komite Başkanı | — | 10.12.2027 | Risk kaydı |
| YGG-006 | **Değişiklik:** Üretim sürüm kurulumlarında geri dönüş planı ve test ortamı provası zorunlu hale getirildi (KPI-05 ve OLY-001 dersleri) | Bilgi İşlem Müdürü | Mevcut | 01.01.2027 | KPI-05, A.8.32 |
| YGG-007 | Bir sonraki iç tetkik (TET-002) Mayıs 2027'de; bir sonraki YGG Haziran 2027'de | BGYS Yöneticisi | — | Haziran 2027 | Tetkik programı |

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Tutanak hazırlandı | 10.12.2026 |
| Gözden geçiren | S. Demir, Başkan Yardımcısı (hayali) | Uygun | 11.12.2026 |
| Onaylayan | M. Kaya, Belediye Başkanı (hayali) | Onay | 11.12.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 1.0 | 11.12.2026 | İlk YGG tutanağı | Z. Arslan |
