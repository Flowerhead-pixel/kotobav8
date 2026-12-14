# KOTOBA

Japanese grammar and verb conjugation practice (N5–N4). One HTML file, no build step, works offline.

## How the app works
KOTOBA is an active-learning app, not a lookup table.
- **Today** — your Daily 10 (the size is adjustable), what is due, streak and study time.
- **Grammar** and **Verbs** — each has its own flip cards (front/back), drills, a progress tracker and a searchable library.
- **Daily 10** — the dotted pill in the bottom bar. It serves reviews that are due first, then new cards, in short sessions. Cards you mark Again come back at the end.
- **Stats** — study time per day, streak, accuracy, mastery, weakest items. The timer runs while you study and the app is open; 2 minutes idle pauses it. Today also has a manual Timer button.
- **Search** — the bar at the top of Today, Grammar and Verbs finds any pattern or verb in every level, in English, Japanese or romaji.
- **More** — sentences, grammar comparisons, mistakes, how-do-I-say search, theme and backup.
Theme: More → Theme lets you pick a preset or set your own three colours, and light or dark.
Selecting N5–N1 no longer slows anything down: cards are created one at a time instead of building every combination up front.

## Put it on GitHub
1. Create a new public repository (e.g. `kotoba`).
2. Upload everything from this folder, including the hidden `.github` folder (it holds `deploy.yml`). If your file picker skips it: on GitHub choose Add file, then Create new file, type `.github/workflows/deploy.yml` as the name, and paste the contents of that file.
3. Settings, then Pages, then Source: choose **GitHub Actions**.
4. Push to `main` (or open the Actions tab and run "Deploy KOTOBA to GitHub Pages"). After about a minute the app is live at `https://<your-username>.github.io/kotoba/`.
Every later change you commit to `main` redeploys automatically.

## Make an APK (automatic)
The workflow `.github/workflows/build-apk.yml` builds the APK for you on GitHub.
1. Push to `main`, or open the Actions tab, pick "Build KOTOBA APK" and press Run workflow.
2. After about 5 minutes open the repo's **Releases** page (right side of the repo home), tag `apk-latest`, and download `KOTOBA.apk` on your phone.
3. Open it and allow "install unknown apps" when asked.
The file `android-signing/debug.keystore` keeps the signing key the same every build, so a new APK installs over the old one and keeps your data. Do not delete it.

## Your data
Progress lives on the device. The app (APK), Chrome and any other browser each keep separate data.
Back up: Stats tab, scroll to the bottom, Export JSON file. The card shows when you last exported.
Restore or move to another device: Import JSON file on the same card. Back up before uninstalling.

## Adding content
Content lives in `data/`, separate from the app code.
- `data/verbs.js` — 2,774 verbs (N5–N1). Each entry: `[kanji, kana, romaji, meaning, class, level, transitivity, flag]`. Classes: `g` godan, `gi` 行く-type, `gr` ある-type, `a` honorific (くださる etc.), `1` ichidan, `c` くれる, `s` する, `k` 来る. Flag `n` keeps a verb out of pattern drills.
- `data/grammar.js` — grammar patterns (`GRAMMAR`) and comparisons (`COMPARE`). `b` = base form (`te`, `ta`, `nai`, `dict`, `masu`), `c` = characters to drop, `a` = what to add.
After editing, bump the cache name in `sw.js` (e.g. `kotoba-v3` → `kotoba-v4`) so phones pick up the change.

## Credits
Verb classes and meanings: JMdict (EDRDG, CC BY-SA 4.0) via jmdict-simplified. JLPT levels: community lists by Jonathan Waller (tanos.co.uk, CC BY) via open-anki-jlpt-decks. There is no official JLPT word list; levels are approximate.
