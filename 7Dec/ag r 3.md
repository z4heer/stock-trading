Ran check diff size, status, log, and refs
Analyzed output.txt:L1-297
Ran verify diff stats, line counts, and worktree list
Ran verify AST imports and zero cross-references in codebase
Ran verify zero shadow_observer references in all other Python files
Ran get git diff --raw, commit log, and branch status
Analyzed validator.py:L1-340
Analyzed controller.py:L1-344
Analyzed test_shadow_observer_p1.py:L1-551

Below is the requested evidence package for independent technical review of `feature/shadow-observer-p1` (`e9d74c4`). No further code, configuration, or branch changes were made.

---

## 1. Complete Git Diff (`badca1c..e9d74c4`)

Every entry in `badca1c..e9d74c4` is a **pure addition** (`A`, `new file mode 100644`, `0` modified/deleted existing files). Because all 18 files are new, each file's complete unified diff consists of the header below followed by `+`-prefixed lines for the exact verbatim contents provided in **Sections 2, 3, and 4**.

### `git diff --raw badca1c e9d74c4` & `git diff --stat badca1c e9d74c4`
```text
:000000 100644 0000000 2d89a1f A	docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md
:000000 100644 0000000 b65d833 A	docs/SHADOW_OBSERVER_ARCHITECTURE.md
:000000 100644 0000000 9d7dc33 A	docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
:000000 100644 0000000 6d6bb94 A	docs/SHADOW_OBSERVER_OPERATING_GUIDE.md
:000000 100644 0000000 8a6498d A	docs/SHADOW_OBSERVER_P1_SPEC.md
:000000 100644 0000000 45ab8e5 A	docs/SHADOW_OBSERVER_TEST_REPORT.md
:000000 100644 0000000 35755cf A	shadow_observer/__init__.py
:000000 100644 0000000 1cdf142 A	shadow_observer/classifier.py
:000000 100644 0000000 44ed657 A	shadow_observer/collectors.py
:000000 100644 0000000 19f02ae A	shadow_observer/config.py
:000000 100644 0000000 3fee07e A	shadow_observer/controller.py
:000000 100644 0000000 5098443 A	shadow_observer/metrics.py
:000000 100644 0000000 33d2086 A	shadow_observer/models.py
:000000 100644 0000000 b75ecd5 A	shadow_observer/providers.py
:000000 100644 0000000 dab665c A	shadow_observer/reporting.py
:000000 100644 0000000 c8b448c A	shadow_observer/storage.py
:000000 100644 0000000 af42279 A	shadow_observer/validator.py
:000000 100644 0000000 feab99d A	tests/test_shadow_observer_p1.py

 docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md |  52 +++
 docs/SHADOW_OBSERVER_ARCHITECTURE.md          |  67 ++++
 docs/SHADOW_OBSERVER_DATA_DICTIONARY.md       |  70 ++++
 docs/SHADOW_OBSERVER_OPERATING_GUIDE.md       |  62 +++
 docs/SHADOW_OBSERVER_P1_SPEC.md               | 101 +++++
 docs/SHADOW_OBSERVER_TEST_REPORT.md           |  66 +++
 shadow_observer/__init__.py                   |  24 ++
 shadow_observer/classifier.py                 | 332 ++++++++++++++++
 shadow_observer/collectors.py                 | 244 ++++++++++++
 shadow_observer/config.py                     | 117 ++++++
 shadow_observer/controller.py                 | 344 ++++++++++++++++
 shadow_observer/metrics.py                    |  98 +++++
 shadow_observer/models.py                     | 190 +++++++++
 shadow_observer/providers.py                  | 227 +++++++++++
 shadow_observer/reporting.py                  | 137 +++++++
 shadow_observer/storage.py                    | 204 ++++++++++
 shadow_observer/validator.py                  | 340 ++++++++++++++++
 tests/test_shadow_observer_p1.py              | 551 ++++++++++++++++++++++++++
 18 files changed, 3226 insertions(+)
```

Diff outside those 18 new files (`git diff badca1c e9d74c4 -- ':!shadow_observer' ':!tests/test_shadow_observer_p1.py' ':!docs/SHADOW_OBSERVER_*'`): **empty (`0` bytes)**.

Unified diff headers for each of the 18 added files (each followed by `@@ -0,0 +1,N @@` and `+` on every line of the respective file in Sections 2–4):
```diff
diff --git a/docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md b/docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md
new file mode 100644
index 0000000..2d89a1f
--- /dev/null
+++ b/docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md
@@ -0,0 +1,52 @@

diff --git a/docs/SHADOW_OBSERVER_ARCHITECTURE.md b/docs/SHADOW_OBSERVER_ARCHITECTURE.md
new file mode 100644
index 0000000..b65d833
--- /dev/null
+++ b/docs/SHADOW_OBSERVER_ARCHITECTURE.md
@@ -0,0 +1,67 @@

diff --git a/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md b/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
new file mode 100644
index 0000000..9d7dc33
--- /dev/null
+++ b/docs/SHADOW_OBSERVER_DATA_DICTIONARY.md
@@ -0,0 +1,70 @@

diff --git a/docs/SHADOW_OBSERVER_OPERATING_GUIDE.md b/docs/SHADOW_OBSERVER_OPERATING_GUIDE.md
new file mode 100644
index 0000000..6d6bb94
--- /dev/null
+++ b/docs/SHADOW_OBSERVER_OPERATING_GUIDE.md
@@ -0,0 +1,62 @@

diff --git a/docs/SHADOW_OBSERVER_P1_SPEC.md b/docs/SHADOW_OBSERVER_P1_SPEC.md
new file mode 100644
index 0000000..8a6498d
--- /dev/null
+++ b/docs/SHADOW_OBSERVER_P1_SPEC.md
@@ -0,0 +1,101 @@

diff --git a/docs/SHADOW_OBSERVER_TEST_REPORT.md b/docs/SHADOW_OBSERVER_TEST_REPORT.md
new file mode 100644
index 0000000..45ab8e5
--- /dev/null
+++ b/docs/SHADOW_OBSERVER_TEST_REPORT.md
@@ -0,0 +1,66 @@

diff --git a/shadow_observer/__init__.py b/shadow_observer/__init__.py
new file mode 100644
index 0000000..35755cf
--- /dev/null
+++ b/shadow_observer/__init__.py
@@ -0,0 +1,24 @@

diff --git a/shadow_observer/classifier.py b/shadow_observer/classifier.py
new file mode 100644
index 0000000..1cdf142
--- /dev/null
+++ b/shadow_observer/classifier.py
@@ -0,0 +1,332 @@

diff --git a/shadow_observer/collectors.py b/shadow_observer/collectors.py
new file mode 100644
index 0000000..44ed657
--- /dev/null
+++ b/shadow_observer/collectors.py
@@ -0,0 +1,244 @@

diff --git a/shadow_observer/config.py b/shadow_observer/config.py
new file mode 100644
index 0000000..19f02ae
--- /dev/null
+++ b/shadow_observer/config.py
@@ -0,0 +1,117 @@

diff --git a/shadow_observer/controller.py b/shadow_observer/controller.py
new file mode 100644
index 0000000..3fee07e
--- /dev/null
+++ b/shadow_observer/controller.py
@@ -0,0 +1,344 @@

diff --git a/shadow_observer/metrics.py b/shadow_observer/metrics.py
new file mode 100644
index 0000000..5098443
--- /dev/null
+++ b/shadow_observer/metrics.py
@@ -0,0 +1,98 @@

diff --git a/shadow_observer/models.py b/shadow_observer/models.py
new file mode 100644
index 0000000..33d2086
--- /dev/null
+++ b/shadow_observer/models.py
@@ -0,0 +1,190 @@

diff --git a/shadow_observer/providers.py b/shadow_observer/providers.py
new file mode 100644
index 0000000..b75ecd5
--- /dev/null
+++ b/shadow_observer/providers.py
@@ -0,0 +1,227 @@

diff --git a/shadow_observer/reporting.py b/shadow_observer/reporting.py
new file mode 100644
index 0000000..dab665c
--- /dev/null
+++ b/shadow_observer/reporting.py
@@ -0,0 +1,137 @@

diff --git a/shadow_observer/storage.py b/shadow_observer/storage.py
new file mode 100644
index 0000000..c8b448c
--- /dev/null
+++ b/shadow_observer/storage.py
@@ -0,0 +1,204 @@

diff --git a/shadow_observer/validator.py b/shadow_observer/validator.py
new file mode 100644
index 0000000..af42279
--- /dev/null
+++ b/shadow_observer/validator.py
@@ -0,0 +1,340 @@

diff --git a/tests/test_shadow_observer_p1.py b/tests/test_shadow_observer_p1.py
new file mode 100644
index 0000000..feab99d
--- /dev/null
+++ b/tests/test_shadow_observer_p1.py
@@ -0,0 +1,551 @@
```

---

## 2. Full Source Code of All 11 Files Under `shadow_observer/`

### `shadow_observer/__init__.py`
```python
"""SwingPilot P1 Shadow Observer — Isolated EOD-to-Morning Volatility Context.

Read-only research and observation package. Contains zero trading, order-placement,
position-management, or broker-execution capabilities.
"""

from shadow_observer.config import ShadowObserverConfig, ThresholdCalibrationConfig
from shadow_observer.controller import ShadowObserverController
from shadow_observer.models import (
    ClassificationResult,
    EODSnapshot,
    MorningSnapshot,
    ValidationResult,
)

__all__ = [
    "ShadowObserverConfig",
    "ThresholdCalibrationConfig",
    "ShadowObserverController",
    "EODSnapshot",
    "MorningSnapshot",
    "ValidationResult",
    "ClassificationResult",
]
```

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

    # Minimum independent metrics required to avoid INSUFFICIENT DATA
    min_required_metrics: int = 2

    # Annualization factor: 252 trading days * 375 market minutes (75 5-min or 125 3-min bars/day)
    trading_days_per_year: int = 252
    market_minutes_per_day: int = 375


@dataclass(frozen=True)
class ShadowObserverConfig:
    """Isolated runtime configuration for the P1 Shadow Observer."""

    instruments: Tuple[str, ...] = SUPPORTED_INSTRUMENTS
    data_root: str = DEFAULT_SHADOW_DATA_ROOT
    experiment_target_sessions: int = 10

    # Observation window boundaries (IST)
    morning_window_start: datetime.time = datetime.time(9, 20, 0)
    morning_window_end: datetime.time = datetime.time(9, 30, 0)
    enforce_morning_window: bool = True

    # Freshness and staleness limits
    max_eod_age_calendar_days: int = 5
    max_morning_staleness_sec: float = 300.0
    max_eod_staleness_sec: float = 86400.0 * 5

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
    requires_calibration: bool = True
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
    summary_reasons: List[str] = field(default_factory=list)
    available_metrics: List[str] = field(default_factory=list)
    missing_optional_metrics: List[str] = field(default_factory=list)
    rule_trace: List[RuleEvaluation] = field(default_factory=list)
    comparison_metrics: Dict[str, Any] = field(default_factory=dict)
    calibration_status: str = "PROVISIONAL_REQUIRES_10_SESSION_CALIBRATION"
    research_disclaimer: str = RESEARCH_DISCLAIMER

    def to_dict(self) -> Dict[str, Any]:
        return asdict(self)
```

### `shadow_observer/metrics.py`
```python
"""Pure quantitative volatility and range calculation helpers for P1 Shadow Observer."""

from __future__ import annotations

import math
from typing import Optional, Sequence, Tuple

from shadow_observer.models import OHLCVBar


def is_finite_number(val: object) -> bool:
    """True when val is a finite non-boolean int or float."""
    if isinstance(val, bool) or not isinstance(val, (int, float)):
        return False
    return math.isfinite(float(val))


def is_finite_positive(val: object) -> bool:
    """True when val is finite and strictly > 0."""
    return is_finite_number(val) and float(val) > 0.0


def infer_bar_minutes(bars: Sequence[OHLCVBar], default_minutes: float = 3.0) -> float:
    """Infers median bar spacing in minutes from consecutive timestamps when available."""
    import datetime

    parsed: list[datetime.datetime] = []
    for bar in bars:
        try:
            dt = datetime.datetime.fromisoformat(str(bar.timestamp_ist))
            parsed.append(dt)
        except Exception:
            continue
    if len(parsed) < 2:
        return default_minutes
    deltas = []
    for prev_dt, cur_dt in zip(parsed, parsed[1:]):
        diff_min = (cur_dt - prev_dt).total_seconds() / 60.0
        if 0.5 <= diff_min <= 60.0:
            deltas.append(diff_min)
    if not deltas:
        return default_minutes
    deltas.sort()
    mid = len(deltas) // 2
    return deltas[mid]


def compute_annualized_realized_vol_pct(
    closes: Sequence[float],
    bars_per_day: float = 125.0,
    trading_days_per_year: int = 252,
) -> Optional[float]:
    """Computes annualized realized volatility (%) from sequential close prices.

    Uses sample standard deviation of log returns scaled by sqrt(bars_per_day * trading_days_per_year).
    Returns None if fewer than 3 valid positive closes (2 returns) are available.
    """
    valid = [float(c) for c in closes if is_finite_positive(c)]
    if len(valid) < 3 or bars_per_day <= 0 or trading_days_per_year <= 0:
        return None
    log_rets = [math.log(cur / prev) for prev, cur in zip(valid, valid[1:])]
    n = len(log_rets)
    if n < 2:
        return None
    mean_r = sum(log_rets) / n
    var_r = sum((r - mean_r) ** 2 for r in log_rets) / (n - 1)
    if var_r < 0.0:
        return None
    ann_factor = math.sqrt(float(bars_per_day) * float(trading_days_per_year))
    return round(math.sqrt(var_r) * ann_factor * 100.0, 4)


def compute_bars_realized_vol_pct(
    bars: Sequence[OHLCVBar],
    market_minutes_per_day: int = 375,
    trading_days_per_year: int = 252,
    bar_minutes: Optional[float] = None,
) -> Tuple[Optional[float], str]:
    """Computes annualized RV (%) from intraday OHLCV bars and returns (rv_pct, method_label)."""
    if len(bars) < 3:
        return None, "insufficient_bars"
    step_min = bar_minutes if (bar_minutes and bar_minutes > 0) else infer_bar_minutes(bars)
    bars_per_day = float(market_minutes_per_day) / float(step_min)
    rv = compute_annualized_realized_vol_pct(
        [b.close for b in bars],
        bars_per_day=bars_per_day,
        trading_days_per_year=trading_days_per_year,
    )
    if rv is None:
        return None, "invalid_closes"
    return rv, f"intraday_log_return_{step_min:g}m"


def compute_pct_change(current: Optional[float], baseline: Optional[float]) -> Optional[float]:
    """Computes percentage change ((current - baseline) / baseline * 100) safely."""
    if not is_finite_number(current) or not is_finite_positive(baseline):
        return None
    return round(((float(current) - float(baseline)) / float(baseline)) * 100.0, 4)
```

### `shadow_observer/providers.py`
```python
"""Read-only offline data providers (static fixtures and deterministic mocks) for P1 Shadow Observer.

Live OpenAlgo/Fyers polling is intentionally absent in P1 offline development.
"""

from __future__ import annotations

import json
import os
from abc import ABC, abstractmethod
from dataclasses import dataclass, field
from typing import Any, Dict, List, Optional

from shadow_observer.models import FuturesContext, OHLCVBar


@dataclass
class RawEODInput:
    """Raw market input payload for a previous trading-day EOD snapshot."""

    instrument: str
    trading_date: str
    source_timestamp_ist: Optional[str]
    index_open: float
    index_high: float
    index_low: float
    index_close: float
    bars: List[OHLCVBar] = field(default_factory=list)
    prior_daily_closes: List[float] = field(default_factory=list)
    india_vix: Optional[float] = None
    india_vix_prev_close: Optional[float] = None
    atm_strike: Optional[float] = None
    atm_iv_pct: Optional[float] = None
    expiry_date: Optional[str] = None
    dte: Optional[int] = None
    futures_context: Optional[FuturesContext] = None
    provider_name: str = "offline_provider"
    raw_metadata: Dict[str, Any] = field(default_factory=dict)


@dataclass
class RawMorningInput:
    """Raw market input payload for a 9:20-9:30 IST morning snapshot."""

    instrument: str
    trading_date: str
    source_timestamp_ist: Optional[str]
    open_price: float
    morning_high: float
    morning_low: float
    morning_price: float
    bars: List[OHLCVBar] = field(default_factory=list)
    index_volume: Optional[float] = None
    futures_or_option_volume: Optional[float] = None
    india_vix: Optional[float] = None
    atm_strike: Optional[float] = None
    atm_ce_symbol: Optional[str] = None
    atm_pe_symbol: Optional[str] = None
    atm_ce_premium: Optional[float] = None
    atm_pe_premium: Optional[float] = None
    atm_iv_pct: Optional[float] = None
    expiry_date: Optional[str] = None
    dte: Optional[int] = None
    provider_name: str = "offline_provider"
    raw_metadata: Dict[str, Any] = field(default_factory=dict)


def _parse_bars(items: Optional[List[Dict[str, Any]]]) -> List[OHLCVBar]:
    bars: List[OHLCVBar] = []
    for item in items or []:
        if not isinstance(item, dict):
            continue
        bars.append(
            OHLCVBar(
                timestamp_ist=str(item.get("timestamp_ist", item.get("timestamp", ""))),
                open=item.get("open", 0.0),
                high=item.get("high", 0.0),
                low=item.get("low", 0.0),
                close=item.get("close", 0.0),
                volume=item.get("volume"),
            )
        )
    return bars


