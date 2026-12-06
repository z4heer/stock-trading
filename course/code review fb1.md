SwingPilot Phase 2 — Adversarial Code Audit

LIVE TRADING GO-AHEAD: NOT APPROVED
 HIGH-P1 ISSUES FOUND

I reviewed the supplied phase2_changes.patch, focusing on the Liquidity VWAP engine, broker bridge, live runner, liquidity tracker, order lifecycle and restart recovery.

My overall assessment: Phase 2 introduces several valuable safety improvements, particularly:
- Independent option-position monitoring when the spot feed becomes stale.
- Explicit rejection of opposing liquidity sweeps.
- EOD square-off independent of the final candle.
- Entry-order reconciliation and partial-fill handling.
- Persistent trade state and restart reconciliation.
- Protective-exit verification.
However, I found important failure scenarios that prevent me from recommending even an unrestricted live paper-testing sign-off.

The most important distinction is this:

Submitting an exit order is not the same as confirming that the broker position is flat.

That distinction needs to be enforced throughout the lifecycle.

Audit scope: This is a static review of the supplied patch, not a runtime certification. The patch imports engines.common.feed_health and engines.common.lifecycle, whose complete implementations were not included. I will distinguish confirmed patch-level issues from items requiring those dependencies for verification.

1. Severity summary
Area	Finding	Severity
15:15 EOD square-off	Runner can terminate with an open position after exit-order failure	P0
Protective exit	Verification exceptions are not handled	P0
Partial exit fills	Position quantity and residual order lifecycle need stronger reconciliation	P0
Restart recovery	Multiple orphan positions can be left unmanaged	P0
Entry reconciliation	Missing orderbook response is treated as successful fill	P0
Exit quote fallback	Last valid option quote has no maximum age	P1
Spot-feed failure	Option monitoring continues, but index-based protection is unavailable	P1
Restart state	Saved daily halt state is not fully restored	P1
Sweep conflicts	Opposing sweep rejection is implemented	CLEAN**
Session expiry	Expiry function exists; invocation needs verification	P1**
Memory growth	Candle history and MSS tracking need bounded retention	P2**

** indicates that the conclusion is limited to the supplied diff.

2. Critical P0 findings — must fix before testing
P0-1. EOD runner can exit while broker position is still open
Location: live_runner.py → _process_live_tick_step() and engine.py → force_squareoff_eod().

The problematic sequence:
1. Time reaches 15:15.
2. force_squareoff_eod() calls _exit_position().
3. Broker rejects the exit order, or the API raises an exception.
4. _exit_position() logs EXIT_ORDER_FAILED and returns.
5. self.position remains populated, but exit_verification_pending is still false.
6. Runner checks only whether verification is pending.
7. Runner prints EOD completion and exits.
P0 — Broker position can become orphaned
This directly contradicts the objective of guaranteed square-off.

Required fix — live_runner.py

Replace the EOD completion check with:
engine.force_squareoff_eod(    now,    exit_reason="HARD_SQUAREOFF_1515",)if engine.position is not None:    print(        "[EOD CRITICAL] Position still open. "        "Continuing exit reconciliation."    )    return current_bar, False, FEED_PAUSE_POLL_SECprint("[EOD] Broker position confirmed closed.")return current_bar, True, 0.0



Important: the final message should say broker position confirmed closed only after an authoritative broker-position reconciliation, not merely because engine.position became None.

Additional requirement: The process must remain alive while an exit is unresolved. If the broker API remains unavailable, maintain an explicit emergency state and raise an operational alert. Never silently terminate.

P0-2. Protective-exit verification can itself crash the engine
Location: engine.py → _exit_position().

Current implementation:
ok_verified, verify_msg = _verify_protective_exit(    self.broker.root_broker,    pos.option_symbol,    self.opt_exchange,    order,    strategy=self.cfg.strategy_name,)



The call is outside a try/except.

