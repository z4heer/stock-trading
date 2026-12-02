Algo Trading Architecture & Daily Operations: Comprehensive Coursebook (Non-Coding Edition)

This comprehensive coursebook serves as the definitive reference manual for understanding, monitoring, and operating the automated multi-engine trading system documented across the architectural specifications and operational runbooks. It synthesizes business strategy, quantitative risk mechanics, and daily execution protocols for both introductory learners and experienced trading systems operators.

1. Foundational Architecture & The Risk-First Philosophy

Automated execution architectures succeed or fail based on how rigorously they enforce survival principles before seeking profit. The multi-engine system is designed specifically to neutralize the primary psychological and structural traps that deplete discretionary retail traders.

1.1 The Retail Dilemma and Structural Pitfalls

Discretionary traders routinely suffer severe drawdowns not because of a lack of technical indicators, but due to three systemic vulnerabilities identified in the foundational business logic:

1. Morning Noise Vulnerability (09:15–09:30 IST / 10:15 IST): Entering trades immediately at market open exposes capital to erratic price swings, wide spreads, and institutional rebalancing. Entering without established opening structures or liquidity verification turns execution into high-risk gambling.
2. Stale Data and Over-Sized Exposure: Retail participants frequently calculate entries on delayed quotes or take position sizes disproportionate to their stop-loss distance, leading to rapid capital depletion during minor counter-trend spikes.
3. Loss Holding and Emotional Averaging: When trades violate technical parameters, manual traders often widen stop-losses, average into losing positions, or ignore intraday loss thresholds until severe losses occur.

1.2 The Three Pillars of Algorithmic Survival

To eliminate these pitfalls, the system enforces three programmatic guardrails across all trading modules:

* Confirmed Structure, Volume, and Option VWAP: No engine initiates a trade on unconfirmed momentum. Entries mandate completed candle closes, volume expansion relative to multi-bar moving averages, and strict price acceptance relative to strike-level Volume-Weighted Average Price (VWAP).
* Strict Capital Bands and Pre-Trade Risk Headroom: Capital allocation is locked into tight, pre-defined lot-based bands (such as ₹4,000–₹5,500 per lot). Furthermore, before any order is dispatched, the system calculates real-time remaining daily loss headroom. If a potential loss exceeds the remaining daily buffer, the order is rejected at the gate.
* Feed-Health Watchdogs and Broker Net-Zero Verification: Trading signals, stop-loss calculations, and trailing logic are immediately suspended if incoming market ticks become stale or disconnected. A trade is never recorded as closed until broker-side execution confirms that net open positions equal zero.

1.3 System Architecture: Gateway vs. Strategy Engines

A fundamental architectural principle of this system is the strict separation between broker communication and strategy decision-making:

* OpenAlgo Gateway (Infrastructure Layer): Operates on localhost:5000 inside an isolated terminal multiplexer session (openalgo). It serves exclusively as an infrastructure abstraction layer. It manages authentication tokens with Fyers, establishes low-latency WebSocket data streams, and routes orders. OpenAlgo contains zero trading strategy rules.
* Strategy Engines (Decision Layer): Strategy logic resides entirely within the three independent strategy engines running inside a separate terminal multiplexer session (algo_sess0). Window 0 runs Options Momentum V4.0, Window 1 runs Cash Equity Intraday V1.0, and Window 2 runs Liquidity Sweep + VWAP.

This architectural separation guarantees that an engine crash, configuration adjustment, or mid-day recovery never disrupts live broker connectivity or invalidates the active WebSocket feed cache.

1.4 Execution Modes: Analyze Mode vs. Live Mode

The execution adapter enforces distinct order-routing mechanics depending on the selected operating environment:

* Analyze Mode (Paper Trading Execution): In Analyze Mode, automated systems cannot reliably use generic MARKET orders because broker sandbox environments frequently reject them due to quote-fetch latency. Instead, the adapter automatically converts market orders into marketable-buffer LIMIT orders. For a BUY order, the limit price is placed at +0.2\% above the validated live LTP; for a SELL order, it is placed at -0.2\% below the live LTP, with the final price strictly rounded to 0.05 tick increments. This guarantees instantaneous fill simulation without slippage distortions.
* Live Mode (Real Capital Execution): Live execution routes orders strictly as true MARKET orders (price_type="MARKET"), prioritizing immediate broker queue execution.

2. Engine 1: Options Momentum Engine (V4.0)

The Options Momentum Engine is engineered to capture high-velocity directional surges in index option premiums while completely insulating the trader from excessive capital drawdowns and rapid time decay (theta decay).

2.1 Business Goal and Index Rotation Framework

The business mandate of the Options Momentum Engine is to deploy a fixed single-lot capital outlay between ₹4,000 and ₹5,500 to capture a 1.5\text{x} to 2.0\text{x} return on risk during explosive index momentum expansions.

To achieve this without suffering from mid-week theta burn, the engine employs a Dynamic Index Rotation Model governed by a Minimum Days to Expiry (\text{MIN\_DTE} = 2) rule:

* The primary trading vehicle is SENSEX (BFO). The engine evaluates the nearest SENSEX contract; if its \text{DTE} \ge 2, it remains on SENSEX.
* If SENSEX contract expiry is within 2 days (\text{DTE} < 2), the engine automatically rotates its universe to NIFTY (NFO), provided NIFTY meets the \text{DTE} \ge 2 threshold.
* This rotation guarantees that trading occurs only when option deltas respond cleanly to underlying spot movement without rapid decay wiping out early gains.

2.2 Calendar Lot-Size Rollover Mechanics

To prevent contract mismatch errors during scheduled exchange lot-size revisions, the engine incorporates an automated calendar-aware rollover rule:

* For all contract expiries through December 31, 2026, the SENSEX lot size is fixed at 20.
* Starting on January 1, 2027, the engine automatically increments the SENSEX lot size to 25.
* The NIFTY lot size remains static at 65.

