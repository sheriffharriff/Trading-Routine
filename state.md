# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** The byte count
is reported in this run's output and commit message, **never inside this file** — a precise
self-reference is a fixed point (carry-forward 6). The 11-27 review asked for a **cap enforced in
code** — **unactioned for seventeen runs.** A value needing a paragraph belongs in `journal.md`.

```
last_run: 2026-12-04 07:01 ET 1-premarket-research — selftest 5/5, pre-market (not a holiday: both clock dates carry today); six sweeps + one drill, six theses written and ALL SIX REJECTED; ZERO satellite positions so §5 had no operand; core 69.05% in band, no rebalance; plan_today dated 2026-12-04 with NO intents of any kind.
prior_run: 2026-12-03 16:15 ET 4-market-close-journal — held to the bell, every figure from one 16:15:06 post-settlement pull; equity 97295.04 official close, core 69.166% in band; zero orders, zero alerts; ClickUp 86bd8g9c6.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.0532
satellite_pct: 0.0
cash_pct: 30.9468
open_thesis_ids: none
```

⚠ Sleeves are on the **07:01 PRE-MARKET basis** (VOO **675.85**, equity **$96,940.45**) — what
`sleeves` returned live here. On the **official 2026-12-03 close** (VOO **679.43**, equity
**$97,295.04**) they read **69.1659 / 0.00 / 30.8341**. **$354.59 apart on the same holding;
neither is wrong**, and **only 679.43 is eligible for a §5.4 stamp.**

---

## Where things stand (2026-12-04 pre-market seat)

- ✅ **PRE-MARKET, NOT A HOLIDAY — READ THE DATES, NOT THE BOOLEAN.** `clock` 07:01:37:
  `is_open: false` but **both** `next_open` and `next_close` carry **2026-12-04**, `next_close`
  16:00 = a full session. `false` has three meanings; `true` has one.
- ⚠ **FIRED 07:01 FOR AN 08:00 SLOT (~59 min early) — the standing fault. Benign here**; **not
  benign for routine 2.** See carry-forward 1.
- **ZERO OPEN SATELLITE POSITIONS — STEP 4 HAD NO OPERAND.** `grep -ci 'status: *open'` on
  `positions.md` → **0**. Broker returns one row, VOO 99.046311231 @ 706.74, the §2 core, §5-exempt
  by design. **Ledger and broker agree.** §5.1–§5.4 are **ABSENT, NOT PASSING** — no entry price, no
  `highest_close`, no deadline, no invalidation string exists. **No `perplexity` call was owed on
  §5.1**, which needs an invalidation condition to test against. ⚠⚠ **NO BACKFILL IS OWED FOR
  2026-12-03** — that seat stamped nothing and owed nothing.
- ✅ **ONE ORDER IN THE ACCOUNT'S ENTIRE HISTORY, CONFIRMED BY DIRECT PULL AT THIS SEAT:**
  `orders --status all` → a single row, the 2026-09-03 VOO core buy, `filled`. **Nothing in limbo.**
- ✅ **OFFICIAL CLOSES, ONE PULL, `--adjustment all`:** 12-03 **679.43** (v 43,763, n 1,764) · 12-02
  **679.145** · 12-01 **679.58** · 11-30 **672.82** · 11-27 **670.00** · 11-25 **658.735**.
- **§2 IN BAND, NO REBALANCE QUEUED.** 69.05 / 0.00 / 30.95; `core_in_band: true`. The **$917.87**
  `rebalance_delta` is **distance to the 70% target, NOT a breach.** Floor breaks at VOO
  **562.5074**, ceiling **908.6658** — re-solved from the raw 99.046311231 shares and fixed
  $30,000, **unmoved because neither input moved.**
- ⚠ **CORE −4.3708% UNREALIZED (−$3,059.54 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts
  core; §2 says core is not sold on news. **DO NOT SELL CORE.** It **narrowed** from −4.83% at
  yesterday's pre-market read — an index move, not a position event.
- **Week rollover re-derived by importing `common.py`, not inherited:** `week_anchor()` →
  **2026-11-30** = inherited `week_of`. **No reset.** Day 5 (Friday); §6 cap **0 of 3 spent — not a
  reason to spend it.** ⚠ Re-derived here even though routine 5 runs today, because the rollover
  must not depend on the Friday run having happened.
- **LOSS STREAK 0, STRUCTURALLY:** nothing has ever closed in this account (one fill ever, still
  open), so no close can have been a loss. **Breaker INACTIVE, no alert owed or posted.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed).
  `alerts.md` Open **(none)**. **Every structural gate was open; the candidates did the rejecting.**
