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
plan_date: 2026-12-18
generated_by: 1-premarket-research
market_open_today: yes
```

Market opens **2026-12-18 at 09:30 ET and closes at 16:00 ET** (`clock` 07:01:17 ET:
`is_open: false`, `next_open` `2026-12-18T09:30:00-05:00`, `next_close`
`2026-12-18T16:00:00-05:00`). **NOT a holiday** — closed because it is pre-market, and
**both** fields carry **today's** date, which is the pre-market signature.
⚠ **Read off the DATES, not the boolean: FALSE has three meanings — holiday, pre-market,
post-bell — and TRUE has one.** `next_close` **16:00** confirms a **full 6.5-hour session.**

**Selftest 5/5, exit 0.** `trading_enabled: true`, LIVE against the paper account,
`trading_blocked: false`, equity **$95,346.30** at the selftest's read.

### WEEK ROLLOVER — NO RESET OWED, BENIGN MATCH, BOTH LEGS TESTED

`week_anchor(2026-12-18)` → **2026-12-14**. Inherited `week_of` → **2026-12-14**. They
**MATCH**, and the match is the legitimate kind: Monday's routine-1 seat performed the reset,
and today is **Friday 2026-12-18**, ISO **2026-W51 weekday 5** — **inside** the week whose
Monday is 2026-12-14. Counter stays **0 of 3**; this is the **17th unused week** (same week as
yesterday, so the ordinal does not advance).

⚠ **Carry-2's distinguishing test, both legs:** the bug produces a *matching* label too, by
forward-dating it, so the match alone proves nothing — `week_anchor(today)` must equal the
stored label **and** today must fall inside that ISO week. **Both hold. Nothing was suppressed.**
⚠⚠ **TODAY IS THE FRIDAY carry-2 WARNS ABOUT.** Routine 5's Step 6 says set `week_of` to *"next
Monday"*; **it must instead write `week_anchor(today)` → `2026-12-14`**, or Monday 2026-12-21's
backup reset cannot fire. **At a 0 counter this is a value no-op; it is not harmless at 2 or 3
of 3.** The prompt fix is still owed.

⚠ **This seat fired ~07:01 for an 08:00 slot (~59 min early)** — the standing offset, **43rd
consecutive early firing**, exactly the EDT→EST delta. Per `control.md`, manual "Run now"
invocations are indistinguishable from scheduled ones, so **no single timestamp is
diagnosable**; the evidence is the pattern across five routines over ~30 sessions. **Benign for
this routine** — routine 1 places no orders. ⚠⚠ **It is NOT benign for routine 2**, which as
scheduled fires **~54 min pre-bell**, where §7 bars it from placing anything. See state
carry-forward 1 and **13**.

---

## Gates — all open, and nothing was bought anyway

| Gate | State | Blocks a buy? |
|---|---|---|
| `TRADING_ENABLED` | **true** | no |
| Circuit breaker (§6) | **INACTIVE**, `consecutive_closed_losses: 0` of 3, `halt_triggered_at: none` | no |
| `HALT_CLEARED_AT` | `none` — and **none is needed**, there is no halt to clear | no |
| Weekly cap (§6) | **0 of 3 used**, week of 2026-12-14 | no |
| Satellite deployment (§2) | **0.00%**, **$30,000.00 cash uncommitted** | no |
| `control.md` Notes | **(none)** | no |
| `alerts.md` Open incidents | **(none)**, nothing SYSTEMIC | no |

⚠ **Every structural gate was open. The six candidates were rejected on their merits, not
blocked by a rule** — which is the only condition under which a no-trade day carries
information.

---

## Ledger reconciliation — `positions.md` and Alpaca AGREE

Re-pulled at this seat, not inherited from `state.md`:

- `grep -ci 'status: *open' positions.md` → **0**
- `alpaca.py positions` → **one row**, `VOO` 99.046311231 sh @ 706.74 avg entry, the §2 **core**
  sleeve, **§5-EXEMPT** and untracked in `positions.md` by design
- `alpaca.py orders --status open` → **`[]`**
- Unrealised on core: **−$4,653.690933 (−6.648%)** at the pre-market print 659.755; intraday
  **−$118.360342 (−0.181%)**

**Nothing to reconcile, and both sides say so.** ⚠ Per carry-12 **no "nothing to reconcile" note
was appended to `positions.md`** — with zero positions the per-position instructions have no
operand, and those notes are much of why that file is 407 KB describing nothing. **Read the
absence as the reconciliation having been DONE and agreed, not skipped.**

---

## Sleeves — §2 IN BAND, NO REBALANCE INTENT

| | Value | % of equity |
|---|---|---|
| Core (VOO) | $65,346.299066 | **68.5357%** |
| Satellite | $0.00 | 0.00% |
| Cash | $30,000.00 | 31.4643% |
| **Equity** | **$95,346.30** | |

`core_in_band: true`, `rebalance_needed: false`. The **$1,396.11** `rebalance_delta` is distance
to the 70% **target**, not a breach of the 65–75% band. **65% floor at VOO 562.5074, ceiling
908.6658.** Floor margin **$9,632.013352**, from carry-16's identity `d = core − (13/7)·cash`
(cross-checked against `(core − 0.65·eq)/0.35` = $9,632.011617, agreeing to 0.0017 of rounding).
⚠ **The naive `core − 0.65·eq` = $3,371.204066 understates it by exactly 1/0.35 = 2.857×** — use
the identity, not the naive form.

⚠⚠ **THESE PERCENTAGES REST ON A PRE-MARKET PRINT AND ARE NOT A SETTLED BASIS.** Yesterday's
settled basis was core **$65,452.773851** / equity **$95,452.773851** / core **68.5708%** off the
**660.83** official close. Today's equity reads **$95,346.30**, i.e. **−$106.473851** against it —
**carry-6's pre-market-vs-close series, 11th entry, RANKED BEFORE BEING WRITTEN: 2nd-SMALLEST of
the eleven by magnitude, NOT a record** (+$785.436833 stands), and it **ends a four-reading run of
positives** (now seven positive / four negative of eleven). ⚠ `lastday_price` **660.95** against the
**660.83** settled close = **+$0.120** — **carry-6's 10th entry, 3rd-LARGEST of ten by magnitude,
NOT a record** (−$0.380 stands), and **the first positive after five consecutive negatives, which
is still not a direction.** ⚠⚠ **NEW AND WORTH ONE LINE: the selftest and `sleeves` read equity
IDENTICAL to the cent this morning ($95,346.30 both), where 12-14/12-15/12-17 read $20.80 / $22.78
/ $30.70 apart inside the same minute. The gap can be ZERO, so it is not a fixed artifact — which
is further reason the endpoint cannot be corrected for, only avoided.**

---

## §5 sell rules — NO OPERAND, WHICH IS A COMPLETE RESULT

**Zero open satellite positions.** §5.1 and §5.2 — the two this run can assess — had **nothing to
assess**: no thesis to invalidate, no timing window to expire. **No Perplexity query was spent on
position news, because there is no position.** §5.3 and §5.4 are the midday run's, and there is
nothing queued as breaching. **No `sell_rule_status` was written to `positions.md` and none is
owed.**

⚠⚠ **CORE VOO IS §5-EXEMPT AND MUST NOT BE SOLD — re-derived here, NOT read off a label**
(carry-6), from one fresh `bars --symbol VOO --days 160 --adjustment all` pull, 74 sessions since
the 2026-09-03 entry: high since entry **716.29 (2026-10-06)**, entry-date close **708.88**, both
unchanged. On the **660.83** settled close core is **−6.4960%** from the 706.74 entry (**+3.5618
above** the −7% level 657.2682) and **−7.7427%** from the high (**+16.1690 / +2.5081% above** the
−10% level 644.6610). **Both §5.3 and §5.4 are currently UN-met, having been met for weeks.**
⚠ **660.83 is the 10th-LOWEST of the 74 sessions** (632.88, 635.01, 639.87 are the three lowest) —
a large recovery still sitting in the bottom seventh of the range. ⚠ **Not a `highest_close` stamp**
— 716.29 is computed for a position `positions.md` deliberately does not track.
⚠⚠ **A later seat must RE-DERIVE before quoting any of this. One ordinary session flipped it on
12-17 and can flip it back.**

---

## BUY intents

**NONE.**

Six candidates were examined and all six were rejected, each on a **named, published fact** rather
than on judgment:

| Thesis | Candidate | Failed on |
|---|---|---|
| `T-2026-12-18-01` | LRCX · AMAT · KLAC ← Micron's $25B Marcy NY plant | **part 3** — production **2031**, ~17 quarters out; and **part 2** — first-half FY27 capex guided **DOWN** to ~$24B from ~$25B. All three also `priced_in: true` **upward** (+12.05% / +9.91% / +11.30%) |
| `T-2026-12-18-02` | STLD ← Nucor's Q4 EPS guidance raise | **part 1** — the mechanism sentence cannot be finished; a common commodity cause acting on two peers is not a Company A → Company B path, and **STLD has already published the same Q4 guidance itself** |
| `T-2026-12-18-03` | LMT · NOC · PL ← the 12-17 Department of War awards | **part 2** — $90M / $135M ceilings are ~0.1–0.2% of LMT; NOC's value undisclosed; PL's is "seven-figure" and PL fails **§3** on market cap |
| `T-2026-12-18-04` | LNG EPC / equipment ← TotalEnergies–NextDecade Train 6 / RG2 | **part 2** — no dollar value, no US-listed beneficiary named; **part 3** — pre-FID, subject to approvals |
| `T-2026-12-18-05` | none ← claims 181k · import prices · core PCE estimates · Block's DOJ deal | **part 1** — no company-level path; and the claims print is **self-caveated as distorted** |
| `T-2026-12-18-06` | sweep (Texas grid reviews · WOLF · NUE · SOCOM · Fincantieri · Optimum) | reporting states cloud orders **not** cut; §3 and first-order exclusions dispose of the rest |

⚠⚠ **THE TWO MOST USEFUL FINDINGS OF THE RUN BOTH RAN BACKWARDS FROM THEIR HEADLINES.** Micron's
"$25B plant / record quarter" sits on a **capex guidance cut** and a **2031** production date; the
Texas data-center story's own suppliers say **orders were not cut**. **A seat that read the
headlines and skipped the filings builds two theses today, both wrong.**

⚠ **Per §4's honest-broker rule, this is a successful run.** 395 theses have now been written here
and **none has ever been accepted** — recounted at this seat, not incremented: archives **87 + 129 +
103 = 319** plus **76** live = **395**, and `grep -cE '^### T-.*— ACCEPTED'` returns **one match,
which is the template line at `research_log.md:24`.** It reconciles with the increment (389 + 6), so
both methods agree. ⚠⚠ **A disciplined filter and a never-exercised execution path produce an
IDENTICAL log, and routine 2 has still never been handed a real BUY to drop — do not read the
funnel as validated OR as broken.**

---

## SELL intents

**NONE.** Nothing is held that §5 can reach. **Core VOO is exempt — do not sell it.**

---

## REBALANCE intents

**NONE.** Core **68.5357%** is inside the §2 65–75% band; `rebalance_needed: false`.

⚠ **If the open run's own `sleeves` call shows core outside the band on live quotes, that call
governs, not this one** — this plan was written against a pre-market print that is **not** a
settled basis (see the Sleeves section). **Re-check before acting; do not inherit these
percentages.**

---

## Revalidate at 09:35 — what to re-check and why

There are no intents to revalidate. **Nothing on this plan requires a fresh quote**, because
nothing on it proposes an order.

If the open run reaches a session with the plan dated **2026-12-18** (it is), the correct outcome
is: confirm the gates, confirm core is in band on live quotes, place **nothing**, and log it.
⚠⚠ **Routine 2 will again fire ~54 min pre-bell. With an empty plan the carry-13 branch costs
nothing today — the 15th such session — but it is STILL undecided, and it is only ever paid for by
a plan that carries a BUY.**
