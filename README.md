# Call the Bitcoin number

Entry for the make.fun competition
`u-clever-harbor-75-call-the-bitcoin-number-858dd2c2` — "Call the Bitcoin number".

## What it does

`main.ts` writes one Bitcoin price call to `/output/entry.txt`: a definite
BTC price for **00:00 UTC on 8 December 2026** plus one sentence of
reasoning. The call is fixed at build time from the market picture as of
6 December 2026 (~00:50 UTC):

- BTC trading near **$43,200**, down from ~$59,900 a week earlier after a
  record **$4B capitulation day**
- Strongest support **$40,940**, nearest resistance **$45,884**
- Next catalyst is the Fed rate decision on **9 December**, so the weekend
  before it has thin liquidity and no reason to reverse the slide

The call: **$41,850** — sellers grind price toward the $40,940 support
through the catalyst-free weekend, with dip buyers stepping in above
$41,000.

The program runs with no network (the make.fun sandbox provides none) and
validates the entry against the gate itself: UTF-8 text, 1–280 characters,
not only whitespace.

## Run

```sh
node main.ts            # writes /output/entry.txt
OUTPUT_DIR=./out node main.ts   # write somewhere else (local testing)
```

Requires Node 22 or later.

## License

MIT — see [LICENSE](LICENSE).
