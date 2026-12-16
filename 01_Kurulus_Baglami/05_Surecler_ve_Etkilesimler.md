# BGYS Süreçleri ve Etkileşimleri

**Doküman kodu:** YVB-DOC-004  
**Sürüm:** 1.0  
**Sahip:** BGYS Yöneticisi  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 12.10.2026  
**Gözden geçirme tarihi:** 12.10.2027  
**ISO 27001 ilişkisi:** 4.4

## Amaç

BGYS süreçlerinin girdilerini, çıktılarını, sahiplerini ve birbirleriyle bağlantılarını gösterir. Her sürecin çıktısı, bir sonraki sürecin girdisi olarak bu depodaki bir kayda karşılık gelir.

## Süreç haritası

| No | Süreç | Girdi | Temel faaliyet | Çıktı (kayıt) | Sahip | Bağlantılı süreç | Ölçüm |
|---|---|---|---|---|---|---|---|
| S-01 | Bağlam ve kapsam yönetimi | Mevzuat, ilgili taraf talepleri, iklim ve teknoloji değişiklikleri | Hususların ve gereksinimlerin belirlenmesi, kapsamın tanımlanması | YVB-DOC-001, YVB-DOC-002, YVB-DOC-003, ilgili taraflar kaydı | BGYS Yöneticisi | S-02, S-12 | Yıllık gözden geçirme yapıldı mı |
| S-02 | Risk yönetimi | Kapsam, varlık envanteri, hususlar, olaylar, tetkik bulguları | Risk tanımlama, analiz, değerlendirme, işleme, kabul | Varlık envanteri, risk kaydı, risk işleme planı, risk gözden geçirme kaydı | BGYS Yöneticisi (kolaylaştırıcı); riskler için risk sahipleri | S-03, S-06, S-12 | İşleme planlarının hedef tarihte tamamlanma oranı |
| S-03 | Kontrol seçimi ve SoA yönetimi | Risk işleme planı, ilgili taraf gereksinimleri | 93 Ek A kontrolü için uygulanabilirlik kararı, gerekçe ve sahip atanması | Uygulanabilirlik Bildirgesi | BGYS Yöneticisi | S-04, S-10 | SoA'da gerekçesiz satır sayısı (hedef 0) |
| S-04 | Kontrol uygulama ve kanıt yönetimi | SoA, politikalar ve prosedürler | Kontrolün işletilmesi, kanıtın üretilmesi ve indekslenmesi, etkinlik testi | Kanıt indeksi, kontrol test formları | Kontrol sahipleri | S-09, S-11 | Test edilen kontrollerin etkinlik oranı |
| S-05 | Doküman kontrolü | Yeni veya değişen belge talebi | Kodlama, onay, yayın, sürüm takibi, arşiv | Doküman envanteri, değişiklik geçmişi | BGYS Yöneticisi | Tüm süreçler | Gözden geçirme tarihi geçmiş belge sayısı |
| S-06 | Erişim ve kimlik yönetimi | İK işe giriş, görev değişikliği ve ayrılış bildirimleri | Hesap açma, yetkilendirme, ayrıcalıklı hesap yönetimi, çeyreklik gözden geçirme | Erişim talep kayıtları, gözden geçirme tutanakları | Sistem ve Ağ Yöneticisi | S-02, S-09 | KPI-01 |
| S-07 | Değişiklik ve yapılandırma yönetimi | Tedarikçi sürümleri, yama bildirimleri, iyileştirme talepleri | Test ortamında deneme, onay, uygulama, geri dönüş | Değişiklik kayıtları, yama raporu | Bilgi İşlem Müdürü | S-02, S-08 | KPI-03 |
| S-08 | Yedekleme ve süreklilik | Kritik hizmetler, RTO/RPO hedefleri | Yedekleme, bina dışına taşıma, geri yükleme testi, süreklilik tatbikatı | Yedek raporları, geri yükleme test kayıtları, tatbikat raporu | Sistem ve Ağ Yöneticisi | S-02, S-09 | KPI-02, HDF-03 |
| S-09 | Olay yönetimi | Personel, tedarikçi, vatandaş bildirimleri, log uyarıları, USOM duyuruları | Kayıt, sınıflandırma, müdahale, yasal bildirim, ders çıkarma | Olay kaydı, KVKK ve Siber Güvenlik Başkanlığı bildirim kayıtları | BGYS Yöneticisi (Kurumsal SOME sorumlusu) | S-02, S-13 | KPI-06 |
| S-10 | Tedarikçi yönetimi | Sözleşmeler, hizmet talepleri | Ön değerlendirme, güvenlik şartları, erişim yönetimi, yıllık değerlendirme | Tedarikçi değerlendirme kaydı | Bilgi İşlem Müdürü | S-02, S-06 | Yıllık değerlendirmesi yapılan kritik tedarikçi oranı |
| S-11 | Yetkinlik, eğitim ve farkındalık | Yetkinlik matrisi, olaylar, oltalama sonuçları | Eğitim planlama ve verme, oltalama simülasyonu, değerlendirme | Eğitim kaydı | İnsan Kaynakları ve Eğitim Müdürü | S-09, S-12 | KPI-04, HDF-02 |
| S-12 | İzleme, ölçme ve yönetimin gözden geçirmesi | KPI'lar, hedefler, tetkik sonuçları, risk durumu | Ölçüm, analiz, üst yönetime raporlama, karar alma | İzleme ölçme planı, YGG tutanağı | BGYS Yöneticisi; karar: Belediye Başkanı | S-01, S-13 | Yılda en az bir YGG yapıldı mı |
| S-13 | İç tetkik ve iyileştirme | Tetkik programı, olaylar, başarısız testler, KPI sapmaları | Tarafsız tetkik, uygunsuzluk, kök neden analizi, düzeltici faaliyet, etkinlik kontrolü | Tetkik raporu, DUF ve iyileştirme kayıtları | İç Denetçi (tetkik); BGYS Yöneticisi (DUF takibi) | S-02, S-12 | DUF'lerin zamanında kapatılma oranı |

## Planla - uygula - kontrol et - önlem al döngüsü

```mermaid
flowchart LR
    P["PLANLA<br/>S-01 Bağlam ve kapsam<br/>S-02 Risk yönetimi<br/>S-03 SoA"] --> D["UYGULA<br/>S-04 Kontroller ve kanıt<br/>S-05..S-11 Destek ve işletim"]
    D --> C["KONTROL ET<br/>S-12 İzleme ve ölçme<br/>S-13 İç tetkik"]
    C --> A["ÖNLEM AL<br/>S-12 Yönetimin gözden geçirmesi<br/>S-13 Düzeltici faaliyet"]
    A --> P
```

Bu depodaki kayıtlar döngünün izlenebilirliğini şu kimlik zinciriyle sağlar:

**GRK / husus → VAR → RSK → RIP → SoA (A.x.y) → KAN → test / KPI → BUL → DUF → YGG kararı → güncellenen RSK ve SoA**

Örnek zincir (yedeksiz klima): İH-09 ve iklim değerlendirmesi → GRK-12 → sistem odası soğutma altyapısı → RSK-006 → RIP-006 → A.7.11 → kanıt ve test → YGG-002 (yedek klima bütçe kararı).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 06.10.2026 |
| Gözden geçiren | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Uygun | 09.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 12.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 0.1 | 06.10.2026 | İlk taslak | Z. Arslan |
| 1.0 | 12.10.2026 | Komite onayı ile yayın | Z. Arslan |
