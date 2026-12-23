Here is your consolidated **SwingPilot Trader's Cheat Sheet** reflecting the current state of branch `feat/swingpilot-ppa-p1` (with **PPA P1** active in `SHADOW` mode, legacy 3 engines paused, and **BTST** running normally).

---

## 1. Current System Status Snapshot

| Module / Engine | Status | Mode / Safety | State & Log Files |
| --- | --- | --- | --- |
| **PPA P1 (`premium_price_action`)** | **Active (New)** | `SHADOW` (`live_orders_enabled=False`) | `logs/ppa_state.json`, `logs/ppa_telemetry.jsonl`, `logs/ppa_trades.csv` |
| **BTST (`cnc` Overnight)** | **Active** | Paper / Ledger | `logs/btst_paper_state.json` *(e.g. `ULTRACEMCO` qty 20 `OPEN_OVERNIGHT`)* |
| **Options Momentum V4.0** | **Paused** | `ENABLE_OPTIONS_MOMENTUM_ENGINE=FALSE` | Untouched |
| **Equity Intraday V2.1** | **Paused** | `ENABLE_EQUITY_INTRADAY_ENGINE=FALSE` | Untouched |
| **Liquidity VWAP (`liq_vwap`)** | **Paused** | `ENABLE_LIQUIDITY_VWAP_ENGINE=FALSE` | Untouched |

---

## 2. Daily Pre-Market & Launch Routine (Before 09:30 IST)

1. **Start OpenAlgo & Copilot UI:** Launch backend (`:8000`) and Angular cockpit (`:4200`) as usual.
2. **Select & Lock Today's Underlying (UI `:4200` → PPA Daily Selector):**
* Pick **one** underlying for the whole day: `NIFTY`, `SENSEX`, or a liquid `Stock`.
* Filter rules enforced automatically: **`DTE >= 2`**, **`₹6,000 – ₹10,000`** per-lot capital band (`lot_size × premium`), and valid depth/spread.
* Click **Lock for Today** *(once locked, same-day switching is blocked — HTTP `409`)*.
* Watchlist locks **ATM ± 2 strikes** (10 CE/PE contracts total; fits in 1 single `get_multiquotes()` batch).


3. **Dry-Run Sanity Check:**
```bash
./venv/bin/python engines/premium_price_action/runner.py --dry-run

```


4. **Launch PPA P1 Shadow Runner:**
```bash
./venv/bin/python engines/premium_price_action/runner.py --interval-sec 5

```


*(All 3 legacy engines stay skipped automatically while `ENABLE_*=FALSE`.)*

---

## 3. PPA P1 — Bow & Arrow Trading Rules (5-Min Option Premium)

* **Direction:** **Option Buying Only** — bullish premium setups on **CE** or **PE** charts independently (never short options).
* **Indicators:** **None** (pure price action on completed 5m candles).

### Pattern Criteria (3 Consecutive Completed 5m Candles)

1. **C1 (Mother Candle):** Sets reference range (`High` / `Low`).
2. **C2 (Inside Bar):** Strictly inside C1 (`C2.high < C1.high` **and** `C2.low > C1.low`). Equal highs/lows = rejected.
3. **C3 (Bullish Sweep & Rejection):**
* `C3.low < C2.low` *(sweeps C2 low; sweeping below C1 low is **allowed** and logged as `swept_mother_low: true`)*
* `C3.close > C2.low` **and** `C3.close < C2.high` *(closes strictly inside C2/C1)*
* `C3.high <= C2.high` *(no double-sided sweep)*


4. **Entry, SL & Guards:**
* **Entry Trigger:** `C3.high + ₹0.05` buffer (tick-rounded). Must trigger **after** C3 closes, inside the same session.
* **Initial SL:** `C3.low - ₹0.05` buffer (tick-rounded).
* **Tiny-Risk Guard:** Rejected (`REJECT_TINY_RISK`) if `risk_points < max(1.0, 0.03 × simulated_entry)`.
* **Missing Bar:** Any missing 5m bar resets the pattern state immediately (no synthetic candles).



### Dual Virtual Exit Models (Evaluated on Same Fill)

* **Model A (Fixed 1:3):** Fixed Initial SL → exit at **`1:3 RR`**.
* **Model B (Breakeven @ 1:2):** Move SL to **actual simulated entry** at **`1:2 RR`** → exit at **`1:3 RR`** (logs `mfe_r` beyond 1:3).
* **Same-Candle Tie-Break:** Conservative **SL-first** assumption if tick sequence is unavailable.

---

## 4. Intraday Session Schedule (IST)

| Window | Time (IST) | Allowed Actions |
| --- | --- | --- |
| **Pre-Market Lock** | Before `09:25` | Lock underlying (`NIFTY` / `SENSEX` / `Stock`) & ATM ± 2 watchlist |
| **Session 1** | `09:30 – 10:30` | New setup detection & entries active |
| **Break 1** | `10:30 – 11:30` | Pending triggers expire; open positions still monitored |
| **Session 2** | `11:30 – 12:30` | New setup detection & entries active |
| **Break 2** | `12:30 – 13:30` | Pending triggers expire; open positions still monitored |
| **Session 3** | `13:30 – 14:30` | New setup detection & entries active *(last fresh entry window)* |
| **Monitor Only** | `14:30 – 15:15` | No new entries; open paper positions monitored for SL/Target |
| **EOD Square-Off** | **`15:15`** | Hard close remaining simulated PPA positions |

---

## 5. Quick Command Reference

| Action | Command |
| --- | --- |
| **Verify Legacy Pause** | `./venv/bin/python morning_launch.py --dry-run` |
| **PPA Dry-Run** | `./venv/bin/python engines/premium_price_action/runner.py --dry-run` |
| **Run PPA Live (Shadow)** | `./venv/bin/python engines/premium_price_action/runner.py --interval-sec 5` |
| **Run Full Test Suite** | `./venv/bin/python -m pytest tests/ -q` *(158 passed)* |
| **Check PPA Telemetry** | `tail -n 20 logs/ppa_telemetry.jsonl` |
| **Check PPA Paper Trades** | `cat logs/ppa_trades.csv` |
| **Check BTST State** | `cat logs/btst_paper_state.json` |
| **Check 429 Lock Status** | `cat logs/rest_rate_limit_lock.json 2>/dev/null || echo "No active 429 lock"` |
| **Re-Enable Legacy Engines** *(single session)* | `ENABLE_OPTIONS_MOMENTUM_ENGINE=TRUE ENABLE_EQUITY_INTRADAY_ENGINE=TRUE ENABLE_LIQUIDITY_VWAP_ENGINE=TRUE ./venv/bin/python morning_launch.py` |
| **EOD Collection** | `./collect_eod.sh` |
