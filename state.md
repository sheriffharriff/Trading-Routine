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
last_run: 2026-12-04 11:41 ET 3-midday-management — market OPEN and the run was fully capable, but ZERO open satellite positions meant Steps 2-5 had no operand: no backfill, no §5 evaluation, no exit, no order.
prior_run: 2026-12-04 08:36 ET 2-market-open-execution — skipped on a closed market (fired 53m59s pre-bell), zero orders; the empty plan made the skip free.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.9548
satellite_pct: 0.0
cash_pct: 31.0452
open_thesis_ids: none
```

⚠ Sleeves are on a **LIVE INTRADAY basis** (VOO **672.75**, equity **$96,633.41**, `is_open: true`)
— the first time this field has been stamped mid-session. On the **official 2026-12-03 close**
(679.43) they read **69.1659 / 0.00 / 30.8341**. **Neither is wrong; only 679.43 would be eligible
for a §5.4 mark**, and no position exists to carry one.

---

## Where things stand (2026-12-04, post-routine-3 seat)

- ⚠⚠ **NOTHING TO MANAGE, AND THAT IS THE WHOLE RUN.** `grep -ci 'status: *open'` on
  `positions.md` → **0**. Broker returns **one** row: VOO 99.046311231 @ 706.74 avg entry, the §2
  core, **§5-exempt by design and removed from the working list per Step 3.** **Ledger and broker
  agree.** §5.1–§5.4 are **ABSENT, NOT PASSING** — no entry price, no `highest_close`, no deadline
  and no invalidation string exists anywhere to evaluate.
- ⚠⚠ **STEP 2 FOUND NO STALE HIGH-WATER MARK BECAUSE THERE IS NO MARK.** The 166 `highest_close`
  strings in `positions.md` are header, template and digest prose — **zero are live fields.** The
  silent-failure mode Step 2 exists to catch (a stale mark disabling §5.4 while every check
  passes) **cannot be tested until a first position is stamped.** Zero `bars` calls were spent.
- ✅ **THIS RUN COULD HAVE EXECUTED AN EXIT AND DID NOT NEED TO.** `clock` 11:41:05:
  `is_open: true`, `next_close` 16:00 today. ⚠ **This distinguishes routine 3's leg of the
  schedule fault from routine 2's:** the same ~49-min-early fire lands routine 3 **inside** the
  session and leaves it **fully functional**, where it lands routine 2 **pre-bell and structurally
  unable to buy.** **One fault, two very different consequences — see carry-forward 1.**
- ✅ **ONE ORDER IN THE ACCOUNT'S ENTIRE HISTORY, PULLED AT THIS SEAT:** `orders --status all` →
  a single row, the 2026-09-03 VOO core buy, `filled`. **Nothing non-terminal (§7).** No order was
  submitted here, and this routine is forbidden to open one.
- ⚠ **CORE −4.8094% UNREALIZED (−$3,366.58 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts
  core; §2 says core is not sold on news. **DO NOT SELL CORE.** It **widened** from −4.30% at the
  08:36 seat on a −0.99% intraday index move — computed here, not inherited.
- **§2 IN BAND, AND ROUTINE 3 MAY NOT REBALANCE ANYWAY.** 68.95 / 0.00 / 31.05; `core_in_band:
  true`, `rebalance_needed: false`. ⚠ The **$1,009.98** `rebalance_delta` is **distance to the 70%
  target, NOT a breach.** Floor breaks at VOO **562.5074**, ceiling **908.6658** — re-solved from
  the raw 99.046311231 shares and fixed $30,000, **unmoved because neither input moved**; that is
  **−16.3869%** and **+35.0674%** from the live print. ⚠ **The floor is a fixed VOO price, so a
  falling VOO shrinks that margin** — today it narrowed from −16.9240% (08:36) as VOO fell.
- **Week rollover re-derived by importing `common.py`, not inherited:** `week_anchor()` →
  **2026-11-30** = inherited `week_of`. **No reset.** §6 cap **0 of 3 spent** — and this routine
  **may not spend it.**
- **LOSS STREAK 0, STRUCTURALLY:** nothing has ever closed in this account (one fill ever, still
  open), so no close can have been a loss. **Breaker INACTIVE, no alert owed or posted.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed). No
  dry-run intent was suppressed, because no exit was due. `alerts.md` Open **(none)**.
- ⚠ **`lastday_price` 679.48 vs official 679.43 (+$0.050) IS THE THIRD RE-READ OF ONE
  OBSERVATION, NOT A NEW ONE.** The endpoint-gap series stands at **seven**: −0.02, −0.25, −0.31,
  −0.475, +0.025, +0.280, +0.050. ⚠⚠ **Do not increment a series by re-reading an unchanged
  field** — carry-forward 5 caught this at the 07:01 and 08:36 seats too.

## What this run did

Step 0 selftest 5/5; read all memory files; `clock`/`positions`/`sleeves`/`orders` pulled; week
rollover re-derived; **zero open satellite positions → Steps 2, 3, 4 and 5 all no-op**; this
rewrite + commit. **Zero orders, zero `bars` calls, zero Perplexity queries, zero alerts.**
⚠ `positions.md`, `trade_log.md`, `research_log.md` and `alerts.md` are deliberately **+0 B** — no
position exists to stamp or remove, no order reached a terminal state, no research is this
routine's job, and no incident occurred. ⚠ **`plan_today.md` left UNTOUCHED**: routine 1 owns it
and this seat consumed nothing from it. ⚠⚠ **NO POSITION BLOCK WAS CREATED, AND CREATING ONE
WOULD HAVE BEEN A §7 VIOLATION** — this run is exits-only.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT.** Offset is **exactly the EDT→EST delta**: r1 08:00→07:01, **r2 09:35→08:36
   (12-04, OBSERVED, 53m59s PRE-BELL)**, **r3 12:30→11:41 (12-04, OBSERVED, 49m EARLY BUT
   IN-SESSION AND HARMLESS)**, r4 16:15→15:17. **Fix: anchor the schedule to `America/New_York`,
   not a fixed UTC instant.** ⚠⚠ **Routine 2 is the only run that opens positions, and it has a
   MEASURED closed-market skip on the record — the system is STRUCTURALLY INCAPABLE OF BUYING, as
   an observation, not a prediction.** ⚠ **Today proves the fault is not uniformly benign: the
   identical offset is free on r3 and fatal on r2.** r4's leg is the untested one and it is the
   leg that stamps `highest_close`. ⚠ Per `control.md` a manual "Run now" is indistinguishable
   from a scheduled run, so **no single timestamp is diagnosable**; the evidence is the pattern
   across four routines over ~20 sessions. ⚠ **No ClickUp alert key covers this** — the four keys
   are `push-failure`, `guard-violation`, `selftest-abort`, `circuit-breaker` — which is why
   `alerts.md` Open reads **(none)** while this has gone unactioned for ~9 sessions. **A fifth
   key, or a schedule-sanity check in `selftest.py`, would make it loud.**
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; THE DEFECT IS BIDIRECTIONAL.** Its
   only market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat
   falls through into Step 2's "get today's official close." **Partial-vs-settled gaps: +2.135 /
   +2.430 / +2.170 / +0.10 / +1.670 / −0.570.** A mark too **high** → §5.4 sells a position that
   never fell 10%; too **low** → **§5.4 never fires on one that did**, the worse failure. **Fix:
   stamp only when `is_open: false` AND both `clock` dates carry today; make `is_open: true` an
   explicit abort-Step-2 branch**, as routine 2 already has. ⚠ **Routine 2's version of that guard
   produced 12-04's correct skip — the pattern works; routine 4 just lacks it.**
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, NINETEENTH ASK, NONE ACTIONED.** `research_log.md` **543
   KB** is the largest and fastest-growing file; `weekly_review.md` **442 KB** has never been
   archived; `positions.md` **400 KB** holds **ZERO positions**; `journal.md` **243 KB** keeps
   compounding. **The ask is a cap enforced in code, not more agent diligence** — the rejected
   theses are this system's most valuable output, which is exactly why **an agent must not trim
   its own log. Human's call.** (`state.md` is the one file an agent may compact.) ⚠⚠ **Five
   consecutive seats measured after every draft and still produced a NET INCREASE in this file,
   because every content cut was offset by the note describing it. This seat wrote no such notes.
   The measured delta is in this run's output, not here.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FOUR MEASURED DEFECTS. OPEN ESCALATION,
   ELEVENTH REVIEW. NO SEAT MAY LOWER A BAR.** ⚠ **Untouched today — this seat spent ZERO `move`
   calls, so it adds no evidence and claims none.** Full measurements are in `weekly_review.md`
   and `journal.md`; the claims are:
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
   11-12, 12-02 ×2, 12-03, 12-04 ×2, **and this seat, where the §2 floor margin NARROWED as VOO
   fell after three seats in which it widened — the same line, the opposite direction, computed
   not carried**). ⚠ **A number that lands close is indistinguishable from one that is correct**,
   and **a precise self-reference is a fixed point** — put a byte count outside the file.
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED (no position has ever carried one); THE
   FIRST-STAMP BASIS RULE IS SEVEN TIMES SUPPORTED BY MEASUREMENT.** Official `bars --adjustment
   all` closes only, **one basis, one call; re-pull the window and take the max from that pull.**
   **Never** `current_price`, **never** `lastday_price`, **never** a bar pulled while
   `is_open: true` — ⚠ **this seat ran entirely inside market hours, so every price it touched is
   ineligible, and it stamped nothing.**
   - **Endpoint gaps, seven:** −0.02, −0.25, −0.31, −0.475, +0.025, +0.280, +0.050. ⚠⚠ **NOT
     constant, NOT converging, NOT single-signed** — three properties ruled out by measurement.
   - ⚠ **The close is the stable field**; `v`/`n` get revised, so bar revision is not universal.
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag. **Gate on `clock`,
     never on bar shape**; a volume heuristic has been shown to invert.
   - ⚠ **The 09-28 VOO ex-dividend silently multiplied every prior close by 0.997432, unannounced.**
     `positions.md`'s header carries the full derivation and the §5.4 phantom-drawdown consequence.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06. Not recoverable.** Carried so the count is never quietly
   reconciled into looking complete. ⚠ **Today is a Friday — routine 5 is due**, and it fires
   after this seat.
8. **THE FUNNEL: 340 theses, 0 accepted, 66 research dates**, span 2026-09-01 → 2026-12-04 —
   **counted at the 07:01 seat; NOT re-counted here and NOT incremented, because this seat wrote
   no thesis.** ⚠⚠ **Never increment by arithmetic — re-count**; a 12-01 draft did and was wrong.
   MU (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis; AMD
   (`T-2026-12-03-01`) is the closest since, dead on §4 by +7.97pp over the index.
   ⚠⚠ **TREAT THIS STATISTIC AS UNINFORMATIVE UNTIL ROUTINE 2 FIRES INSIDE MARKET HOURS ONCE.** A
   disciplined filter and a broken execution path (carry-forward 1) produce an **identical log.**
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES; THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
   This seat appended nothing there.
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Four consecutive sessions in which a source, not
    this agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two drills;
    12-04's LYB drill, which returned *"no other publicly traded beneficiaries named"* **after**
    the seat already had DOW and WESTLAKE in mind). **"Obvious" is indistinguishable from
    "invented" once written down.** ⚠ **A named share-price reaction is not a named mechanism.**
    ⚠ This seat spent **zero** queries: §5.1 requires an `invalidation` string to interrogate, and
    **there is none** — a query would have been spent confirming nothing.
11. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** —
    a 12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` every time. **Four signals that look like a lost push;
    none is one. The only correct check is the CONTENT on `main`.**
