# Bilgi Güvenliği Sürekliliği ve Felaket Kurtarma Planı

**Doküman kodu:** YVB-PLN-004  
**Sürüm:** 1.1  
**Sahip:** Bilgi İşlem Müdürü  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 05.11.2026  
**Gözden geçirme tarihi:** 05.11.2027 veya bulut ikincil ortamı devreye alındığında (sürüm 2.0)  
**ISO 27001 ilişkisi:** 8.1; Ek A A.5.29, A.5.30, A.8.13, A.8.14

## Amaç

Kesinti sırasında bilgi güvenliğini korumayı ve kritik bilgi teknolojisi hizmetlerinin belirlenen sürelerde geri kazanılmasını planlar.

## Kritik süreçler

Hizmet kritiklik sınıfları varlık envanterindeki "Hizmet_Kritikligi" sütunuyla aynıdır.

| Süreç/hizmet | Sınıf | Sahip | Azami tolere edilebilir kesinti | RTO | RPO | Bağımlılık |
|---|---|---|---|---|---|---|
| e-Belediye portalı ve online ödeme | Kritik 7/24 | Bilgi İşlem Müdürü | 24 saat | 4 saat | 1 saat | VAR-003, VAR-001, VAR-011, VAR-019, TED-002 |
| BBYS (gelir, vezne, muhasebe) | Kritik 7/24 | Mali Hizmetler Müdürü | 24 saat (vezne kâğıt makbuzla en fazla 1 gün) | 4 saat | 1 saat | VAR-001, VAR-002, VAR-008, VAR-009 |
| Kimlik altyapısı ve ağ | Kritik 7/24 | Sistem ve Ağ Yöneticisi | 8 saat | 4 saat | 24 saat | VAR-008, VAR-011, VAR-019 |
| EBYS ve resmî yazışma | Önemli | Yazı İşleri Müdürü | 2 gün | 1 gün | 24 saat | VAR-006 |
| İmar ve ruhsat | Önemli | İmar ve Şehircilik Müdürü | 3 gün | 1 gün | 24 saat | VAR-005 |
| Sosyal yardım | Önemli | Sosyal Yardım İşleri Müdürü | 3 gün | 2 gün | 24 saat | VAR-004 |
| Mezarlık ve kurs kayıt yazılımları | Düşük | İlgili müdürlükler | 1 hafta | 5 gün | 1 hafta | VAR-023, VAR-024 |

**Mevcut boşluk:** İkincil çalışma ortamı olmadığından "Kritik 7/24" hizmetler için 4 saatlik RTO, yalnızca sistem odası sağlam kaldığında (ör. tek sunucu arızası) sağlanabilmektedir. Sistem odasının kaybında veya tüm kümenin şifrelenmesinde kurtarma, donanım temini ve yedekten yükleme nedeniyle 3-5 gün sürebilir (RSK-018). Bu boşluk YGG-003 ile karara bağlanmıştır.

## Senaryolar ve stratejiler

| Senaryo | Mevcut strateji | Hedef strateji (2027) |
|---|---|---|
| Fidye yazılımı (RSK-002) | Etkilenen sistemlerin yalıtımı; izole yedek ağından geri yükleme; temiz yeniden kurulum | Değiştirilemez yedek (YGG-001); bulutta temiz kurtarma ortamı |
| Sistem odasında su baskını (RSK-005) | Su sensörü erken uyarısı, yükseltilmiş kabinler, bina dışı yedek diskten yeni donanıma kurulum | Bulut DR ortamına geçiş (RIP-018) |
| Soğutma kaybı / enerji kesintisi (RSK-006) | Sıcaklık alarmı; kritik olmayan sunucuların kapatma sırası; UPS ve jeneratör | Yedek klima (YGG-002) |
| Sanallaştırma kümesi arızası | N+1 sunucu; donanım bakım firması (TED-004) ertesi gün parça | Aynı + bulut DR |
| İnternet hattı kesintisi / DDoS (RSK-012) | Semt noktalarında çevrimdışı vezne; servis sağlayıcıya arıza kaydı | DDoS temizleme hizmeti; yedek hat değerlendirmesi |
| Tedarikçinin hizmet verememesi | Kaynak kod emaneti; yazılı işletim prosedürleri | Aynı |
| Kilit personelin yokluğu (RSK-013) | Acil durum erişim zarfı; çapraz eğitim | Ek kadro (YGG-004) |

## Kurtarma adımları

1. **Tetikleme:** Olay Müdahale Prosedürüne (YVB-PRC-003) göre "Kritik" olay veya RTO'yu aşması beklenen kesinti. Kriz ekibini Bilgi İşlem Müdürü toplar.
2. **Kriz rolleri:** Kriz lideri Bilgi İşlem Müdürü; teknik kurtarma Sistem ve Ağ Yöneticisi ve Uygulama Uzmanı; iletişim Basın Yayın Müdürlüğü aracılığıyla Komite Başkanı; güvenlik ve bildirimler BGYS Yöneticisi ve KVKK İrtibat Kişisi.
3. **Kesinti sırasında bilgi güvenliği (A.5.29):** Geçici çözümlerde de erişim kontrolü korunur. Kâğıt makbuz ve formlar kilitli dolapta tutulur ve sisteme girişten sonra imha edilir. Acil durum hesapları kullanıldıysa kullanım sonrası parolaları değiştirilir.
4. **Teknik kurtarma sırası:** (1) ağ ve güvenlik duvarı, (2) kimlik altyapısı, (3) veri tabanı, (4) BBYS, (5) portal ve online ödeme, (6) EBYS, (7) diğerleri.
5. **Doğrulama:** Uygulama Uzmanı ve süreç sahibi birim örnek kayıtlarla doğrular (son tahsilatlar, son ruhsatlar).
6. **Normale dönüş:** Hizmet duyurusu yapılır, olay sonrası inceleme yapılır, plan güncellenir.

## Test planı

| Test | Kapsam | Tarih | Başarı ölçütü | Sonuç | Düzeltme |
|---|---|---|---|---|---|
| Teknik: veri tabanı geri yükleme | BBYS veri tabanı, test ortamı | 24.11.2026 | RTO 4 saat içinde, tutarlılık kontrolü | Başarılı, 2 sa 10 dk (KAN-022) | — |
| Teknik: enerji ve soğutma | UPS/jeneratör, klima kaybı | 19.11.2026 | Jeneratör 2 dk; oda 30 dk boyunca 32 °C altında | Enerji başarılı; soğutma 26. dakikada eşiği aştı (A.7.11) | Yedek klima (YGG-002) |
| Masa başı: fidye yazılımı | Kriz rolleri, bildirim kararları | 27.11.2026 | Bildirim kararı 24 saat içinde | Başarılı, 3 saat (KAN-008) | İletişim listesi doğrulaması (IYL-002) |
| Teknik: tam sistem geri yükleme | BBYS uygulama sanal makinesi, yalıtılmış ağ | Mart 2027 | RTO 4 saat | Planlı | — |
| Geçiş (failover) tatbikatı | Bulut DR ortamı | Ekim 2027 | RTO 4 saat, RPO 1 saat | Planlı (RIP-018) | — |

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Taslak tamamlandı | 30.10.2026 |
| Gözden geçiren | Z. Arslan, BGYS Yöneticisi (hayali) | Uygun | 02.11.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 05.11.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 1.0 | 05.11.2026 | İlk yayın | E. Aksoy |
| 1.1 | 15.12.2026 | Kritiklik sınıfları, test sonuçları ve YGG-001…003 kararları işlendi | E. Aksoy |
