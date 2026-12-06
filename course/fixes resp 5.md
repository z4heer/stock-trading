Analyzed test_ws2_equity_feed_health.py:L120-178
Analyzed engine.py:L155-215
Analyzed liquidity_tracker.py:L1-95
Ran inspect OpenAlgo SDK signatures and port 5000
Analyzed engine.py:L903-940
Ran check on_3m_candle timestamp handling
Analyzed broker_adapter.py:L630-725
Analyzed broker_adapter.py:L1095-1185
Edited broker_adapter.py
Edited feed_health.py
Analyzed engine.py:L1-55
Analyzed engine.py:L760-815
Edited engine.py
Analyzed engine.py:L960-1190
Analyzed engine.py:L1520-1672
Edited engine.py
Analyzed engine.py:L1-50
Analyzed engine.py:L700-865
Edited engine.py
Analyzed engine.py:L545-590
Analyzed engine.py:L1475-1585
Analyzed engine.py:L1585-1690
Analyzed engine.py:L690-755
Edited engine.py
Edited live_runner.py
Ran regression test check after P0 fixes · Exited with code 1
Analyzed engine.py:L1075-1125
Edited engine.py
Analyzed engine.py:L960-1015
Analyzed engine.py:L840-870
Edited engine.py
Ran regression test check after P0 fixes · Exited with code 1
Analyzed output.txt:L40-135
Edited engine.py
Edited engine.py
Ran regression test check after P0 fixes · Exited with code 1
Edited engine.py
Ran regression test check after P0 fixes · Exited with code 1
Edited engine.py
Ran regression test check after P0 fixes
Created INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md
Edited DAILY_LAUNCH_CHEATSHEET.md
Analyzed test_internet_outage_recovery.py:L630-690
Analyzed test_internet_outage_recovery.py:L680-702
Analyzed test_internet_outage_recovery.py:L140-190
Edited test_internet_outage_recovery.py
Ran run full test suite and forward test · Exited with code 1
Ran check OpenAlgo gateway and status script
Analyzed output.txt:L70-185
Analyzed output.txt:L186-272
Edited test_internet_outage_recovery.py
Analyzed liquidity_tracker.py:L170-200
Edited liquidity_tracker.py
Ran run full test suite and forward test · Exited with code 1
Ran git diff stat check
Edited test_internet_outage_recovery.py
Ran run full test suite and forward test · Exited with code 1
Analyzed engine.py:L985-1065
Analyzed engine.py:L1065-1145
Edited engine.py
Ran run full test suite and forward test
Ran git diff stat check
Analyzed output.txt:L20-60
Analyzed output.txt:L160-210
Analyzed output.txt:L211-227

All **P0** and **P1** disconnect/recovery remediations and targeted tests have been implemented on `feat/phase2-engine-alignment` without modifying existing strategy entry rules, risk parameters, or live-mode toggles.

---

### 1. Exact Files & Functions Changed

- [broker_adapter.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py)
  - **`BrokerAdapter.__init__`**: Added `_ws_reconnect_attempts`, `_ws_next_reconnect_mono`, `_last_ws_connect_err`, and checked bool return on `client.connect()`.
  - **`_replay_subscriptions`**, **`reconnect_ws`**, **`maybe_reconnect_ws`**, **`resubscribe_quote`**: Implemented bounded WebSocket reconnection (`2.0 -> 5.0 -> 15.0` / `30.0s` backoff), automatic re-subscription of `self.subscribed`, and cooldown-paced socket recovery inside `resubscribe_quote`.
  - **`place_stoploss_order`**: Added protective `SL` order helper (`price_type="SL"`, `trigger_price`) in `SIMULATION`/`OPENALGO` Live mode, logging explicit Analyze/Paper software-SL limitation when Analyze Mode is active.
