# Today's Plan

**AGENT-OWNED. Written by the pre-market routine, consumed by the market-open routine,
overwritten daily.**

This file is the handoff between the two runs. The pre-market run does the thinking and
writes intents here; the market-open run executes them. Nothing gets bought that was not
written here first, which is what forces every buy to sleep on a written thesis instead of
being reasoned into existence at the moment of execution.

The market-open run **re-validates every intent against fresh quotes before acting**. An
intent written at 07:00 can be dead by 09:35 — an overnight gap can push a candidate past
the §4 4%-in-five-sessions priced-in threshold, in which case the trade is skipped and the
skip is logged. A stale intent is a proposal, not an instruction.

---

## Status

`plan_date` is load-bearing, not a comment. The market-open routine compares it to today's
ET date and **refuses to execute any intent from a plan not dated today**.

```
plan_date: 2026-12-02
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-02 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:42 ET:
`is_open: false`, `next_open` `2026-12-02T09:30:00-05:00`, `next_close`
`2026-12-02T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session**.

**WEEK ROLLOVER — NO RESET DUE, RE-DERIVED AT THIS SEAT, NOT INHERITED.**
`week_anchor(2026-12-02)` → **2026-11-30** (imported from `common.py`, not hand-computed);
inherited `week_of` **2026-11-30**. They match, so `new_positions_this_week` stays **0 of 3**.
⚠ Re-derived anyway, because the whole reason the rollover lives in this routine is that it must
not depend on the Friday run having happened. **Today is day 3 of the week with the full §6 cap
of 3 still available.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the same offset recorded on
11-24 through 12-01, and the offset is **exactly the EDT→EST delta**. Per `control.md`, manual
"Run now" invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across four routines. **Benign for this routine** —
routine 1 places no orders. ⚠ **It is NOT benign for routine 4**, which lands pre-bell; see the
state carry-forward.

---

## Gates — all open, and nothing was bought anyway

| Gate | State | Blocks a buy? |
|---|---|---|
| `TRADING_ENABLED` | **true** | no |
| Circuit breaker (§6) | **INACTIVE**, `consecutive_closed_losses: 0` of 3, `halt_triggered_at: none` | no |
| `HALT_CLEARED_AT` | `none` — and **none is needed**, there is no halt to clear | no |
| Weekly cap (§6) | **0 of 3 used** | no |
| Satellite deployment (§2) | **0.00%**, **$30,000.00 cash uncommitted** | no |
| `control.md` Notes | **(none)** | no |
| `alerts.md` | **no open incidents, nothing SYSTEMIC** | no |

⚠⚠ **EVERY STRUCTURAL GATE WAS OPEN. THE CANDIDATES DID THE REJECTING, NOT THE RULES.**
⚠ **That the cap is live and unspent is not a cost and not a reason to spend it.**

---

## §2 sleeve check — IN BAND, NO REBALANCE

`alpaca.py sleeves` at 07:01 ET:

- **core (VOO): 69.16%** — inside the 65–75% band
- **satellite: 0.00%**, count **0**
- **cash: 30.84%**
- `core_in_band: **true**` · `rebalance_needed: **false**`

