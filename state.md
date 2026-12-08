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
fixed point (carry-forward 5). **The ask for a cap enforced in code is still unactioned, 5 reviews
running.** ⚠ **This seat COMPRESSED the accumulated re-litigation prose while preserving every carry-forward
item, every "FOR THE HUMAN" ask and the decisive evidence for each. Nothing was dropped; repetition
was. The reduction is modest — see carry-forward 5, which this seat then violated describing it.** The sleeve fields carry the **07:01 PRE-MARKET** basis, with
the 12-07 official close given alongside.

```
last_run: 2026-12-08 07:01 ET 1-premarket-research — market opens 09:30 today (not a holiday); 5 theses written, 0 accepted, 5 rejected; ZERO satellite positions so §5 had NO OPERAND, and plan_today.md carries NO intents of any kind.
prior_run: 2026-12-07 16:05 ET 4-market-close-journal — held 48 polls to the post-bell signature and took every figure from one 16:05 settled pull; ZERO satellite positions, so no `highest_close` was stamped or owed.
week_of: 2026-12-07
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.7289
satellite_pct: 0.0
cash_pct: 31.2711
open_thesis_ids: none
```

⚠ **SLEEVE BASIS — 07:01 PRE-MARKET PRINT, VOO 665.70.** Core **$65,935.129386**
(99.046311231 × 665.70) + cash **$30,000.00** = equity **$95,935.129386**; broker `sleeves`
returns the same to the cent. **On the 12-07 official close (662.82) it is 68.6356 / 0.00 / 31.3644,
equity $95,649.876010 — a $285.25 difference on the same holding, and neither figure is wrong.**
⚠ **A pre-market print is NOT eligible to stamp a `highest_close`.** ⚠ Nothing in code reads these
fields: only `circuit_breaker` and `new_positions_this_week` are parsed, and `alpaca.py:144`'s
`core_pct` is computed live from the broker.

---

## Where things stand (2026-12-08, routine 1, pre-market, market opens 09:30)

- ✅ **Selftest 5/5, exit 0**, equity 95,940.08 at the read, `trading_blocked: false`. `control.md`
  clean: `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`, Notes **(none)** — **no dry-run masking.**
  `alerts.md` Open **(none)**, nothing SYSTEMIC. **Breaker INACTIVE 0/3** (0 **structurally** —
  nothing has ever closed). **Weekly cap 0 of 3.**
- ⚠⚠ **LEDGER AND BROKER AGREE. NOTHING TO MANAGE.** `grep -ci 'status: *open'` on `positions.md`
  → **0**. Broker returns **exactly one row**: the §2 core VOO **99.046311231 @ 706.74**,
  **§5-exempt, struck from the working list per the routine's own instruction, not cleared.**
  `orders --status open` → **`[]`**; `orders --status all` → **one order in the account's entire
  history**, the 2026-09-03 core buy, `filled`, terminal. **Nothing in §7 limbo.**
- ⚠ **§5.1–§5.4 ARE ABSENT ON ALL FOUR RULES, NOT PASSING**, and **no `highest_close` exists to
  advance** (11 grep hits, the only numeric one is the template's `0.00 (as of YYYY-MM-DD)`).
  **NO BACKFILL IS OWED FOR 2026-12-07** — the close seat held to the bell and correctly stamped
  nothing. **Absence is a third state, distinct from current-and-unchanged and from stale.**
- **RESEARCH: 5 theses, 0 accepted, 5 rejected** — `T-2026-12-08-01`…`-05`. Spend: **6 sweeps,
  3 drills, 6 `move` calls.** ⚠⚠ **Two rejections matter more than the count.** `-01` (ALB /
  lithium) is the **second consecutive session** in which the day's one clean supply-withdrawal
  shape died on the second half of a two-sided fact — Kemerton was abandoned **because lithium
  prices had not recovered**, and **it had already been idle since February 2026, so no supply
  leaves the market on 12-08** (ALB's own 2027 volumes unchanged). `-03` (AMD ← Vultr's $1.2B HPE
  Helios order) is **the most dangerous entry in the corpus so far: a single-clause, source-named,
  causally real mechanism that passes both priced-in columns and dies only on sourcing** — the
  event is **HPE's 2026-12-02 release**, six days stale, with no component allocation and no
  revenue-recognition timing stated anywhere. ⚠ **AMD's third appearance in four sessions on three
  unrelated events: a pattern in the agent's reaching, not the market's opportunities.**
  Corpus: **304+ unique thesis IDs, 0 ever accepted.**
- **§2 IN BAND, NO REBALANCE DUE.** `core_in_band: true`, `rebalance_needed: false`; **68.73%**
  pre-market / **68.64%** on the 12-07 close, both inside 65–75%. Band edges **re-solved here**
  from the raw share count and the fixed $30,000: **floor VOO 562.5074, ceiling 908.6658 —
  UNMOVED, because neither input moved.** Margin to the floor **−15.1342%** close-to-close
  (narrowed from −15.9521% on 12-04 as VOO fell — the floor is a fixed *price*), **−15.5014%**
  against this morning's print (widened on VOO's pre-market gain). **Two true directions on two
  bases; close-to-close is the comparable series.** ⚠ `rebalance_delta` **$1,219.46** is distance
  to the 70% **target, NOT a breach.**
