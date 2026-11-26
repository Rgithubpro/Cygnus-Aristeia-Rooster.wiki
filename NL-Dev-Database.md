# Ontwikkelaars: database

🇬🇧 [[English|EN-Dev-Database]]

## Principes
- RLS staat aan op **elke** tabel; rechten zijn ingetrokken van `anon` en `authenticated`.
- De browser leest nooit tabellen. Hij roept **RPC-functies** aan (`security definer`).
- Klasfuncties krijgen een sessietoken (`p_token`), gevalideerd door `_sessie` / `_beheer`; Rootfuncties roepen `_root()` / `_root_controle()` aan (Supabase Auth-gebruiker in `root_gebruikers`, MFA gecontroleerd).
- Parameters worden altijd gebonden; er is geen dynamische SQL uit gebruikersinvoer.

## Tabellen
| Tabel | Inhoud |
| --- | --- |
| `instellingen` | Eén rij: evenementdatums, einddatum, systeembericht, limieten, standinstellingen |
| `klassen` | Klassen: naam, slug, league, `thema` (JSON-uiterlijk), `pagina` (JSON-blokken) |
| `klas_wachtwoorden` | Wachtwoordhashes (leerling/beheerder) per klas |
| `leerlingen` | Leerlingen per klas, persoonlijke info |
| `sessies` | Loginsessies: tokenhash, rol, verloop, laatst gezien |
| `inlogpogingen` | Mislukte pogingen voor de blokkade (1 dag bewaard) |
| `activiteiten`, `deelnames` | Activiteiten (per klas of globaal) en deelname |
| `dag_berichten` | Dagberichten (per klas of globaal) |
| `berichten` | Infoberichten (per klas of globaal) |
| `punten`, `stand_dag` | Punten per onderdeel; plaats/punten per dag |
| `leagues` | Leagues |
| `push_abonnementen`, `herinneringen` | Abonnementen per leerling; herinneringslog (gaat één keer) |
| `root_gebruikers` | Auth-gebruikers met Root-toegang |
| `upload_rechten` | Anonieme gebruikers die voor een klas mogen uploaden |
| `sjablonen`, `sjabloon_items` | Sjablonen en hun onderdelen |

## Functiegroepen
- **Sessie:** `inloggen`, `uitloggen`, `kies_leerling`, `alles`, `ververs`, `start_info`
- **Rooster:** `activiteit_opslaan`, `activiteit_verwijderen`, `dagbericht_zetten`, `bericht_opslaan`, `bericht_verwijderen`, `sjablonen_voor_klas`, `sjabloon_gebruiken`
- **Leerlingen:** `leerlingen_toevoegen`, `leerling_verwijderen`, `leerling_info_zetten`
- **Uiterlijk:** `klas_thema_opslaan`, `klas_pagina_opslaan`, `pagina_ophalen`
- **Uploads:** `upload_toegang`, `mag_uploaden`, `mag_verwijderen`
- **Push:** `push_aanmelden`, `push_afmelden`
- **Stand:** `stand`, `stand_leagues`, `stand_dag_leagues`
- **Root:** `root_overzicht`, `root_klas_*`, `root_leagues_*`, `root_stand_*`, `root_punten_*`, `root_programma`, `root_activiteit_*`, `root_bericht_*`, `root_sjabloon*`, `root_instellingen_opslaan`, `root_opruimen`, `root_sessies_beeindigen`, `root_wachtwoorden_zetten`
- **Start:** `maak_root`, `ben_root`
- **Interne helpers** (underscore): `_sessie`, `_beheer`, `_root`, `_maak_klas`, `_opruimen`, `_auto_opruimen`, `_thema_schoon`, `_pagina_schoon`, `_bump_klas`, `_bump_globaal`, `_herinneringen_nu`

## Opschonen van invoer
`_thema_schoon` en `_pagina_schoon` valideren elke thema-/paginawaarde (kleuren als hex, bekende sleutels, emoji, max 3000 tekens thema-JSON, max 30 blokken, URL-patroon). Afbeeldingen moeten uit de eigen klasmap komen.

## Foutcodes
Functies geven codes die de app vertaalt (`FOUTEN` in `teksten.js`), bijvoorbeeld `limiet_leerlingen`, `limiet_activiteiten`, `limiet_berichten`, `wachtwoord_te_kort`, `wachtwoorden_gelijk`, `ongeldig_pad`, `ongeldige_url`, `thema_te_groot`, `pagina_te_groot`, `anoniem_uit`.
