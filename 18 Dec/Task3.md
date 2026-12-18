Badhiya! **SwingPilot V3.0** poora end-to-end complete aur verified hai:

* **Backend (`Step 1A` + `Step 1B`):** `28/28` offline pytest checks passing (`0.38s`).
* **Frontend (`Step 2`):** Production `ng build` clean (`0` errors, `2.669s`, `251.16 kB`), mobile features intentionally on hold, aur existing engines (`options_momentum`, `equity_intraday`, `liq_vwap`) 100% untouched.

### 1. Live Restart & Browser Verification (`10:04 AM IST`)

Terminal mein Cockpit restart karein taaki FastAPI naye V3.0 endpoints/schemas aur Angular V3.0 build load kar le:

```bash
./start_copilot_ui.sh stop && ./start_copilot_ui.sh start

```

Phir `[http://127.0.0.1:4200](http://127.0.0.1:4200)` open karke (`Ctrl+Shift+R` hard refresh) yeh 4 quick checks kar lein:

1. **Header & Brand:** Inline SVG wing emblem, **`SwingPilot V3.0`** pill, aur `India VIX` / `DTE` ke bagal mein **`Index Buyer Regime` gauge badge** (`FAVORABLE` / `SELECTIVE` / `AVOID` + `0–100` score).
2. **Column 1 (`Eligible Strikes`):** `OI / Δ` values aligned (`tabular-nums`), aur agar koi quote `STALE` / `MISSING` ho toh subtle freshness dot.
3. **Column 2 (`Direction Lock & Plan`):** `LOCKED` side par emerald glow + **Greeks & Freshness Strip** (`Delta`, `Theta/hr`, `IV`) + **Auto S/R** (`PDH / PDL`, `15m ORH / ORL`, `15m HTF Aligned`, `Swing Invalidation`).
4. **Column 3 (`Setup Gate & Ticket`):** `Dual-Horizon Targets` (`Intraday` vs `Short-Term 1–3d`), `STALE_BLOCKED` guard agar quote stale ho, aur **Copy Trade Plan** button.

### 2. Clean Git Commit & Push (`dev`)

Live check sahi dikhne par sab changes ek clean commit mein push kar dein:

```bash
git status -s
git add web_app/backend/ web_app/frontend/ tests/test_copilot_v3_offline.py
git commit -m "feat(cockpit-v3): add freshness gate, BS Greeks/IVP, two-tier buyer regime, HTF levels, dual targets & V3.0 desktop UI"
git push

```

Live UI par koi layout tweak ya `STALE_BLOCKED` / `HTF` behavior test karna ho toh screenshot ya output share kar dijiyega!
