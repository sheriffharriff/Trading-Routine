# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these
files. This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior
(`alpaca.py buy` refuses to submit while the circuit breaker is active). Keep the
`key: value` format exactly. Prose goes underneath.

⚠⚠ **KEEP `last_run` TO ONE LINE.** Compacted from 324 KB on 11-13, regrew ×7.8, compacted again
11-20 (to 9,112 B), regrew ×1.9 by 12-01 (17,141 B). The 11-27 review flagged this as recurring
error 8 and asked the human for a hard cap. **This seat holds `last_run`/`prior_run` to one
sentence each, and ⚠⚠ **this file nonetheless GREW to 18,202 B (+6.19% against the 17,141 B it
inherited).** A mid-run trim of −2.2% was **wiped out by the official-close figures added after the
bell**, and the honest summary is that **the agent-side lever did not hold today.** A value needing
a paragraph belongs in `journal.md`.**

```
last_run: 2026-12-01 15:15 ET 4-market-close-journal — selftest 5/5 exit 0, fired ~59 min EARLY into an OPEN market so Step 2 could not stamp a close and the run HELD to is_open:false at 16:00:26 plus a 15-min settle before taking official figures (measured gain: the 15:15 partial bar read 679.68 vs the settled 679.58, and intraday equity overstated the day by 0.0338pp); zero satellite positions so no high-water mark was owed either way, nothing closed, nothing non-terminal (orders re-pulled), core in band 69.17%, breaker INACTIVE 0/3, cap 0/3, ClickUp summary posted.
prior_run: 2026-12-01 11:42 ET 3-midday-management — selftest 5/5 exit 0, market OPEN, ledger and Alpaca agreed on ZERO open satellite positions so Steps 2-5 had no operand and no exit was taken or due, core in band 69.13%, breaker INACTIVE.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.17
satellite_pct: 0.0
cash_pct: 30.83
open_thesis_ids: none
```

---

## Where things stand (2026-12-01, market-close journal)

- ⚠⚠ **THIS RUN FIRED AT 15:15 ET WITH THE MARKET OPEN, AND FOR *THIS* ROUTINE THAT IS THE ONE
  OFFSET THAT MATTERS.** `clock` 15:15:58: `is_open: **true**`, `next_close`
  **2026-12-01T16:00** (44 min *after* the run began), `next_open` **2026-12-02T09:30**. Routine 4
  exists to write **official closes**; at 15:15 none existed. **Not a holiday — the day happened,
  so a daily summary was owed and posted.** Second consecutive session in this shape (11-30 fired
  15:16).
- ✅ **THE RUN HELD TO THE BELL** rather than stamping, per the 11-09/11-10/11-11 precedent:
  close-independent work finished, **committed as insurance**, `clock` polled to `is_open: false`
  with both date fields on 2026-12-01, settled, then one post-session pull for official figures.
- ✅ **ZERO OPEN SATELLITE POSITIONS — ASSERTED FROM BOTH SIDES.** Ledger: `grep -ci 'status:
  *open'` on `positions.md` → **0** (only `status:` values are `ABSENT` ×4 and prose quotes of the
  09-03 core fill ×7). Live: `positions` returns **one row**, VOO 99.046311231 sh @ 706.74 — the §2
  core, **§5-exempt.** The two sides agree.
- ⚠⚠ **STEP 2 STAMPED NOTHING, FOR TWO INDEPENDENT REASONS — ONLY ONE BENIGN.** (1) **No
  operand:** `grep -ci '^ *highest_close' positions.md` → **0**, the field exists nowhere, so there
  was no `(as of …)` date to refresh and **no backfill was owed.** (2) **The session had not
  ended** — which would have bitten had (1) been false. ⚠ **Reporting only (1) would hide a live
  bug behind an empty portfolio.** **This is NOT a backfill debt for the next run.**
- ⚠⚠ **A PARTIAL BAR WAS OBSERVED DIRECTLY, NOT PREDICTED — FIRST SAME-DAY MEASUREMENT.** `bars
  --days 3 --adjustment all` at 15:15 returned a 2026-12-01 bar reading **`c: 679.68`** — the last
  trade, **not a close**; `positions.current_price` read **679.6199**, the same print renamed. **No
  flag, no `partial: true`.** Volume **44,348 / 1,513 prints = 51.9% of 11-30's settled 85,472 /
  2,098**, i.e. **below the 11-27 half session's 53,677.** ⚠ **Caught on `clock`, NOT on bar
  shape** — the 11-25 seat proved liquidity heuristics **invert**; the volume figures are
  corroboration, never the test.
