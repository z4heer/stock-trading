Created analyze_dec7_archive.py
Ran analyze archived Dec 7 evidence and verify checksums
Ran check exact OpenAlgo 429 endpoint breakdown · Exited with code 1
Edited analyze_dec7_archive.py
Ran extract OpenAlgo 429 endpoints and Equity errors

### SwingPilot — First Production EOD Audit Reports (`2026-12-07`)

**Session Classification:** **`SESSION 1 — PARTIAL / BASELINE ACTIVATION`** *(Does **not** count toward the 5–6 complete forward-validation sessions; active baseline began at **`2026-12-07T12:26:50+05:30`**.)*

**Evidence Integrity Confirmed:** All 30 files in [logs/eod_archive/2026-12-07/](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/manifest.json) remain unmodified (`sha256sum -c SHA256SUMS`: `30 / 30 OK`), `collect_eod.sh` was not rerun, and no engines, configs, or code files were modified.

---

### Report 1 — Options Momentum Daily Report

#### A. Operational Safety
- **Execution Mode Verification:** `PAPER` telemetry mode / OpenAlgo Analyze (`broker_snapshot.analyze_mode = true`, `LIVE` trading disabled).
- **Uptime & Handover:** Continuous run from `09:58:07.918+05:30` (`SESSION_INIT`) through `[WINDOW CLOSED] Past 13:30 entry cutoff with no open position.` and JSONL `SESSION_END` (`13:46:00.051+05:30`). Zero unexpected crashes or restarts.
- **Feed Health, WebSocket & REST `429` Behavior:**
  - *Full-day TMUX scrollback (`tmux/options.txt`, `1,168` lines, zero buffer wrap):* `167` `429 COOLDOWN` notices, `162` `FEED_STALE -> FEED_LIVE` / `FEED RESUMED` transitions, `1` `WS DESYNC` (during pre-baseline WAN outage). Note that individual console lines lack timestamps, so splitting console-line counts strictly at `12:26:50` is `NOT_CAPTURED` directly in `tmux/options.txt`.
  - *Timestamped OpenAlgo evidence (`tmux/openalgo.txt`):* Total HTTP `429` error terminations = `106` (`43` pre-`12:26:50` + `63` post-`12:26:50`). Post-`12:26:50` Fyers `429` retry warnings occurred **strictly** on `/data/depth` (`95` retry lines) and `/data/quotes` (`96` retry lines) for `BSE:SENSEX26D1084800CE`, halting completely after `13:27:10.526` once Options Momentum reached window close. Shared `60s` cooldown (`logs/rest_rate_limit_lock.json`) and passive WebSocket fallback (`[FEED PAUSED - 429 COOLDOWN]`) operated continuously without bypass.
- **Orders, Positions & Reconciliation:** Zero entries/exits attempted; engine self-reported state ([options_momentum_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/runtime_states/options_momentum_state.json)): `in_trade: false`, `stage: "IDLE"`, `entry_reconciliation_blocked: false`. Broker snapshot: `VERIFIED_FLAT` (`open_positions: []`, `open_orders: []`).
- **Pre- vs Active-Session Note:** The single `WS DESYNC` occurred pre-`12:26:50` during Round 6B WAN testing; post-`12:26:50`, no unrecovered outage or reconciliation failure occurred.

#### B. Strategy Activity & Performance
- **Active Partial Session (`>= 12:26:50 IST`) & Full Day:**
  - `DETECTED` signals: `NOT_CAPTURED` in `v3_telemetry.jsonl` (`69` full-day `SCANNING 3M` lines and `2` `OTM ROTATE` notices observed in stdout; pre- vs post-`12:26:50` stdout split `NOT_CAPTURED`).
  - `QUALIFIED` / `REJECTED` candidates & `reject_reason`: `NOT_CAPTURED` in `v3_telemetry.jsonl` (candidate filters log only to console).
  - `EXECUTED` trades: **`0`** (`v3_paper_trades_log_2026-12-07.csv`: `0` rows; `v3_telemetry`: `EXECUTED: {}`).
  - Net P&L: `₹0.00` (`0` trades).
  - `MFE` / `MAE` / `R`-multiple / missed opportunities: `NOT_CAPTURED` (`0` trades executed; JSONL schema emits `mfe_r=0.0`, `mae_r=0.0`).
  - *(No profitability or strategy edge inference is drawn from `0` trades.)*

#### C. Evidence Completeness
- **Status:** `OK` for `v3_telemetry.jsonl` (`2` records), `v3_paper_trades_log.csv` (`0` session rows, `4` historical rows), `options_momentum_state.json`, and `tmux/options.txt` (`1,168 / 2,000` lines). Candidate-level scan decisions remain structurally `NOT_CAPTURED` in JSONL.

---

### Report 2 — Equity Intraday Daily Report

#### A. Operational Safety
- **Execution Mode Verification:** `ANALYZE | OPENALGO` (`broker_snapshot.analyze_mode = true`, `LIVE` trading disabled).
- **Watchlist & Opening Range Integrity:** Watchlist `['TECHM', 'TCS', 'INFY', 'HCLTECH']`. All 4 symbols closed the day with locked Opening Ranges (`or_locked: true`, `or_bar_count: 20`: `TECHM 955.55/917.0`, `TCS 2626.0/2555.5`, `INFY 1217.7/1182.1`, `HCLTECH 1484.8/1448.0`).
- **Pre-Baseline History (`< 12:26:50 IST` — Not Counted as Active-Session Failures):**
  - Included Round 6B Phase 5 WAN disconnect/recovery tests, initial `OUTAGE_RECONCILE_FAILED: 3` (before fix), two controlled restarts (`11:12`, `11:57`), `STARTUP_RECONCILIATION_API_ERROR: 2`, `STARTUP_HISTORY_HYDRATION_DEFERRED: 1` (live startup during active `429`), `FeedServerError: SUBSCRIBE_REJECTED` (`2` lines during pre-`12:26:50` WS outage), and `OUTAGE_RECONCILED_OK: 5` (including clean post-fix startup hydration recovery at `11:58:01` and coalesced WAN recovery at `12:08:31`, `outage_sec=191.7`).
- **Active Partial Session Safety (`>= 12:26:50 IST`):**
  - Zero crashes, zero restarts, zero `429` or `FEED_DEAD` failures, zero `OUTAGE_RECONCILE_FAILED`, zero `/data/history` `429` errors in OpenAlgo.
  - Clean `13:15` handover: `SESSION_HANDOVER_1315_NO_POSITION` at `13:15:00.596914+05:30`.
  - Self-reported state ([equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/runtime_states/equity_sweep_state.json)): `phase: "SESSION_HANDOVER"`, `active_position: null`, `pending_limit: null`, `entry_blocked_unreconciled: false`, `reconcile_required_after_outage: false`, `startup_history_pending: false`.
  - Verified broker snapshot: `VERIFIED_FLAT` (`open_positions: []`, `open_orders: []`).

#### B. Strategy Activity & Performance
- **Active Partial Session (`12:26:50 – 13:15:00 IST`, `11` JSONL events):**
  - `DETECTED` sweeps: **`1`** `SWEEP_ARMED` (`12:33:00` `TCS` `LONG` @ `FSL_1157 2643.5`).
  - `QUALIFIED` / `REJECTED` / Expired / Invalidated setups: **`9`** total:
    - `1` `RECLAIM_WINDOW_EXPIRED` (`12:30:00` `TCS` `LONG` — prior `12:18:00` `EQL_1145` sweep expired with `reject_reason: VOLUME_BELOW_1X_SMA20`)
    - `1` `PRE_TRADE_GATE_REJECTED` (`12:39:01` `TCS` `LONG` — `reject_reason: INVALID_OR_MISSING_DEPTH`)
    - `7` `MSS_INVALIDATED` (`12:42:00` `TECHM EQH_1227`; `12:51:01` `TCS EQH_1200`, `TCS EQH_1236`, `INFY EQH_1003`, `INFY ORH`, `INFY EQH_1209`, `HCLTECH EQH_1236`)
  - `EXECUTED` trades: **`0`** (`equity_paper_trades_log_2026-12-07.csv`: `0` rows).
