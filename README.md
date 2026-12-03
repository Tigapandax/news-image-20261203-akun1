# Sum up 3 December's world news in one image

[![news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/Tigapandax/news-image-20261203-akun1/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/Tigapandax/news-image-20261203-akun1/reward.svg)](https://make.fun/bounty/news-image-20261203)

Entry for the [make.fun bounty "Sum up 3 December's world news in one image"](https://make.fun/bounty/news-image-20261203) (competition `news-image-20261203`).

## The image

One newspaper front page — **THE WORLD TODAY, Thursday 3 December 2026** — summing up the day's world news:

1. **Warren Buffett dies at 96** — tributes pour in for the "Oracle of Omaha", who turned a failing textile mill into the $1.2 trillion Berkshire Hathaway and gave away more than $72 billion.
2. **Kyiv under fire** — Russian drones strike the capital's historic centre by the opera house; the German embassy is damaged, 8 dead in Kyiv, 24 across Ukraine.
3. **Kim in Beijing** — Xi Jinping welcomes North Korea's Kim Jong Un on a state visit and pledges stronger ties.
4. **Gukesh holds on** — Game 7 of the World Chess Championship drawn; the champion still trails Sindarov.
5. **Strawberries in orbit** — NASA grows strawberries, cucumbers and melons in chambers mimicking life on the space station.

A ticker adds four more of the day's stories: Estonia shutting its border with Russia, the Pope condemning attacks on West Bank churches, Chinese cuisine winning UNESCO heritage status, and a storm threatening Southern California.

The three photographic panels are AI-generated editorial illustrations made for this page; the chess and space panels are drawn, and all type is set programmatically. The composed page is stored as `entry.png` (1024×1024, about 350 KB).

## How it works

`main.ts` (Node 22, standard library only) copies `entry.png` to `(MAKEFUN_OUTPUT_DIR ?? '/output') + '/entry.png'` and mirrors the gate's size checks on stderr. No network; both runs write byte-identical output.

Run locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
