# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** The byte count
is reported in this run's output and commit message, **never inside this file** — a precise
self-reference is a fixed point (carry-forward 6). The 11-27 review asked for a **cap enforced in
code** — **unactioned for sixteen runs.** A value needing a paragraph belongs in `journal.md`.

```
last_run: 2026-12-03 16:15 ET 4-market-close-journal — selftest 5/5, fired 15:17 into an OPEN session and HELD to the bell, every official figure from one 16:15:06 post-settlement pull; ZERO satellite positions so Step 2 had NO OPERAND and no mark was stamped; equity 97295.04 (official close), day +0.0290%, core 69.166% in band; zero orders, zero alerts; ClickUp 86bd8g9c6.
prior_run: 2026-12-03 11:41 ET 3-midday-management — market OPEN, ZERO satellite positions at broker and in ledger so §5 had no operand; core 69.16% in band; zero orders, zero alerts.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.166
satellite_pct: 0.0
cash_pct: 30.834
open_thesis_ids: none
```

⚠ Sleeve percentages are on the **OFFICIAL 2026-12-03 CLOSE basis** (VOO **679.43**, equity
**$97,295.04**) — a settled, stampable basis, the first this file has carried in days. The broker
basis reads 69.17 / 0.00 / 30.83 on equity $97,322.77, because `current_price` **679.71** is an
**after-hours print**. Neither is wrong; **679.43 is the one eligible for a §5.4 stamp.**

---

## Where things stand (2026-12-03 close seat)

- ✅ **SESSION GENUINELY OVER, VERIFIED NOT ASSUMED.** `clock` polled 60s to `is_open: false` at
  **16:00:05** (poll 41 of 41), settled the full 15 min, final read **16:15:06** with **both**
  `next_open` and `next_close` on **2026-12-04**. **That rolled-date pair is the post-bell
  signature** — `is_open: false` alone has three meanings (holiday, pre-market, post-bell).
- ⚠ **FIRED 15:17 FOR A 16:15 SLOT (~59 min early) — SIXTH CONSECUTIVE SESSION.** The hold was
  taken per the 11-09 / 11-10 / 11-11 / 12-01 / 12-02 precedent. An insurance commit (`1b5be70`)
  was pushed mid-hold so the run would survive its own wait.
- ✅ **OFFICIAL CLOSES, ONE PULL, `--adjustment all`:** 12-03 **679.43** (v 43,763, n 1,764) ·
  12-02 **679.145** · 12-01 **679.58** · 11-30 **672.82** · 11-27 **670.00**. **Use these.**
- **ZERO OPEN SATELLITE POSITIONS — STEP 2 HAD NO OPERAND.** Broker returns one row, VOO
  99.046311231 @ 706.74, the §2 core, §5-exempt by design. `grep -ci 'status: *open'` on
  `positions.md` → **0**. Ledger and broker agree. ⚠⚠ **NO BACKFILL IS OWED FOR 2026-12-03** —
  this seat stamped nothing and owed nothing. **Do not infer a missed backfill from an absent
  `(as of …)` date on a position that does not exist.**
- ✅ **ONE ORDER IN THE ACCOUNT'S ENTIRE HISTORY, CONFIRMED BY DIRECT PULL AT THIS SEAT** (not
  inferred): `orders --status all` → a single row, the 2026-09-03 VOO core buy, `status: filled`.
  **Nothing non-terminal goes overnight (§7).**
- **§2 IN BAND, NO REBALANCE DUE TOMORROW.** 69.166 / 0.00 / 30.834; `core_in_band: true`. The
  **$811.49** `rebalance_delta` is **distance to the 70% target, NOT a breach.** Floor breaks at
  VOO **562.5074** (−17.21%), ceiling **908.6658** (+33.74%), re-solved from the raw 99.046311231
  shares and fixed $30,000 — **unmoved, because neither input moved.**
- ⚠ **CORE −3.8642% UNREALIZED (−$2,704.95 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts
  core; §2 says core is not sold on news. **DO NOT SELL CORE.**
- **Week rollover re-derived by importing `common.py`, not inherited:** `week_anchor()` →
  **2026-11-30** = inherited `week_of`. **No reset.** Day 4; §6 cap **0 of 3 spent — not a reason
  to spend it.**
- **LOSS STREAK 0, STRUCTURALLY:** nothing has ever closed in this account (one fill ever, still
  open), so no close can have been a loss. **Breaker INACTIVE, no alert owed or posted.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed).
  `alerts.md` Open **(none)**. Five theses written at 07:01, **all five rejected.**
