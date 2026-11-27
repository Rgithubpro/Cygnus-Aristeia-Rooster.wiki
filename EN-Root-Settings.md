# Root: Instellingen

🇳🇱 [Nederlands](NL-Root-Settings)

## Evenement
- **Datum dag 1** and **Datum dag 2**: the real dates. Day tabs show them. Notifications and "Nu bezig" use Amsterdam time.
- **Einde evenement**: logins expire after it and, **14 days later, all students, devices, subscriptions and sessions are deleted automatically** (needs `cron.sql`, see [Developer: Push notifications and cron](EN-Dev-Push)).

## Systeembericht
A banner at the top of the app, even on the login screen. **Tonen** switch, **Titel** and **Tekst**. Use it for outages or last-minute news. Users can close it.

## Limieten
- **Max leerlingen per klas** (1 to 500, default 60)
- **Max activiteiten per klas** (1 to 1000, default 100)

## Na het evenement: **Persoonsgegevens wissen**
Deletes all students, linked devices, notification subscriptions and sessions **now**. Classes, passwords, programme and points stay. **Cannot be undone.** You must type `WISSEN` to confirm.
