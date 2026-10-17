# Türkçe Rehber

![Beatra Website](images/banner.png)

Bu sayfa, **Beatra Website** projesini Türkçe olarak kısaca anlatır. Ayrıntılar için her bölümün sonunda ilgili İngilizce sayfanın bağlantısı bulunur.

---

## Bu proje nedir?

**Discord-Bot-Website**, ücretsiz Discord müzik botu **Beatra**'nın resmi web sitesidir. **Next.js 15** (App Router), **React 18** ve **Once UI** ile yazılmıştır.

Sitede şunlar bulunur:

- **Ana sayfa:** giriş (hero) alanı, istatistikler, üç adımda kullanım, özellik kartları, premium tanıtımı ve davet butonu
- **Komutlar sayfası:** botun komut adları üç grupta (Oynatma, Kuyruk ve çalma listeleri, Sunucu ve araçlar)
- **Premium sayfası:** Kişisel, Server Premium ve Custom Bot sekmeleri, öne çıkan kartlar ve SSS
- **Partnerler sayfası:** Codeshare, Beatra, Sylon ve McStat kartları
- **Kullanım Şartları** ve **Gizlilik Politikası** sayfaları
- Ziyaretçinin dilinde **404 (bulunamadı)** sayfası

Her sayfa **yedi dilde** hazır: İngilizce, Türkçe, İspanyolca, Portekizce, Fransızca, Almanca ve Rusça.

**Neden bu proje?**

- Veritabanı, backend ya da `.env` dosyası gerekmez; kod hiçbir ortam değişkeni okumaz.
- Tüm metinler JSON sözlüklerde durur; bileşen koduna dokunmadan çeviri yapabilirsiniz.
- Her sayfa, her dil için build sırasında önceden oluşturulur, bu yüzden hızlı açılır.
- Her dil için ayrı başlık ve açıklama, canonical adres, `hreflang` bağlantıları ve Open Graph görseli hazırdır.
- MIT lisanslıdır; kendi botunuz için uyarlayabilirsiniz.

---

## Kurulum

**Gereksinimler:** Node.js **18.18 veya üstü** ve npm. Kurulum, geliştirme sunucusu ve build sırasında internet bağlantısı gerekir (npm paketleri ve Google Fonts yazı tipleri indirilir).

1. Node.js sürümünüzü kontrol edin:
   ```bash
   node -v
   ```
   Sürüm 18.18'den düşükse [nodejs.org](https://nodejs.org/) adresinden LTS sürümünü kurun.
2. Projeyi indirin:
   ```bash
   git clone https://github.com/umutxyp/Discord-Bot-Website.git
   cd Discord-Bot-Website
   ```
3. Bağımlılıkları kurun:
   ```bash
   npm install
   ```
4. Geliştirme sunucusunu başlatın:
   ```bash
   npm run dev
   ```
