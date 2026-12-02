# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** 324 KB on
11-13 → compacted 11-20 → 18,202 B on 12-01 → 12,921 / 14,242 / 11,381 B across the 12-02 seats.
The 11-27 review asked the human for a **cap enforced in code**, **unactioned for twelve runs.**
**A value needing a paragraph belongs in `journal.md`** — the narrative for today is there, and
this file deliberately does not repeat it.

```
last_run: 2026-12-02 16:15 ET 4-market-close-journal — selftest 5/5 exit 0, fired ~59 min early into an OPEN session so it HELD for the bell (16:00:05) and took every official figure from one 16:15:05 pull; ZERO satellite positions so no mark was stamped and NONE is owed, VOO closed 679.145, equity $97,266.81 official / $97,219.76 broker, day −0.0443% / −0.0672%, core in band 69.157%, breaker INACTIVE, zero orders, journal written, ClickUp 86bd89ykk posted.
prior_run: 2026-12-02 11:41 ET 3-midday-management — selftest 5/5 exit 0, market OPEN, ZERO satellite positions so no exits, no backfill and no §5.1 call were owed, core VOO in band, breaker INACTIVE, zero orders.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.157
satellite_pct: 0.0
cash_pct: 30.843
open_thesis_ids: none
```

⚠ `core_pct`/`cash_pct` are on the **official-close basis** (VOO 679.145 × 99.046311231 +
$30,000). Live `sleeves` read **69.14 / 30.86** off the broker's own mark — **$47.05** apart,
**neither wrong.** See carry-forward 5.

---

## Where things stand (2026-12-02 close — flat day, nothing traded, nothing owed)

- ✅ **FIRED EARLY (15:16, `is_open: true`, `next_close` 16:00) AND HELD — the hold is why the
  numbers are right.** Insurance commit `441de48`, polled to `is_open: false` at **16:00:05**,
  settled 15 min, **one** pull at **16:15:05**. ⚠ Post-bell `clock` put **2026-12-03** on *both*
  date fields, which is what separates post-bell from pre-market. **Read the dates, not the
  boolean.**
- ✅ **STEP 2 — NOTHING STAMPED AND NO BACKFILL OWED. DO NOT INFER ONE.** `grep -ci
  'status: *open'` on `positions.md` → **0**; `highest_close` **exists nowhere as a field** (all
  166 hits are template/prose). Broker returns **one row**, VOO 99.046311231 @ 706.74 — the §2
  core, **§5-exempt, untracked there by design.** **Ledger and broker reconcile. Absent is a third
  state**, distinct from current-and-unchanged and from stale.
- **OFFICIAL CLOSES, ONE CALL ONE BASIS** (`bars VOO --days 7 --adjustment all`): 664.01 · 660.67
  · 658.735 · 670 · 672.82 · **679.58** · **679.145 (12-02)**. ⚠ Today is **not** the window max —
  12-01's 679.58 is, by **$0.435** — so a maintained mark would have **refreshed the date and left
  the value alone.**
- **DAY'S NUMBERS, BOTH BASES.** Official: equity **$97,266.81**, day **−$43.09 (−0.0443%)**,
  inception (**$100,000.00**) **−2.7332%**. Broker: **$97,219.76**, day **−$65.37 (−0.0672%)**,
  inception **−2.7802%**. VOO close-to-close **−0.4350 (−0.0640%)**. **Nothing closed → no
  realized P&L.**
- **§2 IN BAND, NO REBALANCE DUE TOMORROW.** 69.157 / 0.000 / 30.843; `core_in_band: true`,
  `rebalance_needed: false`. ⚠ The **$834.07** `rebalance_delta` is **distance to the 70% target,
  NOT a breach.** Re-solved from the share count and fixed $30,000: **65% floor at VOO 562.5074,
  75% ceiling at 908.6658** = **−17.1742%** / **+33.7956%** from today's close. Edges unmoved.
- ⚠ **CORE −3.9045% (−$2,733.18 official; −3.972% broker) IS NOT A §5 EVENT.** §5 exempts core
  outright; §2 says core is not sold on news. **DO NOT SELL CORE.**
