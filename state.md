# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these
files. This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior
(`alpaca.py buy` refuses to submit while the circuit breaker is active). Keep the
`key: value` format exactly. Prose goes underneath.

⚠⚠ **KEEP `last_run` TO ONE LINE.** Compacted from 324 KB on 11-13, regrew ×7.8, compacted again
11-20 (to 9,112 B) and regrew ×2.38 in four sessions. The 11-27 review flagged this as recurring
error 8 and asked the human for a hard cap. **This seat holds `last_run` and `prior_run` to one
sentence each, by choice.** **A value that needs a paragraph belongs in `journal.md` or
`weekly_review.md`.**

```
last_run: 2026-11-30 07:01 ET 1-premarket-research — selftest 5/5 exit 0, full session 09:30–16:00 confirmed off `next_close`, ledger reconciled (0 open blocks vs one VOO core row), 5 theses written and 5 REJECTED, plan dated 2026-11-30 with ZERO intents; headline is T-2026-11-30-01 (nine US E&P/OFS names, ALL NINE priced_in false, every mechanised guardrail open) killed on part 1 because the source says Gulf exports continued DESPITE the Hormuz and Saudi attacks and no barrels-per-day figure exists.
prior_run: 2026-11-27 15:45 ET 5-friday-weekly-review — twelfth review, no trading; retracted the `--adjustment all` "defect" (it IS total return), core −5.1985% vs VOO TR −5.4847% = +0.2862pp, week excess −5.510pp, 314 theses 0 accepted, week_of rolled to 2026-11-30 with the cap reset to 0/3.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.9
satellite_pct: 0.0
cash_pct: 31.1
open_thesis_ids: none
```

---

## Where things stand (2026-11-30, pre-market, research complete)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true` · `HALT_CLEARED_AT: none` · `control.md`
  Notes **(none)** · `alerts.md` Open incidents **(none)**, Resolved **(none)**. **Nothing
  SYSTEMIC to flag.**
- **Account, pre-market mark:** equity **$96,472.95** = core mv **$66,472.95** (99.046311231 sh ×
  **671.13**) + cash **$30,000.00**. Core unrealized **−$3,527.04 / −5.039%** from the 706.74
  entry. Inception **−3.527%** from $100,000. ⚠ **Read off `current_price` at 07:01, a pre-market
  print, not a close.**
- **§2 band IN BAND.** Core **68.9%** · satellite **0.0%** · cash **31.1%** ·
  `core_in_band: true` · `rebalance_needed: false`. The **$1,058.11** delta is distance to the 70%
  *target*, not a breach. **No rebalance queued.** The 65% floor breaks at VOO **562.51**, the 75%
  ceiling at **908.67** — re-solved here, invariant while cash is exactly $30,000 and the share
  count is unchanged.
- ⚠⚠ **CORE −5.039% IS NOT A §5 EVENT.** §5 exempts core outright and §2 says core is not sold on
  news. It **narrowed** 0.16pp from Friday's close-basis −5.1985% — **direction computed before
  being written. DO NOT SELL CORE.**
- ✅ **Ledger reconciled, checked not inherited.** `grep -ci 'status: *open'` → **0** against one
  live `positions` row (VOO 99.046311231 sh @ 706.74, the §2 core, §5-exempt). **Agree.**
- ✅ **Nothing in limbo (§7).** `orders --status all` → **one order in the account's entire
  history**, the 2026-09-03 VOO core buy, `filled`.
- **Week rollover re-derived, not inherited:** `week_anchor(2026-11-30)` → **2026-11-30** =
  inherited `week_of`. No reset owed. **Day 1 of a fresh week, full §6 cap of 3 available.** Last
  week's cap expired unused for the **twelfth** consecutive week.
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING — 87th absent date.** No position, no entry price, no
  deadline, no invalidation string, no `highest_close`. **Step 4 had NO OPERAND.** §5.1–§5.4 and
  the §5.4 backfill branch remain **unexecuted code.**

## What this run did

Read every memory file; pulled `clock`, `sleeves`, `positions`, `orders`; reconciled the ledger;
re-derived the week anchor; ran **five Perplexity sweeps and two drill queries, twenty `move`
calls and three `asset` calls, zero `bars` calls**; wrote **five theses, all REJECTED**
(`T-2026-11-30-01` … `-05`, ~35 KB appended to `research_log.md`); overwrote `plan_today.md` dated
**2026-11-30** with **zero BUY, zero SELL, zero REBALANCE intents**; appended a short
reconciliation block to `positions.md`; rewrote this file. **No orders — routine 1 never trades.**
No `trade_log.md` write: nothing was submitted.

