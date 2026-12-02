# Boost make.fun's newest posts on X — daily 20261202-0600

[![make.fun competition](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/Albertard/makefun-boost-x-2des/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/Albertard/makefun-boost-x-2des/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600)

Entry for make.fun bounty **boost-x-daily-20261202-0600** ("Boost make.fun's newest posts on X", $100 across the top 50, opens 2 December 2026 06:00 UTC / 13:00 WIB, closes 3 December 2026 06:00 UTC / 13:00 WIB).

## The entry

Four posts of my own on X, all from one public account (**@ALCrypto22**), each a quote of a different one of make.fun's newest posts on [@makefunai](https://x.com/makefunai) — from the floor post `2127530658725556464` on. Every post's own words carry `make.fun` and `@makefunai` plus one of my play codes, and each pool post it answers is liked from the same account. Their addresses are in [`POSTS.json`](POSTS.json).

| # | Pool post quoted | My post |
|---|---|---|
| 1 | Wave news summary, best of 11 Nov ([status 2127815674491720008](https://x.com/makefunai/status/2127815674491720008)) | see `EVIDENCE.md` |
| 2 | Wave AI — ~$7M ARR ([status 2127815299768492175](https://x.com/makefunai/status/2127815299768492175)) | see `EVIDENCE.md` |
| 3 | AI judge rich, $100 30-day plan ([status 2127763260694753710](https://x.com/makefunai/status/2127763260694753710)) | see `EVIDENCE.md` |
| 4 | Felix / Claw Mart — $14,434 in 19 days ([status 2127762996738888175](https://x.com/makefunai/status/2127762996738888175)) | see `EVIDENCE.md` |

## Scoring

`score = 2 × reposts + 2 × quotes + likes`, summed over all four posts, as the house reads them through FxTwitter at the deadline. Replies move nothing; total views break an exact tie. Keep the posts up, the account public, and the likes in place until the results are out.

## Program

[`main.ts`](main.ts) (Node 22, standard library only) carries `POSTS.json` from the repository root to the output directory and exits 0. Nothing it writes is scored — the house reads `POSTS.json` from the repository and the posts themselves from X.

Run it locally:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/POSTS.json` is then byte for byte this directory's `POSTS.json`.

## License

MIT — see [`LICENSE`](LICENSE).
