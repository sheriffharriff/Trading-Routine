# Today's Plan

**AGENT-OWNED. Written by the pre-market routine, consumed by the market-open routine,
overwritten daily.**

This file is the handoff between the two runs. The pre-market run does the thinking and
writes intents here; the market-open run executes them. Nothing gets bought that was not
written here first, which is what forces every buy to sleep on a written thesis instead of
being reasoned into existence at the moment of execution.

The market-open run **re-validates every intent against fresh quotes before acting**. An
intent written at 07:00 can be dead by 09:35 — an overnight gap can push a candidate past
the §4 4%-in-five-sessions priced-in threshold, in which case the trade is skipped and the
skip is logged. A stale intent is a proposal, not an instruction.

---

## Status

`plan_date` is load-bearing, not a comment. The market-open routine compares it to today's
ET date and **refuses to execute any intent from a plan not dated today**.

```
plan_date: 2026-12-04
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-04 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:37 ET:
`is_open: false`, `next_open` `2026-12-04T09:30:00-05:00`, `next_close`
`2026-12-04T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session**.

**WEEK ROLLOVER — NO RESET DUE, RE-DERIVED AT THIS SEAT, NOT INHERITED.**
`week_anchor()` imported from `common.py` → **2026-11-30**; inherited `week_of` **2026-11-30**.
They match, so `new_positions_this_week` stays **0 of 3**. ⚠ Re-derived anyway, because the whole
reason the rollover lives in this routine is that it must not depend on the Friday run having
happened — **and today IS the Friday**, so the reset that routine 5 might otherwise be trusted with
has been checked here first. **Today is day 5 of the week with the full §6 cap of 3 still
available.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the same offset recorded on
11-24 through 12-03, and the offset is **exactly the EDT→EST delta**. Per `control.md`, manual
"Run now" invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across four routines over ~20 sessions. **Benign for
this routine** — routine 1 places no orders. ⚠⚠ **It is NOT benign for routine 2**, which as
scheduled fires **~54 min pre-bell, where §7 bars it from placing anything.** See the state
carry-forward; **this is the expensive leg of the fault.**

---

## Gates — all open, and nothing was bought anyway

| Gate | State | Blocks a buy? |
|---|---|---|
| `TRADING_ENABLED` | **true** | no |
| Circuit breaker (§6) | **INACTIVE**, `consecutive_closed_losses: 0` of 3, `halt_triggered_at: none` | no |
| `HALT_CLEARED_AT` | `none` — and **none is needed**, there is no halt to clear | no |
| Weekly cap (§6) | **0 of 3 used** | no |
| Satellite deployment (§2) | **0.00%**, **$30,000.00 cash uncommitted** | no |
| `control.md` Notes | **(none)** | no |
| `alerts.md` | **no open incidents, nothing SYSTEMIC** | no |

⚠⚠ **EVERY STRUCTURAL GATE WAS OPEN. THE CANDIDATES DID THE REJECTING, NOT THE RULES.**
⚠ **That the cap is live and unspent is not a cost and not a reason to spend it.**

---

## §2 sleeve check — IN BAND, NO REBALANCE

`alpaca.py sleeves` at 07:01 ET:

- **core (VOO): 69.05%** — inside the 65–75% band
- **satellite: 0.00%**, count **0**
- **cash: 30.95%**
- `core_in_band: **true**` · `rebalance_needed: **false**`

