Analyzed engine.py:L2280-2375
Analyzed equity_sweep_state.json:L1-68
Ran check code git diff and 429 lock
Created verify_or_timing_windows.py
Created preflight_check.py
Ran inspect Equity command and test diff
Ran run OR timing and preflight checks
Ran restart Equity Intraday in tmux window 1
Ran inspect post-restart Equity PID and logs
Analyzed equity_sweep_state.json:L1-70
Analyzed rest_rate_limit_lock.json:L1-8
Timed 15s

Equity Intraday (`PID 46813`) restarted cleanly during a live `429` cooldown (`until 11:58:00 IST`), properly deferred startup hydration (`startup_history_pending: true`, `or_locked: false`, `entry_blocked_unreconciled: true`), and I am waiting 15 seconds to verify automatic post-cooldown recovery and `ORH/ORL` hydration.

Analyzed equity_sweep_state.json:L1-90
Ran verify post-cooldown Equity recovery and broker state
Analyzed market_regime_state.json:L1-80

### Equity Intraday Preflight, Controlled Restart & Post-Startup Verification Report

---

#### 1. Configured Watchlist & Symbol Coverage

- **Configured Watchlist (`4` symbols):** `['TECHM', 'TCS', 'INFY', 'HCLTECH']` (selected via `select_trending_sensex_stocks()` in [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L2323-L2337)).
- **Full-Watchlist Coverage:**
  - `initialize_session()` iterates every symbol in `self.watchlist`, checks `set(self.watchlist).issubset(self._backfilled_outage_syms)`, and enforces `_has_valid_opening_range(s)` post-`10:15 IST` across all watchlist symbols.
  - `reconcile_after_outage()` builds `remaining` across `self.watchlist`, requires non-empty `3m` candles post-`09:20 IST` when `startup_history_pending` is active, and validates `_has_valid_opening_range(sym)` + `or_locked` for every symbol in `self.watchlist` post-`window_start`.
  - `_plan_execution_and_gates()` enforces `RECONCILIATION_REQUIRED` and per-symbol `INCOMPLETE_OPENING_RANGE` before any order evaluation.

---

#### 2. Opening Range Timing Conditions Verification

