Bilkul clear hai—aapka core problem statement aur product boundary ab 100% sharp ho gaya hai. Broker terminal (Sahi / Zerodha / Fyers) par jo cheezein pehle se milti hain (charts, order entry, SL/target modification, P&L ledger), unhe **re-develop nahi karenge**.

Is app ka ek hi mission hoga: **Pre-Entry Decision Cockpit** — jo aapke **₹5,000 se ₹10,000** ke 1-lot capital constraint aur India VIX regime ke hisaab se:

1. **Right Underlying & Affordable Strike Pair (Index + SENSEX-30/NIFTY-50 Liquid F&O Stocks)** select kare,
2. **Shortlisted CE vs. PE Pair mein Right Direction** lock kare, aur
3. **Closed-Bar Entry Setup** milne par ek **Ready-to-Execute Order Ticket (Entry, SL, +1R, +2R)** de—jise aap seedha broker terminal par place karke wahan manage kar sakein.

---

## 1. Redesign: 3-Stage Emotion- & Error-Free Pre-Trade Workflow

### Stage 1: Regime-Aware Underlying & Affordable Strike Selector (`₹5K–₹10K` Budget)

Jab India VIX high hota hai toh SENSEX/NIFTY ATM/near-OTM options `₹12K–₹20K+` per lot pahunch jaate hain, jisse aapka budget break hota hai ya aapko deep-OTM lena padta hai. Isliye Stage 1 automatically **Index + Liquid F&O Stocks (SENSEX-30 / NIFTY-50)** dono ko scan karega:

* **Auto India VIX Check (`INDIAVIX`):**
* **Normal VIX (`<= 15`):** Index (`NIFTY` / `SENSEX`) + Liquid Stocks dono eligible.
* **Elevated / High VIX (`> 15`):** UI automatically banner dikhayega: *"High VIX Regime — Index Premiums Costly; Prioritizing Affordable SENSEX-30 / NIFTY-50 Liquid Stock Options (`₹5K–₹10K` 1-Lot Band)"*.


* **How Stock Options Work Under Fyers Rate Limits (No 429):**
* Poora F&O universe scan nahi karenge—sirf aapki curated **Liquid F&O Watchlist (`15–20` top SENSEX-30 / NIFTY-50 stocks)** jaise `INFY`, `RELIANCE`, `TCS`, `HDFCBANK`, `ICICIBANK`, `SBIN`, `BAJFINANCE`, `BHARTIARTL`, `LT`, `AXISBANK`, `NTPC`, `SUNPHARMA`, `M&M`, `TATAMOTORS`, `WIPRO`.
* **2-Step Smart Filtering (Rate-Limit Safe):**
1. **Step 1A (1 single `multiquotes` call for 15–20 stocks):** Sirf un stocks ka spot LTP + Day % Change + Volume fetch hoga. Top **3–4 intraday movers** (jisme actual momentum hai, flat stocks nahi) filter honge.
2. **Step 1B (1 batched `multiquotes` call for top 3–4 movers):** OpenAlgo symbol master / contract cache se unke active monthly expiry ke **ATM & 1-step OTM CE/PE** (`~12–16` contracts total) fetch karke `1-Lot Cost = LTP × Lot_Size` calculate hoga.




* **Eligibility Filter (`₹5,000 <= 1-Lot Cost <= ₹10,000`):**
* Sirf wahi **CE/PE strike pairs** shortlisted honge jinka 1-lot cost aapke `₹5K–₹10K` budget ke andar hai aur spread/liquidity healthy hai.
* **Output:** Top 3–5 **Eligible Underlying + CE/PE Strike Pairs** (e.g., `INFY 1220 CE / 1200 PE @ ₹7,200/lot` ya `NIFTY 25950 CE / 25850 PE @ ₹8,800/lot`). User 1 click mein pair select karke Stage 2 mein bhejega.



---

### Stage 2: Comparative CE vs. PE Direction Engine (Eliminating Bias & Guessing)

Shortlisted pair (e.g., `INFY 1220 CE` vs `INFY 1200 PE`) select hote hi app **both underlying structure + option premium structure** ko side-by-side compare karega:

* **Layer 1 — Underlying Direction Gate (3m Chart):**
* Underlying spot `Session VWAP` ke upar hai ya neeche?
* `9 EMA > 21 EMA` (Bullish -> **CE favored, PE blocked**) ya `9 EMA < 21 EMA` (Bearish -> **PE favored, CE blocked**)?
* Agar underlying VWAP ke around flat/choppy hai → **`NO DIRECTION / WAIT`**.


* **Layer 2 — Option Premium Strength Comparison (Selected CE vs. Selected PE):**
* Side-by-side scorecard:
* **Premium > Option VWAP** (`PASS` / `FAIL`)
* **Option 9 EMA > 21 EMA** (`PASS` / `FAIL`)
* **Relative Strength:** Kaunsa side session Day Low se cleanly bounce karke higher-low bana raha hai, aur kaunsa side VWAP ke neeche bleed kar raha hai.




* **Verdict Output:**
* Screen par sirf **ek winning side highlight** hoga (e.g., **`FOCUS: INFY 1220 CE | PE BLOCKED`**) — taaki aap dono side dekh kar confuse na hon.



---

### Stage 3: Wait-for-Setup Gate & Exact Order Ticket (Trigger Before Broker Entry)

Direction lock hone ke baad aap **FOMO / early entry** na lein, isliye Stage 3 ek strict **"ARMED -> TRIGGERED"** state machine chalayega (har 3m candle close par auto-check + audio chime alert):

* **4-Point Entry Setup Gate (Pullback-Rejection Continuation):**
1. **Trend Aligned:** Option `Close > VWAP` and `9 EMA > 21 EMA`.
2. **Pullback & Rejection:** Price ne `9 EMA` / `21 EMA` zone ko test karke bullish rejection candle close ki.
3. **Not Chasing (`Extension Guard`):** `9 EMA` se extension max threshold ke andar hai (`Ext% <= cap`).
4. **Closed-Bar Volume Confirmation:** Closed 3m candle volume `>= Volume SMA20` threshold.


* **State Banner:**
* Jab tak 4 mein se koi bhi condition pending hai: **`WAITING FOR SETUP (3/4 Ready — Wait for 3m Candle Close)`** (chime silent).
* Jaise hi 4/4 conditions closed 3m bar par pass hoti hain: **Audio Chime + Green Banner: `ENTRY TRIGGERED — EXECUTE ON BROKER TERMINAL**`.


* **One-Click Pre-Calculated Execution Ticket (No Manual Math Errors):**
* **Contract:** `INFY26DEC1220CE` (`Qty: 400 / 1 Lot`)
* **Entry Reference:** `₹18.40` (`1-Lot Cost: ₹7,360`)
* **Stop Loss (Swing Low / EMA21):** `₹14.80` (`-3.60 pts` | `-19.5%` | **Max Risk: `₹1,440**`)
* **Target `+1R`:** `₹22.00` (`+₹1,440`)
* **Target `+2R` (Lock `+1R` SL on Broker):** `₹25.60` (`+₹2,880`)
* **Copy Ticket Button:** Ek click mein symbol + SL + `+1R` + `+2R` copy ho jayega; aap broker app (Sahi / Zerodha / Fyers) par order place karke wahan GTT/SL aur trailing manage kar lenge.



---

## 2. What We Explicitly Exclude (Zero Re-Development)

| Feature | Where Handled | Why Excluded from Our App |
| --- | --- | --- |
| Candlestick charts & drawing tools | **Broker Terminal (Sahi / TradingView)** | Already best-in-class; building charts wastes effort. |
| Order placement, modification, square-off | **Broker Terminal** | Keeps our app 100% read-only and bug/slippage-free. |
| Live position trailing & broker P&L ledger | **Broker Terminal** | Ticket already gives exact `SL`, `+1R`, and `+2R` numbers to set on broker. |

---

## 3. Updated Technical Specs (FastAPI + Angular 19)

### A. Backend (`web_app/backend/` — Python 3.12 + FastAPI)

Existing `tools/chain_snapshot.py` aur `tools/manual_copilot.py` ko extend karke 3 clean backend services banenge:

