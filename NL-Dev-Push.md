# Ontwikkelaars: pushmeldingen en cron

🇬🇧 [[English|EN-Dev-Push]]

De app gebruikt standaard **Web Push** (VAPID). Werkt in Chrome/Android, Firefox en Safari op iOS (alleen geïnstalleerde app). Firebase is niet nodig.

## Instellen
1. Maak sleutels: `npx web-push generate-vapid-keys`.
2. Zet de **publieke** sleutel in `VITE_VAPID_PUBLIC_KEY` vóór het bouwen.
3. Deploy de functie: `supabase functions deploy push --no-verify-jwt`. De naam moet precies **`push` in kleine letters** zijn; app en cron roepen `/functions/v1/push` aan (namen zijn hoofdlettergevoelig; een functie `Push` geeft 404). `supabase/config.toml` zet de JWT-controle van de gateway uit omdat de functie zelf autoriseert.
4. Edge Function-secrets: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` (bijv. `mailto:admin@voorbeeld.nl`), `CRON_SECRET` (lang en willekeurig). De functie gebruikt ook de ingebouwde `SUPABASE_URL` en `SUPABASE_DB_URL`.
5. Pas `supabase/cron.sql` aan: vervang `JOUW-PROJECT` en `JOUW-CRON-GEHEIM` en voer het uit in de SQL Editor. **Commit nooit de echte waarden.**

## Wat `cron.sql` plant
| Taak | Wanneer | Wat |
| --- | --- | --- |
| `klassenstrijd-herinneringen` | elke minuut 04:00-22:59 UTC | roept de pushfunctie aan met actie `herinneringen` |
| `klassenstrijd-opruimen` | dagelijks 03:15 | `_auto_opruimen()`: wist persoonsgegevens 14 dagen na de einddatum |
| `klassenstrijd-cronlog-opruimen` | dagelijks 03:30 | ruimt `cron.job_run_details` ouder dan 2 dagen op |

Herinneringen stoppen: `select cron.unschedule('klassenstrijd-herinneringen');`

## Acties van de functie
- `herinneringen`: cron, header `x-cron-secret`; stuurt één push per leerling per activiteit die binnen 5 minuten begint; elke herinnering gaat één keer.
- `handmatig`: Root (Bearer-logintoken) of klassenbeheerder (`body.token`, alleen eigen klas).
- `test`: elke ingelogde leerling/beheerder naar de eigen apparaten.

De meldingsteksten staan in het `TEKSTEN`-blok bovenaan `index.ts` ("Straks: ...", "Testmelding"), omdat de functie los van de app wordt uitgerold.

## Foutzoeken
- Logs van de Edge Function: 404 = verkeerde naam; 401 = verkeerd cron-geheim; `vapid_sleutels_ontbreken/ongeldig` = sleutels.
- In de app: **Meldingen → Stuur een testmelding** meldt aantal bezorgd en foutcodes.
- iPhone: alleen voor de geïnstalleerde app op het beginscherm.