Verified across all three windows using [verify_or_timing_windows.py](file:///C:/Users/HP/.gemini/antigravity/brain/28ea12e3-4fd9-411f-9b84-52e5c3c813ad/scratch/verify_or_timing_windows.py):

| Timing Window | Checked Case | Observed State |
| :--- | :--- | :--- |
| **Before 09:20 IST** | Boot at `09:08 IST` with `[]` today bars (`hydrate_history=True`) | `phase: 'STRUCTURE_OBSERVE'`, `startup_history_pending: False`, `entry_blocked: False`, `or_locked_all: [False, False, False, False]` |
| **Between 09:20–10:15 IST** | Boot at `09:45 IST` under `429` -> clear cooldown | Initially `startup_history_pending=True`, `entry_blocked=True`; after cooldown hydrates `[09:15, 09:42]`, `phase: 'STRUCTURE_OBSERVE'`, `startup_history_pending: False`, `or_locked_all: [False, False, False, False]`, `orh_all: [103.0]*4`, `orl_all: [99.0]*4`, `or_bars_all: [2]*4` |
| **After 10:15 IST** | Boot at `11:55 IST` under `429` -> clear cooldown | Initially `startup_history_pending=True`, `or_locked_all: [False]*4`; after cooldown hydrates `[09:15, 10:12, 11:51]`, `phase: 'HUNTING_SETUP'`, `startup_history_pending: False`, `entry_blocked: False`, `or_locked_all: [True]*4`, `orh_all: [106.0]*4`, `orl_all: [98.0]*4`, `or_bars_all: [2]*4` |

---

#### 3. Pre-Restart Safety Snapshot (`11:56:50 IST`)

Checked via [preflight_check.py](file:///C:/Users/HP/.gemini/antigravity/brain/28ea12e3-4fd9-411f-9b84-52e5c3c813ad/scratch/preflight_check.py) prior to stopping `algo_sess0:1`:

- `OPENALGO_ANALYZE_MODE`: `True`
- `BROKER_OPEN_POSITIONS`: `[]`
- `BROKER_OPEN_ORDERS`: `[]` (`BROKER_TOTAL_ORDERS_COUNT: 40`)
- `EQUITY_ACTIVE_POSITION`: `None`
- `EQUITY_PENDING_LIMIT`: `None`
- `EQUITY_ENTRY_BLOCKED`: `False` (zero uncertain orders or unresolved exits)
- `RATE_LIMIT_LOCK_ACTIVE`: `False` (`NOW: 1796624810.69 > until_epoch: 1796624763.166`)

---

#### 4. Final Working-Tree Code Diff Review

`git diff --stat -- engines/ tests/ broker_adapter.py config.py`:
- [engines/equity_intraday/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py): `+674/-?` (`+889/-211` total across all 3 code/test files; Equity outage recovery + persistent startup hydration & OR validation only).
- [tests/test_equity_sweep_v2.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_equity_sweep_v2.py): `+32` (`test_initialize_session_returns_true_on_success_and_false_on_daily_guard`).
- [tests/test_internet_outage_recovery.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py): `+394` (outage coalescing/retry + startup hydration recovery & incomplete-OR fail-closed regression tests).
- **Confirmed:** Zero edits to Options Momentum, LIQ_VWAP, `broker_adapter.py`, `config.py`, strategy rules, risk parameters, position sizing, or execution modes.

---

#### 5. Controlled Restart & Process Isolation

Restarted **only** `algo_sess0:1` (`PID 82901` -> new `PID 46813`, `python3 engines/equity_intraday/engine.py --auto`):

| Window / Process | PID | Action |
| :--- | :--- | :--- |
| `openalgo:0` (`python3 app.py`) | `1459` | Untouched (not restarted) |
| `algo_sess0:0` (`options_momentum/engine.py --auto`) | `2873` | Untouched (not restarted) |
| `algo_sess0:1` (`equity_intraday/engine.py --auto`) | `46813` (was `82901`) | **Restarted** (`11:57 IST`, `[ANALYZE \| OPENALGO]`) |
| `algo_sess0:2` (`liquidity_vwap/live_runner.py --auto`) | `2951` | Untouched (not restarted) |

---

#### 6. Post-Startup Live Verification (Including Real `429` Deferred Startup -> Auto-Recovery)

Live telemetry in [equity_sweep_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl), [equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_state.json), and [market_regime_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/market_regime_state.json) observed the new startup-recovery path in live operation:

1. **Startup during live `429` lock (`11:57:20 IST`):**
   - Options Momentum (`PID 2873`) wrote a live 60s `rest_rate_limit_lock.json` at `11:57:00` (`until 11:58:00.672`).
   - New Equity `PID 46813` started at `11:57:20.460616+05:30`, subscribed all 5 WS instruments (`Watchlist (4): ['TECHM', 'TCS', 'INFY', 'HCLTECH']` + `SENSEX`), emitted `STARTUP_RECONCILIATION_API_ERROR` (`broker_books_unavailable`) and `STARTUP_HISTORY_HYDRATION_DEFERRED` (`rate_limit_cooldown_active`).
   - State remained fail-closed: `startup_history_pending: true`, `reconcile_required_after_outage: true`, `entry_blocked_unreconciled: true`, and all 4 symbols kept `or_locked: false`, `orh: null`, `orl: null`, `or_bar_count: 0`.
2. **Automatic post-cooldown recovery (`11:58:01 IST`):**
   - Immediately after cooldown expiry (`11:58:00.672`), at `11:58:01.804221+05:30`, `PID 46813` reconciled broker books, hydrated morning `3m` bars across all 4 symbols, rebuilt Opening Ranges + `session_vwap`, locked OR, and emitted:
     `OUTAGE_RECONCILED_OK` (`"outage_sec": 0.0, "startup_history_reconciled": true`).
   - Verified `equity_sweep_state.json` post-recovery:
     - `TECHM`: `orh: 955.55`, `orl: 917.0`, `or_bar_count: 20`, `or_locked: true` (`session_vwap: 948.0`)
     - `TCS`: `orh: 2626.0`, `orl: 2555.5`, `or_bar_count: 20`, `or_locked: true` (`session_vwap: 2619.52`)
     - `INFY`: `orh: 1217.7`, `orl: 1182.1`, `or_bar_count: 20`, `or_locked: true` (`session_vwap: 1208.65`)
     - `HCLTECH`: `orh: 1484.8`, `orl: 1448.0`, `or_bar_count: 20`, `or_locked: true`
   - Verified flags cleared cleanly: `entry_blocked_unreconciled: false`, `reconcile_required_after_outage: false`, `startup_history_pending: false`, `backfilled_outage_syms: []`, `phase: "HUNTING_SETUP"`.
   - Feed health healthy (passive WS streaming with zero `FEED_DEAD` / `FEED_STALE` errors on `PID 46813`).
   - Entry gate ready (`entry_blocked_unreconciled=false`, valid locked `ORH/ORL` across all 4 symbols, flat `active_position=None`, `pending_limit=None`).

---

#### 7. Order Safety Confirmation

- **Post-restart broker check:**
  - `OPENALGO_ANALYZE_MODE`: `True`
  - `BROKER_OPEN_POSITIONS`: `[]`
  - `BROKER_OPEN_ORDERS`: `[]`
  - `BROKER_TOTAL_ORDERS_COUNT`: `40` (unchanged from pre-restart `40` — **zero orders submitted** during timing checks, preflight, restart, and live recovery).

No WAN interruption test was run. Please review and confirm when you are ready to proceed with Round 6B WAN interruption verification or any next step.
