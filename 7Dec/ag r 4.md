Edited config.py
Edited models.py
Edited validator.py
Edited collectors.py
Edited classifier.py
Edited storage.py
Edited controller.py
Edited reporting.py
Edited test_shadow_observer_p1.py
Ran run 22 P1 offline tests in WSL venv · Exited with code 1
Ran run 22 P1 offline tests on Windows Python 3.12 · Exited with code 1
Edited test_shadow_observer_p1.py
Ran run 22 P1 offline tests in WSL venv
Ran run 22 P1 offline tests on Windows Python 3.12
Edited SHADOW_OBSERVER_P1_SPEC.md
Edited SHADOW_OBSERVER_ARCHITECTURE.md
Edited SHADOW_OBSERVER_DATA_DICTIONARY.md
Checked task Run 22 P1 offline tests on Windows Python 3.12
Ran run full 118-test regression suite in WSL venv
Checked task Run 22 P1 offline tests on Windows Python 3.12
Edited SHADOW_OBSERVER_TEST_REPORT.md
Ran commit P1-P5 fixes and verify branch and hashes
Ran final post-commit verification on f93261a
Analyzed output.txt:L1-326
Analyzed config.py:L1-126
Analyzed models.py:L1-214
Analyzed reporting.py:L1-139
Ran check diff size and final worktree status
Analyzed controller.py:L1-340
Analyzed test_shadow_observer_p1.py:L530-838
Analyzed SHADOW_OBSERVER_P1_SPEC.md:L1-108
Analyzed SHADOW_OBSERVER_ARCHITECTURE.md:L1-68
Analyzed SHADOW_OBSERVER_DATA_DICTIONARY.md:L1-71

All five independent-review findings (**P1–P5**) and all **8 required additional tests** have been implemented on `feature/shadow-observer-p1` in the isolated worktree (`/home/zahsay/trading-projects/option-trailing-algo-p1`). `dev` remains untouched at `badca1cd20084f8b7ed68b7061d1169017dd7892`, live API collection remains disabled (`allow_live_api=False`), and the branch remains unmerged.

---

## 1. Commit Hash, Git Status, and Exact Diff Summary

* **Final Commit (`feature/shadow-observer-p1`):** `f93261a2ec5825b7929832f9309701b009ca1104`
  * Parent: `e9d74c44c3a9a28e7903df6992dddf9158330cf6` (from baseline `badca1cd20084f8b7ed68b7061d1169017dd7892`)
  * Message: `fix(shadow-observer): address P1-P5 review findings and add 8 regression tests`
* **Original `dev` repo (`/home/zahsay/trading-projects/option-trailing-algo`):** `dev` at `badca1cd20084f8b7ed68b7061d1169017dd7892`, untouched.
* **Diff outside `shadow_observer/`, `tests/test_shadow_observer_p1.py`, `docs/SHADOW_OBSERVER_*` (`badca1c..f93261a`):** **Empty (`0` files)**.

### `git diff --raw e9d74c4..f93261a` & `git diff --stat e9d74c4..f93261a`
```text
:100644 100644 b65d833 496b835 M	docs/SHADOW_OBSERVER_ARCHITECTURE.md
:100644 100644 9d7dc33 0ddd5f6 M	docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
:100644 100644 8a6498d 211168a M	docs/SHADOW_OBSERVER_P1_SPEC.md
:100644 100644 45ab8e5 1ae58fd M	docs/SHADOW_OBSERVER_TEST_REPORT.md
:100644 100644 1cdf142 87ca5a0 M	shadow_observer/classifier.py
:100644 100644 44ed657 4859276 M	shadow_observer/collectors.py
:100644 100644 19f02ae 22dbf10 M	shadow_observer/config.py
:100644 100644 3fee07e 9953a37 M	shadow_observer/controller.py
:100644 100644 33d2086 446fef2 M	shadow_observer/models.py
:100644 100644 dab665c 9f9ff0d M	shadow_observer/reporting.py
:100644 100644 c8b448c a050994 M	shadow_observer/storage.py
:100644 100644 af42279 13ed472 M	shadow_observer/validator.py
:100644 100644 feab99d 73bc497 M	tests/test_shadow_observer_p1.py

 docs/SHADOW_OBSERVER_ARCHITECTURE.md    |   5 +-
 docs/SHADOW_OBSERVER_DATA_DICTIONARY.md |   7 +-
 docs/SHADOW_OBSERVER_P1_SPEC.md         |  47 ++--
 docs/SHADOW_OBSERVER_TEST_REPORT.md     |  34 +--
 shadow_observer/classifier.py           | 348 ++++++++++++++++-------
 shadow_observer/collectors.py           |  37 ++-
 shadow_observer/config.py               |  15 +-
 shadow_observer/controller.py           |  20 +-
 shadow_observer/models.py               |  24 ++
 shadow_observer/reporting.py            |   2 +
 shadow_observer/storage.py              | 471 ++++++++++++++++++++++++--------
 shadow_observer/validator.py            | 166 ++++++++---
 tests/test_shadow_observer_p1.py        | 287 +++++++++++++++++++
 13 files changed, 1151 insertions(+), 312 deletions(-)
```

### `git diff --raw badca1c..f93261a` & `git diff --stat badca1c..f93261a`
```text
:000000 100644 0000000 2d89a1f A	docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md
:000000 100644 0000000 496b835 A	docs/SHADOW_OBSERVER_ARCHITECTURE.md
:000000 100644 0000000 0ddd5f6 A	docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
:000000 100644 0000000 6d6bb94 A	docs/SHADOW_OBSERVER_OPERATING_GUIDE.md
:000000 100644 0000000 211168a A	docs/SHADOW_OBSERVER_P1_SPEC.md
:000000 100644 0000000 1ae58fd A	docs/SHADOW_OBSERVER_TEST_REPORT.md
:000000 100644 0000000 35755cf A	shadow_observer/__init__.py
:000000 100644 0000000 87ca5a0 A	shadow_observer/classifier.py
:000000 100644 0000000 4859276 A	shadow_observer/collectors.py
:000000 100644 0000000 22dbf10 A	shadow_observer/config.py
:000000 100644 0000000 9953a37 A	shadow_observer/controller.py
:000000 100644 0000000 5098443 A	shadow_observer/metrics.py
:000000 100644 0000000 446fef2 A	shadow_observer/models.py
:000000 100644 0000000 b75ecd5 A	shadow_observer/providers.py
:000000 100644 0000000 9f9ff0d A	shadow_observer/reporting.py
:000000 100644 0000000 a050994 A	shadow_observer/storage.py
:000000 100644 0000000 13ed472 A	shadow_observer/validator.py
:000000 100644 0000000 73bc497 A	tests/test_shadow_observer_p1.py
18 files changed, 4065 insertions(+)
```

---

## 2. Explanation of Each Review Finding (P1–P5) and Corresponding Tests

