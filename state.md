# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these
files. This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior
(`alpaca.py buy` refuses to submit while the circuit breaker is active). Keep the
`key: value` format exactly. Prose goes underneath.

⚠⚠ **KEEP `last_run` AND `prior_run` TO ONE SENTENCE EACH.** Compacted from 324 KB on 11-13,
regrew ×7.8, compacted 11-20, regrew ×1.9 by 12-01 (18,202 B). The 11-27 review flagged this as
recurring error 8 and asked the human for a hard cap, **unactioned for ten runs**. A value
needing a paragraph belongs in `journal.md`.

```
last_run: 2026-12-02 08:35 ET 2-market-open-execution — selftest 5/5 exit 0, MARKET CLOSED (pre-market, fired ~59 min early), so §7 barred all order placement and the run logged a skip per Step 1; plan was FRESH (plan_date = today, staleness gate passed) but carried ZERO intents, ledger and Alpaca agreed on zero satellite positions, core in band 69.22%, breaker INACTIVE, zero orders placed.
prior_run: 2026-12-02 07:01 ET 1-premarket-research — selftest 5/5 exit 0, five theses written and ALL FIVE REJECTED on the merits, zero BUY/SELL/REBALANCE intents, plan_today.md dated 2026-12-02.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.22
satellite_pct: 0.0
cash_pct: 30.78
open_thesis_ids: none
```

---

## Where things stand (2026-12-02, market-open execution — SKIPPED, MARKET CLOSED)

- ⚠⚠ **MARKET CLOSED AT THIS SEAT. NO ORDERS WERE PLACED, AND NONE COULD BE.** `clock`
  08:35:58: `is_open: false`, `next_open` **09:30**, `next_close` **16:00**, **both dated
  2026-12-02** — the pre-market signature, **not a holiday**. **§7 forbids trading when the
  market is closed**, which is a hard bar, not a preference. Step 1 of the routine prescribes
  exactly this branch: log the skip, commit, exit **successfully**.
  ⚠ **Read the DATES, not the boolean:** FALSE has three meanings (holiday, pre-market,
  post-bell), TRUE has one.
- ✅ **STALENESS GATE PASSED — AND IT IS THE CLOSED MARKET, NOT A STALE PLAN, THAT STOPPED
  THIS RUN.** `plan_date: 2026-12-02` = today in ET. The Step 2 gate did **not** fire and **no
  `stale-plan` alert was owed or posted.** The two failure modes look alike in a summary and are
  not the same thing; next run should not read this skip as a missing plan.
- ✅ **NOTHING WAS FORGONE. The plan carried ZERO executable intents.** No BUY intents (five
  theses, all five rejected), no SELL intents (no operand — zero open positions), no rebalance
  intent. **Even against an open market this run's order count would have been zero**, so the
  early firing cost **nothing today**. ⚠ **That is today's luck, not a property of the fault** —
  see Carry forward 1.
