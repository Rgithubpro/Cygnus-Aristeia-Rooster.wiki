# Ontwikkelaars: uitrollen (Cloudflare Workers)

🇬🇧 [English](EN-Dev-Deployment)

`wrangler.jsonc` stelt de Worker-naam, de map `dist/` en de single-page-app-fallback in.

```bash
npm run build
npx wrangler versions upload   # preview
npx wrangler deploy            # productie
```
`wrangler deploy` bouwt **niet** eerst. `npm run deploy` bouwt en rolt uit.

## Cloudflare Workers Builds
- Build: `npm run build`
- Preview: `npx wrangler versions upload`
- Deploy: `npx wrangler deploy`
- Zet de `VITE_*`-waarden als **build-variabelen** voor productie en preview. Ze worden in de bundel gecompileerd; ze zijn sowieso publiek.

## Waarom geen Worker-secrets?
Worker-secrets zijn alleen leesbaar voor Worker-code. Deze site is statisch, dus niets kan ze lezen. Echte geheimen staan in Supabase Edge Function-secrets.

## Headers en cache
`public/_headers` zet beveiligingsheaders en no-cache-regels voor `sw.js` en `index.html`. Een strikte Content-Security-Policy is bewust niet ingesteld; voeg die pas toe na testen op echte telefoons.

## Gratis Supabase-project wakker houden
`.github/workflows/keep-alive.yml` roept elke drie dagen `start_info` aan. Voeg repository-secrets `SUPABASE_URL` en `SUPABASE_KEY` toe. GitHub zet geplande workflows uit na 60 dagen zonder activiteit; controleer het tabblad Actions.

## Voor een andere school
Zet variabelen, voer `setup.sql` uit, pas teksten aan ([Ontwikkelaars: teksten en huisstijl](NL-Dev-Texts-Branding)), vervang logo en iconen, wijzig `name` in `wrangler.jsonc` en `package.json`.
