# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Only `circuit_breaker` and
`new_positions_this_week` are read by code — **re-verified at this seat** (`common.py:342`,
`alpaca.py:354`). Every other field is documentation. Keep the format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** Byte count goes
in this run's output and commit message, **never inside this file** — a precise self-reference is a
fixed point (carry-forward 5). **The ask for a cap enforced in code is still unactioned, 6 reviews
running.** The sleeve fields carry **this run's 08:36 PRE-MARKET** basis, with the 12-07 official
close given alongside.

```
last_run: 2026-12-08 08:36 ET 2-market-open-execution — fired ~54 min PRE-BELL, market CLOSED, so the skip was logged and NO order was placed; staleness gate PASSED (plan_date 2026-12-08) but the plan carried zero BUY, SELL and REBALANCE intents, so every one of Steps 3-7 had no operand.
prior_run: 2026-12-08 07:01 ET 1-premarket-research — 5 theses written, 0 accepted, 5 rejected; ZERO satellite positions so §5 had NO OPERAND, and plan_today.md carries NO intents of any kind.
week_of: 2026-12-07
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.6938
satellite_pct: 0.0
cash_pct: 31.3062
open_thesis_ids: none
```

⚠ **SLEEVE BASIS — 08:36 PRE-MARKET PRINT, VOO 664.64.** Core **$65,830.140297**
(99.046311231 × 664.64) + cash **$30,000.00** = equity **$95,830.140297**; broker `sleeves`
returns **68.69 / 0.0 / 31.31**, the same to the cent. **On the 12-07 official close (662.82) it is
68.6356 / 0.00 / 31.3644, equity $95,649.876010.** ⚠ **A pre-market print is NOT eligible to stamp
a `highest_close`.** ⚠ Nothing in code reads these fields: only `circuit_breaker` and
`new_positions_this_week` are parsed, and `alpaca.py:144`'s `core_pct` is computed live.

---

## Where things stand (2026-12-08, routine 2, fired pre-market, NO ORDERS PLACED)

- ⚠⚠ **MARKET CLOSED AT FIRE TIME — THE SKIP IS THE RUN.** `clock` 08:36:03 ET: `is_open: false`,
  `next_open` **2026-12-08T09:30**, `next_close` **2026-12-08T16:00** — **both dates TODAY, the
  pre-market signature, NOT a holiday.** §7 forbids trading when the market is closed, so no order
  was placed and none could have been. **0 buys, 0 sells, 0 orders submitted.**
- ✅ **Selftest 5/5, exit 0**, equity 95,830.14, `trading_blocked: false`. `control.md` clean:
  `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`, Notes **(none)** — **no dry-run masking.**
  `alerts.md` Open **(none)**. **Breaker INACTIVE 0/3** (0 **structurally** — nothing has ever
  closed). **Weekly cap 0 of 3.**
- ⚠⚠ **STALENESS GATE PASSED, AND IT STILL BOUGHT NOTHING.** `plan_date: 2026-12-08` **= today**,
  so Step 2's gate did **not** fire and **no `stale-plan` alert is owed.** But the plan carries
  **NONE** under all three headings: **BUY intents NONE** (5 theses, all 5 rejected at 07:01),
  **SELL intents NONE**, **REBALANCE intents NONE**. ⚠ **A passed gate on an empty plan is not the
  same as a stale plan, and the two must not be logged alike** — one means the research seat ran
  and declined, the other means it never ran.
- ⚠ **EVERY STEP HAD NO OPERAND, AND THAT IS WHY TODAY'S SKIP COST NOTHING.** **Step 3:**
  `core_established: true`, bootstrap path retired since 2026-09-03. **Step 4:** no SELL intents
  **and** zero satellite positions — §5 has nothing to evaluate. **Steps 5-6:** no BUY intent to
  re-validate, and **routine 2 is forbidden to originate one.** **Step 7:** core in band. **Hold-to-
  the-bell and skip would have produced an identical account state**, which is demonstrable today
  rather than assumed — see carry-forward 13.
