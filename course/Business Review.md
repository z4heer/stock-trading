## Review
There is one important architectural distinction to preserve:

Your currently documented `liq_vwap` workflow handles afternoon index sweeps, primarily between 13:30 and 14:45. The INFY example introduces an additional requirement: early-session individual-stock liquidity sweeps.

We should ask Antigravity whether the existing engine already supports this, whether it is configurable, or whether an extension is required. We must not assume the capability exists.

## **1. Proposed architecture**

## **SwingPilot – Liquidity Sweep Reversal Workflow**

**Market & Instrument Scanner**

Eligible individual stocks / indices as configured

**Liquidity Level Identification**

PDH · PDL · ORH · ORL · Confirmed swing highs/lows

**Bearish path**

High sweptRejectionBearish BOS

**PE validation**

**Bullish path**

Low sweptReclaimBullish BOS

**CE validation**

**Risk & Execution Engine**

Position sizing · SL · Order validation · Protective exit

**Trade Management & Telemetry**

Trailing · Targets · Exit · Audit · Performance

The bullish and bearish paths should share common infrastructure but have separate directional validation logic.

## **2. Business Analyst requirement document for Antigravity**

This is the review document I recommend giving your technical specialist. It deliberately separates existing behaviour, required behaviour, and proposed enhancements.

# SwingPilot – Liquidity Sweep Reversal Engine

## Business Analyst Logical Specification & Implementation Alignment Review

**Version:** BA Specification V1.0\
**Strategy:** PDH/PDL Liquidity Sweep Reversal\
**Directions:** Bullish CE and Bearish PE\
**Current implementation:** `liq_vwap` – under testing\
**Review objective:** Verify existing implementation against requirements. Do not immediately modify working code.

---

## 1. Business Objective

The engine should identify short-term directional reversal opportunities created when price takes liquidity above or below an important reference level and subsequently reverses.

Two trading scenarios must be supported:

### A. Bearish reversal – PE opportunity

Previous Day High (PDH) / Opening Range High (ORH) / confirmed swing high gets swept.

Price fails to sustain above the level, reclaims below it, confirms bearish market structure shift and provides VWAP and volume confirmation.

Expected execution: Buy PE.

### B. Bullish reversal – CE opportunity

Previous Day Low (PDL) / Opening Range Low (ORL) / confirmed swing low gets swept.

Price fails to sustain below the level, reclaims above it, confirms bullish market structure shift and provides VWAP and volume confirmation.

Expected execution: Buy CE.

**Core principle:** A liquidity sweep alone must never generate an entry order.

---

## 2. Market and Instrument Selection

The engine should support configurable instrument universes:

- Individual stock derivatives.
- Index derivatives, where enabled.

For individual stocks:

- Verify F&O eligibility.
- Verify instrument and expiry.
- Verify option liquidity and bid/ask spread.
- Verify available lot size and quantity.
- Avoid illiquid or unsuitable contracts.

The stock universe should be configurable rather than hardcoded.

---

## 3. Liquidity Reference Level Identification

Before detecting a sweep, the engine must calculate and maintain:

| Level | Definition                    |
| ----- | ----------------------------- |
| PDH   | Previous trading session high |
| PDL   | Previous trading session low  |
| ORH   | Opening range high            |
| ORL   | Opening range low             |
| FSH   | Confirmed fractal swing high  |
| FSL   | Confirmed fractal swing low   |
| EQL   | Equal lows                    |
| EQH   | Equal highs                   |

Requirements:

1. Use completed candles for reference-level calculations.
2. Do not use incomplete candles to confirm a swing.
3. Define equal-high/equal-low tolerance using configurable parameters.
4. Store level creation time and source.
5. Track whether a level is fresh, swept, consumed or invalidated.
6. Prevent repeated entries from the same consumed liquidity event.

---

## 4. Bearish Workflow – PDH Sweep to PE Entry

### Stage B1 – Identify active liquidity

Identify PDH, ORH, FSH or EQH.

### Stage B2 – Detect sweep

Conditions:

- Price trades above an active liquidity level.
- Sweep exceeds configurable minimum distance/tolerance.
- Capture sweep price, candle timestamp and reference level.

