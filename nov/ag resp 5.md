Analyzed engine.py:L860-900
Analyzed engine.py:L2115-2185

## Equity Intraday Outage-Reconciliation Remediation Plan

No code changes have been made yet. Below is the exact implementation plan and file scope based on direct inspection of [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L866-L945) and [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1743-L1784).

---

### 1. Root Cause Recap

In `EquitySweepEngine`:
1. `on_live_tick()` (`L1771–L1774`) calls `self.feed_health.mark_reconciled(sym)` **before** calling `self.reconcile_after_outage()`, and does so per symbol. When 5 instruments (`SENSEX`, `TECHM`, `TCS`, `INFY`, `HCLTECH`) transition `FEED_DEAD -> FEED_LIVE` in the same loop, `reconcile_after_outage()` runs `5x`, triggering repeated full-watchlist `fetch_intraday_history()` bursts and Fyers `HTTP 429`.
2. When `reconcile_after_outage()` fails (`return False` on `429` or `broker_api_unavailable`), `mark_reconciled(sym)` has already cleared `reconcile_pending`, so `on_live_tick()` never automatically retries reconciliation after the `60s` cooldown expires—leaving `entry_blocked_unreconciled = True` latched permanently.
3. Inside `reconcile_after_outage()` (`L929–L944`), a mid-loop `429` during `fetch_intraday_history()` is swallowed (`except Exception: pass`) and still falls through to `entry_blocked_unreconciled = False` (`OUTAGE_RECONCILED_OK`).

---

### 2. Planned Code Changes

#### A. [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py)

1. **Outage-cycle tracking fields (`__init__`, near `L608–L612`):**
   - Add single-flight and retry-state fields:
     - `_outage_reconcile_in_progress: bool = False`
     - `_pending_outage_sec: float = 0.0`
     - `_backfilled_outage_syms: set` (tracks symbols already backfilled in the active outage cycle so a mid-loop `429` retry resumes only missing symbols)
     - `_last_reconcile_attempt_mono: float = -999.0`
     - `_reconcile_backoff_sec: float = 0.0` (`5s -> 10s -> 20s -> 30s` capped retry backoff after failed attempts)
     - `_last_reconcile_success_mono: float = -999.0` (short cycle-coalescing window, e.g. `5.0s`, so sibling symbols finishing `FEED_DEAD -> FEED_LIVE` milliseconds after the cycle already reconciled do not re-trigger duplicate broker/history bursts)

2. **Coalesced reconciliation & automatic retry (`on_live_tick` + `process_pending_reconciliation`):**
   - In `on_live_tick()` (`L1769–L1774`), when `f_state == FEED_LIVE` and `self.feed_health.needs_reconciliation(sym)`:
     - If within the active outage-cycle coalesce window after an `OUTAGE_RECONCILED_OK` (and `not self.reconcile_required_after_outage`), simply consume that sibling symbol's `mark_reconciled(sym)`.
     - Otherwise, **do NOT call `mark_reconciled(sym)` yet**: latch `self.reconcile_required_after_outage = True`, `self.entry_blocked_unreconciled = True`, and accumulate `_pending_outage_sec = max(_pending_outage_sec, sym_outage_sec)`.
   - Add `process_pending_reconciliation(now_dt, now_mono=None, allow_immediate=True) -> bool` called from `run_equity_sweep_engine()` (once per loop right after polling `index_symbol` + all `poll_syms`) and via `_maybe_run_coalesced_reconcile` in `on_live_tick()` for direct callers:
     - Returns early (fail-closed, zero REST calls) if `_outage_reconcile_in_progress` is True, `broker.is_rate_limited()` is True, or `(now_m - _last_reconcile_attempt_mono) < _reconcile_backoff_sec`.
     - Executes **one** `reconcile_after_outage(now_dt, outage_sec=_pending_outage_sec)`.
     - Only upon `True` return does it clear `reconcile_pending` across `feed_health.mark_reconciled()`, clear `reconcile_required_after_outage` and `entry_blocked_unreconciled`, and record `_last_reconcile_success_mono`.
     - On `False` return, preserves `entry_blocked_unreconciled = True` and `reconcile_required_after_outage = True`, increases `_reconcile_backoff_sec` (`5 -> 10 -> 20 -> 30s`), and retries automatically on subsequent ticks once both `is_rate_limited()` is `False` and backoff expires.