- **Pre-Baseline Full-Day History (`< 12:26:50 IST`, `42` JSONL events):** `12` `SWEEP_ARMED`, `6` `RECLAIM_WINDOW_EXPIRED` (`VOLUME_BELOW_1X_SMA20`), `2` `PRE_TRADE_GATE_REJECTED` (`INDEX_RS_REJECT`, `RECONCILIATION_REQUIRED`), `7` `MSS_INVALIDATED`, `0` `EXECUTED` trades.
- **P&L / MFE / MAE / R-Multiple / Missed-Setup Counterfactuals:** Net P&L `₹0.00` (`0` trades); MFE/MAE/R-multiple `NOT_CAPTURED` (`0` trades); counterfactual missed-opportunity P&L `NOT_CAPTURED`.

#### C. Evidence Completeness
- **Status:** `OK` (`53 / 53` JSONL session records, `equity_paper_trades_log.csv` `0` session rows / `21` historical rows, `equity_sweep_state.json`, `tmux/equity.txt` `179 / 2,000` lines).

---

### Report 3 — LIQ_VWAP Daily Report

#### A. Operational Safety
- **Execution Mode Verification:** Internal `PAPER` simulator (`--auto`), `--live` execution confirmed disabled (`0` broker orders placed).
- **Uptime & Handover:** Ran continuously from `09:58:11.137+05:30` (`PRE_MARKET_SET`) through `[EOD] Reached 15:15 IST square-off. Exiting.` (`15:15:00.646006+05:30`, JSONL `DAILY_HALT reason=SESSION_END`). Zero crashes or restarts.
- **Pre-Baseline History (`< 12:26:50 IST`):**
  - `15` `FEED STALE`, `2` `FEED DEAD`, `2` `WS DESYNC` / `WS RECONNECT`, and `3` `429 COOLDOWN` notices occurred strictly during Round 6B WAN disconnection tests and resolved cleanly.
  - Pre-baseline stale Dec 2 state fixture was archived separately at `12:18 IST` (`logs/archive/liquidity_vwap_state.stale_2026-12-02_archived_2026-12-07.json`).
- **Active Partial Session Safety (`>= 12:26:50 IST`):**
  - Zero `FEED STALE` / `FEED DEAD` / `WS DESYNC` / `429` errors observed on `algo_sess0:2`.
  - Self-reported state ([liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/runtime_states/liquidity_vwap_state.json)): `state: "DAILY_HALT"`, `daily_halt_reason: "SESSION_END"`, `active_position: null`, `recovered_positions: []`, `trade_counter: 0`, `daily_realized_pnl: 0.0`.
  - Verified broker snapshot: `VERIFIED_FLAT` (and `0` paper trades executed).

#### B. Strategy Activity & Performance
- **Active Partial Session (`>= 12:26:50 IST`, `7` JSONL events in `liquidity_vwap_telemetry_2026-12-07.jsonl`):**
  - Levels pruned: `2` `MSS_LEVELS_PRUNED` (`13:45:00` BEARISH `FSL_1249`; `14:08:00` BULLISH `FSH_1322`).
  - `DETECTED` sweeps: **`2`** `SWEEP_DETECTED` (`13:45:00` `PE` `FSH_1026 @ 83925.31`, extreme `83943.27`; `13:52:00` `PE` `FSH_1322 @ 83959.16`, extreme `83982.65`).
  - `QUALIFIED` / `REJECTED` / Expired setups: **`2`**:
    - `1` `SWEEP_EXPIRED` (`13:51:00` `FSH_1026`, `bars=5`, `reject_reason: RECLAIM_TIMEOUT`)
    - `1` `ABORT_OPTION_VWAP` (`14:09:00` `SENSEX10DEC2683400PE`, `opt_close=261.3` vs `opt_vwap=314.35`, `reject_reason: ABORT_OPTION_VWAP`)
  - `EXECUTED` trades: **`0`**.
  - Net P&L: `₹0.00` (`0` paper trades); MFE/MAE/R-multiple/missed P&L: `NOT_CAPTURED`.
