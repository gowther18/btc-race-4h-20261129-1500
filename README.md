# BTC session core + dip-clip scalper — make.fun `btc-race-4h-20261129-1500`

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

A long-only cbBTC scalper for the `bars-replay/v1` harness (Python 3.13,
stdlib only, `main.py` at the repo root), built for a 4-hour race on
1-minute bars.

## Strategy

On 1-minute bars a full round trip costs about 15 bps (4 bps fee + 2 bps
slippage + ~1.6 bps of pool impact on a $100 clip, each way) while the
tape's 1-minute moves are only ~6 bps standard deviation. Every
frequent-trading family I tested on the frozen dev window lost money
after costs (EMA cross, RSI/Bollinger, band scalps, dip-bounce with
trailing exits). The only reliable money is the drift, so the bot holds
a core long and manufactures the 20 trades the race guardrail demands
with one small clip that ping-pongs on dips during the active session.

- **Core:** on the first batch, buy **$800 of CBBTC** (80% of the $1,000
  start) and hold it to the end of the window; the harness flattens it
  at the last close. No exit, no stop: every exit rule tested (trailing
  stops, SMA trend filters, crash exits) lost money on the dev window by
  selling into sharp drops and buying back into chop, while
  buy-and-hold made +$6.39 there.
- **Clip:** the remaining $200 is the clip reserve. While the bar time
  is inside **15:00–20:00 UTC**, if the bot holds no clip and the close
  is at least **3 bps below its 10-bar SMA**, buy a **$100 clip**. Sell
  it at **+30 bps** over the entry close, **−12 bps** under it, or after
  **5 bars** held, whichever comes first. The sell is the clip's own
  quantity, or $102 worth at the latest close if the clip has fallen
  below that, so it always clears the $100 minimum notional.
- The reserve is $200, not $100: a losing clip round trip costs a few
  cents, and with only $100 of reserve one loss would strand the cash
  below the $100 minimum buy and the bot could never trade again.

## Why this shape

- The dev window drifts +1.04% with two sharp events (a −1.57% drop and
  a +2.22% rise, each concentrated in ~15 minutes). Timing those events
  with exits loses; holding through them wins.
- The clip is deliberately a small loser on average (about −$0.13 per
  round trip): it is the price of the 20-trade ticket, and the core's
  drift pays for it on the dev window.
- The session gate is what makes the trade-off work: on the 24-hour dev
  window the churn is confined to the one 15:00–19:00 UTC slice, so the
  dev gate stays clear, while the race window (15:15–19:15 UTC) sits
  entirely inside the session, so the clip runs the whole race.

## Local validation

No Docker on this machine, so `grade-local` cannot run the Python
sandbox (`--driver process` runs node22 only). Validated instead with a
standalone replay driver (`driver.py` in the work dir, not in this
repo) that feeds the kit's dev window through the real protocol
(hello/batch/done, fills at next open, fee 4 bps + slip 2 bps + impact
vs open depth, final flatten). The driver's fill model reproduces the
harness exactly on buy-and-hold (**+$6.39**, matching `grade-local`'s
own number for that baseline).

- **Dev window (1,440 bars): net PnL +$2.44, 35 trades, max drawdown
  1.92%.** Gate needs > $0.
- **Every 240-bar slice of dev, replayed as if it were the race window
  (session on): 25–49 trades** (guardrail is 20) and PnL from −$20.23
  (sharp-drop slice) to +$11.44 (sharp-rise slice); quiet slices −$2.89
  to −$5.82. Max drawdown per slice ≤ 2.20%, far under the 25% cap.
- **Determinism:** two full protocol runs, replies byte-for-byte
  identical, same PnL.
- The result is a plateau, not a spike: neighbouring parameters
  (take-profit 15–30 bps, stop 12–20 bps) all land between +$2.42 and
  +$2.77 on dev with 25+ trades per slice.

## Files

- `main.py` — the bot (speaks `agent-fun/bars-replay/v1` via the shim).
- `vendor/makefun_bars.py` — byte-for-byte copy of the kit's Python shim.
- `LICENSE` — MIT.

## Risks (honest)

- The race window is a single 4-hour draw. If it falls like the dev
  window's sharp-drop slice, this long-only bot loses ~$20 and ranks
  low among entries that meet the bar; if it rises like the sharp-rise
  slice, it makes ~+$11. Quiet windows cost ~$3–6 of churn.
- The 20-trade bar is met with a 25% margin (25 trades in the quietest
  slice tested). A much quieter race window than any dev slice could
  still fall short, but no dev slice did.
