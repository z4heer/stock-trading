Dono root causes / extension points bilkul clear mil gaye:

1. **`engines/options_momentum/engine.py:541`**: `_v3_emit(...)` mein `mfe_r` aur `mae_r` pass hi nahi ho rahe, isliye default `0.0` log hota hai.
2. **`web_app/backend/`**: Clean modular FastAPI structure (`routers/`, `services/`), jahan `services/eod_journal.py` + `routers/journal.py` directly fit honge.

---

### Fix 1: Patch `engines/options_momentum/engine.py` (`mfe_r` / `mae_r` in `POSITION_CLOSED`)

Pehle `highest_price` aur `initial_risk_pts` variables ki exact availability line `530–560` mein confirm karke patch kar lo. Yeh Python one-liner safe check + patch karega:

```bash
python3 - <<'PY'
from pathlib import Path

p = Path("engines/options_momentum/engine.py")
text = p.read_text(encoding="utf-8")

old = """    _v3_emit(
        telemetry,
        state=EnginePhase.HUNTING_SETUP,
        event="POSITION_CLOSED",
        symbol=active_sym,
        direction=direction,
        daily_pnl=new_daily_pnl,
        pnl_net=net,
        extra={"""

if old not in text:
    raise SystemExit("Target block not found - check indentation around line 541")

new = """    _mfe_r = 0.0
    _mae_r = 0.0
    if initial_risk_pts and initial_risk_pts > 0:
        _peak = max(float(highest_price), float(entry_price), float(exit_px))
        _mfe_r = round((_peak - float(entry_price)) / float(initial_risk_pts), 2)
        if exit_px < entry_price:
            _mae_r = round((float(entry_price) - float(exit_px)) / float(initial_risk_pts), 2)

    _v3_emit(
        telemetry,
        state=EnginePhase.HUNTING_SETUP,
        event="POSITION_CLOSED",
        symbol=active_sym,
        direction=direction,
        daily_pnl=new_daily_pnl,
        pnl_net=net,
        mfe_r=_mfe_r,
        mae_r=_mae_r,
        extra={"""

p.write_text(text.replace(old, new, 1), encoding="utf-8")
print("Patched engine.py successfully.")
PY

```

*(Quick check: `git diff engines/options_momentum/engine.py` aur `./venv/bin/python -m py_compile engines/options_momentum/engine.py`.)*

---

### Fix 2: SwingPilot V3.1 Backend — `eod_journal.py` + `routers/journal.py`

#### A. Create `web_app/backend/services/eod_journal.py`

