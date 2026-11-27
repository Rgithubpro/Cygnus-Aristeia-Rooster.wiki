# Tijdlijn en checklist

🇬🇧 [English](EN-Event-Checklist)

## Weken van tevoren
- [ ] Supabase en hosting ingesteld ([Ontwikkelaars: installatie](NL-Dev-Setup), [Ontwikkelaars: uitrollen (Cloudflare Workers)](NL-Dev-Deployment))
- [ ] Root-account gemaakt, **2FA aan**
- [ ] Optioneel: push en herinneringstaak ingesteld en getest ([Ontwikkelaars: pushmeldingen en cron](NL-Dev-Push))
- [ ] **Datum dag 1/2** en **Einde evenement** ingesteld
- [ ] Limieten gecontroleerd
- [ ] Leagues gemaakt
- [ ] Klassen gemaakt, wachtwoorden privé naar beheerders, klassen aan leagues gekoppeld
- [ ] Onderdelen en dagberichten voor iedereen
- [ ] Sjablonen gemaakt
- [ ] Teksten en huisstijl gecontroleerd ([Ontwikkelaars: teksten en huisstijl](NL-Dev-Texts-Branding))
- [ ] Bij gebruik van analytics: privacygoedkeuring van de school ([Ontwikkelaars: beveiligingsmodel en privacy](NL-Dev-Security))
- [ ] Demo-gegevens verwijderd

## Een week van tevoren
- [ ] Beheerders hebben leerlingen, activiteiten en uiterlijk ingevuld
- [ ] **App-iconen definitief**
- [ ] QR-codes geprint en uitgedeeld
- [ ] Leerlingen hebben de app geïnstalleerd en meldingen aangezet; testmelding werkt
- [ ] Wikilink ingesteld (`VITE_WIKI_URL`)

## De dag ervoor
- [ ] Elke klas heeft leerlingen, activiteiten en dagberichten (zie de tellers bij Klassen)
- [ ] Een **Systeembericht** klaar voor noodgevallen

## Tijdens het evenement
- [ ] Roosterwijziging → beheerders passen aan, Root stuurt **Meldingen**, herhaal in **Info**
- [ ] Uitslagen invoeren bij **Stand → Uitslag invoeren**
- [ ] Na een dag **Zichtbaar voor leerlingen** op **Dag 1** / **Dag 2** zetten

## Na het evenement
- [ ] Controleer dat **Einde evenement** is ingesteld (automatisch wissen na 14 dagen)
- [ ] Eventueel eerder **Persoonsgegevens wissen**
- [ ] Zet eventueel de herinneringen uit (`cron.unschedule`)
- [ ] Evalueer; schrijf op wat beter kan
