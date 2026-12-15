# aebryts.github.io

The public AEBRYTS site: **Hero → 01 Releases → 02 About → 03 Press & Contact**.

## Files

- `index.html` — the whole site (styles and script are inline).
- `release-draft.html` — the 2026.12.01 announcement draft, kept as a record.
- `assets/overwritten-cover.jpg` — web copy of the «Overwritten» cover (1200 px), the hero sleeve and `og:image`.
- `assets/fallen-cover-1200.jpg` — web copy of the «Fallen» cover (1200 px, from `assets/fallen-cover.png`).
- `assets/ep01-still.jpg` — 1200×675 (16:9) still from the music drama EP.01, used in the `#drama` pair.
- `assets/ep02-still.jpg` — 1280×720 (16:9) frame from the EP.02 full-episode artwork, used in the `#drama` pair.
- `assets/logos/…` — the official marks. `*_Dark.svg` is the version for dark grounds
  (white mark, pink accent) and `*_Light.svg` the navy version for light grounds;
  `*_Trimmed.svg` is the same light vector with the viewBox cropped to the mark
  (`AEBRYTS_Horizontal`, `Frostlune`). The original PNG/SVG files are untouched and
  remain the files handed out on request.

## Standing decisions

- **Direct links only.** No DistroKid HyperFollow links on the page. Every release
  link plays immediately: YouTube (audio or MV), YouTube Music, Spotify, Amazon Music JP.
- **Press kit is request-only.** The page says
  “Press kit & high-res assets available upon request.” with the contact address.
  Do not add a downloadable zip or download buttons.
- **Two official marks only:** AEBRYTS horizontal and Frostlune. The retired
  AEBRYTS vertical (기본형) lockup and the pre-vector raster logos stay retired.
- Page order in `#releases`: the current single card, then the drama pair
  (`#drama`: EP.02 and EP.01 side by side), then the previous single, then the lyrics.

## When a release changes

Update the release card in `#releases` (title, date, links, facts), the hero cover,
the hero caption and the listen bar if the newest single changes, then move the
outgoing single into the `.mini-card` row and update `og:image`, `twitter:image`,
the JSON-LD `image` and `track` list. Add the streaming links under `.links`
(primary) and `.sub-links` (secondary).
