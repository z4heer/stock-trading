Analyzed live_runner.py:L85-230
Created phase5_preflight.py
Ran run Phase 5 pre-disconnection checks and snapshot
Analyzed live_runner.py:L25-80
Analyzed live_runner.py:L225-260

## Phase 5 – Pre-Disconnection Readiness Check (`ALL CLEAR`)

All **9 mandatory pre-disconnection safety checks** passed at **`2026-12-07T10:30:55+05:30`**, and the baseline snapshot has been saved (`phase5_pre_snapshot.json`).

### 1. Mandatory Pre-Disconnection Checklist

| Check | Verified Status (`10:30:55–10:30:58 IST`) |
| :--- | :--- |
| **1. Three engines running normally** | • **Options Momentum** (`PID 2873`, `0.3% CPU`, `1.0% MEM`, uptime `32:52`)<br>• **LIQ_VWAP** (`PID 2951`, `0.1% CPU`, `1.0% MEM`, uptime `32:48`)<br>• **Equity Intraday** (`PID 76728`, `0.7% CPU`, `1.0% MEM`, uptime `18:21`, state: `HUNTING_SETUP`) |
| **2. OpenAlgo gateway healthy** | Running (`PID 1459`, `5.2% CPU`, `9.7% MEM`, `openalgo:0`, `./status.sh` -> `OpenAlgo: UP(200)`) |
| **3. Fyers auth & WebSocket healthy** | `ws_healthy: true`, `BROKER_MODE: OPENALGO`, `rest_timeout_sec: 8.0`; live WS ticks confirmed (`BSE_INDEX:SENSEX 83887.87`, `NSE:INFY 1209.8`) |
| **4. OpenAlgo Analyze Mode ON** | `{'analyze_mode': True, 'mode': 'analyze', 'total_logs': 74, 'status': 'success'}` |
| **5. Broker positionbook flat** | `open_positions: []` |
| **6. Broker orderbook clean** | `open_orders: []` (`40` completed/cancelled sandbox rows today) |
| **7. Zero uncertain BUY/SELL state** | `options_momentum_state.json`: `in_trade: false, entry_reconciliation_blocked: false`<br>`equity_sweep_state.json`: `pending_limit: null, active_position: null`<br>`LIQ_VWAP`: running `0` trades (`PRE_MARKET_SET`; old `2026-12-02` mock state file ignored on boot) |
| **8. Baseline logs & state captured** | Baseline telemetry counts recorded (`v3_telemetry=1`, `equity_sweep_telemetry=265`, `liquidity_vwap_telemetry=51`) |
| **9. Execution modes & config untouched** | `LIQUIDITY_VWAP_PAPER_MODE=True` (`--auto`), `EQUITY_PAPER_MODE=True`, `AUTO_START=False`; zero code/firewall/route edits made |

---

### 2. Timing Expectation for the 30–60 Second WAN Disconnect

Based on the active code thresholds across the three engines:
- **Options Momentum:** `15s` stale threshold, **`35s`** dead timeout -> expects `FEED_LIVE -> FEED_STALE -> FEED_DEAD` during a ~`45–60s` WAN cut.
- **Equity Intraday:** `30s` stale threshold, **`60s`** dead timeout -> enters `FEED_STALE -> FEED_RECOVERING` at `30s` and hits `FEED_DEAD` if the cut lasts `~60s+`.
- **LIQ_VWAP (`FeedHealthWatchdog`):** `30s` stale threshold (`[FEED STALE]`); note that if OpenAlgo keeps its local WS port responsive, reaching `[FEED DEAD]` requires `3` resubscribe cycles (`30s` cooldown each, `~90s`), whereas in a `30–60s` cut it will stay in `FEED_STALE` / `FEED_RECOVERING` and log `[FEED RESUMED]` upon restoration.

For this first test, keeping the router's **WAN/Internet disconnected for ~50–60 seconds** (while keeping local Wi-Fi/LAN up so localhost `127.0.0.1:5000` remains reachable) is ideal and stays right inside your 30–60s target.

---

### Ready for Your Action

**It is now safe to disconnect your router's WAN/Internet connection** (keeping local LAN/Wi-Fi connected).

1. **Disconnect WAN now** and reply here (or note the exact clock time you unplugged WAN) so I can observe the live `openalgo` + three-engine behavior during the outage.
2. **Restore WAN after ~50–60 seconds** and let me know as soon as it is back up so I can verify recovery, subscription replay, reconciliation, candle backfill, and compile the final Phase 5 report.
