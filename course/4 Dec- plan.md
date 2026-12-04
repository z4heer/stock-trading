## Plan
Current status across **Phase 1** (live right now) and **Phase 2** (queued next):

---

### 1. Where Things Stand Right Now (`10:45 AM` IST, Dec 4, 2026)

* **Phase 1 (`Cash Equity Liquidity Sweep V2.1` + `engines/common/`) — LIVE IN PAPER/ANALYZE MODE:**
* Running right now on branch `feat/equity-liquidity-sweep` (`algo_sess0:2`).
* **Validation progress:** Unit tests (`42/42`) and `MODE=SIMULATION` passed yesterday; today is **Day 1 of the 3–5 day Paper Mode forward-test batch** before merging `feat/equity-liquidity-sweep` $\rightarrow$ `dev`.
* **One minor Phase 1 telemetry polish queued for EOD (`15:20` IST):** Deduplicating repeated `MSS_INVALIDATED` JSONL lines per level/direction transition (and recording `state: "HUNTING_SETUP"` accurately when no sweep was armed) so `logs/equity_sweep_telemetry.jsonl` stays crisp.


* **Phase 2 (`options_momentum` + `liquidity_vwap` + `status.sh` Alignment) — NOT STARTED YET (Pending Phase 1 Batch Gate):**
* Intentionally held back so `options_momentum` and `liquidity_vwap` remain on their proven `c480201` baseline while Equity V2.1 proves itself over 3–5 sessions.



---

### 2. Complete Phase 2 Implementation Plan (Exact Scope & File List)

Once `feat/equity-liquidity-sweep` completes **3–5 clean Paper Mode sessions** and merges into `dev`, we cut `feat/phase2-engine-alignment` from `dev` and execute these four workstreams:

#### A. `engines/liquidity_vwap/` (`models.py`, `liquidity_tracker.py`, `engine.py`, `live_runner.py`)

1. **Canonical 7-State & Unified JSONL Schema:** Map internal states onto `engines/common/lifecycle.py` (`EnginePhase` + `EngineSubstate`) and write standardized `Asia/Kolkata` JSONL rows (`ts`, `mode`, `engine`, `state`, `substate`, `event`, `symbol`, `direction`, `daily_pnl`, `reject_reason`, `mfe_r`, `mae_r`, `pnl_net`).
2. **Real Net-P&L Accounting:** Deduct `ESTIMATED_CHARGES_PER_TRADE` (`₹55.00`/round-trip, matching `options_momentum`) when computing `pnl_net` and `daily_pnl` instead of logging gross P&L as net.
3. **Restart Trade-Counter Bug Fix:** Enforce `self.trade_counter < max_daily_trades` in `on_1m_bar` (currently checks `len(self.closed_positions)`, which resets on mid-day restarts).
4. **Max-Sweep Guard & MSS Level Pruning:** Enforce `max_sweep` during `_evaluate_1m_confirmation` and prune stale opposite-side `FSH`/`FSL` levels whenever spot prints a confirmed MSS break at the **`13:30` IST** handover.
5. **Shared `FeedHealthMachine` Migration:** Replace standalone `FeedHealthWatchdog` with `engines/common/feed_health.py` (`60.0s` REST cooldown, cross-process `logs/rest_rate_limit_lock.json`, and `_verify_protective_exit`).

#### B. `engines/options_momentum/` (`engine.py`, `screener.py`)

1. **Canonical 7-State Telemetry & Explicit IST Clocks:** Emit unified `logs/v3_telemetry.jsonl` alongside `v3_paper_trades_log.csv` and replace naive `datetime.now()` calls with `ZoneInfo("Asia/Kolkata")`.
2. **Time-Windowed Mid-Session MSS Reassessment (`10:00` & `11:30` IST):**
* Currently, morning strike selection locks `CE` or `PE` for the entire session.
* Add a **cool-down-gated directional reassessment check** at **`10:00` IST** (post-open stabilization) and **`11:30` IST** (midday inflection) *only when `in_trade == False*`: if spot breaks confirmed intraday `FSH`/`FSL` + crosses `Spot VWAP` + Sensex-30 breadth flips sign (reading `logs/market_regime_state.json`), execute **1** rate-limit-safe re-screen to unsubscribe stale strikes and subscribe opposite-side (`CE ↔ PE`) strikes inside `[₹4,000, ₹5,500]/lot`.


3. **Unified `FeedHealthMachine` & Verified Exits:** Replace the simple counter (`10`) and unverified market exit with `engines/common/feed_health.py` + `_verify_protective_exit` (`orderbook` + `positionbook`) on all exits.

#### C. `status.sh` & Unified Diagnostics