2.3 Capital Band Allocation and Order-Trigger Re-Check

Capital sizing is governed by a strict non-negotiable band:

* Standard Trading Sessions: Capital is restricted to ₹4,000 to ₹5,500 per lot. Pre-market screening evaluates 12 out-of-the-money (OTM) strikes to identify up to 4 eligible contracts with tight bid-ask spreads (\le 0.5\%).
* Expiry Sessions (\text{IS\_EXPIRY\_DAY} = \text{TRUE}): Due to lower premium pricing on expiry, the capital band automatically compresses to ₹1,500 to ₹2,500 per lot.
* Order-Trigger Live Re-Check: Option premiums can spike rapidly during momentum breaks. To prevent entering at unfavorable prices, the engine calculates \text{latest\_valid\_ltp} \times \text{quantity} immediately prior to order dispatch. If the premium has spiked such that the total capital requirement exceeds ₹5,500, the trade is immediately SKIPPED. The engine strictly forbids substituting an inferior, further OTM strike to fit the budget.

2.4 Entry Confluence Architecture (09:30–13:30 IST)

Entries are evaluated exclusively upon the close of 3-minute candles between 09:30 and 13:30 IST. An entry requires unanimous confirmation across four technical layers:

1. Strike-Chart VWAP Validation: The option premium must close above its own volume-weighted average price (\text{Close} > \text{Option VWAP}). Spot VWAP is insufficient; true option buyer dominance must be visible on the specific strike chart.
2. Exponential Moving Average (EMA) Alignment: The 9-period EMA must be above the 21-period EMA (9\text{ EMA} > 21\text{ EMA}), and the candle close must exceed the 9 EMA (\text{Close} > 9\text{ EMA}).
3. Anti-Chase Extension Guard: To prevent buying at the exhaustion point of a parabolic candle, the entry close must not exceed the 9 EMA by more than +8\%: \text{Close} \le 9\text{ EMA} \times 1.08
4. Bullish Body and Time-Calibrated Volume Surge: The candle must have closed positive (\text{Close} > \text{Open}), backed by a time-calibrated volume expansion:
  * Morning Window (09:30–11:00 IST): \text{Volume} \ge 1.3\text{x} of the 20-bar Volume SMA.
  * Midday Window (11:00–13:30 IST): \text{Volume} \ge 0.95\text{x} of the 20-bar Volume SMA.

2.5 Pre-Trade Daily Loss Headroom Mathematical Guard

Before an entry order is submitted, the engine evaluates whether executing the trade could cause the account to breach the daily loss ceiling of -₹1,200. The available buffer is governed by the following formula:

\text{Remaining Headroom} = |{-1200}| - \max(0, -\text{Daily P\&L}) - \text{Open Risk} - \text{Pending Risk}

An entry order is approved if and only if: \text{Remaining Headroom} \ge \text{Planned Full 1R Risk}

Where \text{Planned Full 1R Risk} = [(\text{Entry Price} - \text{Initial Stop-Loss}) \times \text{Quantity}] + \text{Estimated Charges \& Slippage}. If an order is rejected or cancelled by the broker, the reserved headroom is immediately released back to the system.

2.6 Stop-Loss, Trailing Ladders, and Daily Caps

Risk mitigation during active trades follows a structured ladder:

* Initial Stop-Loss: Calculated as: \text{Initial SL} = \max\Big(\min(\text{Low}_{\text{last 3 candles}}, 21\text{ EMA}) - 0.50, \text{Entry} \times 0.75\Big) This enforces a hard maximum loss cap of 25\% of premium value.
* Stage 1 (+1.5R Gain): Stop-loss is shifted to cost-adjusted breakeven (\text{Entry} + 0.30).
* Stage 2 (+2.0R Gain or +50% Premium Expansion): A minimum profit floor of +25\% is locked in. The trailing stop-loss ratchets upward using: \text{Trailing SL} = \min(\text{Low}_{\text{prev 2 candles}}, 9\text{ EMA} - 1.50)
* Exit Protections and Hard Targets: Climax wick protection activates above +25\% gain, and an absolute hard profit target executes at 2\text{x} (+100\%) gain.
* Daily Hard Limits: Maximum of 3 completed trades per day, a hard daily kill-switch at -₹1,200, and mandatory intraday MIS square-off at 15:15 IST.

3. Engine 2: Cash Equity Intraday Engine (V1.0)

The Cash Equity Intraday Engine operates on the high-liquidity universe of the Top 3 heavyweight Sensex-30 stocks. It captures clean intraday directional trends entirely free of option Greeks, premium decay, or volatility crush.

3.1 Business Goal and Pre-10:15 ATR Exhaustion Screening

The primary objective of the Cash Equity Engine is to capture systematic intraday stock trends under a strict risk ceiling of ₹400 fixed risk per trade and a maximum notional position cap of ₹25,000.

Pre-market and opening scanning evaluates the Sensex-30 universe based on market breadth metrics (|\text{Average Move}| \ge 0.30\%, spread \le 0.10\%, LTP \le ₹5,000, and individual stock move \ge \pm 0.80\%).

A key innovation in the screener is the Pre-10:15 ATR Exhaustion Filter:

* The scanner calculates each stock's 14-day Average True Range (ATR).
* If a stock has already expanded by more than 1.5\text{x} of its 14-day ATR prior to 10:15 IST, it is classified as exhausted and excluded from the trading list.
* This rule ensures the engine does not initiate late breakout entries into stocks that have already expended their daily statistical movement range.

3.2 The Strict IST Freeze Box (10:15:00 to 11:00:00 IST)

Between 10:15 and 11:00 IST, the market frequently enters a multi-directional consolidation phase. The engine harnesses this by establishing a non-discretionary volatility range known as the Freeze Box:

* The Base High and Base Low are determined strictly from completed 3-minute candles whose timestamps fall within 10:15:00 \le \text{candle\_timestamp} < 11:00:00 \text{ IST}.
* The system relies exclusively on candle exchange timestamps rather than local system wall-clock processing time, preventing data arrival latency from skewing boundaries.
* At exactly 11:00:00 IST, the Freeze Box is permanently locked. Late, out-of-order, or duplicate ticks cannot mutate these boundary coordinates.
* If the engine is restarted after 11:00 IST, it reconstructs the Freeze Box from historical bars; if fewer than 10 valid bars are available, the failure is logged and all dependent entries are blocked.

3.3 Bi-Directional Breakout Entries (11:00 to 13:30 IST)

Beginning at 11:00 IST, the engine evaluates breakouts in both directions:

* LONG Breakout Criteria:
  1. The 3-minute candle close must exceed the Base High: \text{Close} > \text{Base High}.
  2. The close must be above the Session VWAP: \text{Close} > \text{Session VWAP}.
  3. Anti-Chase Guard: \text{Close} \le \text{Base High} \times 1.015 (maximum +1.5\% extension).
  4. Volume Confirmation: \text{Volume} \ge 1.2\text{x} of the 20-bar Volume SMA.
* SHORT Breakdown Criteria:
  1. The 3-minute candle close must fall below the Base Low: \text{Close} < \text{Base Low}.
  2. The close must be below the Session VWAP: \text{Close} < \text{Session VWAP}.
  3. Anti-Chase Guard: \text{Close} \ge \text{Base Low} \times 0.985 (maximum -1.5\% extension).
  4. Volume Confirmation: \text{Volume} \ge 1.2\text{x} of the 20-bar Volume SMA.

3.4 4-State Feed-Health State Machine and Verified Failsafe Exit

To protect equity trades from erroneous pricing data, every tracked symbol is governed by a dedicated 4-State Feed-Health Machine:

* FEED_LIVE: Ticks are arriving within normal latencies (age < 10 seconds). Order entries and trailing logic execute normally.
* FEED_STALE: Ticks show latency between 10 and 30 seconds. Real-time updates are flagged; new entries are blocked.
* FEED_DEAD: No valid ticks received for over 30 seconds. If an open position exists, the engine initiates a protective market liquidation.
* FEED_RECOVERING: Fresh ticks begin arriving; the engine validates tick consistency before returning to LIVE status.
* Verified Failsafe Exit: A failsafe liquidation is not marked closed simply upon sending an exit order. The engine queries the broker order status and confirms that net open position equals zero before writing the trade record.

3.5 Position Sizing and Trade Management

* Dynamic Sizing Formula: Position quantity balances risk per share against a total capital cap: \text{Quantity} = \min\left(\left\lfloor \frac{₹400}{\text{Risk per Share}} \right\rfloor, \left\lfloor \frac{₹25,000}{\text{Close Price}} \right\rfloor\right) Where \text{Risk per Share} = |\text{Close} - \text{Base Boundary}|, capped at a maximum of 0.8\% of stock value.
* Profit Trailing Ladder:
  * +1.5R: Stop-loss moves to Cost Breakeven.
  * +2.5R: Stop-loss locks in +1.0\text{R} minimum gain, then trails behind the 2-candle swing low/high and the 9 EMA.
  * +4.0R: Hard take-profit target triggers immediate exit.
* Daily Hard Limits: Maximum 2 completed trades per day, maximum 1 open position at any time, a daily loss kill-switch of -₹800, and mandatory MIS square-off at 15:10 IST.

4. Engine 3: 1-Lot Liquidity Sweep + VWAP Engine

The Liquidity Sweep + VWAP Engine targets market turning points where institutional stop-loss accumulation occurs across major historical and intraday inflection levels.

4.1 Business Goal and Pure Spot Sweep Framework

Retail breakout traders often place predictable stop-loss clusters directly above Previous Day Highs (PDH) and below Previous Day Lows (PDL). Institutional market participants sweep these levels to accumulate inventory before reversing price. The engine's objective is to capture these high-probability reversals with an asymmetrical 1:3 Risk-to-Reward ratio using a single-lot option contract.

A crucial design rule of this engine is that Index Spot charts have no real volume. Therefore, synthetic equal-weight spot VWAP indicators are entirely excluded. The engine evaluates liquidity sweeps purely on the underlying spot price levels:

* Morning Sweep Phase (09:30–11:30 IST): Evaluates sweeps of Previous Day High (PDH) and Previous Day Low (PDL).
* Afternoon Swing Phase (13:30–14:45 IST): Evaluates sweeps of Fractal Swing Highs (FSH) and Fractal Swing Lows (FSL) identified by 5-bar fractal structures formed between 09:30 and 13:30 IST.

4.2 Adaptive Sweep Reclaim Window

A sweep occurs when spot price penetrates beyond a key level and then promptly reverses back across it (a "reclaim"):

* Standard Reclaim: For standard level penetrations, the spot price must reclaim the level within 5 one-minute bars.
* Deep Penetration Reclaim: If the penetration exceeds the level by \ge 0.05\%, the market has undergone significant liquidity absorption. In this scenario, the engine dynamically widens the allowable reclaim window to 6 to 7 one-minute bars to accommodate slower institutional absorption.

4.3 Strike Selection and Real Option VWAP Validation

Once a spot sweep and reclaim are confirmed, the engine routes the trade through the option strike market:

* Directional Selection: A sweep and reclaim of PDL/FSL triggers a Call Option (CE); a sweep and reclaim of PDH/FSH triggers a Put Option (PE).
* Strike Criteria: Selects the closest-to-ATM option strike priced strictly within the ₹4,000 to ₹5,500 per lot capital band.
* Real Option VWAP Gate: Even if spot structure confirms a reclaim, the trade is rejected unless the option strike itself confirms buying demand: \text{Option Strike Close} > \text{Real Option VWAP} This ensures the trader does not buy an option undergoing premium divergence or seller dominance.

4.4 Feed Watchdogs and Risk Limits

