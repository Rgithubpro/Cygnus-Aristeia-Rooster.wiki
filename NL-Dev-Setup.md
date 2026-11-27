# Ontwikkelaars: installatie

🇬🇧 [English](EN-Dev-Setup)

## 1. Lokaal
```bash
npm install
cp .env.example .env     # vul de waarden in
npm run dev
```

## 2. Omgevingsvariabelen (allemaal publiek!)
| Variabele | Verplicht | Doel |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | ja | Project-URL |
| `VITE_SUPABASE_KEY` | ja | Publishable (of legacy anon) key |
| `VITE_VAPID_PUBLIC_KEY` | nee | Zet pushabonnementen in de browser aan |
| `VITE_WIKI_URL` | nee | Link voor beheerders (tab Hulp, welkomstmelding). Leeg = verborgen |
| `VITE_GA_MEASUREMENT_ID` | nee | Google Analytics 4 (`G-...`), alleen na toestemming. Leeg = uit |

Vite compileert ze in de bundel, dus zet **nooit** geheimen in deze variabelen. Herstart `npm run dev` na wijzigingen; stel ze in vóór `npm run build`.

## 3. Supabase-project
- **Nieuw project:** voer `supabase/setup.sql` één keer uit in de SQL Editor (gelijk aan `schema.sql` + `migratie-v3` t/m `v7`).
- **Bestaand project:** voer alleen de `migratie-vN.sql`-bestanden uit die je nog niet had, op volgorde, en rol de bijbehorende code uit.
- Voer `supabase/reset.sql` **nooit** uit op een echt project.
- Optionele demogegevens: `supabase/seed-demo.sql` (maakt `/k/demo`, `/k/demo2`; wachtwoorden `leerling-demo`/`beheer-demo`, `leerling-demo2`/`beheer-demo2`). Verwijderen: `delete from public.klassen where slug in ('demo','demo2');`

## 4. Supabase Auth-instellingen
- **Allow new users to sign up: AAN** en **Confirm email: AAN** (Email provider).
- **Allow anonymous sign-ins: AAN.** Anonieme logins tellen als aanmeldingen: met aanmeldingen uit kunnen beheerders geen afbeeldingen uploaden (auth-log: `signup_disabled`).
- Veilig omdat een nieuw account niets kan: alle tabellen zijn op slot, Root vraagt een `maak_root`-regel, uploads vragen een beheerderssessie en komen alleen in de map van die klas.

## 5. De Root-gebruiker maken
Maak een gebruiker in Supabase Auth met een sterk wachtwoord en voer in de SQL Editor uit:
```sql
select public.maak_root('jij@voorbeeld.nl');
```
Open `/root`, log in en zet 2FA aan bij **Veiligheid**.

## 6. Opslag
De installatie maakt de publieke bucket `afbeeldingen` (alleen afbeeldingen, jpeg/png/webp, 5 MB). Uploadrechten per klas worden gecontroleerd door databasefuncties (`mag_uploaden`, `mag_verwijderen`, `upload_toegang`).

## 7. Volgende stappen
[Ontwikkelaars: pushmeldingen en cron](NL-Dev-Push) (optioneel), [Ontwikkelaars: uitrollen (Cloudflare Workers)](NL-Dev-Deployment).
