Stage 2 EOD archive (`2026-12-09__154128`) aur `today_eod_raw.txt` ekdum clean aur `COMPLETE` hai (`broker_status: VERIFIED_FLAT`, `Baseline SHA256 Check: OK`, `invalid_json=0`, `invalid_ts=0`). Ab aap safely `algo_sess0` tmux session ko stop kar sakte hain.

Neeche **Wednesday, 9 December 2026** ke forward paper-trading validation session ke chaaro standardized EOD reports hain, jisme **Operational Safety** aur **Strategy Metrics** ko strictly alag rakha gaya hai.

---

## Report 1: Options Momentum V4.0 (`engines/options_momentum/engine.py`)

### Operational Safety & Governance

* **Execution Mode & Broker Parity:** `PAPER` (`analyze_mode: true`) | `broker_status: VERIFIED_FLAT` | `entry_reconciliation_blocked: false` | `in_trade: false`
* **Protective SL Architecture:** Software-managed SL monitoring active (`BrokerAdapter.place_stoploss_order()` remains unwired helper — no broker-side SL order integrated).
* **Round 7 Telemetry & Depth Handling:**
* Structured candidate telemetry cleanly logged (`SESSION_INIT: 1`, `CANDIDATE_EVALUATED: 84`, `CANDIDATE_REJECTED: 84`, `SESSION_END: 1`).
* `OPTIONS_ALLOW_NO_DEPTH_FALLBACK=TRUE` verified live: 83 of 84 candidate evaluations progressed through `NO_DEPTH_LTP_ONLY` into full 3-minute confluence checks instead of blind depth drops; 1 evaluation (`14:10:45 IST`) observed L2 depth (`spread_status: "0.34%"`).
* `midday_reassessment_enabled: true` active at `SESSION_INIT`.


* **Feed-Health & HTTP 429 Recovery:**
* 4 `FEED_STALE -> FEED_RECOVERING -> FEED_LIVE` cycles (`stale_exchange_ts` of `61.4s`, `55.1s`, `22.3s`, and `1434.1s` during OpenAlgo DNS/WS reconnect at `14:09 IST`) plus 3 `60s REST cooldown` passive-WS waits — all recovered cleanly without crash or stale order entry.


* **Session Handover:** Clean transition to `SESSION_HANDOVER` (`SESSION_END` at `14:10:47 IST`, active symbol `NIFTY15DEC2626300CE`).



### Strategy Metrics (Session `2026-12-09`)

* **Executed Trades (`v3_paper_trades_log.csv`):** `0` (`session_rows=0`)
* **Net Realized P&L:** `₹0.00` (Daily Loss Cap: `-₹1,200.00`)
* **Win Rate / Avg R / MFE / MAE:** `NOT_CAPTURED` (0 trades executed; telemetry `mfe_r: 0.0`, `mae_r: 0.0`)
* **Candidate Rejection Breakdown (`84` evaluations across `26350CE` -> `26400CE` -> `26350CE` -> `26300CE`):**
* Primary blocker: `BELOW_OR_AT_VWAP` & `EMA_NOT_BULLISH` (sustained intraday option premium decay below VWAP from `10:00 IST` onward).
* Morning momentum blocker (`09:39–09:48 IST`): `EMA_EXTENSION_EXCEEDED` (`+8.15%` to `+19.90% > +8%` chase guard), followed by `BEARISH_OR_DOJI_CANDLE` / `VOL_BELOW_THRESHOLD` on pullback.





---

## Report 2: Cash Equity Liquidity Sweep V2.1 (`engines/equity_intraday/engine.py`)

### Operational Safety & Governance

* **Execution Mode & Broker Parity:** `ANALYZE | OPENALGO` (`analyze_mode: true`) | `broker_status: VERIFIED_FLAT` | `active_position: null` | `pending_limit: null`
* **Reconciliation & Outage Safety Flags:** `entry_blocked_unreconciled: false`, `reconcile_required_after_outage: false`, `startup_history_pending: false`.
* **Protective SL Architecture:** Software-managed SL monitoring active (`BrokerAdapter.place_stoploss_order()` remains unwired helper).
* **Opening Range (`OR`) Lock Integrity:** All 4 watchlist instruments locked cleanly at `17` 3-minute bars (`or_locked: true`):
* `BAJFINANCE`: ORH `1096.40` | ORL `1080.50`
* `TECHM`: ORH `967.90` | ORL `947.85`
* `ICICIBANK`: ORH `1680.90` | ORL `1664.70`
* `HDFCBANK`: ORH `873.20` | ORL `861.30`


* **Outage & Feed-Health Recovery:**
* Brief `empty_or_non_dict_quote` at startup and `stale_exchange_ts(62.4s)` around `11:10 IST` DNS hiccup recovered cleanly (`FEED_STALE -> FEED_RECOVERING -> FEED_LIVE`), followed by `OUTAGE_RECONCILED_OK` (`outage_sec: 10.5` at `11:11:05 IST`).


* **Session Handover:** Clean handover to `SESSION_HANDOVER` via `SESSION_HANDOVER_1315_NO_POSITION` at `13:15:00 IST`.



### Strategy Metrics (Session `2026-12-09`)

* **Executed Trades (`equity_paper_trades_log.csv`):** `0` (`session_rows=0`)
* **Net Realized P&L:** `₹0.00` (Daily Loss Cap: `-₹800.00`)
* **Win Rate / Avg R / MFE / MAE:** `NOT_CAPTURED` (0 trades executed)
* **Setup Funnel (`DETECTED != EXECUTED`):**
* **Detected (`SWEEP_ARMED`):** `10` sweeps armed across `BAJFINANCE` (5), `TECHM` (2), `ICICIBANK` (2), and `HDFCBANK` (2) — **none executed**.
* **Rejected / Expired (`21` events):** `MSS_INVALIDATED: 16` (`2_consec_closes` beyond level), `RECLAIM_WINDOW_EXPIRED: 4` (`3x VOLUME_BELOW_1X_SMA20`, `1x CLOSE_NOT_ABOVE_LEVEL`), and `PRE_TRADE_GATE_REJECTED: 1` (`HDFCBANK` SHORT at `11:30:00 IST` blocked for `INSUFFICIENT_TARGET_ROOM(1.41R<1.50R)`).





