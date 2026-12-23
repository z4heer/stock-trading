Yeh ek solid aur disciplined plan hai—aaj ke BTST aur 429 rate-limit hardening (`dev @ 93fb0d4`) ko safely `main` par snapshot karke ek clean feature branch se `swingpilot_ppa` (Premium Price Action – Bow & Arrow P1) start karte hain.

### 1. Git & Baseline Plan (Safety First)

1. **Verify clean tree & EOD state:** `git status` clean hona chahiye aur `collect_eod.sh` / `broker_snapshot.json` verified flat already ho chuka hai.
2. **Merge `dev` into `main`:**
```bash
git checkout main
git pull origin main
git merge dev --no-ff -m "chore: merge dev (93fb0d4) with BTST ledger, UI & 429 hardening"
git push origin main

```


*(Note: `feature/shadow-observer-p1 @ 3504fb8` untouched rakhein.)*
3. **Create new feature branch for PPA:**
```bash
git checkout -b feat/swingpilot-ppa-p1 main

```



### 2. Temporarily Disabling the Existing 3 Engines

Code delete ya modify kiye bina sirf launcher / config flags ke through inhe pause rakhein:

* `morning_launch.py` / engine config mein `options_momentum`, `equity_intraday`, aur `liquidity_vwap` ke `enabled` flags ko `False` set karein.
* Isse unke existing unit/regression tests green rahenge aur `openalgo` par unnecessary quote/candle polling band ho jayegi—taaki **429 rate-limit hits** bilkul kam rahein jab `swingpilot_ppa` test ho.

### 3. Aaj ka `swingpilot_ppa` Implementation Plan (Phased)

Aaj ke session mein hum **P1.0 se P1.3** tak build aur offline verify karenge:

1. **Step 1 — Package Scaffold & Config (`engines/premium_price_action/`)**
* `config.py`: `mode: "SHADOW"`, `live_orders_enabled: False`, 3 IST windows (`09:30–10:30`, `11:30–12:30`, `13:30–14:30`), `single_underlying_per_day: True`, `min_dte_calendar_days: 2`.
* `models/`: `Candle`, `Contract`, `PatternSignal`, `PaperTrade` dataclasses/Pydantic models.


2. **Step 2 — Single-Underlying Selector & Data Validator (`data/`)**
* `DTE >= 2` aur liquidity/spread check ke basis par din ka ek hi active underlying (`NIFTY` / `SENSEX` / selected stock) lock-in karna.
* Incomplete candle, duplicate timestamp, invalid OHLC, aur stale quote rejection.


3. **Step 3 — Bow & Arrow Detector & State Machine (`strategy/`)**
* `C1` (Mother) → `C2` (Inside Bar) → `C3` (Downside Liquidity Sweep + Bullish Rejection inside C2 & C1).
* Entry trigger = `C3 High + buffer`, Initial SL = `C3 Low - buffer`, aur strict session boundary expiration (`EXPIRED` / `INVALIDATED`).


4. **Step 4 — Paper Executor & Dual Exit Models (`risk/` & `execution/`)**
* **Model A:** Fixed `1:3 RR` target.
* **Model B:** `1:2 RR` hit hote hi SL → breakeven (actual simulated entry) aur extended tracking.
* Conservative fill assumption (agar ek hi candle mein SL aur target dono touch hon to pehle SL hit).
* State persistence in `logs/ppa_paper_state.json` aur trade/rejected-setup logging in JSONL/CSV (existing BTST ledger pattern follow karke).


5. **Step 5 — Unit Tests (`tests/unit/test_ppa_*.py`)**
* Spec ke **22 mandatory test cases (`PPA-001` to `PPA-022`)** cover karke pytest run karna.



### 4. Ready to Kick Off

Git commands run karke confirm karein ki aap `feat/swingpilot-ppa-p1` branch par hain. Uske baad hum seedha **`config.py` + `models/`** ya **existing `engines/` / `morning_launch.py` audit** se start kar sakte hain—batayein pehle kaunsa file/step share karein?