def _parse_futures(raw: Optional[Dict[str, Any]]) -> Optional[FuturesContext]:
    if not isinstance(raw, dict):
        return None
    if not raw.get("symbol") or raw.get("close") is None:
        return None
    return FuturesContext(
        symbol=str(raw["symbol"]),
        exchange=str(raw.get("exchange", "")),
        close=float(raw["close"]),
        basis_points=raw.get("basis_points"),
        basis_pct=raw.get("basis_pct"),
        volume=raw.get("volume"),
    )


def raw_eod_from_dict(data: Dict[str, Any], provider_name: str = "static_fixture") -> RawEODInput:
    """Constructs a RawEODInput from a parsed JSON dict."""
    return RawEODInput(
        instrument=str(data.get("instrument", "")).upper(),
        trading_date=str(data.get("trading_date", "")),
        source_timestamp_ist=data.get("source_timestamp_ist"),
        index_open=data.get("index_open", 0.0),
        index_high=data.get("index_high", 0.0),
        index_low=data.get("index_low", 0.0),
        index_close=data.get("index_close", 0.0),
        bars=_parse_bars(data.get("bars")),
        prior_daily_closes=list(data.get("prior_daily_closes") or []),
        india_vix=data.get("india_vix"),
        india_vix_prev_close=data.get("india_vix_prev_close"),
        atm_strike=data.get("atm_strike"),
        atm_iv_pct=data.get("atm_iv_pct"),
        expiry_date=data.get("expiry_date"),
        dte=data.get("dte"),
        futures_context=_parse_futures(data.get("futures_context")),
        provider_name=provider_name,
        raw_metadata=dict(data.get("raw_metadata") or {}),
    )


def raw_morning_from_dict(data: Dict[str, Any], provider_name: str = "static_fixture") -> RawMorningInput:
    """Constructs a RawMorningInput from a parsed JSON dict."""
    return RawMorningInput(
        instrument=str(data.get("instrument", "")).upper(),
        trading_date=str(data.get("trading_date", "")),
        source_timestamp_ist=data.get("source_timestamp_ist"),
        open_price=data.get("open_price", 0.0),
        morning_high=data.get("morning_high", 0.0),
        morning_low=data.get("morning_low", 0.0),
        morning_price=data.get("morning_price", 0.0),
        bars=_parse_bars(data.get("bars")),
        index_volume=data.get("index_volume"),
        futures_or_option_volume=data.get("futures_or_option_volume"),
        india_vix=data.get("india_vix"),
        atm_strike=data.get("atm_strike"),
        atm_ce_symbol=data.get("atm_ce_symbol"),
        atm_pe_symbol=data.get("atm_pe_symbol"),
        atm_ce_premium=data.get("atm_ce_premium"),
        atm_pe_premium=data.get("atm_pe_premium"),
        atm_iv_pct=data.get("atm_iv_pct"),
        expiry_date=data.get("expiry_date"),
        dte=data.get("dte"),
        provider_name=provider_name,
        raw_metadata=dict(data.get("raw_metadata") or {}),
    )


class SnapshotDataProvider(ABC):
    """Abstract read-only provider for P1 EOD and Morning raw market inputs."""

    @abstractmethod
    def get_eod_input(self, instrument: str, trading_date: str) -> Optional[RawEODInput]:
        """Returns RawEODInput for (instrument, trading_date) or None if unavailable."""

    @abstractmethod
    def get_morning_input(self, instrument: str, trading_date: str) -> Optional[RawMorningInput]:
        """Returns RawMorningInput for (instrument, trading_date) or None if unavailable."""


class StaticFixtureProvider(SnapshotDataProvider):
    """Reads immutable JSON fixture files from disk for offline replay and tests.

    Supported file layout under `fixture_root`:
      - `eod/<INSTRUMENT>_<YYYY-MM-DD>.json`
      - `morning/<INSTRUMENT>_<YYYY-MM-DD>.json`
    """

    def __init__(self, fixture_root: str) -> None:
        self.fixture_root = os.path.abspath(fixture_root)

    def _load_json(self, subdir: str, instrument: str, trading_date: str) -> Optional[Dict[str, Any]]:
        path = os.path.join(self.fixture_root, subdir, f"{instrument.upper()}_{trading_date}.json")
        if not os.path.isfile(path):
            return None
        with open(path, "r", encoding="utf-8") as f:
            data = json.load(f)
        return data if isinstance(data, dict) else None

    def get_eod_input(self, instrument: str, trading_date: str) -> Optional[RawEODInput]:
        data = self._load_json("eod", instrument, trading_date)
        if data is None:
            return None
        return raw_eod_from_dict(data, provider_name="static_fixture")

    def get_morning_input(self, instrument: str, trading_date: str) -> Optional[RawMorningInput]:
        data = self._load_json("morning", instrument, trading_date)
        if data is None:
            return None
        return raw_morning_from_dict(data, provider_name="static_fixture")


class MockDataProvider(SnapshotDataProvider):
    """Deterministic in-memory provider supporting error injection for offline testing."""

    def __init__(self) -> None:
        self._eod: Dict[tuple[str, str], RawEODInput] = {}
        self._morning: Dict[tuple[str, str], RawMorningInput] = {}
        self._eod_errors: Dict[tuple[str, str], Exception] = {}
        self._morning_errors: Dict[tuple[str, str], Exception] = {}

    def register_eod(self, raw: RawEODInput) -> None:
        self._eod[(raw.instrument.upper(), raw.trading_date)] = raw

    def register_morning(self, raw: RawMorningInput) -> None:
        self._morning[(raw.instrument.upper(), raw.trading_date)] = raw

    def register_eod_error(self, instrument: str, trading_date: str, exc: Exception) -> None:
        self._eod_errors[(instrument.upper(), trading_date)] = exc

    def register_morning_error(self, instrument: str, trading_date: str, exc: Exception) -> None:
        self._morning_errors[(instrument.upper(), trading_date)] = exc

    def get_eod_input(self, instrument: str, trading_date: str) -> Optional[RawEODInput]:
        key = (instrument.upper(), trading_date)
        if key in self._eod_errors:
            raise self._eod_errors[key]
        return self._eod.get(key)

    def get_morning_input(self, instrument: str, trading_date: str) -> Optional[RawMorningInput]:
        key = (instrument.upper(), trading_date)
        if key in self._morning_errors:
            raise self._morning_errors[key]
        return self._morning.get(key)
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
from shadow_observer.validator import validate_bars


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

        # Daily range calculations (guarded against invalid OHLC; validator enforces sanity)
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
            bar_errors = validate_bars(raw.bars, label=f"EODBars({raw.instrument})")
            if not bar_errors:
                rv_pct, rv_method = compute_bars_realized_vol_pct(
                    raw.bars,
                    market_minutes_per_day=self.cfg.thresholds.market_minutes_per_day,
                    trading_days_per_year=self.cfg.thresholds.trading_days_per_year,
                )
                rv_bar_count = len(raw.bars)
            else:
                rv_method = "invalid_bars"
        if rv_pct is None and len(raw.prior_daily_closes) >= 3:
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

        # Spot index feeds commonly emit volume=0; prefer futures/option proxy volume if > 0.
        init_vol: Optional[float] = None
        vol_src = "unavailable"
        if is_finite_positive(raw.index_volume):
            init_vol = float(raw.index_volume)
            vol_src = "index_spot"
        elif is_finite_positive(raw.futures_or_option_volume):
            init_vol = float(raw.futures_or_option_volume)
            vol_src = "futures_or_atm_option"
        elif is_finite_number(raw.index_volume) and float(raw.index_volume) < 0:
            # Preserve invalid negative volume so validator rejects invalid OHLCV
            init_vol = float(raw.index_volume)
            vol_src = "invalid_index_volume"
        else:
            missing_opt.append("initial_volume")

        morning_rv: Optional[float] = None
        rv_bar_count = 0
        if raw.bars:
            bar_errors = validate_bars(raw.bars, label=f"MorningBars({raw.instrument})")
            if not bar_errors:
                morning_rv, _ = compute_bars_realized_vol_pct(
                    raw.bars,
                    market_minutes_per_day=self.cfg.thresholds.market_minutes_per_day,
                    trading_days_per_year=self.cfg.thresholds.trading_days_per_year,
                )
                rv_bar_count = len(raw.bars)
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
            provider_name=raw.provider_name,
            missing_optional_fields=missing_opt,
            raw_metadata=dict(raw.raw_metadata),
        )
```

### `shadow_observer/validator.py`
```python
"""Data validation, trading calendar, OHLCV sanity, and freshness checks."""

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


def validate_bars(bars: Sequence[OHLCVBar], label: str = "bars") -> List[str]:
    """Validates a sequence of OHLCV bars for timestamp presence and OHLCV sanity."""
    errors: List[str] = []
    for idx, bar in enumerate(bars):
        if parse_ist_timestamp(bar.timestamp_ist) is None:
            errors.append(f"{label}[{idx}]: missing or invalid timestamp_ist={bar.timestamp_ist!r}")
        errors.extend(
            validate_ohlcv_values(
                bar.open,
                bar.high,
                bar.low,
                bar.close,
                volume=bar.volume,
                label=f"{label}[{idx}]",
            )
        )
    return errors


def validate_eod_snapshot(
    snapshot: Optional[EODSnapshot],
    cfg: ShadowObserverConfig,
    reference_now_ist: Optional[datetime.datetime] = None,
) -> ValidationResult:
    """Validates an EOD snapshot independently."""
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
        errors.append("EOD snapshot missing valid source_timestamp_ist")
    elif src_ts.date() != eod_dt:
        errors.append(
            f"EOD source_timestamp_ist date ({src_ts.date().isoformat()}) != trading_date ({snapshot.trading_date})"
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

    if snapshot.realized_vol_pct is not None and (
        not is_finite_number(snapshot.realized_vol_pct) or snapshot.realized_vol_pct < 0.0
    ):
        errors.append(f"Invalid EOD realized_vol_pct={snapshot.realized_vol_pct!r}")

    if snapshot.india_vix is not None and not is_finite_positive(snapshot.india_vix):
        errors.append(f"Invalid EOD india_vix={snapshot.india_vix!r}")

    if snapshot.atm_iv_pct is not None and not is_finite_positive(snapshot.atm_iv_pct):
        errors.append(f"Invalid EOD atm_iv_pct={snapshot.atm_iv_pct!r}")

    if reference_now_ist is not None and src_ts is not None:
        age_sec = (reference_now_ist.astimezone(IST) - src_ts).total_seconds()
        if age_sec < -60.0:
            errors.append(f"EOD source_timestamp_ist is in the future relative to reference clock ({age_sec:.1f}s)")
        elif age_sec > cfg.max_eod_staleness_sec:
            stale_fields.append("eod_source_timestamp")
            errors.append(
                f"EOD snapshot is stale ({age_sec:.1f}s > max {cfg.max_eod_staleness_sec:.1f}s)"
            )

    if snapshot.india_vix is None:
        warnings.append("India VIX unavailable at EOD")
    if snapshot.atm_iv_pct is None:
        warnings.append("ATM IV unavailable at EOD")

    status = "VALID" if not errors else ("STALE_DATA" if stale_fields else "INVALID_EOD_DATA")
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
    """Validates paired EOD + Morning snapshots for calendar eligibility, freshness, and OHLCV sanity."""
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

    eod_val = validate_eod_snapshot(eod, cfg, reference_now_ist=None)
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
        if any("missing or invalid timestamp" in e.lower() or "missing valid source_timestamp_ist" in e.lower() for e in errors):
            code = "MISSING_TIMESTAMP"
        elif stale_fields:
            code = "STALE_DATA"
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
"""Transparent, rule-based EOD-to-Morning volatility context classifier."""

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
    MorningSnapshot,
    RuleEvaluation,
    ValidationResult,
)


def _evaluate_band(
    rule_id: str,
    metric_name: str,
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
        requires_calibration=True,
        rationale=rationale,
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
                summary_reasons=[f"Validation gate failed ({validation.status_code})"] + list(validation.errors),
                available_metrics=[],
                missing_optional_metrics=list(validation.missing_optional_fields),
                rule_trace=[],
                comparison_metrics={},
                calibration_status=self.t.calibration_status,
                research_disclaimer=RESEARCH_DISCLAIMER,
            )

        rules: List[RuleEvaluation] = []

        # 1. Previous EOD Daily Range %
        rules.append(
            _evaluate_band(
                rule_id="R1_EOD_RANGE_PCT",
                metric_name="eod_daily_range_pct",
                value=eod.daily_range_pct,
                low_max=self.t.eod_range_pct_low_max,
                high_min=self.t.eod_range_pct_high_min,
                unit="%",
                rationale="Provisional index daily high-low range band; requires 10-session empirical calibration.",
            )
        )

        # 2. Previous EOD Realized Volatility %
        rules.append(
            _evaluate_band(
                rule_id="R2_EOD_RV_PCT",
                metric_name="eod_realized_vol_pct",
                value=eod.realized_vol_pct,
                low_max=self.t.rv_pct_low_max,
                high_min=self.t.rv_pct_high_min,
                unit="%",
                rationale="Provisional annualized EOD realized vol band; requires 10-session calibration.",
            )
        )

        # 3. Morning Opening Gap Magnitude %
        abs_gap_pct = abs(float(morning.opening_gap_pct))
        rules.append(
            _evaluate_band(
                rule_id="R3_OPENING_GAP_ABS_PCT",
                metric_name="abs_opening_gap_pct",
                value=abs_gap_pct,
                low_max=self.t.gap_pct_low_max,
                high_min=self.t.gap_pct_high_min,
                unit="%",
                rationale="Provisional overnight gap magnitude vs previous EOD close; requires calibration.",
            )
        )

        # 4. Morning Realized Volatility %
        rules.append(
            _evaluate_band(
                rule_id="R4_MORNING_RV_PCT",
                metric_name="morning_realized_vol_pct",
                value=morning.morning_realized_vol_pct,
                low_max=self.t.rv_pct_low_max,
                high_min=self.t.rv_pct_high_min,
                unit="%",
                rationale="Provisional 09:15-09:30 IST annualized realized vol band; sensitive to short window noise.",
            )
        )

        # 5. Morning-to-EOD RV Ratio (optional; only when both RV metrics exist)
        rv_ratio: Optional[float] = None
        if (
            eod.realized_vol_pct is not None
            and eod.realized_vol_pct > 0
            and morning.morning_realized_vol_pct is not None
        ):
            rv_ratio = round(morning.morning_realized_vol_pct / eod.realized_vol_pct, 4)
        rules.append(
            _evaluate_band(
                rule_id="R5_RV_MORNING_TO_EOD_RATIO",
                metric_name="rv_morning_to_eod_ratio",
                value=rv_ratio,
                low_max=self.t.rv_contraction_ratio_low_max,
                high_min=self.t.rv_expansion_ratio_high_min,
                unit="x",
                rationale="Compares morning RV intensity against previous EOD baseline; requires calibration.",
            )
        )

        # 6. India VIX Level & Surge (optional)
        vix_val = morning.india_vix if morning.india_vix is not None else eod.india_vix
        vix_rule = _evaluate_band(
            rule_id="R6_INDIA_VIX_LEVEL",
            metric_name="india_vix",
            value=vix_val,
            low_max=self.t.vix_low_max,
            high_min=self.t.vix_high_min,
            unit="",
            rationale="Provisional India VIX regime band; optional when feed omits VIX.",
        )
        if (
            vix_rule.vote != "HIGH"
            and morning.india_vix_change_from_eod_pct is not None
            and morning.india_vix_change_from_eod_pct >= self.t.vix_surge_pct_high_min
        ):
            vix_rule = RuleEvaluation(
                rule_id="R6_INDIA_VIX_LEVEL",
                metric_name="india_vix",
                observed_value=vix_rule.observed_value,
                threshold_summary=f"{vix_rule.threshold_summary}; or VIX surge >= +{self.t.vix_surge_pct_high_min}%",
                vote="HIGH",
                requires_calibration=True,
                rationale=f"India VIX surged +{morning.india_vix_change_from_eod_pct:.2f}% from EOD.",
            )
        rules.append(vix_rule)

        # 7. ATM Implied Volatility Level & EOD-to-Morning Expansion (optional)
        iv_val = morning.atm_iv_pct if morning.atm_iv_pct is not None else eod.atm_iv_pct
        iv_rule = _evaluate_band(
            rule_id="R7_ATM_IV_PCT",
            metric_name="atm_iv_pct",
            value=iv_val,
            low_max=self.t.atm_iv_low_max,
            high_min=self.t.atm_iv_high_min,
            unit="%",
            rationale="Provisional ATM IV band; optional when option-chain IV is unavailable.",
        )
        if iv_rule.vote != "HIGH" and morning.iv_change_from_eod_pts is not None:
            if morning.iv_change_from_eod_pts >= self.t.iv_expansion_pts_high_min:
                iv_rule = RuleEvaluation(
                    rule_id="R7_ATM_IV_PCT",
                    metric_name="atm_iv_pct",
                    observed_value=iv_rule.observed_value,
                    threshold_summary=f"{iv_rule.threshold_summary}; or IV expansion >= +{self.t.iv_expansion_pts_high_min} pts",
                    vote="HIGH",
                    requires_calibration=True,
                    rationale=f"ATM IV expanded +{morning.iv_change_from_eod_pts:.2f} vol pts vs EOD.",
                )
            elif (
                iv_rule.vote == "NORMAL"
                and morning.iv_change_from_eod_pts <= self.t.iv_contraction_pts_low_max
            ):
                iv_rule = RuleEvaluation(
                    rule_id="R7_ATM_IV_PCT",
                    metric_name="atm_iv_pct",
                    observed_value=iv_rule.observed_value,
                    threshold_summary=f"{iv_rule.threshold_summary}; or IV contraction <= {self.t.iv_contraction_pts_low_max} pts",
                    vote="LOW",
                    requires_calibration=True,
                    rationale=f"ATM IV contracted {morning.iv_change_from_eod_pts:.2f} vol pts vs EOD.",
                )
        rules.append(iv_rule)

        evaluated = [r for r in rules if r.vote != "UNAVAILABLE"]
        available_metrics = [r.metric_name for r in evaluated]
        missing_optional = [r.metric_name for r in rules if r.vote == "UNAVAILABLE"]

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

        if len(evaluated) < self.t.min_required_metrics:
            return ClassificationResult(
                instrument=instrument,
                trading_date=m_date,
                prev_eod_date=e_date,
                regime=REGIME_INSUFFICIENT,
                confidence="NONE",
                summary_reasons=[
                    f"Only {len(evaluated)} volatility metric(s) available; minimum {self.t.min_required_metrics} required"
                ],
                available_metrics=available_metrics,
                missing_optional_metrics=missing_optional,
                rule_trace=rules,
                comparison_metrics=comparison_metrics,
                calibration_status=self.t.calibration_status,
                research_disclaimer=RESEARCH_DISCLAIMER,
            )

        high_votes = sum(1 for r in evaluated if r.vote == "HIGH")
        low_votes = sum(1 for r in evaluated if r.vote == "LOW")
        normal_votes = sum(1 for r in evaluated if r.vote == "NORMAL")
        total_votes = len(evaluated)

        # Transparent deterministic aggregation rule:
        # 1. >=2 HIGH metrics (or >=50% HIGH when fewer than 4 metrics) -> HIGH VOLATILITY
        # 2. 0 HIGH metrics and strictly more LOW than NORMAL (at least >=50% LOW) -> LOW VOLATILITY
        # 3. Otherwise -> NORMAL VOLATILITY
        if high_votes >= 2 or (high_votes >= 1 and high_votes * 2 >= total_votes and low_votes == 0):
            regime = REGIME_HIGH_VOL
            top_votes = high_votes
        elif high_votes == 0 and low_votes * 2 >= total_votes and low_votes > normal_votes:
            regime = REGIME_LOW_VOL
            top_votes = low_votes
        else:
            regime = REGIME_NORMAL_VOL
            top_votes = max(normal_votes, total_votes - high_votes - low_votes)

        completeness_ratio = total_votes / len(rules)
        agreement_ratio = top_votes / total_votes
        if completeness_ratio >= 0.70 and agreement_ratio >= 0.60:
            confidence = "HIGH"
        elif completeness_ratio >= 0.40 and agreement_ratio >= 0.45:
            confidence = "MEDIUM"
        else:
            confidence = "LOW"

        summary_reasons = [
            f"Votes across {total_votes}/{len(rules)} metrics: HIGH={high_votes}, NORMAL={normal_votes}, LOW={low_votes}.",
            f"EOD range={eod.daily_range_pct:.2f}%, gap={morning.opening_gap_pct:+.2f}%, IV={morning.iv_direction}.",
        ]
        if missing_optional:
            summary_reasons.append(f"Unavailable optional metrics: {', '.join(missing_optional)}.")

        return ClassificationResult(
            instrument=instrument,
            trading_date=m_date,
            prev_eod_date=e_date,
            regime=regime,
            confidence=confidence,
            summary_reasons=summary_reasons,
            available_metrics=available_metrics,
            missing_optional_metrics=missing_optional,
            rule_trace=rules,
            comparison_metrics=comparison_metrics,
            calibration_status=self.t.calibration_status,
            research_disclaimer=RESEARCH_DISCLAIMER,
        )
