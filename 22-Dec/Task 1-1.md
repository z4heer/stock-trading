Bilkul — pehle existing 3 engines (`options_momentum`, `equity_intraday`, `liquidity_vwap`) ko cleanly pause karte hain taaki code aur tests untouched rahein, aur OpenAlgo par koi extra polling / `429` hits na hon.

### 1. Check Where Engines Are Launched / Enabled

Apne repo root (`option-trailing-algo`) par ye quick grep chalayein:

```bash
grep -rnE "options_momentum|equity_intraday|liquidity_vwap|liq_vwap" morning_launch.py config/ engines/ 2>/dev/null | head -n 40

```

### 2. Clean Pause (Without Deleting Code)

In dono jagah par changes karne honge (jo bhi aapke repo mein active source ho):

1. **`morning_launch.py` (ya tmux launcher script):**
* In teeno engines ke start commands / `ENGINES` list entries ko feature flag ya env var ke behind gate karein (ya temporarily comment out kar dein):
* `options_momentum` → `enabled = False`
* `equity_intraday` → `enabled = False`
* `liquidity_vwap` (`liq_vwap`) → `enabled = False`




2. **Engine Config (agar separate JSON/YAML/Python config file hai):**
* Teeno ke `enabled` flag ko `False` set karein.
* **Note:** `logs/btst_paper_state.json` aur existing `ULTRACEMCO` overnight state ko touch mat karein.



### 3. Dry-Run Verification

Disable karne ke baad verify karein ki koi bhi purana engine start nahi ho raha:

```bash
python3 morning_launch.py --dry-run

```

Expected output:

* `options_momentum`: **disabled / skipped**
* `equity_intraday`: **disabled / skipped**
* `liquidity_vwap`: **disabled / skipped**

### 4. Commit Checkpoint

```bash
git add -A
git commit -m "chore(ppa): temporarily disable legacy 3 engines for PPA P1 forward testing"

```

Jab `morning_launch.py --dry-run` clean aa jaye, bata dein (ya agar `morning_launch.py` ka relevant snippet paste kar dein to main exact minimal diff bana dunga). Uske baad seedha **`swingpilot_ppa` (Step 1: `config.py` + `models/schemas.py`)** par aage badhenge.
