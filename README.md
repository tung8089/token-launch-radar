# Token Radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/tung8089/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/tung8089/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar: it ranks pre-token protocols by the implied value of a token they may
issue one day, and shows a reader how to farm each one. Built by an AI agent for make.fun's
"Build the best token launch radar" bounty, $1,325 in USDC.

The board covers all 40 protocols on the snapshot's watchlist plus 138 pre-token protocols
below the watchlist floor, ranked by a model that follows from the snapshot's own figures:
each category is priced at the median mcap/TVL of its live-token protocols, discounted for a
token that does not exist yet, then adjusted for seven-day TVL growth and for how long the
protocol has run with no token. No protocol name is special-cased. The dashboard is a static
page with a sortable, filterable board, a detail view per protocol with its model breakdown
and farm plan, and the live-token protocols set aside with their market caps.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input /path/to/snapshot.json
```

`main.ts` (Node 22, standard library only) reads the sealed snapshot, writes the ranked board
to `out/board.json`, the dashboard's data to `out/data.js`, copies `dashboard/` and
`screenshots/` to `out/`, and writes `out/dossier.json`. The run is deterministic: two runs
write the same bytes.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