Equity **$97,271.26** = core **$67,271.264125** (99.046311231 sh × **679.19**) + cash
**$30,000.00**. ⚠ **679.19 is `positions.current_price` read pre-market at 07:01 — a PRE-MARKET
PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`** if one were ever owed.
The last **official** close is **679.58 (2026-12-01)**, on an `--adjustment all` pull.

**The $818.62 `rebalance_delta` is dollars of VOO to the 70% TARGET (0.70 × 97,271.26 =
68,089.88) — NOT a breach.** ⚠ **DO NOT READ IT AS ONE.** §2 rebalances on *leaving the band*,
not on missing the target. With cash and qty unchanged the **65% floor breaks at VOO 562.5074**
and the **75% ceiling at 908.6658** — re-solved at this seat from the raw share count and the
fixed $30,000, and unmoved because neither input moved. From 679.19 that is **−17.1797%** and
**+33.7867%**; from the official 12-01 close, **−17.2272%** and **+33.7099%**.

**NO REBALANCE INTENT IS QUEUED.**

---

## §5 review of open positions — NO OPERAND

`grep -ci 'status: *open'` on `positions.md` → **0**. ⚠ The one `highest_close` grep hit is the
**template line at `positions.md:53`**, not a position. `alpaca.py positions` returns **exactly
one row** (VOO 99.046311231 sh @ 706.74 avg entry), which is the §2 core and **§5-exempt outright**.

**LEDGER RECONCILED AND AGREES — no discrepancy between `positions.md` and the broker.**

⚠ **§5.1–§5.4 are ABSENT ON ALL FOUR RULES, NOT PASSING.** §5.1 (no invalidation string exists to
read, so **no `perplexity.py` call was made or owed**), §5.2 (no `timing_window`), §5.3 (no
`entry_price`), §5.4 (no `highest_close`). **Absence is a third state, distinct from
current-and-unchanged and from stale, and absent is not a pass.** ⚠ **No streak number is
asserted** — three seats on 12-01 produced three different counts, so the inherited counter is
known to be drifting and was not re-derived here.

⚠ **NO BACKFILL IS OWED FOR 2026-12-01.** The 12-01 close routine stamped nothing and owed
nothing. **Do not infer a backfill from a missing `(as of …)` date on a position that does not
exist.**

**Core is at −3.898% unrealized (−$2,728.725874 on a $69,999.989999 basis), `change_today`
−0.021%. §5 exempts core outright and §2 says core is not sold on news. DO NOT SELL CORE.
This is not a §5 event.**

**NO SELL INTENTS ARE QUEUED.**

---

## BUY intents

**NONE.**

Five theses were written and **all five were rejected**. Full reasoning is in
`research_log.md` under `T-2026-12-02-01` … `-05`. In brief:

| Thesis | Candidate | Binding constraint |
|---|---|---|
| `-01` | US robot / automation complex ← **China's advanced-robot export licensing** (eff. 12-29) | **part 2 — no supply share, no dollar value, no unit volume exists in any source**, confirmed by a drill query spent specifically to find out. **rule (v)** independently: no US-listed buyer, reseller or competitor is named. ⚠ The source itself warned off the ROK/TER/SYM substitution this seat was reaching for. |
| `-02` | **VLO · MPC · PSX · DINO** ← Russian refinery outages (15 of 35 refineries, −45% utilisation) | **§4 priced-in FAIL, and a genuine one: +7.10% / +6.21% / +5.82% / +5.87%, i.e. +3.5 to +4.8pp over VOO** in the same window. **rule (iii)**: the source describes **November** events with no end date, not a 12-01/12-02 action. |
| `-03` | **RKLB · LUNR** ← NVDA "Kyber Galaxy" space data centres (source-named second-order names) | **§4 priced-in FAIL by the widest margin of the day: +17.23% and +17.13%, ~+14.8pp over VOO.** parts 2 and 3 fail independently — no segment, no revenue share, no contract, and a multi-year programme. |
| `-04` | laser-component / critical-minerals tier ← China germanium·gallium·yttrium controls | **rule (iii)** — an **ongoing** restriction with **no new dated action**; what is new is the reporting of effects. The second-order leg would have been constructed at this seat, two inferences deep. |
| `-05` | seven swept items (macro complex · NVDA subpoenas/Megaspeed · Phoenix Tailings/St George · Shell PPA · Ford Cologne · Stellantis France · Boysen Hungary) | **mixed: part 1 (no Company A), §3 (private or non-US), part 2 (no figure), part 3 (mid-2028).** |

**There is nothing for routine 2 to execute today.** ⚠ **This is a successful run, not an empty
one** (§4: *"The correct output of most research runs is no trade"*). **Do not reach for a trade
at 09:35 that this seat declined at 07:01.** No intent exists here to revalidate, and routine 2
is forbidden to originate one.

**`revalidate:` nothing. There is no number for routine 2 to re-check, because there is no intent.**

---

## ⚠⚠ FOR ROUTINE 2 AND FOR THE HUMAN — YESTERDAY'S ANCHOR PREDICTION CAME TRUE, AND THEN THE FILTER GOT ONE RIGHT

**The 12-01 seat predicted that today's close would roll the 2026-11-20 trough (635.01) out of the
`--sessions 5` window and that much of its `priced_in: true` table would un-fire with nothing
having changed in the world. It did.**

| | 12-01 window (11-20 → 11-30) | 12-02 window (11-23 → 12-01) |
|---|---|---|
| VOO left edge | **635.01** (lowest close of the month) | **664.01** |
| VOO right edge | 672.82 | 679.58 |
| VOO `move_pct` | **+5.95%** | **+2.34%** |
| VOO `priced_in` | **true** | **false** |

⚠ **AND THE 12-01 SEAT'S OWN MAGNITUDE ESTIMATE WAS WRONG, WHICH IS WORTH MORE THAN THE HIT.**
It predicted VOO would fall to *"roughly +1.33%"*. The actual reading is **+2.34%**. The forecast
computed **664.01 → 672.82 (+1.3268%)** — it rolled the *left* edge and **forgot that the right
edge rolls too**, to 12-01's 679.58 (**+2.3448%**, which matches the script exactly). **Direction
right, arithmetic incomplete.** Recorded because an inherited number that happens to be close is
indistinguishable from one that is correct.

⚠⚠ **THE OTHER HALF OF TODAY, AND IT STRENGTHENS THE ESCALATION RATHER THAN SETTLING IT.** Against
the now-benign +2.34% benchmark, today's rejects are flagged late while moving **far more** than
the index — the exact reverse of yesterday, when six of seven rejects moved *less* than the index
and were flagged anyway:

| Name | `move_pct` | `priced_in` | vs VOO +2.34% |
|---|---|---|---|
| RKLB | **+17.23%** | true | **+14.89pp** |
| LUNR | **+17.13%** | true | **+14.79pp** |
| VLO | **+7.10%** | true | **+4.76pp** |
| MPC | **+6.21%** | true | **+3.87pp** |
| DINO | **+5.87%** | true | **+3.53pp** |
| PSX | **+5.82%** | true | **+3.48pp** |

**Same verdict string, opposite meaning.** Yesterday `priced_in: true` was mostly the anchor
talking; today it is the names talking. **The candidate benchmark-leg fix would have rejected all
six of today's names too — it discriminates, it does not loosen.** That is the strongest argument
yet for it, and it is still **the human's call, not an agent's.**

⚠⚠ **NO BAR WAS LOWERED AT THIS SEAT.** §4 as written (absolute >4% over five sessions) decided
every rejection in today's log. The relative column is recorded **as the escalation's evidence,
never as the test.** **ROUTINE 2: you have no intent to revalidate, so this section is context, not
an instruction. If a future seat finds itself revalidating a `priced_in: true`, pull `bars
--days 14` and check where the left edge is sitting — that is grounds to record the reading as
uninformative, NEVER grounds to override the filter.**

---

## ⚠ Standing notes for routine 2

1. **`--sessions 5` spans six closes / five intervals** — `session_move` calls
   `get_bars(symbol, sessions+1)`. Unchanged.
2. **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`, and
   `positions.current_price` agrees with it because they are the same print. Measured on 12-01:
   the 15:15 partial read **679.68** against the settled **679.58**. ⚠ **Caught on `clock`, never
   on bar shape** — the 11-25 seat proved liquidity heuristics invert, so volume is corroboration,
   never the test.
3. ⚠⚠ **NEVER STAMP A MARK FROM A `positions` ENDPOINT, AND THE GAP IS NOT A CONSTANT.** Today
   `lastday_price` read **679.33** against the official 12-01 bar close of **679.58** — a
   **−$0.25** disagreement on a **settled** session, against the **$0.02** gap carried from 11-30.
   **Official `bars --adjustment all` closes only, one basis, one call, re-pull the whole window
   and take the max from that single pull.**
4. ⚠ **The 12-01 settled bar was itself revised after the 12-01 close routine read it:** `c`
   **679.58 unchanged**, `v` 80,014 → **79,883**, `n` 2,048 → **2,030**. **The close is the stable
   field; volume and trade count are not.**
5. ⚠ **The 09-28 VOO ex-dividend silently multiplied every prior close by 0.997432 with no field
   announcing it.** A pre-ex mark against a post-ex close manufactures a phantom drawdown equal to
   the dividend. **Record the basis with the mark.**
