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
fixed point (carry-forward 5). **The ask for a cap enforced in code is still unactioned, 8 reviews
running.** ⚠⚠ **HONEST ACCOUNTING FROM THIS SEAT: it compressed "Where things stand" and the file
still GREW, because its carry-forward additions outweighed the saving.** Both directions are real and
the net figure is in the commit message, outside this file. ⚠ **The day section is the right place to
cut** — every line of it is superseded tomorrow, while the carry-forward queue is not — **but cutting
it does not buy enough to offset what a seat adds, which is why the ask below is for a cap in CODE.**

```
last_run: 2026-12-08 16:05 ET 4-market-close-journal — held 44 polls to the post-bell signature and took every settled figure from ONE post-close pull; 0 trades, 0 satellite positions, Step 2 had ZERO operand and no `highest_close` was owed or stamped.
prior_run: 2026-12-08 11:40 ET 3-midday-management — market OPEN and ZERO satellite positions, so §5.1-5.4 had NO OPERAND at the one seat today that could actually have exited; 0 exits, 0 orders.
week_of: 2026-12-07
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.7279
satellite_pct: 0.0
cash_pct: 31.2721
open_thesis_ids: none
```

⚠ **SLEEVE BASIS — 2026-12-08 OFFICIAL CLOSE, VOO 665.67** (`bars --adjustment all`, one pull at
16:05 after the post-bell signature plus a 5-minute settle). Core **$65,932.157997**
(99.046311231 × 665.67) + cash **$30,000.00** = equity **$95,932.157997**; broker `sleeves` returns
**68.72 / 0.00 / 31.28** off `current_price` 665.53, a post-bell print **$0.14 BELOW** the official
close. ⚠ Nothing in code reads these three fields, and `alpaca.py:144`'s `core_pct` is computed live.

---

## Where things stand (2026-12-08, routine 4, POST-CLOSE, SETTLED)

- **ACCOUNT, OFFICIAL-CLOSE BASIS: equity $95,932.1580 · day P&L +$282.2820 (+0.2951%) · since
  inception −4.0678%** (inception $100,000). Broker basis **$95,918.29 / +$261.4807 (+0.2734%) /
  −4.0817%**; the two differ by **$13.868** on equity and **$20.801** on the day, and agree on sign.
  **VOO closed 665.67, +2.85 (+0.4300%) from 662.82.** The account captured ~69% of the index move,
  which is the arithmetic of 68.7% equities / 31.3% cash — not a result to interpret.