- ✅ **AND THE SAME BAR WAS RE-PULLED AFTER THE BELL, SO THE ERROR IS NOW MEASURED RATHER THAN
  ESTIMATED.** Settled 12-01 bar: **`c: 679.58`, v 80,014, n 2,048**. **Partial minus settled =
  +$0.10 (+0.0147%)** — an order of magnitude **smaller** than the prior series (**$2.135 /
  $2.430 / $2.170**). ⚠⚠ **All four readings share a sign and that is NOT asserted as a systematic
  bias:** the partial `c` is the last trade at pull time, so its sign tracks whatever the rest of
  the session did. **A too-high mark still fails toward SELLING** (§5.4 exits a position that never
  fell), so the direction of the hazard is unchanged even though today's magnitude was trivial.
- ⚠⚠ **NEW, AND 15× THE DOCUMENTED ENDPOINT GAP: post-bell, `positions.current_price` read
  679.27 while the same day's official bar closed 679.58 — a −$0.31 disagreement on a SETTLED
  session**, no partial-bar excuse available. The previously carried gap was **$0.02**
  (`lastday_price` 672.84 vs the 11-30 bar 672.82), **which reproduced again today unchanged.**
  **This upgrades "never stamp from `current_price`" from principle to measurement.**
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING.** No invalidation string, no `timing_window`, no
  `entry_price`, no `highest_close`. **Absent is a third state**, distinct from
  current-and-unchanged and from stale; the §5 machinery remains **unproven code.** ⚠ **No streak
  number is asserted here:** three seats today gave three different counts (routine 1 "90th absent
  session", routine 3 "92nd absent seat / 88th absent date"). **The counter is inherited and
  drifting and was not re-derived.**
- **§2 BAND IN BAND ON BOTH BASES, edges re-solved from raw qty and cash.** `core_in_band: true` ·
  `rebalance_needed: false`. **65% floor breaks at VOO 562.5074**, **75% ceiling at 908.6658** —
  invariant while cash is $30,000 and qty unchanged; from the official close **−17.2272% /
  +33.7099%**. The `rebalance_delta` is dollars to the 70% **target, NOT a breach** (§2 rebalances
  on leaving the band). **NO REBALANCE IS DUE TOMORROW.**
- **DAY'S NUMBERS, BOTH BASES — DIFFERENT QUANTITIES, NOT A CORRECTION OF EACH OTHER.**
  **Official close:** VOO **679.58** (**+1.0047%** on 11-30's 672.82) → 99.046311231 sh × 679.58 +
  $30,000 = **$97,309.89**, day **+$667.57 / +0.6908%** vs `last_equity` **$96,642.3200486660**,
  inception **−2.6901%**, core unrealized **−$2,690.097813 (−3.8430%)**, sleeves **69.1707% / 0% /
  30.8293%**, delta **$807.03**. **Settled broker:** equity **$97,276.22**, day **+$633.90 /
  +0.6559%**, inception **−2.7238%**, core unrealized **−$2,723.773558 (−3.8911%)**,
  `change_today` **+0.956%**, sleeves **69.1600% / 0% / 30.8400%**, delta **$817.14**.
- ⚠⚠ **THIRD BASIS DATUM, FOUND BY ACCIDENT: THE BROKER MARK WAS STILL MOVING AFTER THE BELL AND
  THE OFFICIAL CLOSE WAS NOT.** 16:15 pull: `current_price` **679.27** / equity **$97,279.19**.
  Minutes later: **679.24** / **$97,276.22**, then three successive reads agreed. **The bar close
  returned 679.58 on every pull.** ⚠ **97,279.19 had already been written into three files before
  the mark settled — caught by re-pulling, not by noticing.** **Never stamp from `current_price`.**
- ⚠⚠ **CORE −3.84% / −3.89% (official-close / broker basis) IS NOT A §5 EVENT.** **§5 exempts core
  outright and §2 says core is not sold on news. DO NOT SELL CORE.**
- ✅ **NOTHING CLOSED, NOTHING IN LIMBO (§7) — OBSERVED, NOT INFERRED.** `orders --status all`
  **re-pulled**: **one order in the account's entire history** — `d177d8f0` 2026-09-03 VOO notional
  70000, `status: filled`, 99.046311231 @ 706.74, `canceled_at`/`failed_at`/`expired_at` null.
  Nothing non-terminal, nothing partial, **nothing to resolve or carry forward.** So
  `consecutive_closed_losses` stays **0**, breaker **INACTIVE**, **no `circuit-breaker` alert
  owed.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-01)` → **2026-11-30**
  (imported from `common.py`) = inherited `week_of`. **No reset owed.** Day 2, **full §6 cap of 3
  available, 0 spent** — not a cost and not a reason to spend it.
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed). Notes
  carry only the standing "manual Run now is indistinguishable from scheduled" line. `alerts.md`
  Open **(none)**, Resolved **(none)**. **No ClickUp alert posted** — a held, no-operand run is not
  one of the four triggers, and inventing a fifth would break the dedupe contract.

## What this run did

Selftest; read `strategy.md` in full, `control.md`, `state.md`, `positions.md` (status and field
audit), `trade_log.md`, `research_log.md` (today's five rejects), `plan_today.md`, `alerts.md`,
`journal.md`; pulled `clock`, `account`, `positions`, `sleeves`, `orders --status all` and one
`bars` window; re-derived `week_anchor` from `common.py`; re-solved both §2 band edges.
**Placed no orders. Spent zero Perplexity queries.**

- **Step 0 selftest: PASSED 5/5, exit 0.**
- **Step 1: market OPEN, not a holiday** → no holiday skip; summary owed.
- **Step 2 high-water: NOTHING STAMPED** — no operand *and* no close existed. **No backfill debt.**
- **Step 3 numbers: computed** on both the broker and official-close bases after the hold.
- **Step 4 housekeeping:** no week reset; streak 0, breaker INACTIVE, no alert; **no unresolved
  orders.**
- **Step 5 journal: appended** (~8.8 KB, −17% against the 10.6 KB median of the last 18).
- **Step 6 ClickUp: daily summary posted.**
- **Step 7 commit: done** (insurance commit before the bell, final commit after).
- ⚠⚠ **NO `positions.md` BLOCK WAS WRITTEN, DELIBERATELY.** The file is ~400 KB holding **ZERO**
  open positions; appending another "nothing to manage" block is the exact failure the retention
  ask names. **This seat declined to grow the file by a block that records nothing.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — THE SCHEDULE FAULT NOW HAS A QUANTIFIED ROOT CAUSE. THE AGENT MUST NOT
   SELF-SERVICE IT.** All four routines fire ~**59 min early** and the offset is **exactly the
   EDT→EST delta**. Modelling each slot as *set in EDT, fired at the same UTC instant under EST*
   predicts r1 08:00→**07:00** (obs 07:02), r2 09:35→**08:35** (obs 08:36), r3 12:30→**11:30** (obs
   11:42), r4 16:15→**15:15** (obs **15:15**) — **three of four within two minutes.** **Candidate
   fix: anchor the schedule to `America/New_York` instead of a fixed UTC instant.** ⚠ Per
   `control.md` a manual "Run now" is indistinguishable from a scheduled run, so **no single
   timestamp is diagnosable**; the evidence is the **pattern across four routines over ~16
   sessions**, all displaced one hour in the direction DST predicts. **Strong inference, not an
   observation. No seat may re-schedule itself.**
   **Per-routine cost:** r4 lands **pre-bell**, which is the only one that corrupts data (above);
   r2 lands **pre-market**, where a gate-passing BUY intent is **silently discarded** because the
   Step 2 staleness gate kills the plan next day by design; r1 and r3 are benign.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 STILL HAS NO SESSION-OVER GUARD IN ITS PROMPT.** Carried from
   11-30 and now **demonstrated with same-day data rather than predicted.** Its only market-state
   branch is the holiday one keyed on `is_open: false`, so a mid-session seat reads `is_open: true`
   and **falls through into Step 2.** **Fix: stamp only when `is_open: false` AND both `clock` date
   fields carry today; make `is_open: true` an explicit abort-Step-2 branch.** ⚠ Today the hold
   substituted for the guard — **a mitigation every seat must re-derive is not a guard**, and it
   only worked because the run had 44 minutes to spare.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, EIGHTH ASK, NONE ACTIONED.** exact bytes, since this run
   tripped over its own unit mismatch: `positions.md` **399,994 B** holding **ZERO** open positions;
   `research_log.md` **452,750 B** (largest by growth rate); `weekly_review.md` **441,537 B**, never
   archived; `journal.md` **217,412 B**; and a **hard one-line cap on `last_run`** held by choice
   rather than by rule for the eighth run running. ⚠ This seat appended **nothing** to
   `positions.md`, and that is the ONLY retention claim it is entitled to make. ⚠⚠ **BOTH
   agent-owned files GREW: this one 17,141 → 18,202 B (+6.19%), and the 12-01 journal entry came in
   at 14,578 B, +36.1% against the 10,712 B median of the prior 18. THE NET DIRECTION OF THIS RUN WAS
   UP.** The excess is measurements rather than prose — the partial-vs-settled delta, the
   endpoint gap, the post-bell drift — **which is the defensible kind of growth, but it is not
   restraint and is not claimed as such.**
   ⚠⚠ **FIVE size-or-count claims drifted inside this single run:** "roughly half", the "−17%" that
   replaced it, an invented "329 theses", a "−5.7%" shrink that became a −2.2% shrink and then a
   net increase, and an equity figure written into three files before the broker mark settled.
   **All five were caught by re-measuring and none by noticing.** ⚠ **A written number goes stale
   the moment its subject changes, and nothing in the file warns the next reader that it has.**
   That is an argument for a machine-enforced cap, not for more agent diligence.
   ⚠⚠ **The rejected theses are the most valuable output this system produces, which is exactly why
   the retention question cannot be answered by an agent trimming its own log. Human's call.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. OPEN ESCALATION; NO SEAT MAY
   LOWER A BAR.** Measured from the 11-20 trough anchor **VOO itself read `priced_in: true` at
   +5.95%**, and **six of seven names rejected on 12-01 moved LESS than the index and were still
   flagged late.** §4 says *"moved more than 4% over the last five sessions **on this news**"* — the
   filter measures neither "on this news" nor anything relative. **Candidate fix: test the
   candidate's move MINUS VOO's over the identical window**, which would have read BKR at
   **+0.80pp**. ⚠ **MECHANICALLY RELEVANT TOMORROW: today's close enters the window, so the 11-20
   anchor finally rolls out and the left edge becomes 11-23 (664.01).** Much of today's
   `priced_in: true` table **will un-fire with nothing having changed in the world** — **treat a
   flip as the anchor moving, not as news.** ⚠ `session_move` calls `get_bars(symbol, sessions+1)`,
   so `--sessions 5` spans **six closes / five intervals.**
5. ⚠⚠ **`highest_close` IS STILL ENTIRELY UNSTAMPED, AND THE FIRST STAMP'S BASIS RULE IS
   UNCHANGED.** Official `bars --adjustment all` closes only, **one basis, one call; re-pull the
   whole window each run and take the max from that single pull.** **Never**
   `positions.current_price`, **never** `positions.lastday_price`, **never** a bar pulled while
   `is_open: true`. Two supporting facts: **(a)** the two endpoints disagree by **$0.02** on the
   same 11-30 close (`lastday_price` 672.84 vs `bars` 672.82) — neither wrong to two decimals,
   which is the point; **(b)** the 09-28 VOO ex-dividend silently multiplied **every** prior close
   by **0.997432** with no field announcing it, and a pre-ex mark against a post-ex close
   manufactures a phantom drawdown equal to the dividend. **Record the basis with the mark.**
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT —
   AND THAT EXTENDS TO INHERITED AND ALREADY-CORRECTED ONES.** ⚠ **Applied at this seat, twice
   against my own draft:** a journal line claiming the entry was held to "roughly half" the recent
   size was **measured and found false** (8.8 KB vs a 10.6 KB median = **−17%**, not −50%) and
   rewritten to the measured figure; and **three conflicting absent-streak counts were found among
   today's own three seats**, so **no streak number is asserted anywhere in this run.** Band edges
   re-solved from inputs; "§5 passed" **computed and rejected** in favour of the narrower true
   sentence — **nothing was due, and nothing was skipped.**
7. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
   **Not recoverable.** Carried so the count is never quietly reconciled.
8. **THE FUNNEL: 324 theses, 0 accepted, 117 days — RE-DERIVED AT THIS SEAT, NOT INHERITED.**
   Counted across `research_log.md` **plus** `archive/research_log/2026-09.md` and `2026-10.md`
   (the live file alone holds only 108 IDs over 21 dates, so a live-only count understates by 3×):
   **324 distinct `T-` thesis IDs**, **63 distinct research dates**, span **2026-09-01 → 2026-12-01**,
   and **ZERO `ACCEPTED`** — the single `ACCEPTED` grep hit is the template line at
   `research_log.md:24`, not a thesis. **117 days** is days since account creation (2026-08-06),
   not research dates. ⚠⚠ **An earlier draft of this very line asserted "329 theses, 118 days" by
   incrementing the inherited figure on the assumption it predated today's five rejects. It did
   not — the 11:42 seat's 324 already included them. The invented number was caught by counting,
   inside the same run that flagged counter drift as a finding.** MU (`T-2026-11-25-01`) remains the only
   four-part-complete sourced thesis this account has produced; 12-01's BKR
   (`T-2026-12-01-01`) is the closest since, and **what it lacked was a disclosed contract value
   and a disclosure date inside the window — both sourcing facts, not judgment calls.** Whether the
   *search* should change is a `strategy.md` question, **not an agent's.**
