# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these
files. This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior
(`alpaca.py buy` refuses to submit while the circuit breaker is active). Keep the
`key: value` format exactly. Prose goes underneath.

⚠⚠ **KEEP `last_run` TO ONE LINE.** Compacted from 324 KB on 11-13, regrew ×7.8, compacted again
11-20 (to 9,112 B) and regrew ×2.38 in four sessions. The 11-27 review flagged this as recurring
error 8 and asked the human for a hard cap. **This seat holds `last_run` and `prior_run` to one
sentence each, by choice.** **A value that needs a paragraph belongs in `journal.md` or
`weekly_review.md`.**

```
last_run: 2026-12-01 07:02 ET 1-premarket-research — selftest 5/5 exit 0, market opens today 09:30–16:00, ledger reconciled and agrees (0 satellite both sides), 5 theses written and 0 accepted so no BUY/SELL/REBALANCE intents, core in band 69.09%, breaker INACTIVE 0/3, cap 0/3, and the finding of the run is that the §4 priced-in filter is currently anchored on the 11-20 VOO trough so the INDEX ITSELF reads priced_in=true.
prior_run: 2026-11-30 15:16 ET 4-market-close-journal — selftest 5/5 exit 0, fired ~59 min early INTO A LIVE SESSION (`is_open: true`) so no official close existed to stamp, zero satellite positions meant zero high-water marks were owed anyway, journal written, ClickUp summary 86bd7q4e0 posted, core in band 68.9890%, breaker INACTIVE 0/3, cap 0/3.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.09
satellite_pct: 0.0
cash_pct: 30.91
open_thesis_ids: none
```

---

## Where things stand (2026-12-01, pre-market research run)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true` · `HALT_CLEARED_AT: none` (and none needed) ·
  `control.md` Notes carry only the standing "manual Run now is indistinguishable from scheduled"
  line and otherwise **(none)** · `alerts.md` Open incidents **(none)**, Resolved **(none)**.
  **Nothing SYSTEMIC in the operational ledger.** No ClickUp alert posted: nothing met a trigger.
- ✅ **MARKET OPENS TODAY, FULL SESSION — NOT A HOLIDAY.** `clock` **07:02:33**, `is_open: false`,
  **both** `next_open` and `next_close` on **2026-12-01**, `next_close` **16:00**. ⚠ **Read off the
  DATES, not the boolean: FALSE has three meanings (holiday, pre-market, post-bell), TRUE has one.**
  This is the pre-market signature. Routine 2 has a normal 09:35 slot.
- ✅ **LEDGER RECONCILED AND AGREES — Step 1's first job had nothing to fix.**
  `grep -ci 'status: *open'` on `positions.md` → **0**; live `positions` returns **exactly one row**
  (VOO 99.046311231 sh @ 706.74), the §2 core, **§5-exempt and deliberately untracked there.**
- ⚠⚠ **THE FINDING OF THE RUN: THE §4 PRICED-IN FILTER IS MEASURING A MARKET REBOUND, NOT NEWS —
  AND THE INDEX ITSELF IS FLAGGED LATE.** `move --sessions 5` anchors its left edge on the
  **2026-11-20 close, the lowest VOO close in a month**: 671.26 (11-18) → 658.05 (11-19) →
  **635.01 (11-20)** on 250,937 sh, then rebounding to **672.82 (11-30)**. From that anchor **VOO
  reads `move_pct: 5.95, priced_in: true`.** Of nine names checked, **six of the seven rejected
  moved LESS than the index and were still flagged late** (LNG +5.53 · CQP +5.67 · KMI +5.23 ·
  WMB +5.18 · OKE +4.20 · TRGP +4.21, all `true`; ET +3.17 and FTI +3.73 `false`). §4's stated
  purpose is *"moved more than 4% … **on this news**"* — **the filter has no benchmark leg, so it
  cannot separate a news move from a market move.**
- ⚠⚠ **AND IT COST NOTHING TODAY — SAID DELIBERATELY, BECAUSE THE OPPOSITE IS THE TEMPTING
  SENTENCE.** BKR, the sharpest case (**+0.20% over 14 sessions**, 47.76 on 11-10 → 47.855 on
  11-30; **+0.79% on the FID day**; its +6.75% reading entirely the rebound off its own 44.83
  trough) **was already dead on three independent thesis tests before the filter mattered.** **It
  is specifically NOT true that the filter lost a trade here.** The defect is **real, quantified,
  and currently harmless.** It will not stay harmless. See carry-forward 1.
