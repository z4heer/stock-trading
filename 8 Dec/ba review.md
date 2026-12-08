## Summary
Aaj ke post-market **BA Gap & Logic Flaw Review** mein total **6 key issues** identify aur fix hokar `dev` (`8c375b51`) par merge ho chuke hain:

1. **`LIQ_VWAP` Bar-Close Timestamp Bug (P0):**
* **Issue:** `_manage_open_position` 1m candle-open timestamp ko current time maan kar check kar raha tha, jisse 45 baar false `future_timestamp(-60s)` `QUOTE_WARN` aaya aur 52 minute tak 1m bar-close SL evaluations skip hue.


* **Fix:** Ab proper bar-close evaluation timestamp (`eval_dt`) pass hota hai, taaki valid bar-close quotes skip na hon.


2. **Options Momentum `NO_DEPTH` Blocker (P0):**
* **Issue:** BFO WS quotes mein L2 bid/ask depth na hone par 100% bars (`67/67`) `Spr:NO_DEPTH` par reject ho rahe the.


* **Fix:** Nested depth parsing fix ki gayi aur `OPTIONS_ALLOW_NO_DEPTH_FALLBACK=True` add kiya gaya, taaki LTP-only feeds (`NO_DEPTH_LTP_ONLY`) par valid setups trade ho sakein (jabki real depth hone par `0.5%` spread guard abhi bhi active hai).


3. **Options Screener vs. Runtime Asymmetry (P0):**
* **Issue:** Runtime mein `NO_DEPTH` fallback allow tha, par subah `screen_strikes()` `NO DEPTH` contracts ko drop karke purane hardcoded `NIFTY01DEC26` fallback par gir sakta tha.
* **Fix:** `screener.py` ko bhi `OPTIONS_ALLOW_NO_DEPTH_FALLBACK` ke saath align kar diya gaya.


4. **Options Single-Side `PE` Lock & Disabled Reassessment (P1):**
* **Issue:** Subah Sensex-30 breadth ke minor `-0.066%` (`SIDEWAYS`) noise par poore din ke liye `PE`-only lock lag gaya aur midday reassessment band tha.


* **Fix:** `SIDEWAYS` regime mein `PDH`/`PDL`/prior-close aur intraday 3m trend scoring (`resolve_market_structure_direction`) add ki gayi, aur flat-position midday CE↔PE reassessment (`10:00`, `10:30`, `11:30`, `12:30` IST) enable kiya gaya.


5. **`LIQ_VWAP` Missing Pre-Trade 1R Headroom Guard (P1):**
* **Issue:** Pehle loss ke baad naya trade `-₹1,200` daily loss cap overshoot kar sakta tha.
* **Fix:** Entry se pehle `planned_1r_loss <= remaining_headroom` check (`ABORT_INSUFFICIENT_HEADROOM`) add kar diya gaya.


6. **Options Structured Candidate Telemetry (P2):**
* **Issue:** Options ke rejected setups sirf console mein print hote the, `v3_telemetry.jsonl` mein record nahi hote the.


* **Fix:** Ab `CANDIDATE_EVALUATED` aur `CANDIDATE_REJECTED` structured JSONL events EOD audit ke liye log hote hain.



*(Note: `LIQ_VWAP` ke static sweep points (`15–130` SENSEX) aur cross-engine `-₹3,200` combined cap ko abhi validation observation ke liye unchanged rakha gaya hai.)*
---
## BA Gap Analysis
Yeh deep-dive code audit kaafi valuable raha — isne **3 critical business/engineering gaps** aur **2 secondary structural flaws** pakde hain jo abhi ke Round 7 changes mein partially covered hain ya ek chhote contradiction mein phans sakte hain.

Neeche poore teeno engines ka **Consolidated Business Analyst (BA) Gap Matrix & Priority Action Plan** hai:

---

### 1. Executive BA Gap Matrix (Priority Ranked)

