# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these
files. This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior
(`alpaca.py buy` refuses to submit while the circuit breaker is active). Keep the
`key: value` format exactly. Prose goes underneath.

⚠⚠ **KEEP `last_run` AND `prior_run` TO ONE SENTENCE EACH.** 324 KB on 11-13 → compacted
11-20 → 18,202 B on 12-01 → 12,921 B then 14,242 B on 12-02. The 11-27 review asked the human
for a hard cap, **unactioned for twelve runs.** A value needing a paragraph belongs in
`journal.md`.

```
last_run: 2026-12-02 15:20 ET 4-market-close-journal — INTERIM INSURANCE COMMIT, run still in progress: fired ~59 min early into an OPEN session (15:16, next_close today 16:00), so nothing was stamped and the seat is holding for the bell before Steps 2-7.
prior_run: 2026-12-02 11:41 ET 3-midday-management — selftest 5/5 exit 0, market OPEN, ZERO satellite positions so no exits, no backfill and no §5.1 call were owed, core VOO in band, breaker INACTIVE, zero orders.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.21
satellite_pct: 0.0
cash_pct: 30.79
open_thesis_ids: none
```

---

## ⚠⚠ THIS IS AN INTERIM COMMIT. THE RUN HAD NOT FINISHED WHEN IT WAS WRITTEN.

If this is the newest commit for 2026-12-02, **the close seat died during its hold** and the
following are **NOT DONE**: high-water stamping (Step 2), the official-close day numbers
(Step 3), the `journal.md` entry (Step 5), the ClickUp daily summary (Step 6).

⚠ **The marks were NOT updated — but no backfill is owed either.** There are **zero open
satellite positions** and `highest_close` **exists nowhere in `positions.md`**, so there is no
operand and no stale date. **Absent is a third state**, distinct from current-and-unchanged and
from stale. Do not infer a backfill debt from the missing stamp.

## Where things stand (2026-12-02, pre-close seat)

- ⚠⚠ **FIRED ~59 MIN EARLY INTO A LIVE SESSION.** `clock` **15:16:18** `is_open: **true**`,
  `next_close` **2026-12-02T16:00** — 44 min *after* this seat started — `next_open`
  **2026-12-03T09:30**. **Routine 4 exists to write official closes, and at 15:16 no 2026-12-02
  close existed.** Third consecutive session in this shape (11-30 15:16, 12-01 15:15).
- **HOLD TAKEN, per the 11-09 / 11-10 / 11-11 / 12-01 precedent:** finish every
  close-independent step, commit as insurance (this commit), poll `clock` to `is_open: false`,
  settle to ~16:15, then take every official figure from **one** post-session pull.
- ✅ **LEDGER RECONCILED, AGREES — ZERO SATELLITE POSITIONS.** `grep -ci 'status: *open'` on
  `positions.md` → **0**; the only `status:` values in that 400 KB file are `ABSENT` (×4) and
  prose quotes of the 09-03 core fill (×7). Live `positions` returns **one row**: VOO
  99.046311231 sh @ 706.74 — the §2 core, **§5-exempt, struck from the working list.**
- ✅ **NO ORDER IN LIMBO — §7's overnight hazard is absent, and it was checked, not assumed.**
  `orders --status all` returns **exactly one order in this account's entire history**: the
  2026-09-03 VOO core buy, `status: filled`, `filled_at` set, `canceled_at`/`failed_at` null.
  `orders --status open` → **`[]`**. **No order was placed today by any routine.**