- [feed_health.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/feed_health.py)
  - **`FeedHealthMachine`** (`attempt_recovery`, `process_quote`, `needs_reconciliation`, `mark_reconciled`): Allowed slow cooldown-respecting (`dead_probe_cooldown_sec = 60.0s`) WS reconnect + REST probes in `FEED_DEAD` and tracked `reconcile_pending` + `last_outage_sec` across `FEED_RESUMED`.
  - **`inspect_broker_exposure`** & **`reconcile_exit_before_submit`**: Shared broker position (`OPEN`/`FLAT`/`API_ERROR` with signed `netqty`) and orderbook (`WAIT_OPEN_EXIT`/`ALREADY_FLAT`/`PROCEED_EXIT`) reconciliation helpers.
- [engine.py (Options Momentum)](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py)
  - **`sync_strike_indicators`**: Added `force_rehydrate=True` path to refresh intraday 3m bars and `session_vwap` after prolonged outages.
  - **`save_options_state`**, **`load_options_state`**, **`reconcile_options_broker_state`**: Added disk persistence (`logs/options_momentum_state.json`), startup/reconnect broker reconciliation, orphan option adoption, and `API_ERROR` entry blocking.
  - **`_execute_exit`** & **`execute_validated_entry`**: Reconciles broker positions & open orders before exit submission, checks broker fills/open orders on lost BUY/SELL responses (`risk_guard.entry_reconciliation_blocked`), and throttles failsafe exit attempts.
  - **`run_v3_engine`**: Refuses stale ticks in candle formation (`fh_state == FEED_LIVE`), reconciles + backfills on `FEED_RESUMED`, wraps iteration inside `try...except Exception` (`5.0s` retry), and blocks shutdown while `in_trade` or `entry_reconciliation_blocked`.
- [engine.py (Equity Intraday)](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py)
  - **`EquitySweepEngine.__init__`** & **`has_unresolved_exposure`**: Tracks `entry_blocked_unreconciled`, `exit_submission_unknown`, `reconcile_required_after_outage`, and throttled `_last_failsafe_exit_mono`.
  - **`load_and_reconcile_state`**, **`reconcile_after_outage`**, **`_finalize_closed_via_reconcile`**, **`_replay_historical_bars`**: Sets `entry_blocked_unreconciled` on `API_ERROR` at startup/outage, reconciles active/pending/orphan positions on `FEED_RESUMED`, and deduplicates backfilled 3m bars (`>= 60s` outage).
  - **`_plan_execution_and_gates`**, **`_execute_entry_plan`**, **`_close_active_position`**, **`check_pending_limit_order`**: Blocks entries on unresolved/unreconciled states; reconciles lost BUY/SELL responses; preserves `pending_limit` (`cancel_requested=True`) if `cancel_order` or `get_orderbook()` fails at TTL/cutoff; wraps `run_equity_engine` loop with `except Exception` + preserves exposure past `DAILY_HALT` / `13:30`.
- [engine.py (LIQ_VWAP)](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py), [liquidity_tracker.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/liquidity_tracker.py), [live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py)
  - **`SharedBrokerBridge.place_entry_order` & `reconcile_entry_order`**: Converts lost BUY responses to `submission_unknown` and reconciles via `get_orderbook()` + `get_positions()`.
  - **`LiquidityVWAPEngine.reconcile_on_startup` & `reconcile_after_outage` & `_enter_trade`**: Halts/blocks new entries when `positions=None` (`STARTUP_POSITIONS_API_ERROR`), reconciles active/orphan positions (`RECOVERY_REQUIRED`) on `FEED_RESUMED`.
  - **`LiquidityTracker._evaluate_mss`**: Normalizes tzinfo during timestamp comparisons so mixed-tz startup/hydration never raises `TypeError`.
  - **`FeedHealthWatchdog` & `run_live` & `_process_live_tick_step`**: Auto-triggers `maybe_reconnect_ws` when `ws_connected=False`, runs `reconcile_on_startup` before aborting on missing PDH/PDL (preserving persisted open exposure), runs post-outage reconciliation + 1m bar backfill on `FEED_RESUMED`, and wraps `run_live` loop in `except Exception`.
- **Documentation & Tests:**
  - [INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md) (new Hinglish disconnect & recovery runbook) and link in [DAILY_LAUNCH_CHEATSHEET.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/DAILY_LAUNCH_CHEATSHEET.md).
  - [tests/test_internet_outage_recovery.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py) (expanded to 12 targeted outage/recovery/reconciliation tests).