---

## Report 3: Liquidity Sweep + VWAP (`LIQ_VWAP` — `engines/liquidity_vwap/`)

### Operational Safety & Governance

* **Execution Mode & Broker Parity:** `Internal PAPER simulator` (`--live` disabled, `analyze_mode: true`) | `broker_status: VERIFIED_FLAT` | `active_position: null` | `recovered_positions: []`
* **Protective SL Architecture:** Software-managed SL monitoring active (`BrokerAdapter.place_stoploss_order()` remains unwired helper).
* **Round 7 Fixes Observation:**
* **Bar-Close Timestamp Evaluation (`eval_dt=now`):** Zero false `future_timestamp` `QUOTE_WARN` skips across the entire `09:16–15:15 IST` session (`120` total telemetry lines, `3` session records, `invalid_json=0`, `invalid_ts=0`).
* **Pre-Trade 1R Headroom Guard (`ABORT_INSUFFICIENT_HEADROOM`):** Guard armed in code; `0` candidate entries reached pre-trade headroom check today (`NOT_TRIGGERED_IN_SESSION`).


* **Auxiliary Stream Isolation:** `forward_test_telemetry.jsonl` (`liq_vwap_forward_test_aux`) had `0` session records and remained strictly segregated from primary telemetry.
* **Session Handover:** Clean exit at `15:15:00 IST` (`DAILY_HALT`, `reason: "SESSION_END"`).



### Strategy Metrics (Session `2026-12-09`)

* **Executed Trades (`paper_trades_log.csv`):** `0` (`session_rows=0`)
* **Net Realized P&L:** `₹0.00` (Daily Loss Cap: `-₹1,200.00`)
* **Win Rate / Avg R / MFE / MAE:** `NOT_CAPTURED` (0 trades executed)
* **Market Structure & Level Progression (`NIFTY` `15DEC26`, `6 DTE`, Lot `65`):**
* `09:16:27 IST` (`PRE_MARKET_SET`): `PDH: 26142.05` | `PDL: 25873.95`.
* `13:36:00 IST` (`MSS_LEVELS_PRUNED`): Bearish MSS triggered on break of `FSL_1319`, pruning 24 stale intraday swing levels (`11 FSH` + `13 FSL`) before `PDL` (`25873.95`) was tested around `14:15 IST`, with no qualifying reclaim entry before the `14:45 IST` cutoff.





---

## Report 4: Consolidated System Audit & Session Verdict (`2026-12-09`)

### System-Wide Reconciliation & Safety Summary

* **Git & Archive Integrity:** Branch `dev` (`HEAD: bec9b5f763840260f7f722488b14b3d7c512ed32` — note: clean `dev` baseline; `Baseline SHA256 Check: OK`, `Files hashed=30`, `Completeness=COMPLETE`). Stage 2 archive preserved Stage 1 (`2026-12-09`) and created `2026-12-09__154128` (`Warnings=1: archive_date_collision_preserved_prior_and_created:2026-12-09__154128`).


* **Broker & Exposure Parity:** `broker_status: VERIFIED_FLAT` (`open_positions: []`, `open_orders: []`, `total_orders_count: 0`, `errors: []`). All 3 engines match `0` open positions and `₹0.00` daily P&L.


* **Infrastructure Resilience:** OpenAlgo handled 3 brief Fyers DNS/WebSocket disconnects (`11:10`, `11:57`, and `14:09 IST` `Temporary failure in name resolution` / `ping/pong timed out`) and cross-process `broker_429_cooldown` (`60.0s`, cleared before EOD: `rate_limit_lock_before.active: false`) without any engine crash, ghost fill, or orphaned state.


* **Isolated Research Branch:** `feature/shadow-observer-p1 @ 3504fb8` remained unmerged and untouched during trading hours.

### Explicit Session Verdict: **PASS (Eligible Session 1 of 5–6 Target)**

* **Operational Safety Verdict:** **PASS** — Zero crashes, zero unreconciled/orphan exposures, `VERIFIED_FLAT` broker confirmation, complete SHA256-verified two-stage EOD archive, and clean verification of Round 7 telemetry (`CANDIDATE_EVALUATED`/`CANDIDATE_REJECTED`, `NO_DEPTH_LTP_ONLY` progression, and zero `LIQ_VWAP` timestamp skew).
* **Strategy Sample Note:** `0` trades executed across all 3 engines due to directional/VWAP/volume filters rejecting low-quality setups (`0` false entries on a choppy/drifting session). Session counts as **1 eligible clean validation day** toward the **5–6 full-session** target.



---

### Next Steps (Post-EOD)

1. **Stop `algo_sess0`:** Aap ab safely `tmux kill-session -t algo_sess0` chala sakte hain (kyunki `VERIFIED_FLAT` aur Stage 2 archive lock ho chuka hai).
2. **Code Upgrades (Whenever You're Ready):** Ab market closed hai, toh agar aap kahein toh hum ek clean branch par:
* Teeno engines ke uniform session window (**`09:30–14:45 IST` Entry | `15:10 IST` Flatten**) ka implementation, aur
* Standalone read-only **`tools/manual_copilot.py`** (`scan`, `check`, `watch`)
create karke full unit test suite run kar sakte hain!
