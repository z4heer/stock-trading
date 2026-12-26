Sahi point hai—`pytest` (51/51 automated tests) backend logic verify karta hai, par **actual browser + mobile + live flow ka Manual QA** abhi pending hai.

Monday ko **₹15,000 forward test** shuru karne se pehle, aap laptop par **20–25 minute mein** yeh focused **Manual QA Checklist** chala sakte hain. Isse saare core tabs aur edge cases verify ho jayenge.

### 1. Server, UI & Basic Load (2–3 min)

* Server start karein: `PYTHONPATH=. ./backend/.venv/bin/uvicorn backend.app.main:app --host 127.0.0.1 --port 8010`
* `[http://127.0.0.1:8010/health](http://127.0.0.1:8010/health)` → `{"status":"ok", ...}` dikhna chahiye.
* `[http://127.0.0.1:8010/](http://127.0.0.1:8010/)` → Mobile-width browser view (DevTools me responsive mode) aur laptop view dono me bottom navigation bar aur cards cut nahi hone chahiye.
* Browser Console (`F12`) me koi red error ya `404`/`500` API failure nahi hona chahiye.

### 2. Existing 5 Tabs Ka Manual QA (5–7 min)

* **Home Tab:** Portfolio value (`₹15,000`), cash, regime, risk status (`Within Limits`), aur `No action required today.` clearly dikh raha hai.
* **Portfolio Tab:** Empty holdings state cleanly render ho raha hai (koi crash ya `undefined` nahi).
* **Locks Tab:** `No active Decision Locks` cleanly dikh raha hai.
* **Audit Tab (3rd-Party CSV):**
* Ek valid sample CSV upload karein (`symbol,qty,avg_price` ke saath) → report JSON render hona chahiye.
* Ek invalid/blank CSV upload karein → clean error message (HTTP `400`), app hang nahi honi chahiye.
* Upload ke baad **Portfolio Tab** wapas check karein—aapke personal DB me koi entry add nahi honi chahiye.


* **Settings Tab:** Month-1 defaults match kar rahe hain (`total_capital: 15000`, `max_risk_per_trade_pct: 1.25`, `max_active_stocks: 2`, `min_order_value: 2500`, `min_etf_order_value: 1000`, `drift_band_pct: 5`, `inav_max_premium_pct: 2`, `max_drawdown_hwm_pct: 8`).

### 3. New `Simulator` Tab Ka Manual QA (10 min — merge ke baad)

* **Missing Fields:** Entry/SL blank chhod kar Validate dabayein → `DATA UNAVAILABLE` aur exact missing fields ki list aani chahiye.
* **Wrong Direction / Counter-Trend:** `htf_ema_aligned = No` → `AVOID`.
* **Pending Confirmation:** `confirmation_candle_closed = No` → `WAIT`.
* **Extended / Chasing:** `is_extended = Yes` → `REVISE ENTRY`.
* **Invalid SL (Swing ke andar):** Entry `120`, Swing `108`, SL `112` → `REVISE STOP-LOSS`.
* **20% Max SL Cap:** Entry `120`, Swing `90`, SL `92` (23.3% risk) → `RISK BLOCKED`.
* **Daily Safety Guards:** `daily_loss_hit = Yes` ya `trades_taken_today >= 2` → `RISK BLOCKED`.
* **Happy Path + R-Ladder:** Valid setup dalne par `TRADE VALIDATED`, safe qty, aur `1R / 2R / 3R / 4R` levels sahi dikhne chahiye.
* **Active Trade Manager:**
* Entry `120`, SL `110`, Current `125` (`+0.5R`) → `HOLD`
* Current `130` (`+1.0R`) → `TRAIL_SL` (Entry `120` par)
* Current `140` (`+2.0R`) → `PARTIAL_BOOK_AND_TRAIL` (SL `1R = 130` par)
* `near_session_close = Yes` → `EXIT_TIME`
* `structure_broken = Yes` → `EXIT_STRUCTURE`


* **Post-Trade Recap:** Actual entry/exit/qty/charges dalne par Net P&L, Actual R, aur `FOLLOWED` / `DEVIATION` sahi match hona chahiye.

### 4. Ops & Isolation QA (3–5 min)

* `scripts/run_eod_sync.sh` ko ek baar dobara run karke check karein ki `logs/eod_sync.log` me duplicate row nahi bani (idempotency).
* `scripts/backup_db.sh` chala kar verify karein ki `data/backups/` me fresh `.db` file bani hai.
* Confirm karein ki `option-trailing-algo` / OpenAlgo ke ports ya tmux sessions par iska koi asar nahi hai.

---

### Suggested Timing

* **Weekend (Aaj / Kal):** Revised `setup_validator.py` + `Simulator` tab wire karke upar ke steps **1–4** ek baar pass kar lein.
* **Monday (3:45 PM IST ke baad):** Live market day ke `logs/eod_sync.log` me `HNGSNGBEES.NS`, `MAFANG.NS` aur `iNAV` snapshots verify karein.

Jab aap laptop par aa jao, bata dena—chahein toh AG ke liye iska ek chhota **`docs/MANUAL_QA_CHECKLIST.md`** file bhi save karwa lenge.
