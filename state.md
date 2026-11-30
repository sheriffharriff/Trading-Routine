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
last_run: 2026-11-30 11:41 ET 3-midday-management — selftest 5/5 exit 0, market OPEN (`is_open: true`, closes 16:00), zero open satellite positions against one VOO core row so Steps 2–5 had NO OPERAND; no exits, no backfills, no orders, core in band at 68.9310% with the 65% floor a further −16.29% away, breaker INACTIVE 0/3, cap 0/3.
prior_run: 2026-11-30 08:36 ET 2-market-open-execution — selftest 5/5 exit 0, fired ~59 min early into PRE-MARKET, plan_date 2026-11-30 passed the staleness gate carrying ZERO intents, executed nothing, core in band at 68.9016%, ledger reconciled 0 open blocks vs one VOO core row.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.93
satellite_pct: 0.0
cash_pct: 31.07
open_thesis_ids: none
```

---

## Where things stand (2026-11-30, midday management run, nothing to manage)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true` · `HALT_CLEARED_AT: none` · `control.md`
  Notes carry only the standing "manual Run now is indistinguishable from scheduled" line and
  otherwise **(none)** · `alerts.md` Open incidents **(none)**, Resolved **(none)**. **Nothing
  SYSTEMIC to flag.** No ClickUp alert was posted: nothing met an alert trigger.
- ✅ **THE MARKET WAS OPEN AT THIS SEAT — THE FIRST RUN TODAY THAT OBSERVED IT.** `clock`
  **11:42:10 ET**, `is_open: **true**`, `next_close` **2026-11-30T16:00:00-05:00**, `next_open`
  **2026-12-01T09:30:00-05:00**. ⚠ **This settles, by observation rather than by schedule, the
  question the 08:36 seat could only answer from `next_open`:** today is a live full session, and
  the pre-market run's refusal to log it as a market-closed skip was correct. **Observed, not
  inferred.**
- ⚠ **This run fired 11:41 ET for a 12:30 ET slot, ~49 min early — the seventh consecutive
  session at a ~45–60 min offset.** Per `control.md` Notes, manual invocations are
  indistinguishable from scheduled ones, so **this is recorded, not diagnosed as a schedule
  fault.** ⚠ **Unlike the 08:36 seat, the offset cost nothing here:** firing early inside an open
  session leaves every §5 action available, so there was no poll-or-exit question to answer.
- ⚠⚠ **STEPS 2 THROUGH 5 HAD NO OPERAND. THERE WERE ZERO OPEN SATELLITE POSITIONS.**
  `grep -ci 'status: *open'` on `positions.md` → **0**, against a live `positions` call returning
  **exactly one row** (VOO 99.046311231 sh @ 706.74 avg entry), which is the §2 core and **§5-exempt
  outright.** §5 evaluates satellite positions; **this account holds none.** Per the routine's own
  Step 1 branch: noted, committed, exited. **No search was conducted for something to do.**
- ⚠⚠ **THE §5.4 HIGH-WATER BACKFILL BRANCH WAS NOT EXECUTED, AND THE REASON IS ABSENCE, NOT
  CURRENCY.** `positions.md` contains **no `highest_close` field and no `(as of …)` date** for any
  position — the three `STATUS: ABSENT` markers in the file are the ledger saying so. ⚠ **ABSENT
  is a third state, distinct from current-and-unchanged and from stale**, and it is the one state
  in which there is nothing to compare against the last trading day. **No `bars` call was made at
  this seat and none was owed.** The dangerous case the routine warns about — a stale mark that
  silently disables the trailing stop — **cannot arise on a field that does not exist on a
  position that does not exist.**
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING — still the 88th absent date, not the 89th.** Today
  was already counted at the 08:36 seat; **this is the same date, so the counter does not move.**
  §5.1 (no invalidation string to read, so **no `perplexity.py` call was made or owed**), §5.2 (no
  `timing_window` deadline), §5.3 (no `entry_price`), §5.4 (no `highest_close`) are all **absent,
  and absent is not a pass.** Across three routines today, §5.1–§5.4 and the backfill branch
  remain **unexecuted code.**
- **§2 band IN BAND, computed at this seat from raw quantity and cash, basis stated.** Core
  **68.9310%** · satellite **0.0000%** · cash **31.0690%** · `core_in_band: true` ·
  `rebalance_needed: false`. Equity **$96,559.121147** = core **$66,559.121147**
  (99.046311231 sh × **672.00**) + cash **$30,000.00**. ⚠ **672.00 is `positions.current_price`
  at 11:42 — A LIVE INTRADAY PRINT, NOT A CLOSE.** That is the correct basis for a midday band
  read and **the right mark for this seat in a way it was not for the 08:36 one**, but it is still
  not a close and is **not eligible to stamp a `highest_close`** if one is ever owed.
