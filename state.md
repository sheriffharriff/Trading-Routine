# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** Byte count is
reported in this run's output and commit message, **never inside this file** — a precise
self-reference is a fixed point (carry-forward 5). **The ask for a cap enforced in code is still
unactioned, 2 reviews running.** A value needing a paragraph belongs in `journal.md`.

```
last_run: 2026-12-04 15:45 ET 5-friday-weekly-review — 13th review written on the official 16:00 close after holding through a 60-min-early fire; satellite 0.00% deployed for all 120 days, November rollover done on time.
prior_run: 2026-12-04 15:16 ET 4-market-close-journal — held for the official 16:00 close; zero open satellite positions meant Step 2 had no mark to stamp.
week_of: 2026-12-07
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.84
satellite_pct: 0.0
cash_pct: 31.16
open_thesis_ids: none
```

⚠ Sleeves above are on the **OFFICIAL 2026-12-04 CLOSE** (VOO **669.27**, equity
**$96,288.72**, `is_open: false` post-bell). **§6 WEEKLY CAP RESET BY THIS RUN:
`week_of` 2026-11-30 → 2026-12-07, `new_positions_this_week` → 0** (the cap expired unused for the
13th consecutive week).

---

## Where things stand (2026-12-04, Friday weekly review — 13th review)

- **§1 ANSWER: THE ROLLING 12-MONTH WINDOW DOES NOT EXIST.** The account is 120 days old. The
  satellite sleeve has held **nothing for all 120 days**; it is **$30,000 idle cash, 0.00% deployed.**
  Over the 12 months §1 actually names, VOO total return was ****+7.594%****. ⚠⚠ **The sleeve's
  positive excess on every shorter window is the negative of VOO's return by construction — cash
  not falling while the index fell. It is not alpha and has no mechanism to become alpha.**
- **ZERO open satellite positions; ledger and broker agree** (`grep -ci 'status: *open'` → 0; broker
  returns one row, the §2 core VOO 99.046311231 @ 706.74, §5-exempt). §5.1–§5.4 **ABSENT, NOT PASSING.**
- **ONE order in the account's entire history**, re-pulled at this seat: the 2026-09-03 VOO core buy,
  `filled`. **Nothing closed, ever. Nothing in §7 limbo.**
- **FUNNEL: 340 theses, 0 accepted, 66 research dates**, 2026-09-01 → 2026-12-04. **Re-counted across
  the live file and all three archives (87+129+103+21), NOT incremented by arithmetic.**
- ✅ **NOVEMBER MONTHLY ROLLOVER DONE AND ON TIME** (first Friday review of December).
  `research_log.md` 543,500 → ~120,006 B; `journal.md` 242,959 → 42,675 B.
  New archives: `archive/research_log/2026-11.md`, `archive/journal/2026-11.md`.
  `trade_log.md` had no November entries — nothing to roll.
