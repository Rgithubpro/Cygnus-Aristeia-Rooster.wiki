# Root: Klassen

🇬🇧 [English](EN-Root-Classes)

## Een klas maken: **Nieuwe klas**
| Veld | Betekenis |
| --- | --- |
| **Naam** | Weergavenaam, max 40 tekens |
| **Link-naam** | Het deel na `/k/`; alleen kleine letters, cijfers en streepjes. Wordt automatisch ingevuld |
| **Leerlingwachtwoord** | Wachtwoord voor leerlingen (minstens 6 tekens). **Nieuw** maakt er een zoals `blauwe-vos-27` |
| **Beheerderswachtwoord** | Wachtwoord voor de beheerder (minstens 6 tekens, moet verschillen van het leerlingwachtwoord). **Nieuw** maakt er een |
| **League (optioneel)** | Direct een league kiezen |
| **Leerlingen (optioneel)** | Namen plakken, één per regel |

Druk op **Klas aanmaken**. **Noteer de wachtwoorden meteen**: "Noteer de wachtwoorden nu, ze worden niet opnieuw getoond." Stuur ze privé naar de beheerder.

Fouten: wachtwoord te kort, wachtwoorden moeten verschillen, te veel leerlingen (limiet), of de klas bestaat al.

## De klassenlijst
Elke klas toont het aantal leerlingen, hoeveel er **gekoppeld** zijn, hoeveel meldingen aan hebben, hoeveel activiteiten er zijn en wanneer de klas het laatst actief was. **Details** opent:

- QR-code en link van de klas.
- **Hernoemen**.
- **Nieuw leerlingwachtwoord** / **Nieuw beheerderswachtwoord**: maakt een nieuw wachtwoord, toont het één keer en **logt alle apparaten van die klas uit**.
- **Alle apparaten uitloggen**: iedereen uitloggen zonder wachtwoorden te wijzigen.
- **League**: de klas aan een league koppelen.
- **Uiterlijk en klaspagina van deze klas (alles aanpassen)**: de volledige uiterlijk-editor voor deze klas ([Uiterlijk: overzicht](NL-Appearance-Overview)).
- **Leerlingen toevoegen**: namen plakken.
- Lijsten met leerlingen en activiteiten (met aantal deelnemers).
- **Klas verwijderen**: je moet de link-naam typen ter bevestiging. Dit verwijdert de klas definitief.

## 🖨️ QR-codes printen
Print één pagina per klas met klasnaam, QR-code, link en de tekst "Scan de code en log in met het wachtwoord van je klas. Installeer de app vanaf deze link, dan krijgt hij het icoon van je klas."

## Wachtwoorden
- Alleen als hash opgeslagen; niet opnieuw zichtbaar.
- Gegenereerde wachtwoorden hebben de vorm bijvoeglijk naamwoord-dier-getal (honderdduizenden combinaties).
- 30 foute pogingen binnen 10 minuten blokkeren een klas 10 minuten.
