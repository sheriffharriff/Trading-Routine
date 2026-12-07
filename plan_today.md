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
plan_date: 2026-12-07
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-07 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:41 ET:
`is_open: false`, `next_open` `2026-12-07T09:30:00-05:00`, `next_close`
`2026-12-07T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

### ⚠⚠ WEEK ROLLOVER — THE RESET WAS PERFORMED UNCONDITIONALLY, BECAUSE THE PRESCRIBED COMPARISON WOULD HAVE SKIPPED IT

`week_anchor()` imported from `common.py` → **2026-12-07**. Inherited `week_of` → **2026-12-07**.
**They match, so the rule as written says "no reset due."** ⚠⚠ **But today is a genuine new ISO
week** — last week's true anchor was **2026-11-30**, and routine 5 forward-dated the field on 12-04
to *next* Monday, which is today. **The one comparison that exists to fire the §6 reset therefore
could not fire on the one day it was for.**

**Nothing was lost, because `new_positions_this_week` was already 0** — a skipped reset and a
performed reset are the same state. **This seat performed the reset anyway: counter 0 of 3,
`week_of` 2026-12-07, now correct by date rather than by luck.**

⚠ **FOR THE HUMAN — the latent bug 12-04 flagged reached its trigger date today and was defused
only by the counter being zero.** Had last week's cap been spent (2 or 3 of 3), **a spent cap would
have carried silently into this week and suppressed up to three legal buys.** **Fix is unchanged:
routine 5 must write `week_anchor(today)`, not the following Monday.**

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the same offset recorded on 11-24
through 12-04, and exactly the EDT→EST delta. Per `control.md`, manual "Run now" invocations are
indistinguishable from scheduled ones, so **no single timestamp is diagnosable**; the evidence is
the pattern across five routines over ~23 sessions. **Benign for this routine** — routine 1 places
no orders. ⚠⚠ **It is NOT benign for routine 2**, which as scheduled fires **~54 min pre-bell,
where §7 bars it from placing anything.** See the state carry-forward; **this is the expensive leg
of the fault, and it is why the 340/0 funnel must be treated as uninformative.**

---

## Gates — all open, and nothing was bought anyway

| Gate | State | Blocks a buy? |
|---|---|---|
| `TRADING_ENABLED` | **true** | no |
| Circuit breaker (§6) | **INACTIVE**, `consecutive_closed_losses: 0` of 3, `halt_triggered_at: none` | no |
| `HALT_CLEARED_AT` | `none` — and **none is needed**, there is no halt to clear | no |
| Weekly cap (§6) | **0 of 3 used** (reset performed at this seat — see above) | no |
| Satellite deployment (§2) | **0.00%**, **$30,000.00 cash uncommitted** | no |
| `control.md` Notes | **(none)** | no |
| `alerts.md` | **no open incidents, nothing SYSTEMIC** | no |

⚠⚠ **EVERY STRUCTURAL GATE WAS OPEN. THE CANDIDATES DID THE REJECTING, NOT THE RULES.**
⚠ **That the cap is live and unspent is not a cost and not a reason to spend it.**

---

## §2 sleeve check — IN BAND, NO REBALANCE

`alpaca.py sleeves` at 07:01 ET:

- **core (VOO): 68.85%** — inside the 65–75% band
- **satellite: 0.00%**, count **0**
- **cash: 31.15%**
- `core_in_band: **true**` · `rebalance_needed: **false**`

Equity **$96,308.52** = core **$66,308.524075** (99.046311231 sh × **669.4699**) + cash
**$30,000.00**. ⚠ **669.4699 is `positions.current_price` read pre-market at 07:01 — a PRE-MARKET
PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`** if one were ever owed. The
last **official** close is **669.27 (2026-12-04)** on an `--adjustment all` pull, re-pulled at this
seat and identical to what the 12-04 close seat recorded.

**The $1,107.44 `rebalance_delta` is dollars of VOO to the 70% TARGET (0.70 × 96,308.52 =
67,415.96) — NOT a breach.** ⚠ **DO NOT READ IT AS ONE.** §2 rebalances on *leaving the band*, not
on missing the target. With cash and qty unchanged the **65% floor breaks at VOO 562.5074** and the
**75% ceiling at 908.6658** — re-solved at this seat from the raw share count (99.046311231) and
the fixed $30,000, and **unmoved, because neither input moved.** From the pre-market 669.4699 that
is **−15.9771%** and **+35.7290%**; from the official 12-04 close, **−15.9521%** and **+35.7697%**.
⚠ **The floor is a fixed VOO PRICE, so a falling index shrinks that margin** — it has narrowed
across −16.7704% (12-04 pre-market) → −15.9521% (12-04 close) → **−15.9771%** here, i.e. it
**widened fractionally overnight** on VOO's small pre-market gain. **Recomputed, not carried.**

