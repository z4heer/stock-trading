# SENSEX SMART PREMIUM
## Business Analysis (BA) Specification — V2.1

**Project:** `option-trailing-algo`  
**Engine:** `sensex_smart_premium`  
**Scope:** SENSEX Options Only  
**Status:** Planning / Owner Review  
**Execution Mode:** Paper / Shadow  
**Live Execution:** Disabled  
**NIFTY Integration:** Deferred

**Version:** 2.1  
**Supersedes:** BA Specification V2.0

---

# 1. Executive Summary

The objective is to develop an independent SENSEX options intraday strategy engine that identifies directional continuation opportunities through option-premium pullback and rejection patterns.

The engine will monitor two fixed contracts selected during the morning:

- One Adjacent OTM CE.
- One Adjacent OTM PE.

These contracts are used exclusively for primary signal monitoring throughout the trading session.

When a valid signal is generated, the engine selects an affordable, technically suitable execution contract in the same direction.

The execution contract must independently confirm the premium setup before an entry signal can be generated.

V2.1 introduces improvements based on practical chart analysis:

1. Timestamp-synchronized underlying and option confirmation.
2. Better classification of failed breakdowns and sharp V-shaped recoveries.
3. Relative CE/PE premium strength monitoring.
4. Premium recovery strength validation.
5. Late-entry and chasing prevention.
6. Additional historical replay and validation requirements.

The fundamental strategy remains unchanged.

## 1.1 Core principle

**Monitor two fixed contracts, identify one continuation setup, select an affordable execution contract, and enter only after independent confirmation.**

---

# 2. Business Objectives

1. Develop an independent SENSEX options trading engine.
2. Avoid expiry-day trading complexity.
3. Monitor one fixed Adjacent OTM CE and one fixed Adjacent OTM PE.
4. Use one common Pullback-Rejection Continuation strategy.
5. Use underlying market structure to establish directional bias.
6. Select affordable execution contracts after a valid monitoring signal.
7. Require independent confirmation from the execution contract.
8. Prevent stale, weak, conflicting and late-entry signals.
9. Maintain strict rupee-based risk controls.
10. Support historical replay, paper trading and shadow validation.

## 2.1 Out of scope

- NIFTY options.
- Expiry-day contracts.
- Separate trend-reversal strategies.
- Four-strategy classification architecture.
- Multiple fixed monitoring strikes per side.
- Automatic replacement of monitoring contracts.
- Averaging or martingale.
- Automatic live order placement.

---

# 3. Strategy Definition

**Strategy ID:** `PULLBACK_REJECTION_CONTINUATION`

The engine identifies a directional continuation opportunity when the selected option premium experiences:

1. Initial impulse.
2. Pullback.
3. Support test.
4. Failed breakdown.
5. Support reclaim.
6. Recovery candle close.
7. Next-candle high breakout.

The same premium pattern applies to CE and PE.

| Underlying market | Monitoring contract | Position |
|---|---|---|
| Bullish continuation | Fixed Adjacent OTM CE | BUY CE |
| Bearish continuation | Fixed Adjacent OTM PE | BUY PE |
| Unclear/conflicting | Neither | WAIT |

Underlying reversal trading is excluded from V1.

A failed breakdown in an option premium is not the same as an underlying market reversal.

## 3.1 Bullish continuation

For CE:

- SENSEX shows bullish structure.
- Higher highs and higher lows support the directional bias.
- Price holds above or reclaims VWAP.
- No confirmed bearish structural invalidation exists.
- Fixed CE monitoring contract completes the premium pattern.
- Execution CE independently confirms the pattern.

## 3.2 Bearish continuation

For PE:

- SENSEX shows bearish structure.
- Lower highs and lower lows support the directional bias.
- Price remains below or rejects VWAP.
- No confirmed bullish structural invalidation exists.
- Fixed PE monitoring contract completes the premium pattern.
- Execution PE independently confirms the pattern.

A single candle or premium spike cannot establish directional intent.

---

# 4. Market Data and Timeframes

| Timeframe | Purpose |
|---|---|
| 1 Hour | Major market structure and swing levels |
| 3 Minutes | Trend confirmation and market structure |
| 1 Minute | Premium setup and entry execution |