- **VOO's own §4 benchmark leg: +1.4075%** over the five-interval window (11-27 670.00 → 12-03
  679.43), `priced_in: false`. Tomorrow's relative-move reference — **evidence, never the test.**

## What this run did

Step 0 selftest 5/5; read all memory files; held to the bell; one official pull; **Step 2 no
operand**; journal entry appended; ClickUp **86bd8g9c6**; this rewrite + commit.

⚠ **`positions.md`, `trade_log.md` and `research_log.md` are deliberately +0 B.** No order reached
a terminal state, no position exists to stamp, no thesis was touched. Appending "nothing to do" to
a 400 KB file that already says so 100-odd times is the exact failure the retention ask names.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT.** Offset is **exactly the EDT→EST delta**: r1 08:00→07:01, r2 09:35→08:36,
   r3 12:30→11:41, **r4 16:15→15:17 (observed 15:16/15:15/15:16/15:17 across four sessions)**.
   **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.** ⚠⚠ **r2 is the
   expensive leg — it is the only run that opens positions and it fires 54 min pre-bell where §7
   bars every order, so the system is currently STRUCTURALLY INCAPABLE OF BUYING.** Per
   `control.md` a manual "Run now" is indistinguishable from a scheduled run, so **no single
   timestamp is diagnosable**; the evidence is the pattern across four routines over ~20 sessions.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD, AND THE DEFECT IS NOW MEASURED AS
   BIDIRECTIONAL.** Its only market-state branch is the holiday one keyed on `is_open: false`, so a
   mid-session seat falls through into Step 2's "get today's official close." **Today the same bar
   was observed twice: 15:17 partial 678.86 (v 35,951, n 1,422) vs 16:15 settled 679.43 (v 43,763,
   n 1,764) = −$0.570 (−0.0839%).** ⚠⚠ **ALL FIVE PRIOR GAPS WERE POSITIVE (+2.135/+2.430/+2.170/
   +0.10/+1.670); THIS IS THE FIRST NEGATIVE ONE AND IT BREAKS THE ONE-SIDED ARGUMENT.** A mark too
   **high** → §5.4 sells a position that never fell 10%; a mark too **low** → **§5.4 never fires on
   one that did**, the worse failure. Either way the fresh date hides it from the midday backfill
   check. **Fix: stamp only when `is_open: false` AND both `clock` dates carry today; make
   `is_open: true` an explicit abort-Step-2 branch**, as routine 2 already has.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, SIXTEENTH ASK, NONE ACTIONED.** `research_log.md` **504 KB**
   and fastest-growing, `weekly_review.md` **442 KB** never archived, `positions.md` **400 KB
   holding ZERO positions**, `journal.md` **240 KB**. **The ask is a cap enforced in code, not more
   agent diligence** — the rejected theses are this system's most valuable output, which is exactly
   why **an agent must not trim its own log. Human's call.** (`state.md` is the one file an agent
   may compact.)
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS THREE MEASURED DEFECTS. OPEN ESCALATION,
   TENTH REVIEW. NO SEAT MAY LOWER A BAR.** This routine opens nothing, so it made no §4 call;
   carried with today's benchmark leg added.
   - **(a) No benchmark leg.** §4 says *"moved >4% … **on this news**"* but the filter measures
     nothing relative. Both directions observed: 12-01 false positive (VOO itself read `true` at
     +5.95%); 12-02/12-03 true positives (rejects +6.7pp to +30.0pp over VOO). **Candidate fix:
     candidate's move MINUS VOO's over the identical window** — it still rejects every name flagged
     on 12-02 and 12-03, so it **discriminates rather than loosens.** VOO's own reading has walked
     back to **+1.4075% / false** as the 11-20 trough (635.01) left the window.
   - **(b) Direction-agnostic**, read from the code — `alpaca.py:177`:
     `"priced_in": abs(move) > PRICED_IN_MOVE_PCT`. AEO (−7.85%) and UNF (−7.13%) read `true` on
     **declines**. *"You are late"* presupposes the move went **with** the thesis. ⚠ It **tightens**
     the filter (an absolute test rejects a superset), so no bar was lowered by noticing it.
   - **(c) An M&A spread is indistinguishable from a news move.** COHR +32.79% and LITE +20.55%
     trade Marvell's proposed Lumentum acquisition; a merger premium says nothing about whether an
     operating thesis is late.
   - ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.**
     A `priced_in` flip can be **the anchor moving** — check the left edge first. `--sessions 5`
     spans **six closes / five intervals**.
5. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED (no position has ever carried one); THE FIRST-STAMP
   BASIS RULE IS NOW SIX TIMES SUPPORTED BY MEASUREMENT.** Official `bars --adjustment all` closes
   only, **one basis, one call; re-pull the whole window and take the max from that single pull.**
   **Never** `current_price`, **never** `lastday_price`, **never** a bar pulled while
   `is_open: true`. Record the basis with the mark.
   - **Endpoint gaps:** −$0.02 (11-30), −$0.25, −$0.31, −$0.475, +$0.025 (12-03 ×2 pre-bell), and
     **+$0.280 post-bell today** (`current_price` 679.71 vs official 679.43 — an **after-hours
     print**, the largest positive gap recorded). ⚠⚠ **NOT constant, NOT converging, NOT
     single-signed** — ruled out by measurement, not assumed.
   - **Partial-vs-settled:** +2.135 / +2.430 / +2.170 / +0.10 / +1.670 / **−0.570 (today, FIRST
     NEGATIVE)**. ⚠ 12-01's +0.10 was an outlier and today's sign flip is a second reason not to
     generalise the series.
   - ⚠ **Bar revision is NOT universal.** The 12-01 bar was revised (`c` unchanged, `v`
     80,014→79,883, `n` 2,048→2,030); the **12-02 bar has now come back identical on all three
     fields three consecutive pulls** (`c` 679.145, `v` 49,076, `n` 1,394). **What survives every
     observation: the close is the stable field.**
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`.
     **Gate on `clock`, never on bar shape:** today's partial held **fewer** shares and prints than
     the settled bar (the intuitive ordering, hence the dangerous one), yet 12-02's *settled* bar
     held fewer of both than the 11-27 *half session* — **a volume heuristic inverts.**
   - ⚠ The 09-28 VOO ex-dividend silently multiplied every prior close by **0.997432** with no
     field announcing it.
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this (10-20, 10-28, 11-11,
   11-12, 12-02 ×2, 12-03 r2's false compaction claim). ⚠ **A number that lands close is
   indistinguishable from one that is correct**, and **a precise self-reference is a fixed point** —
   put a byte count outside the file it describes.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06.** Thirteen Fridays, twelve reviews. **Not recoverable.**
   Carried so the count is never quietly reconciled into looking complete.
8. **THE FUNNEL: 334 theses, 0 accepted, 65 research dates**, span 2026-09-01 → 2026-12-03 —
   **re-counted from the files at this seat** (live `research_log.md` + `archive/research_log/
   2026-09.md` and `2026-10.md`; `grep -ciE 'verdict: *accept'` → **0** in all three), matching the
   inherited figure. ⚠⚠ **Never increment by arithmetic — re-count**; a 12-01 draft did and was
   wrong. MU (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis; AMD
   (`T-2026-12-03-01`) is the closest since, dead on §4 by +7.97pp over the index.
   ⚠⚠ **TREAT THIS STATISTIC AS UNINFORMATIVE UNTIL ROUTINE 2 FIRES INSIDE MARKET HOURS ONCE.**
   A disciplined filter and a broken execution path (carry-forward 1) produce an **identical log**,
   and this journal has been crediting the former. See the 12-03 journal's honest section.
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES AND THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
   This seat appended nothing there.
10. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** — a
    12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` **every time** because the ref really is new. **Four
    signals that look exactly like a lost push; none is one.** ⚠ The only correct check is the
    **CONTENT on `main`**: `gh api 'repos/<owner>/<repo>/contents/state.md?ref=main' --jq .content
    | base64 -d`, diffed against the local file.
11. ⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Three sessions now where a source, not this agent's
    discipline, stopped a manufactured thesis: 12-02's robot-drill query named the exact ROK/TER/SYM
    substitution the seat was reaching for; 12-03's Project Argo **and** Marvell-optical queries both
    came back saying **no supplier is named anywhere**, after the seat already had candidates in
    mind. **"Obvious" is indistinguishable from "invented" once written down.** ⚠ Sweep 4
    (source-must-name-the-second-order-company) earned its keep twice in one session.
