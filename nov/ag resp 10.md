Analyzed equity_sweep_state.json:L1-90
Analyzed options_momentum_state.json:L1-17
Analyzed rest_rate_limit_lock.json:L1-8
Ran check post-outage PIDs, OpenAlgo, and Equity telemetry
Ran capture all engine tmux logs during outage and recovery
Analyzed output.txt:L90-215
Ran check live engine recovery status now
Analyzed output.txt:L215-315
Analyzed equity_sweep_state.json:L1-90
Analyzed rest_rate_limit_lock.json:L1-8
Ran check Equity post-outage reconcile completion
Timed 40s

Monitoring recovery across all three engines: LIQ_VWAP (`PID 2951`) has already resumed `SCANNING_LIQUIDITY`, while Equity (`PID 46813`) and Options Momentum (`PID 2873`) resumed WebSocket feeds and are observing the active 60s REST `429` cooldown (until `12:08:31 IST`). Waiting ~40 seconds to verify post-cooldown reconciliation and broker backfill completion.

Analyzed equity_sweep_state.json:L1-91
Analyzed options_momentum_state.json:L1-17
Analyzed rest_rate_limit_lock.json:L1-8
Ran verify post-cooldown PIDs, OpenAlgo, and Equity telemetry
Ran capture final post-recovery engine panes
Analyzed output.txt:L105-215
Ran check Options and LIQ_VWAP telemetry tails

### Round 6B Phase 5 — Controlled WAN Interruption Retest Report

**Verdict: PASS** (all three engines and OpenAlgo stayed up continuously with zero crashes, respected REST `429` cooldowns without duplicate bursts, reconciled and backfilled cleanly post-restoration, cleared all recovery blocks, and submitted zero orders; `analyze_mode = True` throughout).

---

#### 1. Process Continuity & Post-Restoration State (`12:08:52–12:09:05 IST`)

All four preflight PIDs remained running continuously with **zero restarts**:

| Component | PID | Execution Mode | Post-Recovery Status |
| :--- | :--- | :--- | :--- |
| **OpenAlgo** (`openalgo:0`) | `1459` | `analyze_mode = True` | Connected; order-update WS & market-data WS restored; serving REST & WS |
| **Options Momentum** (`algo_sess0:0`) | `2873` | `--auto` (`PAPER` telemetry / Analyze) | `[FEED_LIVE]`, `SENSEX10DEC2684800CE @ ₹218.30`, `149` 3m candles hydrated, `in_trade: false`, `stage: "IDLE"`, `entry_reconciliation_blocked: false` |
| **Equity Intraday** (`algo_sess0:1`) | `46813` | `--auto` (`ANALYZE \| OPENALGO`) | `[FEED_LIVE]` all 5 streams, `HUNTING_SETUP`, `startup_history_pending: false`, `reconcile_required_after_outage: false`, `entry_blocked_unreconciled: false` |
| **LIQ_VWAP** (`algo_sess0:2`) | `2951` | `--auto` (`PAPER` simulator) | Fresh WS ticks restored (`@ ₹83845.76` -> `₹83888.66`), `SCANNING_LIQUIDITY` (`19` levels) |

---

#### 2. Timestamped Outage & Recovery Timeline

- **`12:02:04 IST` (Preflight):** `analyze_mode=True`, open positions `[]`, open orders `[]` (`40` historical orders), shared `429` lock inactive (`RATE_LIMIT_LOCK_ACTIVE=False`), Equity flat with valid locked `ORH/ORL` on all 4 symbols.
- **`12:04:01 IST` (Pre-disconnect baseline):**
  - LIQ_VWAP actively scanning: `[12:04:01] SENSEX 83859.17 | Levels 19 | SCANNING_LIQUIDITY`.
- **`~12:04–12:06 IST` (Controlled WAN Disconnect & Stale/Dead Detection):**
  - Equity (`PID 46813`): `FEED_LIVE -> FEED_STALE (stale_exchange_ts(30.1s))` across `SENSEX`, `TECHM`, `TCS`, `INFY`, `HCLTECH` -> `[WS DESYNC] connected=False, authenticated=False` -> `FEED_DEAD` (`60.5s`, `121.1s`, `182.1s`), timeout triggered `60s` REST cooldown (`[429 COOLDOWN]`) without spawning repeated full-watchlist history bursts.
  - Options Momentum (`PID 2873`): timed out on quote REST, entered `[429 COOLDOWN]` & `[FEED PAUSED - 429 COOLDOWN] Waiting on passive WebSocket ticks (sleeping 5s)...`, kept entries paused cleanly.
  - LIQ_VWAP (`PID 2951`): `tick_age=30.0s / 45.0s / 60.0s -> FEED DEAD` -> `[WS DESYNC]` -> paused recovery during `[429 COOLDOWN]` (`tick_age=69.5s..157.6s (60s REST cooldown active)`).
