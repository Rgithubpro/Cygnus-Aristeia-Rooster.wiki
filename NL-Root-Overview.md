# Root-overzicht (organisatie)

🇬🇧 [English](EN-Root-Overview)

Root is het controlepaneel van het hele evenement op **`/root`** (bijvoorbeeld `https://jouw-app/root`). Het wordt apart geladen, dus leerlingen downloaden het nooit.

## Inloggen
Root gebruikt een eigen account (e-mail + wachtwoord) in Supabase Auth, geen klaswachtwoord. Staat tweestapsverificatie aan, dan vul je ook de 6-cijferige code uit je authenticator-app in. Meldingen:
- **Dit account heeft geen Root-rechten.** Het account bestaat maar is niet tot Root gemaakt ([Ontwikkelaars: installatie](NL-Dev-Setup)).
- Een verlopen login of mislukte controle brengt je terug naar het inlogscherm.

## De acht tabbladen

| Tab | Waarvoor | Pagina |
| --- | --- | --- |
| **Klassen** | Klassen maken, wachtwoorden, leagues, QR-codes, een klas volledig aanpassen | [Root: Klassen](NL-Root-Classes) |
| **Programma** | Onderdelen voor iedereen, dagberichten voor iedereen | [Root: Programma](NL-Root-Programme) |
| **Sjablonen** | Voorbeeldroosters die klassen kunnen overnemen | [Root: Sjablonen](NL-Root-Templates) |
| **Info** | Nieuws voor iedereen | [Root: Info voor iedereen](NL-Root-Info) |
| **Stand** | Vrijgeven, leagues, plaatsen en punten invoeren | [Root: Stand en leagues](NL-Root-Standings) |
| **Meldingen** | Push aan iedereen, een klas of één leerling | [Root: Meldingen](NL-Root-Notifications) |
| **Instellingen** | Datums, systeembericht, limieten, persoonsgegevens wissen | [Root: Instellingen](NL-Root-Settings) |
| **Veiligheid** | Tweestapsverificatie, uitloggen | [Root: Veiligheid en 2FA](NL-Root-Security) |

**Uitloggen** (rechtsboven) logt je uit.

## Denkmodel
- **Onderdelen voor iedereen** = staan automatisch in elke klas, klassen kunnen ze niet wijzigen.
- **Sjablonen** = een beginpunt dat een klas kopieert en daarna zelf beheert.
- **Beheerders** regelen wie wat doet; **Root** regelt het kader eromheen.
