## 1. Current System Status & Safety Rules

| Module / Engine | Status | Mode / Safety | State & Log Files |
| --- | --- | --- | --- |
| **PPA P1 (`premium_price_action`)** | **Active (New)** | `SHADOW` (`live_orders_enabled=False`) | `logs/ppa_state.json`, `logs/ppa_telemetry.jsonl`, `logs/ppa_trades.csv` |
| **BTST (`cnc` Overnight)** | **Active** | Paper / Ledger | `logs/btst_paper_state.json` *(e.g., `ULTRACEMCO` qty 20 `OPEN_OVERNIGHT`)* |
| **Options Momentum V4.0** | **Paused** | `ENABLE_OPTIONS_MOMENTUM_ENGINE=FALSE` | Untouched |
| **Equity Intraday V2.1** | **Paused** | `ENABLE_EQUITY_INTRADAY_ENGINE=FALSE` | Untouched |
| **Liquidity VWAP (`liq_vwap`)** | **Paused** | `ENABLE_LIQUIDITY_VWAP_ENGINE=FALSE` | Untouched |

**Golden Safety Rules for Operators:**

* **Zero live orders:** PPA P1 runs in `SHADOW` mode only (`live_orders_enabled=False`).
* **One underlying per day:** Once you lock an underlying in the UI for the day, do not try to switch it intraday (the API blocks same-day re-locks with HTTP `409`).
* **Never touch `logs/btst_paper_state.json` manually** unless performing an intentional ledger repair—use the UI panel for normal BTST actions.

---

## 2. Pre-Market Startup & Verification (Before 09:25 IST)

Run these commands in WSL Ubuntu first to make sure the environment, backend, and UI are up:

```bash
# 1. Confirm branch & clean status
cd ~/trading-projects/option-trailing-algo
git branch --show-current
git status -s

# 2. Check OpenAlgo, tmux & system health
./status.sh

# 3. Start Copilot UI (FastAPI backend on :8000 + Angular frontend on :4200)
./start_copilot_ui.sh

# 4. Verify the 3 legacy engines are paused
./venv/bin/python morning_launch.py --dry-run

# 5. Check existing BTST overnight position (if any)
curl -s http://localhost:8000/api/btst/status | python3 -m json.tool

```

**Expected Result:**

* `morning_launch.py --dry-run` prints `[SKIP]` for `options_momentum`, `equity_intraday`, and `liquidity_vwap`.
* `http://localhost:4200` loads cleanly in your browser.

---

## 3. UI Operations: PPA Daily Selector & Lock (09:25 – 09:30 IST)

Follow these exact clicks in your browser **before `09:30 IST`**:

1. **Open the Copilot UI:** Go to `http://localhost:4200` in Chrome/Edge.
2. **Locate the `PPA Daily Selector` Widget:** It sits alongside your existing Copilot panels on the main screen.
3. **Choose Today's Underlying:**
* Click **`NIFTY`** or **`SENSEX`** (quick-select buttons), **or** choose **`Stock`** and enter a single liquid NSE F&O stock symbol.


4. **Review the Candidate Strikes Table:**
* The UI queries `/api/ppa/candidates?underlying=...` and shows **ATM ± 2 strikes** (10 CE/PE contracts total).
* Check two things before locking:
* **DTE:** Must be **`>= 2` calendar days**.
* **Estimated Lot Cost (`lot_size × LTP`):** Must be inside the **`₹6,000 – ₹10,000`** band.




5. **Click `Lock for Today`:**
* The widget calls `POST /api/ppa/lock-underlying`, writes the lock to `logs/ppa_state.json`, and **disables the lock button** for the rest of the day.
* Confirm the widget status displays `mode: SHADOW`, today's date, your locked underlying, and the 10-contract watchlist.



### Verify Lock & Start the PPA Shadow Runner (Terminal)

```bash
# 1. Confirm lock status via API
curl -s http://localhost:8000/api/ppa/status | python3 -m json.tool

# 2. (Optional) Preview candidates via API
curl -s "http://localhost:8000/api/ppa/candidates?underlying=NIFTY" | python3 -m json.tool

# 3. Run PPA dry-run sanity check
./venv/bin/python engines/premium_price_action/runner.py --dry-run

# 4. Launch PPA P1 in SHADOW mode
./venv/bin/python engines/premium_price_action/runner.py --interval-sec 5

```