**NO REBALANCE INTENT IS QUEUED.**

⚠⚠ **ROUTINE 2 — THE SLEEVE NUMBER ABOVE SITS ON A PRE-MARKET MARK. RE-READ `sleeves` AT 09:35
BEFORE CONCLUDING ANYTHING ABOUT THE BAND.** On the official-close basis core is **68.8437%**; on
the 07:01 pre-market mark it is **68.8495%** — a **$19.80 equity difference** on the same holding,
and **neither figure is wrong.** ⚠ **That $19.80 is the smallest pre-market-vs-close equity spread
recorded** (12-04's was $354.59) — ranked against that single prior before being called smallest,
on a two-item series, so it is an observation and not a trend. Both figures are comfortably in
band and the floor is ~16% below the print, so **no plausible intraday move brings §2 into play
today. The point is the basis, not the risk.**

---

## §5 review of open positions — NO OPERAND

`grep -ci 'status: *open'` on `positions.md` → **0**. `alpaca.py positions` returns **exactly one
row** (VOO 99.046311231 sh @ 706.74 avg entry), which is the §2 core and **§5-exempt outright.**
⚠ **`orders --status open` pulled DIRECTLY at this seat → `[]`.** **Nothing is in §7 limbo.**

**LEDGER RECONCILED AND AGREES — no discrepancy between `positions.md` and the broker.**

⚠ **§5.1–§5.4 are ABSENT ON ALL FOUR RULES, NOT PASSING.** §5.1 (no invalidation string exists to
read, so **no `perplexity.py` call was made or owed**), §5.2 (no `timing_window`), §5.3 (no
`entry_price`), §5.4 (no `highest_close` — the field **exists nowhere in the file as a stamped
value**; all grep hits are template or prose). **Absence is a third state, distinct from
current-and-unchanged and from stale, and absent is not a pass.**

⚠ **NO BACKFILL IS OWED FOR 2026-12-04.** The 12-04 close routine stamped nothing and owed nothing
— it recorded explicitly that zero positions were open. **Do not infer a backfill from a missing
`(as of …)` date on a position that does not exist.**

**Core is at −5.2740% unrealized (−$3,691.465924 on a $69,999.989999 basis), `change_today`
+0.015% on the pre-market print. §5 exempts core outright and §2 says core is not sold on news.
DO NOT SELL CORE. This is not a §5 event.** ⚠ The drawdown **narrowed fractionally** from
−5.3018% at the 12-04 official close to **−5.2740%** here, on VOO's small pre-market gain. **Both
figures are index moves, not position-specific events**, and the direction word was computed, not
assumed.

**NO SELL INTENTS ARE QUEUED.**

---

## BUY intents

**NONE.**

Six theses were written and **all six were rejected**. Full reasoning is in `research_log.md` under
`T-2026-12-07-01` … `-06`. In brief:

| Thesis | Candidate | Binding constraint |
|---|---|---|
| `-01` | **MU · SNDK** ← Solidigm / SK hynix terminating its ~**$45B** two-fab NAND project at Marcy, NY (Reuters 12-04, carried 12-06) | ⚠⚠ **The event's own reported cause is "a slowing NAND market" — the thesis would need you to ignore the reason the event happened.** **Part 2:** cancelled **planned future capacity, not existing output**; a source **explicitly cautions against treating the cancelled proposal as lost current NAND production**; drill returned *"No source provided states that the cancellation changes [MU/SNDK]'s NAND supply, pricing, or capital spending"* / *"None reported."* **Part 3:** timing **"Not stated"** for every name, and a greenfield fab is years out. **Rule (viii), 4th dress: $45B is capex Solidigm will NOT spend.** §4 priced-in also FAILS both (MU +12.86%, SNDK +20.58%) — **the weakest of four reasons.** |
| `-02` | **AMD** ← Nvidia's **Form 12b-25** 10-Q delay and internal-controls disclosure ("tone at the top", withdrawn reliance on prior ICFR conclusions) | **Part 1 — there is NO economics channel at all.** NVDA states the weaknesses **"had not resulted in a misstatement of previously issued results"**, and the drill (which asked for a revenue or cost line, *"not its share price, not sentiment"*) returned ***"no economics mechanism … at another publicly traded U.S. company."*** **A named share-price reaction is not a named mechanism** — 2nd appearance in 4 sessions. Rule (iv): AMD's 2nd appearance in 3 sessions. §4 priced-in FAIL +6.34%. |
| `-03` | **TTEK · RTX · TXT · IONQ** ← four same-day government awards (NASA **$1.4B** · F135 sustainment **$2.5B** · US Navy Aerosonde **$31M** · UK ProQure **£12.9M/24 mo**) | **Part 1 — §4's structure is ABSENT, not failed: every named company is the first-order AWARDEE.** No source names a single supplier. **Part 2:** no segment share disclosed anywhere; $31M and ~$8M/yr are immaterial on their face and $2.5B is a **contract action ceiling**, not a booked quarter. **Part 3:** sustainment and a 24-month programme sit at or beyond two quarters. **Government counterparty** in all four, and the UK leg is not a US event. ⚠⚠ **§4 priced-in PASSES TTEK and TXT outright** — carry-forward 9(d). |
| `-04` | **NOC** ← FY adjusted-EPS guidance raised to **$29.35–29.75** from **$28.60–29.10**, **$110B** backlog cited | **Part 1 — an own-results print is a condition, not an event with a second-order leg.** NOC is Company A and **no source names any member of its supply base.** The +$0.75/+$0.65 EPS delta is **NOC's own**, wrong object for §4. ⚠ **Secondary source only; no primary filing verified, and the sweep said so itself.** §4 priced-in FAIL **+5.10%**. |
| `-05` | the **macro / policy / market-outcome complex** (November payrolls **−6,000 jobs** vs ~90k expected · Dec **8–9 FOMC**, 25bp **hike** priced, small 50bp tail · dollar firm, gold falling · a post-quantum-encryption **policy push** · AI-regulation uncertainty) | **Part 1 — no Company A. EIGHTH appearance in ~13 sessions.** ⚠ The post-quantum leg comes closest to a §4 shape and still fails: the sources describe a policy push and a market theme **"rather than identified final regulatory decisions"** — **no enacted rule, no compliance date, no contract, no company figure.** ⚠ **The payroll miss is genuinely large and is recorded as such; "large" is not "actionable under §4."** ZERO `move` calls and ZERO drill queries spent. |
| `-06` | **twenty-two swept items** (Renault/Lithium de France · Sanjiang/Jiahua ×2 · D3 Energy/LNG HUB · Tungsten West/Wolfram · Temas/McLaren · MRI/TMSC · Initech/Shinyoung · Avaada/SJVN · TKMS · Moore Threads · Apollo Micro · NECC/Tata · STI/Samsung · Transnet force majeure · Reko Diq · WEN · Mercedes-Benz · GM automation · Aurora · Ford · Redwire · ManTech · CloudJuncxion · Qatar LNG) | **mixed, and §3 dominates: thirteen of twenty-two are non-US, private or sub-floor.** Also rule (iii) (NECC's contract disclosed **2026-09-30**; Qatar LNG attributed to a **March** event; Ford's print **cannot be placed in the window by its own source**), part 1 (first-order awards and own-results prints), part 2 (Transnet discloses **no commodity, capacity or duration**; Reko Diq's impact is **explicitly unquantifiable**; Redwire's figure is **cumulative YTD**), part 3 (2028 · 2031 · 40 years). ⚠ **GM's and Aurora's items are flagged uncorroborated BY THE SOURCE.** |

**There is nothing for routine 2 to execute today.** ⚠ **This is a successful run, not an empty
one** (§4: *"The correct output of most research runs is no trade"*). **Do not reach for a trade
at 09:35 that this seat declined at 07:01.** No intent exists here to revalidate, and routine 2
is forbidden to originate one.

**`revalidate:` nothing. There is no number for routine 2 to re-check, because there is no
intent.** ⚠ If a future seat ever does queue a BUY, the number to re-check is that candidate's
`move --sessions 5` reading against the 4% threshold **and** VOO's over the identical window.

---

## ⚠⚠ FOR ROUTINE 2 AND FOR THE HUMAN — THE DAY'S ONE REAL STRUCTURE WAS KILLED BY THE REASON THE EVENT HAPPENED

A cancelled fab is the cleanest second-order shape §4 describes: Company A withdraws capacity,
Company B's pricing improves. Solidigm's **~$45B** Marcy, NY cancellation delivered exactly that
shape, with a §3-clean, above-floor candidate tier (**MU**, **SNDK**).

⚠⚠ **It was reported as happening BECAUSE the NAND market is slowing.** The event is a symptom of
the demand weakness that is a **headwind** for the candidates it appeared to help. **A supply-side
reading of it is one half of a two-sided fact**, and that is a failure mode this corpus had not
recorded before: not an unsourced mechanism, not a wrong-object figure, but **an event whose stated
cause runs against its own apparent implication.**

⚠⚠ **AND THE ADMISSION THAT MATTERS: THIS SEAT HAD "MICRON AND SANDISK" IN MIND BEFORE SPENDING
THE DRILL QUERY.** Carry-forward 10 says spend a query to ask, not to confirm. The prompt named no
candidate and asked which producers any **source** connects to the cancellation, with what
mechanism, figure and timing. Every answer came back *"None reported" / "Not stated"*, plus an
unprompted caution against treating cancelled plans as lost output. **Fifth consecutive session in
which a source, and not this agent's discipline, applied the kill.** Asked the other way, there
was a trade here.

### The priced-in column, and a NEW defect instance

| Name | `move_pct` | `priced_in` | vs VOO **−0.11%** | What the reading is |
|---|---|---|---|---|
| **SNDK** | **+20.58%** | true | **+20.69pp** | late, and **with** the thesis |
| **MU** | **+12.86%** | true | **+12.97pp** | late, and **with** the thesis |
| **AMD** | **+6.34%** | true | **+6.45pp** | late |
| **NOC** | **+5.10%** | true | **+5.21pp** | late |
| **RTX** | **+3.95%** | **false** | **+4.06pp** | ⚠⚠ **absolute PASSES, relative FAILS** |
| **TTEK** | **+2.59%** | **false** | **+2.70pp** | ⚠ clean pass, dead on arrival |
| **TXT** | **+1.44%** | **false** | **+1.55pp** | ⚠ clean pass, dead on arrival |
| **NVDA** | **−7.78%** | **true** | **−7.67pp** | ⚠⚠ **`true` on a DECLINE** |
| **VOO** | **−0.11%** | **false** | — | the benchmark, flat |

⚠⚠ **NVDA is a fresh measured instance of carry-forward 9(b).** `alpaca.py:177` takes `abs(move)`,
so a **−7.78% fall after a bad disclosure** prints *"LATE - skip per strategy.md section 4."*
"You are late" presupposes the move went **with** the thesis; here it went against the only thesis
anyone would write. **The flag is right by accident and wrong in reasoning.**

⚠⚠ **RTX IS NEW AND IS THE MIRROR IMAGE: the first measured case where the ABSOLUTE filter passes
(+3.95% < 4%) while the RELATIVE leg FAILS (+4.06pp > 4pp).** Across 12-02 → 12-04 the relative
column only ever **agreed with or tightened** the absolute one; today it **disagrees in the
direction of rejecting**. That strengthens carry-forward 9(a) — the relative leg **discriminates,
it does not loosen** — and it remains **evidence, never the test.** RTX is rejected on **part 1**.

⚠ **The anchor was checked FIRST, per carry-forward 6.** VOO's window is **11-27 (670.00) → 12-04
(669.27) = −0.11%, `priced_in: false`** — **identical to 12-04's reading, because no session has
settled since and the left edge did not move.** So today's `true` readings are the names talking,
not the anchor shifting.

**ROUTINE 2: you have no intent to revalidate, so this section is context, not an instruction. If
a future seat finds itself revalidating a `priced_in: true`, pull `bars --days 14` and check where
the left edge is sitting, check whether the move went WITH or AGAINST the thesis, and check whether
the name is an M&A party — those are grounds to record the reading as uninformative, NEVER grounds
to override the filter.**

---

## SELL intents

**NONE.** Zero open satellite positions; §5 has no operand. Core VOO is §5-exempt.

## REBALANCE intents

**NONE.** `core_in_band: true`, `rebalance_needed: false`, core **68.85%** (**68.8437%** on the
official-close basis) inside the 65–75% band.
