# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Only `circuit_breaker` and
`new_positions_this_week` are read by code — **re-verified at this seat** (`common.py:342`,
`alpaca.py:354`). Every other field is documentation. Keep the format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** Byte count goes in
this run's output and commit message, **never inside this file** (item 5). **A code-enforced cap is
still unactioned, 13 reviews running — item 8(2).** ⚠ **Cut the day section, not the queue:** every
day-section line is superseded tomorrow, every queue line outlives the run that wrote it.
⚠⚠ **Five seats have now compressed a day section and watched the FILE still grow on queue prose
alone (12-08; 12-09 r3 +81 B; 12-09 r4; 12-10 r1, whose day section came out FLAT while its queue
grew by two orders more). Prompt-level discipline is not enough here — item 8(2) is the fix.**
⚠ **This header is itself day-section-grade narration and was compressed at this seat on that
reasoning; no queue item was touched to do it.**

```
last_run: 2026-12-10 16:05 ET 4-market-close-journal — held 44 polls to the post-bell signature; zero satellite positions so Step 2 had no mark to stamp, nothing closed, §2 in band at 68.11%.
prior_run: 2026-12-10 11:41 ET 3-midday-management — zero open satellite positions, so §5 had no operand; nothing placed, core §5-exempt at −7.49%.
week_of: 2026-12-07
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.11
satellite_pct: 0.0
cash_pct: 31.89
open_thesis_ids: none
```

⚠ **SLEEVE BASIS — 2026-12-10 OFFICIAL CLOSE, VOO `c` 646.845** (`is_open: false`, both `clock`
dates on **2026-12-11** = the post-bell signature; one pull at 16:05 after a 5-min settle). Core
**$64,067.611188** + cash **$30,000.00** = equity **$94,067.611188**. ⚠ The broker basis reads
**$94,003.73 / 68.0864%** because it prices core off `current_price` **646.20**; the block carries the
official-close basis. ⚠ No code reads these three fields.

---

## Where things stand (2026-12-10 CLOSE, routine 4 — NO SATELLITE POSITIONS, NO MARK TO STAMP)

- ✅ **Selftest 5/5, exit 0.** ⚠⚠ **Fired 15:16 ET for a 16:15 slot with the market OPEN** — carry
  item 3, **5th consecutive session observed directly**, 22nd consecutive early firing.
  **HELD: 44 `clock` polls at 60 s to the post-bell signature (16:00:16), + 5-min settle.** Thursday,
  so r5 did not fire and the hold was **uncontended** (item 11). Insurance commit **`c44c796`** went
  out first with the sleeve fields `pending`. **14th seat to paper over item 3 by hand.**
- ⚠⚠ **ZERO OPEN SATELLITE POSITIONS — STEP 2 HAD NO MARK TO STAMP.** `grep -ci 'status: *open'` →
  **0**; `positions` → **one row**, VOO 99.046311231 sh @ 706.74, the §2 **core, §5-EXEMPT**;
  `orders --status open` → **`[]`**, nothing in §7 limbo; `orders --status all` → **one order ever**,
  the 2026-09-03 core buy, terminal. **§5.1–§5.4 ABSENT, NOT PASSING.** `highest_close` still
  **entirely unstamped** — **1 FIELD line of 168 matches** (item 6), counted at this seat.
  **The date-stamp discipline (update the date even when the value is unchanged) had no operand
  either. No backfill is owed to tomorrow.**
- **0 B to `positions.md`**, 8th consecutive seat, per item 12 — **not** a skipped reconciliation.
- **DAY: VOO 666.11 → 646.845, −2.8922%.** Equity **$94,067.61**, day **−$1,908.1272 (−1.9881%)**,
  since inception **−5.9324%**. Core unrealized **−$5,932.3788 (−8.4748%)**, **widened** from −7.492%
  midday. Nothing traded, nothing closed, so the streak stays **0** structurally.
