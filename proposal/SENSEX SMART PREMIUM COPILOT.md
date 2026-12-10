# SENSEX SMART PREMIUM COPILOT
## Business Analysis (BA) Specification — V1.0

**Product:** SENSEX Smart Premium Copilot  
**Project:** SwingPilot / Trading Utility  
**Strategy Reference:** SENSEX Smart Premium V2.1  
**Utility Type:** Manual Trading Decision-Support System  
**Instrument:** SENSEX Options  
**Testing Mode:** Forward Testing  
**Execution:** Manual Only  
**Live Broker Integration:** Not Included  
**Status:** Proposed — Planning and Design

---

# 1. Executive Summary

## 1.1 Purpose

Develop a lightweight manual trading copilot to assist the operator in forward-testing the SENSEX Smart Premium strategy.

The utility will accept manually entered market information, analyse the underlying SENSEX market structure, monitor fixed Adjacent OTM CE and PE premiums, validate the Pullback-Rejection Continuation pattern, and evaluate an affordable execution contract.

It will provide an explicit decision status and explain the conditions that are satisfied or missing.

The operator remains responsible for deciding whether to place an actual trade.

## 1.2 Core philosophy

**The utility analyses. The operator decides. The broker executes manually.**

## 1.3 Primary objectives

1. Reduce manual calculation and repetitive chart checking.
2. Standardize strategy evaluation.
3. Prevent premature entries.
4. Enforce consistent entry and risk rules.
5. Record every signal, rejection and trade.
6. Collect structured forward-testing evidence before automating the strategy.

---

# 2. Strategy Definition

**Strategy ID:** `PULLBACK_REJECTION_CONTINUATION`

The utility supports one strategy only.

### Bullish continuation

- SENSEX underlying bullish.
- Fixed Adjacent OTM CE shows the required premium pattern.
- Execution CE independently confirms.
- Risk validation passes.
- Output: CE entry eligible.

### Bearish continuation

- SENSEX underlying bearish.
- Fixed Adjacent OTM PE shows the required premium pattern.
- Execution PE independently confirms.
- Risk validation passes.
- Output: PE entry eligible.

### No-trade conditions

- Direction unclear.
- Premium pattern incomplete.
- Underlying and option direction conflict.
- Execution contract fails confirmation.
- DTE below 2.
- Risk exceeds configured limit.
- Minimum reward-to-risk unavailable.
- Data is incomplete or stale.

The utility must never force an entry.

---

# 3. Product Architecture

The utility will have six logical modules:

1. Session Setup Manager.
2. Market Data Input Manager.
3. Underlying Market Analyzer.
4. Dual-Side Premium Analyzer.
5. Execution and Risk Validator.
6. Trade Journal and Forward-Test Reporter.

### High-level workflow

Session Setup  
→ Morning Contract Selection  
→ Underlying Market Analysis  
→ CE/PE Premium Analysis  
→ Directional Intent Classification  
→ Pullback-Rejection Validation  
→ Execution Contract Evaluation  
→ Risk and RR Validation  
→ Operator Decision  
→ Trade Journal

---

# 4. Session Setup Manager

## FR-001 — Trading Session Initialization

At the beginning of each trading session, the operator initializes a new session.

Required inputs:

| Input | Description |
|---|---|
| Trading date | Current trading date |
| Instrument | SENSEX |
| Opening spot | Actual SENSEX opening spot |
| Opening futures price | SENSEX futures opening price |
| Selected expiry | Eligible options expiry |
| Session mode | Forward testing |
| Operator notes | Optional |

The utility must validate the trading date and session.

## FR-002 — DTE Eligibility

Minimum DTE:

`DTE >= 2`

Rules:

- Same-day expiry contracts are prohibited.
- DTE must use the actual exchange expiry calendar.
- Holiday and expiry changes must be considered.
- The operator must enter or confirm the expiry date.
- The utility must calculate and display DTE.
- Invalid or expired contracts must be rejected.

No automatic expiry-day fallback is allowed.

---

# 5. Morning Monitoring Contract Selection

## FR-003 — Fixed Adjacent OTM Monitoring Contracts

Using the actual opening SENSEX spot:

**Monitoring CE**