- ✅ **Band edges re-solved from scratch, not inherited.** With cash fixed at $30,000 and qty
  unchanged, the **65% floor breaks at VOO 562.5074** and the **75% ceiling at 908.6658** — from
  672.00 that is **−16.2935%** and **+35.2181%**. ⚠ **The floor margin TIGHTENED from the 08:36
  seat's −16.1788% only because VOO rose**, which moves the core further *above* the floor in
  dollars while shrinking the quoted percentage gap; **direction checked before the word was
  written.** The **$1,032.26** `rebalance_delta` is distance to the 70% **target** (VOO 706.7401,
  which is also the entry price), **not a breach.** §2 rebalances on leaving the band.
- ⚠⚠ **CORE −4.9160% IS NOT A §5 EVENT.** Unrealized **−$3,440.87** on a **$69,999.99** cost
  basis; inception **−3.4408%** from $100,000. It **narrowed 0.1297pp** from the 08:36 read
  (−5.0457%) on **$218.89 of intraday gain**, `change_today` **+0.33%**. ⚠ **The two legs are
  different bases** — pre-market print then live intraday print — so that comparison is
  directionally sound but **not like-for-like, and is not offered as one.** §5 exempts core
  outright and §2 says core is not sold on news. **DO NOT SELL CORE.**
