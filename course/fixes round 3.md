Analyzed broker_adapter.py:L550-980
Analyzed broker_adapter.py:L980-1200
Analyzed broker_adapter.py:L350-550
Analyzed broker_adapter.py:L150-350
Edited broker_adapter.py
Edited models.py
Edited liquidity_tracker.py
Analyzed engine.py:L400-525
Analyzed engine.py:L640-965
Analyzed engine.py:L1400-1760
Analyzed engine.py:L1-35
Analyzed engine.py:L580-640
Analyzed engine.py:L960-1120
Analyzed engine.py:L1760-1832
Edited engine.py
Analyzed engine.py:L830-1185
Analyzed engine.py:L1490-1910
Edited engine.py
Edited live_runner.py
Ran run existing unit test suite · Exited with code 1
Analyzed test_liq_vwap_acceptance.py:L15-135
Analyzed test_liq_vwap_acceptance.py:L515-720
Edited test_liq_vwap_acceptance.py
Ran run full verbose unit test suite · Exited with code 1
Edited test_liq_vwap_acceptance.py
Ran run full 71-test suite and forward test runner
Analyzed output.txt:L1-95
Ran git diff stat check
Analyzed output.txt:L96-184
Ran git working tree status

All remaining Phase 2 adversarial review corrections and failure-injection tests have been implemented on `feat/phase2-engine-alignment` without altering core strategy entry logic.

---

### 1. Exact File & Function-Wise Changes

- [models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py)
  - **`EngineState`**: Added `EXIT_SUBMISSION_UNKNOWN` and `RECOVERY_REQUIRED`.
  - **`EngineConfig`**: Added `quote_freshness_max_age_sec = 15.0`, `quote_future_skew_max_sec = 5.0`, `require_quote_timestamp_for_entry = False`, `exit_fallback_quote_max_age_sec = 3.0`, and `max_spot_outage_sec = 180.0`.
  - **`ActiveSweep`**: Added `session_window` metadata to track `"MORNING"` vs. `"AFTERNOON"` sweeps independently of level type.
  - **`Position`**: Added `side`, `original_qty`, `realized_gross_accrued`, `exited_qty_accrued`, `accounted_exit_fills`, `exit_submission_unknown`, and `exit_orderid`.

- [broker_adapter.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py)
  - **`_parse_depth_payload`**: Preserved optional `"exchange_ts"`, `"timestamp"`, and `"ltt"` keys when supplied in broker depth/quote payloads so downstream callers can validate quote age and future skew.

- [liquidity_tracker.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/liquidity_tracker.py)
  - Added `max_candles_history: int = 500` and **`_prune_auxiliary_state()`** to bound `candles_1m`, `levels`, `_fsh_consec_above`, `_fsl_consec_below`, and `_mss_broken_levels` at 500 entries.

- [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py)
  - **`SharedBrokerBridge._validate_live_quote` & `fetch_live_ltp`**: When `for_order_entry=True`, rejects rate-limited responses, `stale_cache`, stale `timestamp`/`quote_age_sec` (`>= 15.0s`), future timestamps (`> 5.0s` ahead), and missing timestamps when `require_quote_timestamp_for_entry=True`.
  - **`SharedBrokerBridge.place_exit_order`**: Parameterized `action="SELL"` (allowing `"BUY"` cover for negative/short recovered positions) and raised `AMBIGUOUS_SUBMISSION` on missing/ambiguous order confirmation responses rather than silently returning or allowing blind retries.
  - **`LiquidityVWAPEngine` recovery & multiple orphans**: Added `self.recovered_positions`, `has_unresolved_exposure`, `_serialize_position`, `_deserialize_position`, `_build_orphan_position`, and `_manage_recovered_positions`. In `reconcile_on_startup`:
    - Separates `positions=None`/API exceptions (`API_ERROR` preservation) from confirmed flat (`[]`).
    - Detects signed non-zero `netqty` (`!= 0`), flagging `RESTART_NEGATIVE_QTY_DETECTED` and setting `side="SHORT"` for `< 0` quantities so protective exits submit `"BUY"` instead of `"SELL"`.
    - Retains all discovered broker positions in `RECOVERY_REQUIRED` when multiple open positions exist (`len(pos_map) > 1`), blocks new entries, logs `[CRITICAL OPERATIONAL ALERT]`, and manages exits until all positions are confirmed flat.
    - Persists and restores custom per-position `option_sl` and `option_target` verbatim across restarts.
  - **Duplicate SELL protection & partial-exit accounting**: Added `_inspect_broker_position`, `_sync_exit_fills_from_orderbook`, `_reconcile_exit_state`, `_manage_single_position`, and `force_squareoff_eod`. Before submitting any exit (including EOD retries), reconciles broker `get_positions()` and `get_orderbook()`, checks for existing open exit orders, transitions ambiguous submission timeouts/errors to `EXIT_SUBMISSION_UNKNOWN`, accrues multi-leg partial-exit fills by `average_price` in `_finalize_closed_position` into net `daily_realized_pnl`, and never resubmits the original full quantity when a prior exit may already be accepted/open.
  - **Session tagging**: `on_1m_bar` tags sweeps with `session_window` (`"MORNING"` / `"AFTERNOON"`).

