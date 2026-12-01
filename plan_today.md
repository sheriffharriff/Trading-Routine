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
plan_date: 2026-12-01
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-01 at 09:30 ET and closes at 16:00 ET** (`clock` 07:02:33 ET:
`is_open: false`, `next_open` `2026-12-01T09:30:00-05:00`, `next_close`
`2026-12-01T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session**;
routine 2 has a normal 09:35 slot.

**WEEK ROLLOVER — NO RESET DUE, RE-DERIVED AT THIS SEAT, NOT INHERITED.**
`week_anchor(2026-12-01)` → **2026-11-30** (imported from `common.py`, not hand-computed);
inherited `week_of` **2026-11-30**. They match, so `new_positions_this_week` stays **0 of 3**.
⚠ Re-derived anyway, because the whole reason the rollover lives in this routine is that it must
not depend on the Friday run having happened. **Today is day 2 of the week with the full §6 cap
of 3 still available.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

⚠ **This seat fired ~07:02 for an 08:00 slot (~58 min early)** — the same offset recorded on
11-24, 11-25, 11-26, 11-27 and 11-30. Per `control.md`, manual "Run now" invocations are
indistinguishable from scheduled ones in run logs, so this is **recorded, not diagnosed as a
schedule fault.** **Benign for this routine** — routine 1 places no orders; the only cost is that
the research window starts an hour earlier.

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
This is the thirteenth consecutive week in which the §6 cap is live and unspent. ⚠ **That is
not a cost and it is not a reason to spend it.**

---

## §2 sleeve check — IN BAND, NO REBALANCE

`alpaca.py sleeves` at 07:02 ET:

- **core (VOO): 69.09%** — inside the 65–75% band
- **satellite: 0.00%**, count **0**
- **cash: 30.91%**
- `core_in_band: **true**` · `rebalance_needed: **false**`

Equity **$97,067.23** = core **$67,067.228724** (99.046311231 sh × **677.13**) + cash
**$30,000.00**. ⚠ **677.13 is `positions.current_price` read pre-market at 07:02 — a PRE-MARKET
PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`** if one were ever owed.
The last **official** close is **672.82 (2026-11-30)**, on an `--adjustment all` pull.

**The $879.83 `rebalance_delta` is dollars of VOO to the 70% TARGET (0.70 × 97,067.23 =
67,947.06) — NOT a breach.** ⚠ **DO NOT READ IT AS ONE.** With cash and qty unchanged the **65%
floor breaks at VOO 562.5074** and the **75% ceiling at 908.6658** — unchanged from the 11-30
seats because neither input moved — which from 677.13 is **−16.9240%** and **+34.2089%**.

⚠ **Floor margin WIDENED again, computed not inherited:** −16.5202% at 673.825 (11-30 midday) →
**−16.9240%** at 677.13. The floor is a fixed VOO *price* while cash and qty are fixed, so as VOO
rises the gap **grows**. The 11-30 close seat corrected an inherited "tightened/shrinking" here;
**the direction was recomputed at this seat rather than carried over.**

**NO REBALANCE INTENT IS QUEUED.**

---

## §5 review of open positions — NO OPERAND

`grep -ci 'status: *open'` on `positions.md` → **0**. `alpaca.py positions` returns **exactly one
row** (VOO 99.046311231 sh @ 706.74 avg entry), which is the §2 core and **§5-exempt outright**.

**LEDGER RECONCILED AND AGREES — no discrepancy between `positions.md` and the broker.**

⚠ **§5.1–§5.4 are ABSENT ON ALL FOUR RULES, NOT PASSING.** §5.1 (no invalidation string exists to
read, so **no `perplexity.py` call was made or owed**), §5.2 (no `timing_window`), §5.3 (no
`entry_price`), §5.4 (no `highest_close`). **Absence is a third state, distinct from
current-and-unchanged and from stale, and absent is not a pass.** 90th absent session.

⚠ **NO BACKFILL IS OWED. Do not infer one from a missing `(as of …)` date on a position that does
not exist.**

**Core is at −4.1900% unrealized (−$2,932.761275 on a $69,999.989999 basis), `change_today`
+0.638%, intraday +$424.908675. §5 exempts core outright and §2 says core is not sold on news.
DO NOT SELL CORE. This is not a §5 event.**

**NO SELL INTENTS ARE QUEUED.**

---

## BUY intents

**NONE.**

Five theses were written and **all five were rejected**. Full reasoning is in
`research_log.md` under `T-2026-12-01-01` … `-05`. In brief:

| Thesis | Candidate | Binding constraint |
|---|---|---|
| `-01` | **BKR** ← Cheniere SPL Phase 1 FID (~6.5–7.0 mtpa) | **part 1 — the BKR turbine/compressor award was FIRST DISCLOSED 2026-07-09, 4½ months before the FID.** Parts 2 and 3 fail independently: **no contract value and no recognition period are sourceable.** |
| `-02` | **BE** / Bloom supply base ← SpaceX 4.3 GW Starbase | **part 1 — there is no transaction.** The "event" is a **TCEQ air-quality permit application filed 2026-11-13**; sources state no signed contract is established. BE is first-order and **+35.85% priced-in**. |
| `-03` | cobalt complex ← DRC export halt effective 11-30 | **part 2, inherited from `T-2026-11-24-04` and deliberately not re-litigated.** No §3-eligible US name has cobalt >10% of revenue. |
| `-04` | macro / government-action complex | **part 1 — no Company A.** Tariffs are **proposals not in force**; data prints are conditions; the TSMC leg is **negative-direction** in a long-only strategy. |
| `-05` | fourteen swept items | **mixed, modally part 2 magnitude.** Two items had the right shape (Verde/Lignetics, onsemi/Nidec) and died on **no disclosed figure**. |

**There is nothing for routine 2 to execute today.** ⚠ **This is a successful run, not an empty
one** (§4: *"The correct output of most research runs is no trade"*). **Do not reach for a trade
at 09:35 that this seat declined at 07:02.** No intent exists here to revalidate, and routine 2
is forbidden to originate one.

---

## ⚠⚠ FOR ROUTINE 2 AND FOR THE HUMAN — THE PRICED-IN FILTER IS CURRENTLY MEASURING A MARKET REBOUND

**This is the finding of the run.** `alpaca.py move --sessions 5` currently anchors its left edge
on the **2026-11-20 close, which is the lowest VOO close in a month.** VOO ran 671.26 (11-18) →
658.05 (11-19) → **635.01 (11-20)** on 250,937 shares, then rebounded to **672.82 (11-30)**.

⚠⚠ **MEASURED FROM THAT ANCHOR, VOO ITSELF READS `move_pct: 5.95, priced_in: true`. THE INDEX IS
FLAGGED AS LATE.** Every name inherits it:

| Name | `move_pct` | `priced_in` | vs VOO +5.95% |
|---|---|---|---|
| BKR | +6.75% | true | **+0.80pp** |
| LNG | +5.53% | true | −0.42pp |
| CQP | +5.67% | true | −0.28pp |
| KMI | +5.23% | true | −0.72pp |
| WMB | +5.18% | true | −0.77pp |
| OKE | +4.20% | true | −1.75pp |
| TRGP | +4.21% | true | −1.74pp |
| ET | +3.17% | **false** | −2.78pp |
| FTI | +3.73% | **false** | −2.22pp |

**Six of the seven rejected names moved LESS than the index and were still flagged late.** §4's
stated purpose is *"moved more than 4% over the last five sessions **on this news**"* — **the
filter has no benchmark leg, so it cannot separate a news move from a market move.**

**BKR is the sharpest case:** **47.76 on 11-10 → 47.855 on 11-30 = +0.20% over fourteen
sessions**, and **+0.79% on the FID day itself.** The +6.75% is entirely the rebound off its own
11-20 trough of 44.83. Meanwhile **LNG, the first-order name, moved +1.98% on the FID day** — the
headline name moved on its own news and the supplier did not, **which is the exact shape §4 hunts
for.**

⚠⚠ **AND IT COST NOTHING TODAY. BKR WAS ALREADY DEAD ON THREE INDEPENDENT THESIS TESTS BEFORE THE
FILTER MATTERED.** It is specifically **not** true that the filter lost a trade here, and saying
so would be the direction-word-before-computing error the carry-forward warns about. **The defect
is real, quantified, and currently harmless.**

⚠ **THE ANCHOR ROLLS OUT WITHIN A DAY OR TWO.** Once 11-20 leaves the window the left edge becomes
11-23 (664.01) and VOO's own reading falls to roughly **+1.33%**. **Most of that table will un-fire
on its own, with nothing having changed in the world.** ⚠ **ROUTINE 2: if you find yourself
revalidating a `priced_in: true` on anything, pull `bars --days 14` and check whether the left
edge is sitting on 11-20. Do NOT use that as grounds to override the filter — it is grounds to
record the reading as uninformative.**

⚠⚠ **NO RULE WAS BENT AT THIS SEAT. BKR WAS SKIPPED, AS THE SCRIPT INSTRUCTED.** Whether the
priced-in check should be measured **relative to the index** is a `strategy.md` question and
therefore **the human's to answer. No seat may lower a bar, and an agent must not rewrite the
filter it just lost a candidate to.**

---

## ⚠ Standing note for routine 2 — multi-session bar windows

Per the 11-30 close seat's carry-forward: **a partial bar is structurally identical to a settled
one — no flag, no marker**, and `positions.current_price` agrees with it because they are the same
print. **Always pull a multi-session window and sanity the newest bar's volume and print count
against the sessions above it.** 11-30 settled at **85,472 shares / 2,098 prints**, against
250,937 / 5,353 on 11-20 and 53,677 / 1,486 on the 11-27 half session. An unfinished bar reads at
roughly 30% of a full session's mean.

**`highest_close` basis rule, unchanged and still unexercised:** official `bars` closes only, **one
basis, one call**, never from `positions.current_price`, never from a bar pulled while
`is_open: true`. **Re-pull the whole window each run and take the max from that single pull** — the
09-28 VOO ex-dividend moved every prior close by **0.997432** with no field announcing it.
