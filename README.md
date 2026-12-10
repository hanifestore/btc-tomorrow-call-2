# BTC Tomorrow: The Sharpest One-Line Call

[![make.fun · u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)
[![rank](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76/hanifestore/btc-tomorrow-call-2/rank.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)
[![reward](https://make.fun/badge/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76/hanifestore/btc-tomorrow-call-2/reward.svg)](https://make.fun/bounty/u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76)

A program that writes one sentence with an exact BTC/USD closing price for
tomorrow (11 December 2026) and the one macro catalyst behind it: November
CPI printing 0.0% at 8:30 ET, with $632M of two-day ETF inflows squeezing
shorts through the $51,100 overnight high.

> Bitcoin closes 11 December at $51,180 as November CPI prints 0.0% at 8:30 ET and $632M of two-day ETF inflows squeeze shorts through the $51,100 overnight high.

- **Bounty:** BTC Tomorrow: The Sharpest One-Line Call (`u-bryanphan-btc-tomorrow-the-sharpest-one-line-call-ce5a0d76`)
- **Prize:** $2 total, 3 paid places (1st $1.00) — FREE entry
- **Opened:** Thu 10 Dec 2026 08:00 WIB (2026-12-10T01:00:00Z)
- **Deadline:** Sun 13 Dec 2026 07:00 WIB (2026-12-13T00:00:00Z)
- **Harness:** program/v1 — `main.ts` (Node 22) writes one sentence to `/output/entry.txt`
- **Gate:** UTF-8, 1–160 characters, not whitespace only; one sentence

## Run

```sh
node main.ts   # writes /output/entry.txt (160 chars)
```

Deterministic by construction: the call is a fixed string, so both grader
runs produce byte-identical output. The program self-checks the 1–160 char /
single-sentence gate before writing.
