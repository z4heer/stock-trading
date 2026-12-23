Here is your **single, consolidated Trader's Day Operations Runbook** covering every step and command from **Pre-Market Launch → Live Shadow Monitoring → BTST → 429/Safety Checks → EOD Collection → Git & Engine Controls** on branch `feat/swingpilot-ppa-p1`.

---

## 1. Pre-Market Checks & Startup (Before 09:25 IST)

```bash
# 1. Confirm branch & clean status
cd ~/trading-projects/option-trailing-algo
git branch --show-current
git status -s

# 2. Check OpenAlgo, tmux & system status
./status.sh

# 3. Start Copilot UI (FastAPI :8000 + Angular :4200)
./start_copilot_ui.sh

# 4. Verify legacy 3 engines are paused (options_momentum, equity_intraday, liq_vwap)
./venv/bin/python morning_launch.py --dry-run

# 5. Verify BTST overnight state (e.g., ULTRACEMCO CNC position)
curl -s http://localhost:8000/api/btst/status | python3 -m json.tool
cat logs/btst_paper_state.json

```

---

## 2. PPA P1 Daily Lock & Shadow Launch (09:25 – 09:30 IST)

1. Open **Copilot UI** at `http://localhost:4200` → **PPA Daily Selector**.
2. Choose **one** underlying for the whole day: `NIFTY`, `SENSEX`, or a liquid `Stock`.
3. Confirm candidates match **`DTE >= 2`** and **`₹6,000 – ₹10,000`** per-lot capital band (`lot_size × LTP`).
4. Click **Lock for Today** *(locks ATM ± 2 = 10 CE/PE contracts; same-day switch blocked with HTTP `409`)*.

```bash
# 1. Verify lock via API
curl -s http://localhost:8000/api/ppa/status | python3 -m json.tool

# 2. (Optional) Preview candidates via API
curl -s "http://localhost:8000/api/ppa/candidates?underlying=NIFTY" | python3 -m json.tool

# 3. Dry-run PPA sanity check
./venv/bin/python engines/premium_price_action/runner.py --dry-run

# 4. Launch PPA P1 in SHADOW mode (Paper only, live_orders_enabled=False)
./venv/bin/python engines/premium_price_action/runner.py --interval-sec 5

```

*(Override today's underlying from CLI if needed: add `--override-underlying NIFTY` or `SENSEX`.)*

---

## 3. Intraday Monitoring & Health Checks (09:30 – 15:15 IST)

### Session Windows (IST)

* **Session 1:** `09:30 – 10:30` *(Active entries)*
* **Session 2:** `11:30 – 12:30` *(Active entries)*
* **Session 3:** `13:30 – 14:30` *(Last fresh entry window)*
* **Monitor Only:** `14:30 – 15:15` *(No new entries; SL/Target active)*
* **EOD Square-Off:** **`15:15`** *(Hard close remaining PPA paper positions)*

### Live Logs, Telemetry & Rate-Limit Checks

```bash
# Live PPA telemetry stream
tail -f logs/ppa_telemetry.jsonl

# Current PPA state (locked underlying, watchlist, open positions)
cat logs/ppa_state.json | python3 -m json.tool

# Completed / active PPA paper trades CSV
cat logs/ppa_trades.csv

# Check OpenAlgo 429 cross-process rate-limit lock
cat logs/rest_rate_limit_lock.json 2>/dev/null || echo "No active 429 lock"

# Count 429 hits in openalgo tmux pane
tmux capture-pane -t openalgo:0 -p -S -500 | grep -c "429" || true

# Check active tmux sessions / windows
tmux ls
tmux list-windows -t algo_sess0 2>/dev/null || true

```

### Quick PPA Rule Reminder

* **C1 → C2 → C3:** `C2` strictly inside `C1` → `C3` sweeps below `C2.low` (below `C1.low` allowed, tagged `swept_mother_low: true`), closes strictly inside `C2`/`C1`, `C3.high <= C2.high`.
* **Entry / SL:** Trigger = `C3.high + ₹0.05`; SL = `C3.low - ₹0.05`; reject if `risk_points < max(1.0, 0.03 × simulated_entry)`.
* **Exits:** **Model A** = Fixed SL → `1:3 RR` | **Model B** = SL to BE at `1:2 RR` → `1:3 RR` (`mfe_r` logged beyond 1:3).

---

## 4. BTST Operations (Afternoon / Post-15:00 IST)

```bash
# Check BTST status via API
curl -s http://localhost:8000/api/btst/status | python3 -m json.tool

# Inspect overnight BTST ledger
cat logs/btst_paper_state.json | python3 -m json.tool

# Fetch live quotes autofill for BTST (via API)
curl -s -X POST http://localhost:8000/api/btst/fetch-quotes \
  -H "Content-Type: application/json" -d '{}' | python3 -m json.tool

```

*(Use the **BTST Panel** in Copilot UI `:4200` for 1-click promotion and overnight tracking.)*

---

## 5. End-of-Day (EOD) Verification & Archival (After 15:15 IST)

```bash
# 1. Run EOD collector & SHA256 bundle
./collect_eod.sh

# 2. Confirm broker snapshot is flat (VERIFIED_FLAT)
cat logs/broker_snapshot.json 2>/dev/null | grep -i "flat" || true

# 3. Verify SHA256 checksums of EOD bundle
sha256sum -c logs/eod/*/SHA256SUMS 2>/dev/null | tail -n 10

# 4. Run full regression & PPA test suite
./venv/bin/python -m pytest tests/ -q

# 5. Summary of today's PPA trades
column -t -s, logs/ppa_trades.csv 2>/dev/null || cat logs/ppa_trades.csv

```

---

## 6. Legacy Engine Controls & Emergency Commands

```bash
# Re-enable all 3 legacy engines for ONE session only
ENABLE_OPTIONS_MOMENTUM_ENGINE=TRUE \
ENABLE_EQUITY_INTRADAY_ENGINE=TRUE \
ENABLE_LIQUIDITY_VWAP_ENGINE=TRUE \
./venv/bin/python morning_launch.py

# Re-enable ONLY Liquidity VWAP for one session
ENABLE_LIQUIDITY_VWAP_ENGINE=TRUE ./venv/bin/python morning_launch.py

# Rebuild Angular UI after any frontend edit
cd ~/trading-projects/option-trailing-algo/web_app/frontend && ./node_modules/.bin/ng build

# Quick check of all running Python / Node processes
ps aux | grep -E "runner.py|uvicorn|openalgo|ng serve" | grep -v grep

```
