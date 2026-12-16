# Hizmet ve Sistem Sonlandırma İş Akışı

**Doküman kodu:** YVB-WFL-001  
**Bağlı prosedür:** YVB-PLN-003 Operasyonel Planlama ve Kontrol  
**Yönetim sistemi:** BGYS  
**Süreç sahibi:** Sistem ve Ağ Yöneticisi  
**Sürüm:** 1.0 (14.12.2026, DUF-001 düzeltici faaliyeti)  
**Başlangıç tetikleyicisi:** Bir birimin bir hizmeti, uygulamayı, entegrasyonu veya sunucuyu artık kullanmayacağını bildirmesi; tedarikçi sözleşmesinin bitmesi; varlığın destek bitiş tarihine 6 ay kalması  
**Bitiş koşulu:** Kontrol listesinin tüm adımlarının tamamlanması ve varlığın envanterde "Pasif" olarak işaretlenmesi

> Bu iş akışı, envanter dışı kalan Windows Server 2008 R2 sunucusu ile 2025'te sonlandırıldığı halde güvenlik duvarında açık kalan dosya aktarım kuralının **ortak kök nedenini** gidermek için hazırlanmıştır (DUF-001).

## Akış tablosu

| Adım | Rol | Faaliyet | Karar veya kontrol noktası | Evet ise | Hayır ise | Çıktı ve kanıt |
|---|---|---|---|---|---|---|
| 1 | Talep eden birim müdürü | EBYS'den sonlandırma talebi | Hizmet gerçekten kullanılmıyor mu, yasal saklama gereken veri var mı? | 2 | Talep reddedilir | Talep kaydı |
| 2 | Sistem ve Ağ Yöneticisi | Varlık envanterinden hizmete bağlı tüm bileşenlerin listelenmesi: sunucu, veri tabanı, güvenlik duvarı ve NAT kuralları, DNS kayıtları, hizmet hesapları, tedarikçi erişimleri, lisanslar, yedek işleri | Liste eksiksiz mi? (ağ taramasıyla karşılaştırma) | 3 | 2 tekrar | Bileşen listesi |
| 3 | Uygulama Uzmanı + birim | Saklanması gereken verinin taşınması veya arşivlenmesi | Örneklemle doğrulandı mı? | 4 | 3 tekrar | Doğrulama tutanağı |
| 4 | Sistem ve Ağ Yöneticisi | Güvenlik duvarı ve NAT kurallarının devre dışı bırakılması, DNS kayıtlarının silinmesi | Dış ve iç taramada servis kapalı mı? | 5 | 4 tekrar | Değişiklik kaydı, tarama çıktısı |
| 5 | Sistem ve Ağ Yöneticisi | Hizmet ve tedarikçi hesaplarının kapatılması, yedek işlerinin durdurulması, lisansların geri alınması | Tüm hesaplar kapalı mı? | 6 | 5 tekrar | Hesap listesi |
| 6 | Sistem ve Ağ Yöneticisi | Sunucunun kapatılması; 30 gün bekleme (geri dönüş ihtiyacı için) | 30 günde geri dönüş talebi geldi mi? | Bilgi İşlem Müdürü kararı | 7 | — |
| 7 | Destek Hizmetleri + TED-006 | Disklerin güvenli silinmesi veya fiziksel imhası | İmha sertifikası alındı mı? | 8 | 7 tekrar | İmha tutanağı (A.7.14) |
| 8 | BGYS Yöneticisi | Varlık envanterinde "Pasif" işaretleme, risk kaydı ve SoA etkisinin değerlendirilmesi | Etkilenen risk var mı? | RDG kaydı | 9 | Envanter güncellemesi |
| 9 | BGYS Yöneticisi | Kontrol listesinin kapatılması ve arşivlenmesi | — | Bitiş | — | Doldurulmuş kontrol listesi |

## Akış diyagramı

```mermaid
flowchart TD
    A[Sonlandırma talebi<br/>veya destek bitişine 6 ay] --> B{Hizmet kullanılmıyor mu?<br/>Saklanacak veri var mı?}
    B -- Hayır --> Z[Talep reddedilir]
    B -- Evet --> C[Bağlı bileşenleri listele:<br/>sunucu, FW/NAT kuralı, DNS,<br/>hesaplar, tedarikçi erişimi, yedek, lisans]
    C --> D{Ağ taramasıyla<br/>liste eksiksiz mi?}
    D -- Hayır --> C
    D -- Evet --> E[Veriyi taşı veya arşivle,<br/>örneklemle doğrula]
    E --> F[FW ve NAT kurallarını kapat,<br/>DNS kayıtlarını sil]
    F --> G{İç ve dış taramada<br/>servis kapalı mı?}
    G -- Hayır --> F
    G -- Evet --> H[Hesapları kapat, yedek işini durdur,<br/>lisansı geri al]
    H --> I[Sunucuyu kapat, 30 gün bekle]
    I --> J[Diskleri imha et, sertifika al]
    J --> K[Envanterde Pasif işaretle,<br/>risk ve SoA etkisini değerlendir]
    K --> L[Kontrol listesini arşivle]
```

## Kontrol ve görev ayrılığı

- Güvenlik duvarı kuralını kapatan kişi (Sistem ve Ağ Yöneticisi) ile dış taramayla kapandığını doğrulayan kişi (BGYS Yöneticisi) farklıdır.
- Veri taşımanın doğruluğunu talep eden birim onaylar; BİM tek başına onaylayamaz.
- Disk imhasında Destek Hizmetleri temsilcisi tanık olarak bulunur.

## Kayıtlar

| Kayıt | Üretildiği adım | Sorumlu | Saklama yeri | Saklama süresi |
|---|---|---|---|---|
| Sonlandırma talebi | 1 | Birim müdürü | EBYS | 5 yıl |
| Bileşen listesi ve kontrol listesi | 2, 9 | Sistem ve Ağ Yöneticisi | BGYS deposu | 5 yıl |
| Değişiklik kaydı ve tarama çıktısı | 4 | Sistem ve Ağ Yöneticisi | BİM | 2 yıl |
| İmha tutanağı ve sertifika | 7 | Destek Hizmetleri | Arşiv | 10 yıl |

**İlk uygulama:** VAR-021 (Windows Server 2008 R2) ve eski toplu tahakkuk aktarım sunucusu bu iş akışının taslağıyla kapatılmıştır (KAN-020, KAN-024).
