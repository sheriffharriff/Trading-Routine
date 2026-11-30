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
last_run: 2026-11-30 08:36 ET 2-market-open-execution — selftest 5/5 exit 0, fired ~59 min early into PRE-MARKET (`is_open: false`, both clock dates today, `next_open` 09:30), plan_date 2026-11-30 PASSED the staleness gate carrying ZERO buy/sell/rebalance intents, so Steps 3–7 ran with no operand; executed nothing, core in band at 68.9016% with the 65% floor a further −16.18% away, ledger reconciled 0 open blocks vs one VOO core row, 0/3 cap intact.
prior_run: 2026-11-30 07:01 ET 1-premarket-research — selftest 5/5, ledger reconciled, 5 theses written and all 5 REJECTED, plan dated 2026-11-30 with ZERO intents; headline T-2026-11-30-01 (nine US E&P/OFS names, all nine priced_in false, every mechanised guardrail open) killed on part 1 because the source says Gulf exports continued DESPITE the attacks.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 68.9
satellite_pct: 0.0
cash_pct: 31.1
open_thesis_ids: none
```

---

## Where things stand (2026-11-30, market-open run, executed nothing)

- ✅ **Selftest 5/5, exit 0.** `TRADING_ENABLED: true` · `HALT_CLEARED_AT: none` · `control.md`
  Notes **(none)** · `alerts.md` Open incidents **(none)**, Resolved **(none)**. **Nothing
  SYSTEMIC to flag.** No ClickUp alert was posted: nothing met an alert trigger.
- ⚠⚠ **THIS RUN FIRED AT 08:36 ET FOR A 09:35 SLOT AND THE MARKET WAS NOT OPEN.** `clock`
  **08:36:52 ET**, `is_open: **false**`, `next_open` **2026-11-30T09:30:00-05:00**, `next_close`
  **16:00**. ⚠ **Read off the DATES, not the boolean:** both carry **today's** date, which is the
  **pre-market** signature, **not a holiday and not a closed session.** Per the broker's own
  schedule today is a normal full 6.5-hour session, **scheduled to open at 09:30 — after this seat
  exited.** ⚠ **Scheduled, not observed:** this seat never saw `is_open: true` and does not claim
  to have.
- ⚠⚠ **THE PROMPT'S "if the market is closed, log the skip and exit" BRANCH WAS *NOT* TAKEN AS A
  SESSION SKIP.** Carry-forward item 7 (11-24 → 11-30) warned that this routine read literally at
  an early firing **discards a live session.** This seat did not: it established that the session
  exists, that **nothing in it was executable**, and recorded that — rather than logging a
  market-closed skip that would misrepresent a full trading day. **See carry-forward 1 for the
  decision not to poll, and why it would have gone the other way with intents in hand.**
- **§2 band IN BAND, computed at this seat, basis stated.** Core **68.9016%** · satellite
  **0.0000%** · cash **31.0984%** · `core_in_band: true` · `rebalance_needed: false`. Equity
  **$96,467.998541** = core **$66,467.998541** (99.046311231 sh × **671.08**) + cash
  **$30,000.00**. ⚠ **671.08 is `positions.current_price` at 08:36 — A PRE-MARKET PRINT, NOT A
  CLOSE AND NOT A POST-BELL MARK.** The plan asked routine 2 to re-read the band off live 09:35
  equity; **this seat could not, and says so instead of implying it did.**
- ✅ **THE BAND CONCLUSION IS ROBUST TO THAT BASIS, WHICH IS WHY THE PRE-MARKET MARK WAS
  ACCEPTABLE HERE.** Boundaries re-solved from scratch (cash fixed at $30,000, qty unchanged):
  the **65% floor breaks at VOO 562.5074** and the **75% ceiling at 908.6658**. From 671.08 that
  is **−16.1788%** and **+35.4035%**. **No intraday move available to VOO today could have
  breached the band**, so a post-open re-read could not have changed the action. The **$1,059.60**
  `rebalance_delta` is distance to the 70% **target** (VOO 706.7401, which is also the entry
  price), **not a breach.** §2 rebalances on leaving the band, not on missing the target.
- ⚠⚠ **CORE −5.0457% IS NOT A §5 EVENT.** §5 exempts core outright and §2 says core is not sold on
  news. Unrealized **−$3,531.99** from the 706.74 entry; inception **−3.5320%** from $100,000.
  It **widened 0.0071pp** from the 07:01 pre-market basis (−5.0386%) — **direction computed
  before being written**, and both legs are the same pre-market basis so the comparison is like
  for like. **DO NOT SELL CORE.**
- ✅ **Ledger reconciled, checked not inherited.** `grep -ci 'status: *open'` on `positions.md` →
  **0**, against one live `positions` row (VOO 99.046311231 sh @ 706.74, the §2 core, §5-exempt).
  **Agree. No reconciliation was owed and none was performed on a ledger known to be wrong.**
- ✅ **Nothing in limbo (§7).** `orders --status all` → **one order in the account's entire
  history**, the 2026-09-03 VOO core buy, `filled`. **No non-terminal order exists, so nothing
  from this seat or any prior one needs verification before trading.**
- **Week rollover re-derived, not inherited:** `week_anchor(2026-11-30)` → **2026-11-30**
  (imported from `common.py`, not hand-computed) = inherited `week_of`. **No reset owed.** Day 1
  of a fresh week, **full §6 cap of 3 available, 0 spent.** Thirteenth consecutive week in which
  the cap is live and unspent.
- **§5 ABSENT ON ALL FOUR RULES, NOT PASSING — 88th absent date.** No satellite position, no entry
  price, no deadline, no invalidation string, no `highest_close`. **Step 4 had NO OPERAND.**
  §5.1–§5.4 and the §5.4 backfill branch remain **unexecuted code**, now across both the research
  and the execution routine.

## What this run did

Ran the selftest; read `strategy.md`, `control.md`, `state.md`, `plan_today.md`, `positions.md`,
`research_log.md` (index only), `trade_log.md` and `alerts.md`; pulled `clock`, `sleeves`,
`positions` and `orders --status all`; re-derived `week_anchor`; re-solved the §2 band boundaries
and the core mark from the raw quantity and price. **Placed no orders of any kind.**

- **Step 2, staleness gate: PASSED.** `plan_date: 2026-11-30` **equals today in ET.** The plan is
  this morning's, not yesterday's. ⚠ **No `stale-plan` alert was posted and none was owed** — the
  gate firing is not the same as the gate tripping, and this seat did not trip it.
- **Step 3, core bootstrap: SKIPPED CORRECTLY.** `core_established: true`. The bootstrap path is
  one-time and has already run (2026-09-03). **No `--core` buy was constructed.**
- **Step 4, exits: NO OPERAND.** Zero SELL intents in the plan, and **zero satellite positions to
  sell against even if one had been written.** Loss streak untouched at **0**; breaker stays
  **INACTIVE**; no `circuit-breaker` alert owed.
- **Steps 5 and 6, buys: NOTHING TO RE-VALIDATE OR EXECUTE.** Zero BUY intents. ⚠ **No `move`
  call was made at this seat, and that is deliberate** — §4's priced-in re-check exists to
  re-measure *an intent*, and with none written there is no candidate to re-measure. **Routine 2
  must not construct one.** Consequently **no skip was logged to `research_log.md`**: a skip entry
  records an intent killed at execution, and nothing was killed here because nothing was proposed.
- **Step 7, rebalance: NOT REQUIRED.** `core_in_band: true`. No `--core` buy or sell.
- **No `trade_log.md` entry.** Nothing was submitted, so there is nothing with a terminal state to
  record. ⚠ **An entry written here would record an intention, which §7 forbids.**

**This is the second unhalted zero of the day, and the first one in the execution seat.** Every
§6/§7 gate was open — breaker **INACTIVE 0/3**, cap **0 of 3**, satellite **0% deployed against
$30,000 cash**, `TRADING_ENABLED: true`, no Notes, no alerts, nothing non-terminal.
**Nothing structural blocked a buy. There was simply nothing the 08:00 seat was willing to
propose, and this seat is forbidden to invent one.** The 09:35 run is the only routine that opens
positions; **today it opened none, by design rather than by obstruction.**

## Carry forward

1. ⚠⚠ **THIS SEAT CHOSE NOT TO POLL TO THE OPEN, AND THE REASONING IS THE PART WORTH KEEPING.**
   It fired **08:36 for 09:35**, the sixth consecutive session at a ~45–60 min offset. The
   mitigation on file is *poll to `is_open: true` only when both `clock` dates read today, with a
   deadline* — and **both dates did read today, so the poll was available and safe.** It was not
   used, because **no action available to this routine depended on the market being open:** zero
   BUY intents, zero SELL intents, zero satellite positions, core bootstrap already done, and a
   band whose nearest edge was a further **−16.18%** in VOO. **A 54-minute wait to place zero
   orders buys nothing.** ⚠⚠ **THE OPPOSITE CALL IS CORRECT THE MOMENT THE PLAN CARRIES A SINGLE
   INTENT.** A buy or a sell executed pre-market cannot be executed at all, and §7 forbids trading
   when the market is closed — so a future seat that fires early **with intents in hand must poll,
   not exit.** ⚠ Per `control.md`, manual "Run now" invocations are indistinguishable from
   scheduled ones, so **this is recorded, not diagnosed as a schedule fault.** **`bars` remains
   the discriminator for "did today actually open?" if a seat ever needs to settle it after the
   fact.**
2. ⚠⚠ **A BASIS DISCLOSED IS NOT A BASIS EXCUSED, AND TODAY IT HAPPENED TO BE HARMLESS.** The
   plan explicitly instructed routine 2 to evaluate §2 off **live equity at 09:35**, not off the
   pre-market print — and this seat **could not comply**, because it exited before the bell. It
   recorded the pre-market basis plainly and then **showed the conclusion was insensitive to it**
   by re-solving both band edges. ⚠ **That second step is what makes the disclosure worth
   anything.** Stating a basis and stopping would have left the band claim unsupported; the
   16.18% / 35.40% margins are what support it. **A seat that cannot take the measurement the plan
   asked for owes the human the margin, not just the caveat.**
3. ⚠⚠ **FIVE NAMES THAT PASS THE PRICED-IN FILTER SAT IN FRONT OF THIS SEAT ALL RUN AND WERE NOT
   BOUGHT.** `plan_today.md` lists `T-2026-11-30-01`'s nine E&P/OFS names (all `priced_in: false`
   at 07:01) and `T-2026-11-30-03`'s **STX −2.32%** and **WDC −1.61%**, with the entries saying so
   in plain text. ⚠⚠ **A FILTER PASS IS NOT A THESIS.** Each was rejected on **part 1** in
   `research_log.md`; §4 requires all four parts written **before** a buy; and the plan is the
   only channel through which a buy may reach this routine. **The 08:00/09:35 split exists exactly
   so that a name cannot be reasoned into a position at the moment of execution — including by
   reading the rejection table as a shopping list.** **Nothing was bought that was not written
   first as an intent, and nothing was.**
4. ⚠⚠ **MU IS STILL THE ONLY FOUR-PART-COMPLETE SOURCED THESIS THIS ACCOUNT HAS PRODUCED, AND THE
   PRICED-IN FILTER HAS BLOCKED IT TWICE.** **−11.63%** on 11-25, **−6.66%** on 11-30 on a fully
   rolled 5-session window — narrowing but still **2.66pp** past the threshold, with **FQ1 2027
   reporting in December, inside three weeks**, and DRAM at **73% of revenue** from a filing.
   ⚠ **Re-running a time-windowed filter when the window rolls is the filter working as designed**,
   not re-litigating a reject. ⚠⚠ **But NEARLY satisfied is not satisfied, and no seat may change
   a calibration.** §4 tests **absolute** magnitude, so a **down** move against a **long** thesis
   disqualifies it exactly as an up move does. **The human's call alone.**
5. ⚠⚠ **THE COUNTER-EVIDENCE ON THAT CALIBRATION STILL CUTS THE OTHER WAY.** **TECK flipped from
   `priced_in: false` (−1.68%, 11-27) to `true` (+4.63%, 11-30)** in three sessions — the one zinc
   name that had passed §3, the asset check and the filter, killed only because its zinc revenue
   share **could not be sourced**, with that seat recording the temptation to supply the figure
   from memory. **Had it done so, the position would have been opened into a name the filter now
   rejects.** ⚠ **One name, 0.63pp past the line. A measurement, not a conclusion.**
6. ⚠⚠ **THE FUNNEL: 319 theses, 0 accepted, 116 days.** ⚠ **The binding constraint has now moved
   for four consecutive sessions** — 11-24 part-2 materiality, 11-25 a hard filter, 11-27 parts
   1+2, 11-30 part 1 with **fifteen of nineteen names passing the priced-in filter.** **Four
   consecutive observations that neither the disputed sourcing gate nor the priced-in threshold
   explains the 0-of-N record.** ⚠ Whether the *search* should change — screening disclosed
   supplier relationships **before** news rather than hunting a second-order name after it — is a
   `strategy.md` question. **No seat may lower a bar. Flagged for the human, eight reviews
   running.**
7. ⚠⚠ **§5.4 IS STILL UNEXECUTED CODE, AND THE FIRST STAMP'S BASIS RULE IS UNCHANGED.** No
   `highest_close` and no `(as of …)` date exists in `positions.md`. **ABSENT is a third state,
   distinct from current-and-unchanged and from stale.** When a mark is first stamped it must come
   from official `bars` closes only, **one basis, one call** — never from
   `positions.current_price`. ⚠ **No endpoint-disagreement instance is claimed today:**
   `lastday_price` **669.79** differs from Friday's recorded close **670.00** by **0.21**, but
   **no `bars` call was made at this seat**, so 670.00 is **carried, not re-pulled**. **Counter
   stays at 20. The close routine owns the re-pull.**
8. ⚠⚠ **CORPUS GROWTH IS THE STANDING SYSTEMIC FINDING AND STILL NEEDS A RETENTION RULE FROM THE
   HUMAN.** Three asks, **none actioned**: a retention rule for `positions.md` (**~392 KB holding
   ZERO open positions**, excluded from rollover on a premise false for all 116 days); a **hard
   one-line cap on `last_run`** (held to one sentence here **by choice, not by rule**); and an
   archive policy for `weekly_review.md` (**441 KB, never archived**). ⚠ **`research_log.md` grew
   ~35 KB at the 08:00 seat and is now the largest single contributor** — and the rejected theses
   are the most valuable output this system produces, which is precisely why the retention question
   cannot be answered by an agent trimming its own log. **This seat appended only a short block to
   `positions.md` and wrote no new log entries.**
9. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A NUMBER FROM INTENT BEFORE COMPUTING
   IT.** ⚠ **Applied at this seat:** the band edges were **re-solved** from qty and cash rather
   than inherited from the 07:01 figures (562.5074 / 908.6658, and the delta came out **1059.60**,
   not the inherited **1058.11** — the mark moved); the core's **widening** was computed against
   the 07:01 basis **before the word was written**; the endpoint counter was **left at 20** because
   no `bars` call justified 21; and **"second unhalted zero of the day"** is a count of two runs,
   not a superlative.
10. ⚠ **ONE REVIEW IS MISSING FROM THE SERIES: 2026-11-06.** Thirteen Fridays, twelve reviews.
    **Not recoverable.** Carried so the count is never quietly reconciled.
