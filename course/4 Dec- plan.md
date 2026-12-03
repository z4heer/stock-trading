`git status -s` and `config.py` are completely clean (`MODE = "OPENALGO"`, `EQUITY_PAPER_MODE = TRUE` — Paper / Analyze Mode enforced), and all 8 modified/created files are staged and verified (`42/42` unit tests + `SIMULATION` smoke run passed).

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
