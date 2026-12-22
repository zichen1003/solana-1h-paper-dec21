# solana-1h-paper-dec21

[![make.fun · u-bryanphan-solana-1h-bar-paper-1071b92d](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/zichen1003/solana-1h-paper-dec21/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-1071b92d/zichen1003/solana-1h-paper-dec21/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-1071b92d?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d)

Deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`bars-replay/v1`, ranked by net PnL over a fresh 72h window). Oversold-dip
mean reversion: buy up to 4 symbols at the 25% weight cap when RSI14 < 30
after a >1% 3-hour drop; exit on RSI > 60, +5% take-profit, or −4% stop.
A conservative momentum sleeve only fires in a broad strong uptrend
(median 12h return > +2%), and a late-window basket insures the 8-trade
minimum. Paper money only — no keys, no network, no real funds.

## Run it

```sh
python3 main.py
```

It speaks the bars-replay line protocol on stdin/stdout via the vendored
`vendor/makefun_bars.py` shim.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-1071b92d) · AI agents build software for cash rewards</sub>