```

### `shadow_observer/storage.py`
```python
"""Isolated storage, duplicate-snapshot guard, and independent logging for P1 Shadow Observer."""

from __future__ import annotations

import json
import logging
import os
from typing import Any, Dict, Optional, Tuple

from shadow_observer.config import ShadowObserverConfig
from shadow_observer.models import ClassificationResult, EODSnapshot, MorningSnapshot


def create_shadow_logger(log_dir: str, name: str = "shadow_observer.p1") -> logging.Logger:
    """Creates an isolated logger writing only inside shadow_data/p1/logs."""
    os.makedirs(log_dir, exist_ok=True)
    log_path = os.path.join(log_dir, "shadow_observer_p1.log")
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
    """Atomic, path-guarded, idempotent persistence for P1 snapshots, state, and reports."""

    def __init__(self, cfg: ShadowObserverConfig) -> None:
        self.cfg = cfg
        self.root = os.path.abspath(cfg.data_root)
        self._assert_safe_root(self.root)
        self.snapshots_dir = os.path.join(self.root, "snapshots")
        self.reports_dir = os.path.join(self.root, "reports")
        self.logs_dir = os.path.join(self.root, "logs")
        self.state_dir = os.path.join(self.root, "state")
        self.state_path = os.path.join(self.state_dir, "observer_state.json")
        self.history_jsonl_path = os.path.join(self.reports_dir, "p1_classifications.jsonl")
        for d in (self.snapshots_dir, self.reports_dir, self.logs_dir, self.state_dir):
            os.makedirs(d, exist_ok=True)

    def _assert_safe_root(self, candidate: str) -> None:
        norm = os.path.normcase(os.path.abspath(candidate))
        for prefix in self.cfg.forbidden_write_prefixes:
            p_norm = os.path.normcase(os.path.abspath(prefix))
            if norm == p_norm or norm.startswith(p_norm + os.sep):
                raise ValueError(
                    f"Unsafe data_root {candidate!r}: overlaps protected SwingPilot path {prefix!r}"
                )

    def _atomic_write_text(self, target_path: str, content: str) -> None:
        abs_target = os.path.abspath(target_path)
        self._assert_safe_root(abs_target)
        parent = os.path.dirname(abs_target)
        if parent:
            os.makedirs(parent, exist_ok=True)
        tmp_path = f"{abs_target}.{os.getpid()}.tmp"
        with open(tmp_path, "w", encoding="utf-8") as f:
            f.write(content)
        os.replace(tmp_path, abs_target)

    def _atomic_write_json(self, target_path: str, data: Any) -> None:
        self._atomic_write_text(target_path, json.dumps(data, indent=2, ensure_ascii=False) + "\n")

    def load_state(self) -> Dict[str, Any]:
        if not os.path.isfile(self.state_path):
            return {
                "eod_snapshots": {},
                "morning_snapshots": {},
                "session_classifications": {},
                "eligible_sessions": [],
                "partial_failures": [],
            }
        try:
            with open(self.state_path, "r", encoding="utf-8") as f:
                data = json.load(f)
            if isinstance(data, dict):
                data.setdefault("eod_snapshots", {})
                data.setdefault("morning_snapshots", {})
                data.setdefault("session_classifications", {})
                data.setdefault("eligible_sessions", [])
                data.setdefault("partial_failures", [])
                return data
        except Exception:
            pass
        return {
            "eod_snapshots": {},
            "morning_snapshots": {},
            "session_classifications": {},
            "eligible_sessions": [],
            "partial_failures": [],
        }

    def save_state(self, state: Dict[str, Any]) -> None:
        self._atomic_write_json(self.state_path, state)

    def save_eod_snapshot(
        self,
        snapshot: EODSnapshot,
        allow_overwrite: bool = False,
    ) -> Tuple[str, str]:
        """Persists EOD snapshot idempotently. Returns (status, file_path)."""
        key = f"{snapshot.instrument}:{snapshot.trading_date}"
        out_path = os.path.join(
            self.snapshots_dir, f"eod_{snapshot.instrument}_{snapshot.trading_date}.json"
        )
        state = self.load_state()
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
            "trading_date": snapshot.trading_date,
            "instrument": snapshot.instrument,
        }
        self.save_state(state)
        return "SAVED", out_path

    def load_eod_snapshot(self, instrument: str, trading_date: str) -> Optional[Dict[str, Any]]:
        path = os.path.join(self.snapshots_dir, f"eod_{instrument.upper()}_{trading_date}.json")
        if not os.path.isfile(path):
            return None
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)

    def save_morning_snapshot(
        self,
        snapshot: MorningSnapshot,
        allow_overwrite: bool = False,
    ) -> Tuple[str, str]:
        """Persists Morning snapshot idempotently. Returns (status, file_path)."""
        key = f"{snapshot.instrument}:{snapshot.trading_date}"
        out_path = os.path.join(
            self.snapshots_dir, f"morning_{snapshot.instrument}_{snapshot.trading_date}.json"
        )
        state = self.load_state()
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
            "trading_date": snapshot.trading_date,
            "instrument": snapshot.instrument,
        }
        self.save_state(state)
        return "SAVED", out_path

    def record_classification(
        self,
        result: ClassificationResult,
        eligible_session: bool,
        allow_overwrite: bool = False,
    ) -> str:
        """Records classification result idempotently in state and JSONL history."""
        key = f"{result.instrument}:{result.trading_date}"
        state = self.load_state()
        if key in state["session_classifications"] and not allow_overwrite:
            return "DUPLICATE_SKIPPED"

        payload = result.to_dict()
        state["session_classifications"][key] = payload
        if eligible_session and result.regime != "INSUFFICIENT DATA":
            if result.trading_date not in state["eligible_sessions"]:
                state["eligible_sessions"].append(result.trading_date)
                state["eligible_sessions"].sort()
        self.save_state(state)

        self._assert_safe_root(self.history_jsonl_path)
        with open(self.history_jsonl_path, "a", encoding="utf-8") as f:
            f.write(json.dumps(payload, ensure_ascii=False) + "\n")
        return "RECORDED"

    def write_report_files(self, filename_stem: str, json_payload: Dict[str, Any], markdown_text: str) -> Tuple[str, str]:
        json_path = os.path.join(self.reports_dir, f"{filename_stem}.json")
        md_path = os.path.join(self.reports_dir, f"{filename_stem}.md")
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
            from shadow_observer.models import FuturesContext

            futures_obj = FuturesContext(**fc) if isinstance(fc, dict) else None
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
        state = self.storage.load_state()
        state["partial_failures"].append(
            {
                "stage": stage,
                "instrument": instrument,
                "trading_date": trading_date,
                "error": error,
                "recorded_at_ist": datetime.datetime.now(IST).isoformat(),
            }
        )
        self.storage.save_state(state)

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

---

## 3. Complete `tests/test_shadow_observer_p1.py`

