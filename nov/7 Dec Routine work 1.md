Ran check tmux windows and status.sh
Ran capture tmux pane outputs for all processes
Ran inspect telemetry tails and state files
Ran locate Equity PRE_MARKET_INIT halt logic
Analyzed engine.py:L978-1045
Analyzed engine.py:L2080-2130
Analyzed equity_sweep_state.json:L1-64
Ran check initialize_session git diff · Exited with code 1
Ran probe OpenAlgo WS/REST, processes, and engine panes · Exited with code 1
Created probe_6b.py
Ran run live OpenAlgo probe and check processes
Ran check tests calling initialize_session
Ran verify current live status.sh snapshot

## Round 6B – Authenticated OpenAlgo/Fyers Validation Report (Stopped at Phase 2 Defect)

**Check Timestamp:** `Mon Dec 7 09:59–10:06 IST 2026`  
**Overall Round 6B Status:** **STOPPED AT PHASE 2** — **Phase 1 PASSED**, **Equity Intraday FAILED startup cleanly (`return None` bug)** before Phase 3–5 could run. Zero live orders were placed (`positions: []`, `orderbook: []`).

---

### 1. Preconditions & Phase 1 – Broker Connectivity (`PASS`)

| Check | Observed Evidence |
| :--- | :--- |
| **OpenAlgo Process** | Running in `openalgo:0` (`PID 1459`, `9.6% CPU`, `9.0% MEM`, `./status.sh` -> `OpenAlgo: UP(200)`). |
| **Fyers Authentication & WS** | `openalgo` log (`09:57:55` & `09:58:06 IST`): `HSM authentication successful`, `Connected to Fyers HSM WebSocket` (`fyers_zahisaye`). Probe `BrokerAdapter`: `mode=OPENALGO`, `ws_healthy=True`, `rest_timeout=8.0`. |
| **Analyze / Paper Mode** | `analyzerstatus()`: `{'data': {'analyze_mode': True, 'mode': 'analyze', 'total_logs': 23}, 'status': 'success'}`. `analyze_opts=True`, `analyze_eq=True`, `analyze_lv=True`. |
| **Broker State (Clean)** | `get_positions()` -> `[]`; `get_orderbook()` -> `[]`. |
| **Live Fyers Quotes (WS)** | Subscribed 3 probe instruments (`BSE_INDEX:SENSEX`, `NSE_INDEX:NIFTY`, `NSE:INFY`):<br>• `BSE_INDEX:SENSEX -> 83880.32` (`timestamp=1796618140`, `tick_age=2.47e-05s`)<br>• `NSE_INDEX:NIFTY -> 25732.05` (`timestamp=1796618140`, `tick_age=1.40e-05s`)<br>• `NSE:INFY -> 1216.4` (`vol=5417148.0`, `timestamp=1796618140`, `tick_age=1.03e-05s`) |
| **Probe WS Disconnect/Reconnect** | `client.disconnect()` -> `is_ws_healthy()` immediately caught `[WS DESYNC] SDK reports connected=False, authenticated=False` (`ws_connected=False`). `maybe_reconnect_ws()` recovered `ws_healthy=True` (`[WS RECONNECT] Re-subscribed 3 instruments after reconnect`) and resumed fresh ticks (`SENSEX 83879.29`, `NIFTY 25731.45`, `INFY 1216.3`). |

---

### 2. Phase 2 – Three-Engine Baseline & Critical Defect Found

#### A. Process & Pane Observations

1. **Options Momentum (`algo_sess0:0`, `PID 2873`, `0.5% CPU`, `1.0% MEM`) — RUNNING:**
   - Connected (`REST timeout=8.0s`), loaded `SENSEX (BFO, Qty: 20)`, subscribed 4 strikes (`84800CE`–`85100CE`), hydrated `149` `3m` candles in `0.10s`, aligned 3m boundary, and actively scanning (`[SCANNING 3M | SENSEX10DEC2684800CE] C:251.25 | VWAP:297.17 | 9E:285.15 | 21E:300.07 | Ext:-11.9% | Vol:0.59x | Spr:NO_DEPTH`).
   - Telemetry (`logs/v3_telemetry.jsonl`): `2026-12-07T09:58:07.918223+05:30` `SESSION_INIT` (`mode: PAPER`). Zero unexpected orders.
   - *(Note: Fyers `mode: 2` WS ticks arrive with `valid_depth: False` / `Spr:NO_DEPTH` unless on-demand REST depth is queried; also OpenAlgo logged two Fyers `429` depth warnings during `morning_launch.py` pre-market scan at `09:57:58–09:57:59`.)*

