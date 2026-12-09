Is `grep` output se poora architectural map aur risk assessment ekdum crystal clear ho gaya hai. Yeh sirf ek config-file tweak nahi hai—ismein hardcoded boundaries aur coupled unit tests shamil hain, isliye **aaj live validation session (`dev @ 8c375b5`) ke beech merge karna risky hoga**, aur **post-EOD (15:40+ IST ke baad) ek clean branch par implement karke merge karna best rahega**.

Yahan teeno engines ka exact code-level Tech Review & Impact Map hai:

---

### 1. Exact Code & Config Map (Uniform Schedule: `09:30–14:45 IST` Entry | `15:10 IST` Flatten)

#### A. Options Momentum V4.0 (`Low Risk — Config-Driven`)

* **Config (`config.py:45-48`):**
* `OPTIONS_OBSERVE_START = "09:15"` (Same rahega)
* `OPTIONS_WINDOW_START = "09:30"` (Already `09:30` hai)
* `OPTIONS_WINDOW_END = "13:30"` -> Change to **`"14:45"`**
* `OPTIONS_EOD_EXIT = "15:15"` -> Change to **`"15:10"`**


* **Engine (`engines/options_momentum/engine.py:1153-1156`):** Already `getattr(config, ...)` se dynamically read karta hai. Bas line `621` ke volume regime helper (`11:00-13:30 IST` Midday regime) ko verify karna hoga ki `13:30-14:45 IST` mein kaunsa volume multiplier (`0.95x` ya `1.3x`) apply ho.

#### B. LIQ_VWAP (`Medium Risk — Hardcoded Constants in Engine & Runner`)

* **Good News:** `LIQ_VWAP` mein entry window already **`09:30 IST` se `14:45 IST**` tak active hai (`engines/liquidity_vwap/engine.py:1291, 1367, 1411` aur `live_runner.py:651` par `>14:45 Post-Cutoff` sweep expiry already exist karta hai).
* **Kya Change Karna Hoga:**
* **Hard Square-Off (`15:15` -> `15:10 IST`):** Yeh `config.py` mein nahi balki hardcoded hai in do jagah:
* `engines/liquidity_vwap/live_runner.py:634` (`Hard 15:15 IST square-off`)
* `engines/liquidity_vwap/engine.py:1286` (`Hard square-off at 15:15 IST`)


* **Impacted Unit Tests:** `tests/test_internet_outage_recovery.py` (`lines 450, 513, 545`) aur `tests/test_liq_vwap_acceptance.py` (`lines 535, 901`) jo `15:15` square-off assert karte hain.



#### C. Cash Equity Liquidity Sweep V2.1 (`High Coupling — OR Window + Hardcoded Boundaries`)

* **Config (`config.py:50-53`):**
* `EQUITY_OBSERVE_START = "09:15"` (Same rahega)
* `EQUITY_WINDOW_START = "10:15"` -> Change to **`"09:30"`**
* `EQUITY_WINDOW_END = "13:15"` -> Change to **`"14:45"`**
* `EQUITY_HARD_EXIT = "13:30"` -> Change to **`"15:10"`**


* **Hidden Hardcoded Coupling (Sirf `config.py` badalne se kaam nahi chalega):**
1. **`engines/equity_intraday/levels.py` (`lines 250, 282, 345`):** `lock_opening_range()` mein `"10:15:00_IST"` / `"10:15:00_IST_BOUNDARY"` hardcoded hai. Agar `EQUITY_WINDOW_START` `09:30` hoga toh Opening Range ko **`09:15–09:30` (5 bars of 3m)** par lock karna hoga.
2. **`engines/equity_intraday/engine.py` (`line 2133`):** Yahan bhi `"10:15:00_IST_BOUNDARY"` hardcoded hai, jise `self.window_start` se dynamically drive karna hoga.
3. **`engines/equity_intraday/screener.py` (`lines 298, 588`):** `pre-10:15` ATR exhaustion filter check karta hai — `09:30` start ke saath isse `pre-09:30` (ya OR window excursion) ke hisaab se align karna hoga.


* **Impacted Unit Tests:**
* `tests/test_equity_sweep_v2.py` (`lines 377, 382, 578, 634`)
* `tests/test_internet_outage_recovery.py` (`lines 640, 933, 939, 1092`)
* `tests/test_commit7_equity_bidir_atr.py` (`line 126`)



---

### 2. Risk Summary & Execution Plan

| Question | Verdict |
| --- | --- |
| **Aaj live market mein merge kar sakte hain?** | **No (High Regression & Validation Risk).** `equity_intraday` aur `liquidity_vwap` mein hardcoded timestamps aur ~12+ unit test assertions update karne honge, plus aaj ka `dev @ 8c375b5` validation session clean rakhna zaroori hai. |
| **Kab aur kaise implement karein?** | **Aaj EOD (`15:40+ IST`, `VERIFIED_FLAT` hone ke baad)** ek dedicated branch `feat/uniform-session-and-copilot` par: (1) Teeno engines ko `09:30–14:45 IST` entry aur `15:10 IST` flatten par config-driven banayein, (2) `tools/manual_copilot.py` (`scan`, `check`, `watch`) add karein, (3) Poora `102+` unit test suite pass karke `dev` mein merge karein. |

---

Abhi **1:41 PM IST** hai — market close (`15:15–15:20 IST`) mein kareeb 1 ghanta 35 minute bache hain. Tab tak engines ko `dev @ 8c375b5` par smoothly run hone dein; jab aap EOD Stage 1 (`15:20+ IST`) ya Stage 2 (`15:40+ IST`) ke liye ready hon, bas command outputs share kar dijiyega!