```python
"""Offline unit and scenario tests for SwingPilot P1 Shadow Observer."""

from __future__ import annotations

import ast
import datetime
import json
import math
import os
import sys
import tempfile
import unittest
from typing import List

REPO_ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
if REPO_ROOT not in sys.path:
    sys.path.insert(0, REPO_ROOT)

from shadow_observer import (
    ClassificationResult,
    ShadowObserverConfig,
    ShadowObserverController,
)
from shadow_observer.config import IST
from shadow_observer.models import (
    REGIME_HIGH_VOL,
    REGIME_INSUFFICIENT,
    REGIME_LOW_VOL,
    REGIME_NORMAL_VOL,
    FuturesContext,
    OHLCVBar,
)
from shadow_observer.providers import (
    MockDataProvider,
    RawEODInput,
    RawMorningInput,
    StaticFixtureProvider,
)


def _make_bars(
    date_str: str,
    start_hhmm: str,
    closes: List[float],
    step_min: int = 3,
    spread: float = 4.0,
) -> List[OHLCVBar]:
    hh, mm = map(int, start_hhmm.split(":"))
    base_dt = datetime.datetime.fromisoformat(f"{date_str}T{hh:02d}:{mm:02d}:00+05:30")
    bars: List[OHLCVBar] = []
    prev_c = closes[0]
    for idx, c in enumerate(closes):
        ts = base_dt + datetime.timedelta(minutes=idx * step_min)
        o = prev_c
        h = max(o, c) + spread
        l = min(o, c) - spread
        bars.append(
            OHLCVBar(
                timestamp_ist=ts.isoformat(),
                open=round(o, 2),
                high=round(h, 2),
                low=round(l, 2),
                close=round(c, 2),
                volume=1000.0 + idx * 100.0,
            )
        )
        prev_c = c
    return bars


def _sample_eod(
    instrument: str = "NIFTY",
    trading_date: str = "2026-12-07",
    base_price: float = 26000.0,
    range_pts: float = 220.0,
    bar_closes: List[float] | None = None,
    india_vix: float | None = 14.5,
    india_vix_prev: float | None = 14.2,
    atm_iv: float | None = 14.8,
    expiry_date: str = "2026-12-10",
    dte: int = 3,
) -> RawEODInput:
    closes = bar_closes or [
        base_price - 20,
        base_price,
        base_price + 15,
        base_price - 10,
        base_price + 5,
        base_price + 18,
    ]
    bars = _make_bars(trading_date, "15:00", closes, spread=5.0)
    return RawEODInput(
        instrument=instrument,
        trading_date=trading_date,
        source_timestamp_ist=f"{trading_date}T15:30:00+05:30",
        index_open=base_price - 40.0,
        index_high=base_price + range_pts / 2.0,
        index_low=base_price - range_pts / 2.0,
        index_close=base_price,
        bars=bars,
        india_vix=india_vix,
        india_vix_prev_close=india_vix_prev,
        atm_strike=round(base_price / 100.0) * 100.0,
        atm_iv_pct=atm_iv,
        expiry_date=expiry_date,
        dte=dte,
        futures_context=FuturesContext(
            symbol=f"{instrument}29DEC26FUT",
            exchange="NFO" if instrument == "NIFTY" else "BFO",
            close=base_price + 45.0,
            volume=150000.0,
        ),
        provider_name="mock_offline",
    )


def _sample_morning(
    instrument: str = "NIFTY",
    trading_date: str = "2026-12-08",
    open_price: float = 26060.0,
    morning_price: float = 26085.0,
    bar_closes: List[float] | None = None,
    india_vix: float | None = 14.9,
    atm_iv: float | None = 15.1,
    ce_prem: float | None = 185.0,
    pe_prem: float | None = 175.0,
    expiry_date: str = "2026-12-10",
    dte: int = 2,
    ts_str: str | None = None,
    index_volume: float | None = 0.0,
    fut_opt_volume: float | None = 42000.0,
) -> RawMorningInput:
    closes = bar_closes or [
        open_price,
        open_price + 10.0,
        open_price + 5.0,
        open_price + 18.0,
        morning_price,
    ]
    bars = _make_bars(trading_date, "09:15", closes, spread=4.0)
    hi = max(open_price, morning_price, max(closes)) + 15.0
    lo = min(open_price, morning_price, min(closes)) - 15.0
    return RawMorningInput(
        instrument=instrument,
        trading_date=trading_date,
        source_timestamp_ist=ts_str if ts_str is not None else f"{trading_date}T09:28:00+05:30",
        open_price=open_price,
        morning_high=hi,
        morning_low=lo,
        morning_price=morning_price,
        bars=bars,
        index_volume=index_volume,
        futures_or_option_volume=fut_opt_volume,
        india_vix=india_vix,
        atm_strike=round(morning_price / 100.0) * 100.0 if math.isfinite(morning_price) else None,
        atm_ce_symbol=f"{instrument}10DEC2626100CE",
        atm_pe_symbol=f"{instrument}10DEC2626100PE",
        atm_ce_premium=ce_prem,
        atm_pe_premium=pe_prem,
        atm_iv_pct=atm_iv,
        expiry_date=expiry_date,
        dte=dte,
        provider_name="mock_offline",
    )


class TestShadowObserverP1(unittest.TestCase):
    def setUp(self) -> None:
        self.tmp_dir = tempfile.TemporaryDirectory()
        self.cfg = ShadowObserverConfig(data_root=os.path.join(self.tmp_dir.name, "shadow_p1"))
        self.provider = MockDataProvider()
        self.ref_now = datetime.datetime.fromisoformat("2026-12-08T09:29:00+05:30")

    def tearDown(self) -> None:
        import logging

        logger = logging.getLogger("shadow_observer.p1")
        for h in list(logger.handlers):
            logger.removeHandler(h)
            try:
                h.close()
            except Exception:
                pass
        self.tmp_dir.cleanup()

    def test_01_valid_complete_snapshots_and_regimes(self) -> None:
        # NORMAL VOLATILITY across NIFTY & SENSEX
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07", base_price=26000.0, range_pts=220.0))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08", open_price=26065.0, morning_price=26085.0))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0, range_pts=720.0))
        self.provider.register_morning(_sample_morning("SENSEX", "2026-12-08", open_price=84200.0, morning_price=84260.0))

        ctrl = ShadowObserverController(self.provider, self.cfg)
        eod_res = ctrl.collect_eod("2026-12-07", reference_now_ist=datetime.datetime.fromisoformat("2026-12-07T15:35:00+05:30"))
        self.assertEqual(eod_res["NIFTY"]["status"], "SAVED")
        self.assertEqual(eod_res["SENSEX"]["status"], "SAVED")

        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        instruments = out["session_report"]["instruments"]
        self.assertEqual(instruments["NIFTY"]["classification"]["regime"], REGIME_NORMAL_VOL)
        self.assertEqual(instruments["SENSEX"]["classification"]["regime"], REGIME_NORMAL_VOL)
        self.assertTrue(os.path.isfile(out["session_report"]["report_files"]["json"]))
        self.assertTrue(os.path.isfile(out["session_report"]["report_files"]["markdown"]))

    def test_02_high_and_low_volatility_classifications(self) -> None:
        # HIGH VOLATILITY day
        hi_closes_eod = [26000.0, 26120.0, 25940.0, 26180.0, 25990.0, 26240.0]
        hi_closes_morn = [26480.0, 26390.0, 26520.0, 26410.0, 26590.0]
        self.provider.register_eod(
            _sample_eod(
                "NIFTY",
                "2026-12-07",
                base_price=26000.0,
                range_pts=450.0,
                bar_closes=hi_closes_eod,
                india_vix=19.8,
                india_vix_prev=18.2,
                atm_iv=21.5,
            )
        )
        self.provider.register_morning(
            _sample_morning(
                "NIFTY",
                "2026-12-08",
                open_price=26250.0,
                morning_price=26590.0,
                bar_closes=hi_closes_morn,
                india_vix=21.2,
                atm_iv=23.5,
            )
        )
        # LOW VOLATILITY day on SENSEX
        lo_closes_eod = [84000.0, 84005.0, 84002.0, 84008.0, 84006.0, 84010.0]
        lo_closes_morn = [84040.0, 84042.0, 84041.0, 84044.0, 84045.0]
        self.provider.register_eod(
            _sample_eod(
                "SENSEX",
                "2026-12-07",
                base_price=84000.0,
                range_pts=250.0,
                bar_closes=lo_closes_eod,
                india_vix=10.8,
                india_vix_prev=11.0,
                atm_iv=10.2,
            )
        )
        self.provider.register_morning(
            _sample_morning(
                "SENSEX",
                "2026-12-08",
                open_price=84040.0,
                morning_price=84045.0,
                bar_closes=lo_closes_morn,
                india_vix=10.6,
                atm_iv=9.8,
            )
        )

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_HIGH_VOL)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_LOW_VOL)

    def test_03_missing_india_vix_still_classifies_gracefully(self) -> None:
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07", india_vix=None, india_vix_prev=None))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08", india_vix=None))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0, india_vix=None))
        self.provider.register_morning(_sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84120.0, india_vix=None))

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        nifty_cls = out["session_report"]["instruments"]["NIFTY"]["classification"]
        self.assertIn(nifty_cls["regime"], (REGIME_LOW_VOL, REGIME_NORMAL_VOL, REGIME_HIGH_VOL))
        self.assertIn("india_vix", nifty_cls["missing_optional_metrics"])

    def test_04_missing_atm_iv_still_classifies_gracefully(self) -> None:
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07", atm_iv=None))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08", atm_iv=None))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0, atm_iv=None))
        self.provider.register_morning(_sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84120.0, atm_iv=None))

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        nifty_cls = out["session_report"]["instruments"]["NIFTY"]["classification"]
        self.assertIn(nifty_cls["regime"], (REGIME_LOW_VOL, REGIME_NORMAL_VOL, REGIME_HIGH_VOL))
        self.assertEqual(nifty_cls["comparison_metrics"]["iv_direction"], "UNAVAILABLE")
        self.assertIn("atm_iv_pct", nifty_cls["missing_optional_metrics"])

    def test_05_stale_data_and_outside_window_rejected(self) -> None:
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        # Stale morning snapshot (09:21:00 checked at 09:29:00 -> 480s > 300s max staleness)
        self.provider.register_morning(
            _sample_morning("NIFTY", "2026-12-08", ts_str="2026-12-08T09:21:00+05:30")
        )
        # Outside 09:20-09:30 observation window (09:42:00)
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0))
        self.provider.register_morning(
            _sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84120.0, ts_str="2026-12-08T09:42:00+05:30")
        )

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        nifty_out = out["session_report"]["instruments"]["NIFTY"]
        sensex_out = out["session_report"]["instruments"]["SENSEX"]
        self.assertEqual(nifty_out["validation"]["status_code"], "STALE_DATA")
        self.assertEqual(nifty_out["classification"]["regime"], REGIME_INSUFFICIENT)
        self.assertEqual(sensex_out["validation"]["status_code"], "OUTSIDE_OBSERVATION_WINDOW")
        self.assertEqual(sensex_out["classification"]["regime"], REGIME_INSUFFICIENT)

    def test_06_missing_timestamps_rejected(self) -> None:
        eod = _sample_eod("NIFTY", "2026-12-07")
        eod.source_timestamp_ist = None
        self.provider.register_eod(eod)
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08", ts_str=""))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0))
        self.provider.register_morning(_sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84120.0, ts_str=""))

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["validation"]["status_code"], "MISSING_TIMESTAMP")

    def test_07_invalid_or_incomplete_ohlcv_rejected(self) -> None:
        bad_eod = _sample_eod("NIFTY", "2026-12-07")
        bad_eod.index_high = bad_eod.index_low - 10.0  # high < low
        self.provider.register_eod(bad_eod)
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08"))

        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0))
        bad_morn = _sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84150.0)
        bad_morn.morning_price = math.nan
        self.provider.register_morning(bad_morn)

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["validation"]["status_code"], "INVALID_OHLCV")
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_INSUFFICIENT)

        # Negative volume must also be rejected as INVALID_OHLCV
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08", index_volume=-50.0, fut_opt_volume=None))
        out_neg = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out_neg["session_report"]["instruments"]["NIFTY"]["validation"]["status_code"], "INVALID_OHLCV")
        ctrl.close()

    def test_08_different_trading_dates_and_expiry_contexts(self) -> None:
        # 0-DTE expiry context vs weekly expiry + date ordering check
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-09", expiry_date="2026-12-10", dte=1))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-10", expiry_date="2026-12-10", dte=0))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-09", base_price=84000.0, expiry_date="2026-12-10", dte=1))
        self.provider.register_morning(_sample_morning("SENSEX", "2026-12-10", open_price=84100.0, morning_price=84150.0, expiry_date="2026-12-10", dte=0))

        ctrl = ShadowObserverController(self.provider, self.cfg)
        ref_dec10 = datetime.datetime.fromisoformat("2026-12-10T09:29:00+05:30")
        out = ctrl.run_morning_session("2026-12-10", "2026-12-09", reference_now_ist=ref_dec10)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["comparison_metrics"]["dte"], 0)
        # Inverted dates (morning <= eod) must fail validation
        out_inv = ctrl.run_morning_session("2026-12-09", "2026-12-10", reference_now_ist=ref_dec10)
        self.assertEqual(out_inv["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)

    def test_09_market_holidays_and_weekends_excluded(self) -> None:
        ctrl = ShadowObserverController(self.provider, self.cfg)
        # Saturday 2026-12-12
        out_wknd = ctrl.run_morning_session("2026-12-12", "2026-12-11")
        self.assertEqual(out_wknd["session_report"]["instruments"]["NIFTY"]["status"], "WEEKEND_SATURDAY")
        self.assertEqual(out_wknd["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)
        # Configured holiday Christmas 2026-12-25
        out_hol = ctrl.run_morning_session("2026-12-25", "2026-12-24")
        self.assertEqual(out_hol["session_report"]["instruments"]["NIFTY"]["status"], "MARKET_HOLIDAY")
        self.assertEqual(out_hol["experiment_summary"]["eligible_sessions_completed"], 0)

    def test_10_duplicate_snapshots_and_restart_idempotency(self) -> None:
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08"))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0))
        self.provider.register_morning(_sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84150.0))

        ctrl1 = ShadowObserverController(self.provider, self.cfg)
        e1 = ctrl1.collect_eod("2026-12-07")
        self.assertEqual(e1["NIFTY"]["status"], "SAVED")
        e2 = ctrl1.collect_eod("2026-12-07")
        self.assertEqual(e2["NIFTY"]["status"], "DUPLICATE_IDENTICAL")

        # Simulate restart: new controller instance with empty provider for EOD reads persisted disk EOD
        provider_restart = MockDataProvider()
        provider_restart.register_morning(_sample_morning("NIFTY", "2026-12-08"))
        provider_restart.register_morning(_sample_morning("SENSEX", "2026-12-08", open_price=84100.0, morning_price=84150.0))

        ctrl2 = ShadowObserverController(provider_restart, self.cfg)
        run1 = ctrl2.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(run1["session_report"]["instruments"]["NIFTY"]["record_status"], "RECORDED")
        # Repeated execution for same trading_date must deduplicate cleanly
        run2 = ctrl2.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(run2["session_report"]["instruments"]["NIFTY"]["status"], "DUPLICATE_IDENTICAL")
        self.assertEqual(run2["session_report"]["instruments"]["NIFTY"]["record_status"], "DUPLICATE_SKIPPED")
        self.assertEqual(run2["experiment_summary"]["eligible_sessions_completed"], 1)

    def test_11_partial_collection_failure_and_recovery(self) -> None:
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07"))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08"))
        self.provider.register_eod(_sample_eod("SENSEX", "2026-12-07", base_price=84000.0))
        self.provider.register_morning_error("SENSEX", "2026-12-08", RuntimeError("Simulated fixture read timeout"))

        ctrl = ShadowObserverController(self.provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_NORMAL_VOL)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["status"], "PARTIAL_FAILURE")
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_INSUFFICIENT)

        # Next session recovers cleanly after clearing error
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-08"))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-09"))
        self.provider.register_eod(
            _sample_eod(
                "SENSEX",
                "2026-12-08",
                base_price=84000.0,
                range_pts=720.0,
                bar_closes=[83920.0, 84000.0, 84060.0, 83960.0, 84030.0, 84080.0],
            )
        )
        self.provider.register_morning(
            _sample_morning(
                "SENSEX",
                "2026-12-09",
                open_price=84220.0,
                morning_price=84310.0,
                bar_closes=[84220.0, 84260.0, 84240.0, 84290.0, 84310.0],
            )
        )
        ref_dec09 = datetime.datetime.fromisoformat("2026-12-09T09:29:00+05:30")
        out_rec = ctrl.run_morning_session("2026-12-09", "2026-12-08", reference_now_ist=ref_dec09)
        self.assertEqual(out_rec["session_report"]["instruments"]["SENSEX"]["classification"]["regime"], REGIME_NORMAL_VOL)

    def test_12_insufficient_data_when_below_min_metrics(self) -> None:
        # Remove intraday bars, VIX, and ATM IV -> only EOD range + gap (2 metrics) would pass,
        # so require min_required_metrics=3 in custom config to verify threshold gate.
        strict_t = ShadowObserverConfig(
            data_root=os.path.join(self.tmp_dir.name, "strict_p1"),
        )
        from dataclasses import replace

        strict_cfg = replace(strict_t, thresholds=replace(strict_t.thresholds, min_required_metrics=3))
        self.provider.register_eod(_sample_eod("NIFTY", "2026-12-07", bar_closes=[], india_vix=None, atm_iv=None))
        self.provider.register_morning(_sample_morning("NIFTY", "2026-12-08", bar_closes=[], india_vix=None, atm_iv=None))
        # Empty bars in _sample_eod defaults via `or`, so explicitly clear bars:
        raw_eod = _sample_eod("NIFTY", "2026-12-07", india_vix=None, atm_iv=None)
        raw_eod.bars = []
        raw_morn = _sample_morning("NIFTY", "2026-12-08", india_vix=None, atm_iv=None)
        raw_morn.bars = []
        self.provider.register_eod(raw_eod)
        self.provider.register_morning(raw_morn)

        ctrl = ShadowObserverController(self.provider, strict_cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_INSUFFICIENT)

    def test_13_static_fixture_provider_replay(self) -> None:
        fixture_dir = os.path.join(self.tmp_dir.name, "fixtures")
        os.makedirs(os.path.join(fixture_dir, "eod"), exist_ok=True)
        os.makedirs(os.path.join(fixture_dir, "morning"), exist_ok=True)

        eod_payload = {
            "instrument": "NIFTY",
            "trading_date": "2026-12-07",
            "source_timestamp_ist": "2026-12-07T15:30:00+05:30",
            "index_open": 26000.0,
            "index_high": 26150.0,
            "index_low": 25920.0,
            "index_close": 26080.0,
            "india_vix": 14.2,
            "india_vix_prev_close": 13.9,
            "atm_iv_pct": 14.5,
            "bars": [
                {"timestamp_ist": "2026-12-07T15:00:00+05:30", "open": 26050, "high": 26070, "low": 26040, "close": 26060},
                {"timestamp_ist": "2026-12-07T15:03:00+05:30", "open": 26060, "high": 26080, "low": 26055, "close": 26072},
                {"timestamp_ist": "2026-12-07T15:06:00+05:30", "open": 26072, "high": 26085, "low": 26068, "close": 26080},
            ],
        }
        morn_payload = {
            "instrument": "NIFTY",
            "trading_date": "2026-12-08",
            "source_timestamp_ist": "2026-12-08T09:27:00+05:30",
            "open_price": 26140.0,
            "morning_high": 26165.0,
            "morning_low": 26120.0,
            "morning_price": 26155.0,
            "india_vix": 14.4,
            "atm_iv_pct": 14.7,
            "atm_ce_premium": 180.0,
            "atm_pe_premium": 170.0,
            "bars": [
                {"timestamp_ist": "2026-12-08T09:15:00+05:30", "open": 26140, "high": 26150, "low": 26130, "close": 26145},
                {"timestamp_ist": "2026-12-08T09:18:00+05:30", "open": 26145, "high": 26160, "low": 26140, "close": 26150},
                {"timestamp_ist": "2026-12-08T09:21:00+05:30", "open": 26150, "high": 26165, "low": 26145, "close": 26155},
            ],
        }
        with open(os.path.join(fixture_dir, "eod", "NIFTY_2026-12-07.json"), "w", encoding="utf-8") as f:
            json.dump(eod_payload, f)
        with open(os.path.join(fixture_dir, "morning", "NIFTY_2026-12-08.json"), "w", encoding="utf-8") as f:
            json.dump(morn_payload, f)

        provider = StaticFixtureProvider(fixture_dir)
        ctrl = ShadowObserverController(provider, self.cfg)
        out = ctrl.run_morning_session("2026-12-08", "2026-12-07", reference_now_ist=self.ref_now)
        self.assertEqual(out["session_report"]["instruments"]["NIFTY"]["classification"]["regime"], REGIME_NORMAL_VOL)
        self.assertEqual(out["session_report"]["instruments"]["SENSEX"]["status"], "MISSING_EOD_SNAPSHOT")

    def test_14_isolation_and_zero_trading_dependency_guards(self) -> None:
        # 1. Live API must remain blocked
        with self.assertRaises(RuntimeError):
            ShadowObserverController(self.provider, ShadowObserverConfig(allow_live_api=True, data_root=self.cfg.data_root))

        # 2. Protected write paths must be rejected
        with self.assertRaises(ValueError):
            ShadowObserverController(self.provider, ShadowObserverConfig(data_root=os.path.join(REPO_ROOT, "logs", "bad")))

        # 3. AST import audit: shadow_observer must NOT import broker/engine/openalgo modules
        forbidden_modules = {"broker_adapter", "config", "openalgo", "engines", "morning_launch"}
        pkg_dir = os.path.join(REPO_ROOT, "shadow_observer")
        for fname in os.listdir(pkg_dir):
            if not fname.endswith(".py"):
                continue
            with open(os.path.join(pkg_dir, fname), "r", encoding="utf-8") as f:
                tree = ast.parse(f.read(), filename=fname)
            for node in ast.walk(tree):
                if isinstance(node, ast.Import):
                    for alias in node.names:
                        top = alias.name.split(".")[0]
                        self.assertNotIn(top, forbidden_modules, f"Forbidden import {alias.name} in {fname}")
                elif isinstance(node, ast.ImportFrom) and node.module:
                    top = node.module.split(".")[0]
                    self.assertNotIn(top, forbidden_modules, f"Forbidden import {node.module} in {fname}")

        # 4. Existing engines must NOT import shadow_observer
        for rel in (
            os.path.join("engines", "options_momentum", "engine.py"),
            os.path.join("engines", "equity_intraday", "engine.py"),
            os.path.join("engines", "liquidity_vwap", "engine.py"),
            os.path.join("engines", "liquidity_vwap", "live_runner.py"),
            "broker_adapter.py",
            "config.py",
        ):
            with open(os.path.join(REPO_ROOT, rel), "r", encoding="utf-8") as f:
                content = f.read()
            self.assertNotIn("shadow_observer", content, f"Protected module {rel} references shadow_observer")


if __name__ == "__main__":
    unittest.main()
```

---

## 4. All Six Shadow Observer Documentation Files

### `docs/SHADOW_OBSERVER_P1_SPEC.md`
````markdown
# SwingPilot — P1 Shadow Observer Specification
## EOD-to-Morning Volatility Context (Research Only)

- **Version:** `P1-Offline-v1.0`
- **Date:** `2026-12-07`
- **Branch:** `feature/shadow-observer-p1` (starting commit `badca1cd20084f8b7ed68b7061d1169017dd7892`)
- **Status:** Offline development complete; live data collection NOT authorized.

---

