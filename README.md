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

- **Workout** — select a date in the week strip. Start the scheduled template, enter weight, reps and optional reps in reserve (RIR), and tap each check mark after performing a set. A set completion starts its configured rest countdown. Pause / resume the timer as needed; Stop & save pauses it and lets you save or discard the session.
- **Templates** — add or edit exercises, set counts, reps, default weights and rest intervals. Assign recurring weekdays or schedule a single date. Multiple templates can be assigned to one day. The initial Monday–Friday sequence is Upper A, Lower A, Upper B, Lower B, Functional; Soccer is available as a flexible template. Initial exercise weights are blank intentionally. Set targets are editable suggestions, not verified recent training logs.
- **History** — view saved sessions, durations, sets, weights, reps and RIR. Checked sets count toward progress and volume. Volume = logged weight × reps (use a consistent per-dumbbell vs total-load convention).
- **Auto-fill** — after saving with “Carry completed set values into future workouts” checked, completed values from the most recent eligible session prefill the next workout; incomplete sets do not count. The current template's target weight/reps also update to its last logged completed set.
- **Exercises** — search the built-in library, add a custom exercise, and see past completed sets for that movement.
- **Data & settings** — export/import a full JSON backup, export CSV logs, or switch between pounds and kilograms. Import replaces all local workout data, after confirmation.
- **iPhone** — open the HTTPS GitHub Pages URL in Safari, tap Share, then Add to Home Screen. After the first successful online visit, the service worker caches app assets for offline use where supported.

## Data model and limitations

Data is stored in localStorage per website origin/browser profile; it survives reloads but is not synced across devices or browsers. Clearing browser data can delete it. Export backups regularly. An active session is saved locally and its elapsed timer is computed from timestamps. There are no notifications while the page is closed, no cloud account, no multi-user database, and no automatic GitHub writes. The static source can be public without exposing your logged workouts.

App source: index.html, styles.css, app.js. Offline cache: sw.js. PWA: manifest.webmanifest and icons. There are no installation dependencies.
