Listed 1 task

Understood. Confirmed and holding until **`task-1614` (`~15:20 IST`)** triggers:

- Production `./collect_eod.sh` has **not** been run against today's live session (`logs/`).
- No engines were restarted, no files/configurations were modified, and `task-1614` (`1h 33m 20s` timer) remains active.
- At `~15:20 IST`, I will:
  1. Confirm LIQ_VWAP's `15:15` handover, all three engine states, broker positions/open orders, and zero unresolved safety issues.
  2. Confirm `logs/rest_rate_limit_lock.json` is inactive and no other reconciliation/EOD snapshot process is running.
  3. Execute **one** controlled `./collect_eod.sh` run (with no automatic retry if `broker_status == NOT_VERIFIED`).
  4. Report all requested archive/manifest/checksum/integrity metrics and provide `eod_raw.txt` for your review **before** generating any authoritative daily `PASS`/`FAIL` verdict.

Analyzed liquidity_vwap_state.json:L1-40
Analyzed options_momentum_state.json:L1-17
Analyzed equity_sweep_state.json:L1-100
Ran run EOD pre-collection checks and record source hashes
Ran run controlled EOD collector and verify checksums
Analyzed manifest.json:L1-31
Analyzed broker_snapshot.json:L1-81
Analyzed eod_raw.txt:L1-450
Analyzed eod_raw.txt:L3490-3518
Ran confirm Round 6B baseline checksums untouched

### Controlled First Production Run — `./collect_eod.sh` (`2026-12-07`)

Preflight checks passed after `task-1614` (`LIQ_VWAP` `15:15 IST` square-off exited cleanly; `Equity` & `Options` already handed over; OpenAlgo `PID 1459` UP; `rest_rate_limit_lock.json` inactive since `13:46:55 IST`; no competing reconciliation processes), after which **one** controlled execution of `./collect_eod.sh` completed cleanly.

Per your instruction, **no authoritative daily `PASS` / `FAIL` validation verdict is declared here** pending your independent review of the collected raw evidence.

---

#### 1. Collection & Verification Summary

- **Exact Archive Location:** [logs/eod_archive/2026-12-07/](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/manifest.json)
  *(Convenience pointer mirrored to [logs/today_eod_raw.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/today_eod_raw.txt); `archive_collision = false`.)*
- **Collection Completeness Status:** **`COMPLETE`** (`Warnings: []`, `0` warnings across all 12 checked sources; `collected_at_ist = 2026-12-07T15:21:54.103314+05:30`).
- **Broker Snapshot Result ([broker_snapshot.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/broker_snapshot.json)):**
  - `broker_status`: **`VERIFIED_FLAT`** (`reason: all_broker_endpoints_ok`)
  - `analyze_mode`: **`true`**
  - `open_positions`: **`[]`**, `open_orders`: **`[]`**, `total_orders_count`: **`40`**
  - `endpoints_called`: `["analyzerstatus", "positionbook", "orderbook"]` (`skipped_endpoints: []`, `errors: []`, `rate_limit_lock_before.active: false`)
- **Engine & TMUX Capture Status:**
  - **Engine States:**
    - Equity (`equity_sweep_state.json`): `phase: "SESSION_HANDOVER"`, `active_position: null`, `pending_limit: null`, `entry_blocked_unreconciled: false`, `startup_history_pending: false`, all 4 watchlist ORs locked (`20` bars each), `trades_today: 0`, `daily_pnl: 0.0`.
    - Options Momentum (`options_momentum_state.json`): `stage: "IDLE"`, `in_trade: false`, `active_sym: "SENSEX10DEC2684800CE"`, `entry_reconciliation_blocked: false`.
    - LIQ_VWAP (`liquidity_vwap_state.json`): `state: "DAILY_HALT"` (`reason: SESSION_END` at `15:15:00.646 IST`), `active_position: null`, `recovered_positions: []`, `daily_realized_pnl: 0.0`.
  - **TMUX Captures (Full `-S -`, zero ring-buffer wraps):**
    - `options (algo_sess0:0)`: `OK` (`1,168` lines, `history_size=1134 / 2000`)
    - `equity (algo_sess0:1)`: `OK` (`179` lines, `history_size=155 / 2000`)
    - `liq_vwap (algo_sess0:2)`: `OK` (`79` lines, `history_size=55 / 2000`)
    - `openalgo (openalgo:0)`: `OK` (`1,984` lines, `history_size=1950 / 2000`)
