Analyzed test_equity_sweep_v2.py:L445-525
Ran check morning_launch equity command
Analyzed morning_launch.py:L115-175
Analyzed test_equity_sweep_v2.py:L740-797
Edited engine.py
Edited test_equity_sweep_v2.py
Ran run Equity and full unittest suites · Exited with code 1
Analyzed engine.py:L895-978
Analyzed engine.py:L730-805
Edited test_equity_sweep_v2.py
Ran run Equity and full unittest suites
Analyzed morning_launch.py:L80-116
Ran restart Equity in tmux and verify baseline
Ran locate order submission paths across engines
Analyzed engine.py:L675-715
Analyzed broker_adapter.py:L1295-1450
Analyzed engine.py:L825-860
Analyzed engine.py:L1370-1495
Analyzed engine.py:L585-625
Analyzed engine.py:L625-645
Ran verify Equity post-restart stability and telemetry
Analyzed engine.py:L334-380
Analyzed engine.py:L540-585
Created phase3_live_recovery_check.py
Ran execute live Phase 3 WS recovery harness · Exited with code 1
Edited phase3_live_recovery_check.py
Ran run Phase 3 WS recovery and check 3 engines · Exited with code 1
Ran inspect Equity reconcile_required_after_outage logic
Analyzed engine.py:L1130-1205
Ran read Equity on_live_tick method
Edited phase3_live_recovery_check.py
Ran run Phase 3 WS recovery and check 3 engines · Exited with code 1
Analyzed feed_health.py:L1-160
Analyzed feed_health.py:L190-270
Edited phase3_live_recovery_check.py
Edited phase3_live_recovery_check.py
Ran run Phase 3 WS recovery and check 3 engines · Exited with code 1
Edited phase3_live_recovery_check.py
Ran run Phase 3 WS recovery and check 3 engines · Exited with code 1

Running the non-order Phase 3 WebSocket disconnect, `FEED_DEAD -> FEED_LIVE` recovery, and broker reconciliation harness against the live OpenAlgo gateway and capturing all three running engine panes.

Edited phase3_live_recovery_check.py
Ran run final Phase 3 harness and inspect engines

Waiting for the clean Phase 3 live recovery run and 3-engine runtime snapshot (`task-1057`) to finish.

Ran check Equity telemetry and modified files

## Round 6B Controlled Remediation & Phase 3 Report

**Round 6B Overall Status:** **IN PROGRESS (Phases 1–3 `PASS`; Phases 4–5 on `HOLD`)** — Live trading remains disabled; `positions: []` and `orderbook: []` remain clean.

---

### 1. Equity Intraday Fix & Regression Test Results

