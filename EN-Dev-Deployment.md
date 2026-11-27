# Developer: Deployment (Cloudflare Workers)

🇳🇱 [Nederlands](NL-Dev-Deployment)

`wrangler.jsonc` configures the Worker name, the `dist/` directory and single-page-app fallback.

```bash
npm run build
npx wrangler versions upload   # preview deployment
npx wrangler deploy            # production
```
`wrangler deploy` does **not** build first. `npm run deploy` builds and deploys.

## Cloudflare Workers Builds
- Build: `npm run build`
- Preview: `npx wrangler versions upload`
- Deploy: `npx wrangler deploy`
- Set the `VITE_*` values as **build variables** for production and preview environments. They are compiled into the bundle; they are public anyway.

## Why not Worker secrets?
Worker secrets are readable only by Worker code. This site is static, so nothing could read them. Real secrets live in Supabase Edge Function secrets.

## Headers and caching
`public/_headers` sets security headers and no-cache rules for `sw.js` and `index.html`. A strict Content-Security-Policy is deliberately not set; add it only after testing on real phones.

## Keep a free Supabase project awake
`.github/workflows/keep-alive.yml` calls `start_info` every three days. Add repository secrets `SUPABASE_URL` and `SUPABASE_KEY`. GitHub disables scheduled workflows after 60 days without repo activity; check the Actions tab.

## Make it your own (another school)
Set variables, run `setup.sql`, change texts ([Developer: Texts and branding](EN-Dev-Texts-Branding)), replace logo and icons, change `name` in `wrangler.jsonc` and `package.json`.
