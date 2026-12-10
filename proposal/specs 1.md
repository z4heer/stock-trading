# SENSEX SMART PREMIUM
## Modified Business Analysis (BA) Specification — V2.0

**Project:** option-trailing-algo  
**Engine Name:** `sensex_smart_premium`  
**Instrument Scope:** SENSEX Options Only  
**Specification Status:** Proposed V2.0 — Owner Review  
**Execution Mode:** Paper / Shadow  
**Live Trading:** Disabled  
**NIFTY Integration:** Deferred to a future version

---

# 1. Executive Summary

The objective is to build an independent SENSEX options intraday strategy engine that identifies premium pullback-rejection opportunities and enters only when both the underlying market and the selected execution option confirm the setup.

The earlier four-strategy architecture is simplified into one strategy:

**Pullback-Rejection Trend Continuation**

The engine will monitor only two fixed option contracts selected in the morning:

- One Adjacent OTM CE.
- One Adjacent OTM PE.

These two contracts act as the primary signal-monitoring instruments throughout the trading session.

When a valid signal occurs, the engine will identify an affordable execution contract on the same directional side. The execution contract must independently confirm the required premium pattern before entry.

The engine must not automatically select the cheapest option. It must select an affordable, liquid, technically valid contract that satisfies the risk and reward requirements.

## 1.1 Core design principle

**Monitor a small, fixed set of contracts. Trade only after independent confirmation on the affordable execution contract.**

This design aims to reduce unnecessary strike monitoring, simplify the strategy logic, and improve testability.

---

# 2. Business Objectives

1. Develop an independently testable SENSEX options engine.
2. Avoid expiry-day trading complexity.
3. Monitor only one fixed Adjacent OTM CE and one fixed Adjacent OTM PE.
4. Use one consistent premium pullback-rejection continuation strategy.
5. Select an affordable execution contract only after a valid signal.
6. Require independent confirmation from the execution contract.
7. Maintain strict rupee-based risk control.
8. Support historical replay, paper trading and shadow validation.
9. Avoid changes to existing trading engines and shared infrastructure unless separately approved.

## 2.1 Out of scope

The following are explicitly excluded from V1:

- NIFTY options.
- Expiry-day options.
- Four separate continuation/reversal strategy classifiers.
- Underlying trend-reversal trading.
- Multiple fixed monitoring strikes per side.
- Automatic replacement of morning monitoring contracts.
- Averaging or martingale logic.
- Automatic live order placement.
- Unapproved changes to existing engines.

---

# 3. Strategy Definition

## 3.1 Single Strategy

**Strategy ID:** `PULLBACK_REJECTION_CONTINUATION`

The engine looks for a directional continuation opportunity after an option premium experiences an initial impulse, pulls back, tests support, fails to sustain a breakdown, reclaims support and confirms recovery.

The same premium pattern applies to both CE and PE.

| Market condition | Monitoring contract | Position |
|---|---|---|
| Bullish trend continuation | Fixed Adjacent OTM CE | BUY CE |
| Bearish trend continuation | Fixed Adjacent OTM PE | BUY PE |
| Unclear or conflicting direction | Neither | WAIT |

Underlying market reversal setups are not part of V1.

A failed breakdown/rejection in the option premium is a premium-pattern event. It must not be confused with a reversal in the underlying SENSEX trend.

## 3.2 Bullish continuation conditions

For a CE trade:

- SENSEX shows bullish market structure.
- Higher highs and higher lows support the directional bias.
- Price holds above or reclaims VWAP.
- No confirmed bearish structural invalidation exists.
- Fixed Adjacent OTM CE displays the required premium pattern.
- Execution CE independently confirms the pattern.

## 3.3 Bearish continuation conditions

For a PE trade:

- SENSEX shows bearish market structure.
- Lower highs and lower lows support the directional bias.
- Price remains below or rejects VWAP.
- No confirmed bullish structural invalidation exists.
- Fixed Adjacent OTM PE displays the required premium pattern.
- Execution PE independently confirms the pattern.

A single candle or premium spike must not be sufficient to change the directional intent.

---

# 4. Market Data and Timeframes