Possible failures:
- Broker orderbook API timeout.
- Position API exception.
- Rate-limit exception.
- Unexpected broker response.
- Verification helper exception.
An exception here can terminate the execution path before the position is finalized or marked pending.

Required fix:
try:    ok_verified, verify_msg = _verify_protective_exit(        self.broker.root_broker,        pos.option_symbol,        self.opt_exchange,        order,        strategy=self.cfg.strategy_name,    )except Exception as exc:    ok_verified = False    verify_msg = f"VERIFICATION_EXCEPTION: {exc}"if not ok_verified:    pos.exit_verification_pending = True    pos.exit_reason = eff_reason    pos.option_exit = fill_exit    self._log_event(        "EXIT_VERIFICATION_PENDING",        {            "trade_id": pos.trade_id,            "orderid": str(order.get("orderid") or ""),            "reason": eff_reason,            "verification_error": verify_msg,        },        symbol=pos.option_symbol,        direction=pos.option_type,        reject_reason=str(verify_msg),        ts=eff_ts,    )    self.save_state(eff_ts)    return



This makes verification failure a recoverable state rather than a process failure.

Important: I cannot certify _verify_protective_exit() itself because its implementation is in an external dependency not included in this patch. Its treatment of partial fills, residual quantities and terminal broker statuses still requires inspection.

P0-3. Partial exit fills need explicit residual-position management
Location: engine.py → _exit_position() and _retry_pending_exit_verification().

The current design correctly attempts to keep a position pending when verification fails.

However, it needs to distinguish three outcomes:
1. Completely filled.
2. Partially filled.
3. Order accepted but not filled.
For example:
- Original position: 65 quantity.
- Exit order: 65 quantity.
- Broker fills: 40 quantity.
- Remaining position: 25 quantity.
The engine must not mark the trade closed merely because the exit order was accepted.

It must also avoid placing another 65-quantity SELL while an existing 65-quantity SELL remains open.

Required implementation principle:
def reconcile_exit_position(self, symbol, exchange):    positions = self.broker.get_positions()    if not isinstance(positions, list):        raise RuntimeError("Broker position reconciliation unavailable")    for row in positions:        if (            str(row.get("symbol", "")).upper() == symbol.upper()            and str(row.get("exchange", "")).upper() == exchange.upper()        ):            return int(                float(                    row.get("quantity")                    or row.get("netqty")                    or row.get("net_quantity")                    or 0                )            )    return 0



Then:
remaining_qty = self.reconcile_exit_position(    pos.option_symbol,    self.opt_exchange,)if remaining_qty == 0:    # Finalize only after confirming zero broker quantity.    self._finalize_closed_position(        pos=pos,        fill_exit=verified_average_exit,        eff_reason=pos.exit_reason or "EXIT_VERIFIED",        eff_ts=ref_ts,    )else:    pos.qty = abs(remaining_qty)    pos.exit_verification_pending = True    self.save_state(ref_ts)



Before submitting another SELL, reconcile outstanding SELL orders and cancel or reconcile any residual open order.

Do not treat a partial fill as a complete exit.

P0-4. Restart recovery handles only one orphan position
Location: engine.py → reconcile_on_startup().

This is a significant recovery defect.

Current logic:
if self.position is None and pos_map:    for sym, bp in pos_map.items():        ...        self.position = Position(...)        ...        break



The break is problematic.

Imagine the broker has two open positions after a crash:
Symbol	Quantity
NIFTY option A	65
NIFTY option B	65

The engine adopts the first position and ignores the second.

Even worse, if a saved position exists, the orphan-adoption block does not run at all. Any additional broker positions are ignored.

Required fix: fail closed on multiple positions.
if len(pos_map) > 1:    self._daily_halt_reason = "MULTIPLE_ORPHAN_POSITIONS"    self.state = EngineState.DAILY_HALT    self._log_event(        "RESTART_MULTIPLE_POSITIONS",        {            "symbols": list(pos_map.keys()),            "reason": "MANUAL_RECONCILIATION_REQUIRED",        },        ts=ref,    )    raise RuntimeError(        "Multiple broker positions detected. "        "Automatic trading disabled pending reconciliation."    )



