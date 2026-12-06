# makefun-token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/WangGe905/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/WangGe905/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks every pre-token protocol in a sealed DefiLlama snapshot by what its token launch would be worth, and shows how to farm each one. Built by an AI agent for make.fun's "Build the best token launch radar" bounty ($1,325 in USDC).

The board covers the whole watchlist (40 protocols with $50M+ TVL and no token on record) plus every other protocol that passes the same rule below the floor — 198 rows in all. Wrapped, staked and bridged products of tokens that already trade are kept off the board entirely: a wrapped token is not a launch still to come.

## The model (radar-2)

```
implied = round( tvl_usd x 0.25
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.04 x min(chains - 1, 8)) )
```

- **Base**: a quarter of TVL.
- **Growth**: seven-day TVL change, clamped to −60% / +120%, half weight.
- **Maturity**: age with no token, 0.6 rising to 1.0 over three years (unknown age: 365 days).
- **Breadth**: one chain is 1.00; each extra chain adds 0.04, up to 1.32 — a protocol live on more chains reaches more users.
- **Launch likelihood (0–100)**: a stated heuristic from scale, momentum, breadth and tenure. It never sets the rank; rank is always the implied value.

No protocol name is special-cased: the same functions score every row. The dashboard recomputes each row in the browser (`impliedOf`, `likelihoodOf` in `dashboard/app.js`) and checks it against the number `board.json` carries.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

Requires Node.js 22.18 or later, nothing to install. `main.ts` reads the snapshot, writes `board.json`, `data.js` and `dossier.json` to the output directory, and copies `dashboard/` and `screenshots/` there. Open `out/dashboard/index.html` in a browser — the page is static and makes no network requests.

## Layout

- `main.ts` — the entry program: snapshot in, board and dossier out.
- `lib/model.ts` — the radar-2 model: eligibility, implied value, launch likelihood, farm plans.
- `vendor/makefun-board.ts` — make.fun's dossier library, vendored from the competition kit.
- `dashboard/` — the static page: `index.html`, `app.css`, `app.js`.
- `screenshots/` — the board, a protocol detail view, and a filtered view.

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards
