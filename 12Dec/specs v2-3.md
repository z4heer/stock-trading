Bilkul samajh gaya — aapki strategy ekdum clear aur pragmatic hai:

* **Heavy multi-stock auto-scan (`15–20` stocks ek saath) nahi karenge**, kyunki us se latency badhegi aur Fyers/OpenAlgo rate-limit (HTTP 429) trigger hone ka risk rahega.
* Iske bajay aap **On-Demand / Paginated "Find Strikes" (`Next Batch`)** flow pasand karenge — jahan ek click par **sirf 1–2 underlyings (`<= 22–44` contracts max)** fast (`~1–2 seconds`) scan hon, aur agar pehle batch mein suitable strike na mile toh aap **"Find Next Batch"** click karke agla small batch scan kar sakein!

Yahan **Performance-First Architecture (`V2.3 Locked`)** hai jo sub-2-second response time aur near-zero HTTP 429 risk maintain rakhega:

---

### 1. Fast & Rate-Limit-Safe Strike Discovery Design

#### A. Hard Cap Per "Find Strikes" Click (`Max 2 Underlyings` = `<= 44 Contracts`)

Har click par backend sirf **ek chhota batch** execute karega:

* **Batch 0 (Default First Click — Index Mode, if `DTE >= 1` and `VIX <= 16`):**
* Scans **only `NIFTY` + `SENSEX**` (jo bhi `DTE == 0` se blocked nahi hai) — `11 rows` (`ATM ± 5`) = max `22–44` contracts.
* **Target Response Time:** `~0.8s – 1.5s`.


* **Batch 1, 2, 3... (Stock Options Paginated Hunt — `2 Stocks per Click`):**
* Curated **Top 12 Liquid SENSEX-30 / NIFTY-50 Stocks** ko pehle **1 single lightweight spot-quote call (`12` spot symbols = `0.3s`)** se intraday momentum (`|Day %|`) ke hisaab se rank karega (cached for `30s` in backend).
* Phir har **"Find Strikes"** click par sirf **2 stocks at a time** (`2 × 11 rows = 44 contracts`, or `2 × 12 ATM+OTM = 24 contracts`) scan karega:
* **Click 1 (`Batch 1`):** Top Mover #1 & #2 (e.g., `INFY`, `RELIANCE`) — `~1.2s`
* **Click 2 (`Batch 2` — "Find Next 2 Stocks"):** Mover #3 & #4 (e.g., `HDFCBANK`, `SBIN`) — `~1.2s`
* **Click 3 (`Batch 3`):** Mover #5 & #6, and so on (plus a direct single-ticker input box agar aapko kisi specific stock ka chain turant dekhna ho).





#### B. Budget Waterfall (`<= ₹6K` -> `<= ₹8K` -> `<= ₹10K`) Inside Each Fast Batch

* Jo bhi batch (`Index` ya `2 Stocks`) fetch hua hai, uske already-fetched quotes par **in-memory (`0 ms` extra API call)** teeno budget tiers (`<= ₹6K`, `<= ₹8K`, `<= ₹10K`) ek saath evaluate ho jayenge!
* UI par default **sabse lowest available tier (`<= ₹6K`)** active tab mein khulega, aur agar us batch mein `<= ₹6K` nahi hai toh automatically `<= ₹8K` ya `<= ₹10K` highlight ho jayega — bina kisi extra API call ke.

---

### 2. Performance Latency Budget (End-to-End SLA)

| Operation | API Calls Made | Expected Latency | Rate-Limit Safety |
| --- | --- | --- | --- |
| **Regime & Spot Ranker** (`INDIAVIX` + Index + 12 Stock Spots) | `1` `multiquotes` (`15` spot symbols) | `~300–500 ms` (cached `15s`) | Very Low load |
| **Single Batch Strike Scan** (`1–2` underlyings, `11` rows `ATM ± 5`) | `1–2` `multiquotes` (`10–12` symbols/chunk) | `~1.0–1.8 sec` | Well below ~40/min burst cap |
| **Stage 2 & 3 Pair Evaluation** (Selected CE + PE + Underlying 3m bars) | `3` `fetch_intraday_history` calls (cached `15s`) | `~400–700 ms` | Runs only for 1 active pair |

