Here is the **Final Approved Blueprint** for **Cash Equity Liquidity Sweep V2** (`engines/equity_intraday/`), incorporating all resolved BA review requirements, existing `option-trailing-algo` safety components, and your execution constraints—ready to implement on branch `feat/equity-liquidity-sweep` after today's `15:15` IST session closes.

---

## Cash Equity Liquidity Sweep V2 — Final Specification

### 1. Architecture, Scope & Hard Constraints

* **Target Module:** `engines/equity_intraday/` (`screener.py`, `engine.py`), `morning_launch.py`, `forward_test_runner.py`, and `tests/test_equity_sweep_v2.py`.
* **Execution Environment:** WSL Ubuntu (`~/trading-projects/option-trailing-algo`), `OpenAlgo` + `Fyers` (`NSE`), **Paper / Analyze Mode ONLY** until 3–5 clean forward-test sessions complete.
* **Preserved Safety & Capital Guardrails:**
* **Per-Trade Max Risk:** `₹400.00` (inclusive of estimated round-trip charges & slippage).
* **Per-Trade Max Notional:** `₹25,000.00`.
* **Daily Engine Kill Switch:** `-₹800.00` realized loss cap (isolated to `equity_intraday`; `options` `-₹1,200` and `liq_vwap` `-₹1,200` remain independent).
* **Concurrency & Trade Cap:** `1` active position at a time; max `3` trades per session; active entry window `10:15:00 – 13:30:00` IST (`Asia/Kolkata`).
* **Feed Health & Failsafe:** Reuse `EquityFeedHealthMachine` (`FEED_LIVE`, `FEED_STALE` at `15.0s`, `FEED_RECOVERING`, `FEED_DEAD` at `35.0s`) and `_verify_protective_exit` (verifying both `orderbook` and `positionbook`).



---

### 2. End-to-End 6-Stage Execution Workflow

#### Stage 1: Pre-Market Screening & Liquidity Seeding (`09:00–09:15` IST)

1. **Regime-Agnostic Universe Selection (`screener.py`):**
* Remove the `±0.30%` Sensex-30 directional stand-down gate; update `morning_launch.py` to spawn `algo_sess0:equity` whenever valid watchlist symbols are returned.
* Filter Sensex-30 constituents for `|Opening Gap| <= 1.50%` and pre-open range `<= 1.5x` 14-day ATR.
* Rank qualifying stocks by **14-day ATR%** and **average daily turnover**, selecting the **top 4 liquid stocks**.


2. **Prior Day Level Seeding (`logs/equity_pdh_pdl_cache.json`):**
* Fetch and cache date-keyed exchange session **Prior Day High (`PDH`)** and **Prior Day Low (`PDL`)** per selected stock (`1` REST call per symbol at startup, supporting manual JSON override for corporate actions/special sessions).


3. **WebSocket Subscription & State Hydration:**
* Subscribe upfront to all 4 symbols on `NSE` via `BrokerAdapter` passive WebSocket stream (`15.0s` TTL) and load `logs/equity_sweep_state.json` if restarting mid-session (reconciling open positions against `broker.get_positions()`).



---

#### Stage 2: Opening Range Lock & Fractal Liquidity Mapping (`09:15–10:15` IST)

1. **Opening Range (`ORH` / `ORL`):**
* Accumulate finalized `3m` candles in `[09:15:00, 10:15:00)` IST (`20` bars; minimum `15` finalized bars required, with historical candle backfill if started after `09:15` IST).
* At `10:15:00` IST, lock **Opening Range High (`ORH`)** and **Opening Range Low (`ORL`)** per symbol.


2. **Session VWAP:**
* Compute cumulative intraday Session VWAP (`sum(typical_price * volume) / sum(volume)`) from finalized `3m` candles starting at `09:15:00` IST.


3. **Deterministic 5-Bar Fractal Swing Levels (`FSH` / `FSL`):**
* Identify confirmed **5-bar pivots** (`2` bars left, `2` bars right—confirmed strictly upon close of bar `i+2`) on finalized `3m` candles.


