# 2000 Years of Catholic Commentary on Advent Readings

An open-source, single-file web app for exploring two thousand years of Catholic
commentary on the Advent Sunday readings — from Irenaeus (c. 180) to Benedict XVI (2012).

Built for the Poidh bounty **“Explore 2,000 years of Catholic commentary on Advent
readings”** (Base, bounty 1572):
https://poidh.xyz/base/bounty/1572

## What it covers

- **All four Advent Sundays** (1st, 2nd, 3rd/Gaudete, 4th) for **Lectionary Years A, B and C**
  of the Roman Catholic Sunday lectionary (*Ordo Lectionum Missae*).
- **Year A in full**: every reading (16 in total) explored with attributed commentary.
- **Years B and C**: complete lectionary tables plus commentary anchors for every Sunday,
  so the full three-year cycle (48 Sunday readings) is mapped.
- **Commentators**: Irenaeus, Origen, Eusebius, Ambrose, John Chrysostom, Jerome,
  Augustine, Leo the Great, Gregory the Great, Bede, the O Antiphons tradition,
  Bernard of Clairvaux, Thomas Aquinas, Raymond E. Brown, Joseph A. Fitzmyer,
  Benedict XVI, and the *New Jerome Biblical Commentary*.
- **Interactive**: Year A/B/C tabs, era filters (Patristic / Medieval / Modern),
  quotes-only filter, full-text search, a clickable 2000-year timeline, copy-citation
  buttons, Advent candles that light as you explore each Sunday, and a print stylesheet.

## Quotations vs. summaries (honesty policy)

- Cards marked **QUOTE** reproduce short verbatim excerpts from cited public-domain
  sources only:
  - Scripture: Douay–Rheims Bible (public domain).
  - Chrysostom, Jerome: Nicene & Post-Nicene Fathers (Schaff ed., 1888–1900, public domain).
  - Augustine, *Confessions* 1.1: E. B. Pusey translation (public domain).
  - Aquinas, *Catena Aurea*: J. H. Newman edition (1842, public domain).
  - Gregory the Great, *Homily 6*: M. F. Toale translation (PL 76).
  - *O Radix Jesse*: traditional liturgical antiphon, standard English rendering.
- Cards marked **SUMMARY** are original paraphrases of the named work, written for this
  app. They are never presented as quotations. Modern scholars are always summarized,
  with book citations, never quoted at length.
- Where exact public-domain wording could not be verified, the entry was deliberately
  written as a SUMMARY instead of risking a misquotation.

## Run it locally

No build step, no dependencies, no network requests. Either:

1. Open `index.html` directly in any modern browser, or
2. Serve the folder:

   ```bash
   cd poidh-advent-1572
   python3 -m http.server 8000
   # then open http://localhost:8000/
   ```

## Deploy it (GitHub Pages)

1. Create a public GitHub repository, e.g. `advent-commentary-2000`.
2. Copy `index.html`, `README.md` (and optionally `claim-text.md`) into the repo root
   and push to `main`.
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a
   branch → Branch: `main` / (root) → Save**.
4. Wait ~1 minute; the app will be live at
   `https://<your-username>.github.io/advent-commentary-2000/`.
5. Verify the URL loads, then paste it into `claim-text.md` (replacing the placeholder)
   and take the claim screenshot (see below).

Alternatives that also work with zero configuration: Netlify Drop, Vercel static,
Cloudflare Pages, or any static file host — the app is one self-contained HTML file.

## Claim screenshot

Open the deployed URL (or the local file), scroll to the hero + First Sunday section so
the title, candles, and a QUOTE/SUMMARY card are visible, and screenshot the viewport.
A second screenshot of the Year B/C tables or the timeline strengthens the claim.
Attach the screenshot(s) to the Poidh claim together with the text in `claim-text.md`.

## Sources

- *Lectionary for Mass* (*Ordo Lectionum Missae*, 1981); USCCB Daily Readings
  (bible.usccb.org) for appointed texts and psalm verses.
- Douay–Rheims Bible (public domain).
- Irenaeus, *Against Heresies*; Origen, *Homilies on Isaiah / Luke*, *Commentary on John*;
  Eusebius, *Proof of the Gospel*; Ambrose, *Exposition of Luke*; Chrysostom,
  *Homilies on Matthew / Romans* (NPNF 1/10–11); Jerome, *Commentary on Isaiah*
  (ACW 68), *Commentary on Matthew*, *Against Helvidius* (NPNF 2/6); Augustine,
  *Confessions*, *City of God*, *Expositions of the Psalms*, *Tractates on John*;
  Leo the Great, *Sermons* (NPNF 2/12); Gregory the Great, *Homilies on the Gospels*
  (PL 76); Bede, *Expositions of Luke / Mark*, *Commentary on the Catholic Epistles* (PL 92–93).
- Bernard of Clairvaux, *Sermons for Advent*, *Missus Est* homilies; Thomas Aquinas,
  *Catena Aurea*, commentaries on Isaiah/Romans/Matthew, *Summa Theologiae*.
- Raymond E. Brown, *The Birth of the Messiah* (1977; updated 1993); Joseph A. Fitzmyer,
  *Romans* (Anchor Bible 33, 1993), *Luke I–IX* (Anchor Bible 28, 1981);
  Benedict XVI, *Jesus of Nazareth: The Infancy Narratives* (2012);
  *New Jerome Biblical Commentary* (1990).

## License

MIT License. You are free to use, copy, modify and redistribute this app, including
commercially, with attribution. Scripture quotations are from the public-domain
Douay–Rheims translation; patristic quotations are from the public-domain translations
cited on each card. Summaries are original to this project. This is an educational
study aid, not an official liturgical book.

## Files

- `index.html` — the complete app (HTML/CSS/JS, self-contained, works offline).
- `README.md` — this file.
- `claim-text.md` — ready-to-paste Poidh claim text with a requirement-by-requirement map.