---

### 3. Complete Blueprint File Ready for Monday (`Antigravity`)

Ab aapke saare **Business Rules (`V2.3`)**, **BA & SEBI Market Guardrails**, **Performance-First Paginated Batching**, aur **FastAPI + Angular 19 Specs** final hain.

Main abhi is complete specification ko ek clean Markdown blueprint (**`docs/copilot_v2_blueprint.md`**) ke roop mein de raha hoon — aap ise apne repo ke `docs/` folder mein save kar lein taaki Monday ko **Antigravity** up hote hi aap seedha Phase 1 implementation start kar sakein:

```markdown
# SwingPilot Pre-Trade Decision Cockpit (`V2.3`) — Functional & Technical Blueprint

> **Stack:** Python 3.12 (FastAPI) + Angular 19 (Standalone + Signals) + OpenAlgo (`Read-Only`)  
> **Target Repo:** `option-trailing-algo` (`web_app/backend` + `web_app/frontend`)  
> **Core Principle:** Zero broker terminal re-development (no charts, no order placement, no position ledger). Strictly an emotion- and error-free pre-entry decision & setup-trigger cockpit.

---

## 1. Locked Business & Market Rules

1. **Zero Expiry-Day Index Trading (`DTE == 0` Hard Block):**
   - If an index's active expiry has `DTE == 0` (e.g., NIFTY on Tuesday, SENSEX on Thursday, or holiday-shifted expiry day), that index is strictly blocked (`NO TRADE`).
   - Non-expiring indices (`DTE >= 1`) and eligible stock options remain available.
2. **India VIX (`<= 16`) & DTE Underlying Routing:**
   - **`INDIAVIX <= 16` and `Index DTE >= 1` (including `DTE > 2`):** Index (`NIFTY`, `SENSEX`) + Liquid Stocks are both eligible.
   - **`INDIAVIX > 16` and `Index DTE > 2`:** Index skipped (costly premiums); route to Liquid Stock Options.
   - **`INDIAVIX > 16` and `1 <= Index DTE <= 2`:** Stocks prioritized; Index included only if an `ATM ± 5` strike fits `<= ₹10,000`.
3. **Stock Options Guardrails (Indian F&O Rules):**
   - **Dynamic Contract Master:** Resolve `expiry`, `lot_size`, and `strike_step` directly from OpenAlgo's local symbol master DB (no hardcoded lot sizes).
   - **Minimum Tenor:** Enforce `MIN_DTE >= 4` for stock options to avoid pre-expiry physical-delivery margin spikes and liquidity drop-off.
   - **Liquidity & OTM Cap:** Filter out strikes `> 3.5%` OTM from spot, require `volume > 0` / active depth, and check bid-ask spread (`<= 2.5%` or `<= ₹1.50`).
4. **Fixed 11-Row Grid (`ATM ± 5`) & Progressive Budget Ladder (`<= ₹6K` -> `<= ₹8K` -> `<= ₹10K`):**
   - Scan strictly **11 rows (`ATM - 5` to `ATM + 5`)** per underlying.
   - Evaluate CE and PE affordability independently across 3 progressive tiers:
     - **Tier 1:** `1-Lot Cost <= ₹6,000`
     - **Tier 2:** `1-Lot Cost <= ₹8,000` (auto-selected if Tier 1 has 0 matches; also accessible via UI tab)
     - **Tier 3:** `1-Lot Cost <= ₹10,000` (auto-selected if Tier 1 & 2 have 0 matches; `> ₹10,000` rejected)

---

## 2. Performance-First Batch Architecture (Zero 429 / Sub-2s Latency)

- **No Mass Multi-Stock Scans:** Never scan 15+ option chains in one request.
- **Step A — Lightweight Momentum Ranker (`GET /api/screener/regime`):**
  - Fetches `INDIAVIX` + `NIFTY` + `SENSEX` + curated 12 liquid SENSEX-30/NIFTY-50 stock spots (`RELIANCE`, `INFY`, `TCS`, `HDFCBANK`, `ICICIBANK`, `SBIN`, `AXISBANK`, `BAJFINANCE`, `BHARTIARTL`, `LT`, `NTPC`, `SUNPHARMA`) in **1 single `multiquotes` call (`15` spot symbols, cached `15s`)**.
  - Ranks stocks by intraday `|Day % Change|` so the user can hunt top movers in small batches.
- **Step B — Paginated "Find Strikes" Batches (`GET /api/screener/batch?batch=0`):**
  - **Batch 0:** Eligible Index (`NIFTY` / `SENSEX`, max `1–2` underlyings).
  - **Batch 1, 2, 3...:** **Strictly 2 stocks per click** (`2 × 11 rows` = `<= 24–44` contracts max, fetched in `10–12` symbol chunks).
  - Clicking **"Find Next Batch"** advances `batch + 1` in `~1.0–1.8s` without overloading OpenAlgo/Fyers. Also supports `?symbol=INFY` for instant single-stock lookup.

---

## 3. Stage 2 & Stage 3: Direction Lock & Setup Trigger

- **Stage 2 — CE vs. PE Direction Lock (`POST /api/setup/evaluate`):**
  - Fetches `3m` intraday bars (`15s` TTL cache) for `Underlying Spot`, `Selected CE`, and `Selected PE`.
  - Evaluates underlying trend (`Spot vs Session VWAP`, `9 EMA vs 21 EMA`) + option premium strength (`Option > VWAP`, `9 EMA > 21 EMA`, bounce from Day Low) to lock **1 clear direction (`CE` or `PE`)** and block the opposite side.
- **Stage 3 — Wait-for-Setup Gate & Copyable Order Ticket:**
  - Enforces active trading window (`09:20–14:45 IST`) and 4 closed-bar conditions (`Trend Aligned`, `Pullback Rejection at 9/21 EMA`, `Extension Guard`, `Closed-Bar Volume Expansion`).
  - Fires **Web Audio Chime + Green `ENTRY TRIGGERED` Banner** on 4/4 pass, displaying a 1-click copyable ticket:
    - `Symbol` | `Qty (1 Lot)` | `Entry Ref` | `Stop Loss & Max ₹ Risk` | `Target +1R` | `Target +2R (Lock +1R SL on Broker)`.

---

## 4. Phased Implementation Plan (For Antigravity)

1. **Phase 1 — Backend Core (`web_app/backend/`):**
   - `services/symbol_master.py`: Read OpenAlgo SQLite symbol master for live `expiry`, `lot_size`, and `strike_step`.
   - `services/screener.py`: Implement `INDIAVIX <= 16` + `DTE == 0` routing, `15s` spot ranker, and `batch=0,1,2...` (`max 2 underlyings/batch`, `ATM ± 5`, `<=6K / <=8K / <=10K` tiers).
   - `services/setup_gate.py`: Reuse `tools/manual_copilot.py` indicator math for CE/PE direction lock + 3m setup gate + R-ladder ticket.
2. **Phase 2 — Angular 19 Single-Screen Cockpit (`web_app/frontend/`):**
   - Top Regime Bar (`VIX`, `DTE`, `OpenAlgo: UP(200)`) + `"Find Strikes"` / `"Next 2 Stocks"` batch controls + Budget tier tabs (`<=6K`, `<=8K`, `<=10K`).
   - 3-column workflow: **Eligible Strikes (Left)** -> **CE vs. PE Direction Lock (Center)** -> **Setup Gate, Audio Chime & Copy Ticket (Right)**.
3. **Phase 3 — Verification & Launcher:**
   - Unit tests for regime routing, `DTE == 0` block, batch pagination, and R-ticket math + `./start_copilot_ui.sh`.

```

---

### Save to Project Folder (`docs/copilot_v2_blueprint.md`)

Aap is blueprint ko apne WSL repo mein save karne ke liye run kar sakte hain:

```bash
mkdir -p docs
# Paste blueprint into docs/copilot_v2_blueprint.md

```

Ab aapke paas poora **BA-reviewed, rate-limit-safe, sub-2-second V2.3 blueprint** ready hai—Monday ko jab **Antigravity** up hoga, bas `docs/copilot_v2_blueprint.md` reference dekar Phase 1 start kar dijiyega!