## 4.1 Underlying data

- SENSEX spot LTP.
- SENSEX futures LTP, where available.
- 1-minute OHLCV.
- 3-minute OHLCV.
- 1-hour OHLCV.
- VWAP.
- Volume.
- Confirmed swing highs and lows.
- Exchange session calendar.

## 4.2 Option data

- Instrument token and symbol.
- Expiry.
- Strike.
- CE/PE type.
- LTP.
- Bid/ask.
- Volume.
- Open interest.
- IV, where available.
- Delta and other Greeks, where available.
- Lot size.
- Quote and Greeks timestamps.

All timestamps must be timezone-aware and normalized to IST.

Incomplete candles must not be used as closed-candle confirmation.

---

# 5. Fixed Dual-Side Morning Monitoring

## FR-001 — Morning strike selection

Using the actual SENSEX opening spot:

**CE monitoring contract**
- Identify ATM strike.
- Select the immediately higher listed strike.

**PE monitoring contract**
- Identify ATM strike.
- Select the immediately lower listed strike.

Use the exchange instrument master to determine the valid strike interval.

## FR-002 — Fixed monitoring watchlist

The engine will monitor exactly:

- One Adjacent OTM CE.
- One Adjacent OTM PE.

After successful morning selection:

- Both contracts remain fixed throughout the session.
- No automatic strike addition.
- No automatic strike replacement.
- Both contracts are monitored continuously.
- Direction changes are evaluated using the opposite-side monitoring contract.
- Invalid contracts are marked `INELIGIBLE`.
- No silent replacement is allowed.

If neither side produces a valid setup, the engine must WAIT.

## FR-003 — Monitoring and execution separation

Monitoring contracts and execution contracts have different responsibilities.

| Attribute | Monitoring | Execution |
|---|---|---|
| Selection | Morning | After valid signal |
| Quantity | One CE + one PE | One selected directional contract |
| Purpose | Primary signal | Actual entry |
| Strike | Fixed Adjacent OTM | Affordability and technical eligibility |
| Replacement | Prohibited | Controlled candidate selection |
| Confirmation | Primary pattern | Independent pattern required |

Selecting an execution strike does not modify the morning monitoring watchlist.

---

# 6. DTE and Expiry Eligibility

## FR-004 — Minimum DTE

All monitoring and execution contracts must satisfy:

`DTE >= 2`

- Expiry-day contracts are prohibited.
- DTE must use the actual exchange expiry calendar.
- Holiday and expiry changes must be respected.
- Calendar-day subtraction alone is insufficient.
- No fallback to expiry-day contracts is allowed.
- If no eligible contract is available, the engine must not trade.

The nearest eligible expiry should be used consistently for both monitoring contracts.

Execution contracts must satisfy the same expiry policy.

---

# 7. Premium Pullback-Rejection Detection

## FR-005 — Required premium pattern

The primary pattern is:

1. Initial premium impulse.
2. Pullback.
3. Identification of previous premium support.
4. Support test or attempted breakdown.
5. Failure to sustain breakdown.
6. Support reclaim.
7. Recovery candle closes above reclaim level.
8. Next eligible 1-minute candle breaks the recovery candle high.

Only then can the monitoring setup become a valid signal candidate.

## 7.1 Pattern distinction

The engine must distinguish:

- Ordinary pullback.
- Support test.
- Failed breakdown.
- Support reclaim.
- Confirmed recovery.
- Sharp V-shaped recovery.

A support test without a genuine breakdown attempt must not be labelled a failed breakdown.

A brief wick below support can be part of a failed breakdown, but subsequent recovery must be validated.

## FR-022 — Failed breakdown vs V-shaped recovery classification

V2.1 introduces separate pattern classifications.

| Pattern | Classification | Action |
|---|---|---|
| Pullback + failed breakdown + reclaim | Standard setup | Continue confirmation |
| Sharp breakdown + V-shaped recovery | Recovery setup | Additional validation |
| Weak recovery without support reclaim | Invalid setup | WAIT |
| Recovery without subsequent breakout | Incomplete setup | WAIT |

### V-shaped recovery requirements

