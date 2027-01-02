# Sürüm notları

## v1.9.3
- 🗓️ Valve'ın iptal ettiği Şubat 2027 Next Fest takvimde gösterilmiyor

## v1.9.2
- 🎨 Seçtiğin renk artık sekme, bildirim ve rozet simgelerine de uygulanır

## v1.9.1
- 🎨 Yeni logo (düşen fiyat); siyah, sarı ve mor tema
- 🎨 Görünüm penceresi: renk, yazı stili ve logo stili seçimi

## v1.9.0
- 💾 Ayar ve hedef fiyat yedeği / geri yükleme
- 🛒 Fiyat panelinde GOG, Humble, Fanatical fiyatları
- 🏷️ Steam mağaza sayfasında tarihi dip etiketi
- 💬 İndirimleri Discord kanalına gönderme
- ☰ Sıkışık liste görünümü
- 🟣 Mor tema, İngilizce, yeni sürüm bildirimi

## v1.8.0
- **🏆 Tarihi dip fiyat:** Bir oyun bilinen en düşük (CheapShark, ABD fiyatı) seviyesine inince ayrı bildirim ve kartta "TARİHİ DİP" rozeti. Aynı dip tekrar bildirilmez, o oyun için ayrıca "yeni indirim" bildirimi gitmez. Ayarlardan kapatılabilir.
- **Bekle ya da al ipucu:** Fiyat geçmişi panelinde, eklentinin kaydettiği indirim yüzdelerine göre "iyi fırsat" ya da "daha iyisi görülmüş" notu. En az 2 kayıtlı indirim gerekir; tahmin değildir, dürüstçe yetersiz kayıt der.
- **DLC ve paket kontrolü:** İstek listendeki oyunların DLC'leri ve paketleri (Steam mağaza bilgisi) taranır; DLC %50+, paket %30+ indirimde bildirim (en fazla 2), kartta "DLC %N / PAKET %N" etiketi, panelde "DLC VE PAKETLER" bölümü. Oyun başına 7 gün önbellek, kontrol başına en fazla 4 oyun.
- **Pazar akşamı haftalık özet:** Aktif indirim sayısı, en yüksek oran, hedefe inenler, 7 gün içinde bitenler. Varsayılan kapalı (Ayarlar).
- **Mağaza karşılaştırması:** Aynı oyun hem Steam'de hem Epic'te indirimdeyse "Epic'te daha ucuz" / "✓ Steam'te en ucuz" etiketi (fark %2'den büyükse).
- **Mini fiyat grafiği:** Geçmişi olan her kartta son 14 kayıtlık küçük grafik.
- **İndirim yüzdesine göre renk:** %20 altı, %20+, %50+ ve %75+ için ayrı renk.
- **Kart animasyonları:** Liste yumuşakça girer, yoksayılan kart kayarak çıkar, sepete eklemede düğme atar, hedefe inen kart parlar. "Hareketi azalt" açıksa kapanır.
- **Çizimli boş ekranlar:** Sonuç yok, hedef yok, ücretsiz oyun yok ve bağlantı hatası için ayrı ikonlu ekranlar.
- Epic ücretsiz oyun bölümü ve tüm zamanların en düşüğü gösterimi zaten vardı; bu sürümde yalnızca boş ekranı güzelleşti.
- Uzun hedef bilgisi ("hedefe ₺X kaldı") artık kesilmiyor, alt satıra iniyor.

## v1.7.0
- **Toplam tasarruf özeti:** İndirimler sekmesinin üstünde, listedeki oyunların indirimsiz toplamı, şimdiki toplamı ve kazancın (para birimine göre ayrı) özeti.
- **Hedefe ne kadar kaldı:** Hedef fiyatı olan oyunlarda "hedefe ₺X (%N) kaldı" ya da "✓ hedefte".
- **Bitmek üzere hatırlatması:** İndirimin bitmesine 24 saatten az kaldığında tek bir bildirim (aynı indirim için tekrarlanmaz; Ayarlar'dan kapatılabilir, sessiz saatlere uyar).
- **Oyunu yoksay:** Kartta göz düğmesi; yoksayılan oyun listeden, bildirimden ve rozetten çıkar. Ayarlar'da "Yoksayılan oyunlar" listesinden geri alınır.
- **Sepet toplamı:** Kartlardaki sepet düğmesiyle seçilen oyunların toplamı.
- **Takvime ekle (.ics):** İndirim bitiş tarihlerini takvime aktarır (1 gün önce hatırlatmalı).
- **İnceleme yüzdesi rozeti:** Steam'in "% olumlu" değeri (10'dan az incelemesi olanda gösterilmez; günde bir yenilenir, en fazla 30 oyun).
- **Canlı arayüz:** Popup başlığındaki logo hareketli (rozetin üstünden ışık geçer, oyun kolu zıplayıp eğilir, tuşları yanıp söner); sekme geçişleri yumuşak, düğmelere basış hissi eklendi. Sistemde "hareketi azalt" açıksa hepsi kapanır.
- Yeni logo: tırtıklı indirim rozetinin içinde oyun kolu (kırmızı).

## v1.6.1
- **Düzeltme:** İndirimler sekmesindeki araç çubuğunda CSV ve YENİLE düğmeleri alt alta biniyor, durum metni ("son kontrol 09:38") kelime ortasından bölünüyordu. Düğmeler artık yan yana, durum iki satırda: oyun sayısı ve kaynak/son kontrol saati.
- **Yeni:** Sıralamaya "Fiyat (düşükten yükseğe)" ve "Fiyat (yüksekten düşüğe)" eklendi. Fiyatı olmayanlar hep sonda.

## v1.6.0
- **Sessiz saatler:** Ayarlar'da saat aralığı seç (örn. 23:00–08:00, gece yarısını aşabilir). O aralıkta bildirim gösterilmez, saklanır; aralık bitince topluca gösterilir (en fazla 4 ayrı bildirim + özet). Test bildirimi her zaman gösterilir. Varsayılan kapalı.
- **İstek listesini CSV indir:** İndirimler sekmesindeki ⭳ CSV düğmesi; oyun, indirim %, fiyat, para birimi, hedef fiyat ve bağlantıyı Excel (Türkçe) uyumlu verir.

## v1.5.4
- Tam hata taraması: popup'tan gelen bir istek beklenmedik hatayla bitse bile popup artık sonsuza kadar beklemez.
- Bildirime tıklayınca yalnızca http/https adresleri açılır.
- Kullanılmayan kod temizlendi. Davranış değişmedi.

## v1.5.3
- **Aynı oyunların tekrar tekrar bildirilmesi düzeltildi:** Epic'te aynı oyun, veri kaynağına göre (CheapShark / Epic mağazası) farklı kimlikle geldiği için bazen "yeni indirim" sanılıyordu. Kayıtlar artık oyun adına göre tutulur, yüzde farkları (kaynaklar arasında birkaç puan oynayabilir) tekrar bildirim üretmez ve aynı oyun yalnızca oranı gerçekten artarsa yeniden bildirilir.
- Steam istek listesi: bir kontrolde eksik gelip geri dönen oyun artık yeni indirim sayılmaz (kayıt 7 gün tutulur).
- Güncellemeden sonra ilk Epic kontrolü sessizce kayıt alır; bir kez toplu bildirim gelmez.

## v1.5.2
- **Epic bildirimleri için "Sadece takip ettiklerim" seçeneği:** Ayarlar → EPIC GAMES altında. Açılırsa Epic indirim bildirimi yalnızca hedef fiyat koyduğun oyunlar ve Steam istek listende adı geçen oyunlar için gelir. Varsayılan kapalı; mevcut davranış değişmedi (ücretsiz oyun bildirimi ve hedef fiyat alarmı bundan etkilenmez).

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