Also perform a comparison between:
- Saved active position.
- All actual broker positions.
- Outstanding BUY orders.
- Outstanding SELL orders.
A single-position engine must explicitly refuse to resume if its broker state cannot be reconciled unambiguously.

P0-5. Entry-order reconciliation can falsely declare an order filled
Location: SharedBrokerBridge.reconcile_entry_order().

Two problematic branches:
if not isinstance(orders, list):    return "FILLED", requested_qty, default_px, oid



And:
if matched is None:    return "FILLED", requested_qty, default_px, oid



These are unsafe.

A failed orderbook request or missing order ID match does not prove that an order filled.

Possible consequence:
- Entry order never filled.
- API response is incomplete.
- Engine assumes requested quantity was filled.
- Engine creates a position that does not exist at the broker.
The reverse problem is also possible: an order may fill after the engine incorrectly classifies it as unfilled.

Required fix:
if not isinstance(orders, list):    return "UNKNOWN", 0, 0.0, oidif matched is None:    return "UNKNOWN", 0, 0.0, oid



Then update _enter_trade():
if fill_state == "UNKNOWN":    self._daily_halt_reason = "ENTRY_RECONCILIATION_FAILED"    self.state = EngineState.DAILY_HALT    self._log_event(        "ENTRY_RECONCILIATION_FAILED",        {            "symbol": symbol,            "orderid": oid,        },        ts=candle.timestamp,    )    self.save_state(candle.timestamp)    raise RuntimeError(        "Entry execution status unknown. "        "Broker reconciliation required."    )



Do not submit another BUY until the original order's final status and broker position are reconciled.

3. High P1 findings — safety and resilience
P1-1. Last valid option quote has no freshness limit
Location: engine.py → _exit_position().

Current fallback:
if self._last_valid_option_ltp is not None:    exit_ltp = float(self._last_valid_option_ltp)



The problem is that _last_valid_option_ltp has no associated timestamp.

Suppose:
- Last option quote: 10:15 AM.
- Feed freezes.
- Emergency exit: 11:30 AM.
- Engine uses the 10:15 AM quote.
The fallback is no longer a trustworthy representation of current market conditions.

It does not use the entry price, which is good, but it can still be dangerously stale.

Required fix:

Maintain a timestamp:
self._last_valid_option_quote_ts = None



Whenever a fresh quote is received:
self._last_valid_option_ltp = float(curr_ltp)self._last_valid_option_quote_ts = datetime.now(IST)



Before using the fallback:
quote_age = (    (eff_ts - self._last_valid_option_quote_ts).total_seconds()    if self._last_valid_option_quote_ts    else float("inf"))if (    self._last_valid_option_ltp is not None    and 0 <= quote_age <= 3.0):    exit_ltp = self._last_valid_option_ltpelse:    exit_ltp = 0.0



The three-second threshold is a proposed initial configuration, not a universal market guarantee. Make it configurable and validate it against the actual feed cadence.

Important: An emergency market exit with ltp=None must be supported by the broker adapter. Verify that behaviour separately. Never replace a failed quote with the original entry price.

P1-2. Index Stop-Loss protection is paused during spot-feed failure
Location: engine.py → _manage_open_position().

The patch correctly separates option-price monitoring from spot-price monitoring.

This is an improvement over the previous behaviour.

However, consider:
- CE position is open.
- Spot index feed freezes.
- Option feed continues working.
- Option SL has not been reached.
- Underlying index crosses the structural stop.
The engine cannot detect that index-based invalidation because:
has_valid_spot = candle is not None and candle.high > 0.0 and candle.low > 0.0



Consequently, only the option-premium SL and target remain active.

Recommendation: HIGH PRIORITY

Do not allow indefinite suspension of the index stop.
if candle is None and self.position is not None:    self._log_event(        "INDEX_PROTECTION_UNAVAILABLE",        {            "trade_id": self.position.trade_id,            "symbol": self.position.option_symbol,        },    )