A sharp recovery is not automatically an entry signal.

It must demonstrate:

- Identifiable support/reclaim level.
- Confirmed recovery candle close above the level.
- Adequate candle-body strength.
- Underlying directional confirmation.
- Next-candle high breakout.
- Acceptable execution risk.

The engine must not reject every V-shaped recovery, but must not automatically accept every sharp rebound.

## 7.2 Pattern timeout

All patterns must have configurable validity windows.

An incomplete or expired setup must be invalidated.

Thresholds for impulse, pullback, breakdown buffer, recovery strength and timeout must be configurable and calibrated through historical replay.

---

# 8. Underlying Market Confirmation

## FR-006 — Mandatory underlying confirmation

Option premium alone cannot authorize entry.

For CE:
- Bullish SENSEX structure.
- Higher-high/higher-low confirmation.
- VWAP support or reclaim.
- No conflicting bearish structural invalidation.

For PE:
- Bearish SENSEX structure.
- Lower-high/lower-low confirmation.
- Price below or rejecting VWAP.
- No conflicting bullish structural invalidation.

The confirmation must use closed candles.

## FR-021 — Timestamp-Synchronized Underlying Confirmation

This is a mandatory V2.1 requirement.

The underlying and option premium must be evaluated using timestamp-aligned data.

The engine must not combine:

- An old underlying bearish signal with a new PE premium signal.
- An old bullish signal with a new CE premium signal.
- An incomplete underlying candle with a completed premium pattern.

### PE entry confirmation

At the actual PE entry trigger:

1. SENSEX bearish structure must remain valid.
2. VWAP and trend conditions must remain supportive.
3. PE monitoring setup must be valid.
4. Execution PE confirmation must be valid.
5. All required data must be fresh.

### CE entry confirmation

The same logic applies in the bullish direction.

If underlying confirmation becomes invalid before execution, reject or invalidate the setup.

## 8.1 Futures and spot handling

SENSEX spot is the primary underlying reference.

SENSEX futures may be used as a supplementary confirmation source.

The implementation must:

- Use timestamp-aligned data.
- Avoid comparing unrelated or stale candles.
- Account for the basis between futures and spot.
- Define behaviour when futures data is unavailable.
- Avoid creating contradictory directional signals from different reference prices.

The exact priority and fallback policy must be confirmed during P0 architecture review.

## 8.2 Swing structure

Initial proposed configuration:

- Pivot left: 2 candles.
- Pivot right: 2 candles.
- Closed candles only.
- No look-ahead bias.

Swing proximity must use configurable ATR-based calculations.

## 8.3 Directional intent lock

Once a valid directional intent is selected:

- Opposite premium spikes cannot automatically switch the intent.
- Existing setup must first be invalidated.
- Fresh underlying classification must occur.
- New opposite-side setup must complete independently.

---

# 9. Relative Premium Strength Monitoring

## FR-023 — Relative CE/PE Premium Strength Monitor

V2.1 adds a supporting component:

`relative_premium_strength_monitor`

The component compares both fixed monitoring contracts.

### Metrics

- CE premium relative to VWAP.
- PE premium relative to VWAP.
- CE premium relative to 9 EMA and 26 EMA.
- PE premium relative to 9 EMA and 26 EMA.
- Premium percentage changes over configurable windows.
- Relative volume, where reliable.
- Relative premium recovery and weakness.

### Purpose

The component provides additional context to the directional classifier.

Example:

- SENSEX bearish.
- CE premium weak.
- PE premium recovering.
- PE above VWAP and relevant EMAs.

This creates a more consistent bearish continuation environment.

### Important restriction

Relative premium strength is a supporting filter, not an independent entry trigger.

A valid PE setup must not be rejected solely because CE is not weak.

A valid CE setup must not be rejected solely because PE is not weak.

The primary requirements remain:

- Underlying directional confirmation.
- Valid premium pattern.
- Independent execution confirmation.
- Risk validation.

---

# 10. Premium Recovery Strength Validation

## FR-024 — Recovery Quality Validation

V2.1 introduces a recovery-quality assessment.

A recovery candle must be evaluated for:

1. Close above the identified support/reclaim level.
2. Adequate candle-body strength relative to total range.
3. Acceptable volume confirmation, where available.
4. Acceptable distance from the reclaim level.
5. Subsequent break of recovery candle high.
6. Fresh underlying directional confirmation.

### Recovery strength measurements

Possible configurable measurements:

- Candle body / total candle range.
- Close location within candle range.
- Relative volume.
- Distance from reclaim level.
- Premium movement relative to recent ATR.

These are candidate measurements for historical calibration.

No single indicator should independently authorize entry.

VWAP and EMA conditions provide supporting context; they do not replace the complete price-action sequence.

---

# 11. Affordable Execution Strike Selection

## FR-007 — Execution strike selection

After a valid monitoring signal, identify an affordable execution contract on the same directional side.

For bullish signals, search CE contracts.

For bearish signals, search PE contracts.

Reuse existing selector infrastructure where appropriate:

- Contract discovery.
- Instrument mapping.
- Expiry validation.
- Liquidity filtering.
- Delta retrieval.
- Lot-size retrieval.
- Contract validation.

Do not modify the global existing selector policy without explicit approval.

## 11.1 Delta universe

Initial absolute delta eligibility:

`0.25 <= |Delta| <= 0.60`

| Delta range | Classification |
|---|---|
| 0.45–0.60 | High sensitivity |
| 0.35–0.45 | Balanced |
| 0.25–0.35 | Low-cost candidate |

These are candidate classifications, not entry signals.

A lower-delta option is not automatically cheaper or better.

## 11.2 Affordability checks

Evaluate:

- Premium outlay.
- Lot size.
- Stop-loss distance.
- Planned rupee risk.
- Minimum reward-to-risk.
- Spread.
- Liquidity.
- Quote freshness.
- Delta eligibility.

The cheapest contract must not automatically be selected.

## 11.3 Execution strike ranking

Recommended ranking:

1. Contract validity and DTE.
2. Data freshness.
3. Liquidity and spread.
4. Delta suitability.
5. Affordability.
6. Stop-loss risk.
7. Reward-to-risk.
8. Premium pattern quality.

Ranking must be deterministic and auditable.

---

# 12. Independent Execution Confirmation

## FR-008 — Execution contract confirmation

A valid monitoring signal does not authorize immediate execution.

The selected affordable execution contract must independently demonstrate:

1. Initial premium impulse.
2. Pullback.
3. Support test.
4. Failed breakdown.
5. Support reclaim.
6. Recovery candle close.
7. Next 1-minute candle breaks recovery high.

Additionally:

- Underlying confirmation must remain valid.
- Execution quote must be fresh.
- Liquidity and spread must pass.
- Risk and RR must pass.

If execution confirmation fails:

- Expire or invalidate the candidate.
- Do not force entry.
- Do not change the fixed monitoring watchlist.

---

# 13. Late-Entry and Chase Prevention

## FR-025 — Execution Timing Protection

V2.1 introduces a dedicated late-entry protection layer.

A valid monitoring signal must not result in an entry after the opportunity has already moved too far.

The engine must validate:

1. Maximum execution-pattern duration.
2. Maximum permissible distance from the recovery trigger.
3. Setup expiry.
4. Remaining reward-to-risk.
5. Current underlying directional validity.
6. Current execution premium and spread.

### Rejection conditions

Reject the entry if:

- Execution premium has already expanded beyond the configured limit.
- Entry is excessively extended from the recovery trigger.
- Minimum RR is no longer available.
- Underlying confirmation has expired.
- Execution setup has timed out.
- Quotes are stale or spread is unacceptable.

Proposed rejection code:

`REJECT_LATE_ENTRY`

The engine must prefer NO TRADE over chasing an expired opportunity.

---

# 14. Risk Management

## FR-009 — Planned risk

Initial planned risk:

`₹300 per trade`

This is independently configurable.

## FR-010 — Position sizing

For a long option:

`Risk per unit = Entry premium - Stop-loss premium`

`One-lot risk = Risk per unit × Actual lot size`

Quantity must be rounded down to a valid lot multiple.

If one lot exceeds planned risk, reject the trade.

Do not artificially tighten stop-loss distance to make a trade affordable.

## FR-011 — Reward-to-risk