- ⚠ **CORE −5.8069% UNREALIZED (−$4,064.860613 on a $69,999.989999 basis) IS NOT A §5 EVENT.**
  **Narrowed** from −6.2144% at the 12-07 close on VOO's pre-market gain; direction computed before
  being written. ⚠⚠ **At −5.81% this would be 1.19pp from a §5.3 hard stop IF IT WERE A SATELLITE.
  IT IS NOT.** §5 exempts core, §2 says core is not sold on news, §7 forbids selling core to fund
  anything. **DO NOT SELL CORE.**
- **WEEK ROLLOVER: NO RESET OWED, AND THIS WEEK THAT IS TRUE BY DATE, NOT BY LUCK.**
  `week_anchor()` from `common.py` → **2026-12-07**; inherited `week_of` → **2026-12-07**. They
  match **legitimately** — the 12-07 07:01 seat wrote the anchor unconditionally. Today is
  **Tuesday**. ⚠ Carry-forward 2's fix is still owed for the next rollover, **Monday 2026-12-14**.
- ⚠ **`positions.md` IS DELIBERATELY +0 B AT THIS SEAT**, following the 12-04 and 12-07 precedent.
  Step 6's `sell_rule_status` write is **per open position and there are none**, so the instruction
  is vacuous; adding another absent-seat note to a **401,831 B file describing an empty ledger**
  serves carry-forward 8's retention ask badly and carry-forward 12's disputed ordinal worse.
  **Neither ordinal scheme was incremented, this seat having written 0 B to that file.**
