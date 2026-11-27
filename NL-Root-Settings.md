# Root: Instellingen

🇬🇧 [English](EN-Root-Settings)

## Evenement
- **Datum dag 1** en **Datum dag 2**: de echte datums. Dagtabs tonen ze. Meldingen en "Nu bezig" gebruiken Amsterdamse tijd.
- **Einde evenement**: logins verlopen daarna en **14 dagen later worden alle leerlingen, apparaten, abonnementen en sessies automatisch gewist** (vraagt `cron.sql`, zie [Ontwikkelaars: pushmeldingen en cron](NL-Dev-Push)).

## Systeembericht
Een balk bovenaan de app, ook op het inlogscherm. Schakelaar **Tonen**, **Titel** en **Tekst**. Gebruik het bij storingen of last-minute nieuws. Gebruikers kunnen het sluiten.

## Limieten
- **Max leerlingen per klas** (1 tot 500, standaard 60)
- **Max activiteiten per klas** (1 tot 1000, standaard 100)

## Na het evenement: **Persoonsgegevens wissen**
Wist **nu** alle leerlingen, gekoppelde apparaten, meldingsabonnementen en sessies. Klassen, wachtwoorden, programma en punten blijven. **Kan niet ongedaan worden gemaakt.** Je moet `WISSEN` typen ter bevestiging.