- **CSV & Telemetry Record Counts:**
  - `v3_paper_trades_log.csv`: `OK` (`total_rows=4`, `session_rows=0`, `invalid_ts=0`)
  - `equity_paper_trades_log.csv`: `OK` (`total_rows=21`, `session_rows=0`, `invalid_ts=0`)
  - `paper_trades_log.csv` *(legacy)*: `OK` (`total_rows=4`, `session_rows=0`, `invalid_ts=0`)
  - `logs/v3_telemetry.jsonl`: `OK` (`total_lines=2`, `session_records=2` — `SESSION_INIT`, `SESSION_END`; `EXECUTED: {}`)
  - `logs/equity_sweep_telemetry.jsonl`: `OK` (`total_lines=311`, `session_records=53` — `SWEEP_ARMED: 13`, `PRE_TRADE_GATE_REJECTED: 3`, `RECLAIM_WINDOW_EXPIRED: 7`, `MSS_INVALIDATED: 14`, `EXECUTED: {}`, `OUTAGE_RECONCILED_OK: 5`, `OUTAGE_RECONCILE_FAILED: 3`, `STARTUP_RECONCILIATION_API_ERROR: 2`, `STARTUP_HISTORY_HYDRATION_DEFERRED: 1`, `PRE_MARKET_INITIALIZED: 4`, `SESSION_HANDOVER_1315_NO_POSITION: 1`)
  - `logs/liquidity_vwap_telemetry.jsonl`: `OK` (`total_lines=58`, `session_records=8` — `SWEEP_DETECTED: 2`, `SWEEP_EXPIRED: 1`, `ABORT_OPTION_VWAP: 1`, `EXECUTED: {}`, `DAILY_HALT: 1`, `PRE_MARKET_SET: 1`, `MSS_LEVELS_PRUNED: 2`)
  - `logs/forward_test_telemetry.jsonl` *(auxiliary)*: `OK` (`session_records=0`)
- **Missing / Invalid Source Details:** None (`0` missing sources, `0` invalid timestamps, `0` malformed JSON lines).
- **SHA256 Verification (`sha256sum -c SHA256SUMS`):** **All `30 / 30` archived files returned `OK`** ([SHA256SUMS](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/SHA256SUMS)).
- **Original Source Integrity Confirmed (Pre-Run == Post-Run SHA256):**
  - `v3_paper_trades_log.csv`: `97354e7a...d02880` (unchanged)
  - `equity_paper_trades_log.csv`: `058ee80c...0ca8cd` (unchanged)
  - `paper_trades_log.csv`: `3df22c0b...d0df` (unchanged)
  - `logs/v3_telemetry.jsonl`: `ecc2155a...2a67f7` (unchanged)
  - `logs/equity_sweep_telemetry.jsonl`: `8e68505a...cdfcdf8106` (unchanged)
  - `logs/liquidity_vwap_telemetry.jsonl`: `f1361a89...db5b1316` (unchanged)
  - `logs/forward_test_telemetry.jsonl`: `6738ecca...fc` (unchanged)
  - `backups/baseline_2026-12-07_round6b/SHA256SUMS.txt`: `OK` across all 3 Round 6B baseline files.

---

#### 2. Generated `eod_raw.txt` for Independent Review

Full consolidated evidence package (`3,518` lines, `55,629` bytes) is saved at:
- [logs/eod_archive/2026-12-07/eod_raw.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/eod_raw.txt)
- Convenience copy: [logs/today_eod_raw.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/today_eod_raw.txt)

Below is the complete structured header, system/broker snapshots, runtime states, CSV summary, full session telemetry streams, and structured safety records (lines `1–247` of `eod_raw.txt`; lines `248–3518` hold the contextual `±2`-line TMUX log blocks across `56` Options, `7` Equity, `3` LIQ_VWAP, and `33` OpenAlgo blocks plus the TMUX capture inventory):

