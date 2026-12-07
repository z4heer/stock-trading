Ran inspect V2 line count, status.sh, and collect_eod.sh
Ran export V1-to-V2 diff to scratch file
Analyzed live_runner.py:L140-250
Analyzed forward_test_runner.py:L1-125
Analyzed live_runner.py:L800-940
Analyzed eod_collect.py:L1-120
Analyzed v1_v2_ops.diff:L1-600
Analyzed v1_v2_ops.diff:L601-1088

# Run 2 — Independent Review of Developer Operations Manual V2

- **Reviewed File:** [DAILY_OPERATIONS_GUIDE_HINGLISH.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md)
- **Branch / Commit:** `docs/daily-ops-manual-v2` at `b2097f878091a98e788d355fe1f660fb4ce087a8` (parent `badca1cd20084f8b7ed68b7061d1169017dd7892`)
- **Review Mode:** Strictly Read-Only (zero edits, zero commits, zero merges, zero pushes, zero engine/API calls)

---

## 1. Overall Verdict

**`PASS WITH FINDINGS`**

V2 successfully restructures V1 into a cleaner Hinglish operating manual and accurately incorporates Project Owner governance, Go/No-Go pre-market gating, forward-validation rules (Dec 7 excluded; Dec 8 conditional Full Session 1), isolated Shadow Observer Run 6 procedures, LIVE-trading prerequisites, and the 8-item handover standard without altering trading strategy or baseline code. However, aggressive condensation (`713` deletions vs `288` insertions) removed several valuable beginner troubleshooting steps, flag nuances, and command failure/expected-output details that should be restored before promoting to `dev`.

---

## 2. Critical Findings

**None.** No command in V2 introduces live trading exposure, bypasses safety checks, weakens risk/kill-switch limits, leaks into `dev`, or triggers unapproved broker polling by Shadow Observer.

---

## 3. Important Findings

1. **Heading overstates validation status — `"### Verified Engine Matrix"` (Line 42):**
   - Line 42 labels the table `### Verified Engine Matrix`, dropping the source qualification (`Verified Against Current Code` in `DAILY_LAUNCH_CHEATSHEET.md`). Without qualifying that matrix parameters are verified *against current `config.py`/code* while full multi-session paper validation is still pending (`Dec 7` partial only), a beginner could infer the 3 engines already completed runtime forward validation.
2. **Omitted command side-effects, failure conditions & expected outputs (Lines 106–113, 185–190, 252–256, 275):**
   - **Lines 106–113 (`forward_test_runner.py` & `morning_launch.py --dry-run`):** Does not state expected outputs (`=== FORWARD TEST SUMMARY ===`, 2 synthetic trades, `DAILY_HALT`; `[SAVED] Daily targets...`, `[DRY RUN] Would launch algo_sess0...`) or failure condition (`[ABORT] OpenAlgo broker session not returning live quotes...`), nor warn that `forward_test_runner.py` rewrites `logs/forward_test_telemetry.jsonl` / `logs/forward_test_state.json` and `morning_launch.py --dry-run` queries OpenAlgo screeners and overwrites `daily_targets.json` + `logs/pdh_pdl_cache.json`.
   - **Lines 185–190 (EOD audit):** Verifies `SHA256SUMS` and CSV/telemetry logs, but omits checking `broker_snapshot.json` in the shell snippet and omits `collect_eod.sh`'s `NOT_VERIFIED` status when `logs/rest_rate_limit_lock.json` cooldown is active (present in V1 lines 244–248).
   - **Lines 252–255 (Mid-day recovery commands):** `--liq-vwap-only` and `--no-restart` omit `cd ~/trading-projects/option-trailing-algo && source venv/bin/activate` and expected `[TMUX]` stdout confirmation; manual `live_runner.py` omits V1's explicit warning that `--pdh`/`--pdl` must be passed together (`pdh >= pdl > 0`) and that `--paper` applies only to `live_runner.py` (not OpenAlgo Analyze Mode or the other two engines).
3. **Aggressive compression of V1 troubleshooting & recovery guardrails (Lines 152–172, 260–284 vs V1 lines 384–783):**
   - Removed **9-point beginner protection** inside `LIQ_VWAP` & `broker_adapter.py`: automatic `--skip-history` before `09:20 IST` when PDH/PDL cache exists (`live_runner.py` lines 841–848), `<10s` stale cache monitoring-only rule (never for order entry), and 5-second passive WebSocket pause polling.
   - Compressed V1 Section 8 (`8.1`–`8.12`) into single-line bullets (lines 273–283), losing step-by-step recovery for accidental `morning_launch.py --attach` re-runs (check duplicate processes + `positionbook`/`orderbook`), explicit `"tmux kill-session broker position close nahi karta"`, and `09:15–09:30` `"forced entry na karein"` rule.
