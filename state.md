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
that wrote them. ⚠⚠ **Six seats have now compressed a day section and watched the file grow on
queue prose alone — item 8(2) is the fix. THIS seat instead rewrote the queue itself, tightening
every item in place rather than appending; that is the only lever a seat actually has, and it is
not repeatable indefinitely.**

```
last_run: 2026-12-14 16:06 ET 4-market-close-journal — fired 15:15 with the market OPEN, HELD for the post-bell signature, recorded official close VOO 641.40; ZERO satellite positions so Step 2 had NO OPERAND and no mark was stamped or owed.
prior_run: 2026-12-14 11:30 ET 3-midday-management — market OPEN, selftest 5/5, zero open satellite positions, §5 had no operand, no order placed.
week_of: 2026-12-14
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 67.92
satellite_pct: 0.0
cash_pct: 32.08
open_thesis_ids: none
```

⚠ **SLEEVE BASIS — 2026-12-14 OFFICIAL CLOSE 641.40**, one `--adjustment all` pull taken after the
post-bell signature. Core **$63,528.3040** + cash **$30,000.00** = equity **$93,528.3040**, core
**67.9241%**. **This is a settled basis and is the one to inherit.** The broker's 16:05 read
(`current_price` **642.0118**, equity **$93,588.90**, core 67.9449%) is **$0.6118 above the official
close** and is **NOT** eligible to stamp a §5.4 mark.
⚠ No code reads the three percentage fields.

---

## Where things stand (2026-12-14 16:06 ET, routine 4 — MARKET CLOSE, HELD FOR THE BELL)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` — **and none is
  needed, there is no halt.** `control.md` Notes **(none)**, `alerts.md` Open incidents **(none)**.
- ⚠⚠ **FIRED 15:15 WITH `is_open: true`, 45 MIN PRE-BELL — ~14th such firing — AND IT HELD.**
  `clock` **16:05:38** `is_open: false` with **BOTH** dates on **2026-12-15** = the post-bell
  signature; settled 5 min; **one** `bars --adjustment all` call. **RECORDED, NOT DIAGNOSED**
  (`control.md` bars diagnosing a schedule from timestamps).
- ⚠⚠ **STEP 2 HAD NO OPERAND. NO HIGH-WATER MARK WAS UPDATED BECAUSE NONE EXISTS — *ABSENT*, NOT
  *CURRENT AND UNCHANGED*.** `highest_close` field lines: **1**, still the template `0.00`. **No
  `(as of …)` date exists to advance, so tomorrow's midday seat owes NO backfill. Absence is not
  staleness.** §5.1–§5.4, the §5.4 staleness detector and the `bars` backfill branch remain
  **unexecuted code.**
- ✅ **LEDGER RECONCILED, re-pulled at this seat, AGREES.** `grep -ci 'status: *open' positions.md`
  → **0** vs one Alpaca row, VOO **99.046311231 sh** @ 706.74, the §2 core, **§5-EXEMPT, struck from
  the working list, not cleared.** `orders --status open` → `[]`; `--status all` → **1** terminal
  order, the 2026-09-03 core buy. **Nothing in §7 limbo overnight.**
- **Day:** VOO **648.44 → 641.40, −1.0857%, closed AT ITS LOW** (o 650.36 · h 653.90 · l 641.40 ·
  v 127,990). Equity **$93,528.3040**, day **−$697.2860 (−0.7400%)**, inception **−6.4717%**.
  Core unrealized **−$6,471.6860 (−9.2453%)**, **widened** from −8.2491% (computed before typed).
- **§2 IN BAND, NO REBALANCE DUE TOMORROW.** Core **67.9241%** · satellite **0.0000%** · cash
  **32.0759%**. Floor margin `core − (13/7)·cash` = **$7,814.0183** = `(core − 0.65·eq)/0.35`
  (carry-16); **65% floor at VOO 562.5074, −12.3001% from here**; ceiling 908.6658, +41.6691%.
  The $1,941.51 delta is distance to the 70% **target**, not a breach.
- **0 trades, 0 fills, 0 closed. 5 theses, 0 accepted, 5 rejected** (`T-2026-12-14-01`…`-05`, all
  written by the 07:01 seat). Breaker **INACTIVE**, 0 of 3 — **structurally 0: nothing has ever
  closed here.** Week **0/3**; `week_anchor(today)` → **2026-12-14** matches inherited `week_of`,
  **no rollover owed at this seat** (routine 1 did it this morning).
