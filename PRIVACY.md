# VOID Deals — Gizlilik Politikası

**Son güncelleme: 29 Aralık 2026**

VOID Deals, Tunahan Asma (Hawking) tarafından geliştirilen bir tarayıcı eklentisidir.

## Kısaca
**VOID Deals'in kendi sunucusu yoktur ve sizden toplanan hiçbir veri geliştiriciye ulaşmaz.** Eklenti yalnızca aşağıda listelenen mağaza sitelerinden fiyat ve tarih bilgisi çeker. Analiz, reklam veya takip aracı kullanmaz.

## Tarayıcınızda saklananlar
Yalnızca tarayıcınızın yerel deposunda (`chrome.storage.local`) tutulur:
- Ayarlarınız (bildirim tercihleri, kontrol aralığı, indirim eşiği, ülke);
- Girdiyseniz Steam profil linkiniz ve buna karşılık gelen Steam ID;
- İstek listenizdeki indirimli oyunların listesi, fiyatlar, Epic oyunları ve indirim takvimi (önbellek);
- Fiyat geçmişi (oyun adı, fiyat ve tarih; en fazla 180 gün) ve koyduğunuz hedef fiyatlar; bir oyunun panelini açınca sorgulanan "tüm zamanların en düşük fiyatı" önbelleği;
- İstek listenizdeki oyunların DLC ve paket indirim bilgisi (7 gün önbellek), tarihi dip ve haftalık özet için tutulan sayaçlar;
- Hangi indirimler için bildirim gönderildiği (aynı bildirimi tekrarlamamak için).

Eklentiyi kaldırdığınızda bu veriler tarayıcı tarafından silinir.

## Bağlanılan adresler
| Adres | Ne için |
| --- | --- |
| store.steampowered.com, api.steampowered.com, steamcommunity.com | İstek listesi ve fiyatlar |
| partner.steamgames.com | Resmi indirim takvimi |
| *.steamstatic.com | Oyun görselleri |
| store.epicgames.com, store-site-backend-static.ak.epicgames.com | Epic ücretsiz oyunlar ve TR/ABD fiyatları |
| cheapshark.com | Epic puan ve karşılaştırma bilgisi; oyunun tüm zamanların en düşük fiyatı (oyun numarası ya da adı gönderilir, hesap bilgisi gönderilmez) |
| api.frankfurter.dev, open.er-api.com | Dolar kuru (yalnızca kur sorgulanır, kişisel veri gönderilmez) |

## Steam oturumu
Aynı tarayıcıda Steam'e giriş yaptıysanız, istek listenizi almak için Steam'e yapılan isteklerde tarayıcınız kendi Steam oturumunu kullanır. **Eklenti çerezlerinizi okumaz, kaydetmez ve Steam dışında hiçbir yere göndermez.** Şifrenizi asla istemez.

## Sürümle gelen ağ istekleri
- **Yeni sürüm kontrolü:** 12 saatte bir bu deponun `version.json` dosyası GitHub'dan (raw.githubusercontent.com) okunur. Veri gönderilmez; Hakkında penceresinden kapatılabilir.
- **Discord'a gönderme (isteğe bağlı):** yalnızca sen bir webhook adresi kaydedersen, indirim bildirimleri o kanala gönderilir. Adres yalnızca bu tarayıcıda durur ve yedeğe yazılmaz.
- **Steam mağaza sayfası etiketi ve diğer mağazalar:** oyun numarası ya da adı CheapShark'a sorulur; hesap bilgisi gönderilmez.

## Üçüncü taraflar
Steam (Valve), Epic Games, CheapShark, Frankfurter ve Open Exchange Rates, eklentinin yaptığı istekleri kendi gizlilik politikalarına göre işler. VOID Deals bu şirketlerle bağlantılı değildir.

## Çocuklar
Eklenti çocuklardan bilerek kişisel veri toplamaz.

## Değişiklikler
Bu metin, ürün veya yasal gereklilikler değiştiğinde güncellenebilir. Güncel hali her zaman bu depodadır; en üstteki tarih değiştirilir.

## İletişim ve haklarınız
6698 sayılı KVKK ve (geçerli olduğu yerlerde) GDPR kapsamındaki haklarınız ve tüm sorularınız için:
**Tunahan Asma (Hawking)**, Türkiye · [tuna.asma@outlook.com](mailto:tuna.asma@outlook.com) · [hawkingunion.space](https://hawkingunion.space)

---
© 2026 Tunahan Asma (Hawking) — VOID™. Tüm hakları saklıdır.
