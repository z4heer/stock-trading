Analyzed models.py:L90-120
Analyzed liquidity_tracker.py:L50-105
Analyzed engine.py:L505-640
Analyzed live_runner.py:L570-835
Analyzed engine.py:L640-1200
Analyzed engine.py:L1200-1681
Edited models.py
Edited liquidity_tracker.py
Edited engine.py
Edited live_runner.py
Analyzed test_liq_vwap_acceptance.py:L250-450
Analyzed test_liq_vwap_acceptance.py:L445-472
Edited test_liq_vwap_acceptance.py
Ran run full unittest suite and forward test runner · Exited with code 1
Analyzed output.txt:L25-115
Edited test_liq_vwap_acceptance.py
Ran run unit tests and forward test runner
Ran get diffs for models, tracker, and live_runner
Ran check diff statistics for liq_vwap
Ran save engine.py diff to scratch file

All 10 audit findings (**P0-1 to P0-5**, **P1-1 to P1-4**, **P2-1**) have been implemented across `engines/liquidity_vwap/` and verified with new acceptance tests.

---

### Implemented Audit Remediations

#### Priority 0 (Lifecycle & Broker Safety)
1. **P0-1 — EOD `15:15` Hard Square-off Runner Lock ([live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L614-L631), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L960-L1005))**
   - `_process_live_tick_step` checks `if engine.position is not None:` (rather than only `exit_verification_pending`), logs `[EOD CRITICAL] Position still open (...) — retrying exit/reconciliation before shutdown`, and returns `should_break=False` so failed exits or unverified closes keep retrying until flat.
   - `force_squareoff_eod` delegates to `_retry_pending_exit_verification` when `exit_verification_pending` is set and only sets `EngineState.DAILY_HALT` when `self.position is None`. `on_1m_bar` at `>= 15:15` delegates directly to `force_squareoff_eod`.

2. **P0-2 — `_verify_protective_exit` Exception Guard ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1680-L1716))**
   - Wrapped `_verify_protective_exit(...)` in `_exit_position` in `try...except Exception as exc`. Exceptions set `ok_verified = False` (`verify_msg = f"verify_exception: {exc}"`), mark `pos.exit_verification_pending = True`, log `EXIT_VERIFICATION_PENDING`, call `self.save_state(eff_ts)`, and return cleanly.

3. **P0-3 — Partial Exit Fills & Residual Quantity ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1425-L1481), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1692-L1716))**
   - Added `_get_open_broker_qty(symbol)` using `broker.get_positions()`. On failed exit verification, updates `pos.qty = abs(remaining_qty)` if `remaining_qty > 0` while preserving `exit_verification_pending = True`.
   - `_retry_pending_exit_verification` finalizes on `open_qty == 0`, or updates `pos.qty = open_qty` and skips submitting another `SELL` if `_find_open_order(..., "SELL")` confirms a residual sell order is already open.

4. **P0-4 — Multiple Orphan Broker Positions on Restart ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L851-L868))**
   - In `reconcile_on_startup`, if `len(pos_map) > 1`, immediately sets `self.position = None`, `self.state = EngineState.DAILY_HALT`, `self._daily_halt_reason = "MULTIPLE_ORPHAN_POSITIONS"`, emits `RESTART_MULTIPLE_POSITIONS` (`[CRITICAL RESTART ALERT]`), persists state, and returns without adopting any position.

5. **P0-5 — Entry Reconciliation False Fill Fix ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L533-L553), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1354-L1372))**
   - `SharedBrokerBridge.reconcile_entry_order` now returns `"UNKNOWN", 0, 0.0, oid` in non-simulation/non-paper mode if `get_orderbook()` fails (`not isinstance(orders, list)`), `oid` is missing, or `matched is None`.
   - `_enter_trade` handles `fill_state == "UNKNOWN"` by halting safely (`EngineState.DAILY_HALT`, `_daily_halt_reason = "ENTRY_RECONCILIATION_FAILED"`, emitting `ENTRY_RECONCILIATION_FAILED`) and calling `self.save_state()`.

#### Priority 1 & Priority 2 (Resilience, State Recovery & Memory)
6. **P1-1 — Quote Age Timestamp (`<= 3.0s`) for Exit Fallback ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L105), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L669-L681), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1630-L1664))**
   - Tracks `_last_valid_option_quote_ts` via `_record_valid_option_quote(ltp, ts)` (`_as_ist` normalized). `_exit_position` only uses `_last_valid_option_ltp` if `0.0 <= quote_age <= 3.0` (`cfg.exit_fallback_quote_max_age_sec`); otherwise escalates to unpriced `EMERGENCY_MARKET_EXIT` (`exit_ltp = 0.0`).

