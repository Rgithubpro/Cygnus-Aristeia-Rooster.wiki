# Developer: Security model and privacy

🇳🇱 [[Nederlands|NL-Dev-Security]]

## Keys
The Supabase **publishable key is public by design**. It only says "I talk to this project"; what you can do depends on the database rules. Never commit a service-role/secret key (`sb_secret_...`). Secrets (`VAPID_PRIVATE_KEY`, `CRON_SECRET`, `VAPID_SUBJECT`) live in Supabase Edge Function secrets.

## Protections
- Passwords: bcrypt-style hashes inside the database, compared there, never returned.
- Sessions: random token, only its hash stored. Expiry: at least 2 hours and at most 3 days, ending the day after the event end date. Last-seen is updated at most every 5 minutes.
- Roles: every admin function checks the role and limits to the class in the token.
- Brute force: after 30 wrong attempts in 10 minutes a class is blocked for 10 minutes. Wrong passwords return a result instead of raising, so the attempt is stored.
- Strong generated passwords (adjective-animal-number).
- Input limits (text lengths, caps per class), validation of days and times.
- Plain text only: no raw HTML or embed code, links are recognised and confirmed ("Externe link").
- Uploads: only through checked functions, images only, 5 MB, 150 per class, own folder only.
- Push: sending only by Root, or by an admin for their own class.
- Data minimisation: automatic deletion 14 days after the event.
- Logging out removes the offline copy and the push subscription from the device.

## Known trade-offs
- Anyone can try to lock a class out for 10 minutes (30 wrong attempts).
- Anyone with the student password sees that class's data; change the password if it leaks.
- The class list is public (so students can choose their class).
- Admins are trusted; the password is shared, so actions are not attributed.

## Analytics (optional, off by default)
Set `VITE_GA_MEASUREMENT_ID` to enable a consent prompt; the script loads only after opt-in. Events are page/tab usage with class slug and role, never names, IDs, tokens or rosters. A slug may still identify a class and Google may collect technical data. Get the school's privacy approval first, especially for minors. Users can change the choice in ⚙️ **Instellingen**.

## Reporting a vulnerability
See `SECURITY.md`. Do not open a public issue for a vulnerability.