3. **Fail-closed broker + backfill completion in `reconcile_after_outage()` (`L866–L944`):**
   - If `broker.is_rate_limited()` is already active on entry, keep `entry_blocked_unreconciled = True`, `reconcile_required_after_outage = True`, emit `OUTAGE_RECONCILE_FAILED` (`reject_reason="rate_limit_cooldown_active"`), and return `False` without issuing REST calls.
   - For required `3m` candle backfill (`outage_sec >= 60.0`):
     - Fetch only symbols in `self.watchlist` not already in `_backfilled_outage_syms`, with light inter-symbol pacing (`0.35s` when live broker and remaining symbols exist).
     - If `fetch_intraday_history()` triggers `429` (`broker.is_rate_limited()`) or raises, abort remaining fetches immediately, keep `entry_blocked_unreconciled = True` & `reconcile_required_after_outage = True`, emit `OUTAGE_RECONCILE_FAILED` (`reject_reason="history_backfill_failed_or_429"`), and return `False`.
   - Clear `entry_blocked_unreconciled = False`, `reconcile_required_after_outage = False`, `_pending_outage_sec = 0.0`, and `_backfilled_outage_syms.clear()` **only** after both broker books and required candle backfill succeed.

4. **Fail-closed entry gate verification (`_plan_execution_and_gates`, `L1217`):**
   - Ensure entries remain blocked whenever `entry_blocked_unreconciled or reconcile_required_after_outage or exit_submission_unknown or self.feed_health.needs_reconciliation()`.

#### B. Regression Tests ([tests/test_internet_outage_recovery.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py) / [tests/test_equity_sweep_v2.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_equity_sweep_v2.py))

Add tests verifying:
1. All 5 instruments (`SENSEX`, `TECHM`, `TCS`, `INFY`, `HCLTECH`) recovering from `FEED_DEAD -> FEED_LIVE` simultaneously trigger **only 1** `reconcile_after_outage()` cycle (`1` `get_positions`, `1` `get_orderbook`, `4` `fetch_intraday_history` calls total).
2. Initial `429` / `is_rate_limited()=True` (both upfront and mid-backfill) preserves `entry_blocked_unreconciled=True` & `reconcile_required_after_outage=True`, issues zero REST calls during cooldown, and blocks new entries even on valid 3m reclaim bars (`RECONCILIATION_REQUIRED`).
3. After `429` cooldown expires, entry remains blocked until the automatic retry completes remaining un-backfilled history + broker reconciliation (`OUTAGE_RECONCILED_OK`), subsequent live ticks trigger zero repeated history bursts, and zero duplicate orders/positions occur.

---

### 3. Expected Files Touched

- `engines/equity_intraday/engine.py` *(implementation)*
- `tests/test_internet_outage_recovery.py` *(or `tests/test_equity_sweep_v2.py` — regression tests)*
- **Untouched:** `engines/options_momentum/`, `engines/liquidity_vwap/`, `broker_adapter.py`, `config.py`, strategy rules, risk limits, position sizing, and execution modes.

### 4. Planned Validation Sequence

1. Implement changes in `engines/equity_intraday/engine.py` and add regression tests.
2. Run targeted Equity tests (`tests.test_equity_sweep_v2`, `tests.test_internet_outage_recovery`) and full test suite (`unittest discover -s tests -v`).
3. Run an isolated non-order recovery test against live OpenAlgo (`analyze_mode=True`, temporary paths) reproducing simultaneous 5-symbol `FEED_DEAD -> FEED_LIVE` + transient `429` -> automatic post-cooldown recovery without touching running tmux processes (`algo_sess0`, `openalgo`).
4. Report exact diff, test evidence, and remaining limitations (and wait for your confirmation before restarting `algo_sess0:1` or re-running Phase 5).

Please confirm to proceed with implementation.
