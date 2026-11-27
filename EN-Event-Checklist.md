# Event timeline and checklist

🇳🇱 [Nederlands](NL-Event-Checklist)

## Weeks before
- [ ] Supabase and hosting set up ([Developer: Setup](EN-Dev-Setup), [Developer: Deployment (Cloudflare Workers)](EN-Dev-Deployment))
- [ ] Root account created, **2FA on**
- [ ] Optional: push and reminder job set up and tested ([Developer: Push notifications and cron](EN-Dev-Push))
- [ ] **Datum dag 1/2** and **Einde evenement** set
- [ ] Limits checked
- [ ] Leagues created
- [ ] Classes created, passwords sent privately to class admins, classes assigned to leagues
- [ ] Programme items and day messages for everybody
- [ ] Templates made
- [ ] Texts and branding checked ([Developer: Texts and branding](EN-Dev-Texts-Branding))
- [ ] If analytics are used: school privacy approval ([Developer: Security model and privacy](EN-Dev-Security))
- [ ] Demo data removed

## One week before
- [ ] Class admins filled in students, activities, look
- [ ] **App icons final**
- [ ] QR codes printed and handed out
- [ ] Students installed the app and turned on notifications; test notification works
- [ ] Wiki link set (`VITE_WIKI_URL`)

## Day before
- [ ] Every class has students, activities and day messages (see the counters in Klassen)
- [ ] A **Systeembericht** idea ready for emergencies

## During the event
- [ ] Changes to the schedule → class admins edit, Root sends **Meldingen**, repeat in **Info**
- [ ] Enter results in **Stand → Uitslag invoeren**
- [ ] After a day, set **Zichtbaar voor leerlingen** to **Dag 1** / **Dag 2**

## After the event
- [ ] Check **Einde evenement** is set (automatic deletion after 14 days)
- [ ] Optionally **Persoonsgegevens wissen** earlier
- [ ] Unschedule reminders if you like (`cron.unschedule`)
- [ ] Evaluate; write down what to improve
