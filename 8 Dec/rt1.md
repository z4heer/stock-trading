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
