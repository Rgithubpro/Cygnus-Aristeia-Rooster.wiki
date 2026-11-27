# Developer: Setup

🇳🇱 [Nederlands](NL-Dev-Setup)

## 1. Local
```bash
npm install
cp .env.example .env     # fill in the values
npm run dev
```

## 2. Environment variables (all public!)
| Variable | Required | Purpose |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | yes | Project URL |
| `VITE_SUPABASE_KEY` | yes | Publishable (or legacy anon) key |
| `VITE_VAPID_PUBLIC_KEY` | no | Enables push subscription in the browser |
| `VITE_WIKI_URL` | no | Link shown to class admins (Hulp tab, welcome notice). Empty hides it |
| `VITE_GA_MEASUREMENT_ID` | no | Google Analytics 4 (`G-...`), only after consent. Empty disables |

Vite compiles them into the bundle, so **never** put secrets in them. Restart `npm run dev` after changes; set them before `npm run build`.

## 3. Supabase project
- **New project:** run `supabase/setup.sql` once in the SQL Editor (equals `schema.sql` + `migratie-v3` to `v7`).
- **Existing project:** run only the `migratie-vN.sql` files you did not run, in order, and deploy the matching code.
- **Never** run `supabase/reset.sql` on a real project.
- Optional demo data: `supabase/seed-demo.sql` (creates `/k/demo`, `/k/demo2`, passwords `leerling-demo`/`beheer-demo`, `leerling-demo2`/`beheer-demo2`). Remove: `delete from public.klassen where slug in ('demo','demo2');`

## 4. Supabase Auth settings
- **Allow new users to sign up: ON** and **Confirm email: ON** (Email provider).
- **Allow anonymous sign-ins: ON.** Anonymous sign-ins count as sign-ups: with sign-ups off, class admins cannot upload pictures (auth log: `signup_disabled`).
- Safe because a new account can do nothing alone: all tables are locked, Root needs a `maak_root` entry, uploads need an admin class session and only reach that class's folder.

## 5. Create the Root user
Create a user in Supabase Auth with a strong password, then in the SQL Editor:
```sql
select public.maak_root('you@example.com');
```
Open `/root`, log in and enable 2FA under **Veiligheid**.

## 6. Storage
The setup creates the public bucket `afbeeldingen` (images only, jpeg/png/webp, 5 MB). Upload rights per class are checked by database functions (`mag_uploaden`, `mag_verwijderen`, `upload_toegang`).

## 7. Next steps
[Developer: Push notifications and cron](EN-Dev-Push) (optional), [Developer: Deployment (Cloudflare Workers)](EN-Dev-Deployment).