```text
========================================================================================
SWINGPILOT EOD RAW PACKAGE | SESSION_DATE=2026-12-07 IST
COLLECTED_AT_IST=2026-12-07T15:21:54.103314+05:30 | OVERALL_COMPLETENESS=COMPLETE
ARCHIVE_DIR=/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07
========================================================================================

[1. COLLECTION COMPLETENESS & WARNINGS]
Warnings (0): []
Source Statuses: {
  "broker_snapshot": "VERIFIED_FLAT",
  "csv:v3_paper_trades_log.csv": "OK",
  "csv:equity_paper_trades_log.csv": "OK",
  "csv:paper_trades_log.csv": "OK",
  "telemetry:v3_telemetry.jsonl": "OK",
  "telemetry:equity_sweep_telemetry.jsonl": "OK",
  "telemetry:liquidity_vwap_telemetry.jsonl": "OK",
  "aux_telemetry:forward_test_telemetry.jsonl": "OK",
  "tmux:options": "OK",
  "tmux:equity": "OK",
  "tmux:liq_vwap": "OK",
  "tmux:openalgo": "OK"
}

[2. SYSTEM, GIT & BASELINE STATUS]
Branch: feat/phase2-engine-alignment | HEAD: 2a367d5ed746dbe9ace907dd64adce7a7779a686
Baseline SHA256 Check: OK
status.sh: OpenAlgo: UP(200) | tmux: [algo_sess0:0:options,algo_sess0:1:equity,algo_sess0:2:liq_vwap,openalgo:0:bash] | Options: 0T ₹0.00 (state: SESSION_HANDOVER, last: SESSION_END) | Equity: 0T ₹0.00 (state: SESSION_HANDOVER, last: SESSION_HANDOVER_1315_NO_POSITION) | LiqVWAP: 0T ₹0.00 (state: SESSION_HANDOVER, last: DAILY_HALT)
Running Processes:
  1456   188 Mon Dec  7 10:33:15 2026    04:48:38 tmux new-session -d -s openalgo -c /home/zahsay/trading-projects/openalgo source venv/bin/activate && python3 app.py; exec bash
  1457  1456 Mon Dec  7 10:33:15 2026    04:48:38 bash -c source venv/bin/activate && python3 app.py; exec bash
  1459  1457 Mon Dec  7 10:33:15 2026    04:48:38 python3 app.py

[3. VERIFIED BROKER SNAPSHOT (READ-ONLY ONE-SHOT)]
{
  "collected_at_ist": "2026-12-07T15:21:54.103314+05:30",
  "broker_status": "VERIFIED_FLAT",
  "reason": "all_broker_endpoints_ok",
  "analyze_mode": true,
  "open_positions": [],
  "open_orders": [],
  "total_orders_count": 40,
  "rate_limit_lock_before": {
    "active": false,
    "data": {
      "until_epoch": 1796631415.05,
      "cooldown_sec": 60.0,
      "updated_at": "2026-12-07T13:45:55.050496+05:30",
      "pid": 2873,
      "source": "BrokerAdapter",
      "reason": "broker_429_cooldown"
    }
  },
  "endpoints_called": ["analyzerstatus", "positionbook", "orderbook"],
  "skipped_endpoints": [],
  "errors": []
}

[4. ENGINE SELF-REPORTED RUNTIME STATES (DISTINCT FROM BROKER STATE)]
- Equity: phase=SESSION_HANDOVER, active_position=null, pending_limit=null, entry_blocked_unreconciled=false, startup_history_pending=false, OR locked (20 bars) on TECHM/TCS/INFY/HCLTECH, trades_today=0, daily_pnl=0.0
- Options Momentum: stage=IDLE, in_trade=false, active_sym=SENSEX10DEC2684800CE, entry_reconciliation_blocked=false
- LIQ_VWAP: state=DAILY_HALT, index_name=SENSEX, active_position=null, recovered_positions=[], daily_realized_pnl=0.0

[5. SESSION CSV TRADE RECORDS (IST-FILTERED)]
- v3_paper_trades_log.csv: status=OK | total_rows=4 | session_rows=0 | invalid_ts=0
- equity_paper_trades_log.csv: status=OK | total_rows=21 | session_rows=0 | invalid_ts=0
- paper_trades_log.csv (legacy): status=OK | total_rows=4 | session_rows=0 | invalid_ts=0

[6. PRIMARY ENGINE TELEMETRY (COMPLETE SESSION STREAM & EVENT CLASSIFICATION)]
- v3_telemetry.jsonl: session_records=2 | DETECTED={} | QUALIFIED_OR_REJECTED={} | EXECUTED={} | LIFECYCLE_OTHER={SESSION_INIT:1, SESSION_END:1}
- equity_sweep_telemetry.jsonl: session_records=53 | DETECTED={SWEEP_ARMED:13} | QUALIFIED_OR_REJECTED={PRE_TRADE_GATE_REJECTED:3, RECLAIM_WINDOW_EXPIRED:7, MSS_INVALIDATED:14} | EXECUTED={} | SAFETY_AND_RECOVERY={OUTAGE_RECONCILED_OK:5, OUTAGE_RECONCILE_FAILED:3, STARTUP_RECONCILIATION_API_ERROR:2, STARTUP_HISTORY_HYDRATION_DEFERRED:1} | LIFECYCLE_OTHER={PRE_MARKET_INITIALIZED:4, SESSION_HANDOVER_1315_NO_POSITION:1}
- liquidity_vwap_telemetry.jsonl: session_records=8 | DETECTED={SWEEP_DETECTED:2} | QUALIFIED_OR_REJECTED={SWEEP_EXPIRED:1, ABORT_OPTION_VWAP:1} | EXECUTED={} | SAFETY_AND_RECOVERY={DAILY_HALT:1} | LIFECYCLE_OTHER={PRE_MARKET_SET:1, MSS_LEVELS_PRUNED:2}

[7. AUXILIARY TELEMETRY]
- forward_test_telemetry.jsonl: status=OK | session_records=0
```

Awaiting your review of the collected evidence before generating the four daily AI reports and formal session verdict for `2026-12-07` (`SESSION 1 — PARTIAL / BASELINE ACTIVATION`).