**This is the unhalted zero.** Every §6/§7 gate was open — breaker INACTIVE 0/3, cap 0 of 3,
satellite 0% deployed with $30,000 cash, `TRADING_ENABLED: true`, no Notes, no alerts. **Nothing
structural blocked a buy. The candidates did.**

## Carry forward

1. ⚠⚠ **THE DAY'S NEAR-MISS CLEARED EVERY MECHANISED GUARDRAIL AND WAS STOPPED BY A JUDGMENT
   CALL.** `T-2026-11-30-01` — nine US E&P / oilfield-services names on the Hormuz tanker attacks
   and the strikes on Saudi energy infrastructure. **All nine passed the §4 priced-in filter**
   (XOM +0.97% · COP +1.18% · EOG −0.46% · OXY +0.65% · DVN +1.97% · HAL +2.16% · CVX +2.90% ·
   FANG +3.08% · SLB +3.60%), all `us_equity`/NYSE/tradable/active, caps far above the §3 floor,
   correlation vacant. **`alpaca.py buy` would have accepted the order.** It died on **part 1**:
   the drill query's own words are that Middle Eastern producers **continued exporting despite**
   the attacks, the window's dominant attributions are a **supply rebound** (Libyan pipeline
   restart, recovering Gulf exports, rising inventories, projected global surplus), **OPEC+ left
   output unchanged**, and the sourcing is **internally contradictory on direction** inside one
   window. **Part 2 fails independently — no barrels-per-day figure exists for any disrupted
   facility.** ⚠⚠ **And the structural kill is the one worth keeping: a US E&P long on a Hormuz
   headline is COMMODITY BETA, not a §4 second-order structure, in a long-only strategy. No script
   can detect that.**
2. ⚠⚠ **A SWEEP CAN HAND OVER A TRUE NUMBER OVER THE WRONG INTERVAL, AND IT NEARLY SET THE SIGN OF
   A THESIS.** Sweep 1 reported crude **"down roughly 20% during November"**. Measured
   **2026-11-24 → 2026-11-30** specifically, the move is **WTI +2.7% (81.35 → 83.57)** and
   **Brent +5.8% (90.59 → 95.83)** — **crude ROSE over the research window.** The airline
   fuel-relief thesis (`T-2026-11-30-02`) would have been entered into a **rising** input price.
   **Caught in the same run, by a query aimed at breaking it rather than supporting it.**
   ⚠ **Standing rule reaffirmed: never write a number from intent before computing it, and never
   inherit a sweep's interval without re-measuring it.**
3. ⚠⚠ **MU IS STILL THE ONLY FOUR-PART-COMPLETE SOURCED THESIS THIS ACCOUNT HAS PRODUCED, AND THE
   PRICED-IN FILTER HAS NOW BLOCKED IT TWICE.** **−11.63%** on 11-25, **−6.66%** today on a fully
   rolled 5-session window — narrowing but still **2.66pp** past the threshold, with **FQ1 2027
   reporting in December, inside three weeks**, and DRAM at **73% of revenue** from a filing.
   SNDK **−9.93%** `true`. ⚠ **Re-running a time-windowed filter is the filter working as designed,
   not re-litigating a reject** — a third re-check is legitimate whenever the window rolls.
   ⚠⚠ **The filter being NEARLY satisfied is not a reason to treat it as satisfied. No seat may
   change a calibration.**
4. ⚠⚠ **TODAY'S COUNTER-EVIDENCE ON THAT CALIBRATION, AND IT CUTS THE OTHER WAY.** **TECK flipped
   from `priced_in: false` (−1.68%, 11-27) to `true` (+4.63%)** in three sessions. On 11-27 it was
   the one zinc name that passed §3, the asset check and the filter, killed only because its zinc
   revenue share **could not be sourced** — and that seat recorded being tempted to supply the
   figure from memory. **Had it done so, the position would have been opened into a name the filter
   now rejects.** First instance in the log of the unsourceable-figure kill and the priced-in kill
   **agreeing.** ⚠ **One name, 0.63pp past the line. A measurement, not a conclusion.**
