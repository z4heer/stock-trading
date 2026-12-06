Ran verify branch and git state
Analyzed engine.py:L540-897
Analyzed live_runner.py:L645-745
Edited engine.py
Edited engine.py
Edited engine.py
Edited engine.py
Edited live_runner.py
Edited live_runner.py
Edited engine.py
Ran inspect git diff for liquidity_vwap
Ran run unit test suite in WSL venv
Analyzed output.txt:L1-496

Step 1 (P0 Safety & Boundary Fixes) has been implemented on `feat/phase2-engine-alignment` across [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py) and [live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py).

### Summary of Implemented Fixes

1. **15:15 IST Square-off Bypass Fix ([live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L300-L310), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L628-L633))**
   - Extracted `_process_live_tick_step` in `live_runner.py`. At `now_t >= cfg.hard_squareoff_time`, it only rolls `current_bar` into `engine.on_1m_bar` if `current_bar.timestamp.time() < cfg.hard_squareoff_time`, and then explicitly calls `engine._exit_position(exit_reason="HARD_SQUAREOFF_1515", exit_ts=now)` whenever `engine.position is not None` before transitioning to `EngineState.DAILY_HALT` (`DAILY_HALT` event) and breaking out of the loop.
   - `check_open_position_tick` also delegates hard square-off via `_exit_position(tick_candle, reason="HARD_SQUAREOFF_1515", sim_option_ltp=sim_option_ltp, exit_ts=now_dt)`.

2. **Decoupled Spot and Option Feed Monitoring ([live_runner.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L324-L389), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L617-L636), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L842-L879))**
   - When the spot tick is stale/invalid (`not spot_valid`), `_process_live_tick_step` no longer skips open-position management: it refreshes the option watchdog if WS is connected and calls `engine.check_open_position_tick(now, spot_ltp=None)` so option SL, BE, and Target checks stay active.
   - When spot is valid, the 1m spot bar continues updating even if the option watchdog lags, without skipping the loop iteration.
   - `check_open_position_tick` accepts `spot_ltp: Optional[float] = None` (passing `tick_candle=None` when spot is unavailable), and `_manage_open_position` gates `index_sl_hit` on `has_valid_spot = candle is not None and candle.high > 0.0 and candle.low > 0.0` so index SL is safely paused rather than falsely triggered.

3. **Mandated `for_order_entry=True` & Emergency Market Exit Fallback ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L469-L478), [engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L842-L950))**
   - Both `_manage_open_position` and `_exit_position` pass `for_order_entry=True` to `self.broker.fetch_live_ltp(...)` to reject stale cache quotes.
   - Removed the unsafe fallback to `pos.option_entry` in `_exit_position`. On quote failure (`ValueError`), `_exit_position` falls back to `self._last_valid_option_ltp` (`EMERGENCY_EXIT_FALLBACK_LTP`) if tracked, or falls back to `exit_ltp = 0.0` (`EMERGENCY_MARKET_EXIT`). `SharedBrokerBridge.place_exit_order` passes `ltp=(ltp if ltp and ltp > 0 else None)` so emergency `0.0` exits do not forward a zero limit price. `place_exit_order` exceptions are caught and logged as `EXIT_ORDER_FAILED` without clearing `self.position`.

4. **Session Boundary Sweep Cleanup ([engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L595-L645))**
   - Added `expire_stale_window_sweep(self, now_dt: datetime)` to clear `self.active_sweep`, lock `sweep.level.used = True`, reset state to `EngineState.SCANNING_LIQUIDITY` (when flat and not `DAILY_HALT`), and emit `SWEEP_EXPIRED` (`reason="SESSION_WINDOW_CUTOFF"`).
   - `on_1m_bar` triggers cleanup outside active entry windows (`11:30–13:30` midday and `> 14:45` post-cutoff) and whenever a pending sweep's `liq_type` no longer belongs to `allowed_liq`.

---

### Exact Diff (`engines/liquidity_vwap/engine.py` & `engines/liquidity_vwap/live_runner.py`)