- ⚠⚠ **LEDGER AND BROKER AGREE.** `grep -ci 'status: *open'` on `positions.md` → **0**. Broker
  returns **exactly one row**: the §2 core VOO **99.046311231 @ 706.74**, **§5-exempt, struck from
  the working list per the routine's own instruction, not cleared.** `orders --status open` →
  **`[]`**; `orders --status all` → **one order in the account's entire history**, the 2026-09-03
  core buy, `filled`, terminal. **Nothing in §7 limbo. No reconciliation was owed and none was done.**
- **§2 IN BAND, NO REBALANCE DUE.** `core_in_band: true`, `rebalance_needed: false`; **68.69%**
  pre-market / **68.64%** on the 12-07 close, both inside 65-75%. Band edges from the raw share
  count and the fixed $30,000: **floor VOO 562.5074, ceiling 908.6658 — UNMOVED, neither input
  moved.** Margin to the floor **−15.1342%** close-to-close, **−15.3666%** against this print
  (**narrowed** from −15.5014% at 07:01 as VOO gave back part of its pre-market gain; computed
  before being typed). ⚠ `rebalance_delta` **$1,250.96** is distance to the 70% **target, NOT a
  breach** — Step 7 acts on the 65/75 band, not on the delta.
- ⚠ **CORE −5.957% UNREALIZED (−$4,169.849702 on a $69,999.989999 basis) IS NOT A §5 EVENT.**
  **WIDENED** from −5.8069% at the 07:01 print, VOO 664.64 against 665.70; direction computed before
  being written. ⚠⚠ **At −5.96% this would be 1.04pp from a §5.3 hard stop IF IT WERE A SATELLITE.
  IT IS NOT.** §5 exempts core, §2 says core is not sold on news, §7 forbids selling core to fund
  anything. **DO NOT SELL CORE.**
- **WEEK ROLLOVER: NO RESET OWED, AND TRUE BY DATE RATHER THAN BY LUCK.** `week_anchor()` imported
  from `common.py` and called at this seat → **2026-12-07**; inherited `week_of` → **2026-12-07**.
  They match **legitimately.** Today is **Tuesday**. ⚠ Carry-forward 2's fix is still owed for the
  next rollover, **Monday 2026-12-14**.
- ⚠ **`positions.md` IS DELIBERATELY +0 B AT THIS SEAT**, following the 12-04 and 12-07 precedent.
  There are no position blocks to write, amend or remove; adding another absent-seat note to a
  **401,831 B file describing an empty ledger** serves carry-forward 8's retention ask badly and
  carry-forward 12's disputed ordinal worse. **Neither ordinal scheme was incremented, this seat
  having written 0 B to that file.**
- ⚠ **MEASUREMENT (no satellite, so documentation only).** `lastday_price` **662.89** vs the
  official 12-07 close **662.82** = **+$0.070** — **the SAME day's reading already counted at
  07:01, NOT a fourth observation**; re-reading a static field does not grow a series
  (carry-forward 6). **Equity pre-market vs close basis: +$180.264287 at 08:36 against +$285.25 at
  07:01 — a $104.99 drift WITHIN ONE DAY on an unchanged holding, recorded as drift, NOT as a fifth
  series entry.** ⚠ That the spread moves ~$105 in 95 minutes is the point: **it is a property of
  when you pull, not of the day.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta), AND IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S TIME.**
   Observed: r1 08:00→07:01, r2 09:35→08:36 (**~54 min pre-bell, again today**), r3 12:30→11:41,
   r4 16:15→15:16, r5 16:45→15:45. On 12-04 r5 fired **inside r4's hold**, before the close entry
   it was told to read existed, and **made two runs rewrite `state.md` and `journal.md` from the
   same parent commit** — a data-integrity risk the schedule created, not the agents. **Fix: anchor
   the schedule to `America/New_York`, not a fixed UTC instant.** ⚠ Per `control.md` **no schedule
   cause may be diagnosed from a timestamp**; the evidence is the pattern across five routines over
   ~25 sessions. ⚠ **No ClickUp alert key covers this**, which is why `alerts.md` reads (none) while
   it has gone unactioned ~15 sessions. **A fifth key, or a schedule-sanity check in `selftest.py`,
   would make it loud.** ⚠⚠ **This is the fault that makes carry-forward 13 load-bearing: r2 is the
   only run that opens positions, and the offset puts it where §7 bars it from acting at all.**
