# Güvenlik Duvarı Kural Gözden Geçirmesi ve Dış Tarama Özeti (SENTETİK)

Onaylı dış servis listesi: e-Belediye portalı (HTTPS), VPN geçidi.

| Kontrol | Sonuç |
|---|---|
| Dışarıdan açık bulunan servis | 3: portal (onaylı), VPN (onaylı), dosya aktarım/FTP (ONAYSIZ) |
| Onaysız servisin kaynağı | 2025'te sonlandırılan toplu tahakkuk aktarım hizmeti için tedarikçiye açılmış NAT kuralı; hedef sanal sunucu hâlâ açık |
| Toplam kural | 47 |
| Açıklaması veya sahibi boş kural | 6 |
| Web filtresi ve USOM listesi | Aktif, son güncelleme 01.12.2026 |
| Zaman senkronizasyonu | Tüm cihazlar aynı kaynağa senkron |

Anlık düzeltme: FTP kuralı 02.12.2026 16:40'ta devre dışı bırakıldı (KAN-024). Port numarası, IP ve kural adları depoda yer almaz.
