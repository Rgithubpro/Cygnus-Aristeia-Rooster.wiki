# Ontwikkelaars: onderhoud en upgrades

🇬🇧 [[English|EN-Dev-Maintenance]]

## Databasewijzigingen
- Voeg een nieuwe `migratie-vN.sql` toe; pas nooit een toegepaste migratie aan. Houd `setup.sql` bij voor nieuwe installaties.
- Voer migraties uit vóór je code uitrolt die ze nodig heeft; of maak migraties achterwaarts compatibel.
- Controleer na wijzigingen de Supabase **Advisors** (beveiliging en prestaties). De waarschuwingen over publieke functies zijn verwacht bij dit ontwerp.

## Routine
- Secrets van de keep-alive workflow ingesteld; controleer af en toe Actions.
- Roteer `CRON_SECRET` bij een lek: wijzig het functiesecret en de waarde in de cron-taak (`cron.alter_job` of unschedule/schedule).
- Verwijder oude Edge Functions met een verkeerde naam.

## Voor een evenement
Test met de democlassen op een echte iPhone en Android: inloggen, installeren, testmelding, afbeelding uploaden, icoon, offline.

## Na een evenement
Het automatisch opruimen draait; verwijder demogegevens; overweeg de herinneringstaak uit te zetten.
