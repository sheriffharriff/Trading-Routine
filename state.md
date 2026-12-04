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
last_run: 2026-12-04 16:23 ET 4-market-close-journal — wrote the 12-04 close journal and ClickUp summary on official-close figures after holding through a 60-min-early fire; 0 trades, 0 high-water marks owed (zero satellite positions).
prior_run: 2026-12-04 15:45 ET 5-friday-weekly-review — 13th review; fired INSIDE routine 4's hold and finished before it, and did the November rollover.
week_of: 2026-12-07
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

⚠ Sleeves above are on the **OFFICIAL 2026-12-04 CLOSE** (VOO **669.27**, equity **$96,288.72**,
`is_open: false` post-bell) — **the eligible basis.** The broker's own `equity` reads
**$96,238.48** / 68.83 / 31.17 because it prices core off `current_price` **668.7627**, a post-bell
print. **Neither is wrong; only the close is stampable.**

⚠⚠ **ROUTINES 4 AND 5 INTERLEAVED AND THIS FILE WAS WRITTEN TWICE.** r5 fired **inside r4's hold**
and committed first, so r4's final write (this one) is later in wall-clock but earlier in firing
order. **Both runs' work is merged here and nothing was dropped.** ⚠ Where the two disagreed on a
number, **the disagreement is recorded rather than resolved away** — carry-forward 3.

⚠⚠ **`week_of` IS FORWARD-DATED, WHICH IS NOT WHAT THE ROLLOVER RULE COMPUTES.** `week_anchor()`
returns **2026-11-30** for today; r5 wrote **2026-12-07**, *next* week's Monday. **Harmless only
because the counter was already 0** — Monday's comparison will match and skip the reset, the right
outcome by luck. ⚠ **Latent bug: forward-dating with a NON-ZERO counter would silently suppress
Monday's reset and carry a spent §6 cap into the new week.** **Left as r5 wrote it** (r4 does not
overwrite another routine's state decision) **and flagged for the human: r5 should set `week_of` to
`week_anchor(today)`.**

---

## Where things stand (2026-12-04 close + 13th Friday review)

- **Equity $96,288.72** · day **−$1,006.31 / −1.0343%** · inception **−3.7113%** (broker basis
  −$1,061.51 / −1.0910% / −3.7615%). **VOO closed 669.27, −1.4953%**; the account gave back less
  because only 68.84% is in equities. **0 trades, 0 orders submitted.**
- **§1 ANSWER: THE ROLLING 12-MONTH WINDOW DOES NOT EXIST** (account is 120 days old; VOO's TR over
  the 12 months §1 names was **+7.594%**). Satellite has held **nothing for all 120 days** —
  **$30,000 idle cash, 0.00% deployed.** ⚠⚠ **Its positive excess on every shorter window is the
  negative of VOO's return by construction — cash not falling while the index fell. Not alpha, with
  no mechanism to become alpha.** Full working in `weekly_review.md`.
- **ZERO open satellite positions; ledger and broker agree** (`grep -ci 'status: *open'` → 0; broker
  returns one row, the §2 core VOO 99.046311231 @ 706.74, §5-exempt and struck from the working
  list). §5.1–§5.4 **ABSENT, NOT PASSING.**
- ⚠⚠ **NO HIGH-WATER-MARK BACKFILL IS OWED FOR 2026-12-04.** No position → no `highest_close` and no
  `(as of …)` date to refresh. **Do not infer a missed backfill from an absent date on a position
  that does not exist.** `positions.md` is **+0 B** — Step 2's write had no target.
- **ONE order in the account's entire history**, re-pulled at both seats: the 2026-09-03 VOO core
  buy, `filled`. **Nothing closed, ever. Nothing in §7 limbo.** Loss streak 0 **structurally**.
- ⚠ **CORE −5.3018% (−$3,711.27 on a $69,999.99 basis) IS NOT A §5 EVENT.** §5 exempts core; §2 says
  core is not sold on news. **DO NOT SELL CORE.** **Widened** across today's three seats (−4.3708% →
  −4.8094% → **−5.3018%**), every step an index move.
