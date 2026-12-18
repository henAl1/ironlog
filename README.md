# Ironlog — Training journal

A mobile-first workout tracker written in vanilla HTML, CSS and JavaScript. No build step, server, account, API key, or external dependencies.

## GitHub Pages deployment

1. Create a GitHub repository (for example, `ironlog`). The repository must support GitHub Pages.
2. Extract the downloaded ZIP and upload the **contents** of its root to the repository root, including `.nojekyll`. Commit the files to `main`. (Do not upload the ZIP itself.)
3. In the repository, open **Settings → Pages**. Under Build and deployment select **Deploy from a branch**, then `main` and `/ (root)`, and save.
4. When Pages finishes, open the URL shown in the Pages settings. Typical project URL: `https://YOUR-USERNAME.github.io/ironlog/`.

Optional CLI (requires GitHub CLI authorization and a new repo):
```bash
cd ironlog
git init -b main
git add .
git commit -m "Add Ironlog training tracker"
gh repo create ironlog --public --source=. --remote=origin --push
```
Then enable Pages using the settings steps above. A public repo makes source code public; workout logs remain in your own browser.

## Run locally

```bash
cd ironlog
python3 -m http.server 8000
```
Visit http://localhost:8000. You can also open index.html directly, but offline/install functionality requires HTTP(S) or localhost.

## How to use

- **Workout** — select a date in the week strip. Start the scheduled template, enter a different weight, reps and optional reps in reserve (RIR) for each individual set; tap + Add set for warm-up, working or drop sets, and tap each check mark after performing a set. A set completion starts its configured rest countdown. Pause / resume the timer as needed; Stop & save pauses it and lets you save or discard the session.
- **Templates** — add or edit exercises, plan each individual set with its own weight and reps, and choose rest intervals. Assign recurring weekdays or schedule a single date. Multiple templates can be assigned to one day. The recurring schedule is Monday Lower A, Tuesday Upper A, Wednesday Lower B, Thursday Upper B, Friday Functional, Saturday Soccer, and Sunday Rest. Initial exercise weights are blank intentionally. Set targets are editable suggestions, not verified recent training logs.
- **History** — view saved sessions, durations, sets, weights, reps and RIR. A workout completion summary shows session volume, all-workout volume for the date, reps, exercise breakdown and same-template history. Filter the daily volume graph by routine in History, or view peak weight and volume graphs in Exercises. Checked sets count toward progress and volume. Volume = logged weight × reps (use a consistent per-dumbbell vs total-load convention).
- **Auto-fill** — after saving with “Carry completed set values into future workouts” checked, completed values from the most recent eligible session prefill the next workout; incomplete sets do not count. Each completed set updates its own planned weight and reps in the template; extra completed sets are added, and unfinished planned sets are retained.
- **Exercises** — search the built-in library, add a custom exercise, and see past completed sets for that movement.
- **Data & settings** — export/import a full JSON backup, export CSV logs, or switch between pounds and kilograms. Import replaces all local workout data, after confirmation.
- **iPhone** — open the HTTPS GitHub Pages URL in Safari, tap Share, then Add to Home Screen. After the first successful online visit, the service worker caches app assets for offline use where supported.

## Data model and limitations

Data is stored in localStorage per website origin/browser profile; it survives reloads but is not synced across devices or browsers. Clearing browser data can delete it. Export backups regularly. An active session is saved locally and its elapsed timer is computed from timestamps. There are no notifications while the page is closed, no cloud account, no multi-user database, and no automatic GitHub writes. The static source can be public without exposing your logged workouts.

App source: index.html, styles.css, app.js. Offline cache: sw.js. PWA: manifest.webmanifest and icons. There are no installation dependencies.

## Upgrading from v2

Replace index.html, app.js, styles.css, and sw.js in the existing GitHub repository. They share the same localStorage key as v2; do not clear browser data. Old templates and logs remain compatible. Added set rows are optional, and legacy templates still use their defaults until edited or updated. Export a JSON backup first.

## Upgrading to v4

Existing data is retained. The requested recurring weekday order is applied once to the six named built-in templates. Custom templates, active workouts, history, set targets and date-specific overrides remain unchanged. You can edit the weekdays again any time. Replace index.html, app.js and sw.js; if upgrading directly from v2, also replace styles.css.
