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
last_run: 2026-12-04 16:16 ET 4-market-close-journal — fired ~60 min early with the market OPEN, held to the bell and took every official figure from one post-settlement pull; 0 trades, 0 marks owed (zero satellite positions), journal and ClickUp summary written.
prior_run: 2026-12-04 11:41 ET 3-midday-management — market OPEN and fully capable, but ZERO open satellite positions meant Steps 2-5 had no operand.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.8437
satellite_pct: 0.0
cash_pct: 31.1563
open_thesis_ids: none
```

✅ Sleeves above are on the **OFFICIAL 2026-12-04 CLOSE** (VOO **669.27**, equity **$96,288.72**,
`is_open: false`, both `clock` dates past the bell) — **the eligible basis.** The broker's `equity`
reads **$96,238.48** / 68.83 / 31.17 because it prices core off `current_price` **668.7627**, a
post-bell print. **Neither is wrong; only the close is stampable.**

⚠⚠ **MONDAY 2026-12-07 OPENS A NEW ISO WEEK** — `week_anchor()` will return **2026-12-07** against
the stored **2026-11-30**, so **the first Monday run must reset `new_positions_this_week` to 0 and
update `week_of`.** The counter is already 0, so the reset matters only for the date.

---

## Where things stand (2026-12-04, official close)

- **Equity $96,288.72** · day **−$1,006.31 / −1.0343%** · inception **−3.7113%** (broker basis
  −$1,061.51 / −1.0910% / −3.7615%). **VOO closed 669.27, −1.4953%**; the account gave back less
  because only 68.84% is in equities.
- **ZERO open satellite positions.** `grep -ci 'status: *open'` → **0**; broker returns **one** row,
  VOO 99.046311231 @ 706.74, the §2 core, **§5-exempt and struck from the working list. Ledger and
  broker agree.** §5.1–§5.4 are **ABSENT, NOT PASSING.**
- ⚠⚠ **NO BACKFILL IS OWED FOR 2026-12-04.** No position → no `highest_close` and no `(as of …)`
  date to refresh. **Do not infer a missed backfill from an absent date on a position that does not
  exist.** `positions.md` is **+0 B** — Step 2's write had no target.
- ⚠⚠ **ROUTINE 4'S LEG OF THE SCHEDULE FAULT IS OBSERVED AND ITS COST MEASURED.** `clock`
  **15:15:57**, `is_open: true`, `next_close` today 16:00 — **44 min before the close this run
  exists to record.** Mid-session bar **668.58**; settled **669.27**. **A guardless run writes
  668.58 — $0.690 TOO LOW, the direction in which §5.4 SILENTLY NEVER FIRES.** Harmless today
  **only because no position exists.** Carry-forward 2.
- **THE HOLD WAS TAKEN, seventh consecutive session:** insurance commit **`0d5cd03`**, `clock`
  polled 57× at 60 s to `is_open: false`, all official figures from **one** pull at 16:16.
- ✅ **ONE ORDER IN THE ACCOUNT'S HISTORY:** the 2026-09-03 VOO core buy, `filled`. **Nothing
  non-terminal (§7).** **Nothing closed today → no realized P&L, streak unchanged.**
- ⚠ **CORE −5.3018% (−$3,711.27 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts core; §2
  says core is not sold on news. **DO NOT SELL CORE.** **Widened** across today's three seats
  (−4.3708% → −4.8094% → **−5.3018%**), every step an index move, computed at each seat.
- **§2 IN BAND, NO REBALANCE DUE MONDAY.** `core_in_band: true`, `rebalance_needed: false`. The
  **$1,113.38** delta is **distance to the 70% target, NOT a breach.** Floor breaks at VOO
  **562.5074**, ceiling **908.6658** — re-solved from the raw share count and fixed $30,000,
  **unmoved because neither input moved**; **−15.9521%** / **+35.7697%** from the close.
- **Week rollover re-derived by importing `common.py`:** `week_anchor()` → **2026-11-30** =
  inherited `week_of`. **No reset today.** §6 cap **0 of 3**, day 5.
- **LOSS STREAK 0, STRUCTURALLY:** nothing has ever closed here, so no close can have been a loss.
  **Breaker INACTIVE, no alert owed.** `alerts.md` Open **(none)**. ✅ `control.md` clean
  (`TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`, Notes empty).
- **Six theses today (`T-2026-12-04-01`…`-06`), all six rejected.** Routine 4 writes none.
  ✅ **ClickUp daily summary posted: task `1k61egqj15a`.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY; ALL FOUR LEGS NOW
   OBSERVED. NO SEAT MAY SELF-SERVICE IT.** Offset is **exactly the EDT→EST delta**: r1 08:00→07:01,
   **r2 09:35→08:36 (53m59s PRE-BELL)**, r3 12:30→11:41 (in-session, harmless), **r4 16:15→15:16
   (OBSERVED 12-04 — the last untested leg, and the one that stamps `highest_close`).** **Fix:
   anchor the schedule to `America/New_York`, not a fixed UTC instant.** ⚠⚠ **Routine 2 is the only
   run that opens positions and it has a MEASURED closed-market skip on the record — the system is
   STRUCTURALLY INCAPABLE OF BUYING, as an observation, not a prediction.** ⚠ **The identical offset
   is free on r3, fatal on r2, silently corrupting on r4.** ⚠ Per `control.md` a manual "Run now" is
   indistinguishable from a scheduled run, so **no single timestamp is diagnosable** — the evidence
   is the pattern across four routines over ~20 sessions with an offset matching a timezone
   boundary. ⚠ **No ClickUp alert key covers this** (`push-failure`, `guard-violation`,
   `selftest-abort`, `circuit-breaker`), which is why `alerts.md` reads **(none)** while this has
   gone unactioned ~10 sessions. **A fifth key, or a schedule-sanity check in `selftest.py`, would
   make it loud.**
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; THE DEFECT IS BIDIRECTIONAL AND THE
   DANGEROUS SIDE IS NOW A PAIR.** Its only market-state branch is the holiday one keyed on
   `is_open: false`, so a mid-session seat falls through into "get today's official close."
   **Partial-vs-settled gaps, seven: +2.135 / +2.430 / +2.170 / +0.10 / +1.670 / −0.570 / −0.690
   (12-04, largest-magnitude NEGATIVE).** Too **high** → §5.4 sells a position that never fell 10%
   (visible); too **low** → **§5.4 never fires on one that did** (silent) — **two consecutive
   sessions in the silent direction.** ⚠ Volume and prints both GREW partial→settled today, the
   seductive ordering; **11-25 proved it inverts. Gate on `clock`, never on bar shape.** **Fix: stamp only when `is_open: false` AND both `clock` dates carry today; make
   `is_open: true` an explicit abort-Step-2 branch** — **r2 already has it and it produced 12-04's
   correct skip, so the pattern is proven in this codebase.** ⚠⚠ **SEVEN seats have papered over
   this by holding to the close by hand — a workaround an agent must rediscover from prose daily,
   with its own rough edge: the insurance commit necessarily writes MID-SESSION sleeve percentages
   into the one machine-parsed block here.** Had this session died during the 57-min wait, Monday
   would have loaded intraday numbers from a mechanically-read field. ⚠ **Cheap fix: have the
   insurance commit write those fields as `pending`.**
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, TWENTIETH ASK, NONE ACTIONED.** `research_log.md` **543 KB**
   is largest and fastest-growing; `weekly_review.md` **442 KB** never archived; `positions.md`
   **400 KB** holds **ZERO positions**; `journal.md` **257 KB** compounding. **The ask is a cap
   enforced in code, not more agent diligence** — the rejected theses are this system's most
   valuable output, which is exactly why **an agent must not trim its own log. Human's call.**
   (`state.md` is the one file an agent may compact.)
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FOUR MEASURED DEFECTS. OPEN ESCALATION, TWELFTH
   REVIEW. NO SEAT MAY LOWER A BAR.** ⚠ This seat spent **zero** candidate `move` calls, so it adds
   no candidate evidence and claims none. Measurements in `weekly_review.md` / `journal.md`:
   **(a) No benchmark leg** — §4 says *"moved >4% … **on this news**"* but the filter measures
   nothing relative; candidate fix is **candidate's move MINUS VOO's over the identical window**,
   which still rejected every name flagged 12-02→12-04, so it **discriminates, not loosens.**
   **(b) Direction-agnostic** — `alpaca.py:177` uses `abs(move)`, so declines read `true`, yet
   *"you are late"* presupposes the move went **with** the thesis; ⚠ this **tightens** the filter.
   **(c) An M&A spread is indistinguishable from a news move** (COHR, LITE) — a deal spread widens,
   a stale news move decays; offered as evidence, not a change.
   ⚠⚠ **(d) THE COMPLEMENT — A CLEAN PASS IN FRONT OF AN UNSOURCED CANDIDATE.** On 12-04 DOW and
   WLK read `priced_in: false` while being the day's only dead-on-arrival candidates (no source
   names them). **Eleven reviews argued this filter from its false positives; this is the other
   case, and the one that tests the agent rather than the code.**
   ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.** A
   `priced_in` flip can be **the anchor moving** — check the left edge first. `--sessions 5` spans
   **six closes / five intervals**.
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this (10-20, 10-28, 11-11,
   11-12, 12-02 ×2, 12-03, 12-04 ×4, including this seat: the §2 floor margin **NARROWED a third
   time today** to **−15.9521%** from −16.3869% and −16.7704%, and the −$0.5073 endpoint gap was
   **ranked against all seven priors before being called largest**). ⚠ **A number that lands close
   is indistinguishable from one that is correct**, and **a precise self-reference is a fixed
   point** — put a byte count outside the file.
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED (no position has ever carried one); THE FIRST-STAMP
   BASIS RULE IS EIGHT TIMES SUPPORTED BY MEASUREMENT.** Official `bars --adjustment all` closes
   only, **one basis, one call; re-pull the window and take the max from that pull.** **Never**
   `current_price`, **never** `lastday_price`, **never** a bar pulled while `is_open: true`.
   - **Endpoint gaps (`positions` endpoint vs official close), eight:** −0.02, −0.25, −0.31, −0.475,
     +0.025, +0.280, +0.050, **−0.5073** (12-04 `current_price` 668.7627 vs 669.27 — **the largest
     magnitude in the series either way, ranked against all seven priors**). ⚠⚠ **NOT constant, NOT
     converging, NOT single-signed** — three properties ruled out by measurement.
   - ⚠ **`lastday_price` 679.48 vs the official 12-03 close 679.43 (+$0.050) is the FOURTH re-read
     of ONE unchanged observation and was NOT incremented here.** Do not grow a series by re-reading
     a static field.
   - ⚠ **The close is the stable field.** From this seat's single pull: **12-03** identical on all
     three fields (679.43 / 43,763 / 1,764); **12-02** identical on a **fifth** consecutive pull
     (679.145 / 49,076 / 1,394); **12-01** still holds revised `v` 79,883 / `n` 2,030 with `c`
     679.58. **Bar revision is NOT universal.**
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag. **Gate on `clock`.**
   - ⚠ **The 09-28 VOO ex-dividend silently multiplied every prior close by 0.997432, unannounced.**
     `positions.md`'s header carries the derivation and the §5.4 phantom-drawdown consequence.
   - **OFFICIAL CLOSES, one pull at 16:16:** 12-04 **669.27** · 12-03 **679.43** · 12-02 **679.145**
     · 12-01 **679.58** · 11-30 **672.82** · 11-27 **670.00** · 11-25 **658.735**.
   - **MONDAY'S BENCHMARK LEG:** `move --symbol VOO --sessions 5` → **11-27 670.00 → 12-04 669.27 =
     −0.11%**, `priced_in: false`. ⚠⚠ **THE LEFT EDGE MOVED** — 11-25 (658.735) rolled off, so the
     leg fell from **+3.1416%** to **−0.11%** in one session **on the anchor, not on the index.**
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06. Not recoverable.** Carried so the count is never quietly
   reconciled into looking complete. ⚠ **Today is a Friday — routine 5 is due and fires after this
   seat.**
8. **THE FUNNEL: 340 theses, 0 accepted, 66 research dates**, span 2026-09-01 → 2026-12-04 —
   **counted at the 07:01 seat; NOT re-counted and NOT incremented here, because this seat wrote no
   thesis.** ⚠⚠ **Never increment by arithmetic — re-count**; a 12-01 draft did and was wrong. MU
   (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis; AMD (`T-2026-12-03-01`)
   is the closest since, dead on §4 by +7.97pp over the index. ⚠⚠ **TREAT THIS STATISTIC AS
   UNINFORMATIVE UNTIL ROUTINE 2 FIRES INSIDE MARKET HOURS ONCE** — a disciplined filter and a
   broken execution path (carry-forward 1) produce an **identical log**, and the flattering reading
   is the wrong default. **This seat drafted the flattering one first and rewrote it** (`journal.md`
   honest note 3).
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES; THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Four consecutive sessions in which a source, not
    this agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two drills;
    12-04's LYB drill, which returned *"no other publicly traded beneficiaries named"* **after** the
    seat already had DOW and WESTLAKE in mind). **"Obvious" is indistinguishable from "invented"
    once written down.** ⚠ **A named share-price reaction is not a named mechanism.** ⚠ This seat
    spent **zero** queries: §5.1 requires an `invalidation` string to interrogate; there is none.
11. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE** — a
    12-02 seat nearly fired a false `push-failure` alert on exactly that. The branch is **merged
    into `main` then deleted**, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately **404 while the work is safe on `main`**,
    and a re-push reports `* [new branch]` every time. **Four signals that look like a lost push;
    none is one. The only correct check is the CONTENT on `main`.**