*(If you ever need to override today's underlying from CLI before locking, append `--override-underlying NIFTY` or `SENSEX`.)*

---

## 4. Intraday Schedule & Monitoring (09:30 – 15:15 IST)

### Active Trading Windows (IST)

| Window | Time (IST) | What the Engine Does |
| --- | --- | --- |
| **Pre-Market Lock** | Before `09:25` | Lock 1 underlying & ATM ± 2 watchlist via UI |
| **Session 1** | `09:30 – 10:30` | Active setup detection & paper entries |
| **Break 1** | `10:30 – 11:30` | Pending triggers expire; open positions still monitored |
| **Session 2** | `11:30 – 12:30` | Active setup detection & paper entries |
| **Break 2** | `12:30 – 13:30` | Pending triggers expire; open positions still monitored |
| **Session 3** | `13:30 – 14:30` | Active setup detection & paper entries *(last fresh entry window)* |
| **Monitor Only** | `14:30 – 15:15` | No new entries; open paper positions monitored for SL/Target |
| **EOD Square-Off** | **`15:15`** | Hard close remaining simulated PPA positions |

### Quick PPA Rule Reference (For Reading Logs & Alerts)

* **Pattern (`C1 → C2 → C3` on completed 5m CE/PE premium candles):**
* `C2` strictly inside `C1` (`C2.high < C1.high` and `C2.low > C1.low`).
* `C3` sweeps below `C2.low` (below `C1.low` is allowed and tagged `swept_mother_low: true`), closes strictly inside `C2`/`C1`, and `C3.high <= C2.high`.


* **Entry & Stop Loss:** Trigger = `C3.high + ₹0.05`; SL = `C3.low - ₹0.05`; rejected (`REJECT_TINY_RISK`) if `risk_points < max(1.0, 0.03 × simulated_entry)`.
* **Dual Exit Models (same fill, virtual legs):**
* **Model A:** Fixed Initial SL → exit at **`1:3 RR`**.
* **Model B:** Move SL to breakeven (actual entry) at **`1:2 RR`** → exit at **`1:3 RR`** (`mfe_r` logged beyond `1:3`).


* **Same-Candle Tie-Break:** Conservative **SL-first** assumption if tick sequence is unavailable.

### Live Terminal Monitoring & 429 Health Checks

```bash
# Live PPA telemetry stream
tail -f logs/ppa_telemetry.jsonl

# Current PPA state (locked underlying, watchlist, open positions)
cat logs/ppa_state.json | python3 -m json.tool

# Active / completed PPA paper trades CSV
cat logs/ppa_trades.csv

# Check OpenAlgo 429 cross-process rate-limit lock
cat logs/rest_rate_limit_lock.json 2>/dev/null || echo "No active 429 lock"

# Count 429 hits in openalgo tmux pane
tmux capture-pane -t openalgo:0 -p -S -500 | grep -c "429" || true

# Check active tmux sessions / windows
tmux ls
tmux list-windows -t algo_sess0 2>/dev/null || true

```

---

## 5. UI Operations: BTST Panel (Afternoon / Post-15:00 IST)

1. In **Copilot UI (`http://localhost:4200`)**, navigate to the **BTST Panel**.
2. Review any existing overnight positions (e.g., `ULTRACEMCO`, qty `20`, `OPEN_OVERNIGHT`).
3. To check fresh quotes for Sensex heatmap / BTST candidates, click the quote-fetch / autofill button (calls `POST /api/btst/fetch-quotes`).
4. Only promote a candidate when its status reaches **`PROMOTE_TO_BTST`** (ignore `CLOSE_INTRADAY` statuses).
5. Confirm the updated ledger in the terminal:

```bash
# Check BTST status via API
curl -s http://localhost:8000/api/btst/status | python3 -m json.tool

# Inspect overnight BTST ledger
cat logs/btst_paper_state.json | python3 -m json.tool

# Manual quote autofill via API (optional)
curl -s -X POST http://localhost:8000/api/btst/fetch-quotes \
  -H "Content-Type: application/json" -d '{}' | python3 -m json.tool

```

---

## 6. End-of-Day (EOD) Verification & Archival (After 15:15 IST)

```bash
# 1. Run EOD collector & SHA256 hash bundle
./collect_eod.sh

# 2. Confirm broker snapshot is flat (VERIFIED_FLAT)
cat logs/broker_snapshot.json 2>/dev/null | grep -i "flat" || true

# 3. Verify SHA256 checksums of EOD bundle
sha256sum -c logs/eod/*/SHA256SUMS 2>/dev/null | tail -n 10

# 4. Run full regression & PPA test suite
./venv/bin/python -m pytest tests/ -q

# 5. Pretty-print today's PPA paper trades
column -t -s, logs/ppa_trades.csv 2>/dev/null || cat logs/ppa_trades.csv

```

---

## 7. Quick Troubleshooting & Engine Controls

| Situation | What to Do |
| --- | --- |
| **UI says "Already locked" (HTTP `409`)** | Expected — same-day underlying switching is blocked by design. It resets automatically on the next IST trading date. |
| **UI shows no candidates for an underlying** | Either `DTE < 2` or no ATM ± 2 strike fits the `₹6,000–₹10,000` lot-cost band. Try the other index (`NIFTY` / `SENSEX`) or a liquid `Stock`. |
| **No quotes / slow updates during market hours** | Check `logs/rest_rate_limit_lock.json` and the `openalgo:0` pane for `429` hits. Wait for the `60s` cooldown to clear. |
| **UI looks stale after a frontend code edit** | Rebuild Angular: `cd ~/trading-projects/option-trailing-algo/web_app/frontend && ./node_modules/.bin/ng build` |

```bash
# Re-enable all 3 legacy engines for ONE session only
ENABLE_OPTIONS_MOMENTUM_ENGINE=TRUE \
ENABLE_EQUITY_INTRADAY_ENGINE=TRUE \
ENABLE_LIQUIDITY_VWAP_ENGINE=TRUE \
./venv/bin/python morning_launch.py

# Re-enable ONLY Liquidity VWAP for one session
ENABLE_LIQUIDITY_VWAP_ENGINE=TRUE ./venv/bin/python morning_launch.py

# Check all running backend / UI / runner processes
ps aux | grep -E "runner.py|uvicorn|openalgo|ng serve" | grep -v grep

```
---
Here is your updated, consolidated **`tmux` Command Reference** — tailored specifically to your `SwingPilot` / `option-trailing-algo` sessions (`openalgo`, `algo_sess0`, and the new `ppa_shadow` runner). You can drop this directly into the runbook as **Section 8: `tmux` Session Management**.

---

## 8. `tmux` Session Management (Start, Attach, Monitor, Kill)

### 8.1 Quick Overview of Sessions

| Session Name | Purpose |
| --- | --- |
| **`openalgo`** | OpenAlgo server (`openalgo:0` pane — also where `429` rate-limit hits are monitored) |
| **`algo_sess0`** | Legacy/auto-launch session created by `morning_launch.py` (currently skipped while all 3 `ENABLE_*=FALSE`) |
| **`ppa_shadow`** | Dedicated detached session for the new **PPA P1 Shadow Runner** (`runner.py`) |

---

### 8.2 Start Sessions (Detached in Background)

```bash
# 1. Start PPA P1 SHADOW runner in its own detached tmux session
cd ~/trading-projects/option-trailing-algo
tmux new-session -d -s ppa_shadow -n runner \
  './venv/bin/python engines/premium_price_action/runner.py --interval-sec 5'

# 2. (Optional) Start a separate live telemetry watcher window inside ppa_shadow
tmux new-window -t ppa_shadow -n telemetry \
  'tail -f logs/ppa_telemetry.jsonl'

# 3. Start OpenAlgo (if not already running) in detached session
tmux new-session -d -s openalgo -n server \
  'cd ~/trading-projects/openalgo && ./venv/bin/python app.py'

# 4. (Optional) Launch legacy engines via morning_launch.py (creates algo_sess0)
#    Only when you re-enable one or more ENABLE_* flags
./venv/bin/python morning_launch.py

```

---

### 8.3 List, Attach & Detach

```bash
# List all active tmux sessions
tmux ls

# List windows inside a specific session
tmux list-windows -t ppa_shadow
tmux list-windows -t algo_sess0 2>/dev/null || true

# Attach to a session to watch it live
tmux attach -t ppa_shadow
tmux attach -t openalgo

# Switch between windows while attached (keyboard shortcuts):
#   Ctrl+b  then  n    -> Next window
#   Ctrl+b  then  p    -> Previous window
#   Ctrl+b  then  0/1  -> Jump to window 0 or 1
#   Ctrl+b  then  w    -> Interactive window list

# Detach safely WITHOUT stopping the running process (keyboard shortcut):
#   Ctrl+b  then  d

```

---

### 8.4 Peek Logs Without Attaching

```bash
# Print last 50 lines from PPA runner pane
tmux capture-pane -t ppa_shadow:runner -p -S -50

# Count HTTP 429 rate-limit hits in OpenAlgo pane (last 500 lines)
tmux capture-pane -t openalgo:0 -p -S -500 | grep -c "429" || true

# View the last 20 lines of OpenAlgo output
tmux capture-pane -t openalgo:0 -p -S -20

```

---

### 8.5 Stop / Restart / Kill Sessions

```bash
# Graceful stop: send Ctrl+C to a running pane (keeps the session open)
tmux send-keys -t ppa_shadow:runner C-c

# Kill a SINGLE session cleanly
tmux kill-session -t ppa_shadow
tmux kill-session -t algo_sess0 2>/dev/null || true

# Restart PPA runner cleanly (kill + recreate)
tmux kill-session -t ppa_shadow 2>/dev/null || true
tmux new-session -d -s ppa_shadow -n runner \
  'cd ~/trading-projects/option-trailing-algo && ./venv/bin/python engines/premium_price_action/runner.py --interval-sec 5'

# Kill ALL tmux sessions at once (Emergency / End-of-Day cleanup)
# WARNING: This also stops openalgo if it is running in tmux!
tmux kill-server

```

---

### 8.6 One-Liner Daily Cheat Check (End of Day)

```bash
# Confirm no leftover trading engines are still running
tmux ls 2>/dev/null || echo "No tmux sessions running"
ps aux | grep -E "runner.py|morning_launch" | grep -v grep || echo "All runners stopped"

```
