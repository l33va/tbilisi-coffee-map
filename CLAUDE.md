# Tbilisi Coffee Map — rules for Claude

Phone-first web app of specialty coffee shops in Tbilisi. Static site on GitHub Pages
(https://tbilisicoffeemap.com, was l33va.github.io/tbilisi-coffee-map), no build step. Owner: Levan (l33va).
More than one Claude chat works on this repo (one for shop data, one for design).

## Files
- `shops.json` — all shop data. Most changes happen here.
- `index.html` — the whole app (HTML, CSS, JS in one file).
- `sw.js` — offline support and updates.
- `photos/` — shop photos (WebP).
- `awards/` — official award badges (WebP, 180 px high).
- `vendor/` — Leaflet and bundled fonts.

## Before any change
- `git pull --rebase origin main` first. Another chat may have pushed.

## After changing index.html, icons or anything in vendor/
- Raise `VERSION` in `sw.js` by exactly 1 from the value currently in the file
  (read it after pulling; never assume). Without this, installed apps don't update.
- `shops.json` and `photos/` changes don't need a version bump.
- New vendor files must be added to `SHELL_FILES` in `sw.js`; a missing file breaks the update.

## Languages
- English and Georgian. Any new text in the app needs both: `tr("English", "ქართული")`.
  Static HTML text uses `data-t` keys with Georgian in the `KA` table.
- Shop names and addresses always stay in English.
- New areas need a Georgian name in `AREA_KA` in index.html.

## Shop data rules
- Every shop has `note` (English) and `note_ka` (Georgian): one honest sentence or two, no hype.
- `hours`: Mon..Sun, "HH:MM-HH:MM", "" = closed.
- `special`: hours on single dates (holidays), Tbilisi date first: `{"2027-01-01": "12:00-20:00", "2027-01-02": ""}`.
  Wins over `hours` that day, everywhere in the app. Only from the shop's own post or story. Leave out days that keep the
  usual hours. Past dates do nothing and can be cleaned out.
  On the dates in `HOLIDAYS` (index.html) a shop without `special` gets a "holiday hours not confirmed" note. If a shop posts
  that it keeps its usual hours, add those hours as `special` for the date, so the note goes away.
- `paused`: `true` for a shop that is temporarily closed. It stays on the map and reads "Temporarily closed"; its `hours` are kept
  but not used. Remove the field when it reopens. Permanently closed shops are removed instead.
- `prices` in GEL: `espresso`, `cappuccino`, `batch`; a number or two sizes `[9, 13]`.
  Only from a menu or Levan's confirmation. Never guess.
- `pets`, `laptop`: leave them out of new shops (the app shows "Not listed"); add `true`/`false` only when confirmed.
- `breakfast`: `true` for shops that serve breakfast or brunch (the Breakfast filter). Only when confirmed; leave it out otherwise.
- `beans`, `roasts`, `roaster`: only set when confirmed. Say what's unconfirmed.
- `top`: place in the Google reviews ranking (1 = best), the default list order when location is off.
  Score = (reviews × rating + m × map average) / (reviews + m), m from the data (29 in Dec 2026); script and data in the project files
  (top-ranking/). Only the rank goes in shops.json, never Google ratings or counts. A new shop
  without `top` goes after ranked ones until the ranking is redone.
- `awards`: ids from the `AWARDS` table in index.html, best first: `[{"id": "e100-2026", "place": 33}]`.
  Café awards go only on the branch whose address the award lists; roaster awards (Global Coffee Awards) go on every branch.
  Only awards won by the Tbilisi shop or roastery, checked against a source. Leave it out when there are none.
  A new award needs a badge in `awards/`, a row in `AWARDS` and the file in `SHELL_FILES`.
- `place_id`: Google place ID (for the reviews link). `instagram`: handle without @.
- When adding a shop, also follow its Instagram from @tbilisicoffeemap in the built-in browser (if Levan's computer is reachable; slowly, never in bulk).
- Never copy Google ratings or review text into the app.
- Bump `"updated"` at the top of shops.json to today's date.

## Events (`events.json`)
- Menu updates (`"kind": "menu"`) need `"seen"`: the date they were added. The app hides one
  a month after that date, or sooner when a newer menu update for any of the same shops is added.
  Don't delete old ones by hand; the app handles it.
- `photos` (optional): the update's own photos, `[{"src": "photos/<event id>-<n>.webp", "alt": "..."}]`. They show on the
  event's page instead of the shop's first photo. Prepare them as under Photos.

## Photos
- `convert in.jpg -auto-orient -resize "1400x1400>" -strip -quality 78 photos/<id>-<n>.webp`
- Location data stripped (`-strip`). Blur faces and number plates.
- Add to the shop as `{"src": "photos/<id>-<n>.webp", "alt": "..."}`.

## Checks before pushing
- `shops.json` parses; the app's script passes `node --check`.
- For UI changes, look at it at phone width in both English and Georgian, dark and light.

## Commits
- Small, plain-English commit messages. Push to `main` (GitHub Pages deploys from it).
