Ran check P1 worktree status, branch, and files
Analyzed config.py:L1-129
Analyzed models.py:L1-214
Analyzed metrics.py:L1-98
Analyzed controller.py:L1-348
Analyzed reporting.py:L1-139
Analyzed validator.py:L1-148
Analyzed validator.py:L390-440
Analyzed classifier.py:L165-474
Ran scan P1 codebase for TODOs and test coverage
Ran verify main dev repo branch and commit intact
Analyzed test_shadow_observer_p1.py:L580-750
Analyzed test_shadow_observer_p1.py:L835-992
Analyzed test_shadow_observer_p1.py:L1-265
Analyzed storage.py:L1025-1139
Analyzed __init__.py:L1-24
Analyzed test_shadow_observer_p1.py:L265-425
Analyzed test_shadow_observer_p1.py:L426-580
Ran check bar fixtures and run baseline P1 tests
Ran check test assertions on atm_strike, dte, and report files
Edited collectors.py
Edited collectors.py
Edited collectors.py
Edited providers.py
Edited validator.py
Edited validator.py
Edited validator.py
Created manual_input.py
Edited reporting.py
Edited controller.py
Edited controller.py
Edited controller.py
Edited controller.py
Created test_shadow_observer_p1_nifty_manual.py
Ran run all P1 and NIFTY manual workflow tests · Exited with code 1
Analyzed storage.py:L515-552
Analyzed test_shadow_observer_p1.py:L1035-1098
Edited test_shadow_observer_p1.py
Edited test_shadow_observer_p1.py
Ran verify all P1 and NIFTY manual tests pass
Ran run full P1 worktree regression suite
Created SHADOW_OBSERVER_P1_COMPLETION_REPORT.md
Created SHADOW_OBSERVER_MINIMUM_DATA_CHECKLIST_HINGLISH.md
Created SHADOW_OBSERVER_MANUAL_DATA_TEMPLATE.md
Ran smoke test manual CSV CLI and wall-clock rejection · Exited with code 1
Ran confirm P1 tests pass and check worktree status
Ran smoke test manual CSV CLI and wall-clock rejection
Created SHADOW_OBSERVER_VALIDATION_RESULTS.md
Ran restore test side-effect and confirm final P1 checks

Completed **Shadow Observer P1** on isolated branch `feature/shadow-observer-p1` (`/home/zahsay/trading-projects/option-trailing-algo-p1`, base commit `1b70436`; uncommitted per guardrail; `allow_live_api=False`; `dev` untouched at `8c375b51cf8b0d2649d4368cde1824dc8221dab0`).

---

### 1. Files Inspected
- Core package: [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/config.py), [models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/models.py), [metrics.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/metrics.py), [providers.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/providers.py), [collectors.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/collectors.py), [validator.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/validator.py), [classifier.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/classifier.py), [reporting.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/reporting.py), [controller.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/controller.py), [storage.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/storage.py)
- Tests & Docs: [test_shadow_observer_p1.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py), [SHADOW_OBSERVER_DATA_DICTIONARY.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md), [SHADOW_OBSERVER_P1_SPEC.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_P1_SPEC.md), [SHADOW_OBSERVER_OPERATING_GUIDE.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_OPERATING_GUIDE.md)

### 2. Files Modified / Created (`feature/shadow-observer-p1`)
- **Modified:**
  - [collectors.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/collectors.py)
  - [validator.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/validator.py)
  - [providers.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/providers.py)
  - [reporting.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/reporting.py)
  - [controller.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/controller.py)
  - [test_shadow_observer_p1.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py) (`_sample_eod`/`_sample_morning` default `dte=None` so DTE auto-derives consistently)
- **Created:**
  - [manual_input.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/manual_input.py)
  - [test_shadow_observer_p1_nifty_manual.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1_nifty_manual.py)
  - [SHADOW_OBSERVER_P1_COMPLETION_REPORT.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_P1_COMPLETION_REPORT.md)
  - [SHADOW_OBSERVER_MINIMUM_DATA_CHECKLIST_HINGLISH.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_MINIMUM_DATA_CHECKLIST_HINGLISH.md)
  - [SHADOW_OBSERVER_MANUAL_DATA_TEMPLATE.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_MANUAL_DATA_TEMPLATE.md)
  - [SHADOW_OBSERVER_VALIDATION_RESULTS.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_VALIDATION_RESULTS.md)

