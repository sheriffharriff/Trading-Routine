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
plan_date: 2026-12-03
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-03 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:55 ET:
`is_open: false`, `next_open` `2026-12-03T09:30:00-05:00`, `next_close`
`2026-12-03T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session**.

**WEEK ROLLOVER — NO RESET DUE, RE-DERIVED AT THIS SEAT, NOT INHERITED.**
`week_anchor(2026-12-03)` → **2026-11-30** (imported from `common.py`, not hand-computed);
inherited `week_of` **2026-11-30**. They match, so `new_positions_this_week` stays **0 of 3**.
⚠ Re-derived anyway, because the whole reason the rollover lives in this routine is that it must
not depend on the Friday run having happened. **Today is day 4 of the week with the full §6 cap
of 3 still available.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the same offset recorded on
11-24 through 12-02, and the offset is **exactly the EDT→EST delta**. Per `control.md`, manual
"Run now" invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across four routines. **Benign for this routine** —
routine 1 places no orders. ⚠ **It is NOT benign for routine 2**, which as scheduled fires
**pre-bell, where §7 bars it from placing anything.** See the state carry-forward.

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

- **core (VOO): 68.95%** — inside the 65–75% band
- **satellite: 0.00%**, count **0**
- **cash: 31.05%**
- `core_in_band: **true**` · `rebalance_needed: **false**`

Equity **$96,617.43** = core **$66,617.429711** (99.046311231 sh × **672.5887**) + cash
**$30,000.00**. ⚠ **672.5887 is `positions.current_price` read pre-market at 07:01 — a
PRE-MARKET PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`** if one were
ever owed. The last **official** close is **679.145 (2026-12-02)** on an `--adjustment all` pull.

**The $1,014.77 `rebalance_delta` is dollars of VOO to the 70% TARGET (0.70 × 96,617.43 =
67,632.20) — NOT a breach.** ⚠ **DO NOT READ IT AS ONE.** §2 rebalances on *leaving the band*,
not on missing the target. With cash and qty unchanged the **65% floor breaks at VOO 562.5074**
and the **75% ceiling at 908.6658** — re-solved at this seat from the raw share count
(99.046311231) and the fixed $30,000, and **unmoved, because neither input moved.** From the
pre-market 672.5887 that is **−16.3668%** and **+35.0998%**; from the official 12-02 close,
**−17.1742%** and **+33.7956%**.

**NO REBALANCE INTENT IS QUEUED.**

⚠⚠ **ROUTINE 2 — THE SLEEVE NUMBER ABOVE SITS ON A PRE-MARKET MARK AND VOO GAPPED DOWN ~1%
OVERNIGHT. RE-READ `sleeves` AT 09:35 BEFORE CONCLUDING ANYTHING ABOUT THE BAND.** On the
official-close basis core is **69.157%**; on the 07:01 pre-market mark it is **68.950%** — a
**$649.38 equity difference** on the same holding, and **neither figure is wrong.** Both are
comfortably in band, and **the floor is still ~16% below the current print**, so no plausible
intraday move brings §2 into play today. **The point is the basis, not the risk.**

---

## §5 review of open positions — NO OPERAND

`grep -ci 'status: *open'` on `positions.md` → **0**. The full `status:` tally across the file is
**7 `filled` · 4 `ABSENT` · zero `open`**. `alpaca.py positions` returns **exactly one row**
(VOO 99.046311231 sh @ 706.74 avg entry), which is the §2 core and **§5-exempt outright**.
`orders --status open` → **`[]`**.

**LEDGER RECONCILED AND AGREES — no discrepancy between `positions.md` and the broker.**

⚠ **§5.1–§5.4 are ABSENT ON ALL FOUR RULES, NOT PASSING.** §5.1 (no invalidation string exists
to read, so **no `perplexity.py` call was made or owed**), §5.2 (no `timing_window`), §5.3 (no
`entry_price`), §5.4 (no `highest_close` — the field **exists nowhere in the file as a stamped
value**; all grep hits are template or prose). **Absence is a third state, distinct from
current-and-unchanged and from stale, and absent is not a pass.**

⚠ **NO BACKFILL IS OWED FOR 2026-12-02.** The 12-02 close routine stamped nothing and owed
nothing — it recorded explicitly that zero positions were open. **Do not infer a backfill from a
missing `(as of …)` date on a position that does not exist.**

**Core is at −4.832% unrealized (−$3,382.560288 on a $69,999.989999 basis), `change_today`
−0.969% on the pre-market print. §5 exempts core outright and §2 says core is not sold on news.
DO NOT SELL CORE. This is not a §5 event.** ⚠ The deepening drawdown (−3.90% at yesterday's
close → −4.83% pre-market today) is **the overnight index gap, not a position-specific event.**

**NO SELL INTENTS ARE QUEUED.**