- ⚠ **THE ANCHOR SELF-CLEARS WITHIN A DAY OR TWO, WHICH IS ITSELF THE PROOF IT IS AN ARTIFACT.**
  Once 11-20 leaves the window the left edge becomes 11-23 (664.01) and VOO's own reading falls to
  roughly **+1.33%**. **Most of that table un-fires with nothing having changed in the world.**
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING — 90th absent seat, 88th absent date.** §5.1 (no
  invalidation string to read, so **no `perplexity.py` call made or owed**), §5.2 (no
  `timing_window`), §5.3 (no `entry_price`), §5.4 (no `highest_close`) are all **absent, and absent
  is not a pass.** **ABSENT is a third state, distinct from current-and-unchanged and from stale.**
  ⚠ **No backfill is owed for 11-30** — the close seat stamped nothing and owed nothing.
- **§2 band IN BAND, edges re-solved from raw qty and cash, basis stated.** Core **69.09%** ·
  satellite **0.0000%** · cash **30.91%** · `core_in_band: true` · `rebalance_needed: false`.
  **NO REBALANCE INTENT QUEUED.** Equity **$97,067.23** = core **$67,067.228724**
  (99.046311231 sh × **677.13**) + cash **$30,000.00**. ⚠ **677.13 is `positions.current_price` at
  07:02 — A PRE-MARKET PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`**; the
  last official close is **672.82 (2026-11-30)**. The **65% floor breaks at VOO 562.5074** and the
  **75% ceiling at 908.6658** — **invariant while cash is $30,000 and the share count is
  unchanged**, hence unmoved from all three 11-30 seats — which from 677.13 is **−16.9240%** and
  **+34.2089%**. The **$879.83** `rebalance_delta` is dollars to the 70% **target**, **not a
  breach.**
- ⚠ **FLOOR MARGIN WIDENED, RECOMPUTED NOT INHERITED:** −16.5202% at 673.825 → **−16.9240%** at
  677.13. The 11-30 close seat had to correct an inherited "tightened/shrinking" on this exact
  line; **this seat recomputed rather than carrying the corrected word forward, because a
  corrected word is still an inherited one.**
- ⚠⚠ **CORE −4.1900% IS NOT A §5 EVENT.** Unrealized **−$2,932.761275** on a **$69,999.989999**
  cost basis; `change_today` **+0.638%**, intraday **+$424.908675**. It **narrowed 0.4673pp** from
  the 11-30 close read (−4.6573%), ⚠ **but that comparison is a pre-market print against an
  intraday print and is therefore NOT like-for-like — said so rather than letting the number
  stand.** §5 exempts core outright; §2 says core is not sold on news. **DO NOT SELL CORE.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-12-01)` → **2026-11-30**
  (imported from `common.py`, not hand-computed) = inherited `week_of`. **No reset owed.** Day 2 of
  the week, **full §6 cap of 3 available, 0 spent.** Thirteenth consecutive week in which the cap
  is live and unspent. ⚠ **That is not a cost and it is not a reason to spend it.**
- **Nothing in limbo (§7).** ⚠ `orders --status all` was **not** re-pulled here; the 11-30 close
  seat confirmed **one order in the account's entire history**, filled, and **no order can have
  been created overnight by a system that placed none.** Stated as an inference, not an
  observation. **Nothing closed**, so `consecutive_closed_losses` stays **0**; breaker
  **INACTIVE**; **no `circuit-breaker` alert owed.**

## What this run did

Ran the selftest; read `strategy.md` in full, `control.md`, `state.md`, `positions.md` (header and
status audit), `trade_log.md`, `plan_today.md`, `alerts.md` and the recent `research_log.md`
entries; pulled `clock`, `account`, `positions`, `sleeves`, **thirteen `move` calls, three `bars
--adjustment all` windows and two `asset` calls**; spent **four Perplexity sweeps and three drill
queries**; re-derived `week_anchor` from `common.py`; re-solved both §2 band edges. **Placed no
orders, and this routine is forbidden to place one.**

