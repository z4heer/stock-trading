Ran inspect active_options_config and producer references
Analyzed screener.py:L1-160
Analyzed screener.py:L450-623
Analyzed engine.py:L890-1010
Ran search CE/PE and candidate strike handling
Analyzed screener.py:L310-450
Analyzed engine.py:L1011-1140
Analyzed engine.py:L135-235
Analyzed engine.py:L1480-1570
Ran inspect 2026-12-08 LiqVWAP and Equity telemetry
Analyzed engine.py:L1141-1265
Analyzed screener.py:L155-175
Ran check midday reassessment, equity regime, and v3 telemetry
Analyzed screener.py:L540-605
Analyzed engine.py:L1330-1430
Analyzed engine.py:L1350-1480
Analyzed screener.py:L445-488
Analyzed screener.py:L489-539
Analyzed screener.py:L176-310
Analyzed engine.py:L265-335

Strictly read-only audit complete on branch `dev` (`f236d35`). No files, configs, processes, or running background tasks were modified.

---

### A. `logs/active_options_config.json` Snapshot & Timestamp

- **File:** [active_options_config.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/active_options_config.json)
- **Stat (`ls -la --full-time`):** `-rw-r--r-- 1 zahsay zahsay 385 2026-12-08 09:32:40.284253785 +0530`
- **Sibling Launch Snapshot:** [daily_targets.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/daily_targets.json) (`2026-12-08 09:32:40.304253779 +0530`, written 20 ms later by `morning_launch.py`)
- **Full Contents of `logs/active_options_config.json`:**
```json
{
  "date": "2026-12-08",
  "generated_at": "2026-12-08 09:32:40",
  "index": "SENSEX",
  "underlying": "SENSEX",
  "exchange": "BFO",
  "lot_size": 20,
  "qty": 20,
  "expiry": "10-DEC-26",
  "dte": 2,
  "direction": "PE",
  "spot": 84562.07,
  "candidate_strikes": [
    "SENSEX10DEC2684100PE",
    "SENSEX10DEC2684000PE",
    "SENSEX10DEC2683900PE",
    "SENSEX10DEC2683800PE"
  ]
}
```
- **No separate stdout morning-launch log is stored in `logs/`**, but the morning launch output is preserved via the `09:32:40` `daily_targets.json` (`equity.regime = "SIDEWAYS"`, `equity.avg_move_pct = -0.066`, `options.direction = "PE"`) and the `09:32:47.727066+05:30` `SESSION_INIT` record in [v3_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/v3_telemetry.jsonl).

---

### B. Exact Strike-Selection & Consumer Logic (`file:line` Citations)

#### 1. Why Only `PE` Was Selected at `09:32:40 IST` (Producer Trace)
1. **Equity Screener Computes Morning Sensex-30 Breadth:**
   - [screener.py:501-513](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L501-L513): Computes `index_pct_change = sum(pct_moves) / len(pct_moves)` across Sensex-30 constituents; when `|index_pct_change| < 0.30%` (`MARKET_TREND_THRESHOLD_PCT`, line `454`), `regime` is classified as `"SIDEWAYS"`. Today (`daily_targets.json`), at `09:32:40 IST`, breadth averaged **`-0.066%`** (`SIDEWAYS`).