- ⚠ **MEASUREMENT (no satellite, so documentation only): `lastday_price` 662.89 vs the official
  12-07 close 662.82 = +$0.070** — third distinct day (**+0.050** 12-04, **+0.100** 12-07).
  **Counted once per day.** **Pre-market-vs-close equity spread: +$285.25**, fourth entry
  (**$354.59**, **$19.80**, **−$267.42**, **+$285.25**) — **not single-signed, not converging.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta), AND IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S TIME.**
   Observed: r1 08:00→07:01 (again today, **15th consecutive**), r2 09:35→08:36 (~54 min pre-bell),
   r3 12:30→11:41, r4 16:15→15:16, r5 16:45→15:45. On 12-04 r5 fired **inside r4's hold**, before
   the close entry it was told to read existed, and **made two runs rewrite `state.md` and
   `journal.md` from the same parent commit** — a data-integrity risk the schedule created, not the
   agents. **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.** ⚠ Per
   `control.md` **no schedule cause may be diagnosed from a timestamp**; the evidence is the pattern
   across five routines over ~24 sessions. ⚠ **No ClickUp alert key covers this**, which is why
   `alerts.md` reads (none) while it has gone unactioned ~14 sessions. **A fifth key, or a
   schedule-sanity check in `selftest.py`, would make it loud.**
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
   pre-bell skip on 12-01 through 12-04 and again on 12-07, so the pattern is proven in this
   codebase.** ⚠ **Ten seats have papered over it by holding to the close by hand.** ⚠⚠ **The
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
   12-07 ×2+×3+×2. ⚠⚠ **The purest recorded form: a 12-07 addendum commit message states
   `state.md 22174->22661 B` and the true size was 22767 B — predicted from the text about to be
   inserted instead of measured after the write, in a commit message that cannot be amended.**
   Second form, caught in draft: a `positions.md` header written **"four lines, by design"** for a
   block that was **11 non-empty lines**, false by ~3×. ⚠ **The only control that has ever worked:
   do not type a count until after the write, and keep it outside the file it measures.**
   ⚠⚠ **AND A FRESH INSTANCE AT THIS SEAT, IN THE SAME FILE AND ABOUT THE SAME FILE — CAUGHT AFTER
   THE WRITE AND CORRECTED IN PLACE RATHER THAN LEFT STANDING.** The header of this rewrite was
   drafted claiming the prose had been compressed **"by roughly two thirds."** Measured after the
   write: **28,854 B → 23,323 B, a reduction of 5,531 B = 19.17%** — ⚠ **measured at that write, and
   then this correction GREW the file again, exactly as the 12-07 one did; the final figure is in
   this run's output and commit message, NOT in here, because a precise self-reference is a fixed
   point.** **The claim overstated the
   result by roughly 3.5×, and it was typed from the intent of the edit rather than from the file
   it describes** — the same mechanism as the 12-07 commit-message instance and the "four lines, by
   design" instance, and **the third consecutive session in which this seat's arithmetic about
   ITSELF is the arithmetic that fails.** ⚠ **Recorded because the correction is the only useful
   part: a seat that compresses this file will want to claim it succeeded, and the honest figure is
   that 13 carry-forward items do not compress much without losing the evidence that makes them
   actionable.** ⚠ Three direction words at this seat WERE computed before being typed and all
   three held (core drawdown *narrowed*, floor margin *widened* against the print, VOO *down*
   0.9637% on 12-07); the one available superlative — ALB's **+3.92pp** relative priced-in leg —
   was written as *"under 4pp, but only just"* **with the number beside it** rather than as
   "barely passed." **The discipline holds for arithmetic this seat does not own, and failed again
   on arithmetic about itself.**"
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one, still true after
   the 12-07 close seat. **First-stamp basis rule, eleven times supported: official
   `bars --adjustment all` closes only, ONE basis, ONE call; re-pull the window and take the max
   from that pull.** **Never** `current_price`, **never** `lastday_price`, **never** a bar pulled
   while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, NINE observations:** −0.02, −0.25, −0.31, −0.475, +0.025,
     +0.280, +0.050, −0.5073, −0.270. ⚠ **The endpoint is wrong by an UNPREDICTABLE amount, not a
     large one**, so it cannot be corrected for, only avoided. **Pre-market prints are not added to
     this series** — a pre-market print is a real move, not an endpoint gap.
   - **`lastday_price` vs prior official close, three distinct days: +$0.050 (12-04), +$0.100
     (12-07), +$0.070 (12-08).** **Counted once per day** — do not grow a series by re-reading a
     static field.
   - **Equity pre-market vs official-close basis, four entries: $354.59, $19.80, −$267.42,
     +$285.25.** **Not single-signed, not converging.**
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
   for all 124 days); **(2)** a code-enforced cap on `state.md`'s `last_run`; **(3)** a rollover or
   cap for `weekly_review.md`. ⚠ **The rejected theses are this system's most valuable output, which
   is why an agent must not trim its own research log beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FIVE MEASURED DEFECTS, OPEN ESCALATION, 15
   REVIEWS. NO SEAT MAY LOWER A BAR.** **(a) No benchmark leg** — §4 says "moved >4% … on this
   news" but the filter measures nothing relative; the candidate fix (candidate move MINUS VOO over
   the identical window) **still rejected every name flagged 12-02 → 12-08, so it discriminates, it
   does not loosen.** **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines
   read `true`; "you are late" presupposes the move went WITH the thesis. ⚠ Instances: **12-07 NVDA
   −7.78%** and **12-08 TSLA −10.98%**, both printing `true` after BAD news — right by accident,
   wrong in reasoning. **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a
   deal spread widens, a stale news move decays. **(d) THE COMPLEMENT — a clean PASS in front of a
   structurally dead candidate**, now three sessions running: 12-04 DOW/WLK; 12-07 TTEK +2.59% and
   TXT +1.44%; **12-08 ALB +2.43%, AMD +0.22% and HPE −1.43%, all passing both columns while parts
   2 and 3 could not be written at all.** **(e) 12-07: the two columns DISAGREED in the direction of
   REJECTING for the first time** — RTX +3.95% passes the absolute test and fails the relative leg
   (+4.06pp). ⚠ **§4 as written decides every rejection; the relative column is evidence, NEVER the
   test.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** **Seven consecutive sessions** in which a source,
    not the agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two
    drills; 12-04's LYB drill; 12-07's NAND and NVDA drills; **12-08's Kemerton drill, which
    returned the closure's REASON, "the sources do not state Kemerton's tonnage or capacity", and an
    explicit no on any second-order company — AFTER the seat already had the lithium tier in mind**;
    and 12-08's LGES drill, which returned *"No source … names a publicly traded U.S. company whose
    revenue, margins, or production improves"*). **"Obvious" is indistinguishable from "invented"
    once written down.** ⚠ **A named share-price reaction is not a named mechanism** (12-04 `-03`;
    12-07 `-02`).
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
    silently renumbering a disputed counter destroys the evidence that it was disputed. ⚠ **Three
    consecutive seats have now incremented neither, all three having written 0 B to that file.**
13. ⚠⚠ **THE REAL EXPOSURE — ROUTINE 2 BEHAVES TWO DIFFERENT WAYS ON IDENTICAL CONDITIONS, AND
    WHICH ONE A SEAT PICKS IS UNDOCUMENTED.** Given the same input (early fire, `is_open: false`,
    both `clock` dates today, a fresh plan), nine routine-2 runs split:
    - **POLLED TO THE BELL and executed inside the session: 11-25 (09:35), 11-27 (09:36).**
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07.**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock`
    itself confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin
    flip between executing it and silently dropping it for the day** — and because routine 2 is the
    only run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.** ⚠ **It has cost nothing across all nine runs only because
    every plan carried zero intents, today's included.** **Fix: one explicit branch in the routine 2
    prompt — hold to the bell when `is_open: false` AND both `clock` dates are today AND `next_open`
    is within N minutes, else skip.**
    ⚠ **Withdrawn and recorded as withdrawn: "routine 2 is structurally incapable of buying" was
    FALSE** — it executed inside market hours on 11-25 and 11-27, verified from the committed
    `state.md` of `e0d0f9c` and `9a05812`. It carried ~6 sessions, and it is the kind of claim that
    makes a flattering reading of the funnel look rigorous.