- **Auxiliary Telemetry Isolation:** `logs/forward_test_telemetry.jsonl` had **`0`** records for `2026-12-07` and remains cleanly isolated under `telemetry/auxiliary/`.

#### C. Evidence Completeness
- **Status:** `OK` (`8 / 8` JSONL session records, `liquidity_vwap_state.json`, `tmux/liq_vwap.txt` `79 / 2,000` lines). Note LIQ_VWAP writes no dedicated CSV trade log (verified architectural design; state + JSONL telemetry are complete).

---

### Report 4 — Consolidated SwingPilot System Audit (`2026-12-07`)

1. **Executive Summary:** All three engines operated strictly within approved `ANALYZE`/`PAPER` safeguards across the partial activation window (`12:26:50–15:15:00 IST`), executed `0` trades (`₹0.00` P&L), handed over cleanly on schedule, and closed `VERIFIED_FLAT`. Pre-`12:26:50` activity reflects Round 6B WAN/startup verification history and is kept distinct from active-session metrics.
2. **System-Wide Execution-Mode Verification:** `OpenAlgo analyze_mode = true`, Equity `ANALYZE | OPENALGO`, Options `PAPER`, LIQ_VWAP `PAPER` simulator. Zero LIVE orders enabled or placed.
3. **Engine-Wise Operational Safety Results (`>= 12:26:50 IST`):**
   - Options Momentum: Clean execution lifecycle & `13:30`/`13:46` handover; experienced expected periodic upstream Fyers quote/depth `429` handling via `60s` cooldown + passive WS fallback.
   - Equity Intraday: Zero errors post-`12:26:50`; valid locked OR across all 4 watchlist symbols; clean `13:15` handover.
   - LIQ_VWAP: Zero errors post-`12:26:50`; clean `15:15` handover.
4. **Broker Positions & Open Orders (`broker_snapshot.json` at `15:21:54 IST`):**
   - Verified directly via OpenAlgo (`analyzerstatus`, `positionbook`, `orderbook`): `broker_status = VERIFIED_FLAT`, `open_positions = []`, `open_orders = []`, `total_orders_count = 40` (unchanged from `12:26:50` baseline count = `40` -> **`0` broker orders placed**).
   - Engine-reported runtime states match broker flatness across all three engines.
5. **HTTP `429` & Cooldown Summary:**
   - OpenAlgo `429` error terminations: `106` total (`43` pre-`12:26:50`, `63` post-`12:26:50`).
   - Post-`12:26:50` retry endpoints: `/data/depth` (`95` warnings), `/data/quotes` (`96` warnings), `/data/history` (`0`), ending cleanly at `13:27:10.526`.
   - Shared `60s` cooldown (`logs/rest_rate_limit_lock.json`) and passive WebSocket fallback prevented unthrottled REST bursts; cooldown was inactive (`13:46:55 IST` expiry) well before EOD collection.
6. **Feed Health & Recovery Summary:**
   - Pre-`12:26:50`: Controlled Round 6B WAN disconnect & startup-429 hydration tests succeeded cleanly across all three engines.
   - Post-`12:26:50`: Equity and LIQ_VWAP had zero feed interruptions; Options Momentum cycled cleanly through Fyers REST quote `429` -> passive WS fallback -> `FEED_LIVE` recovery (`162` cycles full-day).