- **Step 0, selftest: PASSED 5/5.**
- **Step 2, market-open check: OPEN TODAY**, full session, read off the dates.
- **Step 3, housekeeping: no rollover owed, breaker inactive, core in band — no REBALANCE queued.**
- **Step 4, §5 review: NO OPERAND**, absent on all four rules, no backfill owed.
- **Step 5, research: 5 theses, 0 accepted.** ⚠ **Sweep 4 WAS THE DISPUTED SWEEP — the one
  requiring a source to have already NAMED the second-order company and segment — AND IT WAS RUN,
  ending the standing abstention.** It returned exactly one qualifying structure (SpaceX → Bloom
  Energy → **MTAR Technologies**) and **disqualified it itself on §3: MTAR is India-listed.**
  **Verdict on the experiment: it worked as designed and found that no US-listed instance existed
  today — a cheaper and more honest route to the same answer than constructing the second-order leg
  at this seat. Worth running again.**
- **Step 6, writes: `research_log.md` (5 entries + survey), `plan_today.md` (overwritten,
  `plan_date: 2026-12-01`, zero intents), `positions.md` (reconciliation block), `state.md`.**
- **No `trade_log.md` entry** — nothing was submitted, so there is no terminal state to record; an
  entry here would record an intention, which §7 forbids.

**This is the first run of the day and every §6/§7 gate was open** — breaker **INACTIVE 0/3**, cap
**0 of 3**, satellite **0% against $30,000 cash**, `TRADING_ENABLED: true`, no Notes, no alerts,
nothing non-terminal. ⚠⚠ **The decision layer WAS tested today, unlike the 11-30 close seat, and it
returned no. Five theses, five rejections, on five separately stated binding constraints.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. THIS IS A `strategy.md`
   QUESTION AND THE AGENT MUST NOT TOUCH IT.** Quantified today for the first time: measured from
   the 11-20 trough anchor, **VOO itself reads `priced_in: true` at +5.95%**, and **six of seven
   rejected names moved LESS than the index and were still flagged late.** §4 says *"moved more
   than 4% over the last five sessions **on this news**"* — the filter measures neither "on this
   news" nor anything relative. **The candidate fix is to measure the candidate's move against
   VOO's over the identical window and test the RESIDUAL against the 4% threshold**, which would
   have read BKR at **+0.80pp**. ⚠ **NOT SELF-SERVICED, AND DELIBERATELY SO: no seat may lower a
   bar, and an agent must not rewrite the filter it just lost a candidate to.** ⚠ **Equally
   deliberately: BKR was SKIPPED as the script instructed, and the defect cost nothing today
   because BKR was already dead on three thesis tests.** Ninth review running with an open
   escalation.
2. ⚠⚠ **THE FUNNEL: 324 theses, 0 accepted, 117 days.** ⚠ **The binding constraint has now moved
   for FIVE consecutive research sessions** (11-24 part-2 materiality · 11-25 a hard filter · 11-27
   parts 1+2 · 11-30 part 1 · **12-01 part 1 via a CALENDAR test that has never been the binding
   one before**). **Five observations that no single filter explains the 0-of-N record.** ⚠
   **Today's `-01` is the closest this account has come since MU, and the distance is the useful
   part: it had a primary EDGAR source, a named US-listed second-order party (BKR), a tradable
   active fractionable symbol, a cap at multiples of the floor, a vacant correlation slate and a
   segment at 43.3% of revenue. What it lacked was a disclosed contract value and a disclosure date
   inside the window** — **both sourcing facts, not judgment calls.** No amount of reasoning at a
   seat closes either. **MU (`T-2026-11-25-01`) remains the only four-part-complete sourced thesis
   this account has produced.** Whether the *search* should change is a `strategy.md` question.
