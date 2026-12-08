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
plan_date: 2026-12-08
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-08 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:33 ET:
`is_open: false`, `next_open` `2026-12-08T09:30:00-05:00`, `next_close`
`2026-12-08T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

### WEEK ROLLOVER — NO RESET OWED, AND THIS WEEK THAT IS TRUE BY DATE RATHER THAN BY LUCK

`week_anchor()` imported from `common.py` → **2026-12-07**. Inherited `week_of` →
**2026-12-07**. **They match, and legitimately** — yesterday's 07:01 seat wrote the anchor
unconditionally after routine 5's forward-dating, so the label is now correct by construction
rather than by coincidence. Today is **Tuesday**, mid-week; no rollover is due.
**Counter 0 of 3.**

⚠ **FOR THE HUMAN — carry-forward 2's fix is still owed for the NEXT rollover (Monday
2026-12-14): routine 5 must write `week_anchor(today)`, not the following Monday.** Last
week the bug reached its trigger date and was defused only because the counter was 0. **With
2 or 3 of 3 spent it would silently suppress up to three legal buys.**

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset,
**15th consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run
now" invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~24 sessions. **Benign
for this routine** — routine 1 places no orders. ⚠⚠ **It is NOT benign for routine 2**,
which as scheduled fires **~54 min pre-bell**, where §7 bars it from placing anything. See
state carry-forward 1 and **13**.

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

- **core (VOO): 68.73%** — inside the 65–75% band
- **satellite: 0.00%**, count **0**
- **cash: 31.27%**
- `core_in_band: **true**` · `rebalance_needed: **false**`

Equity **$95,935.129386** = core **$65,935.129386** (99.046311231 sh × **665.70**) + cash
**$30,000.00**. ⚠ **665.70 is `positions.current_price` read pre-market at 07:01 — a
PRE-MARKET PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`** if one were
ever owed. The last **official** close is **662.82 (2026-12-07)**, corroborated at this seat
by `move --symbol VOO --sessions 5` returning `to_close: 662.82`, identical to what the
12-07 close seat recorded.

**On the official-close basis** core is **68.6356%** / equity **$95,649.876010**; on the
07:01 pre-market mark, **68.7289%** / **$95,935.129386** — **a $285.25 equity difference on
the same holding, and neither figure is wrong.** ⚠ Fourth entry in that series
(**$354.59**, **$19.80**, **−$267.42**, **+$285.25**); **it is not single-signed and it is
not converging — do not read a bias into it.**

**The $1,219.46 `rebalance_delta` is dollars of VOO to the 70% TARGET (0.70 × 95,935.13 =
67,154.59) — NOT a breach.** ⚠ **DO NOT READ IT AS ONE.** §2 rebalances on *leaving the
band*, not on missing the target. With cash and qty unchanged the **65% floor breaks at VOO
562.5074** and the **75% ceiling at 908.6658** — **re-solved at this seat** from the raw
share count (99.046311231) and the fixed $30,000, and **unmoved, because neither input
moved.** From the pre-market 665.70 that is **−15.5014%** and **+36.4978%**; from the
official 12-07 close, **−15.1342%** and **+37.0909%**.
⚠ **The floor is a fixed VOO PRICE, so a falling index shrinks that margin.** Close-to-close
it **narrowed** (−15.9521% on 12-04 → −15.1342% on 12-07 as VOO fell); against this
morning's print it **widened** to −15.5014% on VOO's pre-market gain. **Two true directions
on two bases — close-to-close is the comparable series.** Direction words computed, then written.

**NO REBALANCE INTENT IS QUEUED.**

⚠⚠ **ROUTINE 2 — THE SLEEVE NUMBER ABOVE SITS ON A PRE-MARKET MARK. RE-READ `sleeves` AT
09:35 BEFORE CONCLUDING ANYTHING ABOUT THE BAND.** Both figures are comfortably in band and
the floor is ~15% below the print, so **no plausible intraday move brings §2 into play
today. The point is the basis, not the risk.**

---

## §5 review of open positions — NO OPERAND

`grep -ci 'status: *open'` on `positions.md` → **0**. `alpaca.py positions` returns
**exactly one row** (VOO 99.046311231 sh @ 706.74 avg entry), which is the §2 core and
**§5-exempt outright.** ⚠ **`orders --status open` pulled DIRECTLY at this seat → `[]`**, and
`orders --status all` returns **one order in the account's entire history** — the 2026-09-03
VOO core buy, `status: filled`, terminal. **Nothing is in §7 limbo.**

**LEDGER RECONCILED AND AGREES — no discrepancy between `positions.md` and the broker.**