---

### 2. Before / After Behaviour Summary (P0 & P1)

| Finding | Before | After |
|---|---|---|
| **P0-1: `BrokerAdapter` WS reconnect** | `connect()` ran once in `__init__`; permanent REST fallback if startup/mid-day WS dropped. | Bounded `reconnect_ws` / `maybe_reconnect_ws` (`2s -> 5s -> 15s -> 30s` backoff) replays `self.subscribed` automatically. |
| **P0-2: `FeedHealthMachine` `FEED_DEAD` lock** | `attempt_recovery` returned `FEED_DEAD` permanently after 3 failed attempts (`35s`/`60s`). | Retries WS reconnect + 1 REST probe every `60s` (`dead_probe_cooldown_sec`); recovers cleanly to `FEED_LIVE` when ticks return. |
| **P0-3: Options & Equity duplicate entries/exits** | Blind `SELL` retry on `FEED_DEAD` / failed verify; lost `BUY` returned `None` allowing duplicate entry. | Pre-exit `reconcile_exit_before_submit` + post-submit `inspect_broker_exposure`/`get_orderbook()` prevents duplicate BUY/SELL and adopts filled exposure. |
| **P0-4: Equity pending LIMIT clear on failure** | Cleared `self.pending_limit = None` at TTL/cutoff even when `cancel_order` and `get_orderbook()` failed. | Keeps `pending_limit` (`cancel_requested=True`) and `has_unresolved_exposure=True` until broker confirms cancellation or partial/full fill. |
| **P0-5: Startup/runtime API errors** | Options had no state file; Equity proceeded cleanly on startup `positions=None`; `LIQ_VWAP` stayed `IDLE` if offline with no state file and could abort on missing PDH/PDL before checking state. | `API_ERROR` sets `entry_blocked_unreconciled` / `DAILY_HALT`; `options_momentum_state.json` + startup orphan adoption active; `LIQ_VWAP` checks `reconcile_on_startup` before PDH/PDL abort. |
| **P0-6: Loop crash resilience** | No per-iteration `try...except Exception` in `run_v3_engine`, `run_equity_engine`, or `run_live`. | All three runner loops catch transient exceptions, persist state, wait `5s`, and continue while exposure/pending state remains open. |
| **P1-7 & P1-8: `FEED_RESUMED` reconcile & backfill** | Only initial startup hydrated candles; no broker check when feed returned after outage. | Tracks `reconcile_pending` + `outage_sec`; reconciles broker positions/orderbook before unlocking entries and rehydrates `1m`/`3m` candles if outage `>= 60s`. |
| **P1-9: Protective SL during outage** | Only software SL; no `SL` helper or Analyze-mode distinction. | Added `BrokerAdapter.place_stoploss_order` (`SL` with `trigger_price` in Live mode, `analyze_software_sl` warning in Analyze/Paper), keeping existing default software trailing unchanged until broker SL-M workflow is enabled. |
| **P1-10: Operator outage runbook** | Scattered `429` / tmux notes only. | Dedicated [INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md). |

---

### 3. Full Test Output Against Final Working Tree

Command executed: `./venv/bin/python -m unittest discover -s tests -v && ./venv/bin/python engines/liquidity_vwap/forward_test_runner.py`