| Timeframe | Purpose |
|---|---|
| 1 Hour | Major market structure and swing levels |
| 3 Minutes | Trend confirmation and market structure |
| 1 Minute | Premium setup and entry execution |

## 4.1 Required underlying data

- SENSEX spot LTP.
- 1-minute OHLCV.
- 3-minute OHLCV.
- 1-hour OHLCV.
- VWAP.
- Volume.
- Confirmed swing high and swing low.
- Exchange session and expiry calendar.

## 4.2 Required option data

- Instrument token and symbol.
- Expiry date.
- Strike price.
- CE/PE type.
- LTP.
- Bid and ask.
- Volume.
- Open interest.
- Implied volatility, where available.
- Delta and other Greeks, where available.
- Lot size.
- Quote and Greeks timestamps.

All timestamps must be timezone-aware and normalized to IST for trading decisions.

Incomplete candles must not be used as closed-candle confirmation.

---

# 5. Fixed Dual-Side Morning Monitoring

This is one of the most important architectural decisions in V2.0.

## 5.1 Morning selection

The engine will select two monitoring contracts using the actual SENSEX opening spot price.

**Contract 1: Adjacent OTM CE**

- Identify the ATM strike from the actual opening spot.
- Select the immediately higher listed strike.
- This becomes the fixed CE monitoring contract.

**Contract 2: Adjacent OTM PE**

- Identify the ATM strike from the actual opening spot.
- Select the immediately lower listed strike.
- This becomes the fixed PE monitoring contract.

The exchange instrument master must determine the valid strike interval and contract identity.

Both monitoring contracts must satisfy DTE and contract-validity checks.

## 5.2 Fixed monitoring rules

Once selected:

- The CE monitoring contract remains fixed for the entire session.
- The PE monitoring contract remains fixed for the entire session.
- The engine must not automatically add new monitoring strikes.
- The engine must not automatically replace a monitoring strike.
- Both contracts are monitored continuously during the permitted session.
- Directional changes are handled by evaluating the opposite-side monitoring contract.
- If a monitoring contract becomes invalid or unsuitable, mark it `INELIGIBLE`.
- Do not silently replace it.

If neither side produces a valid setup, the engine must WAIT.

## 5.3 Monitoring strike vs execution strike

These are two different roles and must remain separate in the implementation.

| Attribute | Monitoring contract | Execution contract |
|---|---|---|
| Selection time | Morning | After a valid monitoring signal |
| Quantity | One CE and one PE | One selected directional contract |
| Purpose | Identify the premium setup | Actual entry candidate |
| Strike | Fixed Adjacent OTM | Affordability and eligibility based |
| Replacement | Not allowed | Selected for the current opportunity |
| Independent confirmation | Generates primary signal | Mandatory before entry |

**Important:** Selecting a different execution strike does not mean expanding the morning monitoring watchlist.

---

# 6. DTE and Expiry Eligibility

## FR-001 — Minimum DTE

Only contracts with:

`DTE >= 2`

are eligible.

## FR-002 — Expiry-day exclusion

- Expiry-day contracts must never be selected.
- DTE must be calculated using the actual exchange expiry calendar and trading-session rules.
- Calendar-day subtraction alone is insufficient.
- If no eligible contract is available, the engine must not trade.
- No fallback to expiry-day contracts is allowed.

## FR-003 — Expiry consistency

The nearest valid expiry satisfying DTE >= 2 should be used for the morning monitoring contracts.

The execution contract must also satisfy the minimum DTE policy and valid-contract checks.

The expiry calendar must account for exchange-declared expiry changes and holidays.

---

# 7. Premium Pullback-Rejection Detection

## FR-004 — Required premium pattern

The monitoring contract must demonstrate the following sequence:

1. Initial premium impulse.
2. Pullback after the initial impulse.
3. Identification of a previous premium support level.
4. Premium tests or attempts to break below that support.
5. Breakdown fails to sustain.
6. Premium reclaims the identified support.
7. Recovery candle closes above the reclaim level.
8. Next eligible 1-minute candle breaks the recovery candle high.

Only then may the monitoring signal be considered valid.

## 7.1 Important pattern distinction