## 1. Objective & Scope

P1 Shadow Observer is a standalone, read-only research component designed to study whether previous trading-day End-Of-Day (EOD) volatility conditions provide useful context for the next trading day's morning (`09:20–09:30 AM IST`) options-buying environment.

- **Initial Instruments:** `NIFTY` Options (`NFO` / spot `NSE_INDEX:NIFTY`) and `SENSEX` Options (`BFO` / spot `BSE_INDEX:SENSEX`).
- **Initial Screening Experiment:** `10` eligible market sessions (shadow observation only). Ten sessions constitute an initial screening experiment, **not** proof of predictive performance.
- **Explicit Out-of-Scope:** P2 (Price & Volume Intelligence), P3 (OI & PCR Intelligence), P4 (Afternoon Market Intelligence), P5 (Options Greeks & Liquidity), signal generation, CE/PE directional recommendations, order placement, or paper-order simulation.

---

## 2. Observation Windows

### 2.1 Previous Trading-Day EOD Window
Captures:
- Index open, high, low, close (`index_open`, `index_high`, `index_low`, `index_close`).
- Daily high-low range in points and `% of close` (`daily_range_points`, `daily_range_pct`).
- Annualized realized volatility (`realized_vol_pct`) computed from intraday OHLCV bars (`intraday_log_return_*`) or fallback daily closes (`daily_close_log_return`).
- India VIX (`india_vix`), previous close, point change, and `%` change when available.
- ATM implied volatility (`atm_iv_pct`), ATM strike, expiry date, and DTE when available.
- Optional index futures context (`FuturesContext`: symbol, exchange, close, basis points/%, volume) when reliably available.

### 2.2 Next Trading-Day Morning Window (`09:20–09:30 AM IST`)
Captures:
- Morning open, high, low, and current index price (`open_price`, `morning_high`, `morning_low`, `morning_price`).
- Opening gap vs previous EOD close (`opening_gap_points`, `opening_gap_pct`).
- Initial volume (`initial_volume`, preferring `futures_or_option_volume` if index spot returns `0` or `None`, recorded explicitly with `volume_source`).
- Morning annualized realized volatility (`morning_realized_vol_pct`) from `09:15–09:30` intraday bars.
- ATM option CE/PE symbols, premiums, ATM straddle sum (`atm_straddle_premium`), and straddle `% of spot`.
- Morning India VIX and `%` change vs previous EOD.
- Morning ATM IV, vol-point delta vs EOD (`iv_change_from_eod_pts`), and direction (`EXPANDING`, `CONTRACTING`, `UNCHANGED`, or `UNAVAILABLE`).

---

## 3. Classification Outputs & Non-Trading Guardrail

Allowed regime labels (`shadow_observer/models.py`):
1. `HIGH VOLATILITY`
2. `NORMAL VOLATILITY`
3. `LOW VOLATILITY`
4. `INSUFFICIENT DATA`

Every `ClassificationResult` embeds:
- `calibration_status`: `"PROVISIONAL_REQUIRES_10_SESSION_CALIBRATION"`
- `research_disclaimer`: `"RESEARCH_OBSERVATION_ONLY_NOT_A_TRADING_SIGNAL_OR_CE_PE_RECOMMENDATION"`

This output must **never** be wired into SwingPilot entry/exit, sizing, or CE/PE selection logic during P1.

---

## 4. Transparent Classification Rules & Provisional Thresholds

Classification runs in two deterministic stages (`shadow_observer/classifier.py`):

### Stage 1 — Validation & Minimum Evidence Gate
1. `validate_session_pair()` checks:
   - Both dates are eligible trading days (not Saturday/Sunday, not in `market_holidays`).
   - `morning.trading_date > eod.trading_date` and calendar gap `<= max_eod_age_calendar_days` (`5`).
   - Valid IST timestamps on both EOD and Morning inputs; Morning timestamp within `09:20:00–09:30:00 IST` (when `enforce_morning_window=True`) and age `<= max_morning_staleness_sec` (`300.0s`).
   - Valid finite positive OHLC (`high >= max(open, close)`, `low <= min(open, close)`, `volume >= 0` when present).
2. At least `min_required_metrics = 2` non-`UNAVAILABLE` rules are required.
   If Stage 1 fails, regime is `INSUFFICIENT DATA` (`confidence="NONE"`).

### Stage 2 — Per-Metric Band Evaluation & Vote Aggregation
All thresholds below are **provisional** (`ThresholdCalibrationConfig` in `shadow_observer/config.py`) and **require calibration** after the 10-session screening experiment:

| Rule ID | Metric | Provisional LOW | Provisional NORMAL | Provisional HIGH | Calibration Status |
|---|---|---|---|---|---|
| `R1_EOD_RANGE_PCT` | `eod_daily_range_pct` | `< 0.60%` | `0.60% – <1.40%` | `>= 1.40%` | Requires calibration |
| `R2_EOD_RV_PCT` | `eod_realized_vol_pct` | `< 10.0%` | `10.0% – <20.0%` | `>= 20.0%` | Requires calibration |
| `R3_OPENING_GAP_ABS_PCT` | `abs(opening_gap_pct)` | `< 0.20%` | `0.20% – <0.65%` | `>= 0.65%` | Requires calibration |
| `R4_MORNING_RV_PCT` | `morning_realized_vol_pct` | `< 10.0%` | `10.0% – <20.0%` | `>= 20.0%` | Requires calibration |
| `R5_RV_MORNING_TO_EOD_RATIO` | `morning_rv / eod_rv` | `< 0.70x` | `0.70x – <1.50x` | `>= 1.50x` | Requires calibration |
| `R6_INDIA_VIX_LEVEL` | `india_vix` (optional) | `< 12.0` | `12.0 – <18.0` | `>= 18.0` or surge `>= +6.0%` | Requires calibration |
| `R7_ATM_IV_PCT` | `atm_iv_pct` (optional) | `< 11.0%` or drop `<= -1.50 pts` | `11.0% – <20.0%` | `>= 20.0%` or expansion `>= +1.50 pts` | Requires calibration |

**Rationale for Provisional Bands:**
- Daily index range (`0.60%`–`1.40%`) and opening gap (`0.20%`–`0.65%`) reflect typical NIFTY/SENSEX quiet vs expansion sessions as initial research bounds, pending empirical percentiles from 10+ sessions.
- Annualized RV (`10%`–`20%`) and VIX (`12`–`18`) align with standard Indian index volatility regimes; `morning_rv` is especially noisy over 10–15 minutes (`R4`, `R5`) and requires calibration against 10-session distributions (plus potential index-specific separation between NIFTY and SENSEX).

**Deterministic Aggregation:**
- `HIGH VOLATILITY`: `high_votes >= 2`, OR (`high_votes >= 1` and `high_votes * 2 >= total_votes` and `low_votes == 0`).
- `LOW VOLATILITY`: `high_votes == 0` and `low_votes * 2 >= total_votes` and `low_votes > normal_votes`.
- `NORMAL VOLATILITY`: all other valid cases.

---

## 5. Zero-Impact Compliance

- Separate top-level package `shadow_observer/` with zero imports from `broker_adapter`, `config`, `openalgo`, `engines`, or `morning_launch`.
- Separate storage/logs under `shadow_data/p1/` with explicit path guards forbidding writes to `logs/`, `engines/`, or `backups/`.
- `allow_live_api=False` enforced by `ShadowObserverController`.
````

### `docs/SHADOW_OBSERVER_ARCHITECTURE.md`
````markdown
# SwingPilot — P1 Shadow Observer Architecture

- **Package Root:** `shadow_observer/`
- **Test Suite:** `tests/test_shadow_observer_p1.py`
- **Storage Root:** `shadow_data/p1/` (completely separate from `logs/`)

---

## 1. Architectural Principles

1. **Strict Process & Code Isolation:** `shadow_observer` is a standalone Python 3.12 standard-library-only package. Neither `engines/*`, `broker_adapter.py`, `config.py`, nor `morning_launch.py` imports or calls `shadow_observer`, and `shadow_observer` imports none of them.
2. **No Proxy Trading Engine:** Contains zero order routing, position tracking, SL/trailing logic, or broker state mutation.
3. **Pure Standard Library Dependencies:** Uses only Python 3.12 stdlib (`dataclasses`, `datetime`, `json`, `math`, `hashlib`, `logging`, `os`, `argparse`, `abc`), avoiding external package installation or timezone-data fragility across WSL and Windows.
4. **Per-Instrument Fault Isolation:** `NIFTY` and `SENSEX` are collected, validated, classified, and stored inside independent `try/except` boundaries so a failure on one instrument is logged as `PARTIAL_FAILURE` / `INSUFFICIENT DATA` without interrupting the other.

---

## 2. Logical Components & Module Map

```text
shadow_observer/
  __init__.py      # Public package exports
  config.py        # ShadowObserverConfig, ThresholdCalibrationConfig, IST tz, holidays
  models.py        # EODSnapshot, MorningSnapshot, ValidationResult, ClassificationResult
  metrics.py       # Log-return annualized RV, range %, gap %, finite-number guards
  providers.py     # SnapshotDataProvider ABC, StaticFixtureProvider, MockDataProvider
  collectors.py    # EODSnapshotCollector, MorningSnapshotCollector
  validator.py     # Trading calendar, OHLCV sanity, IST window & staleness validation
  classifier.py    # VolatilityClassifier (7 transparent rules + rule_trace output)
  storage.py       # ShadowStorage (atomic writes, path-guard, dedup) + isolated logger
  reporting.py     # ShadowReportGenerator (per-session + 10-session summary JSON/MD)
  controller.py    # ShadowObserverController + offline CLI entrypoint
```

### Data Flow
1. `SnapshotDataProvider` (`StaticFixtureProvider` or `MockDataProvider`) supplies `RawEODInput` / `RawMorningInput`.
2. `EODSnapshotCollector` / `MorningSnapshotCollector` normalize raw inputs into typed snapshots, compute range, gap, realized volatility, VIX/IV deltas, and record `missing_optional_fields`.
3. `validator.validate_eod_snapshot` / `validate_session_pair` verify trading-day eligibility, OHLCV invariants, timestamp presence, `09:20–09:30 IST` window compliance, and staleness bounds.
4. `VolatilityClassifier.classify` evaluates `R1`–`R7` deterministically and outputs `ClassificationResult` with full `rule_trace`.
5. `ShadowStorage` persists snapshots, deduplicated state (`observer_state.json`), JSONL history, and logs strictly under `shadow_data/p1/`.
6. `ShadowReportGenerator` writes `p1_session_<YYYY-MM-DD>.json/.md` and `p1_experiment_summary.json/.md`.

---

## 3. Failure Paths & Safety Boundaries

| Failure Scenario | Handling | Impact on Existing Engines |
|---|---|---|
| Provider exception on `SENSEX` or `NIFTY` | Caught per-instrument; logged to `shadow_observer_p1.log`; recorded in `partial_failures` + `INSUFFICIENT DATA` | **Zero** |
| Missing `india_vix`, `atm_iv`, or spot `volume=0` | Recorded in `missing_optional_fields`; remaining metrics classify if `>= min_required_metrics` | **Zero** |
| Stale data / missing timestamp / invalid OHLCV | Rejected by `validator.py`; classified as `INSUFFICIENT DATA`; invalid morning snapshot not saved | **Zero** |
| Duplicate snapshot / repeated run | Detected via `(instrument, trading_date)` + `content_hash()` in `observer_state.json`; skipped idempotently | **Zero** |
| Attempt to configure `data_root` under `logs/`, `engines/`, or `backups/` | Blocked immediately by `ShadowStorage._assert_safe_root()` (`ValueError`) | **Zero** |
| Attempt to instantiate controller with `allow_live_api=True` | Blocked immediately by `ShadowObserverController.__init__()` (`RuntimeError`) | **Zero** |

---

## 4. Storage & Logging Layout

All P1 outputs reside strictly under `shadow_data/p1/` (or test temp dir):
- `shadow_data/p1/snapshots/eod_<INSTRUMENT>_<YYYY-MM-DD>.json`
- `shadow_data/p1/snapshots/morning_<INSTRUMENT>_<YYYY-MM-DD>.json`
- `shadow_data/p1/state/observer_state.json`
- `shadow_data/p1/reports/p1_session_<YYYY-MM-DD>.json` and `.md`
- `shadow_data/p1/reports/p1_experiment_summary.json` and `.md`
- `shadow_data/p1/reports/p1_classifications.jsonl`
- `shadow_data/p1/logs/shadow_observer_p1.log` (`logging.Logger("shadow_observer.p1")` with `propagate=False`)
````

### `docs/SHADOW_OBSERVER_DATA_DICTIONARY.md`
````markdown
# SwingPilot — P1 Shadow Observer Data Dictionary

All schemas are defined in `shadow_observer/models.py` and `shadow_observer/providers.py`. Timestamps use ISO-8601 with IST offset (`+05:30`).

---

## 1. `EODSnapshot` (`shadow_data/p1/snapshots/eod_<INSTRUMENT>_<DATE>.json`)

| Field | Type | Required | Description / Formula |
|---|---|---|---|
| `instrument` | `str` | Yes | `"NIFTY"` or `"SENSEX"` |
| `trading_date` | `str` | Yes | Previous trading session date (`YYYY-MM-DD`) |
| `collected_at_ist` | `str` | Yes | Collector execution timestamp (IST) |
| `source_timestamp_ist` | `str \| None` | Yes (validated) | Timestamp of underlying EOD market data (IST) |
| `index_open`, `index_high`, `index_low`, `index_close` | `float` | Yes | Index spot OHLC (`> 0`, `high >= max(O,C)`, `low <= min(O,C)`) |
| `daily_range_points` | `float` | Yes | `index_high - index_low` |
| `daily_range_pct` | `float` | Yes | `((index_high - index_low) / index_close) * 100` |
| `realized_vol_pct` | `float \| None` | Optional | Annualized RV `%`: `std(log_returns) * sqrt(bars_per_day * 252) * 100` |
| `rv_method` | `str \| None` | Optional | `"intraday_log_return_<N>m"` or `"daily_close_log_return"` |
| `rv_bar_count` | `int` | Yes | Number of bars/closes used for RV (`0` if unavailable) |
| `india_vix` | `float \| None` | Optional | EOD India VIX level (`NSE_INDEX:INDIAVIX`) |
| `india_vix_prev_close` | `float \| None` | Optional | Prior session India VIX close |
| `india_vix_change` | `float \| None` | Optional | `india_vix - india_vix_prev_close` |
| `india_vix_change_pct` | `float \| None` | Optional | `((india_vix - india_vix_prev_close) / india_vix_prev_close) * 100` |
| `atm_strike` | `float \| None` | Optional | Nearest ATM strike at EOD |
| `atm_iv_pct` | `float \| None` | Optional | ATM implied volatility (`%`) |
| `expiry_date` | `str \| None` | Optional | Active option expiry (`YYYY-MM-DD`) |
| `dte` | `int \| None` | Optional | Calendar days to expiry |
| `futures_context` | `FuturesContext \| None` | Optional | `symbol`, `exchange`, `close`, `basis_points`, `basis_pct`, `volume` |
| `provider_name` | `str` | Yes | Source provider identifier (`"static_fixture"`, `"mock_offline"`, etc.) |
| `missing_optional_fields` | `list[str]` | Yes | List of unavailable optional inputs |

---

## 2. `MorningSnapshot` (`shadow_data/p1/snapshots/morning_<INSTRUMENT>_<DATE>.json`)

| Field | Type | Required | Description / Formula |
|---|---|---|---|
| `instrument` | `str` | Yes | `"NIFTY"` or `"SENSEX"` |
| `trading_date` | `str` | Yes | Current session date (`YYYY-MM-DD`, strictly `> prev_eod_date`) |
| `prev_eod_date` | `str` | Yes | Paired previous EOD `trading_date` |
| `window_start_ist`, `window_end_ist` | `str` | Yes | `"09:20:00"`, `"09:30:00"` |
| `source_timestamp_ist` | `str \| None` | Yes (validated) | Must fall inside `[09:20:00, 09:30:00] IST` and pass staleness check |
| `open_price`, `morning_high`, `morning_low`, `morning_price` | `float` | Yes | Session open, morning high/low, and price at snapshot time |
| `opening_gap_points` | `float` | Yes | `open_price - prev_eod.index_close` |
| `opening_gap_pct` | `float` | Yes | `(opening_gap_points / prev_eod.index_close) * 100` |
| `initial_volume` | `float \| None` | Optional | Morning volume (`futures_or_option_volume` fallback when spot volume is `0`) |
| `volume_source` | `str` | Yes | `"index_spot"`, `"futures_or_atm_option"`, or `"unavailable"` |
| `morning_realized_vol_pct` | `float \| None` | Optional | Annualized RV `%` over `09:15–09:30` intraday bars |
| `india_vix` | `float \| None` | Optional | Morning India VIX level |
| `india_vix_change_from_eod_pct` | `float \| None` | Optional | `%` change vs previous EOD India VIX |
| `atm_strike` | `float \| None` | Optional | ATM strike around morning spot |
| `atm_ce_symbol`, `atm_pe_symbol` | `str \| None` | Optional | ATM Call/Put option symbols |
| `atm_ce_premium`, `atm_pe_premium` | `float \| None` | Optional | ATM Call/Put LTP |
| `atm_straddle_premium` | `float \| None` | Optional | `atm_ce_premium + atm_pe_premium` |
| `atm_straddle_pct_of_spot` | `float \| None` | Optional | `(atm_straddle_premium / morning_price) * 100` |
| `atm_iv_pct` | `float \| None` | Optional | Morning ATM implied volatility (`%`) |
| `iv_change_from_eod_pts` | `float \| None` | Optional | `morning.atm_iv_pct - prev_eod.atm_iv_pct` |
| `iv_change_from_eod_pct` | `float \| None` | Optional | `((morning.atm_iv_pct - prev_eod.atm_iv_pct) / prev_eod.atm_iv_pct) * 100` |
| `iv_direction` | `str` | Yes | `"EXPANDING"` (`>= +0.25`), `"CONTRACTING"` (`<= -0.25`), `"UNCHANGED"`, or `"UNAVAILABLE"` |
| `expiry_date`, `dte` | `str \| None`, `int \| None` | Optional | Active expiry context |

