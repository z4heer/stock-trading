## 1
Haan, **Fyers engine ko extra REST load diye bina** aap bilkul manual trade ke liye stock options dekh aur trade kar sakte hain — iske **2 safe tarike** hain (ek zero-REST broker/chart route, aur ek ultra-lightweight OpenAlgo route):

---

### Option 1: Zero-REST Route (100% Fyers Quota Safe — Best During `algo_sess0`)

Kyunki `algo_sess0` abhi OpenAlgo/Fyers REST + WebSocket share kar raha hai, **0 REST calls** ke saath aap seedha apne **broker terminal (Sahi / Zerodha Kite / Fyers Web)** par yeh workflow chala sakte hain:

1. **Top Intraday Movers Check (Broker Marketwatch / NSE Movers):**
* Liquid SENSEX-30 / NIFTY-50 stocks (`RELIANCE`, `INFY`, `TCS`, `HDFCBANK`, `ICICIBANK`, `SBIN`, `AXISBANK`, `BAJFINANCE`, `BHARTIARTL`, `LT`, `NTPC`, `SUNPHARMA`) mein dekhein kaunsa stock aaj **> 1.2%–1.5% directional move** + **Session VWAP ke ek side (`9 EMA > 21 EMA` ya `< 21 EMA`)** par clean trend kar raha hai.


2. **Broker Option Chain par `<= ₹6K – ₹10K` Filter (`29 DEC 2026` Monthly Expiry, 15 DTE):**
* Jo stock move kar raha hai, uski **December monthly expiry (`29DEC26`, 15 DTE — physical settlement window se kaafi door)** ka option chain kholein.
* **ATM ya 1–2 step OTM** strike dekhein jahan **`LTP × Lot_Size`** aapke **`₹5,000 – ₹10,000`** budget ke andar aaye aur **bid-ask spread tight (`<= ₹0.50–₹1.50`)** + decent volume ho.


3. **3m Chart par Entry Setup (`Pullback-Rejection Continuation`):**
* Selected stock option ke `3m` chart par **Session VWAP + 9 EMA + 21 EMA** lagayein.
* Jab `Close > VWAP` aur `9 EMA > 21 EMA` ke saath `9/21 EMA` pullback se bullish rejection candle volume ke saath close ho, tab entry lein (aur `Swing Low / 21 EMA` par SL + `+2R` par `+1R` SL lock).



---

### Option 2: Single Ultra-Light OpenAlgo Call (Only 1–2 Calls, Zero 429 Risk)

Ab startup ka `60s` 429 cooldown clear ho chuka hai aur `algo_sess0` ab passive WebSocket ticks par chal raha hai (REST quota ab idle hai). Agar aap OpenAlgo ke through hi check karna chahte hain, toh **15 stocks scan mat kijiye** — pehle broker/watchlist se **sirf 1 trending stock** chuniye aur uske **sirf 3–4 ATM/OTM strikes (`1` single `multiquotes` call)** check kijiye:

```bash
# Example: Agar aapne watchlist mein dekha ki INFY ya SBIN trend kar raha hai,
# toh sirf us ek stock ke 3-4 strikes ek hi batch mein check karein:
python3 -c "
from broker_adapter import BrokerAdapter
b = BrokerAdapter()
print(b.get_multiquotes([
    {'exchange': 'NSE', 'symbol': 'INFY'},
    {'exchange': 'NSE', 'symbol': 'SBIN'},
    {'exchange': 'NSE', 'symbol': 'HDFCBANK'},
    {'exchange': 'NSE', 'symbol': 'RELIANCE'},
]))
"

```

---

### Important Check Before Selecting Any Stock Option Today (`2026-12-14`)

