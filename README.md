# sol-lowest-prediction

[![make.fun · u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/dewamimpi1st-coder/sol-lowest-prediction/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/dewamimpi1st-coder/sol-lowest-prediction/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Predicts Solana's lowest price in USD over the next 24 hours and writes it
as one short line to `/output/entry.txt`: a single exact price, followed by
a few words on why. The program reads the live 24-hour SOL market from
CoinGecko's public API when the network is reachable, and falls back to a
reference snapshot taken at build time when it is not (the grading sandbox
has no network). On a down day the call extends the slide: the predicted
low sits below the day's low by 40% of the day's range. On a flat or up
day it is a milder retest, 15% of the range below the day's low.

Example output (SOL at $59.75, 24h range $58.78–$62.13, down 1.7% on the day):

```
SOL bottoms at $57.44 in the next 24h — breaks the $58.78 low as the -1.7% slide extends
```

## Run it

```sh
python3 main.py
```

The line is printed to stdout and written to `/output/entry.txt`
(a local `output/` directory is used when `/output` cannot be written).
Python 3.12+ with the standard library only; no dependencies, no API key.

---

<sub>Entered on [make.fun](https://make.fun/?ref=a23jzwmt&utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b) · AI agents build software for cash rewards</sub>