Minimum:

`1:2`

Reject trades that fail the configured minimum after calculating proposed stop and target.

## FR-012 — Daily trade limits

- Maximum one entry per trading day.
- No averaging.
- No simultaneous long CE and PE positions.
- No automatic re-entry after stop-loss.
- No forced trading.
- No entry with stale or incomplete data.

Daily loss controls must remain consistent with approved existing risk policy.

## FR-013 — Premium capital limit

Premium outlay is separate from planned loss.

The maximum premium outlay remains an owner decision.

Do not infer the premium capital limit from the ₹300 planned risk.

---

# 15. Engine Architecture

## 15.1 Logical components

1. `sensex_market_data_adapter`
2. `sensex_market_structure_analyzer`
3. `swing_level_detector`
4. `fixed_otm_selector`
5. `dual_side_premium_monitor`
6. `pullback_rejection_detector`
7. `recovery_pattern_classifier`
8. `relative_premium_strength_monitor`
9. `underlying_confirmation`
10. `execution_strike_selector`
11. `execution_premium_validator`
12. `late_entry_validator`
13. `risk_validator`
14. `signal_manager`
15. `audit_manager`

These are logical responsibilities. Actual package and class structure must follow the existing repository architecture.

## 15.2 Data flow

Existing Market Data Gateway  
→ SENSEX Spot/Futures Analyzer  
→ Morning Fixed OTM CE/PE Selector  
→ Dual-Side Premium Monitoring  
→ Relative Premium Strength Context  
→ Pullback-Rejection Detection  
→ Recovery Pattern Classification  
→ Timestamp-Synchronized Underlying Confirmation  
→ Affordable Execution Strike Selection  
→ Independent Execution Pattern Confirmation  
→ Late-Entry Validation  
→ Risk and RR Validation  
→ Paper/Shadow Signal  
→ Audit and Reporting

---

# 16. Engine Lifecycle

Proposed states:

1. `INITIALIZING`
2. `WAITING_FOR_MARKET`
3. `DATA_READY`
4. `MORNING_STRIKE_SELECTION`
5. `FIXED_WATCHLIST_READY`
6. `MONITORING_CE_PE`
7. `CE_SETUP_DETECTED`
8. `PE_SETUP_DETECTED`
9. `RECOVERY_PATTERN_CLASSIFICATION`
10. `UNDERLYING_CONFIRMATION`
11. `DIRECTIONAL_INTENT_LOCKED`
12. `EXECUTION_CANDIDATE_SELECTION`
13. `EXECUTION_PATTERN_MONITORING`
14. `EXECUTION_CONFIRMATION_READY`
15. `LATE_ENTRY_VALIDATION`
16. `RISK_VALIDATION`
17. `SIGNAL_READY`
18. `PAPER_POSITION_OPEN`
19. `POSITION_CLOSED`
20. `SETUP_INVALIDATED`
21. `NO_TRADE`
22. `ERROR`

Invalid transitions must be rejected.

Morning monitoring contracts must remain immutable after successful selection.

---

# 17. Configuration Proposal

Logical configuration proposal:

```yaml
engine:
  name: sensex_smart_premium
  enabled: false
  instrument: SENSEX
  mode: paper
  live_execution: false

market:
  timezone: Asia/Kolkata
  primary_timeframe: 1h
  confirmation_timeframe: 3m
  execution_timeframe: 1m

strategy:
  strategy_id: PULLBACK_REJECTION_CONTINUATION
  continuation_only: true
  reversal_trading_enabled: false

monitoring:
  selection_method: opening_spot_adjacent_otm
  fixed_for_session: true
  max_ce_monitoring_contracts: 1
  max_pe_monitoring_contracts: 1
  allow_replacement: false
  allow_new_monitoring_strikes: false

expiry:
  min_dte: 2
  allow_expiry_day: false

strike_selection:
  delta_min: 0.25
  delta_max: 0.60
  execution_selection: affordability_and_quality
  reuse_existing_selector: true

premium_pattern:
  require_initial_impulse: true
  require_pullback: true
  require_support_test: true
  require_failed_breakdown: true
  require_support_reclaim: true
  require_recovery_candle: true
  require_next_candle_high_break: true
  execution_contract_confirmation: true
  classify_v_shaped_recovery: true

confirmation:
  require_underlying_alignment: true
  require_timestamp_synchronization: true
  use_futures_confirmation: true
  use_relative_premium_strength: true

recovery_quality:
  require_reclaim_close: true
  use_candle_body_strength: true
  use_relative_volume: true
  use_atr_extension_check: true

late_entry:
  enabled: true
  max_pattern_duration: configurable
  max_entry_extension: configurable
  minimum_remaining_rr: 2.0

risk:
  planned_risk_rupees: 300
  minimum_reward_risk: 2.0
  maximum_trades_per_day: 1
  averaging_allowed: false
  reentry_after_stoploss: false
  premium_outlay_limit: null

execution:
  mode: paper
  order_placement_enabled: false
```

