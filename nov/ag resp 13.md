Analyzed liquidity_vwap_state.json:L1-15
Analyzed options_momentum_state.json:L1-17
Analyzed equity_sweep_state.json:L1-91
Ran run full pre-Day-1 readiness verification
Ran inspect emitted telemetry fields across all engines · Exited with code 1
Analyzed output.txt:L230-420
Ran check Options and LIQ_VWAP telemetry events · Exited with code 1
Analyzed engine.py:L845-885
Ran inspect Options and LIQ_VWAP telemetry events

### Final Pre-Day-1 Readiness Snapshot & Updated Check Protocol

All five pre-Day-1 verification items have been checked and confirmed as of **`2026-12-07 12:23:05 IST`**. **Day 1 has not started** and awaits your explicit authorization after reviewing this report.

---

#### 1. Baseline Hash & Execution-Mode Reconfirmation

- **Baseline Checksum Verification (`sha256sum -c backups/baseline_2026-12-07_round6b/SHA256SUMS.txt`):**
  - `engines/equity_intraday/engine.py`: **OK** (`a656bf3287800ab528de0ff5b19ed349a5e20536fff6ed4b6d6346370f1517d1`)
  - `tests/test_equity_sweep_v2.py`: **OK** (`655e2a6af46ffe7f7f99c2f159d111ee4805678306e6f7a3b6d31021cf709e7e`)
  - `tests/test_internet_outage_recovery.py`: **OK** (`52503c4124262cda28bda0c9359bcc289dab4eff5cf867eff8258c99cd3b8115`)
- **Branch / `HEAD`:** `feat/phase2-engine-alignment` @ `2a367d5ed746dbe9ace907dd64adce7a7779a686` (dated backup in [baseline_manifest.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/backups/baseline_2026-12-07_round6b/baseline_manifest.txt)).
- **Execution Modes (Verified Unchanged):**
  - OpenAlgo: `OPENALGO_ANALYZE_MODE = True` (`LIVE` trading disabled)
  - Options Momentum (`PID 2873`): `--auto` (`PAPER` / OpenAlgo Analyze gateway)
  - Equity Intraday (`PID 46813`): `--auto` (`ANALYZE | OPENALGO`)
  - LIQ_VWAP (`PID 2951`): `--auto` (`PAPER` internal paper-simulator; `--live` disabled)

---

#### 2. Flat State Verification (On-Disk & In-Memory Runtime)

| Component | On-Disk State | In-Memory / Live Runtime Evidence | Result |
| :--- | :--- | :--- | :--- |
| **OpenAlgo Broker (`PID 1459`)** | N/A | `BROKER_OPEN_POSITIONS = []`, `BROKER_OPEN_ORDERS = []`, `BROKER_TOTAL_ORDERS_COUNT = 40` | **FLAT** |
| **Options Momentum (`PID 2873`)** | [options_momentum_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/options_momentum_state.json): `in_trade: false`, `stage: "IDLE"`, `entry_reconciliation_blocked: false` | `algo_sess0:0` scanning `SENSEX10DEC2684800CE @ ₹198.00`, `149` 3m candles; zero open trades | **FLAT** |
| **Equity Intraday (`PID 46813`)** | [equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_state.json): `active_position: null`, `pending_limit: null`, `entry_blocked_unreconciled: false`, `startup_history_pending: false`, all 4 ORs locked (`20` bars) | `algo_sess0:1` `FEED_LIVE` all 5 streams, `HUNTING_SETUP`, zero pending limits/positions/uncertain exits | **FLAT** |
| **LIQ_VWAP (`PID 2951`)** | [liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_state.json): `date: "2026-12-07"`, `index_name: "SENSEX"`, `expiry_str: "10DEC26"`, `state: "SCANNING_LIQUIDITY"`, `active_position: null`, `recovered_positions: []`, `trade_counter: 0` | `algo_sess0:2`: `[12:23:05] SENSEX 83782.62 \| Levels 21 \| SCANNING_LIQUIDITY` — zero open trades, zero recovery/exit warnings | **FLAT** |

