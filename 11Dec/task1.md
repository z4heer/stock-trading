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
