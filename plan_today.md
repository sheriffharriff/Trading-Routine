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
plan_date: 2026-12-17
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-17 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:13 ET:
`is_open: false`, `next_open` `2026-12-17T09:30:00-05:00`, `next_close`
`2026-12-17T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account,
`trading_blocked: false`, equity **$94,192.90** at the selftest's read.

### WEEK ROLLOVER — NO RESET OWED, AND THE MATCH IS THE BENIGN KIND

`week_anchor()` → **2026-12-14**. Inherited `week_of` → **2026-12-14**. **They MATCH**, so no
reset fires, and it matches **legitimately**: Monday's routine-1 seat performed the reset, and
today is **Thursday 2026-12-17**, inside the ISO week (2026-W51) whose Monday is 2026-12-14.
Counter stays **0 of 3**.

⚠ **The distinguishing test, stated so the next seat does not re-derive it:** carry-2's bug
produces a *matching* label too, by forward-dating it. The two cases are told apart by checking
that the computed anchor equals the stored label **and** that today falls inside that ISO week.
**Both hold. Nothing was suppressed.** ⚠⚠ **The routine-5 prompt fix is still owed** — Friday's
seat must write `week_anchor(today)`, not the following Monday, or the bug re-arms (state
carry-2). **Tomorrow is a Friday, so the next seat to face it is the next one.** This is the
**17th unused week**.

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset, **39th
consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run now"
invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~30 sessions. **Benign for
this routine** — routine 1 places no orders. ⚠⚠ **It is NOT benign for routine 2**, which as
scheduled fires **~54 min pre-bell**, where §7 bars it from placing anything. See state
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
- Unrealised on core: **−$5,837.789584 (−8.34%)**; intraday **+$789.3991 (+1.246%)** on the
  pre-market mark

**No discrepancy. No reconciliation work owed.** `highest_close:` **field** lines in
`positions.md`: **1** (`positions.md:53`, the template's `0.00`) — nothing has ever been
stamped, and with zero satellite positions there is **nothing to stamp and no backfill owed**
(state carry-6). ⚠ **"No mark was updated" and "every mark is current" are the same file state
here and mean opposite things** — do not read the absence as a skipped step.

---

## Sleeves — §2 IN BAND, no rebalance

Two bases, both reported so neither is mistaken for the other. **The settled-close basis is the
authoritative one for any §2 or §5.4 arithmetic** (state carry-6): a pre-market `equity` read
prices core off a pre-market `current_price`.

| | Settled-close basis (639.87) | Broker pre-market read |
|---|---:|---:|
| Core `VOO` | $63,376.763167 (**67.8721%**) | $64,162.200415 (**68.1401%**) |
| Satellite | $0.00 (**0.0000%**, count 0) | $0.00 (**0.00%**) |
| Cash | $30,000.00 (**32.1279%**) | $30,000.00 (**31.86%**) |
| **Equity** | **$93,376.763167** | **$94,162.20** |

`core_in_band: true`, `rebalance_needed: false`. The **$1,986.9710** `rebalance_delta` on the
settled basis ($1,751.34 on the broker read) is distance to the 70% **target**, not a breach of
the 65–75% **band**. **NO REBALANCE INTENT.**
⚠ `current_price` **647.80** is a **pre-market print** — not a close, and deliberately **not**
filed in carry-6's post-bell `current_price` series.

**Floor margin, both forms, identical to the cent (state carry-16):**
`core − (13/7)·cash` = $63,376.763167 − $55,714.285714 = **$7,662.477453**;
`(core − 0.65·equity)/0.35` = $2,681.867109 / 0.35 = **$7,662.477453**.
⚠ The naive `core − 0.65·equity` = **$2,681.8671** understates it by **2.8571× = 1/0.35**, a
constant, not an artifact of today's numbers. (On the broker's pre-market read the margin is
**$8,447.914701**.)
**65% floor at VOO 562.5074** — unchanged, it depends only on share count and the fixed $30,000
cash — **−12.09% below yesterday's official close 639.87**. Ceiling at **908.6658**.

⚠⚠ **CORE IS PAST BOTH §5.3 AND §5.4 LEVELS AND §5 EXEMPTS IT. DO NOT SELL CORE.**
Re-derived at this seat from **one** `bars --days 160 --adjustment all` pull covering the whole
holding window (**73 sessions** since the 2026-09-03 entry), **not read off a stored label**
(carry-6's rule): VOO's **highest close since entry is 716.29 (2026-10-06)**, entry-date close
**708.88**, both unchanged. Against yesterday's settled **639.87**, core is **−10.6689%** from
the high and **−9.4618%** from the 706.74 entry against a −7% hard stop. **Both rules that would
fire on a satellite have fired on this holding; §2 and §5 both exempt core explicitly — core is
bought once, held permanently, and never sold on news. NOTHING IS OWED AND NOTHING WAS DONE.**
(State carry-17.)
⚠ **This is NOT a `highest_close` stamp** — computed for a §5-exempt position that
`positions.md` deliberately does not track. **No mark was written and none is owed.**
⚠ **639.87 is the 3rd-lowest of the 73 sessions since entry** (ranked against the full series at
this seat, not asserted); 12-15's **632.88** is the lowest, 11-20's **635.01** second.

⚠⚠ **THE −10% CONDITION IS WITHIN ONE SESSION OF LAPSING, AND THIS MORNING'S PRINT IS ALREADY
ABOVE THE LINE.** The −10%-from-high level is **644.6610**. Yesterday's settled 639.87 sits
**−0.7432%** below it, so the condition **extends on the settled basis** — but the pre-market
print **647.80 is ABOVE 644.6610**. ⚠ **A PRINT IS NOT A CLOSE** (carry-17, re-proved from the
other side on 12-16), so **nothing is concluded from it**; it is flagged because the open run
is the seat that will see the real close.

---

## Intents

### BUY — none

**Six candidates researched, zero accepted.** Not one was blocked by a gate; every one died on a
§4 part or a §3 filter. Detail in `research_log.md` `T-2026-12-17-01` … `-06`.

The honest summary of the window: **it contained several real, dated, disclosed corporate events
and NOT ONE Company B to attach to any of them** — the **third consecutive session** in which
that is the finding.

- **Apple/Micron's ~$8.5B memory commitment plus Micron's >$1B Manassas expansion** is the
  window's most seductive item and dies twice over: the supplier drill returned an **explicit
  null** (*"naming likely vendors would be inference, not something these sources report"*), and
  **production begins 2028 and runs beyond 2030 — outside §4's two-quarter horizon by years.**
  ⚠⚠ **The disclosure also runs against its own apparent implication, in two places:** the
  partnership **"does not cover the main system memory that is in short supply,"** and the memory
  is for **Apple's 5G cellular modems** — so the "a shortage is being relieved" reading is
  foreclosed by the agreement's scope. ⚠ **And the $8.5B is revenue INTO Micron, not procurement
  out of it** (carry-10: check whose line the big number sits on before attempting part 2) — only
  the **>$1B** capex, phasing undisclosed, could ever reach a vendor.
- **Lennar's profit collapse to $14M from $490.2M** is a demand and margin contraction: it names
  companies whose economics **worsen**, and §4 requires one whose economics improve. ⚠ **The
  negative read does not even hold cleanly — Lennar still plans ~70,000 FY2027 deliveries. The
  profit collapsed; the unit volume did not.**
- **Optimum's $17.9B deleveraging** is carry-10's standing failure mode in its purest form: the
  reflex inference is *"a distressed rival retreats"*, and a $17.9B debt reduction leaves it
  **better** able to compete. Emergence is **mid-2027**, past the horizon regardless.

The remaining items were first-order (AAPL, MU, TSM, LEN, GOOGL), immaterial by size (Aurora's
~$9M FY26 revenue; Terrion's $165M), sub-§3-floor or unlisted (MillerKnoll, J-Star, JSW Steel,
SMS Group, Terrion), already adjudicated (**TSMC's $22.6B Texas campus was rejected yesterday as
`T-2026-12-16-02` on a ~2031 production target — today's item is a confirmation of the same
project, not a fresh catalyst**), or the standing macro/market-outcome object (Fed at 4.00–4.25%,
dollar at a 21-month high, retail sales flat, IP −0.1%, PMI 51.3).

⚠⚠ **THREE OF THIS RUN'S SIX QUERIES RETURNED EXPLICIT NULLS, AND THEY ARE EXACTLY THE THREE THAT
WOULD HAVE NAMED A COMPANY B** — the Micron-supplier drill, the cross-event beneficiary drill, and
the regulatory/award sweep, which established that **not one of six final rules published
2026-12-16→17 names a publicly traded US company.** Per state carry-10 that reads as **"the window
held no §4 structure"**, NOT as "the sweeps need loosening."
⚠ **One of the six queries was WASTED** — a duplicate re-send of the beneficiary drill after its
output was piped to `tail`, which cut the `answer` field. Recorded rather than rounded away; the
fix is to extract `answer` from the JSON.

### SELL — none

**Zero open satellite positions.** §5.1 through §5.4 have **no operand** — they are *absent*, not
*passing*. **No invalidation query was spent, because there is no thesis to invalidate;** no sell
call was made; **no per-position `sell_rule_status` was written, because Step 6's instruction has
nothing to iterate over** (state carry-12). **Core is §5-exempt** — see the warning under Sleeves.

### REBALANCE — none

Core **67.8721%** on the settled basis (**68.1401%** on the broker's pre-market mark), inside the
65–75% band on either. See Sleeves above.

---

## Revalidation instructions for the 09:35 run

**Nothing to revalidate.** The plan carries zero BUY intents, so there is no number for the open
run to re-check and no gap that can invalidate anything.

⚠⚠ **SIXTEENTH CONSECUTIVE EMPTY INTENT SET — AND THAT IS WHY STATE CARRY-13 STAYS UNTESTED.**
Routine 2 behaves two different ways on identical pre-bell conditions (hold to the bell: 11-25,
11-27; skip: 11-30 → 12-16, now thirteen). **With an empty intent set the two branches are
observationally identical**, so today cannot distinguish them either, and today is not even weak
evidence for the skip: the plan is **fresh** (the staleness gate passes), yet it carries **zero
BUY, zero SELL and no rebalance**, and core is established and in band — so holding ~54 minutes to
the bell would place **exactly the same nothing**. **The coin flip is only ever paid for by a plan
that carries a BUY**, and the loss is latent, not absent.

⚠ **Three things the open run CAN usefully record if it reaches the session:**
1. VOO's official close against **644.6610**. At or above it, the core −10%-from-high condition in
   state item 17 **lapses**; below it, it extends. **This morning's pre-market print 647.80 is
   already above the line, and a print is not a close.** **Core is §5-exempt either way — this is
   an observation, not an instruction to act.**
2. `lastday_price` against yesterday's settled **639.87**. **Today's pre-market read was 639.83,
   −$0.040 — ALREADY FILED for 2026-12-17 under carry-6 by this seat. DO NOT DOUBLE-COUNT IT.**
3. The **pre-market equity gap set a record this morning: +$785.436833** (see state item 6). If the
   open run reads equity before the bell, it is reading the same contaminated basis.

---