4. **Shadow Observer CLI execution environment & prerequisite gaps (Lines 302–316):**
   - Lines 304 & 315 use `python -m shadow_observer.controller ...` without specifying exact working directory (`cd ~/trading-projects/option-trailing-algo-p1`) and Python interpreter (`../option-trailing-algo/venv/bin/python` or `python3`), and do not note the benign `<frozen runpy>:128: RuntimeWarning` emitted by `-m shadow_observer.controller`.
   - Test B (lines 314–316) does not note that a valid paired EOD fixture (`--eod-date`) must be present in `--fixture-dir/eod/` to observe `STALE_DATA` $\rightarrow$ `INSUFFICIENT DATA` (otherwise `MISSING_EOD_SNAPSHOT` $\rightarrow$ `INSUFFICIENT DATA` triggers first).

---

## 4. Minor Documentation Improvements

1. **Line 186:** `(cd logs/eod_archive/$(date +%Y-%m-%d) && sha256sum -c SHA256SUMS)` assumes OS local timezone matches `IST` (`scripts/eod_collect.py` uses `Asia/Kolkata`); using `TZ=Asia/Kolkata date +%Y-%m-%d` is timezone-invariant.
2. **Line 46:** Placing `OPTIONS_ENABLE_MIDDAY_REASSESSMENT=FALSE` next to `11:00–13:30 0.95x Vol` could benefit from a short note that `0.95x` midday volume threshold is active even while regime-flip reassessment stays disabled.
3. **Line 198–200 & Line 230:** Explicitly retain V1 line 266's reminder that `tmux kill-session -t algo_sess0` does not stop the `openalgo` gateway session.
4. **Line 275:** Remind operators to run `tmux ls` first before treating `algo_sess0` as absent and re-running `morning_launch.py --attach`.
5. **Line 200 (Pre-Market stale-state context):** Briefly mention that `reconcile_on_startup()` / `load_and_reconcile_state()` / `load_options_state()` check `saved["date"] == today_str` (so prior-day state artifacts are ignored automatically without manual file deletion).

---

## 5. V1 Instructions Removed & Justification Assessment

Review of the `801`-line V1 (`badca1cd`) vs `376`-line V2 (`b2097f87`) diff (`288+ / 713-`):

| V1 Lines | Content Removed | Justified? | Rationale |
|---|---|---|---|
| **V1 L1–128** | Header, System Overview, Engine Matrix | **Yes (replaced)** | Replaced cleanly by V2 Sections 1–2 adding Project Roles and isolated Shadow Observer; only `Verified Engine Matrix` phrasing needs qualification. |
| **V1 L197–223** | Initial `09:15–09:30` observation & Entry Windows table | **Partially No** | Entry windows moved to Section 2 matrix, but the beginner warning against forcing entries in `09:15–09:30` was lost. |
| **V1 L244–248, L266–268** | `./collect_eod.sh` artifact details (`NOT_VERIFIED` under 429) & `openalgo` independence on shutdown | **No** | Directly needed for accurate EOD failure interpretation and safe session shutdown. |
| **V1 L272–340, L759–848** | Pandoc line-wrapping, duplicate Command Card / `tmux` sections, redundant Final Rules | **Yes (deduplicated)** | V1 duplicated sections and wrapped tables poorly. However, V1 L767 (`--paper` scope caution) and V1 L841–847 (disclaimer) were worth keeping cleanly. |
| **V1 L384–411, L745–783** | Detailed `broker_adapter.py` `<10s` monitoring cache, `5s` pause poll, `--skip-history` pre-09:20 rule, `--pdh`/`--pdl`/`--index`/`--paper` breakdown | **No** | Replaced `84286.18`/`83208.33` syntax examples safely with `<PDH>`/`<PDL>`, but deleted essential `09:20` hydration skip and flag-level explanations. |
| **V1 L414–741** | Multi-step Troubleshooting `8.1–8.12` (`--attach` double-run audit, `"tmux kill-session"` caveat) | **Partially No** | Compressing boilerplate helped readability, but 1-line summaries removed critical recovery steps (`8.8`, `8.12`). |