- [live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py)
  - **`_process_live_tick_step` & `run_live`**: Guards runner exit on `engine.has_unresolved_exposure` so at `>= 15:15` IST the loop stays alive (`[EOD CRITICAL] Exposure still open`) retrying reconciliation/exits until all active and recovered positions are confirmed flat. On wall-clock polling, expires **all** `"MORNING"` sweeps (`PDH`/`PDL`/`FSH`/`FSL`) at `>= 11:30` IST and all sweeps at `>= 14:45` IST.

---

### 2. Updated Automated Tests

Updates in [test_liq_vwap_acceptance.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_liq_vwap_acceptance.py):
- Updated `_MockLiqLiveRootBroker` to track `BUY` fills inside `positions_rows`.
- Updated `test_p0_4_and_p1_3_multiple_orphan_positions_and_persisted_halt_restore` for `RECOVERY_REQUIRED` multi-position retention and exit management.
- Expanded `test_p2_1_candles_1m_history_and_auxiliary_sets_bounded_at_500` to cover bounded auxiliary structures (`_fsh_consec_above`, `_fsl_consec_below`, `_mss_broken_levels`, `levels`).
- Added the 9 failure-injection and quote-freshness tests:
  - `test_fi_1_lost_sell_network_response_accepted_by_broker_zero_duplicate_sells`
  - `test_fi_2_repeated_eod_polling_after_ambiguous_sell_with_open_broker_sell`
  - `test_fi_3_multiple_orphan_positions_recovery_required_with_runner_continuation`
  - `test_fi_4_negative_signed_broker_net_quantity_detected_and_covered_with_buy`
  - `test_fi_5_position_api_failure_never_treated_as_flat`
  - `test_fi_6_fsh_fsl_morning_sweep_expires_at_1130_and_afternoon_preserved_until_1445`
  - `test_fi_7_quote_freshness_rejects_stale_missing_future_and_frozen_ws`
  - `test_fi_8_and_fi_9_restart_with_partial_sell_pnl_and_custom_sl_target`

---

### 3. Final Verification Output

Command executed:
`./venv/bin/python -m unittest discover -s tests -v && ./venv/bin/python engines/liquidity_vwap/forward_test_runner.py`

- **Unit & Failure-Injection Suite (mocked/synthetic broker fixtures):**
  - `Ran 71 tests in 2.498s` — **`OK`** (0 failures, 0 skipped).
- **Synthetic Forward Test (`engines/liquidity_vwap/forward_test_runner.py`):**
  - Exited with code `0`:
    - `T01 | NIFTY03DEC2625500CE | Qty: 65 | Liq: PDL | Entry: 75.0 -> Exit: 118.0 (TARGET_3R_HIT) | BE Armed: True | PnL: Rs 2,740.00`
    - `T02 | NIFTY03DEC2625600PE | Qty: 65 | Liq: FRESH_SWING_HIGH | Entry: 78.0 -> Exit: 124.0 (TARGET_3R_HIT) | BE Armed: True | PnL: Rs 2,935.00`
    - `Total Session Realized PnL: Rs 5,675.00 | Full SLs: 0/2`

