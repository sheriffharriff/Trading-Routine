# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Only `circuit_breaker` and
`new_positions_this_week` are read by code; every other field is documentation. Keep the
format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** Byte count goes
in the run's output and commit message, **never inside this file** (item 5). ⚠ **Cut the day
section, not the queue:** day-section lines are superseded tomorrow; queue lines outlive the run
that wrote them. ⚠⚠ **Nine seats have now compressed a day section and watched the file grow on
queue prose alone — item 8(2) is the fix. Rewriting the queue in place is the only lever a seat
actually has, and it is not repeatable indefinitely.**

```
last_run: 2026-12-17 16:05 ET 4-market-close-journal — fired 15:15 with the market OPEN, so the partial was pulled as a labelled diagnostic and the seat HELD 65 clock polls to the bell + a 5-min settle before taking the settled close 660.83; zero satellite positions meant Step 2 had NO OPERAND, so no high-water value was written and no date refreshed — none owed.
prior_run: 2026-12-17 11:30 ET 3-midday-management — market OPEN and the ledger held ZERO satellite positions, so Steps 2-5 had no operand at all: no backfill, no §5.1 query, no exit, no `sell_rule_status`.
week_of: 2026-12-14
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.57
satellite_pct: 0.0
cash_pct: 31.43
open_thesis_ids: none
```

✅ **SLEEVE BASIS — THE 2026-12-17 OFFICIAL CLOSE 660.83, TAKEN POST-BELL FROM ONE `--adjustment all`
PULL.** Core **$65,452.773851** + cash **$30,000.00** = equity **$95,452.773851**, core **68.5708%**,
cash **31.4292%**. ⚠ The broker read $95,391.37 (`current_price` **660.21**, −0.62 below the close) —
**$61.40 lower; the settled basis above is the one to inherit** for any §5.4 or §2 arithmetic. ⚠ No code
reads the percentage fields.

---

## Where things stand (2026-12-17 16:05 ET, routine 4 — SETTLED CLOSE TAKEN AFTER A 45-MINUTE HOLD)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true` (LIVE, paper), `trading_blocked: false`,
  `control.md` Notes **(none)**, `HALT_CLEARED_AT: none` — none needed, **breaker INACTIVE, streak 0**
  (0 *structurally*: nothing has ever closed here). `alerts.md` Open incidents **(none)**.
- ⚠⚠ **FIRED 15:15 ET WITH `is_open: true` AND 45 MIN LEFT — THE carry-3 DEFECT, MET FOR THE 18th TIME.**
  Per carry-4's standing instruction: partial pulled FIRST and labelled *diagnostic — stamps nothing*,
  then held on the only correct gate — **`is_open: false` WITH BOTH `clock` DATES ON 2026-12-18**, reached
  at **poll 65**, 21:00:04 UTC — then a 5-min settle and one `bars --days 1 --adjustment all`.
- ✅ **STRONG UP DAY. VOO settled 660.83, +3.2757%, CLOSING AT ITS OWN HIGH** (`o` 647.94, `l` 647.94,
  `h` = `c` = 660.83). Equity **$95,452.773851**, day **+$2,076.010683 (+2.2233%)**, since inception
  **−4.5472%**. **660.83 ranks 10th-LOWEST of the 74 sessions since entry** (ranked against the full
  window pull, not asserted) — a large recovery that still sits in the bottom seventh of the range.
- ⚠⚠ **STEP 2 HAD NO OPERAND, AND THAT IS A COMPLETE RESULT, NOT A SKIPPED STEP.**
  `grep -ci 'status: *open' positions.md` → **0** against one §5-exempt core row;
  `grep -cE '^- *highest_close:' positions.md` → **1**, still `positions.md:53`, the template's
  `0.00 (as of YYYY-MM-DD)`. **No value written, no date refreshed, NONE OWED** — with zero positions
  there is no mark whose date could go stale (carry-6). **0 B to `positions.md`, 20th consecutive seat.**
  ⚠ **The moment a satellite exists the DATE is written EVERY day, value moved or not.**
- ⚠⚠ **CORE CAME BACK INSIDE BOTH FIRED THRESHOLDS — §5.3 AND §5.4 BOTH LAPSED ON THE SETTLED CLOSE.**
  Re-derived from ONE `bars --days 160 --adjustment all` pull (74 sessions since the 2026-09-03 entry),
  **not read off a label** (carry-6): high since entry **716.29 (2026-10-06)**, entry-date close **708.88**,
  both unchanged. Core is **−6.4960%** from the 706.74 entry (**+3.5618 ABOVE** the −7% level 657.2682) and
  **−7.7427%** from the high (**+16.1690 / +2.5081% ABOVE** the −10% level 644.6610). **Both had been met
  for weeks. CORE IS §5-EXEMPT EITHER WAY — NOTHING WAS DONE. DO NOT SELL CORE.** ⚠ **Recorded so a later
  seat does not read the earlier "both have fired" lines as current.** ⚠ Not a `highest_close` stamp.
- **§2 IN BAND, NO REBALANCE DUE TOMORROW.** Core **68.5708%**, inside 65–75%. `core_in_band: true`,
  `rebalance_needed: false`; the **$1,364.1678** delta is distance to the 70% **target**, not a breach.
  65% floor at VOO **562.5074**, ceiling **908.6658**; floor margin **$9,738.488136** both ways
  (`core−(13/7)·cash` = `(core−0.65·eq)/0.35`).
- **NOTHING TRADED, NOTHING CLOSED, NOTHING IN LIMBO.** `orders --status all` → **one** order in account
  history, the 2026-09-03 core fill, `filled`/terminal. **No order was created today by any seat**, so §7's
  overnight-limbo case does not arise. No realised P&L; streak unchanged at **0 of 3**.
- **PLAN vs OUTCOME: IDENTICAL.** `plan_today.md` carried zero BUY, zero SELL, no rebalance; r2 took its
  **14th consecutive pre-bell skip**, r3 found no operand, and this seat placed nothing. **No gate blocked
  anything** — all six were open. **6 theses, 0 accepted, 6 rejected** (`T-2026-12-17-01`…`-06`); **three
  queries returned explicit nulls, including one from the Federal Register itself** (none of six final
  rules published 12-16→17 names a publicly traded US company). **389 theses, 0 accepted.**
