# Developer: Push notifications and cron

🇳🇱 [[Nederlands|NL-Dev-Push]]

The app uses standard **Web Push** (VAPID). It works in Chrome/Android, Firefox and Safari on iOS (installed app only). No Firebase needed.

## Setup
1. Generate keys: `npx web-push generate-vapid-keys`.
2. Put the **public** key in `VITE_VAPID_PUBLIC_KEY` before building.
3. Deploy the function: `supabase functions deploy push --no-verify-jwt`. The name must be exactly **`push` in lowercase**; the app and cron call `/functions/v1/push` (names are case-sensitive; a function called `Push` gives 404). `supabase/config.toml` disables gateway JWT verification because the function authorizes itself.
4. Edge Function secrets: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` (e.g. `mailto:admin@example.com`), `CRON_SECRET` (long random). The function also uses the built-in `SUPABASE_URL` and `SUPABASE_DB_URL`.
5. Edit `supabase/cron.sql`: replace `JOUW-PROJECT` and `JOUW-CRON-GEHEIM`, run it in the SQL Editor. **Do not commit real values.**

## What `cron.sql` schedules
| Job | When | What |
| --- | --- | --- |
| `klassenstrijd-herinneringen` | every minute 04:00-22:59 UTC | calls the push function with action `herinneringen` |
| `klassenstrijd-opruimen` | daily 03:15 | `_auto_opruimen()`: deletes personal data 14 days after the event end date |
| `klassenstrijd-cronlog-opruimen` | daily 03:30 | cleans `cron.job_run_details` older than 2 days |

Stop reminders: `select cron.unschedule('klassenstrijd-herinneringen');`

## Function actions
- `herinneringen`: cron, header `x-cron-secret`; sends one push per student per activity starting within 5 minutes; each reminder fires once.
- `handmatig`: Root (Bearer login token) or class admin (`body.token`, own class only).
- `test`: any logged-in student/admin to their own devices.

Notification texts are in the `TEKSTEN` block at the top of `index.ts` ("Straks: ...", "Testmelding"), because the function is deployed separately from the app.

## Debug
- Supabase Edge Function logs: 404 = wrong name; 401 = wrong cron secret; `vapid_sleutels_ontbreken/ongeldig` = keys.
- In the app: **Meldingen → Stuur een testmelding** reports delivered count and error codes.
- iPhone: only for the installed home-screen app.
