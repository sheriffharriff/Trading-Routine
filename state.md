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
fixed point (carry-forward 5). **The ask for a cap enforced in code is still unactioned, 9 reviews
running.** ⚠ **The day section is the right place to cut** — every line of it is superseded tomorrow,
while the carry-forward queue is not. ⚠⚠ **HONEST ACCOUNTING FROM THE PRIOR SEAT: it compressed the
day section and the file still GREW, because its carry-forward additions outweighed the saving. This
seat cut the day section HARDER and it STILL GREW, for the same reason: one new carry-forward item
(15) plus updates to items 1, 2, 5, 6, 9, 10 and 12. ⚠ **The sectional split is in the commit
message, outside this file, and it is the sharpest evidence yet for the ask in item 8(2): the day
section shrank by a third while the queue grew by more than that saving. Prompt-level discipline
cannot fix this — only a cap in code can.**

```
last_run: 2026-12-09 08:36 ET 2-market-open-execution — fired ~54 min PRE-BELL (`is_open: false`, both `clock` dates today); plan was FRESH and carried zero BUY/SELL/REBALANCE intents, so every step had no operand and nothing was placed.
prior_run: 2026-12-09 07:01 ET 1-premarket-research — five theses written and all five rejected, no intent queued, and one new tool defect found (a DS Smith spin-off makes `move --symbol IP` return a NEGATIVE `from_close` and a confident `priced_in: true`).
week_of: 2026-12-07
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.6765
satellite_pct: 0.0
cash_pct: 31.3235
open_thesis_ids: none
```

⚠ **SLEEVE BASIS — 2026-12-09 08:36 ET PRE-MARKET PRINT, VOO 664.08** (`positions.current_price`;
broker `sleeves` returns **68.68 / 0.00 / 31.32** off the same mark). Core **$65,774.674362**
(99.046311231 × 664.08) + cash **$30,000.00** = equity **$95,774.674362**. ⚠⚠ **THIS IS A PRE-MARKET
MARK, NOT A CLOSE.** On the **2026-12-08 official close 665.67** the same holding is core
**$65,932.157997** / equity **$95,932.157997** / **68.7279%** — a **$157.48** difference, and neither
figure is wrong. ⚠ Nothing in code reads these three fields; `alpaca.py:144`'s `core_pct` is live.

---

## Where things stand (2026-12-09, routine 2, PRE-BELL — NOTHING PLACED)

