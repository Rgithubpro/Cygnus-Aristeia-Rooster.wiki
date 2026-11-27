# Developer: Contributing

🇳🇱 [Nederlands](NL-Dev-Contributing)

- Node 22, `npm install`, `.env` from `.env.example`.
- Work on a focused branch; target `development` unless told otherwise.
- UI copy is Dutch; keep the app's terms. Use `txt()` and run `npm run teksten:check`.
- Run `npm run build` before a pull request. There is no test or lint script yet; verify behavior by hand.
- Database: add migrations, document dashboard/secret changes. Update docs when you change setup, env variables, schema, push or deployment.
- Never commit `.env`, secrets, real student data, or exports.
- License: MIT.

## Wiki
- Short, task-based pages; exact Dutch label in **bold**; keep the English and Dutch page in sync (`EN-` and `NL-` pages mirror each other).
- Update the wiki in the same week as a screen change. Pages that change most: appearance, Root, standings, setup.
- Link internally as `[Text](Page-Name)` (not `[[Text|Page-Name]]`: the pipe breaks inside tables).