1. **`symbol_master_service.py` (New — Enables Stock Options):**
* OpenAlgo ke local SQLite/symbol master (`openalgo` database ya OpenAlgo `search`/`symbol` endpoint) se `NIFTY`, `SENSEX`, aur curated `SENSEX-30 / NIFTY-50` F&O stocks ke liye auto-resolve karega:
* Active expiry (`MIN_DTE >= 2` for index; nearest monthly expiry with `DTE >= 2` for stocks),
* Exact `lot_size` (e.g., `INFY=400`, `RELIANCE=500`, `SENSEX=20`, `NIFTY=65`),
* Exact `strike_step` (instrument chain se auto-detected).




2. **`screener_service.py` (Extends `chain_snapshot.py`):**
* `GET /api/screener/eligible-pairs?budget_min=5000&budget_max=10000&mode=auto`
* Checks `INDIAVIX`, scans Index + top intraday-moving liquid F&O stocks in 2 rate-limit-safe batched calls (`<= 20` symbols/batch), filters `5000 <= (LTP * lot_size) <= 10000`, aur ranked CE/PE pairs return karta hai.


3. **`setup_hunter_service.py` (Extends `manual_copilot.py`):**
* `POST /api/setup/evaluate-pair` → Shortlisted CE & PE pair ke liye underlying direction + option VWAP/EMA/Volume setup check + exact `SL`, `+1R`, `+2R` ticket compute karta hai (with `3s` TTL cache).



### B. Frontend (`web_app/frontend/` — Angular 19 Single-Screen Cockpit)

Multi-page clutter ki jagah **1 Single-Screen 3-Column / 3-Step Flow**:

* **Top Bar:** `INDIA VIX` badge + Regime (`Index + Stocks` vs `High VIX: Stocks Priority`) + `OpenAlgo: UP(200)` + Budget filter (`₹5K – ₹10K`).
* **Left Panel (Step 1 — Eligible Pairs):** Ranked affordable CE/PE pairs (Index + Liquid Stocks) with `1-Lot Cost` and `Day Low`. Click to select.
* **Center Panel (Step 2 — CE vs. PE Direction):** Side-by-side comparison + Winning Direction highlight (`CE` or `PE`).
* **Right Panel (Step 3 — Setup Gate & Order Ticket):** Live `WAITING (3/4)` vs `TRIGGERED (4/4)` status + Audio Alert toggle + Copyable `Entry / SL / +1R / +2R` ticket.

---

## 4. Updated Implementation Plan (Ready for Tomorrow / Monday with Antigravity)

* **Phase 1 — Stock Option Master + Screener Service (Backend):**
* OpenAlgo symbol master se stock options (`lot_size`, `strike_step`, `monthly expiry`) auto-resolver banana + `₹5K–₹10K` budget filter test karna (`tools/chain_snapshot.py` V2 + FastAPI `/api/screener/eligible-pairs`).


* **Phase 2 — Direction & Setup Gate API (Backend):**
* `/api/setup/evaluate-pair` endpoint jo CE vs. PE compare karke closed-bar setup gate aur `SL / +1R / +2R` ticket return kare.


* **Phase 3 — Angular 19 Single-Screen Cockpit (Frontend):**
* 3-panel layout + browser Web Audio chime alert when `WAITING -> TRIGGERED` fires + 1-click Copy Order Ticket.



---

### Aaj Ke Liye Confirmation

1. **Liquid Stock Universe:** Kya hum initial stock options list mein **SENSEX-30 ke top 15 liquid F&O stocks** (`RELIANCE`, `INFY`, `TCS`, `HDFCBANK`, `ICICIBANK`, `SBIN`, `AXISBANK`, `BAJFINANCE`, `BHARTIARTL`, `LT`, `NTPC`, `SUNPHARMA`, `M&M`, `TATAMOTORS`, `WIPRO`) rakhein (plus optional custom ticker search box)?
2. Kya main is updated **V2 Product & Technical Blueprint** ko ek clean Markdown file (`docs/copilot_v2_blueprint.md`) mein save karne ke liye generate kar doon taaki kal/Monday Antigravity ke saath aap seedha Phase 1 code start kar sakein?