- **§2 IN BAND, NO REBALANCE DUE MONDAY.** `core_in_band: true`, `rebalance_needed: false`. The
  **$1,113.38** delta is **distance to the 70% target, NOT a breach.** Floor breaks at VOO
  **562.5074** (−15.9521%), ceiling **908.6658** (+35.7697%) — re-solved from the raw share count and
  fixed $30,000, **unmoved because neither input moved.** ⚠ The floor is a fixed VOO *price*, so a
  falling index **shrinks** that margin (−16.7704% → −16.3869% → −15.9521% across today's seats).
- **FUNNEL: 340 theses, 0 accepted, 66 research dates**, 2026-09-01 → 2026-12-04 — **re-counted
  across the live file and all three archives (87+129+103+21), NOT incremented by arithmetic.** Six
  theses written 12-04 (`T-2026-12-04-01`…`-06`), **all six rejected.**
- ✅ **NOVEMBER MONTHLY ROLLOVER DONE AND ON TIME**; new archives
  `archive/research_log/2026-11.md`, `archive/journal/2026-11.md`. `trade_log.md` had no November
  entries. Sizes in carry-forward 8.
- ✅ `control.md` clean: `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`. `alerts.md` Open **(none)**,
  nothing SYSTEMIC. Selftest 5/5 at both seats. **No trading in either routine.**
- ✅ **ClickUp daily summary posted: task `1k61egqj15a`.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL ROUTINES FIRE ~59 MIN EARLY (exactly the EDT→EST delta).
   NEW AND WORSE THIS WEEK: IT HAS BROKEN THE ORDERING BETWEEN ROUTINES, NOT JUST EACH ROUTINE'S
   TIME.** Routine 5's prompt says it runs *"16:45 ET … after the close journal"*; it fired **15:45**
   and therefore ran **inside routine 4's hold**, before the 12-04 close entry existed. **Step 5 was
   told to read this week's `journal.md` and the week's last day was not in it.** ⚠⚠ **It also made two runs rewrite
   `state.md` and `journal.md` from the same parent commit — a hand-reconciled merge, i.e. a
   data-integrity risk the schedule created, not the agents.**
   Observed offsets: r1 08:00→07:01, r2 09:35→08:36 (53m59s pre-bell), r3 12:30→11:41,
   **r4 16:15→15:16 (measured 12-04 — the last untested leg, and the one that stamps
   `highest_close`)**, **r5 16:45→15:45 (measured; 11-20 and 11-27 also fired 15:46/15:45).**
   **Fix: anchor the schedule to `America/New_York`, not a fixed UTC instant.** ⚠⚠ **Routine 2 is the
   only run that opens positions and it has a MEASURED closed-market skip — the system is
   STRUCTURALLY INCAPABLE OF BUYING.** ⚠ Per `control.md` no schedule cause may be diagnosed from a
   timestamp; the evidence is the pattern across five routines over ~22 sessions. ⚠ **No ClickUp
   alert key covers this**, which is why `alerts.md` reads (none) while it has gone unactioned ~11
   sessions. **A fifth key, or a schedule-sanity check in `selftest.py`, would make it loud.**
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD; BIDIRECTIONAL DEFECT.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat falls into
   Step 2's "get today's official close." A mark too high → §5.4 sells a position that never fell
   10% (visible); too low → **§5.4 never fires on one that did** (silent), the worse failure.
   **Fix: stamp only when `is_open: false` AND both `clock` dates carry today; make `is_open: true`
   an explicit abort-Step-2 branch**, as routine 2 already has — **r2's version produced 12-04's
   correct pre-bell skip, so the pattern is proven in this codebase.** ⚠ **Seven seats have papered
   over it by holding to the close by hand — a workaround re-invented daily from prose, not a fix.**
   ⚠⚠ **The workaround has its own rough edge, measured on 12-04: the insurance commit r4 makes
   before waiting necessarily writes MID-SESSION sleeve percentages into the one machine-parsed
   block in this repo** (`0d5cd03` carried `core_pct: 68.82` stamped at 15:16 with `last_run` reading
   "IN PROGRESS"). Had that session died during the 57-minute wait, Monday would have loaded intraday
   numbers from a field read mechanically, protected only by prose. **Cheap fix: write those fields
   as `pending` in the insurance commit.**
3. ⚠⚠ **A PARTIAL BAR DRIFTS BETWEEN PULLS — AND THE 12-04 DRIFT PATH CROSSES ZERO WITHIN ONE
   SESSION, WHICH IS WHY THE TWO SEATS DISAGREED ABOUT "TODAY'S GAP".** Four pulls of the SAME
   session against the SAME settled close (**669.27**):
   **15:15** `c` **668.58** / `v` 35,728 / `n` 837 → gap **−0.690** *(r4's reading)*
   **15:46** `c` **669.18** / `v` 39,158 / `n` 935 → gap **−0.090** *(r5's reading)*
   **15:50** `c` **669.40** / `v` 39,388 / `n` 939 → gap **+0.130**
   **16:03/16:16 settled** `c` **669.27** / `v` 44,900 / `n` 1,039.
   ⚠⚠ **Neither seat was wrong; "the gap" is not a per-day scalar.** Its **sign depends on when you
   pull**, and over 35 minutes the drift range was **0.82** (668.58 → 669.40). ⚠ So *"a partial bar
   is structurally identical to a settled one"* is true **within one pull** and **false across two** —
   a two-pull diff IS a discriminator, which the corpus had recorded as non-existent. ⚠ **`clock`
   remains the correct gate** (one call, no wait); two pulls is a fallback, not a replacement.
   ⚠⚠ **NO VOLUME THRESHOLD WORKS, PROVEN BY MEASUREMENT: at 15:46 the partial already carried
   87.2% of the session's FINAL volume** (39,158 of 44,900), and at 15:15 it carried 79.6%. ⚠ The
   "220,850-share mean full session" in the 11-30 journal is not this month's regime — the last five
   full sessions printed **85,472 / 79,883 / 49,076 / 43,763 / 44,900.**
   **Partial-minus-settled gaps across days, seven: +2.135 / +2.430 / +2.170 / +0.10 / +1.670 /
   −0.570 / and 12-04's path above — NOT constant, NOT converging, NOT single-signed, and now
   NOT EVEN SINGLE-SIGNED WITHIN ONE DAY.**
4. ⚠ **`--adjustment all` IS a true total-return series — RE-CONFIRMED BY AN INDEPENDENT ROUTE.**
   adj/raw is piecewise constant and steps at exactly the **four declared ex-dates**
   (2025-12-22 · 2026-03-27 · 2026-06-26 · 2026-09-28); cumulative drag at the series start
   **1.1517%**. The 11-13 and 11-20 reviews' claimed "defect" does not exist and 11-27's retraction
   stands. ⚠⚠ **The uncancelled defect remains: the paper broker NEVER CREDITS DISTRIBUTIONS.** `cash`
   is exactly **30000**, `accrued_fees` **0**, and the **$180.52** owed on the 2026-09-28 ex-date
   (1.8226 × 99.046311231 sh) was never paid. Against a TR benchmark the core is structurally short
   **~1.07%/yr**. **Only the human can fix the account; a run must keep reporting it inside the core
   number.**
5. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write.** Instances: 10-20, 10-28, 11-11, 11-12, 12-02 ×2, 12-03, 12-04 ×4 —
   including r4's §2 floor margin, which **NARROWED a third time** on 12-04 and had to be recomputed
   at each seat rather than carried. ⚠ **A number that lands close is indistinguishable from one that
   is correct**, and **a precise self-reference is a fixed point** — put a byte count outside the file.
6. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED** (no position has ever carried one). First-stamp basis
   rule, eight times supported: official `bars --adjustment all` closes only, **one basis, one call;
   re-pull the window and take the max from that pull.** **Never** `current_price`, **never**
   `lastday_price`, **never** a bar pulled while `is_open: true`.
   - **Endpoint gaps (`positions` endpoint vs official close), eight:** −0.02, −0.25, −0.31, −0.475,
     +0.025, +0.280, +0.050, **−0.5073** (12-04 `current_price` 668.7627 vs 669.27 — **the largest
     magnitude in the series in either direction, ranked against all seven priors before being
     called largest**).
   - ⚠ **`lastday_price` 679.48 vs the official 12-03 close 679.43 (+$0.050) was re-read at four
     seats on 12-04 and counted ONCE.** Do not grow a series by re-reading a static field.
   - ⚠ **The close is the stable field.** From r4's single post-bell pull: **12-03** identical on all
     three fields (679.43 / 43,763 / 1,764); **12-02** identical on a **fifth** consecutive pull
     (679.145 / 49,076 / 1,394); **12-01** still holds revised `v` 79,883 / `n` 2,030 with `c`
     679.58. **Bar revision is NOT universal.**
   - ⚠ **The 2026-09-28 VOO ex-dividend silently multiplied every prior close by 0.997432** —
     `highest_close` and the close it is compared against must share one adjustment basis or §5.4
     fires on a phantom drawdown.
   - ⚠ **Occurrence counts for this field disagree across sources — 196 (11-27 review), 161
     (state.md), 166 (measured at the r5 seat). COUNT IT YOURSELF.**
   - **OFFICIAL CLOSES, one pull at 16:16:** 12-04 **669.27** · 12-03 **679.43** · 12-02 **679.145**
     · 12-01 **679.58** · 11-30 **672.82** · 11-27 **670.00** · 11-25 **658.735**.
   - **MONDAY'S BENCHMARK LEG, from the script on the settled bar:** `move --symbol VOO --sessions 5`
     → **11-27 670.00 → 12-04 669.27 = −0.11%**, `priced_in: false`. ⚠⚠ **THE LEFT EDGE MOVED** —
     11-25 (658.735) rolled off, so the leg fell from **+3.1416%** to **−0.11%** in one session **on
     the anchor, not on the index.** Check the left edge before reading any `priced_in` flip as news.
7. ⚠ **TWO RECORD GAPS, NEITHER RECOVERABLE: the 2026-11-06 weekly review never ran, and the
   2026-11-13 journal entry is missing** (found during the November rollover: 19 journal entries
   against 20 November sessions; `research_log.md` has that date's survey, so the research seat ran
   and the close seat's entry is what is absent). ⚠ **This is NOT a Friday pattern — October's gaps
   were 10-05 (Mon) and 10-29 (Thu).** Carried so the count is never quietly reconciled into looking
   complete.
8. ⚠⚠ **FOR THE HUMAN — CORPUS: THE PRESCRIBED ROLLOVER RAN AND IT WAS NOT ENOUGH.** `research_log.md`
   543,500 → ~120,006 B and `journal.md` 242,959 → 42,675 B. **But `positions.md` is ~400,000 B
   describing ZERO positions and `weekly_review.md` is ~470,096 B and is explicitly never archived.**
   Step 6 names only `research_log`/`trade_log`/`journal`, so **no run has standing to truncate the
   other two.** Unchanged asks: **(1)** a retention rule for `positions.md` (it is excluded from
   rollover on the premise that it "only holds open positions", false for all 120 days); **(2)** a
   code-enforced cap on `state.md`'s `last_run`; **(3)** a rollover or cap for `weekly_review.md`.
   ⚠ **The rejected theses are this system's most valuable output, which is why an agent must not
   trim its own research log beyond the prescribed rollover. Human's call.**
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
    source disclaimed its own mechanism in terms). ⚠⚠ **TREAT THE 340/0 FUNNEL AS UNINFORMATIVE
    UNTIL ROUTINE 2 FIRES INSIDE MARKET HOURS ONCE** — a disciplined filter and a broken execution
    path produce an **identical log**, and the flattering reading is the wrong default.
11. ⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE.** The
    branch is merged into `main` then deleted, so `git ls-remote --heads`, `git fetch <branch>` and
    `gh api .../git/ref/heads/<branch>` all legitimately 404 while the work is safe on `main`.
    **The only correct check is the CONTENT on `main`.** ⚠⚠ **12-04 adds the inverse hazard: `main`
    can carry a SIBLING run's commits that your branch lacks.** r4 found r5 already merged and had
    to `git merge origin/main` and reconcile `state.md` by hand. **Check `origin/main` for sibling
    work before assuming your commit is the tip.**
    ⚠⚠ **FOR THE HUMAN — `commit.py`'s PUSH PATH IS NOT SAFE WHEN TWO ROUTINES OVERLAP, MEASURED
    12-04.** Its docstring states *"the five routines never overlap"* — **the schedule fault has
    falsified that** (carry-forward 1). `do_push` runs `git pull --rebase origin <branch>` before
    pushing; with r4 and r5 both live on the same session branch, that rebase **replayed r5's
    IN-PROGRESS insurance commit on top of r4's completed commit**, hit a `state.md` conflict, and
    left the repo in a **conflicted detached-HEAD mid-rebase — while `commit.py` still reported
    `pushed: true` and `ok: true`.** ⚠⚠ **Pushing that local HEAD would have REGRESSED `main`,
    reverting `state.md` and `weekly_review.md` to a sibling run's mid-run snapshot.** Nothing was
    lost only because the content on `main` was checked before trusting the local tree. **Fixes:
    give each routine its own branch, and have `do_push` refuse to push a tree with an unresolved
    rebase or merge rather than reporting success.**
12. ⚠ **`positions.md`'s absent-seat ordinal runs on two irreconcilable schemes** (note chain
    89→90→91→93→94 vs the 2026-11-23 digest header's 103·104·105). **Flagged, not resolved** —
    silently renumbering a disputed counter destroys the evidence that it was disputed.
