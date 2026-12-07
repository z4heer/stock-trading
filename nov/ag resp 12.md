Analyzed .gitignore:L1-8
Ran check git baseline and LIQ_VWAP state references
Ran inspect HEAD LIQ_VWAP state and save/load logic
Analyzed engine.py:L960-1045
Ran create dated baseline backup and archive fixture
Edited liquidity_vwap_state.json
Ran verify baseline checksums and archived LIQ_VWAP state
Created baseline_manifest.txt
Ran inspect trading metric telemetry emitters across engines

### Validated Baseline Snapshot & Updated Day 1 Readiness Checklist

All pre-Day-1 baseline preservation, stale fixture archival, and reporting specifications are complete. **Day 1 has not been started.**

---

#### 1. Validated Code Baseline Snapshot

- **Branch:** `feat/phase2-engine-alignment`
- **`HEAD` Commit Hash:** `2a367d5ed746dbe9ace907dd64adce7a7779a686`
- **Preserved Validated Working-Tree Diff (Unreverted):**
  - Modified code/tests:
    - [engines/equity_intraday/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py) (`sha256: a656bf3287800ab528de0ff5b19ed349a5e20536fff6ed4b6d6346370f1517d1`)
    - [tests/test_equity_sweep_v2.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_equity_sweep_v2.py) (`sha256: 655e2a6af46ffe7f7f99c2f159d111ee4805678306e6f7a3b6d31021cf709e7e`)
    - [tests/test_internet_outage_recovery.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py) (`sha256: 52503c4124262cda28bda0c9359bcc289dab4eff5cf867eff8258c99cd3b8115`)
  - Pre-backup modified/untracked runtime files (recorded in [git_status_pre_backup.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/backups/baseline_2026-12-07_round6b/git_status_pre_backup.txt)):
    - Modified: `logs/active_options_config.json`, `logs/equity_atr_cache.json`, `logs/equity_pdh_pdl_cache.json`, `logs/equity_sweep_state.json`, `logs/equity_sweep_telemetry.jsonl`, `logs/forward_test_telemetry.jsonl`, `logs/liquidity_vwap_state.json`, `logs/liquidity_vwap_telemetry.jsonl`, `logs/market_regime_state.json`, `logs/pdh_pdl_cache.json`
    - Untracked: `logs/options_momentum_state.json`, `logs/rest_rate_limit_lock.json`, `logs/v3_telemetry.jsonl`
- **Dated Baseline Backup Created:** [backups/baseline_2026-12-07_round6b/](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/backups/baseline_2026-12-07_round6b/baseline_manifest.txt)
  - Contains `baseline_manifest.txt`, `git_status_pre_backup.txt`, `validated_code.diff`, copies of all three validated files, and verified `SHA256SUMS.txt` (`sha256sum -c`: all `OK`).

---

#### 2. Stale `LIQ_VWAP` State Inspection, Archival & Reset

- **Inspection:** [logs/liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_state.json) (`mtime: 2026-12-07 11:49:58 IST`) contained a `2026-12-02` `NIFTY08DEC2625500CE` (`PAPER_1796624398`) fixture overwritten when unit tests (`EngineConfig.state_path` default) ran during verification, whereas running `PID 2951` was scanning `SENSEX` (`10DEC26`) with zero open positions.
- **Archival & Clean Reset:**
  - Archived original fixture to [liquidity_vwap_state.stale_2026-12-02_archived_2026-12-07.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/archive/liquidity_vwap_state.stale_2026-12-02_archived_2026-12-07.json).
  - Reset [logs/liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_state.json) to clean flat idle state (`date: "2026-12-07"`, `index_name: "SENSEX"`, `expiry_str: "10DEC26"`, `state: "SCANNING_LIQUIDITY"`, `active_position: null`, `recovered_positions: []`, `trade_counter: 0`, `daily_realized_pnl: 0.0`).
  - Preserved [logs/liquidity_vwap_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_telemetry.jsonl) (`9,316` bytes, untouched) and did not restart `PID 2951`.

---

#### 3. Updated Day 1 Readiness Checklist (In Incorporating All 9 Clarifications)

##### A. Pre-Market Checks (`08:55–09:14 IST`, Required Before Starting Day 1)
1. **Baseline Integrity:** Verify `sha256sum -c backups/baseline_2026-12-07_round6b/SHA256SUMS.txt` returns `OK` (strategy logic, risk limits, sizing, and execution modes unchanged; do **not** run unit tests inside the live session after preflight without temp-isolated state paths).
2. **Execution-Mode Lock:**
   - OpenAlgo (`app.py`): `analyze_mode == True` verified via `/api/v1/analyzer` (`LIVE` trading disabled, zero real orders).
   - Options Momentum: `--auto` (`PAPER` / OpenAlgo Analyze).
   - Equity Intraday: `--auto` (`ANALYZE | OPENALGO`).
   - LIQ_VWAP: `--auto` (`PAPER` internal simulator; `--live` disabled).