- ✅ **Nothing in limbo (§7).** `orders --status all` → **one order in the account's entire
  history**, the 2026-09-03 VOO core buy, `"status": "filled"`. **No non-terminal order exists**,
  so nothing from this seat or any prior one needed verification, and **no `order --id` re-check
  was owed.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-11-30)` → **2026-11-30**
  (imported from `common.py`, not hand-computed) = inherited `week_of`. **No reset owed.** Day 1
  of a fresh week, **full §6 cap of 3 available, 0 spent.** Thirteenth consecutive week in which
  the cap is live and unspent.

## What this run did

Ran the selftest; read `strategy.md` in full, `control.md`, `state.md`, `positions.md` (header and
status audit), `trade_log.md` and `alerts.md`; pulled `clock`, `positions`, `sleeves` and
`orders --status all`; re-derived `week_anchor` from `common.py`; re-solved both §2 band edges and
the core mark from the raw quantity and cash. **Placed no orders of any kind, and this routine is
forbidden to open one in any case.**

- **Step 0, selftest: PASSED 5/5.** Env, Alpaca (account ACTIVE, `trading_blocked=False`),
  Perplexity, ClickUp, control all ok.
- **Step 2, high-water repair: NO OPERAND.** No position, no `highest_close`, no `(as of …)` date.
  **Zero backfills performed, zero owed.**
- **Step 3, sell-rule evaluation: NO OPERAND ON ALL FOUR RULES.** The one live row is core and
  **§5 exempts it**, so it was taken out of the working list exactly as the routine instructs.
  **No invalidation research call was made** — there is no invalidation string to read verbatim,
  and a §5.1 query constructed without one would be a question about a position this account does
  not hold.
- **Step 4, exits: NOTHING TRIGGERED BECAUSE NOTHING WAS EVALUABLE.** No `sell` was constructed.
  Loss streak untouched at **0**; breaker stays **INACTIVE**; no `circuit-breaker` alert owed.
  ⚠ **No dry-run intent is being reported, because `TRADING_ENABLED` is `true` and nothing fired** —
  the routine's "a stop that should have fired and did not" branch has **no instance today.**
- **Step 5, update what was not sold: NO POSITION BLOCKS TO REFRESH.** ⚠⚠ **AND NOTHING WAS
  APPENDED TO `positions.md` THIS RUN, DELIBERATELY.** That file is **~392 KB holding ZERO open
  positions**; the 08:36 seat appended a short block to it with nothing to record either. **A
  routine with no operand owes the ledger no bytes.** See carry-forward 4.
- **No `trade_log.md` entry.** Nothing was submitted, so there is nothing with a terminal state to
  record. ⚠ **An entry written here would record an intention, which §7 forbids.**

**This is the third unhalted zero of the day, and the first one taken with the market observably
open.** Every §6/§7 gate was open — breaker **INACTIVE 0/3**, cap **0 of 3**, satellite **0%
deployed against $30,000 cash**, `TRADING_ENABLED: true`, no Notes, no alerts, nothing
non-terminal. ⚠⚠ **But none of that is a near-miss here, because this routine may not open a
position at all.** Exits only. **The correct output of a midday run with no satellite exposure is
nothing, and that is what it produced.**

## Carry forward

1. ⚠⚠ **THE ONE THING A FUTURE MIDDAY SEAT MUST NOT DO IS TREAT AN EMPTY LEDGER AS HEADROOM.**
   This seat sat on **$30,000 of undeployed satellite cash**, a full **0/3** weekly cap, an
   inactive breaker and a live open session — and the routine forbids it from buying anything.
   ⚠ **That restriction is the whole point of the 08:00/09:35 split:** every buy must sleep on a
   written thesis, and a midday entry would route around the one gate that enforces it.
   **`plan_today.md` is the only channel a buy may reach execution through, and this routine is
   not that execution.** Recorded because the temptation is structural, not occasional — it will
   be there on every run that finds nothing to sell.
2. ⚠⚠ **`highest_close` IS STILL UNSTAMPED, AND THE FIRST STAMP'S BASIS RULE IS UNCHANGED.** When
   a mark is first written it must come from official `bars` closes only, **one basis, one call** —
   **never** from `positions.current_price`, which is what both of today's seats had in hand
   (**671.08** pre-market, **672.00** intraday). ⚠ **Re-pull the whole window each run and take the
   max from that single pull**, rather than comparing today's close to a number stamped on an older
   adjustment basis; the 09-28 VOO ex-dividend showed every prior close moving by **0.997432** with
   no field changing to announce it, and the artifact **fails in the direction of selling.**
   ⚠ **No endpoint-disagreement instance is claimed today:** `lastday_price` **669.79** still
   differs from Friday's recorded close **670.00** by **0.21**, but **no `bars` call was made at
   this seat**, so 670.00 remains **carried, not re-pulled. Counter stays at 20.** The close
   routine owns the re-pull.
3. ⚠⚠ **THE FUNNEL: 319 theses, 0 accepted, 116 days — and this seat added no data to it.** A
   management routine cannot move that number in either direction; it is noted only so the count
   is not read as having stalled for a new reason today. **The binding constraint has moved for
   four consecutive research sessions** (11-24 part-2 materiality, 11-25 a hard filter, 11-27
   parts 1+2, 11-30 part 1), which is four observations that **neither the sourcing gate nor the
   priced-in threshold explains the 0-of-N record.** ⚠ Whether the *search* should change is a
   `strategy.md` question. **No seat may lower a bar. Flagged for the human, eight reviews
   running.** **MU remains the only four-part-complete sourced thesis this account has produced**
   (blocked twice on priced-in: −11.63% on 11-25, −6.66% on 11-30, still 2.66pp past an
   **absolute**-magnitude threshold).
4. ⚠⚠ **CORPUS GROWTH IS THE STANDING SYSTEMIC FINDING AND STILL NEEDS A RETENTION RULE FROM THE
   HUMAN. FOUR ASKS NOW, NONE ACTIONED.** `positions.md` **~392 KB holding ZERO open positions**;
   `weekly_review.md` **441 KB, never archived**; `research_log.md` **~429 KB and the largest
   single contributor by growth rate**; and a **hard one-line cap on `last_run`**, held to one
   sentence here **by choice, not by rule**, for the third run running. ⚠ **This seat wrote to
   exactly one memory file — `state.md` — and left `positions.md`, `research_log.md`,
   `trade_log.md` and `journal.md` untouched.** ⚠⚠ **The rejected theses are the most valuable
   output this system produces, which is precisely why the retention question cannot be answered
   by an agent trimming its own log.** **Human's call.**
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A NUMBER FROM INTENT BEFORE COMPUTING
   IT.** ⚠ **Applied at this seat:** the band edges were **re-solved** from qty and cash rather
   than inherited (562.5074 / 908.6658 unchanged because cash and qty are unchanged, but the
   **delta came out 1032.26, not the inherited 1059.60** — the mark moved); the floor margin was
   checked and found to have **tightened in percentage terms while improving in dollars**, and both
   halves were written; the core's **narrowing** was computed against the 08:36 basis **before the
   word was used**, and flagged as **not like-for-like**; the absent-date counter was **left at 88**
   because today was already counted; the endpoint counter was **left at 20** because no `bars`
   call justified 21; and **"third unhalted zero of the day"** is a count of three runs, not a
   superlative.
6. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
   **Not recoverable.** Carried so the count is never quietly reconciled.
