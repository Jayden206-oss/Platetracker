# Privacy Policy — PlateTracker

**Effective Date:** 2026

PlateTracker is a free, open-source, privacy-first meal tracker designed to run entirely in your web browser with **no developer backend, no accounts, no ads, and no analytics**.

## 1. On-Device Data Storage
- Your meal logs, timestamps, nutrition figures, notes, and compressed photos are stored **strictly on your own device** using your browser's local storage (**IndexedDB**, with automatic fallback to `localStorage` if needed).
- Nothing you log is uploaded to or stored on any PlateTracker server.

## 2. Optional Barcode Lookups (Open Food Facts)
- When you manually look up or scan a product barcode, your browser sends **only the barcode digits** directly to the public [Open Food Facts API](https://world.openfoodfacts.org/) (`https://world.openfoodfacts.org/api/v0/product/{barcode}.json`).
- No meal history, photos, or personal identifiers are sent with that request. Open Food Facts processes requests under its own privacy terms.

## 3. Cross-Browser Barcode Scanner Script
- On browsers that do not support the native `BarcodeDetector` API (such as iOS Safari and Firefox), clicking **Scan** loads the open-source `html5-qrcode@2.3.9` library directly from the jsDelivr CDN (`cdn.jsdelivr.net`).
- The library is only requested if you choose to start the live scanner. Barcode decoding runs locally on your device.

## 4. Camera Permissions
- Camera access (`getUserMedia`) is requested solely when you tap **Live Camera** or **Scan**. Video frames are processed locally on your device and never transmitted externally.

## 5. Backups & User Control
- You own 100% of your data. Use **Export JSON** to save backups or move your log to another device, and **Import JSON** to restore.
- Because all data lives in your browser, **clearing your browser site data or uninstalling the browser will permanently delete your local logs** unless you have exported a backup.
- You can remove individual entries or wipe everything at any time via **Clear All**.