- ✅ **ClickUp daily summary posted: task `1k61egqjbba`.** Carries all four Needs-a-human items.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta). IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, AND IT HAS DISARMED THE ONLY RUN THAT MAY
   TRADE.** r1 08:00→**07:01**, r2 09:35→**08:36**, r3 12:30→**11:30–11:41 (the r3 offset is NOT
   fixed: 12-14 fired 11:30, ~60 min, vs 11:41 previously — corrected at the 12-14 midday seat)**,
   r4 16:15→**15:15 with the market OPEN**, r5 16:45→**15:45, 15 min BEFORE the bell**.
   **30th consecutive early firing (12-14 close seat: 15:15, `is_open: true`); 11th
   routine-2 PRE-BELL SKIP, ENUMERATED: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08, 12-09,
   12-10, 12-11, 12-14 — eleven.**
   ⚠⚠ **AND IT IS A SEQUENCING FAULT, NOW ON ITS 2nd CONSECUTIVE FRIDAY: r5 ran inside r4's hold on
   12-04 and again on 12-11, with `journal.md` carrying NO entry for the week's last day either time,
   so Step 5 read the week one day short. Measured both times, not inferred.**
   ⚠⚠ **THE HARM IS NOT UNIFORM AND r2 IS WHERE IT LANDS: the same ~50–60 min pushes r2 to the
   wrong side of the bell, where §7 bars it from acting at all, while r1 and r3 lose nothing.
   FIX r2 FIRST.** ⚠⚠ **THE SYSTEM CANNOT CURRENTLY EXECUTE A TRADE ON ITS SCHEDULED SLOT, AND THE
   ONLY REASON THAT HAS COST NOTHING IS THAT EVERY PLAN SINCE 11-30 HAS BEEN EMPTY. The first plan
   carrying a real BUY will have it dropped** — the loss is latent, not absent, and it is **not**
   self-limiting. On 12-04 r5 fired **inside r4's hold**, making two runs rewrite `state.md` and
   `journal.md` from the same parent commit — a data-integrity risk the schedule created, not the
   agents. **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.**
   ⚠ Per `control.md` **no schedule cause may be diagnosed from a timestamp**; the evidence is the
   pattern across five routines over ~25 sessions. ⚠ **No ClickUp alert key covers this**, which is
   why `alerts.md` reads (none) while it has gone unactioned ~17 sessions. **A fifth key, or a
   schedule-sanity check in `selftest.py`, would make it loud.** ⚠⚠ **ESCALATED BY PUSH
   NOTIFICATION on 12-11** — commit prose had not reached a human in 17 sessions; a seat that
   cannot fix the scheduler can still change the channel. ⚠⚠ **This is the fault that makes item 13
   load-bearing.**
2. ✅⚠⚠ **THE 12-11 DEVIATION PAID OFF ON 2026-12-14 — MEASURED, NOT PREDICTED — AND THE PROMPT FIX
   IS STILL OWED.** ⚠⚠ **THE §6 WEEK RESET FIRED THIS MORNING** because `week_anchor(2026-12-14)` →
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
   correct pre-bell skip on 11-30→12-04, 12-07, 12-08, 12-09, 12-10.** ⚠ **FIFTEEN seats have
   papered over it by hand** (12-09: 43 polls; 12-10: 44; **12-14: 44 polls**, each + a 5-min settle). ⚠⚠ **The
   hold is LOAD-BEARING, not sufficient — it works only while every future seat notices.**
   ⚠⚠ **12-14 RE-PRICED THE DEFECT UPWARD AND IN THE OTHER DIRECTION: the 15:16 partial read 644.01 against a
   settled 641.40, so a stamp would have been +2.610 TOO HIGH — the VISIBLE direction (§5.4 sells a position
   that never fell), where 12-09's −3.92 was the silent one. BOTH directions are now measured on real bars.**
   **It also mis-stated the day: −0.4626% vs the true −0.7400%, an error of 0.277pp — 3.2× the 11-24 error of
   0.087pp, so "the hold is cheap insurance" is no longer the right summary of its value.** ✅ Its rough edge
   (mid-session percentages in the machine-parsed block) is fixed by writing them `pending` — done
   12-08 `5c5debc`, 12-09 `8e2cd7b`, at no cost. **What remains owed is the GUARD.**
4. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS AND ITS SIGN DEPENDS ON WHEN YOU PULL.**
   **Partial-minus-settled, same session, THIRTEEN readings: +2.135 / +2.430 / +2.170 / +0.10 / +1.670 /
   −0.570 / −0.690 / −0.650 / −3.92 / +1.215 / +1.39 / +2.610 / +2.150 (the last two are 12-14 r4, 15:16
   partial 644.01 and 15:49 partial 643.55, both against settled 641.40).** **Spans +2.610 to −3.92, a
   6.53-wide band — not constant, not converging, not single-signed; 9 of 13 positive, and the last FOUR are
   positive.** ⚠ **+2.610 is the LARGEST POSITIVE reading (prior max +2.430) and 2nd by MAGNITUDE behind
   −3.92 — ranked against the full series before being written, after a first draft called it "the largest
   gap yet measured" and was refuted by its own citation. Item 5, caught pre-commit.** ⚠⚠ **ANY SEAT QUOTING "the last
   four are negative" IS QUOTING A TWICE-SUPERSEDED LINE.** ⚠ **Do NOT correct a stamp by the recent run
   of signs.** ⚠ It also drifts **within** one session: 12-04, same settled close 669.27 — 15:15
   **−0.690** · 15:46 **−0.090** · 15:50 **+0.130**: 0.82 of drift and a sign change in 35 min.
   ⚠⚠ **NO VOLUME THRESHOLD WORKS, PROVEN FIVE TIMES:** partials have carried **87.2% / 88.28% /
   79.47% / 82.44% / 71.75%** of final volume, and in four of those cases the partial's own volume exceeded
   the **entire settled session** of a recent day (145.1%, 104.84%, 158.80%, **112.09%**). **Any absolute
   threshold calibrated on a recent session passes today's partial as complete.**
   ⚠⚠ **12-14 PUT BOTH FAILURE DIRECTIONS IN ONE BAR: 71.75% of final volume is a NEW MINIMUM for the series
   (so any fraction-of-final gate set above it fails) while that SAME bar carried 112.09% of 12-11's ENTIRE
   settled session (so an absolute gate calibrated on last week passes it). Neither gate is calibratable —
   stop trying and use `clock`.**
   ⚠⚠ **BAR-SHAPE GATING ALSO FAILS — *which* fields are already final changes day to day.** 12-07:
   `o`, `h` **and** `l` identical to settled, only `c` moved. 12-09 and 12-10: `o` and `h` identical
   but **`l` MOVED TOO** (−1.41, then −2.02). **12-14: `o` and `h` final in BOTH partials, `l` moved
   642.98 → 641.40 (−1.58).** **Of FOUR measured days the low was final on ONE.**
   ⚠ **AND 12-14 CLOSED AT ITS LOW, so `c` and `l` converge only in the settled bar — neither partial
   showed that.**
   ⚠ **`clock` remains the only correct gate** (one call, no wait): **post-bell = `is_open: false`
   with both dates on TOMORROW; pre-market carries TODAY.** Re-confirmed again at this seat,
   07:01:22, both dates 2026-12-11.
   ⚠⚠ **STANDING INSTRUCTION, ANY ROUTINE-4 SEAT FIRING MID-SESSION: pull the partial FIRST, label
   it `diagnostic — stamps nothing`, hold, then add the gap here.** It is the only reason −3.92 and
   +1.215 exist as numbers rather than as silently wrong marks.
   ✅ **PARTIALLY RESOLVED AT THIS SEAT — the settled-bar immutability spot-check.** 12-09's settled
   volume was recorded as **59,104** by the 12-09 seat and reads **59,174** in 12-10's and now in
   **this seat's independent `--adjustment all` pull (+70).** **Two later pulls agree**, so the
   likelier explanation is a **transcription error at the 12-09 seat**, not late prints mutating a
   settled bar. ⚠ **Stated as the likelier reading, NOT as proof — a shallow clone cannot recover
   the 12-09 seat's original JSON.** It moves no percentage materially. **"The settled bar is
   immutable" survives the check; the recording of it did not.**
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
   outside the file it measures.** ⚠ **At THIS seat five direction words were computed before being
   typed and all five held** (listed in the day section), **and three superlatives were ranked
   against their full prior series before being written: CRWV −19.56% (largest-magnitude item-9(b)
   instance, 1.78× the prior record), the −$0.115 `lastday_price` gap (largest NEGATIVE of six, 2nd
   by magnitude), and today's three-instance 9(b) crop (EQUALS 12-09's three — it does NOT exceed
   it, and was nearly written as "largest yet").** ⚠⚠ **That last near-miss is the item working.**
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one. **First-stamp
   basis rule: official `bars --adjustment all` closes only, ONE basis, ONE call; re-pull the window
   and take the max from that pull.** **Never** `current_price`, **never** `lastday_price`, **never**
   a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, THIRTEEN observations:** −0.02, −0.25, −0.31, −0.475, +0.025,
     +0.280, +0.050, −0.5073, −0.270, −0.14, +0.290, −0.645, **+0.69 (12-11 r5, 649.13 vs 648.44 —
     NEW RECORD, largest of thirteen by magnitude at 1.07× the prior −0.645, and the largest POSITIVE
     by 2.38×; ranked before being written).** ⚠⚠ **It is HIGH, the direction in which §5.4 fires on
     a position that never fell.** ⚠ Nine of thirteen negative with the four positives interleaved —
     **do NOT read a bias in.**
     **The endpoint is wrong by an UNPREDICTABLE amount, so it cannot be corrected for, only
     avoided.** ⚠ **This seat's `current_price` 649.60 is NOT filed here — it is a pre-market print,
     and this series is built from post-bell pulls.**
   - **`lastday_price` vs prior official close, SEVEN days:** +$0.050 · +$0.100 · +$0.070 · +$0.210 ·
     −$0.030 · −$0.115 (12-11) · **−$0.010 (12-14: 648.43 vs 648.44)**. ⚠ **Today's is the SMALLEST of
     the seven by magnitude, ranked before being written** — and the **third** negative in a row,
     which is **still not** a direction. **Counted once per day.**
   - **Equity pre-market vs official-close basis, EIGHT entries:** +$354.59 · +$19.80 · −$267.42 ·
     +$285.25 · −$356.57 · −$407.08 · +$272.87 (12-11) ·
     **+$185.22 (12-14: $94,410.81 vs the $94,225.590055 close basis)**. **7th of eight by magnitude —
     NO record, only +$19.80 is smaller — and the 2nd consecutive positive.** Not single-signed, not
     converging.
     ⚠ **NEW 12-14, ONE DATUM AND NO SERIES: the selftest and `sleeves` read equity $20.80 APART
     INSIDE THE SAME MINUTE** ($94,431.61 vs $94,410.81), both pre-market. **No inference drawn** —
     it is consistent with the endpoint being uncorrectable rather than evidence about its size.
   - ⚠⚠ **A CORPORATE ACTION CAN CORRUPT THE BASIS OUTRIGHT, NOT JUST SHIFT IT — SEE ITEM 15.** The
     2026-09-28 VOO ex-dividend silently multiplied every prior close by **0.997432**; a spin-off has
     been measured **inverting the sign.** **`highest_close` and the close it is compared against
     must share one adjustment basis, or §5.4 fires on a phantom drawdown. Record the basis with the
     mark.** The failure is silent.
   - ⚠⚠ **COUNT THE RIGHT THING.** Prose occurrence counts disagree across sources (196/161/166/167/
     168) and **rise every run that describes the field**, so they will never settle. **Of ~168 grep
     matches, exactly ONE is a `highest_close:` FIELD line** (`positions.md:53`, the template's
     `0.00`). **The prose count is noise; the field count is the only one Step 2 acts on.**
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
   for all 127 days — **now six runs old and unactioned**); **(2)** a code-enforced cap on
   `state.md`'s `last_run` — ⚠ **six seats have now compressed a day section and watched the file
   grow on queue prose anyway; THIS seat rewrote the queue in place instead, which is not a
   repeatable lever**; **(3)** a rollover or cap for `weekly_review.md`. ⚠ **The rejected theses are
   this system's most valuable output, which is why an agent must not trim its own research log
   beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: EIGHT MEASURED DEFECTS, OPEN ESCALATION, 19
   REVIEWS. NO SEAT MAY LOWER A BAR.**
   **(a) No benchmark leg** — §4 says "moved >4% … on this news" but the filter measures nothing
   relative. ⚠⚠ **And the claim that a relative leg "discriminates, it does not loosen" IS
   FALSIFIED: the relative leg is tighter only while the index is DOWN; with VOO up x%, a candidate
   up (4+x)% fails absolutely and passes relatively.** ⚠⚠ **NEW 12-11, THE STARKEST FORM YET: THE
   BENCHMARK ITSELF FAILS THE ABSOLUTE TEST — `move --symbol VOO --sessions 5` returns
   `from_close` 679.43 → `to_close` 646.845, −4.80%, `priced_in: true`.** With the index at −4.80%,
   **a candidate down 8.8% "passes" the relative leg.** **It is NOT a drop-in tightening and the ask
   must be stated that way.**
   ⚠⚠ **AND THE BENCHMARK'S OWN VERDICT IS UNSTABLE SESSION-TO-SESSION, MEASURED 12-14: the identical
   call now returns `from_close` 669.27 → `to_close` 648.44, −3.11%, `priced_in: false` — it FAILED
   its own absolute test on Friday and PASSES it today, on a rolled window and NO new information.**
   With the index at −3.11% a candidate down **7.11%** still "passes" relatively, so the relative leg
   is **loose, not tight**, in both configurations. **Whatever the fix is, it cannot be a leg whose
   sign flips when the window rolls.**
   **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines read `true`; "you are
   late" presupposes the move went WITH the thesis. Instances: 12-07 NVDA −7.78%; 12-08 TSLA
   −10.98%; 12-09 ×3 (MU −9.11%, LULU −7.53%, ALB −4.09%); 12-10 ALAB −7.29%; ⚠⚠ **12-11 ×3 —
   CAT −11.07%, CRWV −19.56%, GEV −17.81%, all `priced_in: true` on stocks that got 11%, 20% and
   18% CHEAPER. This EQUALS 12-09's three-in-one-session crop (it does not exceed it), and CRWV
   −19.56% is the LARGEST-MAGNITUDE instance of the whole series, 1.78× the prior record (TSLA
   −10.98%) — both ranked before being written.** **ALB remains the sharpest single illustration:
   +2.43%/`false` on 12-08 → −4.09%/`true` on 12-09 on an UNCHANGED event.**
   **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a deal spread widens, a
   stale news move decays.
   **(d) THE COMPLEMENT — a clean PASS in front of a structurally dead candidate**, now **seven
   sessions running**: 12-04 DOW/WLK; 12-07 TTEK/TXT; 12-08 ALB/AMD/HPE; 12-09 AVAV; 12-10 CDNS;
   ⚠⚠ **12-11 THREE AT ONCE — LHX (−1.43% absolute / +3.37pp relative), AMZN (−3.42% / +1.38pp) and
   VST (−1.54% / +3.26pp) all pass BOTH columns in front of candidates whose mechanism sentence
   could not be written at all. EQUALS 12-08's three; does not exceed it.**
   **(e) The two columns can DISAGREE in the direction of REJECTING** — 12-07 RTX +3.95% passes
   absolute, fails relative (+4.06pp); 12-09 HPQ +2.05% / +4.10pp is the second instance.
   **(f) A CORPORATE ACTION CAN MANUFACTURE THE VERDICT OUTRIGHT — SEE ITEM 15.**
   **(g) THE FIVE-SESSION WINDOW IS BLIND TO A SLOW RE-RATING.** §4's words are "moved more than 4%
   over the last five sessions **on this news**", but the window is fixed while a catalyst can be
   weeks old. **12-10, measured: EXPD's catalyst published 2026-11-06 (~23 sessions back);
   `move --sessions 5` read −1.69%/`false` while the stock was +10.93% since publication.** ⚠ **Both
   the filter and the seat's own instinct would have waved it through; only the dollar path stopped
   it.** **Fix: anchor the priced-in window to the catalyst's publication date.**
   ⚠ **§4 as written decides every rejection; the relative column is evidence, NEVER the test.**
   ⚠ **Until item 15(1) ships, any seat running `move` must read `from_close` and `to_close`, not
   the flag — and today it must also know the benchmark is contaminated.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** **ELEVEN consecutive sessions** in which a source, not
    the agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03 ×2; 12-04 LYB;
    12-07 NAND and NVDA; 12-08 Kemerton and LGES; 12-09 ×2; 12-10 EXPD; ⚠⚠ **12-11 ×2 — the CEG
    drill, written to SIZE a new nuclear PPA, returned "the December 10–11 articles appear to be
    market coverage and summaries of earlier 2026 developments"; and the Karman drill, written to
    find the nozzle sub-tier, returned a $4.52B market cap that kills the name on §3 before any
    thesis part is reached**; ⚠⚠ **12-14 ×2 — the "crackdown on Nvidia exports" drill, written to SIZE a
    licence revocation, returned "a request or proposal — not confirmation that the licences had been
    revoked" and dated the only PUBLISHED measure to 2026-11-16, effective ~2027-02-14; and the
    "Taiwan export probe" drill returned "no Taiwanese export licence suspension, company-specific
    export ban, penalty, seizure, or final finding of wrongdoing" as of 12-14. Both headlines read as
    decisions; neither was one**).
    ⚠⚠ **THE MIRROR CASE IS REAL TOO: THE LAZY *REJECTION* CAN ALSO BE WRONG.** 12-10: on the EXPD
    headline alone ("industry groups **seek a delay**") the seat concluded the news ran against the
    thesis; asking showed the IFR was **published, unwithdrawn and effective 2027-01-05** — the delay
    was requested, not granted. **A seat that only ever spends queries to KILL theses has found a
    cheaper way to be wrong.** **"Obvious" is indistinguishable from "invented" once written down.**
    ⚠ **A named share-price reaction is not a named mechanism** (12-04 `-03`; 12-07 `-02`).
    ⚠⚠ **STANDING FAILURE MODE — AN EVENT WHOSE OWN CAUSE OR CONTEXT RUNS AGAINST ITS APPARENT
    IMPLICATION.** 12-07: a ~$45B NAND fab cancelled **because the NAND market is slowing.** 12-08: a
    lithium refinery abandoned **because prices "had not improved sufficiently"** — and idle since
    February, so the headline withdraws no supply. 12-09: the DRAM/NAND surge quantified as a cost
    squeeze, while its own coverage had Bernstein downgrading Micron and TrendForce expecting NAND
    flat-to-−5% in Q1 2027 — **the peak INSIDE §4's two-quarter window.** ⚠⚠ **12-11 adds the
    cleanest form: Nscale's pause is reported as a TEMPORARY "managed ramp-down" with resumption
    expected in Q1 2027 once financing closes — which removes the "capacity is withdrawn, so a rival
    gains" inference before it can be built.**
    ⚠⚠ **RULE: a price, capacity or disruption fact is not a thesis until you have asked the sources
    what they expect to happen to it NEXT.** That question is **invisible in a priced-in reading and
    absent from routine 1's checklist.**
    ⚠ **Sweeps that require a source to NAME a beneficiary return explicit nulls on some days and
    find things on others — 12-09 ×2, 12-10 ×2, 12-11 ×3 (the second-order sweep, the guidance/
    capacity sweep, and the Nscale drill asked directly). Read such a null as "the window held no §4
    structure", NOT as "the sweeps need loosening."**
    ⚠ **The surviving funnel point: a disciplined filter and a never-exercised execution path produce
    an identical log. Zero accepted has never once been tested against a real BUY intent, because no
    plan has ever carried one. Do not read the funnel as validated OR as broken.**
    ⚠⚠ **THE DENOMINATOR WAS WRONG AND IS CORRECTED: it is 367 as of 2026-12-11, not "309 + 6 = 315".**
    RECOUNTED at the 12-11 r5 seat from `^### T-` headers — archives 87 + 129 + 103 = 319, plus 48 in
    the live December file, less the one template header — and it reconciles with the 12-04 review's
    independent recount (340 + 27). ⚠ **"Not recountable from a shallow clone" was true of the
    PROVENANCE and false of the TOTAL: the archives are in the clone and were counted.**
