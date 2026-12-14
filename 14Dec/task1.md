Session 4 (`2026-12-14`) ka live telemetry capture clear hai. Teeno engines (`options`, `equity`, `liq_vwap`) running hain, par startup ke dauran ek startup HTTP 429 burst hua tha jise aapke rate-limit guardrails ne gracefully absorb kar liya hai.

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
