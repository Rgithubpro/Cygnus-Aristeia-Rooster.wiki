# FAQ

🇳🇱 [Nederlands](NL-FAQ)

**Can students see other classes' schedules?** No, only the programme items for everybody.

**Can students see each other's personal info?** No.

**Can I change the app icon later?** Not for devices that already installed. Decide first.

**Does it work offline?** Yes, the last loaded data is shown.

**Do we need Google/Firebase for notifications?** No. The app uses standard Web Push.

**Do students need an account?** No: class link + class password + choosing a name.

**Who deletes the data?** Automatically 14 days after the event end date, or Root immediately.

**Can class admins see other classes?** No.

**How do I hide the standings?** Set **Zichtbaar voor leerlingen** to **Niets**.

**Can classes compete in different groups?** Yes, via leagues.

**Can I use this for my own school?** Yes, MIT. See [Developer: Texts and branding](EN-Dev-Texts-Branding) and [Developer: Deployment (Cloudflare Workers)](EN-Dev-Deployment).

**Is there a demo?** `supabase/seed-demo.sql` creates `/k/demo` and `/k/demo2`; remove with `delete from public.klassen where slug in ('demo','demo2');`.

**Why is the UI Dutch?** The app is built for a Dutch school. All texts are in one file so they can be changed.
