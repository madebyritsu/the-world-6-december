# THE WORLD — Sunday 6 December 2026

[![make.fun](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/madebyritsu/the-world-6-december/rank.svg)](https://make.fun/bounty/news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/madebyritsu/the-world-6-december/reward.svg)](https://make.fun/bounty/news-image-20261206)

One image that sums up the world's news of **Sunday 6 December 2026** — a
single editorial front page, drawn scenes plus short factual labels in
English. [Sum up 6 December's world news in one image](https://make.fun/bounty/news-image-20261206)
on make.fun.

## The page

Thirteen scenes, all of them Sunday 6 December 2026, each carrying its own
day label, so no story is dated as a day it did not happen on.

- **Lead, Sun 6 Dec** — Russia strikes Ukraine on St. Nicholas Day (127
  drones overnight, 24 injured); the IDF kills Hamas military chief Nafez
  Sabih in Gaza City; Barrow leads Gambia's presidential count at 54.4%.
- **Sun 6 Dec** — Eisenkot's mandate to form a government ends at 23:59;
  Barrick halts the Reko Diq mine after the attack; a shark kills surfer
  Phillip Davies, 22, at Narooma; Bitcoin rebounds near $45,000;
  Wellington Phoenix go top of the A-League; India–Israel FTA talks open
  in Jerusalem; the MH370 search resumes; Meta bars 1.53M Australian
  teens; Congress sweeps Ladakh; Russia claims 417 drones downed.
- **Index** — Nineteen more stories from the same day, numbered 14–32,
  from Peru's regional runoffs to India's J&K statehood debate.
- **Timeline** — The day in UTC, five markers from 05:57 (417 drones
  downed) to 23:59 (Eisenkot deadline).
- **Date check** — Stories left out because they are not Sunday: the
  Hasan execution, the Reko Diq attack, the MI6 600K claim and the Hormuz
  tanker claim (all 5 Dec), and the Fujian tunnel fire (26 dead), the
  F-16 crash and the Papua toll (62) (all 4 Dec).

All thirteen scenes are drawn illustrations (no photographs, no borrowed
artwork); the type is set with Playfair Display and DejaVu Sans. The three
lead scenes are watercolour heroes; the ten smaller scenes are flat
mini-hero cards with an illustration banner above the text.

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to
`/output/entry.png`. It runs twice and writes identical bytes both times.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`entry.png` is a PNG, 1024 × 1024 pixels, under the 1 MiB gate cap.