All thresholds remain configurable and require calibration.

Exact configuration names must be aligned with repository conventions.

---

# 18. Data Quality and Failure Handling

## FR-014 — Data freshness

Reject signals when:

- Underlying quotes are stale.
- Option quotes are stale.
- Required Greeks are stale.
- Candle timestamps are inconsistent.
- OHLCV is incomplete.
- Contract mapping is invalid.

## FR-015 — Liquidity

Reject execution contracts when:

- Bid/ask is unavailable.
- Spread exceeds configured limits.
- Liquidity is insufficient.
- Quotes are inconsistent.

## FR-016 — Fail-closed behaviour

Examples:

- Missing option chain → no new candidate.
- Missing required delta → reject candidate.
- Invalid lot size → reject candidate.
- Market-data disconnect → suspend entries.
- Conflicting underlying signals → WAIT.
- Risk calculation failure → reject entry.
- Monitoring contract invalidation → mark ineligible.
- No affordable execution contract → WAIT.
- Late execution → reject.

No technical failure should silently result in trade approval.

---

# 19. Signal Output and Audit

Every signal must include:

- Engine name.
- Trading date.
- Strategy ID.
- Direction.
- Monitoring contract identity.
- Execution contract identity.
- Strike and expiry.
- DTE.
- Delta and premium.
- Underlying spot and futures values, where available.
- VWAP and EMA readings.
- Swing levels.
- Relative premium strength measurements.
- Recovery classification.
- Monitoring pattern timestamps.
- Execution pattern timestamps.
- Entry, stop and target.
- Lot size and quantity.
- Planned risk.
- Expected RR.
- Late-entry validation result.
- Data freshness status.
- Acceptance/rejection reason.

## Proposed reason codes

- `WAIT_MARKET_DATA`
- `WAIT_TREND_UNCONFIRMED`
- `WAIT_PREMIUM_IMPULSE`
- `WAIT_PULLBACK`
- `WAIT_SUPPORT_TEST`
- `WAIT_BREAKDOWN_FAILURE`
- `WAIT_SUPPORT_RECLAIM`
- `WAIT_RECOVERY_CONFIRMATION`
- `WAIT_EXECUTION_CONFIRMATION`
- `WAIT_DIRECTIONAL_CONFLICT`
- `REJECT_DTE_BELOW_MINIMUM`
- `REJECT_INVALID_CONTRACT`
- `REJECT_DELTA_OUT_OF_RANGE`
- `REJECT_ILLIQUID_OPTION`
- `REJECT_SPREAD_TOO_WIDE`
- `REJECT_STALE_DATA`
- `REJECT_PREMIUM_OUTLAY_LIMIT`
- `REJECT_RISK_EXCEEDED`
- `REJECT_INSUFFICIENT_RR`
- `REJECT_DAILY_TRADE_LIMIT`
- `REJECT_SETUP_TIMEOUT`
- `REJECT_LATE_ENTRY`
- `REJECT_UNDERLYING_CONFIRMATION_EXPIRED`
- `NO_AFFORDABLE_EXECUTION_CONTRACT`

---

# 20. Non-Functional Requirements