### Stage B3 – Detect rejection

Conditions:

- Price closes back below the swept level.
- Reclaim must occur within a configurable number of subsequent completed candles.
- Existing design proposal: maximum four subsequent signal candles.
- If price sustains above the level, invalidate the reversal hypothesis.

### Stage B4 – Bearish structure confirmation

Conditions:

- Confirmed bearish displacement.
- Break below the last valid protected swing low.
- Avoid using unconfirmed future fractals.
- Require completed-candle confirmation.

### Stage B5 – VWAP confirmation

Conditions:

- Underlying price below session VWAP.
- Preferably VWAP rejection on a retest.
- Do not enter merely because price is temporarily below VWAP.

### Stage B6 – Volume confirmation

Conditions:

- Selling participation should be measurable.
- Compare signal-candle volume against configurable rolling volume average.
- Define minimum volume ratio.
- Do not use a volume spike alone as an entry signal.

### Stage B7 – Option validation

Before buying PE:

- Verify appropriate ATM/ITM strike.
- Verify expiry.
- Verify premium spread.
- Verify option volume and liquidity.
- Verify option premium strength relative to its VWAP and EMA 9/26.
- Require premium momentum confirmation.
- Check whether implied volatility and premium behaviour make the trade unsuitable.

### Stage B8 – Entry authorization

All mandatory conditions must pass.

Signal output: `BEARISH_PE_ENTRY_READY`.

---

## 5. Bullish Workflow – PDL Sweep to CE Entry

### Stage A1 – Identify active liquidity

Identify PDL, ORL, FSL or EQL.

### Stage A2 – Detect sweep

Conditions:

- Price trades below an active liquidity level.
- Sweep exceeds configurable minimum distance/tolerance.
- Record sweep price and timestamp.

### Stage A3 – Detect reclaim

Conditions:

- Price closes back above the swept level.
- Reclaim within the configured subsequent-candle window.
- Existing design proposal: maximum four subsequent signal candles.
- If price sustains below the level, invalidate the reversal hypothesis.

### Stage A4 – Bullish structure confirmation

Conditions:

- Bullish displacement.
- Break above the last valid protected swing high.
- Completed-candle confirmation.
- No look-ahead bias.

### Stage A5 – VWAP confirmation

Conditions:

- Underlying price above session VWAP.
- Preferably VWAP reclaim and successful retest.
- Avoid chasing an already extended move.

### Stage A6 – Volume confirmation

Conditions:

- Buying participation must be measurable.
- Compare signal volume with rolling average.
- Require configurable minimum participation.

### Stage A7 – Option validation

Before buying CE:

- Verify ATM/ITM strike.
- Verify expiry.
- Check bid/ask spread and available liquidity.
- Check premium VWAP.
- Check EMA 9/26 alignment.
- Check option volume and premium momentum.
- Reject unsuitable contracts.

### Stage A8 – Entry authorization

All mandatory conditions must pass.

Signal output: `BULLISH_CE_ENTRY_READY`.

---

## 6. Common Execution and Risk Management

Both directional workflows must use the same risk-control infrastructure.

### Position sizing

Maximum planned risk per trade: ₹500.

Calculate:

Risk per lot = (Entry premium − Stop-loss premium) × Lot quantity

For actual risk calculations, include estimated transaction costs, slippage and execution buffer.

Quantity must be calculated only after verifying the stop distance and available capital.

If the minimum tradable lot exceeds the risk limit, reject the trade.

### Initial Stop-Loss

- Derive underlying invalidation from the confirmed sweep/reversal structure.
- Translate to an appropriate option premium stop.
- Include a configurable execution buffer.
- Verify protective exit order placement.

### Target management

Current paper-trading policy to verify against configuration:

- Target: 3R.
- At +1.5R: Move stop to breakeven, subject to execution-cost protection.
- Maximum 3 trades per day.
- Halt new entries after 2 full stop-losses.
- Hard square-off: 15:15 IST.

These existing settings should not be silently changed during this review.

### Additional controls