1. **Single-Parser JSONL Summary:** Update `status.sh` to parse `logs/v3_telemetry.jsonl`, `logs/equity_sweep_telemetry.jsonl`, and `logs/liquidity_vwap_telemetry.jsonl` uniformly (with backward-compatible fallback for older `pnl` fields and legacy CSV logs).

#### D. Phase 2 Regression & Simulation Suite

1. Add `tests/test_phase2_alignment.py` covering `liq_vwap` net-charge deduction, restart `trade_counter` enforcement, `options_momentum` `10:00`/`11:30` IST `CE ↔ PE` MSS rotation (blocked when `in_trade == True` or `429`-locked), and `status.sh` unified JSONL parsing.

---

### 3. Immediate Timeline

| Milestone | Target Window | Action |
| --- | --- | --- |
| **Day 1 Equity V2.1 Forward Test** | **Today (`10:45 – 15:15` IST)** | Monitor `INFY` (currently in `SETUP_ARMED` on `FSL_0954` at `₹1170.20`) and afternoon `liq_vwap` (`13:30–14:45` IST). |
| **EOD Telemetry Polish** | **Today (`15:20` IST)** | Deduplicate `MSS_INVALIDATED` logging in `engines/equity_intraday/engine.py` on `feat/equity-liquidity-sweep`. |
| **Phase 1 Batch Validation** | **Days 2–4 (Next 2–4 Sessions)** | Complete 3–5 clean Paper Mode sessions on `feat/equity-liquidity-sweep`, then merge into `dev`. |
| **Phase 2 Kickoff** | **After Phase 1 Merge to `dev**` | Cut `feat/phase2-engine-alignment` and implement the 4 workstreams above. |
---

### 1. Commit Phase 1 Right Now (Before Tomorrow Morning)

Run these three commands to lock Phase 1 onto `feat/equity-liquidity-sweep` (leaving `dev` @ `c480201` and `main` @ `b51598e` untouched):

```bash
cd ~/trading-projects/option-trailing-algo
git add engines/common/ broker_adapter.py config.py morning_launch.py engines/equity_intraday/ tests/test_equity_sweep_v2.py
git commit -m "feat(equity): implement Cash Equity Liquidity Sweep V2.1 and shared lifecycle/feed primitives"
git log -n 2 --oneline

```

---

### 2. Complete Master Plan Agreed Across You, Gemini & Antigravity

#### Architectural & Governance Rules

* **Branch & Mode Discipline:** Run **3–5 clean Paper / Analyze Mode forward-testing sessions** on `feat/equity-liquidity-sweep` before merging into `dev` (and keep `main` untouched until `dev` batch validation is explicitly approved).
* **Unified 7-State Engine Lifecycle:** `PRE_MARKET_INIT` $\rightarrow$ `STRUCTURE_OBSERVE` $\rightarrow$ `HUNTING_SETUP` $\rightarrow$ `SETUP_ARMED` $\rightarrow$ `PRE_TRADE_GATE` $\rightarrow$ `IN_POSITION` $\rightarrow$ `SESSION_HANDOVER`.
* **Shared Safety Infrastructure (`engines/common/`):**
* `FeedHealthMachine`: `15.0s` stale threshold, `35.0s` dead timeout, `60.0s` REST recovery cooldown, `allow_rest=False` during normal passive WebSocket streaming, cross-process `logs/rest_rate_limit_lock.json`, and `429`-safe `_verify_protective_exit` (`orderbook` + `positionbook`).
* `TelemetryWriter`: Standardized `Asia/Kolkata` JSONL schema (`ts`, `mode`, `engine`, `state`, `substate`, `event`, `symbol`, `direction`, `daily_pnl`, `reject_reason`, `mfe_r`, `mae_r`, `pnl_net`).



#### Phase 1 — Cash Equity Liquidity Sweep V2.1 (Implemented Today on `feat/equity-liquidity-sweep`)

* **Pre-Market Screening (`09:08–09:14` IST):** Regime-agnostic Top-4 Sensex-30 selection via single-batch `multiquotes` (`LTP <= ₹5,000`, `|Open - Prev_Close| <= 1.50%` post-pre-open equilibrium, spread `<= 0.10%`), lazy `logs/equity_atr_cache.json`, and Top-4 `PDH`/`PDL` cache (`logs/equity_pdh_pdl_cache.json`, `<= 4` REST calls).
* **Structural Mapping (`09:15–10:15` IST):** Lock `ORH`/`ORL` at `10:15:00` IST; track 5-bar fractal pivots (`FSH`/`FSL`) confirmed on bar `i+2` close; upgrade `<= 0.05%` double pivots to Tier-1 `EQH`/`EQL`; cluster Highs (`PDH/ORH/EQH/FSH`) separately from Lows (`PDL/ORL/EQL/FSL`) within `0.08%`; invalidate opposite setups (`MSS_INVALIDATED`) on `> 0.60%` extension close or `2` consecutive `3m` closes beyond Tier-1/2 on the VWAP-aligned side (`logs/market_regime_state.json`).
* **Sweep, Reclaim & Smart Entry (`10:15–13:15` IST):**
* Sweep depth `0.10%–0.60%` + Bar `0` (same-bar hammer) or Bars `1..4` reclaim across swept level + `Session VWAP` (`>= 1.0x` prior 20-bar Vol SMA) + Index Relative Strength gate (`NIFTY` non-adverse or stock outperformance `>= 0.15%`).
* Normal reclaim bars (`Body <= 1.2x` ATR & `VWAP ext <= 0.35%`) enter at `MARKET`; extended bars route via tick-clamped body-midpoint `(Open + Close) / 2` `LIMIT` (`2`-bar TTL, partial-fill safe).