7. **Reconciliation Summary:** Engine disk states (`equity_sweep_state.json`, `options_momentum_state.json`, `liquidity_vwap_state.json`) match `broker_snapshot.json` (`VERIFIED_FLAT`) with zero contradictions, zero pending limits, zero uncertain exits, and zero orphan positions.
8. **Trade & Strategy-Performance Summary (Distinct Lifecycle Buckets):**

| Engine | Period | `DETECTED` | `QUALIFIED_OR_REJECTED` | `EXECUTED` | Net P&L | MFE / MAE / R |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Options Momentum** | Active `>=12:26:50` | `NOT_CAPTURED` | `NOT_CAPTURED` | `0` | `₹0.00` | `NOT_CAPTURED` |
| **Equity Intraday** | Active `>=12:26:50` | `1` (`SWEEP_ARMED`) | `9` (`1` expired, `1` gate reject, `7` MSS) | `0` | `₹0.00` | `NOT_CAPTURED` |
| **LIQ_VWAP** | Active `>=12:26:50` | `2` (`SWEEP_DETECTED`) | `2` (`1` expired, `1` Option VWAP abort) | `0` | `₹0.00` | `NOT_CAPTURED` |

*(No profitability or strategy-edge conclusion is drawn from a zero-trade partial session.)*

9. **Errors, Warnings & Unresolved Defects:**
   - **Pre-existing non-blocking observation:** Options Momentum periodic Fyers `/data/quotes` & `/data/depth` `429` rate limits on `BSE:SENSEX26D1084800CE` (`106` OpenAlgo 429 error terminations total; handled cleanly by shared 60s cooldown + WS fallback).
   - **Telemetry limitation:** Options Momentum pre-entry candidate filter checks are stdout-only (`NOT_CAPTURED` in JSONL).
   - **OpenAlgo WS EOD noise (`14:46–14:47 IST`):** Transient OpenAlgo Fyers HSM reconnect + `order_adapter` ping/pong timeout after Equities/Options had closed; recovered automatically while LIQ_VWAP stayed unaffected.
10. **Evidence-Quality Assessment:** `manifest.json` **`completeness = COMPLETE`** (`0` collector warnings; `30 / 30` files hashed and verified via `SHA256SUMS`; all 4 TMUX scrollbacks `< 2,000` line cap; zero invalid JSON/CSV timestamps; auxiliary `forward_test_telemetry.jsonl` isolated cleanly at `0` records).
11. **Session Classification & Audit Assessment (For Independent Review):**
    - **Classification:** **`SESSION 1 — PARTIAL / BASELINE ACTIVATION`** *(Does **not** count toward the 5–6 complete sessions.)*
    - **Safety Assessment:** All post-`12:26:50` safety invariants and EOD flatness checks verified cleanly (`broker_status = VERIFIED_FLAT`, `analyze_mode = true`, `0` unintended/LIVE orders, clean scheduled handovers across all 3 engines).
    - **Strategy Assessment:** `0` trades executed (`3` detected active-session setups filtered cleanly by volume, depth, reclaim-timeout, and option-VWAP rules); non-evaluable for profitability.
    - **Evidence Quality:** **`COMPLETE`** (`30 / 30` files SHA256-verified).
12. **Validation Session Count Ledger (`5–6` Session Target):**
    - `2026-12-07`: **`0 / 5–6` counted** (`SESSION 1 — PARTIAL / BASELINE ACTIVATION`, excluded from target).
    - Next eligible market open (after full `08:55–09:14 IST` pre-market readiness checks): **Session 1 of 5–6**.
13. **Recommended Next Actions:**
    1. Review and formally accept this `2026-12-07` partial-session audit and evidence archive.
    2. Do not modify strategy/risk/cooldown settings before tomorrow's session (`08:55 IST` fresh pre-market readiness check for **Full Session 1 of 5–6**).
    3. Keep Broker-Side Protective SL integration tracked as the separate mandatory post-forward-validation workstream prior to any live-trading consideration.

---

Reports submitted for your independent review prior to updating the forward-testing status or launching Full Session 1.
