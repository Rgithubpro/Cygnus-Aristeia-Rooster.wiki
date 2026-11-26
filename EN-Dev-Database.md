# Developer: Database reference

🇳🇱 [[Nederlands|NL-Dev-Database]]

## Principles
- RLS is on for **every** table; privileges are revoked from `anon` and `authenticated`.
- The browser never reads tables. It calls **RPC functions** (`security definer`).
- Class functions take a session token (`p_token`), validated by `_sessie` / `_beheer`; Root functions call `_root()` / `_root_controle()` (Supabase Auth user in `root_gebruikers`, MFA checked).
- Parameters are always bound; there is no dynamic SQL from user input.

## Tables
| Table | Contents |
| --- | --- |
| `instellingen` | One row: event dates, end date, system message, limits, standings settings |
| `klassen` | Classes: name, slug, league, `thema` (JSON look), `pagina` (JSON blocks) |
| `klas_wachtwoorden` | Password hashes (student/admin) per class |
| `leerlingen` | Students per class, personal info |
| `sessies` | Login sessions: token hash, role, expiry, last seen |
| `inlogpogingen` | Failed attempts for lockout (kept 1 day) |
| `activiteiten`, `deelnames` | Activities (class-specific or global) and participation |
| `dag_berichten` | Day messages (per class or global) |
| `berichten` | Info posts (per class or global) |
| `punten`, `stand_dag` | Points per game; place/points per day |
| `leagues` | Leagues |
| `push_abonnementen`, `herinneringen` | Subscriptions per student; reminder log (fires once) |
| `root_gebruikers` | Auth users with Root access |
| `upload_rechten` | Anonymous users allowed to upload for a class |
| `sjablonen`, `sjabloon_items` | Templates and their parts |

## Function groups
- **Session:** `inloggen`, `uitloggen`, `kies_leerling`, `alles`, `ververs`, `start_info`
- **Schedule:** `activiteit_opslaan`, `activiteit_verwijderen`, `dagbericht_zetten`, `bericht_opslaan`, `bericht_verwijderen`, `sjablonen_voor_klas`, `sjabloon_gebruiken`
- **Students:** `leerlingen_toevoegen`, `leerling_verwijderen`, `leerling_info_zetten`
- **Look:** `klas_thema_opslaan`, `klas_pagina_opslaan`, `pagina_ophalen`
- **Uploads:** `upload_toegang`, `mag_uploaden`, `mag_verwijderen`
- **Push:** `push_aanmelden`, `push_afmelden`
- **Standings:** `stand`, `stand_leagues`, `stand_dag_leagues`
- **Root:** `root_overzicht`, `root_klas_*`, `root_leagues_*`, `root_stand_*`, `root_punten_*`, `root_programma`, `root_activiteit_*`, `root_bericht_*`, `root_sjabloon*`, `root_instellingen_opslaan`, `root_opruimen`, `root_sessies_beeindigen`, `root_wachtwoorden_zetten`
- **Bootstrap:** `maak_root`, `ben_root`
- **Internal helpers** (underscore): `_sessie`, `_beheer`, `_root`, `_maak_klas`, `_opruimen`, `_auto_opruimen`, `_thema_schoon`, `_pagina_schoon`, `_bump_klas`, `_bump_globaal`, `_herinneringen_nu`

## Sanitising
`_thema_schoon` and `_pagina_schoon` validate every theme/page value (colors as hex, known keys, emoji, max 3000 characters of theme JSON, max 30 blocks, URL pattern). Images must come from the class's own folder.

## Error codes
Functions raise codes the app translates (`FOUTEN` in `teksten.js`), for example `limiet_leerlingen`, `limiet_activiteiten`, `limiet_berichten`, `wachtwoord_te_kort`, `wachtwoorden_gelijk`, `ongeldig_pad`, `ongeldige_url`, `thema_te_groot`, `pagina_te_groot`, `anoniem_uit`.
