# Ontwikkelaars: beveiligingsmodel en privacy

🇬🇧 [[English|EN-Dev-Security]]

## Sleutels
De **publishable key van Supabase is bewust publiek**. Hij zegt alleen "ik praat met dit project"; wat je kunt doen hangt af van de databaseregels. Commit nooit een service-role/secret key (`sb_secret_...`). Geheimen (`VAPID_PRIVATE_KEY`, `CRON_SECRET`, `VAPID_SUBJECT`) staan in Supabase Edge Function-secrets.

## Beveiligingen
- Wachtwoorden: hashes in de database, daar vergeleken, nooit teruggestuurd.
- Sessies: willekeurig token, alleen de hash wordt bewaard. Verloop: minstens 2 uur en hoogstens 3 dagen, eindigend op de dag na de einddatum van het evenement. Laatst gezien wordt hooguit elke 5 minuten bijgewerkt.
- Rollen: elke beheerfunctie controleert de rol en beperkt tot de klas in het token.
- Brute force: na 30 foute pogingen in 10 minuten is een klas 10 minuten geblokkeerd. Foute wachtwoorden geven een resultaat in plaats van een fout, zodat de poging wordt opgeslagen.
- Sterke gegenereerde wachtwoorden (bijvoeglijk naamwoord-dier-getal).
- Invoerlimieten (tekstlengtes, maxima per klas), validatie van dagen en tijden.
- Alleen gewone tekst: geen HTML of embed-code; links worden herkend en bevestigd ("Externe link").
- Uploads: alleen via gecontroleerde functies, alleen afbeeldingen, 5 MB, 150 per klas, alleen eigen map.
- Push: versturen alleen door Root, of een beheerder voor de eigen klas.
- Dataminimalisatie: automatisch wissen 14 dagen na het evenement.
- Uitloggen verwijdert de offline kopie en het pushabonnement van het apparaat.

## Bekende afwegingen
- Iedereen kan proberen een klas 10 minuten te blokkeren (30 foute pogingen).
- Wie het leerlingwachtwoord heeft ziet de gegevens van die klas; verander het wachtwoord bij een lek.
- De klassenlijst is publiek (zodat leerlingen hun klas kunnen kiezen).
- Beheerders worden vertrouwd; het wachtwoord wordt gedeeld, dus acties zijn niet aan een persoon toe te schrijven.

## Analytics (optioneel, standaard uit)
Zet `VITE_GA_MEASUREMENT_ID` om een toestemmingsvraag te activeren; het script laadt pas na toestemming. Gebeurtenissen zijn pagina-/tabgebruik met klas-slug en rol, nooit namen, ID's, tokens of namenlijsten. Een slug kan nog steeds een klas identificeren en Google kan technische gegevens verzamelen. Vraag eerst goedkeuring van de school, zeker bij minderjarigen. Gebruikers kunnen hun keuze wijzigen bij ⚙️ **Instellingen**.

## Een kwetsbaarheid melden
Zie `SECURITY.md`. Open geen openbaar issue voor een kwetsbaarheid.