- Identify ATM strike.
- Select immediately higher listed strike.
- Enter its contract details.

**Monitoring PE**

- Identify ATM strike.
- Select immediately lower listed strike.
- Enter its contract details.

Required information:

| Field | CE | PE |
|---|---|---|
| Symbol | Required | Required |
| Strike | Required | Required |
| Expiry | Required | Required |
| DTE | Required | Required |
| Lot size | Required | Required |
| Instrument token | Optional | Optional |
| Initial premium | Required | Required |
| Initial delta | If available | If available |

The utility validates:

- CE is the adjacent OTM call.
- PE is the adjacent OTM put.
- Both contracts have valid expiry.
- Both satisfy DTE >= 2.
- Both belong to SENSEX.
- Lot size is valid.

## FR-004 — Fixed Watchlist Lock

Once confirmed:

- CE monitoring contract remains fixed.
- PE monitoring contract remains fixed.
- No automatic replacement.
- No additional monitoring strikes.
- No automatic switching.
- Invalid contracts are marked `INELIGIBLE`.

The utility must display the locked contracts throughout the session.

---

# 6. Market Data Input Manager

The utility must support manual entry of market data.

The operator should be able to enter values directly from Zerodha Kite charts, option charts and option-chain information.

## FR-005 — Input methods

V1 should support:

1. Manual input forms.
2. Quick snapshot updates.
3. Optional CSV import for historical testing or bulk observations.

Screenshot upload can be considered a later convenience feature. The core decision engine must operate on structured numeric inputs, not image interpretation.

## 6.1 Underlying SENSEX spot inputs

Required:

- Current spot LTP.
- 1-minute OHLC.
- 3-minute OHLC.
- 1-hour OHLC.
- VWAP.
- EMA 9.
- EMA 26.
- Volume.
- Relevant swing high.
- Relevant swing low.
- Snapshot timestamp.

## 6.2 SENSEX futures inputs

Required for the manual confirmation workflow:

- Futures symbol.
- Expiry.
- Current LTP.
- 1-minute OHLC.
- 3-minute OHLC.
- VWAP.
- EMA 9.
- EMA 26.
- Volume.
- Snapshot timestamp.

Futures are supplementary confirmation.

SENSEX spot remains the primary reference for strike selection and market structure.

The utility must show both spot and futures readings and highlight any conflicting directional interpretation.

## 6.3 Monitoring CE/PE inputs

For each fixed monitoring contract:

- Current premium.
- 1-minute OHLC.
- 3-minute OHLC.
- VWAP.
- EMA 9.
- EMA 26.
- Volume.
- Relative volume, if available.
- Relevant premium support.
- Premium recovery candle high.
- Premium recovery candle low.
- Snapshot timestamp.

Optional:

- Bid.
- Ask.
- IV.
- Delta.
- Gamma.
- Theta.
- Vega.
- Open interest.

Optional fields must be labelled as unavailable rather than silently assumed.

---

# 7. Underlying Market Analyzer

## FR-006 — Market Structure Classification

The utility evaluates underlying structure.

### Bullish structure

- Higher highs.
- Higher lows.
- Price above or reclaiming VWAP.
- EMA structure supports bullish direction.
- No confirmed bearish invalidation.

### Bearish structure

- Lower highs.
- Lower lows.
- Price below or rejecting VWAP.
- EMA structure supports bearish direction.
- No confirmed bullish invalidation.

### Neutral/conflicting

- No clear directional structure.
- Price moving repeatedly around VWAP.
- Conflicting timeframe signals.
- Futures and spot disagree materially.

Output:

- `BULLISH_CONTINUATION`
- `BEARISH_CONTINUATION`
- `NEUTRAL`
- `CONFLICTING`
- `INSUFFICIENT_DATA`

The utility must show which conditions generated the classification.

## FR-007 — Timestamp Synchronization

All underlying and option snapshots must have timestamps.

The utility must:

- Display the last update time of every data group.
- Highlight mismatched timestamps.
- Prevent confirmation using stale values.
- Require the operator to refresh outdated inputs.
- Evaluate closed candles for final confirmation.

Freshness tolerance must be configurable.

If data is not sufficiently synchronized, the result must be `WAIT_FOR_UPDATED_DATA`.

## FR-008 — Directional Intent Lock

