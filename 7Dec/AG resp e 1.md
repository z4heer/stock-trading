## tasks
Excellent. AG ne hamare dono workstreams ko correctly acknowledge kiya hai. Meri review mein **December 8 ka plan aligned hai.** Ek technical detail bhi achhi tarah identify hui hai: post-market CLI run aur controlled Python replay dono alag purposes serve karte hain.

## **1. Trading System — tomorrow**

Plan aligned

- Branch: `dev`
- Commit: `badca1cd...`
- Existing runtime state preserve karna.
- Old December 2 LIQ_VWAP fixture ko startup par safely ignore hote verify karna.
- OpenAlgo Analyze/Paper mode aur broker flat state confirm karna.
- Actual expiry ke according `IS_EXPIRY_DAY` verify karna.

**My condition:** Pre-market checks pass hone ke baad hi engine launch. Koi uncertainty ho toh NO LAUNCH until resolved.

## **2. Shadow Observer P1 — tomorrow after 15:30**

AG ne ek important technical distinction identify kiya hai:

**Test A: Controlled Python replay**

Fresh classification testing

`reference_now_ist` ko 09:20–09:30 observation window mein set karke:

- HIGH / NORMAL / LOW
- Gap and RV
- VIX and ATM IV
- Missing-data handling

**Test B: Actual CLI execution after 15:30**

Freshness / fail-closed testing

Morning fixtures ab stale honge. Expected result: `STALE_DATA` → `INSUFFICIENT DATA`.

Dono tests useful hain. Lekin Test B mein stale data reject hona expected behaviour hai, fresh market classification ka evidence nahi.

## **3. One additional check I recommend**

Python replay mein `reference_now_ist` inject karne se freshness test pass ho sakta hai, lekin ensure karein ki:

- EOD snapshot actual previous trading session ka ho.
- Morning snapshot correct date ka ho.
- Timezone explicitly IST ho.
- Artificial clock sirf test harness mein ho, production system clock ko modify na kare.
- Output directory isolated ho.
- Test report synthetic fixtures aur actual market data ko clearly distinguish kare.

## **4. Tomorrow's final schedule**

| Time         | Activity                                      |
| ------------ | --------------------------------------------- |
| 09:00–09:15  | Trading pre-market checks                     |
| 09:15 onward | Approved three-engine forward validation      |
| Market hours | Normal monitoring; P1 inactive                |
| 15:15–15:30  | Trading EOD handover and evidence collection  |
| After 15:30  | Shadow Observer offline functional validation |
| EOD          | Both workstreams' separate reports            |

## **5. My final recommendation**

**Abhi AG ko aur development task mat dijiye.** Plan locked rakhein.

Kal humein teen independent results chahiye:

1. Trading engines: session eligibility and operational health.
2. Shadow Observer: offline functional test results.
3. Market-data validation: pending until actual NIFTY/SENSEX EOD and morning inputs are available.

Ek distinction yaad rakhein: **27/27 software tests pass hona aur real market volatility classification accurate hona do alag achievements hain.**

Kal ka objective naya code banana nahi, existing implementation ko disciplined tareeke se validate karna hai.
---
# Consolidated Operational Alignment & Preparation Report — December 8, 2026

All verification checks reported below were executed strictly read-only. No files, runtime logs, broker state, branches, or remotes were modified.

---

## 1. December 8 Trading Pre-Market Readiness (`09:00–09:15 AM IST`)

Tomorrow's forward-validation run (**Full Session 1**, subject to existing eligibility criteria; Dec 7 stays excluded as partial/baseline activation) is aligned to run exclusively on the validated baseline in `\\wsl.localhost\Ubuntu\home\zahsay\trading-projects\option-trailing-algo`.

### Required Pre-Market Checklist (Before Launching `algo_sess0`)
1. **Git Branch, Commit & Code Integrity:**
   - Confirm `git branch --show-current` $\rightarrow$ `dev` and `git rev-parse HEAD` $\rightarrow$ `badca1cd20084f8b7ed68b7061d1169017dd7892`.
   - Run `sha256sum -c backups/baseline_2026-12-07_round6b/SHA256SUMS.txt` -> all files `OK`.
   - Run `git status --short` -> confirm **zero** unexpected modifications in `engines/`, `broker_adapter.py`, [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py), or [morning_launch.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/morning_launch.py).
