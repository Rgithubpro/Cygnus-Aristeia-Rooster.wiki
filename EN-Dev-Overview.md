# Developer overview

🇳🇱 [[Nederlands|NL-Dev-Overview]]

## What it is
A single Vite + React 19 application (PWA) with a Supabase backend (Postgres, Auth, Storage, one Edge Function) and Cloudflare Workers serving the built static files. No separate Node backend.

```
Browser (React PWA)  ──RPC──►  Supabase Postgres functions (security definer)
        │                           ▲
        │ Web Push subscribe         │ pg_cron every minute
        ▼                           │
 Service worker  ◄── Web Push ── Edge Function "push"
Cloudflare Worker: serves dist/ (static assets, SPA fallback)
```

## Repository map
| Path | Contents |
| --- | --- |
| `src/` | Student and class-admin app, shell (`App.jsx`) |
| `src/root/` | Root organizer UI, loaded lazily for `/root` |
| `src/editor/` | Appearance editor, class page editor, app icon editor |
| `src/teksten.js` | **All** user-visible texts |
| `src/themaModel.js` | Palettes, fonts, patterns, theme → CSS variables |
| `src/api.js`, `src/root/client.js` | RPC helpers and Root Supabase client |
| `src/sw.js`, `src/update.js` | Service worker (Workbox) and update logic |
| `supabase/setup.sql` | Complete database setup for a new project |
| `supabase/schema.sql`, `migratie-v3..v7.sql` | Same, in parts and in order |
| `supabase/functions/push/index.ts` | Web Push function |
| `supabase/cron.sql` | Reminder and cleanup jobs |
| `supabase/seed-demo.sql` | Demo classes |
| `public/` | Icons, headers |
| `wrangler.jsonc` | Cloudflare Worker config |
| `.github/workflows/keep-alive.yml` | Optional keep-alive for free Supabase |
| `scripts/teksten.mjs` | Texts check/sync |

## Roles
1. **Class session** (student or admin): created by `inloggen`; token hash stored; used by RPC calls as `p_token`.
2. **Root**: a Supabase Auth user listed in `root_gebruikers` (made by `maak_root`), optional MFA, RPC functions named `root_*`.
3. **Anonymous Auth**: used only so class admins get upload permission to their class folder.

## Frontend routing
`App.jsx` checks `isGeconfigureerd()`; `/root*` loads `RootApp`; `/k/<slug>` preselects a class; otherwise the class chooser. Without Supabase config the app shows "Bijna klaar".

## Data refresh
The app loads everything with `alles` and then calls `ververs`, which compares a data version (shown as "Gegevensversie (server)" in Instellingen); `start_info` is the cheap call used by the keep-alive workflow. Data is cached per login on the device and cleared on logout.

## Tech facts
React 19, Vite 7, `vite-plugin-pwa` + Workbox, `@supabase/supabase-js` (loaded lazily for Root), `qrcode` (lazy). Node 22 (`.node-version`), Node >= 20 in `engines`.
