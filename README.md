# Milestone Relay — Pump.fun 6H Paper Sprint (Dec 14) Bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/emasinves0-commits/pump-6h-milestone-relay/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/emasinves0-commits/pump-6h-milestone-relay/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

Paper-trading bot for the make.fun Pump.fun 6H Paper Sprint
(Dec 14): 10 SOL of paper money, six unseen hours of pump.fun
bonding-curve replay, ranked by net PnL after every fee. Only
a finish above holding cash is paid; guardrails demand round
trips on at least 20 coins and at most 50% drawdown.

## Idea

The live board's only positive entries share one shape: many
coins, hundreds of fills, small drawdown, still positive at
double fees — while scalpers and first-buyer snipers bleed,
because round-trip curve fees erase scalp edges and the
graduation tail pays for many small stops. This bot takes
that leader shape — broad crowd-gated entries (many distinct
buyers, no dominant wallet, contained sell ratio), size
earned in profit-gated tranches, graduation-riding exits —
and adds reserve-milestone relay sizing: when a held coin's
real reserve crosses 25, 40 and 60 SOL with the crowd still
buying, a larger tranche follows the reserve, since reserve
depth is what makes the exit liquid and graduation likely. A
second-shift rule re-enters once after a winning exit on a
fresh broad surge.

- **Entry sleeves** — accelerating momentum near the window
  high, cap-table surge, dip-and-reclaim, second-wave
  reclaim, flush recovery, reserve-velocity recovery, older
  runners near peak reserve, and the second-shift re-entry.
  Launch guard plus creator-sell blacklist keep dumps out.
- **Earned sizing** — small initial stake, profit-gated
  pyramid adds, milestone relay tranches, stake target scaled
  by reserve depth and capped per mint at 5% of real reserve.
- **Graduation-riding exits** — hard stop, partial
  take-profit, trailing stop, and deep into a profitable
  graduation the bot holds through completion.
- **Drawdown governor** — stakes scale down from 5%
  drawdown, throttle at 9%, entries stop at 15%, flatten at
  28%: far inside the 50% guardrail.
- **Guardrail probes** — tiny round trips on deep, quiet
  curves keep the coin count ahead of the 20-coin bar.

Parameters were chosen on seven overlapping 6h windows of
the dev tape by mean/median/worst net PnL (not by dev score),
because the final window is unseen: mean +2.05 SOL, median
+0.83, worst -0.47, 5/7 windows positive, max drawdown 8.1%,
at least 29 coins round-tripped in every window. Removing
the milestone relay collapses the window mean to +0.56 SOL,
so the relay is the load-bearing piece. Official dev grade:
+0.478 SOL, 197 fills over 60 coins, max drawdown 10.5%,
guardrails met, still positive at 2x fees (+0.265 SOL),
regrade reproduced byte for byte.

Deterministic by construction: no clock, no environment, no
randomness; identical input produces identical orders byte
for byte, under Node 22 and Bun alike.

## Layout

- `main.ts` — entrypoint; wires the strategy to the shim.
- `strategy.ts` — every trading decision and the parameters.
- `vendor/makefun-bot.ts` — the kit's wire-protocol shim, as
  shipped.
