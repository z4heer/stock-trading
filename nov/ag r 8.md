Analyzed levels.py:L1-250
Ran verify feed_health method signatures
Analyzed levels.py:L250-450
Analyzed engine.py:L1240-1370
Analyzed engine.py:L1855-2000
Ran check how tests set up opening range and init
Ran check tests hitting _plan_execution_and_gates in OPENALGO mode
Ran verify test assertions on history and or_locked
Analyzed broker_adapter.py:L1645-1715
Ran check fetch_intraday_history return behavior
Ran check all tests passing hydrate_history
Analyzed engine.py:L1135-1235
Analyzed engine.py:L935-1034
Analyzed engine.py:L1035-1135
Analyzed engine.py:L1825-1860
Analyzed engine.py:L1945-1975
Analyzed engine.py:L2205-2235
Analyzed test_internet_outage_recovery.py:L1215-1247
Analyzed test_internet_outage_recovery.py:L1185-1215
Analyzed test_internet_outage_recovery.py:L975-1040
Analyzed test_internet_outage_recovery.py:L505-555
Analyzed test_internet_outage_recovery.py:L60-150
Analyzed test_internet_outage_recovery.py:L1-60
Analyzed engine.py:L560-615
Analyzed engine.py:L1185-1235
Analyzed engine.py:L875-935
Analyzed engine.py:L750-820
Analyzed engine.py:L616-650
Analyzed engine.py:L1135-1165
Analyzed engine.py:L1265-1305
Analyzed engine.py:L700-745
Edited engine.py
Ran run equity and outage unit tests · Exited with code 1
Ran run equity and outage unit tests · Exited with code 1
Edited test_internet_outage_recovery.py
Ran run targeted equity and outage tests · Exited with code 1
Analyzed output.txt:L25-120
Analyzed engine.py:L1895-1925
Analyzed feed_health.py:L175-230
Analyzed feed_health.py:L228-265
Analyzed engine.py:L2065-2115
Edited test_internet_outage_recovery.py
Ran run targeted equity and outage tests · Exited with code 1
Analyzed output.txt:L40-105
Edited test_internet_outage_recovery.py
Ran check live rate limit lock TTL
Ran run targeted equity and outage tests · Exited with code 1
Ran run targeted equity and outage tests · Exited with code 1
Analyzed test_equity_sweep_v2.py:L315-345
Analyzed engine.py:L2045-2075
Analyzed engine.py:L1295-1360
Edited engine.py
Ran run new startup hydration regression tests · Exited with code 1
Ran check rate limit lock timestamp and clock
Edited test_internet_outage_recovery.py
Ran run new startup hydration regression tests
Created verify_startup_hydration_live.py
Ran run targeted equity and outage tests
Ran run full repository test suite · Exited with code 1
Analyzed output.txt:L90-170
Analyzed output.txt:L171-230
Ran run isolated OpenAlgo startup recovery check · Exited with code 1
Ran check live rate limit lock TTL
Analyzed broker_adapter.py:L485-535
Analyzed broker_adapter.py:L1-65
Analyzed broker_adapter.py:L66-120
Analyzed broker_adapter.py:L120-175
Edited verify_startup_hydration_live.py
Ran run isolated OpenAlgo startup recovery check · Exited with code 1
Edited verify_startup_hydration_live.py
Ran run isolated OpenAlgo startup recovery check · Exited with code 1

Running the isolated live OpenAlgo startup-history hydration check (`verify_startup_hydration_live.py`) and waiting for it to finish.

Edited verify_startup_hydration_live.py
Ran check live rate limit lock TTL
Timed 35s

Waiting 35 seconds for the active cross-process OpenAlgo REST cooldown (`until_epoch: 1796624372`) to expire before running the full test suite and isolated OpenAlgo verification check.

Ran run full repository test suite
Ran run isolated OpenAlgo startup recovery check

The full test suite passed (92/92 tests). Now running the isolated OpenAlgo startup-history hydration check (`verify_startup_hydration_live.py`) and waiting for it to finish.

Ran capture git status and diff
Ran verify live engine processes untouched
Ran confirm live engine PIDs untouched
Analyzed startup_hydration_audit.diff:L1-420
Analyzed startup_hydration_audit.diff:L1050-1257
Analyzed startup_hydration_audit.diff:L421-750
Analyzed startup_hydration_audit.diff:L751-860

### Equity Intraday Startup History Hydration Recovery Audit — Complete

#### 1. Root Cause Trace & Fix Summary