- Prevent duplicate orders.
- Handle partial fills.
- Reconcile broker position against internal position.
- Verify protective exits after order execution.
- Recover safely after application restart.
- Handle feed interruptions and stale prices.
- Never assume an exit order has executed merely because it was submitted.

---

## 7. State Machine Requirements

Verify whether the existing state machine covers the following logical flow:

1. LEVEL_ACTIVE
2. SWEEP_DETECTED
3. RECLAIM_ARMED
4. RECLAIM_CONFIRMED
5. ENTRY_READY
6. ORDER_PENDING
7. POSITION_OPEN
8. POSITION_MANAGING
9. POSITION_CLOSED
10. LEVEL_CONSUMED

Additional terminal states:

- LEVEL_EXPIRED
- SETUP_INVALIDATED
- FEED_UNHEALTHY
- TIME_EXIT
- DAILY_HALT
- ORDER_REJECTED

Bullish and bearish paths should share the lifecycle but retain separate directional validation.

---

## 8. Session and Timing Requirements

Verify the existing opening cooldown and session windows.

The engine should support configurable:

- Opening cooldown.
- Early-session liquidity monitoring.
- Afternoon liquidity monitoring.
- Entry cutoff.
- Hard square-off.

Important scope distinction:

The currently documented `liq_vwap` engine focuses on afternoon index sweeps (13:30–14:45).

The INFY-type opportunity demonstrates a requirement to evaluate early-session individual-stock sweeps.

Determine whether this is already supported, requires configuration, or requires a separate extension.

Do not expand session scope without reviewing existing testing evidence.

---

## 9. Telemetry and Audit Requirements

Every detected opportunity should have an auditable record.

Minimum telemetry fields:

- Timestamp and timezone.
- Instrument and contract.
- Direction.
- Liquidity level type and price.
- Sweep price.
- Reclaim timestamp and price.
- Structure-break confirmation.
- VWAP value and price relationship.
- Volume ratio.
- Option strike and expiry.
- Option premium and spread.
- Entry decision.
- Rejection reason, if any.
- Order ID and execution status.
- Initial SL and target.
- Trailing changes.
- Exit reason.
- Realised P&L.
- Feed-health status.

Rejected opportunities are equally important. Record exactly which gate failed.

---

## 10. Mandatory Acceptance Tests

Antigravity must demonstrate the following scenarios using historical replay or controlled paper testing.

| Test | Scenario                                      | Expected outcome                          |
| ---- | --------------------------------------------- | ----------------------------------------- |
| T01  | PDH sweep + bearish reclaim + structure break | PE candidate                              |
| T02  | PDL sweep + bullish reclaim + structure break | CE candidate                              |
| T03  | PDH sweep without reclaim                     | No trade                                  |
| T04  | PDL sweep without reclaim                     | No trade                                  |
| T05  | Reclaim without structure break               | No trade                                  |
| T06  | Structure break without VWAP confirmation     | No trade                                  |
| T07  | Underlying bearish but PE premium weak        | No trade                                  |
| T08  | Underlying bullish but CE premium weak        | No trade                                  |
| T09  | Stale market feed                             | No new entry                              |
| T10  | Duplicate sweep event                         | No duplicate entry                        |
| T11  | Partial entry fill                            | Correct quantity reconciliation           |
| T12  | Protective SL placement failure               | Emergency protection workflow             |
| T13  | Restart with open position                    | Correct recovery and reconciliation       |
| T14  | Daily loss/trade limit reached                | Halt new entries                          |
| T15  | 15:15 square-off                              | All positions handled according to policy |
| T16  | PDH/PDL level already consumed                | No repeated signal                        |
| T17  | Sweep and reclaim after allowed window        | Invalidate setup                          |
| T18  | Bullish and bearish signals conflict          | No ambiguous entry                        |

---

## 11. Performance Evaluation

Do not evaluate only by total profit.

Measure separately:

- Bullish CE setup win rate.
- Bearish PE setup win rate.
- PDH versus PDL performance.
- ORH versus ORL performance.
- Early versus afternoon session.
- Average R per trade.
- Maximum drawdown.
- Slippage and transaction costs.
- False sweep frequency.
- Missed valid setups.
- Rejected setup accuracy.
- Feed-related failures.

