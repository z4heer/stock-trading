Error: API error (attempt 1): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 30ef089a-4c0f-4079-9f40-643e2db9bf86-254-2010)

Edited controller.py
Edited validator.py
Edited config.py
Edited storage.py
Edited models.py
Edited classifier.py
Edited SHADOW_OBSERVER_P1_SPEC.md
Edited SHADOW_OBSERVER_ARCHITECTURE.md
Edited SHADOW_OBSERVER_DATA_DICTIONARY.md
Edited test_shadow_observer_p1.py
Edited test_shadow_observer_p1.py
Ran run 25 P1 offline tests in WSL venv
Ran run 25 P1 offline tests on Windows Python 3.12 · Exited with code 1
Ran run full 121-test regression suite in WSL venv
Edited SHADOW_OBSERVER_TEST_REPORT.md
Edited SHADOW_OBSERVER_TEST_REPORT.md
Checked task Run 25 P1 offline tests on Windows Python 3.12
Analyzed output.txt:L1-308
Ran commit Run 5 fixes and verify branch and hashes
Listed 0 tasks
Analyzed task-282.log:L1-59
Analyzed test_shadow_observer_p1.py:L990-1150
Analyzed storage.py:L170-315
Analyzed storage.py:L1-85
Analyzed storage.py:L313-370
Edited storage.py
Ran run Windows lockfile concurrency test
Analyzed SHADOW_OBSERVER_TEST_REPORT.md:L1-56
Ran run Windows P1 Shadow Observer suite
Ran run full WSL regression suite
Analyzed SHADOW_OBSERVER_P1_SPEC.md:L1-111
Analyzed SHADOW_OBSERVER_ARCHITECTURE.md:L1-68
Analyzed SHADOW_OBSERVER_DATA_DICTIONARY.md:L1-72

Waiting for the Windows Python 3.12 test run (`task-311`) to finish verifying the Windows `O_EXCL` lockfile sharing-retry fix across all 25 P1 Shadow Observer tests.

Error: API error (attempt 1): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 30ef089a-4c0f-4079-9f40-643e2db9bf86-319-2010)

Error: API error (attempt 2): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 30ef089a-4c0f-4079-9f40-643e2db9bf86-320-2010)

Error: API error (attempt 3): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 30ef089a-4c0f-4079-9f40-643e2db9bf86-321-2010)

Error: API error (attempt 4): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 30ef089a-4c0f-4079-9f40-643e2db9bf86-322-2010)

Error: API error (attempt 5): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 30ef089a-4c0f-4079-9f40-643e2db9bf86-323-2010)

Error: API error (attempt 6): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 30ef089a-4c0f-4079-9f40-643e2db9bf86-324-2010)

Edited SHADOW_OBSERVER_TEST_REPORT.md
Ran commit Windows lockfile release fix
Ran verify post-commit tests and hashes · Exited with code 1
Ran export Run 5 git diff patch
Ran verify protected file hashes and dev status
Analyzed run5_diff.patch:L1-650
Analyzed run5_diff.patch:L651-1228
Analyzed output.txt:L1-308
Analyzed SHADOW_OBSERVER_TEST_REPORT.md:L1-56

# SwingPilot P1 Shadow Observer — Run 5 Targeted Corrections & Final Evidence Package

All four Run 5 targeted corrections have been implemented, verified across **both** WSL Python 3.12.3 (`venv`) and native Windows Python 3.12, documented, and committed on `feature/shadow-observer-p1` in the isolated worktree (`\\wsl.localhost\Ubuntu\home\zahsay\trading-projects\option-trailing-algo-p1`).

> [!IMPORTANT]
> - **Branch & Commit:** `feature/shadow-observer-p1` is at commit `16b3791f5c73ec3d238476683ce559ab60151379` (with intermediate Run 5 commit `7856c63` followed by `16b3791` after native Windows concurrency testing caught a transient `WinError 32` `PermissionError` sharing violation during lockfile release).
> - **Test Execution vs Final Doc Edit:** Both the **121-test WSL full regression suite** (`7.738s`) and the **25-test Windows Python 3.12 P1 suite** (`58.821s`) ran against the **exact final committed `.py` code** (`shadow_observer/*.py` and [test_shadow_observer_p1.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py)). Only [SHADOW_OBSERVER_TEST_REPORT.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_TEST_REPORT.md) was updated with the observed timings (`58.821s`, `7.738s`) before committing `16b3791`, after which the **25-test P1 suite** was re-run in WSL `venv` on `16b3791` (`2.681s`).
> - **Original `dev` & Live API Status:** Original repo on `dev` remains untouched at `badca1cd20084f8b7ed68b7061d1169017dd7892`; `allow_live_api=False` remains enforced; zero live API calls or engine launches occurred.

---

## Summary of Run 5 Changes Implemented

1. **Default IST Timestamp & Mandatory Freshness Enforcement** ([controller.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/controller.py), [validator.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/validator.py))
   - `ShadowObserverController.collect_eod()`, `_get_or_load_eod()`, and `run_morning_session()` compute `ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)` once and pass that exact `ref_now` to snapshot collection, EOD validation, morning validation, and report generation.
   - `validate_eod_snapshot()` and `validate_session_pair()` compute `ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)` so passing `reference_now_ist=None` never bypasses either EOD (`max_eod_staleness_sec = 345,600s`) or morning (`max_morning_staleness_sec = 300.0s`) staleness checks.
2. **PID/Owner-Safe `O_EXCL` Lockfile Protocol** ([storage.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/storage.py), [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/config.py))
   - Removed time-based lock deletion after 10 seconds in `ShadowStorage._locked_transaction()`.
   - Added `_is_process_alive(pid)` (Windows `ctypes.windll.kernel32.OpenProcess`/`GetExitCodeProcess` + POSIX `os.kill(pid, 0)`), `_excl_lock_transaction()` writing `{pid, tid, host, lock_token, acquired_at_epoch}`, `_try_reclaim_dead_lock()` using an exclusive `.observer_state.lock.reclaim` guard + `lock_token` check only when `_is_process_alive(owner_pid) is False`, and `_remove_with_sharing_retry()` + transient `PermissionError` handling (identified and verified on Windows Python 3.12 when waiters inspect lock metadata concurrently with lock release).
   - Added `force_excl_lock: bool = False` and `lock_acquire_timeout_sec: float = 30.0` in `ShadowObserverConfig`.
3. **Classification Terminology & Non-Independence Disclosure** ([config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/config.py), [models.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/models.py), [classifier.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/classifier.py))
   - Replaced `independent family` wording with **`distinct evidence families`** (`min_distinct_families`, `distinct_families_count`).
   - Updated `confidence_explanation` and `FamilyEvaluation` notes to state explicitly that distinct evidence families are **not assumed statistically independent** (opening gap, India VIX, ATM IV, and realized price volatility cross-move) and thresholds remain strictly provisional without auto-recalibration.
4. **Crash & Concurrency Recovery + Tests `test_23`–`test_25`** ([storage.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/storage.py), [test_shadow_observer_p1.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py))
   - Enhanced `reconcile_from_disk()` with `_read_valid_jsonl_records_unlocked()` to detect corrupt/partial JSONL lines or state-vs-JSONL drift and atomically rebuild `p1_classifications.jsonl`.
   - Added `test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness`, `test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery`, and `test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent`.

---

## 1. Exact Git Diff (`f93261a` to `16b3791`)

