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
last_run: 2026-12-04 08:36 ET 2-market-open-execution — SKIPPED ON A CLOSED MARKET: fired 53m59s PRE-BELL, §7 bars every order, so zero orders placed; staleness gate PASSED (plan_date today) and the plan was deliberately empty anyway, so the skip cost nothing; core 69.07% in band.
prior_run: 2026-12-04 07:01 ET 1-premarket-research — selftest 5/5, six sweeps + one drill, six theses written and ALL SIX REJECTED; zero satellite positions so §5 had no operand; plan_today dated today with NO intents of any kind.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.0689
satellite_pct: 0.0
cash_pct: 30.9311
open_thesis_ids: none
```

⚠ Sleeves are on the **08:36 PRE-MARKET basis** (VOO **676.35**, equity **$96,989.97**). On the
**official 2026-12-03 close** (VOO **679.43**, equity **$97,295.04**) they read **69.1659 / 0.00 /
30.8341** — **$305.06 apart on the same holding; neither is wrong**, and **only 679.43 is eligible
for a §5.4 stamp.**

---

## Where things stand (2026-12-04, post-routine-2 seat)

- ⚠⚠ **THE RUN WAS SKIPPED BECAUSE THE MARKET WAS CLOSED, AND THE SKIP WAS CORRECT.** `clock`
  08:36:01: `is_open: false`, but `next_open` **09:30** and `next_close` **16:00** both carry
  **today** → **PRE-MARKET, NOT A HOLIDAY.** §7 forbids trading a closed market; Step 1 says log
  the skip, commit, exit 0. **Zero orders placed.**
- ⚠⚠ **TODAY THE SKIP COST NOTHING, AND THAT IS LUCK, NOT DESIGN.** No BUY intents, no SELL
  intents, no open positions, no rebalance due — a 09:35 seat would have placed nothing either.
  **Had anything been due, §7 would have deferred it to Monday.** Do not read "no harm today" as
  evidence the fault is benign — carry-forward 1.
- ✅ **STALENESS GATE PASSED — `plan_date: 2026-12-04` = today ET.** No stale-plan alert owed and
  none posted. ⚠ **A fresh plan with zero intents is NOT the same object as a missing plan**: the
  first is research that concluded no-trade, the second is research that did not happen. Step 2
  fires only on the second.
- **ZERO OPEN SATELLITE POSITIONS — STEPS 4, 5 AND 6 HAD NO OPERAND.** `grep -ci 'status: *open'`
  on `positions.md` → **0**. Broker returns one row, VOO 99.046311231 @ 706.74 avg entry, the §2
  core, §5-exempt by design. **Ledger and broker agree.** §5.1–§5.4 are **ABSENT, NOT PASSING** —
  no entry price, no `highest_close`, no deadline, no invalidation string exists anywhere.
- ✅ **ONE ORDER IN THE ACCOUNT'S ENTIRE HISTORY, PULLED DIRECTLY AT THIS SEAT:** `orders --status
  all` → a single row, the 2026-09-03 VOO core buy, `filled`. **Nothing in limbo.**
- **§2 IN BAND, NO REBALANCE DUE OR POSSIBLE.** 69.07 / 0.00 / 30.93; `core_in_band: true`,
  `rebalance_needed: false`. ⚠ The **$903.01** `rebalance_delta` is **distance to the 70% target,
  NOT a breach.** Floor breaks at VOO **562.5075**, ceiling **908.6655** — re-solved from the raw
  99.046311231 shares and fixed $30,000, **unmoved because neither input moved**; that is
  **−16.83%** and **+34.35%** from the pre-market print.
- ⚠ **CORE −4.30% UNREALIZED (−$3,010.02 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts
  core; §2 says core is not sold on news. **DO NOT SELL CORE.** It narrowed from −4.3708% at the
  07:01 seat — an index move, not a position event.
- **Week rollover re-derived by importing `common.py`, not inherited:** `week_anchor()` →
  **2026-11-30** = inherited `week_of`. **No reset.** §6 cap **0 of 3 spent — not a reason to spend
  it.**
- **LOSS STREAK 0, STRUCTURALLY:** nothing has ever closed in this account (one fill ever, still
  open), so no close can have been a loss. **Breaker INACTIVE, no alert owed or posted.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed).
  `alerts.md` Open **(none)**.
- ⚠ **NOVEMBER PAYROLLS PRINTED 08:30 ET, SIX MINUTES BEFORE THIS SEAT, AND NO QUERY WAS SPENT
  ON THE NUMBER** — routine 2 may not originate an intent and none existed to revalidate, so the
  query could only have confirmed something unusable (carry-forward 10). ⚠ The pre-market VOO
  print **676.35, −0.4533% from the official close**, is this system's first mark that
  **postdates the release** — an observation, not a thesis.
- ⚠ **`lastday_price` 679.48 vs official 679.43 (+$0.050) IS THE SAME OBSERVATION THE 07:01 SEAT
  RECORDED, RE-READ IN THE SAME SESSION — NOT AN EIGHTH DATA POINT.** The endpoint-gap series
  stands at **seven**: −0.02, −0.25, −0.31, −0.475, +0.025, +0.280, +0.050. ⚠⚠ **Do not increment a
  series by re-reading an unchanged field.**

## What this run did

Step 0 selftest 5/5; read all memory files; `clock`/`sleeves`/`positions`/`orders` pulled; week
rollover re-derived; **market closed → Steps 3–7 all no-op**; this rewrite + commit. **Zero orders,
zero `move` calls, zero queries, zero alerts.** ⚠ **`positions.md`, `trade_log.md`,
`research_log.md` and `alerts.md` are deliberately +0 B** — no order reached a terminal state, no
position exists to stamp, **no BUY intent existed to log a skip against**, and no incident
occurred. ⚠ **`plan_today.md` was left UNTOUCHED**: routine 1 owns it, routine 3 may still read
it, and this seat consumed nothing from it.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT, NOW DEMONSTRATED ON ITS EXPENSIVE LEG: ALL FOUR ROUTINES
   FIRE ~59 MIN EARLY. NO SEAT MAY SELF-SERVICE IT.** Offset is **exactly the EDT→EST delta**:
   r1 08:00→07:01, **r2 09:35→08:36 (TODAY, OBSERVED, 53m59s PRE-BELL)**, r3 12:30→11:41,
   r4 16:15→15:17. **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.**
   ⚠⚠ **Routine 2 is the only run that opens positions, and it now has a MEASURED closed-market
   skip on the record — the system is STRUCTURALLY INCAPABLE OF BUYING, no longer as a prediction
   but as an observation.** ⚠ Per `control.md` a manual "Run now" is indistinguishable from a
   scheduled run, so **no single timestamp is diagnosable**; the evidence is the pattern across four
   routines over ~20 sessions. ⚠ **No ClickUp alert key covers this** — the four keys are
   `push-failure`, `guard-violation`, `selftest-abort`, `circuit-breaker` — which is why
   `alerts.md` Open reads **(none)** while this has gone unactioned for ~8 sessions. **A fifth key,
   or a schedule-sanity check in `selftest.py`, would make it loud.**
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; THE DEFECT IS BIDIRECTIONAL.** Its
   only market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat
   falls through into Step 2's "get today's official close." **Partial-vs-settled gaps: +2.135 /
   +2.430 / +2.170 / +0.10 / +1.670 / −0.570.** A mark too **high** → §5.4 sells a position that
   never fell 10%; too **low** → **§5.4 never fires on one that did**, the worse failure. **Fix:
   stamp only when `is_open: false` AND both `clock` dates carry today; make `is_open: true` an
   explicit abort-Step-2 branch**, as routine 2 already has. ⚠ **Routine 2's version of that guard
   is what produced today's correct skip — the pattern works; routine 4 just lacks it.**
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, EIGHTEENTH ASK, NONE ACTIONED.** `research_log.md` **543
   KB** is the largest and fastest-growing file; `weekly_review.md` **442 KB** has never been
   archived; `positions.md` **400 KB** holds **ZERO positions**; `journal.md` **243 KB** keeps
   compounding. **The ask is a cap enforced in code, not more agent diligence** — the rejected
   theses are this system's most valuable output, which is exactly why **an agent must not trim its
   own log. Human's call.** (`state.md` is the one file an agent may compact.)
   ⚠⚠ **MEASURED AFTER EVERY DRAFT, PER CARRY-FORWARD 5. FIVE DRAFTS. THE RESULT IS A NET
   INCREASE, AND IT IS STATED AS ONE.** Every content cut was offset by the note describing the
   cut; drafts measured flat, LARGER, flat, LARGER. Three "reduction" claims were drafted and
   deleted as false. **Figures are in this run's output, not here — a precise self-reference is a
   fixed point.** ⚠⚠ **THIS IS THE STRONGEST EVIDENCE YET FOR THE 11-27 ASK: a seat with NOTHING
   ELSE TO DO, measuring after every single draft, still could not shrink this file. The ask is a
   cap enforced in code because agent diligence demonstrably does not deliver one.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FOUR MEASURED DEFECTS. OPEN ESCALATION,
   ELEVENTH REVIEW. NO SEAT MAY LOWER A BAR.** ⚠ **Untouched today — this seat spent ZERO `move`
   calls, so it adds no evidence and claims none.** Full measurements are in `weekly_review.md` and
   `journal.md`; the claims are:
   - **(a) No benchmark leg.** §4 says *"moved >4% … **on this news**"*; the filter measures
     nothing relative. **Candidate fix: candidate's move MINUS VOO's over the identical window** —
     it still rejected every name flagged 12-02 through 12-04, so it **discriminates, not loosens.**
   - **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines (AEO −7.85%, UNF
     −7.13%) read `true`; *"you are late"* presupposes the move went **with** the thesis. ⚠ It
     **tightens** the filter, so noticing it lowered no bar.
   - **(c) An M&A spread is indistinguishable from a news move** (COHR, LITE on Marvell/Lumentum).
     **A deal spread widens; a stale news move decays** — a possible discriminator, offered as
     evidence, not as a change.
   - ⚠⚠ **(d) THE COMPLEMENT — A CLEAN PASS IN FRONT OF AN UNSOURCED CANDIDATE.** On 12-04 DOW
     and WLK read `priced_in: false` while being the day's only dead-on-arrival candidates (no
     source names them at all). **Ten reviews argued this filter from its false positives; this is
     the other case, and the one that tests the agent rather than the code. The filter cannot tell
     you a candidate is unsourced.**
   - ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.**
     A `priced_in` flip can be **the anchor moving** — check the left edge first. `--sessions 5`
     spans **six closes / five intervals**.
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this (10-20, 10-28, 11-11,
   11-12, 12-02 ×2, 12-03, **and 12-04's re-read `lastday_price`, which was nearly logged as an
   eighth gap observation when it is the same one**). ⚠ **A number that lands close is
   indistinguishable from one that is correct**, and **a precise self-reference is a fixed point** —
   put a byte count outside the file it describes.
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED (no position has ever carried one); THE
   FIRST-STAMP BASIS RULE IS SEVEN TIMES SUPPORTED BY MEASUREMENT.** Official `bars --adjustment
   all` closes only, **one basis, one call; re-pull the window and take the max from that pull.**
   **Never** `current_price`, **never** `lastday_price`, **never** a bar pulled while
   `is_open: true`. **Record the basis with the mark.**
   - **Endpoint gaps, seven:** −0.02, −0.25, −0.31, −0.475, +0.025, +0.280, +0.050. ⚠⚠ **NOT
     constant, NOT converging, NOT single-signed** — three properties ruled out by measurement.
   - ⚠ **The close is the stable field**; `v`/`n` get revised, so bar revision is not universal.
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag. **Gate on `clock`,
     never on bar shape**; a volume heuristic has been shown to invert.
   - ⚠ **The 09-28 VOO ex-dividend silently multiplied every prior close by 0.997432, unannounced.**
     `positions.md`'s header carries the full derivation and the §5.4 phantom-drawdown consequence.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06. Not recoverable.** Carried so the count is never quietly
   reconciled into looking complete. ⚠ **Today is a Friday — routine 5 is due**, and it fires after
   this seat.
8. **THE FUNNEL: 340 theses, 0 accepted, 66 research dates**, span 2026-09-01 → 2026-12-04 —
   **counted from the files at the 07:01 seat; NOT re-counted here and NOT incremented, because
   this seat wrote no thesis.** ⚠⚠ **Never increment by arithmetic — re-count**; a 12-01 draft did
   and was wrong. MU (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis; AMD
   (`T-2026-12-03-01`) is the closest since, dead on §4 by +7.97pp over the index.
   ⚠⚠ **TREAT THIS STATISTIC AS UNINFORMATIVE UNTIL ROUTINE 2 FIRES INSIDE MARKET HOURS ONCE.** A
   disciplined filter and a broken execution path (carry-forward 1) produce an **identical log**,
   and **today is the cleanest demonstration yet: routine 2 ran, and could not have bought
   anything whatever the research said.**
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES; THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
   This seat appended nothing there.
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Four consecutive sessions in which a source, not
    this agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two drills;
    12-04's LYB drill, which returned *"no other publicly traded beneficiaries named"* **after** the
    seat already had DOW and WESTLAKE in mind). **"Obvious" is indistinguishable from "invented"
    once written down.** ⚠ **A named share-price reaction is not a named mechanism.**
11. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** —
    a 12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` every time. **Four signals that look like a lost push;
    none is one. The only correct check is the CONTENT on `main`.**
