<p align="center">
  <img src="images/hero.png" alt="VOID Deals" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Hawknq"><b>Profil</b></a> ·
  <a href="https://github.com/Hawknq/VOID-Premium---Hawking-Limited-Edition">Premium</a> ·
  <a href="https://github.com/Hawknq/VOID-Quality">Quality</a> ·
  <a href="https://github.com/Hawknq/VOID-Deals">Deals</a> ·
  <a href="https://github.com/Hawknq/void-capture">Capture</a> ·
  <a href="https://hawkingunion.space">Botlar</a> ·
  <a href="https://discord.gg/hawkingunion">Discord</a>
</p>

<p align="center">
  <b>Steam ve Epic indirim takipçisi</b> · Chrome / Brave / Opera eklentisi<br>
  İstek listesi bildirimleri, büyük Steam indirimlerine geri sayım, Epic'in ücretsiz oyunları. Fiyatlar hem TL hem dolar.
</p>

<p align="center">
  <img alt="Tarayıcı" src="https://img.shields.io/badge/Chrome_·_Brave_·_Opera-0b0f16?style=for-the-badge&logo=googlechrome&logoColor=white">
  <img alt="Sürüm" src="https://img.shields.io/badge/sürüm-1.9.0-8b5cf6?style=for-the-badge">
  <img alt="Manifest" src="https://img.shields.io/badge/Manifest-V3-0b0f16?style=for-the-badge">
  <img alt="Hesap" src="https://img.shields.io/badge/hesap_gerekmez-0b0f16?style=for-the-badge">
  <img alt="Lisans" src="https://img.shields.io/badge/lisans-tüm_hakları_saklıdır-8b5cf6?style=for-the-badge">
</p>

<p align="center">
  <a href="VOID-Deals.zip"><img src="images/cta.png" alt="VOID Deals’i indir" width="420"></a>
</p>

<p align="center">
  <img src="images/divider.svg" alt="" width="100%">
</p>

---

## 🆕 1.9.0 ile gelenler

- 💾 Ayar ve hedef fiyat yedeği / geri yükleme
- 🛒 Fiyat panelinde GOG, Humble, Fanatical fiyatları
- 🏷️ Steam mağaza sayfasında tarihi dip etiketi
- 💬 İndirimleri Discord kanalına gönderme
- ☰ Sıkışık liste görünümü
- 🟣 Mor tema, İngilizce, yeni sürüm bildirimi

<img src="images/t-ekran.png" alt="" width="100%">


| İndirimde | Fiyat geçmişi | Epic | Takvim | Ayarlar |
| :---: | :---: | :---: | :---: | :---: |
| <img src="images/01-indirimler.png" width="160"> | <img src="images/05-fiyat-gecmisi.png" width="160"> | <img src="images/02-epic.png" width="160"> | <img src="images/03-takvim.png" width="160"> | <img src="images/04-ayarlar.png" width="160"> |

> Ekran görüntülerindeki oyunlar, fiyatlar ve tarihler örnek veridir; görseller temsilidir.

<img src="images/t-ozellik.png" alt="" width="100%">

<p align="center">
  <img src="images/cards.png" alt="Özellikler" width="100%">
</p>

## Nasıl çalışır?

```mermaid
flowchart LR
    A[Steam istek listesi] --> D{VOID Deals}
    B[Steam TR ve ABD fiyatları] --> D
    C[Epic mağazası: TR ve ABD] --> D
    E[Dolar kuru: 6 saatte bir] --> D
    D --> F[Popup: TL ve dolar liste]
    D --> G[Bildirim: indirim ve ücretsiz oyun]
```

<img src="images/t-detay.png" alt="" width="100%">


### 🔔 Steam istek listesi
- İstek listendeki bir oyun **indirime girince** ya da **indirimi artınca** görselli bildirim gelir. Tıklayınca mağaza sayfası açılır.
- İndirimdeki oyunlar tek listede: **TL ve dolar** eski/yeni fiyat, indirim oranı ve **bitişe kalan süre**. Bitmesine 24 saatten az kalanlar kırmızı görünür.
- Arama ve sıralama: en yüksek indirim, en yakın bitiş, isim.
- Steam'e aynı tarayıcıda giriş yaptıysan hiçbir şey girmene gerek yok. Giriş yapmadıysan profil linkin yeterli.

