# EYNS internal apps: how we work in this repo

Staff-only single-file HTML apps served by GitHub Pages from `main` at https://eynshnr.github.io/eyns-apps/ :
`apps.html` (home and sign-in), `pos.html`, `catering.html` (Events Builder), `employee.html` (Staff), `portal.html` (employee portal), `sw.js` (offline copy).
Install settings are in `assets/manifests/`, icons in `assets/icons/`. See README.md for the full map.
The public pages (menu `index.html`, catering `info.html`, `rooms.html`) live in the eyns-menu repo.
The Google Apps Script scripts (POS, Employee, Quotes_Log) are NOT in GitHub. They are pasted and deployed by hand in Apps Script.

## Rules
- Never commit straight to `main`. `main` is the live apps, so it must always be a working version.
- One branch per feature or fix: `feature/<name>` or `fix/<name>`. One pull request per branch, in plain words: what changed, what was tested, what could not be tested.
- To undo a change that went live: open the merged pull request and press **Revert**.

## Code notes
- `pos.html` carries a build marker, text "app build pr-NN". Raise NN with every change to `pos.html`.
- When a change needs a new script version, say so at the top of the pull request ("Needs POS script vNN"). Merge only after that script is deployed as a New version of the same deployment.
- Links to the public site use the full address https://eynshnr.github.io/eyns-menu/...
- Do not move the HTML pages or `sw.js` out of the top folder: installed apps open those exact addresses, and `sw.js` only covers its own folder.
- Each install file has a fixed `id` starting with `/eyns-apps/`. Changing it makes devices see a different app and need a reinstall.
- When files that `sw.js` saves for offline change name or place, update its list and raise the cache number (`eyns-pos-cache-vNN`).
