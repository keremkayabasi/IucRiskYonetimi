# A.5.24 Kontrol Uygulama ve Etkinlik Testi

**Doküman kodu:** YVB-KTF-004  
**Sürüm:** 1.0  
**Sahip:** Z. Arslan, BGYS Yöneticisi  
**Onaylayan:** E. Aksoy, Bilgi İşlem Müdürü (hayali)  
**Yayın tarihi:** 27.11.2026  
**Gözden geçirme tarihi:** Bir sonraki kontrol testinde  
**ISO 27001 ilişkisi:** Ek A A.5.24 ve 9.1

> Sentetik senaryo kaydıdır. Kişi adları hayalidir; gerçek IP adresi, kimlik bilgisi veya sömürülebilir ayrıntı içermez.

## Kontrol bilgileri

- **Kontrol ID:** A.5.24
- **Kuruluşa özgü kontrol adı:** Olay müdahale hazırlığı ve Kurumsal SOME
- **Kontrol sahibi:** Z. Arslan, BGYS Yöneticisi (hayali)
- **Bağlantılı riskler:** RSK-011, RSK-002
- **SoA durumu:** Uygulandı
- **Test tarihi:** 27.11.2026
- **Test eden:** E. Aksoy, Bilgi İşlem Müdürü (hayali; kontrolü işletenden farklı kişi)

## Uygulama tasarımı

Ayrıntılar `A.5.24_Uygulama_Aciklamasi.md` dosyasındadır.

## Test amacı ve yöntemi

- **Amaç:** Olay müdahale hazırlığının işlediğini ve yasal bildirim kararının süre içinde verilebildiğini masa başı tatbikatla doğrulamak.
- **Yöntem:** Masa başı tatbikat (senaryo: dosya sunucusunda fidye yazılımı ve olası kişisel veri sızıntısı).
- **Örneklem:** Tek tatbikat, 6 katılımcı (SOME üyeleri, KVKK İrtibat Kişisi, Bilgi İşlem Müdürü).

## Test adımları

| Adım | Beklenen sonuç | Kanıt ID | Gerçek sonuç |
|---|---|---|---|
| 1 | SOME görevlendirmesi ve nöbet listesi güncel | KAN-007 | Görevlendirme 20.10.2026 tarihli; nöbet listesi Aralık ayı dahil güncel. Uygun. |
| 2 | Olay 30 dk içinde kaydedilip önceliklendirilir | KAN-008 | Tatbikatta 12 dk'da kaydedildi, 'Kritik' sınıflandı. Uygun. |
| 3 | KVKK ve USOM bildirim kararı 24 saat içinde verilir | KAN-008 | Karar tatbikat saatiyle 3 saatte verildi. Uygun. |
| 4 | Yetkili makam iletişim listesi doğru | KAN-008 | Bir kurumun telefon numarası güncel değil. Tatbikat sırasında düzeltildi (gözlem). |

## Değerlendirme

**Sonuç:** Etkili

**Gerekçe:** Hazırlık, roller ve karar süreleri beklentiyi karşıladı. İletişim listesindeki eski bilgi anında düzeltildi ve kontrolün sonucunu etkilemedi.

**Bulgu veya düzeltici faaliyet:** İletişim listesinin 6 ayda bir doğrulanması prosedüre eklendi (IYL-002).

## Onay

| Rol | Ad soyad | Karar | Tarih |
|---|---|---|---|
| Test eden | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Test tamamlandı | 27.11.2026 |
| Kontrol sahibi | Z. Arslan, BGYS Yöneticisi (hayali) | Sonuç kabul edildi | 27.11.2026 |
| Onaylayan | E. Aksoy, Bilgi İşlem Müdürü (hayali) | Onay | 27.11.2026 |