* 30-Second WebSocket Watchdog: Tracks tick age per symbol during market hours (09:15–15:30 IST). If tick latency reaches \ge 30 seconds, the engine logs [FEED STALE], halts cache updates, executes controlled WebSocket resubscription, and falls back to a 60-second-guarded REST check.
* Risk Parameters:
  * Daily Kill-Switch: -₹1,200 maximum loss, 2 full stop-loss hits, or 3 total trades triggers an immediate DAILY_HALT.
  * Profit Trailing: Stop-loss moves to cost breakeven at +1.5\text{R}, and a hard profit target executes at 3.0\text{R}.
  * Square-Off: Mandatory hard exit at 15:15 IST.

5. Cross-Engine Comparative Synthesis & Risk Architecture

The three engines operate in distinct market regimes, providing a balanced, diversified intraday deployment across index options, large-cap equity trends, and mean-reverting liquidity sweeps.

5.1 Master Strategy Specification Matrix

The following analytical comparison establishes the exact operational parameters across the three engines:

Operational Parameter	Options Momentum (V4.0)	Cash Equity Intraday (V1.0)	Liquidity Sweep + VWAP
Asset Class / Market	SENSEX (BFO) / NIFTY (NFO)	Top 3 Sensex-30 Heavyweights (NSE)	SENSEX (BFO) / NIFTY (NFO)
Instrument Type	Index CE / PE Options	NSE MIS Cash Equity	Index CE / PE Options
Trading Universe Selection	Primary SENSEX; NIFTY if DTE < 2	Absolute average move \ge 0.30\%, move \ge \pm 0.8\%	Closest-to-ATM Index Strike
Capital Allocation / Sizing	₹4,000–₹5,500 / lot (1 lot)	Up to ₹25,000 MIS notional	₹4,000–₹5,500 / lot (1 lot)
Fixed Risk per Trade	Pre-trade 1R Headroom check	Fixed ₹400 risk (Max 0.8% SL)	1 Lot Structural SL (Max 2 full SLs)
Allowed Directionality	LONG Option Premium only	Bi-directional (LONG and SHORT)	LONG CE (on PDL) / PE (on PDH)
Key Technical Confluence	Strike VWAP + 9/21 EMA + Vol Surge	Freeze Box (10:15–11:00) + 1.2x Vol	Spot Sweep Reclaim + Strike VWAP
Observation Window	09:15–09:30 IST (3m Hydration)	09:15–10:15 IST (VWAP Hydration)	09:15–09:30 IST (Cooldown)
Primary Entry Window	09:30–13:30 IST	11:00–13:30 IST	09:30–11:30 & 13:30–14:45 IST
Breakeven Threshold	+1.5\text{R} (Shift to Entry + 0.30)	+1.5\text{R} (Shift to Cost BE)	+1.5\text{R} (Shift to Cost BE)
Profit Locking Threshold	+2.0\text{R} or +50\% (+25% Floor)	+2.5\text{R} (+1R Lock + 2-bar trail)	N/A (Direct trailing to target)
Hard Profit Target	2.0\text{x} Premium (+100%)	+4.0\text{R} Multiplier	3.0\text{R} Target
Intraday Square-Off Time	15:15 IST	15:10 IST	15:15 IST
Daily Trade & Loss Caps	Max 3 trades; -₹1,200 Daily Cap	Max 2 trades; -₹800 Daily Cap	Max 3 trades; -₹1,200 Daily Cap

5.2 Mathematical Sizing & Capital Isolation

Risk across the entire architecture is sandboxed. A catastrophic failure or stop-out in one engine cannot contaminate or deplete capital allocated to another.

For cash equity, position size dynamically adjusts down as volatility widens: \text{Shares} = \min\left( \left\lfloor \frac{400}{\text{Entry} - \text{SL}} \right\rfloor, \left\lfloor \frac{25000}{\text{Price}} \right\rfloor \right)

For options, risk is strictly isolated to a single contract whose total cost cannot exceed the ₹5,500 ceiling, with an absolute maximum allowable stop-loss of 25\% of premium value.

6. Daily Operational Runbook & Terminal Navigation

Executing an automated system requires an unwavering operational routine. The daily schedule establishes exact checkpoints from pre-market setup to post-market audit.

The chronological operational sequence proceeds as follows:

* 09:05 IST: OpenAlgo Gateway Boot and Fyers Auth (session: openalgo).
* 09:10 IST: Pre-Flight Verification and Morning Master Launch.
* 09:15 IST: Initial Market Observation (Data Hydration and Zero Manual Trades).
* 09:30 IST: Options Momentum and Liquidity Morning Windows Open.
* 10:15 IST: Cash Equity Freeze Box Construction Begins.
* 11:00 IST: Freeze Box Locks; Cash Equity Breakout Window Opens.
* 13:30 IST: Morning Windows Close; Afternoon Liquidity Swing Window Opens.
* 14:45 IST: All New Strategy Entries Terminate.
* 15:10 IST: Cash Equity MIS Square-Off.
* 15:15 IST: Options and Liquidity MIS Square-Off.
* 15:20 IST: End-of-Day Audit and Engine Session Shutdown.

6.1 Step 1 — 09:05 AM IST: OpenAlgo Gateway Initialization

The OpenAlgo gateway must be started in its own dedicated, isolated tmux session (openalgo). This ensures that any subsequent maintenance on the trading engine session (algo_sess0) does not drop the broker connection.

1. Launch the gateway process:

date
tmux kill-session -t openalgo 2>/dev/null || true
tmux new-session -d -s openalgo -c ~/trading-projects/openalgo "source venv/bin/activate && python3 app.py; exec bash"
tmux attach -t openalgo


1. Verify that the terminal displays: Running on http://localhost:5000.
2. Open http://localhost:5000 in the browser, complete Fyers login authentication, and verify that Analyze Mode (for paper trading) is selected.
3. Safely detach from the gateway session by pressing Ctrl+B, followed by D.

