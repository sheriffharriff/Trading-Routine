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
plan_date: 2026-11-30
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-11-30 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:51 ET:
`is_open: false`, `next_open` `2026-11-30T09:30:00-05:00`, `next_close`
`2026-11-30T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.**

⚠⚠ **TODAY IS A FULL SESSION, 09:30–16:00. FRIDAY'S EARLY CLOSE DOES NOT CARRY OVER.**
`next_close` reads **16:00**, broker-confirmed at this seat, not inherited. Friday 11-27 was
a 13:00 half session and Thursday 11-26 was the holiday; **neither shape applies today.**
Routine 2 has a normal 6.5-hour session and a normal 09:35 slot. ⚠ **The date-gated poll
described in Friday's plan is NOT needed today in the emergency sense it was needed then** —
but if routine 2 fires before 09:30 it will still read `is_open: false` in the **pre-market**
sense, and **both `clock` dates read 2026-11-30 = today**, so the poll-to-`is_open: true` is
safe and correct if applied. **There are no intents to execute, so nothing turns on it.**

**WEEK ROLLOVER — NO RESET DUE, RE-DERIVED AT THIS SEAT, NOT INHERITED.**
`week_anchor(2026-11-30)` → **2026-11-30** (imported from `common.py`, not hand-computed);
inherited `week_of` **2026-11-30**. They match, so `new_positions_this_week` stays **0 of 3**.
⚠ The Friday review had already rolled the anchor — **this seat re-derived it anyway**, because
the whole reason the rollover lives in this routine is that it must not depend on the Friday run
having happened. **Today is day 1 of a fresh week with the full §6 cap of 3 available.**
⚠ Last week's cap **expired unused for the twelfth consecutive week.** That is not a cost and it
is not a reason to spend this one.

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the same offset recorded on
11-24, 11-25, 11-26 and 11-27. Per `control.md`, manual "Run now" invocations are
indistinguishable from scheduled ones in run logs, so this is **recorded, not diagnosed as a
schedule fault.** **Benign for this routine** — routine 1 places no orders, and the only cost is
that the research window starts an hour earlier.

---

## Gate state — every §6 / §7 gate open, and no BUY intent written anyway

| Gate | Reading | Blocks a buy? |
|---|---|---|
| §6 circuit breaker | **INACTIVE**, `consecutive_closed_losses` **0 of 3**, `halt_triggered_at: none` | No |
| §6 weekly cap | **0 of 3** new positions this week (fresh week, day 1) | No |
| §2 satellite sleeve | **0.00% deployed**, **$30,000.00** cash available | No |
| §6 position size cap | 5% of $96,472.95 = **$4,823.65** headroom per position | No |
| `control.md` `TRADING_ENABLED` | **true** | No |
| `control.md` `HALT_CLEARED_AT` | **none** — and none is needed, the breaker is inactive | No |
| `control.md` Notes | **(none)** | No |
| `alerts.md` open incidents | **(none)** — nothing SYSTEMIC to flag | No |

⚠⚠ **THIS IS THE UNHALTED ZERO, AND THE DISTINCTION IS THE WHOLE POINT.** Nothing structural
prevented a position today. **Five theses were written and five were rejected on §3 and §4's own
tests.** A plan that is empty because the breaker is active and a plan that is empty because
nothing qualified are different facts about the system, and only one of them is a successful run.
**This is the second kind.**

⚠⚠ **AND TODAY THE MECHANISED GUARDRAILS WERE NOT WHAT STOPPED THE TRADE — READ THIS BEFORE
TRUSTING THE EXIT CODES.** `T-2026-11-30-01` (US E&P on the Hormuz attacks) had **nine of nine
names pass the §4 priced-in filter**, all `us_equity`, NYSE, tradable, active, with caps that are
multiples of the §3 floor and a correlation check that is vacant. **`alpaca.py buy` would have
accepted an order on any of them.** What stopped it was reading the drill query's own sentence —
*Middle Eastern producers continued exporting **despite** the attacks* — and declining to write a
magnitude that does not exist in any source. **Fifteen of the nineteen names `move` was run on
today passed the priced-in filter. The filter did not do the killing. §4's own thesis parts did.**

---

## Account snapshot (pre-market mark — said once, not repeated per section)

- Equity **$96,472.95** · core **VOO** 99.046311231 sh @ 706.74 entry · market value
  **$66,472.95** · unrealized **−$3,527.04 / −5.039%** · cash **$30,000.00**.
- Sleeves: **core 68.9% · satellite 0.00% · cash 31.1%** · `core_in_band: true` ·
  `rebalance_needed: false` · `rebalance_delta: 1058.11` · `core_target_value: 67531.06`.
- ⚠ **These are read off `current_price` 671.13 at 07:01 — a PRE-MARKET PRINT, not a close**
  (**+0.20%** on `lastday_price` 669.79, matching the broker's own `change_today: 0.002`). They
  will move before the bell. **The §2 band verdict is robust to that:** the 65% floor breaks at
  VOO **562.51** and the 75% ceiling at **908.67** — **re-solved at this seat, not copied**
  (19500 = 0.35 × 99.046311231 × P; 22500 = 0.25 × 99.046311231 × P). ⚠ These two prices are
  **invariant while cash is exactly $30,000 and the share count is unchanged**, which is why they
  reproduce Friday's figures exactly — **that is arithmetic, not a copied value.** The floor sits
  a further **−16.19%** below the pre-market mark.
- ⚠⚠ **CORE −5.039% IS NOT A §5 EVENT, AND IT HAS NARROWED.** Against **−5.1985%** at Friday's
  official 670.00 close it has narrowed **0.16pp**; against **−5.404%** on Friday pre-market,
  **0.37pp**. ⚠ **Direction computed before being written, per the standing rule about
  intent-written numbers.** Either way: **§5 exempts core outright and §2 says core is not sold on
  news. There is no hard stop and no trailing stop on core. DO NOT SELL CORE.**
- ⚠ **ENDPOINT DISAGREEMENT — NO NEW INSTANCE CLAIMED TODAY.** `lastday_price` **669.79** against
  Friday's official `bars` close of **670.00** differs by **0.21**, which *looks* like a 21st
  instance — ⚠ **but no `bars` call was made at this seat today**, so the 670.00 is **carried from
  Friday's state, not re-pulled on one basis.** The standing rule is that a mark carries a basis,
  not just a number. **Recorded as unverified at this seat; the close routine owns the re-pull.**

---

## Ledger reconciliation (Step 1) — AGREES, CHECKED NOT INHERITED

`grep -ci 'status: *open'` on `positions.md` → **0** open satellite blocks, against **one** live
Alpaca row: **VOO 99.046311231 sh @ 706.74**, the §2 core, which `positions.md` deliberately does
not track because core is §5-exempt. **Ledger and broker agree. There is no disagreement to
resolve and no research was done on top of a questionable ledger.**

`orders --status all` returns **exactly one order in the account's entire history** (the
2026-09-03 VOO core buy, `filled`). **Nothing non-terminal survived the long weekend (§7).**

---

## SELL intents

**NONE. There is no satellite position to sell, and core is not sellable on news.**

⚠⚠ **§5 IS ABSENT ON ALL FOUR RULES, NOT PASSING — 87th absent date.** Step 4 of this routine asks
for §5.1 and §5.2 to be evaluated and for the distance to §5.3 and §5.4 to be recorded. **There is
no position, no `entry_date`, no `entry_price`, no `timing_window` deadline, no `invalidation`
string and no `highest_close` anywhere in `positions.md`** — so there was nothing to evaluate and
nothing to measure. **This is NOT "the sell rules were checked and cleared."** §5.1–§5.4, the §5.4
staleness detector and the `bars` backfill branch all remain **unexecuted code**; the first
satellite position will be their first live test.

**No `perplexity` call was spent on §5.1** — it needs an invalidation condition to test against,
and none exists. ⚠ Not an economy measure: **testing a condition that does not exist would produce
an answer about nothing.**

---

## BUY intents

**NONE. Five theses written, five rejected — `T-2026-11-30-01` through `-05`.**

| Thesis | Candidate(s) | Killed by |
|---|---|---|
| `T-2026-11-30-01` | XOM · CVX · COP · EOG · OXY · FANG · DVN · SLB · HAL | **Part 1** — the source says exports **continued despite** the attacks; the window's dominant cause is a supply **rebound** (Libyan restart, recovering Gulf exports, rising inventories, projected surplus) and OPEC+ left output **unchanged**. **Part 2** independently: no barrels-per-day figure for any disrupted facility. **Nine of nine passed the priced-in filter.** |
| `T-2026-11-30-02` | DAL · UAL · LUV · AAL (+ DOW · LYB) | **Part 1 — the premise was FALSE over the window.** Sweep 1's "crude −20%" is a **monthly** aggregate; measured 11-24→11-30 the move is **WTI +2.7% / Brent +5.8%**. A fuel-relief thesis entered today is entered into a **rising** input price. Six of six passed the priced-in filter. |
| `T-2026-11-30-03` | MU · SNDK · STX · WDC · TECK | **Priced-in, re-checked on a rolled window** — MU **−6.66%** `true`, SNDK **−9.93%** `true`, TECK **+4.63%** `true` (flipped from pass). **STX −2.32% and WDC −1.61% now PASS the filter and die on part 1**: a drill query asked point-blank returned **"no qualifying dated, specific event"** for HDD/nearline. |
| `T-2026-11-30-04` | none — Black Friday / Cyber Monday spend + macro | **Part 1 — no Company A.** Sweep 5 was asked directly for a named second-order beneficiary and returned **"No company-level second-order beneficiary was named"** three times. Mastercard/Adobe/Salesforce are **data providers**, not subjects. |
| `T-2026-11-30-05` | thirteen items swept | §3 caps and private/foreign issuers (Valneva, AZIO, EnduroSat/Blue Origin, Verde, Next Hydrogen, Uniti, eXoZymes, ProAmpac), part 2 with no disclosed figure, and **two re-serves of objects disposed in the last four sessions** (Pharming, cobalt/DRC). |

⚠ **`revalidate` lines: NONE, because there is no intent to revalidate.** The field exists so an
overnight gap cannot carry a stale priced-in reading into execution. **With zero BUY intents there
is no number for routine 2 to re-check, and routine 2 must not construct one.**

⚠⚠ **ROUTINE 2: DO NOT TRADE OFF THE TABLE ABOVE.** `T-2026-11-30-01`'s nine names and
`T-2026-11-30-03`'s STX and WDC all pass the §4 priced-in filter **as of 07:01 today**, and the
entries say so plainly. **A filter pass is not a thesis.** Each was rejected on part 1 in
`research_log.md`, and §4 requires all four parts written before a buy. **Nothing gets bought that
was not written here first as an intent — and nothing was.**

---

## REBALANCE intents

**NONE. §2 band is satisfied.**

Core **68.9%** against the 65–75% band; `core_in_band: true`, `rebalance_needed: false`. The
`rebalance_delta` of **$1,058.11** is the distance to the 70% **target**, which §2 does not
require closing — the rule is to rebalance only when core leaves the band. **No REBALANCE intent
is queued.** ⚠ Note for routine 2: the band is evaluated off **live** equity at 09:35, not off
this pre-market print, so re-read `sleeves` before concluding anything — but the floor is a
further **−16.19%** in VOO from here, so a breach today is not a live risk.

---

## What routine 2 should do at 09:35

1. `selftest`, then `clock`. **Both dates read today → poll to `is_open: true` if you fired early.**
2. Confirm `plan_date: 2026-11-30` matches today. **It does as written.**
3. **Execute nothing.** Zero BUY, zero SELL, zero REBALANCE intents. ⚠ **This is Step 4 with NO
   OPERAND, not a step to be filled in.**
4. Re-read `sleeves` off live equity and confirm `core_in_band`. Log the reading.
5. Reconcile `positions.md` against live positions (expect 0 open blocks vs one VOO core row).
6. Re-derive `week_anchor(2026-11-30)` → **2026-11-30**; `new_positions_this_week` stays **0 of 3**.
7. Commit, whatever happened. **A gap in the history is indistinguishable from a run that never
   fired.**

---

## For the human — nothing is broken, two things are worth a decision

1. ⚠⚠ **`T-2026-11-30-01` cleared every mechanised guardrail in the system and was stopped only by
   a judgment call.** Nine §3-eligible names, all `priced_in: false`, caps far above the floor,
   correlation vacant, breaker inactive, cap 0 of 3. **The exit codes would all have been zero.**
   The kill came from reading a source sentence that contradicted the mechanism. **This is the
   clearest demonstration yet that the guardrails are a floor and not a ceiling** — and it is worth
   knowing that the system's one near-miss this month was a **commodity-beta position in a
   long-only equity strategy**, which §4 does not authorise but no script can detect.
2. ⚠⚠ **MU (`T-2026-11-25-01`) is still the only four-part-complete, fully sourced thesis this
   account has ever produced, and the priced-in filter has now blocked it twice** — **−11.63%** on
   11-25, **−6.66%** today on a fully rolled window, narrowing but still **2.66pp** past the
   threshold, with **FQ1 2027 reporting in December, inside three weeks.** The standing calibration
   question is unchanged and is the human's alone: §4 says *"moved more than 4% … **on this news**,
   you are late"*, and `alpaca.py move` tests **absolute** magnitude, so a **down** move against a
   **long** thesis disqualifies it exactly as an up move does. ⚠ **Counter-evidence logged today:
   TECK flipped from `false` to `true` (+4.63%) three days after being the one name that passed
   everything but its unsourceable segment share** — the filter would have caught a position opened
   on a figure supplied from memory. **Both readings still fit. No seat has changed, or may change,
   a calibration.**
3. **The three standing asks are unchanged and none has been actioned:** a retention rule for
   `positions.md` (**~391 KB holding ZERO open positions**), a hard one-line cap on `last_run`, and
   an archive policy for `weekly_review.md` (**441 KB, never archived**). ⚠ **`research_log.md`
   grew ~35 KB at this seat** and is now the largest contributor.
