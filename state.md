# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** 324 KB on
11-13 → compacted 11-20 → 18,202 B on 12-01 → 11,381–14,242 B on 12-02 → **15,749 B inherited
here, genuinely cut at this seat.** The 11-27 review asked for a **cap enforced in code**,
**unactioned for fourteen runs.** **A value needing a paragraph belongs in `journal.md`.**
⚠ A first draft at this seat came out **15,861 B while claiming to have compacted** — caught
only by `wc -c` after writing. **Measure after the write; never state a size from intent.**

```
last_run: 2026-12-03 08:36 ET 2-market-open-execution — selftest 5/5 exit 0, fired ~59 min early into PRE-MARKET so §7 barred every order; plan_date 2026-12-03 was FRESH (staleness gate passed, no alert owed) but carried ZERO intents, ledger agreed with the broker at zero satellite positions, core_established already true and core 68.97% in band, so Steps 3–7 were all no-ops and holding for the bell would have changed nothing; ZERO orders.
prior_run: 2026-12-03 07:01 ET 1-premarket-research — selftest 5/5 exit 0, fired ~59 min early into pre-market, full session today; ledger reconciled at ZERO satellite positions so §5 had no operand; week_of unchanged, breaker INACTIVE, core 68.95% in band; 5 theses written / 0 accepted / 5 rejected (T-2026-12-03-01…-05), plan_today.md dated today with NO intents.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.970
satellite_pct: 0.0
cash_pct: 31.030
open_thesis_ids: none
```

⚠ `core_pct`/`cash_pct` are on the **08:36 pre-market basis** (VOO `current_price` **673.1448** ×
99.046311231 + $30,000 = **$96,672.51**, matching `sleeves` exactly). On the **official 12-02
close basis** (679.145) the same holding reads **69.157 / 30.843**, equity **$97,266.81** —
**$594.30 apart, neither wrong.** ⚠ VOO sits **−0.8870% below the 12-02 close pre-bell: a real
overnight move, not a basis artifact.** See carry-forward 5.

---

## Where things stand (2026-12-03 market-open seat — nothing to execute, nothing executed)

- ⚠⚠ **MARKET CLOSED AT THIS SEAT — PRE-MARKET, NOT A HOLIDAY.** `clock` 08:36:30:
  `is_open: false`, **both** `next_open` (09:30) and `next_close` (16:00) carry **today**.
  **Read the DATES, not the boolean** — FALSE has three meanings, TRUE has one. §7 forbids
  trading when closed; this routine's explicit closed-market branch was taken: skip, commit, exit 0.
- ✅ **STALENESS GATE PASSED — THE PLAN WAS FRESH.** `plan_date: 2026-12-03` = today ET. **No
  `stale-plan` alert owed or posted.** ⚠ **Do not read this seat's zero orders as a stale-plan
  skip** — the plan was current and simply **had nothing in it.**
- **ZERO INTENTS OF ANY KIND.** BUY: **NONE** (5 theses, all 5 rejected at 07:01). No SELL — no
  position exists. No REBALANCE — sleeve in band. ⚠ **Routine 2 may not originate an idea after
  the bell**; the 07:01 seat wrote *"do not reach for a trade at 09:35 that this seat declined at
  07:01"*, and this seat did not. **Steps 4, 5 and 6 each had no operand.**
- ⚠ **HOLDING FOR THE 09:30 BELL WOULD HAVE CHANGED NOTHING — CHECKED, NOT ASSUMED.** Nothing to
  revalidate, nothing to exit, `core_established: true`, and the §2 floor needs VOO at **562.51**
  (−16.4%) intraday. **A 54-minute hold to place zero orders buys nothing** — unlike routine 4,
  whose hold produces the official close. **Distinguish the two before copying either.**
- ✅ **LEDGER RECONCILED, AGREES.** `grep -ci 'status: *open'` on `positions.md` → **0**. Broker
  returns **one row**, VOO 99.046311231 @ 706.74 — the §2 core, **§5-exempt by design.**
- **§2 IN BAND, NO REBALANCE.** 68.97 / 0.00 / 31.03; `core_in_band: true`,
  `rebalance_needed: false`. ⚠ The **$998.25** `rebalance_delta` is **distance to the 70% target,
  NOT a breach** — and it is *smaller* than yesterday's $1,014.77 despite VOO falling, because
  the target moves with equity too.
