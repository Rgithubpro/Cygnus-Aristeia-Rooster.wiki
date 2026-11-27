# Root: Klassen

🇳🇱 [Nederlands](NL-Root-Classes)

## Create a class: **Nieuwe klas**
| Field | Meaning |
| --- | --- |
| **Naam** | Display name, max 40 characters |
| **Link-naam** | The part after `/k/`; only lowercase letters, digits and hyphens. Filled automatically from the name |
| **Leerlingwachtwoord** | Student password (at least 6 characters). **Nieuw** generates one like `blauwe-vos-27` |
| **Beheerderswachtwoord** | Admin password (at least 6 characters, must differ from the student password). **Nieuw** generates one |
| **League (optioneel)** | Assign a league now |
| **Leerlingen (optioneel)** | Paste names, one per line |

Press **Klas aanmaken**. **Write the passwords down immediately**: "Noteer de wachtwoorden nu, ze worden niet opnieuw getoond." Send them privately to the class admin.

Errors: password too short, passwords must differ, too many students (limit), or the class already exists.

## The class list
Each class shows how many students, how many linked a device (**gekoppeld**), how many have notifications on, how many activities, and when it was last active. **Details** opens:

- QR code and link of the class.
- **Hernoemen**: rename.
- **Nieuw leerlingwachtwoord** / **Nieuw beheerderswachtwoord**: generates a new one, shows it once, and **logs out all devices of that class**.
- **Alle apparaten uitloggen**: log everyone out without changing passwords.
- **League**: assign the class to a league.
- **Uiterlijk en klaspagina van deze klas (alles aanpassen)**: the complete appearance editor for this class ([Appearance overview (Uiterlijk)](EN-Appearance-Overview)).
- **Leerlingen toevoegen**: paste names.
- Lists of students and activities (with participant counts).
- **Klas verwijderen**: you must type the link-name to confirm. This removes the class permanently.

## 🖨️ QR-codes printen
Prints one page per class with the class name, QR code, link and the text "Scan de code en log in met het wachtwoord van je klas. Installeer de app vanaf deze link, dan krijgt hij het icoon van je klas."

## Passwords
- Stored only as hashes; not shown again.
- Generated passwords have the form adjective-animal-number (hundreds of thousands of combinations).
- 30 wrong attempts within 10 minutes block a class for 10 minutes.