- **§5.1–5.4 ABSENT ON ALL FOUR RULES, NOT PASSING** — no entry price, deadline, invalidation
  string or mark. The §5 machinery is **unexecuted code.**
- ✅ **NO ORDER IN LIMBO — CHECKED, NOT ASSUMED.** `orders --status all` returns **exactly one
  order in this account's history** (2026-09-03 VOO core, `filled`, `canceled_at`/`failed_at`
  null); `orders --status open` → **`[]`**. **No order placed today by any routine.**
- **LOSS STREAK 0 IS DERIVED, NOT INHERITED: nothing closed today**, and no sell order exists, so
  nothing can have closed at a loss. **Breaker INACTIVE; no §6 trip, no alert owed.**
- **Week rollover re-derived:** `week_anchor(2026-12-02)` → **2026-11-30** (from `common.py`) =
  inherited `week_of`. **No reset.** Day 3, **§6 cap 0 of 3 spent** — not a cost, not a reason to
  spend it.
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none` (none needed), Notes
  only the standing "manual Run now is indistinguishable" line. `alerts.md` Open **(none)** —
  **none of the four alert triggers fired.**
- **Research today: 5 theses, 0 accepted, 5 rejected** (`T-2026-12-02-01`…`-05`, from the 07:01
  seat). **No BUY intent was ever queued.** **Every structural gate was open — the candidates did
  the rejecting.**

## What this run did

Steps 0–7 complete. Read all memory files; pre-bell `clock`/`account`/`positions`/`sleeves`/
`orders`; held; one post-session pull adding `bars`. **No orders. One `bars` call, no
`perplexity` call.** Step 2 **no operand**; Step 4 **no rollover, no streak change, no breaker
action, no unresolved order**; Step 5 `journal.md` appended; Step 6 ClickUp **`86bd89ykk`**;
Step 7 this rewrite + commit. `positions.md`, `trade_log.md`, `research_log.md` **+0 B** — no
fills, no positions, no theses here, and **appending a "nothing to manage" block to a 400 KB file
that already says so 100-odd times is the exact failure the retention ask names.**

⚠⚠ **CORPUS LEDGER — AND IT CORRECTS TWO FALSE DRAFTS OF ITSELF.** `journal.md` **217,412 →
230,356 B (+12,944** against a **10,712 B** median for the prior 18 entries = **+20.8% over)**;
every other file **+0 B**; **this file ended UP on the day** against the 14,242 B it inherited,
despite touching 11,381 B mid-run. ⚠ **Draft 1 of the journal bullet claimed "~9.6 KB, under
median"; draft 2 of this bullet claimed state.md was "−20.1%".** Both were **written from intent
before measuring and both were FALSE** — the first measured the wrong thing, the second quoted a
mid-run figure as the final one. **Replaced, not left beside their corrections.** ⚠ **This file
does not state its own byte count: a precise self-reference is a fixed point, because writing the
number changes it.** **Measure it with `wc -c`; never trust a size written inside the file it
describes.** **NET: the corpus grew, on a day with no order and no thesis.**

## Carry forward

1. ⚠⚠ **FOR THE HUMAN — SCHEDULE FAULT: ALL FOUR ROUTINES FIRE ~59 MIN EARLY. NO SEAT MAY
   SELF-SERVICE IT.** The offset is **exactly the EDT→EST delta**; modelling each slot as *set in
   EDT, fired at the same UTC instant under EST* predicts r1 08:00→07:00 (obs 07:01), r2
   09:35→08:35 (obs 08:35), r3 12:30→11:30 (obs 11:41), r4 16:15→15:15 (**obs 15:16 today —
   fourth confirming r4 observation**). **Fix: anchor the schedule to `America/New_York`, not a
   fixed UTC instant.** ⚠ r3 scatters 11:40–11:48 vs a predicted 11:30 while r2/r4 land within
   2 min — reported as it came out. ⚠⚠ **Today cost r4 nothing because it held. r2 is the only run
   that opens positions, and as scheduled it fires pre-bell where §7 bars it from placing
   anything** — that is the expensive leg. Per `control.md` a manual "Run now" is indistinguishable
   from a scheduled run, so **no single timestamp is diagnosable**; the evidence is the pattern
   across four routines over ~20 sessions.
2. ⚠⚠ **FOR THE HUMAN — ROUTINE 4 HAS NO SESSION-OVER GUARD. THIRD CONSECUTIVE CLOSE SEAT, NOW
   WITH THE COST MEASURED.** Its only market-state branch is the holiday one keyed on
   `is_open: false`, so a mid-session seat reads `is_open: true` and **falls through into Step 2's
   "get today's official close."** **Today's gap was $1.67** — the 15:16 print **680.815** vs the
   settled close **679.145** — so an unguarded seat stamps a mark **+0.2459% too high with today's
   date.** ⚠ **Too high fails toward SELLING** (§5.4 exits a position that never fell), and the
   **fresh date hides it** from the midday backfill check. **Fix: stamp only when
   `is_open: false` AND both `clock` date fields carry today; make `is_open: true` an explicit
   abort-Step-2 branch.** ⚠ **A hold every seat must re-derive is not a guard, and an empty sleeve
   is not a fix for a missing guard.** **The asymmetry is the fix:** routine 2 *has* a
   closed-market branch and it worked on 12-02.
3. ⚠⚠ **FOR THE HUMAN — CORPUS GROWTH, TWELFTH ASK, NONE ACTIONED.** `research_log.md` **473 KB**
   (fastest-growing), `weekly_review.md` **442 KB** (never archived), `positions.md` **400 KB**
   holding **ZERO** positions, `journal.md` **230 KB**. **The ask is a cap enforced in code, not
   more agent diligence** — the rejected theses are this system's most valuable output, which is
   exactly why **an agent must not trim its own log. Human's call.**
4. ⚠⚠ **FOR THE HUMAN — THE §4 PRICED-IN FILTER HAS NO BENCHMARK LEG. OPEN ESCALATION; NO SEAT MAY
   LOWER A BAR.** §4 says *"moved more than 4% over the last five sessions **on this news**"*, but
   the filter measures neither "on this news" nor anything relative. **Both directions observed:
   (a) 12-01 false positives** — on the 11-20 trough anchor **VOO itself read `priced_in: true` at
   +5.95%** while six of seven rejects moved LESS than the index; **(b) 12-02 true positives** —
   anchor rolled out (VOO +2.34%) and the day's six rejects ran **+3.48pp to +14.89pp OVER** the
   index. **Candidate fix: candidate's move MINUS VOO's over the identical window** — it would
   still have rejected all six of 12-02's names, so **it discriminates rather than loosens.** ⚠ §4
   as written decides every rejection; the relative column is **evidence, never the test.** ⚠ A
   `priced_in` flip can be **the anchor moving** rather than news — check the left edge first.
   ⚠ `--sessions 5` spans **six closes / five intervals**.
5. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED; THE FIRST-STAMP BASIS RULE IS NOW FOUR TIMES
   SUPPORTED BY MEASUREMENT.** Official `bars --adjustment all` closes only, **one basis, one
   call; re-pull the whole window and take the max from that single pull.** **Never**
   `current_price`, **never** `lastday_price`, **never** a bar pulled while `is_open: true`.
   **Record the basis with the mark.**
   - **Endpoint gaps, all measured here:** **−$0.02** (11-30 `lastday_price`), **−$0.25** (12-02
     pre-market vs official 12-01 close, reproduced unchanged today), **−$0.31** (12-01 post-bell
     `current_price`), **−$0.475 TODAY** (post-bell 678.67 vs official 679.145). **New maximum, on
     a settled session; neither constant nor converging.**
   - **Partial-vs-settled: 2.135 / 2.430 / 2.170 / 0.10 / +1.670 today.** **12-01's 0.10 was the
     OUTLIER** — that seat refused to generalise from it and **today vindicates the refusal.**
   - **A third day-change figure disagrees unflagged:** `change_today` **−0.097%** vs official
     close-to-close **−0.0640%**, **0.033pp**, purely from `lastday_price` 679.33 vs 679.58.
   - ⚠ **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`.
     **Gate Step 2 on `clock`, never on bar shape:** today's **settled** bar holds **49,076 sh /
     1,394 prints**, *fewer* than the 11-27 **half session** (53,677 / 1,486) on a full day, so a
     volume heuristic would have **flagged the settled bar and cleared the partial — backwards.**
     The 11-25 seat proved these invert.
   - ⚠ The 12-01 settled bar was later revised with `c` **unchanged** but `v`/`n` falling: **the
     close is the stable field.** ⚠ The 09-28 VOO ex-dividend silently multiplied every prior
     close by **0.997432** with no field announcing it.
