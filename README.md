# tekinify.github.io · Tekinify Studios

Tekinify Studios bağımsız oyun stüdyosunun web sitesi: https://tekinify.github.io

## İçerik

| Yol | Ne işe yarar |
| --- | --- |
| `index.html`, `assets/` | Tekinify ana sayfası (TR/EN, oyunlar, öne çıkan oyun, iletişim) |
| `cv/` | Ahmet Tekin'in CV sitesi: https://tekinify.github.io/cv/ |
| `gariplig/gizlilik.html` | Garip Lig gizlilik politikası: https://tekinify.github.io/gariplig/gizlilik.html |
| `kapiss/` | KapiSS sayfası, gizlilik, koşullar ve hesap silme: https://tekinify.github.io/kapiss/ |
| `app-ads.txt` | AdMob reklam doğrulama dosyası. **Silme ve taşıma; Google Play'deki geliştirici web sitesi adresinin kökünde durmalı.** |

## Ana sayfayı düzenleme

- Metinler `index.html` içinde. Her metnin Türkçesi `data-tr`, İngilizcesi `data-en` ile işaretli.
- Yeni oyun eklemek için "Oyunlar" bölümündeki `<article class="card ...">` bloklarından birini kopyala ve bilgileri değiştir. Görselleri `assets/img/games/` klasörüne koy (`oyun-icon.webp` ve dikey ekran görüntüleri `oyun-1.webp`, `oyun-2.webp`, `oyun-3.webp`).
- Oyun olmayan uygulamalar "Uygulama" bölümünde (`#app`, şimdilik KapiSS). KapiSS App Store'da çıkınca oraya ikinci düğmeyi ekle.
- Puan ve indirme sayıları elle yazıldı (Ekim 2026 itibarıyla). Google Play'de değiştikçe güncelle.
- Giriş bölümündeki telefonda dönen ekran görüntüleri `phone-*.webp` dosyaları. Sırası `assets/js/site.js` içindeki `ORDER` listesinde.

## Yayın

Site GitHub Pages ile `main` dalından yayınlanır. `main`'e gönderilen her değişiklik bir iki dakika içinde siteye yansır.

Eski adres (https://birdost.github.io) ziyaretçileri buraya yönlendirir. Google Play Console'daki geliştirici web sitesi ve gizlilik politikası adresleri bu siteye taşınana kadar eski sitedeki `app-ads.txt` ve `gariplig/gizlilik.html` dosyaları yerinde kalmalı.

Fontlar SIL Open Font License 1.1 ile lisanslıdır (`assets/fonts/LICENSE-*.txt`). İkonlar: [Lucide](https://lucide.dev) (ISC) ve [Simple Icons](https://simpleicons.org) (CC0).