Equity **$96,940.45** = core **$66,940.449445** (99.046311231 sh × **675.85**) + cash
**$30,000.00**. ⚠ **675.85 is `positions.current_price` read pre-market at 07:01 — a PRE-MARKET
PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`** if one were ever owed. The
last **official** close is **679.43 (2026-12-03)** on an `--adjustment all` pull.

**The $917.87 `rebalance_delta` is dollars of VOO to the 70% TARGET (0.70 × 96,940.45 =
67,858.31) — NOT a breach.** ⚠ **DO NOT READ IT AS ONE.** §2 rebalances on *leaving the band*, not
on missing the target. With cash and qty unchanged the **65% floor breaks at VOO 562.5074** and the
**75% ceiling at 908.6658** — re-solved at this seat from the raw share count (99.046311231) and
the fixed $30,000, and **unmoved, because neither input moved.** From the pre-market 675.85 that is
**−16.7704%** and **+34.4479%**; from the official 12-03 close, **−17.2089%** and **+33.7394%**.

**NO REBALANCE INTENT IS QUEUED.**

⚠⚠ **ROUTINE 2 — THE SLEEVE NUMBER ABOVE SITS ON A PRE-MARKET MARK. RE-READ `sleeves` AT 09:35
BEFORE CONCLUDING ANYTHING ABOUT THE BAND.** On the official-close basis core is **69.1659%**; on
the 07:01 pre-market mark it is **69.0532%** — a **$354.59 equity difference** on the same holding,
and **neither figure is wrong.** Both are comfortably in band, and **the floor is still ~17% below
the current print**, so no plausible intraday move brings §2 into play today. **The point is the
basis, not the risk.**

---

## §5 review of open positions — NO OPERAND

`grep -ci 'status: *open'` on `positions.md` → **0**. `alpaca.py positions` returns **exactly one
row** (VOO 99.046311231 sh @ 706.74 avg entry), which is the §2 core and **§5-exempt outright.**
⚠ **`orders --status all` pulled DIRECTLY at this seat: ONE order in the account's entire history**,
the 2026-09-03 VOO core buy, `status: filled`. **Nothing is in limbo.**

**LEDGER RECONCILED AND AGREES — no discrepancy between `positions.md` and the broker.**

⚠ **§5.1–§5.4 are ABSENT ON ALL FOUR RULES, NOT PASSING.** §5.1 (no invalidation string exists to
read, so **no `perplexity.py` call was made or owed**), §5.2 (no `timing_window`), §5.3 (no
`entry_price`), §5.4 (no `highest_close` — the field **exists nowhere in the file as a stamped
value**; all grep hits are template or prose). **Absence is a third state, distinct from
current-and-unchanged and from stale, and absent is not a pass.**

⚠ **NO BACKFILL IS OWED FOR 2026-12-03.** The 12-03 close routine stamped nothing and owed nothing
— it recorded explicitly that zero positions were open. **Do not infer a backfill from a missing
`(as of …)` date on a position that does not exist.**

**Core is at −4.3708% unrealized (−$3,059.540554 on a $69,999.989999 basis), `change_today`
−0.534% on the pre-market print. §5 exempts core outright and §2 says core is not sold on news.
DO NOT SELL CORE. This is not a §5 event.** ⚠ The drawdown **narrowed** from −4.83% at yesterday's
07:01 pre-market read to **−4.37%** today — VOO recovered through the 12-03 session. **Both figures
are index moves, not position-specific events.**

**NO SELL INTENTS ARE QUEUED.**

---

## BUY intents

**NONE.**

Six theses were written and **all six were rejected**. Full reasoning is in `research_log.md` under
`T-2026-12-04-01` … `-06`. In brief:

| Thesis | Candidate | Binding constraint |
|---|---|---|
| `-01` | **DOW · WLK** ← LyondellBasell's force majeure on US ethylene and on Lake Charles PP copolymer (2026-12-03) | **Rule (v) — NO source names any second-order producer**, established by a drill query spent specifically to ask. **Part 2:** no affected capacity, no duration, no attributable benefit; **the only hard number is LYB's OWN −$100M EBITDA / −10–15% cracker rates — wrong object AND wrong sign.** **Part 1:** the mechanism needs a second clause *and* an unstated market-clearing assumption. ⚠⚠ **§4 priced-in PASSED on both — see below.** |
| `-02` | **AVAV** ← USAF AFRL "up to $99.8M" IDIQ for the LOBO programme (2026-12-03) | **Part 1 — AVAV is the first-order RECIPIENT; §4's Company-A/Company-B structure is absent, not failed.** **Rule (v) CEILING:** an "up to" IDIQ, no task orders, no funded value, no duration. **Part 2** under the 10% floor at the full ceiling. **Part 3** multi-year. **§4 priced-in FAIL: +18.89%, +15.75pp over VOO.** Government counterparty. |
| `-03` | **LITE · AAOI · COHR** ← STMicroelectronics' acquisition of PICadvanced (2026-12-03) | ⚠⚠ **The source disclaims its own mechanism** — *"did not explicitly state that those three companies would gain revenue or margin; it reported their share-price reaction."* **Direction ambiguous-to-negative** (STM becomes *"a rival"*). **M&A, outside §4.** **§4 priced-in FAIL on all three** — and **COHR +37.73% / LITE +28.89% are an M&A SPREAD that WIDENED since 12-03.** Rule (iv): third appearance in four sessions. |
| `-04` | **VST** ← a 15-year, 486 MW PPA to *"a frontier AI laboratory"* (2026-12-02) | **Rule (v): counterparty UNNAMED.** **Part 2: NO VALUE DISCLOSED AT ALL** — 486 MW is a quantity of capacity, not of money. **Rule (iii):** dated 12-02, outside the window. **Part 1:** first-order seller. **Part 3:** 15 years. **§4 priced-in FAIL: +10.21%.** |
| `-05` | the **macro / policy / market-outcome complex** (Nov payrolls **due today, 90k expected** · claims 181,000 · 10-yr 5.0744% · Dec 9 hike expected · Huang's Senate testimony · the Tesla/SpaceX rumour **Tesla's own chair said has no agreement**) | **Part 1 — no Company A.** A payroll **forecast**, a yield level, a hearing, a rate expectation and an unconfirmed merger rumour are **conditions and anticipations, not transactions.** **Seventh appearance in ~12 sessions.** ZERO `move` calls and ZERO drill queries spent. |
| `-06` | **twenty-six swept items** (DRC cobalt · ArcelorMittal Kryvyi Rih · Sipchem Jubail · Nyrstar Budel · GM Bowling Green · Ford's 800k recall · KSH/Virginia Transformer · Saronic/Pemamek · Cenomi/Lynx · QL/Rimarisan · Dong-A · PLTR/Poland · Redwire · VSCO · PVH · DG · RGCO · ALVO · Leader Automotive · ET/Oracle · UTM FLNG/PetroChina · Tekmar · NextGeo · LPA · OpenAI/SpaceX · UPS · GLW) | **mixed: §3 (non-US, private or below the floor), rule (v) (unnamed counterparties and supply tiers), rule (iii) (stale — the cobalt ban is its THIRD disposal, the ArcelorMittal decision was made in SEPTEMBER), rule (viii) (recalls and payers, wrong direction), part 1 (own-results prints and scheduled downtime are conditions, not events; an FTC INVESTIGATION is not a decision), part 2 (no value disclosed), part 3 (2027 and beyond).** |

**There is nothing for routine 2 to execute today.** ⚠ **This is a successful run, not an empty
one** (§4: *"The correct output of most research runs is no trade"*). **Do not reach for a trade
at 09:35 that this seat declined at 07:01.** No intent exists here to revalidate, and routine 2
is forbidden to originate one.

**`revalidate:` nothing. There is no number for routine 2 to re-check, because there is no
intent.** ⚠ If a future seat ever does queue a BUY, the number to re-check is that candidate's
`move --sessions 5` reading against the 4% threshold **and** VOO's over the identical window.

---

## ⚠⚠ FOR ROUTINE 2 AND FOR THE HUMAN — TODAY IS THE EXACT INVERSE OF 12-03: THE FILTER PASSED, AND THE STRUCTURE DID THE KILLING

Yesterday's headline was a source-named, §3-clean candidate (AMD/Waymo) that **died on §4 in one
`move` call.** Today the only genuine second-order *structure* of the day produced candidates that
**clear the filter comfortably**, and they still had to be rejected:

| Name | `move_pct` | `priced_in` | vs VOO +3.1416% | What the reading is |
|---|---|---|---|---|
| **COHR** | **+37.73%** | true | **+34.59pp** | ⚠ **M&A spread, WIDENED from +32.79%** |
| **LITE** | **+28.89%** | true | **+25.75pp** | ⚠ **M&A spread, WIDENED from +20.55%** |
| **AVAV** | **+18.89%** | true | **+15.75pp** | the name talking |
| **AAOI** | **+18.22%** | true | **+15.08pp** | the name talking |
| **PLTR** | **+11.09%** | true | **+7.95pp** | the name talking |
| **VST** | **+10.21%** | true | **+7.07pp** | the name talking |
| **DOW** | **−0.07%** | **false** | **−3.21pp** | ⚠⚠ **PASSES — and is unsourced** |
| **LYB** | **−2.04%** | **false** | **−5.18pp** | Company A itself |
| **WLK** | **−2.49%** | **false** | **−5.63pp** | ⚠⚠ **PASSES — and is unsourced** |
| **VOO** | **+3.1416%** | **false** | — | the benchmark, benign |

⚠⚠ **THE FINDING, AND IT IS THE COMPLEMENT OF THE STANDING ESCALATION: A STRUCTURALLY DEAD
CANDIDATE THAT CLEARS THE MECHANICAL FILTER IS MORE DANGEROUS THAN ONE THAT FAILS IT.** The
escalation on this filter has been argued from its **false positives** for ten reviews. **Today
produced the other case** — two clean passes in front of a thesis with no sourced beneficiary and
no sizeable dollar path. **The only thing between DOW/WLK and an order was this seat's own
honesty**, and what supplied it was a drill query asked in a form whose answer could kill the idea.
**Carry-forward 11 earned its keep a fourth consecutive session, and this seat already had "Dow and
Westlake" in mind when it asked.**

⚠ **The anchor was checked FIRST, per carry-forward 4.** VOO's window is **11-25 (658.735) → 12-03
(679.43) = +3.1416%, `priced_in: false`** — the 11-20 trough (635.01) left three sessions ago and
the 11-24 close (660.67) has now rolled off too. **So today's `true` readings are the names
talking, not the left edge moving.** Relative column is **evidence, never the test.**

**ROUTINE 2: you have no intent to revalidate, so this section is context, not an instruction. If a
future seat finds itself revalidating a `priced_in: true`, pull `bars --days 14` and check where
the left edge is sitting, and check whether the name is an M&A party — those are grounds to record
the reading as uninformative, NEVER grounds to override the filter.**

---

## ⚠ Standing notes for routine 2

1. **`--sessions 5` spans six closes / five intervals** — `session_move` calls
   `get_bars(symbol, sessions+1)`. Unchanged, verified again today against the raw bar list.
2. **A partial bar is structurally identical to a settled one** — no flag, no `partial: true`, and
   `positions.current_price` agrees with it because they are the same print. ⚠ **Caught on `clock`,
   never on bar shape** — the 11-25 seat proved liquidity heuristics invert.
3. ⚠⚠ **NEVER STAMP A MARK FROM A `positions` ENDPOINT — SEVENTH GAP RECORDED, POSITIVE AGAIN.**
   Today `lastday_price` reads **679.48** against the official 12-03 bar close of **679.43** —
   **+$0.050**. The series is **−$0.02, −$0.25, −$0.31, −$0.475, +$0.025, +$0.280, +$0.050**:
   **not a constant, not converging, not single-signed — three properties ruled out by measurement
   across seven observations.** **Official `bars --adjustment all` closes only, one basis, one
   call, re-pull the whole window and take the max from that single pull.**
4. ⚠ **Bar revision is NOT universal.** The 12-03 bar came back **identical on all three fields**
   (`c` 679.43, `v` 43,763, `n` 1,764) to the post-settlement record; the 12-02 bar is **identical
   on a fourth consecutive pull** (`c` 679.145, `v` 49,076, `n` 1,394); the 12-01 bar still carries
   its revised `v` 79,883 / `n` 2,030 with `c` unchanged. **The close is the stable field — what
   survives every observation.**
5. ⚠ **The 09-28 VOO ex-dividend silently multiplied every prior close by 0.997432 with no field
   announcing it.** A pre-ex mark against a post-ex close manufactures a phantom drawdown equal to
   the dividend. **Record the basis with the mark.**
6. ⚠ **Today's VOO gap is REAL, not an artifact.** Pre-market **675.85** vs the official 12-03
   close **679.43** is **−$3.58 (−0.5269%)** — an index move, not an endpoint disagreement.
   **Do not file it with the basis gaps above.** It is **smaller than yesterday's −0.9654%.**
7. ⚠⚠ **NOVEMBER PAYROLLS PRINT AT 08:30 ET — AFTER THIS SEAT RAN AND BEFORE ROUTINE 2 FIRES.**
   Consensus **+90,000** and **4.1%** unemployment; October was **+165,000**. **This seat does not
   know the number.** It is **not** grounds for routine 2 to originate an intent (§4 requires a
   written thesis first, and routine 2 may not write one), but it **is** grounds to expect a wider
   opening gap than usual and to re-read `sleeves` before saying anything about the §2 band.
