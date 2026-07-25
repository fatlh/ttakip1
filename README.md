# Page Pinger

Belirlediğiniz bir web sayfasındaki **tek bir alanı** (CSS seçici ile) periyodik olarak kontrol eder; içerik değiştiği anda **telefonunuza push bildirim** gönderir. PC kapalıyken bile çalışır.

## Bileşenler

| Parça | Yer |
|---|---|
| Zamanlayıcı | `.github/workflows/check.yml` (cron) |
| Tarayıcı | `scripts/check.mjs` (axios + cheerio) |
| Bildirim sunucusu | `scripts/server.mjs` (Express + web-push) |
| PWA istemci | `public/index.html`, `public/sw.js`, `public/manifest.webmanifest` |
| Yapılandırma | `config.json` (targets) |

## Kurulum

1. `npm install`
2. VAPID anahtarları üretin:
   ```bash
   npx web-push generate-vapid-keys
   ```
3. `.env` veya ortam değişkenleri:
   ```bash
   VAPID_PUBLIC_KEY=...
   VAPID_PRIVATE_KEY=...
   VAPID_SUBJECT=mailto:you@email
   PUSH_API_KEY=<rastgele>
   PORT=3000
   ```
4. Sunucu: `npm run server` ve bir platforma (Render/Railway/Fly) deploy edin.
5. `config.json`'a `targets` ekleyin (URL + CSS seçici).
6. GitHub repo'da **Secrets → Actions**'a şunları ekleyin:
   - `PUSH_API_BASE` (ör. `https://app-xyz.onrender.com`)
   - `PUSH_API_KEY`

## Telefon

- Android: Siteyi **Chrome** ile açıp "Ana ekrana ekle" → "Bildirimleri Aç".
- iOS 16.4+: **Safari** ile açıp "Paylaş → Ana Ekrana Ekle" → ekledikten sonra PWA içinden "Bildirimleri Aç".

## CSS Seçici Bulma

Tarayıcıda fiyat/stok elemanına sağ tıklayın → **Öğneyi denetle** → benzersiz bir seçiciye sağ tıklayıp *Copy selector* (ör: `[data-test-id='price-current']`, `span.price`).

## Periyot

`schedule` cron: her 30 dakika için `*/30 * * * *`. GitHub Actions ücretsiz hesapta 5 dakikada bir cron'a izin vermez; minimum 5 dk sınırdır. Kendi sunucunuz varsa `node-cron` ile istediğiniz periyodu seçebilirsiniz.
