Ran capture code baseline, PIDs, and OpenAlgo snapshot
Ran capture feed health and 429 status from tmux panes
Analyzed lifecycle.py:L1-95
Ran inspect telemetry writers and today's log counts
Analyzed engine.py:L1220-1255
Ran run status.sh and summarize today's Equity events · Exited with code 1
Ran run status.sh and telemetry event summary · Exited with code 1
Created telemetry_summary_tmp.py
Analyzed status.sh:L1-80
Ran gather fresh EOD telemetry and 429 metrics

### Round 6B Phases 1–5 Status: **COMPLETE**

Round 6B Phases 1–5 are marked **COMPLETE** with all validated code preserved untouched (zero changes to strategy rules, risk parameters, position sizing, or execution modes; `analyze_mode = True`; live trading disabled):

- **Documented Limitations Carried Forward:**
  1. **OpenAlgo Analyze Sandbox (`analyze_mode=True`):** Simulated fills are instant/synthetic in the OpenAlgo sandbox rather than live exchange orderbook matching or real-money partial-fill queue behavior.
  2. **LIQ_VWAP Execution Mode:** Running in `--auto` internal paper-simulator mode (`mode = PAPER`), bypassing OpenAlgo order submission in production runtime (`SharedBrokerBridge(paper_mode=False)` Analyze-API integration was verified separately in isolated tests).
  3. **Broker-Side Protective SL Integration:** Analyze/Paper mode uses software SL monitoring (`analyze_software_sl` note); broker-side server `SL`/`SL-M` order placement, validation, and cancellation remain a **separate mandatory workstream before any live approval**.

---

### 1. EOD Validation Snapshot (`2026-12-07 12:14:50 IST`)

#### A. Code Baseline (Untouched Since Phase 5 Pass)
- `git diff --stat -- engines/ tests/ broker_adapter.py config.py`:
  - [engines/equity_intraday/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py)
  - [tests/test_equity_sweep_v2.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_equity_sweep_v2.py)
  - [tests/test_internet_outage_recovery.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py)
  - Full unit test suite at last validation run: **92 / 92 passed** (`0` failures, `0` errors, `0` skips).

#### B. Process, Feed Health & `status.sh`
- `./status.sh` output:
  `OpenAlgo: UP(200) | tmux: [algo_sess0:0:options,algo_sess0:1:equity,algo_sess0:2:liq_vwap,openalgo:0:bash] | Options: 0T ₹0.00 (state: PRE_MARKET_INIT, last: SESSION_INIT) | Equity: 0T ₹0.00 (state: HUNTING_SETUP, last: OUTAGE_RECONCILED_OK) | LiqVWAP: 0T ₹0.00 (state: PRE_MARKET_INIT, last: PRE_MARKET_SET)`

| Process | Window | PID | State & Feed Health | Execution Mode |
| :--- | :--- | :--- | :--- | :--- |
| **OpenAlgo** (`python3 app.py`) | `openalgo:0` | `1459` | Up (`HTTP 200`); `analyze_mode=True`; WS & REST active | Analyze Sandbox |
| **Options Momentum** (`engines/options_momentum/engine.py --auto`) | `algo_sess0:0` | `2873` | Up since `09:58`; `FEED_LIVE`, `SENSEX10DEC2684800CE @ ₹216.30`, `149` 3m candles (`in_trade: false`, `stage: IDLE`) | `PAPER` / Analyze |
| **Equity Intraday** (`engines/equity_intraday/engine.py --auto`) | `algo_sess0:1` | `46813` | Up since `11:57` (post-fix restart); `FEED_LIVE` all 5 feeds (`SENSEX`, `TECHM`, `TCS`, `INFY`, `HCLTECH`); `HUNTING_SETUP` | `ANALYZE \| OPENALGO` |
| **LIQ_VWAP** (`engines/liquidity_vwap/live_runner.py --auto`) | `algo_sess0:2` | `2951` | Up since `09:58`; `[12:13:48] SENSEX 83869.58 \| Levels 20 \| SCANNING_LIQUIDITY` | `PAPER` simulator |

#### C. Reconciliation & State Files
- **Equity ([equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_state.json)):**
  - `active_position`: `null`, `pending_limit`: `null`, `trades_today`: `0`, `daily_pnl`: `0.0`
  - `entry_blocked_unreconciled`: `false`, `reconcile_required_after_outage`: `false`, `startup_history_pending`: `false`, `backfilled_outage_syms`: `[]`
  - Watchlist `['TECHM', 'TCS', 'INFY', 'HCLTECH']` — all 4 locked with `or_bar_count: 20`, `or_locked: true` (`TECHM 955.55/917.0`, `TCS 2626.0/2555.5`, `INFY 1217.7/1182.1`, `HCLTECH 1484.8/1448.0`).
