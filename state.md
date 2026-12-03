# State

**AGENT-OWNED. Rewritten by every run. This is the run-to-run state machine.**

Each routine starts blind — a fresh clone, no conversation history, nothing but these files.
This file is what the previous run left behind. Read it before you do anything.

The block below is parsed by `scripts/common.py` and gates real behavior (`alpaca.py buy`
refuses to submit while the circuit breaker is active). Keep the `key: value` format exactly.

⚠⚠ **KEEP `last_run`/`prior_run` TO ONE SENTENCE EACH, AND KEEP THIS FILE SHORT.** The byte
count is reported in this run's output and commit message, **never inside this file** — a
precise self-reference is a fixed point (carry-forward 6). The 11-27 review asked for a **cap
enforced in code** — **unactioned for sixteen runs.** A value needing a paragraph belongs in
`journal.md`.

```
last_run: 2026-12-03 15:17 ET 4-market-close-journal — INSURANCE COMMIT MID-RUN, NOT A FINISHED RUN; fired ~59 min early into an OPEN session (next_close 16:00), holding for the real close per the 11-09/11-10/11-11/12-01/12-02 precedent; zero satellite positions so Step 2 has no operand.
prior_run: 2026-12-03 11:41 ET 3-midday-management — selftest 5/5, market OPEN, ZERO satellite positions at broker and in ledger so §5 had no operand; core 69.16% in band; zero orders, zero alerts.
week_of: 2026-11-30
new_positions_this_week: 0
consecutive_closed_losses: 0
circuit_breaker: INACTIVE
halt_triggered_at: none
core_established: true
core_ticker: VOO
core_pct: 69.147
satellite_pct: 0.0
cash_pct: 30.853
open_thesis_ids: none
```

⚠ Sleeve percentages are on a **15:17 INTRA-SESSION basis** (VOO `current_price` 678.8124,
equity $97,239.57). **Not a settled close** — not eligible for a §5.4 high-water stamp
(carry-forward 5). To be rewritten from the official close before this run ends.

---

## Where things stand (2026-12-03 close seat — insurance commit written mid-hold)

- ⚠⚠ **THIS IS AN INSURANCE COMMIT, NOT A COMPLETED RUN.** If the next seat reads this as
  final, the close routine's own numbers are missing. The finished rewrite replaces it.
- ⚠ **MARKET OPEN AT START — SIXTH CONSECUTIVE SESSION IN THIS SHAPE.** `clock` 15:17:06 ET:
  `is_open: true`, `next_close` **today 16:00** — 43 min *after* this seat began. Routine 4
  exists to write official closes, and at 15:17 no 2026-12-03 close existed.
- **ZERO OPEN SATELLITE POSITIONS. STEP 2 HAS NO OPERAND.** Broker returns one row, VOO
  99.046311231 @ 706.74 avg entry, the §2 core, §5-exempt by design. `grep -ci 'status: *open'`
  on `positions.md` → **0**. Ledger and broker agree.
- ✅ **ONE ORDER IN THE ACCOUNT'S ENTIRE HISTORY, CONFIRMED DIRECTLY AT THIS SEAT** (not
  inferred): `orders --status all` → a single row, the 2026-09-03 VOO core buy, `status: filled`.
  **Nothing non-terminal overnight, nothing in limbo (§7).**
- **Week rollover re-derived by importing `common.py`, not inherited:** `week_anchor()` →
  **2026-11-30** = inherited `week_of`. **No reset.** §6 cap **0 of 3 spent.**
- **LOSS STREAK 0:** nothing has ever closed in this account, so no close can have been a loss.
  **Breaker INACTIVE.**
- ✅ **`control.md` clean:** `TRADING_ENABLED: true`, `HALT_CLEARED_AT: none`, Notes only the
  standing "manual Run now" line. `alerts.md` Open **(none)**.

## Carry forward

**⚠ The full carry-forward list is restored in this run's final `state.md` rewrite. This
insurance copy keeps only what a seat reading it mid-failure could not reconstruct:**

1. ⚠⚠ **SCHEDULE FAULT — ALL FOUR ROUTINES FIRE ~59 MIN EARLY; r4 16:15→15:15 now observed
   15:16/15:15/15:16/15:17. Offset is exactly the EDT→EST delta. Fix is to anchor the schedule
   to `America/New_York`. NO SEAT MAY SELF-SERVICE IT.**
2. ⚠⚠ **ROUTINE 4 HAS NO SESSION-OVER GUARD** — its only market-state branch is the holiday one
   keyed on `is_open: false`, so a mid-session seat falls through into Step 2's "official close."
   **Today's partial print at 15:17 was 678.86** against a settled close not yet in existence;
   12-02's gap was **+$1.67 (+0.2459% too high, carrying a fresh date)**. Too high fails toward
   **SELLING** (§5.4) and the fresh date hides it from the midday backfill check.
3. ⚠⚠ **CORPUS GROWTH, SIXTEENTH ASK, NONE ACTIONED.** `research_log.md` 504 KB,
   `weekly_review.md` 442 KB, `positions.md` 400 KB holding **ZERO** positions, `journal.md`
   230 KB. **The ask is a cap enforced in code. An agent must not trim its own log. Human's call.**
4. ⚠⚠ **§4 PRICED-IN FILTER — THREE MEASURED DEFECTS, OPEN ESCALATION, TENTH REVIEW. NO SEAT MAY
   LOWER A BAR.** (a) no benchmark leg; (b) direction-agnostic (`alpaca.py:177` uses `abs(move)`);
   (c) an M&A spread is indistinguishable from a news move.
5. ⚠⚠ **`highest_close` IS ENTIRELY UNSTAMPED (no position has ever carried one).** Official
   `bars --adjustment all` closes only, **one basis, one call, take the max from that single
   pull.** Never `current_price`, never `lastday_price`, never a bar pulled while `is_open: true`.
