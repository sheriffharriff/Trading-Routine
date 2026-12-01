# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these
files. This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior
(`alpaca.py buy` refuses to submit while the circuit breaker is active). Keep the
`key: value` format exactly. Prose goes underneath.

⚠⚠ **KEEP `last_run` TO ONE LINE.** Compacted from 324 KB on 11-13, regrew ×7.8, compacted again
11-20 (to 9,112 B) and regrew ×2.1 by 12-01. The 11-27 review flagged this as recurring error 8
and asked the human for a hard cap. **This seat holds `last_run`/`prior_run` to one sentence each
AND shrank this file from 19,269 B to 17,141 B — **−12%, measured, not "roughly half"** — by
choice; the only retention lever an agent legitimately owns is the file it rewrites. ⚠ **A 12%
trim does not reverse a ×2.1 regrowth, and saying so is the point.**** **A value needing a paragraph belongs in
`journal.md`.**

```
last_run: 2026-12-01 11:42 ET 3-midday-management — selftest 5/5 exit 0, market OPEN, ledger and Alpaca agree on ZERO open satellite positions so Steps 2-5 had no operand and no exit was taken or due, nothing non-terminal in order history (re-pulled), core in band 69.13%, breaker INACTIVE 0/3, cap 0/3.
prior_run: 2026-12-01 08:36 ET 2-market-open-execution — selftest 5/5 exit 0, but fired ~59 min early into PRE-MARKET so the market-closed skip was logged and NO ORDERS WERE PLACED, which cost nothing because the plan carried zero intents, core was established and the sleeve in band.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.13
satellite_pct: 0.0
cash_pct: 30.87
open_thesis_ids: none
```

---

## Where things stand (2026-12-01, midday management run — NOTHING TO MANAGE)

- ✅ **MARKET OPEN, AND READ OFF THE DATES RATHER THAN THE BOOLEAN.** `clock` 11:42:02 ET,
  `is_open: **true**`, `next_open` **2026-12-02T09:30**, `next_close` **2026-12-01T16:00**.
  `next_open` on **tomorrow's** date is the mid-session signature; TRUE has one meaning, FALSE has
  three. **No market-closed skip was owed.** Session has ~4h18m left.
- ⚠ **THE RUN FIRED 11:42 FOR A 12:30 SLOT — ~48 MIN EARLY — AND FOR *THIS* ROUTINE THAT WAS
  HARMLESS, WHICH IS A FACT ABOUT THE SLOT, NOT A RETRACTION OF CARRY-FORWARD 1.** The whole
  12:30 window sits inside the session, so a 48-minute lead lands mid-session too and an exit
  could still have been executed. **Contrast routine 2 this morning: its 59-minute lead crossed
  the bell, which is what made that one a hard skip.** Early firing is now recorded on 11-24,
  11-25, 11-26, 11-27, 11-30 and three times today.
- ✅ **ZERO OPEN SATELLITE POSITIONS — ASSERTED FROM BOTH SIDES, NOT FROM `state.md`.** Ledger:
  `grep -ci 'status: *open'` on `positions.md` → **0**, and the only `status:` values in the file
  are `ABSENT` (×4) and prose quotes of the 09-03 core fill's `status: filled` (×7) — **no
  position block exists.** Live: `positions` returns **exactly one row**, VOO 99.046311231 sh @
  706.74 avg entry, the §2 core — **§5-exempt and deliberately untracked in that file.** The two
  sides agree. **Per Step 1 there is nothing to manage; this seat did not go looking for
  something to do.**
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING — 92nd absent seat, 88th absent date** (count
  inherited and incremented, not independently re-derived). §5.1 no invalidation string, §5.2 no
  `timing_window`, §5.3 no `entry_price`, §5.4 no `highest_close`. ⚠⚠ **ABSENT is a third state,
  distinct from current-and-unchanged and from stale, and the §5 machinery remains unproven code
  after 88 dates.**
- ✅ **STEP 2 HIGH-WATER REPAIR HAD NO OPERAND, AND THAT IS NOT THE SAME AS "THE MARKS WERE
  FRESH".** `grep -ci '^ *highest_close' positions.md` → **0**: **no `highest_close` field exists
  anywhere in the file**, so there was no `(as of …)` date to compare against the last trading day
  and **no `bars` backfill call was owed or spent.** The failure mode Step 2 exists to catch — a
  stale mark silently disabling §5.4 — **cannot be present, because the field is not present.**