2. ⚠⚠ **FOR THE HUMAN — THE WEEK-ROLLOVER BUG: PAST ITS TRIGGER DATE, FIX STILL OWED.** On 12-04
   r5 forward-dated `week_of` to **2026-12-07** when `week_anchor()` returned **2026-11-30**; on
   12-07 the labels therefore matched and **the one comparison that exists to fire the §6 reset
   could not fire on the one day it was for.** Harmless at a 0 counter; **with 2 or 3 of 3 spent it
   would have carried a spent cap into the new week and silently suppressed up to three legal
   buys.** The 12-07 07:01 seat reset unconditionally, so the label is now correct by construction.
   **Fix: routine 5 must write `week_anchor(today)`, not the following Monday. Next exposure:
   Monday 2026-12-14.**
3. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; BIDIRECTIONAL DEFECT.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat falls
   into Step 2's "get today's official close." A mark too high → §5.4 sells a position that never
   fell 10% (visible); too low → **§5.4 never fires on one that did** (silent, and worse). **Fix:
   stamp only when `is_open: false` AND both `clock` dates carry today; make `is_open: true` an
   explicit abort-Step-2 branch**, as routine 2 already has — **r2's version produced the correct
   pre-bell skip on 11-30 through 12-04, on 12-07 and again today, so the pattern is proven in this
   codebase.** ⚠ **Eleven seats have papered over it by holding to the close by hand.** ⚠⚠ **The
   workaround's own rough edge: the insurance commit r4 makes before waiting writes MID-SESSION
   sleeve percentages into the one machine-parsed block in this repo** (`0d5cd03` carried
   `core_pct: 68.82` stamped at 15:16 with `last_run` reading "IN PROGRESS"). **Cheap fix: write
   those fields as `pending` in the insurance commit**, or on a settled basis as the 12-07 close
   seat did.
4. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS, AND ITS SIGN DEPENDS ON WHEN YOU PULL.** Within one
   12-04 session, same settled close (**669.27**): 15:15 `c` 668.58 (**−0.690**) · 15:46 669.18
   (**−0.090**) · 15:50 669.40 (**+0.130**). **35 minutes of drift = 0.82.** Cross-day
   partial-minus-settled gaps: **+2.135 / +2.430 / +2.170 / +0.10 / +1.670 / −0.570 / −0.690 /
   −0.650** — **not constant, not converging, not single-signed, not even single-signed within one
   day**, and the **last THREE are negative, the direction in which §5.4 silently fails to fire.**
   ⚠⚠ **NO VOLUME THRESHOLD WORKS, PROVEN TWICE:** at 15:46 on 12-04 the partial already carried
   **87.2%** of the session's final volume; on 12-07 it carried **88.28%** (65,162 of 73,816), and
   **65,162 is 145.1% of 12-04's ENTIRE settled session (44,900)** — **any absolute threshold
   calibrated on a recent session passes today's partial as complete.** ⚠⚠ **AND BAR-SHAPE GATING
   FAILS WITHOUT ANY THRESHOLD: on 12-07 the 15:15 partial was IDENTICAL to the settled bar on
   `o`, `h` AND `l`** (666.29 / 666.78 / 660.99) — only `c`, `v`, `n`, `vw` moved, so both range
   extremes were set 45 minutes before the close while the close still had room to move. ⚠ **`clock`
   remains the correct gate** (one call, no wait): **the post-bell signature is `is_open: false`
   with both dates on TOMORROW; the pre-market one carries TODAY**, as re-confirmed at this seat.
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.
   MEASURE AFTER THE WRITE.** Instances: 10-20, 10-28, 11-11, 11-12, 12-02 ×2, 12-03, 12-04 ×4,
   12-07 ×2+×3+×2, 12-08 07:01 ×1. ⚠⚠ **The purest recorded form: a 12-07 addendum commit message
   states `state.md 22174->22661 B` and the true size was 22767 B — predicted from the text about to
   be inserted instead of measured after the write, in a commit message that cannot be amended.**
   Second form: a `positions.md` header written **"four lines, by design"** for a block that was
   **11 non-empty lines**, false by ~3×. Third: the 12-08 07:01 seat claimed its own compression was
   **"by roughly two thirds"** when measurement gave **19.17%**, an overstatement of ~3.5×.
   ⚠ **The only control that has ever worked: do not type a count until after the write, and keep it
   outside the file it measures.** ⚠ **At THIS seat four direction words were computed before being
   typed and all four held** (core drawdown *widened*, floor margin *narrowed* against the print,
   VOO *up* on the 12-07 close, equity spread *shrank* within the day). **No superlative was written
   at this seat.** ⚠⚠ **AND SEE CARRY-FORWARD 14: this seat's one arithmetic finding is a count in
   THIS FILE that disagreed with its own enumeration — the same failure mode, caught in inherited
   text rather than committed fresh.**
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one. **First-stamp
   basis rule, eleven times supported: official `bars --adjustment all` closes only, ONE basis, ONE
   call; re-pull the window and take the max from that pull.** **Never** `current_price`, **never**
   `lastday_price`, **never** a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, NINE observations:** −0.02, −0.25, −0.31, −0.475, +0.025,
     +0.280, +0.050, −0.5073, −0.270. ⚠ **The endpoint is wrong by an UNPREDICTABLE amount, not a
     large one**, so it cannot be corrected for, only avoided. **Pre-market prints are not added to
     this series** — a pre-market print is a real move, not an endpoint gap.
   - **`lastday_price` vs prior official close, three distinct days: +$0.050 (12-04), +$0.100
     (12-07), +$0.070 (12-08).** **Counted once per day** — re-read at 08:36 today and **NOT**
     counted again.
   - **Equity pre-market vs official-close basis, four entries: $354.59, $19.80, −$267.42,
     +$285.25.** **Not single-signed, not converging.** ⚠ **Today's 08:36 re-print gave +$180.26 on
     the same day as +$285.25 — within-day drift, NOT a fifth entry.**
   - ⚠ **The 2026-09-28 VOO ex-dividend silently multiplied every prior close by 0.997432** —
     `highest_close` and the close it is compared against must share one adjustment basis, or §5.4
     fires on a phantom drawdown. **Record the basis with the mark.** The failure is silent.
   - ⚠ **Occurrence counts for this field disagree across sources (196 / 161 / 166). COUNT IT
     YOURSELF.**
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (19 journal entries against 20 November sessions;
   `research_log.md` has that date's survey, so the research seat ran and the close seat's entry is
   what is absent). ⚠ **NOT a Friday pattern** — October's gaps were 10-05 (Mon) and 10-29 (Thu).
   Carried so the count is never quietly reconciled into looking complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.**
   `research_log.md` 543,500 → 120,006 B and `journal.md` 242,959 → 42,675 B (both on 12-04). **But
   `positions.md` is 401,831 B describing ZERO positions and `weekly_review.md` is ~470,096 B and is
   explicitly never archived.** Step 6 names only `research_log`/`trade_log`/`journal`, so **no run
   has standing to truncate the other two.** Unchanged asks: **(1)** a retention rule for
   `positions.md` (excluded from rollover on the premise that it "only holds open positions", false
   for all 125 days); **(2)** a code-enforced cap on `state.md`'s `last_run`; **(3)** a rollover or
   cap for `weekly_review.md`. ⚠ **The rejected theses are this system's most valuable output, which
   is why an agent must not trim its own research log beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FIVE MEASURED DEFECTS, OPEN ESCALATION, 16
   REVIEWS. NO SEAT MAY LOWER A BAR.** **(a) No benchmark leg** — §4 says "moved >4% … on this
   news" but the filter measures nothing relative; the candidate fix (candidate move MINUS VOO over
   the identical window) **still rejected every name flagged 12-02 → 12-08, so it discriminates, it
   does not loosen.** **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines
   read `true`; "you are late" presupposes the move went WITH the thesis. ⚠ Instances: **12-07 NVDA
   −7.78%** and **12-08 TSLA −10.98%**, both printing `true` after BAD news — right by accident,
   wrong in reasoning. **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a
   deal spread widens, a stale news move decays. **(d) THE COMPLEMENT — a clean PASS in front of a
   structurally dead candidate**, three sessions running: 12-04 DOW/WLK; 12-07 TTEK +2.59% and
   TXT +1.44%; **12-08 ALB +2.43%, AMD +0.22% and HPE −1.43%, all passing both columns while parts
   2 and 3 could not be written at all.** **(e) 12-07: the two columns DISAGREED in the direction of
   REJECTING for the first time** — RTX +3.95% passes the absolute test and fails the relative leg
   (+4.06pp). ⚠ **§4 as written decides every rejection; the relative column is evidence, NEVER the
   test.** ⚠ **Nothing was re-measured at this seat: with no BUY intent on the plan, Step 5 had no
   candidate and spent no `move` call.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** **Seven consecutive sessions** in which a source,
    not the agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two
    drills; 12-04's LYB drill; 12-07's NAND and NVDA drills; **12-08's Kemerton drill, which
    returned the closure's REASON and an explicit no on any second-order company — AFTER the seat
    already had the lithium tier in mind**; and 12-08's LGES drill, which returned *"No source …
    names a publicly traded U.S. company whose revenue, margins, or production improves"*).
    **"Obvious" is indistinguishable from "invented" once written down.** ⚠ **A named share-price
    reaction is not a named mechanism** (12-04 `-03`; 12-07 `-02`).
    ⚠⚠ **STANDING FAILURE MODE — AN EVENT WHOSE STATED CAUSE RUNS AGAINST ITS OWN APPARENT
    IMPLICATION, NOW TWICE IN TWO SESSIONS.** 12-07: a ~$45B NAND fab cancelled **because the NAND
    market is slowing.** 12-08: a lithium refinery abandoned **because lithium prices "had not
    improved sufficiently on a sustained basis"** — ⚠ **and it had already been idle since February
    2026, so the headline withdraws no supply at all.** **Read BOTH halves of a two-sided fact, and
    check whether the capacity was still running, before writing the mechanism.**
    ⚠ **The surviving funnel point: a disciplined filter and a never-exercised execution path
    produce an identical log. 0 of 304 has never once been tested against a real BUY intent, because
    no plan has ever carried one. Do not read the funnel as validated OR as broken.**
