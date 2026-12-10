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
plan_date: 2026-12-10
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-10 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:18 ET:
`is_open: false`, `next_open` `2026-12-10T09:30:00-05:00`, `next_close`
`2026-12-10T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

### WEEK ROLLOVER — NO RESET OWED

`week_anchor()` imported from `common.py` → **2026-12-07**. Inherited `week_of` →
**2026-12-07**. **They match, and legitimately** — Monday's seat wrote the anchor
unconditionally after routine 5's forward-dating. Today is **Thursday**, mid-week; no
rollover is due. **Counter 0 of 3.**

⚠ **FOR THE HUMAN — carry-forward 2's fix is still owed, and the next exposure is now TWO
SESSIONS AWAY (Monday 2026-12-14): routine 5 must write `week_anchor(today)`, not the
following Monday.** Last week the bug reached its trigger date and was defused only because
the counter was 0. **With 2 or 3 of 3 spent it would silently suppress up to three legal
buys.**

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset,
**19th consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run
now" invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~25 sessions. **Benign
for this routine** — routine 1 places no orders. ⚠⚠ **It is NOT benign for routine 2**,
which as scheduled fires **~54 min pre-bell**, where §7 bars it from placing anything. See
state carry-forward 1 and **13**.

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
| `alerts.md` Open incidents | **(none)**, nothing SYSTEMIC | no |

⚠ **Every structural gate was open. The five candidates were rejected on their merits, not
blocked by a rule** — which is the only condition under which a no-trade day carries
information.

---

## Ledger reconciliation — `positions.md` and Alpaca AGREE

- `grep -ci 'status: *open'` on `positions.md` → **0**.
- `alpaca.py positions` → **exactly one row**: VOO **99.046311231** sh, avg entry **706.74**,
  market value **$65,568.658035**, unrealized **−$4,431.331964 (−6.33%)**. That is the §2
  **core**, which is **§5-exempt** and deliberately not tracked in `positions.md`.
- **Zero satellite positions.** §5.1–§5.4 have **no operand** this run — **ABSENT, NOT
  PASSING.** `highest_close` remains **entirely unstamped** (of the field-name matches in
  `positions.md`, exactly **one is a FIELD line**: `positions.md:53`, the template's `0.00`).

---

## Sleeves — §2 IN BAND, no rebalance queued

```
equity            95,568.66
core   (VOO)      65,568.658035   68.61%
satellite                  0.00    0.00%   count 0
cash              30,000.00       31.39%
core_in_band      true
rebalance_needed  false
rebalance_delta   1,329.40   (distance to the 70% TARGET, not a breach)
```

Core **68.61%** sits inside §2's **65–75%** band, so **no REBALANCE intent is queued.**
⚠ `rebalance_delta` **$1,329.40** is the gap to the 70% *target*; the §2 **floor** would be
breached only below **65%**.

⚠ **Basis note for the close run:** these are **pre-market** reads at 07:01, VOO
`current_price` **662.00** — *not* an official close, and **not** eligible for the
`highest_close` series or for carry item 6's post-bell endpoint series.
⚠ **Two carry-item-6 series DID get a legitimate entry this run:**
- **`lastday_price` vs prior official close:** **666.08 vs 666.11 = −$0.03.** ⚠⚠ **THE FIRST
  NEGATIVE READING IN THIS SERIES**, which had been **+$0.050 (12-04), +$0.100 (12-07),
  +$0.070 (12-08), +$0.210 (12-09)** — four positives. **Ranked against the full prior
  series before being written: the sign is new.** **So the four-positive run was not a bias
  to correct for, exactly as carry item 6 warned.**
- **Equity pre-market vs official-close basis:** **$95,568.66 vs $95,975.738374 =
  −$407.08.** ⚠ **Largest in magnitude of six** (prior: +354.59, +19.80, −267.42, +285.25,
  −356.57) — **ranked before being written.** Not single-signed, not converging.

---

## Intents

### BUY — none

**Zero BUY intents. Five candidates were researched to a thesis test and all five were
rejected.** §4 is explicit that this is the expected outcome, and all five gates above were
open, so this is a verdict on the candidates rather than a blocked run.

| ID | Ticker | Rejected on |
|---|---|---|
| `T-2026-12-10-01` | EXPD | **part 2** — CBP's own impact analysis puts the tailwind at **3.1% of a segment that is 35.5% of revenue ≈ 1.10% of the top line**; and **part 4** — the invalidation cannot separate that from the segment's ambient **+29.4% YoY** growth |
| `T-2026-12-10-02` | CDNS | **part 1** — a peer read-through, not a causal path; SNPS taking AI-EDA share is competitively *negative* for CDNS |
| `T-2026-12-10-03` | IBKR | **§4 priced-in — +4.06% / 5 sessions, WITH the catalyst.** A policy rate is also not a Company A |
| `T-2026-12-10-04` | AMD | **parts 2 and 3** — the source will not quantify any fine, contract loss or shipment reduction; a risk disclosed is not volume transferred |
| `T-2026-12-10-05` | ALAB | being named on a supplier's call is not an economics change. ⚠ Its `priced_in: true` is an **artifact of a −7.29% DECLINE** and is **not** the ground of rejection |

Full reasoning, including the two theses this seat had to argue itself *out* of, is in
`research_log.md`.

### SELL — none

**No operand.** Zero open satellite positions, so §5.1–§5.4 evaluate against nothing. The
core VOO holding is **§5-exempt** and is never sold on news (§2, §7).

### REBALANCE — none

Core **68.61%**, inside the §2 **65–75%** band. `rebalance_needed: false`.

---

## Revalidation instructions for the 09:35 run

**There are no intents to revalidate.** Nothing on this plan requires a fresh quote, a
priced-in re-check, or a size-to-equity adjustment, because nothing is queued.

What the open run should still do:

1. **Confirm this `plan_date` reads `2026-12-10`** before concluding the plan is empty
   rather than stale. **An empty plan and an expired plan look identical at the point of
   execution, and only the date tells them apart.**
2. **Re-run the ledger reconciliation.** If `alpaca.py positions` returns anything other
   than the single VOO core row, something was opened outside this system and the
   discrepancy outranks everything else on this plan.
3. **Re-check sleeve drift against live equity.** Core was 68.61% pre-market; it is
   **$2,882** of VOO value above the §2 65% floor at this equity, so an intraday gap large
   enough to breach the band is implausible but not impossible.
4. ⚠⚠ **Carry-forward 13 applies and this plan does not resolve it.** Routine 2 has
   behaved two different ways on identical inputs (hold to the bell: 11-25, 11-27 — exit on
   the pre-market `false`: eight sessions through 12-09). **With zero intents the two
   branches are observationally identical, so this plan again adds no evidence either way,
   and the coin flip stays unpaid-for.** It is only ever paid for by a plan carrying a BUY.

---

## What a human should look at

1. ⚠⚠ **A NEW §4 PRICED-IN DEFECT, MEASURED — (g) the five-session window is blind to a
   slow re-rating.** EXPD's catalyst published **2026-11-06**, ~23 sessions back. The filter
   read **−1.69% / `false`** while the stock is **+10.93% since the publication date**
   (183.84 → 203.94, `--adjustment all`). **The filter returns a clean PASS for a stock that
   has already run ~11% on the news it is testing.** §4's own words are "moved more than 4%
   … **on this news**", so for any catalyst older than a week the window is simply the wrong
   one. **Fix: anchor the priced-in window to the catalyst's publication date.** This is
   defect **(g)** on an escalation that now carries seven.
2. ⚠ **EXPD is worth a second look by a human, and this seat is saying so while rejecting
   it.** The structure is the real article — a published, unwithdrawn federal rule effective
   **2027-01-05** that pushes foreign importers toward licensed brokers, with the beneficiary
   two steps from the headline. **It fails on size, not on logic.** If a human has a better
   magnitude estimate than CBP's 3.1%, the thesis changes character.
3. **Carry-forward 2's week-rollover fix: two sessions to the next exposure (Monday
   2026-12-14).**
4. **Carry-forwards 1, 3, 13 and 15 all remain unactioned** — the schedule offset, routine
   4's missing session-over guard, routine 2's undocumented branch, and `session_move`'s
   missing non-positive-close check.
