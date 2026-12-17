# AstraMind AI — Installable Web App (PWA)

This package contains everything needed to deploy **AstraMind AI** as an installable app on Android, iOS, Windows, and macOS.

## Included Files
- `index.html` — Full AstraMind AI chatbot with live web search, thinking traces, citations, Settings modal, and one-tap **Install App** support.
- `manifest.json` — Web App Manifest (`standalone` full-screen mode, icons, theme colors).
- `sw.js` — Service Worker enabling installation and app-shell caching while keeping external web APIs live.
- `icons/icon-192.png` & `icons/icon-512.png` — App icons for home screens and app launchers.

## Quick Deploy (GitHub Pages)
1. Unzip this folder and upload all files (including the `icons/` folder) to your GitHub repository root.
2. In GitHub, open **Settings → Pages**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
3. Open your live `https://<username>.github.io/<repo>/` URL:
   - **Android (Chrome)**: Tap the **Install App** button in the sidebar (or menu `⋮` → **Add to Home screen → Install**).
   - **iPhone (Safari)**: Tap **Share → Add to Home Screen**.
   - **Windows / Mac (Chrome / Edge)**: Click the **Install** icon in the address bar.

## Optional: Convert to an Android `.apk`
Once live on HTTPS, paste your GitHub Pages URL into https://www.pwabuilder.com, choose **Package for Stores → Android**, and download your `.apk`.