Add a configurable maximum spot-feed outage duration. If the outage exceeds that threshold, initiate emergency position flattening and broker reconciliation.

Do not simply continue holding indefinitely because the option feed is healthy.

P1-3. Restart recovery does not fully restore daily halt state
Location: engine.py → save_state() and reconcile_on_startup().

The saved JSON contains:
"daily_halt_reason": self._daily_halt_reason,



But the restoration logic does not restore this field.

Also, the runner subsequently assigns:
engine.state = EngineState.SCANNING_LIQUIDITY



when no position exists and the time is past the morning start.

This can override an existing saved daily halt.

Example:
- Three trades already completed.
- Daily trade limit reached.
- Process crashes.
- Process restarts.
- Existing saved state says CIRCUIT_BREAKER.
- Runner restores the counters but resets the state to scanning.
Required fix:

Inside reconcile_on_startup():
if saved:    self._daily_halt_reason = saved.get("daily_halt_reason")    if self._daily_halt_reason:        self.state = EngineState.DAILY_HALT



Before allowing scanning in live_runner.py:
if engine.position is None:    if engine._daily_halt_reason:        engine.state = EngineState.DAILY_HALT    elif now.time() >= engine.cfg.morning_window_start:        engine.state = EngineState.SCANNING_LIQUIDITY



Also enforce all daily circuit breakers immediately after restoration, not just when the next candle arrives.

P1-4. Session expiry is candle-driven, not wall-clock-driven
Location: engine.py → expire_stale_window_sweep() and on_1m_bar().

The patch has a good implementation of:
def expire_stale_window_sweep(self, now_dt):



And I found calls for midday and post-cutoff handling.

However, expiry still depends on the incoming candle-processing path.

Consider:
- Active sweep at 11:29.
- Spot feed stops.
- No new candles arrive at 11:30.
- Feed resumes at 11:36.
The active sweep can remain in memory until candle processing resumes.

Required improvement:

Add a wall-clock boundary check in the live polling loop, independently of candle arrival.
def enforce_session_boundaries(engine, now):    t = now.time()    if t >= engine.cfg.morning_window_end:        if engine.active_sweep is not None:            if engine.active_sweep.level.liq_type in (                LiquidityType.PDH,                LiquidityType.PDL,            ):                engine.expire_stale_window_sweep(now)    if t >= engine.cfg.afternoon_window_end:        if engine.active_sweep is not None:            engine.expire_stale_window_sweep(now)



Call this on every live polling iteration.

This ensures that the 11:30 and 14:45 boundaries are enforced even when candle timestamps are delayed.

4. Medium P2 findings — engineering quality
P2-1. Potential unbounded memory growth
Location: liquidity_tracker.py.

The tracker maintains:
self.candles_1m: List[Candle] = []self._mss_broken_levels: set[str] = set()self._fsh_consec_above: Dict[str, int] = {}self._fsl_consec_below: Dict[str, int] = {}



I did not find a corresponding cleanup mechanism in the supplied changes.

The candle list is particularly important because the tracker is intended to run continuously.

Recommendation:
MAX_CANDLES = 500if len(self.candles_1m) > MAX_CANDLES:    self.candles_1m = self.candles_1m[-MAX_CANDLES:]



For MSS tracking, remove auxiliary dictionary/set entries when their associated liquidity levels are permanently retired.

Also, inspect whether the original fractal detector creates duplicate levels.

I did not identify a dictionary-mutation-during-iteration defect in the new MSS pruning loops: they modify level attributes, not the dictionary structure itself.
P2-2. Restart adoption creates synthetic risk parameters
Location: reconcile_on_startup().

When adopting an orphan position, the code calculates:
risk_u = round(max(1.0, avg_px * self.cfg.max_chase_pct), 2)



This is not necessarily the original trade's risk.

For example, an option entered with a 12-point SL might be restored with a 25% premium-based SL.

That changes the original risk profile.