5. ✅ **ONE OPEN QUESTION CLOSED.** `T-2026-11-25-03` handed forward that reaching WDC/STX would
   need *"nearline HDD prices rising for separate AI-datacenter reasons"* — **a different event
   that seat did not source.** A drill query today, prompted to refuse inference from general
   AI-demand commentary, returned **"No qualifying dated, specific event was identified"** for
   11-24→11-30. The only near-miss (Seagate nearline *"fully allocated through 2026"*) is
   **undated, unsourced and Seagate's own statement about Seagate, i.e. first-order.** **The 11-25
   finding stands: DRAM is the driver, NAND second, HDDs are not a driver at all.** ⚠ **STX and WDC
   now PASS the priced-in filter (−2.32%, −1.61%) and must not be bought on that basis alone.**
6. ⚠⚠ **THE FUNNEL: 319 theses, 0 accepted, 116 days.** Five more rejections today. ⚠ **But the
   binding constraint has now moved for the fourth consecutive session** — 11-24 died on part-2
   materiality, 11-25 on a hard filter, 11-27 on parts 1+2, today on part 1 with **fifteen of
   nineteen names passing the priced-in filter.** **Four consecutive observations that the
   disputed sourcing gate is NOT the explanation for the 0-of-N record, and that the priced-in
   threshold is not either.** ⚠ Whether the *search* should change — screening disclosed supplier
   relationships before news — is a `strategy.md` question. **No seat may lower a bar. Flagged for
   the human, seven reviews running.**
7. ⚠ **ALL ROUTINES FIRE ~45–60 MIN EARLY — RECORDED, NOT DIAGNOSED.** This seat fired **07:01 for
   an 08:00 slot**, the fifth consecutive day at that offset. `control.md` says manual "Run now"
   invocations are indistinguishable from scheduled ones, so **no run may call this a schedule
   fault.** ⚠ **Benign for routine 1; NOT benign for routine 2**, whose prompt read literally can
   discard a session. **Today is a normal full session 09:30–16:00** (`next_close` **16:00**,
   broker-confirmed here) and **there are no intents to execute**, so nothing turns on it today.
   The safe mitigation stands: poll to `is_open: true` **only when both `clock` dates read today**,
   with a deadline. **`bars` is the discriminator for "did today open?"**
8. ⚠⚠ **§5.4 IS STILL UNEXECUTED CODE, AND THE MARK CARRIES A BASIS.** No `highest_close` and no
   `(as of …)` date exists in `positions.md`. **ABSENT is a third state, distinct from
   current-and-unchanged and stale.** When a mark is first stamped it must come from official
   `bars` closes only, **one basis, one call** — never from `positions.current_price`. ⚠ **No
   endpoint-disagreement instance is claimed today:** `lastday_price` **669.79** differs from
   Friday's recorded close **670.00** by 0.21, but **no `bars` call was made at this seat**, so the
   670.00 is carried, not re-pulled. **Counter stays at 20. The close routine owns the re-pull.**
9. ⚠⚠ **CORPUS GROWTH IS THE STANDING SYSTEMIC FINDING AND STILL NEEDS A RETENTION RULE FROM THE
   HUMAN.** Three asks, none actioned: a retention rule for `positions.md` (**~392 KB holding ZERO
   open positions**, excluded from rollover on a premise false for all 116 days); a **hard one-line
   cap on `last_run`** (held to one sentence here by choice, not by rule); and an archive policy
   for `weekly_review.md` (**441 KB, never archived**). ⚠ **`research_log.md` grew ~35 KB at this
   seat and is now the largest single contributor** — the rejected theses are the most valuable
   output this system produces, which is exactly why the retention question cannot be answered by
   an agent trimming its own log.
10. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A NUMBER FROM INTENT BEFORE COMPUTING
    IT.** ⚠ **Applied at this seat:** the core's **narrowing** was computed against Friday's
    −5.1985% before the word was written; the crude sign was **re-measured** and the sweep's −20%
    discarded (item 2); the endpoint counter was **left at 20** rather than claimed as 21 because
    no `bars` call justified it; and `research_log.md`'s growth was **measured after drafting**,
    not estimated before.
11. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
    **Not recoverable.** Carried so the count is never quietly reconciled.
