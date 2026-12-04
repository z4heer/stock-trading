Here is the live mid-session diagnostic across all three engines at **11:41 AM IST**:

### 1. Live Status & Execution Audit

| Engine (`tmux` Window) | Live State (`11:41` IST) | Key Diagnostic & Observation |
| --- | --- | --- |
| **`options`** (`algo_sess0:0`) | **1/3 Trades | Net P&L: `₹-415.75**` (`Daily Cap: -₹1,200`) | • `NIFTY08DEC2626050CE` triggered a valid pullback entry around `₹62.55` (inside your `₹61.54–₹84.62` band) with a tight `~8.4%` initial SL (`₹57.30`), then drifted down and exited cleanly at `₹57.00` (`STOP_LOSS (INITIAL_SL)`), capping risk at `-₹415.75` (`₹784.25` daily headroom remaining).<br>

<br>• Continues scanning (`C:55.90 < ₹61.54` floor, so out-of-band entries are currently blocked). |
| **`equity`** (`algo_sess0:2`) | **0/3 Trades | Net P&L: `₹0.00**` (`HUNTING_SETUP`) | • **All 3 active symbols cleanly trending with zero false fades:** `HCLTECH` & `TECHM` remain above `PDH`/`ORH`/`EQH_0945` (`MSS_INVALIDATED` on `SHORT`), while `INFY` broke below `EQL_1030` & `EQL_1100` (`2_consec_closes_below`), invalidating `LONG` dip-buying into a breakdown.<br>

<br>• *Note:* One minor post-market polish item confirmed—`MSS_INVALIDATED` re-emits every `3m` bar while price stays beyond a level (`11:30`, `11:33`, `11:36`, `11:39`). Easy 3-line deduplication in `levels.py` after `15:15` IST. |
| **`liq_vwap`** (`algo_sess0:1`) | **0 Trades | Net P&L: `₹0.00**` (`SCANNING_LIQUIDITY`) | • Tracking `SENSEX` at `83,995.69` (`21` levels mapped), standing by cleanly for its `13:30–14:45` IST entry window. |

---

### 2. What to Watch Next (`11:41 AM – 1:30 PM IST`)

* **Keep `algo_sess0` untouched** through the remainder of your `11:30–13:30` IST monitoring window—`options` has `₹784.25` headroom left (`1/3` trades used), `equity` is hunting pullback sweeps through `13:15` IST, and `liq_vwap` activates at `13:30` IST.
* Run `tail -n 15 logs/equity_sweep_telemetry.jsonl` or `./status.sh` anytime you want another check before the `13:30` IST handover!