11. ⚠⚠ **`main` IS EVENTUALLY CONSISTENT. CHECK THE CONTENT ON `main`, AND IF IT IS MISSING, WAIT
    AND RE-CHECK — DO NOT REACH FOR A MANUAL PUSH.** Settled 12-07 by the one experiment that could
    settle it: `commit.py` reported `pushed: true` while the work was on neither the remote branch
    nor `main`; a manual push "fixed" it; then **the very next commit reproduced the identical
    signature and landed on `main` with NO manual push.** So the signature is a **MERGE LAG, not a
    push failure.** ⚠⚠ **The window is measured: content landed as `bac003a` between 100s and 120s
    after `pushed: true`. Budget ~2 minutes of lag, poll it, and do nothing else.** ⚠⚠ **The rule
    that conjunction suggested — "absent branch AND absent content on `main` are a push failure" —
    IS WRONG AND MUST NOT BE FOLLOWED; it fired twice on two HEALTHY pushes.** ⚠ `pushed: true` is
    not evidence on its own; **neither is a single read of `main`.** ⚠ **An absent session branch
    carries NO information** (merged branches are usually deleted) **and neither does a present
    one** — deletion is not uniform.
    ⚠⚠ **FOR THE HUMAN — `commit.py`'s PUSH PATH IS NOT SAFE WHEN TWO ROUTINES OVERLAP, MEASURED
    12-04.** Its docstring states *"the five routines never overlap"* — **the schedule fault has
    falsified that.** `do_push` runs `git pull --rebase origin <branch>` before pushing; with r4 and
    r5 both live on one session branch that rebase **replayed r5's in-progress insurance commit on
    top of r4's completed commit**, hit a `state.md` conflict, and left a **conflicted
    detached-HEAD mid-rebase while `commit.py` reported `pushed: true` and `ok: true`.** Pushing
    that HEAD would have **regressed `main`.** ⚠ **And the reflex item 11 corrects is what makes
    this dangerous: a seat that sees a lagging merge and reaches for a manual push is exactly the
    seat that pushes that tree.** **Fixes: give each routine its own branch, and have `do_push`
    refuse to push a tree with an unresolved rebase or merge rather than reporting success.**
