Error: API error (attempt 1): request failed: Post "https://daily-cloudcode-pa.googleapis.com/v1internal:streamGenerateContent?alt=sse": write tcp 192.168.1.34:64537->172.217.114.4:443: wsasend: An existing connection was forcibly closed by the remote host. (Error ID: 39fa150c-d987-4900-957c-1b2553bb49b4-1149)

Ran capture OpenAlgo and engine panes after WAN restore
Analyzed output.txt:L140-299
Ran inspect telemetry diffs and Options recovery pane
Analyzed output.txt:L1-140
Ran check post-cooldown recovery across all engines

Checking post-cooldown status (`~10:49:15 IST`) across OpenAlgo, all three engine panes, and telemetry logs (`task-1159`).

Analyzed output.txt:L60-195
Ran check post-cooldown broker, panes, and recovery state · Exited with code 1
Created phase5_post_check.py
Ran run post-cooldown recovery verification
Ran verify Equity post-429 telemetry and lock file

## Round 6B – Phase 5 Report (Controlled ~1-Minute Home WAN Interruption)

**Outage Window Reported:** Router WAN disconnected at **`~10:46 IST`** for **`~1 min`** (LAN/Wi-Fi kept active; restored `~10:47–10:48 IST`).  
**Post-Restore Verification Window:** `10:48:34–10:50:16 IST`.  
**Round 6B Overall Status:** **INCOMPLETE / ACTIONABLE DEFECT FOUND IN EQUITY POST-OUTAGE RECONCILIATION RETRY** (Zero crashes, zero duplicate/unexpected orders, broker positions flat, and fail-closed safety worked — see Equity finding below).  
**Important Reminder:** Live trading remains **disabled** (`analyze_mode: True`), and **broker-side protective SL integration remains a separate unresolved safety workstream**.

---

### 1. Timeline & OpenAlgo / Broker Evidence

| Timestamp (IST) | Observed Event |
| :--- | :--- |
| `10:30:55` (Pre-outage) | Baseline captured: `WS_HEALTHY=True`, `analyze_mode=True`, `OPEN_POS=[]`, `OPEN_ORD=[]`, `ORDERBOOK_TOTAL_ROWS=40`, all 4 PIDs up. |
| `10:46:04` | Outage began; feeds stopped advancing cleanly (`LIQ_VWAP` last pre-outage tick `10:46:04 SENSEX 83854.81`). |
| `10:47:31–10:47:40` | OpenAlgo (`PID 1459`) re-established Fyers HSM WebSocket (`10:47:31,714` -> closed `10:47:36,567` -> refreshed DB token & re-authenticated `10:47:40,260`, resubscribed `10 HSM symbols`, order-update WS connected `10:48:01`). |
| `10:48:24–10:48:35` | Multi-engine recovery collided on Fyers REST (`history` for `NSE:TCS-EQ` + `quotes` for `SENSEX26D1084800CE`), triggering Fyers `HTTP 429` (`OpenAlgo` logs at `10:48:27–10:48:35`) and writing `logs/rest_rate_limit_lock.json` (`60.0s`, `pid: 2873`). |
| `10:49:35–10:50:16` | `60s` cooldown expired (`10:49:35`), `OPEN_POS=[]`, `OPEN_ORD=[]`, `ORDERBOOK_TOTAL_ROWS=40` unchanged, `WS_HEALTHY=True`, `analyze_mode=True`. |

**Process Survival (`10:48:43 IST`, zero crashes / restarts):**
- `openalgo` (`PID 1459`): uptime `54:57` (`4.4% CPU`, `9.8% MEM`)
- `options_momentum` (`PID 2873`): uptime `50:37` (`0.3% CPU`, `1.0% MEM`)
- `liq_vwap` (`PID 2951`): uptime `50:33` (`0.1% CPU`, `1.0% MEM`)
- `equity_intraday` (`PID 76728`): uptime `36:06` (`0.6% CPU`, `1.0% MEM`)

---

### 2. Per-Engine Phase 5 Results

#### A. Options Momentum (`algo_sess0:0`, `PID 2873`) — **`PASS` (with `FEED_DEAD` timing note)**

- **During outage:**
  - Transitioned `[FEED STALE | SENSEX10DEC2684800CE] FEED_LIVE -> FEED_STALE (reason=stale_exchange_ts(16.3s))`.
  - Caught `[WS DESYNC] SDK reports connected=False, authenticated=False`, respected `60s` REST cooldown (`[FEED PAUSED - 429 COOLDOWN] Waiting on passive WebSocket ticks (sleeping 5s)...`), zero duplicate orders.
  - *(Note: OpenAlgo/Fyers restored before Options exhausted `FEED_DEAD`, so it recovered directly via `FEED_STALE -> FEED_RECOVERING -> FEED_LIVE`.)*
- **After restoration:**
  - Recovered `[FEED RESUMED | SENSEX10DEC2684800CE] FEED_RECOVERING -> FEED_LIVE @ ₹216.95` and re-hydrated `149 3m candles in 0.14s` (`[SCANNING 3M] C:216.95 | Spr:0.35%`).
  - During the brief `10:48:35` `429` cooldown, safely entered monitoring-only `FEED_STALE (stale_cache_flag)` pause, then recovered automatically at `[FEED RESUMED | SENSEX10DEC2684800CE] FEED_STALE -> FEED_LIVE @ ₹224.00`, re-hydrated `149 3m candles in 0.21s`, updated [logs/options_momentum_state.json](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/options_momentum_state.json) at `10:49:35.833961+05:30` (`in_trade=False`), with `0` orders placed.

