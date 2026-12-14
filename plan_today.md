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
plan_date: 2026-12-14
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-14 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:27 ET:
`is_open: false`, `next_open` `2026-12-14T09:30:00-05:00`, `next_close`
`2026-12-14T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

### WEEK ROLLOVER — RESET OWED AND PERFORMED, AND CARRY-2's DEVIATION IS WHY

`week_anchor()` imported from `common.py` → **2026-12-14**. Inherited `week_of` →
**2026-12-07**. **They DISAGREE, so the §6 weekly reset fires today**, and this seat wrote
`week_of: 2026-12-14`, `new_positions_this_week: 0`.

⚠⚠ **THE VALUE CHANGE IS IN THE LABEL ONLY — the counter was 0 → 0, because the 14th
consecutive week expired unused.** Harmless here. **But record what actually happened:
carry-forward 2 predicted that an unfixed routine-5 prompt would forward-date `week_of` to
2026-12-14 on Friday and thereby make today's comparison match, disarming the one reset
that exists for today. The 12-11 r5 seat deviated from the prompt on purpose and wrote
`week_anchor(2026-12-11)` → 2026-12-07 instead. THE RESET FIRED TODAY BECAUSE OF THAT
DEVIATION.** This is the first run in which the deviation has been observably load-bearing
rather than a value no-op. ⚠ **The prompt fix is still owed** — a routine-5 seat that
follows the text literally re-arms the bug, and the next time the counter is at 2 or 3 of 3
it silently suppresses up to three legal buys.

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset, **27th
consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run now"
invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~28 sessions. **Benign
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
| Weekly cap (§6) | **0 of 3 used**, freshly reset for the week of 2026-12-14 | no |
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
- `alpaca.py positions` → **one row**, `VOO` 99.046311231 sh, the §2 **core** sleeve, **§5-EXEMPT**
- `alpaca.py orders --status open` → **`[]`**
- `alpaca.py orders --status all` → **1 order**, the terminal 2026-09-03 core buy. Nothing in §7 limbo.

**No discrepancy. No reconciliation work owed.** `highest_close:` **field** lines in
`positions.md`: **1**, the template's `0.00` — nothing has ever been stamped, and with zero
satellite positions there is **nothing to stamp and no backfill owed** (carry-6).

---

## Sleeves — §2 IN BAND, no rebalance

Pre-market read (`current_price` **650.31**, a **pre-market print** — not a close, and
deliberately **not** filed in carry-6's post-bell series):

| | Value | % |
|---|---:|---:|
| Core `VOO` | $64,410.806657 | **68.22%** |
| Satellite | $0.00 | **0.00%** |
| Cash | $30,000.00 | 31.78% |
| **Equity** | **$94,410.806657** | |

`core_in_band: true`, `rebalance_needed: false`. The **$1,676.76** `rebalance_delta` is
distance to the 70% **target**, not a breach of the 65–75% **band**. **NO REBALANCE INTENT.**

**Floor margin, both forms, identical to the cent (carry-16):** `core − (13/7)·cash` =
$64,410.806657 − $55,714.285714 = **$8,696.520943**; `(core − 0.65·equity)/0.35` =
$3,043.782/0.35 = **$8,696.520943**. ⚠ The naive `core − 0.65·equity` = **$3,043.78**
understates it by **2.8571× = 1/0.35**, a constant, not an artifact of today's numbers.
**65% floor at VOO 562.5074** — unchanged, it depends only on share count and cash —
**−13.2522% below Friday's official close 648.44.**

⚠ **Core unrealized −$5,589.18 (−7.985%), NARROWED from −8.2491% at Friday's close. That is
past §5.3 and §5.4 levels and §5 EXEMPTS CORE. It is NOT a missed exit. DO NOT SELL CORE.**

---

## Intents

### BUY — none

**Five candidates researched, zero accepted.** Not one was blocked by a gate; every one died
on a §4 part or a §3 check. Detail in `research_log.md` `T-2026-12-14-01` … `-05`.

The honest summary of the window: the overnight crop contained **no event with §4
second-order structure**. The explicit second-order sweep — *"only list cases where a source
actually names the second company"* — returned **"No qualifying cases can be established"**,
naming four near-misses (Dell/Nscale, Nvidia/Anthropic, Google/Mercor, Baker Hughes/Expro)
and killing each for want of a segment-revenue share. Per carry-10, that null reads as **"the
window held no §4 structure"**, not as "the sweeps need loosening."

### SELL — none

**Zero open satellite positions.** §5.1 through §5.4 have **no operand** — they are *absent*,
not *passing*. No invalidation query was spent, because there is no thesis to invalidate; no
sell call was made; no per-position `sell_rule_status` was written, because Step 6's
instruction has nothing to iterate over. Core is §5-exempt.

### REBALANCE — none

Core **68.22%**, inside the 65–75% band. See Sleeves above.

---

## Revalidation instructions for the 09:35 run

**Nothing to revalidate.** The plan carries zero BUY intents, so there is no number for the
open run to re-check and no gap that can invalidate anything.

⚠⚠ **THIRTEENTH CONSECUTIVE EMPTY INTENT SET — AND THAT IS WHY STATE CARRY-13 STAYS
UNTESTED.** Routine 2 behaves two different ways on identical pre-bell conditions (hold to
the bell: 11-25, 11-27; skip: 11-30 → 12-11, now ten). **With an empty intent set the two
branches are observationally identical**, so today cannot distinguish them either. **The
coin flip is only ever paid for by a plan that carries a BUY**, and the loss is latent, not
absent.

---

## What this run is handing forward

1. **Week reset performed:** `week_of` 2026-12-07 → **2026-12-14**, counter **0 → 0**.
2. **No positions, no intents, no orders.** Satellite sleeve **$30,000 idle for a 128th day**.
3. **§4 priced-in evidence added:** DVA **−2.98%** (`from_close` 165.44 → `to_close` 160.51),
   passing **both** the absolute and the relative column in front of a candidate whose
   mechanism sentence could not be written — **carry-9(d)'s eighth consecutive session.**
4. **Benchmark leg re-measured:** VOO 5-session **669.27 → 648.44, −3.11%, `priced_in: false`.**
   ⚠ Friday the same call read **−4.80% / `true`** — the benchmark **failed its own absolute
   test** then and passes it now, on a rolled window and no new information. The relative
   column remains **loose, not tight**: with the index at −3.11%, a candidate down **7.11%**
   would "pass" relatively. Carry-9(a) stands.