- ⚠⚠ **NO OPERAND AT ANY STEP; THAT IS THE WHOLE RUN.** Plan **FRESH** (`plan_date: 2026-12-09`
  = today → Step 2's staleness gate **PASSED, it did not fire**), **zero BUY/SELL/REBALANCE**
  intents. **0 placed, 0 skipped for cause** — ⚠ **"nothing skipped" = nothing was offered, not
  everything passed.**
- ⚠⚠ **MARKET CLOSED, PRE-MARKET SIGNATURE: `clock` 08:36:02 `is_open: false`, `next_open` 09:30
  and `next_close` 16:00 BOTH DATED TODAY.** §7 bars this seat from placing anything. **8th
  routine-2 skip vs 2 holds (item 13)** — ⚠ **settles nothing: on an empty intent set hold and
  skip are observationally identical.**
- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`, Notes **(none)**
  — **no dry-run masking.** `alerts.md` Open **(none)**. **Breaker INACTIVE 0/3** (0 structurally
  — nothing has ever closed). **Cap 0 of 3.** **`week_anchor()` called here → 2026-12-07 =
  inherited `week_of`; no reset owed.**
- ⚠ **LEDGER RECONCILED, AGREES.** `grep -ci 'status: *open'` → **0**; broker returns **one row**,
  the §5-exempt core. `orders --status open` → **`[]`**; `--status all` → **one order in the
  account's whole history**, the 2026-09-03 core buy, `filled`. **Nothing in §7 limbo.** §5.1–§5.4
  **ABSENT, NOT PASSING.** **0 B written to `positions.md`** — item 12.
- **§2 IN BAND**, core **68.68%**, `rebalance_needed: false`; **floor VOO 562.5074 / ceiling
  908.6658, UNMOVED**, margin to floor **−15.2952%**. ⚠ `rebalance_delta` **$1,267.59** is
  distance to the 70% **target, NOT a breach.** ⚠⚠ **Checked on an 08:36 PRE-MARKET mark, not a
  09:35 one: a ~15% intraday fall would be needed to breach, so the conclusion is safe but it is
  an inference, not a measurement at the scheduled time.**
- **Core −6.036% unrealized** (−$4,225.32 on $69,999.99), `change_today` −0.27%, **NARROWED from
  −6.3206% at 07:01.** ⚠⚠ **§5 exempts core, §2 holds it permanently, §7 forbids selling it to
  fund anything — the exemption does not weaken as the number closes in.**
- ⚠⚠ **NEW — THE PRE-MARKET MARK DRIFTS, BY MORE THAN ITEM 4's INTRADAY PARTIAL.** Same settled
  12-08 close (665.67), two pre-market pulls **95 min apart**: 07:01 VOO **662.07** (equity gap
  **−$356.57**) → 08:36 **664.08** (**−$157.48**) = **$199.09 of drift in one pre-market window.**
  ⚠ **Drift, NOT a sixth entry in item 6's equity series — that series is one-per-day and routine
  1 already filed 12-09.** `lastday_price` **665.88** unchanged from 07:01, so item 6's **+$0.210**
  entry stands and **none is owed today.**

---

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta), AND IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S TIME.**
   Observed: r1 08:00→**07:01 again at THIS seat, 16th consecutive early firing**, r2 09:35→**08:36 again at THIS seat**
   (**~54 min pre-bell**), r3 12:30→11:40, r4 16:15→15:16, r5 16:45→15:45. ⚠⚠ **THE OFFSET'S HARM IS
   NOT UNIFORM: the same ~50-60 min pushes r2 to the wrong side of the bell (§7 bars it from acting
   at all) while r1 and r3 lose nothing. Fix r2 first.** On 12-04 r5 fired **inside r4's hold**,
   before the close entry it was told to read existed, and **made two runs rewrite `state.md` and
   `journal.md` from the same parent commit** — a data-integrity risk the schedule created, not the
   agents. **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.** ⚠ Per
   `control.md` **no schedule cause may be diagnosed from a timestamp**; the evidence is the pattern
   across five routines over ~25 sessions. ⚠ **No ClickUp alert key covers this**, which is why
   `alerts.md` reads (none) while it has gone unactioned ~16 sessions. **A fifth key, or a
   schedule-sanity check in `selftest.py`, would make it loud.** ⚠⚠ **This is the fault that makes
   item 13 load-bearing: r2 is the only run that opens positions, and the offset puts it where §7
   bars it from acting at all.**
2. ⚠⚠ **FOR THE HUMAN — THE WEEK-ROLLOVER BUG: PAST ITS TRIGGER DATE, FIX STILL OWED, AND THE NEXT
   EXPOSURE IS NOW THREE SESSIONS AWAY.** On 12-04 r5 forward-dated `week_of` to **2026-12-07** when
   `week_anchor()` returned **2026-11-30**; on 12-07 the labels therefore matched and **the one
   comparison that exists to fire the §6 reset could not fire on the one day it was for.** Harmless
   at a 0 counter; **with 2 or 3 of 3 spent it would have carried a spent cap into the new week and
   silently suppressed up to three legal buys.** The 12-07 07:01 seat reset unconditionally, so the
   label is now correct by construction. **Fix: routine 5 must write `week_anchor(today)`, not the
   following Monday. NEXT EXPOSURE: Monday 2026-12-14.**
3. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; BIDIRECTIONAL DEFECT.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat falls
   into Step 2's "get today's official close." A mark too high → §5.4 sells a position that never
   fell 10% (visible); too low → **§5.4 never fires on one that did** (silent, and worse). **Fix:
   stamp only when `is_open: false` AND both `clock` dates carry today; make `is_open: true` an
   explicit abort-Step-2 branch**, as routine 2 already has — **r2's version produced the correct
   pre-bell skip on 11-30 through 12-04, 12-07 and 12-08, so the pattern is proven in this
   codebase.** ⚠ **TWELVE seats have papered over it by holding to the close by hand.** ⚠⚠ **The
   workaround's rough edge — the insurance commit writing MID-SESSION sleeve percentages into the one
   machine-parsed block in this repo — has a cheap fix: write those fields as `pending`.** ✅ **DONE
   at the 12-08 close seat (`5c5debc`), and it cost nothing, since no code reads `core_pct`/
   `satellite_pct`/`cash_pct`. The workaround is demonstrated, so what remains owed is the GUARD.**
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
   with both dates on TOMORROW; the pre-market one carries TODAY** — **re-confirmed at this seat
   (07:01, both dates 2026-12-09).** ⚠⚠ **STANDING INSTRUCTION, ANY ROUTINE-4 SEAT FIRING
   MID-SESSION: pull the partial FIRST, label it `diagnostic — stamps nothing`, hold, then add the
   gap here.** The 12-08 close seat MISSED that free ninth data point — a miss, not a principled
   abstention. This series is an unactioned escalation's evidence base; it grows only if the seat in
   the right chair looks.
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.
   MEASURE AFTER THE WRITE.** Instances: 10-20, 10-28, 11-11, 11-12, 12-02 ×2, 12-03, 12-04 ×4,
   12-07 ×2+×3+×2, 12-08 ×1. ⚠⚠ **The purest recorded form: a 12-07 addendum commit message states
   `state.md 22174->22661 B` and the true size was 22767 B — predicted from the text about to be
   inserted instead of measured after the write, in a commit message that cannot be amended.**
   Second form: a `positions.md` header written **"four lines, by design"** for a block that was
   **11 non-empty lines**, false by ~3×. Third: a 12-08 seat claimed its own compression was **"by
   roughly two thirds"** when measurement gave **19.17%**, an overstatement of ~3.5×. ⚠⚠ **And the
   12-08 close seat CAUGHT ITSELF MID-CLAIM: it wrote that it had "COMPRESSED rather than grew",
   measured −379 B on the day section, then its OWN carry-forward additions pushed the file above
   what it inherited — true of one section, FALSE of the file. Corrected before the commit.**
   ⚠ **The only control that has ever worked: do not type a count until after the write, and keep it
   outside the file it measures.** ⚠ **At THIS seat five direction words were computed before being
   typed and all five held:** core drawdown *widened* −5.8112%→−6.3206%, core_pct *fell*
   68.7279→68.6112, equity *fell* by 356.5667, floor margin *narrowed* −15.4976%→−15.0381% (⚠ across
   two bases, stated as such), VOO *down* 665.67→662.07. **Two superlatives were written and BOTH
   were ranked against their full prior series first:** the +$0.210 `lastday_price` gap (largest of
   four) and the −$356.57 equity gap (largest in magnitude of five). ⚠ **The lesson is not "compress
   harder" but: measure the thing you are actually claiming, after the last write that changes it.**
   ⚠⚠ **AND SEE ITEM 14: an inherited count in THIS FILE disagreed with its own enumeration.**
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one. **First-stamp
   basis rule, twelve times supported: official `bars --adjustment all` closes only, ONE basis, ONE
   call; re-pull the window and take the max from that pull.** **Never** `current_price`, **never**
   `lastday_price`, **never** a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, TEN observations:** −0.02, −0.25, −0.31, −0.475, +0.025,
     +0.280, +0.050, −0.5073, −0.270, −0.14. ⚠ **Seven of ten negative, but the three positives are
     interleaved — do NOT read a bias in.** ⚠ **The endpoint is wrong by an UNPREDICTABLE amount,
     not a large one**, so it cannot be corrected for, only avoided. ⚠ **This seat's `current_price`
     662.07 is NOT filed here — it is a pre-market print, and this series is built from post-bell
     pulls.**
   - **`lastday_price` vs prior official close, FOUR distinct days: +$0.050 (12-04), +$0.100
     (12-07), +$0.070 (12-08), +$0.210 (12-09).** ⚠ **All four positive and today's is the largest,
     ranked before being written — and four same-signed readings is still not a bias to correct
     for.** ⚠ **The sibling endpoint series above is 7-of-10 NEGATIVE, so the two do not agree.**
     **Counted once per day.**
   - **Equity pre-market vs official-close basis, FIVE entries: +$354.59, +$19.80, −$267.42,
     +$285.25, −$356.57.** ⚠ **Today's is the largest in magnitude, ranked before being written.**
     **Not single-signed, not converging.**
   - ⚠⚠ **A CORPORATE ACTION CAN CORRUPT THE BASIS OUTRIGHT, NOT JUST SHIFT IT — SEE ITEM 15.** The
     2026-09-28 VOO ex-dividend silently multiplied every prior close by **0.997432**; a spin-off has
     now been measured **inverting the sign.** **`highest_close` and the close it is compared against
     must share one adjustment basis, or §5.4 fires on a phantom drawdown. Record the basis with the
     mark.** The failure is silent.
   - ⚠ **Occurrence counts disagree across sources (196 / 161 / 166 / 167 / 168) — the PROSE count
     rises every run that describes the field, so it will never settle. COUNT IT YOURSELF.**
     ⚠⚠ **AND COUNT THE RIGHT THING: of 168 `grep` matches at this seat, exactly ONE is a
     `highest_close:` FIELD line (`positions.md:53`, the template's `0.00`); the other 167 are prose
     *about* the field. The prose count is noise; the field count is the only one Step 2 acts on.**
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (19 journal entries against 20 November sessions;
   `research_log.md` has that date's survey, so the research seat ran and the close seat's entry is
   what is absent). ⚠ **NOT a Friday pattern** — October's gaps were 10-05 (Mon) and 10-29 (Thu).
   Carried so the count is never quietly reconciled into looking complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.**
   `research_log.md` 543,500 → 120,006 B and `journal.md` 242,959 → 42,675 B (both on 12-04). **But
   `positions.md` is ~403,423 B describing ZERO positions and `weekly_review.md` is ~470,096 B and is
   explicitly never archived.** Step 6 names only `research_log`/`trade_log`/`journal`, so **no run
   has standing to truncate the other two.** Unchanged asks: **(1)** a retention rule for
   `positions.md` (excluded from rollover on the premise that it "only holds open positions", false
   for all 126 days); **(2)** a code-enforced cap on `state.md`'s `last_run` — ⚠ **the 12-08 close
   seat compressed its day section and the file still grew, the measured case that prompt-level
   discipline is not enough here**; **(3)** a rollover or cap for `weekly_review.md`. ⚠ **The
   rejected theses are this system's most valuable output, which is why an agent must not trim its
   own research log beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: SIX MEASURED DEFECTS, OPEN ESCALATION, 17
   REVIEWS. NO SEAT MAY LOWER A BAR.**
   **(a) No benchmark leg** — §4 says "moved >4% … on this news" but the filter measures nothing
   relative. ⚠⚠ **AND THE INHERITED CLAIM THAT THE RELATIVE LEG "DISCRIMINATES, IT DOES NOT LOOSEN"
   IS NOW FALSIFIED, MEASURED 12-09: SNDK (−4.44%) and ALB (−4.09%) both FAIL the absolute test and
   PASS the relative leg, because VOO is itself −2.05%.** The structure is general: **the relative leg
   is tighter only while the index is DOWN; with VOO up x%, a candidate up (4+x)% fails absolutely
   and passes relatively.** **It is NOT a drop-in tightening and the ask must be stated that way.**
   **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines read `true`; "you are
   late" presupposes the move went WITH the thesis. ⚠ Instances: 12-07 **NVDA −7.78%**; 12-08 **TSLA
   −10.98%**; ⚠⚠ **12-09 THREE IN ONE SESSION, the largest crop yet — MU −9.11%, LULU −7.53%, ALB
   −4.09%.** **ALB is the sharpest illustration available: +2.43%/`false` on 12-08 → −4.09%/`true` on
   12-09 on an UNCHANGED event — the filter changed its verdict from "go" to "late" because the stock
   got CHEAPER.**
   **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a deal spread widens, a
   stale news move decays.
   **(d) THE COMPLEMENT — a clean PASS in front of a structurally dead candidate**, four sessions
   running: 12-04 DOW/WLK; 12-07 TTEK/TXT; 12-08 ALB/AMD/HPE; **12-09 AVAV (+1.85% / +3.90pp), with
   no Company B at all.**
   **(e) The two columns can DISAGREE in the direction of REJECTING** — 12-07 RTX +3.95% passes
   absolute, fails relative (+4.06pp); ⚠ **12-09 HPQ +2.05% / +4.10pp is the SECOND measured
   instance.**
   **(f) NEW 12-09 — A CORPORATE ACTION CAN MANUFACTURE THE VERDICT OUTRIGHT. SEE ITEM 15.**
   ⚠ **§4 as written decides every rejection; the relative column is evidence, NEVER the test.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** **EIGHT consecutive sessions** in which a source,
    not the agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03 ×2; 12-04
    LYB; 12-07 NAND and NVDA; 12-08 Kemerton and LGES; **12-09 ×2 — the memory-tier drill and the
    Hanwha Ocean drill**). **"Obvious" is indistinguishable from "invented" once written down.**
    ⚠ **A named share-price reaction is not a named mechanism** (12-04 `-03`; 12-07 `-02`).
    ⚠⚠ **STANDING FAILURE MODE — AN EVENT WHOSE OWN CAUSE OR CONTEXT RUNS AGAINST ITS APPARENT
    IMPLICATION, NOW THREE SESSIONS RUNNING.** 12-07: a ~$45B NAND fab cancelled **because the NAND
    market is slowing.** 12-08: a lithium refinery abandoned **because lithium prices "had not
    improved sufficiently on a sustained basis"** — and already idle since February 2026, so the
    headline withdraws no supply. **12-09: the DRAM/NAND price surge, named and quantified as a cost
    squeeze at HP — and its own coverage reports Bernstein DOWNGRADING Micron, NAND peaking within
    ~6 months, DRAM within ~12, and TrendForce expecting NAND flat-to-−5% in Q1 2027. The sources
    put the peak INSIDE §4's two-quarter window.**
    ⚠⚠ **PROMOTED TO A RULE BY THE THIRD INSTANCE: a price or capacity fact is not a thesis until
    you have asked the sources what they expect to happen to it NEXT.** That question is **invisible
    in a priced-in reading and absent from routine 1's checklist** — the drill prompt has to carry it
    deliberately, and it is the clause a seat looking for permission would not write.
    ⚠ **ALSO FROM 12-09: the two sweeps that require a source to NAME a beneficiary (sweep 4,
    second-order-company; sweep 6, money-flows-IN) BOTH returned explicit nulls. Both have found
    things on other days. Read such a null as "the window held no §4 structure", NOT as "the sweeps
    need loosening."**
    ⚠ **The surviving funnel point: a disciplined filter and a never-exercised execution path produce
    an identical log. Zero accepted of an inherited 304 + 5 = 309 (⚠ CARRIED, not recountable from a
    shallow clone) has never once been tested against a real BUY intent, because no plan has ever
    carried one. Do not read the funnel as validated OR as broken.**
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
    one.**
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
    silently renumbering a disputed counter destroys the evidence that it was disputed.
    ⚠⚠ **THE 12-08 CLOSE SEAT WROTE 0 B DELIBERATELY, BREAKING AN ELEVEN-SEAT CONVENTION, AND THIS
    SEAT DID THE SAME — READ THE ABSENCE CORRECTLY.** Prior seats appended a "nothing to reconcile"
    note; those notes are much of why the file is **~403,423 B describing zero positions** and why
    167 of 168 field-name matches are prose. ⚠ **Step 6 of routine 1 says "update `sell_rule_status`
    for each position" — with zero positions that instruction has NO OPERAND, and appending a note is
    not what it asks.** *Did routine 1 run and find zero positions?* is answered by `last_run`,
    `plan_today.md` and git. ⚠ **The risk is named, not buried: an absent note is itself ambiguous.
    Do NOT read it as a skipped Step 2 or a skipped reconciliation — both were done and both agree.
    If the human prefers the note, say so in `control.md` and it resumes.**
13. ⚠⚠ **THE REAL EXPOSURE — ROUTINE 2 BEHAVES TWO DIFFERENT WAYS ON IDENTICAL CONDITIONS, AND
    WHICH ONE A SEAT PICKS IS UNDOCUMENTED.** Given the same input (early fire, `is_open: false`,
    both `clock` dates today, a fresh plan), the enumerated routine-2 runs split:
    - **POLLED TO THE BELL and executed inside the session: 11-25 (09:35), 11-27 (09:36).**
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08, 12-09
      (THIS seat) — eight.** ⚠ **Split is 2-to-8; the enumeration is the authority (item 14).**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock`
    itself confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin
    flip between executing it and silently dropping it for the day** — and because routine 2 is the
    only run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.** ⚠ **It has cost nothing across all ten only because
    every plan carried zero intents — 12-09's included, which again carried zero. THIS SEAT ADDS NO
    EVIDENCE EITHER WAY: with an empty intent set the two branches are observationally identical,
    and the coin flip is only ever paid for by a plan that carries a BUY.**
    **Fix: one explicit branch in the routine 2 prompt — hold to the bell when `is_open: false` AND
    both `clock` dates are today AND `next_open` is within N minutes, else skip.**
    ⚠ **Withdrawn and recorded as withdrawn: "routine 2 is structurally incapable of buying" was
    FALSE** — it executed inside market hours on 11-25 and 11-27. It carried ~6 sessions, and it is
    the kind of claim that makes a flattering reading of the funnel look rigorous.
14. ⚠⚠ **AN INHERITED COUNT IN ITEM 13 DISAGREED WITH ITS OWN ENUMERATION, AND THE COMMIT MESSAGE
    THAT CREATED IT DISAGREED TOO.** The 12-07 header read **"nine routine-2 runs split"** above a
    list of **2 + 6 = 8**, and the 12-07 commit message said **"splits 2-to-7"** (= 9) while that
    same run's file enumerated six skips. **Verified as far as the clone permits:** `git log` is a
    **shallow clone truncated at 2026-11-25**, and it confirms the **11-27 hold and all six skips
    directly**; **11-25's hold is attested only by an inherited citation to `e0d0f9c`, outside this
    clone.** **Item 13 now carries the ENUMERATION as the authority** and this item records that the
    discrepancy existed — the same discipline as item 12. ⚠⚠ **Why it matters beyond one digit: item
    13 is the open escalation about a coin flip that could drop a real BUY intent, and an inflated
    tally in its header is exactly the kind of detail that makes a human trust the surrounding
    analysis less.** ⚠ **A shallow clone cannot audit its own history — any seat asked to verify a
    pre-11-25 claim should say so rather than reporting the count as confirmed.**
15. ⚠⚠ **NEW 12-09 — FOR THE HUMAN: A SPIN-OFF MADE `move` RETURN NEGATIVE PRICES AND A CONFIDENT
    `priced_in: true`. TWO ONE-LINE FIXES OWED.** `alpaca.py move --symbol IP --sessions 5` returned
    **`from_close: -42.12`**, `to_close: 30.76`, `move_pct: -173.03`, **`priced_in: true`**, verdict
    *"LATE - skip per strategy.md section 4"*. **`bars --symbol IP --adjustment all` returns every
    session before 2026-12-07 as NEGATIVE** (11-27 −44.78 · 11-30 −43.62 · 12-01 −42.12 · 12-02
    −40.88 · 12-03 −42.02 · 12-04 −42.75), then **+32.055** on 12-07 and **+30.76** on 12-08; **the
    same sessions on `--adjustment raw` are ordinary positive prices** (34.30 · 33.41 · 32.26 · 31.31
    · 32.18 · 32.745). **International Paper completed its DS Smith spin-off and the adjustment
    factor exceeds the price, so the back-adjusted series flips sign.**
    ⚠ **`session_move` (`alpaca.py:160`) does not sanity-check its operand:** it takes `bars[0]['c']`
    and computes `pct(last - first, first)`, so a negative `first` **flips the percentage's sign too**,
    and `abs(move) > 4` then returns a confident verdict for a reason unrelated to any news.
    ⚠⚠ **BOTH FAILURE DIRECTIONS ARE REAL AND THE SILENT ONE IS WORSE.** Today's is the loud
    direction — a bogus **FAIL**, costing only a skipped candidate. But the factor is arbitrary:
    **a corporate action leaving `from_close` slightly BELOW `to_close` manufactures a small,
    innocuous `move_pct` that reads `priced_in: false`** — **a clean PASS created by a corporate
    action, indistinguishable in the JSON from a genuinely un-moved stock.** ⚠ **A seat reading only
    the boolean sees neither case. This one was caught ONLY because this seat printed `from_close`
    and `to_close`, which the routine prompt does not require.**
    ⚠⚠ **AND IT IS A LIVE §5.4 HAZARD, NOT ONLY A §4 ONE.** `positions.md` requires `highest_close`
    and the close it is compared against to share one `--adjustment all` basis; **for a position held
    through a spin-off that basis can be negative and the trailing-stop arithmetic becomes
    meaningless.** **Same family as the 2026-09-28 VOO ex-dividend finding (item 6) — but a dividend
    scaled closes by 0.997432, small and silent; a spin-off INVERTED THE SIGN.**
    **Fixes: (1) `session_move` should `c.fail` on any non-positive close rather than return a
    verdict; (2) every priced-in citation must print `from_close` and `to_close`, not just the
    boolean.** ⚠ **Until (1) ships, any seat running `move` must read the two prices, not the flag.**