Recommendation:
- Prefer restoring the original SL and target from persistent state.
- If unavailable, mark the position RECOVERY_UNVERIFIED.
- Disable fresh entries.
- Require manual reconciliation or an explicitly approved recovery policy.
Never silently invent a replacement stop and represent it as the original strategy stop.
P2-3. Realized P&L should use actual execution prices
Location: _exit_position() and _finalize_closed_position().

Current calculation:
fill_exit = float(order.get("fill_price") or exit_ltp)



The supplied patch does not demonstrate that fill_price is the actual broker average execution price.

A market order's quote at submission is not necessarily its execution price.

The final P&L should be calculated from:
- Actual filled quantity.
- Actual average exit price.
- Remaining quantity, if partially filled.
- Applicable charges.
Otherwise, daily loss limits and trade statistics can become inaccurate.

5. Findings that are implemented correctly
These are positive changes worth retaining.
T18 — Conflicting sweep rejection
PASS

scan_for_sweep() collects high-side and low-side matches before selecting a setup.

If both sides match, it rejects the candle and marks the conflicting levels used.

This correctly prevents an ambiguous opposing signal from generating a trade.

Sweep expiry logic
PARTIAL PASS

expire_stale_window_sweep() clears the active sweep, consumes its level and resets the state.

Wall-clock enforcement is still required.

Option SL/Target monitoring
PARTIAL PASS

_manage_open_position() can operate with candle=None, so option-price protection no longer depends entirely on spot-feed availability.

The index-stop outage policy still needs strengthening.

Atomic state persistence
PASS

save_state() uses a temporary file followed by os.replace().

This is a good approach for reducing the risk of partially written JSON files.

Entry partial-fill handling
PARTIAL PASS

The code attempts to reconcile actual filled quantity and cancel unfilled entry quantity.

However, unknown order status must not be treated as filled.

6. Specific checks against your four original requirements
Your requirement	Audit conclusion
15:15 square-off despite delayed/unfinalized candles	FAIL
No orphaned broker positions	FAIL
Partial-fill and API-failure handling	FAIL
Spot-feed drop protection	PARTIAL
Stale cached quote rejection	UNVERIFIED
No entry-price fallback on exit	PARTIAL
Opposing sweep rejection	PASS
11:30 / 14:45 expiry	PARTIAL
Bounded memory	UNVERIFIED
Restart position reconciliation	FAIL
Daily trade-cap preservation	PARTIAL

Two important limitations:
1. The implementation of fetch_live_ltp() was not included in the changed sections. Therefore, I cannot certify that for_order_entry=True actually rejects stale cached quotes.
2. engines/common/feed_health.py was not supplied. Its _verify_protective_exit() implementation and FeedHealthMachine require a separate review.
7. Recommended correction order
I would give Antigravity the following implementation sequence.
Master Phase 2 — Remediation Plan
1. Priority 0 — Order lifecycle safety
   - Fix EOD termination with an unresolved position.
   - Catch protective-verification exceptions.
   - Reconcile actual partial exit fills.
   - Block false entry-fill assumptions.
   - Detect and handle multiple orphan positions.
2. Priority 1 — Feed and session protection
   - Introduce maximum quote age.
   - Add spot-feed outage emergency policy.
   - Add wall-clock session-boundary enforcement.
   - Restore daily halt state correctly.
3. Priority 2 — Recovery and engineering
   - Bound candle and MSS history.
   - Preserve original SL/target on recovery.
   - Use actual broker execution prices.
   - Verify all state transitions and telemetry.

8. Mandatory regression tests before approval
These should be automated tests, not just manual observations.
Test scenario	Required expected result
15:15 with no incoming candles	Exit initiated
15:15 with stale spot feed	Exit initiated without waiting for spot
Exit API timeout	Position retained; runner continues
Exit rejected by broker	Position retained; emergency state
65 quantity, 40 filled	Remaining 25 reconciled
Verification API exception	Position remains pending
Stale cached option quote	Rejected
Option quote older than configured limit	No stale-price fallback
Spot feed dead, option feed alive	Emergency policy applied
Both sides swept	No trade
11:30 with no new candle	Active morning sweep expired
14:45 with no new candle	Active afternoon sweep expired
Restart with one saved open position	Correct reconciliation
Restart with two open positions	Halt and reconcile both
Restart after daily trade cap	No new entries
Restart with unknown broker status	Fail closed

