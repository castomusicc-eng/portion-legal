# Legal site

Portion Society'nin gizlilik politikası, kullanım koşulları ve destek sayfaları
(TR + EN). Dil yönlendiricileri (`privacy.html`, `terms.html`, `support.html`)
tarayıcı diline göre doğru sayfaya gönderir.

## Neden zorunlu?

- App Store Connect'te **gizlilik politikası URL'si zorunlu alan**.
- **5.1.1**: uygulama içinden gizlilik politikasına erişilebilmeli.
- **3.1.2**: abonelik akışında **Kullanım Koşulları (EULA)** ve **Gizlilik**
  linkleri zorunlu.
- **Destek URL'si** mağaza metadata'sında zorunlu.

Alan adı şart değil; `*.github.io` veya `*.pages.dev` adresi Apple için geçerli.

## Yayınlama — GitHub Pages (önerilen)

1. GitHub'da **public** bir repo aç: `portion-legal`.
2. Bu klasörün içeriğini repoya yükle (index + 9 html).
3. Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Birkaç dakika sonra adres:
   `https://<kullanici>.github.io/portion-legal/`

## Yayınlama — Cloudflare Pages

1. dash.cloudflare.com → Workers & Pages → Create → Pages → **Upload assets**.
2. Bu klasörü sürükle, deploy et.
3. Adres: `https://portion-legal.pages.dev`

## Yayından sonra uygulama ayarları

Codemagic environment (ve yerel build) içine:

```
PRIVACY_URL=https://<adres>/privacy.html
TERMS_URL=https://<adres>/terms.html
SUPPORT_EMAIL=support@portionsociety.app
```

`AppConfig` bu değerleri derleme zamanında okur; paywall ve ayarlar
sayfasındaki linkler bu URL'lere gider.

## Yayına almadan önce

- `support@portionsociety.app` adresi **çalışıyor olmalı** (domain + e-posta
  veya alias). Çalışmıyorsa gerçek adresi söyle, tüm sayfalarda değiştirelim.
- İleride alan adı alırsan Cloudflare'a bağla (`legal.portionsociety.app`) ve
  URL'leri güncelle; eski github.io adresini yönlendirme olarak bırak.
- Sayfaların tarih satırını (`Last updated`) her içerik değişikliğinde güncelle.