- **`12:06:01 IST` (Last Equity bar event during transition):** `MSS_INVALIDATED HCLTECH` logged cleanly.
- **`12:06:18.85 IST` (`rest_rate_limit_lock.json` by `PID 2951`):** `60s` cross-process cooldown active until `12:07:18.85` as router WAN came back up.
- **`12:07:14.77 – 12:07:36 IST` (Local OpenAlgo Upstream & Client WS Reconnect):**
  - OpenAlgo restored broker order-update WS (`12:07:14.767`) and re-authenticated clients (`12:07:27`).
  - LIQ_VWAP re-subscribed WS and resumed scanning (`[12:07:21] SENSEX 83845.76 / ₹83864.76`).
  - Equity re-subscribed all 5 instruments and transitioned `FEED_DEAD -> FEED_LIVE` across `SENSEX` (`₹83856.42`), `TECHM` (`₹962.65`), `TCS` (`₹2645.40`), `INFY` (`₹1214.80`), `HCLTECH` (`₹1501.80`).
  - **`12:07:31.04 IST`:** `PID 2873` wrote a `60s` cross-process REST `429` lock (`until 12:08:31.04` / `until_epoch: 1796625511.038`).
  - **Key Verification (Coalescing + 429 Cooldown Respect):** During `12:07:31–12:08:31`, Equity (`PID 46813`) remained entry-blocked and emitted **zero** `OUTAGE_RECONCILE_FAILED` / **zero** premature REST calls while the shared lock was active.
- **`12:08:31.42 – 12:08:33.28 IST` (Post-Cooldown Automatic Recovery Completion):**
  - `12:08:31.405`: OpenAlgo collected `316` candles for Options Momentum (`[FEED RESUMED] SENSEX10DEC2684800CE @ ₹218.00`, `149` 3m candles hydrated in `0.17s`, `options_momentum_state.json` saved cleanly at `12:08:31.423`).
  - `12:08:31.868789+05:30`: Equity (`PID 46813`) ran **exactly one coalesced** `reconcile_after_outage(outage_sec=191.7)`:
    - Verified broker `positionbook` & `orderbook` (`[]` open positions, `0` open orders).
    - Executed **exactly 4 paced historical backfill calls** in OpenAlgo (`12:08:32.014`, `12:08:32.418`, `12:08:32.829`, `12:08:33.279` — `58 total candles` per stock, zero `429` errors, zero duplicate bursts).
    - Emitted a **single** `OUTAGE_RECONCILED_OK` (`"outage_sec": 191.7, "startup_history_reconciled": false`) in [equity_sweep_telemetry.jsonl](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl).
    - Saved [equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_state.json) at `12:08:31.868789+05:30` with all recovery blocks cleared.
- **`12:09:05 IST`:** LIQ_VWAP confirmed live scanning (`[12:09:05] SENSEX 83888.66 | Levels 19 | SCANNING_LIQUIDITY`), Options Momentum scanning live (`C:218.30`).

---

#### 3. Post-Restoration Verification Checklist

1. **Equity Intraday ([equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_state.json)):**
   - `active_position`: `null`, `pending_limit`: `null`
   - `entry_blocked_unreconciled`: `false`
   - `reconcile_required_after_outage`: `false`
   - `startup_history_pending`: `false`
   - `pending_outage_sec`: `0.0`, `backfilled_outage_syms`: `[]`
   - Valid locked OR preserved for all 4 symbols (`or_bar_count: 20`, `or_locked: true`):
     - `TECHM`: `ORH 955.55 / ORL 917.0`
     - `TCS`: `ORH 2626.0 / ORL 2555.5`
     - `INFY`: `ORH 1217.7 / ORL 1182.1`
     - `HCLTECH`: `ORH 1484.8 / ORL 1448.0`
2. **Options Momentum ([options_momentum_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/options_momentum_state.json)):**
   - `in_trade`: `false`, `stage`: `"IDLE"`, `entry_reconciliation_blocked`: `false`.
   - *Operational observation (non-WAN):* Upstream Fyers `/data/quotes` on `SENSEX26D1084800CE` continues to exhibit periodic `429` throttling (e.g. `12:09:01–12:09:04` in OpenAlgo logs), handled cleanly via the existing `60s` REST cooldown / passive WS fallback.
3. **LIQ_VWAP:**
   - Running `--auto` in `PAPER` internal simulator mode; `SCANNING_LIQUIDITY` live at `12:09:05 IST`.
4. **OpenAlgo & Broker Safety Snapshot (Post-Recovery):**
   - `OPENALGO_ANALYZE_MODE`: `True` (LIVE trading disabled)
   - `BROKER_OPEN_POSITIONS`: `[]`
   - `BROKER_OPEN_ORDERS`: `[]`
   - `BROKER_TOTAL_ORDERS_COUNT`: `40` (unchanged from preflight `40` — **zero orders submitted**).
   - `RATE_LIMIT_LOCK_ACTIVE`: `False` (`NOW: 1796625542.54 > until_epoch: 1796625511.038`).

---

### Conclusion

All previously observed Phase 5 defects (multi-symbol duplicate Equity reconciliation bursts, un-retried `429` failures during recovery, and startup history/empty-OR lock hazard) are resolved and verified in live `ANALYZE`/`PAPER` operation under genuine router WAN disconnection and cross-process `429` cooldown contention. **Round 6B Phase 5 passes cleanly.**
