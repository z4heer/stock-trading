## 2
Haan, bilkul—post-trade hours (`15:30+ IST`) mein implement karne ke liye yeh dono features `tools/chain_snapshot.py` mein bahut cleanly add ho sakte hain!

Yahan in dono extensions ka exact logic aur edge-case handling design hai:

---

### 1. Feature A: Target Premium / Capital Lookup (`--target-capital 6000` ya `--target-ltp 300`)

Jab aapko ek specific lot budget (jaise `₹6,000`) ya target option price ke paas wali CE aur PE strikes dhundhni hon:

* **Per-Unit Price Conversion:**
* Agar aap total lot budget dete hain (`--target-capital 6000`), toh tool lot size se divide karke target option price nikalega:
* `SENSEX` (1 lot = `20`): `₹6,000 / 20 = ₹300.00` target LTP
* `NIFTY` (1 lot = `65` / active configured lot size): `₹6,000 / lot_size` target LTP


* Agar aap direct per-unit LTP dete hain (`--target-ltp 300`), toh directly `₹300.00` target banega.


* **Best Match Selection (CE & PE Alag-Alag):**
* Fetched strike chain mein se CE side par woh strike chuni jayegi jiska `CE LTP` target ke sabse kareeb hai (`min(|CE_LTP - target|)`), aur PE side par woh strike jiska `PE LTP` target ke sabse kareeb hai.
* Output mein aapko exact match strike ke saath **Actual LTP**, **Lot Cost (`LTP × Lot Size`)**, **Difference (`±₹`)**, aur **Day Low** dikhega (taaki aap `<= ₹6,000` cap ya nearest match turant dekh sakein).



---

### 2. Feature B: Target Day Low Lookup (`--target-daylow 65`)

Jab aapko kisi specific intraday low level (jaise `Day Low ≈ ₹65`) ke paas trade hui CE aur PE strikes dhundhni hon:

* **Search Window Expansion (Important Technical Detail):**
* Normally `11 rows` (`ATM ± 5`) ke andar ATM premiums (`₹200–₹400`) hote hain, jabki `₹65` ka Day Low aksar **deep OTM** (`ATM ± 8` se `ATM ± 15` strikes door) milta hai!
* Isliye jab `--target-daylow` ya `--target-capital` flag use ho, toh tool automatically wider scan grid (jaise `ATM ± 15 strikes`, i.e., `31 CE + 31 PE = 62 symbols`) ko **ek hi batched `multiquotes` call** mein fetch karega—is se REST rate limit (HTTP 429) safe rahega aur deep OTM strikes bhi miss nahi hongi.


* **Matching Logic:**
* Sirf valid non-zero `day_low > 0` wali strikes ko consider karega (`0` ya `N/A` ko ignore karega).
* CE aur PE dono sides ke liye nearest `Day Low` match (`min(|DayLow - 65|)`) aur optional `--max-daylow` / `--tolerance` filter ke saath output dega.



---

### 3. Unified CLI Modes (`tools/chain_snapshot.py`)

Ek hi script mein teen clean modes honge:

1. **Default Chain Mode (`11 rows`):** `Strike | CE LTP | CE Day Low | PE LTP | PE Day Low` (with `--tsv` support).
2. **Budget / LTP Finder Mode:** `--target-capital 6000` (ya `--target-ltp 300`) → nearest CE & PE strikes + lot cost + day low.
3. **Day Low Finder Mode:** `--target-daylow 65` → nearest CE & PE strikes jinka session Day Low `₹65` ke paas hai + current LTP.

---

### 2 Quick Questions to Lock Before Coding (Post-Market)

1. **Budget Cap Rule:** `--target-capital 6000` mein kya aap **strictly `<= ₹6,000` (under-budget)** strike prefer karenge ya **nearest (`±` closest)** strike (bhale `₹6,080` ho)?
2. **Lot Size Source:** `NIFTY` aur `SENSEX` ka lot size `logs/active_options_config.json` / broker master se auto-read rakhein (with `--lot-size` manual override)?

Aap yeh 2 points confirm kar dein, toh post-market (`15:40+ IST` EOD validation ke baad) main complete `tools/chain_snapshot.py` ready kar dunga!
---
Teeno requirements lock ho gayi hain. Yahan is new read-only CLI utility (`tools/chain_snapshot.py`) ka final design summary aur exact behavior hai:

### Final Tool Specification Summary (`tools/chain_snapshot.py`)

* **1. Index, Spot & Expiry Resolution (Both Modes Supported):**
* **Manual Spot Mode (`--spot 83670`):** Diye gaye exact spot price ko ATM round karke strikes generate karega (e.g., `SENSEX` step `100` -> ATM `83700`; `NIFTY` step `50` -> ATM `25850`).
* **Auto Live Spot Mode (no `--spot` passed):** OpenAlgo se current index spot (`BSE_INDEX:SENSEX` ya `NSE_INDEX:NIFTY`) fetch karke ATM calculate karega.
* **Expiry Selection (`--expiry` optional):** Default roop se `MIN_DTE >= 2` rule follow karte hue active/upcoming expiry auto-resolve karega (ya `logs/active_options_config.json` / CLI `--expiry 17DEC26` override use karega).


* **2. Strike Grid & Fresh Market Data Fetch (Every Run):**
* **Grid Size:** Fixed **11 rows** (`ATM ± 5 strikes`, i.e., 5 ITM/OTM upar, 1 ATM, 5 ITM/OTM neeche — total `22` option contracts: `11 CE + 11 PE`).
* **Fresh Fetch on Every Command Run:** Har baar command run hone par **fresh live market data** fetch karega (stale disk cache use nahi karega), lekin HTTP 429 rate-limit se bachne ke liye **single batched `multiquotes` call** mein saare 22 contracts ka LTP aur Day Low ek saath pull karega.
* **Optional Continuous Refresh (`--watch <sec>`):** Din mein kisi bhi time live updating list dekhne ke liye `--watch 30` (minimum safe interval) pass kar sakte hain, jabki default single-shot run rahega.


* **3. Output Format (Aligned Console + Copy-Paste TSV):**
* Default output mein clean readable table ke saath `--tsv` flag (ya direct TSV output mode) milega jisse aap seedha terminal se copy karke Google Sheets / Excel mein paste kar sakte hain:
```text
Strike	CE LTP	CE Day Low	PE LTP	PE Day Low

```


* Missing ya zero `low` / `ltp` values ko safely `N/A` dikhayega—koi estimated ya fabricated number nahi hoga.


* **4. Operational Safety Guarantee (Zero Impact on Session 3):**
* Strictly read-only CLI (`tools/chain_snapshot.py`) — koi order placement nahi, koi engine state file (`logs/*.json`) ya WebSocket subscription touch nahi hogi, aur `dev @ 0c12ab9` par running `algo_sess0` ke teeno engines completely isolated rahenge.



---

### Next Step

Agar aap abhi is tool ka code banwana chahte hain, toh pehle apne repo ke `BrokerAdapter` / `tools/manual_copilot.py` ka `multiquotes` aur expiry-lookup signature check kar lein ya bata dein—main turant complete `tools/chain_snapshot.py` script aur CLI examples de dunga (jise aap **after `15:30 IST` EOD validation** commit kar sakte hain taaki Session 3 ka `dev @ 0c12ab9` baseline clean rahe).