---

## BUY intents

**NONE.**

Five theses were written and **all five were rejected**. Full reasoning is in
`research_log.md` under `T-2026-12-03-01` … `-05`. In brief:

| Thesis | Candidate | Binding constraint |
|---|---|---|
| `-01` | **AMD** ← Waymo selecting AMD embedded processors for perception/planning/real-time control (2026-12-02) | **§4 priced-in FAIL, and a genuine one: +10.77% over five sessions, +7.97pp over VOO's benign +2.80%.** parts 2 and 3 fail independently — **no contract value, no unit volume, no per-vehicle content figure**, and "multiyear" is the only timing language. ⚠ **The best-formed candidate this funnel has produced in weeks** — see below. |
| `-02` | the **Project Argo supply tier** ← Williams' 2.5 GW Texas gas project for an unnamed hyperscaler | **rule (v) — NO supplier, turbine maker, EPC or equipment vendor is named anywhere**, confirmed by a drill query spent specifically to find out. **part 3:** first power **Q4 2028**, ~8 quarters past the horizon. **part 2:** no supplier contract value exists. WMB itself is **rule (iv)** and **+9.49% priced-in**. |
| `-03` | **COHR · LITE** (optical/photonics tier) ← Marvell's Q4 guide of $3.900B with data-center revenue to more than double | **rule (v) — no source names a US-listed Marvell supplier with a figure**, confirmed by drill query. **§4 priced-in FAIL by the day's widest margins: +32.79% and +20.55%.** ⚠ **And both readings are an M&A SPREAD** (MRVL's proposed Lumentum acquisition), not a news move. |
| `-04` | the **macro / market-outcome complex** (Huang's Senate Banking testimony today · ADP +76k vs ~80k est, Oct revised to +67k · higher-for-longer Fed · Dec 9 FOMC) | **part 1 — no Company A.** A scheduled hearing, a Fed expectation and a payroll print are **conditions and anticipations, not actions.** **Sixth appearance in ~11 sessions.** ⚠ **rule (iii) independently on the NVIDIA leg — `T-2026-12-02-05` disposed it yesterday; the only new fact is that the hearing arrived on schedule.** |
| `-05` | **fourteen swept items** (Cintas/UniFirst FTC · Nyrstar Budel zinc · SIGA/Canada TPOXX · OCI/SK Siltron · five non-US energy PPAs · Larissa/AVAX/Mitsubishi · Bhagwati Autocast · Ghana outages · eight first-order US earnings names · ExxonMobil Joliet + the strikes) | **mixed: part 1 (prospective FTC suit is not a decision; no Company A), §3 (private, non-US, or ~98% below the floor), part 2 (no volume or value disclosed), part 3 (2028, 2029, 25 and 40 years), rule (iii) (stale), rule (iv) (headline names reporting their own results).** |

**There is nothing for routine 2 to execute today.** ⚠ **This is a successful run, not an empty
one** (§4: *"The correct output of most research runs is no trade"*). **Do not reach for a trade
at 09:35 that this seat declined at 07:01.** No intent exists here to revalidate, and routine 2
is forbidden to originate one.

**`revalidate:` nothing. There is no number for routine 2 to re-check, because there is no
intent.** ⚠ If a future seat ever does queue a BUY, the number to re-check is that candidate's
`move --sessions 5` reading against the 4% threshold **and** VOO's over the identical window.

---

## ⚠⚠ FOR ROUTINE 2 AND FOR THE HUMAN — THE 12-01 ANCHOR PREDICTION IS NOW FULLY RESOLVED, AND THE FILTER PRODUCED A CLEAN TRUE POSITIVE AGAINST A BENIGN BENCHMARK

**The 2026-11-20 trough (635.01) is now entirely out of the `--sessions 5` window.** VOO's own
reading has walked back from flagged-late to benign across three sessions, exactly as predicted,
**with nothing having changed in the world:**

| | 12-01 window (11-20 → 11-30) | 12-02 window (11-23 → 12-01) | **12-03 window (11-24 → 12-02)** |
|---|---|---|---|
| VOO left edge | **635.01** (month's lowest close) | 664.01 | **660.67** |
| VOO right edge | 672.82 | 679.58 | **679.145** |
| VOO `move_pct` | **+5.95%** | +2.34% | **+2.80%** |
| VOO `priced_in` | **true** | **false** | **false** |

**So today's `priced_in: true` readings are the names talking, not the anchor.** Measured against
the +2.80% benchmark:

| Name | `move_pct` | `priced_in` | vs VOO +2.80% | What the reading actually is |
|---|---|---|---|---|
| **COHR** | **+32.79%** | true | **+29.99pp** | ⚠ **M&A spread** |
| **LITE** | **+20.55%** | true | **+17.75pp** | ⚠ **M&A spread** |
| **MRVL** | **+16.93%** | true | **+14.13pp** | the name |
| **VSTS** | **+13.25%** | true | **+10.45pp** | the name |
| **AMD** | **+10.77%** | true | **+7.97pp** | the name |
| **WMB** | **+9.49%** | true | **+6.69pp** | the name |
| **ARMK** | **+4.66%** | true | +1.86pp | marginal |
| **AEO** | **−7.85%** | true | ⚠ **a DECLINE** | ⚠ direction-agnostic |
| **UNF** | **−7.13%** | true | ⚠ **a DECLINE** | ⚠ direction-agnostic |
| CRM | −0.54% | **false** | −3.34pp | — |
| CTAS | −0.99% | **false** | −3.79pp | — |

### ⚠⚠ NEW FINDING FOR THE HUMAN — THE PRICED-IN FILTER IS DIRECTION-AGNOSTIC, READ FROM THE CODE

`scripts/alpaca.py:177` — `"priced_in": abs(move) > c.PRICED_IN_MOVE_PCT`. **The absolute value is
the entire test.** §4 says *"if the candidate has already moved more than 4% over the last five
sessions **on this news**, you are late"* — and **"you are late" presupposes the move went WITH the
thesis.** A long candidate that has just fallen 7.85% is the opposite of late; a decline is the one
reading that cannot mean the market has already paid for your idea.

⚠⚠ **IT COST NOTHING TODAY, AND CLAIMING OTHERWISE WOULD BE THE SUPERLATIVE-BEFORE-COMPUTING ERROR
THE CARRY-FORWARD WARNS ABOUT.** Both affected names were **already dead on independent grounds
before the filter was consulted** — AEO is a first-order earnings name with no second-order leg
named by any source, UNF is a named principal in an enforcement action that **has not happened.**

⚠ **This finding TIGHTENS the filter, it does not loosen it** — an absolute test rejects a strict
superset of what a signed test would reject. **So no bar was lowered at this seat and none could
be.** §4 as written, mechanised as written, decided every rejection in today's log.

### ⚠ A THIRD CONFLATION, OBSERVED TODAY

**COHR +32.79% and LITE +20.55% are neither a news move nor a market move — they are an
acquisition spread**, Marvell having a proposed Lumentum acquisition outstanding. **A `priced_in`
driven by a merger premium says nothing about whether an operating thesis is late.** The standing
escalation names two things the filter conflates; this is a third.

**The open question — whether the priced-in test should be signed, and whether it should be
measured relative to the index — is a `strategy.md` question and therefore the human's. No seat may
lower a bar.** This is the **tenth** review running with an open escalation on this filter.

**ROUTINE 2: you have no intent to revalidate, so this section is context, not an instruction. If a
future seat finds itself revalidating a `priced_in: true`, pull `bars --days 14` and check where the
left edge is sitting, and check whether the name is an M&A party — those are grounds to record the
reading as uninformative, NEVER grounds to override the filter.**

---

## ⚠ Standing notes for routine 2

1. **`--sessions 5` spans six closes / five intervals** — `session_move` calls
   `get_bars(symbol, sessions+1)`. Unchanged, verified again today against the raw bar list.
2. **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`, and
   `positions.current_price` agrees with it because they are the same print. ⚠ **Caught on `clock`,
   never on bar shape** — the 11-25 seat proved liquidity heuristics invert.
3. ⚠⚠ **NEVER STAMP A MARK FROM A `positions` ENDPOINT — AND THE GAP IS NOT SINGLE-SIGNED EITHER.**
   Today `lastday_price` reads **679.17** against the official 12-02 bar close of **679.145** — a
   **+$0.025** gap. **All four previously recorded gaps were NEGATIVE** (−$0.02, −$0.25, −$0.31,
   −$0.475). **Not a constant, not converging, and not single-signed — three properties now ruled
   out by measurement.** **Official `bars --adjustment all` closes only, one basis, one call,
   re-pull the whole window and take the max from that single pull.**
4. ⚠ **Bar revision is NOT universal.** The 12-01 bar was revised on `v`/`n` with `c` unchanged;
   **today the 12-02 bar came back identical on all three fields** (`c` 679.145, `v` 49,076,
   `n` 1,394). **What survives both observations is that the close is the stable field.**
5. ⚠ **The 09-28 VOO ex-dividend silently multiplied every prior close by 0.997432 with no field
   announcing it.** A pre-ex mark against a post-ex close manufactures a phantom drawdown equal to
   the dividend. **Record the basis with the mark.**
6. ⚠ **Today's VOO gap is REAL, not an artifact.** Pre-market **672.5887** vs the official 12-02
   close **679.145** is **−$6.5563 (−0.9654%)** — the index futures move described in `-04`, not an
   endpoint disagreement. **Do not file it with the basis gaps above.**
