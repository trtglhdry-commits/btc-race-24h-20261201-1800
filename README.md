[![btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/trtglhdry-commits/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/trtglhdry-commits/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800)

# Dip-ladder cbBTC bot — btc-race-24h-20261201-1800

A Node 22 (stdlib only) bot for the make.fun 24-hour BTC race. It trades
Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars from the
Orca Whirlpool, starting with $1,000 of paper money.

## Strategy

cbBTC mean-reverts on the 1-minute scale, so the bot buys the dip in small
fixed clips and sells each clip on the recovery:

- **Buy:** a $100 clip when the latest close is at least **40 bps below the
  peak close of the last 90 bars**, at most 10 clips open, no new buys after
  bar 1200.
- **Sell:** each clip is sold once the close is **500 bps above that clip's
  own fill price** (lots tracked FIFO from the fills the harness reports).
- **No stop-loss:** a clip that never recovers is flattened at the end of the
  window like everything else.
- One order per bar at most, `max_slippage_bps` 300, deterministic: no clock,
  no environment, no randomness — two runs on the same data answer byte for
  byte identically.

Parameters were swept one at a time on this edition's dev window (dip
30/40/50/60 bps, sell target 150–700 bps, peak window 20–120 bars).
Neighbouring settings all land between +$28 and +$40, so the chosen point
sits on a broad plateau rather than a knife edge.

## Grade-local (dev window, 1,440 bars)

```
net PnL   39.601932 USDC  (return 3.96%)
trading   30 trades, win rate 0.50, max drawdown 1.85%, exposure 0.89,
          sharpe 0.0399, 0 rejected
fees      1.616173 USDC; at 2x fees net PnL 37.971435 USDC
guardrails met (trades ok, symbols ok, drawdown ok)
L1 regrade reproduced byte for byte (deterministic)
action_log_sha256 f2c98f439bd0701c7dfde019b074aca08592a4543596a7391c6b23a9a6541745
```

For comparison, buy-and-hold on the same dev window makes about +$28: the
ladder beats it by recycling the clips instead of holding one position.

## Layout

- `main.ts` — the bot (entrypoint, run with `node /bot/main.ts`)
- `vendor/makefun-bars.ts` — the kit's `agent-fun/bars-replay/v1` shim,
  copied byte for byte from the kit
- `LICENSE` — MIT