3. **Clean Pre-Session State:**
   - Broker `open_positions == []` and `open_orders == []`.
   - Each engine's runtime state file shows flat overnight state (`active_position: null`, `pending_limit: null`, `in_trade: false`, zero stale `2026-12-xx` test fixtures).
   - `logs/rest_rate_limit_lock.json` expired (`RATE_LIMIT_LOCK_ACTIVE == False`) prior to `09:15` boot.
4. **Startup Verification:** Confirm all 4 tmux panes healthy (`openalgo:0`, `algo_sess0:0`, `algo_sess0:1`, `algo_sess0:2`), Equity initializes cleanly (`PRE_MARKET_INITIALIZED`) with `PDH/PDL` seeded and all 4 watchlist symbols + index subscribed cleanly; if startup hits `429`, confirm `startup_history_pending=True` auto-recovers post-cooldown without empty OR locks.

##### B. Intraday Passive Monitoring & Rate-Limit Tracking (`09:15–15:30 IST`)
1. Run passive checkpoints (`./status.sh`, `preflight_check.py`, tmux log snapshots) without altering code/params mid-session.
2. Verify Equity post-`10:15 IST` OR lock (`or_bar_count == 20`, valid `ORH/ORL`, `or_locked: true` across all 4 watchlist stocks).
3. **Rate-Limit & Recovery Monitoring (No Cooldown Bypass):**
   - Record `429 COOLDOWN` / `rest_rate_limit_lock.json` triggers by **engine (`PID`)**, **OpenAlgo/broker endpoint** (`/data/depth`, `/data/quotes`, `/history`, etc. from OpenAlgo logs), **cooldown duration (`60s`)**, **feed recovery latency**, and **passive WebSocket fallback behaviour**.

##### C. Daily EOD Audit & 4-Report Structure (`15:25–15:45 IST`)
1. **EOD Verification:** Verify OpenAlgo `analyze_mode == True`, broker `open_positions == []`, `open_orders == []`, every engine's flat state / pending orders / unresolved exits, clean handovers (`13:15`/`13:30` Equity, `15:15` Options & LIQ_VWAP), daily P&L, and archive daily snapshots (`logs/*_state.json`, `logs/*_telemetry.jsonl`, `./status.sh`, OpenAlgo summary) under `logs/archive/session_N_YYYY-MM-DD/`.
2. **Required Daily Deliverables (4 Separate Reports per Session):**
   - **Report 1 — Options Momentum Daily Report**
   - **Report 2 — Equity Intraday Daily Report**
   - **Report 3 — LIQ_VWAP Daily Report**
   - **Report 4 — Consolidated System Daily Report**
3. **Strict Separation Within Each Report:**
   - **Operational Safety Section:** `analyze_mode`, broker positions/orders, duplicate-order guard hits, `429` frequency/endpoints/cooldowns, `FEED_STALE`/`FEED_DEAD` transitions & recovery latency, startup/outage reconciliation flags, EOD flatness, crashes (`0` allowed).
   - **Strategy & Trading Metrics Section (Read-Only from Existing Telemetry):** Signals generated, accepted/rejected setups (`reject_reason`, gate/regime/spread/RS/volume blocks), simulated entries/exits, net P&L (`pnl_net`), `mfe_r`, `mae_r`, final realized `R`-multiples (from risk/net P&L where available), exit reasons, and documented missed opportunities where supported by sweep/reclaim/reject telemetry (`SWEEP_ARMED`, `RECLAIM_WINDOW_EXPIRED`, `MSS_INVALIDATED`, `PRE_TRADE_GATE_REJECTED`, etc.) without tweaking rules mid-validation.

##### D. Session Validity & 5–6 Session Completion Criteria
- **Session Validity Rule:** A session counts toward the 5–6 session quota **only** when all critical telemetry archives and safety/EOD checks are complete. Any safety invariant violation (duplicate order, `LIVE` order, empty-OR trading, ignored `429` cooldown, orphaned EOD exposure, engine crash) scores **FAIL** and must be investigated before progression. A valid **zero-trade session still counts** if all operational checks pass.
- **Completion Criteria (End of 5–6 Valid Sessions):**
  - Deliver a consolidated evidence-based final report with daily **PASS/FAIL** ledger across all 3 engines, aggregated operational safety & `429`/feed-health statistics, aggregated strategy/trading metrics (`entries/exits`, `net P&L`, `MFE/MAE/R`, rejections/missed setups), open defect register (including Options Momentum quote `429` cadence), and explicit go/no-go recommendation for advancing to the **separate mandatory Broker-Side Protective Stop Loss (`SL`/`SL-M`) Integration Workstream** prior to any live-trading consideration.

Awaiting your confirmation before scheduling/starting Day 1 (`08:55 IST` pre-market readiness check).
