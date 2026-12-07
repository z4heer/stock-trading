Analyzed storage.py:L170-400
Analyzed storage.py:L401-642
Ran search storage recovery and lock references · Exited with code 1
Analyzed storage.py:L85-175
Ran find storage recovery callers in P1
Analyzed test_shadow_observer_p1.py:L790-845
Analyzed __init__.py:L1-24
Analyzed test_shadow_observer_p1.py:L450-515
Analyzed config.py:L115-128
Edited config.py
Edited storage.py
Analyzed storage.py:L540-725
Edited storage.py
Analyzed test_shadow_observer_p1.py:L1140-1170
Edited test_shadow_observer_p1.py
Ran run new Windows storage recovery tests
Ran run all 27 P1 tests in WSL
Analyzed SHADOW_OBSERVER_ARCHITECTURE.md:L45-68
Edited SHADOW_OBSERVER_ARCHITECTURE.md
Ran run full Windows P1 test suite
Ran run full WSL regression suite

Running both the full 27-test Windows Python 3.12 P1 suite (`task-380`) and the full 123-test WSL Python 3.12.3 regression suite (`task-381`) against the final Run 6 Python code.

Listed 1 task
Analyzed output.txt:L200-260

The full 123-test WSL regression suite passed (`Ran 123 tests in 13.572s — OK`). Waiting for the native Windows Python 3.12 P1 suite (`task-380`, 27 tests) to complete.

Analyzed task-380.log:L1-18
Checked task Run full Windows P1 test suite
Timed 1m 30s

Waiting for the native Windows Python 3.12 P1 suite (`task-380`, tests 19–27) to finish running over the WSL UNC path.

Edited SHADOW_OBSERVER_TEST_REPORT.md
Ran commit Run 6 storage recovery fixes
Ran verify post-commit tests, hashes, and dev branch
Ran export Run 6 git diff patch
Analyzed run6_diff.patch:L1-600
Analyzed run6_diff.patch:L601-1120

# SwingPilot P1 Shadow Observer — Run 6 Storage Recovery Corrections & Final Evidence

Both targeted storage recovery corrections from Run 6 have been implemented, verified across **WSL Python 3.12.3 (`venv`)** and **native Windows Python 3.12**, documented, and committed on `feature/shadow-observer-p1` in the isolated worktree (`\\wsl.localhost\Ubuntu\home\zahsay\trading-projects\option-trailing-algo-p1`).

> [!IMPORTANT]
> - **Final Commit:** `1b70436ea0f0ae31ff98bb5ddf13f627b2c5d4e1` (Parent: `16b3791f5c73ec3d238476683ce559ab60151379`) on branch `feature/shadow-observer-p1`.
> - **Execution Timing vs Doc Commit:** Both the **123-test full WSL regression suite** (`13.572s`) and the **27-test native Windows Python 3.12 P1 suite** (`229.688s`) ran against the **exact final `.py` code** in [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/config.py), [storage.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/storage.py), and [test_shadow_observer_p1.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py). Only [SHADOW_OBSERVER_TEST_REPORT.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_TEST_REPORT.md) was updated with those measured timings before committing `1b70436`, after which the **27-test P1 suite** ran again in WSL `venv` on `1b70436` itself (`5.254s`).
> - **Scope Governance:** Zero live API calls (`allow_live_api=False`), zero engine launches, zero merges into `dev`, and zero changes to existing trading engines or dependencies.

---

## 1. Exact Commit Hash & Parent

Verified in `/home/zahsay/trading-projects/option-trailing-algo-p1`:

- **Branch:** `feature/shadow-observer-p1`
- **Commit (`HEAD`):** `1b70436ea0f0ae31ff98bb5ddf13f627b2c5d4e1`
- **Parent (`HEAD^`):** `16b3791f5c73ec3d238476683ce559ab60151379`
- **Commit Message:** `fix(storage): add complete bidirectional JSONL-state reconciliation and surface lock release failures`
- **Working Tree Status:** `## feature/shadow-observer-p1` (clean, zero untracked/modified files).

---

## 2. Exact Diff & Changed-File List (`16b3791..1b70436`)

**Changed Files (5 files, `866 insertions(+), 54 deletions(-)`):**
- [SHADOW_OBSERVER_ARCHITECTURE.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_ARCHITECTURE.md) (`+29/-3` lines in diff summary `32 +-`)
- [SHADOW_OBSERVER_TEST_REPORT.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_TEST_REPORT.md) (`16 +-`)
- [config.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/config.py) (`1 +`)
- [storage.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/storage.py) (`585 ++++++++++++++++++++++++++++++++---`)
- [test_shadow_observer_p1.py](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py) (`286 +`)