- **§5.1–5.4 ABSENT ON ALL FOUR RULES, NOT PASSING.** No entry price (§5.3), no deadline
  (§5.2), no invalidation string (§5.1), no mark (§5.4). The §5 machinery is **unexecuted code**.
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-02)` → **2026-11-30**
  (imported from `common.py`) = inherited `week_of`. **No reset owed.** Day 3, **§6 cap 0 of 3
  spent** — not a cost and not a reason to spend it.
- **Loss streak unchanged at 0, and that is a derivation, not an inheritance: NOTHING CLOSED
  TODAY.** No sell order exists in `orders --status all`, so no position can have closed at a
  loss. **Breaker stays INACTIVE; no §6 trip, no `circuit-breaker` alert owed.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed).
  Notes carry only the standing "manual Run now is indistinguishable from scheduled" line.
  `alerts.md` Open **(none)** — **none of the four alert triggers fired.**
- **Research today: 5 theses, 0 accepted, 5 rejected** (`T-2026-12-02-01`…`-05`, all from the
  07:01 seat). **No trades. No BUY intents were ever queued**, so routine 2 had nothing to
  execute and originated nothing.
- ⚠ **Intraday figures only, and recorded as disqualified:** equity **$97,432.65**, VOO
  `current_price` **680.815**, `change_today` **+0.219%**, core **69.21%** / satellite
  **0.00%** / cash **30.79%**, `core_in_band: true`, `rebalance_needed: false`. **Every one of
  these is a 15:16 print and NONE is fit to stamp a mark.** The **$770.33** `rebalance_delta`
  is distance to the 70% target, **NOT a breach** — §2 rebalances on leaving the 65–75% band.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT, ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT.** The offset is **exactly the EDT→EST delta**; modelling each slot as *set
   in EDT, fired at the same UTC instant under EST* predicts r1 08:00→**07:00** (obs 07:01), r2
   09:35→**08:35** (obs 08:35), r3 12:30→**11:30** (obs 11:41), r4 16:15→**15:15** (obs
   **15:16 today**). **Fix: anchor the schedule to `America/New_York`, not a fixed UTC
   instant.** ⚠ r3 scatters 11:40–11:48 against a predicted 11:30 while r2/r4 land within 2
   min — reported as it came out, not forced away. ⚠ **r2 is the only run that opens positions,
   and as scheduled it fires pre-bell and §7 bars it from placing anything.** Per `control.md`
   a manual "Run now" is indistinguishable from a scheduled run, so **no single timestamp is
   diagnosable**; the evidence is the pattern across four routines over ~20 sessions.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 STILL HAS NO SESSION-OVER GUARD.** Its only market-state
   branch is the holiday one keyed on `is_open: false`, so a mid-session seat reads
   `is_open: true` and **falls straight through into Step 2.** **Fix: stamp only when
   `is_open: false` AND both `clock` date fields carry today; make `is_open: true` an explicit
   abort-Step-2 branch.** ⚠ **A voluntary hold is a mitigation every seat must re-derive, which
   is not a guard.** **The asymmetry is the fix:** routine 2 *has* a closed-market branch and it
   worked on 12-02; routine 4 does not.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, TWELFTH ASK, NONE ACTIONED.** `research_log.md`
   **473 KB** (fastest-growing), `weekly_review.md` **442 KB** (never archived),
   `positions.md` **400 KB** holding **ZERO** open positions, `journal.md` **217 KB**.
   **The rejected theses are this system's most valuable output, which is exactly why an agent
   must not trim its own log. Human's call** — and the ask is for a machine-enforced cap, not
   for more agent diligence.
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. OPEN ESCALATION; NO SEAT
   MAY LOWER A BAR.** §4 says *"moved more than 4% over the last five sessions **on this
   news**"*, but the filter measures neither "on this news" nor anything relative. **Both
   failure directions are now observed: (a) false positives, 12-01** — anchored on the 11-20
   trough, **VOO itself read `priced_in: true` at +5.95%** and six of seven rejects moved LESS
   than the index and were flagged anyway; **(b) true positives, 12-02** — anchor rolled out
   (VOO +2.34%, `priced_in: false`) and the day's six rejects ran **+3.48pp to +14.89pp OVER**
   the index. **Candidate fix: test the candidate's move MINUS VOO's over the identical
   window** — it would have rejected all six of 12-02's names too, so **it discriminates rather
   than loosens.** ⚠ §4 as written decides every rejection; the relative column is evidence,
   **never the test.** ⚠ A `priced_in` flip can be **the anchor moving** rather than news —
   check the left edge first. ⚠ `--sessions 5` spans **six closes / five intervals**.
5. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED, AND THE BASIS RULE FOR THE FIRST STAMP IS
   THRICE-SUPPORTED BY MEASUREMENT.** Official `bars --adjustment all` closes only, **one
   basis, one call; re-pull the whole window each run and take the max from that single pull.**
   **Never** `positions.current_price`, **never** `lastday_price`, **never** a bar pulled while
   `is_open: true`. ⚠ Evidence: 12-02 pre-market `lastday_price` **679.33** vs the official
   12-01 close **679.58** = **−$0.25** on a settled session against **$0.02** on 11-30, so
   **the gap is not a constant**; post-bell on 12-01 `current_price` **679.27** vs the same
   day's official **679.58** = **−$0.31**, i.e. **3.1% of a 10% stop's width from a field that
   looks authoritative**; the 12-01 settled bar was later revised with `c` **unchanged** but
   `v` and `n` both falling, so **the close is the stable field and volume/print count are
   not**; and the 09-28 VOO ex-dividend silently multiplied every prior close by **0.997432**
   with no field announcing it. **Record the basis with the mark.**
   ⚠ **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`.
   **Gate Step 2 on `clock`, never on bar shape:** the 11-25 seat proved liquidity heuristics
   invert, so `v`/`n` is corroboration after the fact, never the test.
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write, not from intent** — that is the only thing that has ever caught
   this, and it has caught it on 10-20, 10-28, 11-11, 11-12 and twice on 12-02.
   ⚠ **A number that lands close is indistinguishable from one that is correct.**
7. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
   **Not recoverable.** Carried so the count is never quietly reconciled.
8. **THE FUNNEL: 329 theses, 0 accepted, 64 research dates** — counted at 12-02's 07:01 seat
   across `research_log.md` **plus** `archive/research_log/2026-09.md` and `2026-10.md` (the
   live file alone understates by ~3×), span **2026-09-01 → 2026-12-02**. **Not re-counted at
   this seat, and it cannot have moved: no thesis was written after 07:01.** ⚠⚠ **Never
   increment this by arithmetic** — a 12-01 draft did and was wrong, because the inherited
   figure already included that day's five. MU (`T-2026-11-25-01`) remains the only
   four-part-complete sourced thesis this account has produced.
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` IS CARRIED ON TWO IRRECONCILABLE SCHEMES AND
   THIS SEAT DOES NOT PICK A WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94 while
   the 2026-11-23 digest header reads **103 · 104 · 105** for that one date. **Both cannot be
   right. Flagged, not resolved** — a seat that silently renumbers a disputed counter destroys
   the evidence that it was ever disputed.