7. **P1-2 — Prolonged Spot Outage Failsafe ([models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py#L106), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1489-L1522))**
   - Logs `INDEX_PROTECTION_UNAVAILABLE` once when spot becomes invalid in `_manage_open_position`, tracks `_spot_outage_since`, and triggers `SPOT_OUTAGE_EMERGENCY_EXIT` once outage duration reaches `max_spot_outage_sec = 180.0`.

8. **P1-3 — Restore Persisted Daily Halt State ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L825-L830), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L964-L968), [live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L814-L825))**
   - `reconcile_on_startup` restores `_daily_halt_reason` and enforces `EngineState.DAILY_HALT` when flat; `run_live` checks `if (engine._daily_halt_reason or engine.state == EngineState.DAILY_HALT) and engine.position is None:` before overwriting state with `SCANNING_LIQUIDITY`.

9. **P1-4 — Wall-Clock Session Boundary Expiry ([live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L636-L643))**
   - On every `_process_live_tick_step` poll (before spot-feed polling), expires morning `PDH`/`PDL` sweeps at `>= 11:30` IST and afternoon sweeps at `>= 14:45` IST via `engine.expire_stale_window_sweep(now)`.

10. **P2-1 — Bound Candle History Memory ([liquidity_tracker.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/liquidity_tracker.py#L16-L31), [liquidity_tracker.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/liquidity_tracker.py#L80-L87))**
    - Added `max_candles_history: int = 500` to `LiquidityTracker` and trimmed `self.candles_1m = self.candles_1m[-self.max_candles_history :]` in `on_1m_candle`.

---

### Exact Audit Diffs (`models.py`, `liquidity_tracker.py`, `live_runner.py`, and Audit Hunks of `engine.py`)

`git diff --stat engines/liquidity_vwap/`:

```text
 engines/liquidity_vwap/engine.py              | 1149 ++++++++++++++++++++++---
 engines/liquidity_vwap/forward_test_runner.py |    1 +
 engines/liquidity_vwap/liquidity_tracker.py   |  200 ++++-
 engines/liquidity_vwap/live_runner.py         |  293 +++++--
 engines/liquidity_vwap/models.py              |   17 +
 5 files changed, 1448 insertions(+), 212 deletions(-)
```

```diff
--- a/engines/liquidity_vwap/models.py
+++ b/engines/liquidity_vwap/models.py
@@ -102,6 +102,8 @@ class EngineConfig:
     max_daily_trades: int = 3
     quote_cooldown_sec: float = 1.5
     max_chase_pct: float = 0.25
+    exit_fallback_quote_max_age_sec: float = 3.0
+    max_spot_outage_sec: float = 180.0
```

```diff
--- a/engines/liquidity_vwap/liquidity_tracker.py
+++ b/engines/liquidity_vwap/liquidity_tracker.py
@@ -13,11 +13,21 @@ class LiquidityTracker:
         self.fractal_n = fractal_n
         self.min_sweep = min_sweep
         self.max_sweep = max_sweep
+        self.mss_displacement_pct = float(mss_displacement_pct)
+        self.max_candles_history = max(50, int(max_candles_history))
@@ -80,4 +83,7 @@ class LiquidityTracker:
         if allow_fresh_marking:
             self._detect_fresh_fractals()
         self._evaluate_mss(candle)
+        if len(self.candles_1m) > self.max_candles_history:
+            self.candles_1m = self.candles_1m[-self.max_candles_history :]
         return True
```

```diff
--- a/engines/liquidity_vwap/live_runner.py
+++ b/engines/liquidity_vwap/live_runner.py
@@ -607,18 +607,28 @@ def _process_live_tick_step(
-    if engine.state == EngineState.DAILY_HALT:
+    if engine.state == EngineState.DAILY_HALT and engine.position is None:
         print("\n[HALT] Engine reached DAILY_HALT. Stopping cleanly.")
         return current_bar, True, 0.0
 
-    # 1. Hard 15:15 IST square-off
+    # 1. Hard 15:15 IST square-off (P0-1): never break while position remains open/unverified
     if now_t >= cfg.hard_squareoff_time:
         if current_bar is not None and current_bar.timestamp.time() < cfg.hard_squareoff_time:
             engine.on_1m_bar(current_bar)
         engine.force_squareoff_eod(now, exit_reason="HARD_SQUAREOFF_1515")
-        if engine.position is not None and getattr(engine.position, "exit_verification_pending", False):
+        if engine.position is not None:
+            print(
+                f"\n[EOD CRITICAL] Position still open ({engine.position.option_symbol}, "
+                f"qty={engine.position.qty}) — retrying exit/reconciliation before shutdown."
+            )
             return current_bar, False, FEED_PAUSE_POLL_SEC
         print(f"\n[EOD] Reached {cfg.hard_squareoff_time.strftime('%H:%M')} IST square-off. Exiting.")
         return current_bar, True, 0.0
 
     if now_t < cfg.market_open:
         return current_bar, False, cfg.quote_cooldown_sec
+
+    # P1-4: Wall-clock session boundary sweep expiry (independent of candle/spot feed arrival)
+    if engine.active_sweep is not None:
+        liq_t = engine.active_sweep.level.liq_type
+        morning_expired = liq_t in (LiquidityType.PDH, LiquidityType.PDL) and now_t >= cfg.morning_window_end
+        afternoon_expired = now_t >= cfg.afternoon_window_end
+        if morning_expired or afternoon_expired:
+            engine.expire_stale_window_sweep(now)
```

Key audit-remediation hunks in [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py):

```diff
@@ -534,15 +534,17 @@ class SharedBrokerBridge:
         if (
             self.cfg.paper_mode
             or self.offline_sim
             or self.root_broker is None
             or self.root_broker.mode == "SIMULATION"
-            or not hasattr(self.root_broker, "get_orderbook")
-            or not oid
         ):
             return "FILLED", int(order_resp.get("qty") or requested_qty), default_px, oid
 
+        if not hasattr(self.root_broker, "get_orderbook") or not oid:
+            return "UNKNOWN", 0, 0.0, oid
+
         orders = self.get_orderbook()
         if not isinstance(orders, list):
-            return "FILLED", requested_qty, default_px, oid
+            return "UNKNOWN", 0, 0.0, oid
 
         matched = next((o for o in orders if isinstance(o, dict) and str(o.get("orderid", "")) == oid), None)
         if matched is None:
-            return "FILLED", requested_qty, default_px, oid
+            return "UNKNOWN", 0, 0.0, oid
@@ -851,6 +868,24 @@ class LiquidityVWAPEngine:
+        # P0-4: Multiple orphan positions at broker require immediate halt and manual reconciliation
+        if len(pos_map) > 1:
+            syms = sorted(pos_map.keys())
+            self.position = None
+            self._daily_halt_reason = "MULTIPLE_ORPHAN_POSITIONS"
+            self.state = EngineState.DAILY_HALT
+            self._log_event(
+                "RESTART_MULTIPLE_POSITIONS",
+                {"symbols": syms, "count": len(syms)},
+                reject_reason="MULTIPLE_ORPHAN_POSITIONS",
+                ts=ref,
+            )
+            self.save_state(ref)
+            return
@@ -1680,10 +1716,18 @@ class LiquidityVWAPEngine:
-            ok_verified, verify_msg = _verify_protective_exit(...)
+            try:
+                ok_verified, verify_msg = _verify_protective_exit(...)
+            except Exception as exc:
+                ok_verified, verify_msg = False, f"verify_exception: {exc}"
             if not ok_verified:
+                try:
+                    remaining_qty = self._get_open_broker_qty(pos.option_symbol)
+                except Exception:
+                    remaining_qty = None
+                if remaining_qty is not None and remaining_qty > 0:
+                    pos.qty = abs(int(remaining_qty))
                 pos.exit_verification_pending = True
```

*(Full `git diff` of `engine.py` is also saved at `scratch/engine_diff.txt` under the artifact directory.)*

---

### Verification Results

Updated [test_liq_vwap_acceptance.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_liq_vwap_acceptance.py) with dedicated P0/P1/P2 audit tests and ran the entire test suite and synthetic forward test after all final edits:

```text
Ran 63 tests in 2.304s

OK
```

`./venv/bin/python engines/liquidity_vwap/forward_test_runner.py` also exited cleanly (`0`) with `T01` (`+Rs 2,740.00`) and `T02` (`+Rs 2,935.00`), ending in `DAILY_HALT` (`Total Session Realized PnL: Rs 5,675.00`).