- ✅ **STEP 3 TOOK NO PERPLEXITY CALL AND OWED NONE.** §5.1 needs an `invalidation` string and a
  company name to put in the query; **there is no holding, so there is no name.** **Zero queries
  spent on position review.** A call here would have been a query about nothing.
- ✅ **STEP 4 EXECUTED NOTHING AND NOTHING SHOULD HAVE EXECUTED — SAID AFTER CHECKING, NOT
  ASSUMED.** No rule triggered because no rule had an operand. **Nothing is being held through a
  breach**, and **nothing was due and skipped.** ⚠ This is the line the routine's Output section
  asks to lead with, and today it is genuinely empty.
- ✅ **NOTHING IN LIMBO (§7) — OBSERVED AT THIS SEAT, NOT INFERRED.** `orders --status all`
  **re-pulled**: the account holds **exactly one order in its entire history** — `d177d8f0`
  2026-09-03, VOO, notional 70000, `status: **filled**`, `filled_qty` 99.046311231 @ 706.74,
  `canceled_at`/`failed_at`/`expired_at` all null. **Nothing non-terminal, nothing partial.**
  **Nothing closed**, so `consecutive_closed_losses` stays **0**, breaker **INACTIVE**, **no
  `circuit-breaker` alert owed.**
- ✅ **NO UNEXECUTED INTENT WAS STRANDED BY THIS MORNING'S SKIP — CHECKED RATHER THAN ASSUMED.**
  `plan_today.md` is dated **2026-12-01** and carries **"NO SELL INTENTS ARE QUEUED"**, zero BUY
  intents and **"NO REBALANCE INTENT IS QUEUED"**. ⚠ **Worth checking even though this routine is
  exits-only: had a SELL intent been queued and skipped at 08:36, this run is the one path that
  could legitimately still execute it.** It was vacant.
- **§2 band IN BAND, edges re-solved from raw qty and cash, basis named.** Core **69.1326%** ·
  satellite **0.0000%** · cash **30.8674%** · `core_in_band: true` · `rebalance_needed: false`.
  Equity **$97,190.05** = core **$67,190.04615** (99.046311231 sh × **678.37**) + cash
  **$30,000.00**. ⚠ **678.37 is `positions.current_price` at 11:42 — A LIVE INTRADAY PRINT, NOT A
  CLOSE**, and **not eligible to stamp a `highest_close`**; the last official close is **672.82
  (2026-11-30, `bars --adjustment all`)**. The **65% floor breaks at VOO 562.5074** and the **75%
  ceiling at 908.6658** — **invariant while cash is $30,000 and the share count is unchanged**,
  hence unmoved from all three 11-30 seats and both earlier 12-01 seats. The **$842.99**
  `rebalance_delta` is dollars to the 70% **target** (0.70 × 97,190.05 = 68,033.03), **NOT a
  breach** — §2 rebalances on leaving the band. ⚠ **And this routine is exits-only: it could not
  rebalance even if one were owed.**
- ⚠ **FLOOR MARGIN WIDENED, COMPUTED AT THIS SEAT AND NOT INHERITED:** −16.8295% at 676.33 (08:36)
  → **−17.0796%** at 678.37 (11:42), **widened 0.2501pp**, because **VOO rose $2.04** and the floor
  is a fixed VOO *price* while cash and qty are fixed — so the gap tracks price in both dollars and
  percent. ⚠⚠ **Like-for-like with a caveat the morning comparisons did not carry: both legs are
  `positions.current_price`, but 678.37 is a LIVE SESSION print and 676.33 was pre-market.** Same
  field, different market state.