```diff
diff --git a/engines/liquidity_vwap/engine.py b/engines/liquidity_vwap/engine.py
index 83518d5..68db92b 100644
--- a/engines/liquidity_vwap/engine.py
+++ b/engines/liquidity_vwap/engine.py
@@ -469,7 +469,12 @@ class SharedBrokerBridge:
         with self._rest_lock:
             self._respect_rest_cooldown()
             resp = self.root_broker.place_market_order(
-                symbol, exchange, "SELL", qty, strategy=self.cfg.strategy_name, ltp=ltp
+                symbol,
+                exchange,
+                "SELL",
+                qty,
+                strategy=self.cfg.strategy_name,
+                ltp=(ltp if ltp and ltp > 0 else None),
             )
         if not resp or resp.get("status") != "success":
             raise RuntimeError(f"Exit order failed for {exchange}:{symbol}: {resp}")
@@ -515,6 +520,7 @@ class LiquidityVWAPEngine:
         self.daily_full_sls: int = 0
         self.daily_realized_pnl: float = 0.0
         self.trade_counter: int = 0
+        self._last_valid_option_ltp: Optional[float] = None
 
         log_dir = os.path.dirname(cfg.telemetry_log_path)
         if log_dir:
@@ -589,10 +595,15 @@ class LiquidityVWAPEngine:
         elif self.cfg.midday_marking_end <= t <= self.cfg.afternoon_window_end:
             allowed_liq = [LiquidityType.FRESH_SWING_HIGH, LiquidityType.FRESH_SWING_LOW]
         else:
-            # 11:30 - 13:30 Midday Liquidity Formation Window (Mark only, no new entries)
+            # 11:30 - 13:30 Midday or >14:45 Post-Cutoff: expire any pending sweep cleanly
+            self.expire_stale_window_sweep(candle.timestamp)
             self.state = EngineState.SCANNING_LIQUIDITY
             return
 
+        # If an active sweep carried over from an earlier window (e.g. morning -> afternoon), expire it
+        if self.active_sweep is not None and self.active_sweep.level.liq_type not in allowed_liq:
+            self.expire_stale_window_sweep(candle.timestamp)
+
         # State: AWAITING_1M_CONFIRMATION after a liquidity sweep
         if self.state == EngineState.AWAITING_1M_CONFIRMATION and self.active_sweep is not None:
             self._evaluate_1m_confirmation(candle, sim_option_ltp)
@@ -614,22 +625,46 @@ class LiquidityVWAPEngine:
             )
             self.state = EngineState.AWAITING_1M_CONFIRMATION
 
+    def expire_stale_window_sweep(self, now_dt: datetime) -> bool:
+        """Clears pending active_sweep at session window cutoffs (11:30 / 14:45 IST) and emits SWEEP_EXPIRED."""
+        if self.active_sweep is None:
+            return False
+        sweep = self.active_sweep
+        sweep.level.used = True
+        self.active_sweep = None
+        if self.position is None and self.state != EngineState.DAILY_HALT:
+            self.state = EngineState.SCANNING_LIQUIDITY
+        self._log_event(
+            "SWEEP_EXPIRED",
+            {
+                "level_id": sweep.level.level_id,
+                "bars": sweep.candles_elapsed,
+                "reason": "SESSION_WINDOW_CUTOFF",
+                "ts_cutoff": now_dt.isoformat(),
+            },
+        )
+        return True
+
     def check_open_position_tick(
-        self, now_dt: datetime, spot_ltp: float, sim_option_ltp: Optional[float] = None
+        self, now_dt: datetime, spot_ltp: Optional[float] = None, sim_option_ltp: Optional[float] = None
     ) -> None:
-        """Evaluates open position on live ticks between 1m bar closes."""
+        """Evaluates open position on live ticks between 1m bar closes (spot_ltp=None safely pauses index SL)."""
         if self.position is None or self.state == EngineState.DAILY_HALT:
             return
-        tick_candle = Candle(
-            timestamp=now_dt,
-            open=spot_ltp,
-            high=spot_ltp,
-            low=spot_ltp,
-            close=spot_ltp,
-            volume=0.0,
-        )
+        if spot_ltp is not None and float(spot_ltp) > 0.0:
+            s_px = float(spot_ltp)
+            tick_candle: Optional[Candle] = Candle(
+                timestamp=now_dt,
+                open=s_px,
+                high=s_px,
+                low=s_px,
+                close=s_px,
+                volume=0.0,
+            )
+        else:
+            tick_candle = None
         if now_dt.time() >= self.cfg.hard_squareoff_time:
-            self._exit_position(tick_candle, "HARD_SQUAREOFF_1515", sim_option_ltp)
+            self._exit_position(tick_candle, reason="HARD_SQUAREOFF_1515", sim_option_ltp=sim_option_ltp, exit_ts=now_dt)
             self.state = EngineState.DAILY_HALT
             self._log_event("DAILY_HALT", {"reason": "SESSION_END"})
             return
@@ -789,6 +824,7 @@ class LiquidityVWAPEngine:
         # Single-fire lock on swept level
         sweep.level.used = True
         self.active_sweep = None
+        self._last_valid_option_ltp = None
         self.state = EngineState.IN_POSITION
         self._log_event(
             "ENTRY_FILLED",
@@ -803,17 +839,21 @@ class LiquidityVWAPEngine:
             },
         )
 
-    def _manage_open_position(self, candle: Candle, sim_option_ltp: Optional[float]) -> None:
+    def _manage_open_position(self, candle: Optional[Candle], sim_option_ltp: Optional[float]) -> None:
         pos = self.position
         assert pos is not None
 
         try:
             curr_ltp = self.broker.fetch_live_ltp(
-                pos.option_symbol, self.opt_exchange, fallback_sim_ltp=sim_option_ltp
+                pos.option_symbol,
+                self.opt_exchange,
+                fallback_sim_ltp=sim_option_ltp,
+                for_order_entry=True,
             )
         except ValueError as exc:
             self._log_event("QUOTE_WARN", {"trade_id": pos.trade_id, "error": str(exc)})
             return
+        self._last_valid_option_ltp = float(curr_ltp)
 
         # 1. Check 1:1.5R Cost-to-Cost Breakeven Trigger
         be_trigger_price = pos.option_entry + (pos.risk_per_unit * self.cfg.breakeven_trigger_r)
@@ -826,10 +866,14 @@ class LiquidityVWAPEngine:
                 {"trade_id": pos.trade_id, "new_sl": pos.option_sl, "curr_ltp": curr_ltp},
             )
 
-        # 2. Check Stop-Loss (Option SL or Index Wick Extreme invalidated)
-        index_sl_hit = (
-            (pos.option_type == "CE" and candle.low <= pos.index_stop_level)
-            or (pos.option_type == "PE" and candle.high >= pos.index_stop_level)
+        # 2. Check Stop-Loss (Option SL always active; Index Wick Extreme paused when spot is unavailable)
+        has_valid_spot = candle is not None and candle.high > 0.0 and candle.low > 0.0
+        index_sl_hit = bool(
+            has_valid_spot
+            and (
+                (pos.option_type == "CE" and candle.low <= pos.index_stop_level)
+                or (pos.option_type == "PE" and candle.high >= pos.index_stop_level)
+            )
         )
         if curr_ltp <= pos.option_sl or index_sl_hit:
             reason = "BREAKEVEN_STOP" if pos.breakeven_armed else "FULL_STOP_LOSS"
@@ -842,38 +886,83 @@ class LiquidityVWAPEngine:
 
     def _exit_position(
         self,
-        candle: Candle,
-        reason: str,
-        sim_option_ltp: Optional[float],
+        candle: Optional[Candle] = None,
+        reason: Optional[str] = None,
+        sim_option_ltp: Optional[float] = None,
         pre_fetched_ltp: Optional[float] = None,
+        exit_reason: Optional[str] = None,
+        exit_ts: Optional[datetime] = None,
     ) -> None:
         pos = self.position
-        assert pos is not None
+        if pos is None:
+            return
+        eff_reason = exit_reason or reason or "EXIT"
+        eff_ts = candle.timestamp if candle is not None else (exit_ts or datetime.now())
 
         if pre_fetched_ltp is not None and pre_fetched_ltp > 0:
             exit_ltp = float(pre_fetched_ltp)
         else:
             try:
                 exit_ltp = self.broker.fetch_live_ltp(
-                    pos.option_symbol, self.opt_exchange, fallback_sim_ltp=sim_option_ltp
+                    pos.option_symbol,
+                    self.opt_exchange,
+                    fallback_sim_ltp=sim_option_ltp,
+                    for_order_entry=True,
                 )
-            except ValueError:
-                exit_ltp = pos.option_entry
+                self._last_valid_option_ltp = float(exit_ltp)
+            except ValueError as exc:
+                if self._last_valid_option_ltp is not None and self._last_valid_option_ltp > 0.0:
+                    exit_ltp = float(self._last_valid_option_ltp)
+                    self._log_event(
+                        "EMERGENCY_EXIT_FALLBACK_LTP",
+                        {
+                            "trade_id": pos.trade_id,
+                            "symbol": pos.option_symbol,
+                            "reason": eff_reason,
+                            "fallback_ltp": exit_ltp,
+                            "error": str(exc),
+                        },
+                    )
+                else:
+                    exit_ltp = 0.0
+                    self._log_event(
+                        "EMERGENCY_MARKET_EXIT",
+                        {
+                            "trade_id": pos.trade_id,
+                            "symbol": pos.option_symbol,
+                            "reason": eff_reason,
+                            "error": str(exc),
+                        },
+                    )
+
+        try:
+            order = self.broker.place_exit_order(pos.option_symbol, self.opt_exchange, pos.qty, exit_ltp)
+        except Exception as exc:
+            self._log_event(
+                "EXIT_ORDER_FAILED",
+                {
+                    "trade_id": pos.trade_id,
+                    "symbol": pos.option_symbol,
+                    "reason": eff_reason,
+                    "error": str(exc),
+                },
+            )
+            return
 
-        order = self.broker.place_exit_order(pos.option_symbol, self.opt_exchange, pos.qty, exit_ltp)
         fill_exit = float(order.get("fill_price") or exit_ltp)
 
-        pos.exit_time = candle.timestamp
+        pos.exit_time = eff_ts
         pos.option_exit = fill_exit
-        pos.exit_reason = reason
+        pos.exit_reason = eff_reason
         pos.realized_pnl = round((fill_exit - pos.option_entry) * pos.qty, 2)
         self.daily_realized_pnl = round(self.daily_realized_pnl + pos.realized_pnl, 2)
 
-        if reason == "FULL_STOP_LOSS":
+        if eff_reason == "FULL_STOP_LOSS":
             self.daily_full_sls += 1
 
         self.closed_positions.append(pos)
         self.position = None
+        self._last_valid_option_ltp = None
         self.state = (
             EngineState.DAILY_HALT
             if (
@@ -887,7 +976,7 @@ class LiquidityVWAPEngine:
             {
                 "trade_id": pos.trade_id,
                 "symbol": pos.option_symbol,
-                "reason": reason,
+                "reason": eff_reason,
                 "entry": pos.option_entry,
                 "exit": fill_exit,
                 "pnl": pos.realized_pnl,
diff --git a/engines/liquidity_vwap/live_runner.py b/engines/liquidity_vwap/live_runner.py
index 9f54ae6..705bb4b 100644
--- a/engines/liquidity_vwap/live_runner.py
+++ b/engines/liquidity_vwap/live_runner.py
@@ -547,6 +547,122 @@ def _hydrate_today_1m_bars(
     return hydrated
 
 
+def _process_live_tick_step(
+    *,
+    engine: LiquidityVWAPEngine,
+    bridge: SharedBrokerBridge,
+    watchdog: FeedHealthWatchdog,
+    cfg: EngineConfig,
+    idx: str,
+    spot_symbol: str,
+    spot_exchange: str,
+    now: datetime,
+    current_bar: Optional[Candle],
+    fallback_sim_ltp: Optional[float] = None,
+) -> Tuple[Optional[Candle], bool, float]:
+    """
+    Executes one live-runner polling iteration.
+    Returns (updated_current_bar, should_break, sleep_seconds).
+    """
+    now_t = now.time()
+
+    if engine.state == EngineState.DAILY_HALT:
+        print("\n[HALT] Engine reached DAILY_HALT. Stopping cleanly.")
+        return current_bar, True, 0.0
+
+    # 1. Hard 15:15 IST square-off: never skip exit due to unfinalized 15:14 bar or spot_ltp=0.0
+    if now_t >= cfg.hard_squareoff_time:
+        if current_bar is not None and current_bar.timestamp.time() < cfg.hard_squareoff_time:
+            engine.on_1m_bar(current_bar)
+        if engine.position is not None:
+            engine._exit_position(exit_reason="HARD_SQUAREOFF_1515", exit_ts=now)
+        if engine.state != EngineState.DAILY_HALT:
+            engine.state = EngineState.DAILY_HALT
+            engine._log_event("DAILY_HALT", {"reason": "SESSION_END"})
+        print(f"\n[EOD] Reached {cfg.hard_squareoff_time.strftime('%H:%M')} IST square-off. Exiting.")
+        return current_bar, True, 0.0
+
+    if now_t < cfg.market_open:
+        return current_bar, False, cfg.quote_cooldown_sec
+
+    # 2. Poll spot feed; if stale, decouple open-position option SL/Target monitoring from spot skip
+    spot_ltp, is_fresh_tick = watchdog.poll_fresh_ltp(
+        spot_symbol,
+        spot_exchange,
+        bridge=bridge,
+        now_dt=now,
+        fallback_sim_ltp=fallback_sim_ltp,
+    )
+    spot_valid = bool(is_fresh_tick and spot_ltp is not None and spot_ltp > 0.0)
+
+    if not spot_valid:
+        if engine.position is not None:
+            opt_sym = engine.position.option_symbol
+            watchdog.mark_initialized(opt_sym, engine.opt_exchange)
+            if bridge.root_broker is not None and getattr(bridge.root_broker, "ws_connected", False):
+                watchdog.poll_fresh_ltp(
+                    opt_sym,
+                    engine.opt_exchange,
+                    bridge=bridge,
+                    now_dt=now,
+                )
+            # Keep option SL / BE / Target monitoring active with spot_ltp=None (index SL paused)
+            engine.check_open_position_tick(now, spot_ltp=None)
+        sleep_sec = FEED_PAUSE_POLL_SEC if (
+            bridge.is_rate_limited() or watchdog.get_record(spot_symbol, spot_exchange).get("stale")
+        ) else cfg.quote_cooldown_sec
+        return current_bar, False, sleep_sec
+
+    assert spot_ltp is not None
+    # 3. Update 1m spot bar continuously (even if option feed pauses)
+    bar_minute = now.replace(second=0, microsecond=0)
+    if current_bar is None:
+        current_bar = Candle(
+            timestamp=bar_minute,
+            open=spot_ltp,
+            high=spot_ltp,
+            low=spot_ltp,
+            close=spot_ltp,
+            volume=0.0,
+        )
+    elif bar_minute > current_bar.timestamp:
+        engine.on_1m_bar(current_bar)
+        current_bar = Candle(
+            timestamp=bar_minute,
+            open=spot_ltp,
+            high=spot_ltp,
+            low=spot_ltp,
+            close=spot_ltp,
+            volume=0.0,
+        )
+    else:
+        current_bar.high = max(current_bar.high, spot_ltp)
+        current_bar.low = min(current_bar.low, spot_ltp)
+        current_bar.close = spot_ltp
+
+    # 4. Monitor active option position (refresh option watchdog, then run tick checks)
+    if engine.position is not None:
+        opt_sym = engine.position.option_symbol
+        watchdog.mark_initialized(opt_sym, engine.opt_exchange)
+        if bridge.root_broker is not None and getattr(bridge.root_broker, "ws_connected", False):
+            watchdog.poll_fresh_ltp(
+                opt_sym,
+                engine.opt_exchange,
+                bridge=bridge,
+                now_dt=now,
+            )
+        if engine.position is not None:
+            engine.check_open_position_tick(now, spot_ltp=spot_ltp)
+
+    pos_s = f" | POS {engine.position.option_symbol}" if engine.position else ""
+    print(
+        f"  [{now.strftime('%H:%M:%S')}] {idx} {spot_ltp:.2f} | Levels {len(engine.tracker.levels)} | {engine.state.value}{pos_s}   ",
+        end="\r",
+        flush=True,
+    )
+    return current_bar, False, cfg.quote_cooldown_sec
+
+
 def run_live(
     auto_mode: bool = False,
     preferred_index: str = "AUTO",
@@ -650,89 +766,21 @@ def run_live(
 
         while True:
             now = datetime.now()
-            now_t = now.time()
-
-            if engine.state == EngineState.DAILY_HALT:
-                print("\n[HALT] Engine reached DAILY_HALT. Stopping cleanly.")
-                break
-
-            if now_t >= cfg.hard_squareoff_time:
-                if current_bar is not None:
-                    engine.on_1m_bar(current_bar)
-                elif engine.position is not None:
-                    engine.check_open_position_tick(now, current_bar.close if current_bar else 0.0)
-                print(f"\n[EOD] Reached {cfg.hard_squareoff_time.strftime('%H:%M')} IST square-off. Exiting.")
-                break
-
-            if now_t < cfg.market_open:
-                pytime.sleep(cfg.quote_cooldown_sec)
-                continue
-
-            spot_ltp, is_fresh_tick = watchdog.poll_fresh_ltp(
-                spot_symbol,
-                spot_exchange,
+            current_bar, should_break, sleep_sec = _process_live_tick_step(
+                engine=engine,
                 bridge=bridge,
-                now_dt=now,
+                watchdog=watchdog,
+                cfg=cfg,
+                idx=idx,
+                spot_symbol=spot_symbol,
+                spot_exchange=spot_exchange,
+                now=now,
+                current_bar=current_bar,
                 fallback_sim_ltp=84050.0 if root_config.MODE == "SIMULATION" else None,
             )
-            if not is_fresh_tick or spot_ltp is None or spot_ltp <= 0.0:
-                sleep_sec = FEED_PAUSE_POLL_SEC if (
-                    bridge.is_rate_limited() or watchdog.get_record(spot_symbol, spot_exchange).get("stale")
-                ) else cfg.quote_cooldown_sec
-                pytime.sleep(sleep_sec)
-                continue
-
-            if engine.position is not None:
-                opt_sym = engine.position.option_symbol
-                watchdog.mark_initialized(opt_sym, engine.opt_exchange)
-                if bridge.root_broker is not None and getattr(bridge.root_broker, "ws_connected", False):
-                    _, opt_fresh = watchdog.poll_fresh_ltp(
-                        opt_sym,
-                        engine.opt_exchange,
-                        bridge=bridge,
-                        now_dt=now,
-                    )
-                    if not opt_fresh and watchdog.get_record(opt_sym, engine.opt_exchange).get("stale"):
-                        pytime.sleep(cfg.quote_cooldown_sec)
-                        continue
-
-            bar_minute = now.replace(second=0, microsecond=0)
-            if current_bar is None:
-                current_bar = Candle(
-                    timestamp=bar_minute,
-                    open=spot_ltp,
-                    high=spot_ltp,
-                    low=spot_ltp,
-                    close=spot_ltp,
-                    volume=0.0,
-                )
-            elif bar_minute > current_bar.timestamp:
-                # Finalize previous 1m candle and feed deterministic state machine
-                engine.on_1m_bar(current_bar)
-                current_bar = Candle(
-                    timestamp=bar_minute,
-                    open=spot_ltp,
-                    high=spot_ltp,
-                    low=spot_ltp,
-                    close=spot_ltp,
-                    volume=0.0,
-                )
-            else:
-                current_bar.high = max(current_bar.high, spot_ltp)
-                current_bar.low = min(current_bar.low, spot_ltp)
-                current_bar.close = spot_ltp
-
-            # Monitor active option position on live ticks between bar closes
-            if engine.position is not None:
-                engine.check_open_position_tick(now, spot_ltp)
-
-            pos_s = f" | POS {engine.position.option_symbol}" if engine.position else ""
-            print(
-                f"  [{now.strftime('%H:%M:%S')}] {idx} {spot_ltp:.2f} | Levels {len(engine.tracker.levels)} | {engine.state.value}{pos_s}   ",
-                end="\r",
-                flush=True,
-            )
-            pytime.sleep(cfg.quote_cooldown_sec)
+            if should_break:
+                break
+            pytime.sleep(sleep_sec)
     except KeyboardInterrupt:
         print("\n[SHUTDOWN] Interrupted by user.")
     finally:
```

### Verification

Executed `./venv/bin/python -m unittest discover -s tests -q` after all Step 1 edits:

```text
Ran 43 tests in 0.154s

OK
```

Ready to proceed with Step 2 whenever you give the go-ahead.