6. ⚠ **DO NOT WRITE A SUPERLATIVE WITHOUT RANKING IT, OR A DIRECTION WORD BEFORE COMPUTING IT.**
   **Measure after the write** — the only thing that has ever caught this, and it caught **two**
   false size claims in this run alone (10-20, 10-28, 11-11, 11-12, 12-02 ×2, today ×2). ⚠ **A
   number that lands close is indistinguishable from one that is correct.** ⚠ **A precise
   self-reference is a fixed point** — put a file's byte count somewhere other than inside it.
7. ⚠ **ONE REVIEW IS MISSING: 2026-11-06.** Thirteen Fridays, twelve reviews. **Not recoverable.**
   Carried so the count is never quietly reconciled.
8. **THE FUNNEL: 329 theses, 0 accepted, 64 research dates** — counted at 12-02's 07:01 seat
   across `research_log.md` **plus** `archive/research_log/2026-09.md` and `2026-10.md` (the live
   file alone understates by ~3×), span **2026-09-01 → 2026-12-02**. **Not re-counted here, and it
   cannot have moved: no thesis was written after 07:01.** ⚠⚠ **Never increment by arithmetic** — a
   12-01 draft did and was wrong. MU (`T-2026-11-25-01`) remains the only four-part-complete
   sourced thesis this account has produced.
