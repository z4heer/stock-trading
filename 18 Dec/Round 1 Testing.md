Abhi `11:16 AM IST` ho raha hai—11:30 AM prime trading window se pehle yeh **Complete Manual Testing Checklist (Round 2)** run kar lein. Isme saare **SwingPilot V3.0** features (Index, Stocks, Pacing/Retry, Freshness, Greeks, HTF S/R, Dual Targets, aur Trade Plan Export) cover kiye gaye hain.

---

### Pre-Test Setup

```bash
./start_copilot_ui.sh stop && ./start_copilot_ui.sh start

```

Browser mein `[http://127.0.0.1:4200](http://127.0.0.1:4200)` open karein aur **`Ctrl+Shift+R`** (hard refresh) kar lein. *(OpenAlgo 429 cooldown avoid karne ke liye heavy clicks ke beech `15–20s` ka gap rakhein.)*

---

### Full V3.0 Manual Testing Checklist

| # | Test Area | Action | Expected Result (Pass Criteria) |
| --- | --- | --- | --- |
| **1** | **Header & Buyer Regime** | Top bar dekhein | • `SwingPilot V3.0` emblem + live pulse dot<br>

<br>• `OpenAlgo: UP (RO)`<br>

<br>• `India VIX` + `Buyer: FAVORABLE / SELECTIVE / AVOID (0–100)` gauge bar<br>

<br>• `NIFTY DTE` & `SENSEX DTE` chips |
| **2** | **Batch 0 (Index Pacing Fix)** | **`Find Strikes (Batch 0)`** click karein | • `NIFTY` **aur** `SENSEX` **dono** ke ATM ± 5 strikes, `LTP`, `1-Lot ₹`, aur `Δ` populate hon (no blank `—` on `SENSEX`)<br>

<br>• `FRESH` quotes par **green dot** dikhe |
| **3** | **Batch 1 (Stocks Pacing Fix)** | **`Next 2 Stocks (Batch 1)`** click karein | • Pehla stock (e.g. `SUNPHARMA`) **aur** doosra stock (e.g. `RELIANCE`) **dono** cleanly load hon<br>

<br>• Budget pills (`<= ₹6,000`, `<= ₹8,000`, `<= ₹10,000`) se highlighting shift ho |
| **4** | **Index Inspect (`DTE < 5`)** | `NIFTY` ka ek eligible strike click karein | • Column 2: `LOCKED` (emerald glow) ya `NO LOCK` + `Greeks` (`Δ`, `Θ/hr`, **`IV %`** properly scaled e.g. `13.16%`) + `FRESHNESS`<br>

<br>• `Auto S/R`: `PDH/PDL`, `15m ORH/ORL`, `15m HTF` pill, `Swing Invalidation`<br>

<br>• Column 3: **`Intraday`** (`+1R / +2R / +3R` 3-col grid) active; **`Short-Term (1–3d)` `OFF`** (`DTE < 5`) |
| **5** | **Index Inspect (`DTE >= 5`)** | `SENSEX` (`24-DEC-26`, `DTE 6`) ka ek strike click karein | • Column 3 mein **`Intraday`** **aur** **`Short-Term (1–3d)` dono enabled** dikhein (unless `IVP >= 45%`) |
| **6** | **Stock Lookup (Direct Search)** | `Lookup` box mein e.g. **`INFY`** ya **`HDFCBANK`** type karke search karein | • Direct single-underlying chain load ho<br>

<br>• `Quick-Jump History Bar` (`RECENT`) mein chip add ho aur click karne par reload ho |
| **7** | **Copy Trade Plan Export** | **`Copy Trade Plan`** button dabayein aur Notepad mein paste karein | • Symbol, Lifecycle, Lock, **`Qty / Entry / SL / Risk/Lot`**, `Intraday` + `Short-Term` targets, rounded `Δ` / `Θ/hr` / `IV %`, aur `HTF Levels` cleanly copy hon |
| **8** | **UI Toggles & Safety** | `Theme: Light/Dark` & `Chime: ON/OFF` toggle karein | • Dono themes readable hon (`tabular-nums` aligned)<br>

<br>• Agar kisi quote ka feed stale/missing ho toh Column 3 mein **`STALE_BLOCKED`** amber warning dikhe (no false entry) |
| **9** | **Live Engine Regression Check** | Terminal mein `./status.sh` ya `tmux ls` chalayein | • `openalgo` aur `algo_sess0` (`options`, `equity`, `liq_vwap`) bina kisi disturbance ke running hon |

---

### Post-Test Commit (Jab Sab Green Ho)

```bash
git status -s
git add web_app/backend/ web_app/frontend/ tests/test_copilot_v2_offline.py tests/test_copilot_v3_offline.py
git commit -m "feat(cockpit-v3): add freshness gate, BS Greeks/IVP, two-tier buyer regime, HTF levels, dual targets, pacing retry & V3.0 desktop UI"
git push

```

Testing karte waqt agar koi specific row (`SENSEX`, `RELIANCE`, `IV %`, ya `Copy Trade Plan`) odd behave kare, toh screenshot ya output paste kar dijiyega!