6.2 Step 2 — 09:10 to 09:15 AM IST: Pre-Flight Checks & Morning Launch

1. Execute pre-flight validation if updates or code changes occurred:

cd ~/trading-projects/option-trailing-algo && source venv/bin/activate
python3 engines/liquidity_vwap/forward_test_runner.py
python3 morning_launch.py --dry-run


1. Execute the primary master launch command:

cd ~/trading-projects/option-trailing-algo && source venv/bin/activate
python3 morning_launch.py --attach


Master Launch Automated Workflow:

  * Runs the Equity Screener (1 batched 30-stock multiquotes call).
  * Pauses 1.5 seconds, then runs the Options Momentum Screener (spot query + batched 12-strike multiquotes call).
  * Generates and writes daily_targets.json.
  * Pauses 5.0 seconds, then launches all enabled engines inside tmux session algo_sess0 with a 2.0-second stagger between windows.
  * Terminal automatically attaches to algo_sess0.
6.3 Step 3 — 09:15 to 09:30 AM IST: Initial Observation Period

During the first 15 minutes of live trading, no manual or forced entries are permitted:

* Options Momentum: Hydrates and verifies initial 3-minute candle data.
* Cash Equity: Hydrates session VWAP and awaits its 10:15 IST Freeze Box window.
* Liquidity Sweep: Enforces an opening cooldown while mapping overnight levels.

6.4 tmux Terminal Masterclass: Control & Navigation

The terminal multiplexer (tmux) keeps engines running continuously in the background even if terminal windows or SSH connections close.

* Primary Session Separation:
  * openalgo: Houses the broker connection gateway.
  * algo_sess0: Houses the three strategy engine windows.
* Window Navigation Inside algo_sess0:
  * Press Ctrl+B, then 0: Switch to Options Momentum window (options).
  * Press Ctrl+B, then 1: Switch to Cash Equity window (equity).
  * Press Ctrl+B, then 2: Switch to Liquidity Sweep window (liq_vwap).
  * Press Ctrl+B, then n: Advance to the next window.
* Safe Session Detach:
  * Press Ctrl+B, then D: Detaches cleanly. Engines continue running uninterrupted.
* Headless Pane Monitoring (Inspect logs without attaching):

tmux capture-pane -pt algo_sess0:options -S -60
tmux capture-pane -pt algo_sess0:equity -S -60
tmux capture-pane -pt algo_sess0:liq_vwap -S -60


* Process Interrupt vs. Session Kill:
  * Ctrl+C: Terminates only the active foreground process in the currently focused window.
  * tmux kill-session -t algo_sess0: Terminates all engines in the session simultaneously.

7. System Failsafes, Watchdogs & Mid-Day Recovery Protocols

Operational mastery requires knowing how the system handles rate limits, data stalls, and mid-session component restarts without creating duplicate orders.

7.1 Fyers REST Rate-Limit Protection & 429 Cooldown

To prevent broker API throttling (HTTP 429 Too Many Requests), the adapter implements defensive communication rules:

* WebSocket Priority: Live market quotes are obtained exclusively from the local OpenAlgo WebSocket cache without invoking REST endpoints.
* Single REST Probe Limit: If a WebSocket cache miss occurs or data is older than 30 seconds, the adapter executes a maximum of 1 REST probe.
* Global 60-Second Cooldown: If the REST probe fails or returns an invalid price (\text{LTP} \le 0), a global 60-second cooldown is enforced. All REST history polling and quote fetches pause immediately. Engines fall back to passive WebSocket cache monitoring.
* Handling [FEED PAUSED - 429 COOLDOWN]: When this log appears, operators must not restart engines. The system is operating normally by protecting the API connection. Allow the 60-second timer to expire naturally while WebSocket ticks resume.

7.2 Non-Disruptive Mid-Day Recovery Commands

If an engine crashes or a window is closed mid-day, executing python3 morning_launch.py --attach is strictly prohibited because it will terminate and recreate algo_sess0, destroying active state in surviving engines. Instead, use non-disruptive flags:

* Scenario A: Only the Liquidity Sweep Engine is Missing:

cd ~/trading-projects/option-trailing-algo && source venv/bin/activate
python3 morning_launch.py --liq-vwap-only


* Scenario B: Restoring Missing Windows in algo_sess0 Without Killing Active Ones:

python3 morning_launch.py --no-restart


* Scenario C: Running Liquidity Sweep Manually with Cached Levels:

python3 engines/liquidity_vwap/live_runner.py --auto --pdh 84286.18 --pdl 83208.33 --skip-history


7.3 End-of-Day (EOD) Audit Protocol (03:20 PM IST)

At 03:20 PM IST, the operator must execute an audit across three primary log files:

1. Inspect Log Records:

cat v3_paper_trades_log.csv
cat equity_paper_trades_log.csv
tail -n 30 logs/liquidity_vwap_telemetry.jsonl


1. Reconciliation Audit Checklist:
  * Verify on http://localhost:5000 that broker net open positions equal zero.
  * Confirm that all stop-loss, breakeven, and target fills reconcile with recorded telemetry.
  * Ensure daily trade limits (3 for Options, 2 for Equity, 3 for Liquidity) were strictly respected.
  * Verify that daily loss kill-switches were never breached.
2. Engine Shutdown: Once flat positions are verified, cleanly terminate the engine session:

tmux kill-session -t algo_sess0


8. Structural Knowledge Map (System Architecture Mind Map)

This hierarchical knowledge map illustrates the structural relationships, data streams, and risk barriers governing the entire setup.

* 1. Infrastructure & Gateway Layer
  * OpenAlgo Gateway: Port 5000, dedicated openalgo tmux session.
  * Broker Interface: Fyers API authentication, live WebSocket streaming, and REST multiquotes.
  * Execution Modes:
    * Analyze Mode: Marketable Buffer LIMIT (BUY +0.2\%, SELL -0.2\%, rounded to 0.05 ticks).
    * Live Mode: True MARKET orders.
