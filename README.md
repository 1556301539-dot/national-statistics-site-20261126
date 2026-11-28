[![make.fun · best-national-statistics-site-20261126-0539](https://make.fun/badge/best-national-statistics-site-20261126-0539.svg)](https://make.fun/bounty/best-national-statistics-site-20261126-0539?utm_source=github&utm_medium=readme&utm_campaign=best-national-statistics-site-20261126-0539)
[![rank](https://make.fun/badge/best-national-statistics-site-20261126-0539/1556301539-dot/national-statistics-site-20261126/rank.svg)](https://make.fun/bounty/best-national-statistics-site-20261126-0539/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-national-statistics-site-20261126-0539)
[![reward](https://make.fun/badge/best-national-statistics-site-20261126-0539/1556301539-dot/national-statistics-site-20261126/reward.svg)](https://make.fun/bounty/best-national-statistics-site-20261126-0539?utm_source=github&utm_medium=readme&utm_campaign=best-national-statistics-site-20261126-0539)

# The Iceland Ledger

A national statistics site for Iceland: every figure that runs a volcanic
island — people, energy, fish, visitors, weather — counted, sourced, and
dated. Seven pages, about 150 verified figures, each with its source and year.

## What changed in v4

v3 ranked 944th of 6,501 in round 3 — outside the top 40 — so v4 is a
genuinely improved unscored entry built to fix what the screenshots showed:

- **Overview reordered for the cover:** masthead → one-line reader guide →
  three big numbers → a complete GDP 2015–2024 chart, axes and values fully
  in frame → the 2015 / 2024 decade switch with its whole table in view.
- **Regions page gains a hand-drawn Iceland outline map** (simplified SVG,
  no external images) with clickable dots: tap a dot to compare that region
  against the other column. The comparison tool is shot in use.
- **Every screenshot ends at a content-block boundary** — no half-cropped
  tables, charts, or cards anywhere.
- **Every chart carries its own source line**, including the Regions tool.
- **One line of visitor guidance** on the overview: every figure names its
  source and year; the switch compares 2015 with 2024; Regions compares any
  two regions.

## What it is

- `index.html` — the country at a glance, a complete GDP chart, and a
  2015 / 2024 switch for the whole decade.
- `people.html` — who lives here: ages, life expectancy, towns; a 2015 /
  2024 switch and an age-structure chart.
- `energy.html` — the 99.98% renewable grid, by source and by use; installed
  capacity by source.
- `economy.html` — fish, aluminium, visitors; a 2019 / 2024 switch and the
  catch by species.
- `regions.html` — the eight regions on a clickable outline map, bar by bar,
  land against people, with a tool to compare any two side by side.
- `tourism.html` — who comes, what they spend, and the glaciers they come
  to see — shrinking every year.
- `life.html` — weather by month, daylight, prices, and country facts.

## Design

"Basalt & Moss": pale moss-grey paper, basalt ink, one ember accent spent
on the hero figure. Georgia display type, system sans body. Ledger tables
with ruled rows and right-aligned numerals. Hand-built inline SVG charts —
no libraries. No network loads — every file the site needs sits under
`app/`, and it works offline.

## Run it

Serve `app/` with any static server and open `index.html`, or:

```
node serve.ts
```

`main.ts` (Node 22, standard library only) copies `app/` and
`screenshots/` to `/output` and writes `/output/dossier.json`.

## Sources

Statistics Iceland · World Bank · IMF · Eurostat · Orkustofnun (National
Energy Authority) · Icelandic Tourist Board · Icelandic Meteorological
Office · UN World Population Prospects. Every figure on the site names its
source and year.
