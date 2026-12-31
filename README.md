# Queensboro Wind

A one-page phone site for biking NYC bridges.

- Pick a bridge at the top. Your phone remembers it. Queensboro is the default.

- Shows both directions at once: to Manhattan and to Queens.
- For each, it says headwind, tailwind, or crosswind, plus gusts.
- Lists the 6-9 AM and 4-7 PM hours, with 7 AM and 5 PM standing out.
- Keeps the last good forecast on your phone and labels it "Stale" if a refresh fails.

It uses the free Open-Meteo HRRR forecast. No API key. This is a forecast for the bridge area, not a sensor on the bridge, and the exposed north path can feel gustier than the number.

## Put it online (GitHub Pages, free)

1. GitHub → New repository → name it `queensboro-wind` → Public → Create
2. Add file → Upload files → upload `index.html`, `manifest.webmanifest`, and this README → Commit
3. Settings → Pages → Branch `main` → folder `/ (root)` → Save
4. Wait two minutes. Open https://YOURNAME.github.io/queensboro-wind/ on your phone

Do not rename the repository. The page address is built from the repository name, so renaming it changes the address and the old link and any home-screen shortcut stop working. The files themselves need no edits.