---

## 6. Command-Level Verification Results

Every command in V2 was verified directly against `morning_launch.py`, `status.sh`, `collect_eod.sh`, `scripts/eod_collect.py`, `config.py`, `broker_adapter.py`, `engines/liquidity_vwap/forward_test_runner.py`, `engines/liquidity_vwap/live_runner.py`, `backups/baseline_2026-12-07_round6b/SHA256SUMS.txt`, and `shadow_observer/controller.py` (`1b70436`):

| Command (V2 Lines) | Exists / Syntax | Working Dir & Args | Accurate Output / Failure / Recovery? |
|---|---|---|---|
| `git branch --show-current` / `git rev-parse HEAD` / `git status --short` (L63–64, L76) | **OK** | Root `option-trailing-algo` specified | **OK** |
| `sha256sum -c backups/baseline_2026-12-07_round6b/SHA256SUMS.txt` (L70) | **OK** (`3/3`) | Root specified | **OK** (`OK` per file) |
| `tmux new-session -d -s openalgo -c ~/trading-projects/openalgo ...` (L82–85) | **OK** | Explicit `-c` path + `venv` | **OK** (gateway caution included) |
| `python3 engines/liquidity_vwap/forward_test_runner.py` (L110) | **OK** | Root + `venv` specified | **Partial:** omits output summary & `logs/forward_test_*` write note |
| `python3 morning_launch.py --dry-run` (L111) | **OK** | Root + `venv`, `--dry-run` exists (`L183`) | **Partial:** omits live-screener dependency, `[ABORT]` condition, & cache/target writes |
| `python3 morning_launch.py --attach` (L125) | **OK** | Root + `venv`, `--attach` exists (`L184`) | **OK** (notes `equity` skip shifts `liq_vwap` index) |
| `./status.sh` / `bash status.sh` (L143, L280) | **OK** (`+x`) | Uses `SCRIPT_DIR` internally | **OK** |
| `./collect_eod.sh` -> `scripts/eod_collect.py` (L181) | **OK** (`+x`) | Uses `SCRIPT_DIR` & `venv/bin/python` | **Partial:** omits `NOT_VERIFIED` under 429 cooldown |
| `(cd logs/eod_archive/$(date +%Y-%m-%d) && sha256sum -c SHA256SUMS)` (L186) | **OK** | Root; valid under IST | **Minor:** prefer `TZ=Asia/Kolkata date` |
| `cat ...csv` / `tail -n 30 logs/*.jsonl` (L187–189) | **OK** | Paths match `eod_collect.py` | **Partial:** omits reading `broker_snapshot.json` |
| `tmux attach` / `capture-pane` / `kill-session` (L199, L235–244) | **OK** | Window names (`options`, `equity`, `liq_vwap`) match `morning_launch.py` | **Partial:** dropped `"kill-session doesn't close broker positions"` |
| `python3 morning_launch.py --liq-vwap-only` / `--no-restart` (L252–253) | **OK** | Flags exist (`L185–186`); omits `cd`/venv on snippet | **Partial:** missing expected `[TMUX]` output |
| `python3 engines/liquidity_vwap/live_runner.py --auto --pdh <PDH> --pdl <PDL> --skip-history` / `--index NIFTY --paper` (L254) | **OK** | All flags exist (`live_runner.py` L908–918) | **Partial:** omits `--pdh`+`--pdl` pair rule & `--paper` isolation caveat |
| `python -m shadow_observer.controller --help` & replay CLI (L304, L315) | **OK** (`--fixture-dir`, `--eod-date`, `--morning-date`, `--data-root`) | **Needs fix:** missing `cd` to `-p1` worktree & `venv/bin/python` / `python3` | **Partial:** omits benign `RuntimeWarning` & paired EOD fixture requirement |

---

## 7. Safety & Governance Verification