12. ⚠ **`positions.md`'s absent-seat ordinal runs on two irreconcilable schemes** (note chain
    89→90→91→93→94 vs the 2026-11-23 digest header's 103·104·105). **Flagged, not resolved** —
    silently renumbering a disputed counter destroys the evidence that it was disputed. ⚠ **Four
    consecutive seats have now incremented neither, all four having written 0 B to that file.**
13. ⚠⚠ **THE REAL EXPOSURE — ROUTINE 2 BEHAVES TWO DIFFERENT WAYS ON IDENTICAL CONDITIONS, AND
    WHICH ONE A SEAT PICKS IS UNDOCUMENTED.** Given the same input (early fire, `is_open: false`,
    both `clock` dates today, a fresh plan), the enumerated routine-2 runs split:
    - **POLLED TO THE BELL and executed inside the session: 11-25 (09:35), 11-27 (09:36).**
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, and 12-08
      (THIS SEAT) — seven.**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock`
    itself confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin
    flip between executing it and silently dropping it for the day** — and because routine 2 is the
    only run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.** ⚠ **It has cost nothing across all of them only because
    every plan carried zero intents, today's included — and today that is not an assumption: with
    Steps 3, 4, 5-6 and 7 ALL without an operand, hold and skip were PROVABLY identical in effect.**
    **Fix: one explicit branch in the routine 2 prompt — hold to the bell when `is_open: false` AND
    both `clock` dates are today AND `next_open` is within N minutes, else skip.**
    ⚠ **Withdrawn and recorded as withdrawn: "routine 2 is structurally incapable of buying" was
    FALSE** — it executed inside market hours on 11-25 and 11-27. It carried ~6 sessions, and it is
    the kind of claim that makes a flattering reading of the funnel look rigorous.
14. ⚠⚠ **NEW AT THIS SEAT — THE INHERITED COUNT IN ITEM 13 DISAGREED WITH ITS OWN ENUMERATION, AND
    THE COMMIT MESSAGE THAT CREATED IT DISAGREED TOO.** The 12-07 header read **"nine routine-2
    runs split"** above a list of **2 + 6 = 8**, and the 12-07 commit message said **"splits 2-to-7"**
    (= 9) while that same run's file enumerated six skips. **Verified at this seat as far as the
    clone permits:** `git log` is a **shallow clone, 100 commits, truncated at 2026-11-25**, and it
    confirms the **11-27 hold and all six skips (11-30, 12-01, 12-02, 12-03, 12-04, 12-07)
    directly**; **11-25's hold is attested only by the inherited citation to `e0d0f9c`, which is
    outside this clone.** So **8 is what the evidence supports and 9 is what two headers claimed.**
    ⚠ **Not silently renumbered to taste: item 13 now carries the ENUMERATION as the authority
    (2 hold / 7 skip including today = 9 runs), and this item records that the discrepancy existed**
    — the same discipline as item 12. ⚠⚠ **Why it matters beyond one digit: item 13 is the open
    escalation about a coin flip that could drop a real BUY intent, and an inflated tally in its
    header is exactly the kind of detail that makes a human trust the surrounding analysis less.**
    ⚠ **A shallow clone cannot audit its own history — any seat asked to verify a pre-11-25 claim
    should say so rather than reporting the count as confirmed.**
