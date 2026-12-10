The BA Specification (`SENSEX SMART PREMIUM COPILOT — V1.0`) directly formalizes the exact edge you spotted on your Zerodha Kite charts earlier today (`SENSEX 17th DEC 84500 PE` / `10th DEC 84500 PE` PDL sweep + VWAP reclaim), turning that manual chart-reading workflow into a deterministic, auditable decision-support tool.

*(Quick operational note before diving into the design: it is **14:51 IST** right now—remember to run your **15:10 IST** hard square-off check and **15:20+ / 15:40+ IST** Two-Stage EOD collection for today's Session 2 run on `dev` without mixing this new utility into the active validation branch).*

---

### 1. BA Specification Review & Key Edge Cases to Tighten Before Coding

The 30-FR architecture is well-structured, particularly the separation between **fixed morning adjacent OTM monitoring contracts** (`FR-003` / `FR-004`) and **independent execution strike confirmation** (`FR-015`–`FR-019`). Before writing P1–P5 code, four practical details in the spec need crisp engineering definitions:

1. **Lot Size & ₹300 One-Lot Risk Math (`FR-021` / `FR-022`):**
* SENSEX options currently trade at **20 qty/lot** (rolling over to **25 qty/lot** from Jan 1, 2027), so `Planned Risk <= ₹300` translates to a maximum stop distance of **`₹15.00/unit`** (`₹300 / 20`) today (and `₹12.00/unit` post-rollover).


* On SENSEX premiums around `₹250–₹700`, a `₹15` stop is very tight (`2%–6%`), which will reject most ATM/ITM strikes under `FR-022` unless you select lower-premium OTM strikes (`₹60–₹120` where `₹15` is `12.5%–25%`) or adjust the risk cap during P6 calibration. Keeping `planned_risk_inr: 300.0` and `lot_size` configurable in a JSON/YAML config solves this cleanly.




2. **Manual Input Friction (`FR-005` / `Section 6`):**
* Entering ~35 fields manually across Spot (`1m/3m/1h` OHLC + VWAP + EMA9/26 + Vol), Futures (`1m/3m` OHLC + VWAP + EMA9/26 + Vol), Monitoring CE, and Monitoring PE on every 3-minute bar would slow you down during live trading (`11:30–13:30 IST`).


* **Practical V1 UX:** Keep the full schema in the backend/journal, but build a **"Quick Snapshot Mode"** where only core fields (`LTP`, `3m Close/High/Low`, `VWAP`, `EMA 9`, `EMA 26`, `Prev Support`, `Recovery High/Low`, `Timestamp`) are mandatory per update, while `1m/1h OHLC` and Greeks (`IV, Delta, Gamma, Theta, Vega, OI`) auto-default to `UNAVAILABLE` unless filled.




3. **SENSEX Strike Step & Expiry Calendar (`FR-002` / `FR-003`):**
* SENSEX strikes are spaced at **100-point intervals** (`e.g., Spot 84,420 -> ATM 84,400 -> Adjacent OTM CE: 84,500 CE, Adjacent OTM PE: 84,300 PE`). We can validate adjacent strike math deterministically (`strike % 100 == 0` and `|strike - atm| == 100`) and pull holiday/expiry dates from a local `config/bse_holidays.json` plus BSE weekly expiry rules (`DTE >= 2`, strict rejection on `0 DTE` / `1 DTE`).




4. **Repository Isolation:**
* Since `dev` is currently frozen for your 5–6 session forward-validation run (`Session 2 of 5–6`), we should build this as a completely standalone package—either in a separate directory (`~/trading-projects/sensex-smart-copilot/`) or an isolated feature branch (`feat/sensex-smart-copilot`)—with **zero imports** from `broker_adapter.py` or `engines/` to honor Section 19 (`No broker credentials required`, `No automatic order placement`).





---

### 2. Recommended Technical Stack & Module Layout

To deliver a fast, zero-broker-dependency UI that supports forms, live dashboard cards, side-by-side CE/PE tables, and JSON/CSV journal exports without heavy framework overhead, **Python 3.12 + Streamlit (or FastAPI + single-page HTML/JS) + Pydantic v2 + SQLite/JSONL** fits best:

* **Why Streamlit (or FastAPI + HTMX/Alpine) over pure CLI for this spec:** Unlike `manual_copilot.py` (which auto-fetches quotes via OpenAlgo), this Copilot requires structured manual forms (`Step 1` to `Step 10`), side-by-side CE/PE comparison tables (`FR-025 C`), color-coded `PASS / PENDING / FAIL` explainability checklists (`FR-026`), and one-click CSV/JSON report exports (`FR-030`). A lightweight local web UI (`localhost:8501`) makes entering Kite chart numbers effortless while keeping all domain logic in pure, unit-tested Python modules.



```text
sensex-smart-copilot/
├── config/
│   ├── strategy_rules.json          # Configurable thresholds (DTE>=2, risk=300, RR=2.0, delta 0.25-0.60, freshness_sec)
│   └── bse_holidays.json            # Exchange holidays for exact DTE calculation (FR-002)
├── core/
│   ├── models.py                    # Pydantic schemas: SessionState, ContractSpec, MarketSnapshot, PatternState, DecisionReport
│   ├── session_manager.py           # FR-001, FR-002, FR-003, FR-004 (DTE calc, ATM+-100 adjacent check, watchlist lock)
│   ├── underlying_analyzer.py       # FR-006, FR-007, FR-008 (Spot vs Futures alignment, timestamp sync, intent lock)
│   ├── premium_pattern_analyzer.py  # FR-009, FR-010, FR-011, FR-012, FR-013 (8-step state machine, V-recovery, quality metrics)
│   ├── execution_validator.py       # FR-015..FR-024 (Delta band, outlay, ₹300 1-lot risk, 1:2 RR, late-entry guard)
│   └── decision_explainer.py        # FR-025, FR-026 (PASS/PENDING/FAIL audit trail + human-readable reason)
├── storage/
│   ├── trade_journal.py             # FR-028, FR-029 (Append-only JSONL + SQLite persistence for signals, rejections, trades)
│   └── forward_test_reporter.py     # FR-030 (Session summary, rejection distribution, MFE/MAE, CSV export)
├── ui/
│   └── app.py                       # Local web dashboard (Steps 1–10 workflow + Dashboard A–E)
└── tests/
    └── test_copilot_acceptance.py   # All 21.1 Input, 21.2 Strategy, and 21.3 Execution acceptance tests

```

---

### 3. Phased Implementation Plan (Aligned to Section 22)

| Phase | Deliverables | Acceptance Gate |
| --- | --- | --- |
| **P0 + P1** | `models.py`, `strategy_rules.json`, `bse_holidays.json`, `session_manager.py` | Rejects `DTE < 2`, validates `ATM ± 100` SENSEX strikes, locks CE/PE watchlist immutably.

 |
| **P2 + P3** | `underlying_analyzer.py`, `premium_pattern_analyzer.py`, `decision_explainer.py` | Enforces timestamp freshness (`WAIT_FOR_UPDATED_DATA`), classifies Spot/Futures alignment, steps through all 8 Pullback-Rejection stages + V-shaped recovery filter.

 |
| **P4** | `execution_validator.py` | Independent execution contract pattern check, `0.25–0.60` ` |
| **P5 + UI** | `trade_journal.py`, `forward_test_reporter.py`, `ui/app.py` | Full A–E dashboard, PASS/FAIL explainer, rejected-signal logging, and CSV/JSON forward-test report export.

 |
| **Test Suite** | `tests/test_copilot_acceptance.py` | 100% pass across all 26 test cases listed in Sections `21.1`, `21.2`, and `21.3`.

 |

---

### 4. Quick Decisions Before We Start P0/P1

1. **UI Preference:** Would you prefer **Streamlit** (clean browser dashboard on `localhost:8501` with forms, side-by-side tables, and one-click CSV download) or a **FastAPI + Tailwind/HTMX** local web app (matching your Business Hub AI / E-Commerce stack)?
2. **Project Location:** Should we create it as a standalone repo folder `~/trading-projects/sensex-smart-copilot/` so `~/trading-projects/option-trailing-algo` (`dev`) stays completely untouched during your 5–6 session forward validation?
3. **Quick vs. Full Input Mode:** Confirm if you want a toggle between **Quick Entry** (only essential 3m + VWAP/EMA9/26 + pattern fields) and **Full Entry** (all 1m/3m/1h OHLC + full Greeks) on the dashboard so live updates take under 20 seconds.