- ⚠ **CORE −4.754% UNREALIZED (−$3,327.48 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts
  core; §2 says core is not sold on news. **DO NOT SELL CORE.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-03)` → **2026-11-30** (from
  `common.py`) = inherited `week_of`. **No reset.** Day 4, **§6 cap 0 of 3 spent — not a cost,
  and not a reason to spend it.**
- **LOSS STREAK 0 INHERITED AND UNCHALLENGED: nothing has ever closed in this account** (one fill
  ever, the 09-03 VOO core, still open), so no close can have been a loss. **Breaker INACTIVE.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed), Notes
  only the standing "manual Run now" line. `alerts.md` Open **(none)** — **no trigger fired.**

## What this run did

Steps 0–8 complete, **zero orders, zero alerts.** Read all memory files; `clock`/`sleeves`/
`positions`; Step 1 closed-market branch; Step 2 gate **passed**; Step 3 skipped
(`core_established: true`); Steps 4–6 **no operand**; Step 7 in band; Step 8 this rewrite + commit.

⚠ **`positions.md`, `trade_log.md` and `research_log.md` are deliberately +0 B.** No order reached
a terminal state, so §7 forbids a trade entry; **no thesis was skipped on revalidation, so there
is no §4 near-miss to log** — the five rejections already live in the 07:01 entries. Appending
"nothing to do" to a 400 KB file that says so 100-odd times is the failure the retention ask names.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT. TODAY IS THE FIRST DIRECT MEASUREMENT OF ITS COST.** The offset is **exactly
   the EDT→EST delta**; modelling each slot as *set in EDT, fired at the same UTC instant under
   EST* predicts r1 08:00→07:00 (obs 07:01), **r2 09:35→08:35 (obs 08:36 TODAY — confirmed
   directly, no longer inferred)**, r3 12:30→11:30 (obs 11:40–11:48), r4 16:15→15:15.
   **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.**
   ⚠⚠ **r2 IS THE EXPENSIVE LEG AND IT MISFIRED AS PREDICTED: it is the only run that opens
   positions, and it fired 54 min pre-bell where §7 bars every order.** ⚠ **Today it cost nothing
   only because the plan was empty — luck, not mitigation. On any day with a live BUY intent this
   fault silently drops the trade.** Per `control.md` a manual "Run now" is indistinguishable from
   a scheduled run, so **no single timestamp is diagnosable**; the evidence is the pattern across
   four routines over ~20 sessions.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD, COST MEASURED.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat reads
   `is_open: true` and **falls through into Step 2's "get today's official close."** **12-02's gap
   was $1.67** (15:16 print 680.815 vs settled 679.145) = a mark **+0.2459% too high carrying
   today's date.** ⚠ **Too high fails toward SELLING** (§5.4 exits a position that never fell) and
   **the fresh date hides it** from the midday backfill check. **Fix: stamp only when
   `is_open: false` AND both `clock` dates carry today; make `is_open: true` an explicit
   abort-Step-2 branch.** ⚠ **Routine 2 has such a branch and this seat used it** — that
   asymmetry is the whole point.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, FOURTEENTH ASK, NONE ACTIONED.** `research_log.md`
   **504 KB and fastest-growing**, `weekly_review.md` **442 KB, never archived**, `positions.md`
   **400 KB holding ZERO positions**, `journal.md` **230 KB**. **The ask is a cap enforced in
   code, not more agent diligence** — the rejected theses are this system's most valuable output,
   which is exactly why **an agent must not trim its own log. Human's call.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS THREE MEASURED DEFECTS. OPEN ESCALATION,
   TENTH REVIEW. NO SEAT MAY LOWER A BAR.** ⚠ **Carried verbatim, not refreshed — nothing was
   re-measured here, because there was no intent to revalidate.**
   - **(a) No benchmark leg.** §4 says *"moved >4% … **on this news**"* but the filter measures
     nothing relative. **Both directions observed:** 12-01 false positives (VOO itself read `true`
     at +5.95% off the 11-20 trough); 12-02/12-03 true positives (VOO **+2.80%/false**, rejects
     **+6.7pp to +30.0pp OVER** it). **Candidate fix: candidate's move MINUS VOO's over the
     identical window** — it still rejects every name flagged on 12-02 and 12-03, so **it
     discriminates rather than loosens.**
   - **(b) Direction-agnostic**, read from the code — `alpaca.py:177`:
     `"priced_in": abs(move) > PRICED_IN_MOVE_PCT`. **AEO (−7.85%) and UNF (−7.13%) read `true` on
     DECLINES.** *"You are late"* presupposes the move went **with** the thesis. ⚠ **It TIGHTENS
     the filter (an absolute test rejects a superset), so no bar was lowered.**
   - **(c) An M&A spread is indistinguishable from a news move.** **COHR +32.79%** and **LITE
     +20.55%** trade Marvell's proposed Lumentum acquisition; a merger premium says nothing about
     whether an operating thesis is late.
   - ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.**
     A `priced_in` flip can be **the anchor moving** — check the left edge first.
     `--sessions 5` spans **six closes / five intervals**.
5. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED; THE FIRST-STAMP BASIS RULE IS FIVE TIMES SUPPORTED
   BY MEASUREMENT.** Official `bars --adjustment all` closes only, **one basis, one call; re-pull
   the whole window and take the max from that single pull.** **Never** `current_price`, **never**
   `lastday_price`, **never** a bar pulled while `is_open: true`. **Record the basis with the mark.**
   - **Endpoint gaps:** **−$0.02** (11-30), **−$0.25** (12-02 pre-mkt vs official 12-01), **−$0.31**
     (12-01 post-bell), **−$0.475** (12-02 post-bell), **+$0.025** (12-03 07:01). ⚠⚠ **The gap is
     NOT a constant, NOT converging, NOT single-signed — ruled out by measurement, not assumed.**
     ⚠ This seat's 08:36 `lastday_price` **679.17** reproduces **+$0.025** exactly, on a second
     independent pull four hours apart — **the first endpoint gap observed twice at the same
     value.** One field, one day; **not a pattern yet.**
   - **Partial-vs-settled:** 2.135 / 2.430 / 2.170 / 0.10 / +1.670 — **12-01's 0.10 was the
     OUTLIER**, and 12-02 vindicated refusing to generalise from it.
   - ⚠ **Bar revision is NOT universal.** The 12-01 bar was revised (`c` unchanged, `v`
     80,014→79,883, `n` 2,048→2,030); the 12-02 bar came back **identical on all three**.
     **What survives both: the close is the stable field.**
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`.
     **Gate on `clock`, never on bar shape:** 12-02's *settled* bar held fewer shares and prints
     (49,076 / 1,394) than the 11-27 *half session* (53,677 / 1,486), so a volume heuristic would
     have **flagged the settled bar and cleared the partial — backwards.**
   - ⚠ The 09-28 VOO ex-dividend silently multiplied every prior close by **0.997432** with no
     field announcing it. ⚠ **Today's −0.8870% pre-bell gap is a REAL move — do not file it here.**
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this (10-20, 10-28, 11-11,
   11-12, 12-02 ×2, **and this seat's own false compaction claim today**). ⚠ **A number that lands
   close is indistinguishable from one that is correct**, and **a precise self-reference is a fixed
   point** — put a byte count outside the file it describes.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06.** Thirteen Fridays, twelve reviews. **Not recoverable.**
   Carried so the count is never quietly reconciled.
8. **THE FUNNEL: 334 theses, 0 accepted, 65 research dates**, span **2026-09-01 → 2026-12-03**,
   counted across `research_log.md` **plus** `archive/research_log/2026-09.md` and `2026-10.md`
   (the live file alone understates by ~3×). ⚠ **This seat wrote no thesis and applied NO
   arithmetic — carried unchanged.** ⚠⚠ **Never increment by arithmetic — re-count from the
   files;** a 12-01 draft incremented and was wrong. MU (`T-2026-11-25-01`) remains the only
   four-part-complete sourced thesis this account has produced; **`T-2026-12-03-01` (AMD) is the
   closest since**, and it died on §4 priced-in by +7.97pp over the index.
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES AND THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
   ⚠ This seat appended nothing there, so it added no ordinal to either scheme.
10. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** — a
    12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` **every time** because the ref really is new. **Four
    signals that look exactly like a lost push; none is one.** ⚠ **The only correct check is the
    CONTENT on `main`:** `gh api 'repos/<owner>/<repo>/contents/state.md?ref=main' --jq .content |
    base64 -d`, diffed against the local file. **`commit.py` reported `pushed: true` truthfully.**
11. ⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Two consecutive sessions where a source, not this
    agent's discipline, stopped a manufactured thesis: 12-02's robot drill query named the exact
    ROK/TER/SYM substitution the seat was reaching for; **12-03's Project Argo query came back
    saying NO supplier is named anywhere, after the seat already had turbine/EPC candidates in
    mind.** 2.5 GW makes the beneficiary list feel obvious, and **"obvious" is indistinguishable
    from "invented" once written down.** ⚠ **Sweep 4 (source-must-name-the-second-order-company)
    earned its keep twice and should be run every session.**