Use out-of-sample validation and forward paper trading before enabling live execution.

---

## 12. Final Business Analyst Decision

The objective is NOT to redesign the existing engine.

The objective is to establish:

1. What is already implemented?
2. What is implemented but not fully validated?
3. What is missing?
4. What is implemented differently from this specification?
5. What should remain unchanged?
6. What needs a separate enhancement proposal?

**No code modifications are authorized by this review document.**

First produce an implementation-alignment report with evidence from actual source files, configuration, logs and tests.

Only after reviewing that report should we approve specific changes.

## **3. Important alignment with your existing implementation**

Based on our previous project discussions, these are the areas I particularly want Antigravity to verify rather than rebuild:

| Existing project area            | BA review requirement                                     |
| -------------------------------- | --------------------------------------------------------- |
| `liq_vwap`                       | Preserve existing tested logic                            |
| `EquityFeedHealthMachine`        | Reuse feed-health controls                                |
| `_verify_protective_exit`        | Verify protective exit after execution                    |
| `liquidity_vwap_telemetry.jsonl` | Extend audit evidence if necessary                        |
| PDH/PDL detection                | Verify both directional paths                             |
| Fractal/swing detection          | Check confirmed levels and no future-data leakage         |
| Reclaim logic                    | Verify four subsequent-bar window                         |
| Session controls                 | Verify opening cooldown and afternoon window              |
| Order management                 | Verify partial fills, restart recovery and reconciliation |

The current engine's existing afternoon index-sweep scope must be distinguished from the proposed individual-stock morning workflow.

## **4. Antigravity review instructions**

I suggest sending the following separate instruction along with the specification.

Please conduct a Business Analyst implementation-alignment review of our existing `liq_vwap` engine against the attached SwingPilot Liquidity Sweep Reversal Specification V1.0.

Important instructions:

1. Do NOT modify code yet.
2. Do NOT redesign or replace the existing engine.
3. Preserve all currently working and tested functionality.
4. Inspect the actual implementation, configuration, logs and test evidence.
5. Evaluate both bullish PDL-to-CE and bearish PDH-to-PE workflows.
6. Specifically verify whether the existing engine supports early-session individual-stock opportunities similar to the INFY example, in addition to its existing afternoon index-sweep workflow.
7. Verify state transitions, reclaim timing, structure-break logic, VWAP, volume, option validation, risk management, order execution, protective exits, feed-health handling and telemetry.
8. Identify any differences between the specification and actual implementation.

Please return a structured report with:

A. Existing functionality – implemented and tested.

B. Implemented but not adequately validated.

C. Missing functionality.

D. Logic that differs from the proposed specification.

E. Potential bugs, race conditions and execution risks.

F. Features that must remain unchanged.

G. Recommended enhancements, with priority and dependencies.

H. Acceptance tests required before approval.

For every finding, provide the actual file name, function/class name and relevant evidence wherever possible.

Do not assume that a feature exists merely because it is described in documentation.

**Deliverable: Implementation Alignment & Gap Analysis Report.**

Wait for my approval before making any code changes.

## **5. My recommendation as your Business Analyst**

I would use three review gates:

1. **Gate 1 – Implementation verification**

   Antigravity establishes what the existing engine actually does. No code changes.
2. **Gate 2 – Gap approval**

   We examine missing logic, false signals, risk controls and whether individual-stock early-session support needs a separate extension.
3. **Gate 3 – Controlled implementation**

   Approve only specific changes, implement them, run regression tests and compare paper-trading telemetry.

### **One additional recommendation**

I would particularly like us to investigate the **Underlying–Option Synchronisation Gate** highlighted by the ITC example.

The engine should independently establish:

- Is the underlying reversal confirmed?
- Is the selected CE/PE premium responding in the expected direction?
- Is option volume supporting that response?
- Is the option sufficiently liquid to execute?

This is important because a correct underlying direction does not automatically produce a good option-buying trade.

**My final position:** Don't disturb the currently testing `liq_vwap` engine. First obtain the implementation report. Our objective is to make SwingPilot recognise the INFY-type opportunity systematically, in both directions, without compromising the stability of the existing algo.
