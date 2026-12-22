Good news—all three engines are alive, OpenAlgo is `UP(200)`, and the uniform session window is now confirmed.

### 1. Live Engine Health Check (`Tue, Dec 22, 2026 ~09:42 IST`)

* **PnL / Trades:** `0T` | **`₹0.00`** across all 3 engines.
* **Copilot UI:** Backend (`PID 7353`) and Frontend (`PID 7354`) running cleanly on `:8000` / `:4200`.
* **429 Check (`openalgo:0`):** The 429 burst in the snippet is from **`09:13:43–09:13:52 IST`** (right at market-open startup). No `/data/depth` → `/data/quotes` storm is visible after that.
* **Per-Engine Status:**
* **Options (`algo_sess0:0`):** `HUNTING_SETUP` — rotated cleanly from `SENSEX24DEC2682800PE` (`₹278.05 > ₹275.00`) to **`SENSEX24DEC2682700PE`** (`₹242.25`). Currently skipping rightly due to extension (`Ext +15.9%` / `+25.1%` / `+14.7%` / `+11.4% > +8%`).
* **Equity (`algo_sess0:1`):** `SETUP_ARMED:AWAITING_RECLAIM` (`last: MSS_INVALIDATED`) — `INFY`, `BEL`, `TECHM`, `HCLTECH`, and `SENSEX` all recovered to `FEED_LIVE` after the early `429` cooldown.
* **LiqVWAP (`algo_sess0:2`):** `STRUCTURE_OBSERVE` (`last: OPENING_COOLDOWN`) — `SENSEX 82840.06 | Levels 3 | SCANNING_LIQUIDITY`. Clean WebSocket ticks.



### 2. Confirmed Uniform Window (`config.py`)

Both engines are already uniform at **`09:30` – `14:45` IST**:

* `config.py:46`: `OPTIONS_WINDOW_START = "09:30"`
* `config.py:47`: `OPTIONS_WINDOW_END = "14:45"`
* `config.py:51`: `EQUITY_WINDOW_START = "09:30"`
* `config.py:52`: `EQUITY_WINDOW_END = "14:45"`