* **Risk, Sizing & Adaptive Exits (`13:15` Cutoff / `13:30` Flatten):**
* `Initial_SL = tick_round(sweep_extreme ∓ 0.05%)` (`0.15%–0.75%` bounds); symmetrical `SHORT` `max()` / `LONG` `min()` structural target (`>= 1.5R` room); `0.12%` round-trip cost/slippage buffer inside `Effective_Risk_Per_Share` (`₹400` max risk, `₹25,000` notional, `-₹800` daily cap).
* `+1.0R` cost-adjusted breakeven (`Entry ± 0.12%`); `>= +1.5R` climactic exhaustion exit (`>= 2.5x` SMA20 into Tier-1 level) or tighter-of (`9 EMA` vs `prior 3m swing`) trailing; `13:15:00` IST entry & pending-limit cancel + `13:30:00` IST verified flatten (`orderbook` + `positionbook`).



#### Phase 2 — Follow-Up Alignment (After Equity V2.1 Passes 3–5 Forward-Test Sessions)

* Migrate `options_momentum` and `liquidity_vwap` onto `engines/common/` (canonical 7-state lifecycle, unified JSONL schema with legacy `pnl` fallback in `status.sh`, `₹55` charge deduction in `liq_vwap`, `trade_counter` restart fix in `liq_vwap`, and `10:00` / `11:30` IST cool-down-gated spot `MSS` `CE ↔ PE` reassessment in `options_momentum`).

---

### 3. Step-by-Step Runbook for Tomorrow (`Friday, Dec 4, 2026`)

| Time (IST) | Action & Exact Command | What to Verify |
| --- | --- | --- |
| **`09:00 – 09:07`** | Start OpenAlgo in `tmux` session `openalgo` and log in to Fyers via `[http://127.0.0.1:5000](http://127.0.0.1:5000)` (verify **Analyze / Paper Mode** toggle is ON in OpenAlgo). | `./status.sh` shows `OpenAlgo: UP(200)`. |
| **`09:08 – 09:13`** | Run dry-run screener after pre-open equilibrium settles:<br>

<br>`source venv/bin/activate && python3 morning_launch.py --dry-run` | Confirm `equity=True`, Top-4 stocks (`LTP <= ₹5,000`), `logs/equity_atr_cache.json` & `logs/equity_pdh_pdl_cache.json` populated, and `MIN_DTE >= 2` index/strikes selected (`SENSEX` or `NIFTY`). |
| **`09:14`** | Launch all 3 engines into `algo_sess0`:<br>

<br>`python3 morning_launch.py` | `./status.sh` shows `[algo_sess0:0:options,algo_sess0:1:liq_vwap,algo_sess0:2:equity,openalgo:0:bash]`. |
| **`10:16`** | Quick check on `equity` Opening Range lock:<br>

<br>`tmux capture-pane -pt algo_sess0:equity -S -15` | Confirm `ORH`/`ORL` locked cleanly at `10:15:00` IST across all 4 symbols and `FEED_LIVE` status with zero `429` cooldowns. |
| **`11:30 – 13:30`**<br>

<br>*(Your Active Window)* | Monitor live sweep/reclaim execution & telemetry:<br>

<br>`tail -f logs/equity_sweep_telemetry.jsonl` | Watch `SWEEP_ARMED`, `SETUP_ARMED` (`MARKET` vs `LIMIT` midpoint), `MSS_INVALIDATED`, and `13:15:00` IST pending-limit cancel / `13:30:00` IST clean handover to `liq_vwap`. |
| **`15:20`** | EOD wrap & Day 1 batch log:<br>

<br>`./status.sh && tail -n 20 logs/equity_sweep_telemetry.jsonl logs/liquidity_vwap_telemetry.jsonl` | Confirm all windows closed flat (`netqty == 0`), zero unhandled tracebacks, and review Day 1 forward-test metrics. |
