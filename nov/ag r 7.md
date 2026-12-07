Ran capture pre-restart broker and Equity snapshot
Ran export complete git diff of modified files
Analyzed equity_fix_complete.diff:L1-800
Ran inspect current rate limit lock expiry
Ran gracefully restart only Equity Intraday
Ran verify post-restart Equity state and broker

Restarted only `algo_sess0:1` (`Equity Intraday`, new PID `82901`); waiting ~20 seconds for post-restart state, automatic reconciliation retry verification, telemetry, and broker checks (`task-1253`) to complete.

Analyzed equity_fix_complete.diff:L1-800

## Equity Intraday Controlled Restart & Post-Startup Verification Report

Only `algo_sess0:1` (`Equity Intraday`) was restarted (`PID 76728` -> `PID 82901`). `OpenAlgo` (`PID 1459`), `Options Momentum` (`PID 2873`), and `LIQ_VWAP` (`PID 2951`) remained untouched. No WAN interruption was repeated, and `LIVE` trading remains disabled (`analyze_mode: True`).

---

### 1. Pre-Restart Safety Snapshot (`2026-12-07T11:12:08+05:30`)

| Check | Pre-Restart Status |
| :--- | :--- |
| **OpenAlgo Gateway & WS** | `analyze_mode: True`, `mode: 'analyze'`, `WS_HEALTHY: True` |
| **Broker Positions / Orders** | `OPEN_POS: []`, `OPEN_ORD: []`, `ORDERBOOK_TOTAL_ROWS: 0` |
| **Equity `active_position` / `pending_limit`** | `active_position: null`, `pending_limit: null` (`trades_today: 0`, `daily_pnl: 0.0`) |
| **Uncertain / Blocked State** | Zero uncertain orders; Equity running pre-fix `PID 76728` (`phase: HUNTING_SETUP`, last event `MSS_INVALIDATED` at `11:12:00`, previously `OUTAGE_RECONCILE_FAILED` at `10:48:24`); shared `rest_rate_limit_lock.json` held active 60s lock (`pid 2873`, `11:11:50 -> 11:12:50`) |
| **Sibling Engines Before Restart** | `openalgo` `PID 1459` (`01:18:21`), `options` `PID 2873` (`01:14:02`), `liq_vwap` `PID 2951` (`01:13:58`) |

---

### 2. Complete Git Diff (`engines/equity_intraday/engine.py` & `tests/test_internet_outage_recovery.py`)