A normal support test without a genuine breakdown attempt must not automatically be labelled a failed breakdown.

The pattern detector must distinguish:

- Ordinary pullback.
- Support test.
- Failed breakdown.
- Support reclaim.
- Confirmed recovery.

A brief wick below support may be part of a failed breakdown, but the engine must validate the subsequent recovery and close.

## 7.2 Premium setup timeout

Every setup must have a configurable validity window.

If the pattern takes too long, becomes invalid or fails to complete the confirmation sequence, the setup must expire.

Do not carry an old premium setup indefinitely.

Thresholds for impulse size, pullback depth, failure buffer and timeout must be configurable and calibrated using historical replay.

---

# 8. Underlying SENSEX Confirmation

## FR-005 — Mandatory underlying confirmation

A premium setup alone cannot authorize an entry.

For CE:

- Bullish SENSEX structure must be present.
- VWAP condition must support bullish continuation.
- No conflicting bearish structure may invalidate the setup.

For PE:

- Bearish SENSEX structure must be present.
- VWAP condition must support bearish continuation.
- No conflicting bullish structure may invalidate the setup.

The underlying confirmation must be evaluated using closed candles.

## 8.1 Swing structure

The engine should identify confirmed 1-hour swing highs and lows.

Initial proposed pivot parameters:

- Pivot left: 2 candles.
- Pivot right: 2 candles.
- Use closed candles only.
- No look-ahead bias.

Swing proximity must use a configurable ATR-based calculation rather than a hardcoded fixed number of points.

These parameters are initial research defaults and must be calibrated.

## 8.2 Directional intent lock

Once a valid directional intent is selected:

- A sudden opposite-side premium spike must not automatically change the intent.
- The current setup must first be invalidated.
- A fresh underlying classification must occur.
- A new opposite-side setup must independently complete its required sequence.

This prevents uncontrolled switching between CE and PE signals.

---

# 9. Affordable Execution Strike Selection

This is the second major component of the simplified architecture.

## FR-006 — Execution strike selection

After the monitoring contract generates a valid signal, the engine must search for an affordable execution contract in the same direction.

For a bullish signal, search eligible CE contracts.

For a bearish signal, search eligible PE contracts.

The engine may reuse existing option-selector infrastructure for:

- Contract discovery.
- ATM calculation.
- Instrument mapping.
- Expiry validation.
- Liquidity filtering.
- Delta retrieval.
- Lot-size retrieval.
- Contract validation.

The global existing selector configuration must not be modified as part of this feature without explicit approval.

## 9.1 Delta universe

Initial proposed absolute delta eligibility:

`0.25 <= |Delta| <= 0.60`

Proposed classifications:

| Absolute delta | Classification |
|---|---|
| 0.45–0.60 | High sensitivity |
| 0.35–0.45 | Balanced |
| 0.25–0.35 | Low-cost candidate |

These are candidate classifications, not automatic buy signals.

The engine must not assume that a lower-delta option is always cheaper or more suitable.

Actual premium, spread, liquidity, IV, spot distance and risk must also be evaluated.

## 9.2 Affordability checks

The engine must evaluate:

1. Premium outlay.
2. Actual contract lot size.
3. Stop-loss distance.
4. Planned rupee risk.
5. Minimum reward-to-risk.
6. Bid-ask spread.
7. Liquidity.
8. Data freshness.
9. Delta eligibility.

The cheapest contract must not automatically win.

The final candidate should be the most suitable contract among those satisfying all eligibility conditions.

## 9.3 Execution strike ranking

Recommended ranking order:

1. Contract validity and DTE.
2. Data freshness.
3. Liquidity and spread.
4. Delta suitability.
5. Affordability.
6. Stop-loss risk.
7. Reward-to-risk.
8. Premium pattern quality.

The ranking must be deterministic and auditable.

---

# 10. Independent Execution Confirmation — Mandatory

## FR-007 — Option A confirmation policy

A valid monitoring signal does not authorize immediate execution.

The selected affordable execution contract must independently demonstrate its own premium setup.

Required sequence:

1. Execution contract selected.
2. Execution contract premium impulse identified.
3. Pullback detected.
4. Support test and failed breakdown detected.
5. Support reclaimed.
6. Recovery candle closes.
7. Next eligible 1-minute candle breaks the recovery candle high.
8. Underlying SENSEX confirmation remains valid.
9. Risk validation passes.

Only then may the engine generate a valid paper-entry signal.

If the execution contract fails to confirm within the configured validity window:

- Expire the execution candidate.
- Do not enter.
- Do not force an alternative entry.
- Return to the appropriate monitoring state.

A new candidate may be evaluated only under the controlled execution-selection process. It must not alter the fixed morning monitoring contracts.

---

# 11. Risk Management

## FR-008 — Planned risk

Initial planned risk:

`₹300 per trade`

This must be independently configurable for the new engine.

## FR-009 — Position sizing

For a long option:

`Risk per unit = Entry premium - Stop-loss premium`

`One-lot risk = Risk per unit × Actual lot size`

Quantity must be rounded down to a valid lot multiple.

If one lot exceeds the planned risk, reject the trade.

Do not reduce the stop-loss distance artificially just to make a trade affordable.

## FR-010 — Reward-to-risk

Minimum reward-to-risk:

`1:2`

The engine must reject trades that do not provide the configured minimum reward-to-risk after considering the proposed stop and target.

## FR-011 — Trade limits

Initial rules:

- Maximum one entry per trading day.
- No averaging.
- No simultaneous long CE and PE positions.
- No automatic re-entry after a stop-loss.
- No forced trading.
- No trade when data is stale or incomplete.

Daily loss controls must remain configurable and must be consistent with the existing approved risk-management policy.

## FR-012 — Premium capital limit

Maximum total premium outlay is a separate parameter from planned loss.

It must be configurable.

**OPEN OWNER DECISION:** The exact premium outlay cap has not yet been finalized.

Until finalized, the engine must not invent a default capital limit or treat the ₹300 risk budget as the premium outlay limit.

---

# 12. Engine Architecture

## 12.1 Proposed logical components

1. `sensex_market_data_adapter`
2. `sensex_market_structure_analyzer`
3. `swing_level_detector`
4. `fixed_otm_selector`
5. `dual_side_premium_monitor`
6. `pullback_rejection_detector`
7. `underlying_confirmation`
8. `execution_strike_selector`
9. `execution_premium_validator`
10. `risk_validator`
11. `signal_manager`
12. `audit_manager`

These are logical responsibilities. The final package and class structure must be determined after repository architecture review.

## 12.2 High-level data flow

Existing Market Data Gateway  
→ SENSEX Spot Analyzer  
→ Morning Fixed OTM CE/PE Selector  
→ Dual-Side Premium Monitoring  
→ Pullback-Rejection Detection  
→ Underlying Trend Confirmation  
→ Directional Intent Validation  
→ Affordable Execution Strike Selection  
→ Independent Execution Premium Confirmation  
→ Risk and RR Validation  
→ Paper/Shadow Signal  
→ Audit and Reporting

## 12.3 Reuse existing infrastructure

Reuse where appropriate:

- Existing market data gateway.
- Existing instrument master.
- Existing option contract discovery.
- Existing lot-size information.
- Existing selector and liquidity filters.
- Existing time/session utilities.
- Existing risk interfaces where safe and compatible.

Do not introduce a new broker connection or duplicate uncontrolled market-data polling.

Do not modify the existing global DTE policy.

---

# 13. Engine Lifecycle

Proposed state machine:

1. `INITIALIZING`
2. `WAITING_FOR_MARKET`
3. `DATA_READY`
4. `MORNING_STRIKE_SELECTION`
5. `FIXED_WATCHLIST_READY`
6. `MONITORING_CE_PE`
7. `CE_SETUP_DETECTED`
8. `PE_SETUP_DETECTED`
9. `UNDERLYING_CONFIRMATION`
10. `DIRECTIONAL_INTENT_LOCKED`
11. `EXECUTION_CANDIDATE_SELECTION`
12. `EXECUTION_PATTERN_MONITORING`
13. `EXECUTION_CONFIRMATION_READY`
14. `RISK_VALIDATION`
15. `SIGNAL_READY`
16. `PAPER_POSITION_OPEN`
17. `POSITION_CLOSED`
18. `SETUP_INVALIDATED`
19. `NO_TRADE`
20. `ERROR`