- **Options Momentum ([options_momentum_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/options_momentum_state.json)):**
  - `in_trade`: `false`, `stage`: `"IDLE"`, `active_sym`: `"SENSEX10DEC2684800CE"`, `entry_reconciliation_blocked`: `false`.
- **LIQ_VWAP:**
  - Live `PID 2951` running cleanly in `SCANNING_LIQUIDITY` with `20` levels and zero live broker positions/orders. *(Note: on-disk [liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_state.json) currently retains a `2026-12-02` test fixture state written during earlier automated test execution; should be cleared/reset cleanly before Day 1 of forward paper-testing.)*

#### D. REST `429` & Today's Telemetry Events
- **Telemetry Counts (`2026-12-07`):**
  - [equity_sweep_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl): `41` events (`PRE_MARKET_INITIALIZED: 4`, `SWEEP_ARMED: 11`, `RECLAIM_WINDOW_EXPIRED: 6`, `MSS_INVALIDATED: 7`, `OUTAGE_RECONCILED_OK: 5`, `OUTAGE_RECONCILE_FAILED: 3` *[prior to fix]*, `STARTUP_RECONCILIATION_API_ERROR: 2`, `STARTUP_HISTORY_HYDRATION_DEFERRED: 1`, `PRE_TRADE_GATE_REJECTED: 2`).
  - [v3_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/v3_telemetry.jsonl): `1` event (`SESSION_INIT`).
  - [liquidity_vwap_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_telemetry.jsonl): `1` event (`PRE_MARKET_SET`).
- **Observed `429 COOLDOWN` Events (latest 500 lines per tmux pane):**
  - `algo_sess0:0` (Options): `79` occurrences
  - `algo_sess0:1` (Equity): `4` occurrences
  - `algo_sess0:2` (LIQ_VWAP): `3` occurrences
  - Latest lock snapshot in [rest_rate_limit_lock.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/rest_rate_limit_lock.json): `until_epoch: 1796625892.328` (`updated_at: 12:13:52 IST`, `pid: 2873`, `reason: "broker_429_cooldown"` — `RATE_LIMIT_LOCK_ACTIVE: True` by ~1.5s remaining at `12:14:50`).

#### E. Periodic Fyers Quote `429` Documentation (Options Momentum)
- In [engines/options_momentum/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1225), the main loop polls `broker.get_quote(active_sym, exchange)` with default `allow_rest=True`. When Fyers WebSocket depth/ticks for the active OTM option (`BSE:SENSEX26D1084800CE`) are briefly absent or stale from cache, `BrokerAdapter` falls back to OpenAlgo `/api/v1/depth` and `/api/v1/quotes`.
- OpenAlgo retries Fyers `429 Too Many Requests` (1s -> 2s -> 4s backoff), returns `No data found`, and `BrokerAdapter` writes the cross-process `60s` cooldown (`logs/rest_rate_limit_lock.json`), falls back to cached/passive WebSocket quotes (`[FEED PAUSED - 429 COOLDOWN]`), and automatically resumes once the 60s window expires.
- **Policy preserved:** Existing cross-process 60s cooldown is kept intact and not bypassed.

#### F. Broker Position & Orderbook State
- `OPENALGO_ANALYZE_MODE`: `True`
- `BROKER_OPEN_POSITIONS`: `[]`
- `BROKER_OPEN_ORDERS`: `[]`
- `BROKER_TOTAL_ORDERS_COUNT`: `40` (session test + Phase 4 cleanup artifacts only; zero live broker orders).

---

### 2. Next Phase Preparation: 5–6 Session Forward Paper-Trading Plan

#### A. Execution-Mode & Scope Freeze
- **OpenAlgo:** `analyze_mode = True` (mandatory daily check; LIVE trading remains disabled).
- **Options Momentum:** `--auto` (`PAPER` / OpenAlgo Analyze gateway).
- **Equity Intraday:** `--auto` (`ANALYZE | OPENALGO`).
- **LIQ_VWAP:** `--auto` (`PAPER` internal paper-simulator mode; do **not** enable `--live`).
- **Separate Mandatory Workstream (Blocked Until Post-Forward-Test):** Broker-side server protective `SL`/`SL-M` order placement, validation, and cancellation integration before any real-capital approval.

#### B. Daily Forward-Testing Checklist

1. **Pre-Market (`08:55–09:14 IST`):**
   - Confirm `git status` shows clean baseline (`no unintended edits`) and `OPENALGO_ANALYZE_MODE == True`.
   - Start `openalgo` first (`analyze_mode=True` confirmed via `/api/v1/analyzer`), ensure clean stale state files if prior test fixtures exist (e.g., stale date in `liquidity_vwap_state.json`), verify `open_positions == []` and `open_orders == []`.
   - Launch `algo_sess0:0` (Options), `algo_sess0:1` (Equity), `algo_sess0:2` (LIQ_VWAP) in `--auto` / existing modes before `09:15 IST`.
   - Verify Equity `PRE_MARKET_INITIALIZED` (`STRUCTURE_OBSERVE` before `10:15`), `PDH/PDL` seeded, and WS subscriptions active.
