Listed 1 task
Ran list repository root, logs, and docs paths
Ran inspect CSV/JSONL paths and TMUX windows
Analyzed status.sh:L75-92
Ran inspect CSV schemas and recent telemetry rows

### Phase A — Inspection & Proposed Implementation Plan

Inspection completed across the live repository and runtime processes with **zero file modifications** (`backups/baseline_2026-12-07_round6b` hashes and running processes remain untouched, and `task-1614` for today's `15:20 IST` partial-session EOD audit remains active).

---

#### 1. Verified Repository Paths, Runtime State, CSV & Telemetry Schemas

1. **TMUX Live Layout (`tmux list-windows -a`):**
   - `algo_sess0:0:options` (`pane_pid=2871`, Options Momentum)
   - `algo_sess0:1:equity` (`pane_pid=2914`, Equity Intraday)
   - `algo_sess0:2:liq_vwap` (`pane_pid=2949`, LIQ_VWAP, currently running `PID 2951`)
   - `openalgo:0:bash` (`pane_pid=1457`, OpenAlgo server `PID 1459`)

2. **Trade CSV Files Discovered (Repo Root):**
   - `v3_paper_trades_log.csv` (Options Momentum): `Timestamp,Symbol,Qty,Entry_Price,Exit_Price,Highest_Price,Highest_Stage,Exit_Reason,Gross_PnL,Net_PnL,Cumulative_Daily_PnL`
   - `equity_paper_trades_log.csv` (Equity Intraday): `Timestamp,Symbol,Direction,Qty,Entry_Price,Exit_Price,Stop_Loss,Highest_Stage,Exit_Reason,Gross_PnL,Net_PnL,Cumulative_Daily_PnL`
   - `paper_trades_log.csv` (Legacy Nov 2026 CSV): `Date,Symbol,Entry_Time,Exit_Time,Entry_Price,Exit_Price,Highest_Price,Qty,Gross_PnL,Net_PnL,Exit_Reason`
   - *Note:* `LIQ_VWAP` has **no** separate CSV file; its trades/events live in `logs/liquidity_vwap_telemetry.jsonl` and `logs/liquidity_vwap_state.json` (confirmed in [status.sh](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/status.sh#L85-L87)).

3. **JSONL Telemetry Schemas (`logs/`):**
   - All three active engines use [TelemetryWriter](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/lifecycle.py#L60-L95) (`ts`, `mode`, `engine`, `state`, `substate`, `event`, `symbol`, `direction`, `daily_pnl`, `reject_reason`, `mfe_r`, `mae_r`, `pnl_net`, plus per-event `extra` keys flattened at top level):
     - [logs/v3_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/v3_telemetry.jsonl) (`engine: "options_momentum"` — `SESSION_INIT`, `DAILY_HALT`, `MIDDAY_DIRECTION_REASSESSED`, `ENTRY_FILLED`, `BREAKEVEN_ARMED`, `PROFIT_TRAIL_ARMED`, `POSITION_CLOSED`, `EXIT_*`, `SESSION_END`, `LOOP_TRANSIENT_EXCEPTION`)
     - [logs/equity_sweep_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl) (`engine: "equity_sweep_v2_1"` — `PRE_MARKET_INITIALIZED`, `STARTUP_RECONCILIATION_API_ERROR`, `STARTUP_HISTORY_HYDRATION_DEFERRED`, `OUTAGE_RECONCILED_OK`/`FAILED`, `SWEEP_ARMED`, `RECLAIM_WINDOW_EXPIRED`, `MSS_INVALIDATED`, `PRE_TRADE_GATE_REJECTED`, `PENDING_LIMIT_*`, `LIMIT_*`, `BREAKEVEN_ARMED`, `PROFIT_TRAIL_ARMED`, `POSITION_CLOSED`, `SESSION_HANDOVER_*`)
     - [logs/liquidity_vwap_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_telemetry.jsonl) (`engine: "liquidity_vwap"` — `PRE_MARKET_SET`, `SWEEP_DETECTED`, `SWEEP_EXPIRED`, `MSS_LEVELS_PRUNED`, `ABORT_*`, entry/BE/exit events, plus legacy fields `index`, `legacy_state`, `level_id`, `level_price`, `sweep_extreme`)
   - Auxiliary JSONL present: `logs/forward_test_telemetry.jsonl` (`engines/liquidity_vwap/forward_test_runner.py`).
   - *Verified `NOT_CAPTURED` gaps:* Options Momentum pre-entry rejected candidate checks are stdout-only (not in JSONL), Options Momentum `POSITION_CLOSED` leaves `mfe_r`/`mae_r` `0.0` (uses `highest_price`/`locked_floor`), Equity/LIQ_VWAP JSONL do not directly emit final realized `R`-multiples or counterfactual missed-opportunity P&L.

4. **Runtime State & Lock Files (`logs/`):**
   - `logs/options_momentum_state.json`, `logs/equity_sweep_state.json`, `logs/liquidity_vwap_state.json`, `logs/market_regime_state.json`, `logs/rest_rate_limit_lock.json`, `logs/active_options_config.json`, `logs/forward_test_state.json`, `logs/equity_atr_cache.json`, `logs/equity_pdh_pdl_cache.json`, `logs/pdh_pdl_cache.json`.

5. **Safe Read-Only Broker Snapshot Mechanism:**
   - `./status.sh` reads OpenAlgo HTTP root (`127.0.0.1:5000/`) and local JSONL/CSV files with zero broker API bursts.
   - A lightweight one-shot Python collector step can inspect `openalgo.api` (`analyzerstatus()`, `positionbook()`, `orderbook()`, `timeout=8.0`) **only when not cooling down**, skipping REST if `is_cross_process_rate_limited(REST_RATE_LIMIT_LOCK_PATH)` is `True` (or on any API error) and explicitly marking `broker_status = "NOT_VERIFIED"` / `"UNAVAILABLE"` rather than `"FLAT"`.

---

#### 2. Proposed Implementation Plan

1. **Read-Only Collector Core (`scripts/eod_collect.py`) + Shell Wrapper (`collect_eod.sh`):**
   - Non-invasive CLI entrypoint (`./collect_eod.sh [--date YYYY-MM-DD] [--no-broker-rest] [--archive-root logs/eod_archive]`), defaulting to `Asia/Kolkata` today.
   - **Never** restarts engines, modifies trading configs/modes, overwrites source CSV/JSONL files, or loops REST requests.
   - **Immutable Archive Layout (`logs/eod_archive/YYYY-MM-DD/run_HHMMSS/` on collision, or `logs/eod_archive/YYYY-MM-DD/` on first run, plus pointer copy `logs/today_eod_raw.txt`):**
     - `system_status.txt`: IST collection timestamp, git branch, `HEAD` hash, `git status -s`, `SHA256SUMS.txt` baseline verification, `./status.sh` output, live engine/OpenAlgo PIDs (`ps`), runtime state JSON summaries, handover state.
     - `broker_snapshot.json`: one-shot read-only OpenAlgo `analyze_mode`, open positions, open orders, total order count, equity/options/liq_vwap persisted position/pending/uncertain flags; marks `NOT_VERIFIED` explicitly if OpenAlgo is unreachable, returns non-list/error, or `rest_rate_limit_lock.json` is active.
     - `trades/`: copies full original CSVs into `trades/sources/` (unmodified) + generates session-filtered slices (`*_YYYY-MM-DD.csv`) alongside row counts & missing-file manifest entries.
     - `telemetry/`: copies full `logs/*telemetry.jsonl` files into `telemetry/sources/` + extracts complete session-date (`YYYY-MM-DD`) JSONL streams (no tail-15 truncation), plus per-engine schema/event counts and `NOT_CAPTURED` notes.
     - `tmux/`: captures full scrollback (`tmux capture-pane -t <target> -p -S -5000`) for `algo_sess0:0`, `algo_sess0:1`, `algo_sess0:2`, and `openalgo:0`, handling missing windows cleanly as partial-collection warnings.
     - `safety_events.txt`: contextual audit blocks (`±2` lines context around `429`, `COOLDOWN`, `FAIL`, `ERROR`, `CRITICAL`, `EXCEPTION`, `FEED_STALE`, `FEED_DEAD`, `WS DESYNC`, `ORPHAN`, `UNRESOLVED`, `UNKNOWN`, `RECONCILE`, `DUPLICATE`, `HYDRATION_DEFERRED`, `TTL`) across telemetry JSONL, tmux captures, and `rest_rate_limit_lock.json`.
     - `eod_raw.txt` (also mirrored to `logs/today_eod_raw.txt`): single cleanly sectioned consolidated AI input combining collection completeness status, system/broker snapshot, runtime states, session CSVs, structured telemetry summaries/events, contextual safety audit, and pane tails.
     - `manifest.json` & `SHA256SUMS`: complete source inventory, per-source status (`OK`, `MISSING`, `PARTIAL`, `NOT_VERIFIED`), counts, and SHA256 verification checksums.

2. **Reusable AI Prompt (`docs/EOD_AI_REPORT_GENERATION_PROMPT.md`):**
   - Self-contained daily prompt enforcing: four-section output (Options Momentum, Equity Intraday, LIQ_VWAP, Consolidated System Verdict), strict separation of Operational Safety vs Strategy Metrics vs Evidence Quality, mandatory `NOT_CAPTURED` labeling, `NOT_VERIFIED` rule on missing broker snapshots, `PASS` / `FAIL` / `INCOMPLETE` criteria, zero-trade-day counting rule, Dec 7 partial-baseline exclusion rule, and cumulative 5–6 session ledger tracking.

3. **Isolated Unit Tests (`tests/test_eod_collector.py`):**
   - Tests using temporary directories, fixture CSVs/JSONLs, and mock TMUX/broker inputs (zero live engine interference, zero live `logs/` mutations) verifying: date filtering, full CSV preservation, missing-file & `NOT_VERIFIED` broker handling, non-overwriting re-runs (`run_HHMMSS`), checksums (`SHA256SUMS`), partial-failure resilience, and `429`-lock REST-skip behavior.

---

#### 3. Exact Files to Be Created (Zero Edits to Existing Trading Code)

- `collect_eod.sh` *(new executable wrapper)*
- `scripts/eod_collect.py` *(new read-only collector module)*
- `docs/EOD_AI_REPORT_GENERATION_PROMPT.md` *(new reusable AI prompt)*
- `tests/test_eod_collector.py` *(new isolated test suite)*

No trading-engine, strategy, risk, sizing, `broker_adapter.py`, or `config.py` files will be modified.

Please confirm when you approve proceeding with **Phase B (Implementation)** and **Phase C (Isolated Testing)**.