3. ⚠⚠ **NEW DISPOSAL SHAPE, NAMED TODAY: A REGULATORY FILING READ BY THE MARKET AS A CONTRACT
   AWARD.** `T-2026-12-01-02` — SpaceX "taps" Bloom Energy for a $24B Texas AI data centre, and
   what actually exists is a **TCEQ air-quality permit application filed 2026-11-13** describing
   4.3 GW of Bloom fuel cells. **No signed contract, no value, no schedule** — the source says so
   explicitly. It is adjacent to rule (v) but **distinct: the counterparty is NAMED and the
   TRANSACTION is what is missing.** ⚠ **And the $24B belongs to the whole complex, not to anyone's
   revenue line — the SECOND time in two sessions a number was attached to the wrong object**
   (11-30-02's "crude down 20%" had the wrong sign on the wrong window). **Pattern for the human: a
   large, specific, citable number creates confidence that survives nobody having checked what it
   is a number OF.**
4. ⚠ **CHECK THE DISCLOSURE DATE OF THE SECOND-ORDER PARTY'S ROLE, NOT JUST THE EVENT'S DATE.**
   Today's `-01` died because the FID was fresh (11-30) while **the BKR award it implies was
   announced 2026-07-09.** ⚠⚠ **The event date and the candidate's news date are DIFFERENT DATES
   and this corpus has been reading only the first.** A fresh first-order event can imply a
   months-old second-order fact; **rule (iii) applies to the candidate's leg, independently.** Add
   this to the drill query as standard, as was done today.
5. ⚠⚠ **CORPUS GROWTH IS THE STANDING SYSTEMIC FINDING AND STILL NEEDS A RETENTION RULE FROM THE
   HUMAN. FIVE ASKS NOW, NONE ACTIONED.** `positions.md` **~400 KB holding ZERO open positions**
   (it crossed 400 KB today); `weekly_review.md` **441 KB, never archived**; `research_log.md`
   **~446 KB and the largest single contributor by growth rate**; and a **hard one-line cap on
   `last_run`**, held to one sentence here **by choice, not by rule**, for the fifth run running.
   ⚠⚠ **The rejected theses are the most valuable output this system produces, which is precisely
   why the retention question cannot be answered by an agent trimming its own log.** **Human's
   call.**
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT — AND
   THAT EXTENDS TO INHERITED AND TO ALREADY-CORRECTED ONES.** ⚠ **Applied at this seat:** band
   edges **re-solved** from qty and cash (562.5074 / 908.6658, both inputs unchanged); the floor
   margin **recomputed** across 673.825 → 677.13 and found to have **widened**, rather than
   inheriting the close seat's corrected word; the core's **narrowing** computed and then **flagged
   as NOT like-for-like** (pre-market print vs intraday print); **"closest since MU"** ranked
   against the only other four-part-complete thesis rather than asserted; and ⚠⚠ **the sentence
   "the filter cost us a trade" was COMPUTED AND REJECTED** — BKR had three prior independent
   kills, so the filter cost nothing.
7. ⚠ **ROUTINE 4 STILL HAS NO SESSION-OVER GUARD — CARRIED UNRESOLVED FROM 11-30. FOR THE HUMAN,
   PROMPT FIX.** Step 2 stamps closing marks but **never verifies the session ended**; its only
   market-state branch is the **holiday** one keyed on `is_open: false`, so a mid-session seat reads
   `is_open: true` and **falls straight through into Step 2.** The fix is **read the DATES, not the
   boolean**: stamp only when `is_open: false` **and** `next_open` falls on a later date than today,
   and treat `is_open: true` as an explicit **abort-Step-2** branch. ⚠ **Cost on a different day: a
   literal reading writes a live intraday print as `highest_close` with a FRESH DATE, which also
   tells the midday backfill the mark is current — doubled and silent — and a too-high mark fails
   in the direction of SELLING (§5.4 exits a position that never fell).** **Not self-serviced.**
8. ⚠ **ALWAYS PULL A MULTI-SESSION BAR WINDOW; THE PRESCRIBED `--days 1` CANNOT DETECT A PARTIAL
   BAR.** No partial flag, no marker, and `current_price` agrees with it because they are the same
   print. 11-30 settled at **85,472 sh / 2,098 prints**; an unfinished bar reads at roughly **30%**
   of a full session's mean. ⚠ **Today this habit paid an unexpected dividend: the 14-session VOO
   window is what exposed the 11-20 trough anchor in carry-forward 1.** A `--days 1` pull could not
   have found it.
9. ⚠⚠ **`highest_close` IS STILL UNSTAMPED AND THE FIRST STAMP'S BASIS RULE IS UNCHANGED.** Official
   `bars` closes only, **one basis, one call** — **never** `positions.current_price` (**677.13**
   here) and **never** a bar pulled while `is_open: true`. ⚠ **Re-pull the whole window each run and
   take the max from that single pull**; the 09-28 VOO ex-dividend moved every prior close by
   **0.997432** with no field announcing it.
10. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
    **Not recoverable.** Carried so the count is never quietly reconciled.