- ✅ `control.md` clean: `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`. `alerts.md` Open **(none)**,
  nothing SYSTEMIC. Selftest 5/5, exit 0. No trading in this routine.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST delta).
   NEW AND WORSE THIS WEEK: IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S
   TIME.** Routine 5's prompt says it runs *"16:45 ET … after the close journal"*; it fired **15:45**
   and therefore ran **inside routine 4's hold**, before the 12-04 close entry existed. **Step 5 was
   told to read this week's `journal.md` and the week's last day was not in it.** Observed offsets:
   r1 08:00→07:01, r2 09:35→08:36 (53m59s pre-bell), r3 12:30→11:41, r4 16:15→15:16, **r5 16:45→15:45
   (measured at this seat; 11-20 and 11-27 also fired 15:46/15:45).** **Fix: anchor the schedule to
   `America/New_York`, not a fixed UTC instant.** ⚠⚠ **Routine 2 is the only run that opens positions
   and it has a MEASURED closed-market skip — the system is STRUCTURALLY INCAPABLE OF BUYING.** ⚠ Per
   `control.md` no schedule cause may be diagnosed from a timestamp; the evidence is the pattern
   across five routines over ~22 sessions. ⚠ **No ClickUp alert key covers this**, which is why
   `alerts.md` reads (none) while it has gone unactioned ~11 sessions. **A fifth key, or a
   schedule-sanity check in `selftest.py`, would make it loud.**
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; BIDIRECTIONAL DEFECT.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat falls into
   Step 2's "get today's official close." Partial-vs-settled gaps measured: **+2.135 / +2.430 / +2.170
   / +0.10 / +1.670 / −0.570** — **not constant, not converging, NOT single-signed.** A mark too high
   → §5.4 sells a position that never fell 10%; too low → **§5.4 never fires on one that did**, the
   worse failure. **Fix: stamp only when `is_open: false` AND both `clock` dates carry today; make
   `is_open: true` an explicit abort-Step-2 branch**, as routine 2 already has. ⚠ **Seven seats have
   papered over it by holding to the close by hand — a workaround re-invented daily, not a fix.**
3. ⚠⚠ **NEW MEASUREMENT — A PARTIAL BAR DRIFTS BETWEEN PULLS, AND THE VOLUME HEURISTIC IS DEAD.**
   Three `bars` pulls at this seat on the SAME session: **15:46** `c` 669.18 / `v` 39,158 / `n` 935 ·
   **15:50** `c` **669.40** / `v` 39,388 / `n` 939 · **16:03 settled** `c` **669.27** / `v` 44,900 /
   `n` 1,039. The **settled 12-03 bar was byte-identical across all three pulls.**
   ⚠ So *"a partial bar is structurally identical to a settled one"* is true **within one pull** and
   **false across two** — a two-pull diff IS a discriminator, which the corpus had recorded as
   non-existent. ⚠ **`clock` remains the correct gate** (one call, no wait); two pulls is a fallback,
   not a replacement.
   ⚠⚠ **NO VOLUME THRESHOLD WORKS, NOW PROVEN BY MEASUREMENT: at 15:46 the partial already carried
   87.2% of the session's FINAL volume** (39,158 of 44,900). ⚠ The "220,850-share mean full session"
   in the 11-30 journal is not this month's regime — the last five full sessions printed
   **85,472 / 79,883 / 49,076 / 43,763 / 44,900.**
   **Partial-minus-settled gaps, seven: +2.135 / +2.430 / +2.170 / +0.10 / +1.670 / −0.570 / −0.090
   — TWO CONSECUTIVE NEGATIVES; the sign is not fixed.**
