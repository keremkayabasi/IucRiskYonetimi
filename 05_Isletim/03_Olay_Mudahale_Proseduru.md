# Bilgi Güvenliği Olay Müdahale Prosedürü

**Doküman kodu:** YVB-PRC-003  
**Sürüm:** 1.1  
**Sahip:** BGYS Yöneticisi (Kurumsal SOME sorumlusu)  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 20.10.2026  
**Gözden geçirme tarihi:** 20.10.2027 veya kritik olay/tatbikat sonrası  
**ISO 27001 ilişkisi:** 8.1; Ek A A.5.24-A.5.28, A.6.8

## Amaç

Bilgi güvenliği olaylarının bildirilmesini, sınıflandırılmasını, sınırlandırılmasını, giderilmesini, kurtarma ve ders çıkarma adımlarını tanımlar. KVKK ve 7545 sayılı Kanun kapsamındaki bildirim yükümlülüklerinin süresinde yerine getirilmesini sağlar (RSK-011, GRK-04, GRK-06).

## Kurumsal SOME

20.10.2026 tarihli Başkanlık onayıyla Kurumsal SOME kurulmuştur: BGYS Yöneticisi (sorumlu), Sistem ve Ağ Yöneticisi, Uygulama ve Veri Tabanı Destek Uzmanı. KVKK İrtibat Kişisi ve Bilgi İşlem Müdürü gerektiğinde katılır. Mesai dışında haftalık nöbet listesine göre nöbet telefonu üzerinden 7/24 ulaşılabilir.

## Bildirim kanalları

| Bildiren | Kanal | Erişilebilirlik |
|---|---|---|
| Çalışan | Dahili 4444, bilgiguvenligi@ adresi, e-postadaki "Bildir" düğmesi | Mesai içi BİM destek; mesai dışı nöbet telefonuna yönlenir |
| Vatandaş | Beyaz Masa (çağrı merkezi ve web formu), Beyaz Masa kaydı BİM'e aktarılır | Mesai içi; web formu 7/24 |
| Tedarikçi | Sözleşme ekinde tanımlı e-posta ve nöbet telefonu; 24 saat içinde bildirim yükümlülüğü | 7/24 |
| USOM / dış kurum | Kurumsal SOME kanalı | 7/24 |

## Önceliklendirme

| Seviye | Ölçüt | İlk yanıt süresi | Hedef kapatma | Eskalasyon |
|---|---|---|---|---|
| Kritik | Birden fazla kritik hizmet durdu; fidye yazılımı; özel nitelikli veri veya toplu kişisel veri ihlali şüphesi | 30 dk | 5 gün | Bilgi İşlem Müdürü, Komite Başkanı, KVKK İrtibat Kişisi hemen |
| Yüksek | Tek kritik hizmette kesinti; sınırlı kişisel veri ifşası; ayrıcalıklı hesap ele geçirilmesi şüphesi | 1 saat | 10 gün | Bilgi İşlem Müdürü; kişisel veri varsa KVKK İrtibat Kişisi |
| Orta | Tek kullanıcı hesabının ele geçirilmesi; zararlı yazılımın tek cihazda engellenmesi | 4 saat | 15 gün | BGYS Yöneticisi |
| Düşük | Politika ihlali, başarısız saldırı girişimi, kayıp ama şifreli cihaz | 1 iş günü | 30 gün | BGYS Yöneticisi |

## Müdahale adımları

1. **Kaydetme ve ilk doğrulama:** BT destek olayı 05_Isletim/04_Olay_Kaydi.csv'ye OLY-numarasıyla kaydeder; olayın gerçek olup olmadığını doğrular.
2. **Sınıflandırma ve eskalasyon:** BGYS Yöneticisi yukarıdaki tabloya göre öncelik verir ve eskalasyon yapar.
3. **Sınırlandırma:** Etkilenen sistem ağdan ayrılır, hesaplar kilitlenir, gerekirse tedarikçi erişimi açılır veya kapatılır. Yedeklerin izole olduğu doğrulanır.
4. **Kök nedenin giderilmesi:** Zararlı yazılım temizlenir, açık kapatılır, yapılandırma düzeltilir.
5. **Kurtarma ve doğrulama:** Yedekten geri yükleme (YVB-PRC-002) yapılır, hizmet test edilip birimlere ve gerekirse vatandaşa duyurulur.
6. **Delil ve iletişim yönetimi:** Loglar ve disk imajları değiştirilmeden alınır, özet değeri (hash) kaydedilir, erişim zinciri tutulur. Basına ve vatandaşa açıklama yalnızca Basın Yayın Müdürlüğü üzerinden Komite Başkanı onayıyla yapılır.
7. **Olay sonrası inceleme:** Kritik ve yüksek olaylarda 10 iş günü içinde ders çıkarma toplantısı yapılır. Sonuç risk gözden geçirmesini tetikler (RDG) ve gerekiyorsa DUF açılır.

## Yasal ve sözleşmesel bildirim

```mermaid
flowchart TD
    A[Olay kaydedildi] --> B{Kişisel veri etkilendi mi<br/>veya etkilenmiş olabilir mi?}
    B -- Evet --> C[KVKK İrtibat Kişisi ve Komite Başkanı<br/>ihlal değerlendirmesi]
    C --> D[Kurula gecikmeksizin ve en geç 72 saat içinde bildirim<br/>ILT-005]
    D --> E[Etkilenen kişilere makul sürede bildirim]
    B -- Hayır --> F{Siber olay mı?<br/>saldırı, sızma, zararlı yazılım, hizmet engelleme}
    E --> F
    F -- Evet --> G[Kurumsal SOME üzerinden<br/>USOM / Siber Güvenlik Başkanlığı bildirimi ILT-006]
    F -- Hayır --> H[İç kayıt ve takip]
    G --> I{KPS veya e-Devlet<br/>entegrasyonu etkilendi mi?}
    H --> I
    I -- Evet --> J[Protokol gereği ilgili kuruma bildirim]
    I -- Hayır --> K[Olay sonrası inceleme]
    J --> K
```

Bildirim kararı Komite Başkanı tarafından verilir; Komite Başkanına ulaşılamazsa Bilgi İşlem Müdürü karar verir. Bildirim yapılmamasına karar verilen ihlal şüphelerinde gerekçe olay kaydına yazılır.

## Yetkili makam ve kriz iletişim listesi

Liste BİM nöbet klasöründe tutulur. IYL-002 kapsamında **6 ayda bir** doğrulanır. Son doğrulama 15.12.2026'da yapılmıştır. Telefon numaraları ve kişisel iletişim bilgileri gizlilik nedeniyle bu depoya konmamıştır.

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Hazırlayan | Z. Arslan, BGYS Yöneticisi (hayali) | Taslak tamamlandı | 14.10.2026 |
| Gözden geçiren | N. Öztürk, KVKK İrtibat Kişisi (hayali) | Uygun | 17.10.2026 |
| Onaylayan | S. Demir, Başkan Yardımcısı (hayali) | Onay | 20.10.2026 |

## Değişiklik geçmişi

| Sürüm | Tarih | Değişiklik | Değiştiren |
|---|---|---|---|
| 1.0 | 20.10.2026 | İlk yayın; SOME kuruluşu | Z. Arslan |
| 1.1 | 15.12.2026 | IYL-002: iletişim listesinin 6 ayda bir doğrulanması; Beyaz Masa kanalı eklendi (OLY-001 dersi) | Z. Arslan |