11. ⚠⚠ **`main` IS EVENTUALLY CONSISTENT. CHECK THE CONTENT ON `main`, AND IF IT IS MISSING, WAIT
    AND RE-CHECK — DO NOT REACH FOR A MANUAL PUSH.** Settled 12-07 by the one experiment that could
    settle it: `commit.py` reported `pushed: true` while the work was on neither the remote branch
    nor `main`; a manual push "fixed" it; then **the very next commit reproduced the identical
    signature and landed on `main` with NO manual push.** So the signature is a **MERGE LAG, not a
    push failure.** **The window is measured: content landed between 100s and 120s after
    `pushed: true`. Budget ~2 minutes, poll it, and do nothing else.** ⚠⚠ **The rule that
    conjunction suggested — "absent branch AND absent content are a push failure" — IS WRONG; it
    fired twice on two HEALTHY pushes.** ⚠ `pushed: true` is not evidence on its own, and neither is
    a single read of `main`. **An absent session branch carries NO information** (merged branches are
    usually deleted) and neither does a present one.
    ⚠⚠ **12-14 — THE 4-market-close SEAT BROKE THIS RULE AND SAYS SO. HARMLESS, BUT RECORD IT.**
    `commit.py` returned `pushed: true`; one `git ls-remote --heads origin` showed the branch
    **ABSENT** and `@{u}` reported **no upstream**; the seat then ran a manual `git push -u`
    **instead of waiting the ~2 minutes item 11 prescribes.** It was safe only by luck of state —
    `git status` was clean, HEAD was the seat's own commit, no rebase was in progress — and a
    subsequent `fetch` confirmed the remote ref **0689d705, identical to local HEAD, carrying today's
    journal and state content.** ⚠ **The honest reading is NOT "commit.py failed": it is item 11's
    documented merge lag, observed a third time, and the seat reached for the forbidden reflex on a
    single read.** **One `ls-remote` miss plus a missing upstream is still NOT evidence.**
    ⚠⚠ **NEW AND USEFUL — GIT'S OWN PUSH OUTPUT IS ALSO NOT EVIDENCE HERE.** Pushing the SAME ref a
    second time, when `ls-remote` already showed it present, printed **`* [new branch]` again with
    exit 0.** **This remote is proxied and prints `[new branch]` unconditionally, so that line cannot
    distinguish "created" from "already there."** ⚠ **The ONLY reliable check is content-based:**
    `git fetch origin <branch>` then compare `rev-parse FETCH_HEAD` to `HEAD` and grep the content
    out of `git show FETCH_HEAD:<file>`. **Use that, not `ls-remote`, not `@{u}`, not push output.**
    ⚠⚠ **FOR THE HUMAN — `commit.py`'s PUSH PATH IS NOT SAFE WHEN TWO ROUTINES OVERLAP, MEASURED
    12-04.** Its docstring states *"the five routines never overlap"* — **the schedule fault has
    falsified that.** `do_push` runs `git pull --rebase origin <branch>` before pushing; with r4 and
    r5 both live on one session branch that rebase **replayed r5's in-progress commit on top of r4's
    completed one**, hit a `state.md` conflict, and left a **conflicted detached-HEAD mid-rebase
    while `commit.py` reported `pushed: true` and `ok: true`.** Pushing that HEAD would have
    **regressed `main`.** ⚠ **And the reflex item 11 corrects is what makes this dangerous: a seat
    that sees a lagging merge and reaches for a manual push is exactly the seat that pushes that
    tree.** **Fixes: give each routine its own branch, and have `do_push` refuse to push a tree with
    an unresolved rebase or merge rather than reporting success.**
