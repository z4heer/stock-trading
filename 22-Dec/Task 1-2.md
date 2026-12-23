Sahi approach hai. Pehle `feat/swingpilot-ppa-p1` branch push kar lein, phir AG (Antigravity) se `swingpilot_ppa_v1_1_spec.md` ka full **Technical & Business Review Report** nikalwate hain (without coding). Report aane ke baad main use **Senior Solutions Architect** ke lens se review karunga aur final Go/No-Go + file-level changes lock karenge.

### Step 1: Commit & Push Baseline on `feat/swingpilot-ppa-p1`

```bash
git add config.py morning_launch.py
git commit -m "chore(ppa): temporarily disable legacy 3 engines via env flags for PPA P1 testing"
git push -u origin feat/swingpilot-ppa-p1

```

*(Agar `swingpilot_ppa_v1_1_spec.md` repo mein already rakhi hui hai, to use bhi saath mein `docs/` mein rakh kar commit kar sakte hain.)*

### Step 2: AG (Antigravity) Prompt — Tech & Business Review Only (No Coding)

Is prompt ko seedha AG ko de dein:

```text
Task: Perform a comprehensive Technical, Architectural, and Business Specification Review of `swingpilot_ppa_v1_1_spec.md` (and `SwingPilot – Premium Price Action (PPA).pdf`) on branch `feat/swingpilot-ppa-p1` BEFORE any implementation begins.

Strict Constraints:
1. READ-ONLY REVIEW: Do NOT write, create, edit, or delete any code, config, test, or state files in this step.
2. Do NOT touch `logs/btst_paper_state.json`, `feature/shadow-observer-p1`, or any of the 3 paused legacy engines (`options_momentum`, `equity_intraday`, `liquidity_vwap`).

Deliverables Required in Your Review Report:
1. Repository Audit:
   - Existing market-data providers (`broker_adapter.py`, OpenAlgo historical/live 5m candles, multiquotes, rate-limit pacing).
   - Candle aggregation, completion checks, and IST timestamp handling.
   - Quote freshness validation (`freshness.py` or equivalent) and spread checks.
   - Existing paper/shadow execution, telemetry JSONL, state persistence, and restart recovery patterns.
   - Contract master / expiry / lot-size handling (specifically including SENSEX 20->25 rollover from 2027-01-01).
2. Feasibility Assessment:
   - Can OpenAlgo + Fyers reliably serve direct 5-minute CE/PE option premium candles and live quotes for 1 active underlying per day (DTE >= 2)?
   - Any API limitations, missing fields (e.g., bid/ask, volume), or 429 rate-limit risks?
   - Stock-option data availability vs index options (NIFTY/SENSEX).
3. Strategy & Business Logic Validation:
   - Review every C1/C2/C3 Bow & Arrow rule, edge cases (doji, equal highs/lows, gap inside session, C3 closing exactly on C2/C1 boundary).
   - Session boundary behavior (09:30–10:30, 11:30–12:30, 13:30–14:30 IST), pending trigger expiry, and 15:15 EOD square-off.
   - Entry trigger, slippage/spread modeling, tick rounding, Model A (fixed 1:3) vs Model B (BE at 1:2), and conservative intra-candle SL/Target ordering.
   - Confirm no look-ahead bias and no duplicate C1/C2/C3 reprocessing.
4. Safety & Isolation Audit:
   - Confirm `live_orders_enabled` can be hard-locked `False` (`SHADOW` mode).
   - Confirm zero coupling to legacy engines and isolated `logs/ppa_*` outputs.
5. Proposed Architecture & File-Level Change Plan:
   - Minimal module layout under `engines/premium_price_action/` aligned with repo conventions.
   - Reuse vs new code mapping (what we reuse from `broker_adapter.py`, `freshness.py`, etc. vs what is net-new).
   - Identified ambiguities, risks, and open questions requiring business/architecture sign-off.
   - Test plan mapping `PPA-001` to `PPA-022` plus integration/regression checks.

Stop after presenting the structured review report. Do NOT start coding.

```

AG ka review report aate hi yahan paste kar dena—main usko architecture, OpenAlgo rate limits, edge cases aur safety ke hisaab se review karke final implementation approval dunga.
