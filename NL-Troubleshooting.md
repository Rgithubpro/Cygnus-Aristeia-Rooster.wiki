# Problemen oplossen

🇬🇧 [[English|EN-Troubleshooting]]

| Probleem | Probeer |
| --- | --- |
| Scherm lijkt verouderd | **↻ Vernieuwen** (beheerder) of ⚙️ **↻ Gegevens verversen** |
| App lijkt kapot na een update | ⚙️ **Cache wissen en herladen** (je blijft ingelogd) |
| Balk "Nieuwe versie" | Druk op **Nu vernieuwen** |
| Kan niet inloggen | Controleer link en wachtwoord; Root kan resetten; een klas kan 10 minuten geblokkeerd zijn na 30 foute pogingen |
| Plots uitgelogd | Sessie verlopen; log opnieuw in |
| "Dit account heeft geen Root-rechten" | Account is niet tot Root gemaakt: voer `select public.maak_root('e-mail');` uit |
| 2FA kwijt | Verwijder de MFA-factor van die gebruiker in het Supabase Auth-dashboard en stel opnieuw in |
| Geen meldingen | Zie de lijst hieronder |
| Melding bereikte weinig leerlingen | Alleen apparaten met meldingen aan; gebruik ook Info |
| Kan geen afbeeldingen uploaden | Supabase: aanmeldingen **en** anonieme logins moeten aan |
| Klasicoon niet zichtbaar | Het icoon ligt vast bij installeren. Verwijder de app, installeer via de klaslink |
| Verkeerde naam gekozen | **Ik ben iemand anders** |
| Kleuren slecht leesbaar | Los de contrastwaarschuwing op bij Uiterlijk → Kleuren |
| "Limiet"-meldingen | Root verhoogt limieten bij Instellingen |
| Leerlingen staan op 0 gekoppeld | Ze hebben hun naam nog niet op hun eigen apparaat gekozen |
| Supabase-project gepauzeerd (gratis plan) | Hervat het; stel de keep-alive-secrets in |
| Functie niet gevonden (404) | De pushfunctie moet `push` heten (kleine letters) |

## Checklist meldingen
1. Push ingesteld (`VITE_VAPID_PUBLIC_KEY`, functie, secrets, cron)?
2. Toestemming in de browser is **toegestaan**, niet geblokkeerd.
3. **Meldingen** zegt dat ze aan staan voor dit apparaat.
4. iPhone: geïnstalleerd vanuit Safari op het beginscherm.
5. Druk op **Stuur een testmelding** en lees de foutcodes.
6. Herinneringen: de cron-taak draait elke minuut (Supabase → Cron).

## Hulp vragen
⚙️ **Instellingen → 📋 Technisch rapport kopiëren** en stuur het mee. Er staat geen wachtwoord in.
