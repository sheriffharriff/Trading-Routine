# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** 324 KB on
11-13 → compacted 11-20 → 18,202 B on 12-01 → 12,921 / 14,242 / 11,381 B across the 12-02 seats →
**15,427 B inherited here.** The 11-27 review asked for a **cap enforced in code**, **unactioned
for thirteen runs.** **A value needing a paragraph belongs in `journal.md`.**

```
last_run: 2026-12-03 07:01 ET 1-premarket-research — selftest 5/5 exit 0, fired ~59 min early into pre-market (both clock dates = today, NOT a holiday), full session today; ledger reconciled with ZERO satellite positions so §5 had no operand and no backfill is owed; week_of unchanged, breaker INACTIVE, core 68.95% in band, no rebalance; 5 theses written / 0 accepted / 5 rejected (T-2026-12-03-01…-05), plan_today.md dated 2026-12-03 with NO intents of any kind.
prior_run: 2026-12-02 16:15 ET 4-market-close-journal — selftest 5/5 exit 0, fired ~59 min early into an OPEN session so it HELD for the bell and took every figure from one 16:15:05 pull; zero satellite positions so no mark was stamped and none owed, VOO closed 679.145, equity $97,266.81 official, core in band 69.157%, breaker INACTIVE, zero orders, ClickUp 86bd89ykk.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.950
satellite_pct: 0.0
cash_pct: 31.050
open_thesis_ids: none
```

⚠ `core_pct`/`cash_pct` are on the **07:01 pre-market basis** (VOO `current_price` **672.5887** ×
99.046311231 + $30,000 = **$96,617.43**, matching `sleeves` exactly). On the **official 12-02
close basis** (679.145) the same holding reads **69.157 / 30.843** and equity **$97,266.81** —
**$649.38 apart, neither wrong.** **VOO gapped −0.9654% overnight; that difference is a real move,
not a basis artifact.** See carry-forward 5.

---

## Where things stand (2026-12-03 pre-market — researched, nothing to trade)

- ✅ **PRE-MARKET, NOT A HOLIDAY.** `clock` 07:01:55: `is_open: false`, **both** `next_open`
  (09:30) and `next_close` (16:00) carry **2026-12-03**. ⚠ **Read the DATES, not the boolean** —
  FALSE has three meanings, TRUE has one. Full 6.5-hour session today.
- ✅ **LEDGER RECONCILED, AGREES — NO DISCREPANCY.** `grep -ci 'status: *open'` on `positions.md`
  → **0** (tally: 7 `filled`, 4 `ABSENT`, zero `open`); `highest_close` **exists nowhere as a
  stamped value.** Broker returns **one row**, VOO 99.046311231 @ 706.74 — the §2 core,
  **§5-exempt and untracked there by design.** `orders --status open` → **`[]`**.
- **§5.1–5.4 ABSENT ON ALL FOUR RULES, NOT PASSING** — no entry price, deadline, invalidation
  string or mark. **Step 4 had no operand**; no `perplexity` call was spent or owed on §5.1.
  **Absence is a third state**, distinct from current-and-unchanged and from stale.
  ⚠ **NO BACKFILL IS OWED FOR 12-02** — that seat stamped nothing and said so. **Do not infer one.**
- **§2 IN BAND, NO REBALANCE.** 68.950 / 0.000 / 31.050; `core_in_band: true`,
  `rebalance_needed: false`. ⚠ The **$1,014.77** `rebalance_delta` is **distance to the 70%
  target, NOT a breach.** Re-solved from the raw share count and the fixed $30,000: **65% floor at
  VOO 562.5074, 75% ceiling at 908.6658 — unmoved, because neither input moved** (≈ −16.4% /
  +35.1% from the pre-market print). Full arithmetic in `plan_today.md`.
- ⚠ **CORE −4.832% UNREALIZED (−$3,382.56 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts
  core outright; §2 says core is not sold on news. **DO NOT SELL CORE.** The deepening from
  −3.90% at yesterday's close is **the overnight index gap, not a position event.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-03)` → **2026-11-30** (from
  `common.py`) = inherited `week_of`. **No reset.** Day 4, **§6 cap 0 of 3 spent — not a cost, and
  not a reason to spend it.**
- **LOSS STREAK 0 IS INHERITED AND UNCHALLENGED HERE: nothing has closed in this account's
  history** (one fill ever, the 09-03 VOO core, still open), so no close can have been a loss.
  **Breaker INACTIVE; no §6 trip, no alert owed.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed), Notes
  only the standing "manual Run now" line. `alerts.md` Open **(none)** — **no alert trigger fired.**
- **Research today: 5 theses, 0 accepted, 5 rejected** (`T-2026-12-03-01`…`-05`). **No BUY, SELL
  or REBALANCE intent queued. Every structural gate was open — the candidates did the rejecting.**