*(Note: `engines/options_momentum/engine.py:1155` only has `13:30` as a fallback default if `OPTIONS_WINDOW_END` isn't set in `config.py`.)*

---

### 3. Shift to Coding: BTST Phase 1 (Isolated — Safe During Live Hours)

We'll only create two brand-new files—**zero edits** to `engines/options_momentum/`, `engines/equity_intraday/`, `engines/liquidity_vwap/`, `broker_adapter.py`, `config.py`, or `logs/`:

1. `engines/btst/__init__.py`
2. `engines/btst/promoter.py` — Pure, stateless Cash Equity (`CNC`) Intraday-to-BTST rule evaluator (5 promotion gates, delivery friction calculator, and `09:16–09:45 IST` next-day exit logic).
3. `tests/test_btst_offline.py` — Offline unit tests (zero OpenAlgo/Fyers calls).

Run this to create the folder and files right now:

```bash
cd ~/trading-projects/option-trailing-algo
mkdir -p engines/btst
touch engines/btst/__init__.py

```

### `engines/btst/promoter.py`

```python
"""Pure stateless rule engine for Cash Equity (CNC) Intraday-to-BTST promotion.

Isolated Phase-1 module for 1-week paper forward testing:
- Zero broker/REST calls (no 429 impact on live intraday engines).
- Evaluates active CNC positions between 15:05 and 15:15 IST.
- Evaluates next-day opening exit rules between 09:16 and 09:45 IST.
"""

from __future__ import annotations

from dataclasses import dataclass, field
import datetime
from typing import List, Optional


PROMOTION_START = datetime.time(15, 5)
PROMOTION_END = datetime.time(15, 15)
NEXT_DAY_EXIT_START = datetime.time(9, 16)
NEXT_DAY_GAP_UP_BOOK_BY = datetime.time(9, 30)
NEXT_DAY_FLAT_EXIT_BY = datetime.time(9, 45)


@dataclass(frozen=True)
class BtstPromotionInput:
    symbol: str
    product: str  # Must be "CNC"
    entry_price: float
    ltp: float
    qty: int
    day_high: float
    day_low: float
    index_ltp: float
    index_day_high: float
    index_day_low: float
    quote_age_sec: float
    is_rate_limited: bool = False
    vix_spiking: bool = False
    event_clear: bool = True
    r_multiple: Optional[float] = None
    now_time: Optional[datetime.time] = None
    # Thresholds (BA-reviewed defaults)
    min_profit_pct: float = 1.2
    min_r_multiple: float = 1.2
    max_close_from_high_ratio: float = 0.25  # top 25% of day's range
    max_index_from_high_ratio: float = 0.35  # top 35% of index range
    max_quote_age_sec: float = 30.0
    max_overnight_gap_risk_pct: float = 1.5


@dataclass(frozen=True)
class BtstPromotionDecision:
    action: str  # "PROMOTE_TO_BTST" | "CLOSE_INTRADAY" | "STALE_BLOCKED" | "OUTSIDE_WINDOW"
    symbol: str
    gross_gain_pct: float
    gross_gain_rs: float
    est_friction_rs: float
    net_gain_rs: float
    close_from_high_ratio: float
    index_from_high_ratio: float
    overnight_gap_budget_rs: float
    failed_gates: List[str] = field(default_factory=list)
    passed_gates: List[str] = field(default_factory=list)


@dataclass(frozen=True)
class NextDayExitInput:
    symbol: str
    entry_price: float
    prev_day_close: float
    prev_day_high: float
    open_price: float
    ltp: float
    now_time: datetime.time
    first_3m_low: Optional[float] = None
    stop_loss_price: Optional[float] = None
    gap_up_pct_threshold: float = 1.0
    gap_down_pct_threshold: float = -1.0
    flat_low_pct: float = -0.5


@dataclass(frozen=True)
class NextDayExitDecision:
    action: str  # "EXIT_NOW" | "TRAIL_STOP" | "HOLD" | "WAIT_OPEN_DISCOVERY"
    scenario: str  # "GAP_UP" | "FLAT_OPEN" | "GAP_DOWN"
    gap_pct: float
    reason: str
    suggested_sl: Optional[float] = None


def estimate_cnc_roundtrip_friction(entry_price: float, exit_price: float, qty: int) -> float:
    """Estimates Indian cash equity CNC round-trip charges (STT + stamp + exchange/SEBI/GST + DP)."""
    if entry_price <= 0 or exit_price <= 0 or qty <= 0:
        return 0.0
    buy_val = entry_price * qty
    sell_val = exit_price * qty
    turnover = buy_val + sell_val

    stt = 0.001 * buy_val + 0.001 * sell_val  # 0.1% each side on delivery
    stamp_duty = 0.00015 * buy_val  # 0.015% on buy
    txn_and_sebi = 0.0000335 * turnover  # approx NSE txn + SEBI fees
    gst = 0.18 * txn_and_sebi
    dp_charge = 15.93  # approx single-scrip DP sell charge incl. GST
    return round(stt + stamp_duty + txn_and_sebi + gst + dp_charge, 2)


def _close_from_high_ratio(ltp: float, day_high: float, day_low: float) -> float:
    rng = day_high - day_low
    if rng <= 0:
        return 1.0
    return max(0.0, min(1.0, (day_high - ltp) / rng))


def evaluate_btst_promotion(inp: BtstPromotionInput) -> BtstPromotionDecision:
    """Evaluates whether an active intraday CNC position qualifies for BTST carry."""
    gross_gain_rs = (inp.ltp - inp.entry_price) * inp.qty
    gross_gain_pct = ((inp.ltp - inp.entry_price) / inp.entry_price * 100.0) if inp.entry_price > 0 else 0.0
    est_friction_rs = estimate_cnc_roundtrip_friction(inp.entry_price, inp.ltp, inp.qty)
    net_gain_rs = round(gross_gain_rs - est_friction_rs, 2)
    close_ratio = _close_from_high_ratio(inp.ltp, inp.day_high, inp.day_low)
    index_ratio = _close_from_high_ratio(inp.index_ltp, inp.index_day_high, inp.index_day_low)
    pos_val = max(0.0, inp.ltp * inp.qty)
    gap_budget_rs = round(min(max(0.0, gross_gain_rs), pos_val * (inp.max_overnight_gap_risk_pct / 100.0)), 2)

    passed: List[str] = []
    failed: List[str] = []

    if inp.now_time is not None and not (PROMOTION_START <= inp.now_time <= PROMOTION_END):
        return BtstPromotionDecision(
            action="OUTSIDE_WINDOW",
            symbol=inp.symbol,
            gross_gain_pct=round(gross_gain_pct, 2),
            gross_gain_rs=round(gross_gain_rs, 2),
            est_friction_rs=est_friction_rs,
            net_gain_rs=net_gain_rs,
            close_from_high_ratio=round(close_ratio, 3),
            index_from_high_ratio=round(index_ratio, 3),
            overnight_gap_budget_rs=gap_budget_rs,
            failed_gates=["OUTSIDE_PROMOTION_WINDOW"],
            passed_gates=[],
        )

    # Gate 5 first: feed health hard block
    if inp.is_rate_limited or inp.quote_age_sec > inp.max_quote_age_sec or inp.ltp <= 0:
        if inp.is_rate_limited:
            failed.append("RATE_LIMITED_429")
        if inp.quote_age_sec > inp.max_quote_age_sec:
            failed.append("STALE_QUOTE")
        if inp.ltp <= 0:
            failed.append("INVALID_LTP")
        return BtstPromotionDecision(
            action="STALE_BLOCKED",
            symbol=inp.symbol,
            gross_gain_pct=round(gross_gain_pct, 2),
            gross_gain_rs=round(gross_gain_rs, 2),
            est_friction_rs=est_friction_rs,
            net_gain_rs=net_gain_rs,
            close_from_high_ratio=round(close_ratio, 3),
            index_from_high_ratio=round(index_ratio, 3),
            overnight_gap_budget_rs=gap_budget_rs,
            failed_gates=failed,
            passed_gates=passed,
        )

    # Gate 1: Strict CNC product
    if str(inp.product).strip().upper() == "CNC":
        passed.append("PRODUCT_CNC")
    else:
        failed.append("NOT_CNC_PRODUCT")

    # Gate 2: Profit cushion (gross >= +1.2% or >= +1.2R, and net-of-friction positive)
    cushion_ok = gross_gain_pct >= inp.min_profit_pct or (
        inp.r_multiple is not None and inp.r_multiple >= inp.min_r_multiple
    )
    if cushion_ok and net_gain_rs > 0:
        passed.append("PROFIT_CUSHION_OK")
    else:
        failed.append("INSUFFICIENT_PROFIT_CUSHION")

    # Gate 3: Close quality (top 25% of day's range)
    if close_ratio <= inp.max_close_from_high_ratio:
        passed.append("CLOSE_NEAR_HIGH")
    else:
        failed.append("WEAK_CLOSE_IN_RANGE")

    # Gate 4: Index regime + VIX stability
    if index_ratio <= inp.max_index_from_high_ratio and not inp.vix_spiking:
        passed.append("INDEX_REGIME_OK")
    else:
        if index_ratio > inp.max_index_from_high_ratio:
            failed.append("WEAK_INDEX_CLOSE")
        if inp.vix_spiking:
            failed.append("VIX_SPIKING")

    # Gate 5b: Event hygiene
    if inp.event_clear:
        passed.append("EVENT_CLEAR")
    else:
        failed.append("EVENT_RISK_FLAGGED")

    action = "PROMOTE_TO_BTST" if not failed else "CLOSE_INTRADAY"
    return BtstPromotionDecision(
        action=action,
        symbol=inp.symbol,
        gross_gain_pct=round(gross_gain_pct, 2),
        gross_gain_rs=round(gross_gain_rs, 2),
        est_friction_rs=est_friction_rs,
        net_gain_rs=net_gain_rs,
        close_from_high_ratio=round(close_ratio, 3),
        index_from_high_ratio=round(index_ratio, 3),
        overnight_gap_budget_rs=gap_budget_rs,
        failed_gates=failed,
        passed_gates=passed,
    )


def evaluate_next_day_exit(inp: NextDayExitInput) -> NextDayExitDecision:
    """Evaluates morning exit rules (09:16 - 09:45 IST) for an overnight CNC BTST position."""
    gap_pct = (
        ((inp.open_price - inp.prev_day_close) / inp.prev_day_close * 100.0)
        if inp.prev_day_close > 0
        else 0.0
    )
    if gap_pct >= inp.gap_up_pct_threshold:
        scenario = "GAP_UP"
    elif gap_pct <= inp.gap_down_pct_threshold:
        scenario = "GAP_DOWN"
    else:
        scenario = "FLAT_OPEN"

    # First 60s opening discovery guard (09:15:00 - 09:15:59)
    if inp.now_time < NEXT_DAY_EXIT_START:
        return NextDayExitDecision(
            action="WAIT_OPEN_DISCOVERY",
            scenario=scenario,
            gap_pct=round(gap_pct, 2),
            reason="Wait until 09:16 IST for opening discovery to settle",
        )

    # Hard SL / Gap-down protection
    if scenario == "GAP_DOWN" or (inp.stop_loss_price is not None and inp.ltp <= inp.stop_loss_price):
        return NextDayExitDecision(
            action="EXIT_NOW",
            scenario="GAP_DOWN" if scenario == "GAP_DOWN" else scenario,
            gap_pct=round(gap_pct, 2),
            reason="Gap-down or protective SL breached — immediate exit",
        )

    # Gap-up handling: trail below first 3m low or book by 09:30 IST
    if scenario == "GAP_UP":
        if inp.now_time >= NEXT_DAY_GAP_UP_BOOK_BY:
            return NextDayExitDecision(
                action="EXIT_NOW",
                scenario=scenario,
                gap_pct=round(gap_pct, 2),
                reason="Gap-up time book window reached (09:30 IST)",
            )
        if inp.first_3m_low is not None and inp.ltp < inp.first_3m_low:
            return NextDayExitDecision(
                action="EXIT_NOW",
                scenario=scenario,
                gap_pct=round(gap_pct, 2),
                reason="Broke below first 3m candle low after gap-up",
            )
        return NextDayExitDecision(
            action="TRAIL_STOP",
            scenario=scenario,
            gap_pct=round(gap_pct, 2),
            reason="Gap-up holding — trail below first 3m low",
            suggested_sl=inp.first_3m_low,
        )

    # Flat open handling: hold max till 09:45 IST; exit if below PDH at cutoff
    if inp.now_time >= NEXT_DAY_FLAT_EXIT_BY:
        if inp.ltp < inp.prev_day_high:
            return NextDayExitDecision(
                action="EXIT_NOW",
                scenario=scenario,
                gap_pct=round(gap_pct, 2),
                reason="Flat open failed to reclaim PDH by 09:45 IST",
            )
        return NextDayExitDecision(
            action="TRAIL_STOP",
            scenario=scenario,
            gap_pct=round(gap_pct, 2),
            reason="Reclaimed PDH by 09:45 IST — trail tightly",
            suggested_sl=inp.prev_day_high,
        )

    return NextDayExitDecision(
        action="HOLD",
        scenario=scenario,
        gap_pct=round(gap_pct, 2),
        reason="Flat open monitoring until 09:45 IST for PDH break",
    )

```

### `tests/test_btst_offline.py`

```python
import datetime
from engines.btst.promoter import (
    BtstPromotionInput,
    NextDayExitInput,
    estimate_cnc_roundtrip_friction,
    evaluate_btst_promotion,
    evaluate_next_day_exit,
)


def _base_promo_input(**overrides):
    data = dict(
        symbol="INFY",
        product="CNC",
        entry_price=1500.0,
        ltp=1525.0,  # +1.67%
        qty=20,
        day_high=1530.0,
        day_low=1490.0,  # close_from_high_ratio = 5/40 = 0.125 (<= 0.25)
        index_ltp=83400.0,
        index_day_high=83500.0,
        index_day_low=83000.0,  # ratio = 100/500 = 0.20 (<= 0.35)
        quote_age_sec=5.0,
        is_rate_limited=False,
        vix_spiking=False,
        event_clear=True,
        now_time=datetime.time(15, 10),
    )
    data.update(overrides)
    return BtstPromotionInput(**data)


def test_promote_all_gates_pass():
    dec = evaluate_btst_promotion(_base_promo_input())
    assert dec.action == "PROMOTE_TO_BTST"
    assert dec.failed_gates == []
    assert dec.net_gain_rs > 0
    assert dec.overnight_gap_budget_rs > 0


def test_reject_non_cnc_product():
    dec = evaluate_btst_promotion(_base_promo_input(product="MIS"))
    assert dec.action == "CLOSE_INTRADAY"
    assert "NOT_CNC_PRODUCT" in dec.failed_gates


def test_reject_insufficient_profit_cushion():
    dec = evaluate_btst_promotion(_base_promo_input(ltp=1510.0, day_high=1512.0))  # +0.67%
    assert dec.action == "CLOSE_INTRADAY"
    assert "INSUFFICIENT_PROFIT_CUSHION" in dec.failed_gates


def test_reject_weak_close_in_range():
    dec = evaluate_btst_promotion(_base_promo_input(ltp=1510.0, day_high=1540.0, day_low=1490.0))
    assert dec.action == "CLOSE_INTRADAY"
    assert "WEAK_CLOSE_IN_RANGE" in dec.failed_gates


def test_stale_and_429_block():
    dec_stale = evaluate_btst_promotion(_base_promo_input(quote_age_sec=45.0))
    assert dec_stale.action == "STALE_BLOCKED"
    assert "STALE_QUOTE" in dec_stale.failed_gates

    dec_429 = evaluate_btst_promotion(_base_promo_input(is_rate_limited=True))
    assert dec_429.action == "STALE_BLOCKED"
    assert "RATE_LIMITED_429" in dec_429.failed_gates


def test_outside_promotion_window():
    dec = evaluate_btst_promotion(_base_promo_input(now_time=datetime.time(14, 30)))
    assert dec.action == "OUTSIDE_WINDOW"


def test_next_day_gap_up_down_and_flat():
    # Opening discovery wait
    d_wait = evaluate_next_day_exit(NextDayExitInput(
        symbol="INFY", entry_price=1500.0, prev_day_close=1525.0, prev_day_high=1530.0,
        open_price=1550.0, ltp=1552.0, now_time=datetime.time(9, 15, 30),
    ))
    assert d_wait.action == "WAIT_OPEN_DISCOVERY"

    # Gap-down immediate exit
    d_down = evaluate_next_day_exit(NextDayExitInput(
        symbol="INFY", entry_price=1500.0, prev_day_close=1525.0, prev_day_high=1530.0,
        open_price=1505.0, ltp=1504.0, now_time=datetime.time(9, 16),
    ))
    assert d_down.action == "EXIT_NOW"
    assert d_down.scenario == "GAP_DOWN"

    # Gap-up trail then book by 09:30
    d_up_trail = evaluate_next_day_exit(NextDayExitInput(
        symbol="INFY", entry_price=1500.0, prev_day_close=1525.0, prev_day_high=1530.0,
        open_price=1550.0, ltp=1555.0, first_3m_low=1545.0, now_time=datetime.time(9, 20),
    ))
    assert d_up_trail.action == "TRAIL_STOP"
    assert d_up_trail.suggested_sl == 1545.0

    d_up_book = evaluate_next_day_exit(NextDayExitInput(
        symbol="INFY", entry_price=1500.0, prev_day_close=1525.0, prev_day_high=1530.0,
        open_price=1550.0, ltp=1558.0, first_3m_low=1545.0, now_time=datetime.time(9, 30),
    ))
    assert d_up_book.action == "EXIT_NOW"

    # Flat open failing PDH at 09:45
    d_flat = evaluate_next_day_exit(NextDayExitInput(
        symbol="INFY", entry_price=1500.0, prev_day_close=1525.0, prev_day_high=1530.0,
        open_price=1524.0, ltp=1527.0, now_time=datetime.time(9, 45),
    ))
    assert d_flat.action == "EXIT_NOW"
    assert d_flat.scenario == "FLAT_OPEN"


def test_friction_positive():
    f = estimate_cnc_roundtrip_friction(1500.0, 1525.0, 20)
    assert f > 70.0  # STT + stamp + GST + DP

```

Save both files and run:

```bash
./venv/bin/pytest tests/test_btst_offline.py -v

```

Paste the test output once green, and we'll plan the paper ledger (`logs/btst_paper_state.json`) + Angular UI tab for **after market close**.
