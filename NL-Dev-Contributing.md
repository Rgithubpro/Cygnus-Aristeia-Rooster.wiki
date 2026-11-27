# Ontwikkelaars: bijdragen

🇬🇧 [English](EN-Dev-Contributing)

- Node 22, `npm install`, `.env` uit `.env.example`.
- Werk op een gerichte branch; richt je op `development` tenzij anders gezegd.
- De UI-tekst is Nederlands; houd de termen van de app aan. Gebruik `txt()` en draai `npm run teksten:check`.
- Draai `npm run build` vóór een pull request. Er is nog geen test- of lintscript; controleer gedrag met de hand.
- Database: voeg migraties toe, documenteer wijzigingen in dashboard of secrets. Werk de docs bij als je setup, omgevingsvariabelen, schema, push of uitrollen wijzigt.
- Commit nooit `.env`, geheimen, echte leerlinggegevens of exports.
- Licentie: MIT.

## Wiki
- Korte, taakgerichte pagina's; het exacte Nederlandse label in **vet**; houd de Engelse en Nederlandse pagina gelijk (`EN-` en `NL-` pagina's spiegelen elkaar).
- Werk de wiki bij in dezelfde week als een schermwijziging. Pagina's die het vaakst veranderen: uiterlijk, Root, stand, installatie.
- Interne links: `[Tekst](Pagina-Naam)` (niet `[[Tekst|Pagina-Naam]]`: het streepje | breekt in tabellen).