- **Changed files (only these 2 files touched):**
  1. [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L975-L1031): Added `return True` at line `1031` on the successful path of `EquitySweepEngine.initialize_session()`. Preserved both existing `return False` daily-limit / loss-cap guards (`trades_today >= max_trades` or `daily_pnl <= max_daily_loss`). Zero changes to strategy, risk, sizing, or execution-mode logic.
  2. [tests/test_equity_sweep_v2.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_equity_sweep_v2.py#L795-L826): Added `test_initialize_session_returns_true_on_success_and_false_on_daily_guard` asserting `True` on valid init and `False` + `SESSION_HANDOVER / DAILY_HALT` when `max_trades` or `max_daily_loss` is reached.
- **Test runs after final edit:**
  - Targeted Equity suite (`./venv/bin/python -m unittest tests.test_equity_sweep_v2 -v`): **Ran 11 tests in 0.058s — `OK`**
  - Full test suite (`./venv/bin/python -m unittest discover -s tests -v`): **Ran 88 tests in 3.027s — `OK`** (0 failures, 0 errors, 0 skipped)

---

### 2. Equity Controlled Restart & 3-Engine Runtime Status

Restarted **only** `algo_sess0:1` (`equity`); `openalgo` (`PID 1459`), `options` (`PID 2873`), and `liq_vwap` (`PID 2951`) were untouched. Snapshot at `10:16:54 IST`:

| Process / Window | PID | Uptime | CPU / MEM | Runtime State |
| :--- | :---: | :---: | :---: | :--- |
| **OpenAlgo Gateway** (`openalgo:0`) | `1459` | `23:08` | `6.0% / 9.1%` | `UP(200)`, `analyze_mode: True`, Fyers HSM WS healthy |
| **Options Momentum** (`algo_sess0:0`) | `2873` | `18:48` | `0.4% / 1.0%` | Scanning `SENSEX10DEC2684800CE–85100CE` 3m bars (`0` trades) |
| **Equity Intraday** (`algo_sess0:1`) | `76728` | `04:18` | `1.1% / 1.0%` | **Stayed alive** after `PRE_MARKET_INIT` (`2026-12-07T10:12:37+05:30`), 5 WS instruments subscribed (`TECHM`, `TCS`, `INFY`, `HCLTECH`, `SENSEX`) |
| **LIQ_VWAP** (`algo_sess0:2`) | `2951` | `18:44` | `0.1% / 1.0%` | Live streaming `SENSEX` (`83729.38`, 6 levels, `SCANNING_LIQUIDITY`, `0` trades) |

---

### 3. Mandatory Execution & Order-Routing Clarification (All 3 Engines)

| Engine | Telemetry Mode Tag | Actual Order-Routing Path (`--auto` current launch) | OpenAlgo Analyze Mode Reached? |
| :--- | :---: | :--- | :---: |
| **Options Momentum** (`engines/options_momentum/engine.py`) | `PAPER` *(label from `is_analyze_or_paper_mode`)* | Calls `broker.place_market_order(...)` ([L837](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L837), [L490](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L490)). Because `config.MODE == "OPENALGO"`, `BrokerAdapter` routes **real HTTP `placeorder(price_type="LIMIT", price=marketable_limit)` calls** ([broker_adapter.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L1301-L1320)) into OpenAlgo's `analyze_mode=True`. | **YES — Real OpenAlgo Analyze API** |
| **Equity Intraday** (`engines/equity_intraday/engine.py`) | `ANALYZE` | Calls `broker.place_limit_order(...)` ([L1380](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1380)) and `broker.place_market_order(...)` ([L1474](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1474), [L1550](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1550)). Unless `SIMULATION`, `BrokerAdapter` sends **real HTTP `placeorder()` calls** into OpenAlgo Analyze Mode (`EQUITY_PAPER_MODE=True` only makes `place_market_order` send marketable `LIMIT` instead of `MARKET`). | **YES — Real OpenAlgo Analyze API** |
| **LIQ_VWAP** (`engines/liquidity_vwap/`) | `PAPER` | In `SharedBrokerBridge` ([L567](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L567), [L609](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L609), [L691](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L691)), `LIQUIDITY_VWAP_PAPER_MODE=True` sets `cfg.paper_mode=True` on `--auto` launch. This **bypasses OpenAlgo `placeorder()`, `get_positions()`, and `get_orderbook()`** and returns synthetic `PAPER_FILLED` / `PAPER_EXITED`. OpenAlgo Analyze order routing is only active when launched with `--live` while OpenAlgo `analyze_mode=True` is enforced on the server. | **NO (`--auto` uses internal simulator)** |

---

### 4. Phase 3 Live Non-Order WS Recovery Evidence (`PASS`)

Executed a non-order recovery harness against the live authenticated OpenAlgo gateway (`10:16:42 IST`) using isolated temp state files (zero orders sent, zero interference to `algo_sess0` processes):

- **WS Desync & Bounded Backoff:** `ba.client.disconnect()` triggered `[WS DESYNC] SDK reports connected=False, authenticated=False`; failed reconnect enforced backoff (`retry_at_+0.5s=blocked, next_mono=102.0`).
- **Equity Intraday (`EquitySweepEngine`):** Live `INFY 1208.0` & `SENSEX 83730.31` -> blackout forced `FEED_LIVE -> FEED_STALE -> FEED_DEAD` (`is_live=False`) -> reconnect re-subscribed `3` instruments once -> `[FEED RESUMED | INFY] FEED_DEAD -> FEED_LIVE @ ₹1208.20` -> `OUTAGE_RECONCILED_OK` logged against live OpenAlgo `positionbook`/`orderbook` + `3m` history (`candles_infy=21`), `entry_blocked=False`.
- **LIQ_VWAP (`FeedHealthWatchdog` + `LiquidityVWAPEngine` with `paper_mode=False`):** Live `SENSEX 83731.93` -> WS disconnect -> watchdog triggered single `[WS RECONNECT]` -> recovered `SENSEX 83726.67` -> `reconcile_after_outage()` -> `True`, `entry_blocked=False`, `1m` backfill = `62` bars.
- **Options Momentum (`reconcile_options_broker_state`):** Subscribed `SENSEX10DEC2684800CE` / `84900CE` (`ws_ltp=199.05`), live broker reconciliation returned `reconcile_status=FLAT`, `entry_blocked=False`, `3m` backfill = `21` bars.
- **Final Broker State:** `positions: []`, `orderbook_len: 0`.

---

### 5. Phase-Wise Round 6B Status

| Phase | Status | Engine Scope / Next Step |
| :--- | :---: | :--- |
| **Phase 1 – Broker Connectivity** | **PASS** | Live Fyers HSM WS + Analyze Mode + REST books verified (`rest_timeout=8.0s`). |
| **Phase 2 – Three-Engine Baseline** | **PASS** *(after fix)* | Options: `PASS`, Equity: `PASS` (restarted cleanly at `10:12:37`), LIQ_VWAP: `PASS` (`--auto` simulator note above). |
| **Phase 3 – Controlled WS Recovery** | **PASS** | Live WS disconnect/backoff/`FEED_DEAD -> FEED_LIVE`/reconciliation/backfill verified across all 3 engines' recovery paths. |
| **Phase 4 – Order & Position Safety** | **ON HOLD** | Awaiting your approval on whether to: (a) test Options & Equity against OpenAlgo Analyze API and separately test LIQ_VWAP with `--live` (under OpenAlgo `analyze_mode=True` **with strict confirmation that OpenAlgo Analyzer stays ON**), or (b) keep `LIQ_VWAP --auto` in internal paper simulator and test `SharedBrokerBridge(paper_mode=False)` in an isolated Analyze-mode probe. |
| **Phase 5 – Network Outage Test** | **ON HOLD** | Waiting on Phase 4 completion and explicit approval. |