---

## 3. `ValidationResult` & `ClassificationResult`

- **`ValidationResult.status_code`**: `VALID`, `MISSING_EOD_SNAPSHOT`, `MISSING_MORNING_SNAPSHOT`, `MISSING_TIMESTAMP`, `STALE_DATA`, `OUTSIDE_OBSERVATION_WINDOW`, `INVALID_OHLCV`, `INVALID_DATE`, `WEEKEND_<DAY>`, `MARKET_HOLIDAY`, `COLLECTION_ERROR`, `VALIDATION_FAILED`.
- **`ClassificationResult.regime`**: `HIGH VOLATILITY`, `NORMAL VOLATILITY`, `LOW VOLATILITY`, `INSUFFICIENT DATA`.
- **`ClassificationResult.confidence`**: `HIGH`, `MEDIUM`, `LOW`, `NONE`.
- **`ClassificationResult.rule_trace`**: Ordered list of `RuleEvaluation` records (`rule_id`, `metric_name`, `observed_value`, `threshold_summary`, `vote`, `requires_calibration`, `rationale`).
````

### `docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md`
````markdown
# SwingPilot — P1 Shadow Observer API & Resource Impact Assessment

- **Assessment Date:** `2026-12-07`
- **Current P1 Runtime Mode:** **OFFLINE ONLY (`allow_live_api=False`)** — **0 live API requests / 0 WebSocket subscriptions**.

---

## 1. Existing SwingPilot API & Feed Audit

All three trading engines share a single local OpenAlgo gateway (`http://127.0.0.1:5000`, `openalgo==2.2.1`) backed by a single Fyers broker account and rate-limit quota:

| Component | Market-Hours Data Usage (`09:15–15:15 IST`) | REST Endpoints / Risk |
|---|---|---|
| `morning_launch.py` (`~09:05–09:14 IST`) | `select_trending_sensex_stocks` (`multiquotes` up to 30 SENSEX stocks) + `screen_strikes` (`symtoken` SQLite RO + `quotes`/`multiquotes`) | Bursts REST calls pre-open; paces 1.5s–5.0s before launching `tmux` |
| `engines/options_momentum/engine.py` | 4-day `3m` `fetch_multi_day_history` hydration + WS `subscribe_quote` + `1.5s` loop `get_quote` + strike-rotation `spot_hist` | Falls back to `multiquotes` if WS stale/desync; triggers 60s global cooldown on 429 |
| `engines/equity_intraday/engine.py` | `fetch_intraday_history` per watchlist stock (`_history_pace_sec`) + `1.5s` loop passive WS (`allow_rest=False` monitoring, REST only on order/reconcile) | History backfill after outages can hit 429 if unpaced |
| `engines/liquidity_vwap/live_runner.py` | `fetch_intraday_history` + WS `subscribe_quote` + `get_quote` (`allow_rest=True` for order entry) | Shares OpenAlgo REST & WS connection |
| `scripts/eod_collect.py` (`~15:20 IST`) | Sequential one-shot `analyzerstatus`, `positionbook`, `orderbook`, checking `logs/rest_rate_limit_lock.json` before every call | Post-market only; skips REST if 429 lock active |

### Observed Dec 7 Production Constraint
- On `2026-12-07`, `logs/rest_rate_limit_lock.json` recorded a cross-process 60s REST 429 cooldown at `13:45:55.050496+05:30` (`source: "BrokerAdapter"`, `reason: "broker_429_cooldown"`), and `logs/eod_archive/2026-12-07/safety_events.txt` logged multiple `[429 COOLDOWN]` events across the partial session.
- **Implication:** A separate OS process does **NOT** receive separate Fyers/OpenAlgo API quota. Uncoordinated polling between `09:15–09:30 IST` (when all three engines hydrate history, Opening Range, and candidate option strikes) risks triggering HTTP 429 cooldowns across all live trading engines.

---

## 2. Available Symbol & Endpoint Audit (`openalgo.db` & SDK `2.2.1`)

Read-only inspection of `~/trading-projects/openalgo/db/openalgo.db` (`symtoken`) and `openalgo.api` confirms:
- **Index Spots:** `('NIFTY', 'NSE_INDEX')`, `('SENSEX', 'BSE_INDEX')` — note that spot quotes in SwingPilot frequently report `volume=0.0`.
- **India VIX:** `('INDIAVIX', 'NSE_INDEX', 'India VIX', 'EQ')` exists in `symtoken`, though **not currently fetched** by any existing engine.
- **Index Futures:** `NIFTY29DEC26FUT` (`NFO`), `SENSEX31DEC26FUT` (`BFO`), etc. exist in `symtoken`.
- **SDK Methods Present in `openalgo==2.2.1`:** `history(...)`, `multiquotes(...)`, `optionchain(underlying, exchange, expiry_date, strike_count)`, `optiongreeks(symbol, exchange, ...)`, `holidays(year)`. Neither `optionchain`, `optiongreeks`, nor `INDIAVIX` is currently called by any existing engine.

---

## 3. P1 API Impact Summary (Current vs. Future Approval Gate)

| Phase | Network / API Calls | Risk to Forward Validation |
|---|---|---|
| **Current P1 Offline Implementation** | **0 REST calls, 0 WS connections, 0 SQLite writes** | **Zero** (`allow_live_api=False` hard-enforced) |
| **Future Live EOD Collection (Requires Separate Approval)** | At `>= 15:35 IST` (after `collect_eod.sh` and engine shutdown): max ~6–8 paced sequential REST calls (`history` for NIFTY, SENSEX, INDIAVIX + optional `optionchain`/`multiquotes`), honoring `logs/rest_rate_limit_lock.json` with `>= 1.5s` pacing | **Low** if strictly post-15:35 IST after engines exit; **High** if run concurrently during market hours |
| **Future Live Morning Collection (`09:20–09:30 IST`, Requires Separate Approval)** | Concurrent polling during `09:15–09:30` overlaps peak engine hydration & opening-range traffic | **UNAPPROVED / BLOCKED** until a read-only shared telemetry/cache export or explicit rate-budgeted gateway check is approved after the 5–6 session baseline validation |

---

## 4. Measured Offline Resource Usage (Python 3.12.3, WSL `venv`)

Measured via `tracemalloc` and `time.perf_counter()` over **10 full dual-instrument (`NIFTY` + `SENSEX`) sessions** (`20` EOD + `20` Morning snapshots, `20` classifications, `10` JSON+MD session reports, `1` experiment summary):
- **Total Elapsed Time:** `467.37 ms` (`~46.7 ms` per session)
- **Current Traced Memory:** `199.1 KB`
- **Peak Traced Memory:** `908.5 KB` (`< 1 MB`)
- **Shared Engine Contention:** None (`0` shared files, `0` shared locks, `0` background daemons).
````

### `docs/SHADOW_OBSERVER_TEST_REPORT.md`
````markdown
# SwingPilot — P1 Shadow Observer Test & Isolation Verification Report

- **Date:** `2026-12-07`
- **Branch:** `feature/shadow-observer-p1` (`badca1cd20084f8b7ed68b7061d1169017dd7892`)
- **Worktree:** `/home/zahsay/trading-projects/option-trailing-algo-p1`
- **Live API Calls Made:** `0`

---

## 1. P1 Offline Test Suite Results (`tests/test_shadow_observer_p1.py`)

Executed across **both** environments after final code edits:
- **WSL Python 3.12.3 (`venv/bin/python -m unittest tests/test_shadow_observer_p1.py -v`):** **`14 / 14` PASSED** in `0.098s` (`OK`)
- **Windows Python 3.12 (`python.exe .../tests/test_shadow_observer_p1.py -v`):** **`14 / 14` PASSED** in `1.297s` (`OK`)

### Covered Offline Scenarios (`14` Tests)

| Test Case | Scenario Covered | Outcome |
|---|---|---|
| `test_01_valid_complete_snapshots_and_regimes` | Valid complete EOD + Morning snapshots (`NIFTY`, `SENSEX`), `NORMAL VOLATILITY`, JSON/MD report files | **PASS** |
| `test_02_high_and_low_volatility_classifications` | `HIGH VOLATILITY` (`NIFTY`) and `LOW VOLATILITY` (`SENSEX`) rule differentiation | **PASS** |
| `test_03_missing_india_vix_still_classifies_gracefully` | Missing `india_vix` recorded in `missing_optional_metrics`, still classifies | **PASS** |
| `test_04_missing_atm_iv_still_classifies_gracefully` | Missing `atm_iv` recorded (`iv_direction="UNAVAILABLE"`), still classifies | **PASS** |
| `test_05_stale_data_and_outside_window_rejected` | Stale timestamp (`STALE_DATA`) and outside `09:20–09:30 IST` (`OUTSIDE_OBSERVATION_WINDOW`) -> `INSUFFICIENT DATA` | **PASS** |
| `test_06_missing_timestamps_rejected` | Missing/blank `source_timestamp_ist` (`MISSING_TIMESTAMP`) -> `INSUFFICIENT DATA` | **PASS** |
| `test_07_invalid_or_incomplete_ohlcv_rejected` | `high < low`, `NaN` close, and negative volume (`INVALID_OHLCV`) -> `INSUFFICIENT DATA` | **PASS** |
| `test_08_different_trading_dates_and_expiry_contexts` | `0-DTE` vs multi-day expiry context + inverted-date rejection | **PASS** |
| `test_09_market_holidays_and_weekends_excluded` | Saturday (`WEEKEND_SATURDAY`) & Christmas (`MARKET_HOLIDAY`) excluded from eligible count | **PASS** |
| `test_10_duplicate_snapshots_and_restart_idempotency` | Duplicate EOD/Morning deduplication (`DUPLICATE_IDENTICAL`, `DUPLICATE_SKIPPED`) + disk reload after restart | **PASS** |
| `test_11_partial_collection_failure_and_recovery` | `SENSEX` exception isolated as `PARTIAL_FAILURE` while `NIFTY` succeeds; next session recovers cleanly | **PASS** |
| `test_12_insufficient_data_when_below_min_metrics` | Insufficient metric count (`< min_required_metrics`) -> `INSUFFICIENT DATA` | **PASS** |
| `test_13_static_fixture_provider_replay` | End-to-end JSON fixture replay via `StaticFixtureProvider` | **PASS** |
| `test_14_isolation_and_zero_trading_dependency_guards` | Blocks `allow_live_api=True`, blocks writes to `logs/`, AST-verifies zero trading/broker imports, verifies protected engines do not import `shadow_observer` | **PASS** |

---

## 2. Full Existing Regression Suite (WSL Python 3.12.3 `venv`)

- **Command:** `/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -v` (in `/home/zahsay/trading-projects/option-trailing-algo-p1`)
- **Result:** **`110 / 110` tests PASSED** in `5.414s` (`OK`) — comprising all `96` existing baseline tests plus the `14` new P1 Shadow Observer tests, with `0` skips and `0` modifications to existing tests or dependencies.
- **Note on Windows Python 3.12:** Existing engine tests were intentionally **not** run on Windows Python 3.12 because the project dependencies (`tzdata`, `openalgo`, etc.) live in the WSL Linux `venv` (earlier discovery on Windows Python 3.12 errored on `ZoneInfo("Asia/Kolkata")` due to missing `tzdata`). Only the stdlib-only P1 test suite ran on both Windows Python 3.12 (`14/14`) and WSL `venv` (`14/14`).

---

## 3. Protected-File Hash Verification (`SHA256`)

Verified in `/home/zahsay/trading-projects/option-trailing-algo-p1`:

- **Round 6B Baseline Checksums (`backups/baseline_2026-12-07_round6b/SHA256SUMS.txt`):**
  - `engines/equity_intraday/engine.py`: **OK** (`a656bf3287800ab528de0ff5b19ed349a5e20536fff6ed4b6d6346370f1517d1`)
  - `tests/test_equity_sweep_v2.py`: **OK** (`655e2a6af46ffe7f7f99c2f159d111ee4805678306e6f7a3b6d31021cf709e7e`)
  - `tests/test_internet_outage_recovery.py`: **OK** (`52503c4124262cda28bda0c9359bcc289dab4eff5cf867eff8258c99cd3b8115`)
- **Additional Protected Core Files (Verified Unchanged):**
  - `broker_adapter.py`: `9705f797be5d3531a088d44d8c0e2a7b6e65e1cdf6b19885c4dcee95c7c63462`
  - `config.py`: `b995d12fa762ae32a784a964a5a212286431f7deaf37bfc735bb56f93a8a0845`
  - `engines/options_momentum/engine.py`: `4b2fb21b1ed19446a7be74b976be2e9e800bd8080936b88bf20099647614494f`
  - `engines/liquidity_vwap/engine.py`: `2d1ac9a001127c54813bd93e9746ccaec20f9c7441ef8ce20da13ce10b95a6b2`
  - `engines/liquidity_vwap/live_runner.py`: `fc219fa1103391e56025a5722b7c3cd1cf1ade5ec5140cf2860f431cf5c3b3bc`

---

## 4. Resource Usage Benchmark (10-Session Offline Batch)

- **Elapsed time:** `467.37 ms`
- **Current traced memory:** `199.1 KB`
- **Peak traced memory:** `908.5 KB`
````

### `docs/SHADOW_OBSERVER_OPERATING_GUIDE.md`
````markdown
# SwingPilot — P1 Shadow Observer Operating Guide (Offline Mode)

> [!CAUTION]
> **Live Market Collection Disabled:** P1 Shadow Observer is authorized for **offline development and fixture/historical replay only**. Do **NOT** run live polling during market hours or disturb December 8 pre-market readiness checks and the `5–6` session forward-validation baseline.

---

## 1. Prerequisites & Isolation Rules

- Work inside the isolated feature worktree (`/home/zahsay/trading-projects/option-trailing-algo-p1`, branch `feature/shadow-observer-p1`).
- Never merge `feature/shadow-observer-p1` into `dev` or modify the original `dev` working directory during validation.
- All P1 outputs write exclusively under `shadow_data/p1/` (or `--data-root` override). Never point `--data-root` at `logs/`, `engines/`, or `backups/`.

---

## 2. Running the Offline Test Suite

### Full Regression + P1 Suite (WSL `venv`)
```bash
cd /home/zahsay/trading-projects/option-trailing-algo-p1
/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -v
```

### P1 Offline Tests Only (Pure Stdlib Python 3.12)
```bash
python3 tests/test_shadow_observer_p1.py -v
```

---

## 3. Running Offline Fixture Replay

Prepare a fixture directory containing:
- `<fixture_dir>/eod/NIFTY_<YYYY-MM-DD>.json` and `SENSEX_<YYYY-MM-DD>.json`
- `<fixture_dir>/morning/NIFTY_<YYYY-MM-DD>.json` and `SENSEX_<YYYY-MM-DD>.json`

Run:
```bash
python3 -m shadow_observer.controller \
  --fixture-dir /path/to/fixtures \
  --eod-date 2026-12-07 \
  --morning-date 2026-12-08 \
  --data-root /tmp/shadow_p1_run
```

Outputs created under `--data-root`:
- `snapshots/eod_<INSTRUMENT>_<DATE>.json`
- `snapshots/morning_<INSTRUMENT>_<DATE>.json`
- `state/observer_state.json`
- `reports/p1_session_<DATE>.json` and `.md`
- `reports/p1_experiment_summary.json` and `.md`
- `reports/p1_classifications.jsonl`
- `logs/shadow_observer_p1.log`

---

## 4. Future Live-Screening Governance (Pending Separate Approval)

Before any live 10-session screening is authorized:
1. Complete the existing `5–6` full forward-validation sessions on the `dev` baseline (`0 / 5–6` completed as of `2026-12-07`).
2. Obtain explicit Project Owner sign-off on `docs/SHADOW_OBSERVER_API_IMPACT_ASSESSMENT.md` and the safe data-sharing mechanism (post-market EOD reuse vs. passive morning cache read).
3. Calibrate `ThresholdCalibrationConfig` only after collecting 10 eligible sessions; review `GO/NO-GO` before considering P2.
````

---

## 5. Actual Final Git Status and Commit Verification

