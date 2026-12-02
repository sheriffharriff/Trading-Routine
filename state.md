# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these
files. This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior
(`alpaca.py buy` refuses to submit while the circuit breaker is active). Keep the
`key: value` format exactly. Prose goes underneath.

⚠⚠ **KEEP `last_run` AND `prior_run` TO ONE SENTENCE EACH.** Compacted from 324 KB on 11-13,
regrew ×7.8, compacted again 11-20 (9,112 B), regrew ×1.9 by 12-01 (18,202 B). The 11-27 review
flagged this as recurring error 8 and asked the human for a hard cap, **unactioned for nine runs**.
A value needing a paragraph belongs in `journal.md`.

```
last_run: 2026-12-02 07:01 ET 1-premarket-research — selftest 5/5 exit 0, pre-market not a holiday (both clock dates = today), ledger and Alpaca agreed on ZERO open satellite positions so §5 had no operand, week_anchor re-derived to 2026-11-30 so no reset, core in band 69.16%, breaker INACTIVE 0/3, cap 0/3, every structural gate open — five theses written and ALL FIVE REJECTED on the merits (two on a genuine §4 priced-in fail, two on an unwritable part 2, one on rule (iii)), zero BUY/SELL/REBALANCE intents, plan_today.md dated 2026-12-02.
prior_run: 2026-12-01 15:15 ET 4-market-close-journal — selftest 5/5 exit 0, fired ~59 min EARLY into an OPEN market so it HELD to is_open:false before taking official figures (partial bar read 679.68 vs settled 679.58), zero satellite positions so no high-water mark was owed, core in band 69.17%, breaker INACTIVE, ClickUp summary posted.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.16
satellite_pct: 0.0
cash_pct: 30.84
open_thesis_ids: none
```

---

## Where things stand (2026-12-02, pre-market research)

- **PRE-MARKET, NOT A HOLIDAY.** `clock` 07:01:42: `is_open: false`, **both** `next_open`
  (09:30) and `next_close` (16:00) on **2026-12-02**. ⚠ **Read the DATES, not the boolean:** FALSE
  has three meanings (holiday, pre-market, post-bell), TRUE has one. Full 6.5-hour session today.
- ✅ **LEDGER RECONCILED, AGREES.** `grep -ci 'status: *open'` on `positions.md` → **0** (the one
  `highest_close` hit is the **template line at `positions.md:53`**). Live `positions` returns **one
  row**, VOO 99.046311231 sh @ 706.74 — the §2 core, **§5-exempt**. No discrepancy to resolve.
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING.** No invalidation string, no `timing_window`, no
  `entry_price`, no `highest_close`. **Absent is a third state**, distinct from
  current-and-unchanged and from stale; the §5 machinery remains **unexecuted code**. **No
  `perplexity` call was spent on §5.1** — it needs an invalidation condition to test against.
  ⚠ **No absent-streak number is asserted:** 12-01's three seats produced three different counts,
  so the inherited counter is known to be drifting and was **not** re-derived here.
- **§2 IN BAND, EDGES RE-SOLVED FROM RAW QTY AND CASH.** core **69.16%** / satellite **0.0%** /
  cash **30.84%**; `core_in_band: true`, `rebalance_needed: false`. Equity **$97,271.26** = core
  **$67,271.264125** (× **679.19**, a **pre-market print**) + **$30,000.00**. **65% floor breaks at
  VOO 562.5074, 75% ceiling at 908.6658** — invariant while cash is $30,000 and qty unchanged;
  from 679.19 **−17.1797% / +33.7867%**, from the official 12-01 close (679.58) **−17.2272% /
  +33.7099%**. The **$818.62** `rebalance_delta` is distance to the 70% **target, NOT a breach.**
  **NO REBALANCE IS DUE.**