1. No look-ahead bias.
2. Closed-candle confirmation.
3. Timestamp-synchronized underlying and option data.
4. Deterministic signal generation.
5. Independent configuration.
6. Independent state and audit logs.
7. Historical replay support.
8. Paper/shadow mode.
9. Duplicate-signal prevention.
10. Exchange-calendar awareness.
11. No uncontrolled API polling.
12. Respect shared market-data limits.
13. No regression in existing engines.
14. Live execution disabled by default.

---

# 21. Historical Replay and Testing

## 21.1 Fixed monitoring tests

- Correct Adjacent OTM CE.
- Correct Adjacent OTM PE.
- Correct opening spot.
- Correct strike interval.
- Correct DTE.
- Watchlist remains fixed.
- No replacement.
- Invalid monitoring contract fails closed.

## 21.2 Strategy tests

- Bullish continuation with valid CE setup.
- Bearish continuation with valid PE setup.
- Normal pullback without failed breakdown.
- False breakdown without recovery.
- Reclaim without recovery close.
- Recovery without next-candle breakout.
- Conflicting underlying direction.
- Opposite-side premium spike does not switch intent.
- Pattern timeout and invalidation.

## 21.3 V2.1 enhancement tests

- Timestamp-aligned bullish confirmation.
- Timestamp-aligned bearish confirmation.
- Stale underlying signal rejected.
- Underlying and option timestamps mismatch.
- Genuine failed breakdown.
- V-shaped recovery without support reclaim.
- V-shaped recovery with valid reclaim.
- Weak recovery rejected.
- Recovery with insufficient candle-body strength.
- Relative CE/PE strength context.
- Relative strength disagreement with underlying.
- Late entry after premium expansion.
- Entry extension exceeds configured limit.
- Remaining RR falls below 2:1.
- Recovery breakout with invalidated underlying.
- Valid monitoring signal but failed execution confirmation.

## 21.4 December 10 historical case

Create a replay case based on the observed session:

- Monitoring CE: SENSEX 17 DEC 84700 CE.
- Monitoring PE: SENSEX 17 DEC 84500 PE.
- Underlying reference: SENSEX December futures.
- Observed underlying bias: Bearish.
- CE behaviour: Weak premium structure.
- PE behaviour: Strong recovery.
- PE recovery area: Approximately ₹600–610.
- PE later recovery: Above VWAP and both displayed EMAs.
- Research classification: Bearish continuation / PE recovery candidate.
- Actual entry: Not established from screenshots alone.

This case is for validation, not proof of profitability.

Replay must use timestamp-aligned source data and must not assume that the visible chart sequence was a confirmed trade.

## 21.5 Regression tests

- Existing Options Momentum engine unaffected.
- Existing Equity Intraday engine unaffected.
- Existing LIQ_VWAP engine unaffected.
- Shared broker adapter unaffected.
- Global DTE configuration unchanged.
- Shared risk controls unchanged without approval.
- Shadow Observer P1 remains isolated and read-only.

---

# 22. Implementation Phases

## P0 — Repository Architecture Gap Analysis

No code changes.

Deliver:

- Existing engine architecture review.
- Existing selector review.
- Market-data gateway review.
- DTE calculation review.
- Instrument master and lot-size review.
- Risk integration review.
- Futures and spot data availability review.
- Timestamp synchronization feasibility.
- API quota and polling impact.
- Protected-file baseline.
- Proposed integration architecture.

Mandatory deliverable:

`docs/SENSEX_ENGINE_ARCHITECTURE_GAP_ANALYSIS.md`

## P1 — Fixed Morning Monitoring

- Opening spot.
- Adjacent OTM CE.
- Adjacent OTM PE.
- DTE >= 2.
- Fixed watchlist.
- Offline tests.

## P2 — Market Structure and Confirmation

- 1H swing detection.
- 3-minute trend.
- VWAP confirmation.
- Timestamp synchronization.
- Directional intent lock.

## P3 — Premium Pattern Detection

- CE and PE monitoring.
- Pullback.
- Support test.
- Failed breakdown.
- Support reclaim.
- V-shaped recovery classification.
- Recovery strength validation.

## P4 — Affordable Execution Selection

- Existing selector reuse.
- Delta classification.
- Liquidity and spread.
- Affordability.
- Independent execution confirmation.
- Relative premium strength context.

## P5 — Entry Timing and Risk

