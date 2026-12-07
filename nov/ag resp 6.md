Analyzed engine.py:L1-45
Analyzed engine.py:L660-755
Analyzed engine.py:L1205-1240
Analyzed engine.py:L1005-1035
Analyzed engine.py:L1030-1120
Analyzed engine.py:L1740-1790
Edited engine.py
Analyzed test_internet_outage_recovery.py:L510-650
Analyzed test_internet_outage_recovery.py:L975-1036
Analyzed test_internet_outage_recovery.py:L1-160
Edited test_internet_outage_recovery.py
Ran run Equity, outage, and full test suites · Exited with code 1
Analyzed output.txt:L70-178
Analyzed output.txt:L1-75
Ran inspect rate limit lock and cache files
Edited test_internet_outage_recovery.py
Ran run Equity, outage, and full test suites
Created equity_isolated_recovery_verify.py
Ran run isolated live Equity recovery test and check diff · Exited with code 1
Ran inspect live rest_rate_limit_lock.json timestamp
Edited equity_isolated_recovery_verify.py
Ran run isolated live Equity recovery test and check diff · Exited with code 1
Ran check BrokerAdapter.is_rate_limited implementation
Edited equity_isolated_recovery_verify.py
Ran run isolated live Equity recovery test and check diff

Running the isolated live OpenAlgo Equity Intraday recovery verification (`task-1228`) and capturing the exact diff stats.

Ran inspect exact Equity diff summary
Ran inspect remaining Equity engine diff hunks

## Equity Intraday Outage-Reconciliation Remediation Report

Implementation, regression tests, and isolated live OpenAlgo verification are complete. **No running processes were restarted** (`openalgo` `PID 1459`, `options` `PID 2873`, `liq_vwap` `PID 2951`, and `equity` `PID 76728` remain untouched), strategy/risk/sizing/mode settings are unchanged, and `LIVE` trading remains disabled.

---

### 1. Code Changes & Exact Diff Summary

**Modified files:**
- [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py) *(+279 / -199 lines, including removal of a shadowed duplicate `reconcile_after_outage` + `_finalize_closed_via_reconcile` block from an earlier edit)*
- [tests/test_internet_outage_recovery.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py) *(+208 / +211 diff stat lines)*

#### Key Changes in [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py)

1. **Atomic Single-Flight Lock & Tracking Fields (`__init__`):**
   - Added `self._outage_reconcile_lock = threading.Lock()`, `_outage_reconcile_in_progress`, `_pending_outage_sec`, `_backfilled_outage_syms`, `_last_reconcile_attempt_mono`, `_reconcile_backoff_sec` (`5s -> 10s -> 20s -> 30s`), `_last_reconcile_success_mono`, `_outage_coalesce_window_sec = 5.0`, `_history_pace_sec = 0.35`, `_restored_outage_reconcile`, and `_startup_api_error`.
2. **Restart Persistence (`save_state`, `load_and_reconcile_state`, `initialize_session`):**
   - Persisted `"entry_blocked_unreconciled"`, `"reconcile_required_after_outage"`, `"pending_outage_sec"`, and `"backfilled_outage_syms"` in `equity_sweep_state.json`.
   - On same-day restart, `load_and_reconcile_state()` restores pending outage flags and already-backfilled symbols; `initialize_session()` keeps `entry_blocked_unreconciled = True` and `reconcile_required_after_outage = True` if `STARTUP_RECONCILIATION_API_ERROR` occurs, `hydrate_history=False`, or `429`/history fetch fails before all watchlist symbols complete.
