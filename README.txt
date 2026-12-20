# FORMA — iPad Home Screen App

## Install on iPad
1. Upload the contents of this folder to a static HTTPS host (for example, a GitHub Pages site).
2. Open the published HTTPS address in **Safari** on the iPad.
3. Tap **Share** → **Add to Home Screen**.
4. Enable **Open as Web App** if that option appears, then tap **Add**.

The app is designed to work offline after its first successful load because the service worker caches the app shell. Your entries are stored locally in that browser on that device. Use Profile → Export backup regularly. This does not provide cloud sync between devices.

## Files
- `index.html` — app
- `manifest.webmanifest` — install metadata
- `sw.js` — offline cache
- `icon-192.png`, `icon-512.png` — app icons

This is an independent FORMA app inspired by the general style of premium fitness journals; it does not use Beacon's proprietary code or assets.