2. **OpenAlgo Gateway & Fyers Connectivity (`09:05 AM IST`):**
   - Boot OpenAlgo in isolated `tmux` session `openalgo`, verify IST clock (`date`), confirm `Running on http://127.0.0.1:5000`, log in to Fyers, and confirm REST/WebSocket connectivity.
3. **Analyze / Paper Mode Verification:**
   - Confirm OpenAlgo UI (`http://127.0.0.1:5000`) shows **Analyze Mode** active (`MODE="OPENALGO"` in [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L9)).
   - Confirm paper flags remain active (`LIQUIDITY_VWAP_PAPER_MODE="TRUE"`, `EQUITY_PAPER_MODE="TRUE"`).
4. **Flat Broker State Verification:**
   - Confirm **0 open positions** and **0 open/pending orders** in OpenAlgo (`positionbook` and `orderbook` flat) prior to startup.
5. **Engine Flags & Configuration Settings ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py)):**
   - Confirm `ENABLE_LIQUIDITY_VWAP_ENGINE="TRUE"`, `MIN_DTE=2`, `AUTO_INDEX_ROTATION="TRUE"`, `OPTIONS_ENABLE_MIDDAY_REASSESSMENT="FALSE"`, `EQUITY_DIRECTION="BOTH"`, and `IS_EXPIRY_DAY="FALSE"` (unless intentionally overridden for `0-DTE` sizing).
6. **Pre-Flight Check & Approved Launch Procedure:**
   - Run `python3 engines/liquidity_vwap/forward_test_runner.py` and `python3 morning_launch.py --dry-run`.
   - If all checks pass, launch once via `python3 morning_launch.py --attach` (`09:10–09:15 AM IST`) and monitor via `./status.sh`.
7. **EOD Capture & Audit (`15:20 PM IST`):**
   - After EOD handovers finish and before killing `algo_sess0`, run `./collect_eod.sh`, verify `(cd logs/eod_archive/$(date +%Y-%m-%d) && sha256sum -c SHA256SUMS)`, confirm `VERIFIED_FLAT` in `broker_snapshot.json` / OpenAlgo UI, and generate engine-wise + consolidated reports classified as `PASS` / `FAIL` / `INCOMPLETE`.

---

## 2. Stale Runtime State & Rate-Limit Lock Verification (Zero Blockers Found)

Every persisted runtime state file on `dev` was audited read-only against its engine's startup code. All existing runtime evidence was preserved untouched (zero `git checkout`, resets, or deletions executed).

