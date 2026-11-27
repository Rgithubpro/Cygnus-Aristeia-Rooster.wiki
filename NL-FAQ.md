# Veelgestelde vragen

🇬🇧 [English](EN-FAQ)

**Kunnen leerlingen roosters van andere klassen zien?** Nee, alleen de onderdelen voor iedereen.

**Kunnen leerlingen elkaars persoonlijke info zien?** Nee.

**Kan ik het app-icoon later veranderen?** Niet voor apparaten die al geïnstalleerd hebben. Beslis dus eerst.

**Werkt het offline?** Ja, de laatst geladen gegevens blijven zichtbaar.

**Hebben we Google/Firebase nodig voor meldingen?** Nee. De app gebruikt standaard Web Push.

**Hebben leerlingen een account nodig?** Nee: klaslink + klaswachtwoord + naam kiezen.

**Wie wist de gegevens?** Automatisch 14 dagen na de einddatum van het evenement, of Root direct.

**Kunnen beheerders andere klassen zien?** Nee.

**Hoe verberg ik de stand?** Zet **Zichtbaar voor leerlingen** op **Niets**.

**Kunnen klassen in verschillende groepen strijden?** Ja, met leagues.

**Kan ik dit voor mijn eigen school gebruiken?** Ja, MIT. Zie [Ontwikkelaars: teksten en huisstijl](NL-Dev-Texts-Branding) en [Ontwikkelaars: uitrollen (Cloudflare Workers)](NL-Dev-Deployment).

**Is er een demo?** `supabase/seed-demo.sql` maakt `/k/demo` en `/k/demo2`; verwijderen met `delete from public.klassen where slug in ('demo','demo2');`.

**Waarom is de UI Nederlands?** De app is gemaakt voor een Nederlandse school. Alle teksten staan in één bestand, zodat ze aangepast kunnen worden.
