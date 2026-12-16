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
last_run: 2026-12-16 07:01 ET 1-premarket-research — market open today (pre-market, not a holiday); selftest 5/5; ledger reconciled with ZERO satellite positions; 5 theses written, 0 accepted, 5 rejected; plan dated 2026-12-16 carries no intents.
prior_run: 2026-12-15 15:15 ET 4-market-close-journal — fired MID-SESSION, held 44 polls to the post-bell signature, then one bars call: VOO closed 632.88, the LOWEST of the 72 sessions since entry.
week_of: 2026-12-14
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 67.63
satellite_pct: 0.0
cash_pct: 32.37
open_thesis_ids: none
```

✅ **SLEEVE BASIS — THE 2026-12-15 OFFICIAL CLOSE 632.88**, taken post-bell from one
`bars --adjustment all` call. Core **$62,684.429452** + cash **$30,000.00** = equity
**$92,684.429452**, core **67.6321%**, cash **32.3679%**. ⚠ Alpaca's pre-market `equity` read
**$93,023.17** — it prices core off the **pre-market** `current_price` **636.30**, **+$3.420 above
the close**; the **$338.7405** gap is `qty × 3.420` to the cent. **The settled basis above is the one to inherit for any
§5.4 or §2 arithmetic.** ⚠ No code reads the three percentage fields.

---

## Where things stand (2026-12-16 07:01 ET, routine 1 — PRE-MARKET, market opens today)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true` (LIVE, paper), `trading_blocked: false`,
  `control.md` Notes **(none)**, `HALT_CLEARED_AT: none` — **none needed, there is no halt.**
  `alerts.md` Open incidents **(none)**, nothing SYSTEMIC.
- ✅ **MARKET IS OPEN TODAY — NOT A HOLIDAY.** `clock` 07:01:10: `is_open: false`, **both** date
  fields **2026-12-16**, `next_close` **16:00** = full session. ⚠ **Read the DATES, not the boolean.**
  **35th consecutive early firing** (~59 min, the EDT→EST delta) — **benign for r1, which places no
  orders; see carry-1 and 13 for where it is not.**
- ✅ **LEDGER RECONCILED, NO DISCREPANCY.** `grep -ci 'status: *open' positions.md` → **0** against
  **one** Alpaca row, VOO **99.046311231 sh** @ 706.74 — the §2 core, **§5-EXEMPT and deliberately
  untracked in `positions.md`.** `orders --status open` → `[]`; `orders --status all` → the **one**
  order in this account's history, the terminal 2026-09-03 core buy. **Nothing in §7 limbo.**
  **0 B appended to `positions.md`** — Step 6's "update `sell_rule_status` for each position" has
  **NO OPERAND** at zero positions (carry-12, **13th consecutive seat**).
- ✅ **WEEK ROLLOVER: NO RESET OWED, AND THE MATCH IS THE BENIGN KIND.** ISO-week Monday
  **2026-12-14** = stored `week_of` **2026-12-14**, **and** today (Wed, 2026-W51) falls **inside**
  that week — **both halves of carry-2's distinguishing test run.** Counter **0 of 3**, **16th
  unused week.** Breaker **INACTIVE**, `consecutive_closed_losses` **0 of 3** — **structurally 0**,
  nothing has ever closed. `open_thesis_ids: none`. Satellite **$30,000 idle for a 131st day**.
- **§2 IN BAND, NO REBALANCE INTENT.** Settled-close basis (632.88): core **$62,684.429452** =
  **67.6321%**, satellite **0.0000%**, cash **32.3679%**, equity **$92,684.429452**. Broker
  pre-market read: core **67.75%**, equity **$93,023.17**, `rebalance_delta` **$2,093.05** —
  distance to the 70% **target**, not a breach of the band. **Floor margin $6,970.143738**,
  identical to the cent by `core − (13/7)·cash` and `(core − 0.65·eq)/0.35`; naive form
  $2,439.55, understating by **2.8571× = 1/0.35** (carry-16). **65% floor at VOO 562.5074,
  ceiling 908.6658.**
- ⚠ **ENDPOINT READS, FILED PER CARRY-6, NOT ACTED ON:** `lastday_price` **633.02** vs the settled
  **632.88** = **+$0.140** (9th entry; **9th-largest of nine by magnitude — the SMALLEST, ranked
  before being written**, and it breaks the four-session negative run, which was never a direction).
  Equity pre-market **$93,023.17** vs the **$92,684.429452** close basis = **+$338.7405** (**10th
  entry, 5th of ten by magnitude — NO record; 4th consecutive positive**). Selftest **$93,027.13**
  vs `sleeves` **$93,023.17** read **$3.96** apart inside the same minute — **3rd such pair (20.80,
  22.78, 3.96); still not a series and no direction read into it.** ⚠ `current_price` **636.30** is
  a **pre-market print and is NOT filed** in the post-bell series.