### 📈 Fiyat geçmişi ve 🎯 hedef fiyat
- Her oyunun yanındaki **grafik** simgesi fiyat geçmişini açar: en düşük, en yüksek ve şu anki fiyat. Grafik eklentiyi kurduğun andan itibaren çizilir; ayrıca oyunun **tüm zamanların en düşük fiyatı** (ABD fiyatı, tarihiyle) CheapShark'tan çekilip grafiğin altında gösterilir.
- **Hedef** simgesiyle istediğin fiyatı yaz. Oyun o fiyata ya da altına inince bildirim gelir; fiyat hedefin üstüne çıkıp yeniden inerse tekrar haber verir.
- **İndirimde / Tüm liste / Hedefler** düğmeleriyle istek listenin tamamını ya da sadece hedef koyduklarını gör.
- Epic oyunlarında hedef, oyun Epic indirim listesinde göründüğü sürece çalışır. Her şey yalnızca tarayıcında saklanır.

### 🏆 Akıllı fiyat araçları
- **Tarihi dip:** Oyun bilinen en düşük fiyata (CheapShark, ABD fiyatı) inince ayrı bildirim gelir ve kartta **TARİHİ DİP** rozeti görünür. Aynı dip tekrar bildirilmez.
- **Mini grafik ve renkler:** Fiyat geçmişi olan her kartta küçük bir grafik, indirim oranına göre dört renk (%20 altı, %20+, %50+, %75+).
- **Bekle ya da al ipucu:** Fiyat geçmişi panelinde, eklentinin kaydettiği indirim oranlarına göre "iyi fırsat" ya da "daha iyisi görülmüş" notu. En az 2 kayıtlı indirim gerekir; kayıt azsa bunu söyler. Tahmin değildir.
- **DLC ve paket:** İstek listendeki oyunların DLC (%50+) ve paket (%30+) indirimleri bildirilir; kartta **DLC %N / PAKET %N** etiketi, panelde ayrıntı.
- **Steam ve Epic karşılaştırması:** Aynı oyun iki mağazada da indirimdeyse "Epic'te daha ucuz" ya da "✓ en ucuz" etiketi.
- **Haftalık özet:** İstersen Pazar akşamı (18:00) indirim sayısı, hedefe inenler ve yakında bitenler tek bildirimde. Varsayılan kapalı.
- **Toplam tasarruf, sepet toplamı, oyunu yoksay, takvime ekle (.ics), bitmek üzere bildirimi ve inceleme yüzdesi** (1.7).
- Animasyonlar ("hareketi azalt" açıksa kapanır) ve çizimli boş ekranlar.
- Bilmen gerekenler: DLC/paket verisi Steam mağaza bilgisinden gelir, oyun başına 7 gün önbellekte tutulur. Tarihi dip ABD fiyatına göre belirlenir.

### ⏳ Büyük indirim geri sayımı
- Popup'ın üstünde sıradaki büyük Steam indiriminin adı ve **gün / saat / dakika / saniye** geri sayımı.
- İndirim başlamışsa bitişe kalan süre ve ne kadarının geçtiğini gösteren ilerleme çubuğu.
- Kalkış panosu tarzı canlı saat ve tarih.

### 📅 Takvim
- Tarihler Steamworks'ün resmi etkinlik sayfasından **12 saatte bir otomatik** çekilir. Sayfaya ulaşılamazsa yerleşik liste kullanılır.
- Büyük indirimler ve istersen tema festivalleri.
- Hatırlatmalar: başlamadan 1 gün önce (ayarlanabilir), başladığı an ve son gün.
- Saatler kendi saat diliminde gösterilir. Steam etkinlikleri Pasifik saatiyle 10:00'da başlar: Türkiye'de kışın 21:00, yazın 20:00.

### 🎁 Epic Games
- **Şimdi ücretsiz:** Haftalık ücretsiz oyunlar. **AL** ile mağaza sayfası açılır.
- **Yakında:** Sıradaki ücretsiz oyun ve ne zaman başlayacağı.
- **Epic indirimleri:** Oran filtresi, arama ve sıralama ile indirim listesi.
- Bildirim: yeni ücretsiz oyun ve seçtiğin oranın (varsayılan %75) üstündeki **yeni** indirimler. İlk kurulumda mevcut indirimler için bildirim gelmez.
- İndirim bildirimleri varsayılan olarak istek listenden bağımsızdır: Epic'teki her yeni büyük indirim bildirilir. **Sadece takip ettiklerim için** seçeneğini açarsan yalnızca hedef fiyat koyduğun ve Steam istek listende adı geçen oyunlar bildirilir.
- Epic fiyatları Epic'in TR ve ABD mağazasından gelir (TL ve dolar).
- Hesap ya da istek listesi gerekmez.

