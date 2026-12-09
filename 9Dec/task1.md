Analyzed daily_targets.json:L1-60
Ran check Analyze Mode, positions, and orders

**OpenAlgo + Broker Checks Now `PASS`** (`09:05 IST`, zero engines launched):

### Verified Live Readiness (`2026-12-09 09:05 IST`)
- **`OpenAlgo` & Auth:** Running in `tmux` (`openalgo: 1 windows`), WebSocket connected, **`analyze_mode: True`** (`mode: 'analyze'`, `total_logs: 74`).
- **Broker Flatness:** `POSITIONS: []` (`0` open positions), `ORDERBOOK: []` (`0` open/pending orders) — **`VERIFIED_FLAT`**.
- **Pre-Flight Scripts:**
  - `forward_test_runner.py` passed (`T01 +Rs 2,740.00`, `T02 +Rs 2,935.00`, `Total: Rs 5,675.00`, `0/2` SLs).
  - `morning_launch.py --dry-run` verified Equity watchlist `['TITAN', 'LT', 'M&M', 'TRENT']` + `[INDEX ROTATION] SENSEX DTE=1 (< 2) -> Switched to NIFTY (NFO | Expiry: 15-DEC-26 | 6 DTE | Lot: 65)` + `[OPTIONS BIAS] Selected PE (structure:spot_lt_pdl...)`.

---

### Important Pre-Open Warning (`09:15` Timing Recommendation)
At `09:03:57 IST` (before market open), pre-market option spreads (`NIFTY15DEC2625700PE` `₹1.40`, `25650PE` `₹0.65`) exceeded the `0.5%` spread cap, so [daily_targets.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/daily_targets.json#L14-L19) fell back to `config.CANDIDATE_STRIKES` (`NIFTY01DEC2626200CE` — expired Dec 1 `CE` strikes).

**Recommended Launch Action (when ready):**
1. Wait until live market quotes & tight option spreads stream after **`09:15:30 IST`** (all 3 engines observe/cooldown through `09:30 IST`, Equity observes through `10:15 IST`).
2. Then run **once**:
   ```bash
   python3 morning_launch.py --attach
   ```
   That re-runs `screen_strikes` on live tight spreads to overwrite `NIFTY01DEC26...` with active `NIFTY15DEC26...` strikes before launching `algo_sess0`.
3. Immediately after launch (`09:16–09:18 IST`), verify `./status.sh` and confirm `options` pane loaded `NIFTY15DEC26...` strikes (`not NIFTY01DEC26...`).

**Status:** All `8/8` pre-market checks are now **GREEN / READY FOR AUTHORIZED POST-09:15 LAUNCH** (`Analyze / Paper Mode`). Let me know if you want me to run anything else or monitor launch after `09:15 IST`.