### 3. Implementation Gaps Found
1. `atm_strike` and `dte` were left `None` when omitted instead of being derived from spot / `expiry_date`.
2. `validate_intraday_bars` lacked missing-interval detection (`MISSING_BAR_INTERVAL`); `validator.py` did not check `expiry_date` validity, `expiry_date >= trading_date`, `dte >= 0`, or `dte == (expiry_date - trading_date).days`.
3. No CSV/JSON manual template workflow, CSV-to-fixture importer, `--instrument NIFTY` filter, or non-mutating `--validate-only` CLI check existed.
4. Trader reports omitted EOD/Morning timestamps, `manual-data-based` / clock-mode provenance (`WALL_CLOCK_IST` vs `TEST_INJECTED`), `[OBSERVED]`/`[CALCULATED]`/`[UNAVAILABLE]` labels, and rule/family tables.
5. No consolidated 11-case NIFTY-first scenario test matrix existed.

### 4. Changes Made
- **Auto-Derivation ([collectors.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/collectors.py)):** Added `derive_atm_strike` (`NIFTY=50`, `SENSEX=100` rounding) and `derive_dte` (`(expiry_date - trading_date).days`), tagged in `raw_metadata["derived_fields"]`.
- **Fail-Closed Validation ([validator.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/validator.py)):** Added `MISSING_BAR_INTERVAL` gap check in `validate_intraday_bars` and `_validate_expiry_and_dte` across EOD, Morning, and EOD-Morning cross-checks; preserved strict IST freshness checks.
- **Manual Workflow ([manual_input.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/manual_input.py), [providers.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/providers.py), [controller.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/controller.py)):** Added template creation (`--init-templates`), CSV-to-StaticFixture conversion (`--convert`, preserving blanks as `None` and tagging `"manual-data-based"`), `--instrument {ALL,NIFTY,SENSEX}`, `--validate-only`, and `--format {json,text,both}`.
- **Trader Reporting ([reporting.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/reporting.py)):** Added full `trader_report` metadata, timestamps, provenance, `[OBSERVED]` / `[CALCULATED]` / `[UNAVAILABLE]` / `[TEST_INJECTED]`, `R1`–`R7` table, `5`-family table, and `format_trader_summary_text()`.

### 5. Minimum Raw Data Required From Trader
- **Mandatory Core (triggers `2/5` families `EOD_PRICE_VOLATILITY` `R1` + `OPENING_GAP` `R3`):**
  - **EOD (`15:15–16:00 IST`):** `instrument`, `trading_date`, `source_timestamp_ist`, `index_open`, `index_high`, `index_low`, `index_close`
  - **Morning (`09:20–09:30 IST`):** `instrument`, `trading_date`, `source_timestamp_ist`, `open_price`, `morning_high`, `morning_low`, `morning_price`
- **Optional Recommended (unlocks `5/5` families `R1`–`R7`):** EOD & Morning `1m`/`3m` OHLCV bars CSV (or `prior_daily_closes` for EOD), `india_vix` (+ `india_vix_prev_close` EOD), `atm_iv_pct`, `atm_ce_premium`/`atm_pe_premium`, `futures_or_option_volume`, `expiry_date`.
- **Zero manual math:** All `%`, gaps, RV, ratios, VIX `%`, IV shifts/direction, `atm_strike`, straddle sum/`%`, and `dte` auto-calculate cleanly (details in [SHADOW_OBSERVER_MANUAL_DATA_TEMPLATE.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_MANUAL_DATA_TEMPLATE.md)).

### 6. Exact Manual Collection Steps
See step-by-step Hinglish trader instructions in [SHADOW_OBSERVER_MINIMUM_DATA_CHECKLIST_HINGLISH.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_MINIMUM_DATA_CHECKLIST_HINGLISH.md) *(with broker/chart UI labels explicitly flagged to confirm on your platform before collecting)*.

