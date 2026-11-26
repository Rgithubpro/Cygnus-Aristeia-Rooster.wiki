# Ontwikkelaars: overzicht

🇬🇧 [[English|EN-Dev-Overview]]

## Wat het is
Eén Vite + React 19 applicatie (PWA) met een Supabase-backend (Postgres, Auth, Storage, één Edge Function) en Cloudflare Workers die de gebouwde statische bestanden serveert. Geen aparte Node-backend.

```
Browser (React PWA)  ──RPC──►  Supabase Postgres-functies (security definer)
        │                           ▲
        │ Web Push-abonnement        │ pg_cron elke minuut
        ▼                           │
 Service worker  ◄── Web Push ── Edge Function "push"
Cloudflare Worker: serveert dist/ (statische bestanden, SPA-fallback)
```

## Mappen
| Pad | Inhoud |
| --- | --- |
| `src/` | Leerling- en beheerdersapp, shell (`App.jsx`) |
| `src/root/` | Root-organisatie-UI, lazy geladen voor `/root` |
| `src/editor/` | Uiterlijk-editor, klaspagina-editor, app-icoon-editor |
| `src/teksten.js` | **Alle** zichtbare teksten |
| `src/themaModel.js` | Paletten, lettertypes, patronen, thema → CSS-variabelen |
| `src/api.js`, `src/root/client.js` | RPC-hulpfuncties en Root Supabase-client |
| `src/sw.js`, `src/update.js` | Service worker (Workbox) en updatelogica |
| `supabase/setup.sql` | Complete database-installatie voor een nieuw project |
| `supabase/schema.sql`, `migratie-v3..v7.sql` | Hetzelfde, in delen en op volgorde |
| `supabase/functions/push/index.ts` | Web Push-functie |
| `supabase/cron.sql` | Herinnering- en opruimtaken |
| `supabase/seed-demo.sql` | Democlassen |
| `public/` | Iconen, headers |
| `wrangler.jsonc` | Cloudflare Worker-config |
| `.github/workflows/keep-alive.yml` | Optionele keep-alive voor gratis Supabase |
| `scripts/teksten.mjs` | Teksten controleren/synchroniseren |

## Rollen
1. **Klassessie** (leerling of beheerder): gemaakt door `inloggen`; tokenhash opgeslagen; gebruikt door RPC-aanroepen als `p_token`.
2. **Root**: een Supabase Auth-gebruiker in `root_gebruikers` (gemaakt met `maak_root`), optionele MFA, RPC-functies met de naam `root_*`.
3. **Anonieme Auth**: alleen gebruikt zodat beheerders uploadrechten voor hun klasmap krijgen.

## Routing in de frontend
`App.jsx` controleert `isGeconfigureerd()`; `/root*` laadt `RootApp`; `/k/<slug>` kiest vooraf een klas; anders de klaskeuze. Zonder Supabase-configuratie toont de app "Bijna klaar".

## Gegevens verversen
De app laadt alles met `alles` en roept daarna `ververs` aan, dat een gegevensversie vergelijkt (zichtbaar als "Gegevensversie (server)" bij Instellingen); `start_info` is de goedkope aanroep van de keep-alive workflow.

## Techniek
React 19, Vite 7, `vite-plugin-pwa` + Workbox, `@supabase/supabase-js` (lazy geladen voor Root), `qrcode` (lazy). Node 22 (`.node-version`), Node >= 20 in `engines`.
