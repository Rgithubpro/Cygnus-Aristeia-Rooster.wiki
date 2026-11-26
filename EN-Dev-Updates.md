# Developer: Updates, PWA and offline

🇳🇱 [[Nederlands|NL-Dev-Updates]]

- **Service worker** (`src/sw.js`, Workbox) precaches the app; `vite-plugin-pwa` generates it.
- **Update strategy** (`src/update.js`): a new service worker is applied only when nobody is typing and no modal is open (a **Nu vernieuwen** bar shows meanwhile, text "Er is een nieuwe versie van de app"). `/version.json` is checked every 2 minutes; installed apps also check every 30 minutes. If the app stays outdated for several checks, caches are wiped and the app reloads once (at most every 10 minutes).
- **Offline copy:** last loaded data stored per login, cleared on logout. Shown with "Je bent offline."
- **Crash screen:** `FoutGrens` shows a friendly reload page instead of a white screen. Errors are logged (**Foutenlogboek** in Instellingen).
- **Manifest and icons:** `pwaIdentiteit.js` builds a per-class identity; the class icon is created in the browser and uploaded as PNGs (192, 512, maskable, apple 180).
- **Push:** the service worker shows notifications (title, text, image, class logo).
