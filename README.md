# PlateTracker

**PlateTracker** is a free ($0), open-source, privacy-first camera meal tracker that runs completely in your browser as a Progressive Web App (PWA). No accounts, no subscriptions, no trackers, and no servers required.

## Features
- **Camera Capture & Compression:** Take photos directly on mobile (`capture="environment"`) or use live camera preview (`getUserMedia`). Photos are resized and compressed locally before saving.
- **Cross-Browser Barcode Scanning:** Uses the native `BarcodeDetector` API where available, with an automatic on-demand fallback to `html5-qrcode@2.3.9` (for iOS Safari & Firefox) plus manual barcode entry.
- **Open Food Facts Integration:** Automatically fills product name, calories, and macros when a barcode is found.
- **On-Device Persistence:** Stores logs and photos privately in IndexedDB (with graceful `localStorage` fallback).
- **Daily Summary & Filtering:** View total calories, protein/carbs/fat totals, macro calorie split bar, date navigation, and meal-type filters (Breakfast, Lunch, Dinner, Snack).
- **JSON Backup & Transfer:** Export and import your complete meal log (including photos) as a portable JSON file.
- **Installable Offline PWA:** Includes `manifest.json`, vector/PNG icons, and a minimal offline-first service worker (`sw.js`).
- **Dark & Light Themes:** Responsive, mobile-first interface respecting system theme preferences.

## Privacy Statement
All meal entries, notes, and photos stay strictly on your device. The only outbound requests happen when you explicitly:
1. Click **Look Up** or scan a barcode (sends only the barcode number to `world.openfoodfacts.org`).
2. Click **Scan** on a browser without native `BarcodeDetector` (loads `html5-qrcode@2.3.9` from `cdn.jsdelivr.net` for on-device decoding).

See [`PRIVACY.md`](./PRIVACY.md) for full details.

## Nutrition Disclaimer
Product nutrition fetched from Open Food Facts is crowd-sourced and may be incomplete, outdated, or listed per 100g rather than per serving. Always verify labels and edit values as needed. PlateTracker is for personal logging only and is not medical or dietary advice.

## Backup Reminder
Because everything is stored locally in your browser, **clearing site data, switching browsers, or losing your device will wipe your logs**. Export a JSON backup regularly using **Export JSON**.

## Local Usage
Because service workers and camera APIs require a secure origin (`https://` or `http://localhost`), serve the folder locally:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Free Deployment

### Option 1: GitHub Pages ($0)
1. Create a new public GitHub repository and upload all files from this folder (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `README.md`, `LICENSE`, `PRIVACY.md`).
2. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, select **`main`** / **`/ (root)`**, and click **Save**. Your PWA will be live over HTTPS in ~1 minute.

### Option 2: Cloudflare Pages ($0)
1. Sign in to Cloudflare Dashboard → **Workers & Pages → Create → Pages**.
2. Connect your GitHub repository (or use **Upload assets** to drag and drop this folder directly).
3. Leave build command empty, set output directory to `/`, and click **Deploy**.

## License
Released under the [MIT License](./LICENSE).