- ⚠⚠ **FOUR CANDIDATE SUPERLATIVES RANKED, ALL FOUR FAILED** (item 5, 69 sessions since 09-03):
  VOO −2.8922% **3rd of 69**; day P&L −$1,908.13 **3rd of 69** by dollars, **4th by magnitude**;
  equity **2nd lowest of 70** (11-20 $92,895.40); core dd −8.4748% **2nd deepest of 70** (11-20
  **−10.1494%**). ⚠ **Useful identity: the book has been core-only throughout, so account day P&L
  ≡ 99.046311231 × Δ(VOO official close)** — rankings are reproducible from one `bars` call.
- ⚠⚠ **CORE IS PAST §5.3 (−7%) AND WAS PAST §5.4 (−10%) ON 11-20. §5 EXEMPTS CORE FROM ALL FOUR.
  NOT A MISSED EXIT; no run may act on it.** Direction words computed before typing, all held: core
  dd **widened**, core_pct **fell** 68.33→68.11, equity **fell** 94,713.89→94,067.61 (⚠ two bases),
  VOO **down**.
- **§2 IN BAND, no rebalance due Friday:** core **68.1080%**, `core_in_band: true`,
  `rebalance_needed: false`; delta to the 70% **target** $1,779.72. True floor margin **$8,353.33**
  (solved form, item 16), not the naive $2,923.66.
- **Gates unchanged:** breaker **INACTIVE 0/3**, `halt_triggered_at: none`, cap **0/3** (`week_anchor()`
  → 2026-12-07 = `week_of`, **no reset owed**), satellite **0.00% / $30,000 idle**,
  `open_thesis_ids: none`, `TRADING_ENABLED: true` (**LIVE**), `control.md` Notes **(none)**,
  `alerts.md` **(none)**. **No ClickUp alert owed** — no breaker transition, no push failure, no guard
  violation, no selftest abort.
- **Research: 5 theses, 0 accepted, 5 rejected** (`T-2026-12-10-01`…`-05`, all from the 07:01 seat).
  **ClickUp daily summary posted: `1k61egqj5p0`.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta), AND IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S TIME.**
   Observed 12-09: r1 08:00→**07:01**, r2 09:35→**08:36**, r3 12:30→**11:41**, r4 16:15→**15:15
   with the market OPEN**, r5 16:45→15:45. ⚠⚠ **12-10 r2 fired 09:35→08:36 again — ~54 min PRE-BELL,
   the 20th consecutive early firing and the 9th time the offset has put the only position-opening
   run on the wrong side of the bell.** ⚠⚠ **THE OFFSET'S HARM IS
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
   bars it from acting at all.** ⚠⚠ **12-09 priced its r4 leg: items 3 and 4.**
2. ⚠⚠ **FOR THE HUMAN — THE WEEK-ROLLOVER BUG: PAST ITS TRIGGER DATE, FIX STILL OWED, AND THE NEXT
   EXPOSURE IS NOW THE NEXT SESSION: routine 5 writes the bad label TOMORROW, Friday 2026-12-11,
   and it would bite on Monday 2026-12-14.** On 12-04 r5 forward-dated `week_of` to **2026-12-07** when
   `week_anchor()` returned **2026-11-30**; on 12-07 the labels therefore matched and **the one
   comparison that exists to fire the §6 reset could not fire on the one day it was for.** Harmless
   at a 0 counter; **with 2 or 3 of 3 spent it would have carried a spent cap into the new week and
   silently suppressed up to three legal buys.** The 12-07 07:01 seat reset unconditionally, so the
   label is now correct by construction. **Fix: routine 5 must write `week_anchor(today)`, not the
   following Monday.** ⚠⚠ **NEXT EXPOSURE IS NOW ONE SESSION AWAY: r5 WRITES THE BAD LABEL TOMORROW,
   Friday 2026-12-11, and it bites Monday 2026-12-14.**
3. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD, AND 12-09 PRICED THE DEFECT: A
   MID-SESSION STAMP WOULD HAVE BEEN WRONG BY −3.92 (0.5885% OF PRICE), IN THE SILENT DIRECTION.**
   Its only market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat
   falls into Step 2's "get today's official close." **A mark too HIGH → §5.4 sells a position that
   never fell 10% (visible); too LOW → §5.4 NEVER FIRES on one that did (silent, and worse).**
   ⚠⚠ **12-09 measured it, in the silent direction: partial 662.19 vs settled 666.11, so a mark
   stamped from it sits 3.92 BELOW the true high and every later drawdown computes SMALLER than it is
   — the 10% exit arrives late or never.** **Item 4 owns the series and shows no cheap gate
   substitutes.** **Fix: stamp only when `is_open: false` AND both `clock` dates carry TOMORROW; make
   `is_open: true` an abort-Step-2 branch**, as r2 already has — **proven in this codebase by r2's
   correct pre-bell skip on 11-30→12-04, 12-07, 12-08, 12-09.** ⚠ **FOURTEEN seats have papered over
   it by hand** (12-09: 43 polls; 12-10: 44 polls, both + 5-min settle). ⚠⚠ **The hold is LOAD-BEARING, not sufficient — it
   works only while every future seat notices.** ✅ Its rough edge (mid-session percentages in the
   machine-parsed block) is fixed by writing them `pending` — **done 12-08 `5c5debc`, 12-09 `8e2cd7b`,
   at no cost.** **What remains owed is the GUARD.**
4. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS AND ITS SIGN DEPENDS ON WHEN YOU PULL. 12-10 FLIPPED IT
   BACK POSITIVE AFTER FOUR NEGATIVES: +1.215.**
   **Partial-minus-settled, same session: +2.135 / +2.430 / +2.170 / +0.10 / +1.670 / −0.570 /
   −0.690 / −0.650 / −3.92 / +1.215 (12-10: partial `c` 648.06 vs settled 646.845, 0.1878% of price,
   ranked against the full prior series before being written — 6th of ten by magnitude, no record).**
   **Series spans +2.430 to −3.92, a 6.35-wide band — not constant, not converging, not
   single-signed.** ⚠⚠ **THE FOUR-NEGATIVE RUN WAS NOT A DIRECTION, AND THIS ITEM SAID SO WHILE IT
   HELD. ANY SEAT STILL QUOTING "the last four are negative" IS QUOTING A SUPERSEDED LINE.**
   ⚠ **Do NOT correct a stamp by the recent run of signs — that is how the 12-10 seat would have
   adjusted the mark the WRONG way, on top of stamping one it was not entitled to stamp at all.** ⚠ **It also drifts WITHIN one session:** 12-04, same settled close 669.27 — 15:15
   **−0.690** · 15:46 **−0.090** · 15:50 **+0.130**, i.e. **0.82 of drift and a sign change in 35 min.**
   ⚠ **The negative direction is the one in which §5.4 silently fails to fire** (item 3) — but it is
   **not** the prevailing direction: **6 of 10 readings are positive.**
   ⚠⚠ **NO VOLUME THRESHOLD WORKS, PROVEN THREE TIMES:** 12-04's 15:46 partial already carried
   **87.2%** of final volume; 12-07's **88.28%** (65,162 of 73,816), and **65,162 was 145.1% of
   12-04's ENTIRE settled session (44,900)**; **12-09's carried 79.47% (46,968 of 59,104), and 46,968
   was 104.84% of 12-08's ENTIRE settled session (44,798); 12-10's carried 82.44% (93,969 of 113,990),
   and 93,969 was 158.80% of 12-09's ENTIRE settled session.** **Any absolute threshold calibrated on
   a recent session passes today's partial as complete — FOUR measured instances.**
   ⚠⚠ **AND A NEW, UNRECONCILED SPOT-CHECK FAILURE: 12-09's SETTLED volume reads 59,104 above and
   59,174 in 12-10's `--adjustment all` pull, +70.** Late-reported prints added to a settled bar, or
   an earlier mis-transcription — **the 12-10 seat could not tell from a shallow clone and declined to
   pick the flattering explanation.** It moves no percentage materially (79.47%→79.38%), but
   **"the settled bar is immutable" is an assumption this system leans on and it just failed a spot
   check. A later seat should test it deliberately.**
   ⚠⚠ **AND BAR-SHAPE GATING FAILS BECAUSE *WHICH* FIELDS ARE ALREADY FINAL CHANGES DAY TO DAY —
   two measured shapes now.** On **12-07** the 15:15 partial was IDENTICAL to the settled bar on `o`,
   `h` **AND** `l` (666.29 / 666.78 / 660.99), only `c` moved. On **12-09** `o` and `h` were identical
   (664.14 / 668.64) but **`l` MOVED TOO — 659.22 → 657.81, −1.41 —** alongside `c`; **12-10 repeated
   that shape — `o` 660.00 and `h` 666.68 identical, `l` MOVED 647.99 → 645.97, −2.02.**
   **So you cannot gate on "the extremes are set": of three measured days the low was final on ONE
   and moved on TWO.**
   ⚠ **`clock` remains the only correct gate** (one call, no wait): **the post-bell signature is
   `is_open: false` with both dates on TOMORROW; the pre-market one carries TODAY.** **Re-confirmed
   12-09 at both ends — 07:01 both dates 2026-12-09, 16:00:03 both dates 2026-12-10; and 12-10 at
   16:00:16, both dates 2026-12-11.**
   ⚠⚠ **STANDING INSTRUCTION, ANY ROUTINE-4 SEAT FIRING MID-SESSION: pull the partial FIRST, label it
   `diagnostic — stamps nothing`, hold, then add the gap here.** **It is the only reason −3.92 and +1.215 exist
   as numbers rather than as silently wrong marks** (12-08 missed the free point; 12-09 and 12-10 did
   not).
   **This series is an unactioned escalation's evidence base; it grows only if the seat looks.**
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
   - **`current_price` vs official close, TWELVE observations:** −0.02, −0.25, −0.31, −0.475, +0.025,
     +0.280, +0.050, −0.5073, −0.270, −0.14, +0.290, **−0.645 (12-10, post-bell 646.20 vs close
     646.845)**. ⚠⚠ **12-10 IS THE LARGEST OF THE TWELVE BY MAGNITUDE, 1.27× the previous record
     (−0.5073) — ranked against the full prior series before being written.** **A mark taken from this
     field today would have been 64.5 cents LOW, 6.45% of a 10% trailing stop's width on a $100
     stock.**
     ⚠ **Eight of twelve negative and the four positives stay interleaved — do NOT read a bias in.** ⚠ **The endpoint is wrong by an UNPREDICTABLE amount,
     not a large one**, so it cannot be corrected for, only avoided. ⚠ **This seat's `current_price`
     662.07 is NOT filed here — it is a pre-market print, and this series is built from post-bell
     pulls.**
   - **`lastday_price` vs prior official close, FIVE distinct days: +$0.050 (12-04), +$0.100
     (12-07), +$0.070 (12-08), +$0.210 (12-09), −$0.030 (12-10: 666.08 vs 666.11).**
     ⚠⚠ **12-10 IS THE FIRST NEGATIVE READING IN THIS SERIES, ranked against the full prior series
     before being written.** **So the four-positive run was NOT a bias to correct for — exactly what
     this item warned when it had four same-signed readings and said so anyway.** ⚠ **The sibling
     endpoint series above is 7-of-11 NEGATIVE; the two still do not agree.** **Counted once per day.**
   - **Equity pre-market vs official-close basis, SIX entries: +$354.59, +$19.80, −$267.42,
     +$285.25, −$356.57, −$407.08 (12-10: $95,568.66 vs the $95,975.738374 close basis).**
     ⚠ **12-10's is the largest in magnitude of the six, ranked against the full prior series before
     being written.** **Not single-signed, not converging** — and the last two are both negative,
     which is **not** yet a direction.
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
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: SEVEN MEASURED DEFECTS, OPEN ESCALATION, 18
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
   −4.09%**; **12-10 ALAB −7.29%, `priced_in: true` on a stock that got ~7% CHEAPER.** **ALB is the sharpest illustration available: +2.43%/`false` on 12-08 → −4.09%/`true` on
   12-09 on an UNCHANGED event — the filter changed its verdict from "go" to "late" because the stock
   got CHEAPER.**
   **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a deal spread widens, a
   stale news move decays.
   **(d) THE COMPLEMENT — a clean PASS in front of a structurally dead candidate**, FIVE sessions
   running: 12-04 DOW/WLK; 12-07 TTEK/TXT; 12-08 ALB/AMD/HPE; 12-09 AVAV (+1.85% / +3.90pp), with no
   Company B at all; **12-10 CDNS (+1.59% absolute / +3.51pp relative — passes BOTH columns in front
   of a thesis whose mechanism sentence could not be written at all).**
   **(e) The two columns can DISAGREE in the direction of REJECTING** — 12-07 RTX +3.95% passes
   absolute, fails relative (+4.06pp); ⚠ **12-09 HPQ +2.05% / +4.10pp is the SECOND measured
   instance.**
   **(f) 12-09 — A CORPORATE ACTION CAN MANUFACTURE THE VERDICT OUTRIGHT. SEE ITEM 15.**
   ⚠⚠ **(g) NEW 12-10, MEASURED — THE FIVE-SESSION WINDOW IS BLIND TO A SLOW RE-RATING, SO IT
   RETURNS A CLEAN PASS ON A CATALYST THE STOCK HAS ALREADY RUN ON.** §4's words are "moved more
   than 4% over the last five sessions **on this news**" — but the window is fixed at five
   sessions while a catalyst can be weeks old. **EXPD's catalyst (CBP's importer-of-record IFR)
   published 2026-11-06, ~23 sessions back. `move --sessions 5` read −1.69% / `false`, while the
   stock is +10.93% since the publication date (183.84 → 203.94, `--adjustment all`; all closes
   positive, so NOT an item-15 artifact).** ⚠ **Both the filter AND this seat's own "is it priced
   in?" instinct would have waved it through; only the dollar path stopped it.** **Fix: anchor the
   priced-in window to the catalyst's publication date, not to a fixed five sessions.**
   ⚠ **§4 as written decides every rejection; the relative column is evidence, NEVER the test.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** **NINE consecutive sessions** in which a source,
    not the agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03 ×2; 12-04
    LYB; 12-07 NAND and NVDA; 12-08 Kemerton and LGES; 12-09 ×2 — the memory-tier drill and the
    Hanwha Ocean drill; **12-10 EXPD — CBP's own impact analysis supplied the 3.1% that killed it**).
    ⚠⚠ **AND 12-10 ADDED THE MIRROR CASE, WHICH IS NEW: THE LAZY *REJECTION* WAS ALSO WRONG.** On
    the EXPD headline alone ("industry groups **seek a delay**") this seat concluded the news ran
    AGAINST the thesis and was ready to file it as an instance of the failure mode below.
    **Asking showed the IFR is published, unwithdrawn and effective 2027-01-05 — the delay was
    requested, not granted.** **Both the lazy yes and the lazy no were available; only the query
    separated them, and a seat that only ever spends queries to KILL theses has just found a
    cheaper way to be wrong.** **"Obvious" is indistinguishable from "invented" once written down.**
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
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08, 12-09,
      12-10 (THIS seat) — nine.** ⚠ **Split is 2-to-9; the enumeration is the authority (item 14).**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock`
    itself confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin
    flip between executing it and silently dropping it for the day** — and because routine 2 is the
    only run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.** ⚠ **It has cost nothing across all ten only because
    every plan carried zero intents — **eleven for eleven, 12-10's included. THIS SEAT ADDS NO
    EVIDENCE EITHER WAY: with an empty intent set the two branches are observationally identical,
    and the coin flip is only ever paid for by a plan that carries a BUY.** ⚠ **Do not read the
    nine-skip majority as a settled convention: it is nine runs that were never asked the question.**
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
16. ⚠ **AN INHERITED SLEEVE FRAMING UNDERSTATES THE §2 FLOOR MARGIN BY ~2.9×. Corrected, measured
    12-10.** Seats have written "the 65% floor sits $X of VOO value below here" using
    `core − 0.65·equity` ($3,149.86 today). **But a fall in VOO lowers EQUITY too**: solving
    (core−d)/(equity−d) = 0.65 on today's numbers gives **d = $8,999.60, 2.86× the naive figure.**
    ⚠ **The naive form errs conservative (it reports the band as nearer than it is), so it has cost
    nothing and no rebalance was ever mis-triggered by it** — but it is not the distance to the band,
    and §2's rebalance is routine 2's decision, not a number to eyeball. **Use the solved form.**
