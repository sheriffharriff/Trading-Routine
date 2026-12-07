# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Only `circuit_breaker` and
`new_positions_this_week` are read by code — **grep'd and verified at this seat**
(`common.py:342`, `alpaca.py:354`). Every other field is documentation. Keep the format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** Byte count goes
in this run's output and commit message, **never inside this file** — a precise self-reference is a
fixed point (carry-forward 5). **The ask for a cap enforced in code is still unactioned, 4 reviews
running.** ⚠ **The sleeve fields below carry a SAME-DAY SETTLED basis for the first time in three
sessions**, because this seat held to the bell and has a real close; the two prior seats correctly
carried 12-04's rather than stamp a mid-session print.

```
last_run: 2026-12-07 16:05 ET 4-market-close-journal — fired 15:15 with `is_open: true`, HELD 48 polls to the post-bell signature, and every figure here is from one 16:05 post-settlement pull; ZERO satellite positions so Step 2 had NO OPERAND and no `highest_close` was stamped or owed.
prior_run: 2026-12-07 11:41 ET 3-midday-management — market OPEN; ZERO satellite positions, so §5.1-§5.4 had NO OPERAND and no high-water backfill was owed; opened nothing by design.
week_of: 2026-12-07
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.6356
satellite_pct: 0.0
cash_pct: 31.3644
open_thesis_ids: none
```

⚠ **SLEEVE BASIS — TODAY'S OWN SETTLED CLOSE, VOO 662.82 (2026-12-07), on an `--adjustment all`
pull taken at 16:05 after the post-bell signature.** The prior two seats carried 12-04's 669.27
basis because neither had a settled mark of its own; **this seat does**, so the fields moved
68.8437 → **68.6356** on a real same-day close rather than on a partial bar. Core
**$65,649.876010** (99.046311231 × 662.82) + cash **$30,000.00** = equity **$95,649.876010**.
⚠ The broker basis reads core **$65,623.133506** / equity **$95,623.13** / **68.63 / 0.00 / 31.37**,
pricing off `current_price` **662.55** — **$0.270 below the close.** ⚠ **Neither is wrong, nothing
in code reads these fields** (verified at this seat: only `circuit_breaker` at `common.py:342` and
`new_positions_this_week` at `alpaca.py:354` are parsed by code; `alpaca.py:144`'s `core_pct` is
computed live from the broker, not read from here).

---

## Where things stand (2026-12-07, routine 4, post-close, market CLOSED)

- ⚠⚠ **NOTHING TO MANAGE, NOTHING TRADED, AND NOTHING SHOULD HAVE FIRED AND DIDN'T.**
  `grep -ci 'status: *open'` on `positions.md` → **0**, re-run here. Broker returns **exactly one
  row**: the §2 core VOO **99.046311231 @ 706.74**, **§5-exempt, struck from the working list per
  the routine's own instruction, not cleared.** **LEDGER AND BROKER AGREE.**
- ⚠⚠ **STEP 2 HAD NO OPERAND — NO HIGH-WATER MARK WAS STAMPED BECAUSE NONE EXISTS TO STAMP.**
  11 `highest_close:` grep hits in `positions.md`, **exactly one carrying a number, and it is the
  template's `0.00 (as of YYYY-MM-DD)`.** No position has ever carried a real mark. **There was no
  `(as of …)` date to advance and no backfill `bars` call was owed or spent.** ⚠ Tomorrow's midday
  seat must read this as **absent**, not as *current and unchanged* — that distinction is the whole
  purpose of the daily date-stamp, and **with zero positions there is no date to stamp.**
  ⚠ **NO BACKFILL IS OWED FOR 2026-12-07.**
- ⚠⚠ **THE MEASUREMENT, AND IT IS NEGATIVE A THIRD CONSECUTIVE SESSION.** At 15:15 mid-session the
  VOO bar read **`c` 662.17 / `v` 65,162 / `n` 952** — exactly what would have been written as
  "today's official close" had a satellite been open. Settled at 16:05: **`c` 662.82 / `v` 73,816 /
  `n` 1,132.** **Gap −$0.650 (−0.0981%), the partial TOO LOW.** Series: **+2.135 / +2.430 / +2.170 /
  +0.10 / +1.670 / −0.570 / −0.690 / −0.650** — the negatives are now a **RUN OF THREE**, which is
  the direction in which **§5.4 silently fails to fire.** See carry-forward 3 and 4.
- **DAY'S NUMBERS (settled basis).** Equity **$95,649.8760**, day P&L **−$638.8487 (−0.6635%)**,
  since inception **−4.3501%**. Broker basis: **$95,623.13 / −$675.4993 (−0.7015%) / −4.3769%** —
  its `last_equity` 96,298.6293 is priced off `lastday_price` **669.37**, not the official 12-04
  close **669.27**, which is the whole 0.038pp difference. VOO **669.27 → 662.82 = −0.9637%**.
  **Nothing closed today: no realized P&L, no change to the loss streak.**
- ⚠ **CORE −6.2144% UNREALIZED (−$4,350.1140 on a $69,999.99 basis) IS NOT A §5 EVENT, AND THE
  DRAWDOWN NARROWED INTO THE CLOSE.** −6.3814% at 11:41 (VOO 661.64) → **−6.2144%** settled — VOO
  rose into the bell; direction computed before being written. ⚠⚠ **At −6.21% this would be 0.79pp
  from a §5.3 hard stop if it were a satellite. IT IS NOT A SATELLITE.** §5 exempts core, §2 says
  core is not sold on news, §7 forbids selling core to fund anything. **DO NOT SELL CORE.**
- **§2 IN BAND, NO REBALANCE DUE TUESDAY.** `core_in_band: true`, `rebalance_needed: false`; core
  **68.6356%** settled / **68.63%** broker, both inside 65–75%. Band edges **re-solved here** from
  the raw share count and the fixed $30,000: **floor VOO 562.5074, ceiling 908.6658 — UNMOVED,
  because neither input moved.** Margin to the floor from the settled close is **−15.1342%**, which
  **NARROWED** close-to-close from −15.9521% (12-04) as VOO fell — the floor is a fixed *price*.
  ⚠ Against the 11:41 live print (−14.9829%) it **widened**; **two true directions on two bases,
  and close-to-close is the comparable series.** ⚠ `rebalance_delta` **$1,313.06** is distance to
  the 70% **target, NOT a breach.**
- **NO ORDER IS IN §7 LIMBO.** `orders --status all` post-bell → **one order in the account's
  entire history**, the 2026-09-03 VOO core buy, `status: filled`, terminal.
  `orders --status open` → **`[]`**. Nothing was submitted here; this routine may not submit.
- **RESEARCH (07:01 seat): 6 theses, 0 accepted, 6 rejected** — `T-2026-12-07-01`…`-06`. The day's
  one clean §4 structure (`-01`, MU · SNDK ← a ~$45B NAND fab cancellation) **was killed by the
  event's own reported cause: it happened BECAUSE the NAND market is slowing.** Corpus: **299+
  unique thesis IDs, 0 ever accepted** (`grep -ciE 'verdict: *accept'` → 0 at this seat).
- ⚠⚠ **THE HOLD WAS TAKEN, AND FOR THE FIRST TIME ITS SAFETY CONDITION WAS CHECKED FIRST.** Fired
  15:15 ET (`is_open: true`, 45 min pre-bell, ~60 min before the 16:15 slot) — **14th consecutive
  early firing; RECORDED, NOT DIAGNOSED** (`control.md`: manual and scheduled runs are
  indistinguishable). Insurance commit **`a57ace9`** first, then `clock` polled at 60 s through
  **48 polls** to `is_open: false` + a 5-minute settle. ⚠ **Post-bell signature confirmed and it
  carries TOMORROW's dates** — `is_open: false`, `next_open`/`next_close` both **2026-12-08**;
  the pre-market signature carries **today's**. **That is the reliable discriminator** (the 11-24
  note recording "both dates on 2026-11-24" for a post-bell read was imprecise).
  ⚠ **Honest qualifier: the hold bought a better DOCUMENTATION figure and nothing else today**,
  because Step 2 had no operand either way. **On a day with an open satellite it is load-bearing.**