- ⚠⚠ **CORE −4.0142% IS NOT A §5 EVENT.** Unrealized **−$2,809.943849** on a **$69,999.989999**
  cost basis; `change_today` **+0.822%**, intraday **+$547.726101**. It **NARROWED 0.2887pp** from
  the 08:36 read (−4.3029%). §5 exempts core outright and §2 says core is not sold on news.
  **DO NOT SELL CORE.** ⚠ The routine's Step 3 says to take core out of the working list; **it was
  never in it.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-01)` → **2026-11-30**
  (imported from `common.py`, not hand-computed) = inherited `week_of`. **No reset owed.** Day 2 of
  the week, **full §6 cap of 3 available, 0 spent.** ⚠ **Not a cost and not a reason to spend it —
  and in any case this routine may not open a position.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed — there
  is no halt). Notes carry only the standing "manual Run now is indistinguishable from scheduled"
  line, otherwise **(none)**. `alerts.md` Open **(none)**, Resolved **(none)**. **No ClickUp alert
  posted** — a no-operand run is not one of the four triggers (`push-failure`,
  `guard-violation`, `selftest-abort`, `circuit-breaker`), and inventing a fifth at a seat would
  break the dedupe contract.

## What this run did

Ran the selftest; read `strategy.md` in full, `control.md`, `state.md`, `positions.md` (status and
field audit), `trade_log.md`, `alerts.md` and `plan_today.md`; pulled `clock`, `positions`,
`sleeves` and **`orders --status all`**; re-derived `week_anchor` from `common.py`; re-solved both
§2 band edges from raw qty and cash. **Placed no orders. Spent zero Perplexity queries. Spent zero
`bars` calls.**

- **Step 0, selftest: PASSED 5/5, exit 0** (equity 97,192.03, `trading_blocked=False`).
- **Step 1, market check: OPEN.** Ledger and Alpaca reconciled → **zero open satellite positions.**
- **Step 2, high-water repair: NO OPERAND** — no `highest_close` field exists; no backfill owed.
- **Step 3, §5 evaluation: NO OPERAND on all four rules.** No Perplexity call owed; core exempt.
- **Step 4, exits: NONE TAKEN, NONE DUE.** No `trade_log.md` entry — no order reached a terminal
  state because none was submitted, and an entry here would record an intention, which §7 forbids.
- **Step 5, update what was not sold: NO OPERAND** — no `sell_rule_status` to refresh.
- **Step 6, commit: done.**
- ⚠⚠ **NO `positions.md` BLOCK WAS WRITTEN, DELIBERATELY.** The file is **~400 KB holding ZERO
  open positions**; appending another "nothing to manage" reconciliation block is the exact
  failure carry-forward 2 has now asked the human about **seven times**. **This seat declined to
  grow the file by a block that records nothing.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — THE MARKET-STATE-VS-SCHEDULE BUG FAMILY. FOUR OF FIVE ROUTINES AFFECTED;
   PROMPT/SCHEDULE QUESTION, NOT SELF-SERVICED.** The common root cause is **"the boolean was
   trusted instead of the dates."** Two live instances:
   **(a) Early firing reached routine 2 this morning** — 08:36 for an 09:35 slot, before the bell,
   so the run could not trade and correctly exited. ⚠⚠ **A plan routine 2 fails to execute is not
   deferred to tomorrow: the Step 2 staleness gate kills it for being dated yesterday, by design.**
   So the cost path is **a researched, gate-passing BUY intent silently discarded**, with the next
   seat seeing only a stale plan. Today that cost was **zero** because the plan held zero intents
   and the sleeve was in band — a fact about today, not reassurance. **Candidate fix is a guard,
   not a re-schedule: have routine 2 compare `next_open` to now and, when the bell is minutes away
   and intents exist, say so loudly rather than exiting into a skip that reads identical to a
   holiday.** ⚠ **An agent must not grant itself a trading window it was not given.**
   **(b) Routine 4 still has no session-over guard** — carried unresolved from 11-30. Its Step 2
   stamps closing marks but **never verifies the session ended**; its only market-state branch is
   the holiday one keyed on `is_open: false`, so a mid-session seat reads `is_open: true` and
   **falls through into Step 2.** Fix: stamp only when `is_open: false` **and** `next_open` is on a
   later date, and make `is_open: true` an explicit **abort-Step-2** branch. ⚠⚠ **Cost: a live
   intraday print written as `highest_close` with a FRESH DATE — which also tells this midday
   routine's Step 2 that the mark is current, so the error is doubled and silent — and a too-high
   mark fails in the direction of SELLING (§5.4 exits a position that never fell).**
   ⚠ Per `control.md`, manual "Run now" is indistinguishable from scheduled in run logs, so early
   firing is **recorded, NOT diagnosed as a schedule fault.**
2. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH IS THE STANDING SYSTEMIC FINDING AND STILL NEEDS A RETENTION
   RULE. SEVEN ASKS NOW, NONE ACTIONED.** `positions.md` **~400 KB holding ZERO open positions**;
   `research_log.md` **~453 KB, the largest contributor by growth rate**; `weekly_review.md`
   **442 KB, never archived**; `journal.md` **203 KB**; and a **hard one-line cap on `last_run`**,
   held by choice rather than by rule for the seventh run running. ⚠ **This seat appended nothing
   to `positions.md` and shrank `state.md` by **12%** (19,269 → 17,141 B) — that is the whole of the
   lever an agent legitimately has, and **it is not enough to offset the ×2.1 regrowth since the
   11-20 compaction.**** ⚠⚠ **The rejected theses are the most valuable output this system
   produces, which is exactly why the retention question cannot be answered by an agent trimming
   its own log.** **Human's call.**
3. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. OPEN ESCALATION, AND THE
   AGENT MUST NOT TOUCH IT.** Measured from the 11-20 trough anchor **VOO itself reads
   `priced_in: true` at +5.95%**, and **six of seven names rejected on 12-01 moved LESS than the
   index and were still flagged late.** §4 says *"moved more than 4% over the last five sessions
   **on this news**"* — the filter measures neither "on this news" nor anything relative.
   **Candidate fix: test the candidate's move MINUS VOO's over the identical window against the 4%
   threshold**, which would have read BKR at **+0.80pp**. ⚠ **Not self-serviced: no seat may lower
   a bar.** Tenth review running with this open.
   ⚠ **Window mechanics, verified in code at the 08:36 seat and not re-checked here:**
   `session_move` calls `get_bars(symbol, sessions + 1)`, so `--sessions 5` spans **six closes /
   five intervals** and the left edge sits **six** trading days back. **11-20 remains the anchor
   until today's close enters the data, i.e. the 12-02 seat.**
4. ⚠⚠ **`highest_close` IS STILL UNSTAMPED, AND THE FIRST STAMP'S BASIS RULE IS UNCHANGED.**
   Official `bars --adjustment all` closes only, **one basis, one call**; **re-pull the whole
   window each run and take the max from that single pull.** **Never** `positions.current_price`
   (**678.37** here, a live print), **never** `positions.lastday_price`, **never** a bar pulled
   while `is_open: true`. Two supporting facts: **(a)** the two endpoints disagree by **$0.02** on
   the same 11-30 close (`lastday_price` 672.84 vs `bars` 672.82) — neither wrong to two decimals,
   which is the point; **(b)** the 09-28 VOO ex-dividend silently multiplied **every** prior close
   by **0.997432** with no field announcing it, and a pre-ex mark compared against a post-ex close
   manufactures a phantom drawdown equal to the dividend. ⚠ A **2%-yielding name gives away a
   fifth of a 10% trailing stop's width per year** to that artifact. **Record the basis with the
   mark.**
   ⚠ **Related, and it did NOT materialise on 11-30:** a partial bar is structurally
   indistinguishable from a settled one, and the 11-30 close seat read its own bar ~59 min early.
   Re-pulled after the session: 11-30 returns `c: 672.82, v: 85,472, n: 2,098` — **byte-identical**,
   simply a thin session. **That vindicates the 11-30 mark; it does not retire the rule.**
5. ⚠ **THE FUNNEL: 324 theses, 0 accepted, 117 days.** Unchanged — **this routine writes no
   theses.** MU (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis this account
   has produced; 12-01's BKR (`T-2026-12-01-01`) is the closest since, and **what it lacked was a
   disclosed contract value and a disclosure date inside the window — both sourcing facts, not
   judgment calls.** Whether the *search* should change is a `strategy.md` question.
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT —
   AND THAT EXTENDS TO INHERITED AND ALREADY-CORRECTED ONES.** ⚠ **Applied at this seat:** band
   edges **re-solved** from qty and cash (562.5074 / 908.6658, both inputs unchanged); the floor
   margin **recomputed** across 676.33 → 678.37 and found to have **WIDENED**, the opposite of the
   08:36 seat's finding, because the price moved the other way; the core's drawdown **narrowing**
   computed rather than assumed; and ⚠⚠ **"§5 passed on all four rules" was COMPUTED AND
   REJECTED** — with no position there is no operand, and **absent is not a pass.** The sentence
   that survived is the narrower one: **nothing was due, and nothing was skipped.**
7. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
   **Not recoverable.** Carried so the count is never quietly reconciled.