* 2. Multi-Engine Strategy Layer (algo_sess0)
  * Engine 1: Options Momentum (V4.0, Window 0)
    * Capital Band: ₹4,000–₹5,500/lot (order trigger live re-check).
    * Index Rotation: Primary SENSEX, rotate to NIFTY when \text{DTE} < 2.
    * Calendar Rollover: SENSEX lot size 20 (through Dec 2026), 25 (from Jan 2027).
    * Confluence Gate: Strike VWAP, 9/21 EMA, +8\% Anti-Chase, Volume Surge (1.3\text{x} / 0.95\text{x}).
    * Risk Ceiling: Pre-trade 1R Headroom guard, -₹1,200 Daily Cap, 3 trades max.
  * Engine 2: Cash Equity Intraday (V1.0, Window 1)
    * Scanning Universe: Top 3 Sensex-30 movers filtered by \le 1.5\text{x} 14-day ATR pre-10:15.
    * Structure: Strict IST Freeze Box (10:15 to 11:00 IST candle timestamp lock).
    * Breakout Execution: Bi-directional LONG and SHORT above/below Base bounds with 1.2\text{x} volume.
    * Safety: 4-State Feed Machine (LIVE, STALE, RECOVERING, DEAD) and verified net-zero exit.
    * Position Sizing: Fixed ₹400 risk per trade, max ₹25,000 notional, -₹800 Daily Cap.
  * Engine 3: Liquidity Sweep + VWAP (1-Lot, Window 2)
    * Price Levels: Pure Spot Sweeps of PDH/PDL (09:30–11:30) and FSH/FSL (13:30–14:45).
    * Adaptive Reclaim: 5 one-minute bars standard; 6–7 bars if penetration \ge 0.05\%.
    * Strike Gate: Closest-to-ATM in ₹4,000–₹5,500 band with Real Strike Option VWAP.
    * Safety: 30-second WebSocket watchdog, -₹1,200 Daily Cap / 2 full SL hits.
* 3. Operational Schedule & Workflow
  * 09:05 AM: Gateway initialization and broker authentication.
  * 09:10 AM: Pre-flight dry run and master launch.
  * 09:15–09:30 AM: Initial observation and data hydration.
  * Market Hours: Active strategy windows and headless pane health monitoring.
  * 03:20 PM: 3-Log reconciliation audit and clean engine shutdown.
* 4. Safeguards & Recovery Matrix
  * API Rate Protection: 1 REST probe limit, global 60-second cooldown.
  * Non-Disruptive Recovery: --liq-vwap-only and --no-restart commands.
  * Verified Failsafe Exit: Strict broker net position = 0 validation.

9. Core Knowledge Flashcards (Quick Recall Cards)

These 30 flashcards isolate essential operational parameters, formulas, and troubleshooting steps into rapid-recall memory prompts.

Category 1: Parameters, Sizing & Calendar Rules

* Card 1 — Options Capital Band: What is the standard capital allocation per lot for Options Momentum?
Answer: ₹4,000 to ₹5,500 per lot (compresses to ₹1,500 to ₹2,500 on Expiry Days).
* Card 2 — Capital Spike Guard: What happens if an option premium spikes above ₹5,500 right before order placement?
Answer: The trade is completely skipped. Substituting a further OTM strike is strictly forbidden.
* Card 3 — SENSEX Calendar Rollover: How does the SENSEX contract lot size adjust over time?
Answer: Fixed at 20 through December 31, 2026; automatically switches to 25 starting January 1, 2027.
* Card 4 — Index Rotation Trigger: Under what condition does Options Momentum rotate from SENSEX to NIFTY?
Answer: When nearest SENSEX expiry has \text{DTE} < 2, provided NIFTY has \text{DTE} \ge 2.
* Card 5 — Cash Equity Notional and Risk: What are the capital and risk ceilings for the Cash Equity engine?
Answer: Maximum ₹25,000 notional MIS position; fixed ₹400 risk per trade (stop-loss capped at 0.8\%).
* Card 6 — Cash Equity ATR Filter: Why does the equity screener reject stocks with moves > 1.5\text{x} 14-day ATR pre-10:15?
Answer: To avoid buying over-extended, exhausted stocks that have already consumed their statistical intraday range.
* Card 7 — Strike VWAP vs Spot VWAP: On which chart must Option VWAP be validated for Options Momentum?
Answer: Directly on the specific strike chart (\text{Close} > \text{Option VWAP}), not on the index spot chart.
* Card 8 — Anti-Chase Extension Cap: What is the maximum allowable distance from the 9 EMA for an options entry?
Answer: \text{Close} \le 9\text{ EMA} \times 1.08 (+8\% maximum extension).

Category 2: Execution Windows & Timings

* Card 9 — Morning Noise Window: What occurs between 09:15 and 09:30 IST across all engines?
Answer: Initial observation, cooldown, and 3-minute candle hydration. Zero trades are permitted.
* Card 10 — Options Entry Windows: What are the operating windows and volume requirements for Options Momentum?
Answer: 09:30–11:00 IST (\ge 1.3\text{x} Vol SMA) and 11:00–13:30 IST (\ge 0.95\text{x} Vol SMA).
* Card 11 — Freeze Box Construction: What are the exact time boundaries of the Cash Equity Freeze Box?
Answer: Formed strictly from 3-minute candles with timestamps between 10:15:00 \le \text{candle\_ts} < 11:00:00\text{ IST}.
* Card 12 — Freeze Box Lock: What happens at exactly 11:00:00 IST in the Cash Equity engine?
Answer: The Freeze Box bounds (Base High / Base Low) are locked permanently; no late ticks can alter them.
* Card 13 — Cash Equity Entry Window: When is Cash Equity permitted to execute breakout trades?
Answer: Between 11:00:00 and 13:30:00 IST.
* Card 14 — Liquidity Sweep Morning Window: What levels are evaluated for sweeps between 09:30 and 11:30 IST?
Answer: Previous Day High (PDH) and Previous Day Low (PDL).
* Card 15 — Liquidity Sweep Afternoon Window: What levels are evaluated for sweeps between 13:30 and 14:45 IST?
Answer: Fractal Swing Highs (FSH) and Fractal Swing Lows (FSL) formed between 09:30 and 13:30 IST.
* Card 16 — Mandatory MIS Square-Off Timings: What are the intraday square-off times for all three engines?
Answer: 15:10 IST for Cash Equity; 15:15 IST for Options Momentum and Liquidity Sweep.

