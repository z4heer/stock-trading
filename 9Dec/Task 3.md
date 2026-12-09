##
Yeh teeno exact lines update karni hain — har ek sirf 1–2 lines ka clean change hai:

### 1. `tests/test_equity_sweep_v2.py` — Line 581 (`13:30` -> `15:10`)

**Old:**

```python
            # 13:30 IST hard flatten triggers SESSION_HANDOVER
            b.quotes["RELIANCE"]["ltp"] = 992.0
            eng.last_quotes["RELIANCE"] = b.quotes["RELIANCE"]
            stopped = eng.check_session_handover(_ts(13, 30))

```

**New:**

```python
            # 15:10 IST hard flatten triggers SESSION_HANDOVER
            b.quotes["RELIANCE"]["ltp"] = 992.0
            eng.last_quotes["RELIANCE"] = b.quotes["RELIANCE"]
            stopped = eng.check_session_handover(_ts(15, 10))

```

---

### 2. `tests/test_equity_sweep_v2.py` — Line 807 (`STRUCTURE_OBSERVE` -> `HUNTING_SETUP`, kyunki `09:58 IST` ab `09:30` entry window ke andar hai)

**Old:**

```python
            ok = eng.initialize_session(
                pdh_pdl_override={"RELIANCE": {"pdh": 1030.0, "pdl": 1000.0}},
                now_dt=_ts(9, 58),
                hydrate_history=False,
            )
            self.assertIs(ok, True)
            self.assertEqual(eng.phase, EnginePhase.STRUCTURE_OBSERVE)

```

**New:**

```python
            ok = eng.initialize_session(
                pdh_pdl_override={"RELIANCE": {"pdh": 1030.0, "pdl": 1000.0}},
                now_dt=_ts(9, 58),
                hydrate_history=False,
            )
            self.assertIs(ok, True)
            self.assertEqual(eng.phase, EnginePhase.HUNTING_SETUP)

```

---

### 3. `tests/test_internet_outage_recovery.py` — Lines 656 & 661 (`13:30` / `13:32` -> `15:10` / `15:12`)

**Old:**

```python
            handover_done = eq.check_session_handover(datetime.datetime(2026, 12, 6, 13, 30, 5, tzinfo=IST))
            self.assertFalse(handover_done)
            self.assertIsNotNone(eq.active_position)

            # Once internet returns at 13:32 (2m later), handover verifies exit & flattens cleanly
            rb.internet_up = True
            handover_done = eq.check_session_handover(datetime.datetime(2026, 12, 6, 13, 32, 0, tzinfo=IST))

```

**New:**

```python
            handover_done = eq.check_session_handover(datetime.datetime(2026, 12, 6, 15, 10, 5, tzinfo=IST))
            self.assertFalse(handover_done)
            self.assertIsNotNone(eq.active_position)

            # Once internet returns at 15:12 (2m later), handover verifies exit & flattens cleanly
            rb.internet_up = True
            handover_done = eq.check_session_handover(datetime.datetime(2026, 12, 6, 15, 12, 0, tzinfo=IST))

```

---

In teeno edits ke baad `python3 -m unittest discover -s tests -p "test_*.py" -q` run karke confirm kar dein ki **`Ran 102 tests ... OK`** aa gaya hai!

--
Yeh output bilkul exact picture de raha hai — 102 mein se sirf 4 unit tests fail hue hain, aur chaaro failures ka exact root cause `EQUITY_WINDOW_END` (`13:15` -> `14:45`) aur `EQUITY_WINDOW_START` (`10:15` -> `09:30`) ke alignment se juda hai.

Neeche dono deliverables (**Part 1: Uniform Session Window Remaining Fixes** aur **Part 2: Complete `tools/manual_copilot.py` Script**) exact file/line references ke saath ready hain.

---

## Part 1: Uniform Session Window (`09:30–14:45 IST` Entry | `15:10 IST` Flatten) — Remaining Exact Edits

### 1. `config.py` (Lines 50–54)

`EQUITY_WINDOW_START` aur `EQUITY_HARD_EXIT` ko bhi uniform `09:30` aur `15:10` par update kar dein:

```python
EQUITY_OBSERVE_START = os.getenv("EQUITY_OBSERVE_START", "09:15")   # OR observe start (IST)
EQUITY_WINDOW_START  = os.getenv("EQUITY_WINDOW_START", "09:30")    # OR lock & entry window start (IST)
EQUITY_WINDOW_END    = os.getenv("EQUITY_WINDOW_END", "14:45")      # Entry window & pending-limit cutoff (IST)
EQUITY_HARD_EXIT     = os.getenv("EQUITY_HARD_EXIT", "15:10")       # Hard flatten cutoff (IST)
EQUITY_EOD_EXIT      = os.getenv("EQUITY_EOD_EXIT", EQUITY_HARD_EXIT)  # MIS square-off time (IST)

```

### 2. `engines/equity_intraday/levels.py` & `engines/equity_intraday/engine.py`

`levels.py` mein `self.or_end` already `window_start` se drive hota hai (`c_t >= self.or_end`), sirf reason strings aur defaults mein `"10:15:00_IST"` hardcoded hai. Unhe `self.or_end.strftime("%H:%M:%S_IST")` ya `self.window_start` se dynamic bana dein:

* **`engines/equity_intraday/levels.py` (Line 250 & Line 345):**
* Line 250: `def lock_opening_range(self, reason: str = "OR_WINDOW_END_IST") -> bool:`
* Line 345: `self.lock_opening_range(reason=f"{self.or_end.strftime('%H:%M:%S')}_IST_BOUNDARY")`


* **`engines/equity_intraday/engine.py` (Lines 565–567 & Line 2133):**
* Lines 565–567 fallback defaults update karein:
```python
self.window_start = _parse_hhmm(getattr(config, "EQUITY_WINDOW_START", "09:30"), datetime.time(9, 30))
self.window_end = _parse_hhmm(getattr(config, "EQUITY_WINDOW_END", "14:45"), datetime.time(14, 45))
self.hard_exit_time = _parse_hhmm(getattr(config, "EQUITY_HARD_EXIT", "15:10"), datetime.time(15, 10))

```


* Line 2133:
```python
le.lock_opening_range(reason=f"{self.window_start.strftime('%H:%M:%S')}_IST_BOUNDARY")

```





### 3. `engines/liquidity_vwap/engine.py` & `live_runner.py` (Exit Reason Label Alignment)

`models.py` mein `hard_squareoff_time = time(15, 10)` hone ke baad `15:10 IST` par square-off already trigger ho raha hai (unittest log mein `[EOD] Reached 15:10 IST square-off. Exiting.` confirm hua hai). Sirf audit telemetry mein `exit_reason` string ko `"HARD_SQUAREOFF_1510"` (ya dynamic) kar dein taaki `1515` mismatch na dikhe:

* **`engines/liquidity_vwap/engine.py` (Line 1288):** `exit_reason="HARD_SQUAREOFF_1510"`
* **`engines/liquidity_vwap/live_runner.py` (Line 638):** `engine.force_squareoff_eod(now, exit_reason="HARD_SQUAREOFF_1510")`

### 4. Chaaro Failing Unit Tests Ko Update Karne Ka Reason & Fix

Yeh 4 tests purane `10:15` OR aur `13:15 / 13:30` handover timestamps ko hardcode karke test kar rahe the:

1. **`tests/test_equity_sweep_v2.py:652` (`test_1315_cancels_pending_limit_and_tighter_of_9ema_vs_swing_trailing`):** Test `13:15` par `stopped_1315 == True` check kar raha hai, jabki ab `window_end = 14:45` aur `hard_exit = 15:10` hai. Test timestamps ko `14:45` / `15:10` par update karein.
2. **`tests/test_equity_sweep_v2.py:807` (`test_initialize_session_returns_true_on_success_and_false_on_daily_guard`):** Test `09:30` ke baad ke mocked time par `STRUCTURE_OBSERVE` expect kar raha tha (kyunki pehle `10:15` tak observe chalta tha); ab `09:30` par `HUNTING_SETUP` expected behavior hai — assertion ko `EnginePhase.HUNTING_SETUP` (ya mocked clock ko `09:20 IST`) par update karein.
3. **`tests/test_equity_sweep_v2.py:548` (`test_limit_ttl_partial_fill_short_target_rs_inversion_and_handover`):** Test mein `09:30+` ke bars ab `ORL` lock ke baad run ho rahe hain isliye `ORL` `980.0` ki jagah lower value lock hua aur target `970.0` (`PDL`) select hua — OR bars ko `09:15–09:27` window mein shift karein.
4. **`tests/test_internet_outage_recovery.py:662` (`test_equity_intraday_2m_5m_15m_outage_blocks_entries_and_retains_unresolved_exit`):** Test `13:30` handover simulate kar raha hai — usse `15:10` (`hard_exit_time`) par update karein.