The implementation must prevent invalid state transitions.

The morning watchlist must remain immutable after successful selection.

---

# 14. Configuration Proposal

The following is a logical configuration proposal. Exact key names must be aligned with the repository's existing configuration conventions.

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
  monitor_ce: true
  monitor_pe: true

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
  selection_method: nearest_eligible_expiry

strike_selection:
  delta_min: 0.25
  delta_max: 0.60
  monitor_selection: adjacent_otm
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

The `premium_outlay_limit: null` is intentional until the owner approves the capital cap.

All market-pattern thresholds must be configurable and calibrated, not hardcoded.

---

# 15. Data Quality and Failure Handling

## FR-013 — Data freshness

Reject signals when:

- Underlying quotes are stale.
- Option quotes are stale.
- Greeks are stale where required.
- Candle timestamps are inconsistent.
- Required OHLCV is incomplete.
- Contract mapping is invalid.

## FR-014 — Liquidity

Reject execution contracts when:

- Bid or ask is unavailable.
- Spread exceeds the configured maximum.
- Volume/liquidity is insufficient.
- Quotes are inconsistent or stale.

## FR-015 — Failure behaviour

The engine must fail closed.

Examples:

- Missing option chain → no new candidate.
- Missing delta when required → reject candidate.
- Invalid lot size → reject candidate.
- Market data disconnect → suspend new entries.
- Conflicting underlying signals → WAIT.
- Risk calculation failure → reject entry.
- Monitoring contract invalidation → mark ineligible; no replacement.
- No affordable execution candidate → WAIT.

No failure should silently convert into a trade approval.

---

# 16. Signal Output and Audit Requirements

Every signal must contain:

- Engine name.
- Trading date.
- Strategy ID.
- Direction.
- Monitoring contract symbol and token.
- Execution contract symbol and token.
- Monitoring strike and expiry.
- Execution strike and expiry.
- DTE.
- Delta and premium.
- Underlying SENSEX price.
- VWAP.
- Relevant swing levels.
- Monitoring pattern timestamps.
- Execution pattern timestamps.
- Entry price.
- Stop-loss.
- Target.
- Lot size.
- Quantity.
- Planned risk.
- Expected reward-to-risk.
- Data freshness status.
- Signal mode.
- Acceptance or rejection reason codes.

Every rejected opportunity must also be auditable.

## Proposed reason codes

- `WAIT_MARKET_DATA`
- `WAIT_TREND_UNCONFIRMED`
- `WAIT_PREMIUM_IMPULSE`
- `WAIT_PULLBACK`
- `WAIT_SUPPORT_TEST`
- `WAIT_BREAKDOWN_FAILURE`
- `WAIT_SUPPORT_RECLAIM`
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
- `NO_AFFORDABLE_EXECUTION_CONTRACT`

---

# 17. Non-Functional Requirements

1. No look-ahead bias.
2. Closed-candle confirmation.
3. Deterministic signal generation.
4. Independent engine configuration.
5. Independent engine state and audit logs.
6. Historical replay support.
7. Paper/shadow mode support.
8. Safe restart and recovery.
9. Duplicate-signal prevention.
10. Exchange-calendar awareness.
11. No uncontrolled API polling.
12. Respect shared OpenAlgo/Fyers rate limits.
13. No regression in existing engines.
14. No live execution capability enabled by default.

---

# 18. Testing and Validation Plan

## 18.1 Monitoring selection tests

- Correct Adjacent OTM CE selection.
- Correct Adjacent OTM PE selection.
- Correct actual opening spot usage.
- Correct strike interval from instrument master.
- Correct DTE eligibility.
- Fixed watchlist remains unchanged throughout the session.
- No automatic replacement.
- Invalid monitoring contract fails closed.

## 18.2 Strategy tests

- Bullish continuation with valid CE premium pattern.
- Bearish continuation with valid PE premium pattern.
- Normal pullback without failed breakdown.
- False breakdown without recovery.
- Reclaim without recovery candle close.
- Recovery without next-candle high break.
- Premium signal with conflicting underlying direction.
- Underlying confirmation with no premium signal.
- Opposite-side premium spike does not automatically switch intent.
- Setup timeout and invalidation.

