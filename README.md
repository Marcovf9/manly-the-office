# MANLY The Office — website

Official website of **MANLY The Office**, an Australian-style specialty coffee & brunch café in Florence, Italy
(Via Pisana 48R, just outside Porta San Frediano).

**Live:** [manlytheoffice.it](https://manlytheoffice.it)

![Home page on desktop](docs/capturas/inicio-compu.webp)

<p>
  <img src="docs/capturas/inicio-celular.webp" alt="Home page on mobile" width="260">
  <img src="docs/capturas/menu-celular.webp" alt="Menu on mobile" width="260">
</p>

<details>
<summary>More screenshots</summary>

![Today's coffees, loaded from the spreadsheet](docs/capturas/caffe-compu.webp)
![Live opening hours and walking times from the city centre](docs/capturas/visita-compu.webp)
</details>

## The project

A small café with no technical staff needed its own website: one that looks like the place, works well on the phone
of a tourist standing in the street, and that the owner can update without depending on anyone.

- **Mobile first and bilingual (IT/EN).** Detects the browser language, switches with one tap and remembers the
  choice. Search engines always get the Italian version.
- **The owner updates it from a Google spreadsheet.** The menu, today's coffees, holiday closures, the Google rating
  and which sections to show are all edited in Google Sheets. If Google doesn't respond, the site falls back to the
  data bundled in the code.
- **Live status.** «Aperto · chiude alle 15:00», «Chiuso · apre domani alle 8:00», special closures and kitchen
  hours, always in Florence time.
- **Built for tourists.** Walking times from the centre (Duomo, Ponte Vecchio, Pitti…) with the route in Google Maps,
  visible reviews, and one-tap booking by phone or Instagram.
- **House coffee shop.** A grind and quantity selector builds the order and opens the café's Instagram chat. The flow
  is decoupled from the provider, so moving to a payment gateway doesn't change the interface.
- **No third-party cookies by default.** Self-hosted fonts, no analytics, and the Google map only loads once the
  visitor accepts it.
- **Fast and accessible.** WebP photos in several sizes per image with JPG fallback, no frameworks, no runtime
  dependencies.

## Stack

| | |
|---|---|
| Front end | Plain HTML, CSS and JavaScript, no frameworks or libraries |
| Content | Google Sheets published as CSV, with fallback data in the code |
| Hosting | Cloudflare Pages (`produccion` branch) on a custom domain |
| Fonts | Jost and DM Mono, self-hosted in `assets/fonts/` |
| SEO | `CafeOrCoffeeShop` and `WebSite` structured data, Open Graph, `sitemap.xml` |

Key decisions:

- **No front-end build.** The site is edited and published as is; the only build step (`scripts/build.sh`) copies
  the public files to `dist/`, so the README, `docs/` and `scripts/` are never served.
- **Google Sheets as a CMS.** Free, familiar to the owner and no backend. The spreadsheet has instructions in Italian
  and dropdowns to prevent input mistakes.
- **Content that can be switched off.** The owner's certifications and courses belong to him, not to the café: they
  can be hidden from the spreadsheet without touching the code.

## Structure

```
index.html          home: hero, reviews, L’Australiano, coffees, menu preview, hours, story, courses, contact
menu.html           full menu, with allergens and labels (vegan, gluten free)
privacy.html        privacy and cookie policy (IT/EN)
404.html            error page
assets/site.css     shared styles
assets/site.js      language, live hours, spreadsheets, shop, nav, consent, animations
assets/menu.js      menu: fallback data, spreadsheet loading and rendering
assets/fonts/       fonts
img/                photos (JPG + WebP in several sizes), video, logos
docs/               screenshots, menu CSV template, reference logo
scripts/build.sh    builds dist/ for Cloudflare Pages
_redirects          Cloudflare Pages redirects
```

## Running locally

Nothing to install:

```bash
python3 -m http.server 5173
```

Then open `http://localhost:5173`. To try the production build:

```bash
sh scripts/build.sh
```

**Testing opening-hour states** (always in Florence time):

```
index.html?giorno=2&ora=14:40          day of the week (0 = domenica … 6 = sabato) and time
index.html?data=2026-08-12&ora=10:00   a specific date, to check special closures
```

## Editable content

### Google spreadsheet

Each tab is published as CSV and its URL lives in the code. Changes take a few minutes to show up (Google's cache).
The spreadsheets are only requested once the page has finished loading, so they never slow down the hero.

| Tab | What it controls | URL in |
|---|---|---|
| Carta | the full menu in `menu.html` | `SHEET_CSV_URL` (`assets/menu.js`) |
| Caffè | L’Australiano plus the current single origin and filter coffee | `COFFEES_CSV_URL` (`assets/site.js`) |
| Info | Google rating and review count; `certificazioni` and `corsi` switches | `INFO_CSV_URL` (`assets/site.js`) |
| Chiusure | holiday and bank-holiday closures | `CLOSURES_CSV_URL` (`assets/site.js`) |

<details>
<summary>Columns of the «Carta» tab</summary>

| Column | Content |
|---|---|
| `sezione_id` | identifier without spaces (`caffetteria`, `brunch`…); sets the order of the sections |
| `sezione_it` / `sezione_en` | section name |
| `orario_cucina` | `si` to show kitchen hours next to the title (brunch) |
| `gruppo_it` / `gruppo_en` | optional subheading inside the section |
| `tipo` | `piatto`, `extra` (list at the bottom of the group) or `aggiunta` (add-on to the dish above) |
| `nome_it` / `nome_en` | name; if it's the same in both languages, one is enough |
| `descrizione_it` / `descrizione_en` | optional description |
| `prezzo` | `4,5` · `4.5` · `8-12` |
| `allergeni` | EU allergen numbers, comma separated: `1,7,8` |
| `etichette` | `vegan`, `senza_glutine`, `anche_senza_glutine`, `non_disponibile` |
| `titolo_extra_it` / `titolo_extra_en` | title of the extras list (defaults to «Extra») |

Incomplete rows (missing section, name or price) are ignored. Template in `docs/carta-google-sheets.csv`.
</details>

<details>
<summary>«Caffè», «Info» and «Chiusure» tabs</summary>

- **Caffè:** three fixed rows (`australiano`, `singola_origine`, `filtro`). When single origin and filter are the
  same coffee, the site shows a single card for both. With no data, it shows «Chiedi al banco».
- **Info:** `valutazione` and `recensioni` (the count is rounded down to the nearest ten: 671 → «oltre 670»).
  `certificazioni` and `corsi` (`si`/`no`) show or hide the owner's certifications box and the latte art courses
  section, together with its menu link.
- **Chiusure:** one row per closure (`Dal`, `Al`, reason in IT/EN). On those days the status reads «Chiuso (reason)»,
  and a notice appears in «Orari» from 14 days before.
</details>

### In the code

| What | Where |
|---|---|
| Opening hours, phone, email, Instagram | `BIZ` in `assets/site.js` |
| IT / EN copy | `I18N` in `assets/site.js` |
| Shop product | `PRODUCT` in `assets/site.js` |
| Order provider (Instagram, WhatsApp or payment gateway) | `CHECKOUT_PROVIDERS` in `assets/site.js` |
| Featured reviews, press, walking times | `index.html` |
| Colours and typography | `:root` in `assets/site.css` |

### Photos

Each photo has a JPG up to 1080 px wide, a 640 px JPG, and WebP at 320, 480, 640, 828 px and full width. In the HTML
they sit inside `<picture>` with `srcset`/`sizes`, so every screen downloads only the size it needs. The WebP files
can be made with [Squoosh](https://squoosh.app/) (quality ~75).

### Cache busting

The HTML pages load `assets/*.css|js?v=YYYYMMDDhhmm`. After changing anything in `assets/`, bump that number in all
four pages so browsers fetch the new version:

```bash
V=$(date +%Y%m%d%H%M); sed -i '' -E "s#\?v=[0-9]+#?v=$V#g" index.html menu.html privacy.html 404.html
```

## Quality

Lighthouse on mobile, against the live site:

| Page | Performance | Accessibility | Best practices | SEO |
|---|---|---|---|---|
| Home | 74–98 ¹ | 100 | 100 | 100 |
| Menu | 100 | 100 | 100 | 100 |
| Privacy | 100 | 100 | 100 | — ² |

¹ Varies between runs because of the hero illustration. ² `noindex` on purpose.

Every change is also checked for horizontal overflow on mobile (375 px) and for console errors.

## Deployment and workflow

| Branch | Purpose |
|---|---|
| `feat/*`, `fix/*` | one task per branch, created from `develop` |
| `develop` | integration |
| `main` | stable version |
| `produccion` | what Cloudflare Pages publishes |

Flow: `feat/*` → `develop` → `main` → `produccion`, with `--no-ff` merges and a `vX.Y.Z` tag per release.
Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `perf:`, `contenido:`…).

Cloudflare Pages: build command `sh scripts/build.sh`, output directory `dist`. `www` redirects to the bare domain,
and `.html` paths redirect to clean URLs (`/menu`, `/privacy`).

## Credits

- Hero illustration: [@qualali_studio](https://www.instagram.com/qualali_studio/), used with permission.
- Photos and video: MANLY The Office.
- Gambero Rosso and The Florentine logos: property of each publication, used unmodified to link to their articles.
- Reviews: by their authors on Google Maps, quoted in the original with abbreviated names.

## Rights

This repository is public only to showcase the work: the code is not licensed for reuse, and the brand, copy, photos
and illustration belong to MANLY The Office and their authors. Details in [`LICENSE`](LICENSE).

## To do

- [ ] Professional review of `privacy.html`
- [ ] Confirm a few allergens from the printed menu with the kitchen (see below)
- [ ] New brunch photos, shot with a camera
- [ ] Level and year of the owner's SCA certification
- [ ] High-resolution logo (currently redrawn as SVG)

<details>
<summary>Allergens to confirm</summary>

The site reproduces the allergens of the printed menu exactly. Points to check with the kitchen:

- **Salmon bagel** (1,7,8,9,11): contains smoked salmon but 4 (fish) is not listed.
- **Farmer bagel, BLT and ALT**: contain mayonnaise but 3 (eggs) is not listed.
- **Nocciolotto and Maple Pancakes**: hazelnut spread usually contains 8 (nuts).
- **Wines and spritz**: usually contain 12 (sulphites).
</details>

---

Design and development: Marco Vergara Faraon.
