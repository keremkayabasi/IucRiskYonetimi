# Bilgi Güvenliği Risk Değerlendirme Metodolojisi

**Doküman kodu:** YVB-MET-001  
**Sürüm:** 1.0  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 12.10.2026  
**Gözden geçirme tarihi:** 12.10.2027 veya tetikleyici olayda  
**ISO 27001 ilişkisi:** 6.1.2, 6.1.3 ve 8.2, 8.3

## Amaç

Yeşilvadi Belediyesi'nde bilgi güvenliği risklerinin aynı ölçütlerle tanımlanmasını, analiz edilmesini, değerlendirilmesini ve kabul edilmesini sağlar. Farklı kişiler aynı riski bu belgeye göre puanladığında **aynı veya yakın sonuca** ulaşmalıdır.

## Kapsam ve roller

Metodoloji, BGYS kapsamındaki (YVB-DOC-002) tüm bilgi varlıklarına, süreçlere ve tedarikçi arayüzlerine uygulanır.

| Rol | Görev |
|---|---|
| BGYS Yöneticisi | Risk çalıştaylarını kolaylaştırır, risk kaydını tutar, tutarlılığı kontrol eder |
| Risk sahibi | Riskin puanlanmasına katılır, işleme seçeneğini önerir, işleme planını izler, yetkisi dahilindeki riskleri kabul eder. Risk sahibi, riskin gerçekleştiği süreçten veya varlıktan sorumlu müdür ya da yöneticidir |
| Varlık sahibi | Varlığın gizlilik, bütünlük ve kullanılabilirlik değerini belirler |
| Bilgi Güvenliği Komitesi Başkanı | Yüksek seviyeli risklerin kabulünü ve işleme planlarını onaylar |
| Belediye Başkanı | Kritik seviyeli risklerin kabulüne karar verir; kaynak gerektiren işleme planlarını yönetimin gözden geçirmesinde onaylar |

## Yöntem adımları

1. **Varlık belirleme:** Varlık envanteri (02_Varlik_Envanteri.csv) güncellenir ve her varlığa 1-5 arası G/B/K değeri verilir.
2. **Risk tanımlama:** Her varlık veya süreç için tehdit, zafiyet ve etki senaryoları yazılır. Girdiler: iç ve dış hususlar (YVB-DOC-003), ilgili taraf gereksinimleri, olay kayıtları, tetkik bulguları, tarama sonuçları, USOM duyuruları.
3. **Risk analizi:** Mevcut kontroller dikkate alınarak **doğal (mevcut durum) risk** olasılığı ve etkisi puanlanır.
4. **Risk değerlendirme:** Puan, aşağıdaki seviye tablosuyla karşılaştırılır ve işleme önceliği belirlenir.
5. **Risk işleme:** İşleme seçeneği seçilir, Ek A kontrolleri belirlenir, risk işleme planı (04_Risk_Isleme_Plani.csv) yazılır, SoA güncellenir.
6. **Artık risk ve kabul:** Planlanan kontroller uygulandıktan sonraki **artık risk** puanlanır ve yetkili rol tarafından kabul edilir.

## Risk senaryosu formatı

> **[Tehdit aktörü veya olay]**, **[zafiyet veya koşul]** nedeniyle **[varlık veya süreç]** üzerinde **[gizlilik/bütünlük/kullanılabilirlik]** kaybına yol açabilir; sonuç olarak **[iş etkisi]**.

Örnek: *Dış saldırgan, tedarikçinin sürekli açık VPN hesabının ele geçirilmesi nedeniyle BBYS veri tabanına erişerek mükellef kayıtlarının gizlilik ve bütünlüğünü bozabilir; sonuç olarak KVKK ihlal bildirimi ve tahsilat kayıtlarında güven kaybı oluşur.*

## Olasılık ölçeği

| Puan | Tanım | Yeşilvadi Belediyesi için ölçülebilir açıklama |
|---|---|---|
| 1 | Çok düşük | Belediyede veya benzer belediyelerde görülmemiş; 10 yılda bir kereden az beklenir |
| 2 | Düşük | Benzer belediyelerde nadiren görülmüş; 3-10 yılda bir beklenir |
| 3 | Orta | Kamu kurumlarında bilinen bir senaryo; Belediyede yılda bir ile 3 yılda bir arasında beklenir veya küçük ölçekli örneği yaşanmıştır |
| 4 | Yüksek | Yılda birkaç kez beklenir; kontroller zayıf veya kanıtlanmamış; USOM ve sektörde güncel saldırı kampanyası var |
| 5 | Çok yüksek | Ayda bir veya daha sık; zafiyet bilinen ve dışarıdan doğrudan erişilebilir durumda ya da olay şu an yaşanıyor |

## Etki ölçeği

En yüksek puanı veren boyut esas alınır.

