Excellent! Now we have all three important charts:

1. SENSEX 17 DEC 84700 CE — 3-minute.
2. SENSEX 17 DEC 84500 PE — 3-minute.
3. SENSEX DEC Futures — 3-minute.

This gives us a much better picture of what happened. And I find this session particularly useful for validating our **single Pullback-Rejection Continuation strategy**.

My main observation: **The PE side had a much better setup environment than the CE side, and the underlying futures chart supports a bearish directional bias.**

Let's examine the evidence.

# **1. Underlying SENSEX futures — 3-minute chart**

Bearish intraday structure



From your screenshot:

| Indicator   | Value     |
| ----------- | --------- |
| Futures LTP | 84,763    |
| VWAP        | 84,886.79 |
| 9 EMA       | 84,793.83 |
| 26 EMA      | 84,803.82 |

What I observe:

- Price is below VWAP.
- Price is below both EMAs.
- The earlier recovery attempts struggled to sustain.
- The market formed a downward move followed by relatively sideways consolidation.
- The latest price action again shows weakness.

**Interpretation:** The underlying has a bearish intraday bias.

However, it is not a clean uninterrupted downtrend. There are consolidation periods and sharp intraday reversals. The engine must distinguish a genuine continuation opportunity from simply buying PE because the market is below VWAP.

# **2. CE — 84,700 premium chart**

Weak premium structure

# **₹572.20**

Displayed CE candle close

| Indicator | Value   |
| --------- | ------- |
| VWAP      | ₹676.65 |
| 9 EMA     | ₹583.77 |
| 26 EMA    | ₹594.23 |

Observations:

- CE premium experienced substantial decay.
- Premium remained below VWAP.
- Both EMAs remained above the premium.
- The latest candles did not show a convincing bullish recovery.

This is consistent with the bearish underlying structure.

**Strategy decision:** No CE entry.

# **3. PE — 84,500 premium chart**

Stronger candidate side

# **₹678.00**

Displayed PE candle close

| Indicator | Value   |
| --------- | ------- |
| VWAP      | ₹652.40 |
| 9 EMA     | ₹668.62 |
| 26 EMA    | ₹668.73 |

This is the interesting chart.

I observe:

- PE premium experienced a sharp decline and recovery.
- It subsequently recovered above VWAP.
- It moved above both EMAs.
- The latest premium is above all three reference levels.
- The PE premium is showing relative strength.

The particularly interesting section is the recovery from the lower premium region around ₹600–610.

However, I want to be precise: the screenshot does not establish whether that move satisfies our complete failed-breakdown pattern. We need the exact closed candles around the support test to verify it.

**Strategy decision:** PE is the candidate side, but the screenshot alone does not authorize an entry.

# **4. Combined confirmation**

This is how our engine should have classified the session:

| Validation                   | CE              | PE                 |
| ---------------------------- | --------------- | ------------------ |
| Underlying direction         | Bearish         | Bearish            |
| Premium relative strength    | Weak            | Stronger           |
| Premium above VWAP           | No              | Yes                |
| Premium above 9/26 EMA       | No              | Yes                |
| Pullback-rejection confirmed | Not established | Needs verification |
| Entry confirmation           | No              | Pending            |

**Expected engine classification**

CE

NO SETUP

PE

MONITOR FOR ENTRY

**Overall decision**

WAIT until the PE execution pattern completes.

# **5. What this observation tells me about our strategy**

I think we have identified a useful feature for the engine.

## **Relative Premium Strength + Underlying Confirmation**

Instead of evaluating CE and PE independently, the engine should evaluate three things together:

1. Underlying SENSEX directional structure.
2. CE premium behaviour.
3. PE premium behaviour.

For example:

- SENSEX bearish.
- CE premium continuously weakening.
- PE premium recovering and holding above VWAP.

This creates a stronger bearish continuation environment.

But the actual entry still requires our original pattern:

**Impulse → Pullback → Support test → Failed breakdown → Reclaim → Recovery → 1-minute high breakout.**

I would retain that pattern unchanged for now.

# **6. One important observation about the monitoring contract**

Your selected contracts show 17 DEC expiry, whereas the earlier example showed 10 DEC expiry.

Assuming this screenshot is from 10 December, the 17 DEC contracts are consistent with our minimum DTE ≥ 2 requirement.

This is useful because we are observing the strategy without the same-day expiry complication.

We should still validate the exchange expiry calendar before classifying any contract as eligible.

# **7. My recommendation: Capture this session as a historical test case**

I would add this observation to our future strategy validation dataset:

**Test Case: Bearish Continuation — SENSEX**

Useful research example

- Monitoring: Fixed Adjacent OTM CE + PE.
- Underlying: Bearish bias.
- CE: Weak premium.
- PE: Stronger premium recovery.
- Expected candidate: PE.
- Entry: Not confirmed from screenshots.
- Result: Await candle-level validation.

**Research objective:** Determine whether the engine can distinguish a genuine PE pullback-rejection entry from an ordinary premium recovery.

## **One more screenshot would help considerably**

Please share the **PE 1-minute chart around the recovery from approximately ₹600–610 towards ₹690**, with the candles clearly visible.

I want to examine whether:

- There was a genuine failed breakdown.
- Support was reclaimed.
- A recovery candle closed.
- The next candle broke its high.

That will help us determine whether this was an actual Smart Premium entry opportunity or simply a strong PE recovery.

**My overall assessment:** This is a promising example of why our fixed dual-side monitoring design makes sense. We monitor both sides, use SENSEX structure to establish direction, and only then hunt for a valid premium setup. We don't need four separate strategies to handle this situation.