- **Dec 2 Fixture Non-Recurrence Confirmed:** [logs/liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_state.json) remains cleanly at `"2026-12-07"` (`SENSEX`, `active_position: null`); original fixture remains archived at [liquidity_vwap_state.stale_2026-12-02_archived_2026-12-07.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/archive/liquidity_vwap_state.stale_2026-12-02_archived_2026-12-07.json).

---

#### 3. Options Momentum HTTP `429` & WebSocket Fallback Status

- **Observed Latest Trigger (`12:21:39 IST`):** OpenAlgo logged Fyers HTTP `429 Too Many Requests` (`1s -> 2s -> 4s` retries -> `No data found`) on `/data/quotes?symbols=BSE:SENSEX26D1084800CE`, triggered via [engines/options_momentum/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1225).
- **Cooldown & Recovery Confirmed:** `PID 2873` wrote the shared `60s` cooldown to [rest_rate_limit_lock.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/rest_rate_limit_lock.json) (`until_epoch: 1796626359.323`), served cached/passive WS ticks (`[FEED PAUSED - 429 COOLDOWN]`), resumed automatically on cooldown expiry (`RATE_LIMIT_LOCK_ACTIVE: False` at `NOW: 1796626385.7`), and recovered `FEED_LIVE`. Cooldown logic remains untouched and unbypassed.

---

#### 4. Telemetry Capability Matrix (Strict `NOT_CAPTURED` Policy)

All daily reports during the 5–6 session forward paper-test will report **only** directly captured telemetry fields and mark unavailable metrics explicitly as **`NOT_CAPTURED`**:

| Engine | Captured in JSONL Telemetry | Explicitly Marked `NOT_CAPTURED` |
| :--- | :--- | :--- |
| **Options Momentum** ([v3_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/v3_telemetry.jsonl)) | `SESSION_INIT`, `DAILY_HALT`, `MIDDAY_DIRECTION_REASSESSED`, `ENTRY_FILLED`, `BREAKEVEN_ARMED`, `PROFIT_TRAIL_ARMED`, `POSITION_CLOSED` (`pnl_net`, `daily_pnl`, exit reason), `EXIT_RECONCILE_DEFERRED`, `EXIT_VERIFICATION_PENDING`, `EXIT_SUBMISSION_UNKNOWN`, `SESSION_END`, `LOOP_TRANSIENT_EXCEPTION` | Rejected candidate entry scans (stdout-only), per-trade `mfe_r` / `mae_r`, final realized `R`-multiple, counterfactual missed-opportunity P&L |
| **Equity Intraday** ([equity_sweep_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl)) | `PRE_MARKET_INITIALIZED`, `STARTUP_RECONCILIATION_API_ERROR`, `STARTUP_HISTORY_HYDRATION_DEFERRED`, `OUTAGE_RECONCILED_OK` / `FAILED`, `SWEEP_ARMED`, `SWEEP_OVEREXTENDED_ABORT`, `RECLAIM_WINDOW_EXPIRED` (`reject_reason`), `MSS_INVALIDATED`, `PRE_TRADE_GATE_REJECTED` (`reject_reason`), `PENDING_LIMIT_PLACED`, `LIMIT_TTL_EXPIRED`, `LIMIT_WINDOW_END_CANCELLED`, `ENTRY_ORDER_REJECTED`, `BREAKEVEN_ARMED`, `PROFIT_TRAIL_ARMED`, `POSITION_CLOSED` (`pnl_net`, `mfe_r`, `mae_r`, `exit_reason`, `exit_price`), `SESSION_HANDOVER_*` | Final realized `R`-multiple (not emitted on `POSITION_CLOSED` JSONL), post-reject counterfactual P&L for `missed_opportunities` |
| **LIQ_VWAP** ([liquidity_vwap_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_telemetry.jsonl)) | `PRE_MARKET_SET`, `SWEEP_DETECTED`, `SWEEP_EXPIRED`, entry/BE/exit events with `pnl_net`, `daily_pnl`, `mfe_r`, `mae_r`, `reject_reason`, `legacy_state` | Final realized `R`-multiple unless explicitly emitted on exit record, counterfactual P&L for missed/expired sweeps |

*(Note: Broker-side protective `SL`/`SL-M` integration remains a separate mandatory workstream before any live-trading approval.)*

---

**Ready & waiting for your explicit authorization** to execute Day 1 pre-market startup checks and launch Session 1.
