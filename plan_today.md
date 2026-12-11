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
plan_date: 2026-12-11
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-11 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:22 ET:
`is_open: false`, `next_open` `2026-12-11T09:30:00-05:00`, `next_close`
`2026-12-11T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

### WEEK ROLLOVER — NO RESET OWED

`week_anchor()` imported from `common.py` → **2026-12-07**. Inherited `week_of` →
**2026-12-07**. **They match, and legitimately.** Today is **Friday**, the last session of
the ISO week. **Counter 0 of 3.**

⚠⚠ **FOR THE HUMAN — CARRY-FORWARD 2'S NEXT BAD WRITE IS TODAY, NOT IN TWO SESSIONS.**
Routine 5 fires this afternoon and, unfixed, writes `week_of: 2026-12-14` (the *following*
Monday) where `week_anchor(today)` is **2026-12-07**. On Monday 2026-12-14 the labels then
match and **the one comparison that exists to fire the §6 weekly reset cannot fire on the one
day it is for.** Harmless at a 0 counter — **with 2 or 3 of 3 spent it silently suppresses up
to three legal buys.** **Fix: routine 5 must write `week_anchor(today)`.**

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset, **23rd
consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run now"
invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~25 sessions. **Benign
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
| Weekly cap (§6) | **0 of 3 used** | no |
| Satellite deployment (§2) | **0.00%**, **$30,000.00 cash uncommitted** | no |
| `control.md` Notes | **(none)** | no |
| `alerts.md` Open incidents | **(none)**, nothing SYSTEMIC | no |

⚠ **Every structural gate was open. The six candidates were rejected on their merits, not
blocked by a rule** — which is the only condition under which a no-trade day carries
information.

---

## Ledger reconciliation — `positions.md` and Alpaca AGREE

- `grep -ci 'status: *open'` on `positions.md` → **0**.
- `alpaca.py positions` → **exactly one row**: VOO **99.046311231 sh**, avg entry **706.74**,
  market value **$64,340.483776** — the §2 **core**, **§5-exempt** and deliberately not
  tracked as a satellite position.
- `orders --status open` → **`[]`** — nothing in §7 verification limbo.
- `orders --status all` → **one order in the account's entire history**, the 2026-09-03 core
  buy (`d177d8f0…`), `status: filled`, terminal. ⚠ **Re-pulled at this seat, not inherited —
  the 12-10 close seat stated this as an inference rather than an observation.**

**No discrepancy. Nothing to flag.** §5.1–§5.4 are **ABSENT, NOT PASSING** — with zero
satellite positions they have **no operand**, which is not the same as having been evaluated
and cleared.

---

## Sleeves — §2 IN BAND, no rebalance

| Field | Value |
|---|---|
| equity | **$94,340.48** |
| core (VOO) | **$64,340.483776 — 68.2003%** |
| satellite | **$0.00 — 0.00%**, count **0** |
| cash | **$30,000.00 — 31.80%** |
| `core_in_band` | **true** |
| `rebalance_needed` | **false** |
| `core_target_value` | $66,038.34 |
| `rebalance_delta` | $1,697.85 |

**Core sits 68.2003% against a 65–75% band.** The **$1,697.85** delta is distance to the 70%
**target**, **not a breach** — §2 rebalances on leaving the band, not on missing the target.
**NO REBALANCE QUEUED.**

**§2 floor margin, solved form (carry item 16): $8,626.20.** The naive `core − 0.65·equity`
form gives **$3,019.17** and understates the margin by **2.857×**, because a fall in VOO
lowers **equity** too. ⚠ **A clean identity worth keeping, derived and checked at this seat:
while cash is fixed, the dollar margin is exactly `core − (13/7)·cash`** — here
$64,340.48 − $55,714.29 = **$8,626.20**, matching the solved form to the cent. It therefore
moves **1:1 with core value** and needs no re-solving. In VOO price terms the 65% floor sits
at **$562.51** (99.046311231 sh), **−13.41%** below the current **$649.60**.
⚠ Margin **widened** $8,353.33 → $8,626.20 (**+$272.87**, ⚠ **across two bases** — yesterday's
official close vs this pre-market print), which is the same $272.87 as the core-value gain,
exactly as the identity predicts.

**Core unrealized: −$5,659.51 (−8.085%)** — ⚠ **past §5.3's −7%, and it was past §5.4's −10%
on 11-20. §5 EXEMPTS CORE FROM ALL FOUR RULES. This is not a missed exit and no run may act on
it.** **Narrowed** from −8.4748% at yesterday's close.

---

## Intents

### BUY — none

**ZERO BUY INTENTS. This is the recommendation, not a default.**

Six candidates reached a thesis test (`T-2026-12-11-01` … `-06`); **all six were rejected**,
and **no structural gate was involved in any rejection**.

| Thesis | Candidate | Killed by |
|---|---|---|
| `-01` | CAT · CRWV ← Nscale's Monarch ramp-down | **Part 1 structurally** — the window's one documented second-order mechanism points at a **loser**, and §3 forbids every instrument that could express it. Sources asked directly: *"No … any claim that a particular company benefits through higher revenue would be an inference."* |
| `-02` | KRMN · LHX ← Karman's ~$300M L3Harris nozzle LTA | **§3 — KRMN market cap ~$4.52B, under the $10B floor.** LHX is the **paying customer**; part 2 fails independently (no segment revenue reported anywhere). |
| `-03` | AMZN ← Amazon Leo's 70+ launch order to Relativity | **Parts 1, 2 and 3 independently.** Relativity is **private**; terms **not disclosed**; Amazon is the **spender**. |
| `-04` | CEG · GEV · VST ← "new" Constellation nuclear PPAs | **Rule (iii) stale** — the drill established the 12-10/11 coverage summarizes **earlier 2026** agreements. Parts 2 and 3 fail independently (first uprate **2028**, expansion **2030–2032**). |
| `-05` | the macro / policy complex (FOMC +25bp to 4.00–4.25%, CPI 3.7%/core 2.9%, claims 193k, funding expiry, Dow −1,471) | **Part 1 — no Company A.** Eighth appearance in ~13 sessions. |
| `-06` | sweep: 15 remaining items (JNJ · COST · KTOS · DAKT · MEI · Inox · ANNX · GILD · Relativity FL · Foster Farms · freight bankruptcies · AMBA · SEALSQ · Hawley moratorium · non-US) | **§3 floors and rule (v) unnamed counterparties.** ZERO extra queries, ZERO extra `move` calls. |

⚠ **The honest reading of the window: it contained one large, well-sourced, dated corporate
event — and its only documented second-order link was negative.** A long-only book has no
trade there. **Nothing was manufactured to fill the gap.**

### SELL — none

**No operand.** Zero open satellite positions, so §5.1 (invalidation), §5.2 (time stop), §5.3
(hard stop) and §5.4 (trailing stop) have **nothing to evaluate**. **No Perplexity
news-on-the-name queries were owed or spent** — Step 4's checks are per-position.
⚠ **Core is NOT a candidate: §5 exempts it, including at −8.085%.**

### REBALANCE — none

`core_in_band: true`, `rebalance_needed: false`, core **68.2003%** inside 65–75%. **§2 does
not rebalance on distance to target.**

---

## For the 09:35 run

1. **Execute nothing.** The plan carries **zero intents of any kind**. There is no number to
   revalidate, because there is no BUY. ⚠ **Do not read an empty plan as a failed run** — six
   theses were written and rejected on their merits; `research_log.md` carries all six.
2. **Re-pull `clock` and read the DATES, not the boolean.** ⚠⚠ **You will fire ~54 min
   PRE-BELL** (the standing ~59-min offset against an 09:35 slot). `is_open: false` with both
   `clock` dates on **2026-12-11** is the **pre-market** signature, not a holiday.
   ⚠⚠ **Carry-forward 13 is live and undecided: on identical inputs prior routine-2 seats have
   split 2-to-9 between holding to the bell and exiting on the pre-market `false`.** With zero
   intents **the two branches are observationally identical and today adds no evidence either
   way** — **twelfth consecutive session in which the coin flip costs nothing only because the
   plan is empty.** §7 bars placing anything while the market is closed.
3. **Re-check §2 before assuming no rebalance.** It is **routine 2's decision, not this
   seat's**. Core was 68.2003% at 07:01 on a pre-market print; **use the solved margin form or
   the `core − (13/7)·cash` identity, never `core − 0.65·equity`** (carry item 16).
4. **Reconcile the ledger yourself.** `positions.md` → 0 open; Alpaca → one row (VOO core);
   `orders --status open` → `[]`. Verified at 07:01; re-verify, do not inherit.
5. ⚠ **If you run `move` on anything, print `from_close` and `to_close`, never just the
   boolean.** Carry item 15: a corporate action can manufacture either verdict.
   ⚠⚠ **And today the benchmark itself is contaminated — `move --symbol VOO --sessions 5`
   returns −4.80% / `priced_in: true`.** Any relative comparison drawn against it is being
   drawn against an index that fails the absolute test.