```bash
cat <<'EOF' > web_app/backend/services/eod_journal.py
"""EOD Archive & Trade Post-Mortem parser (read-only, zero external deps)."""

from __future__ import annotations

import csv
import json
import re
from pathlib import Path
from typing import Any

REPO_ROOT = Path(__file__).resolve().parents[3]
DEFAULT_ARCHIVE_ROOT = REPO_ROOT / "logs" / "eod_archive"

_DATE_RE = re.compile(r"^\d{4}-\d{2}-\d{2}$")
_RATE_LIMIT_RE = re.compile(r"429|Too Many Requests|rate limited", re.IGNORECASE)


def list_archive_dates(archive_root: Path | None = None) -> list[str]:
    root = archive_root or DEFAULT_ARCHIVE_ROOT
    if not root.exists():
        return []
    dates = [
        p.name for p in root.iterdir()
        if p.is_dir() and _DATE_RE.match(p.name)
    ]
    return sorted(dates, reverse=True)


def _safe_float(val: Any, default: float = 0.0) -> float:
    try:
        return float(val)
    except (TypeError, ValueError):
        return default


def _safe_int(val: Any, default: int = 0) -> int:
    try:
        return int(float(val))
    except (TypeError, ValueError):
        return default


def _parse_trades_csv(day_dir: Path, date_str: str) -> list[dict[str, Any]]:
    csv_path = day_dir / "trades" / f"v3_paper_trades_log_{date_str}.csv"
    if not csv_path.exists():
        return []

    trades: list[dict[str, Any]] = []
    with csv_path.open("r", encoding="utf-8", errors="replace", newline="") as f:
        reader = csv.DictReader(f)
        for row in reader:
            entry = _safe_float(row.get("entry_price") or row.get("entry"))
            exit_px = _safe_float(row.get("exit_price") or row.get("exit"))
            highest = _safe_float(row.get("highest_price") or row.get("highest") or max(entry, exit_px))
            qty = _safe_int(row.get("qty"))
            gross = _safe_float(row.get("gross_pnl") or row.get("pnl_gross"))
            net = _safe_float(row.get("net_pnl") or row.get("pnl_net"))
            charges = round(gross - net, 2) if gross != 0 or net != 0 else 0.0
            mfe_pts = round(max(0.0, highest - entry), 2) if entry > 0 else 0.0
            mfe_rs = round(mfe_pts * qty, 2) if qty > 0 else 0.0
            trades.append({
                "timestamp": row.get("timestamp") or row.get("time") or "",
                "symbol": row.get("symbol") or "",
                "qty": qty,
                "entry": entry,
                "exit": exit_px,
                "highest": highest,
                "stage": row.get("stage") or "",
                "reason": row.get("reason") or "",
                "gross_pnl": gross,
                "charges": charges,
                "net_pnl": net,
                "mfe_pts": mfe_pts,
                "mfe_rs": mfe_rs,
                "mfe_r": None,  # enriched from telemetry initial R if available
            })
    return trades


def _parse_telemetry(day_dir: Path, date_str: str) -> tuple[dict[str, int], dict[str, dict[str, float]]]:
    jl_path = day_dir / "telemetry" / f"v3_telemetry_{date_str}.jsonl"
    reject_counts: dict[str, int] = {}
    entry_risk_by_sym: dict[str, dict[str, float]] = {}

    if not jl_path.exists():
        return reject_counts, entry_risk_by_sym

    with jl_path.open("r", encoding="utf-8", errors="replace") as f:
        for line in f:
            line = line.strip()
            if not line:
                continue
            try:
                ev = json.loads(line)
            except json.JSONDecodeError:
                continue
            event_name = ev.get("event")
            if event_name == "CANDIDATE_REJECTED":
                reason = str(ev.get("reject_reason") or ev.get("reason") or "UNKNOWN")
                reject_counts[reason] = reject_counts.get(reason, 0) + 1
            elif event_name == "ENTRY_FILLED":
                sym = str(ev.get("symbol") or "")
                entry = _safe_float(ev.get("entry"))
                sl = _safe_float(ev.get("sl"))
                if sym and entry > 0 and sl > 0 and entry > sl:
                    entry_risk_by_sym[sym] = {"entry": entry, "sl": sl, "r_pts": round(entry - sl, 2)}

    return reject_counts, entry_risk_by_sym


def _count_rate_limits(day_dir: Path) -> dict[str, Any]:
    oa_log = day_dir / "tmux" / "openalgo.txt"
    total = 0
    by_endpoint: dict[str, int] = {}
    if not oa_log.exists():
        return {"total": 0, "by_endpoint": {}}

    with oa_log.open("r", encoding="utf-8", errors="replace") as f:
        for line in f:
            if not _RATE_LIMIT_RE.search(line):
                continue
            total += 1
            if "/data/depth" in line:
                ep = "/data/depth"
            elif "/data/history" in line:
                ep = "/data/history"
            elif "/data/quotes" in line:
                ep = "/data/quotes"
            else:
                ep = "other"
            by_endpoint[ep] = by_endpoint.get(ep, 0) + 1

    return {"total": total, "by_endpoint": by_endpoint}


def load_eod_report(date_str: str, archive_root: Path | None = None) -> dict[str, Any]:
    if not _DATE_RE.match(date_str):
        raise ValueError(f"Invalid archive date format: {date_str}")

    root = archive_root or DEFAULT_ARCHIVE_ROOT
    day_dir = root / date_str
    if not day_dir.exists() or not day_dir.is_dir():
        raise FileNotFoundError(f"Archive not found for date: {date_str}")

    trades = _parse_trades_csv(day_dir, date_str)
    reject_counts, entry_risk_by_sym = _parse_telemetry(day_dir, date_str)
    rate_limits = _count_rate_limits(day_dir)

    for t in trades:
        risk_info = entry_risk_by_sym.get(t["symbol"])
        if risk_info and risk_info["r_pts"] > 0:
            t["initial_sl"] = risk_info["sl"]
            t["initial_r_pts"] = risk_info["r_pts"]
            t["mfe_r"] = round(t["mfe_pts"] / risk_info["r_pts"], 2)

    gross_total = round(sum(t["gross_pnl"] for t in trades), 2)
    charges_total = round(sum(t["charges"] for t in trades), 2)
    net_total = round(sum(t["net_pnl"] for t in trades), 2)
    mfe_vals = [t["mfe_r"] for t in trades if t["mfe_r"] is not None]
    avg_mfe_r = round(sum(mfe_vals) / len(mfe_vals), 2) if mfe_vals else None

    broker_snap = {}
    snap_path = day_dir / "broker_snapshot.json"
    if snap_path.exists():
        try:
            broker_snap = json.loads(snap_path.read_text(encoding="utf-8"))
        except json.JSONDecodeError:
            broker_snap = {}

    return {
        "date": date_str,
        "summary": {
            "total_trades": len(trades),
            "gross_pnl": gross_total,
            "charges": charges_total,
            "net_pnl": net_total,
            "avg_mfe_r": avg_mfe_r,
            "rate_limit_hits": rate_limits["total"],
        },
        "trades": trades,
        "reject_reasons": reject_counts,
        "rate_limits": rate_limits,
        "broker_snapshot": broker_snap,
    }
EOF

```