Once a valid directional intent is selected:

- The opposite-side premium cannot automatically switch the direction.
- The current setup must be invalidated first.
- Fresh underlying analysis must occur.
- A new opposite-side setup must independently complete.

---

# 8. Dual-Side Premium Analyzer

## FR-009 — CE and PE Monitoring

The utility monitors both fixed morning contracts.

It evaluates:

- Premium direction.
- Price relative to VWAP.
- Price relative to EMA 9 and EMA 26.
- Volume behaviour.
- Impulse.
- Pullback.
- Support test.
- Failed breakdown.
- Reclaim.
- Recovery candle.

The utility must display CE and PE separately.

## FR-010 — Relative Premium Strength

Compare:

- CE premium movement.
- PE premium movement.
- VWAP position.
- EMA position.
- Relative volume.
- Recovery quality.

Purpose:

Provide supporting context about which option side is retaining premium.

Relative premium strength must not independently generate an entry.

A valid setup must not be rejected solely because the opposite-side premium is also strong.

---

# 9. Pullback-Rejection Pattern Analyzer

## FR-011 — Required pattern sequence

The operator enters or confirms the following observations:

1. Initial premium impulse.
2. Pullback.
3. Previous support level.
4. Support test.
5. Failed breakdown attempt.
6. Support reclaim.
7. Recovery candle close.
8. Next 1-minute candle high breakout.

The utility evaluates the sequence in order.

### Pattern status

- `NO_IMPULSE`
- `WAIT_PULLBACK`
- `WAIT_SUPPORT_TEST`
- `WAIT_BREAKDOWN_FAILURE`
- `WAIT_SUPPORT_RECLAIM`
- `WAIT_RECOVERY_CLOSE`
- `WAIT_ENTRY_BREAKOUT`
- `PATTERN_CONFIRMED`
- `PATTERN_INVALIDATED`
- `SETUP_EXPIRED`

A normal support test without a genuine breakdown attempt must not be labelled a failed breakdown.

## FR-012 — V-shaped Recovery Classification

The utility distinguishes:

- Standard pullback-rejection.
- Sharp V-shaped recovery.
- Weak recovery.
- Incomplete recovery.

A V-shaped recovery requires additional validation:

- Identifiable support/reclaim level.
- Recovery close above that level.
- Adequate candle strength.
- Underlying confirmation.
- Next-candle high breakout.

A sharp recovery alone is not an entry signal.

## FR-013 — Recovery Quality

Display:

- Recovery candle body size.
- Total candle range.
- Close position within range.
- Relative volume.
- Distance from reclaim level.
- Price relative to VWAP.
- Price relative to EMAs.

These values are supporting diagnostics.

Exact quality thresholds must remain configurable and should be calibrated through forward testing.

---

# 10. Directional Signal Classification

## FR-014 — Monitoring Signal

### CE monitoring signal

Requires:

- Bullish underlying classification.
- Valid CE premium pattern.
- Timestamp-synchronized data.
- No invalidation.

### PE monitoring signal

Requires:

- Bearish underlying classification.
- Valid PE premium pattern.
- Timestamp-synchronized data.
- No invalidation.

The output must identify the monitoring contract and exact pattern stage.

A monitoring signal is not an entry approval.

---

# 11. Execution Strike Selection

## FR-015 — Manual Execution Candidate

After a valid monitoring signal, the operator may enter one or more possible execution contracts on the same directional side.

For a bullish signal:

- CE execution candidates only.

For a bearish signal:

- PE execution candidates only.

Required fields:

- Contract symbol.
- Strike.
- Expiry.
- DTE.
- Lot size.
- LTP.
- Bid/ask.
- Delta.
- Volume.
- Open interest.
- IV, if available.
- Snapshot timestamp.

## FR-016 — Delta Classification

Initial absolute delta universe:

`0.25 <= |Delta| <= 0.60`

| Delta | Classification |
|---|---|
| 0.45–0.60 | High sensitivity |
| 0.35–0.45 | Balanced |
| 0.25–0.35 | Low-cost candidate |

Delta is an eligibility filter, not an entry signal.

The utility must not assume lower delta always means lower premium.

## FR-017 — Affordability Validation

Calculate:

`Premium Outlay = Entry Premium × Lot Size`

`One-Lot Risk = (Entry Premium - Stop Premium) × Lot Size`

Check:

- DTE >= 2.
- Valid contract.
- Delta eligibility.
- Liquidity.
- Bid-ask spread.
- Premium outlay limit.
- Planned risk.
- Minimum reward-to-risk.

The cheapest contract must not automatically be selected.

The operator remains responsible for selecting the execution candidate.

---

# 12. Independent Execution Confirmation

## FR-018 — Execution Contract Pattern

The execution contract must independently demonstrate:

1. Initial impulse.
2. Pullback.
3. Support test.
4. Failed breakdown.
5. Reclaim.
6. Recovery candle close.
7. Next 1-minute candle breaks recovery high.

The operator enters the execution contract's premium observations.

The utility must not reuse the monitoring contract's support or recovery levels for the execution contract.

Monitoring and execution patterns are independent.

## FR-019 — Execution Eligibility

A contract is eligible only when:

- Monitoring signal is valid.
- Underlying confirmation remains valid.
- Execution pattern is confirmed.
- Data is fresh.
- Liquidity and spread pass.
- Risk and RR pass.

Otherwise, output `WAIT` or `REJECTED`.

---

# 13. Late-Entry Protection

## FR-020 — Chase Prevention

The utility evaluates:

- Time since monitoring signal.
- Time since execution setup began.
- Distance from recovery trigger.
- Current execution premium.
- Remaining reward-to-risk.
- Underlying validity.

If the execution premium has already moved excessively or the minimum RR is no longer available, reject the entry.

Output:

`REJECT_LATE_ENTRY`

Thresholds must be configurable and calibrated.

---

# 14. Risk Management

## FR-021 — Initial Risk Configuration

| Parameter | Initial value |
|---|---:|
| Planned risk | ₹300 |
| Minimum RR | 1:2 |
| Maximum trades/day | 1 |
| Averaging | Disabled |
| Re-entry after SL | Disabled |

## FR-022 — Position Sizing

For a long option:

`Risk per unit = Entry Premium - Stop Premium`

`One-lot risk = Risk per unit × Actual lot size`

If one lot exceeds ₹300, reject the trade.

Do not reduce the stop distance artificially.

## FR-023 — Target Calculation

Minimum reward-to-risk:

`1:2`

Calculate:

`Target Premium = Entry Premium + (Stop Distance × 2)`

This is a theoretical target calculation. The operator must confirm that the target is technically realistic.

## FR-024 — Premium Outlay

Maximum premium outlay is separately configurable.

The utility must not assume that ₹300 planned risk is the maximum capital deployed.

The exact premium outlay cap remains an owner decision.

---

# 15. Copilot Decision Dashboard

## FR-025 — Main dashboard

The primary screen should show:

### A. Session information

- Trading date.
- SENSEX spot.
- SENSEX futures.
- Current time.
- DTE.
- Fixed monitoring contracts.

### B. Underlying status

- Bullish / Bearish / Neutral.
- VWAP status.
- EMA status.
- Market structure.
- Data freshness.

### C. Dual-side monitoring

| Metric | CE | PE |
|---|---|---|
| Premium | Current value | Current value |
| VWAP | Current value | Current value |
| EMA 9 | Current value | Current value |
| EMA 26 | Current value | Current value |
| Premium strength | Status | Status |
| Pattern stage | Status | Status |
| Signal | Status | Status |

### D. Execution candidate

- Selected contract.
- Delta classification.
- Premium.
- Lot size.
- Premium outlay.
- Stop-loss.
- Target.
- Planned risk.
- RR.
- Independent confirmation status.

### E. Final decision

The dashboard must show one of the following:

- `WAIT`
- `WAIT_FOR_DATA`
- `MONITOR_CE`
- `MONITOR_PE`
- `CE_SETUP_CONFIRMED`
- `PE_SETUP_CONFIRMED`
- `EXECUTION_VALIDATION_PENDING`
- `ENTRY_ELIGIBLE`
- `REJECTED`
- `SETUP_INVALIDATED`
- `SESSION_COMPLETE`

Each decision must include a human-readable explanation.

---

# 16. Decision Explanation Engine

