# Troubleshooting

🇳🇱 [[Nederlands|NL-Troubleshooting]]

| Problem | Try |
| --- | --- |
| Screen looks outdated | **↻ Vernieuwen** (admin) or ⚙️ **↻ Gegevens verversen** |
| App looks broken after an update | ⚙️ **Cache wissen en herladen** (you stay logged in) |
| "Nieuwe versie" bar | Press **Nu vernieuwen** |
| Cannot log in | Check link and password; Root can reset; class may be blocked for 10 minutes after 30 wrong attempts |
| Logged out suddenly | Session expired; log in again |
| "Dit account heeft geen Root-rechten" | Account was not promoted: run `select public.maak_root('email');` |
| Lost 2FA | Remove the MFA factor in Supabase Auth (dashboard) for that user, then set it up again |
| No notifications | See list below |
| Notification reached few students | Only devices with notifications on; also use Info |
| Cannot upload pictures | Supabase: sign-ups **and** anonymous sign-ins must be on |
| Class icon not shown | Icon is fixed at install. Remove app, install via class link |
| Wrong name chosen | **Ik ben iemand anders** |
| Colors hard to read | Fix contrast warning in Uiterlijk → Kleuren |
| "Limiet" messages | Root raises limits in Instellingen |
| Students show 0 linked | They did not choose their name on their own device yet |
| Supabase project paused (free plan) | Resume it; set the keep-alive secrets |
| Function not found (404) | The push function must be named `push` (lowercase) |

## Notification checklist
1. Push set up (`VITE_VAPID_PUBLIC_KEY`, function, secrets, cron)?
2. Browser permission is **granted**, not blocked.
3. **Meldingen** says they are on for this device.
4. iPhone: installed from Safari to the home screen.
5. Press **Stuur een testmelding** and read the error codes.
6. Reminders: cron job running every minute (Supabase → Cron).

## Asking for help
⚙️ **Instellingen → 📋 Technisch rapport kopiëren** and send it. It contains no password.
