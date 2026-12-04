# Sürüm notları

## v1.5.1
- **Brave, Chrome ve Opera uyumu:** manifest'e en düşük Chromium sürümü eklendi (102); kurulum adımları üç tarayıcı için yazıldı. Kod ve izinler değişmedi.

## v1.5.0
- **Fiyat geçmişi grafiği:** her oyunda en düşük, en yüksek ve şu anki fiyat. Kayıt kurulumdan itibaren tutulur; fiyat değişince nokta eklenir, 180 günden eski kayıtlar silinir.
- **Hedef fiyat alarmı:** istediğin fiyatı yaz, oyun o fiyata ya da altına inince bildirim gelir. Fiyat hedefin üstüne çıkarsa alarm yeniden kurulur.
- **Eklenti öncesi geçmiş:** panel açılınca oyunun tüm zamanların en düşük fiyatı (ABD fiyatı, tarihiyle) CheapShark'tan çekilir, 7 gün önbellekte tutulur.
- Popup'ta **İndirimde / Tüm liste / Hedefler** görünümleri.
- Yeni izin ya da yeni site yok; veriler yalnızca tarayıcının yerel depolamasında.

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