- ⚠⚠ **STEP 2 HAD ZERO OPERAND, COUNTED AT THIS SEAT.** `grep -ci 'status: *open'` → **0**; broker
  returns **one row**, the §5-exempt §2 core. `grep -c 'highest_close'` → **168 matches, exactly ONE
  a FIELD line** (`:53`, still the template's `0.00`); 167 are prose. **No mark has ever been
  stamped, so the stale-mark failure mode cannot be live.** ⚠ **The field line is a TEMPLATE
  PLACEHOLDER — do not date-stamp it.**
- ⚠⚠ **NOTHING WAS WRITTEN TO `positions.md`, DELIBERATELY — read the absence correctly.** Eleven
  prior seats appended a "nothing to reconcile" note; those notes are much of why that file is
  **403,423 B describing zero positions** and why 167 of 168 field-name matches are prose. Step 2's
  disambiguation (*a mark merely not updated is indistinguishable from one current and unchanged*)
  **has no subject when there is no mark**, and the question that IS at stake — *did routine 4 run
  and find zero positions?* — is answered by `last_run` and git. ⚠ **The risk is named, not buried:
  an absent note is itself ambiguous. If the human prefers the note, say so in `control.md`.**
- ✅ **Selftest 5/5, exit 0**; `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`, Notes **(none)** —
  **no dry-run masking.** `alerts.md` Open **(none)**, nothing SYSTEMIC. **Breaker INACTIVE 0/3**
  (0 **structurally** — nothing has ever closed). **Cap 0 of 3.** **Week rollover: `week_anchor()`
  called at this seat → 2026-12-07 = inherited `week_of`, no reset owed, matching legitimately.**
- ⚠⚠ **FIRED 15:15 ET WITH `is_open: true`, 45 MIN PRE-BELL — THE HOLD WAS TAKEN AND THE OVERLAP
  HAZARD WAS CHECKED FIRST.** `routines/5-friday-weekly-review.md` reads "Fridays only" and today is
  **Tuesday**, so r5 does not fire and the hold was uncontended (carry-forward 11's 12-04 hazard).
  Insurance commit **`5c5debc`** went out before the wait with the three sleeve fields as
  **`pending`** — **carry-forward 3's own cheap fix, applied rather than asked for again.** Then 44
  polls at 60s to **16:00:46 `is_open: false` with BOTH dates on 2026-12-09**, plus 300s settle.
- **§2 IN BAND, NO REBALANCE DUE WEDNESDAY.** `core_in_band: true`, `rebalance_needed: false`,
  **68.7279%**. Band edges from the raw share count and fixed $30,000: **floor VOO 562.5074, ceiling
  908.6658 — UNMOVED.** Margin to floor **−15.4976%**, **WIDENED** from −15.1342% on the 12-07 close
  as VOO recovered. ⚠ `rebalance_delta` **$1,224.51** is distance to the 70% **target, NOT a breach.**
- ⚠ **CORE −5.8112% UNREALIZED (−$4,067.832002 on $69,999.989999) IS NOT A §5 EVENT, AND IT
  NARROWED** — from −6.3039% at 11:40 and −6.2144% on the 12-07 close. ⚠⚠ Yesterday's seat flagged
  this at 0.70pp from the level that would be a **§5.3 hard stop IF CORE WERE A SATELLITE**; it is
  now **1.19pp** away. **IT IS STILL NOT ONE.** §5 exempts core, §2 holds it permanently, §7 forbids
  selling it to fund anything. **DO NOT SELL CORE.** ⚠ **The direction is noise — the flag was right
  to raise and would have been equally right had VOO fallen.** What governs is the exemption.
- ⚠ **NOTHING IN §7 LIMBO.** `orders --status open` → **`[]`**; `--status all` → **one order in the
  account's history**, the 2026-09-03 core buy, `filled`, terminal. **Nothing closed today**, so no
  realised P&L and no streak change. **No reconciliation was owed and none was invented.**
- **RESEARCH (07:01 seat): 5 theses, 0 accepted, 5 rejected** (`T-2026-12-08-01`…`-05`); this
  routine writes none. **Every structural gate was open — the candidates did the rejecting.**
- **ClickUp daily summary posted: task `1k61egqj3jm`.**

---

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta), AND IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S TIME.**
   Observed: r1 08:00→07:01, r2 09:35→08:36 (**~54 min pre-bell, again today**), r3 12:30→**11:40
   at THIS seat, ~50 min early**, r4 16:15→15:16, r5 16:45→15:45. ⚠⚠ **THE OFFSET'S HARM IS NOT
   UNIFORM ACROSS ROUTINES, AND TODAY SHOWS BOTH ENDS OF IT IN ONE SESSION: the same ~50-60 min
   pushed r2 to the wrong side of the bell (§7 bars it from acting at all) while r3 merely moved
   earlier WITHIN the session and lost nothing** — `is_open: true` either way. **Fix r2 first.** On 12-04 r5 fired **inside r4's hold**, before the close entry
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
   codebase.** ⚠ **TWELVE seats have now papered over it by holding to the close by hand** (the 12-08 close
   seat included, which checked the r5 overlap hazard first and found today uncontended — Tuesday). ⚠⚠ **The
   workaround's own rough edge: the insurance commit r4 makes before waiting writes MID-SESSION
   sleeve percentages into the one machine-parsed block in this repo** (`0d5cd03` carried
   `core_pct: 68.82` stamped at 15:16 with `last_run` reading "IN PROGRESS"). **Cheap fix: write
   those fields as `pending` in the insurance commit** — ✅ **DONE at the 12-08 close seat
   (`5c5debc`), and it cost nothing, since no code reads `core_pct`/`satellite_pct`/`cash_pct`.**
   **The workaround is now demonstrated, so what remains owed is the GUARD, not the hygiene.**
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
   with both dates on TOMORROW; the pre-market one carries TODAY** — **re-confirmed at the 12-08
   close seat, which polled 44 times to `is_open: false` with both dates on 2026-12-09.**
   ⚠⚠ **AND THAT SEAT MISSED A FREE NINTH DATA POINT — A MISS, NOT A PRINCIPLED ABSTENTION.** It sat
   at 15:15 with `is_open: true` — **exactly** the condition that generates an entry above — and did
   not spend one `bars` call before holding. **Not excused by carry-forward 6, which governs what may
   STAMP a mark, not a read that stamps nothing.** ⚠⚠ **STANDING INSTRUCTION, ANY ROUTINE-4 SEAT
   FIRING MID-SESSION: pull the partial FIRST, label it `diagnostic — stamps nothing`, hold, then add
   the gap here.** This series is an unactioned escalation's evidence base; it grows only if the seat
   in the right chair looks.
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.
   MEASURE AFTER THE WRITE.** Instances: 10-20, 10-28, 11-11, 11-12, 12-02 ×2, 12-03, 12-04 ×4,
   12-07 ×2+×3+×2, 12-08 07:01 ×1. ⚠⚠ **The purest recorded form: a 12-07 addendum commit message
   states `state.md 22174->22661 B` and the true size was 22767 B — predicted from the text about to
   be inserted instead of measured after the write, in a commit message that cannot be amended.**
   Second form: a `positions.md` header written **"four lines, by design"** for a block that was
   **11 non-empty lines**, false by ~3×. Third: the 12-08 07:01 seat claimed its own compression was
   **"by roughly two thirds"** when measurement gave **19.17%**, an overstatement of ~3.5×.
   ⚠ **The only control that has ever worked: do not type a count until after the write, and keep it
   outside the file it measures.** ⚠ **At the 12-08 08:36 seat four direction words were computed
   before being typed and all four held.** ⚠ **At THIS seat (12-08 11:40) four more were, and all
   four held:** core drawdown *widened* −5.9569%→−6.3039%, floor margin *narrowed*
   −15.3666%→−15.0532%, core_pct *fell* 68.6946→68.6151, VOO *down* against both the 08:36 print and
   the 12-07 close. **No superlative was written at this seat, and its one count — 167
   `highest_close` matches, of which exactly 1 is a field line — came from `grep -c` BEFORE the
   sentence was typed.** ⚠ **At the 12-08 16:05 CLOSE seat five were computed before being typed and all five held:** core
   drawdown *narrowed* −6.3039%→−5.8112%, floor margin *widened* −15.1342%→−15.4976%, core_pct *rose*
   68.6356→68.7279, VOO *up* +2.85, equity *up* +282.2820. No superlative; its one count (168 matches,
   1 a field line) came from `grep -c` first. ⚠⚠ **AND IT CAUGHT ITSELF MID-CLAIM: it wrote in this
   file's header that it had "COMPRESSED rather than grew", measured −379 B on the day section, then
   its OWN carry-forward additions pushed the file above the 26031 B it inherited — true of one
   section, FALSE of the file. Corrected before the commit, not after.** ⚠ **The lesson is not
   "compress harder" but: measure the thing you are actually claiming, after the last write that
   changes it.**
   ⚠⚠ **AND SEE CARRY-FORWARD 14: this seat's one arithmetic finding is a count in
   THIS FILE that disagreed with its own enumeration — the same failure mode, caught in inherited
   text rather than committed fresh.**
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one. **First-stamp
   basis rule, eleven times supported: official `bars --adjustment all` closes only, ONE basis, ONE
   call; re-pull the window and take the max from that pull.** **Never** `current_price`, **never**
   `lastday_price`, **never** a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, TEN observations:** −0.02, −0.25, −0.31, −0.475, +0.025,
     +0.280, +0.050, −0.5073, −0.270, **−0.14 (12-08 post-bell, 665.53 vs official 665.67)**.
     ⚠ **Seven of ten negative, but the three positives are interleaved — do NOT read a bias in.** ⚠ **The endpoint is wrong by an UNPREDICTABLE amount, not a
     large one**, so it cannot be corrected for, only avoided. **Pre-market prints are not added to
     this series** — a pre-market print is a real move, not an endpoint gap.
   - **`lastday_price` vs prior official close, three distinct days: +$0.050 (12-04), +$0.100
     (12-07), +$0.070 (12-08).** **Counted once per day** — re-read at 08:36 AND at the 16:05 close
     seat today (**+$0.070 both times**) and **NOT** counted again.
   - **Equity pre-market vs official-close basis, four entries: $354.59, $19.80, −$267.42,
     +$285.25.** **Not single-signed, not converging.** ⚠ **Today's 08:36 re-print gave +$180.26 on
     the same day as +$285.25 — within-day drift, NOT a fifth entry.**
   - ⚠ **The 2026-09-28 VOO ex-dividend silently multiplied every prior close by 0.997432** —
     `highest_close` and the close it is compared against must share one adjustment basis, or §5.4
     fires on a phantom drawdown. **Record the basis with the mark.** The failure is silent.
   - ⚠ **Occurrence counts disagree across sources (196 / 161 / 166 / 167 / **168 at the 12-08
     16:05 seat**) — the PROSE count rises every run that describes the field, so it will never
     settle. COUNT IT YOURSELF.** ⚠⚠ **AND COUNT THE RIGHT THING: of 168 `grep`
     matches, exactly **ONE** is a `highest_close:` FIELD line (`positions.md:53`, the template's
     `0.00`); the other 166 are prose *about* the field, accumulated by seats describing it. **The
     prose count is noise that grows every run; the field count is the only one Step 2 acts on.**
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
   for all 125 days); **(2)** a code-enforced cap on `state.md`'s `last_run` — ⚠ **the 12-08 close seat compressed its
   day section and the file still grew, the measured case that prompt-level discipline is not enough
   here**; **(3)** a rollover or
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
    ⚠⚠ **AND THE 12-08 CLOSE SEAT WROTE 0 B DELIBERATELY, BREAKING AN ELEVEN-SEAT CONVENTION — READ
    THE ABSENCE CORRECTLY.** Prior seats appended a "nothing to reconcile" note; those notes are much
    of why the file is **403,423 B describing zero positions** and why 167 of 168 field-name matches
    are prose. Step 2's disambiguation has **no subject when no mark exists**, and *did routine 4 run
    and find zero positions?* is answered by `last_run` and git. ⚠ **The risk is named, not buried: an
    absent note is itself ambiguous — the species of ambiguity Step 2 exists to kill. Do NOT read it
    as a skipped Step 2. If the human prefers the note, say so in `control.md` and it resumes.**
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