Diff summary (`git diff --stat f93261a..16b3791`):
`11 files changed, 659 insertions(+), 138 deletions(-)` (also exported to [run5_diff.patch](file:///C:/Users/HP/.gemini/antigravity/brain/06b660c1-132b-4558-87ed-2cd820489b82/scratch/run5_diff.patch)):

```diff
diff --git a/docs/SHADOW_OBSERVER_ARCHITECTURE.md b/docs/SHADOW_OBSERVER_ARCHITECTURE.md
index 496b835..006d386 100644
--- a/docs/SHADOW_OBSERVER_ARCHITECTURE.md
+++ b/docs/SHADOW_OBSERVER_ARCHITECTURE.md
@@ -49,8 +49,8 @@ shadow_observer/
 | Provider exception on `SENSEX` or `NIFTY` | Caught per-instrument; logged to `shadow_observer_p1.log`; recorded in `partial_failures` + `INSUFFICIENT DATA` | **Zero** |
 | Missing `india_vix`, `atm_iv`, or spot `volume=0` | Recorded in `missing_optional_fields`; remaining metrics classify if `>= min_required_metrics` | **Zero** |
 | Stale data / missing timestamp / invalid OHLCV or bars | Fail-closed rejection by `validator.py` (including EOD freshness, EOD/morning windows, and duplicate/out-of-order/wrong-date bars); classified as `INSUFFICIENT DATA`; invalid morning snapshot not saved | **Zero** |
-| Duplicate snapshot / repeated run | Detected via `(instrument, trading_date)` + `content_hash()` in `observer_state.json` under `_locked_transaction()`; skipped idempotently | **Zero** |
-| Symlink / path traversal / interrupted crash | Symlinks rejected (`islink` + `realpath`), tokens validated (`[A-Za-z0-9_-]+`), `commonpath` containment enforced; corrupt `observer_state.json` quarantined and rebuilt via `reconcile_from_disk()`, orphan `.tmp` cleaned | **Zero** |
+| Duplicate snapshot / repeated run | Detected via `(instrument, trading_date)` + `content_hash()` in `observer_state.json` under `_locked_transaction()` (`fcntl.flock` on POSIX; PID/owner-verified `O_EXCL` lockfile with `.reclaim` dead-PID recovery on Windows); skipped idempotently | **Zero** |
+| Symlink / path traversal / interrupted crash | Symlinks rejected (`islink` + `realpath`), tokens validated (`[A-Za-z0-9_-]+`), `commonpath` containment enforced; corrupt `observer_state.json` quarantined and bidirectionally rebuilt against snapshots + JSONL via `reconcile_from_disk()`, orphan `.tmp` cleaned | **Zero** |
 | Attempt to configure `data_root` under `logs/`, `engines/`, or `backups/` | Blocked immediately by `ShadowStorage._assert_safe_root()` (`ValueError`) | **Zero** |
 | Attempt to instantiate controller with `allow_live_api=True` | Blocked immediately by `ShadowObserverController.__init__()` (`RuntimeError`) | **Zero** |
 
diff --git a/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md b/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
index 0ddd5f6..c58d960 100644
--- a/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
+++ b/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
@@ -66,6 +66,7 @@ All schemas are defined in `shadow_observer/models.py` and `shadow_observer/prov
 
 - **`ValidationResult.status_code`**: `VALID`, `MISSING_EOD_SNAPSHOT`, `MISSING_MORNING_SNAPSHOT`, `MISSING_TIMESTAMP`, `STALE_DATA`, `OUTSIDE_OBSERVATION_WINDOW`, `OUTSIDE_EOD_WINDOW`, `OUTSIDE_BAR_WINDOW`, `BAR_DATE_MISMATCH`, `DUPLICATE_BAR_TIMESTAMP`, `OUT_OF_ORDER_BARS`, `INVALID_BAR_OHLCV`, `INVALID_OHLCV`, `INVALID_EOD_DATA`, `INVALID_DATE`, `WEEKEND_<DAY>`, `MARKET_HOLIDAY`, `COLLECTION_ERROR`, `VALIDATION_FAILED`.
 - **`ClassificationResult.regime`**: `HIGH VOLATILITY`, `NORMAL VOLATILITY`, `LOW VOLATILITY`, `INSUFFICIENT DATA`.
-- **`ClassificationResult.confidence`**: `HIGH`, `MEDIUM`, `LOW`, `NONE` (accompanied by `confidence_explanation`).
+- **`ClassificationResult.confidence`**: `HIGH`, `MEDIUM`, `LOW`, `NONE` (accompanied by `confidence_explanation`; measures heuristic family coverage/agreement, not statistical independence or predictive probability).
 - **`ClassificationResult.rule_trace`**: Ordered list of `RuleEvaluation` records (`rule_id`, `metric_name`, `observed_value`, `threshold_summary`, `vote`, `family_id`, `requires_calibration`, `rationale`).
-- **`ClassificationResult.family_votes`**: Consolidated `FamilyEvaluation` list (`EOD_PRICE_VOLATILITY`, `OPENING_GAP`, `MORNING_INTRADAY_VOL`, `INDIA_VIX`, `ATM_IV`) preventing correlated-rule double-counting.
+- **`ClassificationResult.family_votes`**: Consolidated `FamilyEvaluation` list across the 5 distinct evidence families (`EOD_PRICE_VOLATILITY`, `OPENING_GAP`, `MORNING_INTRADAY_VOL`, `INDIA_VIX`, `ATM_IV`) preventing algebraic/same-source double-counting.
+- **`ClassificationResult.distinct_families_count`**: Count (`0..5`) of active distinct evidence families contributing to the classification.
diff --git a/docs/SHADOW_OBSERVER_P1_SPEC.md b/docs/SHADOW_OBSERVER_P1_SPEC.md
index 211168a..d0dd8dd 100644
--- a/docs/SHADOW_OBSERVER_P1_SPEC.md
+++ b/docs/SHADOW_OBSERVER_P1_SPEC.md
@@ -64,23 +64,26 @@ Classification runs in two deterministic stages (`shadow_observer/classifier.py`
 ### Stage 1 — Validation & Minimum Evidence Gate
 1. `validate_session_pair()` checks:
    - Both dates are eligible trading days (not Saturday/Sunday, not in `market_holidays`).
-   - EOD snapshot timestamp (`source_timestamp_ist`) falls within `15:15:00–16:00:00 IST` (when `enforce_eod_window=True`) and passes `max_eod_staleness_sec` (`4 days = 345,600s`) relative to `reference_now_ist`.
+   - EOD snapshot timestamp (`source_timestamp_ist`) falls within `15:15:00–16:00:00 IST` (when `enforce_eod_window=True`) and passes `max_eod_staleness_sec` (`4 days = 345,600s`) relative to `reference_now_ist` (which defaults to current IST time when omitted, never bypassing freshness checks).
    - `morning.trading_date > eod.trading_date` and calendar gap `<= max_eod_age_calendar_days` (`5`).
    - Valid IST timestamps on both EOD and Morning inputs; Morning snapshot timestamp within `09:20:00–09:30:00 IST` (`enforce_morning_window=True`) and age `<= max_morning_staleness_sec` (`300.0s`).
    - Distinct RV bar windows vs snapshot windows: Morning RV bars must fall inside `09:15:00–09:30:00 IST` (`<=` morning snapshot timestamp); EOD RV bars must fall inside `09:15:00–15:30:00 IST` (`<=` EOD snapshot timestamp). Every bar is checked for timestamp, matching trading date, strictly increasing order, no duplicates, and OHLCV sanity.
    - **Fail-Closed Invalid Bar Policy:** When bars are present and any bar fails validation, the snapshot/session is rejected (`INVALID_BAR_OHLCV`, `DUPLICATE_BAR_TIMESTAMP`, `OUT_OF_ORDER_BARS`, `OUTSIDE_BAR_WINDOW`, `BAR_DATE_MISMATCH`, or `MISSING_TIMESTAMP`) and classified as `INSUFFICIENT DATA` rather than silently omitting RV.
    - Valid finite positive OHLC (`high >= max(open, close)`, `low <= min(open, close)`, `volume >= 0` when present).
-2. At least `min_independent_families = 2` (and `min_required_metrics = 2`) are required.
+2. At least `min_distinct_families = 2` (and `min_required_metrics = 2`) are required.
    If Stage 1 fails, regime is `INSUFFICIENT DATA` (`confidence="NONE"`).
 
-### Stage 2 — Correlated Family Consolidation, Provisional Bands & Aggregation
-To prevent mathematically or statistically dependent metrics from double-counting votes, `R1`–`R7` are grouped into **5 independent volatility families**:
+### Stage 2 — Distinct Evidence Family Consolidation, Provisional Bands & Aggregation
+To prevent mathematically or directly redundant metrics from double-counting votes, `R1`–`R7` are grouped into **5 distinct evidence families**:
 - **`EOD_PRICE_VOLATILITY` (`R1` + `R2`):** Prior-day daily range % and EOD RV % consolidated via symmetric vote-score mean (`HIGH=+1`, `NORMAL=0`, `LOW=-1`; `>=+0.5` $\rightarrow$ `HIGH`, `<=-0.5` $\rightarrow$ `LOW`, else `NORMAL`).
 - **`OPENING_GAP` (`R3`):** Overnight gap magnitude (`|gap %|`).
 - **`MORNING_INTRADAY_VOL` (`R4` + `R5`):** Because `R5 = R4 / R2` depends mathematically on `R4`, `R4` sets the morning RV regime and `R5` acts as a relative-expansion modifier (`NORMAL` + `R5=HIGH` $\rightarrow$ `HIGH`; `LOW` + `R5=HIGH` $\rightarrow$ `NORMAL`).
 - **`INDIA_VIX` (`R6`):** Market-wide implied volatility level / surge %.
 - **`ATM_IV` (`R7`):** Option-chain ATM implied volatility % / EOD-to-morning shift.
 
+> [!NOTE]
+> **Cross-Correlation & Confidence Limitations:** Grouping `R1+R2` and `R4+R5` removes direct algebraic/same-price redundancy, but **distinct evidence families are NOT statistically independent** (opening gap, India VIX, ATM IV, and realized price volatility routinely co-move during macro/market events). Therefore, family-based `confidence` (`HIGH`/`MEDIUM`/`LOW`) measures **heuristic evidence coverage and directional agreement across the 5 observation dimensions**, not statistical certainty, calibrated probability, or predictive accuracy. All thresholds remain strictly provisional; the 10-session screening experiment does not auto-recalibrate thresholds or establish predictive validity.
+
 All thresholds below are **provisional** (`ThresholdCalibrationConfig` in `shadow_observer/config.py`) and **require calibration** after the 10-session screening experiment:
 
 | Rule ID | Family | Metric | Provisional LOW | Provisional NORMAL | Provisional HIGH | Calibration Status |
@@ -93,7 +96,7 @@ All thresholds below are **provisional** (`ThresholdCalibrationConfig` in `shado
 | `R6_INDIA_VIX_LEVEL` | `INDIA_VIX` | `india_vix` (optional) | `< 12.0` | `12.0 – <18.0` | `>= 18.0` or surge `>= +6.0%` | Requires calibration |
 | `R7_ATM_IV_PCT` | `ATM_IV` | `atm_iv_pct` (optional) | `< 11.0%` or drop `<= -1.50 pts` | `11.0% – <20.0%` | `>= 20.0%` or expansion `>= +1.50 pts` | Requires calibration |
 
-**Deterministic Aggregation (across the 5 independent families):**
+**Deterministic Aggregation (across the 5 distinct evidence families):**
 - `HIGH VOLATILITY`: `high_fams >= 2`, OR (`high_fams >= 1` and `high_fams * 2 >= total_fams` and `low_fams == 0`).
 - `LOW VOLATILITY`: `high_fams == 0` and `low_fams * 2 >= total_fams` and `low_fams > normal_fams`.
 - `NORMAL VOLATILITY`: all other valid cases.
diff --git a/docs/SHADOW_OBSERVER_TEST_REPORT.md b/docs/SHADOW_OBSERVER_TEST_REPORT.md
index 1ae58fd..f7b7869 100644
--- a/docs/SHADOW_OBSERVER_TEST_REPORT.md
+++ b/docs/SHADOW_OBSERVER_TEST_REPORT.md
@@ -9,44 +9,34 @@
 
 ## 1. P1 Offline Test Suite Results (`tests/test_shadow_observer_p1.py`)
 
-Executed across **both** environments after all P1–P5 review fixes:
-- **WSL Python 3.12.3 (`venv/bin/python -m unittest tests/test_shadow_observer_p1.py -v`):** **`22 / 22` PASSED** (`OK`)
-- **Windows Python 3.12 (`python.exe .../tests/test_shadow_observer_p1.py -v`):** **`22 / 22` PASSED** (`OK`)
+Executed across **both** environments after all Run 5 targeted corrections:
+- **WSL Python 3.12.3 (`venv/bin/python -m unittest tests/test_shadow_observer_p1.py -v`):** **`25 / 25` PASSED** (`OK`)
+- **Windows Python 3.12 (`python.exe .../tests/test_shadow_observer_p1.py -v`):** **`25 / 25` PASSED** in `58.821s` (`OK`)
 
-### Covered Offline Scenarios (`22` Tests)
+### Covered Offline Scenarios (`25` Tests)
 
 | Test Case | Scenario Covered | Outcome |
 |---|---|---|
-| `test_01_valid_complete_snapshots_and_regimes` | Valid complete EOD + Morning snapshots (`NIFTY`, `SENSEX`), `NORMAL VOLATILITY`, JSON/MD report files | **PASS** |
-| `test_02_high_and_low_volatility_classifications` | `HIGH VOLATILITY` (`NIFTY`) and `LOW VOLATILITY` (`SENSEX`) rule differentiation | **PASS** |
-| `test_03_missing_india_vix_still_classifies_gracefully` | Missing `india_vix` recorded in `missing_optional_metrics`, still classifies | **PASS** |
-| `test_04_missing_atm_iv_still_classifies_gracefully` | Missing `atm_iv` recorded (`iv_direction="UNAVAILABLE"`), still classifies | **PASS** |
-| `test_05_stale_data_and_outside_window_rejected` | Stale morning timestamp (`STALE_DATA`) and outside `09:20–09:30 IST` (`OUTSIDE_OBSERVATION_WINDOW`) -> `INSUFFICIENT DATA` | **PASS** |
-| `test_06_missing_timestamps_rejected` | Missing/blank `source_timestamp_ist` (`MISSING_TIMESTAMP`) -> `INSUFFICIENT DATA` | **PASS** |
-| `test_07_invalid_or_incomplete_ohlcv_rejected` | `high < low`, `NaN` close, and negative volume (`INVALID_OHLCV`) -> `INSUFFICIENT DATA` | **PASS** |
-| `test_08_different_trading_dates_and_expiry_contexts` | `0-DTE` vs multi-day expiry context + inverted-date rejection | **PASS** |
-| `test_09_market_holidays_and_weekends_excluded` | Saturday (`WEEKEND_SATURDAY`) & Christmas (`MARKET_HOLIDAY`) excluded from eligible count | **PASS** |
-| `test_10_duplicate_snapshots_and_restart_idempotency` | Duplicate EOD/Morning deduplication (`DUPLICATE_IDENTICAL`, `DUPLICATE_SKIPPED`) + disk reload after restart | **PASS** |
-| `test_11_partial_collection_failure_and_recovery` | `SENSEX` exception isolated as `PARTIAL_FAILURE` while `NIFTY` succeeds; next session recovers cleanly | **PASS** |
-| `test_12_insufficient_data_when_below_min_metrics` | Insufficient metric/family count -> `INSUFFICIENT DATA` | **PASS** |
-| `test_13_static_fixture_provider_replay` | End-to-end JSON fixture replay via `StaticFixtureProvider` | **PASS** |
-| `test_14_isolation_and_zero_trading_dependency_guards` | Blocks `allow_live_api=True`, blocks writes to `logs/`, AST-verifies zero trading/broker imports, verifies protected engines do not import `shadow_observer` | **PASS** |
+| `test_01` – `test_14` | Core EOD/morning snapshots, regimes, missing VIX/IV, staleness, invalid OHLCV, calendar/holidays, idempotency, partial failure, fixture replay, AST isolation guards | **PASS** |
 | `test_15_stale_eod_timestamp_despite_acceptable_calendar_gap` | Stale EOD timestamp rejected via `reference_now_ist` despite acceptable calendar gap (`STALE_DATA`) + out-of-EOD-window rejected (`OUTSIDE_EOD_WINDOW`) | **PASS** |
 | `test_16_invalid_ohlcv_bars_rejected_even_with_valid_snapshot_ohlc` | Invalid EOD/morning bar OHLCV fails closed (`INVALID_BAR_OHLCV`) even when snapshot OHLC/VIX/IV are valid | **PASS** |
 | `test_17_duplicate_and_out_of_order_intraday_bars_rejected` | Duplicate bar timestamps (`DUPLICATE_BAR_TIMESTAMP`) and out-of-order bars (`OUT_OF_ORDER_BARS`) fail closed | **PASS** |
 | `test_18_out_of_window_bars_and_rv_vs_snapshot_window_distinction` | Verifies `09:15–09:30` RV window vs `09:20–09:30` snapshot window; rejects pre-open (`09:12`) and lookahead (`09:33`) bars (`OUTSIDE_BAR_WINDOW`) | **PASS** |
 | `test_19_bars_from_wrong_trading_date_rejected` | EOD or morning bars from a mismatched trading date fail closed (`BAR_DATE_MISMATCH`) | **PASS** |
-| `test_20_correlated_metric_family_voting_and_confidence` | Verifies correlated `R4+R5` and `R1+R2` consolidate into 1 independent family vote and opposing `HIGH`/`LOW` conflicts downgrade confidence to `LOW` | **PASS** |
+| `test_20_correlated_metric_family_voting_and_confidence` | Verifies `R4+R5` and `R1+R2` consolidate into distinct evidence families (`distinct_families_count`), non-independence disclaimer, and `LOW` confidence on opposing `HIGH`/`LOW` conflicts | **PASS** |
 | `test_21_storage_path_traversal_and_symlink_protection` | Rejects `../` path traversal tokens and symlinked root/subdirectories | **PASS** |
-| `test_22_interrupted_persistence_and_recovery_consistency` | Quarantines corrupt `observer_state.json`, cleans orphan `.tmp` files, rebuilds index from valid snapshots/JSONL via `reconcile_from_disk()`, preserves idempotency | **PASS** |
+| `test_22_interrupted_persistence_and_recovery_consistency` | Quarantines corrupt `observer_state.json`, cleans orphan `.tmp` files, rebuilds index via `reconcile_from_disk()`, preserves idempotency | **PASS** |
+| `test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness` | Verifies normal CLI `main()` & omitted `reference_now_ist` generate current IST timestamp once and reject stale EOD & stale morning snapshots | **PASS** |
+| `test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery` | Verifies `O_EXCL` lockfile never breaks a live PID lock held `>10s` (`25s`), safely reclaims dead-PID lock, and serializes 2 concurrent writer processes with 0 overlaps | **PASS** |
+| `test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent` | Verifies crash during snapshot `os.replace`, crash between state update and JSONL append, restart `reconcile_from_disk()`, and idempotency | **PASS** |
 
 ---
 
 ## 2. Full Existing Regression Suite (WSL Python 3.12.3 `venv`)
 
 - **Command:** `/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -v` (in `/home/zahsay/trading-projects/option-trailing-algo-p1`)
-- **Result:** **`118 / 118` tests PASSED** in `7.155s` (`OK`) — comprising all `96` existing baseline tests plus all `22` P1 Shadow Observer tests, with `0` skips and `0` modifications to existing tests or dependencies.
-- **Note on Windows Python 3.12:** Existing engine tests were not run on Windows Python 3.12 because project dependencies (`tzdata`, `openalgo`, etc.) reside in the WSL Linux `venv`. Only the stdlib-only P1 test suite ran on both Windows Python 3.12 (`22/22`) and WSL `venv` (`22/22`).
+- **Result:** **`121 / 121` tests PASSED** in `7.738s` (`OK`) — comprising all `96` existing baseline tests plus all `25` P1 Shadow Observer tests, with `0` skips and `0` modifications to existing tests or dependencies.
+- **Note on Windows Python 3.12:** Existing engine tests were not run on Windows Python 3.12 because project dependencies (`tzdata`, `openalgo`, etc.) reside in the WSL Linux `venv`. All `25` stdlib-only P1 tests (including native `os.name == 'nt'` `O_EXCL` lockfile & 2-process concurrency tests) ran and passed on Windows Python 3.12 as well as WSL `venv`.
 
 ---
 
diff --git a/shadow_observer/classifier.py b/shadow_observer/classifier.py
index 87ca5a0..456cc07 100644
--- a/shadow_observer/classifier.py
+++ b/shadow_observer/classifier.py
@@ -101,8 +101,8 @@ def _consolidate_eod_family(r1: RuleEvaluation, r2: RuleEvaluation) -> FamilyEva
     else:
         vote = "NORMAL"
     note = (
-        "R1 (range %) and R2 (EOD RV %) are correlated prior-day volatility measures; "
-        f"consolidated into 1 independent family vote (R1={r1.vote}, R2={r2.vote}, mean_score={mean_score:+.2f})."
+        "R1 (range %) and R2 (EOD RV %) measure closely related prior-day price volatility; "
+        f"consolidated into 1 distinct evidence family vote (R1={r1.vote}, R2={r2.vote}, mean_score={mean_score:+.2f})."
     )
     return FamilyEvaluation(
         family_id="EOD_PRICE_VOLATILITY",
@@ -189,7 +189,7 @@ class VolatilityClassifier:
                 missing_optional_metrics=list(validation.missing_optional_fields),
                 rule_trace=[],
                 family_votes=[],
-                independent_families_count=0,
+                distinct_families_count=0,
                 comparison_metrics={},
                 calibration_status=self.t.calibration_status,
                 research_disclaimer=RESEARCH_DISCLAIMER,
@@ -324,14 +324,15 @@ class VolatilityClassifier:
         available_metrics = [r.metric_name for r in evaluated_rules]
         missing_optional = [r.metric_name for r in rules if r.vote == "UNAVAILABLE"]
 
-        # 2. Consolidate correlated rules into 5 independent volatility families
+        # 2. Consolidate mechanically/directly related rules into 5 distinct evidence families
+        #    (Note: distinct evidence families are NOT assumed statistically independent.)
         family_votes: List[FamilyEvaluation] = [
             _consolidate_eod_family(r1, r2),
             FamilyEvaluation(
                 family_id="OPENING_GAP",
                 vote=r3.vote,
                 contributing_rules=[r3.rule_id] if r3.vote != "UNAVAILABLE" else [],
-                dependence_note="Standalone overnight gap dimension.",
+                dependence_note="Overnight gap evidence family (still cross-correlated with broader market volatility).",
                 rationale=f"Opening gap magnitude vote={r3.vote}.",
             ),
             _consolidate_morning_rv_family(r4, r5),
@@ -339,14 +340,14 @@ class VolatilityClassifier:
                 family_id="INDIA_VIX",
                 vote=r6.vote,
                 contributing_rules=[r6.rule_id] if r6.vote != "UNAVAILABLE" else [],
-                dependence_note="Standalone market-wide implied volatility dimension.",
+                dependence_note="Market-wide implied volatility evidence family (cross-correlated with realized vol and ATM IV).",
                 rationale=f"India VIX vote={r6.vote}." if r6.vote != "UNAVAILABLE" else "Unavailable.",
             ),
             FamilyEvaluation(
                 family_id="ATM_IV",
                 vote=r7.vote,
                 contributing_rules=[r7.rule_id] if r7.vote != "UNAVAILABLE" else [],
-                dependence_note="Standalone option-chain ATM implied volatility dimension.",
+                dependence_note="Option-chain ATM implied volatility evidence family (cross-correlated with VIX and gap).",
                 rationale=f"ATM IV vote={r7.vote}." if r7.vote != "UNAVAILABLE" else "Unavailable.",
             ),
         ]
@@ -376,7 +377,7 @@ class VolatilityClassifier:
             "dte": morning.dte,
         }
 
-        min_fams = max(1, int(self.t.min_independent_families))
+        min_fams = max(1, int(self.t.min_distinct_families))
         min_metrics = max(1, int(self.t.min_required_metrics))
         if len(active_families) < min_fams or len(evaluated_rules) < min_metrics:
             return ClassificationResult(
@@ -386,18 +387,18 @@ class VolatilityClassifier:
                 regime=REGIME_INSUFFICIENT,
                 confidence="NONE",
                 confidence_explanation=(
-                    f"Insufficient independent evidence: {len(active_families)}/{len(family_votes)} families "
+                    f"Insufficient distinct evidence: {len(active_families)}/{len(family_votes)} distinct families "
                     f"(min {min_fams}) and {len(evaluated_rules)}/{len(rules)} metrics (min {min_metrics})."
                 ),
                 summary_reasons=[
-                    f"Only {len(active_families)} independent family/families ({len(evaluated_rules)} metrics) available; "
+                    f"Only {len(active_families)} distinct evidence family/families ({len(evaluated_rules)} metrics) available; "
                     f"minimum {min_fams} families and {min_metrics} metrics required."
                 ],
                 available_metrics=available_metrics,
                 missing_optional_metrics=missing_optional,
                 rule_trace=rules,
                 family_votes=family_votes,
-                independent_families_count=len(active_families),
+                distinct_families_count=len(active_families),
                 comparison_metrics=comparison_metrics,
                 calibration_status=self.t.calibration_status,
                 research_disclaimer=RESEARCH_DISCLAIMER,
@@ -425,12 +426,12 @@ class VolatilityClassifier:
             conflict_note = "Opposing HIGH and LOW family signals reduced confidence to LOW."
         elif total_fams >= 4 and agreement_ratio >= 0.60 and not has_extreme_conflict:
             confidence = "HIGH"
-            conflict_note = "Strong coverage (>=4/5 families) and >=60% agreement without HIGH/LOW conflict."
+            conflict_note = "Strong evidence coverage (>=4/5 distinct families) and >=60% agreement without HIGH/LOW conflict."
         elif (total_fams >= 3 and agreement_ratio >= 0.50) or (
             total_fams >= 2 and agreement_ratio == 1.0 and not has_extreme_conflict
         ):
             confidence = "MEDIUM"
-            conflict_note = "Moderate family coverage or partial disagreement across available families."
+            conflict_note = "Moderate family coverage or partial disagreement across available distinct families."
         else:
             confidence = "LOW"
             conflict_note = (
@@ -440,14 +441,15 @@ class VolatilityClassifier:
             )
 
         confidence_explanation = (
-            f"{confidence}: {total_fams}/{len(family_votes)} independent families active "
+            f"{confidence}: {total_fams}/{len(family_votes)} distinct evidence families active "
             f"(HIGH={high_fams}, NORMAL={normal_fams}, LOW={low_fams}; "
             f"agreement={top_fams}/{total_fams}={agreement_ratio:.0%}). {conflict_note} "
-            "Thresholds remain provisional pending 10-session calibration."
+            "Distinct evidence families are not assumed statistically independent; "
+            "thresholds remain provisional pending 10-session calibration."
         )
 
         summary_reasons = [
-            f"Independent family votes ({total_fams}/{len(family_votes)}): HIGH={high_fams}, NORMAL={normal_fams}, LOW={low_fams}.",
+            f"Distinct evidence family votes ({total_fams}/{len(family_votes)}): HIGH={high_fams}, NORMAL={normal_fams}, LOW={low_fams}.",
             f"Raw rules ({len(evaluated_rules)}/{len(rules)}): EOD range={eod.daily_range_pct:.2f}%, gap={morning.opening_gap_pct:+.2f}%, IV={morning.iv_direction}.",
         ]
         if missing_optional:
@@ -465,7 +467,7 @@ class VolatilityClassifier:
             missing_optional_metrics=missing_optional,
             rule_trace=rules,
             family_votes=family_votes,
-            independent_families_count=total_fams,
+            distinct_families_count=total_fams,
             comparison_metrics=comparison_metrics,
             calibration_status=self.t.calibration_status,
             research_disclaimer=RESEARCH_DISCLAIMER,
diff --git a/shadow_observer/config.py b/shadow_observer/config.py
index 22dbf10..505cfd8 100644
--- a/shadow_observer/config.py
+++ b/shadow_observer/config.py
@@ -76,9 +76,9 @@ class ThresholdCalibrationConfig:
     iv_expansion_pts_high_min: float = 1.50
     iv_contraction_pts_low_max: float = -1.50
 
-    # Minimum independent volatility families (and raw metrics) required to avoid INSUFFICIENT DATA
+    # Minimum distinct evidence families (and raw metrics) required to avoid INSUFFICIENT DATA
     min_required_metrics: int = 2
-    min_independent_families: int = 2
+    min_distinct_families: int = 2
 
     # Annualization factor: 252 trading days * 375 market minutes (75 5-min or 125 3-min bars/day)
     trading_days_per_year: int = 252
@@ -121,6 +121,8 @@ class ShadowObserverConfig:
         os.path.join(REPO_ROOT, "backups"),
     )
 
-    # Live collection safety guard (remains False during offline development & Phase 1)
+    # Storage lock & live collection safety guard (allow_live_api remains False during Phase 1)
+    force_excl_lock: bool = False
+    lock_acquire_timeout_sec: float = 30.0
     allow_live_api: bool = False
     thresholds: ThresholdCalibrationConfig = field(default_factory=ThresholdCalibrationConfig)
diff --git a/shadow_observer/controller.py b/shadow_observer/controller.py
index 9953a37..cba34a4 100644
--- a/shadow_observer/controller.py
+++ b/shadow_observer/controller.py
@@ -61,6 +61,7 @@ class ShadowObserverController:
         reference_now_ist: Optional[datetime.datetime] = None,
     ) -> Dict[str, Dict[str, Any]]:
         """Collects, validates, and stores EOD snapshots independently per instrument."""
+        ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)
         outcomes: Dict[str, Dict[str, Any]] = {}
         for inst in self.cfg.instruments:
             try:
@@ -76,8 +77,8 @@ class ShadowObserverController:
                     self.logger.warning("EOD missing for %s on %s", inst, trading_date)
                     continue
 
-                snap = self.eod_collector.collect(raw, collected_at_ist=reference_now_ist)
-                val = validate_eod_snapshot(snap, self.cfg, reference_now_ist=reference_now_ist)
+                snap = self.eod_collector.collect(raw, collected_at_ist=ref_now)
+                val = validate_eod_snapshot(snap, self.cfg, reference_now_ist=ref_now)
                 if val.is_valid:
                     save_status, out_path = self.storage.save_eod_snapshot(snap)
                     self._eod_cache[(inst, trading_date)] = snap
@@ -122,7 +123,13 @@ class ShadowObserverController:
                 }
         return outcomes
 
-    def _get_or_load_eod(self, instrument: str, trading_date: str) -> Optional[EODSnapshot]:
+    def _get_or_load_eod(
+        self,
+        instrument: str,
+        trading_date: str,
+        reference_now_ist: Optional[datetime.datetime] = None,
+    ) -> Optional[EODSnapshot]:
+        ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)
         cached = self._eod_cache.get((instrument, trading_date))
         if cached is not None:
             return cached
@@ -170,8 +177,8 @@ class ShadowObserverController:
         raw = self.provider.get_eod_input(instrument, trading_date)
         if raw is None:
             return None
-        snap = self.eod_collector.collect(raw)
-        if validate_eod_snapshot(snap, self.cfg).is_valid:
+        snap = self.eod_collector.collect(raw, collected_at_ist=ref_now)
+        if validate_eod_snapshot(snap, self.cfg, reference_now_ist=ref_now).is_valid:
             self.storage.save_eod_snapshot(snap)
             self._eod_cache[(instrument, trading_date)] = snap
         return snap
@@ -186,6 +193,7 @@ class ShadowObserverController:
         reference_now_ist: Optional[datetime.datetime] = None,
     ) -> Dict[str, Any]:
         """Runs morning 9:20-9:30 IST snapshot collection, validation, classification, and reporting."""
+        ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)
         m_dt = parse_trade_date(trading_date)
         if m_dt is not None:
             from shadow_observer.validator import is_trading_day
@@ -214,7 +222,7 @@ class ShadowObserverController:
                 continue
 
             try:
-                eod_snap = self._get_or_load_eod(inst, prev_eod_date)
+                eod_snap = self._get_or_load_eod(inst, prev_eod_date, reference_now_ist=ref_now)
                 raw_morning = self.provider.get_morning_input(inst, trading_date)
                 if eod_snap is None or raw_morning is None:
                     missing_parts = []
@@ -240,10 +248,10 @@ class ShadowObserverController:
                     continue
 
                 morning_snap = self.morning_collector.collect(
-                    raw_morning, prev_eod=eod_snap, collected_at_ist=reference_now_ist
+                    raw_morning, prev_eod=eod_snap, collected_at_ist=ref_now
                 )
                 val = validate_session_pair(
-                    eod_snap, morning_snap, self.cfg, reference_now_ist=reference_now_ist
+                    eod_snap, morning_snap, self.cfg, reference_now_ist=ref_now
                 )
                 save_status = "NOT_SAVED_INVALID"
                 if val.is_valid:
@@ -301,9 +309,9 @@ class ShadowObserverController:
             trading_date=trading_date,
             prev_eod_date=prev_eod_date,
             instrument_outcomes=instrument_outcomes,
-            generated_at_ist=reference_now_ist,
+            generated_at_ist=ref_now,
         )
-        summary_report = self.reporter.generate_experiment_summary(generated_at_ist=reference_now_ist)
+        summary_report = self.reporter.generate_experiment_summary(generated_at_ist=ref_now)
         return {
             "session_report": session_report,
             "experiment_summary": summary_report,
diff --git a/shadow_observer/models.py b/shadow_observer/models.py
index 446fef2..1a735df 100644
--- a/shadow_observer/models.py
+++ b/shadow_observer/models.py
@@ -178,7 +178,7 @@ class RuleEvaluation:
 
 @dataclass
 class FamilyEvaluation:
-    """Consolidated vote for an independent volatility information family."""
+    """Consolidated vote for a distinct volatility evidence family (not assumed statistically independent)."""
 
     family_id: str
     vote: str  # HIGH | NORMAL | LOW | UNAVAILABLE
@@ -205,7 +205,7 @@ class ClassificationResult:
     missing_optional_metrics: List[str] = field(default_factory=list)
     rule_trace: List[RuleEvaluation] = field(default_factory=list)
     family_votes: List[FamilyEvaluation] = field(default_factory=list)
-    independent_families_count: int = 0
+    distinct_families_count: int = 0
     comparison_metrics: Dict[str, Any] = field(default_factory=dict)
     calibration_status: str = "PROVISIONAL_REQUIRES_10_SESSION_CALIBRATION"
     research_disclaimer: str = RESEARCH_DISCLAIMER
diff --git a/shadow_observer/storage.py b/shadow_observer/storage.py
index a050994..afb078e 100644
--- a/shadow_observer/storage.py
+++ b/shadow_observer/storage.py
@@ -1,13 +1,15 @@
-"""Hardened isolated storage, symlink/traversal guards, locking, and crash recovery."""
+"""Hardened isolated storage, symlink/traversal guards, PID-safe locking, and crash recovery."""
 
 from __future__ import annotations
 
 import contextlib
 import datetime
+import hashlib
 import json
 import logging
 import os
 import re
+import socket
 import threading
 import time
 import uuid
@@ -48,6 +50,45 @@ def _assert_no_symlinks_on_path(path: str, stop_at: Optional[str] = None) -> Non
         cur = parent
 
 
+def _is_process_alive(pid: int) -> Optional[bool]:
+    """Checks whether an OS process with `pid` is alive on the local host.
+
+    Returns True if alive, False if definitively dead/absent, or None if indeterminate.
+    """
+    if pid <= 0:
+        return False
+    if os.name == "nt":  # pragma: no cover - exercised on Windows
+        import ctypes
+
+        PROCESS_QUERY_LIMITED_INFORMATION = 0x1000
+        STILL_ACTIVE = 259
+        kernel32 = ctypes.windll.kernel32
+        handle = kernel32.OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, False, int(pid))
+        if not handle:
+            err = kernel32.GetLastError()
+            if err == 5:  # ERROR_ACCESS_DENIED -> process exists
+                return True
+            if err == 87:  # ERROR_INVALID_PARAMETER -> PID does not exist
+                return False
+            return None
+        try:
+            exit_code = ctypes.c_ulong()
+            if kernel32.GetExitCodeProcess(handle, ctypes.byref(exit_code)):
+                return exit_code.value == STILL_ACTIVE
+            return None
+        finally:
+            kernel32.CloseHandle(handle)
+    try:
+        os.kill(int(pid), 0)
+        return True
+    except ProcessLookupError:
+        return False
+    except PermissionError:
+        return True
+    except OSError:
+        return None
+
+
 def create_shadow_logger(log_dir: str, name: str = "shadow_observer.p1") -> logging.Logger:
     """Creates an isolated logger writing only inside shadow_data/p1/logs."""
     _assert_no_symlinks_on_path(log_dir)
@@ -79,7 +120,7 @@ def create_shadow_logger(log_dir: str, name: str = "shadow_observer.p1") -> logg
 
 
 class ShadowStorage:
-    """Atomic, symlink-safe, locked, recoverable persistence for P1 Shadow Observer."""
+    """Atomic, symlink-safe, PID-locked, recoverable persistence for P1 Shadow Observer."""
 
     def __init__(self, cfg: ShadowObserverConfig) -> None:
         self.cfg = cfg
@@ -128,12 +169,146 @@ class ShadowStorage:
             raise ValueError(f"Invalid target path equal to root directory: {target_path!r}")
         return abs_target
 
+    @staticmethod
+    def _read_lock_metadata(path: str) -> Optional[Dict[str, Any]]:
+        try:
+            with open(path, "r", encoding="utf-8") as f:
+                data = json.load(f)
+            return data if isinstance(data, dict) else None
+        except Exception:
+            return None
+
+    @staticmethod
+    def _remove_with_sharing_retry(path: str, timeout_sec: float = 1.0) -> bool:
+        """Removes a lockfile, retrying briefly on transient Windows sharing violations."""
+        deadline = time.monotonic() + max(0.05, timeout_sec)
+        while True:
+            try:
+                os.remove(path)
+                return True
+            except FileNotFoundError:
+                return True
+            except PermissionError:
+                # Another contender may briefly hold the lockfile open to inspect its owner PID.
+                if time.monotonic() >= deadline:
+                    return False
+                time.sleep(0.005)
+            except OSError:
+                return False
+
+    def _try_reclaim_dead_lock(self, expected_token: str, expected_pid: int) -> bool:
+        """Safely removes a confirmed-stale lockfile using an exclusive reclaim guard."""
+        reclaim_path = f"{self.lock_path}.reclaim"
+        self._assert_contained_target(reclaim_path)
+        reclaim_token = uuid.uuid4().hex
+        try:
+            rfd = os.open(reclaim_path, os.O_CREAT | os.O_EXCL | os.O_RDWR)
+            try:
+                os.write(
+                    rfd,
+                    json.dumps({"pid": os.getpid(), "token": reclaim_token}).encode("utf-8"),
+                )
+            finally:
+                os.close(rfd)
+        except (FileExistsError, PermissionError):
+            # Clean abandoned reclaim guard only if its owner PID is dead
+            r_meta = self._read_lock_metadata(reclaim_path)
+            if r_meta and _is_process_alive(int(r_meta.get("pid", 0) or 0)) is False:
+                self._remove_with_sharing_retry(reclaim_path, timeout_sec=0.2)
+            return False
+
+        try:
+            cur_meta = self._read_lock_metadata(self.lock_path)
+            if cur_meta is None:
+                return False
+            if cur_meta.get("lock_token") != expected_token:
+                return False
+            if _is_process_alive(expected_pid) is not False:
+                return False
+            return self._remove_with_sharing_retry(self.lock_path, timeout_sec=0.5)
+        except OSError:
+            return False
+        finally:
+            r_cur = self._read_lock_metadata(reclaim_path)
+            if r_cur and r_cur.get("token") == reclaim_token:
+                self._remove_with_sharing_retry(reclaim_path, timeout_sec=0.5)
+
+    @contextlib.contextmanager
+    def _excl_lock_transaction(self, acquire_timeout_sec: Optional[float] = None) -> Iterator[None]:
+        """Owner-aware O_EXCL lockfile protocol; never breaks active locks by elapsed age."""
+        timeout_s = (
+            float(acquire_timeout_sec)
+            if acquire_timeout_sec is not None
+            else float(self.cfg.lock_acquire_timeout_sec)
+        )
+        deadline = time.monotonic() + max(0.05, timeout_s)
+        local_host = socket.gethostname()
+        my_token = uuid.uuid4().hex
+        acquired = False
+        last_meta_check = 0.0
+        last_info: Optional[Dict[str, Any]] = None
+
+        while not acquired:
+            try:
+                fd = os.open(self.lock_path, os.O_CREAT | os.O_EXCL | os.O_RDWR)
+                try:
+                    payload = {
+                        "pid": os.getpid(),
+                        "tid": threading.get_ident(),
+                        "host": local_host,
+                        "lock_token": my_token,
+                        "acquired_at_epoch": time.time(),
+                    }
+                    os.write(fd, json.dumps(payload).encode("utf-8"))
+                    os.fsync(fd)
+                finally:
+                    os.close(fd)
+                acquired = True
+            except FileExistsError:
+                now_mono = time.monotonic()
+                if last_info is None or (now_mono - last_meta_check) >= 0.05:
+                    last_meta_check = now_mono
+                    info = self._read_lock_metadata(self.lock_path)
+                    if info is not None:
+                        last_info = info
+                        if info.get("host") == local_host:
+                            owner_pid = int(info.get("pid", 0) or 0)
+                            owner_token = str(info.get("lock_token") or "")
+                            if _is_process_alive(owner_pid) is False and owner_token:
+                                if self._try_reclaim_dead_lock(owner_token, owner_pid):
+                                    last_info = None
+                                    continue
+                if now_mono >= deadline:
+                    owner_desc = (
+                        f"PID {last_info.get('pid')} on {last_info.get('host')}"
+                        if isinstance(last_info, dict)
+                        else "unreadable/initializing owner"
+                    )
+                    raise TimeoutError(
+                        f"Timed out after {timeout_s:.2f}s waiting for active shadow storage lock ({owner_desc})"
+                    )
+                time.sleep(0.01)
+            except PermissionError:
+                # Windows raises PermissionError transiently if lockfile is delete-pending.
+                if time.monotonic() >= deadline:
+                    raise TimeoutError(
+                        f"Timed out after {timeout_s:.2f}s waiting for Windows lockfile deletion"
+                    )
+                time.sleep(0.01)
+
+        try:
+            yield
+        finally:
+            cur = self._read_lock_metadata(self.lock_path)
+            if cur is not None and cur.get("lock_token") == my_token:
+                self._remove_with_sharing_retry(self.lock_path, timeout_sec=1.5)
+
     @contextlib.contextmanager
-    def _locked_transaction(self) -> Iterator[None]:
+    def _locked_transaction(self, acquire_timeout_sec: Optional[float] = None) -> Iterator[None]:
         """Provides in-process + cross-process serialization for state & JSONL updates."""
         with self._io_lock:
             self._assert_contained_target(self.lock_path)
-            if fcntl is not None:
+            if fcntl is not None and not self.cfg.force_excl_lock:
                 with open(self.lock_path, "a+", encoding="utf-8") as lf:
                     fcntl.flock(lf.fileno(), fcntl.LOCK_EX)
                     try:
@@ -141,27 +316,8 @@ class ShadowStorage:
                     finally:
                         fcntl.flock(lf.fileno(), fcntl.LOCK_UN)
             else:
-                acquired = False
-                deadline = time.monotonic() + 10.0
-                while not acquired:
-                    try:
-                        fd = os.open(self.lock_path, os.O_CREAT | os.O_EXCL | os.O_RDWR)
-                        os.close(fd)
-                        acquired = True
-                    except FileExistsError:
-                        if time.monotonic() >= deadline:
-                            try:
-                                os.remove(self.lock_path)
-                            except OSError:
-                                pass
-                        time.sleep(0.01)
-                try:
+                with self._excl_lock_transaction(acquire_timeout_sec=acquire_timeout_sec):
                     yield
-                finally:
-                    try:
-                        os.remove(self.lock_path)
-                    except OSError:
-                        pass
 
     def _cleanup_orphaned_temps(self) -> None:
         for dir_path in (self.snapshots_dir, self.reports_dir, self.state_dir):
@@ -210,6 +366,36 @@ class ShadowStorage:
             "partial_failures": [],
         }
 
+    def _read_valid_jsonl_records_unlocked(self) -> Tuple[Dict[str, Dict[str, Any]], bool]:
+        """Reads valid classification records from JSONL; reports if any corrupt/partial lines existed."""
+        records: Dict[str, Dict[str, Any]] = {}
+        had_corrupt = False
+        if not os.path.isfile(self.history_jsonl_path) or os.path.islink(self.history_jsonl_path):
+            return records, False
+        try:
+            with open(self.history_jsonl_path, "r", encoding="utf-8") as f:
+                for raw_line in f:
+                    line = raw_line.strip()
+                    if not line:
+                        continue
+                    try:
+                        rec = json.loads(line)
+                    except Exception:
+                        had_corrupt = True
+                        continue
+                    if not isinstance(rec, dict):
+                        had_corrupt = True
+                        continue
+                    inst = str(rec.get("instrument", "")).upper()
+                    t_date = str(rec.get("trading_date", ""))
+                    if not inst or not t_date:
+                        had_corrupt = True
+                        continue
+                    records[f"{inst}:{t_date}"] = rec
+        except Exception:
+            had_corrupt = True
+        return records, had_corrupt
+
     def _rebuild_state_from_disk(self) -> Dict[str, Any]:
         """Rebuilds index state from persisted snapshot files and valid JSONL records."""
         rebuilt = self._empty_state()
@@ -231,8 +417,6 @@ class ShadowStorage:
                         continue
                     payload_for_hash = dict(data)
                     payload_for_hash.pop("collected_at_ist", None)
-                    import hashlib
-
                     c_hash = hashlib.sha256(
                         json.dumps(payload_for_hash, sort_keys=True, default=str).encode("utf-8")
                     ).hexdigest()
@@ -250,31 +434,14 @@ class ShadowStorage:
                 except Exception:
                     continue
 
-        if os.path.isfile(self.history_jsonl_path) and not os.path.islink(self.history_jsonl_path):
-            try:
-                with open(self.history_jsonl_path, "r", encoding="utf-8") as f:
-                    for raw_line in f:
-                        line = raw_line.strip()
-                        if not line:
-                            continue
-                        try:
-                            rec = json.loads(line)
-                        except Exception:
-                            continue
-                        if not isinstance(rec, dict):
-                            continue
-                        inst = str(rec.get("instrument", "")).upper()
-                        t_date = str(rec.get("trading_date", ""))
-                        if not inst or not t_date:
-                            continue
-                        key = f"{inst}:{t_date}"
-                        rebuilt["session_classifications"][key] = rec
-                        if rec.get("regime") and rec.get("regime") != "INSUFFICIENT DATA":
-                            if t_date not in rebuilt["eligible_sessions"]:
-                                rebuilt["eligible_sessions"].append(t_date)
-                rebuilt["eligible_sessions"].sort()
-            except Exception:
-                pass
+        jsonl_recs, _ = self._read_valid_jsonl_records_unlocked()
+        for key, rec in jsonl_recs.items():
+            rebuilt["session_classifications"][key] = rec
+            t_date = str(rec.get("trading_date", ""))
+            if rec.get("regime") and rec.get("regime") != "INSUFFICIENT DATA":
+                if t_date and t_date not in rebuilt["eligible_sessions"]:
+                    rebuilt["eligible_sessions"].append(t_date)
+        rebuilt["eligible_sessions"].sort()
         return rebuilt
 
     def _load_or_recover_state_unlocked(self) -> Dict[str, Any]:
@@ -311,7 +478,7 @@ class ShadowStorage:
             self._atomic_write_json(self.state_path, state)
 
     def reconcile_from_disk(self) -> Dict[str, Any]:
-        """Reconciles state index with persisted snapshots/JSONL after interrupted runs."""
+        """Bidirectionally reconciles state index, snapshots, and JSONL after interrupted runs."""
         with self._locked_transaction():
             self._cleanup_orphaned_temps()
             cur = self._load_or_recover_state_unlocked()
@@ -324,6 +491,22 @@ class ShadowStorage:
                     cur["eligible_sessions"].append(dt)
             cur["eligible_sessions"].sort()
             self._atomic_write_json(self.state_path, cur)
+
+            # Repair JSONL if it had partial/corrupt trailing lines or missed a state classification
+            jsonl_recs, had_corrupt = self._read_valid_jsonl_records_unlocked()
+            state_cls = cur.get("session_classifications", {})
+            missing_in_jsonl = [k for k in state_cls if k not in jsonl_recs]
+            if had_corrupt or missing_in_jsonl:
+                merged_jsonl = dict(jsonl_recs)
+                for k in missing_in_jsonl:
+                    merged_jsonl[k] = state_cls[k]
+                lines = [
+                    json.dumps(merged_jsonl[k], ensure_ascii=False)
+                    for k in sorted(merged_jsonl)
+                ]
+                content = ("\n".join(lines) + "\n") if lines else ""
+                self._atomic_write_text(self.history_jsonl_path, content)
+
             return cur
 
     def record_partial_failure(
diff --git a/shadow_observer/validator.py b/shadow_observer/validator.py
index 13ed472..eae2953 100644
--- a/shadow_observer/validator.py
+++ b/shadow_observer/validator.py
@@ -151,6 +151,7 @@ def validate_eod_snapshot(
     reference_now_ist: Optional[datetime.datetime] = None,
 ) -> ValidationResult:
     """Validates an EOD snapshot including close window, age freshness, OHLCV, and intraday bars."""
+    ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)
     if snapshot is None:
         return ValidationResult(
             is_valid=False,
@@ -205,15 +206,14 @@ def validate_eod_snapshot(
                     f"EOD snapshot timestamp {t_ist.strftime('%H:%M:%S')} IST outside "
                     f"{cfg.eod_window_start.strftime('%H:%M')}-{cfg.eod_window_end.strftime('%H:%M')} IST window"
                 )
-        if reference_now_ist is not None:
-            age_sec = (reference_now_ist.astimezone(IST) - src_ts).total_seconds()
-            if age_sec < -60.0:
-                errors.append(f"EOD source_timestamp_ist is in the future relative to reference clock ({age_sec:.1f}s)")
-            elif age_sec > cfg.max_eod_staleness_sec:
-                stale_fields.append("eod_source_timestamp")
-                errors.append(
-                    f"EOD snapshot is stale ({age_sec:.1f}s > max {cfg.max_eod_staleness_sec:.1f}s)"
-                )
+        age_sec = (ref_now - src_ts).total_seconds()
+        if age_sec < -60.0:
+            errors.append(f"EOD source_timestamp_ist is in the future relative to reference clock ({age_sec:.1f}s)")
+        elif age_sec > cfg.max_eod_staleness_sec:
+            stale_fields.append("eod_source_timestamp")
+            errors.append(
+                f"EOD snapshot is stale ({age_sec:.1f}s > max {cfg.max_eod_staleness_sec:.1f}s)"
+            )
 
     errors.extend(
         validate_ohlcv_values(
@@ -283,6 +283,7 @@ def validate_session_pair(
     reference_now_ist: Optional[datetime.datetime] = None,
 ) -> ValidationResult:
     """Validates paired EOD + Morning snapshots for calendar eligibility, EOD/morning freshness, bars, and OHLCV."""
+    ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)
     if morning is None:
         return ValidationResult(
             is_valid=False,
@@ -309,8 +310,8 @@ def validate_session_pair(
             errors=[f"Morning date {morning.trading_date} is a non-trading day ({cal_reason})"],
         )
 
-    # Pass reference_now_ist so EOD timestamp freshness is enforced during morning session validation (P1 fix).
-    eod_val = validate_eod_snapshot(eod, cfg, reference_now_ist=reference_now_ist)
+    # Always enforce EOD timestamp freshness using ref_now (defaults to current IST when omitted).
+    eod_val = validate_eod_snapshot(eod, cfg, reference_now_ist=ref_now)
     if not eod_val.is_valid:
         return ValidationResult(
             is_valid=False,
@@ -359,15 +360,14 @@ def validate_session_pair(
                     f"Morning snapshot timestamp {t_ist.strftime('%H:%M:%S')} IST outside "
                     f"{cfg.morning_window_start.strftime('%H:%M')}-{cfg.morning_window_end.strftime('%H:%M')} IST window"
                 )
-        if reference_now_ist is not None:
-            age_sec = (reference_now_ist.astimezone(IST) - m_ts).total_seconds()
-            if age_sec < -60.0:
-                errors.append(f"Morning timestamp is in the future ({age_sec:.1f}s)")
-            elif age_sec > cfg.max_morning_staleness_sec:
-                stale_fields.append("morning_source_timestamp")
-                errors.append(
-                    f"Morning snapshot is stale ({age_sec:.1f}s > max {cfg.max_morning_staleness_sec:.1f}s)"
-                )
+        age_sec = (ref_now - m_ts).total_seconds()
+        if age_sec < -60.0:
+            errors.append(f"Morning timestamp is in the future ({age_sec:.1f}s)")
+        elif age_sec > cfg.max_morning_staleness_sec:
+            stale_fields.append("morning_source_timestamp")
+            errors.append(
+                f"Morning snapshot is stale ({age_sec:.1f}s > max {cfg.max_morning_staleness_sec:.1f}s)"
+            )
 
     errors.extend(
         validate_ohlcv_values(
diff --git a/tests/test_shadow_observer_p1.py b/tests/test_shadow_observer_p1.py
index 73bc497..e7f9d99 100644
--- a/tests/test_shadow_observer_p1.py
+++ b/tests/test_shadow_observer_p1.py
@@ -21,6 +21,7 @@ from shadow_observer import (
     ShadowObserverConfig,
     ShadowObserverController,
 )
+from shadow_observer.collectors import EODSnapshotCollector
 from shadow_observer.config import IST
 from shadow_observer.models import (
     REGIME_HIGH_VOL,
@@ -377,9 +378,10 @@ class TestShadowObserverP1(unittest.TestCase):
         self.provider.register_morning(_sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84150.0))
 
         ctrl1 = ShadowObserverController(self.provider, self.cfg)
-        e1 = ctrl1.collect_eod("2026-12-07")
+        eod_ref = datetime.datetime.fromisoformat("2026-12-07T15:35:00+05:30")
+        e1 = ctrl1.collect_eod("2026-12-07", reference_now_ist=eod_ref)
         self.assertEqual(e1["NIFTY"]["status"], "SAVED")
-        e2 = ctrl1.collect_eod("2026-12-07")
+        e2 = ctrl1.collect_eod("2026-12-07", reference_now_ist=eod_ref)
         self.assertEqual(e2["NIFTY"]["status"], "DUPLICATE_IDENTICAL")
 
         # Simulate restart: new controller instance with empty provider for EOD reads persisted disk EOD
@@ -737,7 +739,8 @@ class TestShadowObserverP1(unittest.TestCase):
         nifty_cls = out["session_report"]["instruments"]["NIFTY"]["classification"]
         self.assertEqual(nifty_cls["regime"], REGIME_NORMAL_VOL)
         self.assertEqual(nifty_cls["confidence"], "HIGH")
-        self.assertEqual(nifty_cls["independent_families_count"], 5)
+        self.assertEqual(nifty_cls["distinct_families_count"], 5)
+        self.assertIn("not assumed statistically independent", nifty_cls["confidence_explanation"])
         fam_map = {f["family_id"]: f["vote"] for f in nifty_cls["family_votes"]}
         self.assertEqual(fam_map["MORNING_INTRADAY_VOL"], "HIGH")
         self.assertEqual(fam_map["OPENING_GAP"], "NORMAL")
@@ -833,6 +836,335 @@ class TestShadowObserverP1(unittest.TestCase):
         self.assertEqual(res2["experiment_summary"]["eligible_sessions_completed"], 1)
         ctrl2.close()
 
+    def test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness(self) -> None:
+        import io
+        import subprocess
+        from contextlib import redirect_stdout
+        from unittest.mock import patch
+        import shadow_observer.controller as ctrl_mod
+        import shadow_observer.validator as val_mod
+
+        fixture_dir = os.path.join(self.tmp_dir.name, "cli_fixtures")
+        os.makedirs(os.path.join(fixture_dir, "eod"), exist_ok=True)
+        os.makedirs(os.path.join(fixture_dir, "morning"), exist_ok=True)
+
+        def _write_eod_json(t_date: str) -> None:
+            payload = {
+                "instrument": "NIFTY",
+                "trading_date": t_date,
+                "source_timestamp_ist": f"{t_date}T15:30:00+05:30",
+                "index_open": 26000.0,
+                "index_high": 26150.0,
+                "index_low": 25920.0,
+                "index_close": 26080.0,
+                "india_vix": 14.2,
+                "india_vix_prev_close": 13.9,
+                "atm_iv_pct": 14.5,
+                "bars": [
+                    {"timestamp_ist": f"{t_date}T15:00:00+05:30", "open": 26050, "high": 26070, "low": 26040, "close": 26060},
+                    {"timestamp_ist": f"{t_date}T15:03:00+05:30", "open": 26060, "high": 26080, "low": 26055, "close": 26072},
+                    {"timestamp_ist": f"{t_date}T15:06:00+05:30", "open": 26072, "high": 26085, "low": 26068, "close": 26080},
+                ],
+            }
+            with open(os.path.join(fixture_dir, "eod", f"NIFTY_{t_date}.json"), "w", encoding="utf-8") as f:
+                json.dump(payload, f)
+
+        def _write_morning_json(t_date: str, ts_hhmm: str = "09:27:00") -> None:
+            payload = {
+                "instrument": "NIFTY",
+                "trading_date": t_date,
+                "source_timestamp_ist": f"{t_date}T{ts_hhmm}+05:30",
+                "open_price": 26140.0,
+                "morning_high": 26165.0,
+                "morning_low": 26120.0,
+                "morning_price": 26155.0,
+                "india_vix": 14.4,
+                "atm_iv_pct": 14.7,
+                "atm_ce_premium": 180.0,
+                "atm_pe_premium": 170.0,
+                "bars": [
+                    {"timestamp_ist": f"{t_date}T09:15:00+05:30", "open": 26140, "high": 26150, "low": 26130, "close": 26145},
+                    {"timestamp_ist": f"{t_date}T09:18:00+05:30", "open": 26145, "high": 26160, "low": 26140, "close": 26150},
+                    {"timestamp_ist": f"{t_date}T09:21:00+05:30", "open": 26150, "high": 26165, "low": 26145, "close": 26155},
+                ],
+            }
+            with open(os.path.join(fixture_dir, "morning", f"NIFTY_{t_date}.json"), "w", encoding="utf-8") as f:
+                json.dump(payload, f)
+
+        # 1. Real unpatched CLI subprocess execution on an old 2026-12-01 EOD / 2026-12-02 morning fixture
+        #    proves default wall-clock IST timestamp is generated inside main() and rejects stale snapshots.
+        _write_eod_json("2026-12-01")
+        _write_morning_json("2026-12-02", "09:27:00")
+        cli_root_stale = os.path.join(self.tmp_dir.name, "cli_real_stale")
+        proc = subprocess.run(
+            [
+                sys.executable,
+                "-m",
+                "shadow_observer.controller",
+                "--fixture-dir",
+                fixture_dir,
+                "--eod-date",
+                "2026-12-01",
+                "--morning-date",
+                "2026-12-02",
+                "--data-root",
+                cli_root_stale,
+            ],
+            cwd=REPO_ROOT,
+            capture_output=True,
+            text=True,
+            check=True,
+        )
+        cli_report_stale = json.loads(proc.stdout)
+        self.assertEqual(cli_report_stale["instruments"]["NIFTY"]["validation"]["status_code"], "STALE_DATA")
+        self.assertEqual(cli_report_stale["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
+
+        # 2. Simulate CLI main() running at 2026-12-08 09:28:00 IST with NO explicit reference_now_ist:
+        fixed_now = datetime.datetime.fromisoformat("2026-12-08T09:28:00+05:30")
+
+        class _FakeDateTimeModule:
+            date = datetime.date
+            time = datetime.time
+            timedelta = datetime.timedelta
+            timezone = datetime.timezone
+
+            class datetime(datetime.datetime):
+                @classmethod
+                def now(cls, tz=None):
+                    return fixed_now if tz is None else fixed_now.astimezone(tz)
+
+        _write_eod_json("2026-12-07")
+        _write_morning_json("2026-12-08", "09:27:00")
+        cli_root_ok = os.path.join(self.tmp_dir.name, "cli_ok")
+        with (
+            patch.object(ctrl_mod, "datetime", _FakeDateTimeModule),
+            patch.object(val_mod, "datetime", _FakeDateTimeModule),
+            patch.object(
+                sys,
+                "argv",
+                [
+                    "shadow_observer.controller",
+                    "--fixture-dir",
+                    fixture_dir,
+                    "--eod-date",
+                    "2026-12-07",
+                    "--morning-date",
+                    "2026-12-08",
+                    "--data-root",
+                    cli_root_ok,
+                ],
+            ),
+        ):
+            buf = io.StringIO()
+            with redirect_stdout(buf):
+                rc = ctrl_mod.main()
+            self.assertEqual(rc, 0)
+            out_ok = json.loads(buf.getvalue())
+            self.assertEqual(out_ok["instruments"]["NIFTY"]["classification"]["regime"], REGIME_NORMAL_VOL)
+            self.assertEqual(out_ok["instruments"]["NIFTY"]["morning_snapshot"]["collected_at_ist"], fixed_now.isoformat())
+
+        # 3. Same clock (2026-12-08 09:28:00 IST), omitted reference_now_ist:
+        #    - Stale EOD (2026-12-03 -> >4 days) rejected as STALE_DATA
+        #    - Stale Morning (09:21:00 -> 420s > 300s) rejected as STALE_DATA
+        _write_eod_json("2026-12-03")
+        with (
+            patch.object(ctrl_mod, "datetime", _FakeDateTimeModule),
+            patch.object(val_mod, "datetime", _FakeDateTimeModule),
+        ):
+            ctrl = ShadowObserverController(
+                StaticFixtureProvider(fixture_dir),
+                ShadowObserverConfig(data_root=os.path.join(self.tmp_dir.name, "omitted_ref_eod")),
+            )
+            res_stale_eod = ctrl.run_morning_session("2026-12-08", "2026-12-03")
+            self.assertEqual(res_stale_eod["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "STALE_DATA")
+            self.assertEqual(res_stale_eod["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
+            ctrl.close()
+
+            _write_morning_json("2026-12-08", "09:21:00")
+            ctrl_m = ShadowObserverController(
+                StaticFixtureProvider(fixture_dir),
+                ShadowObserverConfig(data_root=os.path.join(self.tmp_dir.name, "omitted_ref_morn")),
+            )
+            res_stale_morn = ctrl_m.run_morning_session("2026-12-08", "2026-12-07")
+            self.assertEqual(res_stale_morn["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "STALE_DATA")
+            self.assertEqual(res_stale_morn["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
+            ctrl_m.close()
+
+    def test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery(self) -> None:
+        import socket
+        import subprocess
+        import time
+        from dataclasses import replace
+        from shadow_observer.storage import ShadowStorage
+
+        excl_cfg = replace(
+            self.cfg,
+            data_root=os.path.join(self.tmp_dir.name, "excl_lock_p1"),
+            force_excl_lock=True,
+            lock_acquire_timeout_sec=10.0,
+        )
+        storage = ShadowStorage(excl_cfg)
+
+        # A. Active lock held >10s (25s old) by a live PID must NOT be broken/deleted
+        live_lock_payload = {
+            "pid": os.getpid(),
+            "tid": 999999,
+            "host": socket.gethostname(),
+            "lock_token": "live-owner-over-10s",
+            "acquired_at_epoch": time.time() - 25.0,
+        }
+        with open(storage.lock_path, "w", encoding="utf-8") as f:
+            json.dump(live_lock_payload, f)
+        try:
+            with self.assertRaises(TimeoutError):
+                with storage._locked_transaction(acquire_timeout_sec=0.25):
+                    pass  # pragma: no cover
+            # Verify live owner's lockfile is still intact
+            self.assertTrue(os.path.isfile(storage.lock_path))
+            with open(storage.lock_path, "r", encoding="utf-8") as f:
+                preserved = json.load(f)
+            self.assertEqual(preserved["lock_token"], "live-owner-over-10s")
+        finally:
+            if os.path.exists(storage.lock_path):
+                os.remove(storage.lock_path)
+
+        # B. Stale lock held by a terminated PID must be safely reclaimed and recovered
+        dead_proc = subprocess.Popen([sys.executable, "-c", "pass"])
+        dead_proc.wait(timeout=10)
+        stale_lock_payload = {
+            "pid": dead_proc.pid,
+            "tid": 1,
+            "host": socket.gethostname(),
+            "lock_token": "dead-owner-token",
+            "acquired_at_epoch": time.time() - 2.0,
+        }
+        with open(storage.lock_path, "w", encoding="utf-8") as f:
+            json.dump(stale_lock_payload, f)
+
+        collector = EODSnapshotCollector(excl_cfg)
+        eod_snap = collector.collect(
+            _sample_eod("NIFTY", "2026-12-07"),
+            collected_at_ist=datetime.datetime.fromisoformat("2026-12-07T15:35:00+05:30"),
+        )
+        status, _ = storage.save_eod_snapshot(eod_snap)
+        self.assertEqual(status, "SAVED")
+        self.assertFalse(os.path.exists(storage.lock_path))
+
+        # C. Two real concurrent writer processes using O_EXCL lockfile protocol
+        #    Verify no overlapping critical sections and no corrupted state.
+        conc_root = os.path.join(self.tmp_dir.name, "excl_concurrent_writers")
+        worker_code = (
+            "import datetime, json, os, sys, time\n"
+            "sys.path.insert(0, sys.argv[1])\n"
+            "from shadow_observer.config import ShadowObserverConfig\n"
+            "from shadow_observer.models import ClassificationResult, EODSnapshot\n"
+            "from shadow_observer.storage import ShadowStorage\n"
+            "root = sys.argv[2]\n"
+            "wid = sys.argv[3]\n"
+            "active_marker = os.path.join(root, 'state', 'active_writer.txt')\n"
+            "cfg = ShadowObserverConfig(data_root=root, force_excl_lock=True, lock_acquire_timeout_sec=15.0)\n"
+            "st = ShadowStorage(cfg)\n"
+            "for idx in range(1, 6):\n"
+            "    tdate = f'2026-11-{10 + idx:02d}' if wid == 'A' else f'2026-11-{20 + idx:02d}'\n"
+            "    inst = 'NIFTY' if wid == 'A' else 'SENSEX'\n"
+            "    snap = EODSnapshot(inst, tdate, '2026-12-07T15:30:00+05:30', f'{tdate}T15:30:00+05:30', 26000.0, 26100.0, 25950.0, 26050.0, 150.0, 0.5758)\n"
+            "    res, _ = st.save_eod_snapshot(snap)\n"
+            "    assert res == 'SAVED', res\n"
+            "    with st._locked_transaction():\n"
+            "        assert not os.path.exists(active_marker), 'Overlap detected!'\n"
+            "        with open(active_marker, 'w', encoding='utf-8') as mf: mf.write(wid)\n"
+            "        time.sleep(0.02)\n"
+            "        os.remove(active_marker)\n"
+            "    cls = ClassificationResult(inst, tdate, tdate, 'NORMAL VOLATILITY', 'MEDIUM')\n"
+            "    rstat = st.record_classification(cls, eligible_session=True)\n"
+            "    assert rstat == 'RECORDED', rstat\n"
+        )
+        p_a = subprocess.Popen([sys.executable, "-c", worker_code, REPO_ROOT, conc_root, "A"], stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
+        p_b = subprocess.Popen([sys.executable, "-c", worker_code, REPO_ROOT, conc_root, "B"], stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)
+        out_a, err_a = p_a.communicate(timeout=30)
+        out_b, err_b = p_b.communicate(timeout=30)
+        self.assertEqual(p_a.returncode, 0, f"Worker A failed: {err_a}")
+        self.assertEqual(p_b.returncode, 0, f"Worker B failed: {err_b}")
+
+        conc_storage = ShadowStorage(ShadowObserverConfig(data_root=conc_root, force_excl_lock=True))
+        final_state = conc_storage.load_state()
+        self.assertEqual(len(final_state["eod_snapshots"]), 10)
+        self.assertEqual(len(final_state["session_classifications"]), 10)
+        with open(conc_storage.history_jsonl_path, "r", encoding="utf-8") as f:
+            jsonl_lines = [ln.strip() for ln in f if ln.strip()]
+        self.assertEqual(len(jsonl_lines), 10)
+        for ln in jsonl_lines:
+            self.assertIsInstance(json.loads(ln), dict)
+
+    def test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent(self) -> None:
+        from unittest.mock import patch
+        from shadow_observer.collectors import EODSnapshotCollector
+        from shadow_observer.storage import ShadowStorage
+
+        storage = ShadowStorage(self.cfg)
+        collector = EODSnapshotCollector(self.cfg)
+        snap1 = collector.collect(
+            _sample_eod("NIFTY", "2026-12-07"),
+            collected_at_ist=datetime.datetime.fromisoformat("2026-12-07T15:35:00+05:30"),
+        )
+        self.assertEqual(storage.save_eod_snapshot(snap1)[0], "SAVED")
+
+        # 1. Crash during snapshot persistence (os.replace fails inside save_eod_snapshot)
+        snap2 = collector.collect(
+            _sample_eod("SENSEX", "2026-12-07", base_price=84000.0, range_pts=720.0),
+            collected_at_ist=datetime.datetime.fromisoformat("2026-12-07T15:35:00+05:30"),
+        )
+        with patch("shadow_observer.storage.os.replace", side_effect=OSError("Simulated crash during snapshot replace")):
+            with self.assertRaises(OSError):
+                storage.save_eod_snapshot(snap2)
+
+        # Target SENSEX snapshot must NOT exist, no .tmp left behind, NIFTY preserved
+        self.assertIsNone(storage.load_eod_snapshot("SENSEX", "2026-12-07"))
+        self.assertIsNotNone(storage.load_eod_snapshot("NIFTY", "2026-12-07"))
+        leftover_tmps = [fn for fn in os.listdir(storage.snapshots_dir) if fn.endswith(".tmp")]
+        self.assertEqual(leftover_tmps, [])
+        self.assertNotIn("SENSEX:2026-12-07", storage.load_state()["eod_snapshots"])
+
+        # 2. Crash between state update and JSONL append:
+        #    State gets updated with NIFTY:2026-12-08 classification, while JSONL append crashes!
+        cls_obj = ClassificationResult(
+            instrument="NIFTY",
+            trading_date="2026-12-08",
+            prev_eod_date="2026-12-07",
+            regime=REGIME_NORMAL_VOL,
+            confidence="HIGH",
+        )
+        real_open = open
+
+        def _fail_jsonl_append(path, mode="r", *args, **kwargs):
+            if os.path.abspath(str(path)) == os.path.abspath(storage.history_jsonl_path) and "a" in mode:
+                raise OSError("Simulated crash before JSONL append")
+            return real_open(path, mode, *args, **kwargs)
+
+        with patch("builtins.open", side_effect=_fail_jsonl_append):
+            with self.assertRaises(OSError):
+                storage.record_classification(cls_obj, eligible_session=True)
+
+        # Confirm state has the record while JSONL is still missing/empty
+        self.assertIn("NIFTY:2026-12-08", storage.load_state()["session_classifications"])
+        self.assertFalse(os.path.exists(storage.history_jsonl_path))
+
+        # 3. Restart & reconcile_from_disk() repairs JSONL from state cleanly & preserves idempotency
+        storage_restarted = ShadowStorage(self.cfg)
+        reconciled = storage_restarted.reconcile_from_disk()
+        self.assertIn("NIFTY:2026-12-08", reconciled["session_classifications"])
+        self.assertTrue(os.path.isfile(storage_restarted.history_jsonl_path))
+        with open(storage_restarted.history_jsonl_path, "r", encoding="utf-8") as f:
+            rows = [json.loads(ln) for ln in f if ln.strip()]
+        self.assertEqual(len(rows), 1)
+        self.assertEqual(rows[0]["instrument"], "NIFTY")
+        self.assertEqual(rows[0]["trading_date"], "2026-12-08")
+        # Subsequent call remains idempotent (no duplicate JSONL entry)
+        self.assertEqual(storage_restarted.record_classification(cls_obj, eligible_session=True), "DUPLICATE_SKIPPED")
+        with open(storage_restarted.history_jsonl_path, "r", encoding="utf-8") as f:
+            rows_after = [json.loads(ln) for ln in f if ln.strip()]
+        self.assertEqual(len(rows_after), 1)
+
 
 if __name__ == "__main__":
     unittest.main()
```

---

## 2. Final Branch & Clean Git Status

Verified in `/home/zahsay/trading-projects/option-trailing-algo-p1`:

```text
16b3791f5c73ec3d238476683ce559ab60151379
## feature/shadow-observer-p1

16b3791 fix(storage): retry transient Windows lockfile sharing violations on O_EXCL release
7856c63 fix(shadow-observer): enforce default IST freshness, PID-safe O_EXCL lock recovery, and Run 5 tests
f93261a fix(shadow-observer): address P1-P5 review findings and add 8 regression tests
e9d74c4 feat(shadow-observer): add isolated P1 EOD-to-morning research observer and docs
badca1c Merge feat/phase2-engine-alignment into dev: Phase 2 alignment, Round 6B fixes, EOD collector, and ops docs
```

- Working tree in `option-trailing-algo-p1` is completely clean (`## feature/shadow-observer-p1`, zero modified/untracked files).
- Diff outside `shadow_observer/`, `tests/test_shadow_observer_p1.py`, and `docs/SHADOW_OBSERVER_*` (`git diff --stat badca1c..16b3791 -- ':!shadow_observer' ':!tests/test_shadow_observer_p1.py' ':!docs/SHADOW_OBSERVER_*'`) is **empty** (zero lines changed).

---

## 3. Protected-File Hash Verification (`SHA256`)

Verified in `/home/zahsay/trading-projects/option-trailing-algo-p1` and matched against `backups/baseline_2026-12-07_round6b/SHA256SUMS.txt` in `/home/zahsay/trading-projects/option-trailing-algo`:

```text
a656bf3287800ab528de0ff5b19ed349a5e20536fff6ed4b6d6346370f1517d1  engines/equity_intraday/engine.py
655e2a6af46ffe7f7f99c2f159d111ee4805678306e6f7a3b6d31021cf709e7e  tests/test_equity_sweep_v2.py
52503c4124262cda28bda0c9359bcc289dab4eff5cf867eff8258c99cd3b8115  tests/test_internet_outage_recovery.py
9705f797be5d3531a088d44d8c0e2a7b6e65e1cdf6b19885c4dcee95c7c63462  broker_adapter.py
b995d12fa762ae32a784a964a5a212286431f7deaf37bfc735bb56f93a8a0845  config.py
4b2fb21b1ed19446a7be74b976be2e9e800bd8080936b88bf20099647614494f  engines/options_momentum/engine.py
2d1ac9a001127c54813bd93e9746ccaec20f9c7441ef8ce20da13ce10b95a6b2  engines/liquidity_vwap/engine.py
fc219fa1103391e56025a5722b7c3cd1cf1ade5ec5140cf2860f431cf5c3b3bc  engines/liquidity_vwap/live_runner.py
```

And in `/home/zahsay/trading-projects/option-trailing-algo` (`dev`):
```text
engines/equity_intraday/engine.py: OK
tests/test_equity_sweep_v2.py: OK
tests/test_internet_outage_recovery.py: OK
```

---

## 4. Full WSL Regression Test Output (`121 / 121`)

Executed in `/home/zahsay/trading-projects/option-trailing-algo-p1` via `/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -p 'test_*.py' -v` against the final `.py` code (full raw output preserved in [steps/312/output.txt](file:///C:/Users/HP/.gemini/antigravity/brain/06b660c1-132b-4558-87ed-2cd820489b82/.system_generated/steps/312/output.txt)):

- **Total:** **`121 / 121` PASSED** in `7.738s` (`OK`, exit code `0`, zero skips, zero errors, zero failures):
  - `test_commit6_options_midday_vol`: `3/3 ok`
  - `test_commit7_equity_bidir_atr`: `3/3 ok`
  - `test_commit8_liq_vwap_v2`: `3/3 ok`
  - `test_commit9_lot_rollover`: `3/3 ok`
  - `test_eod_collector`: `4/4 ok`
  - `test_equity_sweep_v2`: `11/11 ok`
  - `test_internet_outage_recovery`: `16/16 ok`
  - `test_liq_vwap_acceptance`: `22/22 ok`
  - `test_phase2_alignment`: `4/4 ok`
  - `test_round6a_connectivity`: `4/4 ok`
  - `test_shadow_observer_p1`: `25/25 ok` (and re-run standalone on final commit `16b3791` in `2.681s`: **`25/25 ok`**)
  - `test_ws1_freeze_box`: `6/6 ok`
  - `test_ws2_equity_feed_health`: `4/4 ok`
  - `test_ws3_options_capital_band`: `4/4 ok`
  - `test_ws4_options_headroom`: `5/5 ok`
  - `test_ws5_liq_vwap_watchdog`: `2/2 ok`

*(Note: After `discover -s tests`, `git checkout -- logs/liquidity_vwap_state.json` restored the existing baseline test runner artifact created by `test_liq_vwap_acceptance`.)*

---

## 5. Windows-Specific Storage Concurrency Test Output (`25 / 25`)

Executed on native **Windows Python 3.12** (`C:\Users\HP\AppData\Local\Programs\Python\Python312\python.exe ../option-trailing-algo-p1/tests/test_shadow_observer_p1.py -v`, exercising real `os.name == "nt"` `O_EXCL`, `_is_process_alive()` Win32 `OpenProcess`/`GetExitCodeProcess`, `_remove_with_sharing_retry()`, and two concurrent writer subprocesses — full output in [task-311.log](file:///C:/Users/HP/.gemini/antigravity/brain/06b660c1-132b-4558-87ed-2cd820489b82/.system_generated/tasks/task-311.log)):

```text
test_01_valid_complete_snapshots_and_regimes (__main__.TestShadowObserverP1.test_01_valid_complete_snapshots_and_regimes) ... ok
test_02_high_and_low_volatility_classifications (__main__.TestShadowObserverP1.test_02_high_and_low_volatility_classifications) ... ok
test_03_missing_india_vix_still_classifies_gracefully (__main__.TestShadowObserverP1.test_03_missing_india_vix_still_classifies_gracefully) ... ok
test_04_missing_atm_iv_still_classifies_gracefully (__main__.TestShadowObserverP1.test_04_missing_atm_iv_still_classifies_gracefully) ... ok
test_05_stale_data_and_outside_window_rejected (__main__.TestShadowObserverP1.test_05_stale_data_and_outside_window_rejected) ... ok
test_06_missing_timestamps_rejected (__main__.TestShadowObserverP1.test_06_missing_timestamps_rejected) ... ok
test_07_invalid_or_incomplete_ohlcv_rejected (__main__.TestShadowObserverP1.test_07_invalid_or_incomplete_ohlcv_rejected) ... ok
test_08_different_trading_dates_and_expiry_contexts (__main__.TestShadowObserverP1.test_08_different_trading_dates_and_expiry_contexts) ... ok
test_09_market_holidays_and_weekends_excluded (__main__.TestShadowObserverP1.test_09_market_holidays_and_weekends_excluded) ... ok
test_10_duplicate_snapshots_and_restart_idempotency (__main__.TestShadowObserverP1.test_10_duplicate_snapshots_and_restart_idempotency) ... ok
test_11_partial_collection_failure_and_recovery (__main__.TestShadowObserverP1.test_11_partial_collection_failure_and_recovery) ... ok
test_12_insufficient_data_when_below_min_metrics (__main__.TestShadowObserverP1.test_12_insufficient_data_when_below_min_metrics) ... ok
test_13_static_fixture_provider_replay (__main__.TestShadowObserverP1.test_13_static_fixture_provider_replay) ... ok
test_14_isolation_and_zero_trading_dependency_guards (__main__.TestShadowObserverP1.test_14_isolation_and_zero_trading_dependency_guards) ... ok
test_15_stale_eod_timestamp_despite_acceptable_calendar_gap (__main__.TestShadowObserverP1.test_15_stale_eod_timestamp_despite_acceptable_calendar_gap) ... ok
test_16_invalid_ohlcv_bars_rejected_even_with_valid_snapshot_ohlc (__main__.TestShadowObserverP1.test_16_invalid_ohlcv_bars_rejected_even_with_valid_snapshot_ohlc) ... ok
test_17_duplicate_and_out_of_order_intraday_bars_rejected (__main__.TestShadowObserverP1.test_17_duplicate_and_out_of_order_intraday_bars_rejected) ... ok
test_18_out_of_window_bars_and_rv_vs_snapshot_window_distinction (__main__.TestShadowObserverP1.test_18_out_of_window_bars_and_rv_vs_snapshot_window_distinction) ... ok
test_19_bars_from_wrong_trading_date_rejected (__main__.TestShadowObserverP1.test_19_bars_from_wrong_trading_date_rejected) ... ok
test_20_correlated_metric_family_voting_and_confidence (__main__.TestShadowObserverP1.test_20_correlated_metric_family_voting_and_confidence) ... ok
test_21_storage_path_traversal_and_symlink_protection (__main__.TestShadowObserverP1.test_21_storage_path_traversal_and_symlink_protection) ... ok
test_22_interrupted_persistence_and_recovery_consistency (__main__.TestShadowObserverP1.test_22_interrupted_persistence_and_recovery_consistency) ... ok
test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness (__main__.TestShadowObserverP1.test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness) ... ok
test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery (__main__.TestShadowObserverP1.test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery) ... ok
test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent (__main__.TestShadowObserverP1.test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent) ... ok

----------------------------------------------------------------------
Ran 25 tests in 58.821s

OK
```

---

## 6. Evidence Default CLI Execution Enforces Freshness

1. **Controller & Validator Code Path:**
   - [controller.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/controller.py): `main()` calls `controller.run_morning_session(args.morning_date, args.eod_date)` without passing `reference_now_ist`. Inside `run_morning_session()` (line 196), `collect_eod()` (line 64), and `_get_or_load_eod()` (line 132), `ref_now = (reference_now_ist or datetime.datetime.now(IST)).astimezone(IST)` is evaluated once and forwarded to both snapshot collection (`collected_at_ist=ref_now`) and validation (`reference_now_ist=ref_now`).
   - [validator.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/validator.py): `validate_eod_snapshot()` (line 154, lines 209–216) and `validate_session_pair()` (line 286, line 314, lines 363–370) unconditionally compute `age_sec = (ref_now - src_ts).total_seconds()` / `(ref_now - m_ts).total_seconds()` and reject stale EOD (`> 345,600s`) or stale Morning (`> 300.0s`) snapshots as `STALE_DATA`.
2. **Test Verification (`test_23`):**
   - Part 1 spawns an unpatched subprocess `python -m shadow_observer.controller --fixture-dir ... --eod-date 2026-12-01 --morning-date 2026-12-02` against wall-clock time (`2026-12-07`) and verifies output `validation.status_code == "STALE_DATA"` and `classification.regime == "INSUFFICIENT DATA"`.
   - Part 2 simulates CLI `main()` at `2026-12-08T09:28:00+05:30` and verifies `collected_at_ist` equals the internally generated IST timestamp and fresh snapshots classify normally.
   - Part 3 invokes `ctrl.run_morning_session(...)` with omitted `reference_now_ist` and confirms both a stale EOD snapshot (`2026-12-03` > 4 days) and a stale morning snapshot (`09:21:00` -> `420s > 300s`) fail closed with `STALE_DATA` -> `INSUFFICIENT DATA`.

---

## 7. Confirmation That `dev` and Existing Engines Are Untouched

Verified in `/home/zahsay/trading-projects/option-trailing-algo`:
- Active branch: `dev`
- Exact commit: `badca1cd20084f8b7ed68b7061d1169017dd7892`
- Dirty `.gitignore` and runtime `logs/*` files remain untouched exactly as before P1 development started.
- Round 6B checksums (`SHA256SUMS.txt`) all return `OK`.
- No existing engine (`options_momentum`, `equity_intraday`, `liquidity_vwap`), `broker_adapter.py`, `config.py`, `morning_launch.py`, risk rules, or Python dependencies were altered.

---

## 8. Updated Documentation & Remaining Risks / Limitations

### Updated Documentation Files
- [SHADOW_OBSERVER_P1_SPEC.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_P1_SPEC.md)
- [SHADOW_OBSERVER_ARCHITECTURE.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_ARCHITECTURE.md)
- [SHADOW_OBSERVER_DATA_DICTIONARY.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md)
- [SHADOW_OBSERVER_TEST_REPORT.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_TEST_REPORT.md)

### Remaining Unresolved Risks & Explicit Limitations
1. **Cross-Correlation Across Evidence Families:** While `R1+R2` and `R4+R5` are consolidated to prevent algebraic double-counting, the 5 distinct evidence families remain empirically cross-correlated; `confidence` (`HIGH`/`MEDIUM`/`LOW`) is a heuristic coverage/agreement indicator, not a statistical probability.
2. **Provisional Thresholds & No Calibration Proof:** All `R1`–`R7` thresholds remain uncalibrated priors pending the 10-session screening experiment, which itself is an initial feasibility screen and does not establish predictive edge.
3. **Host-Local Lock Scope:** `_excl_lock_transaction()` detects owner process liveness via `socket.gethostname()` + OS PID on the local host; it is not designed for multi-host shared network filesystems where two hosts could contend simultaneously without knowing each other's PIDs.
4. **Live Market Adapter Not Authorized:** No live broker/OpenAlgo adapter exists or is enabled (`allow_live_api=False`); offline providers (`StaticFixtureProvider`, `MockDataProvider`) cover all current behavior.
5. **Windows Regression Dependency Split:** Full 121-test regression ran in WSL `venv`; on native Windows Python 3.12 only the 25 stdlib-only P1 tests ran because existing engine dependencies (`tzdata`, `openalgo`) live in the WSL Linux `venv`.