Saved verbatim in [run6_diff.patch](file:///C:/Users/HP/.gemini/antigravity/brain/06b660c1-132b-4558-87ed-2cd820489b82/scratch/run6_diff.patch):

```diff
diff --git a/docs/SHADOW_OBSERVER_ARCHITECTURE.md b/docs/SHADOW_OBSERVER_ARCHITECTURE.md
index 006d386..b090708 100644
--- a/docs/SHADOW_OBSERVER_ARCHITECTURE.md
+++ b/docs/SHADOW_OBSERVER_ARCHITECTURE.md
@@ -49,19 +49,45 @@ shadow_observer/
 | Provider exception on `SENSEX` or `NIFTY` | Caught per-instrument; logged to `shadow_observer_p1.log`; recorded in `partial_failures` + `INSUFFICIENT DATA` | **Zero** |
 | Missing `india_vix`, `atm_iv`, or spot `volume=0` | Recorded in `missing_optional_fields`; remaining metrics classify if `>= min_required_metrics` | **Zero** |
 | Stale data / missing timestamp / invalid OHLCV or bars | Fail-closed rejection by `validator.py` (including EOD freshness, EOD/morning windows, and duplicate/out-of-order/wrong-date bars); classified as `INSUFFICIENT DATA`; invalid morning snapshot not saved | **Zero** |
-| Duplicate snapshot / repeated run | Detected via `(instrument, trading_date)` + `content_hash()` in `observer_state.json` under `_locked_transaction()` (`fcntl.flock` on POSIX; PID/owner-verified `O_EXCL` lockfile with `.reclaim` dead-PID recovery on Windows); skipped idempotently | **Zero** |
-| Symlink / path traversal / interrupted crash | Symlinks rejected (`islink` + `realpath`), tokens validated (`[A-Za-z0-9_-]+`), `commonpath` containment enforced; corrupt `observer_state.json` quarantined and bidirectionally rebuilt against snapshots + JSONL via `reconcile_from_disk()`, orphan `.tmp` cleaned | **Zero** |
+| Duplicate snapshot / repeated run | Detected via `(instrument, trading_date)` + `content_hash()` in `observer_state.json` under `_locked_transaction()` (`fcntl.flock` on POSIX; PID/owner-verified `O_EXCL` lockfile with `.reclaim` dead-PID & `RELEASE_FAILED` recovery on Windows); skipped idempotently | **Zero** |
+| Windows lock release failure | Release verifies `lock_path` removal after `_remove_with_sharing_retry()`; any failure preserves `lock_release_diagnostic.json` + `.observer_state.lock.release_failed` (`status=RELEASE_FAILED`), logs `CRITICAL`, and raises `ShadowLockReleaseError`. Subsequent writers distinguish `RELEASE_FAILED` from active live-PID locks | **Zero** |
+| Symlink / path traversal / interrupted crash | Symlinks rejected (`islink` + `realpath`), tokens validated (`[A-Za-z0-9_-]+`), `commonpath` containment enforced; corrupt `observer_state.json` quarantined and reconciled bidirectionally via `reconcile_from_disk()` without silently discarding valid records | **Zero** |
 | Attempt to configure `data_root` under `logs/`, `engines/`, or `backups/` | Blocked immediately by `ShadowStorage._assert_safe_root()` (`ValueError`) | **Zero** |
 | Attempt to instantiate controller with `allow_live_api=True` | Blocked immediately by `ShadowObserverController.__init__()` (`RuntimeError`) | **Zero** |
 
 ---
 
-## 4. Storage & Logging Layout
+## 4. Storage Recovery & Lock Release Policy (`shadow_observer/storage.py`)
+
+### 4.1 Deterministic JSONL $\leftrightarrow$ State Reconciliation (`reconcile_from_disk`)
+Records are compared deterministically by normalized `(INSTRUMENT:YYYY-MM-DD)` key and canonical SHA-256 content hash:
+
+| Discrepancy Situation | Authoritative Source | Recovery & Preservation Action |
+|---|---|---|
+| State key present, missing from JSONL (`state_only`) | `observer_state.json` (committed first inside `_locked_transaction`) | Rebuild JSONL atomically including record (`recovered_to_jsonl`). |
+| JSONL key present, missing from State (`jsonl_only`) | `p1_classifications.jsonl` valid record | Recover record into `observer_state.json` + `eligible_sessions` (`recovered_to_state`) atomically. |
+| Same-key content conflict (`state_jsonl_mismatch`) | `observer_state.json` | Keep State record in State and rebuilt JSONL; preserve displaced valid JSONL record in `state/reconciliation_conflicts.jsonl` (`conflicting_records`). |
+| Internal JSONL duplicate differing content (`jsonl_internal_duplicate_conflict`) | State if present, else latest valid JSONL line | Collapse JSONL to canonical line on atomic rebuild; preserve prior displaced valid JSONL record in `state/reconciliation_conflicts.jsonl`. |
+| Identical duplicate JSONL lines | Canonical single record | Deduplicate atomically on rebuild (`deduplicated_jsonl_keys`). |
+| Corrupt/truncated JSONL syntax (`discarded_corrupt_jsonl`) | Valid records only | Strip invalid syntax during atomic JSONL rebuild; preserve raw corrupt lines in `state/p1_classifications.corrupt.<TS>.jsonl`. |
+
+Repeated `reconcile_from_disk()` calls are strictly idempotent (clean no-op when State and JSONL match, and `reconciliation_conflicts.jsonl` deduplicates by conflict signature).
+
+### 4.2 Windows `O_EXCL` Lock Release Verification & Recovery
+- **Active Live-PID Locks Never Broken:** Locks with `status="ACTIVE"` (or legacy locks without `status`) owned by a live local PID (`_is_process_alive(pid) is True`) are **never** deleted regardless of elapsed age.
+- **Release Verification & Loud Surfacing:** On exiting `_excl_lock_transaction()`, `ShadowStorage` removes `self.lock_path` via `_remove_with_sharing_retry()` and verifies the lockfile is no longer present for `my_token`. If removal returns `False` or the lockfile remains present, it best-effort marks `status="RELEASE_FAILED"`, atomically writes `.observer_state.lock.release_failed` and `state/lock_release_diagnostic.json`, logs `CRITICAL`, and raises `ShadowLockReleaseError`.
+- **Completed-vs-Active Disambiguation & Recovery:** Subsequent writers check `status` and `.observer_state.lock.release_failed`. A `RELEASE_FAILED` lock is never misreported as an `"active shadow storage lock"`: if the transient hold has cleared, the next writer reclaims it under the `.observer_state.lock.reclaim` exclusive guard and updates `lock_release_diagnostic.json` to `recovery_status="RECOVERED"`; if still unremovable, it raises `ShadowLockReleaseError`.
+
+---
+
+## 5. Storage & Logging Layout
 
 All P1 outputs reside strictly under `shadow_data/p1/` (or test temp dir):
 - `shadow_data/p1/snapshots/eod_<INSTRUMENT>_<YYYY-MM-DD>.json`
 - `shadow_data/p1/snapshots/morning_<INSTRUMENT>_<YYYY-MM-DD>.json`
 - `shadow_data/p1/state/observer_state.json`
+- `shadow_data/p1/state/reconciliation_conflicts.jsonl` (archived displaced valid conflicting records)
+- `shadow_data/p1/state/lock_release_diagnostic.json` (lock release failure & recovery diagnostics)
 - `shadow_data/p1/reports/p1_session_<YYYY-MM-DD>.json` and `.md`
 - `shadow_data/p1/reports/p1_experiment_summary.json` and `.md`
 - `shadow_data/p1/reports/p1_classifications.jsonl`
diff --git a/docs/SHADOW_OBSERVER_TEST_REPORT.md b/docs/SHADOW_OBSERVER_TEST_REPORT.md
index f7b7869..fe2dc26 100644
--- a/docs/SHADOW_OBSERVER_TEST_REPORT.md
+++ b/docs/SHADOW_OBSERVER_TEST_REPORT.md
@@ -9,11 +9,11 @@
 
 ## 1. P1 Offline Test Suite Results (`tests/test_shadow_observer_p1.py`)
 
-Executed across **both** environments after all Run 5 targeted corrections:
-- **WSL Python 3.12.3 (`venv/bin/python -m unittest tests/test_shadow_observer_p1.py -v`):** **`25 / 25` PASSED** (`OK`)
-- **Windows Python 3.12 (`python.exe .../tests/test_shadow_observer_p1.py -v`):** **`25 / 25` PASSED** in `58.821s` (`OK`)
+Executed across **both** environments after all Run 6 targeted storage recovery corrections:
+- **WSL Python 3.12.3 (`venv/bin/python -m unittest tests/test_shadow_observer_p1.py -v`):** **`27 / 27` PASSED** (`OK`)
+- **Windows Python 3.12 (`python.exe .../tests/test_shadow_observer_p1.py -v`):** **`27 / 27` PASSED** in `229.688s` (`OK`)
 
-### Covered Offline Scenarios (`25` Tests)
+### Covered Offline Scenarios (`27` Tests)
 
 | Test Case | Scenario Covered | Outcome |
 |---|---|---|
@@ -29,14 +29,16 @@ Executed across **both** environments after all Run 5 targeted corrections:
 | `test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness` | Verifies normal CLI `main()` & omitted `reference_now_ist` generate current IST timestamp once and reject stale EOD & stale morning snapshots | **PASS** |
 | `test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery` | Verifies `O_EXCL` lockfile never breaks a live PID lock held `>10s` (`25s`), safely reclaims dead-PID lock, and serializes 2 concurrent writer processes with 0 overlaps | **PASS** |
 | `test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent` | Verifies crash during snapshot `os.replace`, crash between state update and JSONL append, restart `reconcile_from_disk()`, and idempotency | **PASS** |
+| `test_26_complete_bidirectional_jsonl_state_reconciliation` | Verifies bidirectional JSONL↔State recovery, same-key conflict detection (`state_jsonl_mismatch` & `jsonl_internal_duplicate_conflict`), `reconciliation_conflicts.jsonl` archival, corrupt JSONL quarantine, atomic rebuild, and restart idempotency | **PASS** |
+| `test_27_windows_lock_release_retry_failure_and_subsequent_recovery` | Verifies Windows sharing-violation retry success, `ShadowLockReleaseError` + diagnostics on failed/silent unlink, `RELEASE_FAILED` vs active disambiguation, and subsequent live-PID writer recovery | **PASS** |
 
 ---
 
 ## 2. Full Existing Regression Suite (WSL Python 3.12.3 `venv`)
 
-- **Command:** `/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -v` (in `/home/zahsay/trading-projects/option-trailing-algo-p1`)
-- **Result:** **`121 / 121` tests PASSED** in `7.738s` (`OK`) — comprising all `96` existing baseline tests plus all `25` P1 Shadow Observer tests, with `0` skips and `0` modifications to existing tests or dependencies.
-- **Note on Windows Python 3.12:** Existing engine tests were not run on Windows Python 3.12 because project dependencies (`tzdata`, `openalgo`, etc.) reside in the WSL Linux `venv`. All `25` stdlib-only P1 tests (including native `os.name == 'nt'` `O_EXCL` lockfile & 2-process concurrency tests) ran and passed on Windows Python 3.12 as well as WSL `venv`.
+- **Command:** `/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -p 'test_*.py' -v` (in `/home/zahsay/trading-projects/option-trailing-algo-p1`)
+- **Result:** **`123 / 123` tests PASSED** in `13.572s` (`OK`) — comprising all `96` existing baseline tests plus all `27` P1 Shadow Observer tests, with `0` skips and `0` modifications to existing tests or dependencies.
+- **Note on Windows Python 3.12:** Existing engine tests were not run on Windows Python 3.12 because project dependencies (`tzdata`, `openalgo`, etc.) reside in the WSL Linux `venv`. All `27` stdlib-only P1 tests (including native `os.name == 'nt'` file-handle sharing contention, `RELEASE_FAILED` surfacing/recovery, and 2-process concurrency) ran and passed on Windows Python 3.12 as well as WSL `venv`.
 
 ---
 
diff --git a/shadow_observer/config.py b/shadow_observer/config.py
index 505cfd8..6de9a67 100644
--- a/shadow_observer/config.py
+++ b/shadow_observer/config.py
@@ -124,5 +124,6 @@ class ShadowObserverConfig:
     # Storage lock & live collection safety guard (allow_live_api remains False during Phase 1)
     force_excl_lock: bool = False
     lock_acquire_timeout_sec: float = 30.0
+    lock_release_timeout_sec: float = 1.5
     allow_live_api: bool = False
     thresholds: ThresholdCalibrationConfig = field(default_factory=ThresholdCalibrationConfig)
diff --git a/shadow_observer/storage.py b/shadow_observer/storage.py
index afb078e..57df4f3 100644
--- a/shadow_observer/storage.py
+++ b/shadow_observer/storage.py
@@ -26,6 +26,10 @@ except ImportError:  # pragma: no cover - Windows fallback
 _SAFE_TOKEN_RE = re.compile(r"^[A-Za-z0-9_-]+$")
 
 
+class ShadowLockReleaseError(RuntimeError):
+    """Raised when an exclusive lockfile fails release verification and cannot be removed."""
+
+
 def _validate_safe_token(value: str, label: str) -> str:
     s = str(value or "").strip()
     if not s or not _SAFE_TOKEN_RE.fullmatch(s):
@@ -133,7 +137,11 @@ class ShadowStorage:
         self.state_dir = os.path.join(self.root, "state")
         self.state_path = os.path.join(self.state_dir, "observer_state.json")
         self.lock_path = os.path.join(self.state_dir, ".observer_state.lock")
+        self.release_failed_path = f"{self.lock_path}.release_failed"
+        self.lock_diagnostic_path = os.path.join(self.state_dir, "lock_release_diagnostic.json")
         self.history_jsonl_path = os.path.join(self.reports_dir, "p1_classifications.jsonl")
+        self.conflicts_jsonl_path = os.path.join(self.state_dir, "reconciliation_conflicts.jsonl")
+        self.last_reconciliation_report: Optional[Dict[str, Any]] = None
         for d in (self.root, self.snapshots_dir, self.reports_dir, self.logs_dir, self.state_dir):
             if os.path.islink(d):
                 raise ValueError(f"Symlink rejected for shadow storage directory: {d!r}")
@@ -169,6 +177,17 @@ class ShadowStorage:
             raise ValueError(f"Invalid target path equal to root directory: {target_path!r}")
         return abs_target
 
+    @staticmethod
+    def _record_content_hash(rec: Dict[str, Any]) -> str:
+        normalized = dict(rec)
+        if normalized.get("instrument") is not None:
+            normalized["instrument"] = str(normalized["instrument"]).strip().upper()
+        if normalized.get("trading_date") is not None:
+            normalized["trading_date"] = str(normalized["trading_date"]).strip()
+        return hashlib.sha256(
+            json.dumps(normalized, sort_keys=True, ensure_ascii=False, default=str).encode("utf-8")
+        ).hexdigest()
+
     @staticmethod
     def _read_lock_metadata(path: str) -> Optional[Dict[str, Any]]:
         try:
@@ -196,6 +215,77 @@ class ShadowStorage:
             except OSError:
                 return False
 
+    def _is_token_release_failed(
+        self,
+        owner_token: str,
+        lock_info: Optional[Dict[str, Any]],
+    ) -> bool:
+        if not owner_token:
+            return False
+        if isinstance(lock_info, dict) and lock_info.get("status") == "RELEASE_FAILED":
+            return True
+        rel_info = self._read_lock_metadata(self.release_failed_path)
+        return (
+            isinstance(rel_info, dict)
+            and rel_info.get("lock_token") == owner_token
+            and rel_info.get("status") == "RELEASE_FAILED"
+        )
+
+    def _record_and_raise_lock_release_failure(
+        self,
+        *,
+        lock_token: str,
+        local_host: str,
+        reason: str,
+        cause: Optional[BaseException] = None,
+    ) -> None:
+        """Persists critical diagnostics and raises ShadowLockReleaseError loudly."""
+        now_ist = datetime.datetime.now(IST).isoformat()
+        diag = {
+            "status": "RELEASE_FAILED",
+            "recovery_status": "PENDING_RECOVERY",
+            "pid": os.getpid(),
+            "tid": threading.get_ident(),
+            "host": local_host,
+            "lock_token": lock_token,
+            "lock_path": self.lock_path,
+            "release_failed_marker_path": self.release_failed_path,
+            "diagnostic_path": self.lock_diagnostic_path,
+            "failed_at_ist": now_ist,
+            "reason": reason,
+            "body_exception": repr(cause) if cause is not None else None,
+        }
+        # Best-effort in-place status update on the lockfile itself; if still locked,
+        # the sibling atomic .release_failed marker reliably disambiguates it.
+        cur = self._read_lock_metadata(self.lock_path)
+        if isinstance(cur, dict) and cur.get("lock_token") == lock_token:
+            cur_updated = dict(cur)
+            cur_updated["status"] = "RELEASE_FAILED"
+            cur_updated["failed_at_ist"] = now_ist
+            cur_updated["release_failure_reason"] = reason
+            try:
+                with open(self.lock_path, "w", encoding="utf-8") as lf:
+                    json.dump(cur_updated, lf)
+                    lf.flush()
+                    os.fsync(lf.fileno())
+            except OSError:
+                pass
+
+        for target in (self.release_failed_path, self.lock_diagnostic_path):
+            try:
+                self._atomic_write_json(target, diag)
+            except OSError:
+                pass
+
+        msg = (
+            f"CRITICAL lock release failure for shadow storage lock (PID {os.getpid()} on {local_host}, "
+            f"token={lock_token}): {reason}. Diagnostics preserved at {self.lock_diagnostic_path}."
+        )
+        logging.getLogger("shadow_observer.p1").critical(msg)
+        if cause is not None:
+            raise ShadowLockReleaseError(msg) from cause
+        raise ShadowLockReleaseError(msg)
+
     def _try_reclaim_dead_lock(self, expected_token: str, expected_pid: int) -> bool:
         """Safely removes a confirmed-stale lockfile using an exclusive reclaim guard."""
         reclaim_path = f"{self.lock_path}.reclaim"
@@ -233,6 +323,67 @@ class ShadowStorage:
             if r_cur and r_cur.get("token") == reclaim_token:
                 self._remove_with_sharing_retry(reclaim_path, timeout_sec=0.5)
 
+    def _try_reclaim_release_failed_lock(self, expected_token: str) -> bool:
+        """Safely reclaims a lockfile from a completed transaction marked RELEASE_FAILED."""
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
+            r_meta = self._read_lock_metadata(reclaim_path)
+            if r_meta and _is_process_alive(int(r_meta.get("pid", 0) or 0)) is False:
+                self._remove_with_sharing_retry(reclaim_path, timeout_sec=0.2)
+            return False
+
+        try:
+            cur_meta = self._read_lock_metadata(self.lock_path)
+            if cur_meta is None or cur_meta.get("lock_token") != expected_token:
+                return False
+            if not self._is_token_release_failed(expected_token, cur_meta):
+                return False
+            removed = self._remove_with_sharing_retry(self.lock_path, timeout_sec=0.5)
+            if not removed or os.path.exists(self.lock_path):
+                after = self._read_lock_metadata(self.lock_path)
+                if after is not None and after.get("lock_token") == expected_token:
+                    return False
+                if os.path.exists(self.lock_path) and not removed:
+                    return False
+
+            rel_meta = self._read_lock_metadata(self.release_failed_path)
+            if isinstance(rel_meta, dict) and rel_meta.get("lock_token") == expected_token:
+                self._remove_with_sharing_retry(self.release_failed_path, timeout_sec=0.2)
+
+            diag = self._read_lock_metadata(self.lock_diagnostic_path)
+            if isinstance(diag, dict) and diag.get("lock_token") == expected_token:
+                diag_updated = dict(diag)
+                diag_updated["recovery_status"] = "RECOVERED"
+                diag_updated["recovered_at_ist"] = datetime.datetime.now(IST).isoformat()
+                diag_updated["recovered_by_pid"] = os.getpid()
+                try:
+                    self._atomic_write_json(self.lock_diagnostic_path, diag_updated)
+                except OSError:
+                    pass
+            logging.getLogger("shadow_observer.p1").warning(
+                "Recovered RELEASE_FAILED shadow storage lock (token=%s) via PID %d.",
+                expected_token,
+                os.getpid(),
+            )
+            return True
+        except OSError:
+            return False
+        finally:
+            r_cur = self._read_lock_metadata(reclaim_path)
+            if r_cur and r_cur.get("token") == reclaim_token:
+                self._remove_with_sharing_retry(reclaim_path, timeout_sec=0.5)
+
     @contextlib.contextmanager
     def _excl_lock_transaction(self, acquire_timeout_sec: Optional[float] = None) -> Iterator[None]:
         """Owner-aware O_EXCL lockfile protocol; never breaks active locks by elapsed age."""
@@ -247,6 +398,7 @@ class ShadowStorage:
         acquired = False
         last_meta_check = 0.0
         last_info: Optional[Dict[str, Any]] = None
+        last_release_failed = False
 
         while not acquired:
             try:
@@ -257,6 +409,7 @@ class ShadowStorage:
                         "tid": threading.get_ident(),
                         "host": local_host,
                         "lock_token": my_token,
+                        "status": "ACTIVE",
                         "acquired_at_epoch": time.time(),
                     }
                     os.write(fd, json.dumps(payload).encode("utf-8"))
@@ -271,12 +424,19 @@ class ShadowStorage:
                     info = self._read_lock_metadata(self.lock_path)
                     if info is not None:
                         last_info = info
-                        if info.get("host") == local_host:
-                            owner_pid = int(info.get("pid", 0) or 0)
-                            owner_token = str(info.get("lock_token") or "")
+                        owner_token = str(info.get("lock_token") or "")
+                        owner_pid = int(info.get("pid", 0) or 0)
+                        last_release_failed = self._is_token_release_failed(owner_token, info)
+                        if last_release_failed:
+                            if self._try_reclaim_release_failed_lock(owner_token):
+                                last_info = None
+                                last_release_failed = False
+                                continue
+                        elif info.get("host") == local_host:
                             if _is_process_alive(owner_pid) is False and owner_token:
                                 if self._try_reclaim_dead_lock(owner_token, owner_pid):
                                     last_info = None
+                                    last_release_failed = False
                                     continue
                 if now_mono >= deadline:
                     owner_desc = (
@@ -284,6 +444,12 @@ class ShadowStorage:
                         if isinstance(last_info, dict)
                         else "unreadable/initializing owner"
                     )
+                    if last_release_failed:
+                        raise ShadowLockReleaseError(
+                            f"Cannot acquire shadow storage lock after {timeout_s:.2f}s: previous completed "
+                            f"transaction ({owner_desc}, status=RELEASE_FAILED) left an unreleased lockfile "
+                            f"that could not be removed; diagnostics at {self.lock_diagnostic_path}"
+                        )
                     raise TimeoutError(
                         f"Timed out after {timeout_s:.2f}s waiting for active shadow storage lock ({owner_desc})"
                     )
@@ -296,12 +462,39 @@ class ShadowStorage:
                     )
                 time.sleep(0.01)
 
+        body_exc: Optional[BaseException] = None
         try:
             yield
+        except BaseException as exc:
+            body_exc = exc
+            raise
         finally:
             cur = self._read_lock_metadata(self.lock_path)
-            if cur is not None and cur.get("lock_token") == my_token:
-                self._remove_with_sharing_retry(self.lock_path, timeout_sec=1.5)
+            exists_now = os.path.exists(self.lock_path)
+            owns_or_unreadable = (
+                (isinstance(cur, dict) and cur.get("lock_token") == my_token)
+                or (cur is None and exists_now)
+            )
+            if owns_or_unreadable:
+                rel_timeout = float(getattr(self.cfg, "lock_release_timeout_sec", 1.5))
+                removed = self._remove_with_sharing_retry(self.lock_path, timeout_sec=rel_timeout)
+                still_present_for_me = False
+                if os.path.exists(self.lock_path):
+                    after_meta = self._read_lock_metadata(self.lock_path)
+                    if after_meta is None or after_meta.get("lock_token") == my_token:
+                        still_present_for_me = True
+                if not removed or still_present_for_me:
+                    reason = (
+                        f"_remove_with_sharing_retry failed after {rel_timeout:.2f}s"
+                        if not removed
+                        else f"Lockfile verification failed: {self.lock_path} still present after release"
+                    )
+                    self._record_and_raise_lock_release_failure(
+                        lock_token=my_token,
+                        local_host=local_host,
+                        reason=reason,
+                        cause=body_exc,
+                    )
 
     @contextlib.contextmanager
     def _locked_transaction(self, acquire_timeout_sec: Optional[float] = None) -> Iterator[None]:
@@ -366,35 +559,151 @@ class ShadowStorage:
             "partial_failures": [],
         }
 
-    def _read_valid_jsonl_records_unlocked(self) -> Tuple[Dict[str, Dict[str, Any]], bool]:
-        """Reads valid classification records from JSONL; reports if any corrupt/partial lines existed."""
+    def _inspect_jsonl_unlocked(self) -> Dict[str, Any]:
+        """Inspects p1_classifications.jsonl for valid keyed records, duplicates, internal conflicts, and corrupt lines."""
         records: Dict[str, Dict[str, Any]] = {}
-        had_corrupt = False
+        discarded_corrupt: List[Dict[str, Any]] = []
+        internal_conflicts: List[Dict[str, Any]] = []
+        deduplicated_keys: List[str] = []
+
         if not os.path.isfile(self.history_jsonl_path) or os.path.islink(self.history_jsonl_path):
-            return records, False
+            return {
+                "records_by_key": records,
+                "discarded_corrupt": discarded_corrupt,
+                "internal_conflicts": internal_conflicts,
+                "deduplicated_keys": deduplicated_keys,
+            }
+
         try:
             with open(self.history_jsonl_path, "r", encoding="utf-8") as f:
-                for raw_line in f:
+                for line_no, raw_line in enumerate(f, start=1):
                     line = raw_line.strip()
                     if not line:
                         continue
                     try:
                         rec = json.loads(line)
-                    except Exception:
-                        had_corrupt = True
+                    except Exception as exc:
+                        discarded_corrupt.append(
+                            {
+                                "line_number": line_no,
+                                "reason": f"json_decode_error: {exc}",
+                                "raw_preview": line[:200],
+                                "raw_line": line,
+                            }
+                        )
                         continue
                     if not isinstance(rec, dict):
-                        had_corrupt = True
+                        discarded_corrupt.append(
+                            {
+                                "line_number": line_no,
+                                "reason": "non_dict_json_record",
+                                "raw_preview": line[:200],
+                                "raw_line": line,
+                            }
+                        )
                         continue
-                    inst = str(rec.get("instrument", "")).upper()
-                    t_date = str(rec.get("trading_date", ""))
+                    inst = str(rec.get("instrument", "")).strip().upper()
+                    t_date = str(rec.get("trading_date", "")).strip()
                     if not inst or not t_date:
-                        had_corrupt = True
+                        discarded_corrupt.append(
+                            {
+                                "line_number": line_no,
+                                "reason": "missing_instrument_or_trading_date",
+                                "raw_preview": line[:200],
+                                "raw_line": line,
+                            }
+                        )
                         continue
-                    records[f"{inst}:{t_date}"] = rec
-        except Exception:
-            had_corrupt = True
-        return records, had_corrupt
+                    key = f"{inst}:{t_date}"
+                    if key in records:
+                        prev_rec = records[key]
+                        prev_hash = self._record_content_hash(prev_rec)
+                        cur_hash = self._record_content_hash(rec)
+                        if prev_hash == cur_hash:
+                            if key not in deduplicated_keys:
+                                deduplicated_keys.append(key)
+                        else:
+                            internal_conflicts.append(
+                                {
+                                    "key": key,
+                                    "instrument": inst,
+                                    "trading_date": t_date,
+                                    "conflict_type": "jsonl_internal_duplicate_conflict",
+                                    "displaced_hash": prev_hash,
+                                    "replacement_hash": cur_hash,
+                                    "displaced_record": prev_rec,
+                                }
+                            )
+                    records[key] = rec
+        except Exception as exc:
+            discarded_corrupt.append(
+                {
+                    "line_number": 0,
+                    "reason": f"jsonl_read_error: {exc}",
+                    "raw_preview": "",
+                    "raw_line": "",
+                }
+            )
+
+        return {
+            "records_by_key": records,
+            "discarded_corrupt": discarded_corrupt,
+            "internal_conflicts": internal_conflicts,
+            "deduplicated_keys": deduplicated_keys,
+        }
+
+    def _read_valid_jsonl_records_unlocked(self) -> Tuple[Dict[str, Dict[str, Any]], bool]:
+        """Reads valid classification records from JSONL; reports if any corrupt/partial lines existed."""
+        info = self._inspect_jsonl_unlocked()
+        return info["records_by_key"], bool(info["discarded_corrupt"])
+
+    def _archive_conflict_records_unlocked(self, entries: List[Dict[str, Any]]) -> None:
+        """Persists displaced valid records to reconciliation_conflicts.jsonl idempotently."""
+        if not entries:
+            return
+        self._assert_contained_target(self.conflicts_jsonl_path)
+        existing_sig = set()
+        if os.path.isfile(self.conflicts_jsonl_path) and not os.path.islink(self.conflicts_jsonl_path):
+            try:
+                with open(self.conflicts_jsonl_path, "r", encoding="utf-8") as cf:
+                    for ln in cf:
+                        s = ln.strip()
+                        if not s:
+                            continue
+                        try:
+                            item = json.loads(s)
+                            if isinstance(item, dict):
+                                existing_sig.add(
+                                    (
+                                        item.get("key"),
+                                        item.get("conflict_type"),
+                                        item.get("authoritative_hash"),
+                                        item.get("displaced_hash"),
+                                    )
+                                )
+                        except Exception:
+                            continue
+            except OSError:
+                pass
+
+        to_append: List[Dict[str, Any]] = []
+        for entry in entries:
+            sig = (
+                entry.get("key"),
+                entry.get("conflict_type"),
+                entry.get("authoritative_hash"),
+                entry.get("displaced_hash"),
+            )
+            if sig not in existing_sig:
+                existing_sig.add(sig)
+                to_append.append(entry)
+
+        if to_append:
+            with open(self.conflicts_jsonl_path, "a", encoding="utf-8") as cf:
+                for entry in to_append:
+                    cf.write(json.dumps(entry, ensure_ascii=False) + "\n")
+                cf.flush()
+                os.fsync(cf.fileno())
 
     def _rebuild_state_from_disk(self) -> Dict[str, Any]:
         """Rebuilds index state from persisted snapshot files and valid JSONL records."""
@@ -411,8 +720,8 @@ class ShadowStorage:
                         data = json.load(f)
                     if not isinstance(data, dict):
                         continue
-                    inst = str(data.get("instrument", "")).upper()
-                    t_date = str(data.get("trading_date", ""))
+                    inst = str(data.get("instrument", "")).strip().upper()
+                    t_date = str(data.get("trading_date", "")).strip()
                     if not inst or not t_date:
                         continue
                     payload_for_hash = dict(data)
@@ -437,7 +746,7 @@ class ShadowStorage:
         jsonl_recs, _ = self._read_valid_jsonl_records_unlocked()
         for key, rec in jsonl_recs.items():
             rebuilt["session_classifications"][key] = rec
-            t_date = str(rec.get("trading_date", ""))
+            t_date = str(rec.get("trading_date", "")).strip()
             if rec.get("regime") and rec.get("regime") != "INSUFFICIENT DATA":
                 if t_date and t_date not in rebuilt["eligible_sessions"]:
                     rebuilt["eligible_sessions"].append(t_date)
@@ -477,37 +786,225 @@ class ShadowStorage:
         with self._locked_transaction():
             self._atomic_write_json(self.state_path, state)
 
+    def get_last_reconciliation_report(self) -> Optional[Dict[str, Any]]:
+        return self.last_reconciliation_report
+
     def reconcile_from_disk(self) -> Dict[str, Any]:
-        """Bidirectionally reconciles state index, snapshots, and JSONL after interrupted runs."""
+        """Deterministically reconciles state index, snapshots, and JSONL with conflict preservation."""
         with self._locked_transaction():
             self._cleanup_orphaned_temps()
+            pre_state_valid = False
+            if os.path.isfile(self.state_path) and not os.path.islink(self.state_path):
+                try:
+                    with open(self.state_path, "r", encoding="utf-8") as sf:
+                        parsed = json.load(sf)
+                    pre_state_valid = isinstance(parsed, dict)
+                except Exception:
+                    pre_state_valid = False
+
             cur = self._load_or_recover_state_unlocked()
             disk = self._rebuild_state_from_disk()
-            for section in ("eod_snapshots", "morning_snapshots", "session_classifications"):
-                for k, v in disk[section].items():
-                    cur[section].setdefault(k, v)
-            for dt in disk["eligible_sessions"]:
-                if dt not in cur["eligible_sessions"]:
-                    cur["eligible_sessions"].append(dt)
-            cur["eligible_sessions"].sort()
-            self._atomic_write_json(self.state_path, cur)
-
-            # Repair JSONL if it had partial/corrupt trailing lines or missed a state classification
-            jsonl_recs, had_corrupt = self._read_valid_jsonl_records_unlocked()
-            state_cls = cur.get("session_classifications", {})
-            missing_in_jsonl = [k for k in state_cls if k not in jsonl_recs]
-            if had_corrupt or missing_in_jsonl:
-                merged_jsonl = dict(jsonl_recs)
-                for k in missing_in_jsonl:
-                    merged_jsonl[k] = state_cls[k]
+
+            recovered_snapshots: List[str] = []
+            state_changed = False
+            if not pre_state_valid:
+                recovered_snapshots.extend(f"eod:{k}" for k in sorted(cur["eod_snapshots"]))
+                recovered_snapshots.extend(f"morning:{k}" for k in sorted(cur["morning_snapshots"]))
+                if any(cur.values()):
+                    state_changed = True
+            else:
+                for section, prefix in (("eod_snapshots", "eod"), ("morning_snapshots", "morning")):
+                    for k, v in disk[section].items():
+                        if k not in cur[section]:
+                            cur[section][k] = v
+                            recovered_snapshots.append(f"{prefix}:{k}")
+                            state_changed = True
+
+            # Normalize state classification keys by canonical (INSTRUMENT:YYYY-MM-DD)
+            normalized_state_cls: Dict[str, Dict[str, Any]] = {}
+            for raw_k, rec in cur.get("session_classifications", {}).items():
+                if not isinstance(rec, dict):
+                    continue
+                inst = str(rec.get("instrument", "")).strip().upper()
+                t_date = str(rec.get("trading_date", "")).strip()
+                norm_k = f"{inst}:{t_date}" if (inst and t_date) else str(raw_k)
+                if norm_k != raw_k:
+                    state_changed = True
+                normalized_state_cls[norm_k] = rec
+            cur["session_classifications"] = normalized_state_cls
+
+            jsonl_info = self._inspect_jsonl_unlocked()
+            jsonl_recs: Dict[str, Dict[str, Any]] = jsonl_info["records_by_key"]
+            discarded_corrupt: List[Dict[str, Any]] = jsonl_info["discarded_corrupt"]
+            internal_conflicts: List[Dict[str, Any]] = jsonl_info["internal_conflicts"]
+            dedup_keys: List[str] = jsonl_info["deduplicated_keys"]
+
+            recovered_to_jsonl: List[str] = []
+            recovered_to_state: List[str] = []
+            conflicting_records: List[Dict[str, Any]] = []
+            archive_entries: List[Dict[str, Any]] = []
+            now_ist = datetime.datetime.now(IST).isoformat()
+            logger = logging.getLogger("shadow_observer.p1")
+
+            if not pre_state_valid:
+                # observer_state.json was missing or corrupt; classifications came from JSONL
+                recovered_to_state = sorted(normalized_state_cls.keys())
+
+            all_keys = sorted(set(normalized_state_cls.keys()) | set(jsonl_recs.keys()))
+            final_cls: Dict[str, Dict[str, Any]] = {}
+
+            for k in all_keys:
+                in_state = k in normalized_state_cls
+                in_jsonl = k in jsonl_recs
+                if in_state and not in_jsonl:
+                    final_cls[k] = normalized_state_cls[k]
+                    recovered_to_jsonl.append(k)
+                elif in_jsonl and not in_state:
+                    j_rec = jsonl_recs[k]
+                    final_cls[k] = j_rec
+                    normalized_state_cls[k] = j_rec
+                    recovered_to_state.append(k)
+                    state_changed = True
+                else:
+                    s_rec = normalized_state_cls[k]
+                    j_rec = jsonl_recs[k]
+                    s_hash = self._record_content_hash(s_rec)
+                    j_hash = self._record_content_hash(j_rec)
+                    if s_hash == j_hash:
+                        final_cls[k] = s_rec
+                    else:
+                        # Authoritative policy: observer_state.json wins; valid JSONL record preserved in archive.
+                        final_cls[k] = s_rec
+                        inst = str(s_rec.get("instrument", k.split(":", 1)[0])).strip().upper()
+                        t_date = str(s_rec.get("trading_date", k.split(":", 1)[1] if ":" in k else "")).strip()
+                        c_summary = {
+                            "key": k,
+                            "instrument": inst,
+                            "trading_date": t_date,
+                            "conflict_type": "state_jsonl_mismatch",
+                            "authoritative_source": "state",
+                            "authoritative_hash": s_hash,
+                            "displaced_hash": j_hash,
+                            "conflict_archive_path": self.conflicts_jsonl_path,
+                        }
+                        conflicting_records.append(c_summary)
+                        archive_entries.append(
+                            {
+                                **c_summary,
+                                "archived_at_ist": now_ist,
+                                "displaced_record": j_rec,
+                            }
+                        )
+                        logger.warning(
+                            "Reconciliation conflict for %s (state=%s vs jsonl=%s): preserved state as authoritative and archived displaced JSONL record.",
+                            k,
+                            s_hash[:12],
+                            j_hash[:12],
+                        )
+
+            for iconf in internal_conflicts:
+                k = iconf["key"]
+                auth_rec = final_cls.get(k)
+                auth_hash = self._record_content_hash(auth_rec) if auth_rec is not None else iconf["replacement_hash"]
+                if iconf["displaced_hash"] != auth_hash:
+                    c_summary = {
+                        "key": k,
+                        "instrument": iconf["instrument"],
+                        "trading_date": iconf["trading_date"],
+                        "conflict_type": iconf["conflict_type"],
+                        "authoritative_source": "state" if k in normalized_state_cls else "latest_valid_jsonl",
+                        "authoritative_hash": auth_hash,
+                        "displaced_hash": iconf["displaced_hash"],
+                        "conflict_archive_path": self.conflicts_jsonl_path,
+                    }
+                    conflicting_records.append(c_summary)
+                    archive_entries.append(
+                        {
+                            **c_summary,
+                            "archived_at_ist": now_ist,
+                            "displaced_record": iconf["displaced_record"],
+                        }
+                    )
+                    logger.warning(
+                        "Reconciliation internal JSONL conflict for %s: archived earlier displaced valid JSONL record (%s).",
+                        k,
+                        iconf["displaced_hash"][:12],
+                    )
+
+            # Ensure eligible_sessions stays consistent with all reconciled classifications
+            expected_eligible = set(cur.get("eligible_sessions", []))
+            for rec in final_cls.values():
+                t_date = str(rec.get("trading_date", "")).strip()
+                if rec.get("regime") and rec.get("regime") != "INSUFFICIENT DATA" and t_date:
+                    if t_date not in expected_eligible:
+                        expected_eligible.add(t_date)
+                        state_changed = True
+            sorted_eligible = sorted(expected_eligible)
+            if sorted_eligible != cur.get("eligible_sessions", []):
+                cur["eligible_sessions"] = sorted_eligible
+                state_changed = True
+
+            if archive_entries:
+                self._archive_conflict_records_unlocked(archive_entries)
+
+            corrupt_backup_path: Optional[str] = None
+            raw_corrupt_lines = [c["raw_line"] for c in discarded_corrupt if c.get("raw_line")]
+            if raw_corrupt_lines:
+                ts_tag = datetime.datetime.now(IST).strftime("%Y%m%dT%H%M%S")
+                corrupt_backup_path = os.path.join(self.state_dir, f"p1_classifications.corrupt.{ts_tag}.jsonl")
+                self._atomic_write_text(corrupt_backup_path, "\n".join(raw_corrupt_lines) + "\n")
+                logger.warning(
+                    "Reconciliation quarantined %d corrupt JSONL line(s) to %s.",
+                    len(raw_corrupt_lines),
+                    corrupt_backup_path,
+                )
+
+            if state_changed:
+                self._atomic_write_json(self.state_path, cur)
+
+            jsonl_needs_rebuild = bool(
+                discarded_corrupt
+                or recovered_to_jsonl
+                or conflicting_records
+                or dedup_keys
+            )
+            if jsonl_needs_rebuild:
                 lines = [
-                    json.dumps(merged_jsonl[k], ensure_ascii=False)
-                    for k in sorted(merged_jsonl)
+                    json.dumps(final_cls[k], ensure_ascii=False)
+                    for k in sorted(final_cls)
                 ]
                 content = ("\n".join(lines) + "\n") if lines else ""
                 self._atomic_write_text(self.history_jsonl_path, content)
 
-            return cur
+            report = {
+                "authoritative_policy": {
+                    "state_only": "state_authoritative_rebuild_jsonl",
+                    "jsonl_only": "jsonl_authoritative_recover_to_state",
+                    "same_key_conflict": "state_authoritative_archive_conflicting_jsonl",
+                    "jsonl_internal_duplicate_conflict": "latest_valid_jsonl_authoritative_archive_prior",
+                    "corrupt_jsonl_line": "discard_invalid_syntax_and_backup_raw",
+                },
+                "quarantined_corrupt_state": not pre_state_valid and any(
+                    fn.startswith("observer_state.corrupt.") for fn in os.listdir(self.state_dir)
+                ),
+                "corrupt_jsonl_backup_path": corrupt_backup_path,
+                "recovered_snapshots": sorted(recovered_snapshots),
+                "recovered_to_jsonl": sorted(recovered_to_jsonl),
+                "recovered_to_state": sorted(recovered_to_state),
+                "discarded_corrupt_jsonl": [
+                    {k2: v2 for k2, v2 in item.items() if k2 != "raw_line"}
+                    for item in discarded_corrupt
+                ],
+                "conflicting_records": conflicting_records,
+                "deduplicated_jsonl_keys": sorted(dedup_keys),
+                "rebuilt_state": bool(state_changed or not pre_state_valid),
+                "rebuilt_jsonl": jsonl_needs_rebuild,
+                "reconciled_at_ist": now_ist,
+            }
+            self.last_reconciliation_report = report
+            result = dict(cur)
+            result["last_reconciliation_report"] = report
+            return result
 
     def record_partial_failure(
         self,
diff --git a/tests/test_shadow_observer_p1.py b/tests/test_shadow_observer_p1.py
index e7f9d99..59534b0 100644
--- a/tests/test_shadow_observer_p1.py
+++ b/tests/test_shadow_observer_p1.py
@@ -1165,6 +1165,292 @@ class TestShadowObserverP1(unittest.TestCase):
             rows_after = [json.loads(ln) for ln in f if ln.strip()]
         self.assertEqual(len(rows_after), 1)
 
+    def test_26_complete_bidirectional_jsonl_state_reconciliation(self) -> None:
+        from shadow_observer.storage import ShadowStorage
+
+        storage = ShadowStorage(self.cfg)
+
+        # 1. Seed 4 distinct discrepancy scenarios between observer_state.json and p1_classifications.jsonl:
+        #    (a) NIFTY:2026-12-02 -> identical in both, with duplicate identical line in JSONL
+        #    (b) NIFTY:2026-12-03 -> present ONLY in State (missing in JSONL)
+        #    (c) SENSEX:2026-12-04 -> present ONLY in JSONL (missing in State, eligible_sessions missing date)
+        #    (d) NIFTY:2026-12-05 -> SAME KEY CONTENT CONFLICT (State=NORMAL/HIGH conf vs JSONL=HIGH/LOW conf)
+        #    (e) SENSEX:2026-12-06 -> internal JSONL conflict (two differing valid JSONL lines, missing from State)
+        #    (f) corrupt truncated JSONL line + missing-key JSONL dict
+        rec_identical = ClassificationResult(
+            instrument="NIFTY",
+            trading_date="2026-12-02",
+            prev_eod_date="2026-12-01",
+            regime=REGIME_NORMAL_VOL,
+            confidence="MEDIUM",
+        ).to_dict()
+        rec_state_only = ClassificationResult(
+            instrument="NIFTY",
+            trading_date="2026-12-03",
+            prev_eod_date="2026-12-02",
+            regime=REGIME_LOW_VOL,
+            confidence="HIGH",
+        ).to_dict()
+        rec_jsonl_only = ClassificationResult(
+            instrument="SENSEX",
+            trading_date="2026-12-04",
+            prev_eod_date="2026-12-03",
+            regime=REGIME_HIGH_VOL,
+            confidence="HIGH",
+        ).to_dict()
+        rec_conflict_state = ClassificationResult(
+            instrument="NIFTY",
+            trading_date="2026-12-05",
+            prev_eod_date="2026-12-04",
+            regime=REGIME_NORMAL_VOL,
+            confidence="HIGH",
+        ).to_dict()
+        rec_conflict_jsonl = ClassificationResult(
+            instrument="NIFTY",
+            trading_date="2026-12-05",
+            prev_eod_date="2026-12-04",
+            regime=REGIME_HIGH_VOL,
+            confidence="LOW",
+        ).to_dict()
+        rec_internal_old = ClassificationResult(
+            instrument="SENSEX",
+            trading_date="2026-12-06",
+            prev_eod_date="2026-12-05",
+            regime=REGIME_LOW_VOL,
+            confidence="MEDIUM",
+        ).to_dict()
+        rec_internal_new = ClassificationResult(
+            instrument="SENSEX",
+            trading_date="2026-12-06",
+            prev_eod_date="2026-12-05",
+            regime=REGIME_HIGH_VOL,
+            confidence="HIGH",
+        ).to_dict()
+
+        seeded_state = {
+            "eod_snapshots": {},
+            "morning_snapshots": {},
+            "session_classifications": {
+                "NIFTY:2026-12-02": rec_identical,
+                "NIFTY:2026-12-03": rec_state_only,
+                "NIFTY:2026-12-05": rec_conflict_state,
+            },
+            "eligible_sessions": ["2026-12-02", "2026-12-03", "2026-12-05"],
+            "partial_failures": [],
+        }
+        storage.save_state(seeded_state)
+
+        jsonl_lines = [
+            json.dumps(rec_identical),
+            json.dumps(rec_identical),  # duplicate identical
+            json.dumps(rec_jsonl_only),
+            json.dumps(rec_conflict_jsonl),
+            json.dumps(rec_internal_old),
+            json.dumps(rec_internal_new),
+            '{"instrument": "NIFTY"}',  # missing trading_date -> corrupt
+            '{"truncated": ',  # corrupt JSON
+        ]
+        with open(storage.history_jsonl_path, "w", encoding="utf-8") as f:
+            f.write("\n".join(jsonl_lines) + "\n")
+
+        # 2. Restart and run deterministic reconciliation
+        restarted = ShadowStorage(self.cfg)
+        reconciled = restarted.reconcile_from_disk()
+        rep = reconciled["last_reconciliation_report"]
+
+        self.assertEqual(rep["recovered_to_jsonl"], ["NIFTY:2026-12-03"])
+        self.assertEqual(rep["recovered_to_state"], ["SENSEX:2026-12-04", "SENSEX:2026-12-06"])
+        self.assertEqual(rep["deduplicated_jsonl_keys"], ["NIFTY:2026-12-02"])
+        self.assertEqual(len(rep["discarded_corrupt_jsonl"]), 2)
+        self.assertTrue(rep["corrupt_jsonl_backup_path"] and os.path.isfile(rep["corrupt_jsonl_backup_path"]))
+        self.assertTrue(rep["rebuilt_state"])
+        self.assertTrue(rep["rebuilt_jsonl"])
+
+        # Both conflict types detected & authoritative policy honored
+        conflict_map = {(c["key"], c["conflict_type"]): c for c in rep["conflicting_records"]}
+        self.assertIn(("NIFTY:2026-12-05", "state_jsonl_mismatch"), conflict_map)
+        self.assertEqual(conflict_map[("NIFTY:2026-12-05", "state_jsonl_mismatch")]["authoritative_source"], "state")
+        self.assertIn(("SENSEX:2026-12-06", "jsonl_internal_duplicate_conflict"), conflict_map)
+
+        # Authoritative State updated cleanly with JSONL-recovered records and eligible_sessions
+        self.assertEqual(sorted(reconciled["session_classifications"].keys()), [
+            "NIFTY:2026-12-02",
+            "NIFTY:2026-12-03",
+            "NIFTY:2026-12-05",
+            "SENSEX:2026-12-04",
+            "SENSEX:2026-12-06",
+        ])
+        self.assertEqual(reconciled["session_classifications"]["NIFTY:2026-12-05"]["regime"], REGIME_NORMAL_VOL)
+        self.assertEqual(reconciled["session_classifications"]["SENSEX:2026-12-06"]["regime"], REGIME_HIGH_VOL)
+        self.assertEqual(reconciled["eligible_sessions"], [
+            "2026-12-02",
+            "2026-12-03",
+            "2026-12-04",
+            "2026-12-05",
+            "2026-12-06",
+        ])
+
+        # Rebuilt JSONL matches State exactly (5 canonical lines, zero duplicates/corrupt)
+        with open(restarted.history_jsonl_path, "r", encoding="utf-8") as f:
+            rebuilt_rows = [json.loads(ln) for ln in f if ln.strip()]
+        self.assertEqual(len(rebuilt_rows), 5)
+        rebuilt_by_key = {f"{r['instrument']}:{r['trading_date']}": r for r in rebuilt_rows}
+        self.assertEqual(rebuilt_by_key["NIFTY:2026-12-05"]["regime"], REGIME_NORMAL_VOL)
+        self.assertIn("SENSEX:2026-12-04", rebuilt_by_key)
+
+        # Displaced valid records preserved (never silently discarded) in reconciliation_conflicts.jsonl
+        self.assertTrue(os.path.isfile(restarted.conflicts_jsonl_path))
+        with open(restarted.conflicts_jsonl_path, "r", encoding="utf-8") as f:
+            archived_conflicts = [json.loads(ln) for ln in f if ln.strip()]
+        self.assertEqual(len(archived_conflicts), 2)
+        archived_by_key = {c["key"]: c for c in archived_conflicts}
+        self.assertEqual(archived_by_key["NIFTY:2026-12-05"]["displaced_record"]["regime"], REGIME_HIGH_VOL)
+        self.assertEqual(archived_by_key["SENSEX:2026-12-06"]["displaced_record"]["regime"], REGIME_LOW_VOL)
+
+        # 3. Second reconciliation run after restart is strictly idempotent (zero duplicate work/archives)
+        restarted_again = ShadowStorage(self.cfg)
+        second = restarted_again.reconcile_from_disk()
+        rep2 = second["last_reconciliation_report"]
+        self.assertEqual(rep2["recovered_to_jsonl"], [])
+        self.assertEqual(rep2["recovered_to_state"], [])
+        self.assertEqual(rep2["conflicting_records"], [])
+        self.assertEqual(rep2["discarded_corrupt_jsonl"], [])
+        self.assertEqual(rep2["deduplicated_jsonl_keys"], [])
+        self.assertFalse(rep2["rebuilt_state"])
+        self.assertFalse(rep2["rebuilt_jsonl"])
+        with open(restarted_again.conflicts_jsonl_path, "r", encoding="utf-8") as f:
+            self.assertEqual(len([ln for ln in f if ln.strip()]), 2)
+        self.assertEqual(
+            restarted_again.record_classification(
+                ClassificationResult("SENSEX", "2026-12-04", "2026-12-03", REGIME_HIGH_VOL, "HIGH"),
+                eligible_session=True,
+            ),
+            "DUPLICATE_SKIPPED",
+        )
+
+    def test_27_windows_lock_release_retry_failure_and_subsequent_recovery(self) -> None:
+        import threading
+        import time
+        from dataclasses import replace
+        from unittest.mock import patch
+        from shadow_observer.storage import ShadowLockReleaseError, ShadowStorage
+
+        cfg_lock = replace(
+            self.cfg,
+            data_root=os.path.join(self.tmp_dir.name, "excl_release_p2"),
+            force_excl_lock=True,
+            lock_acquire_timeout_sec=1.0,
+            lock_release_timeout_sec=0.2,
+        )
+        storage_a = ShadowStorage(cfg_lock)
+
+        # 1. Sharing-retry success: transient Windows PermissionError (or live open reader on Windows)
+        #    clears within timeout -> release succeeds cleanly and lockfile is verified absent.
+        if os.name == "nt":
+            cfg_nt_retry = replace(cfg_lock, lock_release_timeout_sec=1.5)
+            st_nt = ShadowStorage(cfg_nt_retry)
+            release_holder_done = threading.Event()
+            holder_started = threading.Event()
+
+            with st_nt._locked_transaction():
+                def _brief_reader_hold() -> None:
+                    with open(st_nt.lock_path, "r", encoding="utf-8") as _:
+                        holder_started.set()
+                        time.sleep(0.12)
+                    release_holder_done.set()
+
+                t_hold = threading.Thread(target=_brief_reader_hold, daemon=True)
+                t_hold.start()
+                holder_started.wait(timeout=2.0)
+            release_holder_done.wait(timeout=2.0)
+            t_hold.join(timeout=2.0)
+            self.assertFalse(os.path.exists(st_nt.lock_path))
+
+        real_remove = os.remove
+        attempts = {"count": 0}
+
+        def _transient_perm_error(path, *args, **kwargs):
+            if os.path.abspath(str(path)) == os.path.abspath(storage_a.lock_path):
+                attempts["count"] += 1
+                if attempts["count"] <= 3:
+                    raise PermissionError(13, "Simulated transient WinError 32 sharing violation")
+            return real_remove(path, *args, **kwargs)
+
+        with patch("shadow_observer.storage.os.remove", side_effect=_transient_perm_error):
+            with storage_a._locked_transaction():
+                pass
+        self.assertGreaterEqual(attempts["count"], 4)
+        self.assertFalse(os.path.exists(storage_a.lock_path))
+
+        # 2. Failed release when os.remove fails persistently -> must NEVER silently ignore:
+        #    raises ShadowLockReleaseError loudly and writes RELEASE_FAILED diagnostics + marker.
+        cfg_fail = replace(
+            self.cfg,
+            data_root=os.path.join(self.tmp_dir.name, "excl_release_fail"),
+            force_excl_lock=True,
+            lock_acquire_timeout_sec=0.2,
+            lock_release_timeout_sec=0.12,
+        )
+        storage_fail = ShadowStorage(cfg_fail)
+
+        def _always_fail_remove(path, *args, **kwargs):
+            if os.path.abspath(str(path)) == os.path.abspath(storage_fail.lock_path):
+                raise PermissionError(13, "Simulated persistent Windows lockfile handle")
+            return real_remove(path, *args, **kwargs)
+
+        with patch("shadow_observer.storage.os.remove", side_effect=_always_fail_remove):
+            with self.assertRaises(ShadowLockReleaseError) as ctx_err:
+                with storage_fail._locked_transaction():
+                    pass
+        self.assertIn("CRITICAL lock release failure", str(ctx_err.exception))
+        self.assertTrue(os.path.isfile(storage_fail.lock_path))
+        self.assertTrue(os.path.isfile(storage_fail.release_failed_path))
+        self.assertTrue(os.path.isfile(storage_fail.lock_diagnostic_path))
+        with open(storage_fail.lock_diagnostic_path, "r", encoding="utf-8") as f:
+            diag = json.load(f)
+        self.assertEqual(diag["status"], "RELEASE_FAILED")
+        self.assertEqual(diag["recovery_status"], "PENDING_RECOVERY")
+
+        # 3. Subsequent writer while lockfile STILL cannot be deleted must NOT mistake it for
+        #    a normally active lock; it surfaces ShadowLockReleaseError (status=RELEASE_FAILED).
+        storage_b = ShadowStorage(cfg_fail)
+        with patch("shadow_observer.storage.os.remove", side_effect=_always_fail_remove):
+            with self.assertRaises(ShadowLockReleaseError) as ctx_b:
+                with storage_b._locked_transaction(acquire_timeout_sec=0.15):
+                    pass  # pragma: no cover
+        self.assertIn("RELEASE_FAILED", str(ctx_b.exception))
+        self.assertNotIn("active shadow storage lock", str(ctx_b.exception))
+
+        # 4. Once transient lock hold clears (even though original PID == os.getpid() is STILL ALIVE),
+        #    subsequent writer safely reclaims RELEASE_FAILED lock, marks diagnostics RECOVERED,
+        #    persists snapshot cleanly, and leaves zero stray lockfiles.
+        collector = EODSnapshotCollector(cfg_fail)
+        snap = collector.collect(
+            _sample_eod("NIFTY", "2026-12-07"),
+            collected_at_ist=datetime.datetime.fromisoformat("2026-12-07T15:35:00+05:30"),
+        )
+        save_status, _ = storage_b.save_eod_snapshot(snap)
+        self.assertEqual(save_status, "SAVED")
+        self.assertFalse(os.path.exists(storage_fail.lock_path))
+        self.assertFalse(os.path.exists(storage_fail.release_failed_path))
+        with open(storage_fail.lock_diagnostic_path, "r", encoding="utf-8") as f:
+            diag_after = json.load(f)
+        self.assertEqual(diag_after["recovery_status"], "RECOVERED")
+
+        # 5. Also verify silent no-op unlink failure is caught by release verification!
+        cfg_silent = replace(
+            self.cfg,
+            data_root=os.path.join(self.tmp_dir.name, "excl_silent_unlink"),
+            force_excl_lock=True,
+            lock_acquire_timeout_sec=0.2,
+            lock_release_timeout_sec=0.12,
+        )
+        st_silent = ShadowStorage(cfg_silent)
+        with patch("shadow_observer.storage.os.remove", return_value=None):
+            with self.assertRaises(ShadowLockReleaseError):
+                with st_silent._locked_transaction():
+                    pass
+
 
 if __name__ == "__main__":
     unittest.main()
```

---

## 3 & 4. All 27 P1 Tests (25 Existing + 2 New) Passing on Final Commit `1b70436`

Post-commit execution in `/home/zahsay/trading-projects/option-trailing-algo-p1` via `/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest tests/test_shadow_observer_p1.py -v`:

- `test_01` – `test_25`: all **25** existing P1 tests **PASSED** (`ok`)
- `test_26_complete_bidirectional_jsonl_state_reconciliation`: **PASSED** (`ok`)
- `test_27_windows_lock_release_retry_failure_and_subsequent_recovery`: **PASSED** (`ok`)
- **Result:** **`Ran 27 tests in 5.254s — OK`**

---

## 5. Full WSL Regression Suite Passing (`123 / 123`)

Executed in `/home/zahsay/trading-projects/option-trailing-algo-p1` via `/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -p 'test_*.py' -v` against final Python code (full log in [steps/381/output.txt](file:///C:/Users/HP/.gemini/antigravity/brain/06b660c1-132b-4558-87ed-2cd820489b82/.system_generated/steps/381/output.txt)):

- **Result:** **`Ran 123 tests in 13.572s — OK`** (`0` skips, `0` failures, `0` errors)
  - All `96` existing baseline tests (`commit6`, `commit7`, `commit8`, `commit9`, `eod_collector`, `equity_sweep_v2`, `internet_outage_recovery`, `liq_vwap_acceptance`, `phase2_alignment`, `round6a_connectivity`, `ws1`–`ws5`) **PASSED**.
  - All `27` P1 Shadow Observer tests (`test_01`–`test_27`) **PASSED**.
  - *(Baseline test artifact `logs/liquidity_vwap_state.json` generated by `test_liq_vwap_acceptance` was restored via `git checkout -- logs/liquidity_vwap_state.json` prior to commit `1b70436`.)*

---

## 6. Native Windows P1 Tests Passing (`27 / 27`)

Executed on native **Windows Python 3.12** (`C:\Users\HP\AppData\Local\Programs\Python\Python312\python.exe ../option-trailing-algo-p1/tests/test_shadow_observer_p1.py -v`) against the final Python code (full log in [task-380.log](file:///C:/Users/HP/.gemini/antigravity/brain/06b660c1-132b-4558-87ed-2cd820489b82/.system_generated/tasks/task-380.log)):

```text
test_01_valid_complete_snapshots_and_regimes (__main__.TestShadowObserverP1.test_01_valid_complete_snapshots_and_regimes) ... ok
test_02_high_and_low_volatility_classifications (__main__.TestShadowObserverP1.test_02_high_and_low_volatility_classifications) ... ok
...
test_22_interrupted_persistence_and_recovery_consistency (__main__.TestShadowObserverP1.test_22_interrupted_persistence_and_recovery_consistency) ... Reconciliation quarantined 1 corrupt JSONL line(s) to C:\Users\HP\AppData\Local\Temp\tmp062_yvcn\shadow_p1\state\p1_classifications.corrupt.20261207T201210.jsonl.
ok
test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness (__main__.TestShadowObserverP1.test_23_default_cli_and_omitted_reference_timestamp_enforces_freshness) ... ok
test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery (__main__.TestShadowObserverP1.test_24_excl_lockfile_concurrency_active_over_10s_and_dead_pid_recovery) ... ok
test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent (__main__.TestShadowObserverP1.test_25_controlled_crash_recovery_snapshot_state_jsonl_and_concurrent) ... ok
test_26_complete_bidirectional_jsonl_state_reconciliation (__main__.TestShadowObserverP1.test_26_complete_bidirectional_jsonl_state_reconciliation) ... Reconciliation conflict for NIFTY:2026-12-05 (state=465bfa9a33b1 vs jsonl=e51b50a7e108): preserved state as authoritative and archived displaced JSONL record.
Reconciliation internal JSONL conflict for SENSEX:2026-12-06: archived earlier displaced valid JSONL record (026e81b7ab30).
Reconciliation quarantined 2 corrupt JSONL line(s) to C:\Users\HP\AppData\Local\Temp\tmpev7nlqyb\shadow_p1\state\p1_classifications.corrupt.20261207T201310.jsonl.
ok
test_27_windows_lock_release_retry_failure_and_subsequent_recovery (__main__.TestShadowObserverP1.test_27_windows_lock_release_retry_failure_and_subsequent_recovery) ... CRITICAL lock release failure for shadow storage lock (PID 204 on zahsay, token=d9c2bc2c6061437eb75a63c6a8d5d7af): _remove_with_sharing_retry failed after 0.12s. Diagnostics preserved at C:\Users\HP\AppData\Local\Temp\tmp_gfvlo9e\excl_release_fail\state\lock_release_diagnostic.json.
Recovered RELEASE_FAILED shadow storage lock (token=d9c2bc2c6061437eb75a63c6a8d5d7af) via PID 204.
CRITICAL lock release failure for shadow storage lock (PID 204 on zahsay, token=0f15cbe43d9d410a8907989d0102d882): Lockfile verification failed: C:\Users\HP\AppData\Local\Temp\tmp_gfvlo9e\excl_silent_unlink\state\.observer_state.lock still present after release. Diagnostics preserved at C:\Users\HP\AppData\Local\Temp\tmp_gfvlo9e\excl_silent_unlink\state\lock_release_diagnostic.json.
ok

----------------------------------------------------------------------
Ran 27 tests in 229.688s

OK
```

*(Note: `test_27` on Windows executed the native `os.name == "nt"` file-handle contention branch via a live background `open(st_nt.lock_path, "r")` hold verifying real WinError 32 sharing-violation retry recovery, plus persistent-failure `ShadowLockReleaseError`, `RELEASE_FAILED` disambiguation, live-PID subsequent writer reclaim, and silent no-op unlink detection.)*

---

## 7. Protected-File `SHA256` Verification

Verified in `/home/zahsay/trading-projects/option-trailing-algo-p1` on `1b70436` (and zero diff outside `shadow_observer/`, `tests/test_shadow_observer_p1.py`, `docs/SHADOW_OBSERVER_*`):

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

---

## 8. Confirmation Original `dev` Remains Untouched

Verified in `/home/zahsay/trading-projects/option-trailing-algo`:
- Active branch: `dev`
- Commit: `badca1cd20084f8b7ed68b7061d1169017dd7892`
- `sha256sum -c backups/baseline_2026-12-07_round6b/SHA256SUMS.txt`: `engines/equity_intraday/engine.py: OK`, `tests/test_equity_sweep_v2.py: OK`, `tests/test_internet_outage_recovery.py: OK`.
- Pre-existing `.gitignore` and `logs/*` modifications remain completely untouched.

---

## 9. Updated Storage Recovery Documentation

- [SHADOW_OBSERVER_ARCHITECTURE.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_ARCHITECTURE.md): Documented Section 4 (`4.1 Deterministic JSONL ↔ State Reconciliation` policy table covering all 6 situations, conflict archiving to `reconciliation_conflicts.jsonl`, corrupt quarantine, and idempotency; `4.2 Windows O_EXCL Lock Release Verification & Recovery` covering live-PID lock protection, `ShadowLockReleaseError`, `.release_failed`, `lock_release_diagnostic.json`, and subsequent writer recovery).
- [SHADOW_OBSERVER_TEST_REPORT.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_TEST_REPORT.md): Updated with `27/27` P1 results across WSL and Windows Python 3.12 (`229.688s`) plus `123/123` full WSL regression (`13.572s`).

---

## 10. Remaining Known Limitations

1. **Snapshot-Index vs File Content Deletion During Reconciliation:** `reconcile_from_disk()` recovers disk snapshots missing from `observer_state.json` and reconciles JSONL $\leftrightarrow$ State classifications bidirectionally, while preserving any existing `observer_state.json` snapshot index entries even if an external actor manually deleted a file in `snapshots/` (only `reconciliation_conflicts.jsonl` and classification drift are archived/rebuilt).
2. **Host-Local `O_EXCL` Lock Scope:** PID-based lock ownership & `RELEASE_FAILED` recovery assume contenders execute on the same OS host (`socket.gethostname()`); shared multi-host network filesystems remain outside P1 scope.
3. **Offline Research Scope & Windows Engine Dependencies:** Existing SwingPilot engine tests require WSL `venv` dependencies (`tzdata`, `openalgo`), while P1 `shadow_observer` remains stdlib-only and strictly offline (`allow_live_api=False`, provisional thresholds pending 10-session calibration).