| Priority | Engine / Component | Exact Logic Flaw (`file:line`) | Business Impact | Action Recommendation |
| --- | --- | --- | --- | --- |
| **P0 (Critical Blocker)** | **Options Screener vs. Runtime Asymmetry** (`engines/options_momentum/screener.py:684-697` vs `engine.py:699-701`) | Runtime mein toh `OPTIONS_ALLOW_NO_DEPTH_FALLBACK=True` laga diya gaya, lekin subah `screen_strikes()` abhi bhi `bid > 0 and ask > 0` strictly require karta hai (`NO DEPTH` contracts ko `all_valid` se bahar kar deta hai). Agar 09:15 IST par OpenAlgo `BFO` quotes mein L2 depth missing hui, toh `screen_strikes` `[]` return karega aur engine stale hardcoded fallback `NIFTY01DEC26...` (`config.CANDIDATE_STRIKES`) par gir jayega! | **Catastrophic Morning Fallback:** Subah BFO depth missing hone par galat/expired strike string load ho sakti hai. | **Fix Now (Before Merge):** `screener.py` mein bhi `OPTIONS_ALLOW_NO_DEPTH_FALLBACK` respect karein (`ltp > 0` valid maan kar, spread check sirf tab lagayein jab `bid > 0 and ask > 0` ho). |
| **P1 (Risk Over-Shoot)** | **`LIQ_VWAP` Missing Pre-Trade 1R Headroom Guard** (`engines/liquidity_vwap/engine.py:1326-1344, 1620-1705`) | Options Momentum mein `OptionsRiskHeadroomGuard` hai jo check karta hai ki `remaining_headroom >= planned_1r`, lekin `LIQ_VWAP` sirf check karta hai ki *abhi tak* realized loss `-₹1,200` cross hua ya nahi. Agar pehle trade mein `-₹900` loss hua, toh `LIQ_VWAP` doosra `-₹1,050` risk wala trade enter kar lega, jisse daily loss `-₹1,950` tak overshoot ho sakta hai. | **Unbounded Daily Cap Breach:** `-₹1,200` daily max loss cap easily break ho sakta hai. | **Fix Now (Before Merge):** `LIQ_VWAP` entry se pehle `remaining_headroom(daily_realized_pnl) >= (opt_risk * qty + 55.0)` gate add karein (Options V4.0 jaisa). |
| **P1 (Stale Parameter Risk)** | **`LIQ_VWAP` Fixed-Point Sweep Bounds** (`engines/liquidity_vwap/models.py:78-83`) | `sweep_min_points = 15.0` aur `sweep_max_points = 130.0` (`SENSEX`) static constants hain (jabki Equity V2.1 `0.10%–0.60%` dynamic percentage use karta hai). `85,000` SENSEX par `130 pts` sirf **`0.153%`** hai — aaj subah `09:32` ka `PDH` sweep `130.89 pts` overshoot hone ki wajah se sirf `0.89 pts` se expire ho gaya (`MAX_SWEEP_EXCEEDED`). | **Over-Tight Sweep Rejection:** Normal volatility mein valid institutional sweeps `130 pts` (`0.15%`) par reject ho rahe hain. | **Fix Now or Post-Validation:** `SENSEX` ke liye `sweep_max_points` ko `~200–220 pts` (~`0.25%`) ya percentage-scaled (`0.02%` min / `0.25%` max) karna zyada realistic hai. |
| **P2 (Portfolio Exposure)** | **Cross-Engine SENSEX/NIFTY Overlap** (`morning_launch.py` + `config.py`) | Options Momentum (`09:30–13:30`) aur `LIQ_VWAP` (`09:30–11:30` & `13:30–14:45`) dono ek hi index (`SENSEX`) par independent chalte hain: worst-case combined drawdown **`-₹3,200/day`** (`1200 + 800 + 1200`) hai, aur dono opposite directions (`CE` + `PE`) ek saath hold kar sakte hain. | **Capital & Fee Drag:** Opposite hedging se double brokerage/charges (`₹110+`) lag sakte hain. | **Phase 3 Architectural Item:** Paper validation ke dauran dono ko independent observe karna accha hai taaki strategy-level expectancy alag dikhe; LIVE deployment se pehle Phase 3 shared portfolio risk layer add karenge. |
| **P2 (Strategy Hygiene)** | **Equity V2.1 `13:15` Entry Cutoff vs. Afternoon Sweeps** (`config.py:50-54`) | Equity V2.1 `10:15–13:15` entry window rakhta hai aur `13:30` par flatten karta hai. Aaj `BAJFINANCE` par 3 `SWEEP_ARMED` setups (`12:03`, `12:21`, `12:39`) `VOLUME_BELOW_1X_SMA20` par expire hue, jo midday low-volume lull ke dauran normal hai. | **Expected Behavior:** Midday volume filter (`>= 1.0x SMA20`) low-conviction sweeps ko filter kar raha hai — isko 5–6 sessions ke data ke baad hi tune karna chahiye. | **Hold (Observe in Validation):** Abhi koi change na karein; 5–6 sessions ke telemetry se win-rate/volume distribution dekhenge. |

---

### 2. Recommended Next Step: 2 Targeted Safety Additions Before Merging to `dev`

Kyunki hum abhi bhi `fix/round7-post-market-ba-fixes` branch par hain (merge se pehle), main strongly recommend karta hoon ki hum **sirf 2 critical safety/blocker items** isi branch mein add karke merge karein:

1. **Fix `screener.py` `OPTIONS_ALLOW_NO_DEPTH_FALLBACK` Consistency:** Taaki subah `09:15 IST` par agar OpenAlgo `BFO` quotes mein L2 depth missing ho, toh `screen_strikes()` `[]` return karke purane `NIFTY01DEC26` fallback par na gire, balki valid `ltp > 0` strikes select kare (aur jab depth available ho toh `<= 0.5%` spread guard enforce kare).
2. **Add `LIQ_VWAP` Pre-Trade 1R Headroom Guard:** Taaki `LIQ_VWAP` kisi bhi trade mein tab enter na kare jab `planned_1r` (`opt_risk * qty + 55.0`) remaining daily loss headroom (`OPTIONS_DAILY_MAX_LOSS - daily_realized_pnl`) se zyada ho — isse `-₹1,200` daily loss cap breach nahi hoga.

---

### Ready-to-Paste Antigravity Prompt (Final Pre-Merge Polish + Merge to `dev`)

Aap ye prompt Antigravity mein run karke in dono safety guards ko add karwa lein, full `unittest` suite run karwayein, aur seedha `dev` par merge kar dein:

```text
ROLE: Senior Python Quant Systems Engineer
REPO: ~/trading-projects/option-trailing-algo
BRANCH: fix/round7-post-market-ba-fixes

STRICT SAFETY RULES:
1. Keep OpenAlgo Analyze / Paper Mode ONLY (`analyze_mode: true`). LIVE trading strictly disabled.
2. Do NOT modify `logs/eod_archive/*`, `backups/*`, or `feature/shadow-observer-p1`.

TASK — FINAL PRE-MERGE BA SAFETY POLISH & MERGE TO `dev`:

1. **Align `screener.py` with `OPTIONS_ALLOW_NO_DEPTH_FALLBACK` (`engines/options_momentum/screener.py`):**
   - Inspect `screen_strikes` around lines 680-715 where contracts lacking `bid > 0 and ask > 0` are dropped as `NO DEPTH`.
   - When `OPTIONS_ALLOW_NO_DEPTH_FALLBACK` is `True` (from `config.py`), allow `ltp > 0` contracts without L2 depth to qualify for `all_valid` (tagged `NO_DEPTH_LTP_ONLY`), while still enforcing `spread <= 0.5% * ltp` whenever valid bid/ask depth is present. This prevents falling back to stale `config.CANDIDATE_STRIKES` if BFO depth is absent at 09:15 IST.

2. **Add Pre-Trade 1R Headroom Guard to `LIQ_VWAP` (`engines/liquidity_vwap/engine.py`):**
   - Before entering a trade (around lines 1620-1705, after computing `opt_risk` and `qty`), check remaining daily loss headroom:
     `remaining_headroom = abs(self.config.daily_max_loss) + self.daily_realized_pnl` (when `self.daily_realized_pnl <= 0`, or `abs(self.config.daily_max_loss) - abs(min(0.0, self.daily_realized_pnl))`).
   - Compute `planned_1r_loss = (opt_risk * qty) + 55.0`. If `planned_1r_loss > remaining_headroom`, abort the entry cleanly with a structured telemetry event (`ABORT_INSUFFICIENT_HEADROOM`) so a single SL cannot breach the `-₹1,200` daily loss cap.

3. **Unit Tests & Release Merge:**
   - Add unit tests for both guards in `tests/test_round7_ba_fixes.py`.
   - Run `./venv/bin/python -m unittest discover -s tests -q` and confirm 100% pass.
   - Commit all changes on `fix/round7-post-market-ba-fixes`, checkout `dev`, fast-forward merge `fix/round7-post-market-ba-fixes` into `dev`, re-verify `unittest` on `dev`, verify `SHA256SUMS` (`3/3`, `30/30`, `30/30`), and print the final `dev` commit SHA.

```

Ye run complete hote hi aapka codebase **Round 7 BA Hardened** hokar `dev` par merge ho jayega, aur kal subah **08:55–09:14 IST** pre-market check ke baad hum ek clean **Full Session 1 / 5–6** start kar payenge!
---
## BA review report
---
Ran check file line counts and cross-engine refs
Analyzed engine.py:L1400-1710
Analyzed engine.py:L1850-1988
Analyzed models.py:L111-196
Analyzed engine.py:L236-340
Analyzed engine.py:L1565-1745
Analyzed liquidity_tracker.py:L1-340
Analyzed levels.py:L1-250
Analyzed levels.py:L251-584
Ran locate Equity V2.1 core strategy functions
Analyzed screener.py:L605-654
Analyzed engine.py:L440-528
Analyzed engine.py:L1330-1545
Analyzed engine.py:L1960-2260
Analyzed engine.py:L2261-2365
Analyzed engine.py:L395-445
Analyzed screener.py:L140-240
Analyzed screener.py:L50-140
Analyzed screener.py:L241-340
Analyzed screener.py:L345-444
Analyzed engine.py:L1315-1375
Analyzed engine.py:L2085-2175
Analyzed screener.py:L360-460
Analyzed screener.py:L461-550
Analyzed engine.py:L655-755
Analyzed engine.py:L1185-1285
Analyzed engine.py:L1286-1385
Analyzed config.py:L130-230
Analyzed morning_launch.py:L195-275
Ran locate post-edit definitions in options engine
Analyzed engine.py:L265-330
Analyzed engine.py:L625-660
Analyzed engine.py:L755-860
Analyzed engine.py:L860-965
Analyzed screener.py:L551-650
Analyzed screener.py:L651-750
Analyzed config.py:L1-129
Analyzed config.py:L231-254
Ran locate initial SL calculation in options engine
Analyzed morning_launch.py:L100-194
Analyzed morning_launch.py:L276-306
Analyzed screener.py:L210-310
Analyzed engine.py:L585-626
Analyzed engine.py:L1765-1855
Analyzed live_runner.py:L1-100
Analyzed engine.py:L1-120
Analyzed live_runner.py:L520-620
Analyzed models.py:L1-196
Analyzed engine.py:L1475-1575
Analyzed live_runner.py:L755-850
Analyzed engine.py:L1670-1765
Analyzed engine.py:L1515-1595
Analyzed live_runner.py:L850-940
Analyzed engine.py:L965-1065
Analyzed live_runner.py:L621-720
Analyzed morning_launch.py:L1-99
Analyzed engine.py:L1260-1370
Analyzed engine.py:L1535-1615
Analyzed engine.py:L350-445
Analyzed engine.py:L1370-1430

Strictly **read-only** Business Analyst & Strategy Logic audit completed on branch `fix/round7-post-market-ba-fixes` (zero files modified; no git writes, `tmux`, or broker calls).

---

### 1. Engine 1: Options Momentum V4.0 (`engines/options_momentum/`)

#### A. Strike Selection & Market-Structure Bias
- **Index Rotation & Expiry:** Controlled by [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L232-L266) and [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L513-L541) with `MIN_DTE = 2` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L24-L29)). Rotates `SENSEX` (`BFO`) $\rightarrow$ `NIFTY` (`NFO`) when `SENSEX DTE < 2`. On 0-DTE (`selected_exp == today`), auto-switches to next-week expiry unless `IS_EXPIRY_DAY=TRUE`.
- **Morning Direction Bias (`resolve_market_structure_direction`):** Called by [morning_launch.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/morning_launch.py#L213-L260) and defined in [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L407-L504):
  1. **Sensex-30 Breadth Override:** `BULLISH` or `avg_move_pct >= +0.30%` $\rightarrow$ `CE`; `BEARISH` or `avg_move_pct <= -0.30%` $\rightarrow$ `PE` (`MARKET_TREND_THRESHOLD_PCT = 0.30`, [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L124)).
  2. **`SIDEWAYS` Spot-Structure Scoring (`score`):**
     - Spot vs prior-day `PDH`/`PDL` (from `logs/pdh_pdl_cache.json` or 5D history): `spot > pdh` (`+2`), `spot < pdl` (`-2`), else vs `(pdh + pdl) * 0.5` (`+1` above / `-1` below).
     - Spot vs `prev_close`: `+1` if above, `-1` if below.
     - Intraday today 3m spot candles (`len >= 2`): `+1` if `last_close > first_open` and `>= (hi + lo) * 0.5`; `-1` if `last_close < first_open` and `<= mid`.
     - `logs/market_regime_state.json` dated today: `"BULL"` (`+1`), `"BEAR"` (`-1`).
  3. **Resolution & Tie-Breakers:** `score > 0` $\rightarrow$ `CE`, `score < 0` $\rightarrow$ `PE`; ties break via `spot >= prev_close` (`CE` else `PE`), then `default="PE"`, then `avg_move_pct >= 0`.
- **Strike Filtering (`_get_expiry_strikes` & `screen_strikes`):** [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L268-L278), [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L615-L711):
  - **No Delta/Greeks or Volume Floor:** Does not compute option delta or require a minimum traded volume.
  - **OTM Offset:** Filters strikes $\ge 1$ step OTM (`otm_offset = 100` for `SENSEX`, `50` for `NIFTY`), taking the nearest `12` OTM strikes outward.
  - **Capital/Lot Band:** Non-expiry `[₹4,000, ₹5,500]` per lot (₹200–₹275 on `SENSEX` 20 lot pre-2027; ₹61.55–₹84.60 on `NIFTY` 65 lot); `IS_EXPIRY_DAY=TRUE` uses `[₹1,500, ₹2,500]` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L68-L74)). Note `SENSEX` rolls `20` $\rightarrow$ `25` for expiries $\ge$ `2027-01-01` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L130-L179)).
  - **Screener Depth/Spread Check:** Requires `bid > 0 and ask > 0 and ask >= bid` (`NO DEPTH` strikes are excluded from `all_valid` at morning screen time) and `spread <= 0.5% * ltp`; selects up to `4` strikes starting from the first `SWEET SPOT` hit.

#### B. Entry Confluence & Midday Reassessment
- **Trading Windows:** Observe `09:15–09:30` (VWAP/EMA hydration + first partial 3m bucket discarded); Entry `09:30–13:30` (`OPTIONS_WINDOW_END`); EOD exit `15:15` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L45-L48), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1694-L1751)).
- **3m Strike-Chart Confluence (`evaluate_confluence_conditions`):** [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L620-L659) & [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1759-L1788):
  1. `c_close > c_open` (bullish option 3m bar)
  2. `session_vwap > 0 and c_close > session_vwap` (typical-price volume-weighted VWAP, [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1730-L1737))
  3. `len(closes) >= 21 and ema9 > ema21 and c_close > ema9`
  4. `vol_sma20 > 0 and c_volume >= eff_vol_mult * vol_sma20` (`Vol SMA20` computed on `prior_candles`), where `eff_vol_mult` = **`1.3x`** (`VOLUME_SURGE_MULT`) in `09:30–10:59`, and **`0.95x`** (`MIDDAY_VOLUME_SURGE_MULT`) during **`11:00–13:30 IST`** ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L57-L59), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L620-L624))
  5. Max extension `8%`: `ema9 > 0 and c_close <= ema9 * 1.08`
  6. **Spread / Depth Gate (`evaluate_option_spread_and_depth`):** [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L662-L704). If L2 depth is missing (`!valid_depth`), does **1** bounded `fetch_on_demand_depth` call when `cond_non_depth=True`; if valid depth exists, blocks if `spread > 0.5% * ltp` (`SPREAD_TOO_WIDE`). If `ltp > 0` without L2 depth, passes as `NO_DEPTH_LTP_ONLY` when `OPTIONS_ALLOW_NO_DEPTH_FALLBACK=True` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L120-L122)).
  7. **1R Headroom & Execution Guard (`execute_validated_entry` + `OptionsRiskHeadroomGuard`):** [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L803-L1039). Re-verifies fresh LTP inside `[₹4,000, ₹5,500]`, clean broker position/order books, and checks `remaining_headroom(daily_pnl) >= planned_1r`, where `planned_1r = max(0.50, entry_est - planned_sl) * qty + 55.0 + est_slip` (`est_slip = 0.5 * spread * qty` if valid depth else `0.0`). Sends `MARKET` `BUY`.
- **Midday Reassessment (`evaluate_midday_direction_reassessment`):** [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L265-L307) & [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1530-L1587). Active via `OPTIONS_ENABLE_MIDDAY_REASSESSMENT=True` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L117-L119)). Runs once per slot **`10:00`**, **`10:30`**, **`11:30`**, **`12:30` IST** only when flat & not rate-limited (`len(spot_candles) >= 4`, `prior = spot_candles[:-1]`):
  - Switches to `CE` if `bullish_mss` (and not `bearish_mss`): `last_close >= swing_high * 1.0005` (`+0.05%`) OR two consecutive 3m spot closes `> swing_high`.
  - Switches to `PE` if `bearish_mss`: `last_close <= swing_low * 0.9995` (`-0.05%`) OR two consecutive closes `< swing_low`.

#### C. Exit, Stop-Loss & Trailing Logic
- **Initial SL (`compute_initial_sl`):** [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L786-L800):
  $$\text{pct\_cap\_sl} = \text{round}(\text{entry\_price} \times 0.75,\; 2), \qquad \text{structural\_sl} = \text{round}(\min(\min(\text{last\_3\_lows}),\; \text{ema21}) - 0.50,\; 2)$$
  $$\text{initial\_sl} = \max(\text{structural\_sl},\; \text{pct\_cap\_sl}) \quad (\text{capped at } -25\%, \text{ fallback to } \text{pct\_cap\_sl} \text{ if } \ge \text{entry})$$
  $R = \max(0.50,\; \text{round}(\text{entry\_price} - \text{initial\_sl},\; 2))$ ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1849-L1856)).
- **Stage 1 Breakeven (tick):** When `ltp >= entry_price + 1.5 * R`, ratchets `stop_loss >= round(entry_price + 0.30, 2)` (`STAGE1_1.5R_BREAKEVEN`, [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1596-L1615)).
- **Stage 2 Profit Trailing (tick + 3m close):**
  - Arms on tick when `ltp >= entry_price + 2.0 * R` OR `ltp >= entry_price * 1.50` (`+50%`): sets `locked_floor = round(entry_price * 1.25, 2)` if `ltp >= pct25_floor + 0.50` else `round(entry_price + R, 2)` (`STAGE2_TRAILING`, [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1616-L1639)).
  - On each 3m close in `STAGE2_TRAILING`, sets `trail_candidate = round(max(locked_floor, min(prev_2_candle_low, ema9 - 1.50)), 2)` and ratchets `stop_loss = max(stop_loss, trail_candidate)` ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1894-L1903)).
- **Climax Wick Exit:** In `STAGE2_TRAILING`, if `c_close > entry_price * 1.25`, `body > 0`, `upper_wick >= 2.0 * body` and `upper_wick >= 0.50 * candle_range`, arms `climax_trigger_price = c_low` for the next 3m candle; exits `CLIMAX_WICK_EXIT` if that next candle closes `< climax_trigger_price` ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1905-L1955)).
- **Tick Hard Exits, Daily Caps & `13:30 IST` Behavior:**
  - Exits on tick at `STOP_LOSS` (`ltp <= stop_loss`), `TARGET_2X_DOUBLED` (`ltp >= entry_price * 2.00`), or `EOD_SQUARE_OFF` (`now_t >= 15:15`) ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1641-L1648)).
  - At **`13:30 IST`** (`window_end`): stops **only if flat** (`not in_trade and not entry_reconciliation_blocked`) ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L1342-L1350)). An already-open trade continues past `13:30` under normal SL/trailing/2x target management until **`15:15 IST`**.
  - Daily caps: `MAX_TRADES_PER_DAY = 3`, `OPTIONS_DAILY_MAX_LOSS = -₹1,200.0`, `ESTIMATED_CHARGES_PER_TRADE = ₹55.0` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L57-L63)).

---

### 2. Engine 2: Cash Equity Liquidity Sweep V2.1 (`engines/equity_intraday/`)

#### A. Watchlist Screener & Regime
- **Universe & Regime (`select_trending_sensex_stocks`):** Scans `SENSEX_30_SYMBOLS` (30 stocks, [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L78-L85)) in one batched `get_multiquotes`. Computes `index_pct_change = sum(pct_moves) / len(valid_quotes)` $\rightarrow$ `BULLISH` ($\ge +0.30\%$), `BEARISH` ($\le -0.30\%$), or `SIDEWAYS` ([screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L501-L518)). **Regime does NOT restrict trade direction** (`direction = "BOTH"` always; [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L43), [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L518)).
- **Hard Filters ([screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L535-L593)):**
  - Valid `ltp > 0`, `bid > 0`, `ask > 0`, `ask >= bid`, `prev_close > 0`
  - `spread_pct <= 0.10%` (`EQUITY_MAX_SPREAD_PCT`)
  - `ltp <= ₹5,000` (`EQUITY_MAX_LTP`)
  - `gap_pct <= 1.50%` (`EQUITY_MAX_GAP_PCT`, active from `09:08 IST`)
  - **ATR Exhaustion (`is_atr_exhausted`, [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L297-L376)):** Rejects if pre-10:15 move `> 1.5 * ATR14`.
- **Ranking Formula & Output:** Scored by
  $$\text{liquidity\_score} = \text{round}\!\left(\frac{(|\text{pct\_change}| + 0.25) \times \max(\text{rvol},\; 0.5)}{\max(\text{spread\_pct},\; 0.01)},\; 2\right)$$
  where $\text{rvol} = \frac{\text{volume}}{\text{base\_vol} \times \min(1.0,\; \text{elapsed\_min} / 375.0)}$ ([screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L79-L94), [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L551-L552)). Selects Top `4` stocks and caches their prior-day `PDH`/`PDL` (`fetch_top4_pdh_pdl`, [screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/screener.py#L379-L423)).

#### B. Opening Range & Liquidity Levels (`levels.py`)
- **OR Window (`09:15–10:15 IST`):** Tracked by `SymbolLevelEngine` ([levels.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/levels.py#L182-L183), [levels.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/levels.py#L335-L356)), locking `ORH`/`ORL` once `>= 10` bars complete (`MIN_FREEZE_BOX_BARS = 10`) or falling back to observed highs/lows at `10:15`.
- **Level Tiers & Clustering:**
  - **Tier 1:** `PDH`, `PDL`, plus `EQH`/`EQL` formed when swing pivots match within `0.05%` (`eq_cluster_pct`, [levels.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/levels.py#L389-L428)).
  - **Tier 2:** `ORH`, `ORL`.
  - **Tier 3:** `FSH`, `FSL` (5-bar centered fractal `[i-2..i+2]`, confirmed on `i+2` bar close, [levels.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/levels.py#L366-L387)).
  - `cluster_levels` merges nearby levels within `0.08%` (`level_cluster_pct`, [levels.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/levels.py#L218-L262)).
- **Invalidation / Pruning (`_evaluate_mss_invalidation`, [levels.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/levels.py#L457-L539)):** Levels are single-fire (`used`), not time-pruned, and invalidated on `MSS_INVALIDATED`: a close breaking a Tier-1/2 level by `> 0.60%` (`mss_invalidate_pct`) on the trend side of `session_vwap` OR `2` consecutive 3m closes beyond that level sets `mss_high_invalidated` (blocks `SHORT`) or `mss_low_invalidated` (blocks `LONG`).

#### C. Sweep, Reclaim & Entry Execution (`engine.py`)
- **Windows:** Observe `09:15–10:15`; Entry/pending-limit `10:15–13:15` (`EQUITY_WINDOW_END`); Hard flatten `13:30` (`EQUITY_HARD_EXIT`) ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L50-L54)).
- **Sweep & Reclaim ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1370-L1379), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L2138-L2225)):**
  - Sweep overshoot beyond active level must be in **`[0.10%, 0.60%]`** (`EQUITY_SWEEP_MIN_PCT`–`EQUITY_SWEEP_MAX_PCT`); `> 0.60%` marks the level `used` immediately.
  - Reclaim (`_check_reclaim_candle`) is valid on the sweep bar itself (Bar 0) or up to Bars `1..4` (`bars_elapsed >= 4` expires the armed setup). Requires `bar.volume >= 1.0 * Vol_SMA20` (`EQUITY_VOL_SMA_MULT = 1.0`) and close back inside `level.price`.
- **Gates, Order Type & Sizing (`_plan_execution_and_gates`, `compute_cost_adjusted_sizing`):** [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L463-L523), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1381-L1538):
  - Enforces L2 spread `<= 0.10%`, Index Relative Strength gate (`check_index_rs_gate`: `stock_pct - sensex_pct >= 0.0%` for `LONG`, inverted for `SHORT`, neutral allow if index quote unavailable; [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L397-L436)), `initial_sl = sweep_extreme - 0.05` (`LONG`) or `+ 0.05` (`SHORT`), structural SL distance $\le 0.8\%$ (`MAX_STRUCTURAL_STOP_PCT = 0.008`), and structural target room `>= 1.5R` (`EQUITY_MIN_RR = 1.5`, targeting nearest opposing active level).
  - Chooses `LIMIT` at clamped `(open + close) / 2` midpoint if `body_pct > 0.15%`, `ext_pct > 0.20%`, or `room_r_mkt < 1.5R` (TTL `2` bars, cancelled at `13:15`); otherwise `MARKET`.
  - **Sizing:** `effective_risk_per_share = risk_per_share + planned_entry * 0.0012` (`0.12%` cost buffer).
    $$\text{qty} = \min\!\left(\left\lfloor \frac{\min(400,\; \text{remaining\_headroom})}{\text{effective\_risk\_per\_share}} \right\rfloor,\; \left\lfloor \frac{25000}{\text{planned\_entry}} \right\rfloor\right)$$
- **BE / Trailing / Flatten ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L2017-L2055), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L2227-L2313)):**
  - `+1.0R` (tick): moves SL to `entry ± 0.12%` breakeven.
  - `+1.5R` (tick/bar): enters `PROFIT_TRAIL` tracking tighter of `EMA9` vs 2-bar `swing_low`/`swing_high` (closes on bar close breach), or exits immediately on **`CLIMACTIC_EXHAUSTION_EXIT`** if `r >= 1.5`, `bar.volume >= 2.5 * Vol_SMA20`, and bar reaches within `0.05%` of an opposing Tier-1 level.
  - **`13:15` Handover / `13:30` Hard Flatten:** Cancels pending limits and exits loop at `13:15` when flat (`EQUITY_WINDOW_END`); any open trade is flattened at **`13:30 IST`** (`HARD_FLATTEN_1330`). Daily caps: `EQUITY_MAX_TRADES_PER_DAY = 2`, `EQUITY_MAX_DAILY_LOSS = -₹800.0` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L87-L91)).

---

### 3. Engine 3: Liquidity Sweep + VWAP (`engines/liquidity_vwap/`)

#### A. Level Detection & Sweep / Reclaim Rules
- **Tracked Levels ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L29-L33), [liquidity_tracker.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/liquidity_tracker.py#L50-L150)):** `PDH`, `PDL`, `FRESH_SWING_HIGH` (`FSH`), and `FRESH_SWING_LOW` (`FSL`). `FSH`/`FSL` use centered `fractal_lookback_n = 5` (**11-candle window** `[i-5..i+5]`), only marked during `09:30–13:30 IST` ([live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L605)).
- **Sweep Bounds (Fixed Index Points, NOT ATR/% Scaled):** Defined in [models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L78-L89):
  - `sweep_min_points`: **`15.0`** (`SENSEX`), **`5.0`** (`NIFTY`)
  - `sweep_max_points`: **`130.0`** (`SENSEX`), **`45.0`** (`NIFTY`) — enforced in [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1475-L1493) (`MAX_SWEEP_EXCEEDED`).
- **Reclaim Window & Confirmation:** Base reclaim window is **`5`** 1m bars (`sweep_expiry_candles`), extending to **`7`** bars (`sweep_expiry_extended_candles`) if `abs(sweep_extreme - level.price) / level.price >= 0.0005` (`0.05%`) ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L84-L86)).
  - **2-Bar Index Reclaim ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1514-L1520)):**
    - `PE` (high sweep): `prev_candle.is_green and candle.is_red and candle.close < prev_candle.low and candle.close < level.price`
    - `CE` (low sweep): `prev_candle.is_red and candle.is_green and candle.close > prev_candle.high and candle.close > level.price`
  - **Option Strike-Chart VWAP Gate ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1599-L1615)):** There is no spot VWAP; instead it fetches 1m history of the selected option contract and requires `opt_close > opt_vwap` (`ABORT_VWAP`).

#### B. Operating Windows, Why `T01` Entered at `13:35 IST`, Strike Selection & Risk Math
- **IST Windows ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L68-L74), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1347-L1374), [live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L635-L659)):**
  - `09:15–09:30`: `OPENING_COOLDOWN`
  - `09:30–11:30`: **Morning** — evaluates **`PDH`/`PDL` ONLY**
  - `11:30–13:30`: **Midday** — marks `FSH`/`FSL` fractals **with zero entries allowed** (`allowed_liq` empty; morning sweeps expired at `11:30`)
  - `13:30–14:45`: **Afternoon** — unlocks **`FSH`/`FSL` entries** and runs one-time **`13:30` MSS pruning** (`prune_opposite_levels_on_mss`, invalidating counter-MSS `FSH`/`FSL` levels when prior spot MSS `0.05%` / 2-close break exists)
  - `14:45`: Entry cutoff (all sweeps expired)
  - `15:15`: `HARD_SQUAREOFF_1515`
  - **Why `T01` Entered at `13:35 IST`:** `FSH`/`FSL` levels created earlier were blocked during the `11:30–13:30` Midday marking blackout; the moment `13:30` opened the Afternoon window, the swept `FSH` level became tradable and completed its 2-bar reclaim/option-VWAP sequence into the `13:35` entry.
- **Strike Selection (`select_option_strike_in_capital_band`):** Picks the **closest-to-ATM** strike (`CE`: lowest strike $\ge \text{round\_atm}$; `PE`: highest strike $\le \text{round\_atm}$, falling back through all strikes sorted by `|strike - round_atm|`) whose lot cost `ltp * qty` fits inside `[₹4,000, ₹5,500]` (or `[₹1,500, ₹2,500]` on `IS_EXPIRY_DAY=TRUE`) ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L236-L340)).
- **Risk, Chase Guard, `SL` & `Target` (`3R`) Math ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1620-L1705)):**
  - $\text{idx\_stop} = \text{sweep\_extreme} \pm \text{sl\_wick\_buffer}$ (`10.0` pts `SENSEX`, `3.0` pts `NIFTY`)
  - $\text{idx\_risk} = \max(|\text{idx\_stop} - \text{candle.close}|,\; 5.0)$
  - **0.50 Delta Proxy:** $\text{opt\_risk} = \text{round}(\text{idx\_risk} \times 0.5,\; 2)$
  - **Chase Guard (`ABORT_CHASE_GUARD`):** Aborts if `opt_risk / opt_ltp > 0.25` (`max_chase_pct = 0.25`)
  - $\text{option\_sl} = \text{round}(\text{fill\_price} - \text{opt\_risk},\; 2)$, $\text{option\_target} = \text{round}(\text{fill\_price} + 3.0 \times \text{opt\_risk},\; 2)$
  - *Verification on `T01`:* `entry = 260.0`, `sl = 211.24` $\implies$ `opt_risk = 48.76` (`-18.75%`, corresponding to `97.52` index risk pts) $\implies$ `target = 260.0 + 3 * 48.76 = 406.28` (`+56.26%`, `3.0R`).
- **BE, Trailing & Daily Caps ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L2099-L2134)):**
  - **+1.5R Cost-to-Cost Breakeven (`BREAKEVEN_ARMED_1_5R`):** Sets `option_sl = option_entry` when `curr_ltp >= option_entry + 1.5 * risk_per_unit`.
  - **No step-trailing beyond BE & no partial profit booking:** Position holds cleanly until `BREAKEVEN_STOP` / `FULL_STOP_LOSS` (triggered by **either** `curr_ltp <= option_sl` **or** index 1m candle breaching `index_stop_level`), `TARGET_3R_HIT` (`curr_ltp >= option_target`), or `HARD_SQUAREOFF_1515`.
  - **Daily Halts:** Stops for the day (`DAILY_HALT`) at **`2` full SLs** (`max_daily_full_sls`), **`3` trades** (`max_daily_trades`), or **`-₹1,200.0`** realized P&L (`OPTIONS_DAILY_MAX_LOSS`, `₹55`/trade charges) ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L98-L114), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1326-L1344)).

---

### 4. Cross-Engine Overlap & Portfolio Risk Check (`config.py` + `morning_launch.py`)

- **Three Independent Subprocesses in `algo_sess0`:** [morning_launch.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/morning_launch.py#L113-L173) spawns 3 isolated `tmux` windows (`options`, `equity`, `liq_vwap`), each running its own state/telemetry files:
  - Engine 1: `logs/options_momentum_state.json`, `logs/v3_telemetry.jsonl` ([engines/options_momentum/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L38-L41))
  - Engine 2: `logs/equity_sweep_state.json`, `logs/equity_sweep_telemetry.jsonl` ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L113-L115))
  - Engine 3: `logs/liquidity_vwap_state.json`, `logs/liquidity_vwap_telemetry.jsonl` ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L117-L122))
- **Simultaneous Underlying / Opposite-Direction Exposure (`Options` vs `LIQ_VWAP`):** Both Engines 1 and 3 use the identical `MIN_DTE = 2` / `PRIMARY_INDEX = "SENSEX"` / `FALLBACK_INDEX = "NIFTY"` selection rules ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L24-L29)) and **share ZERO cross-engine position lock, mutex, or directional coordination**:
  - From **`09:30–11:30`** (before Engine 1 stops at `13:30` if flat, or up to `15:15` if Engine 1 holds an open trade), both can run simultaneously on **`SENSEX`** (or `NIFTY`), holding **same-direction exposure** (doubling net delta to `2` lots = ₹8,000–₹11,000 capital deployed) OR **opposite-direction exposure** (`Options Momentum` holding `PE` while `LIQ_VWAP` buys `CE` on a `PDL` sweep+reclaim, paying 2x `₹55` charges + spread). Note: they are unlikely to hit the *exact* same contract string only because Engine 1 selects OTM $\ge 1$ step (`screener.py:269`) while Engine 3 prefers closest-to-ATM inside the same `[₹4,000, ₹5,500]` band, though on higher-IV days both bands can overlap.
- **Aggregate Daily Loss Envelope (No Shared Portfolio Circuit Breaker):**
  - Engine 1 (`OPTIONS_DAILY_MAX_LOSS`): **`-₹1,200`** ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L61-L62))
  - Engine 2 (`EQUITY_MAX_DAILY_LOSS`): **`-₹800`** ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L90))
  - Engine 3 (`daily_max_loss` initialized from `OPTIONS_DAILY_MAX_LOSS`): **`-₹1,200`** ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L98-L100))
  - **Combined Worst-Case Portfolio Drawdown:** **`₹1,200 + ₹800 + ₹1,200 = ₹3,200`** (plus any slippage beyond SL on an open final trade, since daily loss caps stop *subsequent* entries after loss realizes — only Engine 1 enforces a pre-trade `OptionsRiskHeadroomGuard`, while Engine 3 only checks `daily_realized_pnl <= -1200` already realized). There is no cross-engine combined P&L kill-switch.

---

### Summary of Key BA Risks / Nuances to Note Before Locking Baseline
1. **Unlinked Capital & Loss Caps Across Engines:** Worst-case combined drawdown is **`-₹3,200/day`**, and `LIQ_VWAP` has no pre-trade headroom guard (e.g., if already down `-₹700`, a full `-₹1,100` SL can overshoot `-₹1,200` to `-₹1,800` before `DAILY_HALT` triggers).
2. **`LIQ_VWAP` Fixed-Point Sweep Bounds:** `sweep_min/max_points` (`15–130` `SENSEX`, `5–45` `NIFTY`) are static constants in [models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L78-L83), unlike Equity V2.1's `%`-based `0.10%–0.60%`, so effective `%` sensitivity shifts as index level changes (at `85,000` `SENSEX`, `130` pts = `0.153%`).
3. **Options V4.0 No-Depth Fallback (`OPTIONS_ALLOW_NO_DEPTH_FALLBACK=True`):** Screener ([screener.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py#L684-L697)) still rejects `NO DEPTH` contracts when building the 4-strike morning ladder (`all_valid`), whereas runtime ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L699-L701)) allows `NO_DEPTH_LTP_ONLY`. If OpenAlgo WS multiquotes lack L2 bid/ask at `09:15`, `screen_strikes` returns `[]` and falls back to hardcoded `config.CANDIDATE_STRIKES` (`NIFTY01DEC26...`), which should be verified in tomorrow's pre-market run. *(Note: active pre-market timer `task-2009` remains scheduled undisturbed for `2026-12-09 08:57 IST`.)*
---
