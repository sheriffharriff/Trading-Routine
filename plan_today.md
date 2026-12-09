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
plan_date: 2026-12-09
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-09 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:28 ET:
`is_open: false`, `next_open` `2026-12-09T09:30:00-05:00`, `next_close`
`2026-12-09T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account.

### WEEK ROLLOVER — NO RESET OWED

`week_anchor()` imported from `common.py` → **2026-12-07**. Inherited `week_of` →
**2026-12-07**. **They match, and legitimately** — Monday's 07:01 seat wrote the anchor
unconditionally after routine 5's forward-dating, so the label is correct by construction.
Today is **Wednesday**, mid-week; no rollover is due. **Counter 0 of 3.**

⚠ **FOR THE HUMAN — carry-forward 2's fix is still owed, and the next exposure is now THREE
SESSIONS AWAY (Monday 2026-12-14): routine 5 must write `week_anchor(today)`, not the
following Monday.** Last week the bug reached its trigger date and was defused only because
the counter was 0. **With 2 or 3 of 3 spent it would silently suppress up to three legal
buys.**

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset,
**16th consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run
now" invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~25 sessions. **Benign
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

- **core (VOO): 68.61%** — inside the 65–75% band
- **satellite: 0.00%**, count **0**
- **cash: 31.39%**
- `core_in_band: **true**` · `rebalance_needed: **false**`

Equity **$95,575.591277** = core **$65,575.591277** (99.046311231 sh × **662.07**) + cash
**$30,000.00**. ⚠ **662.07 is `positions.current_price` read pre-market at 07:01 — a
PRE-MARKET PRINT, NOT A CLOSE**, and **not eligible to stamp a `highest_close`** if one were
ever owed. The last **official** close is **665.67 (2026-12-08)**, corroborated at this seat
by a fresh `bars --adjustment all` pull (**665.67**/44,798/1,188) and by
`move --symbol VOO --sessions 5` returning `to_close: 665.67`.

**On the official-close basis** core is **68.7279%** / equity **$95,932.157997**; on the
07:01 pre-market mark, **68.6112%** / **$95,575.591277** — **a $356.57 equity difference on
the same holding, and neither figure is wrong.** ⚠ **Fifth entry in that series**
(**+$354.59**, **+$19.80**, **−$267.42**, **+$285.25**, **−$356.57**) — **largest in
magnitude of the five, ranked before being written**, and **still not single-signed and not
converging. Do not read a bias into it.**

**The $1,327.32 `rebalance_delta` is dollars of VOO to the 70% TARGET (0.70 × 95,575.59 =
66,902.91) — NOT a breach.** ⚠ **DO NOT READ IT AS ONE.** §2 rebalances on *leaving the
band*, not on missing the target. With cash and qty unchanged the **65% floor breaks at VOO
562.5074** and the **75% ceiling at 908.6658** — **re-solved at this seat** from the raw
share count (99.046311231) and the fixed $30,000, and **unmoved, because neither input
moved.** From the pre-market 662.07 that is **−15.0381%** and **+37.2462%**; from the
official 12-08 close, **−15.4976%** and **+36.5040%**.
⚠ **The floor is a fixed VOO PRICE, so a falling index shrinks that margin.** Against this
morning's print the margin **NARROWED** to −15.0381% from −15.4976% at the 12-08 close, as
VOO gave back ground pre-market. **Close-to-close is the comparable series and only one
close exists since; the narrowing is measured against a pre-market print, so the basis is
stated rather than assumed.** Direction computed, then written.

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
§5.3 (no `entry_price`), §5.4 (no `highest_close` — `grep -c 'highest_close'` returns **168
matches but exactly ONE field line**, `positions.md:53`, still the template's `0.00`; the
other 167 are prose *about* the field). **Absence is a third state, distinct from
current-and-unchanged and from stale, and absent is not a pass.**

⚠ **NO BACKFILL IS OWED FOR 2026-12-08.** The 12-08 close routine **held 44 polls to the
post-bell signature** and stamped nothing because there was nothing to stamp. **Do not infer
a backfill from a missing `(as of …)` date on a position that does not exist.**

**Core is at −6.3206% unrealized (−$4,424.398722 on a $69,999.989999 basis),
`change_today` −0.572% on the pre-market print. §5 exempts core outright, §2 says core is
not sold on news, and §7 forbids selling core to fund anything. DO NOT SELL CORE. This is
not a §5 event.** ⚠ The drawdown **WIDENED** from **−5.8112%** at the 12-08 official close
to **−6.3206%** here, on VOO's pre-market give-back — **direction computed, not assumed.**
⚠⚠ **At −6.32% this is now 0.68pp from a §5.3 hard stop IF IT WERE A SATELLITE — the
narrowest that gap has been. IT IS NOT A SATELLITE.** §5 exempts core; the exemption is what
governs, and it does not weaken as the number gets closer. ⚠ **The flag is raised because it
would be equally right to raise it had VOO risen — the direction is noise.**

⚠ `lastday_price` **665.88** against the official 12-08 close **665.67** = **+$0.210** —
**fourth distinct day** in that series (**+$0.050** 12-04, **+$0.100** 12-07, **+$0.070**
12-08, **+$0.210** here). ⚠ **All four positive and today's is the largest, ranked before
being written** — and **four same-signed readings is still not a bias to correct for.**
**Counted once per day; do not grow this series by re-reading a static field.**

**NO SELL INTENTS ARE QUEUED.**

---

## BUY intents

**NONE.**

Five theses were written and **all five were rejected**. Full reasoning is in
`research_log.md` under `T-2026-12-09-01` … `-05`. In brief:

| Thesis | Candidate | Binding constraint |
|---|---|---|
| `-01` | **MU · SNDK** (the US-listed memory tier) ← the **DRAM/NAND price surge**, named and quantified as a **cost squeeze at HP** (Personal Systems operating margin **3.0% vs 5.8%**; memory and storage **~15–18% → ~40% of that segment's bill of materials**) | ⚠⚠ **THE MOST DANGEROUS ENTRY IN TODAY'S LOG AND MARKED AS SUCH — part 1 PASSES cleanly, single-clause, and the harmed party is named and quantified.** **Part 2 has NO OPERAND:** *"None identified… the sources are silent on the requested company-level disclosures"* — no realised price, no segment, no revenue share at either candidate; the one hard figure is a **bill-of-materials share at Company A** (**rule viii, sixth dress**). ⚠⚠ **Part 3 FAILS BY REVERSING: Bernstein is reported DOWNGRADING Micron and expecting NAND to peak within ~6 months and DRAM within ~12; TrendForce expects NAND flat to −5% in Q1 2027; one source says the y/y increases ALREADY PEAKED IN AUGUST.** §4 allows two quarters — **the sources put the peak inside that window.** **Rule (v):** no source names a beneficiary. **Rule (iv):** the memory tier's second appearance in three sessions. ⚠ **MU reads `priced_in: true` on a −9.11% DECLINE** — carry-forward 9(b). |
| `-02` | **TSLA · GM** ← the **LG Energy Solution** cyberattack, now with a reported **force-majeure declaration** and a **completed restart** | **Rule (iii):** fully disposed one session ago as `T-2026-12-08-02`, and ⚠ **the only new facts make the rejection STRONGER: 13 of 15 plants resumed by 12-08 and full restart was expected 12-09 morning — a three-day outage that is already over cannot move any company's reported results (part 3).** The force-majeure report was **checked rather than waved past**: it reallocates contractual liability between LGES and its customers and **creates revenue at no named third party.** ⚠ **The only source-named second-order parties are HARMED customers, and §3 permits outright longs only — a correct negative read is structurally unactionable.** **ZERO queries spent.** |
| `-03` | **ALB** / the US-listed lithium tier ← **Kemerton** non-restart, **re-reported** in the 12-08/09 window | **Rule (iii) dominates — this is `T-2026-12-08-01` returning through a different sweep, which is exactly what a `--recency day` filter does: it returns RE-REPORTING, not new facts.** ⚠ Today's coverage **strengthens** yesterday's second kill in the source's own words — the **February 2026 idling** now appears in the same sentence as the 12-08 announcement, so **no supply is withdrawn** and the economic event is **ten months old.** **ZERO new queries spent.** ⚠⚠ **One instrument reading: ALB has flipped from +2.43%/`false` yesterday to −4.09%/`true` today on an UNCHANGED event — the filter now says "LATE — skip" about a name that got cheaper.** |
| `-04` | the **macro / policy / market-outcome complex** (**FOMC decides TODAY**, ~95% priced for **+25bp to 4.00–4.25%** — ⚠ an expectation, not a decision · Q3 GDP **+4.3%** · Oct PCE **3.8%**/~3.84% core · Nov u-rate **4.0%** with payrolls **−6,000** · Q3 productivity **+4.9%** · ⚠ **USTR Section 301 report DELAYED** pending a Trump–Xi meeting · **ITC** potassium-phosphate sunset vote **scheduled** · funding deadline **12-12**) | **Part 1 — no Company A. TENTH appearance of this standing object in ~15 sessions.** ⚠ **Three legs named because each is the shape that most tempts a thesis: (a) the Fed hike is the window's largest scheduled item and "large" is not "actionable under §4"; (b) the Section 301 delay is a non-event about a non-event — a postponement of a report never issued, naming no company, and a delay FEELS like information while changing nothing reported; (c) the ITC vote has no outcome and no company named.** **ZERO queries spent.** |
| `-05` | **twenty swept items** (Hanwha Ocean 10 LNG carriers · IP/DS Smith containerboard · AVAV · LULU · HPQ · BAE · Trafigura · Ashtead/SailPoint/Wiley · Casey's · Papua LNG/Marubeni · Tungsten West · Stibcorp antimony · Samsung/Meere · Oklo/Zeno · Lindian/Iluka · FOFO/U Power · DCM Shriram · Dynacor · CBAK · Morozov · ITC/USTR/Commerce) | **mixed, and §3 dominates: eleven of twenty are non-US, private or sub-floor.** ⚠⚠ **The window's LARGEST disclosed commitment (Hanwha Ocean, ~₩3.2tn / 10 LNG carriers) was DRILLED rather than dismissed on assumption, and the drill killed it: buyer unnamed — *"a shipowner in the Americas"* — sources EXPLICITLY SILENT on containment, propulsion and equipment suppliers, *"no source identifies a US-listed supplier"*, and delivery by H1 2031, ~18 quarters past the §4 horizon.** Also **rule (iii)** (IP/DS Smith signed **11-28**), **part 1** (AVAV, Casey's, Ashtead, SailPoint, CBAK all first-order), **rule (v)** (LULU names no affected third party; BAE's "up to $145M" IDIQ has no funded value), and ⚠ **one item whose disclosed figure belongs to a DIFFERENT CONTRACT than the one announced** (Lindian's 10,000/20,000 dmt figures sit on a separate term sheet with an unnamed refiner — the source says so). |

**There is nothing for routine 2 to execute today.** ⚠ **This is a successful run, not an
empty one** (§4: *"The correct output of most research runs is no trade"*). **Do not reach
for a trade at 09:35 that this seat declined at 07:01.** No intent exists here to
revalidate, and routine 2 is forbidden to originate one.

**`revalidate:` nothing. There is no number for routine 2 to re-check, because there is no
intent.** ⚠ If a future seat ever does queue a BUY, the number to re-check is that
candidate's `move --sessions 5` reading against the 4% threshold **and** VOO's over the
identical window — **and per today's new finding, `from_close` and `to_close` must be
printed, not just the boolean.** See the IP defect below.

---

## SELL intents

**NONE.** Zero open satellite positions; §5 has **no operand**. The single broker row is the
§2 core, which §5 exempts.

## REBALANCE intents

**NONE.** `core_in_band: true` on both bases (68.61% pre-market / 68.73% on the 12-08
official close). The 65% floor sits at **VOO 562.5074**, ~15% below the print.

---

## ⚠⚠ FOR ROUTINE 2 AND FOR THE HUMAN — A NEW TOOL DEFECT THAT CAN MANUFACTURE A PRICED-IN VERDICT

`alpaca.py move --symbol IP --sessions 5` returned **`from_close: -42.12`** — a **negative
price** — with `move_pct: -173.03` and **`priced_in: true`, verdict "LATE - skip"**.

**International Paper completed its DS Smith spin-off, and the spin-off adjustment factor is
larger than the price, so `bars --adjustment all` returns every session before 2026-12-07 as
negative** (11-27 **−44.78** … 12-04 **−42.75**, then **+32.055** on 12-07). The **same
sessions on `--adjustment raw`** are ordinary positive prices (34.30 … 32.745).

⚠ **`session_move` (`alpaca.py:160`) does not sanity-check its operand**: it computes
`pct(last - first, first)` and then `abs(move) > 4`, so a negative `first` flips the sign and
returns a confident verdict **for a reason unrelated to any news.**

⚠⚠ **BOTH DIRECTIONS ARE REAL AND THE SILENT ONE IS WORSE.** Today's is the loud direction —
a bogus **FAIL**, costing only a skipped candidate. But the factor is arbitrary: **a
corporate action that leaves `from_close` slightly BELOW `to_close` manufactures a small,
innocuous `move_pct` that reads `priced_in: false`** — **a clean PASS created by a corporate
action**, indistinguishable in the JSON from a genuinely un-moved stock. ⚠ **A seat reading
only the boolean would see neither case.** This one was caught **only because this seat
printed `from_close` and `to_close`**, which the routine prompt does not require.

⚠⚠ **AND IT IS A LIVE §5.4 HAZARD.** `positions.md` requires `highest_close` and the close
it is compared against to share one `--adjustment all` basis. **For a position held through a
spin-off that basis can be negative, and the trailing-stop arithmetic becomes meaningless.**
Same family as the 2026-09-28 VOO ex-dividend finding — but a dividend scaled closes by
**0.997432** (small, silent); **a spin-off inverted the sign.**

**Two cheap, independent fixes: (1) `session_move` should `c.fail` on any non-positive close
rather than return a verdict; (2) every priced-in citation should print `from_close` and
`to_close`.** Carried as **state carry-forward 15.**

---

## ⚠⚠ TODAY'S LESSON — THE REAL FILTER WAS A QUESTION, NOT A THRESHOLD

**`T-2026-12-09-01` is the third consecutive session in which the day's one clean
second-order shape died on what the sources say about its own cause.** 12-07: a ~$45B NAND
fab cancelled *because the NAND market is slowing.* 12-08: a lithium refinery abandoned
*because lithium prices had not recovered*, and already idle ten months. **Today: the memory
price surge — whose own coverage says the price cycle driving it is at or past its peak, with
NAND forecast flat-to-down in Q1 2027.**

**The pattern is now stable enough to state as a rule: a price or capacity fact is not a
thesis until you have asked the sources what they expect to happen to it NEXT.** That
question is **invisible in a priced-in reading** and **absent from this routine's checklist**
— the drill prompt had to carry it deliberately, and it is the clause a seat looking for
permission would not have written. ⚠ **Eighth consecutive session in which a SOURCE, not this
agent's discipline, applied the kill. The query was spent to ask. Had it been spent to
confirm, there was a trade here — and MU at −9.11% would have looked cheap rather than
crowded.**

⚠⚠ **AND SWEEPS 4 AND 6 — THE TWO THAT REQUIRE A SOURCE TO NAME A BENEFICIARY — BOTH
RETURNED EXPLICIT NULLS TODAY.** *"No qualifying cases were identified"* and *"no qualifying
publicly traded U.S. company can be established with sufficient evidence."* **Both sweeps
have found things on other days. The correct reading of today's null is that the window held
no §4 structure — not that the sweeps need loosening.**

⚠ **A CORRECTION TO AN INHERITED CLAIM, RECORDED BECAUSE IT CUTS AGAINST A CONVENIENT ONE.**
Carry-forward 9(a) held that the relative leg *"discriminates, it does not loosen."* **That
run ended today: SNDK (−4.44%) and ALB (−4.09%) both FAIL the absolute test and PASS the
relative leg**, because VOO is itself down **2.05%**. The structure is general — **the
relative leg is tighter only while the index is DOWN; with VOO up x%, a candidate up (4+x)%
fails absolutely and passes relatively.** It is **not a drop-in tightening**, and the ask in
9(a) has to be stated that way from now on.