1. **Startup Hydration Lifecycle (`initialize_session` -> `reconcile_after_outage`)**
   - Previously in [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py), when Equity started while the cross-process 429 cooldown was active (`_is_broker_rate_limited() == True`), `initialize_session(..., hydrate_history=True)` skipped `fetch_intraday_history()`, did **not** mark any startup-history-pending state, and still ran `le.lock_opening_range(reason="INIT_BOUNDARY")` (`or_locked=True`, `orh=None`, `orl=None`, `or_bar_count=0`).
   - Once the 429 cooldown expired and broker reconciliation succeeded with a short quote recovery (`outage_sec=1.5`), `reconcile_after_outage()` skipped `fetch_intraday_history()` because it only checked `eff_outage >= 60.0`.
   - Even if delayed bars had been replayed later, [levels.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/levels.py#L335-L345) skips OR accumulation whenever `self.or_locked` is already `True`, leaving `ORH/ORL` permanently `None`.

2. **Persistent Startup History Recovery & Fail-Closed Guards**
   - Added `startup_history_pending` and `_hydrate_history_enabled` (persisted in `equity_sweep_state.json` via `save_state()` and restored in `load_and_reconcile_state()`), plus `_has_valid_opening_range(sym)` verifying `le.orh is not None and le.orl is not None and le.or_bar_count > 0` in [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L612-L647).
   - When `hydrate_history=True` in non-simulation mode fails due to 429 cooldown, exception, empty `raw_bars` (`>= 09:20 IST`), or missing OR bars (`>= 10:15 IST`), `initialize_session()` sets `startup_history_pending = True`, `reconcile_required_after_outage = True`, `entry_blocked_unreconciled = True`, emits `STARTUP_HISTORY_HYDRATION_DEFERRED`, and leaves OR unlocked until historical bars arrive.
   - `process_pending_reconciliation()` and `reconcile_after_outage()` now trigger whenever `reconcile_required_after_outage or startup_history_pending` is `True`, and force `need_history = (eff_outage >= 60.0 or self.startup_history_pending)`. Post-`10:15 IST`, `reconcile_after_outage()` fails closed (`incomplete_opening_range:{sym}`) unless every watchlist symbol has non-empty today candles and valid `ORH/ORL`, then locks OR (`POST_HYDRATION_OR_LOCK`) before clearing `startup_history_pending`, `reconcile_required_after_outage`, `entry_blocked_unreconciled`, and `feed_health.mark_reconciled()`.
   - Updated `_replay_historical_bars()` ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1277-L1395)) to rebuild `SymbolLevelEngine` in strict chronological order (`09:15 -> now`) while preserving `PDH`/`PDL`, consumed levels (`_saved_used_levels`), and `_mss_invalidated_levels` if live `3m` bars closed before delayed historical backfill arrived.

3. **Incomplete OR Guard (`or_locked=True` with Missing `ORH`/`ORL`)**
   - `initialize_session()`, `on_3m_bar_close()` (`allow_auto_lock` guard), and `_replay_historical_bars()` avoid premature empty OR locks while `startup_history_pending` or missing OR bars when `hydrate_history=True`.
   - `_plan_execution_and_gates()` ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1407-L1447)) blocks entries with `RECONCILIATION_REQUIRED` when `startup_history_pending` is `True`, and rejects with `INCOMPLETE_OPENING_RANGE` (re-arming `startup_history_pending`, `reconcile_required_after_outage`, and `entry_blocked_unreconciled`) if a live/OpenAlgo hydrated engine ever reaches post-`window_start` gates with `not le.or_locked` or missing `ORH`/`ORL`/`or_bar_count`.