---

## Part 2: Standalone Read-Only `tools/manual_copilot.py` (`scan`, `check`, `watch`)

Yeh script 100% read-only hai (`BrokerAdapter` ke `get_quote` aur `fetch_intraday_history` use karti hai, koi order API ya engine JSON state file touch nahi karti, aur `is_rate_limited()` respect karti hai).

Aap isse seedha `tools/manual_copilot.py` mein save kar sakte hain:

```python
#!/usr/bin/env python3
"""
SwingPilot Manual Trade Co-Pilot (Strictly Read-Only CLI)
Modes:
  1. scan  : Pre-entry setup radar (VWAP, 9/21 EMA, Volume ratio, CE/PE direction)
  2. check : Instant mid-trade snapshot (P&L %, R-multiple, SL trail & target advice)
  3. watch : Continuous 3m-bar trailing SL & exit alert monitor
"""

import argparse
import datetime
import os
import sys
import time
from zoneinfo import ZoneInfo

# Ensure project root is importable
ROOT_DIR = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
if ROOT_DIR not in sys.path:
    sys.path.insert(0, ROOT_DIR)

from broker_adapter import BrokerAdapter

IST = ZoneInfo("Asia/Kolkata")

INDEX_EXCHANGE_MAP = {
    "NIFTY": "NSE_INDEX",
    "BANKNIFTY": "NSE_INDEX",
    "FINNIFTY": "NSE_INDEX",
    "MIDCPNIFTY": "NSE_INDEX",
    "SENSEX": "BSE_INDEX",
    "BANKEX": "BSE_INDEX",
}


def resolve_exchange(symbol: str, explicit_exchange: str | None = None) -> str:
    if explicit_exchange:
        return explicit_exchange.upper()
    sym = symbol.upper()
    if sym in INDEX_EXCHANGE_MAP:
        return INDEX_EXCHANGE_MAP[sym]
    if sym.endswith("CE") or sym.endswith("PE") or sym.endswith("FUT"):
        return "BFO" if sym.startswith(("SENSEX", "BANKEX")) else "NFO"
    return "NSE"


def compute_indicators(bars: list[dict]) -> dict | None:
    if not bars or len(bars) < 5:
        return None

    # Intraday session filter (today IST) for accurate VWAP
    today_str = datetime.datetime.now(IST).strftime("%Y-%m-%d")
    session_bars = [b for b in bars if str(b.get("timestamp", "")).startswith(today_str)]
    calc_bars = session_bars if len(session_bars) >= 3 else bars[-40:]

    closes = [float(b["close"]) for b in calc_bars]
    opens = [float(b["open"]) for b in calc_bars]
    highs = [float(b["high"]) for b in calc_bars]
    lows = [float(b["low"]) for b in calc_bars]
    vols = [float(b.get("volume", 0) or 0) for b in calc_bars]

    # EMA helper
    def ema_series(vals: list[float], period: int) -> list[float]:
        k = 2.0 / (period + 1)
        out = [vals[0]]
        for v in vals[1:]:
            out.append(v * k + out[-1] * (1.0 - k))
        return out

    ema9 = ema_series(closes, 9)[-1]
    ema21 = ema_series(closes, 21)[-1]

    # Session VWAP (falls back to typical price mean if index volume is 0)
    cum_pv = 0.0
    cum_v = 0.0
    tp_list = []
    for b in calc_bars:
        tp = (float(b["high"]) + float(b["low"]) + float(b["close"])) / 3.0
        v = float(b.get("volume", 0) or 0)
        tp_list.append(tp)
        cum_pv += tp * v
        cum_v += v
    vwap = (cum_pv / cum_v) if cum_v > 0 else (sum(tp_list) / len(tp_list))

    # Volume ratio vs SMA20
    if len(vols) >= 2 and sum(vols) > 0:
        lookback = vols[-21:-1] if len(vols) > 20 else vols[:-1]
        avg_vol = (sum(lookback) / len(lookback)) if lookback else 0.0
        vol_ratio = (vols[-1] / avg_vol) if avg_vol > 0 else 1.0
    else:
        vol_ratio = None  # Spot index without volume

    last_close = closes[-1]
    last_open = opens[-1]
    prev_low = lows[-2] if len(lows) >= 2 else lows[-1]
    prev_high = highs[-2] if len(highs) >= 2 else highs[-1]
    ext_pct = ((last_close - ema9) / ema9 * 100.0) if ema9 > 0 else 0.0

    return {
        "ts": calc_bars[-1].get("timestamp", ""),
        "open": last_open,
        "high": highs[-1],
        "low": lows[-1],
        "close": last_close,
        "prev_low": prev_low,
        "prev_high": prev_high,
        "vwap": round(vwap, 2),
        "ema9": round(ema9, 2),
        "ema21": round(ema21, 2),
        "ext_pct": round(ext_pct, 2),
        "vol_ratio": round(vol_ratio, 2) if vol_ratio is not None else None,
        "bullish_candle": last_close > last_open,
        "bearish_candle": last_close < last_open,
    }


def fetch_snapshot(adapter: BrokerAdapter, symbol: str, exchange: str, interval: str = "3m") -> tuple[float | None, dict | None]:
    if adapter.is_rate_limited():
        print("[429 GUARD] BrokerAdapter is in active 429 cooldown — waiting before polling.")
        return None, None

    q = adapter.get_quote(symbol, exchange, advance_sim=False, allow_rest=True, for_order_entry=False)
    ltp = float(q["ltp"]) if isinstance(q, dict) and q.get("ltp") else None

    bars = adapter.fetch_intraday_history(symbol, exchange=exchange, interval=interval)
    ind = compute_indicators(bars) if bars else None
    if ltp is None and ind:
        ltp = ind["close"]
    return ltp, ind


def run_scan(adapter: BrokerAdapter, symbols: list[str], interval: str) -> None:
    now_str = datetime.datetime.now(IST).strftime("%H:%M:%S IST")
    print(f"\n=== SWINGPILOT MANUAL SETUP RADAR [{now_str} | {interval}] ===")
    for raw_sym in symbols:
        sym = raw_sym.upper()
        exch = resolve_exchange(sym)
        ltp, ind = fetch_snapshot(adapter, sym, exch, interval=interval)
        if ltp is None or ind is None:
            print(f"[{sym} ({exch})] DATA_UNAVAILABLE (check symbol or wait for 429 cooldown)")
            continue

        vwap, e9, e21, ext = ind["vwap"], ind["ema9"], ind["ema21"], ind["ext_pct"]
        vol_txt = f"{ind['vol_ratio']:.2f}x" if ind["vol_ratio"] is not None else "N/A(Index)"
        vol_ok = (ind["vol_ratio"] is None) or (ind["vol_ratio"] >= 1.25)
        dist_vwap_pct = abs(ltp - vwap) / vwap * 100.0 if vwap > 0 else 99.0

        if ltp > vwap and e9 > e21 and ind["bullish_candle"] and vol_ok:
            if ext > 1.2 and exch.endswith("INDEX"):
                status = f"EXTENDED BULLISH (CE) — Wait pullback near 9EMA ({e9})"
            else:
                status = f"TRIGGERED: BUY CE | Spot SL < {min(vwap, e21):.2f}"
        elif ltp < vwap and e9 < e21 and ind["bearish_candle"] and vol_ok:
            if ext < -1.2 and exch.endswith("INDEX"):
                status = f"EXTENDED BEARISH (PE) — Wait bounce near 9EMA ({e9})"
            else:
                status = f"TRIGGERED: BUY PE | Spot SL > {max(vwap, e21):.2f}"
        elif dist_vwap_pct <= 0.15 or abs(e9 - e21) / e21 * 100.0 <= 0.08:
            bias = "CE (above/curling up)" if ltp >= e9 else "PE (below/curling down)"
            status = f"GET READY — Coiling near VWAP ({vwap}) / 9-21 EMA cross | Bias: {bias}"
        else:
            status = "NO SETUP / CHOPPY — Stand down"

        print(
            f"\n[{sym} ({exch})] LTP: {ltp:.2f} | VWAP: {vwap:.2f} | 9E: {e9:.2f} | 21E: {e21:.2f} | Vol: {vol_txt}"
            f"\n  -> {status}"
        )
        time.sleep(0.4)  # Gentle pacing to protect OpenAlgo REST limits


def evaluate_position(
    symbol: str,
    exchange: str,
    entry: float,
    qty: int,
    sl: float,
    ltp: float,
    ind: dict | None,
) -> tuple[str, float]:
    risk_per_unit = max(entry - sl, entry * 0.05)
    pnl_pts = ltp - entry
    pnl_pct = (pnl_pts / entry) * 100.0
    pnl_rs = pnl_pts * qty
    r_mult = pnl_pts / risk_per_unit

    suggested_sl = sl
    advice = []

    if ltp <= sl:
        advice.append(f"EXIT IMMEDIATELY — Hard SL ({sl:.2f}) breached!")
    elif r_mult >= 2.0:
        trail_ref = max(ind["ema9"], ind["prev_low"]) if ind else round(entry + 1.25 * risk_per_unit, 2)
        suggested_sl = max(sl, round(trail_ref, 2))
        advice.append(f"RUNNER (+{r_mult:.2f}R) — Trail SL up to {suggested_sl:.2f} (9EMA/Prev Low); book partial if desired.")
    elif r_mult >= 1.5:
        suggested_sl = max(sl, round(entry + 0.75 * risk_per_unit, 2))
        advice.append(f"PROFIT LOCK (+{r_mult:.2f}R) — Shift SL to {suggested_sl:.2f} (+0.75R locked). Target 2R @ {entry + 2*risk_per_unit:.2f}.")
    elif r_mult >= 1.0:
        suggested_sl = max(sl, round(entry * 1.005, 2))
        advice.append(f"BREAKEVEN LOCK (+{r_mult:.2f}R) — Shift SL to Cost+Charges ({suggested_sl:.2f}). Trade is now risk-free.")
    elif pnl_pct >= 10.0:
        if ind and ind["close"] > ind["vwap"] and ind["ema9"] >= ind["ema21"]:
            tight_sl = round(max(sl, min(ind["vwap"], ind["prev_low"]) * 0.99), 2)
            suggested_sl = tight_sl
            advice.append(
                f"HOLD (+{pnl_pct:.1f}% / +{r_mult:.2f}R) — Structure healthy above VWAP ({ind['vwap']}). "
                f"Keep SL {sl:.2f} (or aggressive trail {suggested_sl:.2f}; wait for +1R @ {entry + risk_per_unit:.2f} before cost-to-cost)."
            )
        else:
            suggested_sl = max(sl, round(entry * 0.96, 2))
            advice.append(
                f"CAUTION (+{pnl_pct:.1f}% gain fading below VWAP/EMA) — Tighten SL to {suggested_sl:.2f} or book scalp profit."
            )
    else:
        if ind and ind["close"] < ind["vwap"] and ind["close"] < ind["ema21"] and pnl_pct < 0:
            advice.append(f"WEAK STRUCTURE (< VWAP {ind['vwap']} & 21EMA {ind['ema21']}) — Consider early exit @ {ltp:.2f} before full SL ({sl:.2f}).")
        else:
            advice.append(f"HOLD — Active SL: {sl:.2f} | Breakeven Trigger (+1R): {entry + risk_per_unit:.2f} | Target (+2R): {entry + 2*risk_per_unit:.2f}")

    header = (
        f"\n[{symbol} ({exchange})] Entry: {entry:.2f} | LTP: {ltp:.2f} "
        f"({pnl_pct:+.2f}% | {pnl_rs:+.2f} INR | {r_mult:+.2f}R) | Active SL: {sl:.2f}"
    )
    if ind:
        header += f"\n  3m Bars -> VWAP: {ind['vwap']:.2f} | 9EMA: {ind['ema9']:.2f} | 21EMA: {ind['ema21']:.2f} | PrevLow: {ind['prev_low']:.2f}"
    print(header)
    for line in advice:
        print(f"  >> {line}")
    return advice[0], suggested_sl


def main() -> None:
    parser = argparse.ArgumentParser(description="SwingPilot Read-Only Manual Trade Co-Pilot")
    sub = parser.add_subparsers(dest="mode", required=True)

    p_scan = sub.add_parser("scan", help="Scan symbols for CE/PE setup triggers")
    p_scan.add_argument("--symbols", nargs="+", default=["NIFTY", "SENSEX", "ICICIBANK", "HDFCBANK", "BAJFINANCE", "TECHM"])
    p_scan.add_argument("--interval", default="3m")

    for mode_name in ("check", "watch"):
        p = sub.add_parser(mode_name, help=f"{mode_name.capitalize()} active long option/equity position")
        p.add_argument("--symbol", required=True, help="e.g. NIFTY15DEC2626300CE")
        p.add_argument("--exchange", default=None, help="NFO, BFO, NSE (auto-detected if omitted)")
        p.add_argument("--entry", type=float, required=True, help="Entry fill price")
        p.add_argument("--qty", type=int, default=65, help="Quantity (default: 65)")
        p.add_argument("--current-sl", type=float, default=None, help="Current SL price (default: -20%% from entry)")
        p.add_argument("--interval", default="3m")
        if mode_name == "watch":
            p.add_argument("--poll-sec", type=int, default=15, help="Polling interval in seconds (default: 15)")

    args = parser.parse_args()
    adapter = BrokerAdapter()

    if args.mode == "scan":
        run_scan(adapter, args.symbols, args.interval)
        return

    sym = args.symbol.upper()
    exch = resolve_exchange(sym, args.exchange)
    sl = args.current_sl if args.current_sl is not None else round(args.entry * 0.80, 2)

    if args.mode == "check":
        ltp, ind = fetch_snapshot(adapter, sym, exch, interval=args.interval)
        if ltp is None:
            print(f"[{sym}] Unable to fetch LTP right now.")
            return
        evaluate_position(sym, exch, args.entry, args.qty, sl, ltp, ind)
    elif args.mode == "watch":
        print(f"Watching {sym} ({exch}) | Entry: {args.entry:.2f} | Initial SL: {sl:.2f} | Ctrl+C to stop")
        while True:
            try:
                ltp, ind = fetch_snapshot(adapter, sym, exch, interval=args.interval)
                if ltp is not None:
                    _, suggested_sl = evaluate_position(sym, exch, args.entry, args.qty, sl, ltp, ind)
                    if suggested_sl > sl:
                        print(f"  [TRAIL ACTION] Update broker SL from {sl:.2f} -> {suggested_sl:.2f} (ratcheted in memory)")
                        sl = suggested_sl
                time.sleep(max(10, args.poll_sec))
            except KeyboardInterrupt:
                print("\nStopped watch mode.")
                break


if __name__ == "__main__":
    main()

```

---

### Quick Usage Examples (`tools/manual_copilot.py`)

1. **Midday Setup Check (`11:30–13:30 IST`):**
```bash
python3 tools/manual_copilot.py scan --symbols NIFTY SENSEX ICICIBANK HDFCBANK

```


2. **Running Trade Quick Check (e.g., +11% Gain Par):**
```bash
python3 tools/manual_copilot.py check --symbol NIFTY15DEC2626300CE --entry 70.00 --qty 65 --current-sl 56.00

```


3. **Hands-Free Live Trailing Watch:**
```bash
python3 tools/manual_copilot.py watch --symbol NIFTY15DEC2626300CE --entry 70.00 --qty 65 --current-sl 56.00

```



*(Governance Note: Agar aap Part 1 ke uniform session window changes ko abhi `dev` par rakhte hain, toh pehle chaaro unit tests update karke `python3 -m unittest discover -s tests -p "test_*.py" -q` se `102/102 PASS` confirm kar lein taaki kal subah ka session clean baseline par chale!)*