## FR-026 — Explainable Output

The utility must explain both satisfied and missing conditions.

Example:

**PE candidate — monitoring signal**

- Underlying bearish: PASS.
- Futures below VWAP: PASS.
- PE premium above VWAP: PASS.
- Pullback detected: PASS.
- Failed breakdown: PENDING.
- Support reclaim: PENDING.
- Recovery candle: PENDING.

**Decision: WAIT**

Reason: Premium has not completed the required support-reclaim sequence.

Another example:

**PE execution candidate**

- Monitoring signal: PASS.
- Underlying confirmation: PASS.
- Execution pattern: PASS.
- DTE: PASS.
- Delta: PASS.
- One-lot risk: FAIL.
- Minimum RR: PASS.

**Decision: REJECTED**

Reason: One-lot planned risk exceeds ₹300.

The explanation must be generated from actual entered values and validation results.

---

# 17. Manual Entry Workflow

## FR-027 — Operator workflow

### Step 1: Initialize session

Enter:

- Trading date.
- Opening SENSEX spot.
- Opening futures price.
- Expiry.

### Step 2: Lock monitoring contracts

Enter:

- Adjacent OTM CE.
- Adjacent OTM PE.
- Lot size.
- DTE.
- Initial premium.

Confirm and lock the morning watchlist.

### Step 3: Update underlying

Enter current:

- SENSEX spot.
- Futures LTP.
- 1H structure.
- 3-minute OHLC.
- VWAP.
- EMA 9/26.
- Volume.

### Step 4: Update CE and PE

Enter the latest monitoring contract values.

### Step 5: Evaluate strategy

The utility displays:

- Market direction.
- CE pattern status.
- PE pattern status.
- Relative premium strength.
- Missing confirmations.

### Step 6: Add execution candidate

Only after a valid monitoring signal.

Enter the candidate's contract and premium information.

### Step 7: Validate execution

Enter execution-contract pattern observations.

### Step 8: Risk validation

Enter:

- Proposed entry.
- Stop.
- Lot size.
- Target.

The utility calculates risk and RR.

### Step 9: Final decision

The utility displays:

`ENTRY ELIGIBLE` or `WAIT` or `REJECTED`.

The operator independently decides whether to place the broker order.

### Step 10: Record outcome

After the trading decision, record:

- Actual entry.
- Actual exit.
- Brokerage and charges, if known.
- P&L.
- Execution notes.
- Reason for not taking a signal, if applicable.

---

# 18. Trade Journal and Forward-Test Reporter

## FR-028 — Session Journal

Every session must be saved.

Record:

- Session date.
- Opening spot.
- Futures context.
- Monitoring contracts.
- DTE.
- CE/PE premium observations.
- Market classification.
- Pattern progression.
- Execution candidate.
- Risk calculations.
- Final decision.
- Operator action.
- Trade outcome.

## FR-029 — Rejected Signal Journal

Rejected opportunities are equally important.

Record:

- Rejection timestamp.
- Rejection reason.
- Failed condition.
- Subsequent market behaviour, if observed.

This helps identify whether filters are too strict or correctly avoiding poor opportunities.

## FR-030 — Forward-Test Reports

Generate reports for:

- Number of sessions monitored.
- Number of CE setups.
- Number of PE setups.
- Number of confirmed monitoring signals.
- Number of execution candidates.
- Number of eligible entries.
- Number of rejected entries.
- Rejection reason distribution.
- Actual trades.
- Win/loss distribution.
- Average risk.
- Average RR.
- Maximum favourable excursion.
- Maximum adverse excursion.
- Missed opportunities.
- Late-entry rejections.
- Data-quality failures.

Do not treat hypothetical signals as actual trades.

---

# 19. Technical and Non-Functional Requirements

1. Lightweight application.
2. Manual input as primary data source.
3. No broker credentials required.
4. No automatic order placement.
5. No uncontrolled market-data polling.
6. Deterministic calculations.
7. Timestamp-aware observations.
8. Input validation.
9. Persistent local or project-approved storage.
10. Exportable session journal.
11. Configurable thresholds.
12. Clear audit history.
13. No hidden assumptions.
14. No look-ahead bias.
15. All calculations reproducible from saved inputs.

