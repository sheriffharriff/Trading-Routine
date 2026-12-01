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
last_run: 2026-12-01 08:36 ET 2-market-open-execution — selftest 5/5 exit 0, but the run FIRED ~59 MIN EARLY INTO PRE-MARKET (`is_open: false`, `next_open` 09:30 TODAY) so per Step 1 the market-closed skip was logged and NO ORDERS WERE PLACED, which cost nothing because the plan carried zero intents, core was already established and the sleeve was in band at 69.07%, breaker INACTIVE 0/3, cap 0/3.
prior_run: 2026-12-01 07:02 ET 1-premarket-research — selftest 5/5 exit 0, ledger reconciled and agrees (0 satellite both sides), 5 theses written and 0 accepted so no BUY/SELL/REBALANCE intents, core in band 69.09%, breaker INACTIVE 0/3, cap 0/3.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.07
satellite_pct: 0.0
cash_pct: 30.93
open_thesis_ids: none
```

---

## Where things stand (2026-12-01, market-open execution run — SKIPPED, MARKET CLOSED)

- ⚠⚠ **THE RUN OF RECORD: ROUTINE 2 FIRED AT 08:36 ET FOR A 09:35 SLOT — ~59 MINUTES EARLY, WHICH
  IS BEFORE THE BELL.** `clock` **08:36:02**, `is_open: **false**`, `next_open`
  **2026-12-01T09:30:00-05:00**, `next_close` **2026-12-01T16:00:00-05:00**. ⚠ **Read off the DATES,
  not the boolean: FALSE has three meanings (holiday, pre-market, post-bell), TRUE has one.** Both
  fields carry **today's** date and `next_open` is **54 minutes in the future** — that is the
  **pre-market** signature, **not a holiday.** Per the routine's Step 1, *"if the market is closed,
  log the skip in `state.md`, commit, and exit successfully"* — **done, and NO ORDERS WERE PLACED.**
  §7 forbids trading when the market is closed.
- ✅ **AND IT COST NOTHING TODAY — SAID AFTER CHECKING EACH EXEMPT PATH, NOT ASSUMED.** The three
  things that could have been owed at 09:35 were all **no-ops before the clock mattered**:
  **(a)** `plan_today.md` carries **ZERO intents** — no BUY to revalidate, no SELL to execute, and
  routine 2 is forbidden to originate one; **(b)** Step 3 core bootstrap **does not apply**,
  `core_established: true` since 2026-09-03; **(c)** Step 7 rebalance **is not owed**, core
  **69.07%** sits inside the 65–75% band. ⚠⚠ **Steps 3 and 7 are the two paths EXEMPT from the
  staleness gate, and therefore the two that a closed market can actually cost. Both were vacant.
  It is specifically NOT true that this early firing lost a trade or a rebalance.**
- ⚠⚠ **BUT THE EXPOSURE IS NEW AND IT IS NOT BENIGN IN GENERAL — SEE CARRY-FORWARD 1.** Early
  firing has now been recorded on 11-24, 11-25, 11-26, 11-27, 11-30 and twice today, and every
  prior instance hit a routine that **places no orders.** **Today it hit the ONLY routine that
  can.** On a day with a live BUY intent this exact offset skips it, and **tomorrow's Step 2 staleness
  gate then kills the plan for being dated yesterday — the intent is not deferred, it is
  destroyed.** **Zero intents today is luck, not protection.**
- ✅ **STALENESS GATE PASSED — the plan is TODAY'S.** `plan_date: **2026-12-01**` =
  today ET, `generated_by: 1-premarket-research`, `market_open_today: yes`. ⚠ **The gate passing is
  what makes the closed-market skip the only thing that stopped execution today** — had the plan
  been stale, Steps 3 and 7 would still have been owed and still been vacant.
- ✅ **LEDGER RECONCILED AND AGREES — nothing to fix before trading, and nothing traded.**
  `grep -ci 'status: *open'` on `positions.md` → **0** (and no other `status:` variant exists in
  the file); live `positions` returns **exactly one row** (VOO 99.046311231 sh @ 706.74 avg entry),
  the §2 core, **§5-exempt and deliberately untracked there.**
- ✅ **NOTHING IN LIMBO (§7) — OBSERVED THIS TIME, NOT INFERRED.** ⚠ **`orders --status all` WAS
  re-pulled at this seat**, closing the inference the last three seats carried: the account holds
  **exactly one order in its entire history** — `d177d8f0` 2026-09-03, VOO, notional 70000,
  `status: **filled**`, `filled_qty` 99.046311231 @ 706.74, `canceled_at`/`failed_at`/`expired_at`
  all null. **Nothing non-terminal, nothing partial, nothing to reconcile.** **Nothing closed**, so
  `consecutive_closed_losses` stays **0**; breaker **INACTIVE**; **no `circuit-breaker` alert owed.**
- **§2 band IN BAND, edges re-solved from raw qty and cash, basis stated.** Core **69.07%** ·
  satellite **0.0000%** · cash **30.93%** · `core_in_band: true` · `rebalance_needed: false`.
  **NO REBALANCE PLACED OR OWED.** Equity **$96,987.99** = core **$66,987.991675**
  (99.046311231 sh × **676.33**) + cash **$30,000.00**. ⚠ **676.33 is `positions.current_price` at
  08:36 — A PRE-MARKET PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`**; the
  last official close is **672.82 (2026-11-30)**. The **65% floor breaks at VOO 562.5074** and the
  **75% ceiling at 908.6658** — **invariant while cash is $30,000 and the share count is
  unchanged**, hence unmoved from all three 11-30 seats and from this morning's 07:02 seat — which
  from 676.33 is **−16.8295%** and **+34.3524%**. The **$903.60** `rebalance_delta` is dollars to
  the 70% **target** (0.70 × 96,987.99 = 67,891.59), **NOT a breach.** ⚠ **DO NOT READ IT AS ONE.**