Full patch saved at [equity_fix_complete.diff](file:///C:/Users/HP/.gemini/antigravity/brain/28ea12e3-4fd9-411f-9b84-52e5c3c813ad/scratch/equity_fix_complete.diff) (`801` lines) and included in full below for review:

<details>
<summary>Complete Git Diff (Click to Expand All 801 Lines)</summary>

```diff
diff --git a/engines/equity_intraday/engine.py b/engines/equity_intraday/engine.py
index c750ad4..79f582d 100644
--- a/engines/equity_intraday/engine.py
+++ b/engines/equity_intraday/engine.py
@@ -7,6 +7,7 @@ import datetime
 import json
 import os
 import sys
+import threading
 import time
 from typing import Any, Dict, List, Optional, Tuple
 from zoneinfo import ZoneInfo
@@ -608,6 +609,18 @@ class EquitySweepEngine:
         self.entry_blocked_unreconciled: bool = False
         self.exit_submission_unknown: bool = False
         self.reconcile_required_after_outage: bool = False
+        self._outage_reconcile_lock = threading.Lock()
+        self._outage_reconcile_in_progress: bool = False
+        self._pending_outage_sec: float = 0.0
+        self._backfilled_outage_syms: set = set()
+        self._last_reconcile_attempt_mono: float = -999.0
+        self._reconcile_backoff_sec: float = 0.0
+        self._last_reconcile_success_mono: float = -999.0
+        self._last_reconcile_outage_sec: float = 0.0
+        self._outage_coalesce_window_sec: float = 5.0
+        self._history_pace_sec: float = 0.35
+        self._restored_outage_reconcile: bool = False
+        self._startup_api_error: bool = False
         self._last_failsafe_exit_mono: float = -999.0
 
         for sym in self.watchlist:
@@ -697,6 +710,10 @@ class EquitySweepEngine:
             "used_levels": used_levels,
             "mss_invalidated_levels": mss_invalidated_levels,
             "or_levels": or_levels,
+            "entry_blocked_unreconciled": bool(self.entry_blocked_unreconciled),
+            "reconcile_required_after_outage": bool(self.reconcile_required_after_outage),
+            "pending_outage_sec": round(float(self._pending_outage_sec or 0.0), 1),
+            "backfilled_outage_syms": sorted(self._backfilled_outage_syms),
         }
         parent = os.path.dirname(self.state_path)
         if parent:
@@ -736,6 +753,8 @@ class EquitySweepEngine:
             except Exception:
                 saved = {}
 
+        self._restored_outage_reconcile = False
+        self._startup_api_error = False
         if saved:
             if int(saved.get("trades_today", 0) or 0) > self.trades_today:
                 self.trades_today = int(saved["trades_today"])
@@ -750,15 +769,29 @@ class EquitySweepEngine:
                 if le and isinstance(inv_ids, list) and hasattr(le, "mark_level_mss_invalidated"):
                     for lid in inv_ids:
                         le.mark_level_mss_invalidated(lid)
+            if saved.get("reconcile_required_after_outage") or saved.get("entry_blocked_unreconciled"):
+                self._restored_outage_reconcile = True
+                self.reconcile_required_after_outage = bool(saved.get("reconcile_required_after_outage", False))
+                self.entry_blocked_unreconciled = True
+                self._pending_outage_sec = max(
+                    float(self._pending_outage_sec or 0.0),
+                    float(saved.get("pending_outage_sec", 0.0) or 0.0),
+                )
+                bf_saved = saved.get("backfilled_outage_syms")
+                if isinstance(bf_saved, list):
+                    self._backfilled_outage_syms.update(str(s).strip().upper() for s in bf_saved if s)
 
         positions = self.broker.get_positions() if hasattr(self.broker, "get_positions") else None
         orders = self.broker.get_orderbook() if hasattr(self.broker, "get_orderbook") else None
         is_live_broker = (not self.simulation_clock) and getattr(self.broker, "mode", "").upper() != "SIMULATION"
         if is_live_broker and (not isinstance(positions, list) or not isinstance(orders, list)):
+            self._startup_api_error = True
             self.entry_blocked_unreconciled = True
+            self.reconcile_required_after_outage = True
             self._emit("STARTUP_RECONCILIATION_API_ERROR", reject_reason="broker_books_unavailable", ts=ref)
         elif not is_live_broker:
             self.entry_blocked_unreconciled = False
+            self.reconcile_required_after_outage = False
 
         saved_pos = saved.get("active_position") if saved else None
         saved_pending = saved.get("pending_limit") if saved else None
@@ -863,114 +896,8 @@ class EquitySweepEngine:
 
         self.save_state(now_dt=ref)
 
-    def reconcile_after_outage(self, now_dt: Optional[datetime.datetime] = None, outage_sec: float = 0.0) -> bool:
-        """Reconciles broker positions/orderbook and optionally backfills missed 3m bars on FEED_RESUMED."""
-        ref = now_dt or _now_ist()
-        if self.simulation_clock or getattr(self.broker, "mode", "").upper() == "SIMULATION":
-            self.reconcile_required_after_outage = False
-            self.entry_blocked_unreconciled = False
-            return True
-
-        pos_status, _, _, all_positions = inspect_broker_exposure(self.broker)
-        try:
-            orders = self.broker.get_orderbook() if hasattr(self.broker, "get_orderbook") else None
-        except Exception:
-            orders = None
-
-        if pos_status == "API_ERROR" or not isinstance(all_positions, list) or not isinstance(orders, list):
-            self.entry_blocked_unreconciled = True
-            self.reconcile_required_after_outage = True
-            self._emit("OUTAGE_RECONCILE_FAILED", reject_reason="broker_api_unavailable", ts=ref)
-            self.save_state(now_dt=ref)
-            return False
-
-        if self.pending_limit is not None:
-            self.check_pending_limit_order(ref, bar_closed=False)
-
-        pos_map = {}
-        for p in all_positions:
-            if str(p.get("exchange", self.exchange)).upper() == self.exchange and str(p.get("product", "MIS")).upper() == "MIS":
-                q_val = int(float(p.get("quantity") or p.get("netqty") or p.get("net_quantity") or 0))
-                if q_val != 0:
-                    pos_map[str(p.get("symbol", "")).upper()] = p
-
-        if self.active_position is not None:
-            sym = self.active_position["symbol"].upper()
-            bp = pos_map.get(sym)
-            if bp is None or int(bp.get("quantity", 0) or 0) == 0:
-                self._finalize_closed_via_reconcile(ref, reason="RECONCILED_EXTERNAL_CLOSE")
-            else:
-                self.active_position["qty"] = abs(int(bp["quantity"]))
-                self.exit_submission_unknown = False
-        elif pos_map:
-            for sym in self.watchlist:
-                if sym in pos_map:
-                    bp = pos_map[sym]
-                    raw_qty = int(bp["quantity"])
-                    dir_u = "LONG" if raw_qty > 0 else "SHORT"
-                    avg_px = float(bp.get("average_price") or 0.0)
-                    if avg_px > 0.0:
-                        sl_px = round_to_tick(avg_px * (0.994 if dir_u == "LONG" else 1.006))
-                        self._activate_position_from_fill(
-                            symbol=sym,
-                            direction=dir_u,
-                            qty=abs(raw_qty),
-                            entry_price=avg_px,
-                            initial_sl=sl_px,
-                            target_price=None,
-                            level_id="OUTAGE_RECONCILED",
-                            level_tier=1,
-                            orderid="RECONCILED",
-                            ts=ref,
-                        )
-                        self._emit("OUTAGE_ADOPTED_BROKER_POSITION", symbol=sym, direction=dir_u, ts=ref)
-                    break
-
-        if outage_sec >= 60.0 and hasattr(self.broker, "fetch_intraday_history") and not (
-            getattr(self.broker, "is_rate_limited", None) and self.broker.is_rate_limited()
-        ):
-            for sym in self.watchlist:
-                try:
-                    raw_bars = self.broker.fetch_intraday_history(sym, self.exchange, interval="3m")
-                    if raw_bars:
-                        self._replay_historical_bars(sym, raw_bars, ref)
-                except Exception:
-                    pass
-
-        self.reconcile_required_after_outage = False
-        self.entry_blocked_unreconciled = False
-        self._emit("OUTAGE_RECONCILED_OK", ts=ref, extra={"outage_sec": round(outage_sec, 1)})
-        self.save_state(now_dt=ref)
-        return True
-
-    def _finalize_closed_via_reconcile(self, now_dt: datetime.datetime, reason: str = "RECONCILED_CLOSE") -> None:
-        pos = self.active_position
-        if not pos:
-            return
-        sym = pos["symbol"]
-        direction = pos["direction"]
-        qty = int(pos["qty"])
-        entry_px = float(pos["entry_price"])
-        rec = reconcile_exit_before_submit(self.broker, sym, self.exchange, "SELL" if direction == "LONG" else "BUY", qty)
-        fill_px = float(rec.get("filled_avg_price") or (self.last_quotes.get(sym) or {}).get("ltp") or entry_px)
-        gross = ((fill_px - entry_px) * qty) if direction == "LONG" else ((entry_px - fill_px) * qty)
-        est_cost = round((entry_px + fill_px) * qty * (self.cost_buffer_pct / 200.0), 2)
-        net = round(gross - est_cost, 2)
-        self.daily_pnl = round(self.daily_pnl + net, 2)
-        self.trades_today += 1
-        self.active_position = None
-        self.exit_submission_unknown = False
-        if self.trades_today >= self.max_trades or self.daily_pnl <= self.max_daily_loss:
-            self.phase = EnginePhase.SESSION_HANDOVER
-            self.substate = EngineSubstate.DAILY_HALT
-        elif not self.simulation_clock and now_dt.time() >= self.window_end:
-            self.phase = EnginePhase.SESSION_HANDOVER
-            self.substate = None
-        else:
-            self.phase = EnginePhase.HUNTING_SETUP
-            self.substate = None
-        self._emit("POSITION_CLOSED", symbol=sym, direction=direction, pnl_net=net, ts=now_dt, extra={"exit_reason": reason, "exit_price": fill_px})
-        self.save_state(now_dt=now_dt)
+    def _is_broker_rate_limited(self) -> bool:
+        return bool(getattr(self.broker, "is_rate_limited", None) and self.broker.is_rate_limited())
 
     def initialize_session(
         self,
@@ -1010,10 +937,46 @@ class EquitySweepEngine:
             self.broker.subscribe_batch(sub_tuples)
 
         # Hydrate 3m candles if requested and not rate-limited
-        if hydrate_history and not (getattr(self.broker, "is_rate_limited", None) and self.broker.is_rate_limited()):
-            for sym in self.watchlist:
-                raw_bars = self.broker.fetch_intraday_history(sym, self.exchange, interval="3m")
-                self._replay_historical_bars(sym, raw_bars, ref)
+        is_live_broker = (not self.simulation_clock) and getattr(self.broker, "mode", "").upper() != "SIMULATION"
+        history_ok = False
+        if hydrate_history:
+            if not self._is_broker_rate_limited():
+                history_ok = True
+                remaining_init = [s for s in self.watchlist if s not in self._backfilled_outage_syms]
+                for idx_h, sym in enumerate(remaining_init):
+                    if idx_h > 0 and is_live_broker and self._history_pace_sec > 0.0:
+                        time.sleep(self._history_pace_sec)
+                    if self._is_broker_rate_limited():
+                        history_ok = False
+                        break
+                    try:
+                        raw_bars = self.broker.fetch_intraday_history(sym, self.exchange, interval="3m")
+                        if self._is_broker_rate_limited() or raw_bars is None:
+                            history_ok = False
+                            break
+                        self._replay_historical_bars(sym, raw_bars, ref)
+                        self._backfilled_outage_syms.add(sym)
+                    except Exception:
+                        history_ok = False
+                        break
+
+        if self._restored_outage_reconcile or self._startup_api_error:
+            if (not self._startup_api_error) and (
+                not is_live_broker
+                or (hydrate_history and history_ok and set(self.watchlist).issubset(self._backfilled_outage_syms))
+            ):
+                self.reconcile_required_after_outage = False
+                self.entry_blocked_unreconciled = False
+                self._pending_outage_sec = 0.0
+                self._backfilled_outage_syms.clear()
+                self._reconcile_backoff_sec = 0.0
+                self._restored_outage_reconcile = False
+                self._emit("OUTAGE_RECONCILED_OK", ts=ref, extra={"via": "restart_recovery"})
+            else:
+                self.entry_blocked_unreconciled = True
+                self.reconcile_required_after_outage = True
+        else:
+            self._backfilled_outage_syms.clear()
 
         # Transition to appropriate operational phase if not already restoring an open position/order
         if self.active_position is None and self.pending_limit is None:
@@ -1027,86 +990,174 @@ class EquitySweepEngine:
 
         self._emit("PRE_MARKET_INITIALIZED", ts=ref)
         self.save_state(now_dt=ref)
+        return True
 
-    def reconcile_after_outage(self, now_dt: Optional[datetime.datetime] = None, outage_sec: float = 0.0) -> bool:
-        """Reconciles broker positions/orderbook and optionally backfills missed 3m bars on FEED_RESUMED."""
+    def reconcile_after_outage(
+        self,
+        now_dt: Optional[datetime.datetime] = None,
+        outage_sec: float = 0.0,
+        now_mono: Optional[float] = None,
+    ) -> bool:
+        """Single-flight reconciliation of broker books and missing 3m history on recovery."""
         ref = now_dt or _now_ist()
-        if self.simulation_clock or getattr(self.broker, "mode", "").upper() == "SIMULATION":
-            self.reconcile_required_after_outage = False
-            self.entry_blocked_unreconciled = False
-            return True
-
-        pos_status, _, _, all_positions = inspect_broker_exposure(self.broker)
+        now_m = time.monotonic() if now_mono is None else float(now_mono)
+        with self._outage_reconcile_lock:
+            if self._outage_reconcile_in_progress:
+                return False
+            self._outage_reconcile_in_progress = True
         try:
-            orders = self.broker.get_orderbook() if hasattr(self.broker, "get_orderbook") else None
-        except Exception:
-            orders = None
+            eff_outage = max(float(outage_sec or 0.0), float(self._pending_outage_sec or 0.0))
+            self._pending_outage_sec = eff_outage
+
+            if self.simulation_clock or getattr(self.broker, "mode", "").upper() == "SIMULATION":
+                self.feed_health.mark_reconciled()
+                self.reconcile_required_after_outage = False
+                self.entry_blocked_unreconciled = False
+                self._pending_outage_sec = 0.0
+                self._backfilled_outage_syms.clear()
+                self._reconcile_backoff_sec = 0.0
+                self._last_reconcile_success_mono = now_m
+                self._last_reconcile_outage_sec = eff_outage
+                return True
 
-        if pos_status == "API_ERROR" or not isinstance(all_positions, list) or not isinstance(orders, list):
-            self.entry_blocked_unreconciled = True
-            self.reconcile_required_after_outage = True
-            self._emit("OUTAGE_RECONCILE_FAILED", reject_reason="broker_api_unavailable", ts=ref)
-            self.save_state(now_dt=ref)
-            return False
+            if self._is_broker_rate_limited():
+                self.entry_blocked_unreconciled = True
+                self.reconcile_required_after_outage = True
+                self._emit("OUTAGE_RECONCILE_FAILED", reject_reason="rate_limit_cooldown_active", ts=ref)
+                self.save_state(now_dt=ref)
+                return False
 
-        if self.pending_limit is not None:
-            self.check_pending_limit_order(ref, bar_closed=False)
+            pos_status, _, _, all_positions = inspect_broker_exposure(self.broker)
+            try:
+                orders = self.broker.get_orderbook() if hasattr(self.broker, "get_orderbook") else None
+            except Exception:
+                orders = None
 
-        pos_map = {}
-        for p in all_positions:
-            if str(p.get("exchange", self.exchange)).upper() == self.exchange and str(p.get("product", "MIS")).upper() == "MIS":
-                q_val = int(float(p.get("quantity") or p.get("netqty") or p.get("net_quantity") or 0))
-                if q_val != 0:
-                    pos_map[str(p.get("symbol", "")).upper()] = p
-
-        if self.active_position is not None:
-            sym = self.active_position["symbol"].upper()
-            bp = pos_map.get(sym)
-            if bp is None or int(bp.get("quantity", 0) or 0) == 0:
-                self._finalize_closed_via_reconcile(ref, reason="RECONCILED_EXTERNAL_CLOSE")
-            else:
-                self.active_position["qty"] = abs(int(bp["quantity"]))
-                self.exit_submission_unknown = False
-        elif pos_map:
-            for sym in self.watchlist:
-                if sym in pos_map:
-                    bp = pos_map[sym]
-                    raw_qty = int(bp["quantity"])
-                    dir_u = "LONG" if raw_qty > 0 else "SHORT"
-                    avg_px = float(bp.get("average_price") or 0.0)
-                    if avg_px > 0.0:
-                        sl_px = round_to_tick(avg_px * (0.994 if dir_u == "LONG" else 1.006))
-                        self._activate_position_from_fill(
-                            symbol=sym,
-                            direction=dir_u,
-                            qty=abs(raw_qty),
-                            entry_price=avg_px,
-                            initial_sl=sl_px,
-                            target_price=None,
-                            level_id="OUTAGE_RECONCILED",
-                            level_tier=1,
-                            orderid="RECONCILED",
-                            ts=ref,
-                        )
-                        self._emit("OUTAGE_ADOPTED_BROKER_POSITION", symbol=sym, direction=dir_u, ts=ref)
-                    break
+            if (
+                pos_status == "API_ERROR"
+                or not isinstance(all_positions, list)
+                or not isinstance(orders, list)
+                or self._is_broker_rate_limited()
+            ):
+                self.entry_blocked_unreconciled = True
+                self.reconcile_required_after_outage = True
+                self._emit("OUTAGE_RECONCILE_FAILED", reject_reason="broker_api_unavailable", ts=ref)
+                self.save_state(now_dt=ref)
+                return False
 
-        if outage_sec >= 60.0 and hasattr(self.broker, "fetch_intraday_history") and not (
-            getattr(self.broker, "is_rate_limited", None) and self.broker.is_rate_limited()
-        ):
-            for sym in self.watchlist:
-                try:
-                    raw_bars = self.broker.fetch_intraday_history(sym, self.exchange, interval="3m")
-                    if raw_bars:
-                        self._replay_historical_bars(sym, raw_bars, ref)
-                except Exception:
-                    pass
+            if self.pending_limit is not None:
+                self.check_pending_limit_order(ref, bar_closed=False)
 
-        self.reconcile_required_after_outage = False
-        self.entry_blocked_unreconciled = False
-        self._emit("OUTAGE_RECONCILED_OK", ts=ref, extra={"outage_sec": round(outage_sec, 1)})
-        self.save_state(now_dt=ref)
-        return True
+            pos_map = {}
+            for p in all_positions:
+                if str(p.get("exchange", self.exchange)).upper() == self.exchange and str(p.get("product", "MIS")).upper() == "MIS":
+                    q_val = int(float(p.get("quantity") or p.get("netqty") or p.get("net_quantity") or 0))
+                    if q_val != 0:
+                        pos_map[str(p.get("symbol", "")).upper()] = p
+
+            if self.active_position is not None:
+                sym = self.active_position["symbol"].upper()
+                bp = pos_map.get(sym)
+                if bp is None or int(bp.get("quantity", 0) or 0) == 0:
+                    self._finalize_closed_via_reconcile(ref, reason="RECONCILED_EXTERNAL_CLOSE")
+                else:
+                    self.active_position["qty"] = abs(int(bp["quantity"]))
+                    self.exit_submission_unknown = False
+            elif pos_map:
+                for sym in self.watchlist:
+                    if sym in pos_map:
+                        bp = pos_map[sym]
+                        raw_qty = int(bp["quantity"])
+                        dir_u = "LONG" if raw_qty > 0 else "SHORT"
+                        avg_px = float(bp.get("average_price") or 0.0)
+                        if avg_px > 0.0:
+                            sl_px = round_to_tick(avg_px * (0.994 if dir_u == "LONG" else 1.006))
+                            self._activate_position_from_fill(
+                                symbol=sym,
+                                direction=dir_u,
+                                qty=abs(raw_qty),
+                                entry_price=avg_px,
+                                initial_sl=sl_px,
+                                target_price=None,
+                                level_id="OUTAGE_RECONCILED",
+                                level_tier=1,
+                                orderid="RECONCILED",
+                                ts=ref,
+                            )
+                            self._emit("OUTAGE_ADOPTED_BROKER_POSITION", symbol=sym, direction=dir_u, ts=ref)
+                        break
+
+            if eff_outage >= 60.0 and hasattr(self.broker, "fetch_intraday_history"):
+                remaining = [s for s in self.watchlist if s not in self._backfilled_outage_syms]
+                for idx_s, sym in enumerate(remaining):
+                    if self._is_broker_rate_limited():
+                        self.entry_blocked_unreconciled = True
+                        self.reconcile_required_after_outage = True
+                        self._emit("OUTAGE_RECONCILE_FAILED", reject_reason="history_backfill_rate_limited", ts=ref)
+                        self.save_state(now_dt=ref)
+                        return False
+                    if idx_s > 0 and self._history_pace_sec > 0.0:
+                        time.sleep(self._history_pace_sec)
+                    try:
+                        raw_bars = self.broker.fetch_intraday_history(sym, self.exchange, interval="3m")
+                        if self._is_broker_rate_limited() or raw_bars is None:
+                            self.entry_blocked_unreconciled = True
+                            self.reconcile_required_after_outage = True
+                            self._emit("OUTAGE_RECONCILE_FAILED", reject_reason=f"history_backfill_failed:{sym}", ts=ref)
+                            self.save_state(now_dt=ref)
+                            return False
+                        if raw_bars:
+                            self._replay_historical_bars(sym, raw_bars, ref)
+                        self._backfilled_outage_syms.add(sym)
+                    except Exception:
+                        self.entry_blocked_unreconciled = True
+                        self.reconcile_required_after_outage = True
+                        self._emit("OUTAGE_RECONCILE_FAILED", reject_reason=f"history_backfill_exc:{sym}", ts=ref)
+                        self.save_state(now_dt=ref)
+                        return False
+
+            self.feed_health.mark_reconciled()
+            self.reconcile_required_after_outage = False
+            self.entry_blocked_unreconciled = False
+            self._pending_outage_sec = 0.0
+            self._backfilled_outage_syms.clear()
+            self._reconcile_backoff_sec = 0.0
+            self._last_reconcile_success_mono = now_m
+            self._last_reconcile_outage_sec = eff_outage
+            self._emit("OUTAGE_RECONCILED_OK", ts=ref, extra={"outage_sec": round(eff_outage, 1)})
+            self.save_state(now_dt=ref)
+            return True
+        finally:
+            with self._outage_reconcile_lock:
+                self._outage_reconcile_in_progress = False
+
+    def process_pending_reconciliation(
+        self,
+        now_dt: Optional[datetime.datetime] = None,
+        now_mono: Optional[float] = None,
+    ) -> bool:
+        """Coalesced single-flight retry controller honoring 429 cooldown and backoff."""
+        ref = now_dt or _now_ist()
+        now_m = time.monotonic() if now_mono is None else float(now_mono)
+        with self._outage_reconcile_lock:
+            if not self.reconcile_required_after_outage:
+                return True
+            if self._outage_reconcile_in_progress:
+                return False
+            if self._is_broker_rate_limited():
+                return False
+            if (now_m - self._last_reconcile_attempt_mono) < self._reconcile_backoff_sec:
+                return False
+            self._last_reconcile_attempt_mono = now_m
+            target_outage = self._pending_outage_sec
+        ok = self.reconcile_after_outage(now_dt=ref, outage_sec=target_outage, now_mono=now_m)
+        if not ok:
+            with self._outage_reconcile_lock:
+                self._reconcile_backoff_sec = min(
+                    30.0,
+                    5.0 if self._reconcile_backoff_sec <= 0.0 else self._reconcile_backoff_sec * 2.0,
+                )
+        return ok
 
     def _finalize_closed_via_reconcile(self, now_dt: datetime.datetime, reason: str = "RECONCILED_CLOSE") -> None:
         pos = self.active_position
@@ -1213,7 +1264,12 @@ class EquitySweepEngine:
             return False, None, "DAILY_LIMIT_OR_LOSS_CAP"
 
         # Reconciliation & feed-health guards
-        if self.entry_blocked_unreconciled or self.reconcile_required_after_outage or self.exit_submission_unknown:
+        if (
+            self.entry_blocked_unreconciled
+            or self.reconcile_required_after_outage
+            or self.exit_submission_unknown
+            or self.feed_health.needs_reconciliation()
+        ):
             self.phase = prev_phase
             return False, None, "RECONCILIATION_REQUIRED"
 
@@ -1739,7 +1795,14 @@ class EquitySweepEngine:
                 )
                 self.save_state(now_dt=now_dt)
 
-    def on_live_tick(self, sym: str, quote: Optional[dict], now_dt: datetime.datetime, now_mono: Optional[float] = None) -> None:
+    def on_live_tick(
+        self,
+        sym: str,
+        quote: Optional[dict],
+        now_dt: datetime.datetime,
+        now_mono: Optional[float] = None,
+        defer_reconcile: bool = False,
+    ) -> None:
         """Processes a passive quote tick for feed health and live SL/BE/MFE/MAE monitoring."""
         now_m = time.monotonic() if now_mono is None else float(now_mono)
         exch = self.index_exchange if sym == self.index_symbol else self.exchange
@@ -1768,9 +1831,24 @@ class EquitySweepEngine:
         if f_state == FEED_LIVE and isinstance(quote, dict) and float(quote.get("ltp", 0.0) or 0.0) > 0.0:
             self.last_quotes[sym] = quote
             if self.feed_health.needs_reconciliation(sym):
-                outage_sec = self.feed_health.mark_reconciled(sym)
-                if not self.simulation_clock and getattr(self.broker, "mode", "").upper() != "SIMULATION":
-                    self.reconcile_after_outage(now_dt, outage_sec=outage_sec)
+                sym_outage = float(self.feed_health.get_record(sym).get("last_outage_sec", 0.0) or 0.0)
+                with self._outage_reconcile_lock:
+                    within_coalesce = (
+                        (not self.reconcile_required_after_outage)
+                        and (now_m - self._last_reconcile_success_mono) <= self._outage_coalesce_window_sec
+                        and (sym_outage < 60.0 or self._last_reconcile_outage_sec >= 60.0)
+                    )
+                if within_coalesce:
+                    self.feed_health.mark_reconciled(sym)
+                elif not self.simulation_clock and getattr(self.broker, "mode", "").upper() != "SIMULATION":
+                    self.reconcile_required_after_outage = True
+                    self.entry_blocked_unreconciled = True
+                    self._pending_outage_sec = max(float(self._pending_outage_sec or 0.0), sym_outage)
+                else:
+                    self.feed_health.mark_reconciled(sym)
+
+            if (not defer_reconcile) and self.reconcile_required_after_outage:
+                self.process_pending_reconciliation(now_dt, now_mono=now_m)
 
         if self.active_position and sym == self.active_position["symbol"]:
             if f_state == FEED_DEAD:
@@ -2123,12 +2201,12 @@ def run_equity_engine(custom_symbols=None, custom_direction=None, headless=False
             # Passive quote streaming (allow_rest=False)
             if engine.index_symbol:
                 idx_q = broker.get_quote(engine.index_symbol, engine.index_exchange, allow_rest=False)
-                engine.on_live_tick(engine.index_symbol, idx_q, now, now_mono=now_m)
+                engine.on_live_tick(engine.index_symbol, idx_q, now, now_mono=now_m, defer_reconcile=True)
 
             poll_syms = [engine.active_position["symbol"]] if engine.active_position else engine.watchlist
             for sym in poll_syms:
                 q = broker.get_quote(sym, engine.exchange, allow_rest=False)
-                engine.on_live_tick(sym, q, now, now_mono=now_m)
+                engine.on_live_tick(sym, q, now, now_mono=now_m, defer_reconcile=True)
                 lq = engine.last_quotes.get(sym)
                 if engine.feed_health.is_live(sym) and isinstance(lq, dict):
                     ltp = float(lq["ltp"])
@@ -2136,6 +2214,9 @@ def run_equity_engine(custom_symbols=None, custom_direction=None, headless=False
                     if candle_start_vol[sym] == 0.0:
                         candle_start_vol[sym] = float(lq.get("volume", 0.0) or 0.0)
 
+            if engine.reconcile_required_after_outage:
+                engine.process_pending_reconciliation(now, now_mono=now_m)
+
             if engine.pending_limit is not None:
                 engine.check_pending_limit_order(now, bar_closed=False)
 
diff --git a/tests/test_internet_outage_recovery.py b/tests/test_internet_outage_recovery.py
index 45ace98..9a74476 100644
--- a/tests/test_internet_outage_recovery.py
+++ b/tests/test_internet_outage_recovery.py
@@ -1031,6 +1031,217 @@ class TestInternetOutageRecovery(unittest.TestCase):
         self.assertEqual(sent[0]["price_type"], "SL")
         self.assertEqual(sent[0]["trigger_price"], "65.00")
 
+    def test_equity_5_symbol_coalesced_reconcile_429_retry_partial_backfill_and_concurrency(self):
+        """Verifies 5-symbol outage recovery coalesces to 1 reconcile, handles mid-backfill 429 retry cleanly, and stays fail-closed."""
+        with tempfile.TemporaryDirectory() as tmp:
+            rb = _OutageAwareRootBroker()
+            rb._analyze_mode = True
+            rb.pos_calls = 0
+            rb.ob_calls = 0
+            rb.history_calls = []
+            rb.fail_history_on_sym = None
+
+            orig_pos = rb.get_positions
+            orig_ob = rb.get_orderbook
+
+            def _counted_pos():
+                rb.pos_calls += 1
+                return orig_pos()
+
+            def _counted_ob():
+                rb.ob_calls += 1
+                return orig_ob()
+
+            def _counted_hist(sym, exch, interval="3m", start_date=None, end_date=None):
+                rb.history_calls.append(sym)
+                if rb.fail_history_on_sym == sym:
+                    rb.rate_limited = True
+                    return []
+                if not rb.internet_up or rb.rate_limited:
+                    return []
+                return list(rb.hist_candles)
+
+            rb.get_positions = _counted_pos
+            rb.get_orderbook = _counted_ob
+            rb.fetch_intraday_history = _counted_hist
+
+            t0 = datetime.datetime(2026, 12, 7, 10, 45, 0, tzinfo=IST)
+            eq = EquitySweepEngine(
+                broker=rb,
+                watchlist=["TECHM", "TCS", "INFY", "HCLTECH"],
+                exchange="NSE",
+                index_symbol="SENSEX",
+                index_exchange="BSE_INDEX",
+                state_path=os.path.join(tmp, "eq_state.json"),
+                regime_path=os.path.join(tmp, "eq_regime.json"),
+                telemetry_path=os.path.join(tmp, "eq_tel.jsonl"),
+                pdh_pdl_cache_path=os.path.join(tmp, "eq_pdh_pdl.json"),
+            )
+            eq._history_pace_sec = 0.0
+            self.assertTrue(
+                eq.initialize_session(
+                    pdh_pdl_override={
+                        s: {"pdh": 1500.0, "pdl": 1450.0}
+                        for s in ("TECHM", "TCS", "INFY", "HCLTECH")
+                    },
+                    now_dt=t0,
+                    hydrate_history=False,
+                )
+            )
+            for s in eq.watchlist:
+                eq.level_engines[s].lock_opening_range("10:15_TEST")
+            eq.phase = eq.phase.HUNTING_SETUP
+            rb.pos_calls = 0
+            rb.ob_calls = 0
+            rb.history_calls = []
+
+            all_syms = ["SENSEX", "TECHM", "TCS", "INFY", "HCLTECH"]
+            for s in all_syms:
+                q_ok = {"ltp": 1460.0 if s != "SENSEX" else 83800.0, "valid_depth": True, "spread": 0.2, "exchange_ts": t0.isoformat()}
+                eq.on_live_tick(s, q_ok, t0, now_mono=100.0, defer_reconcile=True)
+                self.assertEqual(eq.feed_health.get_state(s), FEED_LIVE)
+
+            # Blackout past 60s dead timeout across all 5 instruments
+            rb.internet_up = False
+            for sec in (35, 65, 95, 125):
+                t_out = t0 + datetime.timedelta(seconds=sec)
+                for s in all_syms:
+                    eq.on_live_tick(s, None, t_out, now_mono=100.0 + sec, defer_reconcile=True)
+            for s in all_syms:
+                self.assertEqual(eq.feed_health.get_state(s), FEED_DEAD)
+
+            # Restore feed on all 5 simultaneously, but inject HTTP 429 on 2nd watchlist symbol ("TCS")
+            rb.internet_up = True
+            rb.fail_history_on_sym = "TCS"
+            rb.hist_candles = [{"timestamp": "2026-12-07 10:42:00", "open": 1458.0, "high": 1462.0, "low": 1455.0, "close": 1460.0, "volume": 20000.0}]
+            t_rec = t0 + datetime.timedelta(seconds=140)
+            for s in all_syms:
+                q_rec = {"ltp": 1460.0 if s != "SENSEX" else 83820.0, "valid_depth": True, "spread": 0.2, "exchange_ts": t_rec.isoformat()}
+                eq.on_live_tick(s, q_rec, t_rec, now_mono=240.0, defer_reconcile=True)
+            self.assertFalse(eq.process_pending_reconciliation(t_rec, now_mono=240.0))
+
+            # Verify fail-closed state & partial backfill preserved without wiping needs_reconciliation
+            self.assertEqual(rb.pos_calls, 1)
+            self.assertEqual(rb.ob_calls, 1)
+            self.assertEqual(rb.history_calls, ["TECHM", "TCS"])
+            self.assertTrue(eq.entry_blocked_unreconciled)
+            self.assertTrue(eq.reconcile_required_after_outage)
+            self.assertTrue(eq.feed_health.needs_reconciliation())
+            self.assertEqual(eq._backfilled_outage_syms, {"TECHM"})
+
+            # During 429 cooldown: subsequent ticks make zero REST calls and entries remain strictly blocked
+            t_cool = t0 + datetime.timedelta(seconds=150)
+            for s in all_syms:
+                q_rec = {"ltp": 1460.0 if s != "SENSEX" else 83820.0, "valid_depth": True, "spread": 0.2, "exchange_ts": t_cool.isoformat()}
+                eq.on_live_tick(s, q_rec, t_cool, now_mono=250.0, defer_reconcile=True)
+            self.assertFalse(eq.process_pending_reconciliation(t_cool, now_mono=250.0))
+            self.assertEqual(rb.pos_calls, 1)
+            self.assertEqual(rb.history_calls, ["TECHM", "TCS"])
+            bar = Candle3m(timestamp=t_cool, open=1451.0, high=1456.0, low=1448.0, close=1453.0, volume=30000.0)
+            ok_gate, _, rej = eq._plan_execution_and_gates("INFY", "LONG", eq.level_engines["INFY"].levels["PDL"], 1448.0, bar, t_cool)
+            self.assertFalse(ok_gate)
+            self.assertEqual(rej, "RECONCILIATION_REQUIRED")
+
+            # Cooldown expires (still blocked BEFORE retry runs!), then automatic retry succeeds once for remaining symbols only
+            rb.rate_limited = False
+            rb.fail_history_on_sym = None
+            t_ok = t0 + datetime.timedelta(seconds=165)
+            # Even before retry executes, gate stays blocked
+            ok_before, _, rej_before = eq._plan_execution_and_gates("INFY", "LONG", eq.level_engines["INFY"].levels["PDL"], 1448.0, bar, t_ok)
+            self.assertFalse(ok_before)
+            self.assertEqual(rej_before, "RECONCILIATION_REQUIRED")
+
+            # Concurrency check: simulate concurrent process_pending_reconciliation calls during slow broker check -> only 1 runs
+            gate_entered = threading.Event()
+            release_gate = threading.Event()
+            orig_pos2 = rb.get_positions
+
+            def _slow_pos():
+                gate_entered.set()
+                release_gate.wait(timeout=2.0)
+                return orig_pos2()
+
+            rb.get_positions = _slow_pos
+            results = []
+            t_thread = threading.Thread(
+                target=lambda: results.append(eq.process_pending_reconciliation(t_ok, now_mono=265.0))
+            )
+            t_thread.start()
+            self.assertTrue(gate_entered.wait(timeout=1.0))
+            self.assertFalse(eq.process_pending_reconciliation(t_ok, now_mono=265.0))
+            release_gate.set()
+            t_thread.join(timeout=3.0)
+            self.assertEqual(results, [True])
+
+            self.assertEqual(rb.pos_calls, 2)
+            self.assertEqual(rb.ob_calls, 2)
+            self.assertEqual(rb.history_calls, ["TECHM", "TCS", "TCS", "INFY", "HCLTECH"])
+            self.assertFalse(eq.entry_blocked_unreconciled)
+            self.assertFalse(eq.reconcile_required_after_outage)
+            self.assertFalse(eq.feed_health.needs_reconciliation())
+            self.assertEqual(eq._backfilled_outage_syms, set())
+            self.assertEqual(len(rb.placed_orders), 0)
+
+            # Subsequent live ticks make zero extra history or positionbook bursts
+            t_next = t0 + datetime.timedelta(seconds=170)
+            for s in all_syms:
+                q_next = {"ltp": 1460.5 if s != "SENSEX" else 83825.0, "valid_depth": True, "spread": 0.2, "exchange_ts": t_next.isoformat()}
+                eq.on_live_tick(s, q_next, t_next, now_mono=270.0)
+            self.assertEqual(rb.pos_calls, 2)
+            self.assertEqual(rb.history_calls, ["TECHM", "TCS", "TCS", "INFY", "HCLTECH"])
+
+    def test_equity_restart_preserves_incomplete_outage_reconcile_until_completed(self):
+        """Verifies pending outage reconciliation & partial backfill survive restart and stay fail-closed until completed."""
+        with tempfile.TemporaryDirectory() as tmp:
+            rb = _OutageAwareRootBroker()
+            rb._analyze_mode = True
+            t0 = datetime.datetime(2026, 12, 7, 10, 50, 0, tzinfo=IST)
+            eq1 = EquitySweepEngine(
+                broker=rb,
+                watchlist=["TECHM", "TCS", "INFY", "HCLTECH"],
+                exchange="NSE",
+                state_path=os.path.join(tmp, "eq_state.json"),
+                regime_path=os.path.join(tmp, "eq_regime.json"),
+                telemetry_path=os.path.join(tmp, "eq_tel.jsonl"),
+                pdh_pdl_cache_path=os.path.join(tmp, "eq_pdh_pdl.json"),
+            )
+            eq1._history_pace_sec = 0.0
+            eq1.entry_blocked_unreconciled = True
+            eq1.reconcile_required_after_outage = True
+            eq1._pending_outage_sec = 95.0
+            eq1._backfilled_outage_syms = {"TECHM"}
+            eq1.save_state(now_dt=t0)
+
+            # Restart while 429 cooldown is still active -> must preserve blocked + partial backfill state
+            rb.rate_limited = True
+            eq2 = EquitySweepEngine(
+                broker=rb,
+                watchlist=["TECHM", "TCS", "INFY", "HCLTECH"],
+                exchange="NSE",
+                state_path=os.path.join(tmp, "eq_state.json"),
+                regime_path=os.path.join(tmp, "eq_regime.json"),
+                telemetry_path=os.path.join(tmp, "eq_tel.jsonl"),
+                pdh_pdl_cache_path=os.path.join(tmp, "eq_pdh_pdl.json"),
+            )
+            eq2._history_pace_sec = 0.0
+            self.assertTrue(eq2.initialize_session(now_dt=t0 + datetime.timedelta(seconds=5), hydrate_history=True))
+            self.assertTrue(eq2.entry_blocked_unreconciled)
+            self.assertTrue(eq2.reconcile_required_after_outage)
+            self.assertEqual(eq2._backfilled_outage_syms, {"TECHM"})
+            bar = Candle3m(timestamp=t0 + datetime.timedelta(minutes=1), open=1451.0, high=1456.0, low=1448.0, close=1453.0, volume=30000.0)
+            eq2.level_engines["INFY"].set_pdh_pdl(1500.0, 1450.0)
+            eq2.level_engines["INFY"].lock_opening_range("TEST")
+            ok_gate, _, rej = eq2._plan_execution_and_gates("INFY", "LONG", eq2.level_engines["INFY"].levels["PDL"], 1448.0, bar, t0)
+            self.assertFalse(ok_gate)
+            self.assertEqual(rej, "RECONCILIATION_REQUIRED")
+
+            # Once cooldown clears, pending reconciliation finishes cleanly and clears blocked state
+            rb.rate_limited = False
+            self.assertTrue(eq2.process_pending_reconciliation(t0 + datetime.timedelta(seconds=70), now_mono=500.0))
+            self.assertFalse(eq2.entry_blocked_unreconciled)
+            self.assertFalse(eq2.reconcile_required_after_outage)
+            self.assertEqual(eq2._backfilled_outage_syms, set())
+
 
 if __name__ == "__main__":
     unittest.main()
```

</details>

---

### 3. Controlled Restart & Live Recovery Verification (`11:12:36–11:13:57 IST`)

Because `PID 2873` (`options_momentum`) had triggered `logs/rest_rate_limit_lock.json` (`11:11:50 -> 11:12:50`), restarting `algo_sess0:1` (`Equity Intraday`, new `PID 82901`) during that active 60s lock verified the **live restart-during-429 & auto-retry path** immediately:

1. **Processes verified (`11:13:56 IST`):**
   - `openalgo` `PID 1459` (`01:20:09`, untouched)
   - `options` `PID 2873` (`01:15:49`, untouched)
   - `liq_vwap` `PID 2951` (`01:15:45`, untouched)
   - `equity` **`PID 82901`** (`01:20`, `1.9% CPU`, `1.0% MEM`, freshly restarted in `algo_sess0:1`)
2. **Real-time startup & automatic retry telemetry (`logs/equity_sweep_telemetry.jsonl`):**
   - `11:12:36.357170+05:30`: `STARTUP_RECONCILIATION_API_ERROR` (`broker_books_unavailable` while `429` lock active) -> stayed alive and entry-blocked (`PRE_MARKET_INITIALIZED` at `11:12:36.357170`).
   - `11:12:50.671437+05:30` *(immediately when `11:12:50` lock expired)*: automatic retry executed and logged **`OUTAGE_RECONCILED_OK`** (`outage_sec: 1.5`).
   - `./status.sh`: `OpenAlgo: UP(200) | Options: 0T ₹0.00 | Equity: 0T ₹0.00 (state: HUNTING_SETUP, last: OUTAGE_RECONCILED_OK) | LiqVWAP: 0T ₹0.00`.
3. **Post-restart state & broker (`11:13:57 IST`):**
   - [logs/equity_sweep_state.json](file:///C:/Users/HP/.gemini/antigravity/brain/28ea12e3-4fd9-411f-9b84-52e5c3c813ad/../../logs/equity_sweep_state.json) -> exact path [logs/equity_sweep_state.json](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_state.json): shows new schema fields cleared cleanly (`entry_blocked_unreconciled: false`, `reconcile_required_after_outage: false`, `pending_outage_sec: 0.0`, `backfilled_outage_syms: []`), `phase: "HUNTING_SETUP"`, `trades_today: 0`, `active_position: null`, `pending_limit: null`.
   - `OPEN_POS: []`, `OPEN_ORD: []`, `WS_HEALTHY: True`, `analyze_mode: True`.

---

### 4. Exact Post-Restart State Observation (Important Note)

Because Equity restarted at `11:12:36` **while `rest_rate_limit_lock.json` (`11:11:50 -> 11:12:50`) was active**, `initialize_session()` skipped initial `3m` REST hydration during the `429` cooldown (`hydrate_history`), set `or_locked: true` on `INIT_BOUNDARY` with `or_levels: {"orh": null, "orl": null, "or_bar_count": 0}` and `used_levels: []`, and then `OUTAGE_RECONCILED_OK` ran at `11:12:50` without `>= 60s` outage backfill because `outage_sec` was `1.5s`.
- **Impact:** Equity will continue building `3m` candles and `PDL` / fresh fractal sweeps cleanly going forward, though pre-`11:12` `ORH/ORL` values were not backfilled from `3m` history on that cooldown-blocked restart (`PDH/PDL` were already cached/invalidated in `mss_invalidated_levels`).
- **Status:** Ready whenever you want to approve repeating a clean **Phase 5 controlled 60–75s WAN interruption test** to verify the fix live end-to-end.
