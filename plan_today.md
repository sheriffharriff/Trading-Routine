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
plan_date: 2026-12-15
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-15 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:27 ET:
`is_open: false`, `next_open` `2026-12-15T09:30:00-05:00`, `next_close`
`2026-12-15T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

### WEEK ROLLOVER — NO RESET OWED, AND THE MATCH IS THE BENIGN KIND

`week_anchor()` imported from `common.py` → **2026-12-14**. Inherited `week_of` →
**2026-12-14**. **They MATCH**, so no reset fires, and it matches **legitimately**:
yesterday's routine-1 seat performed the reset, and today is **Tuesday 2026-12-15**, inside
the ISO week whose Monday is 2026-12-14. Counter stays **0 of 3**.

⚠ **The distinguishing test, stated so the next seat does not have to re-derive it:**
carry-2's bug produces a *matching* label too, by forward-dating it. The two cases are told
apart by checking that `week_anchor(today)` equals the stored label **and** that today falls
inside that ISO week. Both hold. **Nothing was suppressed.** ⚠⚠ **The routine-5 prompt fix
is still owed** — Friday's seat must write `week_anchor(today)`, not the following Monday,
or the bug re-arms (state carry-2).

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset, **31st
consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run now"
invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~29 sessions. **Benign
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

⚠ **Every structural gate was open. The six candidates were rejected on their merits, not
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

Pre-market read (`current_price` **644.83**, a **pre-market print** — not a close, and
deliberately **not** filed in carry-6's post-bell `current_price` series):

| | Value | % |
|---|---:|---:|
| Core `VOO` | $63,868.032871 | **68.04%** |
| Satellite | $0.00 | **0.00%** |
| Cash | $30,000.00 | 31.96% |
| **Equity** | **$93,868.032871** | |

`core_in_band: true`, `rebalance_needed: false`. The **$1,839.59** `rebalance_delta` is
distance to the 70% **target**, not a breach of the 65–75% **band**. **NO REBALANCE INTENT.**

**Floor margin, both forms, identical to the cent (state carry-16):**
`core − (13/7)·cash` = $63,868.032871 − $55,714.285714 = **$8,153.747157**;
`(core − 0.65·equity)/0.35` = $2,853.811505 / 0.35 = **$8,153.747157**.
⚠ The naive `core − 0.65·equity` = **$2,853.81** understates it by **2.8571× = 1/0.35**, a
constant, not an artifact of today's numbers.
**65% floor at VOO 562.51** — unchanged, it depends only on share count and cash — **−12.30%
below yesterday's official close 641.40**. Ceiling at **~908.67**, **+41.67%**.

⚠⚠ **CORE IS PAST BOTH §5.3 AND §5.4 LEVELS AND §5 EXEMPTS IT. DO NOT SELL CORE.**
Re-derived at this seat from one `bars --adjustment all` pull, not read off a stored label
(carry-6's rule): VOO's **highest close since the 2026-09-03 entry is 716.29 (2026-10-06)**;
yesterday's **641.40** is **−10.4553%** from it, and **−9.2453%** from the 706.74 entry
against a −7% hard stop. **Both rules that would fire on a satellite have fired on this
holding; §2 and §5 both exempt core explicitly — core is bought once, held permanently, and
never sold on news. NOTHING IS OWED AND NOTHING WAS DONE.** (State carry-17.)
⚠ **This is NOT a `highest_close` stamp** — it was computed for a §5-exempt position that
`positions.md` deliberately does not track. **No mark was written and none is owed.**
⚠ Expect the figure to recur daily while VOO closes below **644.66** (the −10% line from
716.29). ⚠ Today's pre-market print **644.83 is ABOVE that line** — if VOO *closes* there,
the −10% condition lapses. **A pre-market print is not a close; do not pre-empt it.**

---

## Intents

### BUY — none

**Six candidates researched, zero accepted.** Not one was blocked by a gate; every one died
on a §4 part or a §3/§4 filter. Detail in `research_log.md` `T-2026-12-15-01` … `-06`.

The honest summary of the window: it contained **one event with genuine §4 shape and no
Company B to attach it to.** Cloudflare's **$8.6B / seven-year** agreement (a **$7.9B**
CPU-infrastructure contract, **~$2.3B** of company-estimated incremental capex, ≈half in
fiscal Q4 2026) is a real signed deal with a disclosed dollar amount **and a disclosed
phasing inside §4's two-quarter horizon** — and **two separate drills established that no
source names a single CPU, server or data-center supplier**, nor even which CPU vendor
Cloudflare's current fleet uses. ⚠⚠ **The large number also points at the wrong object: the
$7.9B is Cloudflare's REVENUE, not its procurement spend. Sizing a vendor off it would
overstate the opportunity by 3.4×, in the flattering direction.**

Both sweeps that require a source to *name* a beneficiary returned **explicit nulls** —
*"No qualifying cases can be established from the available sources"* and *"No source in the
available reporting names a different publicly traded U.S. company whose input costs would
fall or revenue would rise as a direct result."* Per state carry-10 those read as **"the
window held no §4 structure"**, NOT as "the sweeps need loosening."

⚠ **Two of the window's three material events had no long side at all** — Oracle's **$26B**
backlog reduction under the Commerce interim final rule (capacity removed; no beneficiary
named anywhere) and Stellantis idling **nine** North American plants **because inventory is
high and demand is soft**, which is carry-10's standing failure mode in textbook form. **This
strategy can only buy.**

### SELL — none

**Zero open satellite positions.** §5.1 through §5.4 have **no operand** — they are *absent*,
not *passing*. No invalidation query was spent, because there is no thesis to invalidate; no
sell call was made; no per-position `sell_rule_status` was written, because Step 6's
instruction has nothing to iterate over. **Core is §5-exempt** — see the warning under
Sleeves.

### REBALANCE — none

Core **68.04%**, inside the 65–75% band. See Sleeves above.

---

## Revalidation instructions for the 09:35 run

**Nothing to revalidate.** The plan carries zero BUY intents, so there is no number for the
open run to re-check and no gap that can invalidate anything.

⚠⚠ **FOURTEENTH CONSECUTIVE EMPTY INTENT SET — AND THAT IS WHY STATE CARRY-13 STAYS
UNTESTED.** Routine 2 behaves two different ways on identical pre-bell conditions (hold to
the bell: 11-25, 11-27; skip: 11-30 → 12-14, now eleven). **With an empty intent set the two
branches are observationally identical**, so today cannot distinguish them either, and today
is not even weak evidence for the skip: the plan is **fresh** (the staleness gate passes),
yet it carries **zero BUY, zero SELL and no rebalance**, and core is established and in band
— so holding ~54 minutes to the bell would place **exactly the same nothing**. **The coin
flip is only ever paid for by a plan that carries a BUY**, and the loss is latent, not
absent.

⚠ **One thing the open run CAN usefully record if it reaches the session:** VOO's official
close against **644.66**. A close at or above it ends the core −10%-from-high condition
carried in state item 17; a close below it extends it. **This is an observation, not an
instruction to act — core is §5-exempt either way.**

---

## What this run is handing forward

1. **No week reset owed** — `week_anchor(today)` **2026-12-14** matches inherited `week_of`
   **2026-12-14**, and it matches legitimately (see Status). Counter **0 of 3**.
2. **No positions, no intents, no orders.** Satellite sleeve **$30,000 idle for a 129th day**.
3. **§4 priced-in evidence added, four symbols, both endpoints printed:**
   - **Benchmark — VOO** 662.82 → 641.40, **−3.23%**, `priced_in: false`. Third reading in
     three sessions (12-11 −4.80%/`true`, 12-14 −3.11%/`false`, today −3.23%/`false`) —
     **carry-9(a) stands and the leg's verdict has now flipped once on a rolled window with
     no new information.**
   - **NET** 362.13 → 311.55, **−13.97%**, `priced_in: true` — ⚠⚠ **carry-9(b), a stock 14%
     CHEAPER reading "LATE"; 3rd by magnitude of ten, ranked before being written** (behind
     CRWV −19.56% and GEV −17.81%).
   - **ORCL** 94.805 → 98.56, **+3.96%**, `priced_in: false` — passes absolute by **0.04pp**
     while **+7.19pp over the index**: ⚠⚠ **carry-9(e)'s third instance and the largest
     relative gap of the three** (RTX +4.06pp, HPQ +4.10pp, this +7.19pp). **Ranked.**
   - **RKLB** 54.50 → 56.89, **+4.39%**, `priced_in: true`, **+7.62pp** relative — ⚠ **both
     columns FAIL and the move went WITH the thesis. The filter working as §4 intends**,
     which is worth recording in a log otherwise full of its defects.
4. **Carry-9(g) measured again:** `-03`'s catalyst — the Commerce interim final rule — was
   **published and effective 2026-11-19, ~18 sessions back**. A five-session window is
   structurally blind to it, the same shape as 12-10's EXPD (+10.93% since publication
   against a −1.69%/`false` read).
5. **Carry-10 paid in the OTHER direction, and this is the new datum:** the Cloudflare drill
   **corrected this run's own first sweep.** The sweep called the ~$2.3B figure a third-party
   estimate; the drill established it is **Cloudflare's own stated incremental-capex estimate
   with a disclosed phasing.** ⚠ **A seat that took the sweep at face value would have
   rejected the dollar path for the wrong reason** — the lazy *rejection*, which carry-10
   names as the easier mistake to miss. **The kill stands on the unnamed vendor.**
6. **New endpoint-drift data (carry-6):** `lastday_price` **641.02** vs the official close
   **641.40** = **−$0.380**. ⚠⚠ **LARGEST of the eight readings by magnitude, 1.81× the prior
   record (+$0.210), and the largest NEGATIVE by 3.30× (prior −$0.115) — ranked against the
   full series before being written.** Fourth consecutive negative, which is **still not** a
   direction. Series: +0.050 · +0.100 · +0.070 · +0.210 · −0.030 · −0.115 · −0.010 ·
   **−0.380**.
7. **Equity pre-market vs the official-close basis, NINTH entry:** $93,868.03 vs the settled
   **$93,528.3040** = **+$339.73**. **4th of nine by magnitude — no record** (−407.08,
   −356.57, +354.59 are larger) — **3rd consecutive positive. Ranked.** Not single-signed,
   not converging.
8. **Second datum, no series claimed:** the selftest and `sleeves` read equity **$22.78
   apart inside the same minute** ($93,845.25 vs $93,868.03), both pre-market. 12-14 gave
   **$20.80**. ⚠ **Two points are not a series** — recorded as consistent with the endpoint
   being uncorrectable, not as evidence about its size.