9. Final auditor verdict
Conditional NO-GO
Do not approve the current patch for live broker-connected paper execution until P0 corrections are implemented.

The architecture is moving in the right direction. The remaining issues are primarily around execution certainty, failure recovery and broker-position reconciliation rather than the underlying liquidity-sweep strategy.

My suggested sign-off criteria:
- [ ] All P0 fixes implemented.
- [ ] All P1 fixes implemented.
- [ ] External feed-health and protective-exit helper audited.
- [ ] Automated regression tests pass.
- [ ] Broker position reconciliation independently verified.
- [ ] At least one simulated crash-and-restart test passes.
- [ ] EOD square-off failure injection test passes.
One architectural recommendation: SwingPilot should treat broker positions as the ultimate source of truth, persistent JSON as recovery information, and in-memory engine state as a working representation. Never let the latter two override contradictory broker evidence.

10. Handoff to Antigravity
I recommend sending the following instruction as the next task.
SwingPilot — Master Phase 2 Adversarial Audit: Mandatory Remediation

The Phase 2 audit identified critical order-lifecycle and restart-recovery gaps.

Please implement the following fixes without redesigning the existing Liquidity VWAP strategy:

P0 — Mandatory
1. Prevent live_runner from terminating at 15:15 while any broker position remains open.
2. Handle exceptions from _verify_protective_exit() and retain unresolved positions.
3. Implement accurate partial-exit reconciliation using actual broker net quantity and average execution price.
4. Prevent duplicate SELL orders and overselling when an earlier SELL remains open.
5. Change reconcile_entry_order() so missing or unavailable orderbook responses return UNKNOWN, never FILLED.
6. Handle multiple orphan broker positions safely. Do not silently adopt only the first position.
P1 — Mandatory
7. Add timestamp-based freshness validation for _last_valid_option_ltp.
8. Define an emergency exit policy for prolonged spot-feed failure.
9. Enforce 11:30 and 14:45 sweep expiry using wall-clock checks, independent of candle arrivals.
10. Restore persisted daily halt reason and enforce daily caps immediately after restart.
11. Audit actual fetch_live_ltp(for_order_entry=True) behaviour and prove stale-cache rejection.

P2
12. Bound candle history and MSS tracking collections.
13. Preserve original SL/target values during recovery.
14. Calculate P&L using actual broker fill quantity and average execution price.

Testing requirements

Create automated failure-injection tests for:
- Delayed/missing 15:15 candles.
- Spot and option feed failure.
- Broker API timeout.
- Exit rejection.
- Partial exit fills.
- Unknown order status.
- Duplicate orders.
- Multiple orphan positions.
- Crash/restart with an open position.
- Restart after daily trade cap.
- Session expiry without incoming candles.
Deliverables
1. Updated implementation.
2. Updated regression tests.
3. Updated FUNCTIONAL_SPEC.md and TECHNICAL_SPEC.md.
4. Test execution report with PASS/FAIL.
5. File/function-wise change summary.
6. Explicit list of unresolved risks.
Do not mark an exit successful until broker position reconciliation confirms zero remaining quantity.

Do not introduce new strategy rules or modify entry-selection logic beyond the safety corrections.

Maintain backward compatibility wherever possible.

The final response must distinguish implemented fixes from tested fixes. Do not claim live-readiness based only on successful unit tests.




My recommendation: Get this remediation completed first. Then share the updated patch and the feed_health.py implementation. I can perform the second adversarial audit against the actual corrected code and give you a much stronger go/no-go decision.

The objective here is simple: SwingPilot must never confuse an order being submitted with a position being safely closed.
