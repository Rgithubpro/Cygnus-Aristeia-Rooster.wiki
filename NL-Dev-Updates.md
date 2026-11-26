# Ontwikkelaars: updates, PWA en offline

🇬🇧 [[English|EN-Dev-Updates]]

- **Service worker** (`src/sw.js`, Workbox) cachet de app vooraf; `vite-plugin-pwa` genereert hem.
- **Updatestrategie** (`src/update.js`): een nieuwe service worker wordt alleen toegepast als niemand typt en er geen venster open is (ondertussen toont een balk **Nu vernieuwen**, tekst "Er is een nieuwe versie van de app"). `/version.json` wordt elke 2 minuten gecontroleerd; geïnstalleerde apps controleren ook elke 30 minuten. Blijft de app meerdere controles verouderd, dan worden caches gewist en herlaadt de app één keer (hooguit elke 10 minuten).
- **Offline kopie:** laatst geladen gegevens per login opgeslagen, gewist bij uitloggen. Getoond met "Je bent offline."
- **Crashscherm:** `FoutGrens` toont een vriendelijke herlaadpagina in plaats van een wit scherm. Fouten worden gelogd (**Foutenlogboek** bij Instellingen).
- **Manifest en iconen:** `pwaIdentiteit.js` bouwt een identiteit per klas; het klasicoon wordt in de browser gemaakt en als PNG's geüpload (192, 512, maskable, apple 180).
- **Push:** de service worker toont meldingen (titel, tekst, afbeelding, klaslogo).