### 💱 TL ve dolar
- Her oyunda ₺ üstte, $ altta görünür. Dolar kuru **otomatik** güncellenir (6 saatte bir).
- Steam Türkiye mağazası dolar cinsinden fiyat verdiği için TL karşılığı kurla hesaplanır ve **≈** ile işaretlenir.
- Kur alınamazsa son bilinen kur kullanılır; hiç kur yoksa dönüşüm gösterilmez.

## Sürümler

| Sürüm | Öne çıkan |
| :---: | --- |
| **1.9.0** | GOG / Humble / Fanatical fiyatları, Steam sayfasında en düşük fiyat etiketi, Discord kanalına bildirim, yedek al / geri yükle, sıkışık görünüm, İngilizce, mor tema |
| **1.8.0** | Tarihi dip bildirimi, bekle ya da al ipucu, DLC/paket kontrolü, haftalık özet, Steam–Epic karşılaştırma, mini fiyat grafiği, yüzde renkleri, animasyonlar, çizimli boş ekranlar |
| **1.7.0** | Toplam tasarruf özeti, hedefe ne kadar kaldı, bitmek üzere bildirimi, oyunu yoksay, sepet toplamı, takvime ekle (.ics), inceleme yüzdesi |
| **1.6.1** | Araç çubuğu düzeltildi (CSV/YENİLE yan yana, durum metni iki satır), fiyata göre sıralama |
| **1.6.0** | Sessiz saatler (bildirimler birikir, sonra topluca gelir) ve istek listesini CSV olarak indirme |
| **1.5.4** | Hata taraması: küçük sağlamlık düzeltmeleri |
| **1.5.3** | Aynı oyunların tekrar tekrar bildirilmesi düzeltildi |
| **1.5.2** | Epic bildirimleri için "Sadece takip ettiklerim" seçeneği |
| **1.5.1** | Brave, Chrome ve Opera uyumu (en düşük Chromium 102) |
| **1.5.0** | Fiyat geçmişi grafiği, hedef fiyat alarmı, Tüm liste ve Hedefler görünümü |
| **1.4.2** | Yeni logo, sade tasarım, ₺ simgesi düzeltmesi |
| **1.4.1** | TL + dolar fiyatlar, otomatik kur, gerçek Epic TR fiyatları |
| **1.3.0** | İlk GitHub yayını (eski adı VOID Steam Alarm) |

Ayrıntılar: [CHANGELOG.md](CHANGELOG.md)

<img src="images/t-kurulum.png" alt="" width="100%">


> ⚠️ Eklenti, seçtiğin klasörden çalışır. Klasörü silersen, taşırsan ya da adını değiştirirsen eklenti çalışmaz. **İndirilenler** yerine kalıcı bir yer seç (ör. `Belgeler\VOID-Deals`).

1. [VOID-Deals.zip](VOID-Deals.zip) dosyasını indir ve kalıcı bir klasöre çıkar.
2. Adres çubuğuna yaz:
   - Chrome: `chrome://extensions`
   - Brave: `brave://extensions`
   - Opera: `opera://extensions`
3. Sağ üstten **Geliştirici modu**nu aç.
4. **Paketlenmemiş öğe yükle** → içinde `manifest.json` olan **VOID-Deals** klasörünü seç.
5. Yapboz simgesinden **VOID Deals**'i araç çubuğuna sabitle.

**Güncelleme:** Klasörün içindeki dosyaları yenileriyle değiştir, uzantılar sayfasında ↻ simgesine bas. Tarayıcı yeni bir izin isterse onayla.

> Eski adıyla **VOID Steam Alarm** kuruluysa önce onu uzantılar sayfasından kaldır.

## İzinler ve gizlilik

Eklenti yalnızca aşağıdaki adreslerle konuşur. Ayarların ve listen yalnızca tarayıcında saklanır, başka hiçbir yere gönderilmez.