- **VOO's own §4 benchmark leg: +3.1416%** (11-25 658.735 → 12-03 679.43), `priced_in: false`. The
  11-20 trough and the 11-24 close have both now rolled out of the window. **Evidence, never the
  test.**
- ⚠⚠ **NOVEMBER PAYROLLS PRINT 08:30 ET — AFTER THIS SEAT RAN.** Consensus **+90k / 4.1%**; Oct
  **+165k**. **This seat does not know the number.** Routine 2: expect a wider opening gap and
  **re-read `sleeves`** before saying anything about the band. **Not** grounds to originate an
  intent.

## What this run did

Step 0 selftest 5/5; read all memory files; ledger reconciled; **Step 4 no operand**; six sweeps,
one drill, ten `move` calls, one `bars` call; **six theses written, ALL SIX REJECTED**;
`research_log.md` + `plan_today.md` + this rewrite + commit.

⚠ **`positions.md`, `trade_log.md` and `alerts.md` are deliberately +0 B.** No order reached a
terminal state, no position exists to stamp, no incident occurred. **A routine with no accepted
thesis owes the ledger no position block**, and appending "nothing to do" to a file that already
says so 100-odd times is the exact failure the retention ask names.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT.** Offset is **exactly the EDT→EST delta**: r1 08:00→07:01 (again today),
   r2 09:35→08:36, r3 12:30→11:41, r4 16:15→15:17. **Fix: anchor the schedule to
   `America/New_York`, not a fixed UTC instant.** ⚠⚠ **r2 is the expensive leg — the only run that
   opens positions, firing ~54 min pre-bell where §7 bars every order, so the system is currently
   STRUCTURALLY INCAPABLE OF BUYING.** Per `control.md` a manual "Run now" is indistinguishable
   from a scheduled run, so **no single timestamp is diagnosable**; the evidence is the pattern
   across four routines over ~20 sessions.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; THE DEFECT IS MEASURED AS
   BIDIRECTIONAL.** Its only market-state branch is the holiday one keyed on `is_open: false`, so a
   mid-session seat falls through into Step 2's "get today's official close." **Partial-vs-settled
   gaps: +2.135 / +2.430 / +2.170 / +0.10 / +1.670 / −0.570.** A mark too **high** → §5.4 sells a
   position that never fell 10%; too **low** → **§5.4 never fires on one that did**, the worse
   failure. Either way the fresh date hides it from the midday backfill check. **Fix: stamp only
   when `is_open: false` AND both `clock` dates carry today; make `is_open: true` an explicit
   abort-Step-2 branch**, as routine 2 already has.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, SEVENTEENTH ASK, NONE ACTIONED.** `research_log.md` is the
   largest and fastest-growing file, `weekly_review.md` has never been archived, `positions.md`
   holds **ZERO positions**, `journal.md` keeps compounding. **The ask is a cap enforced in code,
   not more agent diligence** — the rejected theses are this system's most valuable output, which is
   exactly why **an agent must not trim its own log. Human's call.** (`state.md` is the one file an
   agent may compact.) ⚠⚠ **MEASURED AFTER WRITING, PER CARRY-FORWARD 6: this seat's draft came out
   LARGER than the file it inherited; a "compacted" claim was drafted and deleted as FALSE. Two
   trimming passes cut it, and it is STILL slightly larger than inherited — stated as a net
   INCREASE, not a reduction.** Figures are in this run's output, outside the file they describe.
   ⚠ **Measuring caught it; intending to be brief did not** — the 12-03 r2 failure exactly.
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FOUR MEASURED DEFECTS. OPEN ESCALATION,
   ELEVENTH REVIEW. NO SEAT MAY LOWER A BAR.**
   - **(a) No benchmark leg.** §4 says *"moved >4% … **on this news**"*; the filter measures nothing
     relative. **Candidate fix: candidate's move MINUS VOO's over the identical window** — it still
     rejects every name flagged 12-02, 12-03 and today, so it **discriminates, not loosens.**
   - **(b) Direction-agnostic** — `alpaca.py:177`: `abs(move) > PRICED_IN_MOVE_PCT`. AEO (−7.85%)
     and UNF (−7.13%) read `true` on **declines**; *"you are late"* presupposes the move went
     **with** the thesis. ⚠ It **tightens** the filter, so noticing it lowered no bar.
   - **(c) An M&A spread is indistinguishable from a news move.** ⚠ **Measured WIDENING today:
     COHR +32.79% → +37.73%, LITE +20.55% → +28.89%** (Marvell/Lumentum). **A deal spread widens; a
     stale news move decays** — a possible discriminator, offered as evidence, not as a change.
   - ⚠⚠ **(NEW, 12-04) THE COMPLEMENT — A CLEAN PASS IN FRONT OF AN UNSOURCED CANDIDATE.** DOW
     **−0.07%** and WLK **−2.49%** read `priced_in: false` while being the day's only
     dead-on-arrival candidates (no source names them at all). **Ten reviews argued this filter
     from its false positives; this is the other case, and the one that tests the agent rather than
     the code. The filter cannot tell you a candidate is unsourced.**
   - ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.**
     A `priced_in` flip can be **the anchor moving** — check the left edge first. `--sessions 5`
     spans **six closes / five intervals**.
5. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED (no position has ever carried one); THE FIRST-STAMP
   BASIS RULE IS SEVEN TIMES SUPPORTED BY MEASUREMENT.** Official `bars --adjustment all` closes
   only, **one basis, one call; re-pull the window and take the max from that pull.** **Never**
   `current_price`, **never** `lastday_price`, **never** a bar pulled while `is_open: true`.
   Record the basis with the mark.
   - **Endpoint gaps, seven:** −0.02, −0.25, −0.31, −0.475, +0.025, +0.280, **+0.050 today**
     (`lastday_price` 679.48 vs official 679.43). ⚠⚠ **NOT constant, NOT converging, NOT
     single-signed** — ruled out by measurement.
   - ⚠ **Bar revision is NOT universal.** 12-03 came back identical on all three fields; 12-02 is
     identical on a fourth pull; 12-01 was revised on `v`/`n` with `c` unchanged. **The close is
     the stable field.**
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag. **Gate on `clock`,
     never on bar shape**; a volume heuristic has been shown to invert.
   - ⚠ The 09-28 VOO ex-dividend silently multiplied every prior close by **0.997432**, unannounced.
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this (10-20, 10-28, 11-11,
   11-12, 12-02 ×2, 12-03). ⚠ **A number that lands close is indistinguishable from one that is
   correct**, and **a precise self-reference is a fixed point** — put a byte count outside the file
   it describes.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06.** **Not recoverable.** Carried so the count is never
   quietly reconciled into looking complete. ⚠ **Today is a Friday — routine 5 is due.**
8. **THE FUNNEL: 340 theses, 0 accepted, 66 research dates**, span 2026-09-01 → 2026-12-04 —
   **re-counted from the files at this seat**, not incremented (live `research_log.md` **124** +
   `archive/research_log/2026-09.md` **87** + `2026-10.md` **129**; `grep -ciE 'verdict: *accept'`
   → **0** in all three). ⚠⚠ **Never increment by arithmetic — re-count**; a 12-01 draft did and
   was wrong. MU (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis; AMD
   (`T-2026-12-03-01`) is the closest since, dead on §4 by +7.97pp over the index.
   ⚠⚠ **TREAT THIS STATISTIC AS UNINFORMATIVE UNTIL ROUTINE 2 FIRES INSIDE MARKET HOURS ONCE.**
   A disciplined filter and a broken execution path (carry-forward 1) produce an **identical log.**
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES; THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
   This seat appended nothing there.
10. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** — a
    12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` every time. **Four signals that look like a lost push;
    none is one. The only correct check is the CONTENT on `main`.**
11. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM — FOURTH CONSECUTIVE SESSION IN WHICH A SOURCE, NOT
    THIS AGENT'S DISCIPLINE, STOPPED A MANUFACTURED THESIS.** 12-02's robot-drill named the exact
    ROK/TER/SYM substitution the seat was reaching for; 12-03's two drills came back saying no
    supplier is named anywhere; **today's LYB drill returned "no other publicly traded
    beneficiaries named, no quantified benefit reported" — after this seat already had DOW and
    WESTLAKE in mind.** **"Obvious" is indistinguishable from "invented" once written down.**
    ⚠⚠ **Sweep 4 also disqualified its OWN near-match unprompted**, stating the named optical
    names' benefit *"would be an inference, not a reported fact."* **A named share-price reaction
    is not a named mechanism.**
12. ⚠ **(NEW) SWEEP 6 — THE MONEY-FLOWS-IN INVERSION — IS RETAINED DESPITE RETURNING NOTHING
    USABLE.** Asking for US-listed companies above the §3 floor named as the *recipient* of new
    revenue is the only sweep that constrains the **direction** of cash flow, rule (viii)'s most
    common arrival shape. ⚠ **Its output needs part 1 applied FIRST: a recipient of a first-order
    award is Company A, not Company B** — AVAV arrived through it and died on exactly that.
    **One session is not a verdict on the sweep.**