## 18.3 Execution selection tests

- Affordable execution contract selected.
- Cheapest but illiquid contract rejected.
- Delta outside configured range rejected.
- DTE below 2 rejected.
- Wide spread rejected.
- Stale quote rejected.
- Incorrect lot size rejected.
- One-lot risk exceeds ₹300.
- Premium outlay exceeds approved capital cap.
- No suitable candidate results in WAIT.

## 18.4 Independent confirmation tests

- Monitoring signal valid, execution signal valid → proceed to risk validation.
- Monitoring signal valid, execution signal invalid → no entry.
- Execution signal valid, underlying invalid → no entry.
- Execution candidate times out → no entry.
- Execution contract becomes illiquid → no entry.
- Monitoring contract remains fixed after execution candidate selection.

## 18.5 Risk tests

- Correct one-lot risk calculation.
- Correct lot-multiple quantity.
- Minimum 1:2 RR enforcement.
- Maximum one trade per day.
- No averaging.
- No re-entry after stop-loss.
- No simultaneous CE and PE positions.

## 18.6 Regression and isolation tests

- Existing Options Momentum engine unaffected.
- Existing Equity Intraday engine unaffected.
- Existing LIQ_VWAP engine unaffected.
- Existing broker adapter unaffected.
- Shared risk controls unaffected unless separately approved.
- Existing Shadow Observer P1 remains isolated and read-only.
- No unexpected API or resource impact.

All strategy tests must run using historical fixtures, mocked providers or offline replay before any live market-data integration is considered.

---

# 19. Implementation Phases

## P0 — Repository Architecture Gap Analysis

No code changes.

Deliver:

- Existing engine architecture review.
- Existing selector logic review.
- Existing market data gateway review.
- DTE calculation review.
- Instrument master and lot-size review.
- Existing risk-management integration review.
- API quota and polling impact assessment.
- Protected-file and branch baseline review.
- Proposed integration design.
- File-level change proposal.

Mandatory document:

`docs/SENSEX_ENGINE_ARCHITECTURE_GAP_ANALYSIS.md`

P0 must be reviewed and approved before implementation.

## P1 — Fixed Morning Monitoring

- SENSEX opening spot processing.
- Adjacent OTM CE selection.
- Adjacent OTM PE selection.
- DTE >= 2 validation.
- Fixed watchlist persistence.
- Offline tests.

## P2 — Market Structure and Continuation Classification

- 1H swing detection.
- 3-minute trend structure.
- VWAP confirmation.
- Bullish and bearish continuation states.
- Intent lock and invalidation.

## P3 — Premium Pattern Detection

- CE and PE premium monitoring.
- Initial impulse.
- Pullback.
- Support test.
- Failed breakdown.
- Reclaim.
- Recovery candle.
- Entry confirmation.

## P4 — Affordable Execution Selection

- Existing selector reuse.
- Delta classification.
- Liquidity and spread checks.
- Affordability validation.
- Execution-contract independent pattern confirmation.

## P5 — Risk and Signal Management

- Position sizing.
- ₹300 planned risk.
- 1:2 minimum RR.
- Daily trade limits.
- Signal output.
- Audit trail.

## P6 — Historical Replay and Paper/Shadow Validation

- Historical replay.
- Multiple market regimes.
- Trend and sideways conditions.
- False signals.
- No-trade sessions.
- Data failures.
- Paper/shadow reports.

## P7 — Release Review

- Full regression testing.
- Protected-file verification.
- API/resource impact review.
- Documentation review.
- Independent technical assessment.
- Explicit owner approval.

Live trading remains disabled unless separately approved.

---

# 20. Existing Project Protection and Governance

The new engine must be integrated as an independent engine within the existing `option-trailing-algo` repository.

The implementation must not be a disconnected standalone script.

However, the precise integration path must be established through P0 repository review.

## 20.1 Protected areas

Do not modify without explicit approval:

- Existing Options Momentum engine.
- Existing Equity Intraday engine.
- Existing LIQ_VWAP engine.
- Shared broker adapter.
- Global DTE configuration.
- Shared risk controls.
- Existing market-data infrastructure.
- Shadow Observer P1 files and behaviour.
- Existing production configuration and state.

## 20.2 Branching

Suggested feature branch:

`feature/sensex-smart-premium-engine`

Before creating or modifying a branch:

- Verify current Git state.
- Verify approved baseline commit.
- Check uncommitted changes.
- Identify protected files.
- Use an isolated worktree where appropriate.

No merge into the baseline without independent review and explicit owner approval.

## 20.3 Project roles

- **Project Owner:** Final decisions and approval.
- **Antigravity:** Repository inspection and implementation.
- **ChatGPT:** Independent BA and technical review.

Implementation claims must be supported by Git diffs, tests, logs and verification evidence.

---

# 21. Definition of Done

The engine is considered implementation-ready for paper/shadow validation only when:

1. Morning Adjacent OTM CE selection works correctly.
2. Morning Adjacent OTM PE selection works correctly.
3. Both monitoring contracts remain fixed.
4. DTE >= 2 is enforced.
5. Expiry-day contracts are rejected.
6. Only the single continuation strategy is active.
7. Premium pattern detection works on both sides.
8. Underlying confirmation is mandatory.
9. Affordable execution selection works.
10. Execution contract independently confirms.
11. Risk and RR checks work correctly.
12. No trade is forced when conditions are unsuitable.
13. All required rejection reasons are recorded.
14. Historical replay tests pass.
15. Paper/shadow workflow is complete.
16. Existing engines pass regression tests.
17. Protected-file verification is complete.
18. API and resource impact is assessed.
19. Documentation is complete.
20. Independent review is passed.
21. Owner approval is obtained.

Completion of implementation does not imply approval for live trading.

---

# 22. Open Owner Decisions

The following items remain intentionally unresolved and must not be silently hardcoded.

| ID | Decision | Status |
|---|---|---|
| OD-01 | Exact morning strike-selection time | Pending calibration |
| OD-02 | Maximum premium outlay per trade | Owner decision required |
| OD-03 | Premium impulse threshold | Historical calibration |
| OD-04 | Pullback depth/retracement threshold | Historical calibration |
| OD-05 | Failed-breakdown buffer | Historical calibration |
| OD-06 | Maximum bid-ask spread | Historical calibration |
| OD-07 | Setup timeout | Historical calibration |
| OD-08 | Entry-session cutoff | Owner decision required |
| OD-09 | Swing proximity ATR factor | Historical calibration |
| OD-10 | Data freshness limits | Repository/API review |

The following are already decided for V1:

- SENSEX only.
- Minimum DTE 2.
- Expiry-day trading disabled.
- One fixed Adjacent OTM CE.
- One fixed Adjacent OTM PE.
- No monitoring strike replacement.
- One Pullback-Rejection Continuation strategy.
- Affordable execution contract selected after signal.
- Independent execution-contract confirmation mandatory.
- ₹300 planned risk.
- Minimum 1:2 reward-to-risk.
- Maximum one trade per day.
- No averaging.
- Paper/shadow mode.
- Live execution disabled.

---

# 23. Final Architecture Summary

The V2.0 architecture is deliberately simpler than the earlier four-strategy design.

**Morning selection:**
- One Adjacent OTM CE.
- One Adjacent OTM PE.

**Intraday monitoring:**
- Both contracts remain fixed.
- One common premium pattern.
- One directional continuation classifier.

**Execution:**
- Identify an affordable eligible contract.
- Require its own premium confirmation.
- Require underlying confirmation.
- Validate risk and reward.
- Generate a paper/shadow signal.

**Core principle:**

Do not increase the number of monitoring contracts to solve affordability. Separate signal monitoring from execution selection, and require independent confirmation before entering.

**Recommended next deliverable:**

`docs/SENSEX_ENGINE_ARCHITECTURE_GAP_ANALYSIS.md`

No implementation should begin until P0 is completed and the Project Owner approves the proposed repository integration plan.

---

**END OF BA SPECIFICATION — V2.0**