#### B. Create `web_app/backend/routers/journal.py`

```bash
cat <<'EOF' > web_app/backend/routers/journal.py
"""Read-only EOD Archive & Trade Post-Mortem endpoints."""

from __future__ import annotations

from fastapi import APIRouter, HTTPException

from web_app.backend.services.eod_journal import list_archive_dates, load_eod_report

router = APIRouter(prefix="/api/journal", tags=["journal"])


@router.get("/dates")
def get_journal_dates() -> dict[str, list[str]]:
    return {"dates": list_archive_dates()}


@router.get("/{date_str}")
def get_journal_report(date_str: str) -> dict:
    try:
        return load_eod_report(date_str)
    except ValueError as exc:
        raise HTTPException(status_code=400, detail=str(exc)) from exc
    except FileNotFoundError as exc:
        raise HTTPException(status_code=404, detail=str(exc)) from exc
EOF

```

#### C. Register router in `web_app/backend/main.py`

```bash
python3 - <<'PY'
from pathlib import Path

p = Path("web_app/backend/main.py")
text = p.read_text(encoding="utf-8")

imp = "from web_app.backend.routers.journal import router as journal_router\n"
if imp not in text:
    text = text.replace(
        "from web_app.backend.routers.setup import router as setup_router\n",
        "from web_app.backend.routers.setup import router as setup_router\n" + imp,
    )
if "app.include_router(journal_router)" not in text:
    text = text.replace(
        "app.include_router(setup_router)\n",
        "app.include_router(setup_router)\napp.include_router(journal_router)\n",
    )
p.write_text(text, encoding="utf-8")
print("Registered journal_router in main.py")
PY

```

---

### Verify Both Fixes Immediately

Run these checks and paste the output:

```bash
./venv/bin/python -m py_compile engines/options_momentum/engine.py web_app/backend/services/eod_journal.py web_app/backend/routers/journal.py web_app/backend/main.py
./venv/bin/python -c "from web_app.backend.services.eod_journal import load_eod_report; import json; print(json.dumps(load_eod_report('2026-12-18'), indent=2))"

```

Once yeh green aa jata hai, main turant **Angular 19 EOD Journal tab** aur **`tests/test_journal_v31_offline.py`** de dunga.