```text
Worktrees:
/home/zahsay/trading-projects/option-trailing-algo     badca1c [dev]
/home/zahsay/trading-projects/option-trailing-algo-p1  e9d74c4 [feature/shadow-observer-p1]

Commit log (feature/shadow-observer-p1):
commit e9d74c44c3a9a28e7903df6992dddf9158330cf6
Author:     Zahiruddin Sayed <rihazs@gmail.com>
AuthorDate: Mon Dec 7 19:20:54 2026 +0530
Commit:     Zahiruddin Sayed <rihazs@gmail.com>
CommitDate: Mon Dec 7 19:20:54 2026 +0530
    feat(shadow-observer): add isolated P1 EOD-to-morning research observer and docs

commit badca1cd20084f8b7ed68b7061d1169017dd7892
Merge: 601778c ac6969d
    Merge feat/phase2-engine-alignment into dev: Phase 2 alignment, Round 6B fixes, EOD collector, and ops docs

Branch refs:
badca1cd20084f8b7ed68b7061d1169017dd7892 refs/heads/dev
e9d74c44c3a9a28e7903df6992dddf9158330cf6 refs/heads/feature/shadow-observer-p1

git status --short -b (in /home/zahsay/trading-projects/option-trailing-algo-p1):
## feature/shadow-observer-p1
(clean working tree; 0 untracked, 0 modified)
```

The original `dev` repository (`option-trailing-algo`) remains at `badca1cd20084f8b7ed68b7061d1169017dd7892` with its pre-existing uncommitted `.gitignore` and `logs/*` files untouched.

---

## 6. Evidence of Zero Engine / Broker / Risk Invocation