| Runtime File | Current Contents on Disk | Code Stale-Date Behavior Verified | Risk on `2026-12-08` |
|---|---|---|---|
| [liquidity_vwap_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_state.json) | `"date": "2026-12-02"`, `"index_name": "NIFTY"`, `"state": "IN_POSITION"`, `NIFTY08DEC2625500CE`, `PAPER_1796639139` (Dec 7 test artifact; real Dec 7 EOD copy archived in `eod_archive/2026-12-07/` is `"DAILY_HALT"`, `SENSEX`, flat) | In [engines/liquidity_vwap/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L1030-L1155), `reconcile_on_startup()` loads `saved` **only** when `loaded.get("date") == today_str and loaded.get("index_name") == self.index_name`. On `2026-12-08`, `"2026-12-02" != "2026-12-08"`, so `saved` remains `{}` (`saved_by_sym = {}`), even on broker `API_ERROR`. The old position is never adopted and the file is overwritten with `2026-12-08` idle state. | **None (safely ignored)** |
| [equity_sweep_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/equity_sweep_state.json) | `"date": "2026-12-07"`, `"phase": "SESSION_HANDOVER"`, `"active_position": null`, `"pending_limit": null`, `"entry_blocked_unreconciled": false` | In [engines/equity_intraday/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py#L761-L768), `load_and_reconcile_state()` checks `loaded.get("date") == today_str`; `2026-12-07` state is discarded on `2026-12-08`. | **None (safely ignored)** |
| [options_momentum_state.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/options_momentum_state.json) | `"date": "2026-12-07"`, `"stage": "IDLE"`, `"in_trade": false`, `"entry_reconciliation_blocked": false` | In [engines/options_momentum/engine.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py#L321-L328), `load_options_state(today_date)` checks `data.get("date") == today_date.strftime("%Y-%m-%d")`; returns `None` on `2026-12-08`. | **None (safely ignored)** |
| [rest_rate_limit_lock.json](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/rest_rate_limit_lock.json) | `"until_epoch": 1796631415.05` (`2026-12-07T13:46:55+05:30`), `"reason": "broker_429_cooldown"` | Verified against OS clock (`now_epoch = 1796656076.89` at `20:37:56 IST`): `remaining_sec = -24661.84s`. In [engines/common/feed_health.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/feed_health.py#L58-L75), `get_cross_process_cooldown_remaining()` returns `max(0.0, until_epoch - now_t) == 0.0`, so `is_cross_process_rate_limited()` is `False`. | **None (already expired)** |

---

## 3. Exact Trading Branch & Commit + Remote GitHub Confirmation

Verified across local workspaces and `origin` (`https://github.com/zahiruddinsayed99-sys/option-trailing-algo.git`, no repeat push executed):

- **Tomorrow's Approved Trading Baseline (`option-trailing-algo`):**
  - Local `dev`: `badca1cd20084f8b7ed68b7061d1169017dd7892`
  - Remote `origin/dev`: `badca1cd20084f8b7ed68b7061d1169017dd7892`
  - Round 6B baseline checksums (`SHA256SUMS.txt`): `3 / 3 OK`.
- **Preserved Shadow Observer P1 Feature Branch (`option-trailing-algo-p1`):**
  - Remote `refs/heads/feature/shadow-observer-p1`: `1b70436ea0f0ae31ff98bb5ddf13f627b2c5d4e1` (matches local worktree `HEAD`).
  - Remote `refs/heads/main`: `b51598eb7f6fe36cfb11cebde693d55ae9d08747`.
  - Zero merges, cherry-picks, or integration into `dev`.

---

## 4. Confirmation That Shadow Observer P1 Remains Strictly Isolated

- Separate worktree (`\\wsl.localhost\Ubuntu\home\zahsay\trading-projects\option-trailing-algo-p1`), separate package ([shadow_observer/](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer)), separate test suite ([test_shadow_observer_p1.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py)).
- Zero imports from `shadow_observer` exist anywhere in `dev` trading engines, `broker_adapter.py`, `config.py`, or `morning_launch.py`.
- `allow_live_api=False` remains hardcoded default; `ShadowObserverController` raises `RuntimeError` if live API is enabled, and `ShadowStorage` blocks writes inside `logs/`, `engines/`, and `backups/`.

---

## 5. Shadow Observer P1 Input Data Availability Audit

Inspection of [logs/eod_archive/2026-12-07/](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07) and [shadow_observer/providers.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/providers.py) confirms:

1. **What Is Currently Available Offline (`2026-12-07`):**
   - `option-trailing-algo-p1` contains only offline providers (`StaticFixtureProvider`, `MockDataProvider`) with **zero** live OpenAlgo/Fyers adapter and **no** pre-captured `shadow_data/p1/` market snapshots yet.
   - `dev`'s [logs/eod_archive/2026-12-07/](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-07) contains trading-engine artifacts (`SENSEX` morning spot `83928.98` at `09:58 IST`, Dec 4->7 `SENSEX` `pdh_pdl_cache.json`, equity stock telemetry, and sweep logs), but **does not** contain full P1 EOD snapshots for **both** `NIFTY` and `SENSEX` (no `15:15–16:00 IST` index OHLC close summary, no full `09:15–15:30` index 3m/5m bars, no India VIX series, and no NIFTY/SENSEX ATM IV).
   - Tomorrow's `2026-12-08` `09:20–09:30 IST` morning snapshot does not exist yet on Dec 7, and live broker polling by P1 is currently unauthorized.
2. **Offline Functional Validation vs Live-Market Validation Distinction:**
   - **Offline functional validation CAN be completed tomorrow without any broker/API calls**, by replaying controlled `2026-12-07` EOD + `2026-12-08` `09:20–09:30 IST` fixture scenarios via `StaticFixtureProvider` / `ShadowObserverController` (note: timestamps/clocks must be explicitly consistent if running post-`09:35` or using `reference_now_ist`, because default wall-clock freshness enforces `max_morning_staleness_sec = 300s`).
   - **Actual live-market `2026-12-07` EOD + `2026-12-08` Morning validation CANNOT be executed from existing `dev` logs alone**, and requires either a separate owner-approved capture proposal (or offline manual/CSV export of Dec 7 EOD + Dec 8 morning data into static fixture JSONs).

---

## 6. Proposed P1 Functional Validation Plan (December 8, 2026)

- **Proposed Execution Window:** **After `10:00 IST` or post-market (`15:30+ IST`) on `2026-12-08`**, strictly outside the trading engines' morning `09:05–09:30 IST` startup window (or on a separate non-intrusive offline sandbox directory under `-p1`), guaranteeing zero resource or attention overlap with Full Session 1.
- **Data Source (Authorized Offline Scope):**
  - Curated offline `StaticFixtureProvider` JSON pairs (`eod/NIFTY_2026-12-07.json`, `eod/SENSEX_2026-12-07.json`, `morning/NIFTY_2026-12-08.json`, `morning/SENSEX_2026-12-08.json`) covering complete inputs (`HIGH`/`NORMAL`/`LOW` volatility cases) + degraded/invalid inputs (missing VIX, missing ATM IV, stale `09:20` snapshot after 300s, out-of-window bars, `INSUFFICIENT DATA`).
  - *(If real Dec 7/Dec 8 market numbers are desired without waiting for live API approval, you may supply manually exported CSV/chart values to populate those static fixture JSONs.)*
- **Validation & Tests to Execute (in `option-trailing-algo-p1`):**
  1. `venv/bin/python -m unittest tests/test_shadow_observer_p1.py -v` (`27/27` offline validation, RV/gap/VIX/IV/classification rules, storage recovery).
  2. Controlled offline CLI replay (`python -m shadow_observer.controller --fixture-dir <temp_fixtures> --eod-date 2026-12-07 --morning-date 2026-12-08 --data-root <isolated_shadow_out>` with matching morning fixture timestamps / scenarios) verifying:
     - EOD $\leftrightarrow$ Morning date & calendar pairing (`NIFTY`, `SENSEX`).
     - Freshness enforcement (`max_morning_staleness_sec = 300s`, `09:20–09:30 IST` snapshot window, `09:15–09:30` RV bar window).
     - Exact gap %, annualized RV %, R4/R5 RV ratio, VIX change, ATM straddle % & IV delta calculations.
     - Deterministic `rule_trace`, `family_votes` (`5` distinct evidence families), provisional `confidence` & `confidence_explanation`, and fail-closed `INSUFFICIENT DATA`.
- **Expected Output Files & Evidence (Strictly Isolated Outside `logs/`):**
  - `<isolated_shadow_out>/snapshots/{eod,morning}_{NIFTY,SENSEX}_*.json`
  - `<isolated_shadow_out>/reports/p1_session_2026-12-08.json` & `.md`
  - `<isolated_shadow_out>/reports/p1_experiment_summary.json` & `.md`
  - `<isolated_shadow_out>/reports/p1_classifications.jsonl`
  - `<isolated_shadow_out>/state/observer_state.json`
  - `<isolated_shadow_out>/logs/shadow_observer_p1.log`

---

## 7. Approvals Requested / Decisions Needed From Owner Before Execution

1. **Dec 8 Trading Cleanup (Optional — Not a Blocker):** Confirm whether you want `logs/liquidity_vwap_state.json` (currently holding the harmless `2026-12-02` test fixture state ignored by `reconcile_on_startup()`) left untouched as preserved evidence or explicitly restored cleanly before `09:05 IST` tomorrow.
2. **Expiry-Day Flag Check:** Confirm tomorrow morning whether `IS_EXPIRY_DAY` stays `"FALSE"` (`config.py` default, `MIN_DTE=2` routing options to `SENSEX`) vs any intentional Tuesday override.
3. **P1 Dec 8 Validation Mode Choice:** Confirm whether tomorrow's P1 validation should proceed using **strictly offline `StaticFixtureProvider` validation** only (`0` broker/API calls), **or** whether you want a **separate written live-market capture proposal** (detailing exact read-only OpenAlgo/Fyers endpoints, API quota count, cooldown respect, and isolated JSON fixture output) submitted first for your explicit approval before attempting any real `2026-12-07` EOD / `2026-12-08` morning data capture.
