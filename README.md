[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/xnightgarap-95jp/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/xnightgarap-95jp/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Launch Radar v2

An entry for [make.fun](https://make.fun/) — the token launch radar bounty
(token-radar-01). It ranks the protocols that record no token yet by what
their launch would be worth, and shows how to farm each one. This is a
rebuild of the first entry, which scored 51.46%: the old model was a TVL
table in disguise (Spearman 0.967 against a pure TVL ranking) and its
dashboard labelled twenty $50M-plus protocols "below the floor". Both are
fixed here.

## What it does

`main.ts` (Node 22, standard library only) reads the sealed DefiLlama
snapshot at `/input/snapshot.json` and writes to `/output`:

- `board.json` — 198 ranked rows: all 40 watchlist protocols plus 158 early
  ones below the $50M floor, each with an implied value and a 6-step farm plan.
- `data.js` — the same board for the dashboard, the fitted multiples, the
  held-out check, and the 15 largest protocols whose token already trades
  (listed apart, never ranked).
- `dashboard/` — the static page (sortable, filterable, detail view).
- `screenshots/` — board, detail and filtered views.
- `dossier.json` — built with `buildDossier` from `vendor/makefun-board.ts`.

## The value model — fitted at run time, no hand-set table

```
implied = TVL × category multiple × growth factor × age factor
multiple = median mcap/TVL of live protocols in the category (5+ peers),
           else the overall median (0.214 on this snapshot)
growth   = 1 + 0.30 × ln(1 + clamp(change_7d, -50, 500) / 100), clipped to [0.55, 2.00]
age      = 0.70 + 0.60 × min(ageDays, 1095) / 1095
```

The multiple is computed from the snapshot's live-token protocols every run:
a category median is trusted only with five or more live peers, otherwise the
overall median stands in, and no multiple leaves [0.05, 1.00]. Growth is a log
scale, so a protocol up 160% in seven days scores clearly above a flat one
without letting one wild print decide the board. The dashboard also shows, per
protocol, the share of peers in its category that already record a token —
display only, never ranked on.

What the live record can and cannot tell us: regressing log(market cap / TVL)
on growth and age over the 128 live protocols gives R² = 0.028, so neither
slope is fitted — both enter as the bounded terms above. Fitting on half the
live protocols and scoring the other half, both ways, the category-median rule
misses by ×5.92 and ×4.68 against ×5.11 and ×4.19 for the overall median: individual ratios run
about fivefold around any median, so the board ranks by the conditional median
and says so instead of pretending to predict a single protocol's ratio.

A protocol is a candidate when the snapshot records no token for it and it is
not a wrapped, staked or bridged product of a token that already trades.
Twenty candidates hold $50M or more of TVL yet are not on the watchlist — the
watchlist rule also excludes products of a protocol whose token trades, and the
snapshot does not name parents — so the board carries them as candidates but
labels them "not on watchlist", never "below the floor".

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <path-to-snapshot.json>
```

Then open `out/dashboard/index.html` in a browser (no network needed).