### 7. Tests Executed & Results
- **`tests.test_shadow_observer_p1` + `tests.test_shadow_observer_p1_nifty_manual`:** **`32 / 32 OK`** in `4.572s` (re-verified after final state cleanup).
- **Full worktree suite (`discover -s tests -q`):** **`128 / 128 OK`** in `11.468s`.
- **Wall-clock CLI smoke test (`2026-12-08 17:04:59+05:30 IST`):** CSV $\rightarrow$ JSON conversion succeeded (`Source=manual-data-based`), wall-clock execution failed closed as **`STALE_DATA` $\rightarrow$ `INSUFFICIENT DATA`** (`Clock=WALL_CLOCK_IST`, exit `0` / `--validate-only` exit `1`), AST isolation verified zero live-API/trading imports.
- *(Detailed log in [SHADOW_OBSERVER_VALIDATION_RESULTS.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_VALIDATION_RESULTS.md).)*

### 8. NIFTY Validation Results (`StaticFixtureProvider`, `TEST_INJECTED` `09:29:00+05:30 IST`)
- `HIGH` (`HIGH`, 5/5), `NORMAL` (`HIGH`, 5/5), `LOW` (`HIGH`, 5/5), isolated `OPENING_GAP=HIGH` (`NORMAL`, 5/5), missing morning candles (`NORMAL`, 4/5, `R4`/`R5` unavailable), missing daily history (`NORMAL`, 4/5, `R2`/`R5` unavailable), missing VIX (`NORMAL`, 4/5), missing ATM IV (`NORMAL`, 4/5), stale EOD (`STALE_DATA` $\rightarrow$ `INSUFFICIENT DATA`), stale morning (`STALE_DATA` $\rightarrow$ `INSUFFICIENT DATA`), insufficient families (`2/5` when `min_distinct_families=3` $\rightarrow$ `INSUFFICIENT DATA`), missing 3m interval (`MISSING_BAR_INTERVAL` $\rightarrow$ `INSUFFICIENT DATA`), DTE/expiry mismatch (`INSUFFICIENT DATA`) — **all verified PASS**.

### 9. Known Limitations
- Local Dec 7/Dec 8 archives lack Dec 7 `NIFTY` OHLC and Dec 8 `09:20–09:30 IST` market ticks/VIX/IV; real-market replay requires manual trader export via CSV/JSON.
- Classification thresholds remain `PROVISIONAL_REQUIRES_10_SESSION_CALIBRATION`; live API polling stays disabled (`allow_live_api=False`).
- Pre-existing `ShadowStorage._cleanup_orphaned_temps()` runs at initialization outside the lock (`test_24` hit one transient concurrent-startup temp-file `FileNotFoundError` in an earlier run before passing subsequent `32/32` & `128/128` runs).

### 10. Exact Commands to Run the Workflow

```bash
cd /home/zahsay/trading-projects/option-trailing-algo-p1

# 1. Create blank CSV/JSON manual templates
../option-trailing-algo/venv/bin/python -m shadow_observer.manual_input \
  --init-templates --out-dir /tmp/shadow_manual_tpl \
  --instrument NIFTY --eod-date 2026-12-07 --morning-date 2026-12-08

# 2. Convert trader-filled CSVs (+ optional bars CSVs) into static fixtures
../option-trailing-algo/venv/bin/python -m shadow_observer.manual_input \
  --convert --fixture-dir /tmp/shadow_manual_fixtures \
  --eod-csv /tmp/eod_input.csv --morning-csv /tmp/morn_input.csv \
  --eod-bars-csv /tmp/eod_bars.csv --morning-bars-csv /tmp/morn_bars.csv

# 3. Validate fixtures cleanly (read-only; wall-clock IST)
../option-trailing-algo/venv/bin/python -m shadow_observer.controller \
  --fixture-dir /tmp/shadow_manual_fixtures \
  --eod-date 2026-12-07 --morning-date 2026-12-08 \
  --instrument NIFTY --validate-only --data-root /tmp/shadow_p1_val

# 4. Run full Shadow Observer offline evaluation + readable trader report
../option-trailing-algo/venv/bin/python -m shadow_observer.controller \
  --fixture-dir /tmp/shadow_manual_fixtures \
  --eod-date 2026-12-07 --morning-date 2026-12-08 \
  --instrument NIFTY --format both --data-root /tmp/shadow_p1_out
```
