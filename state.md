# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** Byte count is
reported in this run's output and commit message, **never inside this file** — a precise
self-reference is a fixed point (carry-forward 5). The 11-27 review asked for a **cap enforced in
code**; **still unactioned.** A value needing a paragraph belongs in `journal.md`.

```
last_run: 2026-12-04 15:16 ET 4-market-close-journal — IN PROGRESS, insurance commit: fired ~60 min early with the market still OPEN, so every close-independent step ran now and the run is holding for the official 16:00 close before stamping or reporting anything.
prior_run: 2026-12-04 11:41 ET 3-midday-management — market OPEN and fully capable, but ZERO open satellite positions meant Steps 2-5 had no operand.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.82
satellite_pct: 0.0
cash_pct: 31.18
open_thesis_ids: none
```

⚠ Sleeves above are on a **LIVE INTRADAY basis** (VOO **668.40**, equity **$96,202.55**,
`is_open: true` at 15:16). They will be restamped on the official close before this run commits
for the last time. **Only an official close is eligible for a §5.4 mark**, and no position exists
to carry one.

---

## Where things stand (2026-12-04, close seat, mid-run)

- ⚠⚠ **THIS SEAT IS THE FIRST OBSERVATION OF ROUTINE 4'S LEG OF THE SCHEDULE FAULT** (carry-forward
  1 predicted **16:15→15:17**; `clock` returned **15:15:57** with `is_open: true` and `next_close`
  **today 16:00**). **It is the leg that stamps `highest_close`**, and it fires **45 minutes before
  the close it is supposed to record.** Harmless today **only because zero positions exist** —
  absence, not a working guard. See carry-forward 2.
- **ZERO open satellite positions.** `grep -ci 'status: *open'` on `positions.md` → **0**; broker
  returns **one** row, VOO 99.046311231 @ 706.74 avg entry, the §2 core, **§5-exempt and struck
  from the working list.** **Ledger and broker agree.** §5.1–§5.4 are **ABSENT, NOT PASSING.**
- **STEP 2 OWES NOTHING AND COULD NOT HAVE PAID IT ANYWAY.** No position → no mark, no date to
  refresh. ⚠ **And this seat ran inside market hours, so every price it has touched is ineligible
  to stamp** — the two independent reasons are recorded separately on purpose.
- ⚠⚠ **MEASURED, FIRST TIME AT THIS SEAT: the partial 12-04 VOO bar reads `c` 668.58 / `v` 35,728
  / `n` 837 at 15:15.** That is **what this run would have written as "today's official close"** had
  one position existed, and it carries **no flag distinguishing it from a settled bar.**
  `positions.current_price` **668.40** disagrees with it by **+$0.18** while being the same session.
- ✅ **ONE ORDER IN THE ACCOUNT'S ENTIRE HISTORY, PULLED HERE:** `orders --status all` → the
  2026-09-03 VOO core buy, `filled`. **Nothing non-terminal (§7).** No order was submitted at this
  seat and this routine is forbidden to submit one.
- **Week rollover re-derived by importing `common.py`, not inherited:** `week_anchor()` →
  **2026-11-30** = inherited `week_of`. **No reset.** §6 cap **0 of 3 spent.**