⚠ **§5.1–§5.4 are ABSENT ON ALL FOUR RULES, NOT PASSING.** §5.1 (no invalidation string
exists to read, so **no `perplexity.py` call was made or owed**), §5.2 (no `timing_window`),
§5.3 (no `entry_price`), §5.4 (no `highest_close` — the field **exists nowhere in the file as
a stamped value**; all 11 grep hits are template or prose). **Absence is a third state,
distinct from current-and-unchanged and from stale, and absent is not a pass.**

⚠ **NO BACKFILL IS OWED FOR 2026-12-07.** The 12-07 close routine **held 48 polls to the
post-bell signature** and stamped nothing because there was nothing to stamp. **Do not infer
a backfill from a missing `(as of …)` date on a position that does not exist.**

**Core is at −5.8069% unrealized (−$4,064.860613 on a $69,999.989999 basis),
`change_today` +0.424% on the pre-market print. §5 exempts core outright, §2 says core is
not sold on news, and §7 forbids selling core to fund anything. DO NOT SELL CORE. This is
not a §5 event.** ⚠ The drawdown **narrowed** from **−6.2144%** at the 12-07 official close
to **−5.8069%** here, on VOO's pre-market gain — **direction computed, not assumed.** ⚠⚠ **At
−5.81% this would be 1.19pp from a §5.3 hard stop IF IT WERE A SATELLITE. IT IS NOT.**

⚠ `lastday_price` **662.89** against the official 12-07 close **662.82** = **+$0.070** —
third distinct day in that series (**+$0.050** on 12-04, **+$0.100** on 12-07, **+$0.070**
here). **Counted once per day; do not grow this series by re-reading a static field.**

**NO SELL INTENTS ARE QUEUED.**

---

## BUY intents

**NONE.**

Five theses were written and **all five were rejected**. Full reasoning is in
`research_log.md` under `T-2026-12-08-01` … `-05`. In brief:

| Thesis | Candidate | Binding constraint |
|---|---|---|
| `-01` | **the US-listed lithium producer tier** ← Albemarle permanently abandoning the **Kemerton** refinery, **$2.3–2.6B** of restructuring charges (12-08) | ⚠⚠ **NO SUPPLY IS WITHDRAWN: the sources state ALB's 2027 volumes are UNCHANGED because Kemerton was already idled in February 2026** — the economic event is ten months old (**rule (iii)**). ⚠⚠ **And the stated REASON is that lithium prices *"had not improved sufficiently on a sustained basis"*** — the closure is an **effect of** the weakness a long would bet against. **Rule (v):** no source names a second-order US-listed company. **Part 2 has no operand:** no tonnage, no capacity, no supply share disclosed anywhere. **Rule (viii):** the $2.3–2.6B is a noncash **charge at Company A**. ⚠⚠ **§4 priced-in PASSES ALB at +2.43% (+3.92pp relative, under 4pp but only just)** — carry-forward 9(d). |
| `-02` | **TSLA · GM** ← the **LG Energy Solution** cyberattack halting all 15 plants (detected 12-06) | ⚠ **The only source-stated second-order link in the entire window, and it points at HARM:** TechCrunch names TSLA and GM as **customers** of the halted supplier. §4 requires Company B's economics to **improve**, and §3 permits only outright longs, so **a correct negative read is structurally unactionable here.** **Part 3:** **all seven US plants were back in production within ~36 hours**; 10 of 15 by 22:00 on 12-07. **Part 2:** the **$5.8B / 32.4%** is **LGES's own** revenue exposure (**rule (viii)**); no US company's effect is quantified anywhere. **Rule (v)** on the positive leg: the drill returned *"No source … names a publicly traded U.S. company whose revenue, margins, or production improves."* **§3:** no US-listed competing cell maker above the floor exists. ⚠⚠ **TSLA reads `priced_in: true` on a −10.98% DECLINE** — carry-forward 9(b). |
| `-03` | **AMD** (and **HPE**, the first-order name) ← **Vultr's $1.2B** order for HPE **AMD Helios** AI racks | ⚠⚠ **THE MOST DANGEROUS ENTRY IN TODAY'S LOG, AND MARKED AS SUCH.** Its **mechanism sentence passes cleanly, single-clause and source-named** — AMD really supplies the Instinct GPUs and EPYC CPUs — and **both priced-in columns pass (AMD +0.22% / +1.71pp; HPE −1.43% / +0.06pp).** Everything that killed it is sourcing: ⚠⚠ **rule (iii) — the event is HPE's 2026-12-02 release, six days old, surfaced by a `--recency day` sweep because recency filters return RE-REPORTING, not new facts**; **part 3 — *"no available source states when HPE will recognize the Vultr amount"***, not confirmed in guidance, and the one dated reference (**Helion, Q2 2027**) is beyond two quarters; **part 2 — no component-level allocation exists, and the sources do not even state whether $1.2B is bookings, contract value or expected revenue** (**rule (viii)**); **rule (iv) — AMD's THIRD appearance in four sessions on three unrelated events.** |
| `-04` | the **macro / policy / market-outcome complex** (**FOMC 12-08/09**, ~95–100% priced for a **25bp hike** — ⚠ an estimate, not a decision · funding deadline **12-12** · Iran / Hormuz diplomacy signals · Nvidia's 10-Q now expected **12-09** · **Tesla/SpaceX merger talks TERMINATED**) | **Part 1 — no Company A. NINTH appearance of this standing object in ~14 sessions.** Nvidia's 10-Q was fully disposed one session ago as `T-2026-12-07-02`; **a re-dated expectation is not a new event (rule (iii)) and ZERO new queries were spent.** Tesla/SpaceX is **M&A, outside §4** — and it is **the negation of a non-event**, the 12-04 seat having already recorded that Tesla's chair said there was no agreement. ⚠ **The Fed hike is the largest scheduled item in the window and is recorded as such; "large" is not "actionable under §4."** |
| `-05` | **nineteen swept items** (Boardwalk Borealis FID · Verizon/Fidium/Array · AbbVie–Genmab Epkinly delay · UAMY · TNXP · NUBURU/Tekne · Silynxcom · Saab/USMC · Elbit · R.Power/Statkraft · BPCL · Apollo Micro · Rheinmetall · Russian refining · Qatar LNG · EGA Al Taweelah · N. China steel · Michoacán avocado · Kermanshah) | **mixed, and §3 dominates: eleven of nineteen are non-US, private or sub-floor.** Also **part 3** on the window's largest real commitment (**Boardwalk's 1.75 Bcf/d, in-service 2029-12-01**), **part 1/M&A** (Verizon), **rule (v)** (Boardwalk's unnamed *"investment-grade shippers"*; Elbit's and Silynxcom's unnamed customers; AbbVie–Genmab names no affected third party), **rule (iii)** (Russian outages are **cumulative since November** and the refiner complex was disposed 12-02; Qatar LNG attributed to a **March** event; Kermanshah shut **11-30**), and ⚠ **one item that RESTORES supply** (EGA Al Taweelah back to full capacity — the wrong direction for a tightening thesis). |

**There is nothing for routine 2 to execute today.** ⚠ **This is a successful run, not an
empty one** (§4: *"The correct output of most research runs is no trade"*). **Do not reach
for a trade at 09:35 that this seat declined at 07:01.** No intent exists here to
revalidate, and routine 2 is forbidden to originate one.

**`revalidate:` nothing. There is no number for routine 2 to re-check, because there is no
intent.** ⚠ If a future seat ever does queue a BUY, the number to re-check is that
candidate's `move --sessions 5` reading against the 4% threshold **and** VOO's over the
identical window.

---

## SELL intents

**NONE.** Zero open satellite positions; §5 has **no operand**. The single broker row is the
§2 core, which §5 exempts.

## REBALANCE intents

**NONE.** `core_in_band: true` on both bases (68.73% pre-market / 68.64% on the 12-07
official close). The 65% floor sits at **VOO 562.5074**, ~15% below the print.

---

## ⚠⚠ FOR ROUTINE 2 AND FOR THE HUMAN — TODAY'S LESSON IS THE ONE A GOOD-LOOKING LOG HIDES

Two of today's five rejections are the kind §4's honest-broker rule exists for.

**`T-2026-12-08-01` (Albemarle / lithium) is the second consecutive session in which the
day's one clean supply-withdrawal shape died on the second half of a two-sided fact.**
Yesterday it was a NAND fab cancelled *because the NAND market is slowing*. Today it is a
lithium refinery abandoned *because lithium prices have not recovered* — and, worse, a
refinery that **had already been idle for ten months**, so the 12-08 headline withdraws no
supply at all. **A cancelled-capacity headline is not a supply event until you have checked
both why it happened and whether the capacity was still running.**

**`T-2026-12-08-03` (AMD / the Vultr–HPE Helios order) is the more instructive one, because
nothing about it looks wrong.** The mechanism sentence is single-clause, causally real and
**named by the source rather than inferred**. Both priced-in columns pass. A seat that wanted
a trade today had a candidate here that would have read as rigorous in the log. **It failed
only on sourcing discipline — a six-day-old event, no component allocation, no recognition
timing — and those are exactly the checks that feel skippable when the story is good.**
⚠ **AMD is now on its third appearance in four sessions across three unrelated events. That
is a pattern in the agent's reaching, not in the market's opportunities.**

⚠⚠ **AND THE FILTER DID NOT HELP ON EITHER.** §4's priced-in check **passed ALB, AMD and HPE
all on both columns** while every one of them was structurally dead, and it **flagged TSLA
"LATE — skip" on a −10.98% DECLINE.** Carry-forward 9(b) and 9(d), third session running:
**the filter is evidence, never the test.**