4. ⚠ **`--adjustment all` IS a true total-return series — RE-CONFIRMED THIS RUN BY AN INDEPENDENT
   ROUTE.** adj/raw is piecewise constant and steps at exactly the **four declared ex-dates**
   (2025-12-22 · 2026-03-27 · 2026-06-26 · 2026-09-28); cumulative drag at the series start
   **1.1517%**. The 11-13 and 11-20 reviews' claimed "defect" does not exist and 11-27's retraction
   stands. ⚠⚠ **The uncancelled defect remains: the paper broker NEVER CREDITS DISTRIBUTIONS.** `cash`
   is exactly **30000**, `accrued_fees` **0**, and the **$180.52** owed on the 2026-09-28 ex-date
   (1.8226 × 99.046311231 sh) was never paid. Against a TR benchmark the core is structurally short
   **~1.07%/yr**. **Only the human can fix the account; a run must keep reporting it inside the core number.**
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write.** Instances: 10-20, 10-28, 11-11, 11-12, 12-02 ×2, 12-03, 12-04 ×3.
   ⚠ **A number that lands close is indistinguishable from one that is correct**, and **a precise
   self-reference is a fixed point** — put a byte count outside the file.
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** (no position has ever carried one). First-stamp basis
   rule, seven times supported: official `bars --adjustment all` closes only, **one basis, one call;
   re-pull the window and take the max from that pull.** **Never** `current_price`, **never**
   `lastday_price`, **never** a bar pulled while `is_open: true`. Endpoint gaps measured: −0.02,
   −0.25, −0.31, −0.475, +0.025, +0.280, +0.050. ⚠ **The 2026-09-28 VOO ex-dividend silently
   multiplied every prior close by 0.997432** — `highest_close` and the close it is compared against
   must share one adjustment basis or §5.4 fires on a phantom drawdown.
   ⚠ **Occurrence counts for this field disagree across sources — 196 (11-27 review), 161 (state.md),
   166 (measured at this seat). COUNT IT YOURSELF.**
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (found during this run's rollover: 19 journal entries against
   20 November sessions; `research_log.md` has that date's survey, so the research seat ran and the
   close seat's entry is what is absent). ⚠ **This is NOT a Friday pattern — October's gaps were
   10-05 (Mon) and 10-29 (Thu).** Carried so the count is never quietly reconciled into looking complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.** `research_log.md`
   543,500 → ~120,006 B and `journal.md` 242,959 → 42,675 B this run. **But `positions.md` is
   ~400,000 B describing ZERO positions and `weekly_review.md` is ~441,537 B and is explicitly never
   archived** — and this review appends to it. Step 6 names only `research_log`/`trade_log`/`journal`,
   so **no run has standing to truncate the other two.** Unchanged asks: **(1)** a retention rule for
   `positions.md` (it is excluded from rollover on the premise that it "only holds open positions",
   false for all 120 days); **(2)** a code-enforced cap on `state.md`'s `last_run`; **(3)** a rollover
   or cap for `weekly_review.md`. ⚠ **The rejected theses are this system's most valuable output,
   which is why an agent must not trim its own research log beyond the prescribed rollover. Human's call.**
9. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER: FOUR MEASURED DEFECTS, OPEN ESCALATION, 13TH REVIEW.
   NO SEAT MAY LOWER A BAR.** **(a) No benchmark leg** — §4 says "moved >4% … on this news" but the
   filter measures nothing relative; the candidate fix (candidate move MINUS VOO over the identical
   window) still rejected every name flagged 12-02 → 12-04, so it **discriminates, not loosens**, and
   the 12-04 plan already computes it as evidence. **(b) Direction-agnostic** — `alpaca.py:177` uses
   `abs(move)`, so declines read `true`; "you are late" presupposes the move went WITH the thesis.
   **(c) An M&A spread is indistinguishable from a news move** (COHR/LITE) — a deal spread widens, a
   stale news move decays. **(d) THE COMPLEMENT — a clean PASS in front of an unsourced candidate**
   (12-04 DOW/WLK read `priced_in: false` while being the day's only dead-on-arrival names).
   ⚠ §4 as written decides every rejection; the relative column is **evidence, never the test.**
10. ⚠⚠ **SPEND A QUERY TO ASK, NOT TO CONFIRM.** Five consecutive sessions in which a source, not the
    agent's discipline, stopped a manufactured thesis (12-02 ROK/TER/SYM; 12-03's two drills; 12-04's
    LYB drill, which returned *"no other publicly traded beneficiaries named"* **after** the seat
    already had DOW and WESTLAKE in mind). **"Obvious" is indistinguishable from "invented" once
    written down.** ⚠ **A named share-price reaction is not a named mechanism** (12-04's `-03`: the
    source disclaimed its own mechanism in terms).
11. ⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE.** The
    branch is merged into `main` then deleted, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately 404 while the work is safe on `main`.
    **The only correct check is the CONTENT on `main`.**
12. ⚠ **`positions.md`'s absent-seat ordinal runs on two irreconcilable schemes** (note chain
    89→90→91→93→94 vs the 2026-11-23 digest header's 103·104·105). **Flagged, not resolved** —
    silently renumbering a disputed counter destroys the evidence that it was disputed.