3. **Coalesced Single-Flight `reconcile_after_outage()` + `process_pending_reconciliation()`:**
   - Guarded entry with `with self._outage_reconcile_lock:` so concurrent callers cannot start duplicate cycles (`if self._outage_reconcile_in_progress: return False`).
   - Short-circuits **before** any REST call if `self._is_broker_rate_limited()` is True (keeping `entry_blocked_unreconciled = True` & `reconcile_required_after_outage = True`).
   - When `eff_outage >= 60.0`, backfills only un-backfilled watchlist symbols (`[s for s in self.watchlist if s not in self._backfilled_outage_syms]`) with `0.35s` inter-symbol pacing, stops immediately if `fetch_intraday_history()` raises, returns `None`, or triggers `429` (`_is_broker_rate_limited()`), preserving `_backfilled_outage_syms` without clearing pending flags.
   - Clears `self.feed_health.mark_reconciled()`, `reconcile_required_after_outage = False`, `entry_blocked_unreconciled = False`, `_pending_outage_sec = 0.0`, and `_backfilled_outage_syms.clear()` **only** after both broker books and required candle backfill succeed (`OUTAGE_RECONCILED_OK`).
4. **Fail-Closed Entry Gate (`_plan_execution_and_gates`) & Loop Coalescing (`on_live_tick`, `run_equity_engine`):**
   - `_plan_execution_and_gates()` also checks `self.feed_health.needs_reconciliation()`.
   - `run_equity_engine()` passes `defer_reconcile=True` across all symbol `on_live_tick()` updates in the iteration and invokes `engine.process_pending_reconciliation(now, now_mono=now_m)` **once** per loop pass. Direct `on_live_tick()` callers share `process_pending_reconciliation()` plus the `5.0s` coalesce window.

<details>
<summary>Exact Git Diff Excerpts (`engines/equity_intraday/engine.py`)</summary>

```diff
--- a/engines/equity_intraday/engine.py
+++ b/engines/equity_intraday/engine.py
@@ -7,6 +7,7 @@ import datetime
 import json
 import os
 import sys
+import threading
 import time
@@ -608,6 +609,18 @@ class EquitySweepEngine:
         self.entry_blocked_unreconciled: bool = False
         self.exit_submission_unknown: bool = False
         self.reconcile_required_after_outage: bool = False
+        self._outage_reconcile_lock = threading.Lock()
+        self._outage_reconcile_in_progress: bool = False
+        self._pending_outage_sec: float = 0.0
+        self._backfilled_outage_syms: set = set()
+        self._last_reconcile_attempt_mono: float = -999.0
+        self._reconcile_backoff_sec: float = 0.0
+        self._last_reconcile_success_mono: float = -999.0
+        self._last_reconcile_outage_sec: float = 0.0
+        self._outage_coalesce_window_sec: float = 5.0
+        self._history_pace_sec: float = 0.35
+        self._restored_outage_reconcile: bool = False
+        self._startup_api_error: bool = False
         self._last_failsafe_exit_mono: float = -999.0
@@ -697,6 +710,10 @@ class EquitySweepEngine:
             "or_levels": or_levels,
+            "entry_blocked_unreconciled": bool(self.entry_blocked_unreconciled),
+            "reconcile_required_after_outage": bool(self.reconcile_required_after_outage),
+            "pending_outage_sec": round(float(self._pending_outage_sec or 0.0), 1),
+            "backfilled_outage_syms": sorted(self._backfilled_outage_syms),
         }
@@ -1213,7 +1264,12 @@ class EquitySweepEngine:
-        if self.entry_blocked_unreconciled or self.reconcile_required_after_outage or self.exit_submission_unknown:
+        if (
+            self.entry_blocked_unreconciled
+            or self.reconcile_required_after_outage
+            or self.exit_submission_unknown
+            or self.feed_health.needs_reconciliation()
+        ):
             self.phase = prev_phase
             return False, None, "RECONCILIATION_REQUIRED"
@@ -2123,12 +2201,12 @@ def run_equity_engine(...):
             if engine.index_symbol:
                 idx_q = broker.get_quote(engine.index_symbol, engine.index_exchange, allow_rest=False)
-                engine.on_live_tick(engine.index_symbol, idx_q, now, now_mono=now_m)
+                engine.on_live_tick(engine.index_symbol, idx_q, now, now_mono=now_m, defer_reconcile=True)
             poll_syms = [engine.active_position["symbol"]] if engine.active_position else engine.watchlist
             for sym in poll_syms:
                 q = broker.get_quote(sym, engine.exchange, allow_rest=False)
-                engine.on_live_tick(sym, q, now, now_mono=now_m)
+                engine.on_live_tick(sym, q, now, now_mono=now_m, defer_reconcile=True)
...
+            if engine.reconcile_required_after_outage:
+                engine.process_pending_reconciliation(now, now_mono=now_m)
```