2. **LIQ_VWAP (`algo_sess0:2`, `PID 2951`, `0.3% CPU`, `1.0% MEM`) — RUNNING:**
   - Connected (`[PAPER | OPENALGO]`), `Index: SENSEX (BFO) | Expiry: 10DEC26 (3 DTE) | 1 Lot = 20`, seeded `PDH: 84178.36 | PDL: 82962.25`, hydrated `43` `1m` bars + `6` levels (`PDH`, `PDL`, `FSL_0931`, `FSH_0940`, `FSL_0943`, `FSH_0947`), streaming live ticks (`[10:05:42] SENSEX 83879.29 | Levels 6 | SCANNING_LIQUIDITY`).
   - Telemetry (`logs/liquidity_vwap_telemetry.jsonl`): `2026-12-07T09:58:11.137942+05:30` `PRE_MARKET_SET`. Zero unexpected orders.

3. **Equity Intraday (`algo_sess0:1`, no live PID — EXITED AT `09:58:08 IST`) — `FAIL`:**
   - Pane output:
     ```text
     V2.1 EQUITY LIQUIDITY SWEEP ENGINE [ANALYZE | OPENALGO]
     Watchlist (4): ['TECHM', 'TCS', 'INFY', 'HCLTECH']
     [WS BATCH] Subscribed upfront to 5 instruments.
     [ENGINE] Session halted during PRE_MARKET_INIT (daily cap or mode guard).
     zahsay@zahsay:~/trading-projects/option-trailing-algo$
     ```
   - OpenAlgo log confirmed immediate unsubscribe at `09:58:10.751` (`Unsubscribe for NSE:INFY, HCLTECH, TECHM, TCS, BSE_INDEX:SENSEX`).
   - `./status.sh` still showed stale `Equity: 0T ₹0.00 (state: STRUCTURE_OBSERVE, last: PRE_MARKET_INITIALIZED)` from the telemetry file because the `tmux` bash shell remained open (`exit_status=0` cleanly).

#### B. Root Cause of Equity Intraday Failure (`engines/equity_intraday/engine.py`)

- In [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L978-L1030), `EquitySweepEngine.initialize_session(...) -> bool` finishes with `self.save_state(now_dt=ref)` and **never returns `True`** (it implicitly returns `None`).
- Its caller [run_equity_sweep_engine](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L2100-L2102) checks:
  ```python
  if not engine.initialize_session(pdh_pdl_override=pd_map):
      print("[ENGINE] Session halted during PRE_MARKET_INIT (daily cap or mode guard).")
      return
  ```
- Because `not None` evaluates to `True`, Equity Intraday halts and exits on **every** live/paper launch immediately after `PRE_MARKET_INITIALIZED`. Existing mocked unit tests in `tests/test_equity_sweep_v2.py` called `eng.initialize_session(...)` without asserting a truthy return value.

---

### 3. Per-Engine Round 6B Assessment (Interim)

| Engine | Phase 1–2 Status | Notes |
| :--- | :--- | :--- |
| **Options Momentum** | **RUNNING (Phase 2 OK; Phases 3–5 Pending)** | Streaming 4 SENSEX strikes & scanning 3m candles; `Spr:NO_DEPTH` on WS ticks noted. |
| **Equity Intraday** | **FAIL (Crashed/Halted on Boot)** | Exited immediately at `09:58:08 IST` due to missing `return True` in `initialize_session()`. |
| **LIQ_VWAP** | **RUNNING (Phase 2 OK; Phases 3–5 Pending)** | Streaming live SENSEX ticks (`SCANNING_LIQUIDITY`). *(Note: running in `--paper` mode bypasses OpenAlgo order submission in Phase 4 unless tested against Analyze Mode.)* |

---

### 4. Recommended Next Step (Awaiting Your Go-Ahead)

Since Round 6B requires all three engines running before Phases 3–5 (and specifies *"If ... fails, stop and report"* without silent code edits):

1. Approve adding **`return True`** at the end of `EquitySweepEngine.initialize_session()` ([engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1029)) + a unit test asserting `assertTrue(eng.initialize_session(...))`.
2. Restart only window `algo_sess0:1` (`equity`) without touching running `options`, `liq_vwap`, or `openalgo`.
3. Proceed cleanly with **Round 6B Phases 3, 4, and 5** across all three engines while keeping live trading disabled.

Should I apply that 1-line `return True` fix, add the regression assertion, restart `equity` in `algo_sess0:1`, and continue Round 6B Phases 3–5?
