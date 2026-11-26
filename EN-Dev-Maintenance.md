# Developer: Maintenance and upgrades

🇳🇱 [[Nederlands|NL-Dev-Maintenance]]

## Database changes
- Add a new `migratie-vN.sql`; never edit an applied migration. Keep `setup.sql` in sync for new installs.
- Run migrations before deploying code that needs them; or make migrations backward compatible.
- Check Supabase **Advisors** (security and performance) after changes. The warnings about public functions are expected for this design.

## Routine
- Keep-alive workflow secrets set; check Actions every now and then.
- Rotate `CRON_SECRET` if it leaks: change the function secret and the value in `cron.sql` job (`cron.alter_job` or unschedule/schedule).
- Delete old Edge Functions with wrong names.

## Before an event
Test with the demo classes on a real iPhone and Android: login, install, notification test, image upload, icon, offline.

## After an event
Automatic cleanup runs; delete demo data; consider removing the cron reminder job.
