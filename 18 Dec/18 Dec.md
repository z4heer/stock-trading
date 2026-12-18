Bohot crystal-clear data mila hai. **`SENSEX24DEC2682300PE` (`2026-12-18`)** ka complete post-mortem:

### 1. Exact Trade Breakdown (`v3_paper_trades_log` + `v3_telemetry.jsonl`)

| Metric | Value | Notes |
| --- | --- | --- |
| **Symbol / Qty** | `SENSEX24DEC2682300PE` / `20` (1 lot) | OTM rotate up from `82400PE` (`₹276.15 > ₹275.00`) |
| **Entry** | `09:33:01 IST` @ **`₹237.95`** | 3m close `240.10 > 228.50`, VWAP `230.66`, Vol `2.49x`, Spread `0.40%` |
| **Initial SL / R** | **`₹202.25`** (`R = 35.70 pts` / `₹714`) | Structural SL active (25% cap was `₹178.46`) |
| **Highest Price (MFE)** | **`₹270.20`** (`+32.25 pts` / **`+0.90R`** / **`+13.55%`**) | Peak unrealized ≈ **`₹+645.00`** |
| **1.5R BE Trigger** | `₹291.50` (`+53.55 pts`) | Missed by `21.30 pts` — SL never moved to BE |
| **Exit** | `09:54:55 IST` @ **`₹201.35`** (`-36.60 pts`) | Slippage `0.90 pts` below `202.25` |
| **Gross / Charges / Net** | `₹-732.00` / **`₹55.00`** / **`₹-787.00`** | `EST_ROUNDTRIP_CHARGES_RS = 60.0` assumption spot-on |

### 2. Three Key Observations

1. **Execution & Guards Clean:**
* `09:30:01` candle properly rejected (`BEARISH_OR_DOJI_CANDLE`, `NO_DEPTH_LTP_ONLY`).
* `09:33:01` candle had all confluences + tight spread (`0.40%`).


2. **Telemetry Bug Caught (`mfe_r` / `mae_r`):**
* `options_momentum_state.json` aur `v3_paper_trades_log.csv` ne `highest_price = 270.2` correctly track kiya (`+0.90R`), **lekin** `v3_telemetry.jsonl` ke `POSITION_CLOSED` event mein `"mfe_r": 0.0, "mae_r": 0.0` log hua hai.


3. **Rule Observation (Not a Bug, Just Data):**
* Trade **`+0.90R` (`₹+645`)** tak gaya, par `1.5R BE` (`₹291.50`) trigger se pehle reverse hoke `INITIAL_SL` (`₹202.25`) hit ho gaya.
* `ext_pct: +7.44%` (already extended above 9EMA/VWAP after the `09:30` drop). Agar sirf 1 trade hai, abhi rule change mat karo — **pehle 10–20 trades ka MFE distribution collect karo**.



---

### 3. SwingPilot V3.x Next Enhancement Plan (Isolated in `web_app/`)

| Priority | Version | Feature | Why Now? |
| --- | --- | --- | --- |
| **1 (Recommended)** | **V3.1** | **EOD Archive & Trade Post-Mortem Tab** (`web_app/backend/routers/journal.py` + Angular tab) | Directly reads `logs/eod_archive/<date>/` (`trades/`, `telemetry/`, `broker_snapshot.json`), computes true **MFE (`highest_price - entry`) / R** even when telemetry logs `0.0`, shows `Gross vs Charges vs Net`, and tracks **429 rate-limit count**. |
| **2** | **V3.2** | **Manual Strike, DTE Filter & Friction % Guard** (`web_app/frontend/` + `risk_math.py`) | Quick DTE filter + manual strike override + explicit **Charges-to-1R Drag %** badge (e.g., today `₹55 / ₹714 = 7.7%`). |
| **3** | **V3.3** | **Intraday Pullback-Rejection Checklist** | `1m → 3m` shift helper, `+1R` lock at `+2R` reminder, NIFTY/SENSEX max SL % badge in Column 2. |

Batao: **V3.1 (EOD Archive & Trade Post-Mortem Tab)** pehle design/build karein (weekend/off-market work), ya `options_momentum` ke `mfe_r` telemetry logging ke liye bhi ek chhota fix note karke rakhein?