* **Expiry Selection:** Sirf **December Monthly Expiry (`29DEC26`, 15 DTE)** hi chuniye — January (`27JAN27`) contracts illiquid honge.
* **Liquidity & Spread Guard:** Stock options mein kabhi bhi wide bid-ask spread (`> 2.5%` gap between Bid & Ask) wali strike mat lijiye, bhale hi woh `₹6,000` mein fit ho rahi ho.
* **Index Option Alternative:** Kyunki aaj Monday (`2026-12-14`) hai, `NIFTY` (`15DEC26` — **1 DTE**, kal expiry) aur `SENSEX` (`17DEC26` — **3 DTE**) dono active hain (`DTE != 0`). Agar `INDIAVIX <= 16` hai toh `NIFTY` (`1 DTE`) ke ATM/near-OTM premiums bhi kaafi affordable (`₹5K–₹9K` per lot) aur stock options ke muqable **much tighter bid-ask spread** ke saath mil sakte hain!

Agar aap kisi specific stock (e.g. `INFY`, `SBIN`, `HDFCBANK`, `RELIANCE`, ya `NIFTY`) ka naam batayein jo abhi aapke chart par trend kar raha hai, toh hum uske exact `3m` setup aur `SL / +1R / +2R` numbers check kar sakte hain!
---
### 1. Engine-by-Engine Health Diagnosis

| Window / Engine | Current State | Startup Behavior & Observation | Action Needed Now? |
| --- | --- | --- | --- |
| **`algo_sess0:0` (`options`)** | Active (`SENSEX17DEC2683600PE`) | Startup par `83800PE` `₹275.30` (> `₹275` cap) nikla toh engine ne automatically `83600PE @ ₹223.00` par rotate kiya. Usi moment parallel startup history calls ki wajah se `HTTP 429` trigger hua aur 60s cooldown mein `83600PE` ki history hydration `0` bars par skip hui; ab live 3m candles WebSocket ticks se build ho rahi hain (`21` bars ke baad `EMA21`/`Vol SMA20` full ready ho jayenge). | **None** — koi code touch mat karein, session ko normal chalne dein. |
| **`algo_sess0:1` (`equity`)** | `HUNTING_SETUP` (`OUTAGE_RECONCILED_OK`) | Teeno/chaaro stocks (`BAJFINANCE`, `TRENT`, `TITAN`, `HDFCBANK`) startup ke 429 window mein transiently `FEED_STALE` hue aur turant `FEED_LIVE` par recover ho gaye. | **None** — clean state, actively hunting. |
| **`algo_sess0:2` (`liq_vwap`)** | `SCANNING_LIQUIDITY` (`SENSEX 84534.49`) | Prior Day levels (`PDH: 84708.39 | PDL: 83317.45`) successfully fetch hue; 1m history 429 cooldown mein skip hui par live WebSocket stream seamlessly chal rahi hai. |

---

### 2. Root Cause Note (Why Startup Hit HTTP 429)

Teeno engines (`options`, `equity`, `liq_vwap`) ne ek hi second mein startup par parallel REST history calls fire kiye — jisse Fyers ka per-second burst limit cross hua. Aapka `60s` shared rate-limit lock (`logs/rest_rate_limit_lock.json`) aur WebSocket fallback perfectly kaam kar gaya, isliye koi crash ya order error nahi hua. *(Post-Session 4 note: `morning_launch.py` mein teeno panes ke beech 8–10 second ka stagger add karne se startup 429 bhi completely khatam ho jayega.)*

---

### 3. Next Step Aaj Ke Liye

* **Running Engines Ko Untouched Rakhein:** Session 4 (`analyze_mode: true`) ko `15:10–15:30 IST` tak uninterrupted chalne dein (abhi **Antigravity / new cockpit** ke liye koi heavy REST test mat chalaiyega taaki Fyers quota par zero extra load pade).
* **EOD (`~15:40 IST`):** Session 4 close hone ke baad Stage 1 & Stage 2 EOD archive verify karenge, phir post-EOD log hygiene aur V2.4 cockpit Phase 1 start karenge.

Kya aaj aap manual discretionary trade ke liye koi specific strike check karna chahte hain, ya abhi Session 4 ko observe hi kar rahe hain?
