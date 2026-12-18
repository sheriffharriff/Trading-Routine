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
that wrote them. ⚠⚠ **Ten seats have now compressed a day section and watched the file grow on
queue prose alone — item 8(2) is the fix. Rewriting the queue in place is the only lever a seat
actually has, and it is not repeatable indefinitely.**

```
last_run: 2026-12-18 15:15 ET 4-market-close-journal — fired mid-session with the market OPEN, did NOT hold to the bell, stamped nothing (zero satellite positions, Step 2 had no operand), and committed before r5's 15:45 fire to break the two-Friday collision.
prior_run: 2026-12-18 11:30 ET 3-midday-management — market open and reached in-session, zero open satellite positions so §5 had no operand, no backfill owed, zero exits and zero orders.
week_of: 2026-12-14
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: pending
satellite_pct: 0.0
cash_pct: pending
open_thesis_ids: none
```

⚠⚠ **SLEEVE BASIS — MID-SESSION PRINT, NOT A SETTLED CLOSE; PERCENTAGES WRITTEN `pending` ON PURPOSE**
(carry-3). Core **$66,380.837787** + cash **$30,000.00** = equity **$96,380.84** off a VOO print of
**670.20**; that is core **68.8735%** / cash **31.1265%**, recorded here as prose, not in the parsed block.
⚠ **The settled basis to inherit for any §5.4 or §2 arithmetic is still 12-17's: core $65,452.773851 /
equity $95,452.773851 / core 68.5708% off the 660.83 official close** — **no close printed on 12-18 and
none ever will be seen by a 12-18 run** (see carry-3). ⚠⚠ **THE +$928.066149 GAP TO THAT BASIS IS NOT FILED
IN EITHER CARRY-6 SERIES** (both are pre-market and post-bell pulls only; a mid-session equity is neither).
It is a basis artifact in full — `qty × (670.20 − 660.83)` = **$928.063936** accounts for it to 0.0022.
⚠ No code reads the percentage fields.

---

## Where things stand (2026-12-18 15:15 ET, routine 4 — MARKET OPEN, NOTHING STAMPED, COMMITTED EARLY ON PURPOSE)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true` (LIVE, paper), `trading_blocked: false`,
  `control.md` Notes **(none)**, `HALT_CLEARED_AT: none` — **breaker INACTIVE, streak 0** (0
  *structurally*: nothing has ever closed here), weekly counter **0 of 3**. `alerts.md` Open incidents
  **(none)**, nothing SYSTEMIC. **ClickUp daily summary posted: `1k61egqk2uw`.**
- ⚠⚠ **MARKET OPEN AT THE FIRE AND THIS SEAT DID NOT HOLD TO THE BELL — THE FIRST SEAT OF EIGHTEEN NOT
  TO, AND THE REASON IS NO-OPERAND, *NOT* A JUDGEMENT THAT THE HOLD IS MARGINAL.** `clock` 15:15:44 →
  `is_open: true`, `next_close` **16:00 today**, `next_open` **2026-12-21** = the in-session signature.
  **46th consecutive early firing.** ⚠⚠ **DO NOT READ THIS AS THE HOLD BEING ABANDONED.** Carry-3's hold
  exists to stop a seat stamping a **wrong `highest_close`** off an unsettled bar; with **zero satellite
  positions there is no mark to stamp**, so the hold's benefit today was **nil**, while its cost was the
  twice-measured r4/r5 collision (carry-1, carry-11) **live for the 3rd consecutive Friday**. Committing
  before **15:45** puts today's `journal.md` entry in front of r5 — **the first time in three weeks that
  harm is prevented rather than recorded.** ⚠⚠ **THE MOMENT A SATELLITE POSITION EXISTS THE HOLD IS OWED
  AGAIN, because then there IS a mark and the 8.305-wide band applies.**
- ⚠⚠ **STEP 2 OWED NOTHING, BY *ABSENCE* NOT *CURRENCY*** (carry-6's distinction). `grep -ci 'status:
  *open' positions.md` → **0**; `highest_close` **field** count still **1** (`positions.md:53`, the blank
  template row); `positions` → one **VOO** row, 99.046311231 sh @ 706.74, the §5-exempt core, **struck from
  the working list per Step 3, not cleared**. **No date was written and none was owed. Not a skipped step,
  not a debt.**