2. **Intraday Passive Monitoring (`09:15–15:30 IST`):**
   - Run `./status.sh` at scheduled checkpoints (`10:20 IST` post-OR lock, `12:00 IST` midday, `13:35 IST` post-Equity handover, `15:20 IST` post-Options/LIQ_VWAP handover).
   - At `10:16–10:20 IST`, verify Equity locked valid `ORH/ORL` with `or_bar_count == 20` (`or_locked: true`) across all 4 symbols and `startup_history_pending == false`.
   - Verify any transient network/429 event preserves `entry_blocked_unreconciled == True` until single-flight reconciliation completes (`OUTAGE_RECONCILED_OK`).
   - Never manually intervene or modify engine parameters mid-session unless flat safety halt is required.
3. **End-of-Day Handover (`15:25–15:40 IST`):**
   - Confirm Equity stopped cleanly after `13:15` / `13:30` handover and Options / LIQ_VWAP squared off cleanly at `15:15` with zero orphaned exposure (`open_positions == []`, `open_orders == []`).
   - Archive daily snapshots (`logs/*_state.json`, `logs/*_telemetry.jsonl`, `./status.sh` output, OpenAlgo `orderbook` / `positionbook` summary).

#### C. Telemetry & Audit Requirements

Every session must capture unified Asia/Kolkata JSONL records conforming to [TelemetryWriter](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/lifecycle.py#L60-L95) (`ts`, `mode`, `engine`, `state`, `substate`, `event`, `symbol`, `direction`, `daily_pnl`, `reject_reason`, `mfe_r`, `mae_r`, `pnl_net`) across:
- [equity_sweep_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl): `PRE_MARKET_INITIALIZED`, `STARTUP_HISTORY_HYDRATION_DEFERRED`, `SWEEP_ARMED`, `RECLAIM_WINDOW_EXPIRED`, `MSS_INVALIDATED`, `PRE_TRADE_GATE_REJECTED`, `OUTAGE_RECONCILED_OK` / `FAILED`, `POSITION_CLOSED`, `SESSION_HANDOVER_*`.
- [v3_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/v3_telemetry.jsonl): `SESSION_INIT`, signal/entry/exit/risk-cap/outage events.
- [liquidity_vwap_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_telemetry.jsonl): `PRE_MARKET_SET`, sweep/reclaim/paper-entry/exit/stale-feed events.
- Daily session ledger: engine uptime/PIDs, count & cause of `429 COOLDOWN` triggers, count & duration of `FEED_STALE`/`FEED_DEAD` transitions, broker order counts & Analyze vs simulated P&L, plus console/OpenAlgo logs for any unexpected exceptions.

#### D. Daily Audit Criteria (Pass/Fail per Session)

1. **Mode Safety:** `analyze_mode == True` (100% of session), zero real-money orders, `LIQ_VWAP` in `PAPER` simulator.
2. **Startup & OR Integrity:** Zero locked-empty Opening Ranges (`or_bar_count == 0` with `or_locked == True`); any startup `429` defers cleanly and self-recovers post-cooldown.
3. **Order & Risk Discipline:** Zero duplicate entries, zero limit-TTL leaks past `13:15` (Equity), daily trade count and loss caps respected (`max_trades` / `max_daily_loss`), zero negative headroom / unguarded position opens.
4. **Outage & 429 Cooldown Compliance:** Zero REST bursts during active `rest_rate_limit_lock.json`, single coalesced reconciliation per recovery, clean fail-closed blocking while unreconciled.
5. **EOD Flatness:** Zero open broker positions, zero open broker orders, zero `exit_submission_unknown` / `exit_verification_pending` unresolved at EOD.

#### E. Forward-Testing Completion Criteria (End of Sessions 5–6)

1. **5–6 consecutive live market sessions completed** under the frozen Round 6B baseline across all three engines simultaneously (`ANALYZE`/`PAPER` modes).
2. **100% safety invariant compliance:** Zero duplicate orders, zero unguarded/orphan EOD exposure, zero unrecovered `startup_history_pending` or empty-OR locks, and zero unhandled exceptions crashing any engine process.
3. **Quantified 429 & Feed-Health Profile:** Complete 5–6 session metrics compiled for REST `429` frequency (especially Options Momentum quote polling vs passive WS usage), feed recovery latency, and strategy signal/execution parity between telemetry and OpenAlgo sandbox orderbooks.
4. **Formal Handoff Decision:** Only after all 5–6 sessions pass daily audits cleanly does the project advance to the separate **Broker-Side Protective Stop Loss (`SL`/`SL-M`) Implementation & Validation Workstream** (still mandatory prior to any LIVE trading consideration).