- ✅ **LEDGER RECONCILED AT THIS SEAT, AGREES.** `grep -ci 'status: *open'` on `positions.md` →
  **0** (the 5 `highest_close` hits are all **template//prose lines**, none a position block).
  Live `positions` returns **one row**: VOO 99.046311231 sh @ 706.74 — the §2 core, **§5-exempt**.
  **No discrepancy, so nothing was traded on top of a ledger known to be wrong.**
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING.** Zero satellite positions means no invalidation
  string, no `timing_window`, no `entry_price`, no `highest_close` exists. **Absent is a third
  state**, distinct from current-and-unchanged and from stale; the §5 machinery remains
  **unexecuted code**. No absent-streak number is asserted — the inherited counter is known to be
  drifting and was not re-derived here.
- **§2 IN BAND, NO REBALANCE (Step 7 ran and returned nothing to do).** core **69.22%** /
  satellite **0.0%** / cash **30.78%**; `core_in_band: true`, `rebalance_needed: false`. Equity
  **$97,470.35** = core **$67,470.347211** (× **681.20**, a **pre-market print**) + **$30,000.00**.
  The **$758.90** `rebalance_delta` is distance to the 70% **target, NOT a breach** — §2
  rebalances on *leaving the 65–75% band*. **NO REBALANCE WAS DUE.**
- ⚠ **CORE −3.614% unrealized (−$2,529.642788) IS NOT A §5 EVENT.** §5 exempts core outright and
  §2 says core is not sold on news. **DO NOT SELL CORE.**
- **Step 3 core bootstrap: SKIPPED CORRECTLY.** `core_established: true` — that path never runs
  again on this account.
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-02)` → **2026-11-30**
  (imported from `common.py`) = inherited `week_of`. **No reset owed.** Day 3, **full §6 cap of 3
  available, 0 spent** — not a cost and not a reason to spend it.
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed).
  Notes carry only the standing "manual Run now is indistinguishable from scheduled" line.
  `alerts.md` Open **(none)**. **No ClickUp alert owed** — a closed market is **not** one of the
  four alert triggers, and inventing a fifth would break the dedupe contract.

## What this run did

Selftest; read `strategy.md` in full, `control.md`, `state.md`, `plan_today.md` (incl. `plan_date`
and the intents section), `positions.md` (status audit), `trade_log.md`, `research_log.md`
verdicts, `alerts.md`; pulled `clock`, `account`, `positions`, `sleeves`; re-derived `week_anchor`
from `common.py`. **Placed no orders.** No `move` call was spent — with zero BUY intents there is
no candidate to re-price, and §4's priced-in check has no subject.

- **Step 0 selftest: PASSED 5/5, exit 0.**
- **Step 1 market check: CLOSED (pre-market, not a holiday)** → **skip branch taken.**
- **Step 2 staleness gate: PASSED**, plan dated today. No alert.
- **Step 3 core bootstrap: skipped**, `core_established: true`.
- **Step 4 exits: NO OPERAND** — zero open satellite positions.
- **Step 5/6 buys: NO INTENTS** to re-validate or execute.
- **Step 7 rebalance: ran, IN BAND, nothing due.**
- **Step 8 commit:** this file rewritten and **deliberately SHRUNK**; `positions.md`,
  `research_log.md`, `trade_log.md` **untouched (+0 B)** — no fills, no intents, nothing to log,
  and appending a "nothing to manage" block is the exact failure the retention ask names.

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — THE SCHEDULE FAULT IS NOW OBSERVED COSTING ROUTINE 2 ITS ENTIRE JOB.
   THE AGENT MUST NOT SELF-SERVICE IT.** All four routines fire ~**59 min early** and the offset
   is **exactly the EDT→EST delta**. Modelling each slot as *set in EDT, fired at the same UTC
   instant under EST* predicts r1 08:00→**07:00** (obs 07:01 today), r2 09:35→**08:35** (**obs
   08:35:58 today — within 2 minutes, second direct confirmation**), r3 12:30→**11:30** (obs
   11:42), r4 16:15→**15:15** (obs 15:15). **Candidate fix: anchor the schedule to
   `America/New_York` instead of a fixed UTC instant.**
   ⚠⚠ **NEW TODAY — THE COST IS NO LONGER HYPOTHETICAL FOR r2.** Previously logged as "a
   gate-passing BUY intent would be silently discarded"; today r2 **actually fired into a closed
   market and was barred from placing any order by §7.** It survived only because the plan
   carried zero intents. **r2 is the only run that opens positions, and as scheduled it cannot
   open one** — any day the pre-market run accepts a thesis, that trade is lost, and the Step 2
   staleness gate correctly kills it the next morning. **The window is 55 minutes; the fix is a
   timezone field.**
   ⚠ Per `control.md` a manual "Run now" is indistinguishable from a scheduled run, so **no
   single timestamp is diagnosable**; the evidence is the **pattern across four routines over ~18
   sessions.** **Strong inference. No seat may re-schedule itself.**
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 STILL HAS NO SESSION-OVER GUARD IN ITS PROMPT.** Its only
   market-state branch is the holiday one keyed on `is_open: false`, so a mid-session seat reads
   `is_open: true` and **falls through into Step 2.** **Fix: stamp only when `is_open: false` AND
   both `clock` date fields carry today; make `is_open: true` an explicit abort-Step-2 branch.**
   ⚠ On 12-01 a voluntary hold substituted for the guard — **a mitigation every seat must
   re-derive is not a guard.**
   ⚠ **Note the asymmetry worth fixing in the same pass:** routine 2 **has** a closed-market
   branch and it worked today; routine 4 does not.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, TENTH ASK, NONE ACTIONED.** Bytes at this seat:
   `research_log.md` **473,401 B** (largest by growth rate), `weekly_review.md` **441,537 B**
   (never archived), `positions.md` **399,994 B** holding **ZERO** open positions, `journal.md`
   **217,412 B**. **This run's honest ledger: every append-only file untouched, this file shrunk —
   the net direction of the corpus was DOWN for the first time in the series.** ⚠⚠ That was
   **free** here (no fills, no theses); it is **not** a precedent that the trimming question is
   solved. **The rejected theses are the most valuable thing here, which is exactly why the
   retention question cannot be answered by an agent trimming its own log. Human's call.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. OPEN ESCALATION; NO SEAT
   MAY LOWER A BAR.** §4 says *"moved more than 4% over the last five sessions **on this news**"*,
   but the filter measures neither "on this news" nor anything relative. **Both failure directions
   are observed: (a) false positives, 12-01** — anchored on the 11-20 trough, **VOO itself read
   `priced_in: true` at +5.95%** and six of seven rejects moved LESS than the index and were
   flagged anyway; **(b) true positives, 12-02** — anchor rolled out (VOO +2.34%,
   `priced_in: false`) and the day's six rejects were **+3.48pp to +14.89pp OVER the index.**
   **Candidate fix: test the candidate's move MINUS VOO's over the identical window** — it would
   have rejected all six of 12-02's names too, i.e. **it discriminates rather than loosening.**
   ⚠ **§4 as written decides every rejection; the relative column is evidence, never the test.**
   ⚠ A `priced_in` flip can be the **anchor moving** rather than news — check the left edge first.
   ⚠ `session_move` calls `get_bars(symbol, sessions+1)`, so `--sessions 5` spans **six closes /
   five intervals.**
5. ⚠⚠ **`highest_close` IS STILL ENTIRELY UNSTAMPED, AND THE BASIS RULE FOR THE FIRST STAMP IS
   UNCHANGED AND THRICE-SUPPORTED.** Official `bars --adjustment all` closes only, **one basis,
   one call; re-pull the whole window each run and take the max from that single pull.** **Never**
   `positions.current_price`, **never** `positions.lastday_price`, **never** a bar pulled while
   `is_open: true`. ⚠ **Reconfirmed at this seat:** today's pre-market `lastday_price` **679.33**
   vs the official 12-01 bar close **679.58** — a **−$0.25** gap on a **settled** session, against
   **$0.02** on 11-30, so **the gap is not a constant.** Also: the 12-01 settled bar was revised
   after routine 4 read it (`c` unchanged, `v` and `n` both fell), so **the close is the stable
   field and volume/print count are not**; and the 09-28 VOO ex-dividend silently multiplied every
   prior close by **0.997432** with no field announcing it. **Record the basis with the mark.**
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   Applied at this seat: the band edges and `week_anchor` were **re-derived from inputs**, not
   inherited; **"§5 passed" was computed and rejected** in favour of "§5 absent"; and **"the plan
   was stale" was computed and rejected** in favour of the true and narrower "the market was
   closed". ⚠ **A number that lands close is indistinguishable from one that is correct.**
7. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
   **Not recoverable.** Carried so the count is never quietly reconciled.
8. **THE FUNNEL: 329 theses, 0 accepted, 64 research dates — INHERITED FROM 12-02's 07:01 SEAT,
   WHICH COUNTED IT, AND NOT RE-COUNTED HERE.** No theses were written at this seat, so the count
   cannot have changed; **a re-count was not spent.** Counted across `research_log.md` **plus**
   `archive/research_log/2026-09.md` and `2026-10.md` (the live file alone understates badly),
   span **2026-09-01 → 2026-12-02**, **ZERO `ACCEPTED`** — the single `ACCEPTED` grep hit is the
   **template line**. ⚠⚠ **Never increment this by arithmetic: a 12-01 draft did and was wrong,
   because the inherited figure already included that day's five.** MU (`T-2026-11-25-01`) remains
   the only four-part-complete sourced thesis this account has produced.
