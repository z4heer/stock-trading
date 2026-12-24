### Part 1: Trader Ko Kaunse Steps Perform Karne Hote Hain? (Daily Checklist)

**1. Pre-Market Startup (09:10 – 09:25 IST)**

* OpenAlgo aur Copilot UI (`./start_copilot_ui.sh` — backend `:8000`, frontend `:4200`) start karein.
* `[http://127.0.0.1:4200](http://127.0.0.1:4200)` open karein.

**2. Daily Underlying Selection & Lock (09:25 – 09:30 IST)**

* Copilot UI mein **PPA Daily Selector** widget par jayein.
* **`NIFTY`**, **`SENSEX`**, ya koi liquid **`Stock`** select karein.
* Check karein ki candidates **`DTE >= 2`** aur **`₹6,000 – ₹10,000`** lot-cost band (`lot_size × LTP`) ke andar hon.
* **`Lock for Today`** click karein. *(Ek baar lock hone ke baad poora din switch nahi ho sakta.)*

**3. Shadow Runner Launch (09:30 IST se pehle)**

* `tmux` mein PPA runner start karein:
```bash
tmux new-session -d -s ppa_shadow -n runner \
  "./venv/bin/python engines/premium_price_action/runner.py --interval-sec 5; exec bash"
tmux new-window -t ppa_shadow -n telemetry "tail -f logs/ppa_telemetry.jsonl"

```



**4. Intraday Monitoring (09:30 – 15:15 IST)**

* **Hands-off monitoring:** Engine khud saare signals, entries, SLs aur targets handle karega.
* Beech-beech mein sirf `logs/ppa_telemetry.jsonl` (ya `telemetry` tmux window) dekhein — Cockpit UI ko baar-baar refresh karne se bachein taaki `429` hits na aayein.

**5. End-of-Day Wrap (15:15 IST ke baad)**

* `./collect_eod.sh` run karein, `logs/ppa_trades.csv` aur `429` count check karein, aur agar zaroorat ho to `tmux kill-session -t ppa_shadow` se runner stop kar dein.

---

### Part 2: Engine Ke Andar PPA Process Flow Kaise Chalta Hai?

1. **WebSocket Streaming & 5-Min Candle Building**
* Engine locked `ATM ± 2` contracts ko upfront subscribe karta hai aur ticks se **5-minute completed candles** (`:00, :05, :10...`) locally banata hai (`delta_volume` ke saath). Missing 5m bar aane par pattern state reset ho jata hai.


2. **Session Gating (IST)**
* Sirf 3 windows mein naye setups scan hote hain: **`09:30–10:30` (S1)**, **`11:30–12:30` (S2)**, aur **`13:30–14:30` (S3)**.
* Break windows (`10:30–11:30`, `12:30–13:30`) aur `14:30–15:15` mein naye entries band rehte hain, par open paper positions monitor hoti rehti hain.


3. **Bow & Arrow Pattern Detection (`C1 → C2 → C3` on CE/PE Charts)**
* **C1 (Mother Candle):** Range (`High`–`Low`) set karti hai.
* **C2 (Inside Bar):** Strictly C1 ke andar (`C2.high < C1.high` aur `C2.low > C1.low`).
* **C3 (Sweep & Rejection):** `C2.low` ke neeche sweep (`C1.low` ke neeche jaana allowed hai, `swept_mother_low: true` tag ke saath), close strictly `C2`/`C1` ke andar, aur `C3.high <= C2.high`.


4. **Entry Trigger, SL & Risk Guard**
* **Trigger:** `C3.high + ₹0.05` | **Initial SL:** `C3.low - ₹0.05` (tick-rounded).
* **Tiny-Risk Guard:** Agar `risk_points < max(1.0, 0.03 × simulated_entry)` ho to trade `REJECT_TINY_RISK` ke saath reject hota hai.


5. **Dual Virtual Exit Tracking (Ek Hi Fill Par)**
* **Model A (Fixed 1:3):** Fixed Initial SL → exit at **`1:3 RR`**.
* **Model B (BE @ 1:2):** **`1:2 RR`** par SL actual entry (breakeven) par shift → exit at **`1:3 RR`** (`mfe_r` beyond `1:3` telemetry mein log hota hai).


6. **Hard EOD Square-Off (`15:15 IST`)**
* Bachi hui saari simulated positions `15:15 IST` par close hokar `logs/ppa_trades.csv` aur `logs/ppa_state.json` mein save ho jati hain.