| Issue | Root Cause & Remediation | Corresponding Test(s) |
|---|---|---|
| **P1 — EOD freshness validation** | `validate_session_pair()` previously passed `reference_now_ist=None` to `validate_eod_snapshot()`. Updated `validate_session_pair()` ([validator.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/validator.py#L288)) to forward `reference_now_ist`, added `eod_window_start/end` (`15:15–16:00 IST`) close-window validation (`OUTSIDE_EOD_WINDOW`), and tightened default `max_eod_staleness_sec` to `4 days` (`345,600s`) so stale EOD timestamps fail even when calendar gap `<= 5` days. | `test_15_stale_eod_timestamp_despite_acceptable_calendar_gap` |
| **P2 — Invalid intraday OHLCV bars** | Collectors previously suppressed `RV` (`None`) on invalid bars without failing validation. Preserved `bars` on `EODSnapshot`/`MorningSnapshot`, moved strict bar validation into `validate_eod_snapshot()` and `validate_session_pair()`, and adopted a **fail-closed** policy (`INVALID_BAR_OHLCV`, `INSUFFICIENT DATA`) whenever provided bars contain any invalid OHLCV value. | `test_16_invalid_ohlcv_bars_rejected_even_with_valid_snapshot_ohlc` |
| **P3 — Morning bar-window validation** | Added `validate_intraday_bars()` ([validator.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/validator.py#L79-L137)) verifying every bar's timestamp presence, trading-date match (`BAR_DATE_MISMATCH`), strictly increasing timestamps (`DUPLICATE_BAR_TIMESTAMP`, `OUT_OF_ORDER_BARS`), no lookahead past snapshot timestamp, and RV bar-window bounds (`09:15–09:30 IST` for morning RV vs `09:20–09:30 IST` for morning snapshot; `09:15–15:30 IST` for EOD RV), storing `rv_window_start_ist`/`rv_window_end_ist` explicitly. | `test_17_duplicate_and_out_of_order_intraday_bars_rejected`, `test_18_out_of_window_bars_and_rv_vs_snapshot_window_distinction`, `test_19_bars_from_wrong_trading_date_rejected` |
| **P4 — Classification metric dependence** | Grouped `R1`–`R7` into **5 independent volatility families** in [classifier.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/classifier.py): `EOD_PRICE_VOLATILITY` (`R1+R2` consolidated via symmetric vote-score mean), `OPENING_GAP` (`R3`), `MORNING_INTRADAY_VOL` (`R4+R5` where `R5=R4/R2` is a non-double-counted relative modifier), `INDIA_VIX` (`R6`), and `ATM_IV` (`R7`). Enforced `min_independent_families=2`, kept thresholds provisional, and added transparent `confidence_explanation` + `family_votes` (downgrading opposing `HIGH`/`LOW` family conflicts to `LOW` confidence). | `test_20_correlated_metric_family_voting_and_confidence` |
| **P5 — Storage hardening** | Hardened [storage.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/storage.py) with: (a) token validation (`[A-Za-z0-9_-]+`), `os.path.islink()` checks on every ancestor/target, `realpath` forbidden-prefix checks, and `commonpath` containment against `../` traversal and symlink escape; (b) `threading.RLock` + cross-process lockfile (`fcntl.flock` / `O_EXCL` fallback) around state/JSONL transactions and `fsync` + unique `.tmp` atomic writes; (c) orphan `.tmp` cleanup, corrupt `observer_state.json` quarantine (`observer_state.corrupt.<ts>.json`), and `reconcile_from_disk()` recovery from persisted snapshots and valid JSONL records. | `test_21_storage_path_traversal_and_symlink_protection`, `test_22_interrupted_persistence_and_recovery_consistency` |

---

## 3. Updated Source and Test Files (`f93261a`)

Unchanged files from `e9d74c4`: [\_\_init\_\_.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/__init__.py), [metrics.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/metrics.py), [providers.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/providers.py).

### `shadow_observer/config.py`
```python
"""Separate configuration and provisional calibration thresholds for P1 Shadow Observer.

This module does NOT import or modify the root SwingPilot `config.py`.
"""

from __future__ import annotations

import datetime
import os
from dataclasses import dataclass, field
from typing import FrozenSet, Tuple

IST = datetime.timezone(datetime.timedelta(hours=5, minutes=30), name="IST")

REPO_ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
DEFAULT_SHADOW_DATA_ROOT = os.path.join(REPO_ROOT, "shadow_data", "p1")

SUPPORTED_INSTRUMENTS: Tuple[str, ...] = ("NIFTY", "SENSEX")

# NSE/BSE reference holidays (sample 2026 calendar; extend via config for live runs).
DEFAULT_MARKET_HOLIDAYS: FrozenSet[str] = frozenset(
    {
        "2026-01-26",  # Republic Day
        "2026-03-03",  # Holi
        "2026-03-26",  # Ram Navami
        "2026-03-31",  # Mahavir Jayanti
        "2026-04-03",  # Good Friday
        "2026-04-14",  # Dr. Ambedkar Jayanti
        "2026-05-01",  # Maharashtra Day
        "2026-05-28",  # Bakri Id
        "2026-06-26",  # Muharram
        "2026-09-14",  # Ganesh Chaturthi
        "2026-10-02",  # Mahatma Gandhi Jayanti
        "2026-10-20",  # Dussehra
        "2026-11-10",  # Diwali Balipratipada
        "2026-11-24",  # Guru Nanak Jayanti
        "2026-12-25",  # Christmas
    }
)


@dataclass(frozen=True)
class ThresholdCalibrationConfig:
    """Provisional, transparent thresholds for P1 regime classification.

    All bounds below are initial research proposals and MUST be calibrated
    after completing the 10-session screening experiment.
    """

    calibration_status: str = "PROVISIONAL_REQUIRES_10_SESSION_CALIBRATION"

    # Previous EOD Daily High-Low Range % of close (provisional; requires calibration)
    eod_range_pct_low_max: float = 0.60
    eod_range_pct_high_min: float = 1.40

    # Annualized Realized Volatility % (provisional; requires calibration)
    rv_pct_low_max: float = 10.0
    rv_pct_high_min: float = 20.0

    # Morning RV / EOD RV expansion ratio (provisional; requires calibration)
    rv_expansion_ratio_high_min: float = 1.50
    rv_contraction_ratio_low_max: float = 0.70

    # Opening gap magnitude % vs previous EOD close (provisional; requires calibration)
    gap_pct_low_max: float = 0.20
    gap_pct_high_min: float = 0.65

    # India VIX level & daily % change (optional; provisional; requires calibration)
    vix_low_max: float = 12.0
    vix_high_min: float = 18.0
    vix_surge_pct_high_min: float = 6.0

    # ATM IV % level & EOD-to-morning vol-point delta (optional; provisional; requires calibration)
    atm_iv_low_max: float = 11.0
    atm_iv_high_min: float = 20.0
    iv_expansion_pts_high_min: float = 1.50
    iv_contraction_pts_low_max: float = -1.50

    # Minimum independent volatility families (and raw metrics) required to avoid INSUFFICIENT DATA
    min_required_metrics: int = 2
    min_independent_families: int = 2

    # Annualization factor: 252 trading days * 375 market minutes (75 5-min or 125 3-min bars/day)
    trading_days_per_year: int = 252
    market_minutes_per_day: int = 375


@dataclass(frozen=True)
class ShadowObserverConfig:
    """Isolated runtime configuration for the P1 Shadow Observer."""

    instruments: Tuple[str, ...] = SUPPORTED_INSTRUMENTS
    data_root: str = DEFAULT_SHADOW_DATA_ROOT
    experiment_target_sessions: int = 10

    # Observation & RV calculation window boundaries (IST)
    # Morning snapshot window (09:20-09:30) is distinct from RV bar window (09:15-09:30).
    morning_window_start: datetime.time = datetime.time(9, 20, 0)
    morning_window_end: datetime.time = datetime.time(9, 30, 0)
    morning_rv_window_start: datetime.time = datetime.time(9, 15, 0)
    morning_rv_window_end: datetime.time = datetime.time(9, 30, 0)
    eod_window_start: datetime.time = datetime.time(15, 15, 0)
    eod_window_end: datetime.time = datetime.time(16, 0, 0)
    eod_rv_window_start: datetime.time = datetime.time(9, 15, 0)
    eod_rv_window_end: datetime.time = datetime.time(15, 30, 0)
    enforce_morning_window: bool = True
    enforce_eod_window: bool = True

    # Freshness and staleness limits
    max_eod_age_calendar_days: int = 5
    max_morning_staleness_sec: float = 300.0
    max_eod_staleness_sec: float = 86400.0 * 4

    # Trading calendar
    market_holidays: FrozenSet[str] = field(default_factory=lambda: DEFAULT_MARKET_HOLIDAYS)

    # Storage safety: forbid writing inside protected SwingPilot paths
    forbidden_write_prefixes: Tuple[str, ...] = (
        os.path.join(REPO_ROOT, "logs"),
        os.path.join(REPO_ROOT, "engines"),
        os.path.join(REPO_ROOT, "backups"),
    )

    # Live collection safety guard (remains False during offline development & Phase 1)
    allow_live_api: bool = False
    thresholds: ThresholdCalibrationConfig = field(default_factory=ThresholdCalibrationConfig)
```

### `shadow_observer/models.py`
```python
"""Independent data models and schemas for P1 Shadow Observer."""

from __future__ import annotations

import hashlib
import json
from dataclasses import asdict, dataclass, field
from typing import Any, Dict, List, Optional


REGIME_HIGH_VOL = "HIGH VOLATILITY"
REGIME_NORMAL_VOL = "NORMAL VOLATILITY"
REGIME_LOW_VOL = "LOW VOLATILITY"
REGIME_INSUFFICIENT = "INSUFFICIENT DATA"

VALID_REGIMES = (
    REGIME_HIGH_VOL,
    REGIME_NORMAL_VOL,
    REGIME_LOW_VOL,
    REGIME_INSUFFICIENT,
)

RESEARCH_DISCLAIMER = "RESEARCH_OBSERVATION_ONLY_NOT_A_TRADING_SIGNAL_OR_CE_PE_RECOMMENDATION"


@dataclass
class OHLCVBar:
    """Single OHLCV bar used to compute range and realized volatility."""

    timestamp_ist: str
    open: float
    high: float
    low: float
    close: float
    volume: Optional[float] = None


@dataclass
class FuturesContext:
    """Optional index futures context if reliably available."""

    symbol: str
    exchange: str
    close: float
    basis_points: Optional[float] = None
    basis_pct: Optional[float] = None
    volume: Optional[float] = None


@dataclass
class EODSnapshot:
    """Previous trading-day End-Of-Day market volatility snapshot."""

    instrument: str
    trading_date: str
    collected_at_ist: str
    source_timestamp_ist: Optional[str]
    index_open: float
    index_high: float
    index_low: float
    index_close: float
    daily_range_points: float
    daily_range_pct: float
    realized_vol_pct: Optional[float] = None
    rv_method: Optional[str] = None
    rv_bar_count: int = 0
    india_vix: Optional[float] = None
    india_vix_prev_close: Optional[float] = None
    india_vix_change: Optional[float] = None
    india_vix_change_pct: Optional[float] = None
    atm_strike: Optional[float] = None
    atm_iv_pct: Optional[float] = None
    expiry_date: Optional[str] = None
    dte: Optional[int] = None
    futures_context: Optional[FuturesContext] = None
    rv_window_start_ist: str = "09:15:00"
    rv_window_end_ist: str = "15:30:00"
    bars: List[OHLCVBar] = field(default_factory=list)
    provider_name: str = "offline"
    missing_optional_fields: List[str] = field(default_factory=list)
    raw_metadata: Dict[str, Any] = field(default_factory=dict)

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)

    def content_hash(self) -> str:
        payload = self.to_dict()
        payload.pop("collected_at_ist", None)
        encoded = json.dumps(payload, sort_keys=True, default=str).encode("utf-8")
        return hashlib.sha256(encoded).hexdigest()


@dataclass
class MorningSnapshot:
    """Next trading-day 9:20-9:30 AM IST morning volatility snapshot."""

    instrument: str
    trading_date: str
    prev_eod_date: str
    window_start_ist: str
    window_end_ist: str
    collected_at_ist: str
    source_timestamp_ist: Optional[str]
    open_price: float
    morning_high: float
    morning_low: float
    morning_price: float
    opening_gap_points: float
    opening_gap_pct: float
    initial_volume: Optional[float] = None
    volume_source: str = "unavailable"
    morning_realized_vol_pct: Optional[float] = None
    rv_bar_count: int = 0
    india_vix: Optional[float] = None
    india_vix_change_from_eod_pct: Optional[float] = None
    atm_strike: Optional[float] = None
    atm_ce_symbol: Optional[str] = None
    atm_pe_symbol: Optional[str] = None
    atm_ce_premium: Optional[float] = None
    atm_pe_premium: Optional[float] = None
    atm_straddle_premium: Optional[float] = None
    atm_straddle_pct_of_spot: Optional[float] = None
    atm_iv_pct: Optional[float] = None
    iv_change_from_eod_pts: Optional[float] = None
    iv_change_from_eod_pct: Optional[float] = None
    iv_direction: str = "UNAVAILABLE"
    expiry_date: Optional[str] = None
    dte: Optional[int] = None
    rv_window_start_ist: str = "09:15:00"
    rv_window_end_ist: str = "09:30:00"
    bars: List[OHLCVBar] = field(default_factory=list)
    provider_name: str = "offline"
    missing_optional_fields: List[str] = field(default_factory=list)
    raw_metadata: Dict[str, Any] = field(default_factory=dict)

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)

    def content_hash(self) -> str:
        payload = self.to_dict()
        payload.pop("collected_at_ist", None)
        encoded = json.dumps(payload, sort_keys=True, default=str).encode("utf-8")
        return hashlib.sha256(encoded).hexdigest()


@dataclass
class ValidationResult:
    """Outcome of data quality, OHLCV, calendar, and freshness checks."""

    is_valid: bool
    eligible_session: bool
    status_code: str
    errors: List[str] = field(default_factory=list)
    warnings: List[str] = field(default_factory=list)
    stale_fields: List[str] = field(default_factory=list)
    missing_optional_fields: List[str] = field(default_factory=list)

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)


@dataclass
class RuleEvaluation:
    """Transparent record of a single classification rule evaluation."""

    rule_id: str
    metric_name: str
    observed_value: Optional[float]
    threshold_summary: str
    vote: str  # HIGH | NORMAL | LOW | UNAVAILABLE
    family_id: str = ""
    requires_calibration: bool = True
    rationale: str = ""

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)


@dataclass
class FamilyEvaluation:
    """Consolidated vote for an independent volatility information family."""

    family_id: str
    vote: str  # HIGH | NORMAL | LOW | UNAVAILABLE
    contributing_rules: List[str] = field(default_factory=list)
    dependence_note: str = ""
    rationale: str = ""

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)


@dataclass
class ClassificationResult:
    """Transparent EOD-to-Morning volatility regime research classification."""

    instrument: str
    trading_date: str
    prev_eod_date: str
    regime: str
    confidence: str
    confidence_explanation: str = ""
    summary_reasons: List[str] = field(default_factory=list)
    available_metrics: List[str] = field(default_factory=list)
    missing_optional_metrics: List[str] = field(default_factory=list)
    rule_trace: List[RuleEvaluation] = field(default_factory=list)
    family_votes: List[FamilyEvaluation] = field(default_factory=list)
    independent_families_count: int = 0
    comparison_metrics: Dict[str, Any] = field(default_factory=dict)
    calibration_status: str = "PROVISIONAL_REQUIRES_10_SESSION_CALIBRATION"
    research_disclaimer: str = RESEARCH_DISCLAIMER

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)
```

### `shadow_observer/collectors.py`
```python
"""EOD and Morning snapshot collectors for P1 Shadow Observer."""

from __future__ import annotations

import datetime
from typing import List, Optional

from shadow_observer.config import IST, ShadowObserverConfig
from shadow_observer.metrics import (
    compute_annualized_realized_vol_pct,
    compute_bars_realized_vol_pct,
    compute_pct_change,
    is_finite_number,
    is_finite_positive,
)
from shadow_observer.models import EODSnapshot, FuturesContext, MorningSnapshot
from shadow_observer.providers import RawEODInput, RawMorningInput
from shadow_observer.validator import parse_ist_timestamp, parse_trade_date, validate_intraday_bars


class EODSnapshotCollector:
    """Builds a normalized EODSnapshot from offline RawEODInput."""

    def __init__(self, cfg: ShadowObserverConfig) -> None:
        self.cfg = cfg

    def collect(
        self,
        raw: RawEODInput,
        collected_at_ist: Optional[datetime.datetime] = None,
    ) -> EODSnapshot:
        now_ist = (collected_at_ist or datetime.datetime.now(IST)).astimezone(IST)
        missing_opt: List[str] = []

        if is_finite_number(raw.index_high) and is_finite_number(raw.index_low) and is_finite_positive(raw.index_close):
            range_pts = round(float(raw.index_high) - float(raw.index_low), 4)
            range_pct = round((range_pts / float(raw.index_close)) * 100.0, 4)
        else:
            range_pts = 0.0
            range_pct = 0.0

        rv_pct: Optional[float] = None
        rv_method: Optional[str] = None
        rv_bar_count = 0

        if raw.bars:
            bar_errors, bar_code = validate_intraday_bars(
                raw.bars,
                expected_date=parse_trade_date(raw.trading_date),
                window_start=self.cfg.eod_rv_window_start,
                window_end=self.cfg.eod_rv_window_end,
                snapshot_ts=parse_ist_timestamp(raw.source_timestamp_ist),
                label=f"EODBars({raw.instrument})",
            )
            rv_bar_count = len(raw.bars)
            if not bar_errors:
                rv_pct, rv_method = compute_bars_realized_vol_pct(
                    raw.bars,
                    market_minutes_per_day=self.cfg.thresholds.market_minutes_per_day,
                    trading_days_per_year=self.cfg.thresholds.trading_days_per_year,
                )
            else:
                rv_method = f"rejected_bars:{bar_code}"
        elif len(raw.prior_daily_closes) >= 3:
            rv_pct = compute_annualized_realized_vol_pct(
                raw.prior_daily_closes,
                bars_per_day=1.0,
                trading_days_per_year=self.cfg.thresholds.trading_days_per_year,
            )
            if rv_pct is not None:
                rv_method = "daily_close_log_return"
                rv_bar_count = len(raw.prior_daily_closes)

        if rv_pct is None:
            missing_opt.append("eod_realized_vol")

        vix_change: Optional[float] = None
        vix_change_pct: Optional[float] = None
        if raw.india_vix is None:
            missing_opt.append("india_vix")
        elif is_finite_positive(raw.india_vix) and is_finite_positive(raw.india_vix_prev_close):
            vix_change = round(float(raw.india_vix) - float(raw.india_vix_prev_close), 4)
            vix_change_pct = compute_pct_change(raw.india_vix, raw.india_vix_prev_close)

        if raw.atm_iv_pct is None:
            missing_opt.append("atm_iv")

        futures_ctx = raw.futures_context
        if futures_ctx is not None and is_finite_positive(raw.index_close) and is_finite_positive(futures_ctx.close):
            basis_pts = round(float(futures_ctx.close) - float(raw.index_close), 4)
            basis_pct = round((basis_pts / float(raw.index_close)) * 100.0, 4)
            futures_ctx = FuturesContext(
                symbol=futures_ctx.symbol,
                exchange=futures_ctx.exchange,
                close=float(futures_ctx.close),
                basis_points=basis_pts,
                basis_pct=basis_pct,
                volume=futures_ctx.volume,
            )
        elif futures_ctx is None:
            missing_opt.append("futures_context")

        return EODSnapshot(
            instrument=raw.instrument.upper(),
            trading_date=raw.trading_date,
            collected_at_ist=now_ist.isoformat(),
            source_timestamp_ist=raw.source_timestamp_ist,
            index_open=raw.index_open,
            index_high=raw.index_high,
            index_low=raw.index_low,
            index_close=raw.index_close,
            daily_range_points=range_pts,
            daily_range_pct=range_pct,
            realized_vol_pct=rv_pct,
            rv_method=rv_method,
            rv_bar_count=rv_bar_count,
            india_vix=raw.india_vix,
            india_vix_prev_close=raw.india_vix_prev_close,
            india_vix_change=vix_change,
            india_vix_change_pct=vix_change_pct,
            atm_strike=raw.atm_strike,
            atm_iv_pct=raw.atm_iv_pct,
            expiry_date=raw.expiry_date,
            dte=raw.dte,
            futures_context=futures_ctx,
            rv_window_start_ist=self.cfg.eod_rv_window_start.strftime("%H:%M:%S"),
            rv_window_end_ist=self.cfg.eod_rv_window_end.strftime("%H:%M:%S"),
            bars=list(raw.bars),
            provider_name=raw.provider_name,
            missing_optional_fields=missing_opt,
            raw_metadata=dict(raw.raw_metadata),
        )


class MorningSnapshotCollector:
    """Builds a normalized MorningSnapshot (09:20-09:30 IST) paired with previous EOD."""

    def __init__(self, cfg: ShadowObserverConfig) -> None:
        self.cfg = cfg

    def collect(
        self,
        raw: RawMorningInput,
        prev_eod: EODSnapshot,
        collected_at_ist: Optional[datetime.datetime] = None,
    ) -> MorningSnapshot:
        now_ist = (collected_at_ist or datetime.datetime.now(IST)).astimezone(IST)
        missing_opt: List[str] = []

        if is_finite_positive(raw.open_price) and is_finite_positive(prev_eod.index_close):
            gap_pts = round(float(raw.open_price) - float(prev_eod.index_close), 4)
            gap_pct = round((gap_pts / float(prev_eod.index_close)) * 100.0, 4)
        else:
            gap_pts = 0.0
            gap_pct = 0.0

        init_vol: Optional[float] = None
        vol_src = "unavailable"
        if is_finite_positive(raw.index_volume):
            init_vol = float(raw.index_volume)
            vol_src = "index_spot"
        elif is_finite_positive(raw.futures_or_option_volume):
            init_vol = float(raw.futures_or_option_volume)
            vol_src = "futures_or_atm_option"
        elif is_finite_number(raw.index_volume) and float(raw.index_volume) < 0:
            init_vol = float(raw.index_volume)
            vol_src = "invalid_index_volume"
        else:
            missing_opt.append("initial_volume")

        morning_rv: Optional[float] = None
        rv_bar_count = 0
        if raw.bars:
            bar_errors, _ = validate_intraday_bars(
                raw.bars,
                expected_date=parse_trade_date(raw.trading_date),
                window_start=self.cfg.morning_rv_window_start,
                window_end=self.cfg.morning_rv_window_end,
                snapshot_ts=parse_ist_timestamp(raw.source_timestamp_ist),
                label=f"MorningBars({raw.instrument})",
            )
            rv_bar_count = len(raw.bars)
            if not bar_errors:
                morning_rv, _ = compute_bars_realized_vol_pct(
                    raw.bars,
                    market_minutes_per_day=self.cfg.thresholds.market_minutes_per_day,
                    trading_days_per_year=self.cfg.thresholds.trading_days_per_year,
                )
        if morning_rv is None:
            missing_opt.append("morning_realized_vol")

        vix_chg_from_eod_pct: Optional[float] = None
        if raw.india_vix is None:
            missing_opt.append("india_vix")
        elif is_finite_positive(raw.india_vix) and is_finite_positive(prev_eod.india_vix):
            vix_chg_from_eod_pct = compute_pct_change(raw.india_vix, prev_eod.india_vix)

        straddle_prem: Optional[float] = None
        straddle_pct: Optional[float] = None
        if is_finite_positive(raw.atm_ce_premium) and is_finite_positive(raw.atm_pe_premium):
            straddle_prem = round(float(raw.atm_ce_premium) + float(raw.atm_pe_premium), 4)
            if is_finite_positive(raw.morning_price):
                straddle_pct = round((straddle_prem / float(raw.morning_price)) * 100.0, 4)
        else:
            missing_opt.append("atm_straddle_premium")

        iv_chg_pts: Optional[float] = None
        iv_chg_pct: Optional[float] = None
        iv_dir = "UNAVAILABLE"
        if raw.atm_iv_pct is None:
            missing_opt.append("atm_iv")
        elif is_finite_positive(raw.atm_iv_pct) and is_finite_positive(prev_eod.atm_iv_pct):
            iv_chg_pts = round(float(raw.atm_iv_pct) - float(prev_eod.atm_iv_pct), 4)
            iv_chg_pct = compute_pct_change(raw.atm_iv_pct, prev_eod.atm_iv_pct)
            if iv_chg_pts >= 0.25:
                iv_dir = "EXPANDING"
            elif iv_chg_pts <= -0.25:
                iv_dir = "CONTRACTING"
            else:
                iv_dir = "UNCHANGED"

        return MorningSnapshot(
            instrument=raw.instrument.upper(),
            trading_date=raw.trading_date,
            prev_eod_date=prev_eod.trading_date,
            window_start_ist=self.cfg.morning_window_start.strftime("%H:%M:%S"),
            window_end_ist=self.cfg.morning_window_end.strftime("%H:%M:%S"),
            collected_at_ist=now_ist.isoformat(),
            source_timestamp_ist=raw.source_timestamp_ist,
            open_price=raw.open_price,
            morning_high=raw.morning_high,
            morning_low=raw.morning_low,
            morning_price=raw.morning_price,
            opening_gap_points=gap_pts,
            opening_gap_pct=gap_pct,
            initial_volume=init_vol,
            volume_source=vol_src,
            morning_realized_vol_pct=morning_rv,
            rv_bar_count=rv_bar_count,
            india_vix=raw.india_vix,
            india_vix_change_from_eod_pct=vix_chg_from_eod_pct,
            atm_strike=raw.atm_strike,
            atm_ce_symbol=raw.atm_ce_symbol,
            atm_pe_symbol=raw.atm_pe_symbol,
            atm_ce_premium=raw.atm_ce_premium,
            atm_pe_premium=raw.atm_pe_premium,
            atm_straddle_premium=straddle_prem,
            atm_straddle_pct_of_spot=straddle_pct,
            atm_iv_pct=raw.atm_iv_pct,
            iv_change_from_eod_pts=iv_chg_pts,
            iv_change_from_eod_pct=iv_chg_pct,
            iv_direction=iv_dir,
            expiry_date=raw.expiry_date,
            dte=raw.dte,
            rv_window_start_ist=self.cfg.morning_rv_window_start.strftime("%H:%M:%S"),
            rv_window_end_ist=self.cfg.morning_rv_window_end.strftime("%H:%M:%S"),
            bars=list(raw.bars),
            provider_name=raw.provider_name,
            missing_optional_fields=missing_opt,
            raw_metadata=dict(raw.raw_metadata),
        )
```

### `shadow_observer/validator.py`
```python
"""Data validation, trading calendar, OHLCV sanity, bar-window, and freshness checks."""

from __future__ import annotations

import datetime
from typing import List, Optional, Sequence, Tuple

from shadow_observer.config import IST, ShadowObserverConfig
from shadow_observer.metrics import is_finite_number, is_finite_positive
from shadow_observer.models import EODSnapshot, MorningSnapshot, OHLCVBar, ValidationResult


def parse_ist_timestamp(raw: Optional[str]) -> Optional[datetime.datetime]:
    """Parses an ISO-8601 timestamp string into an IST-aware datetime, or None if invalid/missing."""
    if raw is None:
        return None
    text = str(raw).strip()
    if not text:
        return None
    try:
        iso_text = text[:-1] + "+00:00" if text.endswith("Z") else text
        dt = datetime.datetime.fromisoformat(iso_text)
        if dt.tzinfo is None:
            return dt.replace(tzinfo=IST)
        return dt.astimezone(IST)
    except ValueError:
        return None


def parse_trade_date(raw: Optional[str]) -> Optional[datetime.date]:
    """Parses YYYY-MM-DD into a datetime.date, or None."""
    if not raw:
        return None
    try:
        return datetime.date.fromisoformat(str(raw).strip())
    except ValueError:
        return None


def is_trading_day(trade_date: datetime.date, cfg: ShadowObserverConfig) -> Tuple[bool, str]:
    """Checks whether trade_date is a regular weekday and not a configured market holiday."""
    if trade_date.weekday() >= 5:
        day_name = trade_date.strftime("%A")
        return False, f"WEEKEND_{day_name.upper()}"
    if trade_date.isoformat() in cfg.market_holidays:
        return False, "MARKET_HOLIDAY"
    return True, "ELIGIBLE_TRADING_DAY"


def validate_ohlcv_values(
    open_p: object,
    high_p: object,
    low_p: object,
    close_p: object,
    volume: Optional[object] = None,
    label: str = "snapshot",
) -> List[str]:
    """Validates OHLC invariants and non-negative finite volume."""
    errors: List[str] = []
    for name, val in (("open", open_p), ("high", high_p), ("low", low_p), ("close", close_p)):
        if not is_finite_positive(val):
            errors.append(f"{label}: invalid {name}={val!r} (must be finite > 0)")

    if not errors:
        o, h, l, c = float(open_p), float(high_p), float(low_p), float(close_p)
        if h < l:
            errors.append(f"{label}: high ({h}) < low ({l})")
        if h < max(o, c):
            errors.append(f"{label}: high ({h}) < max(open={o}, close={c})")
        if l > min(o, c):
            errors.append(f"{label}: low ({l}) > min(open={o}, close={c})")

    if volume is not None:
        if not is_finite_number(volume) or float(volume) < 0.0:
            errors.append(f"{label}: invalid volume={volume!r} (must be finite >= 0)")
    return errors


def validate_intraday_bars(
    bars: Sequence[OHLCVBar],
    expected_date: Optional[datetime.date] = None,
    window_start: Optional[datetime.time] = None,
    window_end: Optional[datetime.time] = None,
    snapshot_ts: Optional[datetime.datetime] = None,
    label: str = "bars",
) -> Tuple[List[str], Optional[str]]:
    """Validates intraday OHLCV bars for timestamp, date, ordering, duplicates, window, and OHLCV sanity."""
    errors: List[str] = []
    codes: List[str] = []
    prev_ts: Optional[datetime.datetime] = None

    for idx, bar in enumerate(bars):
        ts = parse_ist_timestamp(bar.timestamp_ist)
        if ts is None:
            errors.append(f"{label}[{idx}]: missing or invalid timestamp_ist={bar.timestamp_ist!r}")
            codes.append("MISSING_TIMESTAMP")
        else:
            if expected_date is not None and ts.date() != expected_date:
                errors.append(
                    f"{label}[{idx}]: bar date {ts.date().isoformat()} != trading_date {expected_date.isoformat()}"
                )
                codes.append("BAR_DATE_MISMATCH")
            if window_start is not None and window_end is not None:
                t_ist = ts.time()
                if not (window_start <= t_ist <= window_end):
                    errors.append(
                        f"{label}[{idx}]: bar time {t_ist.strftime('%H:%M:%S')} IST outside "
                        f"[{window_start.strftime('%H:%M:%S')}, {window_end.strftime('%H:%M:%S')}] IST"
                    )
                    codes.append("OUTSIDE_BAR_WINDOW")
            if snapshot_ts is not None and ts > snapshot_ts:
                errors.append(
                    f"{label}[{idx}]: bar timestamp {ts.isoformat()} exceeds snapshot timestamp {snapshot_ts.isoformat()}"
                )
                codes.append("OUTSIDE_BAR_WINDOW")
            if prev_ts is not None:
                if ts == prev_ts:
                    errors.append(f"{label}[{idx}]: duplicate bar timestamp {ts.isoformat()}")
                    codes.append("DUPLICATE_BAR_TIMESTAMP")
                elif ts < prev_ts:
                    errors.append(
                        f"{label}[{idx}]: out-of-order bar timestamp {ts.isoformat()} < {prev_ts.isoformat()}"
                    )
                    codes.append("OUT_OF_ORDER_BARS")
            prev_ts = ts

        ohlcv_errs = validate_ohlcv_values(
            bar.open,
            bar.high,
            bar.low,
            bar.close,
            volume=bar.volume,
            label=f"{label}[{idx}]",
        )
        if ohlcv_errs:
            errors.extend(ohlcv_errs)
            codes.append("INVALID_BAR_OHLCV")

    return errors, (codes[0] if codes else None)


def validate_bars(bars: Sequence[OHLCVBar], label: str = "bars") -> List[str]:
    """Backward-compatible wrapper returning bar validation error messages."""
    errs, _ = validate_intraday_bars(bars, label=label)
    return errs


def validate_eod_snapshot(
    snapshot: Optional[EODSnapshot],
    cfg: ShadowObserverConfig,
    reference_now_ist: Optional[datetime.datetime] = None,
) -> ValidationResult:
    """Validates an EOD snapshot including close window, age freshness, OHLCV, and intraday bars."""
    if snapshot is None:
        return ValidationResult(
            is_valid=False,
            eligible_session=False,
            status_code="MISSING_EOD_SNAPSHOT",
            errors=["EOD snapshot is missing"],
        )

    errors: List[str] = []
    warnings: List[str] = []
    stale_fields: List[str] = []
    bar_code: Optional[str] = None
    window_violation = False
    ts_missing = False

    if snapshot.instrument not in cfg.instruments:
        errors.append(f"Unsupported instrument: {snapshot.instrument!r}")

    eod_dt = parse_trade_date(snapshot.trading_date)
    if eod_dt is None:
        errors.append(f"Invalid EOD trading_date: {snapshot.trading_date!r}")
        return ValidationResult(
            is_valid=False,
            eligible_session=False,
            status_code="INVALID_DATE",
            errors=errors,
        )

    eligible, cal_reason = is_trading_day(eod_dt, cfg)
    if not eligible:
        return ValidationResult(
            is_valid=False,
            eligible_session=False,
            status_code=cal_reason,
            errors=[f"EOD date {snapshot.trading_date} is a non-trading day ({cal_reason})"],
        )

    src_ts = parse_ist_timestamp(snapshot.source_timestamp_ist)
    if src_ts is None:
        ts_missing = True
        errors.append("EOD snapshot missing valid source_timestamp_ist")
    else:
        if src_ts.date() != eod_dt:
            errors.append(
                f"EOD source_timestamp_ist date ({src_ts.date().isoformat()}) != trading_date ({snapshot.trading_date})"
            )
        if cfg.enforce_eod_window:
            t_ist = src_ts.time()
            if not (cfg.eod_window_start <= t_ist <= cfg.eod_window_end):
                window_violation = True
                errors.append(
                    f"EOD snapshot timestamp {t_ist.strftime('%H:%M:%S')} IST outside "
                    f"{cfg.eod_window_start.strftime('%H:%M')}-{cfg.eod_window_end.strftime('%H:%M')} IST window"
                )
        if reference_now_ist is not None:
            age_sec = (reference_now_ist.astimezone(IST) - src_ts).total_seconds()
            if age_sec < -60.0:
                errors.append(f"EOD source_timestamp_ist is in the future relative to reference clock ({age_sec:.1f}s)")
            elif age_sec > cfg.max_eod_staleness_sec:
                stale_fields.append("eod_source_timestamp")
                errors.append(
                    f"EOD snapshot is stale ({age_sec:.1f}s > max {cfg.max_eod_staleness_sec:.1f}s)"
                )

    errors.extend(
        validate_ohlcv_values(
            snapshot.index_open,
            snapshot.index_high,
            snapshot.index_low,
            snapshot.index_close,
            label=f"EOD({snapshot.instrument})",
        )
    )

    if snapshot.bars:
        bar_errs, bar_code = validate_intraday_bars(
            snapshot.bars,
            expected_date=eod_dt,
            window_start=cfg.eod_rv_window_start,
            window_end=cfg.eod_rv_window_end,
            snapshot_ts=src_ts,
            label=f"EODBars({snapshot.instrument})",
        )
        errors.extend(bar_errs)

    if snapshot.realized_vol_pct is not None and (
        not is_finite_number(snapshot.realized_vol_pct) or snapshot.realized_vol_pct < 0.0
    ):
        errors.append(f"Invalid EOD realized_vol_pct={snapshot.realized_vol_pct!r}")

    if snapshot.india_vix is not None and not is_finite_positive(snapshot.india_vix):
        errors.append(f"Invalid EOD india_vix={snapshot.india_vix!r}")

    if snapshot.atm_iv_pct is not None and not is_finite_positive(snapshot.atm_iv_pct):
        errors.append(f"Invalid EOD atm_iv_pct={snapshot.atm_iv_pct!r}")

    if snapshot.india_vix is None:
        warnings.append("India VIX unavailable at EOD")
    if snapshot.atm_iv_pct is None:
        warnings.append("ATM IV unavailable at EOD")

    if not errors:
        status = "VALID"
    elif ts_missing:
        status = "MISSING_TIMESTAMP"
    elif stale_fields:
        status = "STALE_DATA"
    elif bar_code is not None:
        status = bar_code
    elif window_violation:
        status = "OUTSIDE_EOD_WINDOW"
    else:
        status = "INVALID_EOD_DATA"

    return ValidationResult(
        is_valid=not errors,
        eligible_session=True,
        status_code=status,
        errors=errors,
        warnings=warnings,
        stale_fields=stale_fields,
        missing_optional_fields=list(snapshot.missing_optional_fields),
    )


def validate_session_pair(
    eod: Optional[EODSnapshot],
    morning: Optional[MorningSnapshot],
    cfg: ShadowObserverConfig,
    reference_now_ist: Optional[datetime.datetime] = None,
) -> ValidationResult:
    """Validates paired EOD + Morning snapshots for calendar eligibility, EOD/morning freshness, bars, and OHLCV."""
    if morning is None:
        return ValidationResult(
            is_valid=False,
            eligible_session=False,
            status_code="MISSING_MORNING_SNAPSHOT",
            errors=["Morning snapshot is missing"],
        )

    m_date = parse_trade_date(morning.trading_date)
    if m_date is None:
        return ValidationResult(
            is_valid=False,
            eligible_session=False,
            status_code="INVALID_DATE",
            errors=[f"Invalid morning trading_date: {morning.trading_date!r}"],
        )

    eligible, cal_reason = is_trading_day(m_date, cfg)
    if not eligible:
        return ValidationResult(
            is_valid=False,
            eligible_session=False,
            status_code=cal_reason,
            errors=[f"Morning date {morning.trading_date} is a non-trading day ({cal_reason})"],
        )

    # Pass reference_now_ist so EOD timestamp freshness is enforced during morning session validation (P1 fix).
    eod_val = validate_eod_snapshot(eod, cfg, reference_now_ist=reference_now_ist)
    if not eod_val.is_valid:
        return ValidationResult(
            is_valid=False,
            eligible_session=eod_val.eligible_session,
            status_code=eod_val.status_code,
            errors=list(eod_val.errors),
            warnings=list(eod_val.warnings),
            stale_fields=list(eod_val.stale_fields),
            missing_optional_fields=list(eod_val.missing_optional_fields),
        )

    assert eod is not None
    errors: List[str] = []
    warnings: List[str] = list(eod_val.warnings)
    stale_fields: List[str] = []
    bar_code: Optional[str] = None

    if morning.instrument != eod.instrument:
        errors.append(f"Instrument mismatch: EOD={eod.instrument} vs Morning={morning.instrument}")

    e_date = parse_trade_date(eod.trading_date)
    if e_date is not None:
        day_gap = (m_date - e_date).days
        if day_gap <= 0:
            errors.append(
                f"Morning trading_date ({morning.trading_date}) must be strictly after EOD date ({eod.trading_date})"
            )
        elif day_gap > cfg.max_eod_age_calendar_days:
            stale_fields.append("eod_calendar_gap")
            errors.append(
                f"Previous EOD snapshot too old ({day_gap} calendar days > max {cfg.max_eod_age_calendar_days})"
            )

    m_ts = parse_ist_timestamp(morning.source_timestamp_ist)
    if m_ts is None:
        errors.append("Morning snapshot missing valid source_timestamp_ist")
    else:
        if m_ts.date() != m_date:
            errors.append(
                f"Morning source_timestamp_ist date ({m_ts.date().isoformat()}) != trading_date ({morning.trading_date})"
            )
        if cfg.enforce_morning_window:
            t_ist = m_ts.time()
            if not (cfg.morning_window_start <= t_ist <= cfg.morning_window_end):
                errors.append(
                    f"Morning snapshot timestamp {t_ist.strftime('%H:%M:%S')} IST outside "
                    f"{cfg.morning_window_start.strftime('%H:%M')}-{cfg.morning_window_end.strftime('%H:%M')} IST window"
                )
        if reference_now_ist is not None:
            age_sec = (reference_now_ist.astimezone(IST) - m_ts).total_seconds()
            if age_sec < -60.0:
                errors.append(f"Morning timestamp is in the future ({age_sec:.1f}s)")
            elif age_sec > cfg.max_morning_staleness_sec:
                stale_fields.append("morning_source_timestamp")
                errors.append(
                    f"Morning snapshot is stale ({age_sec:.1f}s > max {cfg.max_morning_staleness_sec:.1f}s)"
                )

    errors.extend(
        validate_ohlcv_values(
            morning.open_price,
            morning.morning_high,
            morning.morning_low,
            morning.morning_price,
            volume=morning.initial_volume,
            label=f"Morning({morning.instrument})",
        )
    )

    if morning.bars:
        bar_errs, bar_code = validate_intraday_bars(
            morning.bars,
            expected_date=m_date,
            window_start=cfg.morning_rv_window_start,
            window_end=cfg.morning_rv_window_end,
            snapshot_ts=m_ts,
            label=f"MorningBars({morning.instrument})",
        )
        errors.extend(bar_errs)

    if morning.morning_realized_vol_pct is not None and (
        not is_finite_number(morning.morning_realized_vol_pct) or morning.morning_realized_vol_pct < 0.0
    ):
        errors.append(f"Invalid morning_realized_vol_pct={morning.morning_realized_vol_pct!r}")

    if morning.india_vix is not None and not is_finite_positive(morning.india_vix):
        errors.append(f"Invalid morning india_vix={morning.india_vix!r}")
    if morning.atm_iv_pct is not None and not is_finite_positive(morning.atm_iv_pct):
        errors.append(f"Invalid morning atm_iv_pct={morning.atm_iv_pct!r}")
    if morning.atm_ce_premium is not None and not is_finite_positive(morning.atm_ce_premium):
        errors.append(f"Invalid atm_ce_premium={morning.atm_ce_premium!r}")
    if morning.atm_pe_premium is not None and not is_finite_positive(morning.atm_pe_premium):
        errors.append(f"Invalid atm_pe_premium={morning.atm_pe_premium!r}")

    if morning.india_vix is None:
        warnings.append("India VIX unavailable in morning window")
    if morning.atm_iv_pct is None:
        warnings.append("ATM IV unavailable in morning window")
    if morning.initial_volume is None:
        warnings.append("Morning volume unavailable (index spot feeds often omit volume)")

    if errors:
        if any("missing valid source_timestamp_ist" in e.lower() for e in errors) or bar_code == "MISSING_TIMESTAMP":
            code = "MISSING_TIMESTAMP"
        elif stale_fields:
            code = "STALE_DATA"
        elif bar_code is not None:
            code = bar_code
        elif any("outside" in e.lower() and "window" in e.lower() for e in errors):
            code = "OUTSIDE_OBSERVATION_WINDOW"
        elif any("invalid" in e.lower() or "high (" in e.lower() or "low (" in e.lower() for e in errors):
            code = "INVALID_OHLCV"
        else:
            code = "VALIDATION_FAILED"
    else:
        code = "VALID"

    combined_missing = sorted(set(eod_val.missing_optional_fields) | set(morning.missing_optional_fields))
    return ValidationResult(
        is_valid=not errors,
        eligible_session=True,
        status_code=code,
        errors=errors,
        warnings=warnings,
        stale_fields=stale_fields,
        missing_optional_fields=combined_missing,
    )
```

### `shadow_observer/classifier.py`
```python
"""Transparent, rule-based EOD-to-Morning volatility context classifier.

Accounts for statistical/mathematical dependence between correlated rules:
  - Family 1 (EOD_PRICE_VOLATILITY): R1 (Daily Range %) + R2 (EOD Realized Vol %)
  - Family 2 (OPENING_GAP): R3 (|Opening Gap %|)
  - Family 3 (MORNING_INTRADAY_VOL): R4 (Morning RV %) + R5 (Morning/EOD RV Ratio)
  - Family 4 (INDIA_VIX): R6 (India VIX level / surge %)
  - Family 5 (ATM_IV): R7 (ATM IV % / EOD-to-Morning shift)
"""

from __future__ import annotations

from typing import Any, Dict, List, Optional

from shadow_observer.config import ShadowObserverConfig, ThresholdCalibrationConfig
from shadow_observer.metrics import is_finite_number
from shadow_observer.models import (
    REGIME_HIGH_VOL,
    REGIME_INSUFFICIENT,
    REGIME_LOW_VOL,
    REGIME_NORMAL_VOL,
    RESEARCH_DISCLAIMER,
    ClassificationResult,
    EODSnapshot,
    FamilyEvaluation,
    MorningSnapshot,
    RuleEvaluation,
    ValidationResult,
)

_VOTE_SCORE = {"LOW": -1.0, "NORMAL": 0.0, "HIGH": 1.0}


def _evaluate_band(
    rule_id: str,
    metric_name: str,
    family_id: str,
    value: Optional[float],
    low_max: float,
    high_min: float,
    unit: str,
    rationale: str,
) -> RuleEvaluation:
    """Evaluates a value against [low_max, high_min] bands uniformly."""
    thresh = f"LOW < {low_max}{unit}; NORMAL [{low_max}{unit}, {high_min}{unit}); HIGH >= {high_min}{unit}"
    if value is None or not is_finite_number(value):
        return RuleEvaluation(
            rule_id=rule_id,
            metric_name=metric_name,
            observed_value=None,
            threshold_summary=thresh,
            vote="UNAVAILABLE",
            family_id=family_id,
            requires_calibration=True,
            rationale=rationale,
        )
    v = float(value)
    if v >= high_min:
        vote = "HIGH"
    elif v < low_max:
        vote = "LOW"
    else:
        vote = "NORMAL"
    return RuleEvaluation(
        rule_id=rule_id,
        metric_name=metric_name,
        observed_value=round(v, 4),
        threshold_summary=thresh,
        vote=vote,
        family_id=family_id,
        requires_calibration=True,
        rationale=rationale,
    )


def _consolidate_eod_family(r1: RuleEvaluation, r2: RuleEvaluation) -> FamilyEvaluation:
    """Consolidates correlated EOD price-volatility rules (R1 range % + R2 RV %) into 1 vote."""
    avail = [r for r in (r1, r2) if r.vote != "UNAVAILABLE"]
    if not avail:
        return FamilyEvaluation(
            family_id="EOD_PRICE_VOLATILITY",
            vote="UNAVAILABLE",
            contributing_rules=[],
            dependence_note="R1 and R2 both measure prior-day price volatility; neither available.",
            rationale="Unavailable.",
        )
    if len(avail) == 1:
        only = avail[0]
        return FamilyEvaluation(
            family_id="EOD_PRICE_VOLATILITY",
            vote=only.vote,
            contributing_rules=[only.rule_id],
            dependence_note="Single available rule in EOD_PRICE_VOLATILITY family (weight=1 family).",
            rationale=f"Consolidated from {only.rule_id}={only.vote}.",
        )
    mean_score = sum(_VOTE_SCORE[r.vote] for r in avail) / len(avail)
    if mean_score >= 0.5:
        vote = "HIGH"
    elif mean_score <= -0.5:
        vote = "LOW"
    else:
        vote = "NORMAL"
    note = (
        "R1 (range %) and R2 (EOD RV %) are correlated prior-day volatility measures; "
        f"consolidated into 1 independent family vote (R1={r1.vote}, R2={r2.vote}, mean_score={mean_score:+.2f})."
    )
    return FamilyEvaluation(
        family_id="EOD_PRICE_VOLATILITY",
        vote=vote,
        contributing_rules=[r1.rule_id, r2.rule_id],
        dependence_note=note,
        rationale=f"EOD price volatility consolidated to {vote}.",
    )


def _consolidate_morning_rv_family(r4: RuleEvaluation, r5: RuleEvaluation) -> FamilyEvaluation:
    """Consolidates mathematically dependent R4 (Morning RV) and R5 (Morning/EOD RV Ratio) into 1 vote."""
    if r4.vote == "UNAVAILABLE":
        return FamilyEvaluation(
            family_id="MORNING_INTRADAY_VOL",
            vote="UNAVAILABLE",
            contributing_rules=[],
            dependence_note="R5 (Morning/EOD RV ratio) depends mathematically on R4 (Morning RV); unavailable without R4.",
            rationale="Unavailable without Morning RV (R4).",
        )
    if r5.vote == "UNAVAILABLE":
        return FamilyEvaluation(
            family_id="MORNING_INTRADAY_VOL",
            vote=r4.vote,
            contributing_rules=[r4.rule_id],
            dependence_note="Morning RV (R4) without EOD RV ratio (R5); weight=1 family.",
            rationale=f"Consolidated from R4={r4.vote}.",
        )

    # R4 sets absolute morning RV regime; R5 acts as a non-double-counted relative-expansion modifier.
    if r4.vote == "HIGH":
        vote = "HIGH"
    elif r4.vote == "NORMAL" and r5.vote == "HIGH":
        vote = "HIGH"
    elif r4.vote == "LOW" and r5.vote == "HIGH":
        vote = "NORMAL"
    else:
        vote = r4.vote

    note = (
        f"R5=R4/R2 is mathematically dependent on R4; consolidated into 1 family vote "
        f"(R4={r4.vote}, R5_modifier={r5.vote} -> {vote})."
    )
    return FamilyEvaluation(
        family_id="MORNING_INTRADAY_VOL",
        vote=vote,
        contributing_rules=[r4.rule_id, r5.rule_id],
        dependence_note=note,
        rationale=f"Morning intraday volatility consolidated to {vote}.",
    )


class VolatilityClassifier:
    """Classifies morning volatility context relative to previous EOD conditions."""

    def __init__(self, cfg: ShadowObserverConfig) -> None:
        self.cfg = cfg
        self.t: ThresholdCalibrationConfig = cfg.thresholds

    def classify(
        self,
        eod: Optional[EODSnapshot],
        morning: Optional[MorningSnapshot],
        validation: ValidationResult,
    ) -> ClassificationResult:
        instrument = (
            morning.instrument
            if morning is not None
            else (eod.instrument if eod is not None else "UNKNOWN")
        )
        m_date = morning.trading_date if morning is not None else "UNKNOWN"
        e_date = eod.trading_date if eod is not None else "UNKNOWN"

        if not validation.is_valid or not validation.eligible_session or eod is None or morning is None:
            return ClassificationResult(
                instrument=instrument,
                trading_date=m_date,
                prev_eod_date=e_date,
                regime=REGIME_INSUFFICIENT,
                confidence="NONE",
                confidence_explanation=f"Validation gate failed ({validation.status_code}); no regime classified.",
                summary_reasons=[f"Validation gate failed ({validation.status_code})"] + list(validation.errors),
                available_metrics=[],
                missing_optional_metrics=list(validation.missing_optional_fields),
                rule_trace=[],
                family_votes=[],
                independent_families_count=0,
                comparison_metrics={},
                calibration_status=self.t.calibration_status,
                research_disclaimer=RESEARCH_DISCLAIMER,
            )

        # 1. Evaluate R1-R7 transparently
        r1 = _evaluate_band(
            rule_id="R1_EOD_RANGE_PCT",
            metric_name="eod_daily_range_pct",
            family_id="EOD_PRICE_VOLATILITY",
            value=eod.daily_range_pct,
            low_max=self.t.eod_range_pct_low_max,
            high_min=self.t.eod_range_pct_high_min,
            unit="%",
            rationale="Provisional index daily high-low range band; requires 10-session empirical calibration.",
        )
        r2 = _evaluate_band(
            rule_id="R2_EOD_RV_PCT",
            metric_name="eod_realized_vol_pct",
            family_id="EOD_PRICE_VOLATILITY",
            value=eod.realized_vol_pct,
            low_max=self.t.rv_pct_low_max,
            high_min=self.t.rv_pct_high_min,
            unit="%",
            rationale="Provisional annualized EOD realized vol band; requires 10-session calibration.",
        )
        r3 = _evaluate_band(
            rule_id="R3_OPENING_GAP_ABS_PCT",
            metric_name="abs_opening_gap_pct",
            family_id="OPENING_GAP",
            value=abs(float(morning.opening_gap_pct)),
            low_max=self.t.gap_pct_low_max,
            high_min=self.t.gap_pct_high_min,
            unit="%",
            rationale="Provisional overnight gap magnitude vs previous EOD close; requires calibration.",
        )
        r4 = _evaluate_band(
            rule_id="R4_MORNING_RV_PCT",
            metric_name="morning_realized_vol_pct",
            family_id="MORNING_INTRADAY_VOL",
            value=morning.morning_realized_vol_pct,
            low_max=self.t.rv_pct_low_max,
            high_min=self.t.rv_pct_high_min,
            unit="%",
            rationale="Provisional 09:15-09:30 IST annualized realized vol band; sensitive to short window noise.",
        )
        rv_ratio: Optional[float] = None
        if (
            eod.realized_vol_pct is not None
            and eod.realized_vol_pct > 0
            and morning.morning_realized_vol_pct is not None
        ):
            rv_ratio = round(morning.morning_realized_vol_pct / eod.realized_vol_pct, 4)
        r5 = _evaluate_band(
            rule_id="R5_RV_MORNING_TO_EOD_RATIO",
            metric_name="rv_morning_to_eod_ratio",
            family_id="MORNING_INTRADAY_VOL",
            value=rv_ratio,
            low_max=self.t.rv_contraction_ratio_low_max,
            high_min=self.t.rv_expansion_ratio_high_min,
            unit="x",
            rationale="Morning-to-EOD RV ratio (mathematically dependent on R4/R2); modifier in MORNING_INTRADAY_VOL family.",
        )

        vix_val = morning.india_vix if morning.india_vix is not None else eod.india_vix
        r6 = _evaluate_band(
            rule_id="R6_INDIA_VIX_LEVEL",
            metric_name="india_vix",
            family_id="INDIA_VIX",
            value=vix_val,
            low_max=self.t.vix_low_max,
            high_min=self.t.vix_high_min,
            unit="",
            rationale="Provisional India VIX regime band; optional when feed omits VIX.",
        )
        if (
            r6.vote != "HIGH"
            and morning.india_vix_change_from_eod_pct is not None
            and morning.india_vix_change_from_eod_pct >= self.t.vix_surge_pct_high_min
        ):
            r6 = RuleEvaluation(
                rule_id="R6_INDIA_VIX_LEVEL",
                metric_name="india_vix",
                observed_value=r6.observed_value,
                threshold_summary=f"{r6.threshold_summary}; or VIX surge >= +{self.t.vix_surge_pct_high_min}%",
                vote="HIGH",
                family_id="INDIA_VIX",
                requires_calibration=True,
                rationale=f"India VIX surged +{morning.india_vix_change_from_eod_pct:.2f}% from EOD.",
            )

        iv_val = morning.atm_iv_pct if morning.atm_iv_pct is not None else eod.atm_iv_pct
        r7 = _evaluate_band(
            rule_id="R7_ATM_IV_PCT",
            metric_name="atm_iv_pct",
            family_id="ATM_IV",
            value=iv_val,
            low_max=self.t.atm_iv_low_max,
            high_min=self.t.atm_iv_high_min,
            unit="%",
            rationale="Provisional ATM IV band; optional when option-chain IV is unavailable.",
        )
        if r7.vote != "HIGH" and morning.iv_change_from_eod_pts is not None:
            if morning.iv_change_from_eod_pts >= self.t.iv_expansion_pts_high_min:
                r7 = RuleEvaluation(
                    rule_id="R7_ATM_IV_PCT",
                    metric_name="atm_iv_pct",
                    observed_value=r7.observed_value,
                    threshold_summary=f"{r7.threshold_summary}; or IV expansion >= +{self.t.iv_expansion_pts_high_min} pts",
                    vote="HIGH",
                    family_id="ATM_IV",
                    requires_calibration=True,
                    rationale=f"ATM IV expanded +{morning.iv_change_from_eod_pts:.2f} vol pts vs EOD.",
                )
            elif (
                r7.vote == "NORMAL"
                and morning.iv_change_from_eod_pts <= self.t.iv_contraction_pts_low_max
            ):
                r7 = RuleEvaluation(
                    rule_id="R7_ATM_IV_PCT",
                    metric_name="atm_iv_pct",
                    observed_value=r7.observed_value,
                    threshold_summary=f"{r7.threshold_summary}; or IV contraction <= {self.t.iv_contraction_pts_low_max} pts",
                    vote="LOW",
                    family_id="ATM_IV",
                    requires_calibration=True,
                    rationale=f"ATM IV contracted {morning.iv_change_from_eod_pts:.2f} vol pts vs EOD.",
                )

        rules: List[RuleEvaluation] = [r1, r2, r3, r4, r5, r6, r7]
        evaluated_rules = [r for r in rules if r.vote != "UNAVAILABLE"]
        available_metrics = [r.metric_name for r in evaluated_rules]
        missing_optional = [r.metric_name for r in rules if r.vote == "UNAVAILABLE"]

        # 2. Consolidate correlated rules into 5 independent volatility families
        family_votes: List[FamilyEvaluation] = [
            _consolidate_eod_family(r1, r2),
            FamilyEvaluation(
                family_id="OPENING_GAP",
                vote=r3.vote,
                contributing_rules=[r3.rule_id] if r3.vote != "UNAVAILABLE" else [],
                dependence_note="Standalone overnight gap dimension.",
                rationale=f"Opening gap magnitude vote={r3.vote}.",
            ),
            _consolidate_morning_rv_family(r4, r5),
            FamilyEvaluation(
                family_id="INDIA_VIX",
                vote=r6.vote,
                contributing_rules=[r6.rule_id] if r6.vote != "UNAVAILABLE" else [],
                dependence_note="Standalone market-wide implied volatility dimension.",
                rationale=f"India VIX vote={r6.vote}." if r6.vote != "UNAVAILABLE" else "Unavailable.",
            ),
            FamilyEvaluation(
                family_id="ATM_IV",
                vote=r7.vote,
                contributing_rules=[r7.rule_id] if r7.vote != "UNAVAILABLE" else [],
                dependence_note="Standalone option-chain ATM implied volatility dimension.",
                rationale=f"ATM IV vote={r7.vote}." if r7.vote != "UNAVAILABLE" else "Unavailable.",
            ),
        ]
        active_families = [f for f in family_votes if f.vote != "UNAVAILABLE"]

        comparison_metrics: Dict[str, Any] = {
            "eod_close": eod.index_close,
            "eod_range_points": eod.daily_range_points,
            "eod_range_pct": eod.daily_range_pct,
            "eod_realized_vol_pct": eod.realized_vol_pct,
            "morning_open": morning.open_price,
            "morning_price": morning.morning_price,
            "opening_gap_points": morning.opening_gap_points,
            "opening_gap_pct": morning.opening_gap_pct,
            "morning_realized_vol_pct": morning.morning_realized_vol_pct,
            "rv_morning_to_eod_ratio": rv_ratio,
            "eod_india_vix": eod.india_vix,
            "morning_india_vix": morning.india_vix,
            "india_vix_change_from_eod_pct": morning.india_vix_change_from_eod_pct,
            "eod_atm_iv_pct": eod.atm_iv_pct,
            "morning_atm_iv_pct": morning.atm_iv_pct,
            "iv_change_from_eod_pts": morning.iv_change_from_eod_pts,
            "iv_direction": morning.iv_direction,
            "atm_straddle_premium": morning.atm_straddle_premium,
            "atm_straddle_pct_of_spot": morning.atm_straddle_pct_of_spot,
            "expiry_date": morning.expiry_date,
            "dte": morning.dte,
        }

        min_fams = max(1, int(self.t.min_independent_families))
        min_metrics = max(1, int(self.t.min_required_metrics))
        if len(active_families) < min_fams or len(evaluated_rules) < min_metrics:
            return ClassificationResult(
                instrument=instrument,
                trading_date=m_date,
                prev_eod_date=e_date,
                regime=REGIME_INSUFFICIENT,
                confidence="NONE",
                confidence_explanation=(
                    f"Insufficient independent evidence: {len(active_families)}/{len(family_votes)} families "
                    f"(min {min_fams}) and {len(evaluated_rules)}/{len(rules)} metrics (min {min_metrics})."
                ),
                summary_reasons=[
                    f"Only {len(active_families)} independent family/families ({len(evaluated_rules)} metrics) available; "
                    f"minimum {min_fams} families and {min_metrics} metrics required."
                ],
                available_metrics=available_metrics,
                missing_optional_metrics=missing_optional,
                rule_trace=rules,
                family_votes=family_votes,
                independent_families_count=len(active_families),
                comparison_metrics=comparison_metrics,
                calibration_status=self.t.calibration_status,
                research_disclaimer=RESEARCH_DISCLAIMER,
            )

        high_fams = sum(1 for f in active_families if f.vote == "HIGH")
        low_fams = sum(1 for f in active_families if f.vote == "LOW")
        normal_fams = sum(1 for f in active_families if f.vote == "NORMAL")
        total_fams = len(active_families)

        if high_fams >= 2 or (high_fams >= 1 and high_fams * 2 >= total_fams and low_fams == 0):
            regime = REGIME_HIGH_VOL
            top_fams = high_fams
        elif high_fams == 0 and low_fams * 2 >= total_fams and low_fams > normal_fams:
            regime = REGIME_LOW_VOL
            top_fams = low_fams
        else:
            regime = REGIME_NORMAL_VOL
            top_fams = max(normal_fams, total_fams - high_fams - low_fams)

        agreement_ratio = top_fams / total_fams
        has_extreme_conflict = high_fams > 0 and low_fams > 0
        if has_extreme_conflict and agreement_ratio < 0.60:
            confidence = "LOW"
            conflict_note = "Opposing HIGH and LOW family signals reduced confidence to LOW."
        elif total_fams >= 4 and agreement_ratio >= 0.60 and not has_extreme_conflict:
            confidence = "HIGH"
            conflict_note = "Strong coverage (>=4/5 families) and >=60% agreement without HIGH/LOW conflict."
        elif (total_fams >= 3 and agreement_ratio >= 0.50) or (
            total_fams >= 2 and agreement_ratio == 1.0 and not has_extreme_conflict
        ):
            confidence = "MEDIUM"
            conflict_note = "Moderate family coverage or partial disagreement across available families."
        else:
            confidence = "LOW"
            conflict_note = (
                "Opposing HIGH/LOW signals or sparse disagreement across families."
                if has_extreme_conflict
                else "Limited family coverage/agreement."
            )

        confidence_explanation = (
            f"{confidence}: {total_fams}/{len(family_votes)} independent families active "
            f"(HIGH={high_fams}, NORMAL={normal_fams}, LOW={low_fams}; "
            f"agreement={top_fams}/{total_fams}={agreement_ratio:.0%}). {conflict_note} "
            "Thresholds remain provisional pending 10-session calibration."
        )

        summary_reasons = [
            f"Independent family votes ({total_fams}/{len(family_votes)}): HIGH={high_fams}, NORMAL={normal_fams}, LOW={low_fams}.",
            f"Raw rules ({len(evaluated_rules)}/{len(rules)}): EOD range={eod.daily_range_pct:.2f}%, gap={morning.opening_gap_pct:+.2f}%, IV={morning.iv_direction}.",
        ]
        if missing_optional:
            summary_reasons.append(f"Unavailable optional metrics: {', '.join(missing_optional)}.")

        return ClassificationResult(
            instrument=instrument,
            trading_date=m_date,
            prev_eod_date=e_date,
            regime=regime,
            confidence=confidence,
            confidence_explanation=confidence_explanation,
            summary_reasons=summary_reasons,
            available_metrics=available_metrics,
            missing_optional_metrics=missing_optional,
            rule_trace=rules,
            family_votes=family_votes,
            independent_families_count=total_fams,
            comparison_metrics=comparison_metrics,
            calibration_status=self.t.calibration_status,
            research_disclaimer=RESEARCH_DISCLAIMER,
        )
```

### `shadow_observer/storage.py`
```python
"""Hardened isolated storage, symlink/traversal guards, locking, and crash recovery."""

from __future__ import annotations

import contextlib
import datetime
import json
import logging
import os
import re
import threading
import time
import uuid
from typing import Any, Dict, Iterator, Optional, Tuple

from shadow_observer.config import IST, ShadowObserverConfig
from shadow_observer.models import ClassificationResult, EODSnapshot, MorningSnapshot

try:
    import fcntl  # type: ignore
except ImportError:  # pragma: no cover - Windows fallback
    fcntl = None  # type: ignore

_SAFE_TOKEN_RE = re.compile(r"^[A-Za-z0-9_-]+$")


def _validate_safe_token(value: str, label: str) -> str:
    s = str(value or "").strip()
    if not s or not _SAFE_TOKEN_RE.fullmatch(s):
        raise ValueError(f"Unsafe {label} {value!r}: only [A-Za-z0-9_-] characters allowed")
    return s


def _assert_no_symlinks_on_path(path: str, stop_at: Optional[str] = None) -> None:
    """Rejects symlinks at path or any descendant component below stop_at."""
    cur = os.path.abspath(path)
    stop_norm = os.path.normcase(os.path.abspath(stop_at)) if stop_at else None
    while True:
        if os.path.islink(cur):
            raise ValueError(f"Symlink rejected in shadow storage path: {cur!r}")
        if stop_norm and os.path.normcase(cur) == stop_norm:
            break
        parent = os.path.dirname(cur)
        if parent == cur:
            break
        if stop_norm is None:
            break
        cur = parent


def create_shadow_logger(log_dir: str, name: str = "shadow_observer.p1") -> logging.Logger:
    """Creates an isolated logger writing only inside shadow_data/p1/logs."""
    _assert_no_symlinks_on_path(log_dir)
    os.makedirs(log_dir, exist_ok=True)
    log_path = os.path.join(log_dir, "shadow_observer_p1.log")
    if os.path.islink(log_path):
        raise ValueError(f"Symlink rejected for shadow log path: {log_path!r}")

    logger = logging.getLogger(name)
    logger.setLevel(logging.INFO)
    logger.propagate = False

    existing_paths = {
        os.path.abspath(getattr(h, "baseFilename", ""))
        for h in logger.handlers
        if hasattr(h, "baseFilename")
    }
    if os.path.abspath(log_path) not in existing_paths:
        for h in list(logger.handlers):
            logger.removeHandler(h)
            try:
                h.close()
            except Exception:
                pass
        fh = logging.FileHandler(log_path, encoding="utf-8")
        fh.setFormatter(logging.Formatter("%(asctime)s | %(levelname)s | %(message)s"))
        logger.addHandler(fh)
    return logger


class ShadowStorage:
    """Atomic, symlink-safe, locked, recoverable persistence for P1 Shadow Observer."""

    def __init__(self, cfg: ShadowObserverConfig) -> None:
        self.cfg = cfg
        self._io_lock = threading.RLock()
        self._assert_safe_root(cfg.data_root)
        self.root = os.path.realpath(os.path.abspath(cfg.data_root))
        self.snapshots_dir = os.path.join(self.root, "snapshots")
        self.reports_dir = os.path.join(self.root, "reports")
        self.logs_dir = os.path.join(self.root, "logs")
        self.state_dir = os.path.join(self.root, "state")
        self.state_path = os.path.join(self.state_dir, "observer_state.json")
        self.lock_path = os.path.join(self.state_dir, ".observer_state.lock")
        self.history_jsonl_path = os.path.join(self.reports_dir, "p1_classifications.jsonl")
        for d in (self.root, self.snapshots_dir, self.reports_dir, self.logs_dir, self.state_dir):
            if os.path.islink(d):
                raise ValueError(f"Symlink rejected for shadow storage directory: {d!r}")
            os.makedirs(d, exist_ok=True)
        self._cleanup_orphaned_temps()

    def _assert_safe_root(self, candidate: str) -> None:
        _assert_no_symlinks_on_path(candidate)
        for resolved in (
            os.path.normcase(os.path.abspath(candidate)),
            os.path.normcase(os.path.realpath(candidate)),
        ):
            for prefix in self.cfg.forbidden_write_prefixes:
                for p_resolved in (
                    os.path.normcase(os.path.abspath(prefix)),
                    os.path.normcase(os.path.realpath(prefix)),
                ):
                    if resolved == p_resolved or resolved.startswith(p_resolved + os.sep):
                        raise ValueError(
                            f"Unsafe data_root {candidate!r}: overlaps protected SwingPilot path {prefix!r}"
                        )

    def _assert_contained_target(self, target_path: str) -> str:
        """Verifies target_path has no symlinks and resolves strictly inside self.root."""
        abs_target = os.path.abspath(target_path)
        _assert_no_symlinks_on_path(abs_target, stop_at=self.root)
        self._assert_safe_root(abs_target)
        real_root = os.path.normcase(os.path.realpath(self.root))
        real_target = os.path.normcase(os.path.realpath(abs_target))
        if os.path.commonpath([real_root, real_target]) != real_root:
            raise ValueError(f"Path traversal rejected: {target_path!r} escapes root {self.root!r}")
        if real_target == real_root:
            raise ValueError(f"Invalid target path equal to root directory: {target_path!r}")
        return abs_target

    @contextlib.contextmanager
    def _locked_transaction(self) -> Iterator[None]:
        """Provides in-process + cross-process serialization for state & JSONL updates."""
        with self._io_lock:
            self._assert_contained_target(self.lock_path)
            if fcntl is not None:
                with open(self.lock_path, "a+", encoding="utf-8") as lf:
                    fcntl.flock(lf.fileno(), fcntl.LOCK_EX)
                    try:
                        yield
                    finally:
                        fcntl.flock(lf.fileno(), fcntl.LOCK_UN)
            else:
                acquired = False
                deadline = time.monotonic() + 10.0
                while not acquired:
                    try:
                        fd = os.open(self.lock_path, os.O_CREAT | os.O_EXCL | os.O_RDWR)
                        os.close(fd)
                        acquired = True
                    except FileExistsError:
                        if time.monotonic() >= deadline:
                            try:
                                os.remove(self.lock_path)
                            except OSError:
                                pass
                        time.sleep(0.01)
                try:
                    yield
                finally:
                    try:
                        os.remove(self.lock_path)
                    except OSError:
                        pass

    def _cleanup_orphaned_temps(self) -> None:
        for dir_path in (self.snapshots_dir, self.reports_dir, self.state_dir):
            if not os.path.isdir(dir_path) or os.path.islink(dir_path):
                continue
            for name in os.listdir(dir_path):
                if name.endswith(".tmp"):
                    full = os.path.join(dir_path, name)
                    if os.path.isfile(full) and not os.path.islink(full):
                        try:
                            os.remove(full)
                        except OSError:
                            pass

    def _atomic_write_text(self, target_path: str, content: str) -> None:
        abs_target = self._assert_contained_target(target_path)
        parent = os.path.dirname(abs_target)
        if parent:
            _assert_no_symlinks_on_path(parent, stop_at=self.root)
            os.makedirs(parent, exist_ok=True)
        tmp_path = f"{abs_target}.{os.getpid()}.{threading.get_ident()}.{uuid.uuid4().hex[:8]}.tmp"
        try:
            with open(tmp_path, "w", encoding="utf-8") as f:
                f.write(content)
                f.flush()
                os.fsync(f.fileno())
            os.replace(tmp_path, abs_target)
        except Exception:
            if os.path.exists(tmp_path) and not os.path.islink(tmp_path):
                try:
                    os.remove(tmp_path)
                except OSError:
                    pass
            raise

    def _atomic_write_json(self, target_path: str, data: Any) -> None:
        self._atomic_write_text(target_path, json.dumps(data, indent=2, ensure_ascii=False) + "\n")

    @staticmethod
    def _empty_state() -> Dict[str, Any]:
        return {
            "eod_snapshots": {},
            "morning_snapshots": {},
            "session_classifications": {},
            "eligible_sessions": [],
            "partial_failures": [],
        }

    def _rebuild_state_from_disk(self) -> Dict[str, Any]:
        """Rebuilds index state from persisted snapshot files and valid JSONL records."""
        rebuilt = self._empty_state()
        if os.path.isdir(self.snapshots_dir) and not os.path.islink(self.snapshots_dir):
            for fname in sorted(os.listdir(self.snapshots_dir)):
                if not fname.endswith(".json"):
                    continue
                fpath = os.path.join(self.snapshots_dir, fname)
                if not os.path.isfile(fpath) or os.path.islink(fpath):
                    continue
                try:
                    with open(fpath, "r", encoding="utf-8") as f:
                        data = json.load(f)
                    if not isinstance(data, dict):
                        continue
                    inst = str(data.get("instrument", "")).upper()
                    t_date = str(data.get("trading_date", ""))
                    if not inst or not t_date:
                        continue
                    payload_for_hash = dict(data)
                    payload_for_hash.pop("collected_at_ist", None)
                    import hashlib

                    c_hash = hashlib.sha256(
                        json.dumps(payload_for_hash, sort_keys=True, default=str).encode("utf-8")
                    ).hexdigest()
                    key = f"{inst}:{t_date}"
                    entry = {
                        "file": fpath,
                        "content_hash": c_hash,
                        "trading_date": t_date,
                        "instrument": inst,
                    }
                    if fname.startswith("eod_"):
                        rebuilt["eod_snapshots"][key] = entry
                    elif fname.startswith("morning_"):
                        rebuilt["morning_snapshots"][key] = entry
                except Exception:
                    continue

        if os.path.isfile(self.history_jsonl_path) and not os.path.islink(self.history_jsonl_path):
            try:
                with open(self.history_jsonl_path, "r", encoding="utf-8") as f:
                    for raw_line in f:
                        line = raw_line.strip()
                        if not line:
                            continue
                        try:
                            rec = json.loads(line)
                        except Exception:
                            continue
                        if not isinstance(rec, dict):
                            continue
                        inst = str(rec.get("instrument", "")).upper()
                        t_date = str(rec.get("trading_date", ""))
                        if not inst or not t_date:
                            continue
                        key = f"{inst}:{t_date}"
                        rebuilt["session_classifications"][key] = rec
                        if rec.get("regime") and rec.get("regime") != "INSUFFICIENT DATA":
                            if t_date not in rebuilt["eligible_sessions"]:
                                rebuilt["eligible_sessions"].append(t_date)
                rebuilt["eligible_sessions"].sort()
            except Exception:
                pass
        return rebuilt

    def _load_or_recover_state_unlocked(self) -> Dict[str, Any]:
        if not os.path.isfile(self.state_path):
            state = self._rebuild_state_from_disk()
            if any(state.values()):
                self._atomic_write_json(self.state_path, state)
            return state
        self._assert_contained_target(self.state_path)
        try:
            with open(self.state_path, "r", encoding="utf-8") as f:
                data = json.load(f)
            if isinstance(data, dict):
                for k, default_val in self._empty_state().items():
                    data.setdefault(k, default_val)
                return data
        except Exception:
            ts_tag = datetime.datetime.now(IST).strftime("%Y%m%dT%H%M%S")
            corrupt_backup = os.path.join(self.state_dir, f"observer_state.corrupt.{ts_tag}.json")
            try:
                os.replace(self.state_path, corrupt_backup)
            except OSError:
                pass
        rebuilt = self._rebuild_state_from_disk()
        self._atomic_write_json(self.state_path, rebuilt)
        return rebuilt

    def load_state(self) -> Dict[str, Any]:
        with self._locked_transaction():
            return self._load_or_recover_state_unlocked()

    def save_state(self, state: Dict[str, Any]) -> None:
        with self._locked_transaction():
            self._atomic_write_json(self.state_path, state)

    def reconcile_from_disk(self) -> Dict[str, Any]:
        """Reconciles state index with persisted snapshots/JSONL after interrupted runs."""
        with self._locked_transaction():
            self._cleanup_orphaned_temps()
            cur = self._load_or_recover_state_unlocked()
            disk = self._rebuild_state_from_disk()
            for section in ("eod_snapshots", "morning_snapshots", "session_classifications"):
                for k, v in disk[section].items():
                    cur[section].setdefault(k, v)
            for dt in disk["eligible_sessions"]:
                if dt not in cur["eligible_sessions"]:
                    cur["eligible_sessions"].append(dt)
            cur["eligible_sessions"].sort()
            self._atomic_write_json(self.state_path, cur)
            return cur

    def record_partial_failure(
        self,
        stage: str,
        instrument: str,
        trading_date: str,
        error: str,
    ) -> None:
        with self._locked_transaction():
            state = self._load_or_recover_state_unlocked()
            state["partial_failures"].append(
                {
                    "stage": stage,
                    "instrument": instrument,
                    "trading_date": trading_date,
                    "error": error,
                    "recorded_at_ist": datetime.datetime.now(IST).isoformat(),
                }
            )
            self._atomic_write_json(self.state_path, state)

    def save_eod_snapshot(
        self,
        snapshot: EODSnapshot,
        allow_overwrite: bool = False,
    ) -> Tuple[str, str]:
        """Persists EOD snapshot atomically and idempotently under lock."""
        inst = _validate_safe_token(snapshot.instrument, "instrument").upper()
        t_date = _validate_safe_token(snapshot.trading_date, "trading_date")
        key = f"{inst}:{t_date}"
        out_path = os.path.join(self.snapshots_dir, f"eod_{inst}_{t_date}.json")
        self._assert_contained_target(out_path)

        with self._locked_transaction():
            state = self._load_or_recover_state_unlocked()
            existing = state["eod_snapshots"].get(key)
            c_hash = snapshot.content_hash()
            if existing and not allow_overwrite:
                if existing.get("content_hash") == c_hash:
                    return "DUPLICATE_IDENTICAL", out_path
                return "DUPLICATE_CONFLICT_SKIPPED", out_path

            self._atomic_write_json(out_path, snapshot.to_dict())
            state["eod_snapshots"][key] = {
                "file": out_path,
                "content_hash": c_hash,
                "trading_date": t_date,
                "instrument": inst,
            }
            self._atomic_write_json(self.state_path, state)
            return "SAVED", out_path

    def load_eod_snapshot(self, instrument: str, trading_date: str) -> Optional[Dict[str, Any]]:
        inst = _validate_safe_token(instrument, "instrument").upper()
        t_date = _validate_safe_token(trading_date, "trading_date")
        path = os.path.join(self.snapshots_dir, f"eod_{inst}_{t_date}.json")
        self._assert_contained_target(path)
        if not os.path.isfile(path):
            return None
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)

    def save_morning_snapshot(
        self,
        snapshot: MorningSnapshot,
        allow_overwrite: bool = False,
    ) -> Tuple[str, str]:
        """Persists Morning snapshot atomically and idempotently under lock."""
        inst = _validate_safe_token(snapshot.instrument, "instrument").upper()
        t_date = _validate_safe_token(snapshot.trading_date, "trading_date")
        key = f"{inst}:{t_date}"
        out_path = os.path.join(self.snapshots_dir, f"morning_{inst}_{t_date}.json")
        self._assert_contained_target(out_path)

        with self._locked_transaction():
            state = self._load_or_recover_state_unlocked()
            existing = state["morning_snapshots"].get(key)
            c_hash = snapshot.content_hash()
            if existing and not allow_overwrite:
                if existing.get("content_hash") == c_hash:
                    return "DUPLICATE_IDENTICAL", out_path
                return "DUPLICATE_CONFLICT_SKIPPED", out_path

            self._atomic_write_json(out_path, snapshot.to_dict())
            state["morning_snapshots"][key] = {
                "file": out_path,
                "content_hash": c_hash,
                "trading_date": t_date,
                "instrument": inst,
            }
            self._atomic_write_json(self.state_path, state)
            return "SAVED", out_path

    def record_classification(
        self,
        result: ClassificationResult,
        eligible_session: bool,
        allow_overwrite: bool = False,
    ) -> str:
        """Records classification result idempotently in state and JSONL history under lock."""
        inst = _validate_safe_token(result.instrument, "instrument").upper()
        t_date = _validate_safe_token(result.trading_date, "trading_date")
        key = f"{inst}:{t_date}"

        with self._locked_transaction():
            state = self._load_or_recover_state_unlocked()
            if key in state["session_classifications"] and not allow_overwrite:
                return "DUPLICATE_SKIPPED"

            payload = result.to_dict()
            state["session_classifications"][key] = payload
            if eligible_session and result.regime != "INSUFFICIENT DATA":
                if t_date not in state["eligible_sessions"]:
                    state["eligible_sessions"].append(t_date)
                    state["eligible_sessions"].sort()
            self._atomic_write_json(self.state_path, state)

            self._assert_contained_target(self.history_jsonl_path)
            with open(self.history_jsonl_path, "a", encoding="utf-8") as f:
                f.write(json.dumps(payload, ensure_ascii=False) + "\n")
                f.flush()
                os.fsync(f.fileno())
            return "RECORDED"

    def write_report_files(self, filename_stem: str, json_payload: Dict[str, Any], markdown_text: str) -> Tuple[str, str]:
        safe_stem = _validate_safe_token(filename_stem, "filename_stem")
        json_path = os.path.join(self.reports_dir, f"{safe_stem}.json")
        md_path = os.path.join(self.reports_dir, f"{safe_stem}.md")
        with self._locked_transaction():
            self._atomic_write_json(json_path, json_payload)
            self._atomic_write_text(md_path, markdown_text)
        return json_path, md_path
```

### `shadow_observer/reporting.py`
```python
"""Independent JSON and Markdown report generator for P1 Shadow Observer."""

from __future__ import annotations

import datetime
from typing import Any, Dict, List

from shadow_observer.config import IST, ShadowObserverConfig
from shadow_observer.models import RESEARCH_DISCLAIMER, ClassificationResult
from shadow_observer.storage import ShadowStorage


class ShadowReportGenerator:
    """Builds per-session and cumulative 10-session screening research reports."""

    def __init__(self, cfg: ShadowObserverConfig, storage: ShadowStorage) -> None:
        self.cfg = cfg
        self.storage = storage

    def generate_session_report(
        self,
        trading_date: str,
        prev_eod_date: str,
        instrument_outcomes: Dict[str, Dict[str, Any]],
        generated_at_ist: datetime.datetime | None = None,
    ) -> Dict[str, Any]:
        now_ist = (generated_at_ist or datetime.datetime.now(IST)).astimezone(IST)
        state = self.storage.load_state()
        eligible_count = len(state.get("eligible_sessions", []))

        payload: Dict[str, Any] = {
            "report_type": "P1_SHADOW_OBSERVER_SESSION_REPORT",
            "generated_at_ist": now_ist.isoformat(),
            "trading_date": trading_date,
            "prev_eod_date": prev_eod_date,
            "experiment_progress": {
                "completed_eligible_sessions": eligible_count,
                "target_sessions": self.cfg.experiment_target_sessions,
                "note": "Initial 10-session screening experiment; not proof of predictive performance.",
            },
            "calibration_status": self.cfg.thresholds.calibration_status,
            "research_disclaimer": RESEARCH_DISCLAIMER,
            "instruments": instrument_outcomes,
        }

        lines: List[str] = [
            f"# SwingPilot P1 Shadow Observer — Session Report ({trading_date})",
            "",
            f"- **Generated (IST):** `{now_ist.isoformat()}`",
            f"- **Previous EOD Date:** `{prev_eod_date}`",
            f"- **Eligible Screening Sessions:** `{eligible_count} / {self.cfg.experiment_target_sessions}`",
            f"- **Calibration Status:** `{self.cfg.thresholds.calibration_status}`",
            f"- **Disclaimer:** `{RESEARCH_DISCLAIMER}`",
            "",
            "## Instrument Classifications",
            "",
        ]

        for inst, outcome in instrument_outcomes.items():
            cls_dict = outcome.get("classification") or {}
            val_dict = outcome.get("validation") or {}
            regime = cls_dict.get("regime", "INSUFFICIENT DATA")
            confidence = cls_dict.get("confidence", "NONE")
            lines.append(f"### {inst}")
            lines.append(f"- **Regime:** `{regime}` (Confidence: `{confidence}`)")
            if cls_dict.get("confidence_explanation"):
                lines.append(f"- **Confidence Basis:** {cls_dict['confidence_explanation']}")
            lines.append(f"- **Validation Status:** `{val_dict.get('status_code', 'UNKNOWN')}`")
            if outcome.get("error"):
                lines.append(f"- **Collection Error:** `{outcome['error']}`")
            comp = cls_dict.get("comparison_metrics") or {}
            if comp:
                lines.append(
                    f"- **EOD Close / Range:** `{comp.get('eod_close')}` / `{comp.get('eod_range_pct')}%` | "
                    f"**EOD RV:** `{comp.get('eod_realized_vol_pct')}%`"
                )
                lines.append(
                    f"- **Morning Gap:** `{comp.get('opening_gap_pct')}%` (`{comp.get('opening_gap_points')}` pts) | "
                    f"**Morning RV:** `{comp.get('morning_realized_vol_pct')}%`"
                )
                lines.append(
                    f"- **India VIX (EOD -> Morning):** `{comp.get('eod_india_vix')}` -> `{comp.get('morning_india_vix')}` | "
                    f"**ATM IV:** `{comp.get('eod_atm_iv_pct')}` -> `{comp.get('morning_atm_iv_pct')}` (`{comp.get('iv_direction')}`)"
                )
            for reason in cls_dict.get("summary_reasons") or []:
                lines.append(f"- **Note:** {reason}")
            lines.append("")

        json_path, md_path = self.storage.write_report_files(
            f"p1_session_{trading_date}",
            payload,
            "\n".join(lines),
        )
        payload["report_files"] = {"json": json_path, "markdown": md_path}
        return payload

    def generate_experiment_summary(
        self,
        generated_at_ist: datetime.datetime | None = None,
    ) -> Dict[str, Any]:
        now_ist = (generated_at_ist or datetime.datetime.now(IST)).astimezone(IST)
        state = self.storage.load_state()
        classifications: Dict[str, Dict[str, Any]] = state.get("session_classifications", {})
        eligible_sessions: List[str] = list(state.get("eligible_sessions", []))

        regime_counts: Dict[str, int] = {}
        for rec in classifications.values():
            r = rec.get("regime", "INSUFFICIENT DATA")
            regime_counts[r] = regime_counts.get(r, 0) + 1

        summary: Dict[str, Any] = {
            "report_type": "P1_SHADOW_OBSERVER_EXPERIMENT_SUMMARY",
            "generated_at_ist": now_ist.isoformat(),
            "eligible_sessions_completed": len(eligible_sessions),
            "target_sessions": self.cfg.experiment_target_sessions,
            "eligible_dates": eligible_sessions,
            "regime_counts": regime_counts,
            "partial_failures_count": len(state.get("partial_failures", [])),
            "calibration_status": self.cfg.thresholds.calibration_status,
            "research_disclaimer": RESEARCH_DISCLAIMER,
        }

        lines = [
            "# SwingPilot P1 Shadow Observer — 10-Session Screening Summary",
            "",
            f"- **Generated (IST):** `{now_ist.isoformat()}`",
            f"- **Progress:** `{len(eligible_sessions)} / {self.cfg.experiment_target_sessions}` eligible sessions",
            f"- **Regime Counts:** `{regime_counts}`",
            f"- **Calibration Status:** `{self.cfg.thresholds.calibration_status}`",
            f"- **Disclaimer:** `{RESEARCH_DISCLAIMER}`",
            "",
        ]
        json_path, md_path = self.storage.write_report_files(
            "p1_experiment_summary",
            summary,
            "\n".join(lines),
        )
        summary["report_files"] = {"json": json_path, "markdown": md_path}
        return summary
```

### `shadow_observer/controller.py`
```python
"""Independent controller and CLI for P1 Shadow Observer (offline research only)."""

from __future__ import annotations

import argparse
import datetime
import json
from typing import Any, Dict, Optional

from shadow_observer.classifier import VolatilityClassifier
from shadow_observer.collectors import EODSnapshotCollector, MorningSnapshotCollector
from shadow_observer.config import IST, ShadowObserverConfig
from shadow_observer.models import (
    REGIME_INSUFFICIENT,
    RESEARCH_DISCLAIMER,
    ClassificationResult,
    EODSnapshot,
    MorningSnapshot,
    ValidationResult,
)
from shadow_observer.providers import SnapshotDataProvider, StaticFixtureProvider
from shadow_observer.reporting import ShadowReportGenerator
from shadow_observer.storage import ShadowStorage, create_shadow_logger
from shadow_observer.validator import parse_trade_date, validate_eod_snapshot, validate_session_pair


class ShadowObserverController:
    """Orchestrates P1 EOD-to-Morning shadow observation with strict per-instrument isolation."""

    def __init__(
        self,
        provider: SnapshotDataProvider,
        cfg: Optional[ShadowObserverConfig] = None,
    ) -> None:
        self.cfg = cfg or ShadowObserverConfig()
        if self.cfg.allow_live_api:
            raise RuntimeError(
                "Live API polling is blocked in P1 Shadow Observer without an approved API-impact sign-off."
            )
        self.provider = provider
        self.storage = ShadowStorage(self.cfg)
        self.logger = create_shadow_logger(self.storage.logs_dir)
        self.eod_collector = EODSnapshotCollector(self.cfg)
        self.morning_collector = MorningSnapshotCollector(self.cfg)
        self.classifier = VolatilityClassifier(self.cfg)
        self.reporter = ShadowReportGenerator(self.cfg, self.storage)
        self._eod_cache: Dict[tuple[str, str], EODSnapshot] = {}

    def close(self) -> None:
        """Releases isolated logger file handles cleanly on shutdown."""
        for handler in list(self.logger.handlers):
            self.logger.removeHandler(handler)
            try:
                handler.close()
            except Exception:
                pass

    def collect_eod(
        self,
        trading_date: str,
        reference_now_ist: Optional[datetime.datetime] = None,
    ) -> Dict[str, Dict[str, Any]]:
        """Collects, validates, and stores EOD snapshots independently per instrument."""
        outcomes: Dict[str, Dict[str, Any]] = {}
        for inst in self.cfg.instruments:
            try:
                raw = self.provider.get_eod_input(inst, trading_date)
                if raw is None:
                    val = ValidationResult(
                        is_valid=False,
                        eligible_session=True,
                        status_code="MISSING_EOD_SNAPSHOT",
                        errors=[f"No EOD raw input for {inst} on {trading_date}"],
                    )
                    outcomes[inst] = {"status": "MISSING", "validation": val.to_dict(), "snapshot": None}
                    self.logger.warning("EOD missing for %s on %s", inst, trading_date)
                    continue

                snap = self.eod_collector.collect(raw, collected_at_ist=reference_now_ist)
                val = validate_eod_snapshot(snap, self.cfg, reference_now_ist=reference_now_ist)
                if val.is_valid:
                    save_status, out_path = self.storage.save_eod_snapshot(snap)
                    self._eod_cache[(inst, trading_date)] = snap
                    outcomes[inst] = {
                        "status": save_status,
                        "file": out_path,
                        "validation": val.to_dict(),
                        "snapshot": snap.to_dict(),
                    }
                    self.logger.info(
                        "EOD %s %s: status=%s close=%.2f range=%.2f%% rv=%s",
                        inst,
                        trading_date,
                        save_status,
                        snap.index_close,
                        snap.daily_range_pct,
                        snap.realized_vol_pct,
                    )
                else:
                    outcomes[inst] = {
                        "status": val.status_code,
                        "validation": val.to_dict(),
                        "snapshot": snap.to_dict(),
                    }
                    self.logger.warning(
                        "EOD validation failed for %s %s: %s", inst, trading_date, val.errors
                    )
            except Exception as exc:
                err_msg = f"{type(exc).__name__}: {exc}"
                self.logger.exception("EOD collection error for %s on %s", inst, trading_date)
                self._record_partial_failure("EOD", inst, trading_date, err_msg)
                outcomes[inst] = {
                    "status": "PARTIAL_FAILURE",
                    "error": err_msg,
                    "validation": ValidationResult(
                        is_valid=False,
                        eligible_session=False,
                        status_code="COLLECTION_ERROR",
                        errors=[err_msg],
                    ).to_dict(),
                    "snapshot": None,
                }
        return outcomes

    def _get_or_load_eod(self, instrument: str, trading_date: str) -> Optional[EODSnapshot]:
        cached = self._eod_cache.get((instrument, trading_date))
        if cached is not None:
            return cached
        disk = self.storage.load_eod_snapshot(instrument, trading_date)
        if disk is not None:
            fc = disk.get("futures_context")
            from shadow_observer.models import FuturesContext, OHLCVBar

            futures_obj = FuturesContext(**fc) if isinstance(fc, dict) else None
            bars_list = [
                OHLCVBar(**b) for b in (disk.get("bars") or []) if isinstance(b, dict)
            ]
            snap = EODSnapshot(
                instrument=disk["instrument"],
                trading_date=disk["trading_date"],
                collected_at_ist=disk["collected_at_ist"],
                source_timestamp_ist=disk.get("source_timestamp_ist"),
                index_open=disk["index_open"],
                index_high=disk["index_high"],
                index_low=disk["index_low"],
                index_close=disk["index_close"],
                daily_range_points=disk["daily_range_points"],
                daily_range_pct=disk["daily_range_pct"],
                realized_vol_pct=disk.get("realized_vol_pct"),
                rv_method=disk.get("rv_method"),
                rv_bar_count=disk.get("rv_bar_count", 0),
                india_vix=disk.get("india_vix"),
                india_vix_prev_close=disk.get("india_vix_prev_close"),
                india_vix_change=disk.get("india_vix_change"),
                india_vix_change_pct=disk.get("india_vix_change_pct"),
                atm_strike=disk.get("atm_strike"),
                atm_iv_pct=disk.get("atm_iv_pct"),
                expiry_date=disk.get("expiry_date"),
                dte=disk.get("dte"),
                futures_context=futures_obj,
                rv_window_start_ist=disk.get("rv_window_start_ist", "09:15:00"),
                rv_window_end_ist=disk.get("rv_window_end_ist", "15:30:00"),
                bars=bars_list,
                provider_name=disk.get("provider_name", "disk_cache"),
                missing_optional_fields=list(disk.get("missing_optional_fields") or []),
                raw_metadata=dict(disk.get("raw_metadata") or {}),
            )
            self._eod_cache[(instrument, trading_date)] = snap
            return snap
        raw = self.provider.get_eod_input(instrument, trading_date)
        if raw is None:
            return None
        snap = self.eod_collector.collect(raw)
        if validate_eod_snapshot(snap, self.cfg).is_valid:
            self.storage.save_eod_snapshot(snap)
            self._eod_cache[(instrument, trading_date)] = snap
        return snap

    def _record_partial_failure(self, stage: str, instrument: str, trading_date: str, error: str) -> None:
        self.storage.record_partial_failure(stage, instrument, trading_date, error)

    def run_morning_session(
        self,
        trading_date: str,
        prev_eod_date: str,
        reference_now_ist: Optional[datetime.datetime] = None,
    ) -> Dict[str, Any]:
        """Runs morning 9:20-9:30 IST snapshot collection, validation, classification, and reporting."""
        m_dt = parse_trade_date(trading_date)
        if m_dt is not None:
            from shadow_observer.validator import is_trading_day

            eligible, cal_reason = is_trading_day(m_dt, self.cfg)
        else:
            eligible, cal_reason = False, "INVALID_DATE"

        instrument_outcomes: Dict[str, Dict[str, Any]] = {}

        for inst in self.cfg.instruments:
            if not eligible:
                val = ValidationResult(
                    is_valid=False,
                    eligible_session=False,
                    status_code=cal_reason,
                    errors=[f"Trading date {trading_date} is not an eligible trading session ({cal_reason})"],
                )
                cls_res = self.classifier.classify(None, None, val)
                self.storage.record_classification(cls_res, eligible_session=False)
                instrument_outcomes[inst] = {
                    "status": cal_reason,
                    "validation": val.to_dict(),
                    "classification": cls_res.to_dict(),
                }
                continue

            try:
                eod_snap = self._get_or_load_eod(inst, prev_eod_date)
                raw_morning = self.provider.get_morning_input(inst, trading_date)
                if eod_snap is None or raw_morning is None:
                    missing_parts = []
                    if eod_snap is None:
                        missing_parts.append(f"EOD({prev_eod_date})")
                    if raw_morning is None:
                        missing_parts.append(f"Morning({trading_date})")
                    code = "MISSING_EOD_SNAPSHOT" if eod_snap is None else "MISSING_MORNING_SNAPSHOT"
                    val = ValidationResult(
                        is_valid=False,
                        eligible_session=True,
                        status_code=code,
                        errors=[f"Missing {', '.join(missing_parts)} for {inst}"],
                    )
                    cls_res = self.classifier.classify(eod_snap, None, val)
                    self.storage.record_classification(cls_res, eligible_session=True)
                    instrument_outcomes[inst] = {
                        "status": code,
                        "validation": val.to_dict(),
                        "classification": cls_res.to_dict(),
                    }
                    self.logger.warning("Morning %s %s skipped: %s", inst, trading_date, val.errors)
                    continue

                morning_snap = self.morning_collector.collect(
                    raw_morning, prev_eod=eod_snap, collected_at_ist=reference_now_ist
                )
                val = validate_session_pair(
                    eod_snap, morning_snap, self.cfg, reference_now_ist=reference_now_ist
                )
                save_status = "NOT_SAVED_INVALID"
                if val.is_valid:
                    save_status, _ = self.storage.save_morning_snapshot(morning_snap)

                cls_res = self.classifier.classify(eod_snap, morning_snap, val)
                record_status = self.storage.record_classification(
                    cls_res, eligible_session=val.eligible_session
                )

                instrument_outcomes[inst] = {
                    "status": save_status if val.is_valid else val.status_code,
                    "record_status": record_status,
                    "validation": val.to_dict(),
                    "morning_snapshot": morning_snap.to_dict(),
                    "classification": cls_res.to_dict(),
                }
                self.logger.info(
                    "Morning %s %s: regime=%s confidence=%s val=%s record=%s",
                    inst,
                    trading_date,
                    cls_res.regime,
                    cls_res.confidence,
                    val.status_code,
                    record_status,
                )
            except Exception as exc:
                err_msg = f"{type(exc).__name__}: {exc}"
                self.logger.exception("Morning observation failed for %s on %s", inst, trading_date)
                self._record_partial_failure("MORNING", inst, trading_date, err_msg)
                val = ValidationResult(
                    is_valid=False,
                    eligible_session=True,
                    status_code="COLLECTION_ERROR",
                    errors=[err_msg],
                )
                cls_res = ClassificationResult(
                    instrument=inst,
                    trading_date=trading_date,
                    prev_eod_date=prev_eod_date,
                    regime=REGIME_INSUFFICIENT,
                    confidence="NONE",
                    summary_reasons=[f"Partial collection failure: {err_msg}"],
                    research_disclaimer=RESEARCH_DISCLAIMER,
                )
                self.storage.record_classification(cls_res, eligible_session=True)
                instrument_outcomes[inst] = {
                    "status": "PARTIAL_FAILURE",
                    "error": err_msg,
                    "validation": val.to_dict(),
                    "classification": cls_res.to_dict(),
                }

        session_report = self.reporter.generate_session_report(
            trading_date=trading_date,
            prev_eod_date=prev_eod_date,
            instrument_outcomes=instrument_outcomes,
            generated_at_ist=reference_now_ist,
        )
        summary_report = self.reporter.generate_experiment_summary(generated_at_ist=reference_now_ist)
        return {
            "session_report": session_report,
            "experiment_summary": summary_report,
        }


def main() -> int:
    parser = argparse.ArgumentParser(
        description="SwingPilot P1 Shadow Observer (Offline Fixture Replay Only)"
    )
    parser.add_argument("--fixture-dir", required=True, help="Directory with eod/ and morning/ JSON fixtures")
    parser.add_argument("--eod-date", required=True, help="Previous trading-day EOD date (YYYY-MM-DD)")
    parser.add_argument("--morning-date", required=True, help="Morning observation date (YYYY-MM-DD)")
    parser.add_argument("--data-root", default=None, help="Override shadow_data output root")
    args = parser.parse_args()

    cfg = (
        ShadowObserverConfig(data_root=args.data_root)
        if args.data_root
        else ShadowObserverConfig()
    )
    provider = StaticFixtureProvider(args.fixture_dir)
    controller = ShadowObserverController(provider=provider, cfg=cfg)
    try:
        controller.collect_eod(args.eod_date)
        result = controller.run_morning_session(args.morning_date, args.eod_date)
        print(json.dumps(result["session_report"], indent=2))
        return 0
    finally:
        controller.close()


if __name__ == "__main__":
    raise SystemExit(main())
```

### Added Tests in `tests/test_shadow_observer_p1.py` (`test_15`–`test_22`, lines 549–838)
(Lines 1–548 remain unchanged from `e9d74c4`.)
```python
    def test_15_stale_eod_timestamp_despite_acceptable_calendar_gap(self) -> None:
        from dataclasses import replace

        # Case A: Acceptable 4-day calendar gap (<=5), but EOD age (4d 18h) exceeds max_eod_staleness_sec (4d)
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-03"))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-07"))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-03", base_price=84000.0, range_pts=720.0))
        self.provider.register_morning(
            _sample_morning("SENSEX", "2026-12-07", open_price=84200.0, morning_price=84250.0)
        )
        ctrl = ShadowObserverController(self.provider, self.cfg)
        ref_dec07 = datetime.datetime.fromisoformat("2026-12-07T09:29:00+05:30")
        # 2026-12-03 15:30 -> 2026-12-07 09:29 is 3d 17h 59m (<4d); test Dec 08 (5d calendar gap, <=5):
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08"))
        self.provider.register_morning(
            _sample_morning("SENSEX", "2026-12-08", open_price=84200.0, morning_price=84250.0)
        )
        out_stale = ctrl.run_morning_session("2026-12-08", "2026-12-03", reference_now_ist=self.ref_now)
        self.assertEqual(out_stale["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "STALE_DATA")
        self.assertEqual(out_stale["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)

        # Case B: 1-day gap (Dec 7 -> Dec 8) with tight max_eod_staleness_sec=36000s (10h)
        tight_cfg = replace(self.cfg, max_eod_staleness_sec=36000.0)
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        ctrl_tight = ShadowObserverController(self.provider, tight_cfg)
        out_tight = ctrl_tight.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out_tight["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "STALE_DATA")
        self.assertEqual(out_tight["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)

        # Case C: EOD timestamp from mid-morning (10:30 IST) rejected as OUTSIDE_EOD_WINDOW
        win_cfg = replace(self.cfg, data_root=os.path.join(self.tmp_dir.name, "shadow_p1_case_c"))
        bad_window_eod = _sample_eod("NIFTY", "2026-12-07")
        bad_window_eod.source_timestamp_ist = "2026-12-07T10:30:00+05:30"
        bad_window_eod.bars = []
        self.provider.register_eod(bad_window_eod)
        ctrl_win = ShadowObserverController(self.provider, win_cfg)
        out_win = ctrl_win.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out_win["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "OUTSIDE_EOD_WINDOW")
        self.assertEqual(out_win["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        ctrl.close()
        ctrl_tight.close()
        ctrl_win.close()

    def test_16_invalid_ohlcv_bars_rejected_even_with_valid_snapshot_ohlc(self) -> None:
        # Valid snapshot-level OHLC, VIX, and ATM IV, but invalid bar OHLCV (high < low) -> fail-closed
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        bad_morn = _sample_morning("NIFTY", "2026-12-08")
        bad_morn.bars[2].high = bad_morn.bars[2].low - 5.0
        self.provider.register_morning(bad_morn)

        # Invalid EOD bar (negative volume) with valid EOD snapshot OHLC -> fail-closed
        bad_eod = _sample_eod("SENSEX", "2026-12-07", base_price=84000.0, range_pts=720.0)
        bad_eod.bars[1].volume = -10.0
        self.provider.register_eod(bad_eod)
        self.provider.register_morning(
            _sample_morning("SENSEX", "2026-12-08", open_price=84200.0, morning_price=84250.0)
        )

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "INVALID_BAR_OHLCV")
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["validation"]["status_code"], "INVALID_BAR_OHLCV")
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_INSUFFICIENT)
        ctrl.close()

    def test_17_duplicate_and_out_of_order_intraday_bars_rejected(self) -> None:
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        dup_morn = _sample_morning("NIFTY", "2026-12-08")
        dup_morn.bars[2].timestamp_ist = dup_morn.bars[1].timestamp_ist
        self.provider.register_morning(dup_morn)

        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0, range_pts=720.0))
        ooo_morn = _sample_morning("SENSEX", "2026-12-08", open_price=84200.0, morning_price=84250.0)
        ooo_morn.bars[1], ooo_morn.bars[3] = ooo_morn.bars[3], ooo_morn.bars[1]
        self.provider.register_morning(ooo_morn)

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "DUPLICATE_BAR_TIMESTAMP")
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["validation"]["status_code"], "OUT_OF_ORDER_BARS")
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_INSUFFICIENT)
        ctrl.close()

    def test_18_out_of_window_bars_and_rv_vs_snapshot_window_distinction(self) -> None:
        # Morning snapshot at 09:27 IST (in 09:20-09:30 observation window) with RV bars 09:15..09:27 passes;
        # a pre-open bar (09:12) or lookahead bar (09:33 / > snapshot_ts) must be rejected.
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        morn_pre = _sample_morning("NIFTY", "2026-12-08")
        morn_pre.bars[0].timestamp_ist = "2026-12-08T09:12:00+05:30"
        self.provider.register_morning(morn_pre)

        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0, range_pts=720.0))
        morn_post = _sample_morning("SENSEX", "2026-12-08", open_price=84200.0, morning_price=84250.0)
        morn_post.bars.append(
            OHLCVBar("2026-12-08T09:33:00+05:30", 84250.0, 84270.0, 84240.0, 84260.0, 1200.0)
        )
        self.provider.register_morning(morn_post)

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "OUTSIDE_BAR_WINDOW")
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["validation"]["status_code"], "OUTSIDE_BAR_WINDOW")
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_INSUFFICIENT)

        # Verify valid 09:15-09:30 RV window distinction is explicitly persisted in MorningSnapshot
        valid_morn = _sample_morning("NIFTY", "2026-12-08")
        self.provider.register_morning(valid_morn)
        out_ok = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        ms = out_ok["session_report"]["instruments"]["NIFTY"]["morning_snapshot"]
        self.assertEqual(ms["window_start_ist"], "09:20:00")
        self.assertEqual(ms["window_end_ist"], "09:30:00")
        self.assertEqual(ms["rv_window_start_ist"], "09:15:00")
        self.assertEqual(ms["rv_window_end_ist"], "09:30:00")
        ctrl.close()

    def test_19_bars_from_wrong_trading_date_rejected(self) -> None:
        bad_eod = _sample_eod("NIFTY", "2026-12-07")
        bad_eod.bars[0].timestamp_ist = "2026-12-04T15:00:00+05:30"
        self.provider.register_eod(bad_eod)
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08"))

        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0, range_pts=720.0))
        bad_morn = _sample_morning("SENSEX", "2026-12-08", open_price=84200.0, morning_price=84250.0)
        bad_morn.bars[0].timestamp_ist = "2026-12-07T09:15:00+05:30"
        self.provider.register_morning(bad_morn)

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "BAR_DATE_MISMATCH")
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["validation"]["status_code"], "BAR_DATE_MISMATCH")
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_INSUFFICIENT)
        ctrl.close()

    def test_20_correlated_metric_family_voting_and_confidence(self) -> None:
        # Case A: R4 (Morning RV) and R5 (Morning/EOD RV Ratio) are BOTH HIGH, while EOD (R1/R2),
        # Gap (R3), VIX (R6), and ATM IV (R7) are NORMAL.
        # Naive 7-rule count would be 2 HIGH -> HIGH VOLATILITY, but correlated family grouping
        # consolidates R4+R5 into 1 HIGH family vs 4 NORMAL families -> NORMAL VOLATILITY (HIGH confidence).
        eod_norm = _sample_eod(
            "NIFTY",
            "2026-12-07",
            base_price=26000.0,
            range_pts=240.0,
            bar_closes=[25980.0, 26000.0, 25985.0, 26010.0, 25995.0, 26020.0],  # moderate RV (~10-14%)
            india_vix=14.5,
            india_vix_prev=14.3,
            atm_iv=14.8,
        )
        morn_rv_spike = _sample_morning(
            "NIFTY",
            "2026-12-08",
            open_price=26060.0,  # +0.23% gap -> NORMAL
            morning_price=26085.0,
            bar_closes=[26060.0, 26160.0, 26020.0, 26170.0, 26085.0],  # high morning RV & >1.5x ratio
            india_vix=14.7,  # NORMAL
            atm_iv=15.0,  # NORMAL
        )
        # Case B: Opposing HIGH (EOD + Gap) and LOW (Morning RV + VIX) families -> LOW confidence
        eod_high = _sample_eod(
            "SENSEX",
            "2026-12-07",
            base_price=84000.0,
            range_pts=1400.0,  # 1.67% HIGH
            bar_closes=[83600.0, 84000.0, 83700.0, 84150.0, 83800.0, 84200.0],  # HIGH
            india_vix=10.5,  # LOW
            india_vix_prev=10.6,
            atm_iv=10.2,  # LOW
        )
        morn_mixed = _sample_morning(
            "SENSEX",
            "2026-12-08",
            open_price=84650.0,  # +0.77% HIGH gap
            morning_price=84655.0,
            bar_closes=[84650.0, 84652.0, 84651.0, 84653.0, 84655.0],  # LOW morning RV
            india_vix=10.4,  # LOW
            atm_iv=10.1,  # LOW
        )
        self.provider.register_eod(eod_norm)
        self.provider.register_morning(morn_rv_spike)
        self.provider.register_eod(eod_high)
        self.provider.register_morning(morn_mixed)

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        nifty_cls = out["session_report"]["instruments"]["NIFTY"]["classification"]
        self.assertEqual(nifty_cls["regime"], REGIME_NORMAL_VOL)
        self.assertEqual(nifty_cls["confidence"], "HIGH")
        self.assertEqual(nifty_cls["independent_families_count"], 5)
        fam_map = {f["family_id"]: f["vote"] for f in nifty_cls["family_votes"]}
        self.assertEqual(fam_map["MORNING_INTRADAY_VOL"], "HIGH")
        self.assertEqual(fam_map["OPENING_GAP"], "NORMAL")

        sensex_cls = out["session_report"]["instruments"]["SENSEX"]["classification"]
        self.assertEqual(sensex_cls["confidence"], "LOW")
        self.assertIn("Opposing", sensex_cls["confidence_explanation"])
        ctrl.close()

    def test_21_storage_path_traversal_and_symlink_protection(self) -> None:
        from shadow_observer.storage import ShadowStorage

        storage = ShadowStorage(self.cfg)
        # Path traversal tokens rejected
        with self.assertRaises(ValueError):
            storage.load_eod_snapshot("../logs/evil", "2026-12-07")
        with self.assertRaises(ValueError):
            storage.load_eod_snapshot("NIFTY", "../../evil")
        with self.assertRaises(ValueError):
            storage.write_report_files("../logs/escape", {}, "bad")

        # Symlink protection: real symlink on POSIX/capable FS, and mocked islink check fallback
        real_target = os.path.join(self.tmp_dir.name, "outside_target")
        os.makedirs(real_target, exist_ok=True)
        sym_root = os.path.join(self.tmp_dir.name, "symlink_root")
        symlink_created = False
        try:
            os.symlink(real_target, sym_root, target_is_directory=True)
            symlink_created = True
        except (OSError, NotImplementedError):
            symlink_created = False

        if symlink_created:
            with self.assertRaises(ValueError):
                ShadowStorage(ShadowObserverConfig(data_root=sym_root))
            # Symlinked subdirectory inside valid root must also be rejected
            sub_root = os.path.join(self.tmp_dir.name, "sub_sym_test")
            os.makedirs(sub_root, exist_ok=True)
            os.symlink(real_target, os.path.join(sub_root, "snapshots"), target_is_directory=True)
            with self.assertRaises(ValueError):
                ShadowStorage(ShadowObserverConfig(data_root=sub_root))
        else:
            from unittest.mock import patch

            with patch("shadow_observer.storage.os.path.islink", return_value=True):
                with self.assertRaises(ValueError):
                    ShadowStorage(ShadowObserverConfig(data_root=os.path.join(self.tmp_dir.name, "mock_sym")))

    def test_22_interrupted_persistence_and_recovery_consistency(self) -> None:
        from shadow_observer.storage import ShadowStorage

        # 1. Perform one clean EOD collection, then simulate crash artifacts:
        #    - orphan .tmp files in snapshots/ and state/
        #    - truncated/corrupt observer_state.json
        #    - trailing corrupt line in p1_classifications.jsonl
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08"))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0, range_pts=720.0))
        self.provider.register_morning(
            _sample_morning("SENSEX", "2026-12-08", open_price=84200.0, morning_price=84250.0)
        )

        ctrl1 = ShadowObserverController(self.provider, self.cfg)
        ctrl1.collect_eod("2026-12-07", reference_now_ist=datetime.datetime.fromisoformat("2026-12-07T15:35:00+05:30"))
        ctrl1.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        ctrl1.close()

        orphan_snap_tmp = os.path.join(self.cfg.data_root, "snapshots", "eod_NIFTY_2026-12-08.json.999.tmp")
        with open(orphan_snap_tmp, "w", encoding="utf-8") as f:
            f.write('{"partial": ')
        with open(os.path.join(self.cfg.data_root, "state", "observer_state.json"), "w", encoding="utf-8") as f:
            f.write('{"eod_snapshots": {CORRUPT')
        with open(os.path.join(self.cfg.data_root, "reports", "p1_classifications.jsonl"), "a", encoding="utf-8") as f:
            f.write('{"instrument": "NIFTY", "truncated": ')

        # 2. Recovery on restart via ShadowStorage.reconcile_from_disk()
        storage2 = ShadowStorage(self.cfg)
        recovered = storage2.reconcile_from_disk()
        self.assertFalse(os.path.exists(orphan_snap_tmp))
        self.assertIn("NIFTY:2026-12-07", recovered["eod_snapshots"])
        self.assertIn("SENSEX:2026-12-07", recovered["eod_snapshots"])
        self.assertIn("NIFTY:2026-12-08", recovered["session_classifications"])
        self.assertIn("2026-12-08", recovered["eligible_sessions"])
        corrupt_backups = [
            fn for fn in os.listdir(storage2.state_dir) if fn.startswith("observer_state.corrupt.")
        ]
        self.assertTrue(len(corrupt_backups) >= 1)

        # 3. Re-running on recovered state remains idempotent and does not duplicate eligible session
        ctrl2 = ShadowObserverController(self.provider, self.cfg)
        res2 = ctrl2.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(res2["session_report"]["instruments"]["NIFTY"]["record_status"], "DUPLICATE_SKIPPED")
        self.assertEqual(res2["experiment_summary"]["eligible_sessions_completed"], 1)
        ctrl2.close()
```

---

## 4. Updated Documentation Files

Unchanged docs from `e9d74c4`: [SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md), [SHADOW_OBSERVER_OPERATING_GUIDE.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_OPERATING_GUIDE.md).

Updated docs:
- [SHADOW_OBSERVER_P1_SPEC.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_P1_SPEC.md): updated Stage 1 (`15:15–16:00 IST` EOD window, `max_eod_staleness_sec = 4 days` via `reference_now_ist`, `09:15–09:30` RV window vs `09:20–09:30` snapshot window, fail-closed invalid bar policy) and Stage 2 (`5` independent families, `R1+R2` & `R4+R5` consolidation, `min_independent_families = 2`, confidence rules).
- [SHADOW_OBSERVER_ARCHITECTURE.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_ARCHITECTURE.md): updated failure/safety table for fail-closed bar validation, `_locked_transaction()`, symlink/traversal rejection, and `reconcile_from_disk()` recovery.
- [SHADOW_OBSERVER_DATA_DICTIONARY.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md): added new `ValidationResult.status_code` values (`OUTSIDE_EOD_WINDOW`, `OUTSIDE_BAR_WINDOW`, `BAR_DATE_MISMATCH`, `DUPLICATE_BAR_TIMESTAMP`, `OUT_OF_ORDER_BARS`, `INVALID_BAR_OHLCV`), `confidence_explanation`, and `family_votes` (`FamilyEvaluation`).
- [SHADOW_OBSERVER_TEST_REPORT.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/docs/SHADOW_OBSERVER_TEST_REPORT.md): documented all `22` P1 tests and `118/118` full regression results.

---

## 5. Full P1 & Regression Test Results

1. **Full 118-Test Regression + P1 Suite (WSL `venv` Python 3.12.3):**
   - Executed at `19:37:32–19:37:44 IST` on final Python code (`shadow_observer/*.py` and `tests/test_shadow_observer_p1.py`; no `.py` files changed between this run and commit `f93261a`):
   - **Result:** **`Ran 118 tests in 7.155s — OK`** (`96` baseline tests + `22` P1 tests, `0` skips).
2. **Windows Python 3.12 P1 Suite (`tests/test_shadow_observer_p1.py`):**
   - Executed on final Python code: **`Ran 22 tests in 65.185s — OK`** (`22 / 22` passed).
3. **Post-Commit WSL P1 Suite (`f93261a`):**
   ```text
   test_01_valid_complete_snapshots_and_regimes ... ok
   test_02_high_and_low_volatility_classifications ... ok
   test_03_missing_india_vix_still_classifies_gracefully ... ok
   test_04_missing_atm_iv_still_classifies_gracefully ... ok
   test_05_stale_data_and_outside_window_rejected ... ok
   test_06_missing_timestamps_rejected ... ok
   test_07_invalid_or_incomplete_ohlcv_rejected ... ok
   test_08_different_trading_dates_and_expiry_contexts ... ok
   test_09_market_holidays_and_weekends_excluded ... ok
   test_10_duplicate_snapshots_and_restart_idempotency ... ok
   test_11_partial_collection_failure_and_recovery ... ok
   test_12_insufficient_data_when_below_min_metrics ... ok
   test_13_static_fixture_provider_replay ... ok
   test_14_isolation_and_zero_trading_dependency_guards ... ok
   test_15_stale_eod_timestamp_despite_acceptable_calendar_gap ... ok
   test_16_invalid_ohlcv_bars_rejected_even_with_valid_snapshot_ohlc ... ok
   test_17_duplicate_and_out_of_order_intraday_bars_rejected ... ok
   test_18_out_of_window_bars_and_rv_vs_snapshot_window_distinction ... ok
   test_19_bars_from_wrong_trading_date_rejected ... ok
   test_20_correlated_metric_family_voting_and_confidence ... ok
   test_21_storage_path_traversal_and_symlink_protection ... ok
   test_22_interrupted_persistence_and_recovery_consistency ... ok

   Ran 22 tests in 1.444s — OK
   ```

---

## 6. Protected-File Hash Verification (`SHA256`, Verified on `f93261a`)

* `engines/equity_intraday/engine.py`: **OK** (`a656bf3287800ab528de0ff5b19ed349a5e20536fff6ed4b6d6346370f1517d1`)
* `tests/test_equity_sweep_v2.py`: **OK** (`655e2a6af46ffe7f7f99c2f159d111ee4805678306e6f7a3b6d31021cf709e7e`)
* `tests/test_internet_outage_recovery.py`: **OK** (`52503c4124262cda28bda0c9359bcc289dab4eff5cf867eff8258c99cd3b8115`)
* `broker_adapter.py`: `9705f797be5d3531a088d44d8c0e2a7b6e65e1cdf6b19885c4dcee95c7c63462`
* `config.py`: `b995d12fa762ae32a784a964a5a212286431f7deaf37bfc735bb56f93a8a0845`
* `engines/options_momentum/engine.py`: `4b2fb21b1ed19446a7be74b976be2e9e800bd8080936b88bf20099647614494f`
* `engines/liquidity_vwap/engine.py`: `2d1ac9a001127c54813bd93e9746ccaec20f9c7441ef8ce20da13ce10b95a6b2`
* `engines/liquidity_vwap/live_runner.py`: `fc219fa1103391e56025a5722b7c3cd1cf1ade5ec5140cf2860f431cf5c3b3bc`

---

## 7. Remaining Limitations & Unresolved Decisions

1. **Provisional Thresholds:** All `ThresholdCalibrationConfig` bounds (`R1`–`R7`) remain uncalibrated initial research proposals requiring 10 eligible sessions before empirical calibration (including whether `NIFTY` and `SENSEX` need separate range/gap thresholds).
2. **Live Data Sourcing Remains Unapproved:** `allow_live_api=False` remains enforced. Safe sourcing for live `09:20–09:30 IST` morning data (without risking HTTP 429 contention during the `5–6` session forward validation) remains an open architectural decision pending Project Owner review.
3. **Holiday Calendar Scope:** `DEFAULT_MARKET_HOLIDAYS` covers sample 2026 dates and must be verified/updated for 2027 before multi-year use.

Standing by for independent review.