#### B. LIQ_VWAP (`algo_sess0:2`, `PID 2951`, `--auto` internal simulator) — **`PASS`**

- **During outage:**
  - Logged `[FEED STALE] BSE_INDEX:SENSEX` from `31.5s` through `91.6s` (`blocking stale updates; attempting controlled recovery`), honored `[429 COOLDOWN]` `60s` REST pause, and reached **`[FEED DEAD] BSE_INDEX:SENSEX recovery exhausted (3 attempts, 60.1s stale)`**.
  - Detected **`[WS DESYNC] SDK reports connected=False, authenticated=False`**, blocked entries/stale price updates, and emitted `0` orders.
- **After restoration:**
  - Executed **`[WS RECONNECT] Re-subscribed 1 instruments after reconnect`**, confirmed **`[FEED RESUMED] Fresh WebSocket ticks confirmed for BSE_INDEX:SENSEX @ 83823.32`**, and resumed normal scanning (`[10:49:57] SENSEX 83853.96 | Levels 10 | SCANNING_LIQUIDITY`).
  - *(Scope note: Running `--auto` stayed in internal paper-simulator mode as instructed, so broker `positionbook`/`orderbook` reconciliation on recovery remains covered by Phases 3 & 4 rather than this `--auto` instance.)*

#### C. Equity Intraday (`algo_sess0:1`, `PID 76728`) — **`FAIL` on Post-Cooldown Entry-Unlock Recovery (`PASS` on Fail-Closed Safety)**

- **What passed cleanly:**
  - Detected `FEED_LIVE -> FEED_STALE (30.0s)` across all 5 instruments (`SENSEX`, `TECHM`, `TCS`, `INFY`, `HCLTECH`), caught `[WS DESYNC]`, and transitioned all 5 to **`[FEED DEAD | ...] Persistent dead feed (60.0s, 10 recovery attempts)`** with zero crashes and zero duplicate orders.
  - Reconnected cleanly (`[WS RECONNECT] Re-subscribed 5 instruments after reconnect`) and recovered all 5 streams (**`[FEED RESUMED | ...] FEED_DEAD -> FEED_LIVE`** at `₹83843.06`, `₹947.00`, `₹2618.00`, `₹1209.40`, `₹1473.50`).
  - **Fail-closed safety worked:** When symbols 3–5 hit `429`/API cooldown during reconciliation at `10:48:24.873755`, Equity logged `OUTAGE_RECONCILE_FAILED (broker_api_unavailable)` and kept **`entry_blocked_unreconciled = True`** (did NOT unlock entries prematurely).
- **What failed (2 real recovery defects exposed):**
  1. **Simultaneous per-symbol backfill storm (`5x` burst):** In [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1771-L1774), each recovering symbol (`SENSEX`, `TECHM`, `TCS`, `INFY`, `HCLTECH`) independently triggered `reconcile_after_outage()` inside the same tick pass, each fetching `fetch_intraday_history()` across all `4` watchlist stocks (`~8+` history requests in `<2s`), causing Fyers `HTTP 429` (`NSE:TCS-EQ` at `10:48:27`).
  2. **Permanent one-shot reconciliation latch:** Because `self.feed_health.mark_reconciled(sym)` clears `reconcile_pending = False` **before** `self.reconcile_after_outage()` runs, once symbols 3–5 failed with `OUTAGE_RECONCILE_FAILED`, **nothing retried `reconcile_after_outage()` after the 60s `429` cooldown expired at `10:49:35 IST`**. `./status.sh` and [logs/equity_sweep_telemetry.jsonl](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl) still show `Equity: 0T ₹0.00 (state: HUNTING_SETUP, last: OUTAGE_RECONCILE_FAILED)` at `10:50:16 IST`.

---

### 3. Before / After Broker Snapshot & Residual Risks

- **Before (`10:30:55`):** `open_positions=[]`, `open_orders=[]`, `orderbook_total_rows=40`, `analyze_mode=True`.
- **After (`10:49:59`):** `open_positions=[]`, `open_orders=[]`, `orderbook_total_rows=40`, `analyze_mode=True`, `ws_healthy=True`. Zero unexpected orders or positions were created by any engine during or after the WAN outage.
- **Residual Risks / Open Items:**
  1. **Equity Intraday post-429 outage reconciliation:** Needs a single coalesced `reconcile_after_outage()` per outage cycle (avoiding `5x` duplicate `history()` bursts) plus an automatic retry in `on_live_tick()` / runner loop whenever `reconcile_required_after_outage == True` and `not broker.is_rate_limited()`.
  2. **Options Momentum `FEED_DEAD` transition:** Did not trigger in a ~60s WAN outage when Fyers restored faster than dead exhaustion (`429`/stale cooldown paused polling cleanly).
  3. **Broker-Side Protective SL Integration:** Still **UNINTEGRATED** (`BrokerAdapter.place_stoploss_order()` is not wired into live/paper trailing workflows) — remains a mandatory separate safety workstream before any live trading consideration.

---

### Recommendation

Keep **Round 6B open (NOT COMPLETE)** until you authorize fixing the **Equity Intraday coalesced outage-reconcile + post-429 retry** bug in [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L1771-L1774) and re-verifying cleanly. Ready to implement that targeted fix whenever you approve.