4. **`FeedHealthMachine` Interface Check**
   - Verified in [feed_health.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/feed_health.py#L212-L225):
     - `needs_reconciliation(self, sym: Optional[str] = None) -> bool` checks `reconcile_pending` for `sym` or any symbol when `sym is None`.
     - `mark_reconciled(self, sym: Optional[str] = None) -> float` clears `reconcile_pending = False` and `last_outage_sec = 0.0` for `sym` or all symbols when `sym is None` and returns `max_outage`.
   - All callers in `EquitySweepEngine` match these exact signatures and semantics.

---

#### 2. Complete Diff & Changed Files

Only the two target source/test files were modified for this audit:
- [engines/equity_intraday/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py)
- [tests/test_internet_outage_recovery.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py)

(No changes were made to Options Momentum, LIQ_VWAP, `BrokerAdapter`, strategy rules, risk parameters, position sizing, or execution modes.)

Complete working-tree diff for both files is saved in [startup_hydration_audit.diff](file:///C:/Users/HP/.gemini/antigravity/brain/28ea12e3-4fd9-411f-9b84-52e5c3c813ad/scratch/startup_hydration_audit.diff) (1,257 lines including prior committed vs working-tree equity remediation hunks). Key additions in `tests/test_internet_outage_recovery.py`:
- Populated morning OR candles in `test_equity_restart_preserves_incomplete_outage_reconcile_until_completed` and asserted `startup_history_pending is False`, `orh == 1475.0`, `orl == 1455.0`, and `or_locked is True`.
- Added `test_equity_startup_429_deferred_hydration_auto_recovers_after_cooldown`: boots during active `429` at `11:12:36 IST`, verifies deferred state and unlocked OR, confirms `11:15` live bar + `on_live_tick` keeps OR unlocked, verifies empty-history retry (`[]`) remains fail-closed, confirms automatic full history hydration after cooldown despite `last_outage_sec == 1.5s`, checks chronological rebuild (`09:15`, `09:18`, `11:12`, `11:15`) + preserved `PDH.used`, and verifies entry gate unlocks (`ok_gate == True`).
- Added `test_equity_startup_history_pending_survives_restart_and_blocks_incomplete_or`: verifies `startup_history_pending` persists across restart via `eq_state.json`, and confirms `_plan_execution_and_gates` rejects empty `or_locked=True` post-`window_start` with `INCOMPLETE_OPENING_RANGE`.

---

#### 3. Verification Results

- **Targeted Tests** (`./venv/bin/python -m unittest tests.test_equity_sweep_v2 tests.test_internet_outage_recovery -v`):
  - **27 / 27 passed (`Ran 27 tests in 0.212s OK`)**, including both new startup-hydration regression tests.
- **Full Test Suite** (`./venv/bin/python -m unittest discover -s tests -v`):
  - **92 / 92 passed (`Ran 92 tests in 5.361s OK`)** after the final edit, with zero failures, errors, or skips (run after waiting out a concurrent live `logs/rest_rate_limit_lock.json` cooldown written by background `PID 2873`, which previously caused transient cross-process cooldown assertions when tests ran during an active live 429 window).
- **Isolated Live OpenAlgo Analyze-Mode Verification** ([verify_startup_hydration_live.py](file:///C:/Users/HP/.gemini/antigravity/brain/28ea12e3-4fd9-411f-9b84-52e5c3c813ad/scratch/verify_startup_hydration_live.py)):
  - Confirmed `ANALYZE_MODE: True`, `PRE_OPEN_POS: []`, `PRE_ORD_LEN: 40`.
  - Phase A (simulated isolated 429 lock): `INIT_OK: True`, `DURING_429_FLAGS: {'startup_history_pending': True, 'reconcile_required_after_outage': True, 'entry_blocked_unreconciled': True}`, `GATE_DURING_429: False RECONCILIATION_REQUIRED`, and all 4 symbols kept `or_locked=False`, `orh=None`, `orl=None`, `or_bar_count=0`.
  - Phase B (cooldown cleared + `last_outage_sec=1.5s`): encountered a real upstream OpenAlgo HTTP 429 on first retry (`REAL_UPSTREAM_429_OBSERVED_STAYED_BLOCKED; retrying after 62.0s`), stayed fail-closed, then automatically succeeded on retry (`RECONCILE_OK: True`):
    - `POST_RECOVERY_FLAGS`: `{'startup_history_pending': False, 'reconcile_required_after_outage': False, 'entry_blocked_unreconciled': False, 'feed_needs_reconcile': False}`
    - `OR_TECHM`: `{'orh': 955.55, 'orl': 917.0, 'or_bar_count': 20, 'or_locked': True, 'total_candles': 53}`
    - `OR_TCS`: `{'orh': 2626.0, 'orl': 2555.5, 'or_bar_count': 20, 'or_locked': True, 'total_candles': 53}`
    - `OR_INFY`: `{'orh': 1217.7, 'orl': 1182.1, 'or_bar_count': 20, 'or_locked': True, 'total_candles': 53}`
    - `OR_HCLTECH`: `{'orh': 1484.8, 'orl': 1448.0, 'or_bar_count': 20, 'or_locked': True, 'total_candles': 53}`
  - Confirmed `POST_OPEN_POS: []`, `POST_ORD_LEN: 40` (**0 orders submitted**), output `ISOLATED_OPENALGO_VERIFICATION_PASS`.
- **Running Processes Untouched**:
  - `openalgo:0` (`PID 1459`), `algo_sess0:0` Options (`PID 2873`), `algo_sess0:1` Equity (`PID 82901`), and `algo_sess0:2` LIQ_VWAP (`PID 2951`) remain untouched with zero restarts.

---

#### 4. Confirmation & Ready Next Step

- **Confirmed:** When Equity starts during an active 429 cooldown (or fails initial `3m` hydration after `09:20 IST`), `startup_history_pending` persists across ticks/restarts, empty OR locks are prevented, entries remain blocked, and both today's `3m` history and complete `ORH/ORL` opening ranges automatically hydrate and lock once cooldown expires.
- Awaiting your approval before performing any controlled restart of `algo_sess0:1` (Equity Intraday) to activate this updated code.
