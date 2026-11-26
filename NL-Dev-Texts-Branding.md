# Ontwikkelaars: teksten en huisstijl

🇬🇧 [[English|EN-Dev-Texts-Branding]]

## Teksten
Alle zichtbare tekst staat in `src/teksten.js`.
- `APP_NAAM` (bovenaan) is de appnaam, ook paginatitel en naam van de geïnstalleerde app. `{app}` in teksten wordt daarmee vervangen.
- Componenten roepen `txt('Standaardtekst')` aan. De standaardtekst is de **sleutel**; pas de tekst **rechts** van elke regel aan, niet de sleutel.
- Variabelen: `{naam}`-plaatshouders; laat ze staan.
- Na het toevoegen van een `txt()` in de code: `npm run teksten:sync` (voegt toe onder "NEW"); `npm run teksten:check` faalt als er iets mist.
- Zet nooit tekst hard in componenten. Uitzondering: meldingsteksten in `supabase/functions/push/index.ts`.
- `FOUTEN` koppelt databasefoutcodes aan berichten.

## Logo en iconen
Vervang `public/favicon.svg`, `public/apple-touch-icon.png`, `public/icons/*`. Het kopmerk is `src/Mark.jsx` met data in `src/marks.js`. Elke klas kan in de app een eigen logo en app-icoon instellen.

## Standaardkleuren
CSS-variabelen bovenaan `src/styles.css`; klaspaletten in `src/themaModel.js` (`PALETTEN`, `FONTS`, `PATRONEN`).

## Namen
`name` in `wrangler.jsonc` en `package.json`.

## Hulpteksten
Het tabblad Hulp en de tabhints staan in `src/BeheerHulp.jsx`, met de formulering in `teksten.js`.