</details>

---

### 2. Automated Test Results (After Final Code Edit)

Added two new regression tests in [tests/test_internet_outage_recovery.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py#L1035-L1238):
- `test_equity_5_symbol_coalesced_reconcile_429_retry_partial_backfill_and_concurrency`: 5-symbol `FEED_DEAD -> FEED_LIVE`, coalesced single reconcile, mid-backfill `429` on `TCS`, zero REST calls during cooldown, entry blocked (`RECONCILIATION_REQUIRED`) both during cooldown and before retry runs, concurrent-thread single-flight lock, resume only remaining symbols `["TCS", "INFY", "HCLTECH"]`, zero extra history/position bursts on subsequent ticks.
- `test_equity_restart_preserves_incomplete_outage_reconcile_until_completed`: saved state (`reconcile_required_after_outage=True`, `pending_outage_sec=95.0`, `backfilled_outage_syms=["TECHM"]`) restarted under active `429` stays blocked (`RECONCILIATION_REQUIRED`), preserves partial backfill `{"TECHM"}`, then completes remaining backfill & clears blocked state once cooldown lifts.

**Test Run Outputs (`2026-12-07 11:02 IST`):**
- Targeted suites (`./venv/bin/python -m unittest tests.test_equity_sweep_v2 tests.test_internet_outage_recovery -v`): **Ran 25 tests — `OK`**
- Full regression suite (`./venv/bin/python -m unittest discover -s tests -v`): **Ran 90 tests in 2.143s — `OK`** (0 failures, 0 errors, 0 skipped)

---

### 3. Isolated Live OpenAlgo Recovery Evidence

Executed an isolated non-order harness (`11:05:54 IST`) against the live authenticated OpenAlgo gateway (`analyze_mode=True`, isolated `tempfile` paths and isolated rate-limit lock file; `0` orders submitted):

- Triggered `FEED_DEAD` across all 5 live symbols (`SENSEX`, `TECHM`, `TCS`, `INFY`, `HCLTECH`), restored live WS quotes under a 2s local cooldown:
  - `DURING_COOLDOWN: pos_calls=0 hist_calls=[] blocked=True` (entry gate returned `RECONCILIATION_REQUIRED`).
  - `AFTER_COOLDOWN_RETRY: ok_rec=True pos_calls=1 ob_calls=1 hist_calls=['TECHM', 'TCS', 'INFY', 'HCLTECH'] blocked=False req_outage=False rate_limited_now=False`
  - `OUTAGE_RECONCILED_OK COUNT: 1` (`outage_sec: 105.0`), subsequent tick pass triggered `0` extra broker/history calls (`ISOLATED_LIVE_TEST: PASS`).
- **Running production processes remained untouched (`11:06:10 IST`):** `openalgo` `PID 1459` (`01:12:23`), `options` `PID 2873` (`01:08:03`), `liq_vwap` `PID 2951` (`01:07:59`), `equity` `PID 76728` (`53:32`).

---

### 4. Remaining Limitations & Next Step

1. **Cross-process REST `429` contention observed live:** During the run, live Options Momentum (`PID 2873`) wrote `logs/rest_rate_limit_lock.json` at `11:00:12` and `11:02:09` during REST quote probes, showing that an active `429` cooldown from one engine still pauses REST calls across sibling processes until that 60s lock expires (unit tests also share `logs/rest_rate_limit_lock.json` unless isolated).
2. **Running `equity` process (`PID 76728`)** is still running pre-fix in memory until restarted.
3. **Broker-side protective SL integration** remains unintegrated and untouched.

Awaiting your explicit approval to restart **only** `algo_sess0:1` (`Equity Intraday`) onto the updated code and proceed with any follow-up verification you want before deciding on Round 6B completion.
