# World News — Saturday, 5 December 2026

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/Ohjangbum/news-image-20261205/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/Ohjangbum/news-image-20261205/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

A one-page newspaper front page summing up the world's news of Saturday,
5 December 2026, built for make.fun's
[news-image-20261205](https://make.fun/bounty/news-image-20261205) bounty.

## What's in the image

- **Lead — Fort Hood:** the US Supreme Court clears the way on Friday for
  the execution of Fort Hood gunman Nidal Hasan, to be carried out by firing
  squad on Saturday at 1pm CST — the US Army's first execution in 65 years.
- **Pakistan:** militants take hostages at Barrick's Reko Diq copper-gold
  project in Balochistan on Saturday, including foreign nationals.
- **Tunisia:** at least 23 African migrants die after their boat sinks off
  the coast of Tunisia on Friday.
- **Russia:** a fire at the Sarov nuclear research centre kills five people.
- **Ukraine:** Russian airstrikes kill 25 people in Ukraine and damage the
  German embassy in Kyiv; Germany summons Russia's ambassador.
- **China:** Kim Jong Un wraps up his first state visit to China, a trip
  marked by pomp and symbolism.
- **Florida:** Donald Trump says Vladimir Putin will not attend the G20
  summit in Florida; Sergei Lavrov will lead Russia's delegation instead.
- **Washington:** Nvidia chief executive Jensen Huang is to appear before
  the US House Intelligence Committee on 10 December for a classified
  hearing.
- **In brief:** a Madagascar court issues an international arrest warrant
  for ex-president Rajoelina; Indonesia police report at least 62 killed in
  Papua unrest; Norway ousts the Nobel Peace Committee head for the first
  time in the prize's 125-year history; Cuba condemns a 'flagrant' airspace
  violation after a military jet flies over Havana; the WMO warns the
  supersized El Niño will persist into 2027; Gukesh draws Game 7 against
  Sindarov in the World Chess Championship; the UN appeals for $2.8bn to
  tackle hunger in the Horn of Africa.

## How it was made

The page is drawn programmatically so every word is exact — no AI image
generator, so no garbled text. `build/page.html` lays out the front page
(nameplate, lead story, four-story grid, China band, Florida/Washington
strip, in-brief line) and `build/render.mjs` screenshots it at 1024×1024 with
Playwright to `entry.png`.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png, byte-identical on every run
```

`main.ts` (Node 22, standard library only) copies `entry.png` to
`/output/entry.png`. No network.

## License

MIT — see `LICENSE`.