- **LOSS STREAK 0, STRUCTURALLY:** nothing has ever closed in this account, so no close can have
  been a loss. **Breaker INACTIVE, no alert owed.** `alerts.md` Open **(none)**.
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed).
- **Six theses written today (`T-2026-12-04-01`…`-06`), all six rejected.** Routine 4 writes none.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT.** Offset is **exactly the EDT→EST delta**: r1 08:00→07:01, **r2 09:35→08:36
   (OBSERVED 12-04, 53m59s PRE-BELL)**, **r3 12:30→11:41 (OBSERVED 12-04, in-session, harmless)**,
   **r4 16:15→15:16 (OBSERVED 12-04 at this seat — the last untested leg, now measured, and it is
   the one that stamps `highest_close`).** **Fix: anchor the schedule to `America/New_York`, not a
   fixed UTC instant.** ⚠⚠ **Routine 2 is the only run that opens positions, and it has a MEASURED
   closed-market skip on the record — the system is STRUCTURALLY INCAPABLE OF BUYING, as an
   observation, not a prediction.** ⚠ **The identical offset is free on r3, fatal on r2, and
   silently corrupting on r4.** ⚠ Per `control.md` a manual "Run now" is indistinguishable from a
   scheduled run, so **no single timestamp is diagnosable**; the evidence is the pattern across
   four routines over ~20 sessions. ⚠ **No ClickUp alert key covers this** — the four are
   `push-failure`, `guard-violation`, `selftest-abort`, `circuit-breaker` — which is why
   `alerts.md` Open reads **(none)** while this has gone unactioned ~10 sessions. **A fifth key, or
   a schedule-sanity check in `selftest.py`, would make it loud.**
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; THE DEFECT IS BIDIRECTIONAL.** Its
   only market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat
   falls through into Step 2's "get today's official close." **Partial-vs-settled gaps: +2.135 /
   +2.430 / +2.170 / +0.10 / +1.670 / −0.570**, and **12-04 adds a live partial print of 668.58
   whose settled value this seat will measure after 16:00.** A mark too **high** → §5.4 sells a
   position that never fell 10%; too **low** → **§5.4 never fires on one that did**, the worse
   failure. **Fix: stamp only when `is_open: false` AND both `clock` dates carry today; make
   `is_open: true` an explicit abort-Step-2 branch**, as routine 2 already has. ⚠ **Routine 2's
   version of that guard produced 12-04's correct skip — the pattern works; routine 4 just lacks
   it.** ⚠ **Six seats have papered over it by holding to the close by hand. That is a workaround
   an agent must re-invent every day, not a fix.**
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, TWENTIETH ASK, NONE ACTIONED.** `research_log.md` **543 KB**
   is the largest and fastest-growing; `weekly_review.md` **442 KB** has never been archived;
   `positions.md` **400 KB** holds **ZERO positions**; `journal.md` **243 KB** keeps compounding.
   **The ask is a cap enforced in code, not more agent diligence** — the rejected theses are this
   system's most valuable output, which is exactly why **an agent must not trim its own log.
   Human's call.** (`state.md` is the one file an agent may compact.)
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FOUR MEASURED DEFECTS. OPEN ESCALATION, TWELFTH
   REVIEW. NO SEAT MAY LOWER A BAR.** ⚠ **This seat spent ZERO `move` calls, so it adds no evidence
   and claims none.** Full measurements are in `weekly_review.md` and `journal.md`:
   - **(a) No benchmark leg.** §4 says *"moved >4% … **on this news**"*; the filter measures nothing
     relative. **Candidate fix: candidate's move MINUS VOO's over the identical window** — it still
     rejected every name flagged 12-02 through 12-04, so it **discriminates, not loosens.**
   - **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines read `true`;
     *"you are late"* presupposes the move went **with** the thesis. ⚠ It **tightens** the filter.
   - **(c) An M&A spread is indistinguishable from a news move** (COHR, LITE). **A deal spread
     widens; a stale news move decays** — a possible discriminator, offered as evidence.
   - ⚠⚠ **(d) THE COMPLEMENT — A CLEAN PASS IN FRONT OF AN UNSOURCED CANDIDATE.** On 12-04 DOW and
     WLK read `priced_in: false` while being the day's only dead-on-arrival candidates (no source
     names them). **Eleven reviews argued this filter from its false positives; this is the other
     case, and the one that tests the agent rather than the code.**
   - ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.**
     A `priced_in` flip can be **the anchor moving** — check the left edge first. `--sessions 5`
     spans **six closes / five intervals**.
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this (10-20, 10-28, 11-11,
   11-12, 12-02 ×2, 12-03, 12-04 ×3, including this seat, where the §2 floor margin **NARROWED
   again** to **−15.8428%** at 668.40 from −16.3869% at 672.75, computed not carried). ⚠ **A number
   that lands close is indistinguishable from one that is correct**, and **a precise self-reference
   is a fixed point** — put a byte count outside the file.
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED (no position has ever carried one); THE FIRST-STAMP
   BASIS RULE IS SEVEN TIMES SUPPORTED BY MEASUREMENT.** Official `bars --adjustment all` closes
   only, **one basis, one call; re-pull the window and take the max from that pull.** **Never**
   `current_price`, **never** `lastday_price`, **never** a bar pulled while `is_open: true`.
   - **Endpoint gaps, seven:** −0.02, −0.25, −0.31, −0.475, +0.025, +0.280, +0.050. ⚠⚠ **NOT
     constant, NOT converging, NOT single-signed** — three properties ruled out by measurement.
   - ⚠ **The close is the stable field**; `v`/`n` get revised, so bar revision is not universal.
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag. **Gate on `clock`,
     never on bar shape**; a volume heuristic has been shown to invert.
   - ⚠ **The 09-28 VOO ex-dividend silently multiplied every prior close by 0.997432, unannounced.**
     `positions.md`'s header carries the derivation and the §5.4 phantom-drawdown consequence.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06. Not recoverable.** Carried so the count is never quietly
   reconciled into looking complete. ⚠ **Today is a Friday — routine 5 is due and fires after this
   seat.**
8. **THE FUNNEL: 340 theses, 0 accepted, 66 research dates**, span 2026-09-01 → 2026-12-04 —
   **counted at the 07:01 seat; NOT re-counted here and NOT incremented, because this seat wrote no
   thesis.** ⚠⚠ **Never increment by arithmetic — re-count**; a 12-01 draft did and was wrong. MU
   (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis; AMD
   (`T-2026-12-03-01`) is the closest since, dead on §4 by +7.97pp over the index.
   ⚠⚠ **TREAT THIS STATISTIC AS UNINFORMATIVE UNTIL ROUTINE 2 FIRES INSIDE MARKET HOURS ONCE.** A
   disciplined filter and a broken execution path (carry-forward 1) produce an **identical log.**
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES; THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Four consecutive sessions in which a source, not
    this agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two drills;
    12-04's LYB drill, which returned *"no other publicly traded beneficiaries named"* **after** the
    seat already had DOW and WESTLAKE in mind). **"Obvious" is indistinguishable from "invented"
    once written down.** ⚠ **A named share-price reaction is not a named mechanism.** ⚠ This seat
    spent **zero** queries: §5.1 requires an `invalidation` string to interrogate, and there is none.
11. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** — a
    12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` every time. **Four signals that look like a lost push;
    none is one. The only correct check is the CONTENT on `main`.**