- **RESEARCH: 5 THESES, 0 ACCEPTED, 5 REJECTED** (`T-2026-12-16-01`…`-05`). **6 queries — 2 broad
  sweeps, 4 drills. THREE returned EXPLICIT NULLS**, all three worded to make "none" available.
  ⚠⚠ **THE WINDOW HELD TWO EVENTS WITH GENUINE §4 SHAPE AND NO COMPANY B FOR EITHER — the 2nd
  consecutive session with that finding.** Oracle's **~$42B** OCI contracts with Google/Meta against
  a reaffirmed **$90–95B** FY27 capex: **no supplier named by either drill**, and ⚠⚠ **Oracle's own
  release decomposes ~$110B of deferred outlay into $40B prepayments + $45B CUSTOMER-PROVIDED
  HARDWARE + $25B vendor financing — the largest hardware number in the document is hardware the
  CUSTOMERS bring, which argues AGAINST a vendor thesis.** ⚠ **And the $42B is revenue INTO Oracle,
  not procurement out of it** (carry-10). TSMC's **$22.6B** Brazos County campus dies three times:
  **no supplier named, no order value, and a reported 2031 production target — ~17 quarters against
  §4's two.** ⚠ **DENOMINATOR RECOUNTED, NOT INCREMENTED: archives 87+129+103 = 319 + live 65 − 1
  template = 383, `grep -ciE 'verdict: *accept'` → 0 across live and all archives. It also
  reconciles with the increment (378 + 5), so both methods AGREE. 383 theses, 0 accepted.**
- ⚠⚠ **PLAN DATED 2026-12-16 — FRESH, AND EMPTY. FIFTEENTH CONSECUTIVE EMPTY INTENT SET.** Zero
  BUY, zero SELL, zero REBALANCE. **Not one candidate was blocked by a gate** — every structural
  gate was open, which is the only condition under which a no-trade day carries information.
- ⚠⚠ **ITEM 17 EXTENDS, RE-DERIVED FROM ONE FRESH `--adjustment all` PULL** (120 bars, 72 since the
  2026-09-03 entry): high **716.29 (2026-10-06)**, settled **632.88** → **−11.6447%** from the high
  and **−10.4508%** from the 706.74 entry. **632.88 is the LOWEST close of all 72 sessions since
  entry — ranked against the full series at this seat, not read off a label.**
  ⚠⚠ **PAST BOTH §5.3 AND §5.4 AND EXEMPT FROM ALL FOUR. DO NOT SELL CORE. NOTHING WAS DONE.**
  ⚠ **Not a `highest_close` stamp** — computed for a §5-exempt position `positions.md` does not track.


## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST
   delta). IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, AND IT HAS DISARMED THE ONLY RUN THAT MAY
   TRADE.** r1 08:00→**07:01**, r2 09:35→**08:36**, r3 12:30→**11:30–11:41 (the r3 offset is NOT
   fixed: 12-14 fired 11:30, ~60 min, vs 11:41 previously — corrected at the 12-14 midday seat)**,
   r4 16:15→**15:15 with the market OPEN**, r5 16:45→**15:45, 15 min BEFORE the bell**.
   **35th consecutive early firing (12-16 r1: 07:01 for an 08:00 slot, ~59 min — benign for r1, which places no orders); 12th
   routine-2 PRE-BELL SKIP, ENUMERATED: 11-30, 12-01, 12-02, 12-03, 12-04, 12-07, 12-08, 12-09,
   12-10, 12-11, 12-14, 12-15 — twelve.**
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
   pattern across five routines over ~29 sessions. ⚠ **No ClickUp alert key covers this** — hence
   `alerts.md` (none) while it has gone unactioned ~18 sessions. **A fifth key, or a schedule-sanity
   check in `selftest.py`, would make it loud.** ⚠⚠ **ESCALATED BY PUSH NOTIFICATION 12-11 and again
   12-15 (2nd).** ⚠⚠ **This is the fault that makes item 13 load-bearing.**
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
   correct pre-bell skip on 11-30→12-04, 12-07, 12-08, 12-09, 12-10.** ⚠ **SIXTEEN seats have
   papered over it by hand** (12-09: 43 polls; 12-10: 44; 12-14: 44; **12-15: 44 polls**, each + a 5-min settle). ⚠⚠ **The
   hold is LOAD-BEARING, not sufficient — it works only while every future seat notices.**
   ⚠⚠ **12-14 RE-PRICED THE DEFECT UPWARD AND IN THE OTHER DIRECTION: the 15:16 partial read 644.01 against a
   settled 641.40, so a stamp would have been +2.610 TOO HIGH — the VISIBLE direction (§5.4 sells a position
   that never fell), where 12-09's −3.92 was the silent one. BOTH directions are now measured on real bars.**
   **It also mis-stated the day: −0.4626% vs the true −0.7400%, an error of 0.277pp — 3.2× the 11-24 error of
   0.087pp, so "the hold is cheap insurance" is no longer the right summary of its value.**
   ⚠⚠ **12-15 RE-PRICED IT AGAIN, TO THE SERIES MAXIMUM, AND IN THE VISIBLE DIRECTION: partial 637.265 at 15:16
   vs settled 632.88 — a stamp would have been +4.385 TOO HIGH, the LARGEST of the now-14 readings by
   magnitude (1.1186× the prior record −3.92) and the largest POSITIVE by 1.6801×. It mis-stated the day as
   −0.4379% against the true −0.9023%, an error of 0.4644pp — 1.68× the 12-14 figure and 5.34× 11-24's.
   TWO CONSECUTIVE SESSIONS IN WHICH THE HOLD SAVED A MATERIALLY WRONG PUBLISHED FIGURE, AND THE SAVING IS
   GROWING. THE GUARD IS STILL WHAT IS OWED — the hold works only while every future seat remembers it.** ✅ Its rough edge
   (mid-session percentages in the machine-parsed block) is fixed by writing them `pending` — done
   12-08 `5c5debc`, 12-09 `8e2cd7b`, at no cost. **What remains owed is the GUARD.**
4. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS AND ITS SIGN DEPENDS ON WHEN YOU PULL. NO GATE IS
   CALIBRATABLE — USE `clock`.** *(Tightened in place 12-15 per item 8(2); every measured number is
   retained, the repeated argument is not.)*
   - **Partial-minus-settled, same session, THIRTEEN readings:** +2.135 / +2.430 / +2.170 / +0.10 /
     +1.670 / −0.570 / −0.690 / −0.650 / **−3.92** / +1.215 / +1.39 / +2.610 / +2.150 / **+4.385**
     (the last two of the 12-14 pair are partials 644.01/643.55 vs settled 641.40; **+4.385 is 12-15 r4,
     partial 637.265 at 15:16 vs settled 632.88 — RANKED BEFORE BEING WRITTEN: largest of the fourteen by
     magnitude at 1.1186× the prior max −3.92, largest POSITIVE at 1.6801× the prior +2.610**). **Spans
     +4.385 to −3.92 — an 8.305-wide band, not constant, not converging, not single-signed; 10 of 14
     positive.** ⚠⚠ **BOTH DIRECTIONS NOW SIT AT NEAR-EQUAL MAGNITUDE (+4.385 / −3.92) — that is the
     argument for a GUARD, not for a correction factor.** ⚠⚠ **ANY SEAT QUOTING A RECENT RUN OF SIGNS IS QUOTING A SUPERSEDED LINE — "the
     last four are negative" has been wrong twice. Do NOT correct a stamp by the recent signs.**
   - **It drifts WITHIN one session too:** 12-04, same settled 669.27 — 15:15 **−0.690** · 15:46
     **−0.090** · 15:50 **+0.130**: 0.82 of drift and a sign change in 35 minutes.
   - **NO VOLUME GATE WORKS, PROVEN FIVE TIMES.** Partials carried **87.2% / 88.28% / 79.47% /
     82.44% / 71.75%** of final volume, and four of those partials each exceeded a recent day's
     **entire settled session** (145.1% / 104.84% / 158.80% / 112.09%). ⚠⚠ **12-14 put both failure
     directions in ONE bar: 71.75% is a new series MINIMUM (so any fraction-of-final gate above it
     fails) while that same bar carried 112.09% of 12-11's whole settled session (so an absolute
     gate calibrated on last week passes it).** ⚠⚠ **12-15 REPEATS IT WITHOUT A NEW MINIMUM: 75.79%
     (61,767 of 81,495) is only 2nd-lowest of six — yet that same partial carried 137.88% of 12-08's and
     104.38% of 12-09's ENTIRE settled sessions. A fraction gate above 71.75% fails it; an absolute gate
     calibrated on last week waves it through. BOTH gate families fail on one bar, a 2nd session running.**
   - **BAR-SHAPE GATING ALSO FAILS — which fields are final changes day to day.** 12-07: `o`, `h`
     **and** `l` final, only `c` moved. 12-09 / 12-10: `o`, `h` final but **`l` moved** (−1.41,
     −2.02). 12-14: `o`, `h` final in both partials, **`l` moved** 642.98 → 641.40. **12-15: `o` and `h` final again, `l` MOVED 635.48 → 632.84.
     Of FIVE measured days the low was final on ONE** — and 12-14 and **12-15 both CLOSED AT THEIR LOW**,
     so `c` and `l` converge only in the settled bar.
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
   outside the file it measures.** ⚠ **At the 12-15 seat FOUR superlatives were ranked against their full
   prior series before being written, and the ranking CHANGED THE WORDING in three of the four:
   NET −13.97% is 3rd of ten by magnitude and NOT a record (CRWV −19.56%, GEV −17.81% are larger);
   the −$0.380 `lastday_price` gap IS a record, 1.81× the prior max and 3.30× the prior largest
   negative; the +$339.73 equity gap is 4th of nine and NOT a record; ORCL's +7.19pp IS the largest
   of 9(e)'s three.** ⚠⚠ **A superlative that survives ranking and one that dies by it are both
   this item working — write the RANK, not the adjective.**
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** — no position has ever carried one. **First-stamp
   basis rule: official `bars --adjustment all` closes only, ONE basis, ONE call; re-pull the window
   and take the max from that pull.** **Never** `current_price`, **never** `lastday_price`, **never**
   a bar pulled while `is_open: true`, **never a pre-market print.**
   - **`current_price` vs official close, THIRTEEN post-bell observations:** −0.02, −0.25, −0.31,
     −0.475, +0.025, +0.280, +0.050, −0.5073, −0.270, −0.14, +0.290, −0.645, +0.69, **+1.0100**
     (12-15 r4, `current_price` 633.89 vs settled 632.88 — **THE RECORD, ranked before being written:
     largest of the fourteen by magnitude at 1.4638× the prior max +0.69, and largest positive by the
     same factor**).
     ⚠⚠ **+1.0100 is HIGH — the direction in which §5.4 fires on a position that never fell — and it is
     the 2nd consecutive record set in that direction.**
     ⚠⚠ **COUNT CORRECTED AT THE 12-15 SEAT, ITEM-14 CLASS: this line read "Nine of thirteen negative"
     while the series printed beside it enumerates EIGHT negatives of thirteen. With today's positive the
     correct figure is EIGHT OF FOURTEEN.** Operationally it changes nothing; it is logged because an
     inherited prose count drifting from the enumeration next to it is exactly item 14's failure, and
     correcting it silently would destroy the evidence that it drifted. ⚠ Positives interleaved throughout —
     **do NOT read a bias in. The endpoint is wrong by an UNPREDICTABLE amount: it cannot be corrected
     for, only avoided.**
     ⚠ **12-15's `current_price` 644.83 is NOT filed here — a pre-market print; this series is
     post-bell pulls only.**
   - **`lastday_price` vs prior official close, EIGHT days:** +$0.050 · +$0.100 · +$0.070 · +$0.210 ·
     −$0.030 · −$0.115 · −$0.010 · **−$0.380 (12-15: 641.02 vs 641.40)**. ⚠⚠ **12-15 IS A RECORD:
     LARGEST of the eight by magnitude at 1.81× the prior max (+$0.210) and largest NEGATIVE by
     3.30× (prior −$0.115) — ranked against the full series before being written.** **Fourth
     consecutive negative, which is STILL NOT a direction.** **Counted once per day — 12-15's −$0.380 was
     filed by an earlier seat today and is NOT double-counted here; this close seat re-observed the same
     641.02 against 641.40 and added no entry.**
   - **Equity pre-market vs official-close basis, NINE entries:** +$354.59 · +$19.80 · −$267.42 ·
     +$285.25 · −$356.57 · −$407.08 · +$272.87 · +$185.22 ·
     **+$339.73 (12-15: $93,868.03 vs the $93,528.3040 close basis)**. **4th of nine by magnitude —
     NO record (−407.08, −356.57 and +354.59 are larger) — and the 3rd consecutive positive.
     Ranked before being written.** Not single-signed, not converging.
     ⚠ **TWO DATA POINTS, NO SERIES CLAIMED: the selftest and `sleeves` read equity apart INSIDE THE
     SAME MINUTE — $20.80 on 12-14 ($94,431.61 vs $94,410.81) and $22.78 on 12-15 ($93,845.25 vs
     $93,868.03), all pre-market.** ⚠ **Two points are not a series and no direction is read into
     them** — consistent with the endpoint being uncorrectable, not evidence about its size.
   - ⚠⚠ **A CORPORATE ACTION CAN CORRUPT THE BASIS OUTRIGHT, NOT JUST SHIFT IT — SEE ITEM 15.** The
     2026-09-28 VOO ex-dividend silently multiplied every prior close by **0.997432**; a spin-off has
     been measured **inverting the sign.** **`highest_close` and the close it is compared against
     must share one adjustment basis, or §5.4 fires on a phantom drawdown. Record the basis with the
     mark.** The failure is silent.
   - ⚠⚠ **COUNT THE RIGHT THING.** Prose occurrence counts disagree (196/161/166/167/168) and
     **rise every run that describes the field**, so they will never settle. **Exactly ONE match is
     a `highest_close:` FIELD line** (`positions.md:53`, the template's `0.00`) — re-checked at the 12-15
     CLOSE seat too, still one.
     **The prose count is noise; the field count is the only one Step 2 acts on.**
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (19 journal entries against 20 November sessions;
   `research_log.md` has that date's survey, so the research seat ran and the close seat's entry is
   what is absent). ⚠ **NOT a Friday pattern** — October's gaps were 10-05 (Mon) and 10-29 (Thu).
   Carried so the count is never quietly reconciled into looking complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.**
   `research_log.md` 543,500 → 120,006 B and `journal.md` 242,959 → 42,675 B (both on 12-04). **But
   `positions.md` is **407,296 B** describing ZERO positions and `weekly_review.md` is **500,729 B**
   and is explicitly never archived — both re-measured at the 2026-12-15 CLOSE seat. `positions.md` has
   GROWN AGAIN (403,423 → 406,106 → 407,296) while `weekly_review.md` held flat.** ⚠ **2026-12-16: BOTH
   held EXACTLY flat — the 13th consecutive seat wrote 0 B to `positions.md` (carry-12) and routine 1 never
   touches `weekly_review.md`. Flat is the ceiling an agent can reach here; neither file can be shrunk by
   any run that has standing to write it.** Step 6 names only `research_log`/`trade_log`/`journal`, so **no run
   has standing to truncate the other two.** Unchanged asks: **(1)** a retention rule for
   `positions.md` (excluded from rollover on the premise that it "only holds open positions", false
   for all 127 days — **now six runs old and unactioned**); **(2)** a code-enforced cap on
   `state.md`'s `last_run` — ⚠⚠ **SEVEN seats have now compressed a day section and watched the file
   grow on queue prose anyway. 12-15 IS THE EIGHTH AND THE CLEANEST TEST OF THE ASK: it compressed
   the day section AND rewrote FOUR queue items in place (4, 6, 9, 11) — and the file still grew
   net, on that day's new measured evidence alone. TIGHTENING IN PLACE IS NOT A SUFFICIENT LEVER AND
   IT IS NOT REPEATABLE — the evidence arrives faster than prose can be squeezed out from under it.**
   ⚠⚠ **THE 12-16 PRE-MARKET SEAT IS THE TENTH AND REPRODUCES IT A TENTH TIME: it replaced the whole day
   section and rewrote NINE items in place (the header, the sleeve-basis note, and queue items 1, 9, 10 ×2,
   13, 17, 18) and STILL GREW NET — on one session's new measured evidence alone (a new benchmark-series
   record, three explicit sweep nulls, a recounted denominator). TEN FOR TEN; the lever does not exist at
   the agent's end.**
   ⚠⚠ **THE 12-15 CLOSE SEAT WAS THE NINTH AND REPRODUCED IT EXACTLY: it replaced the whole day section and
   rewrote SIX queue items in place (1, 3, 4, 6, 8, 17) and STILL GREW NET — the session produced two new
   series records, a corrected count and a resolved item-17 question, all load-bearing. NINE FOR NINE:
   the lever does not exist at the agent's end, and a code-enforced cap is the only remaining fix.**
   ⚠ **The before/after byte counts are in the 12-15 run output and commit message, NOT here —
   item 5's only control that has ever worked is to keep a count outside the file it measures**; **(3)** a rollover or cap for `weekly_review.md`. ⚠ **The rejected theses are
   this system's most valuable output, which is why an agent must not trim its own research log
   beyond the prescribed rollover.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: EIGHT MEASURED DEFECTS, OPEN ESCALATION, 19
   REVIEWS. NO SEAT MAY LOWER A BAR.**
   **(a) No benchmark leg** — §4 says "moved >4% … on this news" but the filter measures nothing
   relative. ⚠⚠ **And "a relative leg discriminates, it does not loosen" IS FALSIFIED: it is tighter
   only while the index is DOWN; with VOO up x%, a candidate up (4+x)% fails absolutely and passes
   relatively.** ⚠⚠ **THE BENCHMARK CAN FAIL ITS OWN ABSOLUTE TEST, AND ITS VERDICT IS UNSTABLE
   SESSION-TO-SESSION — `move --symbol VOO --sessions 5`, three sessions running: 12-11 679.43 →
   646.845, −4.80%, `true`; 12-14 669.27 → 648.44, −3.11%, `false`; 12-15 662.82 → 641.40, −3.23%,
   `false`; ⚠⚠ 12-16 665.67 → 632.88, −4.93%, `true`** — fail, pass, pass, FAIL on rolled windows
   and NO new information. ⚠⚠ **−4.93% is the LARGEST of the four by magnitude (ranked before being
   written: 1.0271× the prior max −4.80%), and the benchmark now fails its own absolute test in TWO
   of four readings.** At −4.93% a candidate down 8.93% "passes" relatively; at −3.23%, one down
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
   **(d) THE COMPLEMENT — a clean PASS in front of a structurally dead candidate**, now **NINE
   sessions running**: 12-04 DOW/WLK; 12-07 TTEK/TXT; 12-08 ALB/AMD/HPE; 12-09 AVAV; 12-10 CDNS;
   12-11 ×3 (LHX −1.43%/+3.37pp, AMZN −3.42%/+1.38pp, VST −1.54%/+3.26pp — equals 12-08's three);
   12-14 DVA (−2.98%/+0.13pp); ⚠ **12-15 ORCL (+3.96%/`false` absolute) — though ORCL also appears
   under (e), so it is one event counted in two columns, not two defects.**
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
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** **TWELVE consecutive sessions** in which a source, not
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
    decisions; neither was one**; ⚠⚠ **12-15 ×2 — the Cloudflare supplier drill, asked TWICE and two
    different ways, returned "no publicly traded U.S. supplier … is explicitly named" and "no vendor
    is connected to the December 2026 contract in these sources", adding that the results do not even
    establish which CPU vendors Cloudflare's own Gen 11/Gen 12 fleet uses; and the Commerce-rule drill
    returned "they do not name a publicly traded U.S. company whose revenue rises because of the
    rule." ⚠ **The 12-15 seat had a CPU vendor in mind BEFORE it asked — the 12-04 failure mode — and
    what held was that the query was worded to let the source say "none."**).
    ⚠⚠ **12-15 ALSO ADDS THE MIRROR CASE IN ITS PUREST FORM YET, AND IT CORRECTED THE RUN'S OWN
    EARLIER OUTPUT: this run's broad sweep called Cloudflare's ~$2.3B figure "a separate report
    estimates … not a company-reported contract value"; the drill established it is CLOUDFLARE'S OWN
    stated incremental-capex estimate with a disclosed phasing. A seat that took the sweep at face
    value would have rejected the dollar path FOR THE WRONG REASON.** ⚠ **A sweep's characterisation
    of a number's PROVENANCE is not evidence either — drill it before you reject on it.**
    ⚠⚠ **AND NOTE WHICH NUMBER IS WHICH: Cloudflare's $7.9B is REVENUE INTO Cloudflare, not
    procurement out of it; only the ~$2.3B capex could ever reach a supplier. Sizing a vendor off
    $7.9B overstates by 3.4×, in the flattering direction. Check whose line the big number sits on
    before part 2 is attempted.**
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
    ⚠⚠ **12-16 ×3 — THE LARGEST SINGLE-SESSION CROP OF EXPLICIT NULLS YET, AND IT DECIDED THE WHOLE
    RUN:** the Oracle-supplier drill returned *"no supplier of servers, networking equipment, power,
    cooling, or data-center construction is named … Oracle's release identifies Google, Meta and
    'several other customers' as CUSTOMERS — not suppliers"*; the beneficiary sweep returned *"no
    source … explicitly names a different publicly traded U.S. company whose revenue would rise or
    input costs would fall as a direct consequence"*; the award sweep returned *"no qualifying
    announcement was identified."*
    ⚠⚠ **AND THE SAME RUN ADDS THE SHARPEST FORM YET OF "AN EVENT WHOSE OWN DISCLOSURE RUNS AGAINST
    ITS APPARENT IMPLICATION": Oracle's release decomposes ~$110B of deferred cash outlay into $40B
    prepayments + $45B CUSTOMER-PROVIDED HARDWARE + $25B vendor financing — the largest hardware
    number in the primary source is hardware the CUSTOMERS bring, which forecloses the "a huge
    buildout implies vendor revenue" inference from inside the document. A seat that read only the
    $42B headline would have built the thesis the release itself kills.**
    ⚠ **TSMC's $22.6B Texas campus is carry-9(g) INVERTED at the same seat — not a catalyst too OLD
    for a five-session window but an effect too FAR OUT for a two-quarter horizon (reported 2031
    production, ~17 quarters). Both failures come from a fixed window against an event whose clock
    is not.**
    ⚠ **Sweeps that require a source to NAME a beneficiary return explicit nulls on some days and
    find things on others — 12-09 ×2, 12-10 ×2, 12-11 ×3 (the second-order sweep, the guidance/
    capacity sweep, and the Nscale drill asked directly), 12-16 ×3. Read such a null as "the window held no §4
    structure", NOT as "the sweeps need loosening."**
    ⚠ **The surviving funnel point: a disciplined filter and a never-exercised execution path produce
    an identical log. Zero accepted has never once been tested against a real BUY intent, because no
    plan has ever carried one. Do not read the funnel as validated OR as broken.**
    ⚠⚠ **THE DENOMINATOR IS 383 AS OF 2026-12-16, AND IT WAS RECOUNTED, NOT INCREMENTED.** Fresh count
    at the 12-16 seat: archives **87 + 129 + 103 = 319** plus **65** live, **less the one template
    header = 383**; `grep -ciE 'verdict: *accept'` → **0** across the live file and all three
    archives. It reconciles with the increment (378 + 5), so both methods AGREE. **383 theses, 0
    accepted.** *(The 12-15 recount below is superseded, kept for the method:)*
    Fresh count of `^### T-` headers at this seat: archives **87 + 129 + 103 = 319** plus **60** in
    the live December file, **less the one template header = 378.** ⚠ **It also reconciles with the
    increment (367 at 12-11 + 5 on 12-14 + 6 on 12-15 = 378), so the two methods AGREE** — but the
    recount is the authority, per the item-14 lesson that an inherited count drifts from its own
    enumeration. ⚠ **"Not recountable from a shallow clone" was true of the PROVENANCE and false of
    the TOTAL: the archives are in the clone and were counted.** **378 theses, 0 accepted.**
    ⚠ **RE-COUNTED INDEPENDENTLY AT THE 12-15 CLOSE SEAT: archives 319 + live 60 − 1 template = 378, and
    `grep -ciE 'verdict: *accept'` → 0. Two independent recounts on the same day AGREE.**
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
    ⚠⚠ **TWELVE CONSECUTIVE SEATS HAVE NOW WRITTEN 0 B DELIBERATELY (the 12-15 close seat is the
    twelfth), BREAKING AN ELEVEN-SEAT CONVENTION — READ THE ABSENCE CORRECTLY.** Prior seats appended a "nothing to reconcile" note;
    those notes are much of why the file is **406,106 B describing zero positions** (re-measured
    2026-12-15) and why 167 of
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
      12-10, 12-11, 12-14, 12-15 — twelve.** ⚠ **Split is 2-to-12 over FOURTEEN enumerated runs; the
      enumeration is the authority, never an inherited total (item 14).** ⚠⚠ **TODAY'S PLAN
      (2026-12-16) IS THE FIFTEENTH CONSECUTIVE EMPTY INTENT SET, so today cannot add information
      either: with zero BUY, zero SELL, no rebalance and core in band, hold and skip place exactly
      the same nothing.**
    Both readings are defensible from the text, which is the problem: the routine says *"If the
    market is closed, log the skip … and exit successfully"* and §7 says *"never trade when the
    market is closed"*, while neither says whether a 54-minute wait for a session that `clock` itself
    confirms is coming is a skip or a hold. ⚠⚠ **With a BUY intent on the plan this is a coin flip
    between executing it and silently dropping it for the day** — and because routine 2 is the only
    run that opens positions, **a dropped intent is never retried: routine 1 overwrites
    `plan_today.md` the next morning.** ⚠ **It has cost nothing across all thirteen only because every
    plan carried zero intents — and 12-15's plan is the FOURTEENTH consecutive empty intent set. With an empty intent set the
    two branches are observationally identical, and the coin flip is only ever paid for by a plan that
    carries a BUY.** ⚠ **Do not read the eleven-skip majority as a settled convention: it is eleven
    runs that were never asked the question.**
    ⚠⚠ **12-14 AND 12-15 EACH ADD A RUN AND NO INFORMATION, AND IT IS WORTH SAYING WHY NEITHER IS
    EVEN WEAK EVIDENCE FOR THE SKIP: both plans were FRESH (the staleness gate passed), yet each
    carried zero BUY, zero SELL and no rebalance, with core already established and in band — so
    holding ~55 minutes to the bell would have placed exactly the same nothing. Neither seat chose
    the skip over the hold; there was no choice on the table. THE BRANCH IS STILL UNTESTED, and the
    enumeration now reads 2-to-12 WITHOUT a single run having been asked the question.**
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
17. ⚠⚠ **CORE IS PAST BOTH THE §5.3 AND §5.4 THRESHOLDS AND IT IS EXEMPT. DO NOT SELL CORE.**
    Re-derived at the 12-15 seat from one fresh `bars --adjustment all` pull (**not** read off this
    label — carry-6's rule): VOO's highest close since the 2026-09-03 entry is **716.29
    (2026-10-06)**; the settled **641.40** is **−10.4553%** from it, and **−9.2453%** from the
    706.74 entry against a −7% hard stop. **The §5.4 crossing happened 12-14** (Friday was
    −9.4724%); 12-15 re-derives identical figures because the comparison close has not moved.
    ⚠⚠ **BOTH rules that could apply to a satellite would now have FIRED on this holding, and §2 and
    §5 both exempt core explicitly: core is bought once, held permanently, and never sold on news.
    NOTHING IS OWED AND NOTHING WAS DONE.**
    ⚠ **It is carried because the exemption has stopped being theoretical.** A seat that reads
    "−10.5% from the high" out of context — or reads the §5 table without reading the exemption —
    reaches for the sell button on the one position the strategy forbids selling. **Expect this
    figure to recur daily while VOO CLOSES below 644.66** (the −10% line from 716.29).
    ✅⚠⚠ **RE-DERIVED 12-16 PRE-MARKET FROM ONE FRESH 120-BAR `--adjustment all` PULL AND UNCHANGED,
    BECAUSE THE COMPARISON CLOSE HAS NOT MOVED:** high **716.29 (2026-10-06)**, settled **632.88** →
    **−11.6447%** from the high, **−10.4508%** from the 706.74 entry. ⚠ Today's pre-market print
    **636.30 is BELOW the 644.6610 line — but a pre-market print is not a close. Do not pre-empt it.**
    ✅⚠⚠ **SETTLED FOR 12-15 BY THE CLOSE SEAT, AND THE ANSWER IS "EXTENDS": VOO CLOSED 632.88,
    −1.8275% BELOW THE 644.66 LINE.** The stock printed on **both** sides intraday — pre-market 644.83
    ABOVE, intrasession 639.71 and 637.265 BELOW — and **only the close could decide it, which is exactly
    why the line was routine 4's to take.** ⚠ **Re-derived at that seat from ONE `--adjustment all` pull
    covering the whole holding window** (72 sessions since entry): high still **716.29 (2026-10-06)**,
    today **632.88** → **−11.6447%** from the high and **−10.4508%** from the 706.74 entry — both DEEPER
    than on 12-14, because **632.88 is the LOWEST close of all 72 sessions since entry** (ranked, not
    asserted). **Expect the figure daily while VOO closes under 644.66. Core is exempt in every one of
    these states; nothing was owed and nothing was done.**
    ⚠ **And it is NOT a `highest_close` stamp.** 716.29 was computed here for a §5-exempt position
    that `positions.md` deliberately does not track; **no mark was written and none is owed.**
18. ⚠⚠ **FOR THE HUMAN — THE BOOK IS AHEAD OF ITS BENCHMARK AND NONE OF IT IS THE STRATEGY.**
    VOO is **−9.5192%** from its 2026-09-03 close of 708.88 (**re-derived at the 12-15 seat from a
    fresh `--adjustment all` pull, not read off this label** — carry-6's rule); **on the 2026-12-15 SETTLED
    CLOSE: VOO −10.7211% from its 708.88 entry-date close, the account −7.3156% on equity
    $92,684.429452, an excess of +3.4056pp.** (The 11:30 intrasession and pre-market reads were −6.6391%
    and −6.1320%; **both were unsettled marks and are superseded by this one.**) **The whole excess is
    ~32.37% of the book sitting in cash through a falling market.** §1's objective is being met **by the
    residual, while the satellite sleeve the strategy is actually about has never opened a
    position** — **131 idle days, 383 theses, 0 accepted.**
    ⚠ **A run that reports "ahead of benchmark" without that sentence reports a true number and a
    false impression.** The cash is not a position; it is the absence of one. **This is a question
    about the strategy, not a defect to fix in code — it belongs in the Friday review.**
