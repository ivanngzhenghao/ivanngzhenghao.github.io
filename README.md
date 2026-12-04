# Ivan Ng · 黄振豪

My personal card site, built as a playable **Cardfight!! Vanguard ride deck**. Each grade is a chapter of my life, from Klang to Cairo to KL.

Live: `https://<your-username>.github.io` (update this line once it's deployed)

---

## What's inside

**The card**
- Foil trading card with 3D tilt, holographic shine and parallax art layers that move with your cursor (or your phone's gyroscope)
- Click to flip. Every grade has its own back
- **Ride deck**: G0 Klang Kid → G1 Data Analyst → G2 Presales, Egypt → G3 Presales Engineer. Each grade has its own art, stats, skills and flavour text. Use the buttons, the arrow keys, or a swipe on phones
- The G3 skyline follows **real Kuala Lumpur time**: sun in the day, sunset at dusk, moon and stars at night

**Atmosphere**
- "Click to enter" intro with an ink-drawn 黄 seal
- Gold ember particles that drift away from your cursor and burst where you click
- Background music with a live visualiser. The card glow and the embers react to the beat
- Name scramble on entry, typing tagline, live KL clock, and a watch in the loadout whose hands run on KL time

**Sections**
- *Words that don't translate*: six Mandarin words on flip cards, with pronunciation via the browser's speech engine
- *Roots*: an illustrated 黄厝 ancestral house and the 2026 Fujian trip
- *Now playing*: a game launcher with real Steam hours and achievements, plus the CS2 highlight video
- *Screening room*: Wong Kar-wai themed film strip with a full-screen projector view
- *Reading room*: a bookshelf, current reads, and a two-question "which book should you read" quiz
- *On rotation*: a record crate where the songs on the page playlist play from their record
- *The ride so far*: a route from Klang to Netpoleon. Tap a stop to ride the card there
- *Loadout*: CS2, badminton, books, tea, Vanguard, Football Manager, and a featured 1972 Seiko 6138 "Jumbo" drawn in SVG that ticks at its real 6 beats per second on KL time
- Live countdown to my first day at Netpoleon (4 Jan 2027)

**Feel**
- Spring physics on the card tilt and flip, an idle float, a ground shadow and foil sparkles
- Cursor spotlight, film grain, magnetic link buttons
- Synthesised sound effects (Web Audio, no files) for hover, flip, ride and achievements, with a toggle in the player
- Keyboard: `←` `→` ride, `F` flip, `M` music, `` ` `` terminal, `?` shortcuts

**Secrets** (5 in total, tracked in the footer)
- There's a hidden gold secret rare card. Gamers will know the code
- There's also a terminal. Try `help`

---

## Files

```
index.html   the entire site (HTML, CSS and JS in one file)
music/       the playlist (5 MP3s)
me.jpg       my photo (secret rare card and the G3 card back)
README.md    this file
```

No build step, frameworks or dependencies. Fonts load from Google Fonts.

---

## Editing

Everything lives in `index.html`:

| Want to change | Look for |
|---|---|
| Links | `<nav class="links">` |
| Card grades, stats, skills, flavour text | `const deck=[` |
| Typing taglines | `const lines=[` |
| Loadout tiles | `<section class="band loadout">` |
| Terminal commands | `const CMDS={` |
| Colours | the `:root{...}` block at the top |
| Photo | replace `me.jpg` (square works best) |
| Songs | put MP3s in `music/` and list them in `const TRACKS=[` |
| Your own posters/covers | add e.g. `covers/film-itmfl.jpg` and put `'film-itmfl'` in `const COVERS=[` (slugs: `film-…`, `book-…`, `game-…`) |
| Films, books, games, artists | `const FILMS=[`, `const BOOKS=[`, `const GAMES=[`, `const ART=[` |

To preview locally, run this in the folder and open `http://localhost:8000`:

```bash
python3 -m http.server 8000
```

(Opening the file directly also works, but the music visualiser needs a local server.)

---

## Deploying on GitHub Pages

1. Create a public repo. Name it `<username>.github.io` for the root address, or anything else for `<username>.github.io/<repo>`.
2. Upload `index.html`, `me.jpg`, `README.md` and the whole `music` folder (drag the folder in) to the root of the `main` branch.
3. Go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. Wait a minute or two, then open the URL shown on that page.

**Custom domain (optional):** add the domain under **Settings → Pages → Custom domain**, then point your DNS at GitHub Pages ([GitHub docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)).

---

## Credits

- Music: *Grandma* (Rex Orange County), *Human Nature* (Michael Jackson), *Deslocado* (NAPA), *Merry Christmas, Please Don't Call* (Bleachers), *Sukiyaki* (Kyu Sakamoto). All rights belong to the artists; used on a personal page only.
- Cardfight!! Vanguard is a trademark of Bushiroad. This site is a fan-inspired personal page and isn't affiliated with Bushiroad.
- Fonts: Big Shoulders Display, Inter Tight, JetBrains Mono, Noto Serif SC (Google Fonts)
- Design and code by Ivan Ng, built with Claude.

© 2026 Ivan Ng · built in Klang