The utility must clearly distinguish manually entered, calculated and unavailable data.

---

# 20. Suggested Application Architecture

The utility should be modular but lightweight.

Proposed modules:

- `session_manager`
- `manual_market_input`
- `monitoring_contract_manager`
- `underlying_analyzer`
- `premium_pattern_analyzer`
- `relative_strength_analyzer`
- `execution_candidate_manager`
- `risk_calculator`
- `decision_explainer`
- `trade_journal`
- `forward_test_reporter`

The initial implementation technology should be selected based on the existing SwingPilot tooling and the desired deployment method.

Avoid introducing unnecessary broker or trading-engine dependencies.

---

# 21. Testing and Acceptance Criteria

## 21.1 Input tests

- Missing spot rejected.
- Missing expiry rejected.
- DTE below 2 rejected.
- Wrong adjacent strike rejected.
- Invalid lot size rejected.
- Stale data flagged.
- Mismatched timestamps flagged.

## 21.2 Strategy tests

- Bullish continuation CE.
- Bearish continuation PE.
- Ordinary pullback.
- Failed breakdown.
- False breakdown.
- V-shaped recovery.
- Weak recovery.
- Missing support reclaim.
- Missing recovery breakout.
- Underlying direction conflict.

## 21.3 Execution tests

- Affordable candidate accepted.
- Expensive candidate rejected.
- Delta out of range rejected.
- Wide spread rejected.
- Execution pattern incomplete.
- Execution confirmation valid.
- Late entry rejected.
- Risk exceeds ₹300.
- RR below 1:2.

## 21.4 Acceptance criteria

The V1 utility is ready for forward testing when:

1. Morning CE/PE selection works.
2. Fixed watchlist lock works.
3. DTE validation works.
4. Manual market input works.
5. Underlying classification works.
6. Premium pattern evaluation works.
7. Timestamp validation works.
8. Execution contract validation works.
9. Risk calculations are accurate.
10. Decision explanations are clear.
11. Session journal persists.
12. Forward-test report can be exported.
13. No broker orders can be submitted through the utility.

---

# 22. Development Phases

## P0 — UX and Calculation Design

- Screen layout.
- Input schema.
- Calculation specification.
- Decision rules.
- Data persistence design.

No live integration.

## P1 — Session and Monitoring Setup

- Session initialization.
- Opening spot.
- Adjacent OTM selection.
- DTE validation.
- Fixed watchlist.

## P2 — Manual Market Inputs

- Spot.
- Futures.
- CE/PE premium.
- VWAP.
- EMA.
- Volume.
- Timestamps.

## P3 — Strategy Analyzer

- Underlying direction.
- Premium pattern.
- Relative strength.
- Recovery classification.
- Decision explanation.

## P4 — Execution and Risk

- Manual execution candidate.
- Independent confirmation.
- Affordability.
- Position sizing.
- RR validation.
- Late-entry rejection.

## P5 — Journal and Reporting

- Session records.
- Rejection records.
- Trade outcomes.
- Exportable reports.

## P6 — Forward Testing

- Multiple sessions.
- Different market conditions.
- Review signal quality.
- Review false positives and false negatives.
- Refine thresholds using recorded evidence.

Only after sufficient forward-test evidence should automated data integration or autonomous engine development be considered.

---

# 23. Important Product Restrictions

The Copilot must never:

- Place orders.
- Modify broker positions.
- Claim that an entry is guaranteed.
- Treat incomplete data as confirmation.
- Automatically switch monitoring strikes.
- Ignore DTE restrictions.
- Ignore risk limits.
- Force an entry when conditions are unsuitable.

`ENTRY_ELIGIBLE` means all configured strategy conditions have passed. It is not an instruction or guarantee to trade.

---

# 24. Final Product Definition

The SENSEX Smart Premium Copilot is a manual forward-testing assistant for the Pullback-Rejection Continuation strategy.

It monitors two fixed Adjacent OTM contracts, evaluates underlying direction, validates option premium behaviour, checks an affordable execution contract independently, calculates risk and provides explainable decisions.

The operator retains complete control over trade execution.

**Product principle:**

Observe → Enter Data → Analyze → Validate → Decide → Record → Learn.

---

**END OF BA SPECIFICATION — V1.0**
