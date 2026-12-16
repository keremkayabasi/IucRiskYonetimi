# A.5.18 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-002  
**Sürüm:** 1.0  
**Sahip:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü  
**Onaylayan:** Z. Arslan, BGYS Yöneticisi (hayali)  
**Yayın tarihi:** 10.12.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.18 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.18
- **Kuruluşa özgü kontrol adı:** İşe giriş, görev değişikliği ve ayrılışta erişim haklarının yönetimi
- **Kontrol sahibi:** D. Aydın, İnsan Kaynakları ve Eğitim Müdürü (hayali)
- **Bağlantılı riskler:** RSK-008
- **SoA durumu:** Uygulandı
- **Test tarihi:** 10.12.2026
- **Test eden:** Z. Arslan, BGYS Yöneticisi (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.5.18_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** DUF-002 sonrası ayrılış ve görev değişikliği bildirimlerinin zamanında işlendiğini doğrulamak (DUF-002 etkinlik kontrolünün parçası).
- **Yöntem:** Yeniden uygulama ve örnekleme. İK hareket listesindeki her kayıt için hesap durumu ve kapatma zamanı kontrol edildi.
- **Örneklem:** 02.12-09.12.2026 arasındaki tüm personel hareketleri: 3 ayrılış, 6 görev değişikliği (toplam 9).

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | Her hareket için EBYS iş akışı kaydı mevcut | KAN-003 | 9/9 kayıt mevcut. Uygun. |
| 2 | Ayrılan personel hesapları 1 iş günü içinde devre dışı | KAN-003 | 3/3 aynı gün kapatılmış. Uygun. |
| 3 | Görev değiştiren personelin eski birim yetkileri kaldırılmış | KAN-003 | 6/6 uygun; A.5.15 testindeki 2 kullanıcıda yetkiler kaldırılmış. |
| 4 | Aralık hesap mutabakatında İK listesinde olmayan aktif hesap yok | KAN-004 | 0 fark. Uygun. |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Örneklemin tamamında süre ve yetki kuralları sağlandı. Ancak örneklem dönemi kısadır.

**Bulgu veya düzeltici faaliyet:** DUF-002'nin etkinliği Mart 2027'de 3 aylık veriyle yeniden doğrulanacak (KPI-01 ile birlikte).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | Z. Arslan, BGYS Yöneticisi (hayali) | Test tamamlandı | 10.12.2026 |
| Kontrol sahibi | D. Aydın, İnsan Kaynakları ve Eğitim Müdürü (hayali) | Sonuç kabul edildi | 10.12.2026 |
| Onaylayan | Z. Arslan, BGYS Yöneticisi (hayali) | Onay | 10.12.2026 |