Category 3: Risk Controls, Formulas & Kill-Switches

* Card 17 — Options Headroom Formula: State the pre-trade daily loss headroom mathematical formula.
Answer: \text{Headroom} = |{-1200}| - \max(0, -\text{Daily P\&L}) - \text{Open Risk} - \text{Pending Risk}.
* Card 18 — Options Initial Stop-Loss: How is the initial stop-loss set for Options Momentum?
Answer: \max(\min(\text{Low}_{\text{last 3 candles}}, 21\text{ EMA}) - 0.50, \text{Entry} \times 0.75) (25\% max loss cap).
* Card 19 — Options Profit Locking: What happens when an Options Momentum trade gains +2.0\text{R} or +50\%?
Answer: A minimum profit floor of +25\% is locked; stop-loss trails behind the 2-candle low and 9 EMA.
* Card 20 — Cash Equity Daily Limits: What are the daily trade count and loss limits for Cash Equity?
Answer: Maximum 2 completed trades per day and a hard kill-switch at -₹800.
* Card 21 — Liquidity Sweep Adaptive Reclaim: When does the reclaim window extend from 5 bars to 6–7 bars?
Answer: When spot price penetration beyond the swept level is \ge 0.05\%.
* Card 22 — Liquidity Engine Kill-Switch: What triggers an immediate DAILY_HALT in the Liquidity engine?
Answer: 2 full stop-loss hits, a daily loss of -₹1,200, or 3 completed trades.
* Card 23 — Analyze Mode Buffer: What limit order buffer is applied during Analyze Mode order execution?
Answer: +0.2\% for BUY orders, -0.2\% for SELL orders, rounded to 0.05 tick increments.

Category 4: Operations, tmux & Troubleshooting

* Card 24 — tmux Session Separation: Which two isolated tmux sessions must exist during daily operations?
Answer: openalgo (broker gateway) and algo_sess0 (strategy engines).
* Card 25 — Safe Detach Shortcut: What keystroke safely detaches from a tmux session without stopping processes?
Answer: Press Ctrl+B, release, then press D.
* Card 26 — Headless Log Capture: How can an operator read the last 60 lines of the options engine without attaching?
Answer: tmux capture-pane -pt algo_sess0:options -S -60.
* Card 27 — Mid-Day Relaunch Hazard: Why should morning_launch.py --attach never be run mid-day?
Answer: It terminates and recreates algo_sess0, wiping out active state and positions in running engines.
* Card 28 — Missing Liquidity Engine Recovery: How do you launch only the Liquidity engine without touching others?
Answer: python3 morning_launch.py --liq-vwap-only.
* Card 29 — Missing Windows Recovery: How do you add missing engine windows without restarting existing ones?
Answer: python3 morning_launch.py --no-restart.
* Card 30 — 429 Cooldown Protocol: What should an operator do if logs display [FEED PAUSED - 429 COOLDOWN]?
Answer: Do not restart or send manual orders; allow the 60-second cooldown to expire while WebSocket cache updates.

10. Dual-Track Examination & Scenario Case Studies

This examination is divided into two sections: Section A evaluates foundational comprehension for beginners, while Section B tests operational decision-making during complex live incidents for professionals.

Section A: Beginner Foundation Examination

Questions

1. Explain the architectural difference between the OpenAlgo Gateway and the strategy engines. Why are they kept in separate terminal sessions?
2. Why does the system enforce an observation and cooldown period between 09:15 and 09:30 IST instead of trading immediately at the open?
3. What is the difference between how orders are placed in Analyze Mode versus Live Mode?
4. In the Options Momentum Engine, why does the system evaluate Strike-Chart VWAP rather than Index Spot VWAP?
5. What does the operational mindset "No Trade is a Normal Valid Outcome" mean?

Answer Key & Explanations

1. Gateway vs. Engine Separation: OpenAlgo manages API connectivity, authentication, and data feeds from the broker, while strategy engines contain the decision rules and risk logic. Isolating them in separate tmux sessions (openalgo vs algo_sess0) ensures that if an engine experiences an unhandled exception or requires a configuration restart, the broker connection and WebSocket feed remain active and unaffected.
2. 09:15–09:30 IST Cooldown: Market open is dominated by overnight order settlement, high volatility, wide spreads, and institutional rebalancing. Enforcing a 15-minute cooldown allows market data to hydrate, 3-minute candles to establish valid statistical structures, and spreads to normalize, protecting capital from morning noise.
3. Analyze vs. Live Execution: In Analyze Mode, the adapter routes orders as marketable-buffer LIMIT orders (+0.2\% for BUY, -0.2\% for SELL, rounded to 0.05 ticks) to avoid broker sandbox quote-fetch rejections. In Live Mode, orders are routed strictly as true MARKET orders to ensure immediate execution.
4. Strike VWAP vs Spot VWAP: An index spot price chart has no direct traded volume (it is an index calculation). Furthermore, option premiums can diverge from underlying spot moves due to implied volatility changes and institutional option positioning. Evaluating VWAP directly on the strike chart confirms genuine buyer aggression on the specific contract being traded.
5. No Trade as a Valid Outcome: Algorithmic trading requires strict statistical edge. On days where market volatility is choppy, volume is insufficient, or technical confluence does not align, the system deliberately executes zero trades. Operators must view zero trades as successful capital preservation, never as a system malfunction requiring forced intervention.

