# Tbilisi Coffee Map

A phone-first map of specialty coffee shops in Tbilisi. It shows what's open now and what's near you, and it works offline once opened.

## Editing the shop list

Everything about the shops lives in `shops.json`. Add, remove or change a shop there and the app picks it up. You never need to touch `index.html` for data.

Each shop looks like this:

```json
{
  "id": "short-unique-name",
  "name": "Shop Name",
  "area": "Vera",
  "address": "12 Some St",
  "coords": [41.7041, 44.7840],
  "hours": ["08:00-21:00", "08:00-21:00", "08:00-21:00", "08:00-21:00", "08:00-21:00", "09:00-21:00", ""],
  "roasts": true,
  "beans": true,
  "brew": ["espresso", "v60"],
  "note": "One honest sentence."
}
```

- **id** must be unique, lowercase, with no spaces.
- **coords**: in Google Maps, right-click (or long-press) the spot and copy the two numbers.
- **hours** run Monday to Sunday. Use `""` for a closed day and `24:00` for midnight. A time like `09:00-02:00` means the shop closes after midnight.
- **note_ka** (optional): the same note in Georgian, shown when the app is switched to Georgian. Without it, the English note is shown.
- **brew** can include any of: `espresso`, `v60`, `batch`, `aeropress`, `chemex`.
- **score** (optional): your own score out of 10, like `8.5`. Leave it as `null` until you've scored the shop. It shows as ★ 8.5/10, and once any shop has a score, the list gets a "Best score first" sort switch.
- **photos** (optional): a list of pictures shown on the shop card, each like `{"src": "photos/shop-1.webp", "alt": "what's in the picture"}`. Put the image files in the `photos/` folder. Keep them small: about 1400 px on the long side, WebP or JPEG, under 200 KB each.
- **instagram** (optional): the shop's Instagram handle without the @, like `"shavi.coffee"`. Leave it `""` if there isn't one.
- **delivery** (optional): the shop's page on Wolt, Glovo or Bolt Food, like `"https://wolt.com/en/geo/tbilisi/venue/shavi-coffee"`, or a list of pages. Shows as a "Delivery" link next to Instagram and makes the shop match the Delivery filter. Only add a link you've opened and checked is the right shop.
- **place_id**: the shop's Google place ID, used for the "Google reviews" link. Find it with Google's Place ID Finder (search "Place ID Finder"). Without it, the link falls back to a Google Maps search for the shop name.
- **roaster** (optional): who roasts the beans, as text (`"Shavi"`) or a list (`["Shavi", "Mamuli", "Tasty Coffee"]`). Spell each roaster the same way every time (it powers the Roaster filter). Shops with `"roasts": true` and no `roaster` count under their own name (the part before " — ", without "Roasters").
- **prices** (optional): `{"espresso": 6, "cappuccino": 8, "batch": 7}` in GEL. For two sizes, give both: `"espresso": [5, 7]` shows as 5/7. Any price you leave out shows as a dash.
- **pets** (optional): `true` or `false`. Leave it out and the card says "Not listed". **laptop** works the same way.
- **top** (optional): the shop's place in the Google reviews ranking (1 = best), rating weighted by review count. It isn't shown; it sets the default list order (open shops first, then by `top`) when location is off. Shops without it go last, A–Z.
- **added** (optional): the date you put the shop on the map, like `"2026-10-21"`. For 14 days after that date the shop shows in aqua (name, "NEW" tag, pin on the map, a "New" filter). Add it to every new shop; leave it out of the older ones.
- **own** (optional): add `"own": true` to show the "Ours" tag.
- Change `"updated"` at the top of the file to today's date when you edit it.

## Favourites, preferences and contact forms

- **Faves** tab: tap the heart on any shop to save it. Favourites and the preferences in **Contact → Suggest** (brew methods, hide closed shops, laptop-friendly first, early openers first) are kept on the phone only, in the browser's local storage.
- **Theme**: Contact → Suggest → Your preferences has Auto (follows the phone, the default), Light and Dark. Light is warm off-white with ink text and a deeper red; it also switches the map tiles and the "My Tbilisi" share picture. Colours live in the `:root` and `html[data-theme="light"]` blocks at the top of `index.html`.
- **Contact** tab: the "Suggest a shop" and "Add your shop" forms open the visitor's email app with the message filled in, addressed to the email in `CONTACT` near the top of the script in `index.html`. Nothing is stored on a server.

## Publishing on GitHub Pages

1. Create a new public repository on GitHub, for example `tbilisi-coffee-map`.
2. Upload everything in this folder to it.
3. In the repository, go to **Settings → Pages**. Under "Branch", pick `main` and `/ (root)`, then save.
4. After a minute or two the app is live at `https://<your-username>.github.io/tbilisi-coffee-map/`.

On a phone, open that link, then choose **Add to Home Screen** (Safari share menu, or Chrome's ⋮ menu).

## Offline mode

`sw.js` saves the app on first visit, so it opens with no signal. The shop list and page are fetched fresh whenever there's a connection. Map areas you've already looked at stay available offline.

If you change `index.html`, the icons or anything in `vendor/` (map library, fonts), raise `VERSION` in `sw.js` (for example from `"v1"` to `"v2"`) so phones pick up the new files. Edits to `shops.json` alone don't need this.

## Credits

Map: MapTiler data drawn with our own styles in the app's colours, `map/ink.json` (dark) and `map/paper.json` (light), labels in the app's language. To change a map colour, edit the `"paint"` colours in those two files (each layer has a plain name like "Water", "Road network", "Place labels"), then raise `VERSION` in `sw.js`. Map data © MapTiler © OpenStreetMap contributors. Libraries: Leaflet (license in `vendor/leaflet/LICENSE`), MapLibre GL and its Leaflet bridge (licenses in `vendor/maplibre/`). The MapTiler key (`MT_KEY` in index.html) is public by design and only works on tbilisicoffeemap.com, www.tbilisicoffeemap.com and l33va.github.io; it is set on Levan's MapTiler account. If the map can't load there (very old phone, key problem), the app falls back to plain OpenStreetMap tiles.
Fonts: Archivo Black and IBM Plex Mono, bundled in `vendor/fonts/` (SIL Open Font License; license files included).

## Visitor counts

Visits are counted anonymously with GoatCounter (no cookies, nothing personal). See the numbers at https://tbilisicoffeemap.goatcounter.com. Taps on Directions, Google reviews, Instagram and Share favourites are counted as events, named like `directions/barr`.

## Languages

The app has English and Georgian. People switch with the "ქართული · Georgian" switch in Contact → Suggest → Your preferences, and the choice is kept on their phone. Shop names and addresses stay in English. Area names are translated in `index.html` (`AREA_KA`), so if you add a shop in a new area, add its Georgian name there too.