- **All Unit & Failure-Injection Tests (in-memory/mocked broker fixtures):**
  - **`Ran 83 tests in 2.553s`** — **`OK`** (`0` failures, `0` errors, `0` skipped).
  - Includes all 71 prior Phase 2 / workspace tests plus all 12 targeted outage/recovery tests in [test_internet_outage_recovery.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py):
    - `test_2min_outage_liq_vwap_with_open_position_and_pending_exit` ... ok
    - `test_5min_outage_liq_vwap_open_position_lost_exit_response_and_recovery` ... ok
    - `test_15min_outage_liq_vwap_boundary_expiry_and_eod_runner_lock` ... ok
    - `test_broker_adapter_api_failure_returns_none_and_respects_resubscribe_rules` ... ok
    - `test_ws_reconnect_bounded_backoff_and_repeated_failures` ... ok
    - `test_startup_offline_blocks_entries_and_preserves_open_positions` ... ok
    - `test_lost_buy_and_sell_responses_zero_duplicates_across_all_three_engines` ... ok
    - `test_equity_pending_limit_failed_cancel_and_partial_fill_recovery` ... ok
    - `test_feed_resumed_reconciliation_and_candle_backfill_across_engines` ... ok
    - `test_equity_intraday_2m_5m_15m_outage_blocks_entries_and_retains_unresolved_exit` ... ok
    - `test_options_momentum_outage_blocks_entries_and_retains_trade_on_exit_verify_failure` ... ok
    - `test_place_stoploss_order_modes` ... ok
- **Synthetic Forward Test (`engines/liquidity_vwap/forward_test_runner.py`):**
  - `T01 | NIFTY03DEC2625500CE | Qty: 65 | Liq: PDL | Entry: 75.0 -> Exit: 118.0 (TARGET_3R_HIT) | BE Armed: True | PnL: Rs 2,740.00`
  - `T02 | NIFTY03DEC2625600PE | Qty: 65 | Liq: FRESH_SWING_HIGH | Entry: 78.0 -> Exit: 124.0 (TARGET_3R_HIT) | BE Armed: True | PnL: Rs 2,935.00`
  - `Total Session Realized PnL: Rs 5,675.00 | Full SLs: 0/2`

---

### 4. Live OpenAlgo Analyze/Paper-Mode Connectivity Status

- Local OpenAlgo directory (`~/trading-projects/openalgo`) exists, and OpenAlgo gateway status was checked directly via `./status.sh` and HTTP probe to `http://127.0.0.1:5000/`:
  - Output: **`OpenAlgo: DOWN | tmux: [none]`** (HTTP `000`, gateway stopped on Sunday/offline).
- **Result:** Live OpenAlgo Analyze/Paper-mode socket & order-book recovery has **not** yet been tested against a running OpenAlgo + Fyers broker instance in this session and remains required before live promotion.

---

### 5. Updated Operator Runbook

- Created [docs/INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md) with step-by-step Hinglish commands covering connectivity verification, `./status.sh`, `logs/rest_rate_limit_lock.json`, state-file inspection, live OpenAlgo `get_positions()` / `get_orderbook()` querying, `tmux capture-pane`, and safe `--liq-vwap-only` / `--no-restart` recovery.

---

### 6. Explicit Remaining Limitations

1. **Software SL vs. Broker SL During Local Outage:** Existing strategies still default to software trailing (`INITIAL_SL -> BREAKEVEN -> PROFIT_TRAIL`). While `BrokerAdapter.place_stoploss_order` provides an `SL` primitive for Live mode, Analyze/Paper Mode does not match exchange `SL-M` orders (`analyze_software_sl`), and automatic `SL` order bracket placement/cancellation on every trail step is not wired into the entry flows (preserved unchanged per strategy non-redesign constraint). If home internet fails while holding an unprotected live position, software stops cannot execute until connectivity returns or manual broker action is taken.
2. **In-Progress Bar Gaps vs. Closed Candles:** Post-outage candle rehydration (`>= 60s` outage) backfills completed historical `1m`/`3m` candles via REST (`fetch_intraday_history` / `fetch_multi_day_history`) upon `FEED_RESUMED`, subject to broker history availability and `60s` 429 rate-limit locks; it cannot synthesize live bid/ask depth spreads from historical bars.
3. **Mocked vs. Live Validation:** All 83 automated unit/outage tests use in-memory/mocked broker fixtures (`_OutageAwareRootBroker`, `_MockLiqLiveRootBroker`). Live OpenAlgo Analyze-mode validation (disconnecting local Wi-Fi/ethernet during market hours while OpenAlgo is logged into Fyers) is still required to confirm SDK WebSocket thread behavior (`client.connect()` / `disconnect()` / `placeorder` timeout exceptions) end-to-end.
