# Sürüm notları

## v1.4.2
- **Yeni logo ve sade tasarım:** aşağı bakan fiyat etiketi logosu; tek hap indirim oranı, düz saat, ₺ simgesi artık her bilgisayarda görünür.

## v1.4.1
- **TL + dolar:** Steam ve Epic fiyatları iki para biriminde. Dolar kuru otomatik güncellenir (6 saatte bir; kaynak frankfurter.dev, yedek open.er-api.com).
- Steam TR fiyatı dolar olduğu için TL satırı kurla hesaplanır ve ≈ ile işaretlenir.
- Epic indirimlerinde Epic'in gerçek TR ve ABD mağaza fiyatları kullanılır; alınamazsa CheapShark + kur (≈) devreye girer.
- Epic fiyat kaynağı değişince bildirim yağmuru olmaması için ilk tarama sessiz geçilir.

## v1.3.0
- İlk GitHub yayını (eski adı: VOID Steam Alarm).
- Steam istek listesi indirim bildirimleri, arama ve sıralama.
- Büyük Steam indirimlerine geri sayım; Steamworks’ten otomatik takvim.
- Epic sekmesi: şimdi ücretsiz, yakında ve indirim listesi; yeni ücretsiz oyun ve yüksek indirim bildirimi.