## What this run did

Steps 0–7 complete. Read all memory files; `clock`/`positions`/`sleeves`/`orders`; **four sweeps,
three drill queries, twelve `move` calls, one `bars`, one `asset`; ZERO orders.** Step 2 full
session; Step 3 no rollover, breaker inactive, sleeve in band; Step 4 **no operand**; Step 5
research; Step 6 `research_log.md` **+29,583 B**, `plan_today.md` **12,593 → 15,978 B**; Step 7
this rewrite + commit.

⚠ **`positions.md` and `trade_log.md` are deliberately +0 B.** There is no position to stamp a
`sell_rule_status` on, and **appending a "nothing to manage" block to a 400 KB file that already
says so 100-odd times is the exact failure the retention ask names.** **`journal.md` is not this
routine's file and was not touched.**

⚠⚠ **MEASURE AFTER THE WRITE, NEVER FROM INTENT.** Two false size claims were caught this way on
12-02 alone. ⚠ **This file does not state its own byte count: a precise self-reference is a fixed
point, because writing the number changes it.** Use `wc -c`; never trust a size written inside the
file it describes.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT.** The offset is **exactly the EDT→EST delta**; modelling each slot as *set in
   EDT, fired at the same UTC instant under EST* predicts r1 08:00→07:00 (**obs 07:01 today, ~10th
   consecutive confirmation**), r2 09:35→08:35, r3 12:30→11:30 (scatters 11:40–11:48), r4
   16:15→15:15. **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.**
   ⚠⚠ **Benign for r1 and for r4 when it holds. r2 is the expensive leg — it is the only run that
   opens positions, and as scheduled it fires pre-bell where §7 bars it from placing anything.**
   Per `control.md` a manual "Run now" is indistinguishable from a scheduled run, so **no single
   timestamp is diagnosable**; the evidence is the pattern across four routines over ~20 sessions.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD, COST MEASURED.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat reads
   `is_open: true` and **falls through into Step 2's "get today's official close."** **12-02's gap
   was $1.67** (15:16 print 680.815 vs settled 679.145) = a mark **+0.2459% too high with today's
   date.** ⚠ **Too high fails toward SELLING** (§5.4 exits a position that never fell) and **the
   fresh date hides it** from the midday backfill check. **Fix: stamp only when `is_open: false`
   AND both `clock` dates carry today; make `is_open: true` an explicit abort-Step-2 branch.**
   ⚠ **A hold every seat must re-derive is not a guard, and an empty sleeve is not a fix for a
   missing one.** Routine 2 *has* such a branch.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, THIRTEENTH ASK, NONE ACTIONED.** `research_log.md` **504 KB
   and the fastest-growing** (+29.6 KB today), `weekly_review.md` **442 KB, never archived**,
   `positions.md` **400 KB holding ZERO positions**, `journal.md` **230 KB**. **The ask is a cap
   enforced in code, not more agent diligence** — the rejected theses are this system's most
   valuable output, which is exactly why **an agent must not trim its own log. Human's call.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER NOW HAS THREE SEPARATE DEFECTS, ALL MEASURED. OPEN
   ESCALATION, TENTH REVIEW. NO SEAT MAY LOWER A BAR.**
   - **(a) No benchmark leg.** §4 says *"moved >4% … **on this news**"* but the filter measures
     nothing relative. **Both directions observed:** 12-01 false positives (VOO itself read
     `true` at +5.95% off the 11-20 trough while six of seven rejects moved *less* than the
     index); 12-02 and 12-03 true positives (anchor rolled out, VOO **+2.80%/false** today, and
     the rejects ran **+6.7pp to +30.0pp OVER** it). **Candidate fix: candidate's move MINUS VOO's
     over the identical window** — it would still reject every name flagged on 12-02 and 12-03,
     so **it discriminates rather than loosens.**
   - **(b) ⚠ NEW TODAY, READ FROM THE CODE — IT IS DIRECTION-AGNOSTIC.** `alpaca.py:177`:
     `"priced_in": abs(move) > PRICED_IN_MOVE_PCT`. **AEO (−7.85%) and UNF (−7.13%) both read
     `true` on DECLINES.** *"You are late"* presupposes the move went **with** the thesis; a
     decline is the one reading that cannot mean the market already paid for your idea.
     ⚠ **It cost nothing today — both names were already dead independently — and saying otherwise
     would be the superlative-before-computing error.** ⚠ **It TIGHTENS the filter (an absolute
     test rejects a superset), so no bar was lowered and none could be.**
   - **(c) ⚠ NEW TODAY — AN M&A SPREAD IS INDISTINGUISHABLE FROM A NEWS MOVE.** **COHR +32.79%**
     and **LITE +20.55%** are trading Marvell's proposed Lumentum acquisition. A `priced_in: true`
     driven by a merger premium says nothing about whether an operating thesis is late.
   - ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.**
     ⚠ A `priced_in` flip can be **the anchor moving** — check the left edge first.
     ⚠ `--sessions 5` spans **six closes / five intervals**.
5. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED; THE FIRST-STAMP BASIS RULE IS NOW FIVE TIMES
   SUPPORTED BY MEASUREMENT.** Official `bars --adjustment all` closes only, **one basis, one
   call; re-pull the whole window and take the max from that single pull.** **Never**
   `current_price`, **never** `lastday_price`, **never** a bar pulled while `is_open: true`.
   **Record the basis with the mark.**
   - **Endpoint gaps:** **−$0.02** (11-30), **−$0.25** (12-02 pre-market vs official 12-01),
     **−$0.31** (12-01 post-bell `current_price`), **−$0.475** (12-02 post-bell), **+$0.025
     TODAY** (`lastday_price` 679.17 vs official 679.145). ⚠⚠ **TODAY'S IS THE FIRST POSITIVE ONE
     AND THE SMALLEST. The gap is NOT a constant, NOT converging, and NOT single-signed —
     three properties ruled out by measurement rather than assumed.**
   - **Partial-vs-settled:** 2.135 / 2.430 / 2.170 / 0.10 / +1.670 — **12-01's 0.10 was the
     OUTLIER**, and 12-02 vindicated the refusal to generalise from it.
   - ⚠ **BAR REVISION IS NOT UNIVERSAL.** The 12-01 settled bar was revised (`c` unchanged, `v`
     80,014→79,883, `n` 2,048→2,030); **today the 12-02 bar came back IDENTICAL on all three**
     (`c` 679.145, `v` 49,076, `n` 1,394). **What survives both: the close is the stable field.**
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`.
     **Gate Step 2 on `clock`, never on bar shape:** 12-02's *settled* bar held fewer shares and
     prints (49,076 / 1,394) than the 11-27 *half session* (53,677 / 1,486), so a volume heuristic
     would have **flagged the settled bar and cleared the partial — backwards.**
   - ⚠ The 09-28 VOO ex-dividend silently multiplied every prior close by **0.997432** with no
     field announcing it. ⚠ **Today's −0.9654% VOO gap is a REAL overnight move, not a basis
     artifact — do not file it with the gaps above.**
   - ⚠ **`positions.md`/`trade_log.md` are +0 B today by intent, not by omission** (see above).
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this (10-20, 10-28, 11-11,
   11-12, 12-02 ×2). ⚠ **A number that lands close is indistinguishable from one that is correct**,
   and **a precise self-reference is a fixed point** — put a byte count outside the file it describes.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06.** Thirteen Fridays, twelve reviews. **Not recoverable.**
   Carried so the count is never quietly reconciled.
8. **THE FUNNEL: 334 theses, 0 accepted, 65 research dates**, span **2026-09-01 → 2026-12-03** —
   the 12-02 seat counted **329 / 0 / 64** across `research_log.md` **plus**
   `archive/research_log/2026-09.md` and `2026-10.md` (the live file alone understates by ~3×).
   ⚠ **Today's +5 / +1 are the ONLY arithmetic applied, and only because this seat wrote those
   five itself.** ⚠⚠ **Otherwise never increment by arithmetic — re-count from the files;** a
   12-01 draft incremented and was wrong. MU (`T-2026-11-25-01`) remains the only
   four-part-complete sourced thesis this account has produced. ⚠ **`T-2026-12-03-01` (AMD) is the
   closest any candidate has come since** — source-built second-order leg, §3 clear, part 1 in one
   clause — **and it died on §4 priced-in by +7.97pp over the index.**
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES AND THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
10. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** — a
    12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` **every time** because the ref really is new.
    **Four signals that look exactly like a lost push; none is one.** ⚠ **The only correct check
    is the CONTENT on `main`:** `gh api 'repos/<owner>/<repo>/contents/state.md?ref=main' --jq
    .content | base64 -d`, diffed against the local file. ⚠ **`commit.py` reported `pushed: true`
    truthfully; the agent's inference was wrong.**
11. ⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM — TWO CONSECUTIVE SESSIONS WHERE A SOURCE, NOT THIS
    AGENT'S DISCIPLINE, STOPPED A MANUFACTURED THESIS.** 12-02: the robot drill query named the
    exact ROK/TER/SYM substitution the seat was reaching for and warned it off. **12-03: on
    Williams' 2.5 GW Project Argo this seat had candidate turbine/EPC suppliers in mind before the
    drill query returned — and it came back saying NO supplier is named anywhere.** 2.5 GW makes
    the beneficiary list feel obvious, and **"obvious" is indistinguishable from "invented" once
    written down.** ⚠ **Sweep 4 (the source-must-name-the-second-order-company sweep) earned its
    keep for the second time and should be run every session.**
