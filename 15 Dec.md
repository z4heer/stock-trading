# 3
Teeno panes (`algo_sess0:0`, `algo_sess0:1`, `algo_sess0:2`) ka `09:50 AM IST` status verify ho gaya hai — sabhi engines healthy hain aur guardrails expected behavior dikha rahe hain:

### 1. Pane-by-Pane Verification (`09:50 AM IST`)

* **Options Momentum (`algo_sess0:0` — `HUNTING_SETUP`, `0T ₹0.00`):**
* `SENSEX` morning gap-up (`84,907.71`) se fade hokar `84,463.92` (`-440 pts`) aa gaya hai, isliye morning mein select ki gayi **CE ladder** (`85200CE -> 85400CE -> 85300CE -> 85200CE`) mein OTM rotation aur VWAP rejection (`C: 228.20 < VWAP: 300.07`, `Ext: -9.2%`) cleanly kaam kar rahi hai.
* `09:20` ke aas-paas aaya `429 COOLDOWN` (`60s`) passive WebSocket mode mein handle hua aur `149` 3m candles re-hydrate hokar live scan continue ho raha hai. Because market intraday reversal mein hai, CE confluence guard ne abhi tak koi false long entry nahi li (`0T`).


* **Equity Liquidity Sweep (`algo_sess0:1` — `HUNTING_SETUP`, `0T ₹0.00`):**
* Watchlist (`LT`, `SUNPHARMA`, `ADANIPORTS`, `BHARTIARTL`) aur `SENSEX` (`84,875.41`) feed watchdog ke through `FEED_LIVE` hain (`MSS_INVALIDATED` ke baad agle clean structure ka wait kar raha hai).


* **Liquidity Sweep + VWAP (`algo_sess0:2` — `SCANNING_LIQUIDITY`, `0T ₹0.00`):**
* `SENSEX` (`17DEC26`, `2 DTE`, Lot `20`) active hai with prior day levels (`PDH: 84,980.45`, `PDL: 84,098.32`) aur live LTP `84,463.92` par cleanly scan kar raha hai (bina kisi `429` error ke).



---

### 2. Practical Observation for Manual V2.4 Cockpit (`[http://127.0.0.1:4200](http://127.0.0.1:4200)`)

Kyunki `SENSEX` intraday `84,907` se `84,463` tak pullback/reversal mein hai (jabki `algo_sess0:0` subah ke `+0.45%` gap-up par `CE` biased tha), aap **V2.4 Cockpit (`[http://127.0.0.1:4200](http://127.0.0.1:4200)`)** mein **`Find Strikes (Batch 0)`** click karke **`SENSEX` PE side (`84300 PE` / `84400 PE` / `84500 PE`)** ka unbiased `CE vs. PE Direction Lock` aur `3m` setup gate dekh sakte hain — bina running `algo_sess0` ko touch kiye!

Abhi teeno automated engines bilkul safe hain; agla check `11:30 AM – 1:30 PM IST` active window mein kar sakte hain.
---
Top Regime & Health Bar bilkul live market rules ke mutabiq kaam kar raha hai:

* **OpenAlgo Health:** `OpenAlgo: UP (RO)` — strictly read-only mode active.


* **Live Volatility Routing:** `India VIX: 14.57 (<= 16)` (green) -> `Routing: INDEX_AND_STOCKS` cleanly unlocked.


* **Expiry Guardrails:** Tuesday (`15 Dec 2026`) weekly expiry par **`NIFTY DTE:0 BLOCKED`** (red badge) aur **`SENSEX DTE:2 OK`** (blue badge) exact expected behavior dikha rahe hain.



### Next Live Checks on This Screen

1. **`Find Strikes (Batch 0)` Click Karein:** Verify karein ki `NIFTY` skip hokar sirf `SENSEX` (`17DEC26`, `2 DTE`) ke eligible `ATM ± 5` strikes `<= ₹6,000` / `<= ₹8,000` / `<= ₹10,000` tiers mein load hote hain.


2. **`Next 2 Stocks (Batch 1)` / Single Lookup (`NTPC` ya `LT`):** Aapke browser tab mein `NTPC26DEC3...` bhi khula hai — aap single lookup box mein `NTPC` (ya `LT` / `SUNPHARMA`) daal kar stock option waterfall + spread filter check kar sakte hain.


3. **Quick Strike Inspector (`09:30 IST` ke baad):** `"sensex 85200 ce"` (ya kisi eligible strike) par `Inspect` dabakar live `3m` shadow replay, dual entry plan, aur `Check Late-Entry Eligibility` drawer verify kar lein.



`Find Strikes (Batch 0)` ya `Inspect` click karne ke baad result kaisa aaya, share kijiyega!