| Adres | Ne için |
| --- | --- |
| store.steampowered.com, api.steampowered.com, steamcommunity.com | İstek listesi ve fiyatlar |
| partner.steamgames.com | Resmi indirim takvimi |
| *.steamstatic.com | Oyun görselleri |
| *.epicgames.com, *.unrealengine.com | Epic ücretsiz oyunlar ve TR/ABD fiyatları |
| cheapshark.com | Epic puan ve karşılaştırma bilgisi |
| api.frankfurter.dev, open.er-api.com | Dolar kuru |

Diğer izinler: **depolama** (ayarlar), **alarmlar** (zamanlı kontrol), **bildirimler**.

Ayrıntılar için [Gizlilik politikası](PRIVACY.md).

<img src="images/t-sss.png" alt="" width="100%">


<details>
<summary><b>Bildirim gelmiyor</b></summary>

Windows **Ayarlar → Sistem → Bildirimler** bölümünde tarayıcının bildirimleri açık olmalı. Opera'da ayrıca **Ayarlar → Gizlilik ve güvenlik → Site ayarları → Bildirimler** kapalı olmamalı. Ayarlar sekmesindeki **Test bildirimi** ile deneyebilirsin.
</details>

<details>
<summary><b>Epic bildirimleri neye göre geliyor?</b></summary>

Epic'in kendi istek listesi okunmaz. Saatte bir Epic indirim listesi kontrol edilir ve seçtiğin oranın (varsayılan %75) üstüne çıkan **yeni** indirimler bildirilir; birden fazlaysa tek bir toplu bildirim gelir. Bunu daraltmak için Ayarlar → EPIC GAMES altında oranı %90+ yapabilir ya da **Sadece takip ettiklerim için** seçeneğini açabilirsin. Kapatmak için **Yeni Epic indirimlerini bildir** anahtarını kapat.
</details>

<details>
<summary><b>İstek listem görünmüyor</b></summary>

Aynı tarayıcıda store.steampowered.com'a giriş yap. Ya da Ayarlar'a profil linkini yaz (`steamcommunity.com/id/...` veya `/profiles/...`). Bu durumda istek listenin Steam gizlilik ayarlarında **Herkese açık** olması gerekir.
</details>

<details>
<summary><b>Neden bazı TL fiyatların başında ≈ var?</b></summary>

O fiyat kurla hesaplanmıştır, mağazadan gelen gerçek TL fiyatı değildir. Steam'de TR mağazası dolar verdiği için TL satırı hep ≈'dir. Epic'te gerçek TR fiyatı alınabiliyorsa ≈ görünmez.
</details>

<details>
<summary><b>"Dosyanıza erişilemedi (ERR_FILE_NOT_FOUND)" hatası</b></summary>

Eklentinin klasörü silinmiş, taşınmış ya da adı değişmiş. Zip'i tekrar kalıcı bir klasöre çıkar ve yeniden yükle.
</details>

## Notlar

- VOID Deals; Valve, Steam, Epic Games veya CheapShark ile bağlantılı değildir ve bu şirketler tarafından onaylanmamıştır. İlgili adlar sahiplerinin markalarıdır.
- Fiyatlar ve tarihler kaynak sitelerden alınır. Satın almadan önce mağaza sayfasından kontrol et.
- Tarayıcı mağazalarında yayınlanmaz. Resmi tek kaynak bu depodur.

---

<p align="center">
  <sub><b>VOID™</b> · © 2026 Tunahan Asma (Hawking) · Tüm hakları saklıdır</sub>
</p>

## Lisans

VOID Deals **açık kaynak değildir**. Kişisel kullanım için ücretsizdir. Yeniden yayınlamak, değiştirmek, satmak veya başka bir isimle dağıtmak yasaktır.

- [LICENSE](LICENSE): Tescilli yazılım lisansı
- [EULA.txt](EULA.txt): Son kullanıcı lisans sözleşmesi
- [TRADEMARK.md](TRADEMARK.md): VOID™ adı ve logosunun kullanımı
- [PRIVACY.md](PRIVACY.md): Gizlilik politikası

---

<p align="center">
  <b>VOID™ Deals</b> · © 2026 Tunahan Asma (Hawking) · Tüm hakları saklıdır<br>
  <a href="https://hawkingunion.space">hawkingunion.space</a>
</p>