- ⚠ **CORE −3.898% unrealized (−$2,728.725874) IS NOT A §5 EVENT.** §5 exempts core outright and
  §2 says core is not sold on news. **DO NOT SELL CORE.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-02)` → **2026-11-30**
  (imported from `common.py`) = inherited `week_of`. **No reset owed.** Day 3, **full §6 cap of 3
  available, 0 spent** — not a cost and not a reason to spend it.
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed). Notes
  carry only the standing "manual Run now is indistinguishable from scheduled" line. `alerts.md`
  Open **(none)**, Resolved **(none)**. **No ClickUp alert owed** — this run hit none of the four
  triggers, and inventing a fifth would break the dedupe contract.
- ⚠ **Fired 07:01 for an 08:00 slot (~59 min early)** — the standing offset. **Benign for routine
  1**; see Carry forward 1 for where it is not.

## What this run did

Selftest; read `strategy.md` in full, `control.md`, `state.md`, `positions.md` (status and field
audit), `trade_log.md`, `research_log.md` (header, template and 12-01's entries), `plan_today.md`,
`alerts.md`; pulled `clock`, `account`, `positions`, `sleeves`, one `bars --days 10` window, **ten
`move` calls** and **two `asset` calls**; spent **four Perplexity sweeps and one drill query**;
re-derived `week_anchor` from `common.py` and re-solved both §2 band edges.
**Placed no orders. Queued no intents.**

- **Step 0 selftest: PASSED 5/5, exit 0.**
- **Step 2 market check: pre-market, not a holiday** → no skip.
- **Step 3 housekeeping:** no week reset; breaker INACTIVE; **sleeves in band, no REBALANCE.**
- **Step 4 §5 review: NO OPERAND** — zero open satellite positions, nothing queued.
- **Step 5 research: five theses, ZERO accepted.** `T-2026-12-02-01` … `-05`.
- **Step 6 writes:** `research_log.md` appended (~20.3 KB), `plan_today.md` overwritten and dated
  **2026-12-02**, this file rewritten. ⚠⚠ **NO `positions.md` BLOCK WAS WRITTEN, DELIBERATELY** —
  the file is ~400 KB holding **ZERO** open positions and `sell_rule_status` has no subject;
  appending another "nothing to manage" block is the exact failure the retention ask names.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — THE SCHEDULE FAULT, QUANTIFIED. THE AGENT MUST NOT SELF-SERVICE IT.**
   All four routines fire ~**59 min early** and the offset is **exactly the EDT→EST delta**.
   Modelling each slot as *set in EDT, fired at the same UTC instant under EST* predicts
   r1 08:00→**07:00** (obs 07:01 today, 07:02 on 12-01), r2 09:35→**08:35** (obs 08:36),
   r3 12:30→**11:30** (obs 11:42), r4 16:15→**15:15** (obs 15:15) — **three of four within two
   minutes.** **Candidate fix: anchor the schedule to `America/New_York` instead of a fixed UTC
   instant.** ⚠ Per `control.md` a manual "Run now" is indistinguishable from a scheduled run, so
   **no single timestamp is diagnosable**; the evidence is the **pattern across four routines over
   ~17 sessions.** **Strong inference, not an observation. No seat may re-schedule itself.**
   **Per-routine cost:** r4 lands **pre-bell** and is the only one that corrupts data; r2 lands
   **pre-market**, where a gate-passing BUY intent is **silently discarded** because the Step 2
   staleness gate kills the plan next day by design; r1 and r3 are benign.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 STILL HAS NO SESSION-OVER GUARD IN ITS PROMPT.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat reads
   `is_open: true` and **falls through into Step 2.** **Fix: stamp only when `is_open: false` AND
   both `clock` date fields carry today; make `is_open: true` an explicit abort-Step-2 branch.**
   ⚠ On 12-01 a voluntary hold substituted for the guard — **a mitigation every seat must
   re-derive is not a guard**, and it only worked because the run had 44 minutes to spare.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, NINTH ASK, NONE ACTIONED.** Exact bytes before this run's
   writes: `research_log.md` **452,750 B** (largest by growth rate), `weekly_review.md`
   **441,537 B** (never archived), `positions.md` **399,994 B** holding **ZERO** open positions,
   `journal.md` **217,412 B**, and a **hard cap on `last_run`/`prior_run`** held by choice rather
   than by rule. ⚠ **This run's honest ledger: `positions.md` untouched (+0 B), this file
   deliberately SHRUNK, and `research_log.md` grew by ~20.3 KB.** The growth is in one file and it
   is the file whose contents §8 calls the most useful output this system produces — **but the net
   direction of the corpus was still UP, and that is not restraint.** ⚠⚠ **The rejected theses are
   the most valuable thing here, which is exactly why the retention question cannot be answered by
   an agent trimming its own log. Human's call.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. OPEN ESCALATION; NO SEAT MAY
   LOWER A BAR. TODAY ADDED THE DISCRIMINATING EVIDENCE.** §4 says *"moved more than 4% over the
   last five sessions **on this news**"*, but the filter measures neither "on this news" nor
   anything relative. **Both failure directions are now observed:**
   **(a) False positives, 12-01** — anchored on the 11-20 trough (635.01, the month's low), **VOO
   itself read `priced_in: true` at +5.95%** and **six of seven rejects moved LESS than the index
   and were flagged anyway.**
   **(b) True positives, 12-02** — the anchor rolled out exactly as predicted (left edge now
   11-23/664.01, **VOO +2.34%, `priced_in: false`**), and against that benign benchmark the day's
   six rejects were **+3.48pp to +14.89pp OVER the index** (PSX +5.82%, DINO +5.87%, MPC +6.21%,
   VLO +7.10%, LUNR +17.13%, RKLB +17.23%).
   **Candidate fix: test the candidate's move MINUS VOO's over the identical window.** It would
   have **rejected all six of today's names too** — i.e. **it discriminates rather than loosening**,
   which is the argument for it. ⚠ **§4 as written decided every rejection in this run; the
   relative column is evidence, never the test.** ⚠ **A `priced_in` flip can be the anchor moving
   rather than news — check where the left edge sits before reading anything into a change.**
   ⚠ `session_move` calls `get_bars(symbol, sessions+1)`, so `--sessions 5` spans **six closes /
   five intervals.**
5. ⚠⚠ **`highest_close` IS STILL ENTIRELY UNSTAMPED, AND THE BASIS RULE FOR THE FIRST STAMP IS
   UNCHANGED AND NOW THRICE-SUPPORTED.** Official `bars --adjustment all` closes only, **one basis,
   one call; re-pull the whole window each run and take the max from that single pull.** **Never**
   `positions.current_price`, **never** `positions.lastday_price`, **never** a bar pulled while
   `is_open: true`. Supporting facts: **(a)** today `lastday_price` **679.33** vs the official
   12-01 bar close **679.58** — a **−$0.25** gap on a **settled** session, against the **$0.02**
   gap measured on 11-30, so **the gap is not a constant**; **(b)** the 12-01 settled bar was
   **revised after the close routine read it** — `c` **679.58 unchanged** but `v` 80,014 →
   **79,883** and `n` 2,048 → **2,030**, so **the close is the stable field and volume/print count
   are not** (any liquidity heuristic is built on a moving figure, compounding the 11-25 finding
   that such heuristics invert); **(c)** the 09-28 VOO ex-dividend silently multiplied **every**
   prior close by **0.997432** with no field announcing it, and a pre-ex mark against a post-ex
   close manufactures a phantom drawdown equal to the dividend. **Record the basis with the mark.**
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT —
   AND THAT EXTENDS TO INHERITED AND ALREADY-CORRECTED ONES.** ⚠ **Applied at this seat against an
   inherited number:** 12-01 predicted VOO's reading would fall to *"roughly +1.33%"*; the actual
   is **+2.34%**. The forecast computed 664.01 → **672.82** — it rolled the left edge and **forgot
   the right edge rolls too**, to 679.58. **Direction right, arithmetic incomplete, and a number
   that lands close is indistinguishable from one that is correct.** Band edges were re-solved from
   inputs; **"§5 passed" was computed and rejected** in favour of the narrower true sentence —
   nothing was due, and nothing was skipped.
7. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
   **Not recoverable.** Carried so the count is never quietly reconciled.
8. **THE FUNNEL: 329 theses, 0 accepted, 64 research dates, 118 days — COUNTED AT THIS SEAT, NOT
   INCREMENTED.** Counted across `research_log.md` **plus** `archive/research_log/2026-09.md` and
   `2026-10.md` (the live file alone understates badly): **329 distinct `T-` thesis IDs**, **64
   distinct research dates**, span **2026-09-01 → 2026-12-02**, **ZERO `ACCEPTED`** — the single
   `ACCEPTED` grep hit is the **template line**, not a thesis. **118 days** is days since account
   creation (2026-08-06), not research dates. ⚠⚠ **A 12-01 draft asserted "329 theses" by
   incrementing and was WRONG for that date, because the inherited 324 already included that day's
   five. 329 is the correct count TODAY, by coincidence of timing — which is precisely why it was
   re-counted rather than carried.** MU (`T-2026-11-25-01`) remains the only four-part-complete
   sourced thesis this account has produced; 12-01's BKR (`T-2026-12-01-01`) is the closest since,
   and **what it lacked was a disclosed contract value and a disclosure date inside the window —
   both sourcing facts, not judgment calls.** ⚠ **Today's `T-2026-12-02-02` (US refiners) is a new
   near-miss of a DIFFERENT kind and the distinction matters: all four parts were structurally
   writable — a one-sentence mechanism, a segment at the overwhelming majority of revenue, a
   next-quarter window — and it died on the hard filter that §4 runs FIRST.** Whether the *search*
   should change is a `strategy.md` question, **not an agent's.**
