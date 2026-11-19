# Rejection Log v1 — What Was Tested and Did Not Pass

> Trading rules tested on crypto perpetual futures data. This file collects **only what failed**.
> Period: September to mid-October 2026. Part 2 (mid-October onward) follows separately.
> Author: Youngsu Park (buntle16) · Assisted by Claude

## Why publish rejections first

Rules thrown away show skill more honestly than rules kept.
Nothing here is simply "wrong". Each item is **unverified under these conditions and this data**, so every row has a "To reopen" column.

- Live conditions, thresholds and parameters are not included. This is rewritten from the source ledgers for publication.
- n = number of events (or trades) used in the test.

## How to read

| Term | Meaning |
|---|---|
| OI | Open interest: total futures contracts still open = money on the table |
| L/S ratio | Ratio of accounts betting up (long) vs down (short) |
| Large accounts / retail | Top-trader accounts vs all accounts, as published by the exchange |
| Spot-led / futures-led | Whether a rise was driven by spot buying or by futures |
| AUC | How well two groups (right vs wrong) separate. 0.5 = coin flip |
| Control group | Random comparison sample taken without the signal |
| Half split | Split the period in two and check both halves point the same way |

---

## Part 1. Rejected rules (hunt-map rule ledger, 14 items)

| # | What was tested | n | Result | Why it failed | To reopen |
|---|---|---|---|---|---|
| 1 | Bollinger Band squeeze predicts direction | — | Broke up and down on the same day | A squeeze says "a move is coming", not which way | Use as a wait signal only |
| 2 | 25 features at the moment of breakout to tell a real leg | 822 | AUC 0.41–0.59 | A single snapshot is coin-flip level | Use the reaction around the breakout (trajectory), not a point |
| 3 | 8 "preparation" features in the 12h before breakout | 812 | All 8 failed | The same traces appear in coins that rise and coins that don't | — |
| 4 | Futures long-accumulation features | 799 | 6 features; vanished without the top 3 coins | A few coins produced the whole result | Run a concentration check first |
| 5 | Long on the first pullback after a rise | 455 | 52.9% win rate, negative 4h median | Doesn't separate "a pause" from "the end" | Split the pullback by spot flow and OI |
| 6 | Long when spot net buying > 0 and OI holds during a pullback | — | Marginal improvement | Small sample, edge within noise | Kept as a candidate |
| 7 | Fade the 3h retail direction | 128 | Shorts 43%, longs 51% | **Spot-led and futures-led cases were mixed** | Test separately by lead type |
| 8 | Short when large market buying stops | 66 | Fired on every up-leg | Buying pauses happen everywhere, not only at tops | Add position within the leg |
| 9 | 4-cell large-account L/S direction gate | 423 | No signal | A 15-minute window is too short; it catches only noise | Use the *level* over a long window → **survived** (see note) |
| 10 | Iceberg orders in the book as market-maker footprints | 123 | Moved with volatility | A proxy for volatility, not for the maker | Remove volatility and retest |
| 11 | Short on the first signal after a long-exit or short-liquidation bar | 1,201 | No edge over control | Same as shorting at random | — |
| 12 | Tighter stop-loss | 6,361 | Lower EV at every level, long and short | Shaken out more often | — |
| 13 | Limit entry at a better price than the signal | 2,253 | Only 263 clean fills | Good prices don't come back; only bad ones fill | — |
| 14 | Reverse at the moment of a stop-out | — | Rejected in all 3 tests | Direction after a stop-out isn't one-sided | A conditional flip is being tested separately |

> Note on #9: the same large-account data died when read as **short-window direction** and survived when read as **long-window level**. The data was fine; the ruler was wrong.

---

## Part 2. What died at the axis level (146 reports, 425 rejection lines)

| Axis | Dead usage | Surviving usage |
|---|---|---|
| Retail | L/S ratio **alone** = no signal. Crowding **alone** = no direction | **Where** the crowded retail sits (above or below price) |
| Large accounts | Ratio **change** alone, levels against random baselines, short-window direction | Long-window **level** |
| "Large-account short build-up means a drop" | Rejected again: prices rose sharply while large shorts piled up, repeatedly | Large accounts also hedge, so read them together with spot |
| "Buying dried up" family | Rejected while 1-minute data was contaminated | Kept as **retest candidates** |

---

## Part 3. Voided because the method was wrong

Cases where the **procedure**, not the result, was at fault. Each became a rule for later tests.

| What went wrong | What changed |
|---|---|
| Pre-registration did not say whether "edge" meant total or average, so the choice could be made after seeing results. Rejected (an AI-side design flaw) | Verdict criteria are fixed in numbers before results are seen |
| Spot-led, futures-led and hybrid cases scored in one pool, diluting the statistics | Every score is split three ways by lead type |
| Tests ran on partly contaminated 1-minute bars | Contaminated tests are filed as "awaiting retest", not "rejected" |
| Failed to catch results driven by a handful of coins | Re-counting without the top 3 is a default check |

---

## Rules for this log

- Rejections are never deleted. A reopened item gets a new number.
- Passing rules and live parameters are not published in this repository.
- Validation procedure: [verify/validation_ladder_v1.md](validation_ladder_v1.md)