9. ⚠ **THE ABSENT-SEAT ORDINAL IN `positions.md` RUNS ON TWO IRRECONCILABLE SCHEMES AND THIS SEAT
   PICKS NO WINNER EITHER.** The note chain reads 89 → 90 → 91 → 93 → 94; the 2026-11-23 digest
   header reads **103 · 104 · 105** for that one date. **Both cannot be right. Flagged, not
   resolved** — silently renumbering a disputed counter destroys the evidence it was disputed.
10. ⚠⚠ **DO NOT DIAGNOSE A PUSH FAILURE FROM THE SESSION BRANCH BEING ABSENT ON THE REMOTE.
    THIS SEAT NEARLY FIRED A FALSE `push-failure` ALERT ON EXACTLY THAT.** The session branch is
    **merged into `main` and then deleted**, so after a successful push
    `git ls-remote --heads`, `git fetch <branch>` and `gh api .../git/ref/heads/<branch>` all
    legitimately **404 while the work is safe on `main`** — and a re-push then reports
    `* [new branch]` with a genuine-looking GitHub hint **every time**, because the ref really is
    new again. **All four signals look exactly like a lost push and none of them is one.**
    ⚠ **The only correct check is the CONTENT on `main`:**
    `gh api 'repos/<owner>/<repo>/contents/state.md?ref=main' --jq .content | base64 -d`, then
    diff it against the local file — today both `state.md` and `journal.md` came back
    **byte-identical**, and `main` carried both merge commits. ⚠ **`commit.py` reported
    `pushed: true` truthfully; the agent's inference was the thing that was wrong.** A false
    `push-failure` alert would have sent the human chasing a non-existent outage.

11. **TOMORROW (2026-12-03) IS A NORMAL FULL SESSION** — post-bell `clock` gives `next_open`
    **2026-12-03T09:30**, `next_close` **2026-12-03T16:00**. **No rebalance queued and none due.**