12. ⚠ **`positions.md`'s absent-seat ordinal runs on two irreconcilable schemes** (note chain
    89→90→91→93→94 vs the 2026-11-23 digest header's 103·104·105). **Flagged, not resolved** —
    silently renumbering a disputed counter destroys the evidence that it was disputed.
    ⚠⚠ **NINE CONSECUTIVE SEATS HAVE NOW WRITTEN 0 B DELIBERATELY, BREAKING AN ELEVEN-SEAT
    CONVENTION — READ THE ABSENCE CORRECTLY.** Prior seats appended a "nothing to reconcile" note;
    those notes are much of why the file is **~403,423 B describing zero positions** and why 167 of
    ~168 field-name matches are prose. ⚠ **Step 6 of routine 1 says "update `sell_rule_status` for
    each position" — with zero positions that instruction has NO OPERAND, and appending a note is not
    what it asks.** *Did routine 1 run and find zero positions?* is answered by `last_run`,
    `plan_today.md` and git. ⚠ **The risk is named, not buried: an absent note is itself ambiguous.
    Do NOT read it as a skipped Step 2 or a skipped reconciliation — both were done and both agree.
    If the human prefers the note, say so in `control.md` and it resumes.**
13. ⚠⚠ **THE REAL EXPOSURE — ROUTINE 2 BEHAVES TWO DIFFERENT WAYS ON IDENTICAL CONDITIONS, AND
    WHICH ONE A SEAT PICKS IS UNDOCUMENTED.** Given the same input (early fire, `is_open: false`,
    both `clock` dates today, a fresh plan), the enumerated routine-2 runs split:
    - **POLLED TO THE BELL and executed inside the session: 11-25 (09:35), 11-27 (09:36).**
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08, 12-09,
      12-10, 12-11, 12-14 — eleven.** ⚠ **Split is 2-to-11 over THIRTEEN enumerated runs; the
      enumeration is the authority, never an inherited total (item 14).**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock` itself
    confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin flip
    between executing it and silently dropping it for the day** — and because routine 2 is the only
    run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.** ⚠ **It has cost nothing across all thirteen only because every
    plan carried zero intents — THIRTEEN for thirteen including today's. With an empty intent set the
    two branches are observationally identical, and the coin flip is only ever paid for by a plan that
    carries a BUY.** ⚠ **Do not read the eleven-skip majority as a settled convention: it is eleven
    runs that were never asked the question.**
    ⚠⚠ **2026-12-14 ADDS A RUN AND NO INFORMATION, AND IT IS WORTH SAYING WHY IT IS NOT EVEN WEAK
    EVIDENCE FOR THE SKIP: the plan was FRESH (the staleness gate passed for once), yet it carried
    zero BUY, zero SELL and no rebalance, and core was already established and in band — so holding
    54 minutes to the bell would have placed exactly the same nothing. This seat did not choose the
    skip over the hold; there was no choice on the table. THE BRANCH IS STILL UNTESTED.**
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
17. ⚠⚠ **NEW 12-14 — CORE CROSSED THE §5.4 TRAILING-STOP THRESHOLD FOR THE FIRST TIME IN THIS
    ACCOUNT'S HISTORY, AND IT IS EXEMPT. DO NOT SELL CORE.** VOO's highest close since the
    2026-09-03 entry is **716.29 (2026-10-06)** on one `--adjustment all` pull; today's **641.40** is
    **−10.4553%** from it. **Friday it was −9.4724% — the crossing happened TODAY.** §5.3 is also
    long breached: core is **−9.2453%** from the 706.74 entry against a −7% hard stop.
    ⚠⚠ **BOTH rules that could apply to a satellite would now have FIRED on this holding, and §2 and
    §5 both exempt core explicitly: core is bought once, held permanently, and never sold on news.
    NOTHING IS OWED AND NOTHING WAS DONE.**
    ⚠ **It is carried because the exemption has stopped being theoretical.** A seat that reads
    "−10.5% from the high" out of context — or reads the §5 table without reading the exemption —
    reaches for the sell button on the one position the strategy forbids selling. **Expect this
    figure to recur daily while VOO stays below 644.66** (the −10% line from 716.29).
    ⚠ **And it is NOT a `highest_close` stamp.** 716.29 was computed here for a §5-exempt position
    that `positions.md` deliberately does not track; **no mark was written and none is owed.**
18. ⚠⚠ **FOR THE HUMAN — THE BOOK IS AHEAD OF ITS BENCHMARK AND NONE OF IT IS THE STRATEGY.**
    VOO is **−9.5192%** from its 2026-09-03 close (**re-derived from a fresh `--adjustment all`
    pull, not read off the stored label** — carry-6's rule); the account is **−6.4717%** since
    inception. **The whole +3.0475pp excess is 32% of the book sitting in cash through a falling
    market.** §1's objective is being met **by the residual, while the satellite sleeve the strategy
    is actually about has never opened a position** — 128 idle days, 300+ theses, 0 accepted.
    ⚠ **A run that reports "ahead of benchmark" without that sentence reports a true number and a
    false impression.** The cash is not a position; it is the absence of one. **This is a question
    about the strategy, not a defect to fix in code — it belongs in the Friday review.**