| Requirement | V2 Status | Line References |
|---|---|---|
| `dev` baseline at `badca1cd20084f8b7ed68b7061d1169017dd7892` preserved | **Confirmed** | Lines 6, 66, 208 (actual `dev` untouched) |
| Round 6B protected checksums check included | **Confirmed** | Lines 68–72 |
| Analyze / Paper trading mode enforced | **Confirmed** | Lines 8, 90–91, 163 |
| LIVE trading explicitly NOT APPROVED + prerequisites listed | **Confirmed** | Lines 9, 345–355 |
| Project Owner final approval authority preserved | **Confirmed** | Lines 19, 104, 114, 171, 212, 336–341 |
| No unauthorized strategy, risk, or execution changes | **Confirmed** | Zero `.py` changes (`git diff --stat` `1` doc file only) |
| No unauthorized merge or deployment | **Confirmed** | Isolated on `docs/daily-ops-manual-v2` (`b2097f87`) |
| Shadow Observer isolated (`feature/shadow-observer-p1` @ `1b70436ea`), `allow_live_api=False`, separate storage | **Confirmed** | Lines 40, 287–316 |

---

## 8. Exact Line Numbers for Every Finding

- **V2 (`docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md` @ `b2097f87`):**
  - Line `42`: Overstated heading `### Verified Engine Matrix`
  - Line `46`: `0.95x` Vol vs `OPTIONS_ENABLE_MIDDAY_REASSESSMENT=FALSE` clarity note
  - Lines `106–113`: Missing expected output, side effects, and `[ABORT]` failure handling for `forward_test_runner.py` & `--dry-run`
  - Line `169`: Cross-reference accuracy (`Section 6` / `Section 8` — fixed vs V1)
  - Lines `181–200`: Missing `broker_snapshot.json` inspect step, `collect_eod.sh` `NOT_VERIFIED` 429 behavior, `TZ=Asia/Kolkata` date safety (`L186`), and `"openalgo stays running"` note (`L199`)
  - Lines `250–256`: Missing `cd`/`venv` prefix, `--pdh`/`--pdl` pairing constraint, `--paper` caveat, and pre-`09:20` `--skip-history` cache rule
  - Lines `260–284`: Dropped `<10s` monitoring-only stale cache rule, `09:15–09:30` no-forced-entry reminder, duplicate-launch recovery steps (`L279`), `tmux ls` pre-check (`L275`), and `"kill-session doesn't close broker positions"` (`L283`)
  - Lines `302–316`: Shadow Observer CLI missing explicit `cd ~/trading-projects/option-trailing-algo-p1` + `venv/bin/python`/`python3`, benign `RuntimeWarning` note, and Test B paired EOD fixture requirement

---

## 9. Recommended Corrections (Not Implemented)

1. **Line 42:** Rename `### Verified Engine Matrix` to `### Engine Matrix (Source/Config Reference — Multi-Session Validation Pending)`.
2. **Lines 106–113:** Document expected stdout (`=== FORWARD TEST SUMMARY ===`, `[DRY RUN] Would launch...`), state that `--dry-run` calls live OpenAlgo screeners (requires gateway active + logged in, writes `daily_targets.json` & `pdh_pdl_cache.json`), and document the `[ABORT]` failure condition.
3. **Lines 185–202:** Add `cat logs/eod_archive/$(TZ=Asia/Kolkata date +%Y-%m-%d)/broker_snapshot.json`, explain `NOT_VERIFIED` under `429` cooldown, and keep V1's explicit note that `tmux kill-session -t algo_sess0` neither closes broker positions nor stops `openalgo`.
4. **Lines 250–284:** Restore a concise bullet for `09:20` `--skip-history` cache behavior, `<10s` monitoring-only cache nuance, `--pdh`/`--pdl` pairing & `--paper` single-engine scope warning, `09:15–09:30` no-forced-entry rule, and step-by-step recovery for accidental `morning_launch.py --attach` re-runs + EOD open exposure.
5. **Lines 302–316:** Update Shadow Observer CLI snippets to `cd ~/trading-projects/option-trailing-algo-p1 && ~/trading-projects/option-trailing-algo/venv/bin/python -m shadow_observer.controller ...`, note the expected benign `<frozen runpy>` `RuntimeWarning`, and clarify Test B needs a paired `--fixture-dir/eod/` JSON to test `STALE_DATA` -> `INSUFFICIENT DATA`.

---

## Final Recommendation

**Not yet ready for immediate merge into `dev`; conditionally approvable after addressing the 5 documentation corrections above.** Wait until after **December 8 Full Session 1** (`dev` must remain frozen at `badca1cd20084f8b7ed68b7061d1169017dd7892` during Dec 8 trading), then apply these targeted clarity/accuracy fixes on `docs/daily-ops-manual-v2` before requesting Project Owner approval to merge into `dev`.
