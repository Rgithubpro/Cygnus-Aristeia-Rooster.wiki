# Developer: Texts and branding

🇳🇱 [[Nederlands|NL-Dev-Texts-Branding]]

## Texts
All user-visible text lives in `src/teksten.js`.
- `APP_NAAM` (top of the file) is the app name, also the page title and installed app name. `{app}` in texts is replaced by it.
- Components call `txt('Default text')`. The default text is the **key**; edit the text on the **right** of each line, not the key.
- Variables: `{name}` placeholders; keep them.
- After adding a `txt()` in code run `npm run teksten:sync` (adds it under "NEW"); `npm run teksten:check` fails if something is missing.
- Never hard-code text in components. Exception: notification texts in `supabase/functions/push/index.ts`.
- `FOUTEN` maps database error codes to messages.

## Logo and icons
Replace `public/favicon.svg`, `public/apple-touch-icon.png`, `public/icons/*`. The header mark is `src/Mark.jsx` with data in `src/marks.js`. Each class can set its own logo and app icon in the app.

## Default colors
CSS variables at the top of `src/styles.css`; class palettes in `src/themaModel.js` (`PALETTEN`, `FONTS`, `PATRONEN`).

## Names
`name` in `wrangler.jsonc` and `package.json`.

## Help texts
The Hulp tab and tab hints are in `src/BeheerHulp.jsx`, with their wording in `teksten.js`.