5. Tarayıcıda [http://localhost:3000](http://localhost:3000) adresini açın. Site sizi otomatik olarak `/tr` veya `/en` gibi bir dil adresine yönlendirir.

**Production build (yayın sürümü):**

```bash
npm run build
npm run start
```

> **Not:** Kodda ya da çevirilerde değişiklik yaptıktan sonra `npm run build` komutunu tekrar çalıştırın. `npm run start` yalnızca son build'i sunar.

Ayrıntılar: [Installation](Installation)

---

## Yapılandırma

Kod hiçbir ortam değişkeni okumaz. Tüm ayarlar kaynak dosyalarda sabit değer olarak tanımlıdır:

| Dosya | Ne işe yarar |
| --- | --- |
| `src/resources/constants.js` | Davet, destek sunucusu, premium, oy, GitHub ve sosyal medya bağlantıları |
| `src/resources/seo.js` | `baseURL`: sitenin adresi (varsayılan `https://beatra.app`) |
| `src/i18n/config.js` | Desteklenen diller (`locales`), varsayılan dil (`defaultLocale = "en"`) ve dil adları |
| `src/middleware.js` | Dil yönlendirmesi ve `locale` çerezi |
| `src/resources/once-ui.config.js` | Tema (koyu tema, mavi marka rengi, camgöbeği vurgu rengi) ve yazı tipleri (Outfit, Inter, JetBrains Mono) |
| `src/resources/custom.css` | Ek CSS ve mobil düzeltmeler |
| `next.config.js` | Next.js ayarları (Sass, izin verilen uzak görsel adresleri) |

Ayrıntılar ve tüm varsayılan değerler: [Configuration](Configuration)

---

## Dil sistemi nasıl çalışır?

Ziyaretçi `/` veya dil öneki olmayan bir adrese girdiğinde `src/middleware.js` dili şu sırayla seçer:

1. `locale` çerezi (desteklenen bir dilse),
2. tarayıcının `Accept-Language` başlığı (yalnızca ilk iki harf karşılaştırılır),
3. hiçbiri uymazsa `en`.

Üst menüdeki dil seçici, seçilen dili `locale` çerezine **bir yıl** süreyle kaydeder.

**Yeni dil eklemek** için beş adım gerekir:

1. `src/i18n/dictionaries/en.json` dosyasını kopyalayıp yeni dil koduyla adlandırın ve tüm değerleri çevirin.
2. Kodu `src/i18n/config.js` içindeki `locales` dizisine, adını `localeNames` içine ekleyin.
3. `src/i18n/getDictionary.js` içine yükleyiciyi ekleyin.
4. `src/app/[locale]/not-found.jsx` içine yeni JSON dosyası için bir `import` satırı ekleyin ve dili `dictionaries` nesnesine yazın. (README bu adımdan söz etmez; atlanırsa 404 sayfası yeni dilde hata verir.)
5. `npm run build` ile kontrol edin.

> **Not:** İki harfli dil kodu kullanın. Otomatik dil algılama yalnızca ilk iki harfe bakar.

Ayrıntılar: [Internationalization](Internationalization)

---

## Kendi botunuz için uyarlama

En önemli adımlar:

1. **Bağlantılar:** `src/resources/constants.js` içindeki adresleri değiştirin.
2. **Site adresi:** `src/resources/seo.js` içindeki `baseURL` değerini kendi alan adınız yapın.
3. **Metinler:** `src/i18n/dictionaries/` altındaki yedi dosyayı düzenleyin. Anahtarlar her dosyada aynı kalmalı.
4. **Komutlar:** `src/app/[locale]/commands/page.jsx` içindeki `commandGroups` dizisini düzenleyin. Komut adları çevrilmez; grup başlıkları sözlükteki `commands.groups` alanından gelir.
5. **Premium planları:** her sözlükte `premium.categories` altında. Kişisel sekmede kart başına ilk **8**, diğer sekmelerde ilk **6** özellik gösterilir. Tüm plan butonları `PREMIUM_URL` adresine gider.
6. **Partnerler:** `src/app/[locale]/partners/page.jsx` içindeki `products` dizisi.
7. **Yasal metinler:** sözlüklerdeki `tos` ve `privacy` bölümleri. Bu metinler Beatra hizmetine aittir; kendi metinlerinizle değiştirin.
8. **Görseller:** `public/img/` altındaki logo, `og-image.png` (1200 × 630) ve favicon dosyalarını aynı adlarla değiştirin.
9. **Tema:** `src/resources/once-ui.config.js`. Sitedeki **Özelleştir** butonu ile seçenekleri canlı deneyip beğendiklerinizi bu dosyaya yazabilirsiniz.

Ayrıntılar: [Customization](Customization) ve [Pages and Features](Pages-and-Features)

---

## Yayına alma

- **Vercel:** depoyu içe aktarın; kurulum komutu `npm install`, build komutu `npm run build`. Ortam değişkeni gerekmez.
- **Sunucu / VPS:** Node.js 18.18+ kurun, sonra `npm install`, `npm run build`, `npm run start`. Varsayılan port 3000; değiştirmek için `npm run start -- -p 8080`.
- Statik HTML export ve Dockerfile depoda yoktur. Dil yönlendirmesi middleware ile yapıldığı için site bir Next.js sunucusunda (veya middleware çalıştıran bir platformda) çalışmalıdır.

Ayrıntılar: [Deployment](Deployment)

---

## Sık karşılaşılan sorunlar

| Sorun | Çözüm |
| --- | --- |
| `npm install` veya `npm run dev` hemen hata veriyor | Node.js sürümü 18.18'den düşük olabilir; güncelleyin. |
| Port 3000 dolu | `npm run dev` boştaki bir sonraki portu kendisi seçer. `npm run start` için portu siz verin: `npm run start -- -p 3001` |
| `/en/abc` gibi var olmayan bir adres, site menüsü olmayan sade bir 404 sayfası gösteriyor | `src/app/[locale]/[...rest]/page.jsx` içinde `notFound()` çağıran bir sayfa ekleyin (kod: [Pages and Features](Pages-and-Features#404-page)). |
| Build sırasında yazı tipi indirilemiyor | İnternet bağlantısı gerekir (Google Fonts). |
| Site hep yanlış dilde açılıyor | Tarayıcıdaki `locale` çerezini silin veya menüden dili değiştirin. |
| `public/robots.txt` 404 veriyor | Dosya adını `src/middleware.js` içindeki `matcher` listesine ekleyin. |
| Bir kartta ikon görünmüyor | İkon adı `src/resources/icons.js` içinde tanımlı olmalı. |
| Değişiklikler canlı sitede görünmüyor | `npm run build` çalıştırıp sunucuyu yeniden başlatın. |

Ayrıntılar: [Troubleshooting](Troubleshooting)

---

## Katkı ve iletişim

- Hata bildirimi ve öneriler için [GitHub Issues](https://github.com/umutxyp/Discord-Bot-Website/issues).
- Pull request göndermeden önce: çevirileri yedi dosyada eşit tutun, mobil ve masaüstü görünümü kontrol edin, `npm run build` çalıştırın. Ayrıntılar: [Contributing](Contributing)
- Güvenlik açıklarını herkese açık issue olarak değil, GitHub üzerinden özel olarak bildirin: [Report a vulnerability](https://github.com/umutxyp/Discord-Bot-Website/security/advisories/new).
- Destek sunucusu: [discord.gg/ACJQzJuckW](https://discord.gg/ACJQzJuckW)

---

**Geliştirici:** Umut Bayraktar ([@umutxyp](https://github.com/umutxyp)) · **[Codeshare](https://codeshare.me)** ürün ailesinin bir parçasıdır · MIT Lisansı