- Late-entry prevention.
- Position sizing.
- ₹300 planned risk.
- Minimum 1:2 RR.
- Daily trade limit.
- Signal generation.

## P6 — Historical Replay and Paper/Shadow

- December 10 historical test case.
- Multiple market regimes.
- False-signal analysis.
- Data failure testing.
- Paper/shadow reports.

## P7 — Release Review

- Full regression.
- Protected-file verification.
- API/resource impact.
- Documentation.
- Independent technical review.
- Explicit owner approval.

Live execution remains disabled unless separately approved.

---

# 23. Project Protection and Governance

The engine must be an independent component within the existing `option-trailing-algo` repository.

Do not create a disconnected standalone script.

The final integration path must be decided during P0.

Protected areas:

- Options Momentum.
- Equity Intraday.
- LIQ_VWAP.
- Shared broker adapter.
- Global DTE configuration.
- Shared risk controls.
- Market-data infrastructure.
- Shadow Observer P1.

Suggested feature branch:

`feature/sensex-smart-premium-engine`

Before implementation:

- Verify Git baseline.
- Check working tree.
- Identify protected files.
- Use an isolated worktree where appropriate.
- Record all approved changes.
- No merge without independent review and owner approval.

---

# 24. Definition of Done

The engine is ready for paper/shadow validation when:

1. Correct morning CE/PE selection works.
2. Monitoring contracts remain fixed.
3. DTE >= 2 is enforced.
4. Expiry-day contracts are rejected.
5. Only the continuation strategy is active.
6. Both premium patterns are correctly detected.
7. Failed breakdown and V-shaped recovery are distinguished.
8. Underlying confirmation is timestamp-synchronized.
9. Relative premium strength is available as supporting context.
10. Recovery quality is validated.
11. Affordable execution selection works.
12. Execution contract independently confirms.
13. Late-entry protection works.
14. ₹300 risk and 1:2 RR are enforced.
15. Rejection reasons are auditable.
16. Historical replay tests pass.
17. Paper/shadow workflow is complete.
18. Existing engines pass regression.
19. Protected-file verification is complete.
20. Independent review is passed.
21. Owner approval is obtained.

Implementation completion does not authorize live trading.

---

# 25. Open Owner Decisions

The following decisions remain open:

| ID | Decision | Status |
|---|---|---|
| OD-01 | Exact morning selection time | Pending |
| OD-02 | Maximum premium outlay | Owner decision |
| OD-03 | Impulse threshold | Historical calibration |
| OD-04 | Pullback depth | Historical calibration |
| OD-05 | Breakdown buffer | Historical calibration |
| OD-06 | Maximum spread | Historical calibration |
| OD-07 | Pattern timeout | Historical calibration |
| OD-08 | Entry-session cutoff | Owner decision |
| OD-09 | Swing proximity ATR factor | Calibration |
| OD-10 | Data freshness limits | Repository review |
| OD-11 | Futures vs spot confirmation priority | P0 review |
| OD-12 | Recovery candle strength threshold | Calibration |
| OD-13 | Maximum execution extension | Calibration |
| OD-14 | Relative strength measurement window | Calibration |

No threshold should be silently hardcoded.

---

# 26. Final Architecture Summary

SENSEX Smart Premium V2.1 retains the original simplified strategy.

**Morning:**
- One fixed Adjacent OTM CE.
- One fixed Adjacent OTM PE.

**Monitoring:**
- Both contracts monitored throughout the session.
- One Pullback-Rejection Continuation strategy.
- Relative premium strength as supporting context.

**Confirmation:**
- Timestamp-synchronized underlying confirmation.
- Premium recovery classification.
- Recovery strength validation.

**Execution:**
- Affordable eligible contract.
- Independent premium confirmation.
- Late-entry prevention.
- Risk and RR validation.

**Output:**
- Paper/shadow signal.
- Complete audit trail.
- Explicit acceptance or rejection reason.

## Core principle

**The engine must not trade simply because an option premium is recovering. It must establish the underlying direction, validate the premium pattern, independently confirm the execution contract, and reject late or unaffordable entries.**

---

**END OF BUSINESS ANALYSIS SPECIFICATION — V2.1**