- ✅ Selftest **5/5, exit 0**, equity 95,583.02 at 15:15, `trading_blocked: false`. `control.md`
  clean: `TRADING_ENABLED: **true**`, `HALT_CLEARED_AT: none`, Notes **(none)** — **no dry-run
  masking: had an exit been owed it would have gone in for real.** `alerts.md` Open **(none)**,
  nothing SYSTEMIC. **Breaker INACTIVE 0/3** (0 **structurally** — nothing has ever closed).
  **Weekly cap 0 of 3.** ClickUp daily summary posted: **`1k61egqj2ud`**.
- **WEEK ROLLOVER: NO RESET OWED, VERIFIED AT THIS SEAT.** `week_anchor()` imported from
  `common.py` → **2026-12-07** (today is a **Monday**, weekday 0); inherited `week_of` →
  **2026-12-07**. **They match, and legitimately** — the 07:01 seat wrote the anchor
  unconditionally. Counter already 0. ⚠ Carry-forward 2's latent bug is **past its trigger date
  without damage**; the fix is still owed.
- ⚠ **`positions.md` IS DELIBERATELY +0 B AT THIS SEAT, FOLLOWING THE 12-04 PRECEDENT AND AGAINST
  TODAY'S MIDDAY SEAT.** Step 2's write is per OPEN position and there are none. The 11:41 seat
  added a 1,837 B reconciliation block to a file that is **401,831 B describing an empty ledger**;
  adding another absent-seat note serves carry-forward 8's retention ask badly and carry-forward
  12's disputed ordinal worse. **The no-operand fact is recorded here and in `journal.md` instead.**
  ⚠ Neither ordinal scheme was incremented, this seat having written 0 B to that file.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta), AND IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S TIME.**
   Observed: r1 08:00→07:01, r2 09:35→**08:36 (54m04s pre-bell, again today)**, r3 12:30→11:41,
   r4 16:15→15:16, r5 16:45→15:45. On 12-04 r5 fired **inside r4's hold**, before the close entry it
   was told to read existed, and **made two runs rewrite `state.md` and `journal.md` from the same
   parent commit** — a data-integrity risk the schedule created, not the agents. **Fix: anchor the
   schedule to `America/New_York`, not a fixed UTC instant.** ⚠ Per `control.md` **no schedule cause
   may be diagnosed from a timestamp**; the evidence is the pattern across five routines over ~24
   sessions, not any one run's clock. ⚠ **No ClickUp alert key covers this**, which is why
   `alerts.md` reads (none) while it has gone unactioned ~13 sessions. **A fifth key, or a
   schedule-sanity check in `selftest.py`, would make it loud.**
   ⚠⚠ **CORRECTED AT THIS SEAT — "ROUTINE 2 IS STRUCTURALLY INCAPABLE OF BUYING" WAS FALSE AND IS
   WITHDRAWN.** See carry-forward 13. It carried for ~6 sessions and it is the kind of claim that
   makes a flattering reading of the funnel look rigorous.
2. ⚠⚠ **FOR THE HUMAN — THE WEEK-ROLLOVER BUG PASSED ITS TRIGGER DATE TODAY, DEFUSED ONLY BY THE
   COUNTER BEING ZERO.** r5 forward-dated `week_of` to **2026-12-07** on 12-04, when `week_anchor()`
   returned **2026-11-30**; on 12-07 the labels matched, so **the one comparison that exists to fire
   the §6 reset could not fire on the one day it was for.** Harmless at 0; **with 2 or 3 of 3 spent
   it would have carried a spent cap into the new week and silently suppressed up to three legal
   buys.** The 07:01 seat reset unconditionally. **Fix: routine 5 must write `week_anchor(today)`,
   not the following Monday.**
3. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; BIDIRECTIONAL DEFECT.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat falls into
   Step 2's "get today's official close." A mark too high → §5.4 sells a position that never fell
   10% (visible); too low → **§5.4 never fires on one that did** (silent, and worse). **Fix: stamp
   only when `is_open: false` AND both `clock` dates carry today; make `is_open: true` an explicit
   abort-Step-2 branch**, as routine 2 already has — **r2's version produced the correct pre-bell
   skip on 12-01, 12-02, 12-03, 12-04 and again today, so the pattern is proven in this codebase.**
   ⚠ **Nine seats have papered over it by holding to the close by hand.** ⚠⚠ **The workaround's own
   rough edge, measured 12-04: the insurance commit r4 makes before waiting writes MID-SESSION
   sleeve percentages into the one machine-parsed block in this repo** (`0d5cd03` carried
   `core_pct: 68.82` stamped at 15:16 with `last_run` reading "IN PROGRESS"). **Cheap fix: write
   those fields as `pending` in the insurance commit** — or on a settled basis, as this seat now
   does.
4. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS, AND THE 12-04 PATH CROSSES ZERO WITHIN ONE SESSION.**
   Same session, same settled close (**669.27**): **15:15** `c` 668.58 (**−0.690**) · **15:46**
   669.18 (**−0.090**) · **15:50** 669.40 (**+0.130**) · settled **669.27**. ⚠⚠ **"The gap" is not a
   per-day scalar — its SIGN depends on when you pull**, and the drift over 35 minutes was **0.82**.
   *"A partial bar is structurally identical to a settled one"* is true **within one pull** and false
   **across two**. ⚠⚠ **NO VOLUME THRESHOLD WORKS, PROVEN: at 15:46 the partial already carried
   87.2% of the session's FINAL volume** (39,158 of 44,900). Cross-day partial-minus-settled gaps:
   **+2.135 / +2.430 / +2.170 / +0.10 / +1.670 / −0.570 / −0.690 (12-04) / −0.650 (12-07)** — **not
   constant, not converging, not single-signed, not even single-signed within one day**, and the
   last **THREE are negative**, which is the direction in which §5.4 silently fails to fire.
   ⚠⚠ **12-07 ADDS THE SHARPEST REFUTATION OF BAR-SHAPE GATING YET, AND IT NEEDS NO THRESHOLD: the
   15:15 partial was IDENTICAL to the settled bar on `o`, `h` AND `l`** (666.29 / 666.78 / 660.99 in
   both pulls) — **only `c`, `v`, `n`, `vw` moved.** Both range extremes were set before 15:15, so a
   seat judging completeness from the bar's **shape** sees a bar indistinguishable from a finished
   one while the close still has 45 minutes to move. ⚠ The volume leg got a cross-day confirmation:
   the partial carried **88.28%** of final volume (65,162 of 73,816), and **65,162 is 145.1% of
   12-04's ENTIRE settled session (44,900)** — **any absolute volume threshold calibrated on a
   recent session passes today's partial as complete.** ⚠ `vw` *fell* (664.0079 → 663.7975) while
   volume grew, the one field that hinted the bar was unfinished — **an artifact, not a gate.**
   ⚠ **`clock` remains the correct gate** (one call, no wait), **and the post-bell signature is
   `is_open: false` with both dates on TOMORROW; the pre-market one carries TODAY.**
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.
   MEASURE AFTER THE WRITE.** Instances: 10-20, 10-28, 11-11, 11-12, 12-02 ×2, 12-03, 12-04 ×4,
   12-07 ×2 at 07:01, ×3 at 11:41, **and ×2 at the 16:05 close seat** (a superlative on the
   `current_price` gap −$0.270 drafted as "another large endpoint miss" and **walked back after
   ranking it 5th of 9 by magnitude — squarely mid-range**, where "large" would have implied a
   correctable bias the series does not support; and a **second re-read of the static
   `lastday_price` +$0.100**, already recorded for 12-07 by the 08:35 seat, **reached for and NOT
   incremented**). ⚠ **Three direction words at the close seat were computed before being typed and
   all three held** (floor margin *narrowed*, core drawdown *narrowed*, VOO *down*). Earlier, **×3 at the 11:41 seat** (the §2 floor margin, which **narrowed**; the core
   drawdown, which **deepened**; VOO itself, **down** 0.4038% pre-market — all three recomputed here
   and two of them reversed the 07:01 seat's direction word within 94 minutes). ⚠⚠ **AND A FOURTH AT
   THIS SEAT, IN THE PUREST FORM THE CORPUS HAS RECORDED: the addendum commit message states
   `state.md 22174->22661 B` AND THAT NUMBER IS WRONG — the true size is 22767 B, missed by 106 B.**
   It was **predicted from the text about to be inserted instead of measured after the write**,
   which is the one thing this item says not to do, **in a commit message that cannot be amended.**
   ⚠ **Recorded rather than quietly corrected, because the wrong figure is now immutable in
   `git log` and a future seat will otherwise read it against a file that disagrees.** ⚠⚠ **AND AGAIN AT THIS SEAT, 12-07 11:41, CAUGHT IN DRAFT RATHER THAN AFTER THE COMMIT:** the
   `positions.md` note's header was written **"four lines, by design"** from intent; the block is
   **11 non-empty lines**, false by ~3×. **Replaced, not left beside its correction** — and the
   correction then grew the block it was describing, which is why the final figure now lives in
   this file and not in that one. ⚠ **The seat had read this item minutes earlier and still wrote
   the predicted number**, so the only control that has ever worked remains: **do not type a count
   until after the write, and keep it outside the file it measures.** ⚠ **Three direction words at
   this seat were computed BEFORE being written and came out as stated** (core drawdown *deepened*,
   floor margin *narrowed*, VOO *down* 1.14%) — the discipline holds for arithmetic it does not own,
   and fails on arithmetic about itself. ⚠ **A number that
   lands close is indistinguishable from one that is correct**, and **a precise self-reference is a
   fixed point** — put a byte count outside the file.
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** (no position has ever carried one; **still true after
   the 12-07 close seat, which held to the bell and stamped nothing because there was nothing to
   stamp — NO BACKFILL IS OWED FOR 12-07**). First-stamp
   basis rule, ten times supported: official `bars --adjustment all` closes only, **one basis, one
   call; re-pull the window and take the max from that pull.** **Never** `current_price`, **never**
   `lastday_price`, **never** a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, NINE observations:** −0.02, −0.25, −0.31, −0.475, +0.025,
     +0.280, +0.050, −0.5073, **−0.270 (12-07, post-bell)**. ⚠ The new one is **5th of 9 by
     magnitude — mid-range**, and that is the useful reading: **the endpoint is wrong by an
     UNPREDICTABLE amount, not a large one**, so it cannot be corrected for, only avoided. ⚠ **Neither of today's pre-market prints (669.4699, 666.57) is added**
     — the series is built from post-bell pulls, and a pre-market print is a real move, not an
     endpoint gap.
   - ⚠ **`lastday_price` vs prior official close, two distinct days: +$0.050 (12-04), +$0.100
     (12-07).** **Counted once per day** — do not grow a series by re-reading a static field.
   - ⚠ **Equity pre-market vs official-close basis: $354.59 (12-04), $19.80 (12-07 07:01),
     **−$267.42 (12-07 08:35, and the FIRST NEGATIVE)**. Neither basis is wrong; three items with a
     sign change is an observation, not a trend.
   - ⚠ **The 2026-09-28 VOO ex-dividend silently multiplied every prior close by 0.997432** —
     `highest_close` and the close it is compared against must share one adjustment basis, or §5.4
     fires on a phantom drawdown.
   - ⚠ **Occurrence counts for this field disagree across sources (196 / 161 / 166). COUNT IT
     YOURSELF.**
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (19 journal entries against 20 November sessions;
   `research_log.md` has that date's survey, so the research seat ran and the close seat's entry is
   what is absent). ⚠ **NOT a Friday pattern** — October's gaps were 10-05 (Mon) and 10-29 (Thu).
   Carried so the count is never quietly reconciled into looking complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.**
   `research_log.md` 543,500 → 120,006 B and `journal.md` 242,959 → 42,675 B (both on 12-04). **But
   `positions.md` is ~400,000 B describing ZERO positions and `weekly_review.md` is ~470,096 B and is
   explicitly never archived.** Step 6 names only `research_log`/`trade_log`/`journal`, so **no run
   has standing to truncate the other two.** Unchanged asks: **(1)** a retention rule for
   `positions.md` (excluded from rollover on the premise that it "only holds open positions", false
   for all 123 days); **(2)** a code-enforced cap on `state.md`'s `last_run`; **(3)** a rollover or
   cap for `weekly_review.md`. ⚠ **The rejected theses are this system's most valuable output, which
   is why an agent must not trim its own research log beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FIVE MEASURED DEFECTS, OPEN ESCALATION, 14 REVIEWS.
   NO SEAT MAY LOWER A BAR.** **(a) No benchmark leg** — §4 says "moved >4% … on this news" but the
   filter measures nothing relative; the candidate fix (candidate move MINUS VOO over the identical
   window) still rejected every name flagged 12-02 → 12-07, so it **discriminates, it does not
   loosen.** **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines read `true`;
   "you are late" presupposes the move went WITH the thesis. ⚠ Instance 12-07: **NVDA −7.78% printed
   `true` after a BAD disclosure — right by accident, wrong in reasoning.** **(c) An M&A spread is
   indistinguishable from a news move** (COHR/LITE) — a deal spread widens, a stale news move decays.
   **(d) THE COMPLEMENT — a clean PASS in front of a structurally dead candidate** (12-04 DOW/WLK;
   12-07 TTEK +2.59% and TXT +1.44%, both passing both columns while being first-order government
   awards). **(e) 12-07: the two columns DISAGREED in the direction of REJECTING for the first time**
   — RTX +3.95% PASSES the absolute test (<4%) and FAILS the relative leg (+4.06pp > 4pp); across
   12-02 → 12-04 the relative column had only ever agreed or tightened. ⚠ **§4 as written decides
   every rejection; the relative column is evidence, NEVER the test.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Six consecutive sessions in which a source, not the
    agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two drills; 12-04's
    LYB drill; **12-07's NAND drill, which returned "None reported" / "Not stated" AFTER the seat
    already had MICRON and SANDISK in mind, and its NVDA drill, which returned "no economics
    mechanism … at another publicly traded U.S. company"**). **"Obvious" is indistinguishable from
    "invented" once written down.** ⚠ **A named share-price reaction is not a named mechanism**
    (12-04 `-03`; 12-07 `-02`). ⚠⚠ **FAILURE MODE, 12-07 — AN EVENT WHOSE STATED CAUSE RUNS AGAINST
    ITS OWN APPARENT IMPLICATION:** Solidigm's ~$45B NAND fab cancellation is a textbook
    supply-withdrawal shape **and was reported as happening BECAUSE the NAND market is slowing**,
    i.e. caused by the demand weakness that is a headwind for MU/SNDK. **Read both halves of a
    two-sided fact before writing the mechanism.**
    ⚠⚠ **THE FUNNEL GATE SET HERE HAS ALREADY BEEN SATISFIED AND THE WORDING IS WITHDRAWN.** It read
    *"treat the 346/0 funnel as uninformative until routine 2 fires inside market hours once."*
    **Routine 2 has fired inside market hours TWICE — 11-25 (executed 09:35) and 11-27 (executed
    09:36), both verified at this seat from the committed `state.md` of `e0d0f9c` and `9a05812`.**
    The condition was met ~8 sessions before the sentence was last re-carried. ⚠ **What survives is
    the narrower and still-true point: a disciplined filter and a never-exercised execution path
    produce an identical log, and 0 of 346 has never once been tested against a real BUY intent,
    because no plan has ever carried one.** **Do not read the funnel as validated either.**
11. ⚠⚠ **`main` IS EVENTUALLY CONSISTENT. CHECK THE CONTENT ON `main`, AND IF IT IS MISSING, WAIT AND
    RE-CHECK — DO NOT REACH FOR A MANUAL PUSH.** Settled 12-07 by the one experiment that could
    settle it: `commit.py` reported `pushed: true` while the work was on neither the remote branch
    nor `main`; a manual push "fixed" it; then **the very next commit reproduced the identical
    signature and landed on `main` with NO manual push and no intervention.** So the signature is a
    **MERGE LAG, not a push failure**, and the earlier manual push was unnecessary. ⚠⚠ **CONFIRMED A
    THIRD TIME AND THE WINDOW IS NOW MEASURED, at this seat:** `commit.py` returned `pushed: true`
    at 08:41, the first read of `origin/main` **still carried the 07:01 seat's `last_run`**, and the
    content landed as **`bac003a` between 100s and 120s later, with no manual push and no
    intervention of any kind.** **Budget ~2 minutes of lag, poll it, and do nothing else.** The
    prior seat's two checks "fell inside the window" but never timed it; **this is that number, and
    it is why a seat that reads `main` once and panics is simply reading too early.** ⚠⚠ **The rule
    that conjunction suggested — "absent branch AND absent content on `main` are a push failure" —
    IS WRONG AND MUST NOT BE FOLLOWED; it fired twice on two HEALTHY pushes** and would have raised
    a false `push-failure` alert. ⚠ `pushed: true` is still not evidence on its own; **neither is a
    single read of `main`.** ⚠ **An absent session branch carries NO information** (merged branches
    are usually deleted) **and neither does a present one** — `git ls-remote --heads origin` carries
    six stale `claude/*` branches while this session's was deleted after each of two merges, so
    deletion is **not uniform**.
    ⚠⚠ **FOR THE HUMAN — THE REFLEX THIS CORRECTS IS THE DANGEROUS PART, AND IT COMPOUNDS THE NEXT
    ITEM.** A seat that sees a lagging merge and reaches for a manual push is, under the 12-04
    two-routine-overlap conditions, exactly the seat that pushes a tree it should not.
    ⚠⚠ **FOR THE HUMAN — `commit.py`'s PUSH PATH IS NOT SAFE WHEN TWO ROUTINES OVERLAP, MEASURED
    12-04.** Its docstring states *"the five routines never overlap"* — **the schedule fault has
    falsified that.** `do_push` runs `git pull --rebase origin <branch>` before pushing; with r4 and
    r5 both live on one session branch that rebase **replayed r5's in-progress insurance commit on
    top of r4's completed commit**, hit a `state.md` conflict, and left a **conflicted detached-HEAD
    mid-rebase while `commit.py` reported `pushed: true` and `ok: true`.** Pushing that HEAD would
    have **regressed `main`.** **Fixes: give each routine its own branch, and have `do_push` refuse
    to push a tree with an unresolved rebase or merge rather than reporting success.**
12. ⚠ **`positions.md`'s absent-seat ordinal runs on two irreconcilable schemes** (note chain
    89→90→91→93→94 vs the 2026-11-23 digest header's 103·104·105). **Flagged, not resolved** —
    silently renumbering a disputed counter destroys the evidence that it was disputed. ⚠ **Neither
    the 07:01 seat nor this one incremented either**, both having written 0 B to that file.
13. ⚠⚠ **NEW, AND IT IS THE REAL EXPOSURE — ROUTINE 2 BEHAVES TWO DIFFERENT WAYS ON IDENTICAL
    CONDITIONS, AND WHICH ONE A SEAT PICKS IS UNDOCUMENTED.** Given the same input (early fire,
    `is_open: false`, both `clock` dates today, a fresh plan), nine routine-2 runs split:
    - **POLLED TO THE BELL and executed inside the session: 11-25 (09:35), 11-27 (09:36).**
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, and this seat.**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock`
    itself confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin
    flip between executing it and silently dropping it for the day** — and because routine 2 is the
    only run that opens positions, a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning. ⚠ **It has cost nothing across all nine runs only because
    every plan carried zero intents.** **Fix: one explicit branch in the routine 2 prompt — hold to
    the bell when `is_open: false` AND both `clock` dates are today AND `next_open` is within N
    minutes, else skip.** ⚠ **This seat chose SKIP and states the reason plainly: with zero intents,
    `core_established: true`, and the §2 floor ~15.6% below the live print, polling to the bell could
    not have produced a different action — the choice was costless TODAY and that is not a precedent.**