Section B: Professional Incident & Scenario Case Studies

Scenario 1: The Pre-Trade Headroom Calculation

Incident: At 11:15 IST, the Options Momentum Engine records a realized Daily P&L of -₹700 from one earlier stop-out. No other positions are open, and no pending orders exist. A valid 3-minute bullish confluence trigger fires on a SENSEX Call option strike. The current LTP is ₹240, and the initial calculated stop-loss is ₹210. SENSEX lot size is 20. Estimated slippage and transaction charges are ₹50.
Question: Will the engine submit this entry order? Provide the exact mathematical proof using the documented headroom formula.

Operational Solution:

1. Calculate Planned 1R Risk: \text{Risk per Share} = ₹240 - ₹210 = ₹30 \text{Contract Risk} = ₹30 \times 20 = ₹600 \text{Planned Full 1R Risk} = ₹600 + ₹50 = ₹650
2. Calculate Remaining Headroom: \text{Daily Limit} = -₹1,200 \implies |{-1200}| = 1200 \text{Daily Loss} = \max(0, -(-700)) = 700 \text{Open Risk} = 0, \quad \text{Pending Risk} = 0 \text{Remaining Headroom} = 1200 - 700 - 0 - 0 = ₹500
3. Gate Evaluation: \text{Remaining Headroom (₹500)} < \text{Planned Full 1R Risk (₹650)} Verdict: The order is REJECTED at the pre-trade gate. The trade is skipped because executing a ₹650 risk trade with only ₹500 of allowable loss headroom would risk breaching the -₹1,200 daily hard cap.

Scenario 2: Mid-Day Window Loss and Non-Disruptive Recovery

Incident: At 11:45 IST, an operator runs ./status.sh and discovers that while openalgo, algo_sess0:options, and algo_sess0:equity are running normally, window 2 (algo_sess0:liq_vwap) is completely missing. An open trade is currently active in the Options Momentum engine. The operator considers running python3 morning_launch.py --attach.
Question: What would happen if the operator runs morning_launch.py --attach? What is the correct, non-disruptive procedure to restore the missing engine?

Operational Solution:

1. Hazard Analysis: Running morning_launch.py --attach mid-day is dangerous because the master launcher script is designed to terminate and rebuild algo_sess0. Doing so would forcefully terminate the active Options Momentum process, dropping the running trade's state, orphaning active orders, and potentially leaving an unmonitored open position with the broker.
2. Correct Recovery Procedure:
  * Step 1: In an active terminal with the virtual environment activated, execute the dedicated isolated launch flag:

cd ~/trading-projects/option-trailing-algo && source venv/bin/activate
python3 morning_launch.py --liq-vwap-only


  * Step 2: Alternatively, if multiple windows need reconstruction without touching active processes, run:
python3 morning_launch.py --no-restart


  * Step 3: Verify using tmux list-windows -t algo_sess0 that liq_vwap has been restored while window 0 (options) remained uninterrupted.
Scenario 3: Fyers 429 Rate-Limit Cooldown During Active Monitoring

Incident: At 12:10 IST, the operator inspects the Cash Equity engine pane via tmux capture-pane -pt algo_sess0:equity -S -60 and observes the message: [FEED PAUSED - 429 COOLDOWN]. The operator is concerned that an open equity position is untracked and considers immediately pressing Ctrl+C to restart the engine.
Question: Explain the internal mechanism of the 60-second cooldown. Is the position unmonitored? What is the mandatory protocol for the operator?

Operational Solution:

1. Internal Mechanism: The [FEED PAUSED - 429 COOLDOWN] message indicates that a REST quote probe failed or encountered API rate limits. The adapter automatically triggered a global 60-second timer (_rate_limit_until). During this period, heavy REST polling is suspended to protect the API key from being blocked by the broker.
2. Monitoring State: The engine is not blind or frozen. While REST requests are paused, the engine continues to receive passive market data via the local OpenAlgo WebSocket cache. For monitoring purposes, the adapter permits quotes with a latency under 10 seconds. Furthermore, the Liquidity runner executes passive 5-second WebSocket tick checks to keep process threads alive.
3. Mandatory Operator Protocol:
  * Do NOT press Ctrl+C or restart the engine. A manual restart would issue immediate fresh REST calls during launch screening, exacerbating the 429 block.
  * Do not place manual orders based on stale prices.
  * Allow the 60-second cooldown window to elapse naturally.
  * Monitor incoming ticks via tmux capture-pane until fresh WebSocket ticks confirm that the feed status has returned to FEED_LIVE.

Scenario 4: The 4-State Dead-Feed Exit Execution

Incident: At 12:45 IST, a network disconnect causes market ticks for a stock held in Cash Equity to stop arriving entirely. Exchange timestamps stall, and local tick latency surpasses 35 seconds.
Question: Trace the exact transitions of the 4-State Feed-Health Machine. How does the engine handle the open position, and when is the trade officially marked closed?

Operational Solution:

1. State Machine Transitions:
  * At 0–10 seconds of latency: Symbol remains in FEED_LIVE.
  * At 10 seconds of latency: Machine transitions to FEED_STALE. New trade entries are blocked; log alerts are emitted.
  * At 30 seconds of latency: Machine transitions to FEED_DEAD.
2. Protective Liquidation:
  * Upon confirming FEED_DEAD with an open position, the engine immediately initiates a protective market exit order to liquidate the position before unmonitored adverse price moves occur.
3. Verified Failsafe Exit:
  * The engine does not assume the position is closed merely because an exit order was dispatched.
  * It enters a verification loop, querying broker order status and validating that the account net open position for that symbol equals 0.
  * Only after zero net exposure is confirmed by the broker does the engine write the completed trade record to equity_paper_trades_log.csv and mark the lifecycle as closed.