- ⚠ **WEEK ROLLOVER — NO RESET OWED, BENIGN MATCH, BOTH LEGS RE-TESTED.** `week_anchor(2026-12-17)` →
  **2026-12-14** = stored `week_of`, **and** today (Thu, 2026-W51, weekday 4) falls **inside** that ISO
  week — carry-2's distinguishing test, both legs hold. Counter **0 of 3**, **17th unused week.**
  ⚠⚠ **TOMORROW IS FRIDAY: the routine-5 prompt bug (carry-2) is the next seat's to face.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta). IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, AND IT HAS DISARMED THE ONLY RUN THAT MAY
   TRADE.** r1 08:00→**07:01**, r2 09:35→**08:36**, r3 12:30→**11:30–11:41 (r3's offset is NOT
   fixed)**, r4 16:15→**15:15 with the market OPEN**, r5 16:45→**15:45, 15 min BEFORE the bell**.
   **42nd consecutive early firing (12-17 r4: 15:15 for a 16:15 slot, ~60 min — WITH THE MARKET OPEN AND
   45 MIN LEFT, i.e. the carry-3 case, held out by hand at a cost of 65 clock polls).**
   ⚠ **12-16 CONFIRMS THE NON-UNIFORMITY FROM BOTH SIDES IN ONE DAY: the same offset pushed r2 to
   the wrong side of the bell (barred by §7) and left r3 comfortably inside the session (cost nil).**
   **14th routine-2 PRE-BELL SKIP, ENUMERATED: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08,
   12-09, 12-10, 12-11, 12-14, 12-15, 12-16, 12-17 — fourteen.**
   ⚠⚠ **THE HARM IS NOT UNIFORM AND r2 IS WHERE IT LANDS: the same ~50–60 min pushes r2 to the
   wrong side of the bell, where §7 bars it from acting at all, while r1 and r3 lose nothing.
   FIX r2 FIRST.** ⚠⚠ **THE SYSTEM CANNOT CURRENTLY EXECUTE A TRADE ON ITS SCHEDULED SLOT, AND THE
   ONLY REASON THAT HAS COST NOTHING IS THAT EVERY PLAN SINCE 11-30 HAS BEEN EMPTY — seventeen of
   them, 12-17 included. The first plan carrying a real BUY will have it dropped** — the loss is
   latent, not absent, and **not** self-limiting.
   ⚠⚠ **IT IS ALSO A SEQUENCING FAULT, ON ITS 2nd CONSECUTIVE FRIDAY:** r5 ran inside r4's hold on
   12-04 and again on 12-11, with `journal.md` carrying NO entry for the week's last day either
   time, so Step 5 read the week one day short — measured both times, not inferred. On 12-04 two
   runs rewrote `state.md` and `journal.md` from the same parent commit, a data-integrity risk the
   schedule created, not the agents. **Fix: anchor the schedule to `America/New_York`, not a fixed
   UTC instant.**
   ⚠ Per `control.md` **no schedule cause may be diagnosed from a timestamp**; the evidence is the
   pattern across five routines over ~30 sessions. ⚠ **No ClickUp alert key covers this** — hence
   `alerts.md` (none) while it has gone unactioned ~20 sessions. **A fifth key, or a schedule-sanity
   check in `selftest.py`, would make it loud.** ⚠⚠ **ESCALATED BY PUSH NOTIFICATION 12-11 and
   12-15. 12-16 and 12-17 r2 deliberately sent NONE: each found the day identical to its predecessor
   (empty plan, zero realised cost), and a same-week repeat with no new information is noise, not
   escalation. ⚠ The threshold for the next notification is a NEW cost, not another instance.**
   ⚠⚠ **This is the fault that makes item 13 load-bearing.**
2. ✅⚠⚠ **THE 12-11 DEVIATION PAID OFF ON 2026-12-14 — MEASURED, NOT PREDICTED — AND THE PROMPT FIX
   IS STILL OWED.**
   ⚠ **12-15 NOTE, SO A LATER SEAT DOES NOT MISREAD A MATCHING LABEL AS THE BUG:** `week_anchor()`
   **2026-12-14** matched the stored `week_of` **2026-12-14**, and it matched **legitimately** —
   yesterday's r1 did the reset and today (Tue) is inside that ISO week. **The distinguishing test is
   that `week_anchor(today)` equals the label AND today falls inside that ISO week**; the bug
   produces a match with today OUTSIDE it. **Both held; nothing was suppressed.** ⚠⚠ **THE §6 WEEK RESET FIRED THIS MORNING** because `week_anchor(2026-12-14)` →
   **2026-12-14** disagreed with the inherited `week_of` **2026-12-07**; had Friday written "next
   Monday" the labels would have matched and **the only reset that exists for today could not have
   fired.** It was a value no-op on every prior run and was **observably load-bearing today**
   (counter 0 → 0, so nothing was actually saved — the mechanism worked, the stakes were nil).
   **History below.** Step 6 of routine 5 says set `week_of` to
   *"next Monday"*; the 12-11 seat wrote **`week_anchor(2026-12-11)` → `2026-12-07`** instead, so
   Monday 2026-12-14's `week_anchor` **disagrees** with `week_of` and the backup reset stays armed.
   `common.py:239` documents the anchor as existing for exactly that purpose. **Both fields were
   already at target, so the write was a VALUE NO-OP (0 → 0, 12-07 → 12-07).** Precedent for the bug:
   12-04 r5 forward-dated to 2026-12-07 when `week_anchor()` returned 2026-11-30, so 12-07's reset
   could not fire. **Harmless at a 0 counter; with 2 or 3 of 3 spent a forward-dated label would
   carry a spent cap into the new week and silently suppress up to three legal buys.**
   ⚠⚠ **FOR THE HUMAN — FIX THE ROUTINE 5 PROMPT: it must say `week_anchor(today)`, not the
   following Monday. Until it does, every Friday seat has to make this deviation and justify it,
   and one that follows the prompt literally re-arms the bug.**
3. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD, AND 12-09 PRICED THE DEFECT: A
   MID-SESSION STAMP WOULD HAVE BEEN WRONG BY −3.92 (0.5885% OF PRICE), IN THE SILENT DIRECTION.**
   Its only market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat
   falls into Step 2's "get today's official close." **A mark too HIGH → §5.4 sells a position that
   never fell 10% (visible); too LOW → §5.4 NEVER FIRES on one that did (silent, and worse).**
   **Fix: stamp only when `is_open: false` AND both `clock` dates carry TOMORROW; make
   `is_open: true` an abort-Step-2 branch**, as r2 already has — **proven in this codebase by r2's
   correct pre-bell skip on 11-30→12-04, 12-07, 12-08, 12-09, 12-10.** ⚠ **SEVENTEEN seats have
   papered over it by hand** (12-09: 43 polls; 12-10: 44; 12-14: 44; 12-15: 44; **12-16: 57 polls**, each + a 5-min settle). ⚠⚠ **The
   hold is LOAD-BEARING, not sufficient — it works only while every future seat notices.**
   ⚠⚠ **BOTH DIRECTIONS AND BOTH MAGNITUDES ARE NOW MEASURED ON REAL BARS:** 12-14 partial 644.01 vs
   settled 641.40 (**+2.610**, the VISIBLE direction — §5.4 sells a position that never fell — where
   12-09's −3.92 was the silent one; day mis-stated by **0.277pp**); 12-15 partial 637.265 vs 632.88
   (**+4.385**, the series maximum at 1.1186× the prior record; day mis-stated by **0.4644pp**, 1.68× the
   12-14 figure); 12-16 partial 641.195 vs 639.87 (**+1.325**, 10th of 15); **12-17 partial 660.15 vs settled
   660.83 (−0.68, 4th-SMALLEST of 16 — yet the session that produced the series' STRONGEST evidence
   against every shortcut to the guard: see item 4's volume and bar-shape legs).**
   ⚠⚠ **12-16 IS THE MORE DANGEROUS DATA POINT PRECISELY BECAUSE THE SAVING SHRANK: a seat that judges the
   hold by what it saved on the LAST session calls it marginal, stops holding, and then meets a +4.385 or
   −3.92 day with a mid-session stamp. THE JUSTIFICATION IS THE 8.305-WIDE BAND AND THE UNPREDICTABLE
   SIGN, NEVER THE LAST OBSERVATION.** ✅ Its rough edge
   (mid-session percentages in the machine-parsed block) is fixed by writing them `pending` — done
   12-08 `5c5debc`, 12-09 `8e2cd7b`, at no cost. **What remains owed is the GUARD.**
4. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS AND ITS SIGN DEPENDS ON WHEN YOU PULL. NO GATE IS
   CALIBRATABLE — USE `clock`.** *(Tightened in place 12-15 per item 8(2); every measured number is
   retained, the repeated argument is not.)*
   - **Partial-minus-settled, same session, FIFTEEN readings:** +2.135 / +2.430 / +2.170 / +0.10 /
     +1.670 / −0.570 / −0.690 / −0.650 / **−3.92** / +1.215 / +1.39 / +2.610 / +2.150 / **+4.385** /
     **+1.325** / **−0.68**
     (12-16 r4: partial 641.195 vs settled 639.87 — 10th of fifteen, NOT a record; **12-17 r4: partial
     660.15 at 15:16 vs settled 660.83 — RANKED BEFORE BEING WRITTEN: 4th-SMALLEST of SIXTEEN by
     magnitude, NOT a record (+4.385 stands); 11 positive / 5 negative of 16**)
     (the last two of the 12-14 pair are partials 644.01/643.55 vs settled 641.40; **+4.385 is 12-15 r4,
     the series maximum at 1.1186× the prior max −3.92**). **Spans
     +4.385 to −3.92 — an 8.305-wide band, not constant, not converging, not single-signed; 11 of 16
     positive.** ⚠⚠ **BOTH DIRECTIONS NOW SIT AT NEAR-EQUAL MAGNITUDE (+4.385 / −3.92) — that is the
     argument for a GUARD, not for a correction factor.** ⚠⚠ **ANY SEAT QUOTING A RECENT RUN OF SIGNS IS QUOTING A SUPERSEDED LINE — "the
     last four are negative" has been wrong twice. Do NOT correct a stamp by the recent signs.**
   - **It drifts WITHIN one session too:** 12-04, same settled 669.27 — 15:15 **−0.690** · 15:46
     **−0.090** · 15:50 **+0.130**: 0.82 of drift and a sign change in 35 minutes.
   - **NO VOLUME GATE WORKS — EIGHT READINGS, BOTH GATE FAMILIES DEAD.** Partials carried **87.2% /
     88.28% / 79.47% / 82.44% / 71.75% / 75.79% / 84.43% / 92.3871%** of final volume, and four of them each
     exceeded a recent day's **entire settled session** (145.1% / 104.84% / 158.80% / 112.09%).
     ⚠⚠ **12-14 put both failure directions in ONE bar: 71.75% is the series MINIMUM (so any
     fraction-of-final gate above it fails) while that same bar carried 112.09% of 12-11's whole settled
     session (so an absolute gate calibrated on last week passes it). 12-15 repeats it without a new
     minimum — 75.79% (61,767 of 81,495), 2nd-lowest of six, yet carrying 137.88% of 12-08's and 104.38% of
     12-09's ENTIRE settled sessions.** ⚠ 12-16's 84.43% (50,895 of 60,279) lands mid-range on a day the
     close still moved 1.325.
     ⚠⚠ **12-17 IS THE 8th READING AND A NEW SERIES MAXIMUM: 92.3871% (142,727 of 154,488), RANKED BEFORE
     BEING WRITTEN — above the prior max 88.28%, so the spread becomes 71.75%–92.3871%. A PARTIAL CARRYING
     92% OF THE SESSION'S FINAL VOLUME STILL HAD A CLOSE WRONG BY 0.68 — the STRONGEST refutation the
     series has produced: the most final-looking partial ever measured was still not final, so the UPPER
     end of the spread is now as useless as the lower. NO value in 71.75%–92.3871% separates a final bar
     from a partial.**
   - **BAR-SHAPE GATING ALSO FAILS — WHICH FIELDS ARE FINAL CHANGES DAY TO DAY, SEVEN DISTINCT SHAPES IN
     SEVEN MEASURED DAYS.** 12-07: `o`, `h` **and** `l` final, only `c` moved. 12-09 / 12-10: `o`, `h` final
     but **`l` moved** (−1.41, −2.02). 12-14: `o`, `h` final in both partials, **`l` moved** 642.98 →
     641.40. 12-15: `o`, `h` final, **`l` moved** 635.48 → 632.84. 12-16: `o` 635.97, `h` 641.84 **and** `l`
     632.34 ALL final, only `c` moved (641.195 → 639.87) — **so the low was final on TWO of six, and 12-16
     did NOT close at its low, unlike 12-14 and 12-15.**
     ⚠⚠ **THIS KILLS SHAPE GATING RATHER THAN RESCUING IT: "o/h/l all final" was TRUE of a 15:16 bar whose
     close was still wrong by 1.325 — the one shape a gate would trust is exactly the shape that passed a
     wrong `c`, the only field Step 2 reads.** On 12-14 and 12-15 `c` and `l` converged only in the settled
     bar; on 12-16 they never did.
     ⚠⚠ **AND 12-17 BREAKS THE LAST REGULARITY THE SERIES HAD: THE HIGH WAS NOT FINAL.** `o` 647.94 and `l`
     647.94 were BOTH final at 15:16, but **`h` MOVED 660.42 → 660.83** and `c` moved 660.15 → 660.83; the
     settled bar **closed AT its high** (`h` = `c` = 660.83), `n` 2219 → 2501. **Of SEVEN measured days `h`
     was final on six and NOT on the seventh — "o and h are always final" was a description of six sessions,
     never a rule, and the last field a shape gate could have leaned on is gone.**
   - ⚠ **`clock` is the only correct gate** (one call, no wait): **post-bell = `is_open: false` with
     both dates on TOMORROW; pre-market carries TODAY.** Re-confirmed 12-15 07:01:27, both dates
     2026-12-15 (pre-market).
   - ⚠⚠ **STANDING INSTRUCTION, ANY ROUTINE-4 SEAT FIRING MID-SESSION: pull the partial FIRST, label
     it `diagnostic — stamps nothing`, hold, then add the gap here.** It is the only reason −3.92 and
     +1.215 exist as numbers rather than as silently wrong marks.
   - ✅ **Settled-bar immutability spot-check, PARTIALLY RESOLVED.** 12-09's settled volume was
     recorded as **59,104** and reads **59,174** on two later independent `--adjustment all` pulls
     (+70). **The likelier reading is a transcription error at the 12-09 seat, not late prints
     mutating a settled bar** — stated as likelier, **NOT as proof**; a shallow clone cannot recover
     that seat's JSON. **"The settled bar is immutable" survives; the recording of it did not.**
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.
   MEASURE AFTER THE WRITE.** Instances: 10-20, 10-28, 11-11, 11-12, 12-02 ×2, 12-03, 12-04 ×4,
   12-07 ×7, 12-08 ×1. ⚠⚠ **Purest recorded form: a 12-07 addendum commit message states
   `state.md 22174->22661 B` while the true size was 22767 B — predicted from the text about to be
   inserted instead of measured after the write, in a commit message that cannot be amended.**
   Second: a `positions.md` header written **"four lines, by design"** for an 11-line block.
   Third: a 12-08 seat claimed a compression **"by roughly two thirds"** when measurement gave
   **19.17%**. ⚠⚠ **And the 12-08 close seat CAUGHT ITSELF MID-CLAIM — "compressed rather than
   grew" was true of one section and FALSE of the file.**
   ⚠ **The only control that has ever worked: do not type a count until after the write, and keep it
   outside the file it measures.** ⚠ **12-15 ranked FOUR superlatives against their full
   prior series before writing them and the ranking CHANGED THE WORDING in three. 12-17 ranked four more
   and only ONE survived: the +$785.436833 equity gap IS a record (1.9294× the prior max); −$0.040
   `lastday_price` is NOT (3rd-smallest of nine); VOO −3.94% is NOT (3rd of five); 639.87 is the 3rd-lowest
   of 73 sessions, NOT the lowest.** ⚠⚠ **A superlative that survives ranking and one that dies by it are
   both this item working — write the RANK, not the adjective.**
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one. **First-stamp
   basis rule: official `bars --adjustment all` closes only, ONE basis, ONE call; re-pull the window
   and take the max from that pull.** **Never** `current_price`, **never** `lastday_price`, **never**
   a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, FIFTEEN post-bell observations:** −0.02, −0.25, −0.31,
     −0.475, +0.025, +0.280, +0.050, −0.5073, −0.270, −0.14, +0.290, −0.645, +0.69, **+1.0100**,
     **+0.3300**
     (12-15 r4, `current_price` 633.89 vs settled 632.88 — **THE RECORD, ranked before being written:
     largest of the fourteen by magnitude at 1.4638× the prior max +0.69, and largest positive by the
     same factor**).
     ⚠⚠ **+1.0100 is HIGH — the direction in which §5.4 fires on a position that never fell — and it was
     the 2nd consecutive record set in that direction.**
     ⚠ **12-16 r4 adds +0.3300 (`current_price` 640.20 vs settled 639.87) — 6th of fifteen by magnitude,
     NOT a record. The run of records in the HIGH direction STOPS at two.**
     ⚠ **12-17 r4 adds −0.6200 (`current_price` 660.21 vs settled 660.83) — RANKED BEFORE BEING WRITTEN:
     4th-LARGEST of SIXTEEN by magnitude, NOT a record (+1.0100 stands).** With it the count becomes
     **SEVEN POSITIVE / NINE NEGATIVE of sixteen** — still interleaved, still no readable bias.
     ⚠ **It is the LOW direction, in which §5.4 FAILS to fire on a position that did fall — the silent one.**
     ⚠⚠ **EVERY COUNT ON THIS LINE IS RE-COUNTED FROM THE ENUMERATION, NEVER INCREMENTED FROM THE PROSE —
     item-14 class, corrected once at the 12-15 seat** (the line read "Nine of thirteen negative" above an
     enumeration showing EIGHT of thirteen). **Logged rather than silently fixed, because an inherited count
     drifting from the series beside it is the evidence that it drifts.** ⚠ Positives interleaved
     throughout — **do NOT read a bias in. The endpoint is wrong by an UNPREDICTABLE amount: it cannot be
     corrected for, only avoided.**
     ⚠ **Pre-market prints are NOT filed here — 12-15's 644.83, 12-17's 647.80 and 646.545; this
     series is post-bell pulls only.**
   - **`lastday_price` vs prior official close, EIGHT days:** +$0.050 · +$0.100 · +$0.070 · +$0.210 ·
     −$0.030 · −$0.115 · −$0.010 · **−$0.380 (12-15, THE RECORD: 1.81× the prior max and 3.30× the
     prior largest negative)** · **−$0.040 (12-17 r1: 639.83 vs 639.87)**. ⚠ **12-17 ranked before being
     written: 3rd-SMALLEST of the nine by magnitude, NOT a record; FIFTH consecutive negative, which is
     STILL NOT a direction.** **Counted once per day — filed for 2026-12-17 by r1; 12-17 r2 RE-OBSERVED
     639.83 against 639.87 and added NO entry, and 12-17 r4 RE-OBSERVED THE SAME 639.83 POST-BELL and
     likewise added none. Three reads, one entry: the rule working, not a skipped step.**
   - ⚠ **THE POST-BELL EQUITY GAP IS NOT A NEW SERIES — IT IS THE `current_price` LEG RESTATED.** 12-17
     r4: broker `equity` $95,391.37 vs the settled basis $95,452.773851 = **−$61.403851**, and
     `qty × (660.21 − 660.83)` = **−$61.408686** — the whole gap, to 0.0048 of rounding. **Filed here as an
     identity, NOT as an entry in either series below.**
   - **Equity pre-market vs official-close basis, NINE entries:** +$354.59 · +$19.80 · −$267.42 ·
     +$285.25 · −$356.57 · −$407.08 · +$272.87 · +$185.22 ·
     +$339.73 ·
     **+$785.436833 (12-17 r1: $94,162.20 vs the $93,376.763167 close basis)**. ⚠⚠ **12-17 IS A RECORD,
     ranked before being written: LARGEST of the ten by magnitude at 1.9294× the prior max (−$407.08) and
     largest POSITIVE at 2.2151× the prior (+$354.59); 4th consecutive positive.** Not single-signed, not
     converging. ⚠ **It is a BASIS ARTIFACT, not a gain** — VOO printed 647.80 pre-market against a
     639.87 close, and `qty × 7.93` ≈ the whole gap.
     ⚠⚠ **THE GAP ALSO DRIFTS WITHIN ONE PRE-MARKET SESSION, MEASURED 12-17: +$785.436833 at 07:01 →
     **+$661.136833** at 08:36 against the same settled basis, −$124.30 in 95 minutes as VOO printed
     647.80 → 646.545. **FILED AS DRIFT, NOT AS AN 11th ENTRY — one entry per day, r1's stands.** It is
     the equity analogue of item 4's partial-bar drift: a pre-market basis is not even stable against
     itself, which is a second reason not to compute §2 or §5.4 off one.**
     ⚠ **THREE POINTS, NO SERIES CLAIMED: the selftest and `sleeves` read equity apart INSIDE THE SAME
     MINUTE — $20.80 (12-14), $22.78 (12-15), $30.70 (12-17: $94,192.90 vs $94,162.20), all pre-market.**
     **No direction is read into them** — consistent with the endpoint being uncorrectable, not evidence
     about its size.
   - ⚠⚠ **A CORPORATE ACTION CAN CORRUPT THE BASIS OUTRIGHT, NOT JUST SHIFT IT — SEE ITEM 15.** The
     2026-09-28 VOO ex-dividend silently multiplied every prior close by **0.997432**; a spin-off has
     been measured **inverting the sign.** **`highest_close` and the close it is compared against
     must share one adjustment basis, or §5.4 fires on a phantom drawdown. Record the basis with the
     mark.** The failure is silent.
   - ⚠⚠ **COUNT THE RIGHT THING.** Prose occurrence counts disagree (196/161/166/167/168) and
     **rise every run that describes the field**, so they will never settle. **Exactly ONE match is
     a `highest_close:` FIELD line** (`positions.md:53`, the template's `0.00 (as of YYYY-MM-DD)`) —
     re-checked at the 12-15, 12-16 and **12-17** CLOSE seats, still one.
     **The prose count is noise; the field count is the only one Step 2 acts on.**
     ⚠⚠ **THE DISTINCTION THE ROUTINE-4 PROMPT TURNS ON, BECAUSE IT IS EASY TO COLLAPSE: "no mark was
     updated" and "every mark is current" are the SAME file state here and MEAN OPPOSITE THINGS. With zero
     positions there is no mark whose date could go stale, so Step 2 has NO OPERAND and NO BACKFILL IS OWED
     — that is NOT a skipped step and NOT a debt. The moment a satellite position exists, the DATE must be
     written EVERY day whether or not the value moves, or the midday run cannot tell a current mark from an
     abandoned one.** **Stated at the 12-16 close seat, re-applied unchanged at 12-17 r3 and 12-17 r4.**
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (19 journal entries against 20 November sessions;
   `research_log.md` has that date's survey, so the research seat ran and the close seat's entry is
   what is absent). ⚠ **NOT a Friday pattern** — October's gaps were 10-05 (Mon) and 10-29 (Thu).
   Carried so the count is never quietly reconciled into looking complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.**
   `research_log.md` 543,500 → 120,006 B and `journal.md` 242,959 → 42,675 B (both on 12-04). **But
   `positions.md` is 407,296 B describing ZERO positions and `weekly_review.md` is 500,729 B and is
   explicitly never archived.** ⚠ **Both held EXACTLY flat again at 12-17 r3 — the **19th**
   consecutive seat wrote 0 B to `positions.md` (carry-12), and no routine but 5 touches
   `weekly_review.md`. Flat is the ceiling an agent can reach here; neither file can be shrunk by
   any run that has standing to write it.** Step 6 names only `research_log`/`trade_log`/`journal`,
   so **no run has standing to truncate the other two.** Unchanged asks: **(1)** a retention rule
   for `positions.md` (excluded from rollover on the premise that it "only holds open positions",
   false for all 127 days — **now seven runs old and unactioned**); **(2)** a code-enforced cap on
   `state.md`'s `last_run`; **(3)** a rollover or cap for `weekly_review.md`.
   ⚠⚠ **ON ASK (2) — THIRTEEN OF THE LAST FOURTEEN SEATS COMPRESSED A DAY SECTION AND WATCHED
   `state.md` GROW ANYWAY, EACH ON ONE SESSION'S NEW MEASURED EVIDENCE ALONE.** 12-15 r4 rewrote six
   items in place, 12-16 r1 nine, 12-17 r1 eight — **all grew net.** ⚠⚠ **12-17 r4 IS THE CLEANEST
   DEMONSTRATION YET AND IT STILL LOST: it rewrote items 4, 6, 10 and 17 in place — including deleting
   item 17's entire superseded "both thresholds have fired" narrative, now resolved — and the file STILL
   grew, because one session delivered a new volume-fraction maximum, the first non-final HIGH, two §5
   conditions lapsing and a new benchmark-excess reading. THE LEVER IS REAL AND IT IS SMALLER THAN THE
   INFLOW ON ANY SESSION THAT MEASURES SOMETHING.** ⚠⚠ **ONLY the two no-order,
   no-session routine-2 seats have held it near flat (12-16 r2 56,154 → 53,389 B; 12-17 r2 rewrote
   items 1, 6, 8, 13 to land within ~0.2% of its 57,550 B inheritance), AND THAT IS THE MECHANISM MADE
   VISIBLE, NOT A COUNTEREXAMPLE: a seat that reaches no session has almost nothing arriving to
   displace the prose it squeezes out. THE LEVER WORKS ONLY ON A DAY THAT MEASURES NOTHING — exactly
   the day nobody needs it, and 12-17 r2 still grew slightly because even an idle seat measured one
   new thing (the intra-pre-market equity drift). A code-enforced cap is the only fix that survives a
   busy session.**
   ⚠ **The before/after byte counts live in the run output and commit message, NOT here —
   item 5's only control that has ever worked is to keep a count outside the file it measures.**
   ⚠ **The rejected theses are this system's most valuable output, which is why an agent must not
   trim its own research log beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: EIGHT MEASURED DEFECTS, OPEN ESCALATION, 19
   REVIEWS. NO SEAT MAY LOWER A BAR.**
   **(a) No benchmark leg** — §4 says "moved >4% … on this news" but the filter measures nothing
   relative. ⚠⚠ **And "a relative leg discriminates, it does not loosen" IS FALSIFIED: it is tighter
   only while the index is DOWN; with VOO up x%, a candidate up (4+x)% fails absolutely and passes
   relatively.** ⚠⚠ **THE BENCHMARK CAN FAIL ITS OWN ABSOLUTE TEST, AND ITS VERDICT IS UNSTABLE
   SESSION-TO-SESSION — `move --symbol VOO --sessions 5`, three sessions running: 12-11 679.43 →
   646.845, −4.80%, `true`; 12-14 669.27 → 648.44, −3.11%, `false`; 12-15 662.82 → 641.40, −3.23%,
   `false`; 12-16 665.67 → 632.88, −4.93%, `true` (LARGEST of the series by magnitude); ⚠⚠ 12-17
   666.11 → 639.87, −3.94%, `false`** — fail, pass, pass, FAIL, pass on rolled windows and NO new
   information. ⚠ **12-17 ranked before being written: 3rd of the five by magnitude, NOT a record.**
   The benchmark fails its own absolute test in **two of five** readings. At −4.93% a candidate down 8.93% "passes" relatively; at −3.23%, one down
   7.23% does. **The relative leg is
   loose, not tight, in every configuration measured — it is NOT a drop-in tightening, and whatever
   the fix is, it cannot be a leg whose sign flips when the window rolls.**
   **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines read `true`; "you are
   late" presupposes the move went WITH the thesis. Instances: 12-07 NVDA −7.78%; 12-08 TSLA
   −10.98%; 12-09 ×3 (MU −9.11%, LULU −7.53%, ALB −4.09%); 12-10 ALAB −7.29%; ⚠⚠ **12-11 ×3 —
   CAT −11.07%, CRWV −19.56%, GEV −17.81%, all `priced_in: true` on stocks that got 11%, 20% and
   18% CHEAPER. This EQUALS 12-09's three-in-one-session crop (it does not exceed it), and CRWV
   −19.56% is the LARGEST-MAGNITUDE instance of the whole series, 1.78× the prior record (TSLA
   −10.98%) — both ranked before being written.** ⚠⚠ **12-15 ADDS NET
   −13.97% (362.13 → 311.55) — a stock 14% CHEAPER returning "LATE - skip". RANKED BEFORE BEING
   WRITTEN: 3rd of TEN by magnitude, NOT a record** (CRWV −19.56%, GEV −17.81% are larger).
   **ALB remains the sharpest single illustration:
   +2.43%/`false` on 12-08 → −4.09%/`true` on 12-09 on an UNCHANGED event.**
   **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a deal spread widens, a
   stale news move decays.
   **(d) THE COMPLEMENT — a clean PASS in front of a structurally dead candidate**, **NINE sessions
   running** and then a break: 12-04 DOW/WLK; 12-07 TTEK/TXT; 12-08 ALB/AMD/HPE; 12-09 AVAV; 12-10 CDNS;
   12-11 ×3 (LHX −1.43%/+3.37pp, AMZN −3.42%/+1.38pp, VST −1.54%/+3.26pp); 12-14 DVA (−2.98%/+0.13pp);
   12-15 ORCL (+3.96%/`false`, though ORCL also appears under (e) — one event in two columns, not two
   defects). ⚠⚠ **12-16 AND 12-17 ADD NO INSTANCE AND THE REASON MATTERS: both runs identified NO
   Company B at all, so no priced-in call was spent and the filter had nothing to pass or fail. A
   two-session gap in this series is NOT the defect receding — it is the funnel dying one stage earlier.**
   **(e) The two columns can DISAGREE in the direction of REJECTING** — 12-07 RTX +3.95% passes
   absolute, fails relative (+4.06pp); 12-09 HPQ +2.05% / +4.10pp is the second; ⚠⚠ **12-15 ORCL
   +3.96% (94.805 → 98.56) passes the absolute column by 0.04pp while sitting +7.19pp over the
   index — the THIRD instance and the LARGEST relative gap of the three, ranked before being
   written.** ⚠ **ORCL is the first-order name §4 excludes, so the verdict decided nothing — the
   instance is about the filter, not the candidate.**
   **(f) A CORPORATE ACTION CAN MANUFACTURE THE VERDICT OUTRIGHT — SEE ITEM 15.**
   **(g) THE FIVE-SESSION WINDOW IS BLIND TO A SLOW RE-RATING.** §4's words are "moved more than 4%
   over the last five sessions **on this news**", but the window is fixed while a catalyst can be
   weeks old. **12-10, measured: EXPD's catalyst published 2026-11-06 (~23 sessions back);
   `move --sessions 5` read −1.69%/`false` while the stock was +10.93% since publication.** ⚠ **Both
   the filter and the seat's own instinct would have waved it through; only the dollar path stopped
   it.** ⚠⚠ **12-15 ADDS A SECOND MEASURED CASE: `T-2026-12-15-03`'s catalyst — the Commerce
   interim final rule on remote access to advanced computing — was PUBLISHED AND EFFECTIVE
   2026-11-19, ~18 sessions back, with its transition closing 2027-02-17. A five-session window is
   structurally blind to it.** **Fix: anchor the priced-in window to the catalyst's publication
   date.**
   ⚠ **§4 as written decides every rejection; the relative column is evidence, NEVER the test.**
   ⚠ **Until item 15(1) ships, any seat running `move` must read `from_close` and `to_close`, not
   the flag — and today it must also know the benchmark is contaminated.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** *(Rewritten in place at the 12-17 close seat per item
    8(2): every measured fact, count and enumeration retained; the per-session retelling is not.)*
    **FIFTEEN consecutive sessions in which a SOURCE, not the agent's discipline, stopped a manufactured
    thesis.** Enumerated: 12-02 (ROK/TER/SYM) · 12-03 ×2 · 12-04 (LYB) · 12-07 ×2 (NAND, NVDA) · 12-08 ×2
    (Kemerton, LGES) · 12-09 ×2 · 12-10 (EXPD) · 12-11 ×2 (CEG — *"market coverage and summaries of earlier
    2026 developments"*; Karman — a $4.52B market cap killing it on §3 before any thesis part) · 12-14 ×2
    (the Nvidia-licence drill returned *"a request or proposal — not confirmation"* and dated the only
    PUBLISHED measure to 2026-11-16, effective ~2027-02-14; the Taiwan drill returned *"no … suspension,
    ban, penalty, seizure, or final finding of wrongdoing"*) · 12-15 ×2 (Cloudflare supplier, asked twice
    two ways: *"no publicly traded U.S. supplier … is explicitly named"*; Commerce rule: *"they do not name
    a publicly traded U.S. company whose revenue rises because of the rule"*) · **12-16 ×3** (Oracle
    supplier: *"Oracle's release identifies Google, Meta and 'several other customers' as CUSTOMERS — not
    suppliers"*; beneficiary sweep and award sweep both explicit nulls) · **12-17 ×3** (Micron supplier:
    *"naming likely vendors would be inference"*; cross-event beneficiary: *"No such different publicly
    traded U.S. company is explicitly named"*; and a **null from the FEDERAL REGISTER ITSELF** — none of six
    final rules published 12-16→17 names a publicly traded US company).
    ⚠ **The 12-15 seat had a CPU vendor in mind BEFORE it asked — the 12-04 failure mode — and what held
    was that the query was worded to let the source say "none."**
    ⚠⚠ **THE MIRROR CASE IS REAL: THE LAZY *REJECTION* CAN ALSO BE WRONG.** 12-10: on the EXPD headline
    alone (*"industry groups seek a delay"*) the seat concluded the news ran against the thesis; asking
    showed the IFR **published, unwithdrawn and effective 2027-01-05** — the delay was requested, not
    granted. **A seat that only ever spends queries to KILL theses has found a cheaper way to be wrong.**
    12-15 adds its purest form, correcting the same run's own output: the sweep called Cloudflare's ~$2.3B
    *"a separate report estimates …"*; the drill established it is **Cloudflare's OWN stated incremental
    capex with disclosed phasing.** **A sweep's characterisation of a number's PROVENANCE is not evidence
    either — drill it before you reject on it.** ⚠ **"Obvious" is indistinguishable from "invented" once
    written down.** ⚠ **A named share-price reaction is not a named mechanism** (12-04 `-03`; 12-07 `-02`).
    ⚠⚠ **CHECK WHOSE LINE THE BIG NUMBER SITS ON BEFORE ATTEMPTING PART 2 — TWICE MEASURED, ONE WEEK APART,
    IN DIFFERENT TICKERS.** Cloudflare's $7.9B is revenue INTO Cloudflare, not procurement out of it; only
    the ~$2.3B capex could reach a supplier, so sizing off $7.9B overstates **3.4×**, in the flattering
    direction. **12-17 repeats it exactly: Apple/Micron's $8.5B is revenue INTO Micron — sizing a vendor off
    it overstates >8.5× — and only the >$1B Manassas capex, phasing undisclosed, could ever reach one.**
    ⚠⚠ **STANDING FAILURE MODE — AN EVENT WHOSE OWN CAUSE, SCOPE OR DISCLOSURE RUNS AGAINST ITS APPARENT
    IMPLICATION.** 12-07: a ~$45B NAND fab cancelled **because the NAND market is slowing.** 12-08: a
    lithium refinery abandoned **because prices "had not improved sufficiently"**, idle since February, so
    the headline withdraws no supply. 12-09: the DRAM/NAND surge quantified as a cost squeeze while its own
    coverage had Bernstein downgrading Micron and TrendForce expecting NAND flat-to-−5% in Q1 2027 — **the
    peak INSIDE §4's two-quarter window.** 12-11: Nscale's pause reported as a TEMPORARY "managed ramp-down"
    with resumption expected Q1 2027, **which removes the "capacity is withdrawn, so a rival gains"
    inference before it can be built.** 12-16, from inside the primary source: Oracle decomposes ~$110B of
    deferred outlay into $40B prepayments + **$45B CUSTOMER-PROVIDED HARDWARE** + $25B vendor financing —
    **the largest hardware number in the document is hardware the CUSTOMERS bring**, so a seat reading only
    the $42B headline builds the thesis the release itself kills. ⚠⚠ **12-17 IS THE PUREST OF THE SERIES: a
    MEMORY-SHORTAGE headline whose own scope says it "does not cover the main system memory that is in
    short supply", and whose product is memory for Apple's 5G CELLULAR MODEMS. The one reading that makes
    it a supply-chain event is foreclosed by the agreement itself.**
    ⚠⚠ **RULE: a price, capacity or disruption fact is not a thesis until you have asked the sources what
    they expect to happen to it NEXT.** That question is **invisible in a priced-in reading and absent from
    routine 1's checklist.**
    ⚠ **TSMC's $22.6B Texas campus is carry-9(g) INVERTED (12-16) — not a catalyst too OLD for a
    five-session window but an effect too FAR OUT for a two-quarter horizon (~2031 production, ~17
    quarters). Both failures come from a fixed window against an event whose clock is not.**
    ⚠⚠ **QUERY DISCIPLINE: of 12-17's six queries ONE WAS A WASTED DUPLICATE** — the beneficiary drill was
    piped to `tail`, which cut the `answer` field, so the identical prompt was re-sent. **Extract `answer`
    from the JSON; do not tail it.** A budget spent twice on one question is indistinguishable, in a log,
    from two questions asked.
    ⚠ **Sweeps requiring a source to NAME a beneficiary return explicit nulls on some days and find things
    on others (12-09 ×2, 12-10 ×2, 12-11 ×3, 12-16 ×3, 12-17 ×3). Read such a null as "the window held no
    §4 structure", NOT as "the sweeps need loosening."** ⚠ **12-16 and 12-17 added NO instance to carry-9(d)
    because both runs identified NO Company B at all — a gap in that series is the funnel dying one stage
    EARLIER, not the defect receding.**
    ⚠ **The surviving funnel point: a disciplined filter and a never-exercised execution path produce an
    IDENTICAL log. Zero accepted has never once been tested against a real BUY intent, because no plan has
    ever carried one. Do not read the funnel as validated OR as broken.**
    ⚠⚠ **THE DENOMINATOR IS 389 AS OF 2026-12-17, AND IT WAS RECOUNTED, NOT INCREMENTED.** Fresh count:
    archives **87 + 129 + 103 = 319** plus **71** live, **less the one template header = 389**;
    `grep -ciE 'verdict: *accept'` → **0** across the live file and all three archives. It reconciles with
    the increment (383 + 6), so both methods AGREE. **389 theses, 0 accepted.** ⚠ **The recount is the
    authority** (item 14). ⚠ **"Not recountable from a shallow clone" was true of the PROVENANCE and false
    of the TOTAL: the archives are in the clone and were counted.**

11. ⚠⚠ **`main` IS EVENTUALLY CONSISTENT. CHECK THE CONTENT, AND IF IT IS MISSING, WAIT AND
    RE-CHECK — DO NOT REACH FOR A MANUAL PUSH.** *(Tightened in place 12-15 per item 8(2); every
    measured fact retained.)*
    - **Settled 12-07 by the one experiment that could settle it:** `commit.py` reported
      `pushed: true` with the work on neither the remote branch nor `main`; a manual push "fixed"
      it; **the very next commit reproduced the identical signature and landed on `main` with NO
      manual push.** It is a **MERGE LAG, not a push failure.** **Measured window: content landed
      100–120s after `pushed: true`. Budget ~2 minutes, poll, do nothing else.**
    - ⚠⚠ **WHAT IS NOT EVIDENCE, ALL MEASURED:** `pushed: true` alone; a single read of `main`; an
      absent session branch (merged branches are usually deleted) **or** a present one; `@{u}`
      reporting no upstream; and **git's own push output** — re-pushing a ref `ls-remote` had
      already shown present printed **`* [new branch]` again with exit 0**, because this remote is
      proxied and prints that line unconditionally. ⚠⚠ **The conjunction rule "absent branch AND
      absent content = push failure" IS WRONG — it fired twice on two HEALTHY pushes.**
    - ✅ **THE ONLY RELIABLE CHECK IS CONTENT-BASED:** `git fetch origin <branch>`, compare
      `rev-parse FETCH_HEAD` to `HEAD`, and grep the content out of `git show FETCH_HEAD:<file>`.
      **Not `ls-remote`, not `@{u}`, not push output.**
    - ⚠ **12-14 — the r4 seat BROKE this rule and said so. Harmless, recorded.** On one `ls-remote`
      miss plus a missing upstream it ran a manual `git push -u` instead of waiting the ~2 minutes.
      Safe only by luck of state (clean tree, HEAD its own commit, no rebase in progress); a later
      `fetch` confirmed `0689d705` identical to local HEAD with that day's content. **The honest
      reading is the documented merge lag observed a third time, not a `commit.py` failure.**
    - ⚠⚠ **FOR THE HUMAN — `commit.py`'s PUSH PATH IS NOT SAFE WHEN TWO ROUTINES OVERLAP, MEASURED
      12-04.** Its docstring states *"the five routines never overlap"*; **the schedule fault has
      falsified that.** `do_push` runs `git pull --rebase origin <branch>` first; with r4 and r5 both
      live on one session branch it **replayed r5's in-progress commit onto r4's completed one**, hit
      a `state.md` conflict, and left a **conflicted detached-HEAD mid-rebase while `commit.py`
      reported `pushed: true` and `ok: true`.** Pushing that HEAD would have **regressed `main`.**
      ⚠ **And the reflex this item corrects is what makes it dangerous — the seat that sees a lagging
      merge and reaches for a manual push is exactly the seat that pushes that tree.**
      **Fixes: one branch per routine, and `do_push` must refuse to push a tree with an unresolved
      rebase or merge rather than reporting success.**
12. ⚠ **`positions.md`'s absent-seat ordinal runs on two irreconcilable schemes** (note chain
    89→90→91→93→94 vs the 2026-11-23 digest header's 103·104·105). **Flagged, not resolved** —
    silently renumbering a disputed counter destroys the evidence that it was disputed.
    ⚠⚠ **EIGHTEEN CONSECUTIVE SEATS HAVE NOW WRITTEN 0 B DELIBERATELY (12-17 r2 is the eighteenth),
    BREAKING AN ELEVEN-SEAT CONVENTION — READ THE ABSENCE CORRECTLY.** Prior seats appended a "nothing
    to reconcile" note; those notes are much of why the file is **406,106 B describing zero positions**
    (re-measured 2026-12-15) and why 167 of ~168 field-name matches are prose. ⚠ **With zero positions
    the per-position instructions have NO OPERAND, and appending a note is not what they ask.** *Did
    the run happen and find zero positions?* is answered by `last_run`, `plan_today.md` and git.
    ⚠ **The risk is named, not buried: an absent note is itself ambiguous. Do NOT read it as a skipped
    reconciliation — it was done and both sides agree. If the human prefers the note, say so in
    `control.md` and it resumes.**
13. ⚠⚠ **THE REAL EXPOSURE — ROUTINE 2 BEHAVES TWO DIFFERENT WAYS ON IDENTICAL CONDITIONS, AND
    WHICH ONE A SEAT PICKS IS UNDOCUMENTED.** Given the same input (early fire, `is_open: false`,
    both `clock` dates today, a fresh plan), the enumerated routine-2 runs split:
    - **POLLED TO THE BELL and executed inside the session: 11-25 (09:35), 11-27 (09:36).**
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08, 12-09,
      12-10, 12-11, 12-14, 12-15, 12-16, 12-17 — fourteen.** ⚠ **Split is 2-to-14 over SIXTEEN
      enumerated runs; the enumeration is the authority, never an inherited total (item 14).**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock`
    itself confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin
    flip between executing it and silently dropping it for the day** — and because routine 2 is the
    only run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.**
    ⚠⚠ **FOURTEEN SKIPS AND NOT ONE OF THEM TESTED THE BRANCH. The reason is worth stating once:
    every plan from 11-30 through 12-17 carried zero BUY, zero SELL and no rebalance, with core
    already established and in band — so holding to the bell would have placed EXACTLY THE SAME
    NOTHING. No seat chose the skip over the hold; there was never a choice on the table.** ⚠ **Do
    not read the fourteen-skip majority as a settled convention, nor as even weak evidence: it is
    fourteen runs that were never asked the question.** ⚠⚠ **12-17 r2 ALSO RULES OUT THE ONE
    CONFOUND A SEAT MIGHT REACH FOR: its plan was FRESH (staleness gate passed), so the skip cannot
    be explained away as a stale-plan refusal — the branch simply had nothing to decide about.** ⚠ **The coin flip is only
    ever paid for by a plan that carries a BUY, which is why the cost is latent, not absent.**
    **Fix: one explicit branch in the routine 2 prompt — hold to the bell when `is_open: false` AND
    both `clock` dates are today AND `next_open` is within N minutes, else skip.**
    ⚠ **Withdrawn and recorded as withdrawn: "routine 2 is structurally incapable of buying" was
    FALSE** — it executed inside market hours on 11-25 and 11-27. It carried ~6 sessions, and it is
    the kind of claim that makes a flattering reading of the funnel look rigorous.
14. ⚠⚠ **AN INHERITED COUNT IN ITEM 13 DISAGREED WITH ITS OWN ENUMERATION, AND THE COMMIT MESSAGE
    THAT CREATED IT DISAGREED TOO.** The 12-07 header read **"nine routine-2 runs split"** above a
    list of **2 + 6 = 8**, and the 12-07 commit message said **"splits 2-to-7"** (= 9) while that same
    run's file enumerated six skips. **Verified as far as the clone permits:** `git log` is a
    **shallow clone truncated at 2026-11-25**, and it confirms the **11-27 hold and all six skips
    directly**; **11-25's hold is attested only by an inherited citation to `e0d0f9c`, outside this
    clone.** **Item 13 now carries the ENUMERATION as the authority.** ⚠⚠ **Why it matters beyond one
    digit: item 13 is the open escalation about a coin flip that could drop a real BUY intent, and an
    inflated tally in its header is exactly the kind of detail that makes a human trust the
    surrounding analysis less.** ⚠ **A shallow clone cannot audit its own history — any seat asked to
    verify a pre-11-25 claim should say so rather than reporting the count as confirmed.**
15. ⚠⚠ **FOR THE HUMAN — A SPIN-OFF MADE `move` RETURN NEGATIVE PRICES AND A CONFIDENT
    `priced_in: true`. TWO ONE-LINE FIXES OWED.** `alpaca.py move --symbol IP --sessions 5` returned
    **`from_close: -42.12`**, `to_close: 30.76`, `move_pct: -173.03`, **`priced_in: true`**, verdict
    *"LATE - skip per strategy.md section 4"*. **`bars --symbol IP --adjustment all` returns every
    session before 2026-12-07 as NEGATIVE** (−44.78 · −43.62 · −42.12 · −40.88 · −42.02 · −42.75),
    then +32.055 and +30.76; **the same sessions on `--adjustment raw` are ordinary positive prices.**
    **International Paper completed its DS Smith spin-off and the adjustment factor exceeds the
    price, so the back-adjusted series flips sign.**
    ⚠ **`session_move` (`alpaca.py:160`) does not sanity-check its operand:** it takes `bars[0]['c']`
    and computes `pct(last - first, first)`, so a negative `first` **flips the percentage's sign**,
    and `abs(move) > 4` then returns a confident verdict for a reason unrelated to any news.
    ⚠⚠ **BOTH FAILURE DIRECTIONS ARE REAL AND THE SILENT ONE IS WORSE.** That case was the loud
    direction — a bogus **FAIL**, costing a skipped candidate. But the factor is arbitrary: **a
    corporate action leaving `from_close` slightly BELOW `to_close` manufactures a small, innocuous
    `move_pct` that reads `priced_in: false`** — **a clean PASS created by a corporate action,
    indistinguishable in the JSON from a genuinely un-moved stock.** ⚠ **A seat reading only the
    boolean sees neither case. This was caught ONLY because the seat printed `from_close` and
    `to_close`, which the routine prompt does not require.**
    ⚠⚠ **AND IT IS A LIVE §5.4 HAZARD, NOT ONLY A §4 ONE.** `highest_close` and the close it is
    compared against must share one `--adjustment all` basis; **for a position held through a
    spin-off that basis can be negative and the trailing-stop arithmetic becomes meaningless.**
    **Same family as the 2026-09-28 VOO ex-dividend (item 6) — but a dividend scaled closes by
    0.997432, small and silent; a spin-off INVERTED THE SIGN.**
    **Fixes: (1) `session_move` should `c.fail` on any non-positive close rather than return a
    verdict; (2) every priced-in citation must print `from_close` and `to_close`, not just the
    boolean.**
16. ⚠ **AN INHERITED SLEEVE FRAMING UNDERSTATES THE §2 FLOOR MARGIN BY ~2.86×. Corrected 12-10,
    and reduced to a closed form at this seat.** Seats have written "the 65% floor sits $X of VOO
    value below here" using `core − 0.65·equity` ($3,019.17 today). **But a fall in VOO lowers EQUITY
    too**: solving `(core−d)/(equity−d) = 0.65` gives **d = (core − 0.65·equity)/0.35 = $8,626.20
    today, 2.857× the naive figure.**
    ⚠⚠ **NEW — THE CLOSED FORM, derived and checked to the cent at this seat: while cash is fixed,
    `d = core − (13/7)·cash`.** Here $64,340.48 − $55,714.29 = **$8,626.20**, identical to the solved
    form. **Two consequences worth keeping: the margin moves 1:1 with core VALUE (so its day-over-day
    change equals the core-value change — today both are +$272.87), and the 0.35 denominator never
    needs re-deriving.** ⚠ **The ratio 2.857× = 1/0.35 is a CONSTANT, not a coincidence of today's
    numbers** — the naive form is always understated by exactly that factor.
    ⚠ **The naive form errs conservative (it reports the band as nearer than it is), so it has cost
    nothing and no rebalance was ever mis-triggered by it** — but it is not the distance to the band,
    and §2's rebalance is routine 2's decision, not a number to eyeball. **Use the solved form or the
    identity.**
17. ⚠⚠ **CORE VOO SPENT WEEKS PAST BOTH THE §5.3 AND §5.4 THRESHOLDS AND IS EXEMPT FROM ALL FOUR.
    DO NOT SELL CORE.** *(Rewritten in place at the 12-17 close seat per item 8(2): every measured number
    retained, the per-session narrative that produced them is not.)*
    ✅⚠⚠ **BOTH CONDITIONS LAPSED ON THE 2026-12-17 SETTLED CLOSE 660.83** — **+16.1690 (+2.5081%) ABOVE**
    the 644.6610 −10%-from-high level and **+3.5618 above** the 657.2682 −7%-from-entry level: core is
    **−7.7427%** from the high and **−6.4960%** from the 706.74 entry. **Both had been met for weeks; both
    are now un-met.** Prior readings, superseded and kept only as the trajectory: 12-15 **−1.8275%** below
    the −10% line, 12-16 **−0.7432%** below it (−10.6689% from high, −9.4618% from entry). **ONE ordinary
    up day flipped it, exactly as the 12-16 seat warned — do not inherit any of these figures as stable.**
    ⚠⚠ **LATER SEATS: the headline above is history, not a live state. Re-derive before quoting.**
    **Basis, re-derived at EVERY seat from ONE fresh `bars --adjustment all` pull over the whole holding
    window, never read off this label** (carry-6): highest close since entry **716.29 (2026-10-06)**,
    entry-date close **708.88** — **unchanged across every re-derivation to date.** 74 sessions since the
    2026-09-03 entry; **660.83 is the 10th-LOWEST of the 74** (632.88 lowest, 635.01 second, 639.87 third).
    ⚠ **NOT a `highest_close` stamp.** 716.29 is computed for a §5-exempt position `positions.md`
    deliberately does not track; **no mark was written and none is owed.**
    ⚠ **Why it is carried at all: the exemption stopped being theoretical.** A seat that reads "−10.7% from
    the high" out of context, or reads the §5 table without the exemption, reaches for the sell button on
    the one position the strategy forbids selling. **§2 and §5 both exempt core explicitly — bought once,
    held permanently, never sold on news. NOTHING WAS EVER OWED AND NOTHING WAS DONE.**
    ⚠⚠ **A PRINT IS NOT A CLOSE — PROVEN FROM BOTH SIDES, AND THE SECOND SIDE IS THE ONE THAT MISLEADS.**
    12-16: the 15:16 partial 641.195 and the day's high 641.84 both sat below 644.6610, so "it extends"
    looked settled 44 minutes out — **and it was. Being right by luck is not being right by method.**
    12-17 r1: the pre-market print **647.80 sat ABOVE** the line, so a seat reading the print alone would
    have recorded the condition LAPSED **a full day before it actually did** — the settled basis that
    morning was still 639.87. ⚠⚠ **AND THE 12-17 CLOSE SEAT NEARLY REPEATED IT FROM THE THIRD SIDE: the
    15:16 partial 660.15 was already +15.489 above the line and the settled 660.83 AGREED. A conclusion
    drawn from the wrong operand that happens to be confirmed is the most dangerous outcome available —
    it makes the shortcut look safe.** **NOTHING IS CONCLUDED FROM A PRINT OR A PARTIAL, IN EITHER
    DIRECTION, EVEN WHEN IT TURNS OUT RIGHT.**

18. ⚠⚠ **FOR THE HUMAN — THE BOOK IS AHEAD OF ITS BENCHMARK AND NONE OF IT IS THE STRATEGY.**
    **RE-DERIVED AT THE 12-17 CLOSE SEAT from a fresh 160-bar `--adjustment all` pull, not read off this
    label** (carry-6's rule): the entry-date close is **708.88** and **on the 2026-12-17 SETTLED CLOSE
    660.83: VOO −6.7783% from that entry-date close, the account −4.5472% on equity $95,452.773851, an
    excess of +2.2311pp.**
    ⚠⚠ **THE EXCESS NARROWED 0.8807pp TODAY — 3.0× the 0.2938pp it gave back yesterday — AND IT NARROWED
    BECAUSE THE MARKET ROSE 3.2757% WHILE 31.4292% OF THE BOOK SAT IN CASH. THE BEST SESSION IN WEEKS IS
    ALSO THE ONE WHERE THE EDGE SHRANK MOST, AND THAT IS THE MECHANISM CONFESSING ITSELF OUTRIGHT:** the
    cash that produces the excess does not participate in a rally, so the "outperformance" shrinks exactly
    when the market rises. **It is a short position on volatility, not stock selection.** (12-15's
    +3.4056pp and 12-16's +3.1118pp are superseded; the narrowings now run 0.2938pp → 0.8807pp, TWO
    readings — no trend is claimed from two.) **The whole excess is cash sitting out a falling market.**
    §1's objective is being met **by the residual, while the satellite sleeve the strategy is actually
    about has never opened a position** — **389 theses, 0 accepted, and ZERO satellite positions across the
    74 sessions since the 2026-09-03 core entry.**
    ⚠⚠ **THE "IDLE DAYS" FIGURE IS WITHDRAWN AS UNANCHORED, NOT SILENTLY RECONCILED (item 14's lesson).**
    This label read **133**; the 12-17 close seat first wrote **134** by INCREMENTING it rather than
    recounting, caught before it shipped. **133 is the calendar distance 2026-08-06 → 2026-12-17, i.e. it
    was ALREADY today's number, so the increment would have double-counted.** No basis for the count was
    ever stated. **Use the session count, which is recountable from a window pull; if the human wants a day
    count, define its basis in `control.md`.**
    ⚠ **A run that reports "ahead of benchmark" without that sentence reports a true number and a
    false impression.** The cash is not a position; it is the absence of one. **This is a question
    about the strategy, not a defect to fix in code — it belongs in the Friday review.**
