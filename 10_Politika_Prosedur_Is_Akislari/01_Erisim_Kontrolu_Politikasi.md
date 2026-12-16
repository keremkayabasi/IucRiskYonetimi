# Erişim Kontrolü Politikası

**Doküman kodu:** YVB-POL-002  
**Yönetim sistemi:** BGYS  
**Sürüm:** 1.1  
**Politika sahibi:** Bilgi İşlem Müdürü  
**Onaylayan:** Belediye Başkan Yardımcısı (Bilgi Güvenliği Komitesi Başkanı)  
**Yayın tarihi:** 05.11.2026  
**Gözden geçirme tarihi:** 05.11.2027  
**İlgili standart maddeleri:** 5.2 (konuya özgü politika); Ek A A.5.15-A.5.18, A.8.2, A.8.3, A.8.5

## Amaç

Belediye bilgi sistemlerine ve bilgilerine erişimin yalnızca görev gereği, yetkili kişilerce ve izlenebilir biçimde yapılmasını sağlar (RSK-004, RSK-007, RSK-008, RSK-010, RSK-014).

## Kapsam

BGYS kapsamındaki tüm uygulamalar (BBYS, portal, EBYS, KPS entegrasyonu, CBS ve diğerleri), sunucular, ağ cihazları ve veri tabanları; tüm personel, stajyerler ve tedarikçi personeli. İstisnalar yalnızca "Uyum ve istisnalar" bölümüne göre verilir.

## Politika ilkeleri

- **Bilmesi gereken ve en az yetki:** Yetki görev tanımına göre verilir. Birim müdürü onaylamadan yetki tanımlanmaz. Özel nitelikli veriler (sosyal yardım) ve KPS sorgu yetkisi ayrı rollerle yönetilir.
- **Bireysel hesap:** Ortak kullanıcı hesabı kullanılmaz. Hizmet hesapları sahipli, belgelenmiş ve etkileşimli oturuma kapalıdır.
- **Kimlik doğrulama:** Parolalar en az 12 karakterdir ve ilk girişte değiştirilir. VPN, tedarikçi ve yönetici hesaplarında MFA zorunludur. E-postada MFA 2027'de zorunlu hale gelecektir.
- **Ayrıcalıklı erişim:** Yönetici işlemleri günlük kullanıcı hesabından ayrı hesaplarla yapılır. Veri tabanına doğrudan yazma yetkisi en fazla 2 kişidedir. Ayrıcalıklı hesaplar çeyrekte bir gözden geçirilir (KPI-01).
- **Personel hareketleri (DUF-002):** İşe giriş, görev değişikliği ve ayrılış İK tarafından EBYS "Personel Hareket Bildirimi" iş akışına girilir. Ayrılışta tüm hesaplar ve kartlar **en geç 1 iş günü** içinde kapatılır. Görev değişikliğinde eski birim yetkileri aynı sürede kaldırılır. Her ay İK listesi ile hesaplar karşılaştırılır.
- **Tedarikçi erişimi:** Yalnızca talep üzerine, en fazla 8 saat süreyle, kişiye özel hesap ve MFA ile açılır. Oturumlar kayıt altına alınır.
- **Gözden geçirme:** Birim müdürleri kendi birimlerinin uygulama yetkilerini çeyrekte bir gözden geçirir. KPS sorgu logları aylık incelenir.
- **Kayıt:** Oturum açma, yetki değişikliği ve veri tabanı değişiklikleri loglanır, loglar değiştirilmeye karşı korunur.

## Roller ve sorumluluklar

| Rol | Sorumluluk | Yetki veya karar sınırı |
|---|---|---|
| Birim müdürü | Personelinin yetki talebini onaylar, çeyreklik gözden geçirmeyi yapar | Kendi birimi |
| İK ve Eğitim Müdürü | Personel hareketlerini zamanında bildirir | Bildirim |
| Sistem ve Ağ Yöneticisi | Etki alanı, VPN ve ayrıcalıklı hesapları yönetir, aylık mutabakatı yapar | Teknik uygulama |
| Uygulama ve Veri Tabanı Destek Uzmanı | BBYS rollerini tanımlar, KPS loglarını inceler | Uygulama içi roller |
| Bilgi İşlem Müdürü | Tedarikçi erişimini ve politika istisnalarını onaylar | Orta seviyeye kadar istisna |
| Komite Başkanı | Yüksek riskli istisnaları onaylar | Metodolojiye göre |

## Uyum ve istisnalar

Politikaya aykırılık olay olarak bildirilir ve disiplin süreci uygulanabilir. İstisna talebi gerekçe, süre (en fazla 6 ay) ve telafi edici önlemle EBYS'den yapılır. İstisna kayıtları BGYS Yöneticisinde tutulur.

## İzleme ve gözden geçirme

Etkinlik göstergeleri: KPI-01, aylık mutabakatta fark sayısı (hedef 0), A.5.15 ve A.5.18 kontrol testleri. Politika yılda bir ve erişimle ilgili her uygunsuzlukta gözden geçirilir.

## İlgili dokümanlar ve kayıtlar

- Üst politika: YVB-POL-001
- Kayıtlar: Rol-yetki matrisi (KAN-001), erişim gözden geçirme tutanakları (KAN-002), personel hareket kayıtları (KAN-003), hesap mutabakatı (KAN-004), tedarikçi erişim kayıtları (KAN-006)
- İş akışı: Hizmet ve Sistem Sonlandırma İş Akışı (YVB-WFL-001): hesap kapatma adımı

## Onay ve değişiklik geçmişi

| Sürüm | Tarih | Değişiklik özeti | Hazırlayan | Onaylayan |
|---|---|---|---|---|
| 1.0 | 05.11.2026 | İlk yayın | E. Aksoy (hayali) | S. Demir (hayali) |
| 1.1 | 03.12.2026 | DUF-002: görev değişikliği ve EBYS iş akışı hükmü, aylık mutabakat | E. Aksoy (hayali) | S. Demir (hayali) |