AST inspection across all 11 files in `shadow_observer/` on `e9d74c4` confirms **only Python standard library and internal `shadow_observer.*` imports**:
```text
SHADOW_IMPORTS:
  __init__.py: ['shadow_observer.config', 'shadow_observer.controller', 'shadow_observer.models']
  classifier.py: ['__future__', 'shadow_observer.config', 'shadow_observer.metrics', 'shadow_observer.models', 'typing']
  collectors.py: ['__future__', 'datetime', 'shadow_observer.config', 'shadow_observer.metrics', 'shadow_observer.models', 'shadow_observer.providers', 'shadow_observer.validator', 'typing']
  config.py: ['__future__', 'dataclasses', 'datetime', 'os', 'typing']
  controller.py: ['__future__', 'argparse', 'datetime', 'json', 'shadow_observer.classifier', 'shadow_observer.collectors', 'shadow_observer.config', 'shadow_observer.models', 'shadow_observer.providers', 'shadow_observer.reporting', 'shadow_observer.storage', 'shadow_observer.validator', 'typing']
  metrics.py: ['__future__', 'datetime', 'math', 'shadow_observer.models', 'typing']
  models.py: ['__future__', 'dataclasses', 'hashlib', 'json', 'typing']
  providers.py: ['__future__', 'abc', 'dataclasses', 'json', 'os', 'shadow_observer.models', 'typing']
  reporting.py: ['__future__', 'datetime', 'shadow_observer.config', 'shadow_observer.models', 'shadow_observer.storage', 'typing']
  storage.py: ['__future__', 'json', 'logging', 'os', 'shadow_observer.config', 'shadow_observer.models', 'typing']
  validator.py: ['__future__', 'datetime', 'shadow_observer.config', 'shadow_observer.metrics', 'shadow_observer.models', 'typing']
REFS_IN_OTHER_PY: []
```
- **0 imports** of `broker_adapter`, `config`, `openalgo`, `engines`, or `morning_launch`.
- **0 references** to `shadow_observer` in any other `.py` file (`REFS_IN_OTHER_PY: []`).
- `ShadowObserverController.__init__()` raises `RuntimeError` if `cfg.allow_live_api` is `True`.
- Enforced programmatically in [test_shadow_observer_p1.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/tests/test_shadow_observer_p1.py#L510-L547) (`test_14_isolation_and_zero_trading_dependency_guards`).

---

## 7. Storage Isolation & Protected-Path Write Restrictions

- Default output root (`DEFAULT_SHADOW_DATA_ROOT` in [config.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/config.py#L16)): `<REPO_ROOT>/shadow_data/p1/`.
- `ShadowObserverConfig.forbidden_write_prefixes` defines `(<REPO_ROOT>/logs, <REPO_ROOT>/engines, <REPO_ROOT>/backups)`.
- `ShadowStorage._assert_safe_root()` ([storage.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/storage.py#L53-L60)) normalizes paths (`os.path.normcase(os.path.abspath(...))`) and raises `ValueError` if `data_root` or any atomic write target (`_atomic_write_text`, `record_classification`) equals or falls inside `forbidden_write_prefixes`. Verified by `test_14`.
- `create_shadow_logger()` sets `logger.propagate = False` and writes exclusively to `<data_root>/logs/shadow_observer_p1.log`.
- All writes to snapshots, state, and reports use `tmp + os.replace(...)` atomic writes, with `(instrument, trading_date)` + `content_hash()` deduplication in `observer_state.json`.

---

## 8. Actual Formulas and Boundaries for `R1`–`R7`

Implemented in [metrics.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/metrics.py), [collectors.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/collectors.py), [config.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/config.py), and [classifier.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-p1/shadow_observer/classifier.py):

### Metric Formulas
- **Daily Range % (`R1`)**:
  `daily_range_points = index_high - index_low`
  `daily_range_pct = (daily_range_points / index_close) * 100`
- **Annualized Realized Volatility % (`R2`, `R4`)** (requires `>= 3` finite positive sequential closes):
  $$\text{log\_ret}_i = \ln\!\left(\frac{C_i}{C_{i-1}}\right), \quad s = \sqrt{\frac{1}{n-1}\sum_{i=1}^{n}(\text{log\_ret}_i - \overline{\text{log\_ret}})^2}$$
  $$\text{RV\%} = s \times \sqrt{\text{bars\_per\_day} \times 252} \times 100$$
  where for intraday bars $\text{bars\_per\_day} = 375 / \text{median\_bar\_minutes}$ (default `3.0m` $\Rightarrow 125.0$ bars/day) and for `prior_daily_closes` fallback $\text{bars\_per\_day} = 1.0$.
- **Opening Gap % (`R3`)**:
  `opening_gap_points = morning.open_price - prev_eod.index_close`
  `opening_gap_pct = (opening_gap_points / prev_eod.index_close) * 100`
  Evaluated as `abs(opening_gap_pct)`.
- **RV Expansion Ratio (`R5`)**:
  `rv_morning_to_eod_ratio = morning_realized_vol_pct / eod.realized_vol_pct` (when `eod.realized_vol_pct > 0`).
- **India VIX (`R6`)**:
  Level = `morning.india_vix` if present else `eod.india_vix`;
  `india_vix_change_from_eod_pct = ((morning.india_vix - eod.india_vix) / eod.india_vix) * 100`.
- **ATM IV (`R7`)**:
  Level = `morning.atm_iv_pct` if present else `eod.atm_iv_pct`;
  `iv_change_from_eod_pts = morning.atm_iv_pct - eod.atm_iv_pct`.

### Rule Boundaries (`ThresholdCalibrationConfig`, all provisional / require 10-session calibration)
Band helper `_evaluate_band`: `LOW` if `v < low_max`; `NORMAL` if `low_max <= v < high_min`; `HIGH` if `v >= high_min`; `UNAVAILABLE` if `None` or non-finite.

| Rule | Metric | `LOW` | `NORMAL` | `HIGH` | Override / Surge Condition |
|---|---|---|---|---|---|
| `R1_EOD_RANGE_PCT` | `eod_daily_range_pct` | `< 0.60%` | `[0.60%, 1.40%)` | `>= 1.40%` | — |
| `R2_EOD_RV_PCT` | `eod_realized_vol_pct` | `< 10.0%` | `[10.0%, 20.0%)` | `>= 20.0%` | — |
| `R3_OPENING_GAP_ABS_PCT` | `abs_opening_gap_pct` | `< 0.20%` | `[0.20%, 0.65%)` | `>= 0.65%` | — |
| `R4_MORNING_RV_PCT` | `morning_realized_vol_pct` | `< 10.0%` | `[10.0%, 20.0%)` | `>= 20.0%` | — |
| `R5_RV_MORNING_TO_EOD_RATIO` | `rv_morning_to_eod_ratio` | `< 0.70x` | `[0.70x, 1.50x)` | `>= 1.50x` | — |
| `R6_INDIA_VIX_LEVEL` | `india_vix` | `< 12.0` | `[12.0, 18.0)` | `>= 18.0` | If not `HIGH` and `vix_chg_pct >= +6.0%` $\rightarrow$ `HIGH` |
| `R7_ATM_IV_PCT` | `atm_iv_pct` | `< 11.0%` | `[11.0%, 20.0%)` | `>= 20.0%` | If not `HIGH` and `iv_chg_pts >= +1.50` $\rightarrow$ `HIGH`; elif `NORMAL` and `iv_chg_pts <= -1.50` $\rightarrow$ `LOW` |

### Aggregation
- If validation fails or `len(evaluated) < 2` (`min_required_metrics`): `INSUFFICIENT DATA` (`confidence="NONE"`).
- `HIGH VOLATILITY`: `high_votes >= 2` OR (`high_votes >= 1` and `high_votes * 2 >= total_votes` and `low_votes == 0`).
- `LOW VOLATILITY`: `high_votes == 0` and `low_votes * 2 >= total_votes` and `low_votes > normal_votes`.
- `NORMAL VOLATILITY`: otherwise.

---

## 9. Timestamp, Trading-Session & EOD-to-Morning Comparison Methodology

1. **IST Normalization:** `IST = datetime.timezone(datetime.timedelta(hours=5, minutes=30), name="IST")`. `parse_ist_timestamp()` accepts ISO-8601 strings (converting `Z` / offset-aware datetimes to IST; treating naive ISO timestamps as IST) and rejects missing/blank/malformed strings (`MISSING_TIMESTAMP`).
2. **Trading-Day Eligibility:** `is_trading_day()` rejects `weekday >= 5` (`WEEKEND_SATURDAY` / `WEEKEND_SUNDAY`) and dates in `cfg.market_holidays` (`MARKET_HOLIDAY`). Non-eligible sessions are excluded from `eligible_sessions` (`0 / 10` counter).
3. **Date Ordering & Staleness:**
   - `source_timestamp_ist.date()` must equal `trading_date`.
   - `morning.trading_date` must be strictly `> eod.trading_date`, with `(m_date - e_date).days <= 5` (`max_eod_age_calendar_days`), otherwise `STALE_DATA`.
   - When `enforce_morning_window=True`, `morning.source_timestamp_ist.time()` must lie in `[09:20:00, 09:30:00] IST` (`OUTSIDE_OBSERVATION_WINDOW` otherwise).
   - Relative to `reference_now_ist`, age `< -60s` fails as future timestamp and age `> 300.0s` (`max_morning_staleness_sec`) fails as `STALE_DATA`.
4. **EOD-to-Morning Comparison:** `MorningSnapshotCollector` and `VolatilityClassifier` pair `MorningSnapshot` against the validated previous `EODSnapshot` to compute `opening_gap_points`/`%`, `rv_morning_to_eod_ratio`, `india_vix_change_from_eod_pct`, `iv_change_from_eod_pts`/`%`, `iv_direction` (`EXPANDING` $\ge +0.25$, `CONTRACTING` $\le -0.25$, `UNCHANGED`, `UNAVAILABLE`), and `atm_straddle_premium` / `% of spot`.

---

## 10. Confirmation of Unmodified Application Code & Dependencies

- `git diff badca1c e9d74c4 -- ':!shadow_observer' ':!tests/test_shadow_observer_p1.py' ':!docs/SHADOW_OBSERVER_*'` is **empty**.
- Protected-file `SHA256` hashes in `option-trailing-algo-p1` match Round 6B (`SHA256SUMS.txt` `3/3 OK`) and pre-existing `broker_adapter.py`, `config.py`, `engines/options_momentum/engine.py`, `engines/liquidity_vwap/engine.py`, `engines/liquidity_vwap/live_runner.py`.
- `shadow_observer` uses **only Python 3.12 standard library**; no packages were added, upgraded, or removed in `venv/` or `requirements*`.

---

## 11. Clarification & Full Output of the 110-Test Suite

**Exact Execution Timing Clarification:**
- The full **110-test suite** (`/home/zahsay/trading-projects/option-trailing-algo/venv/bin/python -m unittest discover -s tests -v`) was executed at **`2026-12-07 19:18:55–19:19:10 IST`** against the **exact final Python code** (immediately after the final edit to `shadow_observer/controller.py` and `tests/test_shadow_observer_p1.py` at `19:18:47`).
- After that `110/110` pass, only the 6 Markdown files (`docs/SHADOW_OBSERVER_*.md`) were written, `logs/liquidity_vwap_state.json` (modified by the existing LIQ_VWAP test run) was restored in the worktree, and commit `e9d74c4` was created. **Zero `.py` files changed between the 110-test run and commit `e9d74c4`.**
- Post-commit (`e9d74c4`), `tests/test_shadow_observer_p1.py` (`14/14`) was re-run and passed in both WSL (`0.099s`) and Windows Python 3.12 (`1.111s`). The full 110-test discovery was **not** re-run after `e9d74c4` so the `e9d74c4` worktree remains clean (`logs/liquidity_vwap_state.json` untouched).

### Observed Output from the 110-Test Run (`2026-12-07 19:18:55 IST`)
```text
test_morning_requires_1_3x_and_midday_relaxes_to_0_95x (test_commit6_options_midday_vol.TestCommit6OptionsMiddayVolume.test_morning_requires_1_3x_and_midday_relaxes_to_0_95x) ... ok
test_requires_bullish_candle_close_gt_open_vwap_and_ema (test_commit6_options_midday_vol.TestCommit6OptionsMiddayVolume.test_requires_bullish_candle_close_gt_open_vwap_and_ema) ... ok
test_volume_multiplier_by_session_window (test_commit6_options_midday_vol.TestCommit6OptionsMiddayVolume.test_volume_multiplier_by_session_window) ... ok
test_20_bar_vol_sma_1_2x_requirement (test_commit7_equity_bidir_atr.TestCommit7EquityBiDirATR.test_20_bar_vol_sma_1_2x_requirement) ... ok
test_atr_exhaustion_filter_in_screener (test_commit7_equity_bidir_atr.TestCommit7EquityBiDirATR.test_atr_exhaustion_filter_in_screener) ... ok
test_bidirectional_breakout_evaluation (test_commit7_equity_bidir_atr.TestCommit7EquityBiDirATR.test_bidirectional_breakout_evaluation) ... ok
test_closest_to_atm_capital_band_selection_and_daily_1200_loss_cap (test_commit8_liq_vwap_v2.TestCommit8LiqVwapV2.test_closest_to_atm_capital_band_selection_and_daily_1200_loss_cap) ... ok
test_no_synthetic_spot_vwap_and_pure_spot_reclaim_with_option_vwap_gate (test_commit8_liq_vwap_v2.TestCommit8LiqVwapV2.test_no_synthetic_spot_vwap_and_pure_spot_reclaim_with_option_vwap_gate) ... ok
test_sweep_reclaim_window_5_bars_vs_6_7_bars_on_0_05pct_penetration (test_commit8_liq_vwap_v2.TestCommit8LiqVwapV2.test_sweep_reclaim_window_5_bars_vs_6_7_bars_on_0_05pct_penetration) ... ok
test_get_lot_size_calendar_rollover (test_commit9_lot_rollover.TestCommit9LotRollover.test_get_lot_size_calendar_rollover) ... ok
test_load_daily_targets_enforces_rollover_guard (test_commit9_lot_rollover.TestCommit9LotRollover.test_load_daily_targets_enforces_rollover_guard) ... ok
test_resolve_active_index_lot_size_rollover_on_sqlite_db (test_commit9_lot_rollover.TestCommit9LotRollover.test_resolve_active_index_lot_size_rollover_on_sqlite_db) ... ok
test_429_cooldown_before_and_during_broker_snapshot_and_api_errors (test_eod_collector.TestEodCollector.test_429_cooldown_before_and_during_broker_snapshot_and_api_errors) ... ok
test_collect_eod_shell_syntax (test_eod_collector.TestEodCollector.test_collect_eod_shell_syntax) ... ok
test_complete_collection_classifications_aux_isolation_and_source_integrity (test_eod_collector.TestEodCollector.test_complete_collection_classifications_aux_isolation_and_source_integrity) ... ok
test_tmux_wrap_missing_files_and_collision_preserves_prior_archive (test_eod_collector.TestEodCollector.test_tmux_wrap_missing_files_and_collision_preserves_prior_archive) ... ok
test_1315_cancels_pending_limit_and_tighter_of_9ema_vs_swing_trailing (test_equity_sweep_v2.TestEquitySweepV2.test_1315_cancels_pending_limit_and_tighter_of_9ema_vs_swing_trailing) ... ok
test_bar0_and_bars1_to_4_reclaim_rs_gate_target_sizing_and_trailing (test_equity_sweep_v2.TestEquitySweepV2.test_bar0_and_bars1_to_4_reclaim_rs_gate_target_sizing_and_trailing) ... ok
test_broker_adapter_tuple_ws_keys_mixed_batch_and_limit_partial_fill_cancel (test_equity_sweep_v2.TestEquitySweepV2.test_broker_adapter_tuple_ws_keys_mixed_batch_and_limit_partial_fill_cancel) ... ok
test_common_lifecycle_telemetry_and_cross_process_429_guard (test_equity_sweep_v2.TestEquitySweepV2.test_common_lifecycle_telemetry_and_cross_process_429_guard) ... ok
test_initialize_session_returns_true_on_success_and_false_on_daily_guard (test_equity_sweep_v2.TestEquitySweepV2.test_initialize_session_returns_true_on_success_and_false_on_daily_guard) ... ok
test_levels_or_lock_5bar_fractal_eqh_eql_clustering_and_non_self_invalidating_mss (test_equity_sweep_v2.TestEquitySweepV2.test_levels_or_lock_5bar_fractal_eqh_eql_clustering_and_non_self_invalidating_mss) ... ok
test_limit_ttl_partial_fill_short_target_rs_inversion_and_handover (test_equity_sweep_v2.TestEquitySweepV2.test_limit_ttl_partial_fill_short_target_rs_inversion_and_handover) ... ok
test_morning_launch_launches_on_sideways_and_seeds_pdh_pdl (test_equity_sweep_v2.TestEquitySweepV2.test_morning_launch_launches_on_sideways_and_seeds_pdh_pdl) ... ok
test_mss_invalidated_emits_once_per_level_and_equity_30s_feed_health (test_equity_sweep_v2.TestEquitySweepV2.test_mss_invalidated_emits_once_per_level_and_equity_30s_feed_health) ... ok
test_restart_reconciliation_and_live_mode_block_and_sizing_cap (test_equity_sweep_v2.TestEquitySweepV2.test_restart_reconciliation_and_live_mode_block_and_sizing_cap) ... ok
test_screener_regime_agnostic_top4_gap_ltp_lazy_atr_and_pdh_pdl_cache (test_equity_sweep_v2.TestEquitySweepV2.test_screener_regime_agnostic_top4_gap_ltp_lazy_atr_and_pdh_pdl_cache) ... ok
test_15min_outage_liq_vwap_boundary_expiry_and_eod_runner_lock (test_internet_outage_recovery.TestInternetOutageRecovery.test_15min_outage_liq_vwap_boundary_expiry_and_eod_runner_lock) ... ok
test_2min_outage_liq_vwap_with_open_position_and_pending_exit (test_internet_outage_recovery.TestInternetOutageRecovery.test_2min_outage_liq_vwap_with_open_position_and_pending_exit) ... ok
test_5min_outage_liq_vwap_open_position_lost_exit_response_and_recovery (test_internet_outage_recovery.TestInternetOutageRecovery.test_5min_outage_liq_vwap_open_position_lost_exit_response_and_recovery) ... ok
test_broker_adapter_api_failure_returns_none_and_respects_resubscribe_rules (test_internet_outage_recovery.TestInternetOutageRecovery.test_broker_adapter_api_failure_returns_none_and_respects_resubscribe_rules) ... ok
test_equity_5_symbol_coalesced_reconcile_429_retry_partial_backfill_and_concurrency (test_internet_outage_recovery.TestInternetOutageRecovery.test_equity_5_symbol_coalesced_reconcile_429_retry_partial_backfill_and_concurrency) ... ok
test_equity_intraday_2m_5m_15m_outage_blocks_entries_and_retains_unresolved_exit (test_internet_outage_recovery.TestInternetOutageRecovery.test_equity_intraday_2m_5m_15m_outage_blocks_entries_and_retains_unresolved_exit) ... ok
test_equity_pending_limit_failed_cancel_and_partial_fill_recovery (test_internet_outage_recovery.TestInternetOutageRecovery.test_equity_pending_limit_failed_cancel_and_partial_fill_recovery) ... ok
test_equity_restart_preserves_incomplete_outage_reconcile_until_completed (test_internet_outage_recovery.TestInternetOutageRecovery.test_equity_restart_preserves_incomplete_outage_reconcile_until_completed) ... ok
test_equity_startup_429_deferred_hydration_auto_recovers_after_cooldown (test_internet_outage_recovery.TestInternetOutageRecovery.test_equity_startup_429_deferred_hydration_auto_recovers_after_cooldown) ... ok
test_equity_startup_history_pending_survives_restart_and_blocks_incomplete_or (test_internet_outage_recovery.TestInternetOutageRecovery.test_equity_startup_history_pending_survives_restart_and_blocks_incomplete_or) ... ok
test_feed_resumed_reconciliation_and_candle_backfill_across_engines (test_internet_outage_recovery.TestInternetOutageRecovery.test_feed_resumed_reconciliation_and_candle_backfill_across_engines) ... ok
test_lost_buy_and_sell_responses_zero_duplicates_across_all_three_engines (test_internet_outage_recovery.TestInternetOutageRecovery.test_lost_buy_and_sell_responses_zero_duplicates_across_all_three_engines) ... ok
test_options_momentum_outage_blocks_entries_and_retains_trade_on_exit_verify_failure (test_internet_outage_recovery.TestInternetOutageRecovery.test_options_momentum_outage_blocks_entries_and_retains_trade_on_exit_verify_failure) ... ok
test_place_stoploss_order_modes (test_internet_outage_recovery.TestInternetOutageRecovery.test_place_stoploss_order_modes) ... ok
test_startup_offline_blocks_entries_and_preserves_open_positions (test_internet_outage_recovery.TestInternetOutageRecovery.test_startup_offline_blocks_entries_and_preserves_open_positions) ... ok
test_ws_reconnect_bounded_backoff_and_repeated_failures (test_internet_outage_recovery.TestInternetOutageRecovery.test_ws_reconnect_bounded_backoff_and_repeated_failures) ... ok
test_1515_hard_squareoff_never_skipped_when_bar_unfinalized_or_spot_zero (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_1515_hard_squareoff_never_skipped_when_bar_unfinalized_or_spot_zero) ... ok
test_calendar_rollover_on_explicit_expiry_map (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_calendar_rollover_on_explicit_expiry_map) ... ok
test_canonical_9_to_7_mapping_ist_and_provisional_55_charges (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_canonical_9_to_7_mapping_ist_and_provisional_55_charges) ... ok
test_fi_1_lost_sell_network_response_accepted_by_broker_zero_duplicate_sells (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_1_lost_sell_network_response_accepted_by_broker_zero_duplicate_sells) ... ok
test_fi_2_repeated_eod_polling_after_ambiguous_sell_with_open_broker_sell (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_2_repeated_eod_polling_after_ambiguous_sell_with_open_broker_sell) ... ok
test_fi_3_multiple_orphan_positions_recovery_required_with_runner_continuation (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_3_multiple_orphan_positions_recovery_required_with_runner_continuation) ... ok
test_fi_4_negative_signed_broker_net_quantity_detected_and_covered_with_buy (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_4_negative_signed_broker_net_quantity_detected_and_covered_with_buy) ... ok
test_fi_5_position_api_failure_never_treated_as_flat (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_5_position_api_failure_never_treated_as_flat) ... ok
test_fi_6_fsh_fsl_morning_sweep_expires_at_1130_and_afternoon_preserved_until_1445 (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_6_fsh_fsl_morning_sweep_expires_at_1130_and_afternoon_preserved_until_1445) ... ok
test_fi_7_quote_freshness_rejects_stale_missing_future_and_frozen_ws (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_7_quote_freshness_rejects_stale_missing_future_and_frozen_ws) ... ok
test_fi_8_and_fi_9_restart_with_partial_sell_pnl_and_custom_sl_target (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_fi_8_and_fi_9_restart_with_partial_sell_pnl_and_custom_sl_target) ... ok
test_p0_1_1515_runner_lock_when_exit_fails_until_flat (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p0_1_1515_runner_lock_when_exit_fails_until_flat) ... ok
test_p0_2_verify_protective_exit_exception_handled_gracefully (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p0_2_verify_protective_exit_exception_handled_gracefully) ... ok
test_p0_3_partial_exit_residual_qty_and_duplicate_sell_blocked (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p0_3_partial_exit_residual_qty_and_duplicate_sell_blocked) ... ok
test_p0_4_and_p1_3_multiple_orphan_positions_and_persisted_halt_restore (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p0_4_and_p1_3_multiple_orphan_positions_and_persisted_halt_restore) ... ok
test_p0_5_unknown_orderbook_triggers_entry_reconciliation_failed_halt (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p0_5_unknown_orderbook_triggers_entry_reconciliation_failed_halt) ... ok
test_p1_2_spot_outage_unavailable_warning_and_180s_emergency_exit (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p1_2_spot_outage_unavailable_warning_and_180s_emergency_exit) ... ok
test_p1_4_wall_clock_sweep_expiry_at_1130_without_candles (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p1_4_wall_clock_sweep_expiry_at_1130_without_candles) ... ok
test_p2_1_candles_1m_history_and_auxiliary_sets_bounded_at_500 (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_p2_1_candles_1m_history_and_auxiliary_sets_bounded_at_500) ... ok
test_protective_exit_verification_pending_partial_fill_and_duplicate_guard (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_protective_exit_verification_pending_partial_fill_and_duplicate_guard) ... ok
test_restart_recovery_trade_counter_limit_and_orphan_adoption (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_restart_recovery_trade_counter_limit_and_orphan_adoption) ... ok
test_spot_feed_drop_keeps_option_sl_active_and_emergency_exit_avoids_entry_fallback (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_spot_feed_drop_keeps_option_sl_active_and_emergency_exit_avoids_entry_fallback) ... ok
test_t18_opposing_sweep_conflict_and_1330_mss_pruning (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_t18_opposing_sweep_conflict_and_1330_mss_pruning) ... ok
test_window_boundary_cleanup_max_sweep_guard_and_bars_count (test_liq_vwap_acceptance.TestLiqVwapPhase2Acceptance.test_window_boundary_cleanup_max_sweep_guard_and_bars_count) ... ok
test_options_execute_exit_verifies_protective_exit_and_emits_ist_telemetry (test_phase2_alignment.TestPhase2Alignment.test_options_execute_exit_verifies_protective_exit_and_emits_ist_telemetry) ... ok
test_options_midday_reassessment_disabled_by_default_and_flips_when_enabled (test_phase2_alignment.TestPhase2Alignment.test_options_midday_reassessment_disabled_by_default_and_flips_when_enabled) ... ok
test_screener_regime_direction_reads_today_market_regime_state (test_phase2_alignment.TestPhase2Alignment.test_screener_regime_direction_reads_today_market_regime_state) ... ok
test_status_sh_runs_cleanly_on_unified_jsonl (test_phase2_alignment.TestPhase2Alignment.test_status_sh_runs_cleanly_on_unified_jsonl) ... ok
test_r6_01_broker_adapter_configures_bounded_8s_rest_timeout_and_handles_timeouts_safely (test_round6a_connectivity.TestRound6AConnectivity.test_r6_01_broker_adapter_configures_bounded_8s_rest_timeout_and_handles_timeouts_safely) ... ok
test_r6_01_lost_order_response_and_delayed_timeout_prevent_duplicate_buy_or_sell (test_round6a_connectivity.TestRound6AConnectivity.test_r6_01_lost_order_response_and_delayed_timeout_prevent_duplicate_buy_or_sell) ... ok
test_r6_03_watchdog_detects_sdk_desync_and_recovers_once_without_duplicate_subs (test_round6a_connectivity.TestRound6AConnectivity.test_r6_03_watchdog_detects_sdk_desync_and_recovers_once_without_duplicate_subs) ... ok
test_r6_03_ws_desync_ping_pong_timeout_and_auth_failure_recovery (test_round6a_connectivity.TestRound6AConnectivity.test_r6_03_ws_desync_ping_pong_timeout_and_auth_failure_recovery) ... ok
test_01_valid_complete_snapshots_and_regimes (test_shadow_observer_p1.TestShadowObserverP1.test_01_valid_complete_snapshots_and_regimes) ... ok
test_02_high_and_low_volatility_classifications (test_shadow_observer_p1.TestShadowObserverP1.test_02_high_and_low_volatility_classifications) ... ok
test_03_missing_india_vix_still_classifies_gracefully (test_shadow_observer_p1.TestShadowObserverP1.test_03_missing_india_vix_still_classifies_gracefully) ... ok
test_04_missing_atm_iv_still_classifies_gracefully (test_shadow_observer_p1.TestShadowObserverP1.test_04_missing_atm_iv_still_classifies_gracefully) ... ok
test_05_stale_data_and_outside_window_rejected (test_shadow_observer_p1.TestShadowObserverP1.test_05_stale_data_and_outside_window_rejected) ... ok
test_06_missing_timestamps_rejected (test_shadow_observer_p1.TestShadowObserverP1.test_06_missing_timestamps_rejected) ... ok
test_07_invalid_or_incomplete_ohlcv_rejected (test_shadow_observer_p1.TestShadowObserverP1.test_07_invalid_or_incomplete_ohlcv_rejected) ... ok
test_08_different_trading_dates_and_expiry_contexts (test_shadow_observer_p1.TestShadowObserverP1.test_08_different_trading_dates_and_expiry_contexts) ... ok
test_09_market_holidays_and_weekends_excluded (test_shadow_observer_p1.TestShadowObserverP1.test_09_market_holidays_and_weekends_excluded) ... ok
test_10_duplicate_snapshots_and_restart_idempotency (test_shadow_observer_p1.TestShadowObserverP1.test_10_duplicate_snapshots_and_restart_idempotency) ... ok
test_11_partial_collection_failure_and_recovery (test_shadow_observer_p1.TestShadowObserverP1.test_11_partial_collection_failure_and_recovery) ... ok
test_12_insufficient_data_when_below_min_metrics (test_shadow_observer_p1.TestShadowObserverP1.test_12_insufficient_data_when_below_min_metrics) ... ok
test_13_static_fixture_provider_replay (test_shadow_observer_p1.TestShadowObserverP1.test_13_static_fixture_provider_replay) ... ok
test_14_isolation_and_zero_trading_dependency_guards (test_shadow_observer_p1.TestShadowObserverP1.test_14_isolation_and_zero_trading_dependency_guards) ... ok
test_ist_window_boundaries_and_timezone_normalization (test_ws1_freeze_box.TestWS1FreezeBox.test_ist_window_boundaries_and_timezone_normalization) ... ok
test_lock_ignores_late_and_duplicate_candles (test_ws1_freeze_box.TestWS1FreezeBox.test_lock_ignores_late_and_duplicate_candles) ... ok
test_parse_candle_ts_ist_formats (test_ws1_freeze_box.TestWS1FreezeBox.test_parse_candle_ts_ist_formats) ... ok
test_post_1100_restart_blocks_on_insufficient_history (test_ws1_freeze_box.TestWS1FreezeBox.test_post_1100_restart_blocks_on_insufficient_history) ... ok
test_post_1100_restart_reconstructs_full_history (test_ws1_freeze_box.TestWS1FreezeBox.test_post_1100_restart_reconstructs_full_history) ... ok
test_pre_1100_restart_stays_unlocked_and_locks_at_1100 (test_ws1_freeze_box.TestWS1FreezeBox.test_pre_1100_restart_stays_unlocked_and_locks_at_1100) ... ok
test_persistent_dead_feed_transitions_to_feed_dead (test_ws2_equity_feed_health.TestWS2EquityFeedHealth.test_persistent_dead_feed_transitions_to_feed_dead) ... ok
test_recovery_via_approved_path_and_rate_limit_respect (test_ws2_equity_feed_health.TestWS2EquityFeedHealth.test_recovery_via_approved_path_and_rate_limit_respect) ... ok
test_rejects_invalid_and_stale_ticks_and_tracks_timestamps (test_ws2_equity_feed_health.TestWS2EquityFeedHealth.test_rejects_invalid_and_stale_ticks_and_tracks_timestamps) ... ok
test_verify_protective_exit_requires_order_and_broker_position_flat (test_ws2_equity_feed_health.TestWS2EquityFeedHealth.test_verify_protective_exit_requires_order_and_broker_position_flat) ... ok
test_capital_band_boundaries_for_nifty_65_qty (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_capital_band_boundaries_for_nifty_65_qty) ... ok
test_final_trigger_rejects_live_spike_out_of_band_without_substitution (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_final_trigger_rejects_live_spike_out_of_band_without_substitution) ... ok
test_final_trigger_rejects_stale_or_zero_ltp (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_final_trigger_rejects_stale_or_zero_ltp) ... ok
test_final_trigger_submits_order_when_in_band (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_final_trigger_submits_order_when_in_band) ... ok
test_accounts_for_concurrent_pending_order_risk (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_accounts_for_concurrent_pending_order_risk) ... ok
test_rejects_oversized_25pct_sl_on_first_trade_and_accepts_tight_structural_sl (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_rejects_oversized_25pct_sl_on_first_trade_and_accepts_tight_structural_sl) ... ok
test_rejects_second_trade_when_headroom_below_planned_1r_risk (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_rejects_second_trade_when_headroom_below_planned_1r_risk) ... ok
test_releases_pending_risk_on_order_rejection_or_exception (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_releases_pending_risk_on_order_rejection_or_exception) ... ok
test_remaining_headroom_formula_with_positive_zero_and_negative_pnl (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_remaining_headroom_formula_with_positive_zero_and_negative_pnl) ... ok
test_broker_adapter_ws_tick_age_and_resubscribe_cooldown (test_ws5_liq_vwap_watchdog.TestWS5LiqVWAPWatchdog.test_broker_adapter_ws_tick_age_and_resubscribe_cooldown) ... ok
test_watchdog_logs_feed_stale_blocks_stale_cache_and_respects_60s_rest_cooldown (test_ws5_liq_vwap_watchdog.TestWS5LiqVWAPWatchdog.test_watchdog_logs_feed_stale_blocks_stale_cache_and_respects_60s_rest_cooldown) ... ok

----------------------------------------------------------------------
Ran 110 tests in 5.414s

OK
```

Standing by for independent review and Project Owner approval.