| Puan | Tanım | Hizmet kesintisi | Kişisel veri | Mali | Yasal ve itibari |
|---|---|---|---|---|---|
| 1 | İhmal edilebilir | Vatandaşa yansımayan, 1 saatten kısa kesinti | Kişisel veri etkilenmez | 10.000 TL altı | Etki yok |
| 2 | Sınırlı | Tek bir birimde 1-4 saat kesinti | 10 kişiden az kişinin genel nitelikli verisi | 10.000-100.000 TL | İç şikâyet, birim düzeyinde uyarı |
| 3 | Orta | Bir kritik hizmette 4-24 saat kesinti (ör. vezne çalışmıyor) | 10-1.000 kişinin genel nitelikli verisi | 100.000-1 milyon TL | KVKK'ya bildirim gerektiren ihlal; yerel basında haber |
| 4 | Ciddi | Birden fazla kritik hizmette 1-3 gün kesinti | 1.000'den fazla kişinin genel nitelikli verisi veya herhangi bir özel nitelikli veri | 1-5 milyon TL | Kurul cezası, Sayıştay bulgusu, protokolün (KPS) askıya alınması, ulusal basında haber |
| 5 | Kritik | Tüm hizmetlerde 3 günden uzun kesinti veya veri kaybı | Mükellef veri tabanının tamamı veya büyük kısmı | 5 milyon TL üzeri | Cezai soruşturma, ulusal düzeyde kalıcı itibar kaybı |

## Risk hesabı ve seviyeleri

**Risk puanı = Olasılık x Etki** (doğal ve artık risk için aynı formül)

| Puan | Seviye | İşleme gerekliliği | Kabul yetkisi |
|---|---|---|---|
| 1-4 | Düşük | İşleme zorunlu değil; mevcut kontroller sürdürülür | Risk sahibi |
| 5-9 | Orta | Makul maliyetle azaltılabiliyorsa azaltılır; aksi halde kabul edilebilir | Risk sahibi (BGYS Yöneticisi bilgilendirilir) |
| 10-16 | Yüksek | İşleme planı zorunlu; 6 ay içinde artık riskin 9 veya altına indirilmesi hedeflenir | Bilgi Güvenliği Komitesi Başkanı |
| 17-25 | Kritik | Acil işleme; ilk önlemler 30 gün içinde; yönetimin gözden geçirmesine raporlanır | Yalnızca Belediye Başkanı; en fazla 6 ay süreli, telafi edici önlemle |

**Eşiklerin gerekçesi:** BİM'in 7 kişilik kapasitesi aynı anda çok sayıda riski işlemeye yetmez. Bu yüzden zorunlu işleme eşiği 10'da tutulmuştur. Böylece bir varlıkta en az "ciddi etki ve orta olasılık" (4x3=12) ya da "orta etki ve yüksek olasılık" (3x4=12) bulunan riskler mutlaka işlenir. Özel nitelikli veri ve tüm hizmetlerin kesintisi kritik etki sınıfında olduğu için tek bir olasılık artışıyla bile yüksek seviyeye çıkar.

## Risk işleme seçenekleri

| Seçenek | Ne zaman seçilir | Örnek |
|---|---|---|
| Azaltma | Riskin kaynağı belediyenin kontrolünde ve kontrol maliyeti beklenen kayıptan düşükse (varsayılan seçenek) | MFA, yedek klima, ağ bölütleme |
| Kaçınma | Riski doğuran faaliyet kritik değilse veya güvenli hale getirilemiyorsa; faaliyet sonlandırılır | Desteği bitmiş sunucunun kapatılması, gereksiz servisin kaldırılması |
| Paylaşma / transfer | Riskin bir kısmı sözleşme veya sigortayla daha yetkin bir tarafa aktarılabiliyorsa; **hesap verebilirlik belediyede kalır** | Kart verisinin bankanın ödeme sayfasında işlenmesi, tedarikçi sözleşmesine güvenlik şartı ve tazminat maddesi |
| Kabul | Puan kabul eşiği altındaysa veya kalan risk yetkili rolün onayıyla bilinçli olarak üstleniliyorsa | Düşük seviyedeki riskler |

## Risk kabul kriterleri

- Artık risk **9 veya altındaysa** risk sahibi tarafından kabul edilebilir.
- Artık risk **10-16** ise yalnızca Komite Başkanı kabul edebilir. Kabul kararı gerekçeyi, süreyi (en fazla 12 ay) ve bir sonraki gözden geçirme tarihini içerir.
- Artık risk **17 ve üzeriyse** yalnızca Belediye Başkanı en fazla 6 ay için kabul edebilir. Kabulde telafi edici önlem tanımlanmalıdır.
- Kabul kararı risk kaydının "Kabul_Karari" sütununa onaylayan rol ve tarihle yazılır ve yönetimin gözden geçirmesinde raporlanır.
- **Yasal yükümlülükten doğan riskler** (ör. KVKK ihlal bildirimi) puan ne olursa olsun yalnızca "kabul" seçeneğiyle kapatılamaz.

## Gözden geçirme tetikleyicileri

Risk değerlendirmesi **yılda en az bir kez** (planlı, Ekim ayında) ve aşağıdaki durumlarda tekrarlanır. Her gözden geçirme 05_Isletim/02_Risk_Degerlendirme_Gozden_Gecirme_Kaydi.csv dosyasına kaydedilir:

- Orta veya üstü öncelikli bilgi güvenliği olayı
- Yeni bir sistem, hizmet veya tedarikçi devreye alınması ya da birinin sonlandırılması
- Kontrol testinin "etkisiz" veya "kısmen etkili" çıkması, tetkikte uygunsuzluk tespiti
- Tarama veya USOM duyurusunda kritik bir zafiyet
- Mevzuat değişikliği veya önemli bir ilgili taraf talebi
- Aşırı hava olayı uyarısı gibi bağlam değişiklikleri

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 02.10.2026 |
| Gözden geçiren | Bilgi Güvenliği Komitesi (hayali) | Uygun | 09.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 12.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 02.10.2026 | İlk taslak | Z. Arslan |
| 1.0 | 12.10.2026 | Komite onayı ile yayın | Z. Arslan |
