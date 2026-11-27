# Root overview (organizers)

🇳🇱 [Nederlands](NL-Root-Overview)

Root is the control panel of the whole event at **`/root`** (for example `https://your-app/root`). It is loaded separately, so students never download it.

## Logging in
Root uses its own account (email + password) in Supabase Auth, not a class password. If two-factor authentication is on, you also enter the 6-digit code from your authenticator app. Messages:
- **Dit account heeft geen Root-rechten.** The account exists but was not promoted to Root ([Developer: Setup](EN-Dev-Setup)).
- An expired login or failed check sends you back to the login screen.

## The eight tabs

| Tab | Purpose | Page |
| --- | --- | --- |
| **Klassen** | Create classes, passwords, leagues, QR codes, edit a class completely | [Root: Klassen](EN-Root-Classes) |
| **Programma** | Programme items for everybody, day messages for everybody | [Root: Programma](EN-Root-Programme) |
| **Sjablonen** | Example schedules classes can copy | [Root: Sjablonen (templates)](EN-Root-Templates) |
| **Info** | Global news | [Root: Info (global news)](EN-Root-Info) |
| **Stand** | Reveal settings, leagues, enter places and points | [Root: Stand (standings and leagues)](EN-Root-Standings) |
| **Meldingen** | Push to everybody, a class or one student | [Root: Meldingen](EN-Root-Notifications) |
| **Instellingen** | Dates, system message, limits, delete personal data | [Root: Instellingen](EN-Root-Settings) |
| **Veiligheid** | Two-factor authentication, sign out | [Root: Veiligheid (security and 2FA)](EN-Root-Security) |

**Uitloggen** (top right) signs you out.

## Mental model
- **Programme items** = shown in every class automatically, classes cannot change them.
- **Templates** = a starting point a class copies and then owns.
- **Class admins** manage who does what; **Root** manages the frame around it.