- ⚠ **FLOOR MARGIN NARROWED, AND THIS COMPARISON *IS* LIKE-FOR-LIKE — WHICH THE LAST TWO SEATS'
  WAS NOT.** −16.9240% at 677.13 (07:02) → **−16.8295%** at 676.33 (08:36): **narrowed 0.0945pp.**
  The floor is a fixed VOO *price* while cash and qty are fixed, so the gap tracks the price, and
  **VOO ticked DOWN $0.80 between the two reads.** ⚠⚠ **Both legs are `positions.current_price`
  pre-market prints taken the same way 94 minutes apart, so unlike the 11-30→12-01 comparison this
  one is a valid delta — stated because the preceding seats had to flag theirs as invalid.**
- ⚠⚠ **CORE −4.3029% IS NOT A §5 EVENT.** Unrealized **−$3,011.998324** on a **$69,999.989999**
  cost basis; `change_today` **+0.519%**, intraday **+$345.671626**. It **WIDENED 0.1129pp** from
  the 07:02 read (−4.1900%) — **also like-for-like, same basis, same pre-market character.** §5
  exempts core outright; §2 says core is not sold on news. **DO NOT SELL CORE.**
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING — 91st absent seat, 88th absent date.** §5.1 (no
  invalidation string to read, so **no `perplexity.py` call made or owed**), §5.2 (no
  `timing_window`), §5.3 (no `entry_price`), §5.4 (no `highest_close`) are all **absent, and absent
  is not a pass.** **ABSENT is a third state, distinct from current-and-unchanged and from stale.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-01)` → **2026-11-30**
  (imported from `common.py`, not hand-computed) = inherited `week_of`. **No reset owed.** Day 2 of
  the week, **full §6 cap of 3 available, 0 spent.** ⚠ **Not a cost and not a reason to spend it.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (and none needed —
  there is no halt to clear). Notes carry only the standing "manual Run now is indistinguishable
  from scheduled" line, otherwise **(none)**. `alerts.md` Open **(none)**, Resolved **(none)**.
  **No ClickUp alert posted — a closed-market skip is not one of the four alert triggers**
  (`push-failure`, `guard-violation`, `selftest-abort`, `circuit-breaker`), and inventing a fifth
  at a seat would break the dedupe contract.

## What this run did

Ran the selftest; read `strategy.md` in full, `control.md`, `state.md`, `plan_today.md`,
`positions.md` (status audit), `research_log.md` (via the plan's thesis table), `trade_log.md` and
`alerts.md`; pulled `clock`, `sleeves`, `positions`, **`orders --status all`**, one
`bars --days 14 --adjustment all` window and one `move` call; re-derived `week_anchor` from
`common.py`; re-solved both §2 band edges; **read the `move` window semantics out of
`scripts/alpaca.py` rather than inferring them.** **Placed no orders.**

- **Step 0, selftest: PASSED 5/5, exit 0** (equity 96,987.99, `trading_blocked=False`).
- **Step 1, market check: CLOSED — PRE-MARKET.** Run fired ~59 min early. **Skip logged here, as
  the routine instructs. This is where the run ended for execution purposes.**
- **Step 2, staleness gate: PASSED**, `plan_date` = today. Not the binding constraint today.
- **Step 3, core bootstrap: N/A**, `core_established: true`.
- **Steps 4–6, exits / revalidation / buys: NO OPERAND.** Zero SELL intents, zero BUY intents.
- **Step 7, rebalance: NOT OWED**, core in band at 69.07%.
- **Step 8, commit: done.**
- **No `trade_log.md` entry** — nothing was submitted, so there is no terminal state to record; an
  entry here would record an intention, which §7 forbids.
- ⚠⚠ **NO `research_log.md` ENTRY AND NO `positions.md` BLOCK WERE WRITTEN, BOTH DELIBERATELY.**
  The log entry §Step 5 calls for is owed **for a BUY intent skipped on the priced-in check** —
  **there were no BUY intents, so there is no thesis ID to log a skip against**, and writing one
  would fabricate a decision this seat never faced. And `positions.md` is **~400 KB holding ZERO
  open positions**; **appending another reconciliation block to it is the exact failure
  carry-forward 5 has asked the human about five times.** ⚠ **This seat declined to grow the file
  by a block that records nothing.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — EARLY FIRING HAS NOW REACHED THE ONE ROUTINE WHERE IT CAN DESTROY A
   DECISION, AND TODAY'S MISS WAS FREE ONLY BY LUCK. PROMPT/SCHEDULE QUESTION, NOT SELF-SERVICED.**
   Routine 2 fired **08:36 for a 09:35 slot**; the bell is 09:30, so **the run cannot trade, and
   the routine correctly makes it exit.** Every earlier instance (11-24 … 11-30, and this
   morning's routine 1 at 07:02) landed on a routine that **places no orders**, which is why this
   has been logged as benign five times. ⚠⚠ **That reasoning does not transfer: routine 2 is the
   only run that opens positions, and a plan it fails to execute is not deferred to tomorrow — the
   Step 2 staleness gate kills it for being dated yesterday, by design.** So the cost path is
   **a researched, four-part-complete, gate-passing BUY intent silently discarded**, with the next
   seat seeing only a stale plan. ⚠ **Today that cost was zero because the plan carried zero
   intents and the sleeve was in band — stated as a fact about today, not as reassurance.** Per
   `control.md`, manual "Run now" is indistinguishable from scheduled in run logs, so **this is
   recorded, NOT diagnosed as a schedule fault.** **The candidate fix is a guard, not a
   re-schedule: have routine 2 compare `next_open` to now and, when the bell is minutes away and
   intents exist, say so loudly rather than exiting quietly into a skip that reads identical to a
   holiday.** ⚠ **An agent must not add itself a trading window it was not given — the human's
   call.**
2. ⚠⚠ **CORRECTION TO THE 12-01 PRE-MARKET SEAT, VERIFIED IN CODE: THE PRICED-IN ANCHOR HAS **NOT**
   ROLLED OUT, AND THE PREDICTION WAS OFF BY ONE SESSION.** That seat wrote that 11-20 would leave
   the window "within a day or two" and VOO's reading would fall to ~+1.33%. **Re-pulled at this
   seat: `move --symbol VOO --sessions 5` still returns `from_close: **635.01**` (the 11-20 trough),
   `move_pct: **5.95**, `priced_in: **true**` — unchanged.** ⚠ **Cause, read out of
   `scripts/alpaca.py:166-167` rather than inferred: `session_move` calls
   `get_bars(symbol, sessions + 1)`, so `--sessions 5` spans **SIX closes / five intervals**, and
   the left edge sits **six** trading days back, not five.** The last six closes are 11-20, 11-23,
   11-24, 11-25, 11-27, 11-30 — **11-20 is still the anchor and will remain so until today's close
   enters the data, i.e. the 12-02 seat.** ⚠ **The code is internally consistent (5 sessions of
   movement = 5 intervals); the error was the prior seat's reading of the window, not the script.**
   **Carry-forward 1 of that seat — the missing benchmark leg — stands entirely, and is now one
   session longer-lived than advertised.**
3. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. INHERITED UNCHANGED, STILL
   AN OPEN ESCALATION, AND THE AGENT MUST NOT TOUCH IT.** Measured from the 11-20 anchor **VOO
   itself reads `priced_in: true` at +5.95%**, and **six of seven names rejected on 12-01 moved
   LESS than the index and were still flagged late.** §4 says *"moved more than 4% over the last
   five sessions **on this news**"* — the filter measures neither "on this news" nor anything
   relative. **Candidate fix: test the candidate's move MINUS VOO's over the identical window
   against the 4% threshold**, which would have read BKR at **+0.80pp**. ⚠ **Not self-serviced: no
   seat may lower a bar.** Tenth review running with this open.
4. ⚠ **THE 11-30 BAR WAS NOT PARTIAL — CHECKED, AND THE STANDING WORRY DID NOT MATERIALISE THERE.**
   Carry-forward 8 warned that a partial bar is structurally indistinguishable from a settled one,
   and the 11-30 close seat read its own bar **~59 min before the bell** — the exact setup for a
   bad mark. **Re-pulled now that the session is long over: 11-30 returns `c: 672.82, v: 85,472,
   n: 2,098` — byte-identical to what that seat recorded.** 11-30 was simply a **thin session**
   (against 250,937/5,353 on 11-20 and 53,677/1,486 on the 11-27 half day), not a truncated read.
   ⚠ **This vindicates the 11-30 mark; it does NOT retire the rule.** No `highest_close` was owed
   on either date, so nothing turned on it — **the check cost one call and bought a fact.**
