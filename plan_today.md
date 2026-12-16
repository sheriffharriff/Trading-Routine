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
plan_date: 2026-12-16
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-16 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:10 ET:
`is_open: false`, `next_open` `2026-12-16T09:30:00-05:00`, `next_close`
`2026-12-16T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account,
`trading_blocked: false`.

### WEEK ROLLOVER — NO RESET OWED, AND THE MATCH IS THE BENIGN KIND

Monday of this ISO week (2026-W51) → **2026-12-14**. Inherited `week_of` → **2026-12-14**.
**They MATCH**, so no reset fires, and it matches **legitimately**: Monday's routine-1 seat
performed the reset, and today is **Wednesday 2026-12-16**, inside the ISO week whose Monday
is 2026-12-14. Counter stays **0 of 3**.

⚠ **The distinguishing test, stated so the next seat does not have to re-derive it:**
carry-2's bug produces a *matching* label too, by forward-dating it. The two cases are told
apart by checking that the computed anchor equals the stored label **and** that today falls
inside that ISO week. **Both hold. Nothing was suppressed.** ⚠⚠ **The routine-5 prompt fix is
still owed** — Friday's seat must write `week_anchor(today)`, not the following Monday, or
the bug re-arms (state carry-2). **This is the 16th unused week.**

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset, **35th
consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run now"
invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~30 sessions. **Benign
for this routine** — routine 1 places no orders. ⚠⚠ **It is NOT benign for routine 2**, which
as scheduled fires **~54 min pre-bell**, where §7 bars it from placing anything. See state
carry-forward 1 and **13**.

---

## Gates — all open, and nothing was bought anyway

| Gate | State | Blocks a buy? |
|---|---|---|
| `TRADING_ENABLED` | **true** | no |
| Circuit breaker (§6) | **INACTIVE**, `consecutive_closed_losses: 0` of 3, `halt_triggered_at: none` | no |
| `HALT_CLEARED_AT` | `none` — and **none is needed**, there is no halt to clear | no |
| Weekly cap (§6) | **0 of 3 used**, week of 2026-12-14 | no |
| Satellite deployment (§2) | **0.00%**, **$30,000.00 cash uncommitted** | no |
| `control.md` Notes | **(none)** | no |
| `alerts.md` Open incidents | **(none)**, nothing SYSTEMIC | no |

⚠ **Every structural gate was open. The five candidates were rejected on their merits, not
blocked by a rule** — which is the only condition under which a no-trade day carries
information.

---

## Ledger reconciliation — `positions.md` and Alpaca AGREE

Re-pulled at this seat, not inherited from `state.md`:

- `grep -ci 'status: *open' positions.md` → **0**
- `alpaca.py positions` → **one row**, `VOO` 99.046311231 sh @ 706.74 avg entry, the §2
  **core** sleeve, **§5-EXEMPT** and untracked in `positions.md` by design
- `alpaca.py orders --status open` → **`[]`**
- `alpaca.py orders --status all` → **1 order in the account's entire history**, the terminal
  2026-09-03 core buy. **Nothing in §7 limbo.**

**No discrepancy. No reconciliation work owed.** `highest_close:` **field** lines in
`positions.md`: **1** (`positions.md:53`, the template's `0.00`) — nothing has ever been
stamped, and with zero satellite positions there is **nothing to stamp and no backfill owed**
(state carry-6).

---

## Sleeves — §2 IN BAND, no rebalance

Two bases, both reported so neither is mistaken for the other:

| | Settled-close basis (632.88) | Broker pre-market read |
|---|---:|---:|
| Core `VOO` | $62,684.429452 (**67.6321%**) | $63,023.167836 (**67.75%**) |
| Satellite | $0.00 (**0.0000%**) | $0.00 (**0.00%**) |
| Cash | $30,000.00 (**32.3679%**) | $30,000.00 (**32.25%**) |
| **Equity** | **$92,684.429452** | **$93,023.17** |

`core_in_band: true`, `rebalance_needed: false`. The **$2,093.05** `rebalance_delta` is
distance to the 70% **target**, not a breach of the 65–75% **band**. **NO REBALANCE INTENT.**
⚠ `current_price` **636.30** is a **pre-market print** — not a close, and deliberately **not**
filed in carry-6's post-bell `current_price` series.

**Floor margin, both forms, identical to the cent (state carry-16):**
`core − (13/7)·cash` = $62,684.429452 − $55,714.285714 = **$6,970.143738**;
`(core − 0.65·equity)/0.35` = $2,439.550308 / 0.35 = **$6,970.143738**.
⚠ The naive `core − 0.65·equity` = **$2,439.55** understates it by **2.8571× = 1/0.35**, a
constant, not an artifact of today's numbers.
**65% floor at VOO 562.5074** — unchanged, it depends only on share count and the fixed
$30,000 cash — **−11.12% below yesterday's official close 632.88**. Ceiling at **908.6658**.

⚠⚠ **CORE IS PAST BOTH §5.3 AND §5.4 LEVELS AND §5 EXEMPTS IT. DO NOT SELL CORE.**
Re-derived at this seat from **one** `bars --adjustment all` pull covering the whole holding
window (72 sessions since the 2026-09-03 entry), **not read off a stored label** (carry-6's
rule): VOO's **highest close since entry is 716.29 (2026-10-06)**; yesterday's settled
**632.88** is **−11.6447%** from it and **−10.4508%** from the 706.74 entry against a −7% hard
stop. **Both rules that would fire on a satellite have fired on this holding; §2 and §5 both
exempt core explicitly — core is bought once, held permanently, and never sold on news.
NOTHING IS OWED AND NOTHING WAS DONE.** (State carry-17.)
⚠ **This is NOT a `highest_close` stamp** — computed for a §5-exempt position that
`positions.md` deliberately does not track. **No mark was written and none is owed.**
⚠ **632.88 is the LOWEST close of all 72 sessions since entry** (ranked against the full
series at this seat, not asserted). Expect the −10%-from-high figure daily while VOO closes
below **644.6610**.

---

## Intents

### BUY — none

**Five candidates researched, zero accepted.** Not one was blocked by a gate; every one died
on a §4 part or a §3 filter. Detail in `research_log.md` `T-2026-12-16-01` … `-05`.

The honest summary of the window: **it contained two events with genuine §4 shape and no
Company B to attach to either** — the second consecutive session in which that is the finding.

- **Oracle's ~$42B** of new OCI contracts with Google and Meta is a real, dated, disclosed
  deal attached to a reaffirmed **$90–95B** FY27 capex programme — and **two independently
  worded drills returned explicit nulls** on who supplies it. ⚠⚠ **Oracle's own release
  argues the other way: of ~$110B in deferred cash outlay, $45B is CUSTOMER-PROVIDED
  HARDWARE.** The largest hardware number in the document is hardware the *customers* bring.
  ⚠ **And the $42B is revenue INTO Oracle, not procurement out of it** (carry-10: check whose
  line the big number sits on before attempting part 2).
- **TSMC's $22.6B Brazos County campus** is the window's most seductive item and dies three
  times over: **no supplier named, no order value, and a reported 2031 production target —
  ~17 quarters against §4's two.**

The remaining items were first-order guidance (Pfizer, UnitedHealth), sub-floor or unlisted
names (MedPharm, LightPath, Power Leaves), FDA *guidance* rather than an approval, or the
standing macro/market-outcome object (November PPI, Williams, the 2s10s at 10 bp). One item —
**Nvidia's reported extension of GPU payment terms to Amazon and Meta** — had a real causal
chain to a large US company and **lands on the cash flow statement, not on a revenue or cost
line**, which is §4 part 1's whole point.

⚠ **Three of this run's six queries returned explicit nulls, and all three were worded to
make "none" an available answer.** Per state carry-10 that reads as **"the window held no §4
structure"**, NOT as "the sweeps need loosening."

### SELL — none

**Zero open satellite positions.** §5.1 through §5.4 have **no operand** — they are *absent*,
not *passing*. **No invalidation query was spent, because there is no thesis to invalidate;**
no sell call was made; **no per-position `sell_rule_status` was written, because Step 6's
instruction has nothing to iterate over** (state carry-12). **Core is §5-exempt** — see the
warning under Sleeves.

### REBALANCE — none

Core **67.6321%** on the settled basis (**67.75%** on the broker's pre-market mark), inside
the 65–75% band on either. See Sleeves above.

---

## Revalidation instructions for the 09:35 run

**Nothing to revalidate.** The plan carries zero BUY intents, so there is no number for the
open run to re-check and no gap that can invalidate anything.

⚠⚠ **FIFTEENTH CONSECUTIVE EMPTY INTENT SET — AND THAT IS WHY STATE CARRY-13 STAYS UNTESTED.**
Routine 2 behaves two different ways on identical pre-bell conditions (hold to the bell:
11-25, 11-27; skip: 11-30 → 12-15, now twelve). **With an empty intent set the two branches
are observationally identical**, so today cannot distinguish them either, and today is not
even weak evidence for the skip: the plan is **fresh** (the staleness gate passes), yet it
carries **zero BUY, zero SELL and no rebalance**, and core is established and in band — so
holding ~54 minutes to the bell would place **exactly the same nothing**. **The coin flip is
only ever paid for by a plan that carries a BUY**, and the loss is latent, not absent.

⚠ **Two things the open run CAN usefully record if it reaches the session:**
1. VOO's official close against **644.6610**. At or above it, the core −10%-from-high
   condition in state item 17 lapses; below it, it extends. **Core is §5-exempt either way —
   this is an observation, not an instruction to act.**
2. `lastday_price` against yesterday's settled **632.88** (today's pre-market read was
   **633.02**, **+$0.140** — already filed once for 2026-12-16 under carry-6, **do not
   double-count it**).

---