4. **Level Clustering & Deduplication:**
* Merge levels within **`0.08%`** proximity into a single liquidity zone, retaining the highest priority tag: **`PDH/PDL` > `ORH/ORL` > `FSH/FSL**`.
* Track per-level lifecycle state: `ACTIVE` $\rightarrow$ `SWEEP_ARMED` $\rightarrow$ `CONSUMED` (a `CONSUMED` level is never re-armed during the same session).



---

#### Stage 3: Sweep Detection & Reclaim Confirmation (`10:15–13:30` IST)

Evaluated deterministically on every finalized `3m` candle close (using live ticks between closes only to capture exact intra-bar `sweep_extreme`):

| Rule Component | Bullish Setup (`LONG` Reclaim) | Bearish Setup (`SHORT` Reclaim) |
| --- | --- | --- |
| **1. Sweep Qualification (`SWEEP_ARMED`)** | `Low <= Level * (1 - 0.0010)` (`>= 0.10%` sweep below `PDL`/`ORL`/`FSL`) AND `Low >= Level * (1 - 0.0060)` (`<= 0.60%` max extension). | `High >= Level * (1 + 0.0010)` (`>= 0.10%` sweep above `PDH`/`ORH`/`FSH`) AND `High <= Level * (1 + 0.0060)` (`<= 0.60%` max extension). |
| **2. Reclaim Window** | **4 subsequent finalized `3m` candles** (`12` minutes) after the sweep candle closes. | **4 subsequent finalized `3m` candles** (`12` minutes) after the sweep candle closes. |
| **3. Expiry / Invalidation** | Expires and marks level `CONSUMED` if not reclaimed within 4 bars, or if any bar extends `> 0.60%` past `Level`. | Expires and marks level `CONSUMED` if not reclaimed within 4 bars, or if any bar extends `> 0.60%` past `Level`. |
| **4. Entry Trigger (`ENTRY_READY`)** | Reclaim `3m` candle closes with:<br>

<br>• `Close > Level` AND `Close > Session_VWAP`<br>

<br>• Bullish candle (`Close > Open`)<br>

<br>• `Volume >= 1.0x` prior 20-bar Vol SMA (excluding current bar)<br>

<br>• VWAP extension `(Close - Session_VWAP) / Session_VWAP <= 0.35%` | Reclaim `3m` candle closes with:<br>

<br>• `Close < Level` AND `Close < Session_VWAP`<br>

<br>• Bearish candle (`Close < Open`)<br>

<br>• `Volume >= 1.0x` prior 20-bar Vol SMA (excluding current bar)<br>

<br>• VWAP extension `(Session_VWAP - Close) / Session_VWAP <= 0.35%` |

---

#### Stage 4: Pre-Trade Validation, Cost-Adjusted Sizing & Order Lifecycle

All checks must pass before order dispatch:

1. **System Gates:** `feed_health.is_live(sym) == True`; `not broker.is_rate_limited()`; time in `[10:15:00, 13:30:00)` IST; `active_positions == 0`; `trades_today < 3`; `daily_pnl > -800.0`; live LTP slippage vs trigger `Close <= 0.05%`.
2. **Stop-Loss & Structural Target Geometry:**
* **Initial SL:** `tick_round(sweep_extreme * 0.9995)` (`LONG`) or `tick_round(sweep_extreme * 1.0005)` (`SHORT`), where NSE tick size is `₹0.05`.
* **SL Bounds:** Reject if `|Entry - Initial_SL| / Entry` is `< 0.15%` or `> 0.75%`.
* **Dynamic Structural Target:** `Target = min(Entry ± 2.5R, Nearest_Opposing_Active_Level ∓ 0.05%)`. Reject setup if achievable reward `< 1.5R`.


3. **Cost-Adjusted Quantity Sizing (`BA-11`):**
* Include `0.08%` round-trip buffer for brokerage, STT, exchange/SEBI fees, stamp duty, and slippage:

$$\text{Effective\_Risk\_Per\_Share} = \vert{}\text{Entry} - \text{Initial\_SL}\vert{} + (0.0008 \times \text{Entry})$$


$$\text{Qty} = \min\left(\left\lfloor \frac{400}{\text{Effective\_Risk\_Per\_Share}} \right\rfloor, \left\lfloor \frac{25000}{\text{Entry}} \right\rfloor\right)$$


* Require `Qty >= 1` and `Remaining_Daily_Headroom (800 - max(0, -daily_pnl)) >= Qty * Effective_Risk_Per_Share`.


4. **Order Execution & Partial-Fill Reconciliation:**
* Submit `MARKET` entry (`V2_Equity_Liquidity_Sweep`), poll `orderbook` to confirm fill status and actual `executed_qty` / `avg_price` (handling partial fills or rejections cleanly before transitioning to `IN_POSITION`), and persist state to `logs/equity_sweep_state.json`.



---

#### Stage 5: In-Trade Trailing & Exit Rules

1. **Initial Hard Stop (`0R` to `+1.0R`):** Immediate market exit if `LTP <= Initial_SL` (`LONG`) or `LTP >= Initial_SL` (`SHORT`).
2. **Breakeven Arm (`+1.0R`):** Once unrealized profit reaches `+1.0R`, move SL to `tick_round(Entry * 1.0005)` (`LONG`) or `tick_round(Entry * 0.9995)` (`SHORT`).
3. **Profit Lock & Tighter-Of Trailing (`+1.5R` onward):**
* At `+1.5R`, lock `+0.75R` minimum profit and update SL on every finalized `3m` close to the **tighter of `9 EMA` vs `prior 3m bar low/high**`:
* `LONG`: `SL = max(current_SL, tick_round(max(ema_9, prev_3m_low)))`
* `SHORT`: `SL = min(current_SL, tick_round(min(ema_9, prev_3m_high)))`




4. **Target & Failsafe Exits:**
* Full exit at `Target` (`TARGET_HIT`), `13:30:00` IST (`TIME_EXIT_1330`), or persistent `FEED_DEAD` (`FAILSAFE_DEAD_FEED`), always verifying `netqty == 0` via `_verify_protective_exit`.



---

#### Stage 6: 13:30 IST Handover, Telemetry & Acceptance Criteria

1. **13:30 IST Clean Handover:** Cancel any pending orders, flatten any open position at `13:30:00` IST, verify flat `positionbook`, and log `SESSION_HANDOVER_1330` so `liq_vwap` (`13:30–14:45` IST) runs cleanly with zero equity overlap.
2. **Telemetry (`logs/equity_sweep_telemetry.jsonl` & `equity_paper_trades_log.csv`):**
* Record `SWEEP_ARMED`, `RECLAIM_EXPIRED`, `ENTRY_SKIPPED` (with exact reason: `VWAP_EXT`, `SL_BOUNDS`, `ROOM_LT_1_5R`, `HEADROOM`, `FEED_STALE`), `ENTRY_FILLED`, `BREAKEVEN_ARMED`, `TRAIL_UPDATED`, and `POSITION_CLOSED` (including `swept_level_type`, `MFE_R`, `MAE_R`, `est_charges`, `slippage`, and `net_pnl`).


3. **Batch Acceptance Gate (`BA-20`):**
* Pass unit tests (`tests/test_equity_sweep_v2.py` covering bullish/bearish sweeps, level clustering, 4-bar expiry, `1.5R` room rejection, cost-adjusted sizing, and restart recovery).
* Pass deterministic replay in `forward_test_runner.py`.
* Complete **3–5 clean Paper Mode sessions** on `feat/equity-liquidity-sweep` with zero unhandled exceptions or broker reconciliation mismatches before merging to `dev`.



---

### Ready for `15:20` IST Execution

Once today's `15:15` IST `liq_vwap` EOD wrap completes and we check `./status.sh`, we will cut `feat/equity-liquidity-sweep` from `dev` and implement this specification cleanly.