5. ⚠ **NEW, SMALL, AND IT SUPPORTS THE ONE-BASIS RULE: TWO ALPACA ENDPOINTS DISAGREE BY $0.02 ON
   THE SAME CLOSE.** `positions.lastday_price` returns **672.84**; `bars --adjustment all` returns
   **672.82** for 2026-11-30. ⚠ **Neither is wrong to two decimals, and that is the point —
   `highest_close` must come from official `bars` closes, one basis, one call**, never from a
   positions-endpoint field that looks like a close and is not one. The 09-28 VOO ex-dividend
   already moved every prior close by **0.997432** with no field announcing it; a silent two-cent
   endpoint skew is the same hazard in miniature.
6. ⚠⚠ **CORPUS GROWTH IS THE STANDING SYSTEMIC FINDING AND STILL NEEDS A RETENTION RULE FROM THE
   HUMAN. SIX ASKS NOW, NONE ACTIONED.** `positions.md` **~400 KB holding ZERO open positions**;
   `weekly_review.md` **441 KB, never archived**; `research_log.md` **~453 KB and the largest
   contributor by growth rate**; and a **hard one-line cap on `last_run`**, held to one sentence
   here **by choice, not by rule**, for the sixth run running. ⚠ **This seat shrank nothing and
   appended nothing to `positions.md` — the only lever an agent legitimately has.** ⚠⚠ **The
   rejected theses are the most valuable output this system produces, which is exactly why the
   retention question cannot be answered by an agent trimming its own log.** **Human's call.**
7. ⚠ **THE FUNNEL: 324 theses, 0 accepted, 117 days.** Unchanged — **this routine writes no
   theses.** MU (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis this account
   has produced; 12-01's BKR (`T-2026-12-01-01`) is the closest since, and **what it lacked was a
   disclosed contract value and a disclosure date inside the window — both sourcing facts, not
   judgment calls.** Whether the *search* should change is a `strategy.md` question.
8. ⚠ **ROUTINE 4 STILL HAS NO SESSION-OVER GUARD — CARRIED UNRESOLVED FROM 11-30. FOR THE HUMAN,
   PROMPT FIX.** Its Step 2 stamps closing marks but **never verifies the session ended**; its only
   market-state branch is the **holiday** one keyed on `is_open: false`, so a mid-session seat reads
   `is_open: true` and **falls through into Step 2.** Fix: **read the DATES, not the boolean** —
   stamp only when `is_open: false` **and** `next_open` is on a later date, and treat
   `is_open: true` as an explicit **abort-Step-2** branch. ⚠ **Cost on a different day: a live
   intraday print written as `highest_close` with a FRESH DATE, which also tells the midday
   backfill the mark is current — doubled and silent — and a too-high mark fails in the direction
   of SELLING (§5.4 exits a position that never fell).** ⚠⚠ **This is the SAME root cause as
   carry-forward 1 — four of the five routines now have a known market-state-vs-schedule
   mismatch, and the family of bugs is "the boolean was trusted instead of the dates."** **Not
   self-serviced.**
9. ⚠⚠ **`highest_close` IS STILL UNSTAMPED AND THE FIRST STAMP'S BASIS RULE IS UNCHANGED.** Official
   `bars` closes only, **one basis, one call** — **never** `positions.current_price` (**676.33**
   here), **never** `positions.lastday_price` (see carry-forward 5), and **never** a bar pulled
   while `is_open: true`. ⚠ **Re-pull the whole window each run and take the max from that single
   pull.**
10. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT —
    AND THAT EXTENDS TO INHERITED AND TO ALREADY-CORRECTED ONES.** ⚠ **Applied at this seat:** band
    edges **re-solved** from qty and cash (562.5074 / 908.6658, both inputs unchanged); the floor
    margin **recomputed** across 677.13 → 676.33, found to have **NARROWED**, and **flagged as
    like-for-like with the basis named** — the opposite finding from this morning's seat, because
    the price moved the other way; the core's **widening** computed rather than assumed; the
    pre-market seat's anchor-rollout prediction **re-tested and found wrong**, with the cause read
    out of the source rather than guessed; and ⚠⚠ **the sentence "the early firing cost us a
    trade" was COMPUTED AND REJECTED** — the plan held zero intents and the sleeve was in band, so
    all three exempt paths were vacant. **The sentence that survived instead is the narrower and
    more useful one: it cost nothing today, and the exposure it reveals is real.**
11. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
    **Not recoverable.** Carried so the count is never quietly reconciled.
