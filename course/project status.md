# SwingPilot (`option-trailing-algo`) — Project Status Report

**As of:** 2026-12-06 | **Execution Posture:** Strictly Paper / Analyze Mode (`MODE=OPENALGO`, `LIQUIDITY_VWAP_PAPER_MODE=True`, `EQUITY_PAPER_MODE=True`)  
**Active Branch:** `feat/equity-liquidity-sweep` (`ff871ec`) | **Baseline Branches:** `dev` (`c480201`), `main`  
**Automated Test Suite:** `43/43` unit tests passing (`./venv/bin/python -m unittest discover -s tests -q`)

---

## 1. Executive Summary

The project operates a multi-engine Indian intraday algorithmic trading platform via OpenAlgo (WebSocket primary + throttled REST fallback + cross-process HTTP `429` lock). Development is structured into **three sequential Master Phases**:

- **Master Phase 1 (`feat/equity-liquidity-sweep`) — ACTIVE IN PAPER FORWARD TESTING:** Cash Equity Liquidity Sweep V2.1 (`engines/equity_intraday/`) and shared primitives (`engines/common/`) completed **Day 1 (`2026-12-04`)** cleanly (`0` trades, `₹0.00`, clean `13:15` handover) plus EOD telemetry/feed-health polish (`3c4c763`). Needs **Days 2–4 (`3–5` total sessions)** before merging into `dev`.
- **Master Phase 2 (`feat/phase2-engine-alignment`) — CONDITIONALLY APPROVED BY BA:** Queued to start once Phase 1 merges into `dev`. Covers critical P0 safety fixes + canonical alignment for `engines/liquidity_vwap/`, `engines/options_momentum/`, and `status.sh` (`options_momentum` `10:00`/`11:30` `CE/PE` switching kept behind a disabled-by-default flag).
- **Master Phase 3 (`engines/stock_liq_vwap/`) — PROPOSED / CONDITIONAL ON PHASE 2:** Dedicated individual-stock options reversal engine (`INFY`-type early-session + afternoon workflows) enforcing a strict `₹500/trade` cap, contract-aware brokerage/statutory/slippage calculations, and separated cooldown/retry level lifecycle.

---

## 2. Engine-by-Engine Status & Empirical Evidence