2. **`morning_launch.py` Maps Tiny Negative Breadth Strictly to `"PE"`:**
   - [morning_launch.py:201-218](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/morning_launch.py#L201-L218): When `--direction` is not passed on CLI (`opt_dir = None`):
     - `"BULLISH"` -> `"CE"` (`lines 205-206`)
     - `"BEARISH"` -> `"PE"` (`lines 207-208`)
     - `"SIDEWAYS"` (`else` branch, `lines 209-210`) -> **`opt_dir = "CE" if equity_res.get("avg_move_pct", 0.0) >= 0 else "PE"`**
   - Because `avg_move_pct` was `-0.066` (`< 0`), `morning_launch.py:212-218` called `screen_strikes(..., opt_type="PE", auto=True)`. *(Note: even standalone `screener.py:386-389` / `:587` defaults to `"PE"` if called directly with `AUTO` under `SIDEWAYS`.)*
3. **`options_momentum/screener.py` Queries & Saves One Side Only:**
   - [screener.py:209-216](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L209-L216) & [screener.py:270-277](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L270-L277): `_get_expiry_strikes` filters SQLite `symtoken` strictly by `instrumenttype = opt_in` (`"PE"`) and `strike <= spot - 100`, building up to 12 OTM puts below `84562.07`.
   - [screener.py:554-556](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L554-L556) & [screener.py:579](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L579): Picks the first 4 valid `"SWEET SPOT"` strikes (`84100PE`..`83800PE`) and atomically writes `logs/active_options_config.json` via `_save_active_options_config` (`lines 23-50`).

#### 2. Options Momentum V4.0 Consumer Architecture (Single-Direction Lock)
- **Single-list load & subscription:** [engine.py:896-927](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L896-L927) (`load_active_options_config`), [engine.py:953-978](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L953-L978), and [engine.py:1027-1030](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1027-L1030): Subscribes via `broker.subscribe_batch(strikes, exchange)` to that single 4-strike list only (`PE` today). It does **not** subscribe to or evaluate dual-sided (`CE` + `PE`) ladders concurrently.
- **Strike rotation stays on the same side:** [engine.py:1323-1371](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1323-L1371) (`OTM ROTATE UP` / `OTM ROTATE DOWN`) only steps `active_idx` forward/backward within the loaded `strikes` array (`PE`-only).
- **Optional Midday CE↔PE Reassessment is disabled by default:** [config.py:117-118](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L117-L118) sets `OPTIONS_ENABLE_MIDDAY_REASSESSMENT=False`; [engine.py:265-307](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L265-L307) and `:1373-1411` never trigger when disabled. `logs/v3_telemetry.jsonl` at `09:32:47` confirms `"midday_reassessment_enabled": false`.

#### 3. Brief Check of `LiqVWAP` & `Equity` Directional Handling
- **`LiqVWAP` (`engines/liquidity_vwap`):** Dynamically two-sided per sweep+reclaim.
  - [engine.py:1379-1393](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1379-L1393) & `:1500-1505`: Reclaims of high levels (`PDH`/`FSH`, `sweep.level.is_high == True`) trigger `option_type="PE"`, whereas reclaims of low levels (`PDL`/`FSL`) trigger `option_type="CE"`; `_enter_trade` (`lines 1544-1553`) then dynamically selects `CE` or `PE` strikes near ATM via `symtoken` (`lines 181-235`).
  - **Today's telemetry (`logs/liquidity_vwap_telemetry.jsonl`):** Recorded `PDH=84505.04`, `PDL=83694.59`, one `PDH` sweep (`direction: "PE"`, `09:32:00` bar, `sweep_extreme: 84562.47`) that expired at `09:37:00` on `MAX_SWEEP_EXCEEDED` (`overshoot: 130.89 > max_sweep: 130.0` as SENSEX broke strongly higher), and **zero** `PDL`/`FSL` low sweep+reclaim events (`CE`).
- **`Equity` (`engines/equity_intraday`):** Explicitly regime-agnostic (`direction="BOTH"` in [screener.py:513, 564](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L513)). Today's [equity_sweep_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl) and [market_regime_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/market_regime_state.json) show both `SHORT` `MSS_INVALIDATED` events on upward breakouts (`BAJFINANCE`, `TECHM`, `TITAN`) and `LONG` `SWEEP_ARMED` triggers (`BAJFINANCE` `FSL_1045`, `FSL_1209`, `FSL_1012`).

---

### C. Runtime Behavior Assessment

- **Expected Design Behavior Given Morning Inputs:** Yes. Every component executed strictly as coded:
  1. Sensex-30 breadth at `09:32:40 IST` was slightly negative (`avg_move_pct = -0.066%`, `SIDEWAYS`), so `morning_launch.py:210` deterministically chose `"PE"`.
  2. `screener.py` persisted the 4 `PE` strikes (`84100PE`–`83800PE`) to `logs/active_options_config.json`.
  3. `Options Momentum V4.0` is structurally single-direction per session (unless `OPTIONS_ENABLE_MIDDAY_REASSESSMENT=True` is explicitly enabled), so it remained locked on those 4 `PE` strikes while SENSEX rallied upward and `SENSEX10DEC2685200CE` moved without a `CE` subscription.
- **Post-Validation Bias-Selection Note (Observation Only):** Deciding the entire day's `CE`/`PE` side from the sign of `avg_move_pct` inside the `SIDEWAYS` (`±0.30%`) noise band (a `-0.066%` morning print at `09:32`), combined with `OPTIONS_ENABLE_MIDDAY_REASSESSMENT=False`, is a clear structural/bias limitation worth reviewing after the `5–6` forward-validation sessions complete. *(No live patches or config changes proposed/made.)*

Ran check EOD handovers, processes, and 429 lock · Exited with code 1
Ran check EOD handovers, processes, and 429 lock · Exited with code 1
Ran check EOD handovers, processes, and 429 lock
Ran run collect_eod.sh once for 2026-12-08
Ran verify Dec 8, Dec 7, and baseline SHA256s
Analyzed manifest.json:L1-31
Analyzed broker_snapshot.json:L1-81
Analyzed EOD_AI_REPORT_GENERATION_PROMPT.md:L1-55
Ran list archived Dec 8 evidence files and sections · Exited with code 1
Analyzed eod_raw.txt:L1-438
Ran list archived Dec 8 files and line counts · Exited with code 1
Analyzed eod_raw.txt:L1-438
Analyzed options.txt:L1-83
Analyzed equity.txt:L1-34
Analyzed liq_vwap.txt:L1-34
Analyzed openalgo.txt:L1-460
Ran inspect quote validation and openalgo 429 lines
Analyzed engine.py:L470-555
Analyzed engine.py:L1995-2130
Ran verify exact event and log line counts

Completed the controlled EOD collection and four-report audit for **2026-12-08 (`SESSION 1 — FULL FORWARD-VALIDATION CANDIDATE`)**. No engines or OpenAlgo sessions were restarted or modified, and no code/config changes were made.

### EOD Collection & Integrity Summary
- **Archive Directory:** `logs/eod_archive/2026-12-08/` ([manifest.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-08/manifest.json), [eod_raw.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-08/eod_raw.txt))
- **Completeness:** `COMPLETE` (`warnings: []`, `0` missing/invalid sources, `30/30` archived files `SHA256` `OK`)
- **Prior Baseline & Archive Integrity:** Round 6B baseline ([SHA256SUMS.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/backups/baseline_2026-12-07_round6b/SHA256SUMS.txt)) `3/3 OK`; Dec 7 archive ([SHA256SUMS](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07/SHA256SUMS)) `30/30 OK`
- **Broker Snapshot ([broker_snapshot.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-08/broker_snapshot.json)):** `VERIFIED_FLAT` at `2026-12-08T15:21:28.837268+05:30` (`analyze_mode: true`, `open_positions: []`, `open_orders: []`, `total_orders_count: 0`, `skipped_endpoints: []`, `errors: []`, `rate_limit_lock_before.active: false`)
- **TMUX Captures (`history_limit=2000`):** `options` `OK` (`83` lines, `history_size=49`), `equity` `OK` (`34` lines, `history_size=0`), `liq_vwap` `OK` (`34` lines, `history_size=0`; `\r` overwrites intermediate ticker updates), `openalgo` `OK` (`460` lines, `history_size=438`)
- **Session Operational Note:** `algo_sess0` launched at `09:32:45 IST` (17m after market open, with historical candle backfill covering `09:15+ IST`).

---

## Report 1 — Options Momentum Daily Report (`2026-12-08`)

### Operational Safety
- **Uptime & Shutdown Distinction:** Started at `09:32:47 IST` (`SESSION_INIT`, `149` 3m candles hydrated in `0.17s`), stopped cleanly after hitting the **`13:30 IST` entry cutoff** (`[WINDOW CLOSED] Past 13:30 entry cutoff with no open position.` in TMUX line 82; `SESSION_END` emitted at `2026-12-08T13:30:01.522531+05:30`, followed immediately by OpenAlgo WS unsubscribe of all 4 strikes at `13:30:01.566–13:30:01.568 IST`). No crash or restart.
- **Execution Mode:** `PAPER` (`mode: "PAPER"` in `v3_telemetry_2026-12-08.jsonl`, OpenAlgo `analyze_mode: true`). Zero `LIVE` orders.
- **Feed Health & WS Status:** Subscribed to `['SENSEX10DEC2684100PE', 'SENSEX10DEC2684000PE', 'SENSEX10DEC2683900PE', 'SENSEX10DEC2683800PE']` (`SENSEX`, `BFO`, `Qty: 20`, `midday_reassessment_enabled: false`).
  - **Bid/Ask Depth Availability Issue:** Every scanned 3m bar (`65` `[SCANNING 3M]` lines + `2` `[SKIP CONFLUENCE]` lines = `67` occurrences in [options.txt](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-08/tmux/options.txt)) reported **`Spr:NO_DEPTH`** / **`Spread/Depth invalid (NO_DEPTH)`**.
- **HTTP `429` & Cooldown Monitoring:** Zero `429` events emitted inside Options runtime. Upstream OpenAlgo logged `5` pre-launch `429` retries on `/data/depth` (`BSE:SENSEX26D1084000PE` / `83500PE`) during morning screening (`09:30:21`, `09:30:23`, `09:30:49`, `09:30:51`, `09:32:38`, each `Retrying in 1.00s`). Engine cross-process `rest_rate_limit_lock.json` remained inactive (`2026-12-07T13:45:55` timestamp).
- **Reconciliation & EOD Flatness:** [options_momentum_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-08/runtime_states/options_momentum_state.json) shows `stage: "IDLE"`, `in_trade: false`, `entry_reconciliation_blocked: false`. Broker snapshot `VERIFIED_FLAT`.

### Strategy Metrics & Event Reconciliation
- **Total Session JSONL Events (`v3_telemetry_2026-12-08.jsonl`):** **`2`** (`LIFECYCLE_OTHER = 2`: `SESSION_INIT = 1`, `SESSION_END = 1`; `DETECTED = 0`, `QUALIFIED_OR_REJECTED = 0`, `EXECUTED = 0`, `SAFETY_AND_RECOVERY = 0`).
- **CSV Trades (`v3_paper_trades_log_2026-12-08.csv`):** **`0`** rows.
- **Console Candidate Activity (`tmux/options.txt`):** `65` `[SCANNING 3M | SENSEX10DEC2684100PE]` bars; `2` console-only rejections (`Ext +8.4% > +8%` + `NO_DEPTH`, `Bearish/Doji C:185.90 <= O:190.85 | Vol 0.90x < 0.95x` + `NO_DEPTH`). Locked single-direction `PE` from morning `SIDEWAYS` (`-0.066%`) breadth while SENSEX rallied.
- **Structured Metrics:** `DETECTED`: `NOT_CAPTURED` (console-only), `QUALIFIED_OR_REJECTED`: `NOT_CAPTURED` in JSONL (`2` console skips), `EXECUTED`: **`0`**, Gross/Net P&L: `₹0.00`, `MFE/MAE`: `NOT_CAPTURED`, `R`-multiple: `NOT_CAPTURED`.
- **Telemetry Backlog Note:** Candidate-level JSONL detection/qualification/rejection/reason emission remains a documented future telemetry-only enhancement.

---

## Report 2 — Equity Intraday Daily Report (`2026-12-08`)

### Operational Safety
- **Uptime & Handover:** Started `09:32:48 IST`, subscribed `5` instruments (`SENSEX` + `['TECHM', 'TITAN', 'HDFCBANK', 'BAJFINANCE']`), exited cleanly via `SESSION_HANDOVER_1315_NO_POSITION` at `13:15:57.991774+05:30` (OpenAlgo unsubscribed all 4 stocks at `13:15:58.13–13:15:58.16 IST`).
- **Execution Mode:** `ANALYZE | OPENALGO` (`equity_sweep_telemetry_2026-12-08.jsonl` `mode: "ANALYZE"`), OpenAlgo `analyze_mode: true`. Zero `LIVE` orders.
- **Startup Hydration & Opening Range (`or_levels`):** All 4 symbols completed Opening Range locking with **`or_bar_count: 20`**, **`or_locked: true`** (`TECHM` `954.0/923.8`, `TITAN` `4788.4/4661.2`, `HDFCBANK` `876.95/867.05`, `BAJFINANCE` `1105.9/1072.2`), `startup_history_pending: false`.
- **Feed Health, Outage Recovery & HTTP `429`:**
  - Startup `BAJFINANCE` `FEED_LIVE -> FEED_STALE (empty_or_non_dict_quote)` recovered to `FEED_LIVE @ ₹1090.50` (`OUTAGE_RECONCILED_OK` at `09:32:51`).
  - **Midday Outage (`11:24:27`–`12:03:07 IST`, ~`38m 40s`):** When OpenAlgo's Fyers HSM WebSocket lost connection at `11:24:27` and reconnected at `12:03:07`, `equity` detected `FEED_STALE` (`stale_exchange_ts(2320.7s)` on `SENSEX` & `TECHM`), blocked stale updates, recovered `FEED_RECOVERING -> FEED_LIVE` (`SENSEX @ ₹84927.21`, `TECHM @ ₹952.10`), and emitted single coalesced `OUTAGE_RECONCILED_OK` at `12:03:07.729570+05:30`.
  - Zero `429` cooldown triggers in Equity telemetry.
- **Reconciliation & EOD Flatness:** [equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-08/runtime_states/equity_sweep_state.json) confirms `phase: "SESSION_HANDOVER"`, `active_position: null`, `pending_limit: null`, `entry_blocked_unreconciled: false`. Broker snapshot `VERIFIED_FLAT`.

### Strategy Metrics & 100% Event Reconciliation
- **Total Session JSONL Events (`equity_sweep_telemetry_2026-12-08.jsonl`):** **`18`** (`invalid_json=0`, `invalid_ts=0`):
  - **`DETECTED` (`3`):** `SWEEP_ARMED = 3` (`BAJFINANCE` `LONG`: `12:03:07` `FSL_1045 @ 1100.5`, `12:21:00` `FSL_1209 @ 1095.5`, `12:39:00` `FSL_1012 @ 1094.5`)
  - **`QUALIFIED_OR_REJECTED` (`11`):**
    - `MSS_INVALIDATED = 8`: `BAJFINANCE` `SHORT` (`PDH` `close_gt_0.60pct(0.62%)`, `ORH` `2_consec_closes_above_ORH`), `TECHM` `SHORT` (`EQH_0942`, `ORH`, `EQH_1100`), `TITAN` `SHORT` (`ORH`, `EQH_1109`), `HDFCBANK` `LONG` (`EQL_1057` `2_consec_closes_below_EQL_1057`)
    - `RECLAIM_WINDOW_EXPIRED = 3`: `BAJFINANCE` `LONG` (`12:15:01`, `12:33:00`, `12:51:00`, all `reject_reason: "VOLUME_BELOW_1X_SMA20"`)
  - **`EXECUTED` (`0`):** `0` entries/exits (`equity_paper_trades_log_2026-12-08.csv`: `0` rows)
  - **`SAFETY_AND_RECOVERY` (`2`):** `OUTAGE_RECONCILED_OK = 2` (`09:32:51`, `12:03:07`)
  - **`LIFECYCLE_OTHER` (`2`):** `PRE_MARKET_INITIALIZED = 1` (`09:32:48`), `SESSION_HANDOVER_1315_NO_POSITION = 1` (`13:15:57`)
  - **Check:** `3 + 11 + 0 + 2 + 2 = 18` (**100% reconciled**).
- **Performance:** Executed Trades: **`0`**, Net P&L: `₹0.00`, `MFE/MAE`: `NOT_CAPTURED`, `R`-multiple: `NOT_CAPTURED`.

---

## Report 3 — `LIQ_VWAP` Daily Report (`2026-12-08`)

### Operational Safety
- **Uptime & Handover:** Started `09:32:50 IST` (`[PAPER | OPENALGO]`, `SENSEX 10DEC26 (2 DTE)`, `1 Lot = 20`, hydrated `17` 1m bars, `PDH: 84505.04 | PDL: 83694.59`). Reached `15:15 IST` hard square-off cleanly (`[EOD] Reached 15:15 IST square-off. Exiting.` -> `DAILY_HALT` `reason: "SESSION_END"` at `15:15:00.933820+05:30`; OpenAlgo unsubscribed `SENSEX10DEC2684300PE` and `BSE_INDEX:SENSEX` at `15:15:00.96`).
- **Execution Mode:** Internal `PAPER` simulator (`mode: "PAPER"`, `orderid: "PAPER_1796717166"`; `--live` disabled; OpenAlgo `total_orders_count: 0`).
- **Feed Health, Quote Warnings & Spot Outage (`CRITICAL FINDING`):**
  - OpenAlgo logged `2` `429` retries at `13:36:02` and `13:36:04` (`BSE:SENSEX26D1084900PE` / `84200PE` `/data/depth`, `Retrying in 1.00s`) right after `T01` entry.
  - Across **`13:36:00`–`14:27:00 IST` (`52` minutes)** while `T01` (`SENSEX10DEC2684300PE`) was open, `liquidity_vwap` emitted **`47` `QUOTE_WARN` events**:
    - **`45` `future_timestamp(-24.0s to -78.0s, mostly -59s/-60s)`**: `_manage_open_position` passed `eff_ts = candle.timestamp` (1m bar-open timestamp) to `fetch_live_ltp(..., now_dt=eff_ts)` where the WS quote arrived at bar-close (~`60s` later), causing `_validate_live_quote` to reject the bar-close quote check and return early before checking stops on those 1m bar closes.
    - **`2` `stale_timestamp`**: `13:47:06.033677` (`stale_timestamp(392.0s)`) and `14:20:43.571740` (`stale_timestamp(139.6s)`), coinciding with OpenAlgo WS disconnects (`13:40:15`, `13:47:14`, `14:20:55`).
  - At `14:28:42.423857`, emitted `INDEX_PROTECTION_UNAVAILABLE` (preceding `14:28:46` OpenAlgo `ping/pong timed out` / DNS retry error on `api-t1.fyers.in`).
  - Tick-level SL monitoring closed `T01` cleanly at `14:28:48.689911+05:30` (`FULL_STOP_LOSS` at `210.55` vs `SL 211.24`).
- **Structural Maintenance & EOD Flatness:** `MSS_LEVELS_PRUNED = 2` (`13:30:00` `BEARISH` break `FSL_1209`, `13:33:00` `BEARISH` break `FSL_1309`). [liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-08/runtime_states/liquidity_vwap_state.json) confirms `state: "DAILY_HALT"`, `active_position: null`, `recovered_positions: []`, `daily_realized_pnl: -1044.0`, `daily_full_sls: 1`.

### Strategy Metrics & 100% Event Reconciliation
- **Total Primary JSONL Events (`liquidity_vwap_telemetry_2026-12-08.jsonl`):** **`59`** (`invalid_json=0`, `invalid_ts=0`):
  - **`DETECTED` (`3`):** `SWEEP_DETECTED = 3` (`09:32:00` `PDH` `84505.04` `PE`; `13:30:00` `FSH_1001` `84708.95` `PE`; `14:29:00` `FSH_0952` `84701.8` `PE`)
  - **`QUALIFIED_OR_REJECTED` (`2`):** `SWEEP_EXPIRED = 2` (`09:37:00` `PDH` `MAX_SWEEP_EXCEEDED` `overshoot=130.89 > 130.0`; `14:35:00` `FSH_0952` `RECLAIM_TIMEOUT` `5` bars)
  - **`EXECUTED` (`2`):** `ENTRY_FILLED = 1`, `POSITION_CLOSED = 1`
    - **Trade `T01`:** `SENSEX10DEC2684300PE` (`PE`, `Qty: 20`, `FRESH_SWING_HIGH`) — Entry `260.0` at `13:35:00` (`SL: 211.24`, `Target: 406.28`) -> Exit `210.55` at `14:28:48.69` (`FULL_STOP_LOSS`) | Gross P&L: **`-₹989.00`** | Charges: `₹55.00` | Net P&L: **`-₹1,044.00`** | `MFE`: **`+0.132R`** | `MAE`: **`-1.014R`** | Realized `R`: `NOT_CAPTURED` directly in record (implied `-1.07R` net / `-1.014R` gross from `-989 / (48.76*20)`)
  - **`SAFETY_AND_RECOVERY` (`1`):** `DAILY_HALT = 1` (`15:15:00` `SESSION_END`)
  - **`STRUCTURAL_MAINTENANCE` (`2`):** `MSS_LEVELS_PRUNED = 2` (`13:30:00`, `13:33:00` — kept separate from detections/rejections)
  - **`FEED_AND_LIFECYCLE` (`49`):** `PRE_MARKET_SET = 1`, `QUOTE_WARN = 47`, `INDEX_PROTECTION_UNAVAILABLE = 1`
  - **Check:** `3 + 2 + 2 + 1 + 2 + 49 = 59` (**100% reconciled**).
- **Auxiliary Isolation (`forward_test_telemetry_2026-12-08.jsonl`):** **`0`** session records (strictly isolated).

---

## Report 4 — Consolidated System Daily Report & Verdict (`2026-12-08`)

1. **Executive Summary:** Full market-day Paper/Analyze run (`09:32:45`–`15:15:00 IST`) completed with `COMPLETE` EOD evidence (`30/30` files hashed), `VERIFIED_FLAT` OpenAlgo books, zero `LIVE` orders, clean Equity outage recovery across a `38m 40s` midday Fyers HSM disconnect (`11:24`–`12:03`), and `1` paper stop-loss trade in `LIQ_VWAP` (`-₹1,044.00`). Three notable operational/telemetry defects were observed cleanly for review (Options `NO_DEPTH` + single-side `PE` lock, `38m 40s` WS outage, and `LIQ_VWAP` `45` `future_timestamp` `QUOTE_WARN` suppressions).
2. **System-Wide Execution Mode:** OpenAlgo `analyze_mode: true`, Equity `ANALYZE`, Options `PAPER`, `LIQ_VWAP` `PAPER`, `orderbook.total_orders_count: 0`, zero `LIVE` orders.
3. **Engine-Wise Operational Safety Matrix (`2026-12-08` Session):**

| Engine | Mode | Total JSONL | Lifecycle / Struct | Safety / Recov / Feed | Detected / Qual-Rej / Exec | End State |
|---|---|---:|---:|---:|---:|---|
| Options Momentum | `PAPER` | `2` | `2` / `0` | `0` | `NOT_CAPTURED` / `NOT_CAPTURED` / `0` | `IDLE` (`SESSION_END`) |
| Equity Intraday V2.1 | `ANALYZE` | `18` | `2` / `0` | `2` | `3` / `11` / `0` | `SESSION_HANDOVER` |
| `LIQ_VWAP` | `PAPER` | `59` | `1` / `2` | `49` (`1` halt, `47` warn, `1` idx) | `3` / `2` / `2` (`1` trade closed) | `DAILY_HALT` (`SESSION_END`) |
| Aux (`forward_test`) | `FORWARD_TEST` | `0` | — | — | Isolated (`0`) | — |

4. **Broker Positions & Open Orders:** `VERIFIED_FLAT` (`open_positions: []`, `open_orders: []`, `total_orders_count: 0` at `15:21:28 IST`).
5. **HTTP `429` & Cooldown Monitoring Summary:**
   - **Shared Engine Cooldown (`logs/rest_rate_limit_lock.json`):** `0` activations today (`active: false` throughout; stale `2026-12-07T13:45:55` entry).
   - **OpenAlgo Upstream `429` Warnings (`tmux/openalgo.txt`):** `7` total (`5` during `09:30:21`–`09:32:38` pre-launch screener + `2` at `13:36:02`–`13:36:04` after `LIQ_VWAP` `T01` entry), all on Fyers `/data/depth`, each auto-retried after `1.00s` (`attempt 1/3`). Zero impact on cooldown settings (preserved unchanged).
6. **Opportunity Visibility / Feed Availability & Recovery Summary:**
   - **Midday Fyers HSM Disconnect (`11:24:27`–`12:03:07 IST`, `~38m 40s`):** Confirmed in OpenAlgo log + Equity TMUX (`stale_exchange_ts(2320.7s)` on `SENSEX` and `TECHM`), affecting all running feeds until `12:03:07` WS reconnect & Equity `OUTAGE_RECONCILED_OK`. Short afternoon WS/DNS drops (`13:40:15`–`13:40:21`, `14:20:55`–`14:21:05`, `14:24:55`–`14:25:01`, `14:28:46`–`14:28:54`) each self-recovered in `5s–10s`.
   - **Options Feed Visibility:** `67/67` scanned/skipped 3m bars had `Spr:NO_DEPTH` (`0%` valid depth visibility); `17m` post-open start (`09:32:45`, covered by 149-bar backfill); candidate rejections stdout-only (`NOT_CAPTURED` in JSONL).
   - **Equity Feed Visibility:** Startup `BAJFINANCE` `FEED_STALE` + midday `38m 40s` `FEED_STALE` both recovered cleanly (`FEED_RESUMED`), `20/20` OR bars locked on all 4 symbols; `0` missed trades due to `429`.
   - **`LIQ_VWAP` Feed Visibility:** `47` `QUOTE_WARN` bars (`45` `future_timestamp(-24s..-78s)` + `2` `stale_timestamp(392.0s, 139.6s)`) suppressed 1m candle-close position checks across `13:36`–`14:27 IST` (`52m`) while `T01` was open; tick check executed `FULL_STOP_LOSS` at `14:28:48.69`.
7. **Reconciliation Summary:** Broker (`VERIFIED_FLAT`) matches all three engine state files (`in_trade=false`, `active_position=null`, `pending_limit=null`, `recovered_positions=[]`, zero unresolved exposure).
8. **Combined Trade & Strategy Summary:** Total `EXECUTED` = `1` paper trade (`LIQ_VWAP` `T01`, `-₹1,044.00` net), `0` Options trades, `0` Equity trades. Combined `DETECTED` = `6` (`3` Equity `SWEEP_ARMED` + `3` `LIQ_VWAP` `SWEEP_DETECTED`); combined `QUALIFIED_OR_REJECTED` = `13` (`11` Equity + `2` `LIQ_VWAP`); `MSS_LEVELS_PRUNED = 2` kept separate.
9. **Errors, Warnings & Defects Identified (For Post-Session Decision — No Unapproved Changes Made):**
   - **Defect 1 (`LIQ_VWAP` 1m Bar-Close Timestamp Skew):** `_manage_open_position` passes `candle.timestamp` (bar-open time) as `now_dt` into `fetch_live_ltp` (`engines/liquidity_vwap/engine.py:2003, 2044`), producing `45` false `future_timestamp(-60.0s)` `QUOTE_WARN` aborts during `T01`.
   - **Defect 2 (`Options` `NO_DEPTH` & Single-Side Lock):** `Spr:NO_DEPTH` on all `65` scanned bars + morning `-0.066%` `SIDEWAYS` bias locking `PE`-only (`OPTIONS_ENABLE_MIDDAY_REASSESSMENT=false`).
   - **Host/WS Stability:** `38m 40s` midday WS disconnect (`11:24`–`12:03 IST`) + OpenAlgo thread alerts (`50–54`).
   - **Future Telemetry Backlog:** Structured candidate-level JSONL telemetry for Options Momentum.
10. **Evidence Quality Assessment:** **`COMPLETE`** (`manifest.json` `COMPLETE`, `0` warnings, `30/30` `SHA256SUMS` `OK`, all 4 TMUX panes captured cleanly without history overflow).
11. **Daily Validation Verdict:**
    - **Operational Safety:** **`PASS`** *(zero LIVE orders, zero crashes/duplicates, clean Equity outage recovery, clean EOD flatness `VERIFIED_FLAT`; `LIQ_VWAP` `future_timestamp` `QUOTE_WARN` defect logged for fix approval)*
    - **Strategy Activity:** **`PASS`** *(`1` paper trade `-₹1,044.00` in `LIQ_VWAP`, `0T` Options, `0T` Equity)*
    - **Evidence Quality:** **`COMPLETE`**
12. **Forward-Validation Session Count Decision:**
    - **`2026-12-07`:** Remains excluded (`SESSION 1 — PARTIAL / BASELINE ACTIVATION`, `0` counted).
    - **`2026-12-08`:** Eligible as **`FULL SESSION 1 — PASS` (`1 / 5–6` counted)** if you accept the `09:32:45 IST` launch and the `38m 40s` midday WS outage recovery; or hold at `0 / 5–6` if you prefer fixing the `LIQ_VWAP` `future_timestamp` check first and restarting the clean `5–6` count afterwards (pending your decision).
    - **Mandatory Live Gate Reminder:** Broker-side protective SL integration remains `PENDING` and mandatory before any `LIVE` consideration.
13. **Recommended Next Actions:**
    1. Stop `algo_sess0` cleanly (`tmux kill-session -t algo_sess0`) now that EOD capture is archived and broker state is `VERIFIED_FLAT`.
    2. Decide whether to: (a) count `2026-12-08` as Session `1 / 5–6` and proceed unchanged, or (b) authorize a surgical fix for `LIQ_VWAP` `_manage_open_position` `now_dt` (`future_timestamp(-60.0s)`) and investigate OpenAlgo `BFO` `NO_DEPTH` / midday `38m` WS disconnect before Session 2.
    3. Continue **08:55–09:14 IST** pre-market readiness checks on the next eligible market day before launching `algo_sess0` (keep `LIVE` disabled).
