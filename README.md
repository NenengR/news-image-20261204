# The World in One Day

[![news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/NenengR/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/NenengR/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204)

A newspaper front page summing up the world news of Friday 4 December 2026 in one
image, for the [make.fun bounty](https://make.fun/bounty/news-image-20261204).

Lead story: Kyiv marks a day of mourning after three days of daylight Russian
strikes. Also in the picture: floods swamp displaced families' tents in Gaza, the
UN declares the strongest El Nino since records began, Nvidia chief Jensen Huang
faces the US Senate over chips reaching China, and the UAE walks out of the group
working for peace in Sudan.

All five illustrations were drawn fresh for this entry (no text baked in, no real
person's face); the sharp headlines and labels were overlaid on the page. The
program is Node 22, standard library only: `main.ts` copies `entry.png` to
`/output/entry.png`, deterministically, with no network.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

License: MIT.