| Engine | Package / Branch Baseline | Trading Rules & Scope | Observed Paper Results So Far | Next Gate |
|---|---|---|---|---|
| **Options Momentum V4.0** | `engines/options_momentum/` (on `c480201` baseline) | `SENSEX`/`NIFTY` (`MIN_DTE >= 2`, `20->25` `2027-01-01` lot rollover), `3m` VWAP + `9/21 EMA` + `1.3x` Vol (`0.95x` midday), `₹4k–₹5.5k` capital band, `OptionsRiskHeadroomGuard` (`-₹1,200`/day, `3` trades/day, `₹55` est. charges) | `4` closed paper trades in [v3_paper_trades_log.csv](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/v3_paper_trades_log.csv) (`2026-11-27` to `2026-12-04`: `NIFTY01DEC2625450PE -₹588.00`, `NIFTY08DEC2625300PE -₹1,085.25` & `-₹770.00`, `NIFTY08DEC2626050CE -₹415.75`) | Remains untouched during Phase 1 batch; Phase 2 migrates it onto `TelemetryWriter` (`logs/v3_telemetry.jsonl`) + `FeedHealthMachine` + `_verify_protective_exit`. |
| **Liquidity Sweep + VWAP (`liq_vwap`)** | `engines/liquidity_vwap/` (on `c480201` baseline) | `SENSEX`/`NIFTY` `1m` sweeps (`09:30–11:30` `PDH`/`PDL`; `13:30–14:45` `FSH`/`FSL`), `5/7`-bar 2-bar engulf reclaim, `opt_close > opt_vwap`, `+1.5R` BE, `3R` target, `-₹1,200`/day (`2` full SLs, `3` trades), `15:15` exit | `5` live paper sessions (`2026-11-30` to `2026-12-04`) in [liquidity_vwap_telemetry.jsonl](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_telemetry.jsonl): `18` `SWEEP_DETECTED`, `13` `SWEEP_EXPIRED`, `2` `ABORT_CAPITAL_BAND`, **`0` executed trades** | Master Phase 2 fixes P0 safety issues (`15:15` rollover bypass, feed-drop SL monitoring, `_verify_protective_exit`, partial fills, restart recovery, `trade_counter` bug, `T18` conflict reject), then **Stage FT-2 (`>= 10` sessions AND `>= 10` completed trades)**. |
| **Cash Equity Sweep V2.1** | `engines/equity_intraday/` (`feat/equity-liquidity-sweep` @ `3c4c763`) | Regime-agnostic Top-4 `SENSEX-30` (`LTP <= ₹5,000`, `|gap| <= 1.50%`), `09:15–10:15` OR lock, `10:15–13:15` `3m` sweep/reclaim + VWAP + Index RS, `₹400`/trade (`0.12%` cost buffer), `-₹800`/day, `13:30` flatten | `1` earlier sim/paper stop (`2026-11-30` `INFY -₹47.60` in [equity_paper_trades_log.csv](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/equity_paper_trades_log.csv)); **Day 1 (`2026-12-04`)** on `HCLTECH, TECHM, TCS, INFY` in [equity_sweep_telemetry.jsonl](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_telemetry.jsonl): `5` `SWEEP_ARMED`, `4` `RECLAIM_WINDOW_EXPIRED`, `247` `MSS_INVALIDATED`, `0` trades, `₹0.00`, clean `13:15` handover | Complete **Days 2–4 (`3–5` clean sessions)** with `3c4c763` EOD polish (`MSS_INVALIDATED` dedup + `30s/60s` equity feed threshold) before merging to `dev`. |
| **Stock Options Sweep (`stock_liq_vwap`)** | Proposed `engines/stock_liq_vwap/` (not started) | Configurable NSE `OPTSTK` stocks (`INFY`-type), `PDL`/`ORL->CE` & `PDH`/`ORH->PE` (+ `FSH`/`FSL`/`EQH`/`EQL`), `3m` context + `1m` entry, real-volume VWAP + volume + MSS, strict `₹500/trade` cap, contract-aware costs, `COOLDOWN`/retry level lifecycle | Not implemented yet (design + BA spec + gap analysis complete) | Conditional on Master Phase 2 completion gate + BA sign-off on defaults `D-05`, `D-06`, `D-10`, then **Stage FT-3 (`>= 10–15` sessions AND `>= 15–20` trades)**. |

---

## 3. Shared Platform Infrastructure (`engines/common/` & Core)

- **Broker Adapter ([broker_adapter.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py)):** Mixed-exchange `subscribe_batch`, `allow_rest=False` WS-only streaming, `for_order_entry=True` stale-cache blocking, Analyze-mode marketable `LIMIT` conversion, `place_limit_order` / `cancel_order` / `get_orderbook` / `get_positions`.
- **Feed Health & Exit Safety ([engines/common/feed_health.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/feed_health.py)):** `FeedHealthMachine` (`15s/35s` default; `30s/60s` equity), cross-process `60s` HTTP `429` lock ([logs/rest_rate_limit_lock.json](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/rest_rate_limit_lock.json)), and `_verify_protective_exit` (`orderbook` + `positionbook`).
- **Lifecycle & Telemetry ([engines/common/lifecycle.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/lifecycle.py)):** Canonical 7-state `EnginePhase` / 6-state `EngineSubstate`, `Asia/Kolkata` (`+05:30`) `TelemetryWriter`, and restart P&L recovery.
- **Orchestration & Diagnostics:** [morning_launch.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/morning_launch.py) (`--dry-run`, `--liq-vwap-only`, `--no-restart`, `algo_sess0` tmux windows `options`, `equity`, `liq_vwap`), [daily_targets.json](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/daily_targets.json), [status.sh](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/status.sh).

---

## 4. Working Tree & Recent Git History

- **Recent Commits on `feat/equity-liquidity-sweep`:**
  - `ff871ec` / `9738f35`: BA review docs, gap analysis, and reconciled 3-phase master roadmap.
  - `3c4c763`: EOD Day 1 polish (`MSS_INVALIDATED` per-level dedup + `30s/60s` cash-equity feed health).
  - `651e6e4`: Cash Equity Liquidity Sweep V2.1 + `engines/common/`.
- **Local Uncommitted Files:** Untracked lightweight specs [docs/FUNCTIONAL_SPEC.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/FUNCTIONAL_SPEC.md) and [docs/TECHNICAL_SPEC.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/TECHNICAL_SPEC.md), plus a filemode change on `status.sh` (`100755 -> 100644`).