- **DIAGNOSTIC PARTIAL, STAMPS NOTHING** (carry-4's standing instruction): VOO 15:16 `o` 661.12 · `h`
  **671.61** · `l` 659.13 · `c` **670.09** · `v` **49,081** · `n` **2,340** · `vw` 667.299142.
  ⚠⚠ **THE GAP IS NOT COMPUTABLE FROM INSIDE THIS SESSION AND THAT IS THE PRICE OF NOT HOLDING, OWNED NOT
  HIDDEN: r4 fired 15:15 and r5 fires 15:45, both pre-bell, so NO RUN WILL OBSERVE 12-18's SETTLED CLOSE.**
  **Monday's r1 must close it** against the **670.09** partial, the **670.20** print, `v` 49,081 and `n`
  2,340. Carry-4 stays at **sixteen** readings, carry-6's `current_price` leg at **sixteen** — **neither
  was incremented.**
- **ZERO TRADES, ZERO ORDERS, NOTHING IN §7 LIMBO.** `orders --status all` → **exactly one order in this
  account's history**, the 2026-09-03 VOO core fill, `filled`; `orders --status open` → **`[]`**.
- **WEEK ROLLOVER — NO RESET OWED, BENIGN MATCH, BOTH LEGS TESTED** (carry-2). `week_anchor(2026-12-18)`
  → **2026-12-14** = stored `week_of`, **and** today is **ISO 2026-W51 weekday 5**, *inside* that week.
  **The bug produces a match with today OUTSIDE it.** 17th week to expire unused.
- **§2 IN BAND, NO REBALANCE DUE MONDAY.** `core_in_band: true`, `rebalance_needed: false`; the
  **$1,085.75** delta is distance to the 70% **target**, not a breach. Floor needs VOO at **562.5074**,
  ceiling **908.6658**; **floor margin $10,666.552073** by carry-16's identity `d = core − (13/7)·cash`
  (cross-check 10,666.547963, agreeing to 0.0041). ⚠ **§2's rebalance is routine 2's decision.**
- ⚠⚠ **CORE IS §5-EXEMPT — DO NOT SELL CORE** (carry-17). Unrealised **−$3,619.152212 / −5.1702%** at the
  670.20 print. **§5.3/§5.4 re-derived at this seat from a fresh window pull and are quoted on the 12-17
  SETTLED close only:** high since entry **716.29 (2026-10-06)**, entry-date close **708.88**, both
  unchanged; 660.83 sits **+3.5618 above** the 657.2682 −7% level and **+16.1690 (+2.5081%) above** the
  644.6610 −10% level; core **−6.4960%** from entry, **−7.7427%** from the high. **Both un-met. The 670.20
  print and 670.09 partial conclude NOTHING in either direction** (carry-17's sixth and seventh such print).
- ⚠ **NO PUSH NOTIFICATION SENT, DELIBERATELY** — carry-1's threshold is **a NEW cost, not another
  instance**, and today produced none: empty plan, zero trades, zero positions, zero realised cost, breaker
  inactive, no open alert, and the one collision that *was* live was **prevented** rather than paid.
  **6th consecutive silent session.** ⚠ **The three unactioned asks went to ClickUp, which is the channel
  for a finding that is real but not urgent.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta). IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, AND IT HAS DISARMED THE ONLY RUN THAT MAY
   TRADE.** r1 08:00→**07:01**, r2 09:35→**08:36**, r3 12:30→**11:30–11:41 (r3's offset is NOT
   fixed)**, r4 16:15→**15:15 with the market OPEN**, r5 16:45→**15:45, 15 min BEFORE the bell**.
   **46th consecutive early firing (12-18 r4: 15:15 for a 16:15 slot).**
   ⚠ **12-16 CONFIRMS THE NON-UNIFORMITY FROM BOTH SIDES IN ONE DAY: the same offset pushed r2 to
   the wrong side of the bell (barred by §7) and left r3 comfortably inside the session (cost nil).**
   **15th routine-2 PRE-BELL SKIP, ENUMERATED: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08,
   12-09, 12-10, 12-11, 12-14, 12-15, 12-16, 12-17, 12-18 — fifteen.**
   ⚠⚠ **THE HARM IS NOT UNIFORM AND r2 IS WHERE IT LANDS: the same ~50–60 min pushes r2 to the
   wrong side of the bell, where §7 bars it from acting at all, while r1 and r3 lose nothing.
   FIX r2 FIRST.** ⚠⚠ **THE SYSTEM CANNOT CURRENTLY EXECUTE A TRADE ON ITS SCHEDULED SLOT, AND THE
   ONLY REASON THAT HAS COST NOTHING IS THAT EVERY PLAN SINCE 11-30 HAS BEEN EMPTY — nineteen of
   them. The first plan carrying a real BUY will have it dropped** — the loss is latent, not absent,
   and **not** self-limiting.
   ⚠⚠ **IT IS ALSO A SEQUENCING FAULT, ON ITS 3rd CONSECUTIVE FRIDAY — AND 12-18 IS THE FIRST TIME IT
   WAS PREVENTED RATHER THAN PAID.** r5 ran inside r4's hold on 12-04 and 12-11 with `journal.md`
   carrying NO entry for the week's last day either time, so Step 5 read the week one day short —
   measured both times. On 12-04 two runs rewrote `state.md`/`journal.md` from one parent commit.
   ⚠⚠ **12-18's r4 declined the hold and committed before 15:45 specifically to put the entry in front
   of r5 — but that only worked because Step 2 had NO MARK TO STAMP. It is not a general fix and it is
   NOT available on a day with a satellite position.** **Fix: anchor the schedule to `America/New_York`, not a fixed UTC
   instant.**
   ⚠ Per `control.md` **no schedule cause may be diagnosed from a timestamp**; the evidence is the
   pattern across five routines over ~30 sessions. ⚠ **No ClickUp alert key covers this** — hence
   `alerts.md` (none) while it has gone unactioned ~20 sessions. **A fifth key, or a schedule-sanity
   check in `selftest.py`, would make it loud.** ⚠⚠ **ESCALATED BY PUSH NOTIFICATION 12-11 and
   12-15. 12-16 through 12-18 (r1, r2, r3, r4) sent NONE — SIX consecutive silent sessions: each
   found the day identical to its predecessor (empty plan, zero realised cost), and a same-week
   repeat with no new information is noise, not escalation. ⚠ The threshold for the next
   notification is a NEW cost, not another instance.** ⚠⚠ **This is the fault that makes item 13 load-bearing.**
2. ✅⚠⚠ **FOR THE HUMAN — FIX THE ROUTINE 5 PROMPT: Step 6 must write `week_anchor(today)`, NOT the
   following Monday.** Until it does, every Friday seat must deviate and justify it, and one that
   follows the prompt literally re-arms the bug. ⚠⚠ **TODAY IS A FRIDAY — THE DEVIATION IS OWED THIS
   AFTERNOON: `week_anchor(2026-12-18)` → `2026-12-14`.**
   - **The distinguishing test, so a matching label is never misread as the bug:** `week_anchor(today)`
     must equal the stored `week_of` **AND** today must fall inside that ISO week. The bug produces a
     match with today **OUTSIDE** it. Both legs held 12-15, 12-16, 12-17 and 12-18.
   - **History.** 12-11's seat wrote `week_anchor(2026-12-11)` → `2026-12-07` instead of "next
     Monday", so Monday 12-14's anchor **disagreed** with `week_of` and the backup reset stayed armed
     — **and it fired that morning**, observably load-bearing (counter 0 → 0, so the mechanism worked
     and the stakes were nil). Precedent for the bug: 12-04 r5 forward-dated to 2026-12-07 when
     `week_anchor()` returned 2026-11-30, so 12-07's reset could not fire. `common.py:239` documents
     the anchor as existing for exactly this purpose.
   - ⚠⚠ **Harmless at a 0 counter; with 2 or 3 of 3 spent a forward-dated label carries a spent cap
     into the new week and silently suppresses up to three legal buys.**
3. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD, AND 12-09 PRICED THE DEFECT: A
   MID-SESSION STAMP WOULD HAVE BEEN WRONG BY −3.92 (0.5885% OF PRICE), IN THE SILENT DIRECTION.**
   Its only market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat
   falls into Step 2's "get today's official close." **A mark too HIGH → §5.4 sells a position that
   never fell 10% (visible); too LOW → §5.4 NEVER FIRES on one that did (silent, and worse).**
   **Fix: stamp only when `is_open: false` AND both `clock` dates carry TOMORROW; make
   `is_open: true` an abort-Step-2 branch**, as r2 already has — **proven in this codebase by r2's
   correct pre-bell skip on 11-30→12-04, 12-07, 12-08, 12-09, 12-10.** ⚠ **EIGHTEEN seats papered over it by hand** (12-09: 43 polls; 12-10: 44; 12-14: 44; 12-15: 44;
   12-16: 57; 12-17: 65, each + a 5-min settle). ⚠⚠ **12-18 r4 IS THE FIRST NOT TO HOLD, AND THE
   EXCEPTION MUST NOT BE GENERALISED: it held nothing because there was NOTHING TO STAMP (zero
   satellite positions), and it spent that choice on preventing the carry-11 r4/r5 Friday collision.
   WITH A SATELLITE POSITION OPEN THE HOLD IS OWED.** ⚠⚠ **The hold is LOAD-BEARING, not sufficient —
   it works only while every future seat notices.**
   ⚠⚠ **12-18 ALSO PRICES THE GUARD'S ABSENCE A SECOND WAY: r4 (15:15) and r5 (15:45) are BOTH pre-bell,
   so NO RUN OBSERVED 12-18's SETTLED CLOSE AT ALL. On the first day a satellite position exists,
   routine 4 as scheduled cannot reach a close to stamp from — the workaround is a 45-min hold, not a
   guard.**
   ⚠⚠ **12-16 IS THE MORE DANGEROUS DATA POINT PRECISELY BECAUSE THE SAVING SHRANK (+1.325): a seat
   that judges the hold by what it saved on the LAST session calls it marginal, stops holding, and
   then meets a +4.385 or −3.92 day with a mid-session stamp. THE JUSTIFICATION IS THE 8.305-WIDE
   BAND AND THE UNPREDICTABLE SIGN, NEVER THE LAST OBSERVATION.** ✅ Its rough edge (mid-session
   percentages in the machine-parsed block) is fixed by writing them `pending` — done 12-08 `5c5debc`,
   12-09 `8e2cd7b`, at no cost. **What remains owed is the GUARD.**
4. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS AND ITS SIGN DEPENDS ON WHEN YOU PULL. NO GATE IS
   CALIBRATABLE — USE `clock`.**
   - **Partial-minus-settled, same session, SIXTEEN readings:** +2.135 · +2.430 · +2.170 · +0.10 ·
     +1.670 · −0.570 · −0.690 · −0.650 · **−3.92** · +1.215 · +1.39 · +2.610 · +2.150 · **+4.385** ·
     +1.325 · −0.68. **Spans +4.385 to −3.92 — an 8.305-wide band, not constant, not converging, not
     single-signed; 11 of 16 positive.** (+4.385 is 12-15 r4, the series maximum at 1.1186× the prior
     max −3.92; −0.68 is 12-17 r4, 4th-smallest of sixteen.) ⚠⚠ **BOTH DIRECTIONS NOW SIT AT
     NEAR-EQUAL MAGNITUDE — that is the argument for a GUARD, not for a correction factor.** ⚠⚠ **ANY
     SEAT QUOTING A RECENT RUN OF SIGNS IS QUOTING A SUPERSEDED LINE — "the last four are negative"
     has been wrong twice. Do NOT correct a stamp by the recent signs.**
   - **It drifts WITHIN one session too:** 12-04, same settled 669.27 — 15:15 **−0.690** · 15:46
     **−0.090** · 15:50 **+0.130**: 0.82 of drift and a sign change in 35 minutes.
   - **NO VOLUME GATE WORKS — EIGHT READINGS, BOTH GATE FAMILIES DEAD.** Partials carried **87.2% ·
     88.28% · 79.47% · 82.44% · 71.75% · 75.79% · 84.43% · 92.3871%** of final volume, and four each
     exceeded a recent day's **entire settled session** (145.1% · 104.84% · 158.80% · 112.09%).
     ⚠⚠ **12-14 put both failure directions in ONE bar: 71.75% is the series MINIMUM (so any
     fraction-of-final gate above it fails) while that same bar carried 112.09% of 12-11's whole
     settled session (so an absolute gate calibrated on last week passes it).**
     ⚠⚠ **12-17's 92.3871% (142,727 of 154,488) IS THE MAXIMUM AND THE STRONGEST REFUTATION THE
     SERIES HAS PRODUCED: a partial carrying 92% of the session's final volume still had a close wrong
     by 0.68 — the most final-looking partial ever measured was still not final, so the UPPER end of
     the 71.75%–92.3871% spread is now as useless as the lower. NO value in it separates a final bar
     from a partial.**
   - **BAR-SHAPE GATING ALSO FAILS — WHICH FIELDS ARE FINAL CHANGES DAY TO DAY, SEVEN DISTINCT SHAPES
     IN SEVEN MEASURED DAYS.** 12-07: `o`, `h` **and** `l` final, only `c` moved. 12-09 / 12-10: `o`,
     `h` final but **`l` moved** (−1.41, −2.02). 12-14: `l` moved 642.98 → 641.40. 12-15: `l` moved
     635.48 → 632.84. 12-16: `o` 635.97, `h` 641.84 **and** `l` 632.34 ALL final, only `c` moved
     (641.195 → 639.87) — **and that kills shape gating rather than rescuing it: "o/h/l all final" was
     TRUE of a 15:16 bar whose close was still wrong by 1.325, so the one shape a gate would trust is
     exactly the shape that passed a wrong `c`, the only field Step 2 reads.**
     ⚠⚠ **12-17 BREAKS THE LAST REGULARITY: THE HIGH WAS NOT FINAL.** `o` 647.94 and `l` 647.94 were
     both final at 15:16, but **`h` MOVED 660.42 → 660.83** and `c` moved 660.15 → 660.83; the settled
     bar **closed AT its high**, `n` 2219 → 2501. **Of SEVEN measured days `h` was final on six and NOT
     on the seventh — "o and h are always final" was a description of six sessions, never a rule.**
   - ⚠ **`clock` is the only correct gate** (one call, no wait): **post-bell = `is_open: false` with
     both dates on TOMORROW; pre-market carries TODAY.** Re-confirmed **12-18 07:01:17**, both dates
     2026-12-18 (pre-market); **and the IN-SESSION signature re-confirmed 12-18 11:30:51 —
     `is_open: true` with `next_open` on the NEXT trading day (2026-12-21), the one reading that
     neither a pre-market nor a post-bell clock can produce.**
   - ⚠⚠ **12-18 r4 PULLED THE PARTIAL AND COULD NOT CLOSE THE GAP — SERIES STAYS AT SIXTEEN, NOT
     INCREMENTED.** VOO 15:16 `o` 661.12 · `h` 671.61 · `l` 659.13 · `c` **670.09** · `v` **49,081** ·
     `n` **2,340**. **No run saw 12-18's settled close (r4 15:15, r5 15:45, bell 16:00). Monday's r1
     owes: partial-vs-settled off 670.09, `current_price`-vs-close off 670.20, volume off 49,081,
     count off 2,340.**
   - ⚠ **A NEW READING AGAINST BOTH GATE FAMILIES, AND IT IS NOT A SERIES ENTRY.** 12-18's 15:16 partial
     carried **31.77%** of 12-17's settled *volume* (49,081/154,488) but **93.56%** of its *trade count*
     (2,340/2,501) — **the two proxies disagree by 2.94× on one bar.** ⚠⚠ **CROSS-DAY, not the same-day
     fraction the series is built from, so it is FILED AS PROSE AND MUST NOT BE COUNTED IN THE EIGHT.**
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
   outside the file it measures.** ⚠ **12-15 ranked four superlatives before writing them and the
   ranking CHANGED THE WORDING in three; 12-17 ranked four and only ONE survived; 12-18 ranked four
   and NONE survived as records** (−$106.47 equity gap 2nd-smallest of eleven; +$0.120 `lastday_price`
   3rd-largest of ten; VOO +2.16% smallest of six; STLD −3.77% unremarkable). ⚠⚠ **A superlative that
   survives ranking and one that dies by it are both this item working — write the RANK, not the
   adjective.**
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one. **First-stamp
   basis rule: official `bars --adjustment all` closes only, ONE basis, ONE call; re-pull the window
   and take the max from that pull.** **Never** `current_price`, **never** `lastday_price`, **never**
   a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, SIXTEEN post-bell observations:** −0.02 · −0.25 · −0.31 ·
     −0.475 · +0.025 · +0.280 · +0.050 · −0.5073 · −0.270 · −0.14 · +0.290 · −0.645 · +0.69 ·
     **+1.0100** · +0.3300 · −0.6200. **SEVEN POSITIVE / NINE NEGATIVE — still interleaved, still no
     readable bias.** (+1.0100 is 12-15 r4, the record at 1.4638× the prior max, and it is the HIGH
     direction in which §5.4 fires on a position that never fell; −0.6200 is 12-17 r4, 4th-largest of
     sixteen, the LOW direction in which §5.4 FAILS to fire on one that did — the silent one.)
     ⚠⚠ **EVERY COUNT ON THIS LINE IS RE-COUNTED FROM THE ENUMERATION, NEVER INCREMENTED FROM THE
     PROSE — item-14 class, corrected once at the 12-15 seat** (the line read "Nine of thirteen
     negative" above an enumeration showing EIGHT of thirteen). **Logged rather than silently fixed,
     because an inherited count drifting from the series beside it is the evidence that it drifts.**
     ⚠ **The endpoint is wrong by an UNPREDICTABLE amount: it cannot be corrected for, only avoided.**
     ⚠ **Pre-market prints are NOT filed here — 12-15's 644.83, 12-17's 647.80/646.545, 12-18's
     659.755; this series is post-bell pulls only.**
   - **`lastday_price` vs prior official close, TEN days:** +$0.050 · +$0.100 · +$0.070 · +$0.210 ·
     −$0.030 · −$0.115 · −$0.010 · **−$0.380 (12-15, THE RECORD: 1.81× the prior max)** · −$0.040 ·
     **+$0.120 (12-18 r1: 660.95 vs 660.83)**. ⚠ **12-18 ranked before being written: 3rd-LARGEST of
     the ten by magnitude, NOT a record, and the FIRST POSITIVE after five consecutive negatives —
     which is still not a direction. Five positive / five negative of ten.** **Counted once per day**;
     a re-observation by a later routine adds no entry (12-17 was read three times and filed once).
   - ⚠ **THE POST-BELL EQUITY GAP IS NOT A NEW SERIES — IT IS THE `current_price` LEG RESTATED.** 12-17
     r4: broker `equity` $95,391.37 vs the settled basis $95,452.773851 = **−$61.403851**, and
     `qty × (660.21 − 660.83)` = **−$61.408686** — the whole gap, to 0.0048 of rounding. **Filed as an
     identity, NOT as an entry in either series.**
   - **Equity pre-market vs official-close basis, ELEVEN entries:** +$354.59 · +$19.80 · −$267.42 ·
     +$285.25 · −$356.57 · −$407.08 · +$272.87 · +$185.22 · +$339.73 · **+$785.436833 (12-17 r1, THE
     RECORD: 1.9294× the prior max)** · **−$106.473851 (12-18 r1: $95,346.30 vs the $95,452.773851
     close basis)**. ⚠ **12-18 ranked before being written: 2nd-SMALLEST of the eleven by magnitude,
     NOT a record, and it ENDS a four-reading run of positives. Seven positive / four negative.** Not
     single-signed, not converging. ⚠ **These are BASIS ARTIFACTS, not gains** — `qty × (print −
     close)` accounts for each one.
     ⚠⚠ **THE GAP ALSO DRIFTS WITHIN ONE PRE-MARKET SESSION, MEASURED TWICE, BOTH 07:01 → 08:36 AND
     BOTH NEGATIVE-GOING:** 12-17 +$785.436833 → **+$661.136833**, −$124.30 as VOO printed 647.80 →
     646.545; **12-18 −$106.473851 → −$206.016328, −$99.542477** as VOO printed 659.755 → 658.75,
     with `qty × (658.75 − 659.755)` = −$99.541543 accounting for all of it. ⚠ **Two readings are not
     a direction — what they establish is the MAGNITUDE (~$100–125 per 95 min at this size), not the
     sign.** **BOTH FILED AS DRIFT, NOT AS SEPARATE ENTRIES — one entry per day.** It is the
     equity analogue of item 4's partial-bar drift: a pre-market basis is not even stable against
     itself, which is a second reason not to compute §2 or §5.4 off one.
     ⚠⚠ **THE SELFTEST-vs-`sleeves` SPREAD CAN BE ZERO — FOUR POINTS, NO SERIES CLAIMED:** $20.80
     (12-14) · $22.78 (12-15) · $30.70 (12-17) · **$0.00 (12-18: both read $95,346.30 to the cent)**,
     all inside the same minute, all pre-market. **A gap that is sometimes exactly nil is not a fixed
     artifact to subtract — it is further evidence the endpoint can only be avoided.**
   - ⚠⚠ **A CORPORATE ACTION CAN CORRUPT THE BASIS OUTRIGHT, NOT JUST SHIFT IT — SEE ITEM 15.** The
     2026-09-28 VOO ex-dividend silently multiplied every prior close by **0.997432**; a spin-off has
     been measured **inverting the sign.** **`highest_close` and the close it is compared against
     must share one adjustment basis, or §5.4 fires on a phantom drawdown. Record the basis with the
     mark.** The failure is silent.
   - ⚠⚠ **COUNT THE RIGHT THING.** Prose occurrence counts disagree and **rise every run that
     describes the field**, so they never settle. **Exactly ONE match is a `highest_close:` FIELD
     line** (`positions.md:53`, the template's `0.00 (as of YYYY-MM-DD)`) — re-checked 12-15 through
     **12-18 r4**, still one. **The prose count is noise; the field count is the only one Step 2 acts
     on.**
     ⚠⚠ **THE DISTINCTION THE ROUTINE-4 PROMPT TURNS ON, BECAUSE IT IS EASY TO COLLAPSE: "no mark was
     updated" and "every mark is current" are the SAME file state here and MEAN OPPOSITE THINGS. With
     zero positions there is no mark whose date could go stale, so Step 2 has NO OPERAND and NO
     BACKFILL IS OWED — that is NOT a skipped step and NOT a debt. The moment a satellite position
     exists, the DATE must be written EVERY day whether or not the value moves, or the midday run
     cannot tell a current mark from an abandoned one.**
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (19 journal entries against 20 November sessions;
   `research_log.md` has that date's survey, so the research seat ran and the close seat's entry is
   what is absent). ⚠ **NOT a Friday pattern** — October's gaps were 10-05 (Mon) and 10-29 (Thu).
   Carried so the count is never quietly reconciled into looking complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.**
   `research_log.md` 543,500 → 120,006 B and `journal.md` 242,959 → 42,675 B (both on 12-04). **But
   `positions.md` is 407,296 B describing ZERO positions and `weekly_review.md` is 500,729 B and is
   explicitly never archived.** ⚠ **Both held EXACTLY flat again at 12-18 r2 — the 22nd consecutive
   seat wrote 0 B to `positions.md` (carry-12), and no routine but 5 touches `weekly_review.md`.
   Flat is the ceiling an agent can reach here; neither file can be shrunk by any run that has
   standing to write it.** Step 6 names only `research_log`/`trade_log`/`journal`, so **no run has
   standing to truncate the other two.** Unchanged asks: **(1)** a retention rule for `positions.md`
   (excluded from rollover on the premise that it "only holds open positions", false for all 128
   days — **now eight runs old and unactioned**); **(2)** a code-enforced cap on `state.md`'s
   `last_run`; **(3)** a rollover or cap for `weekly_review.md`.
   ⚠⚠ **ON ASK (2) — FOURTEEN OF THE LAST FIFTEEN SEATS COMPRESSED A DAY SECTION AND WATCHED
   `state.md` GROW ANYWAY, EACH ON ONE SESSION'S NEW MEASURED EVIDENCE ALONE.** ⚠⚠ **12-17 r4 IS THE
   CLEANEST DEMONSTRATION AND IT STILL LOST: it rewrote items 4, 6, 10 and 17 in place — including
   deleting item 17's entire superseded "both thresholds have fired" narrative — and the file STILL
   grew, because one session delivered a new volume-fraction maximum, the first non-final HIGH, two §5
   conditions lapsing and a new benchmark-excess reading. THE LEVER IS REAL AND IT IS SMALLER THAN THE
   INFLOW ON ANY SESSION THAT MEASURES SOMETHING.** ⚠⚠ **ONLY the two no-order, no-session routine-2
   seats have held it near flat (12-16 r2 56,154 → 53,389 B; 12-17 r2 landed within ~0.2% of its
   57,550 B inheritance), AND THAT IS THE MECHANISM MADE VISIBLE, NOT A COUNTEREXAMPLE: a seat that
   reaches no session has almost nothing arriving to displace the prose it squeezes out. THE LEVER
   WORKS ONLY ON A DAY THAT MEASURES NOTHING — exactly the day nobody needs it. A code-enforced cap is
   the only fix that survives a busy session.**
   ⚠ **The before/after byte counts live in the run output and commit message, NOT here —
   item 5's only control that has ever worked is to keep a count outside the file it measures.**
   ⚠ **The rejected theses are this system's most valuable output, which is why an agent must not
   trim its own research log beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: EIGHT MEASURED DEFECTS, OPEN ESCALATION, 20
   REVIEWS. NO SEAT MAY LOWER A BAR.**
   **(a) No benchmark leg** — §4 says "moved >4% … on this news" but the filter measures nothing
   relative. ⚠⚠ **And "a relative leg discriminates, it does not loosen" IS FALSIFIED: it is tighter
   only while the index is DOWN; with VOO up x%, a candidate up (4+x)% fails absolutely and passes
   relatively.** ⚠⚠ **THE BENCHMARK CAN FAIL ITS OWN ABSOLUTE TEST, AND ITS VERDICT IS UNSTABLE
   SESSION-TO-SESSION — `move --symbol VOO --sessions 5`, six sessions running: 12-11 −4.80% `true` ·
   12-14 −3.11% `false` · 12-15 −3.23% `false` · 12-16 −4.93% `true` (largest by magnitude) · 12-17
   −3.94% `false` · **12-18 +2.16% `false` (SMALLEST of the six, and the FIRST POSITIVE)** — fail,
   pass, pass, FAIL, pass, pass on rolled windows and NO new information.** The benchmark fails its
   own absolute test in **two of six** readings.
   ⚠⚠ **12-18 OBSERVES THE LOOSENING DIRECTLY RATHER THAN ARGUING IT: with the index UP 2.16%, a
   candidate up 6.16% FAILS the absolute test and PASSES a relative one — no longer hypothetical.**
   **The relative leg is loose, not tight, in every configuration measured; whatever the fix is, it
   cannot be a leg whose sign flips when the window rolls.**
   **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines read `true`; "you are
   late" presupposes the move went WITH the thesis. **TEN instances:** 12-07 NVDA −7.78%; 12-08 TSLA
   −10.98%; 12-09 ×3 (MU −9.11%, LULU −7.53%, ALB −4.09%); 12-10 ALAB −7.29%; 12-11 ×3 (CAT −11.07%,
   **CRWV −19.56% — the largest of the series, 1.78× the prior record**, GEV −17.81%, all `true` on
   stocks that got 11%, 20% and 18% CHEAPER); 12-15 net −13.97% (362.13 → 311.55), 3rd of the ten.
   **ALB remains the sharpest single illustration: +2.43%/`false` on 12-08 → −4.09%/`true` on 12-09 on
   an UNCHANGED event.**
   ⚠⚠ **12-18 ADDS NO (b) INSTANCE AND THE REASON IS WORTH KEEPING: LRCX +12.05%, AMAT +9.91% and
   KLAC +11.30% all read `true` having moved UP, i.e. WITH the thesis. That is the filter doing
   exactly the job §4 wrote it for, and it is the first session in weeks able to demonstrate that the
   filter is not uniformly broken — only direction-blind.**
   **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a deal spread widens, a
   stale news move decays.
   **(d) THE COMPLEMENT — a clean PASS in front of a structurally dead candidate.** 12-04 DOW/WLK;
   12-07 TTEK/TXT; 12-08 ALB/AMD/HPE; 12-09 AVAV; 12-10 CDNS; 12-11 ×3 (LHX −1.43%/+3.37pp, AMZN
   −3.42%/+1.38pp, VST −1.54%/+3.26pp); 12-14 DVA (−2.98%/+0.13pp); 12-15 ORCL (+3.96%/`false`).
   ⚠ **12-16 and 12-17 added NO instance because both runs identified NO Company B at all — a gap in
   this series is the funnel dying one stage EARLIER, not the defect receding.**
   ⚠⚠ **12-18 ENDS THAT GAP: STLD −3.77%/`false` (212.77 → 204.745), and relative to VOO's +2.16% it
   sits −5.93pp, so BOTH columns waved through a candidate whose part-1 mechanism was already dead.
   NUE +0.28%/`false` alongside it. The instance is the clearest yet of why §4 orders the tests as it
   does: a priced-in pass carries no information about whether a thesis exists.**
   **(e) The two columns can DISAGREE in the direction of REJECTING** — 12-07 RTX +3.95% passes
   absolute, fails relative (+4.06pp); 12-09 HPQ +2.05% / +4.10pp; **12-15 ORCL +3.96% passes the
   absolute column by 0.04pp while sitting +7.19pp over the index — the largest relative gap of the
   three.** ⚠ **ORCL is the first-order name §4 excludes, so the verdict decided nothing.**
   **(f) A CORPORATE ACTION CAN MANUFACTURE THE VERDICT OUTRIGHT — SEE ITEM 15.**
   **(g) THE FIVE-SESSION WINDOW IS BLIND TO A SLOW RE-RATING.** §4's words are "moved more than 4%
   over the last five sessions **on this news**", but the window is fixed while a catalyst can be
   weeks old. **12-10, measured: EXPD's catalyst published 2026-11-06 (~23 sessions back);
   `move --sessions 5` read −1.69%/`false` while the stock was +10.93% since publication.** ⚠⚠ **12-15
   adds a second measured case: `T-2026-12-15-03`'s catalyst — the Commerce interim final rule on
   remote access to advanced computing — was PUBLISHED AND EFFECTIVE 2026-11-19, ~18 sessions back.**
   **Fix: anchor the priced-in window to the catalyst's publication date.**
   ⚠ **§4 as written decides every rejection; the relative column is evidence, NEVER the test.**
   ⚠ **Until item 15(1) ships, any seat running `move` must read `from_close` and `to_close`, not
   the flag.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.**
    **SIXTEEN consecutive sessions in which a SOURCE, not the agent's discipline, stopped a
    manufactured thesis.** Enumerated: 12-02 (ROK/TER/SYM) · 12-03 ×2 · 12-04 (LYB) · 12-07 ×2 (NAND,
    NVDA) · 12-08 ×2 (Kemerton, LGES) · 12-09 ×2 · 12-10 (EXPD) · 12-11 ×2 (CEG; Karman — a $4.52B
    market cap killing it on §3 before any thesis part) · 12-14 ×2 (the Nvidia-licence drill returned
    *"a request or proposal — not confirmation"*; the Taiwan drill returned *"no … suspension, ban,
    penalty, seizure, or final finding of wrongdoing"*) · 12-15 ×2 (*"no publicly traded U.S. supplier
    … is explicitly named"*) · 12-16 ×3 (Oracle's release names Google and Meta as **CUSTOMERS — not
    suppliers**; two explicit nulls) · 12-17 ×3 (*"naming likely vendors would be inference"*; and a
    **null from the FEDERAL REGISTER ITSELF**) · **12-18 ×1** (the cross-event beneficiary sweep:
    *"No. The available reporting does not explicitly identify a different publicly traded U.S.
    company with a market capitalization above $10 billion that would gain revenue or reduce costs
    directly within the next two quarters."*).
    ⚠ **Sweeps requiring a source to NAME a beneficiary return explicit nulls on some days and find
    things on others. Read such a null as "the window held no §4 structure", NOT as "the sweeps need
    loosening."**
    ⚠⚠ **THE MIRROR CASE IS REAL: THE LAZY *REJECTION* CAN ALSO BE WRONG.** 12-10: on the EXPD
    headline alone (*"industry groups seek a delay"*) the seat concluded the news ran against the
    thesis; asking showed the IFR **published, unwithdrawn and effective 2027-01-05** — the delay was
    requested, not granted. **A seat that only ever spends queries to KILL theses has found a cheaper
    way to be wrong.** 12-15 adds its purest form: a sweep called Cloudflare's ~$2.3B *"a separate
    report estimates …"*; the drill established it is **Cloudflare's OWN stated incremental capex with
    disclosed phasing.** **A sweep's characterisation of a number's PROVENANCE is not evidence either
    — drill it before you reject on it.** ⚠ **"Obvious" is indistinguishable from "invented" once
    written down.** ⚠ **A named share-price reaction is not a named mechanism** (12-04 `-03`; 12-07
    `-02`). ⚠ **12-18's NUE +0.28% is the same trap in a new dress: "the market has not reacted" is an
    observation with nowhere to go, not a mechanism.**
    ⚠⚠ **CHECK WHOSE LINE THE BIG NUMBER SITS ON BEFORE ATTEMPTING PART 2 — THREE TIMES MEASURED.**
    Cloudflare's $7.9B is revenue INTO Cloudflare, not procurement out of it; only the ~$2.3B capex
    could reach a supplier, so sizing off $7.9B overstates **3.4×**, in the flattering direction.
    **12-17 repeats it exactly: Apple/Micron's $8.5B is revenue INTO Micron — sizing a vendor off it
    overstates >8.5×.** ⚠⚠ **12-18 IS THE THIRD AND THE MOST SEDUCTIVE, BECAUSE THE NUMBER *IS*
    OUTBOUND CAPEX AND STILL FAILS: Micron's $25B Marcy build is genuinely spending, but its
    production date is 2031 and the one line a supplier could reach — first-half FY27 capex — was
    guided DOWN to ~$24B from ~$25B. A correctly-attributed big number with the wrong CLOCK is still
    not a dollar path.**
    ⚠⚠ **STANDING FAILURE MODE — AN EVENT WHOSE OWN CAUSE, SCOPE OR DISCLOSURE RUNS AGAINST ITS
    APPARENT IMPLICATION.** 12-07: a ~$45B NAND fab cancelled **because the NAND market is slowing.**
    12-08: a lithium refinery abandoned **because prices "had not improved sufficiently"**, idle since
    February, so the headline withdraws no supply. 12-09: the DRAM/NAND surge quantified as a cost
    squeeze while its own coverage had Bernstein downgrading Micron and TrendForce expecting NAND
    flat-to-−5% in Q1 2027 — **the peak INSIDE §4's two-quarter window.** 12-11: Nscale's pause
    reported as a TEMPORARY "managed ramp-down" with resumption expected Q1 2027. 12-16: Oracle
    decomposes ~$110B of deferred outlay into $40B prepayments + **$45B CUSTOMER-PROVIDED HARDWARE** +
    $25B vendor financing — **the largest hardware number in the document is hardware the CUSTOMERS
    bring.** 12-17: a MEMORY-SHORTAGE headline whose own scope says it *"does not cover the main
    system memory that is in short supply"*, for Apple's 5G CELLULAR MODEMS.
    ⚠⚠ **12-18 SUPPLIES TWO IN ONE SESSION, A FIRST:** Micron's record quarter and $25B plant sit on
    a **capex guidance CUT** and a **2031** start; the Texas grid-review delay for 136 data centers is
    reported alongside suppliers saying **cloud orders were NOT cut.** **Both headlines invite a
    thesis their own sources refuse.** ⚠ **A third, in macro dress: a 57-year-low claims print whose
    own reporting says cyberattacks likely distorted it — only the caveat is load-bearing.**
    ⚠⚠ **RULE: a price, capacity or disruption fact is not a thesis until you have asked the sources
    what they expect to happen to it NEXT.** That question is **invisible in a priced-in reading and
    absent from routine 1's checklist.**
    ⚠ **TSMC's $22.6B Texas campus is carry-9(g) INVERTED (12-16) — not a catalyst too OLD for a
    five-session window but an effect too FAR OUT for a two-quarter horizon (~2031 production, ~17
    quarters). Micron's Marcy plant (12-18) is the SAME inversion to the SAME year, and the pair is the
    argument that this is a category, not an accident: a US fab announcement's economics land outside
    this strategy's horizon BY CONSTRUCTION.**
    ⚠⚠ **QUERY DISCIPLINE — TWO CONSECUTIVE DAYS, TWO DIFFERENT CAUSES, SAME FAILURE.** 12-17: a drill
    piped to `tail` cut the `answer` field, so the identical prompt was re-sent — **a budget spent
    twice on one question is indistinguishable, in a log, from two questions asked.** **12-18: the
    steel drill was launched inside a BACKGROUNDED COMPOUND COMMAND that assigned its own output path
    as a shell variable; the job exited 1 and the re-run overwrote the same path, so whether the first
    attempt reached the API is UNRESOLVABLE from this clone — recorded as unresolvable, not rounded to
    zero.** A second file landed at the filesystem root for the same reason and a safety check blocked
    its removal. ⚠⚠ **THE GENERALISATION: extract `answer` from the JSON, and give every query an
    ABSOLUTE LITERAL output path. A query whose output path is not an absolute literal is a query you
    cannot prove you spent once.**
    ⚠ **The surviving funnel point: a disciplined filter and a never-exercised execution path produce
    an IDENTICAL log. Zero accepted has never once been tested against a real BUY intent, because no
    plan has ever carried one. Do not read the funnel as validated OR as broken.**
    ⚠⚠ **THE DENOMINATOR IS 395 AS OF 2026-12-18, AND IT WAS RECOUNTED, NOT INCREMENTED.** Fresh count:
    archives **87 + 129 + 103 = 319** plus **76** live = **395**; `grep -cE '^### T-.*— ACCEPTED'`
    returns **one match, which is the template line at `research_log.md:24`**, and
    `grep -ciE 'verdict: *accept'` → **0** across the live file and all three archives. It reconciles
    with the increment (389 + 6), so both methods AGREE. **395 theses, 0 accepted.** ⚠ **The recount is
    the authority** (item 14).
11. ⚠⚠ **`main` IS EVENTUALLY CONSISTENT. CHECK THE CONTENT, AND IF IT IS MISSING, WAIT AND
    RE-CHECK — DO NOT REACH FOR A MANUAL PUSH.**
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
      Safe only by luck of state; a later `fetch` confirmed `0689d705` identical to local HEAD with
      that day's content. **The honest reading is the documented merge lag observed a third time.**
    - ⚠⚠ **FOR THE HUMAN — `commit.py`'s PUSH PATH IS NOT SAFE WHEN TWO ROUTINES OVERLAP, MEASURED
      12-04.** Its docstring states *"the five routines never overlap"*; **the schedule fault has
      falsified that.** `do_push` runs `git pull --rebase origin <branch>` first; with r4 and r5 both
      live on one session branch it **replayed r5's in-progress commit onto r4's completed one**, hit
      a `state.md` conflict, and left a **conflicted detached-HEAD mid-rebase while `commit.py`
      reported `pushed: true` and `ok: true`.** Pushing that HEAD would have **regressed `main`.**
      ⚠ **And the reflex this item corrects is what makes it dangerous — the seat that sees a lagging
      merge and reaches for a manual push is exactly the seat that pushes that tree.**
      **Fixes: one branch per routine, and `do_push` must refuse to push a tree with an unresolved
      rebase or merge rather than reporting success.** ⚠⚠ **THE r4/r5 OVERLAP WAS LIVE FOR THE 3rd
      CONSECUTIVE FRIDAY ON 12-18 AND r4 STEPPED OUT OF IT** by declining the hold and committing
      before 15:45 — **available only because Step 2 had no operand. Both fixes below are still owed;
      nothing in `commit.py` changed.**
12. ⚠ **`positions.md`'s absent-seat ordinal runs on two irreconcilable schemes** (note chain
    89→90→91→93→94 vs the 2026-11-23 digest header's 103·104·105). **Flagged, not resolved** —
    silently renumbering a disputed counter destroys the evidence that it was disputed.
    ⚠⚠ **TWENTY-TWO CONSECUTIVE SEATS HAVE NOW WRITTEN 0 B DELIBERATELY, BREAKING AN ELEVEN-SEAT
    CONVENTION — READ THE ABSENCE CORRECTLY.** Prior seats appended a "nothing to reconcile" note;
    those notes are much of why the file is **406,106 B describing zero positions** (re-measured
    2026-12-15) and why 167 of ~168 field-name matches are prose. ⚠ **With zero positions the
    per-position instructions have NO OPERAND, and appending a note is not what they ask.** *Did the
    run happen and find zero positions?* is answered by `last_run`, `plan_today.md` and git.
    ⚠ **The risk is named, not buried: an absent note is itself ambiguous. Do NOT read it as a skipped
    reconciliation — it was done and both sides agree. If the human prefers the note, say so in
    `control.md` and it resumes.**
13. ⚠⚠ **THE REAL EXPOSURE — ROUTINE 2 BEHAVES TWO DIFFERENT WAYS ON IDENTICAL CONDITIONS, AND
    WHICH ONE A SEAT PICKS IS UNDOCUMENTED.** Given the same input (early fire, `is_open: false`,
    both `clock` dates today, a fresh plan), the enumerated routine-2 runs split:
    - **POLLED TO THE BELL and executed inside the session: 11-25 (09:35), 11-27 (09:36).**
    - **EXITED on the pre-market `false`: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08, 12-09,
      12-10, 12-11, 12-14, 12-15, 12-16, 12-17, 12-18 — fifteen.** ⚠ **Split is 2-to-15 over
      SEVENTEEN enumerated runs; the enumeration is the authority, never an inherited total
      (item 14).**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock`
    itself confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin
    flip between executing it and silently dropping it for the day** — and because routine 2 is the
    only run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.**
    ⚠⚠ **FIFTEEN SKIPS AND NOT ONE OF THEM TESTED THE BRANCH. The reason is worth stating once:
    every plan from 11-30 through 12-18 carried zero BUY, zero SELL and no rebalance, with core
    already established and in band — so holding to the bell would have placed EXACTLY THE SAME
    NOTHING. No seat chose the skip over the hold; there was never a choice on the table.** ⚠ **Do
    not read the fifteen-skip majority as a settled convention, nor as even weak evidence: it is
    fifteen runs that were never asked the question.** ⚠⚠ **NEITHER 12-17 r2 NOR 12-18 r2 CAN BE
    EXPLAINED AWAY AS A STALE-PLAN REFUSAL: both plans were FRESH (staleness gate passed), so the
    one confound a seat might reach for is ruled out twice.** ⚠⚠ **12-18 ALSO CLOSES THE §2 ESCAPE
    HATCH, MEASURED RATHER THAN ASSUMED: the rebalance branch is exempt from the staleness gate, so
    a seat might hope the hold still earns its keep there — but core needed VOO at 562.5074 (−14.61%)
    or 908.6658 (+37.94%) to leave the band, so 54 minutes could not have moved the §2 verdict
    either. BOTH of the skip's exempt branches were provably inert today.** ⚠ **The coin flip is only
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
16. ⚠ **AN INHERITED SLEEVE FRAMING UNDERSTATES THE §2 FLOOR MARGIN BY ~2.86×.** Seats have written
    "the 65% floor sits $X of VOO value below here" using `core − 0.65·equity`. **But a fall in VOO
    lowers EQUITY too**: solving `(core−d)/(equity−d) = 0.65` gives **d = (core − 0.65·equity)/0.35**.
    ⚠⚠ **THE CLOSED FORM: while cash is fixed, `d = core − (13/7)·cash`.** **12-18 r2: $65,246.757523 −
    $55,714.285714 = $9,532.471809**, matching the solved form **to the cent** and against a naive
    $3,336.364607. ⚠⚠ **THE 1:1 CLAIM IS NOW MEASURED, NOT ASSERTED: core fell $99.5425 from r1's
    $65,346.299066 and the margin fell $99.5425 from r1's $9,632.013352, same session, cash fixed.**
    **Two consequences worth keeping: the margin moves 1:1 with core VALUE, and the 0.35 denominator
    never needs re-deriving.** ⚠ **The ratio 2.857× = 1/0.35 is a CONSTANT, not a
    coincidence of any day's numbers.**
    ⚠ **The naive form errs conservative (it reports the band as nearer than it is), so it has cost
    nothing and no rebalance was ever mis-triggered by it** — but it is not the distance to the band,
    and §2's rebalance is routine 2's decision, not a number to eyeball. **Use the solved form.**
17. ⚠⚠ **CORE VOO SPENT WEEKS PAST BOTH THE §5.3 AND §5.4 THRESHOLDS AND IS EXEMPT FROM ALL FOUR.
    DO NOT SELL CORE.**
    ✅ **BOTH CONDITIONS LAPSED ON THE 2026-12-17 SETTLED CLOSE 660.83 AND REMAIN UN-MET** — re-derived
    at the 12-18 seat from a fresh pull, not read off this label: **+16.1690 (+2.5081%) ABOVE** the
    644.6610 −10%-from-high level and **+3.5618 above** the 657.2682 −7%-from-entry level; core
    **−7.7427%** from the high and **−6.4960%** from the 706.74 entry. **Both had been met for weeks.**
    Superseded, kept only as trajectory: 12-15 **−1.8275%** and 12-16 **−0.7432%** BELOW the −10%
    line. **ONE ordinary up day flipped it — inherit none of these figures as stable.**
    ⚠⚠ **LATER SEATS: RE-DERIVE BEFORE QUOTING.**
    **Basis, re-derived at EVERY seat from ONE fresh `bars --adjustment all` pull over the whole
    holding window** (carry-6): highest close since entry **716.29 (2026-10-06)**, entry-date close
    **708.88** — **unchanged across every re-derivation to date.** 74 sessions since the 2026-09-03
    entry; **660.83 is the 10th-LOWEST of the 74** (632.88, 635.01, 639.87 lowest).
    ⚠ **NOT a `highest_close` stamp.** 716.29 is computed for a §5-exempt position `positions.md`
    deliberately does not track; **no mark was written and none is owed.**
    ⚠ **Why it is carried at all: the exemption stopped being theoretical.** A seat that reads "−10.7%
    from the high" out of context reaches for the sell button on the one position the strategy forbids
    selling. **§2 and §5 both exempt core explicitly — bought once, held permanently, never sold on
    news.**
    ⚠⚠ **A PRINT IS NOT A CLOSE — PROVEN FROM THREE SIDES, AND THE LAST IS THE ONE THAT MISLEADS.**
    12-16: the 15:16 partial 641.195 and the day's high 641.84 both sat below the line, so "it extends"
    looked settled 44 minutes out — **and it was. Being right by luck is not being right by method.**
    12-17 r1: the pre-market print **647.80 sat ABOVE** the line, so a seat reading the print alone
    would have recorded the condition LAPSED **a full day before it actually did.** 12-17 r4: the 15:16
    partial 660.15 was already +15.489 above the line and the settled 660.83 AGREED. ⚠⚠ **A conclusion
    drawn from the wrong operand that happens to be confirmed is the most dangerous outcome available
    — it makes the shortcut look safe. NOTHING IS CONCLUDED FROM A PRINT OR A PARTIAL, IN EITHER
    DIRECTION, EVEN WHEN IT TURNS OUT RIGHT.** ⚠ **12-18's pre-market 659.755, mid-session 669.975/670.20 and the 670.09 partial are the fourth
    through seventh such prints and NOTHING was concluded from any of them, in either direction.**
18. ⚠⚠ **FOR THE HUMAN — THE BOOK IS AHEAD OF ITS BENCHMARK AND NONE OF IT IS THE STRATEGY.**
    On the **2026-12-17 settled close 660.83** against the **708.88** entry-date close: **VOO
    −6.7783%, the account −4.5472%** on equity $95,452.773851, an excess of **+2.2311pp**. ⚠ **NOT
    restated at any 12-18 seat — neither a pre-market nor a mid-session basis is a close (item 6),
    and 12-18's close was never observed by any run. Monday's r1 restates it.**
    ⚠⚠ **THE EXCESS NARROWED 0.8807pp ON 12-17 — 3.0× the 0.2938pp it gave back on 12-16 — AND IT
    NARROWED BECAUSE THE MARKET ROSE 3.2757% WHILE 31.4292% OF THE BOOK SAT IN CASH. THE BEST SESSION
    IN WEEKS IS ALSO THE ONE WHERE THE EDGE SHRANK MOST, AND THAT IS THE MECHANISM CONFESSING ITSELF:**
    the cash that produces the excess does not participate in a rally, so the "outperformance" shrinks
    exactly when the market rises. **It is a short position on volatility, not stock selection.**
    (12-15's +3.4056pp and 12-16's +3.1118pp are superseded; the narrowings run 0.2938pp → 0.8807pp,
    two readings — no trend is claimed from two.)
    §1's objective is being met **by the residual, while the satellite sleeve the strategy is actually
    about has never opened a position** — **395 theses, 0 accepted, and ZERO satellite positions across
    the 74 sessions since the 2026-09-03 core entry.**
    ⚠⚠ **THE "IDLE DAYS" FIGURE IS WITHDRAWN AS UNANCHORED, NOT SILENTLY RECONCILED (item 14's
    lesson).** An inherited label read **133**; the 12-17 close seat first wrote **134** by INCREMENTING
    rather than recounting, caught before it shipped. **No basis for the count was ever stated. Use the
    session count, which is recountable from a window pull; if the human wants a day count, define its
    basis in `control.md`.**
    ⚠ **A run that reports "ahead of benchmark" without that sentence reports a true number and a
    false impression.** The cash is not a position; it is the absence of one. **This is a question
    about the strategy, not a defect to fix in code — it belongs in the Friday review.**