---

### 4. Confirmation of `broker_adapter.py` Quantity & Order-Status Semantics

Directly observed in [broker_adapter.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py):
- **Signed Net Quantities (`get_positions`):**
  - In `OPENALGO` mode, parses `qty_val = int(float(r.get("quantity") or r.get("netqty") or r.get("net_quantity") or 0))`, preserving signed integers (`> 0` long, `< 0` short, `0` flat).
  - In `SIMULATION` mode, `_record_sim_position_fill` applies `signed_delta = qty_i if action == "BUY" else -qty_i`.
  - Returns `None` (never `[]`) on rate limits, HTTP 429, missing client, or exceptions so API outages are distinguishable from confirmed flat positions.
- **Orderbook Normalization (`_normalize_order_row` & `get_orderbook`):**
  - Returns `None` on rate limit / 429 / API error.
  - Lowercases `order_status` (`"complete"`, `"completed"`, `"filled"`, `"executed"`, `"traded"`, `"open"`, `"partial"`, `"pending"`, `"trigger pending"`, `"cancelled"`, `"canceled"`, `"rejected"`).
  - Computes `filled_quantity` from `filledqty`/`tradedqty` (defaulting to `qty` only when status is complete and raw filled count is absent, else `0`), `pending_quantity = max(0, qty - filled_qty)`, and `average_price` from `avg_price`/`price`.
- **Order Submission (`place_market_order`):**
  - Sends marketable `LIMIT` (`±0.2%`, `0.05` tick) in Analyze/Paper mode and `MARKET` in live mode; returns `{"status": "success", "orderid": orderid, "fill_price": fill_exact}` on broker acceptance (where `orderid` defaults to `"UNKNOWN"` if omitted by `resp`), or `None` on 429, missing LTP, API error, or exception.
- **Quote Freshness (`_try_ws_quote` & `get_quote`):**
  - `get_quote(..., for_order_entry=True)` bypasses `_get_cached_ws_quote`, the `0.6s` short cache, and the `< 10s` `_quote_cache` fallback.
  - `_try_ws_quote` rejects WebSocket feeds whose `(timestamp, ltt, ltp, volume)` signature remains frozen beyond `15.0s` locally.

---

### 5. Remaining Limitations & Scope Boundaries

1. **Order Submission vs. Order Execution vs. Confirmed Broker-Flat Status:**
   - **Order Submission (`place_exit_order`):** Returning `orderid` only proves the broker API accepted an order request (or timed out/failed ambiguously, moving the engine to `EXIT_SUBMISSION_UNKNOWN` to prevent duplicate sells). An `"UNKNOWN"` orderid returned by `place_market_order` triggers `AMBIGUOUS_SUBMISSION` reconciliation.
   - **Order Execution (`get_orderbook`):** An order is only treated as executed or partially filled once `get_orderbook()` reports terminal status (`complete`/`filled`/`executed`/`traded`) and updated `filled_quantity` / `average_price`.
   - **Confirmed Broker-Flat Status (`get_positions`):** A position is only considered closed—and the runner permitted to exit—when `get_positions()` succeeds cleanly and confirms zero net quantity (`netqty == 0`) with no unresolved open exit exposure.
2. **Pre-existing WS Snapshot Staleness Limitation:** `_try_ws_quote` measures freeze duration from the local monotonic clock when a given `(timestamp, ltt, ltp, volume)` signature is *first seen* in the current process (`now_m - tick_ts <= 15.0`). An already-old snapshot received once after startup looks locally fresh until `SharedBrokerBridge._validate_live_quote` checks `timestamp` / `quote_age_sec` (and note `require_quote_timestamp_for_entry` defaults to `False` unless explicitly enabled if a broker payload omits exchange timestamps).
3. **Synthetic Verification Only:** The `71/71` unit/failure-injection tests and `forward_test_runner.py` run against in-memory/mocked broker adapters (`_MockLiqLiveRootBroker` and simulated quote streams). Live broker paper sessions against OpenAlgo are still required to validate actual broker API response schemas, rate limits, partial fills, and live execution behavior.
