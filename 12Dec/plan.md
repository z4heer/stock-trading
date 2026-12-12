Good morning! Yeh bahut solid aur practical idea hai—aapke existing read-only Python utilities (`tools/manual_copilot.py` aur `tools/chain_snapshot.py`) ko ek clean **FastAPI + Angular 19** personal trading cockpit (`Index Smart Premium Copilot` / Option Buying Pre-Trade & Trade-Riding App) mein wrap karne se aapka pre-entry workflow systematic, visual aur error-free ban jayega.

Kyunki aaj Saturday (`2026-12-12`) hai aur aap kal/Monday (`Antigravity` setup ke baad) implementation start karenge, hum aaj **Analysis, Architecture Design, Functional Specs, Technical Specs, aur Phased Implementation Plan** lock karte hain.

---

## 1. System Analysis & Core Design Philosophy

### A. Why Python (FastAPI) + Angular Fits Perfectly

* **Zero Duplicate Logic:** `tools/manual_copilot.py` (3m/1m indicators: VWAP, 9/21 EMA, Volume Ratio, R-multiple math) aur `tools/chain_snapshot.py` (11-row option chain, 1-lot capital/LTP strike finder, Day Low strike finder) pehle se tested hain. FastAPI inhe directly core service functions ke roop mein import karega—CLI aur Web UI dono ek hi single source of truth use karenge.
* **Strict Safety Guardrail (Read-Only Decision Cockpit):** App **order execution nahi karega** (manual execution Sahi / Zerodha / Fyers terminal par rahegi). Is se accidental double-order, API order-rejection risk, ya Fyers rate-limit collision completely avoid hoga.
* **Rate-Limit-Safe Polling Architecture:** Fyers `/data/quotes` par ~40 contracts/min ki burst limit ko dhyaan mein rakhte hue FastAPI backend mein ek lightweight **in-memory TTL cache (3–5 sec)** aur single-flight lock rahega, taaki Angular UI ke multiple panels (Strike Finder + CE/PE Comparator + Active Trade Rider) ek saath refresh hone par bhi OpenAlgo par duplicate REST calls na bhejein.

---

## 2. Functional Specifications (User Workflows & Screens)

App ko 4 logical workspace panels mein divide karenge—jo aapke actual pre-trade se post-exit tak ke flow ko mirror karte hain:

### Module 1: Strike Discovery & Affordability Workbench (Powered by `chain_snapshot`)

* **Inputs:**
* Index selector (`NIFTY`, `SENSEX`, `BANKNIFTY`), Expiry (`MIN_DTE >= 2` auto ya dropdown), Spot (`Auto Live` ya comma-separated reference levels jaise `PDL, VWAP, PDH`).
* Filter mode:
1. **11-Row Chain View (`ATM ± 5`):** Strike, CE LTP, CE Day Low, PE LTP, PE Day Low, aur 1-Lot Cost (`LTP × Lot Size`).
2. **Budget / LTP Finder:** Target 1-Lot Capital (e.g., `₹6,000`) ya Target LTP (e.g., `₹250`) → nearest **1 CE + 1 PE pair** highlight.
3. **Day Low Finder:** Target Day Low (e.g., `₹65`) → nearest **1 CE + 1 PE pair** highlight.




* **User Action:** User kisi bhi row ya CE/PE card par **"Send to Comparator"** click karega.

### Module 2: Comparative CE vs. PE Direction & Setup Radar (Powered by `manual_copilot`)

* **Side-by-Side Dual Card Layout (Left: Selected CE | Right: Selected PE):**
* **Live Telemetry:** Current LTP, Session VWAP, 9 EMA, 21 EMA, Extension % (`Ext%`), Volume Ratio (`Vol vs SMA20`), aur Closed-Bar Confirmation badge.
* **Pullback-Rejection Continuation Checklist (Auto-Evaluated):**
* Price > Session VWAP (`PASS / FAIL`)
* Bullish EMA Stack (`Close > 9 EMA > 21 EMA`) (`PASS / FAIL`)
* Extension Guard (`Not overextended` vs `Chasing`) (`PASS / FAIL`)
* Closed-Bar Volume Expansion (`>= threshold`) (`PASS / FAIL`)


* **Direction Verdict Banner:** Clear visual signal — e.g., `CE QUALIFIED (Pullback Rejection)` vs `PE REJECTED (Below VWAP)` ya `NO TRADE / CHOP`.


* **User Action:** Qualified side par **"Prepare Trade Plan"** click karega.

### Module 3: Pre-Trade Risk & R-Ladder Calculator (Error-Free Entry Card)

* **Inputs:** Entry Price (auto-filled from LTP, editable), Stop Loss mode (`Swing Low` / `EMA21` / `Fixed %` with index max SL cap guard), Quantity (`1 Lot` default, scalable).
* **Auto-Computed Output Card (One-Click Copyable):**
* **Exact Risk:** SL Price, SL Points, SL `%`, aur Max Loss in `₹` (for 1 lot).
* **Complete R-Ladder Table (`1R` to `5R`):**
* `+1R` Price & Profit (`₹`)
* `+2R` Price & Profit (`₹`) — **Action Rule:** *"Move SL to +1R (Risk-Free Lock)"*
* `+3R`, `+4R`, `+5R` Price & Profit (`₹`)


* **Pre-Entry Gate Checklist:** Confirmation ticks (e.g., *Time Window Valid*, *SL Within Max % Cap*, *Closed Bar Confirmed*) before user clicks **"Start Trade Ride"** (once manual order is filled on broker).



### Module 4: Live Trade-Riding & Trailing SL Monitor (Active Position Tracker)

* **Live Position Telemetry (3m / 1m Toggle):**
* Current LTP, Live P&L (`₹` & `pts`), Current `R-Multiple` (`e.g., +2.35R`), Peak MFE (`Max R reached`).


* **Dynamic Trailing Rules Engine:**
* Auto-alerts when price crosses **`+2R`** (`"LOCK +1R SL NOW at ₹XXX"`).
* Dynamic trailing SL suggestions based on **9 EMA / 21 EMA close** on 3m chart.
* Visual warning if a 3m candle closes below trailing EMA or SL level.


* **Post-Trade Journal Export:** Trade close hone par ek click mein **TSV / JSON summary** copy ya `logs/manual_trades_journal.csv` mein save (Entry, Exit, SL, MFE R, Captured R, Setup Tag) — Google Sheets mein seedha paste karne ke liye.

---

## 3. Technical Specifications (Architecture, APIs & Stack)

### A. Tech Stack & Repo Structure

Existing `option-trailing-algo` repo ke andar hi clean modular structure rakhenge taaki shared code aur WSL venv reuse ho sake:

```text
option-trailing-algo/
├── broker_adapter.py              # Existing (untouched)
├── tools/
│   ├── manual_copilot.py          # Existing CLI (refactored cleanly to expose pure functions)
│   └── chain_snapshot.py          # Existing CLI (refactored cleanly to expose pure functions)
├── web_app/
│   ├── backend/                   # FastAPI (Python 3.12, existing venv)
│   │   ├── main.py                # FastAPI app, CORS, lifecycle, OpenAlgo health check
│   │   ├── schemas.py             # Pydantic request/response models
│   │   ├── cache.py               # Thread-safe TTL cache + rate-limit guard
│   │   └── routers/
│   │       ├── chain.py           # /api/chain/* endpoints
│   │       ├── copilot.py         # /api/copilot/* endpoints
│   │       └── journal.py         # /api/journal/* manual trade log endpoints
│   └── frontend/                  # Angular 19 (Standalone components, Signals, Tailwind/SCSS)
│       └── src/app/
│           ├── core/              # API service, polling state (Signals), models
│           └── features/
│               ├── strike-finder/ # Module 1
│               ├── comparator/    # Module 2
│               ├── risk-calc/     # Module 3
│               └── trade-rider/   # Module 4

```

### B. REST API Contract (FastAPI Backend)

| Method | Endpoint | Purpose | Backend Source |
| --- | --- | --- | --- |
| `GET` | `/api/health` | OpenAlgo connection status (`UP/DOWN`), rate-limit cooldown state, active config | `BrokerAdapter` |
| `GET` | `/api/chain/snapshot` | 11-row chain (`index`, `expiry`, `spots`) with LTP, Day Low, 1-lot cost | `chain_snapshot` |
| `GET` | `/api/chain/find-pair` | Nearest 1 CE + 1 PE pair by `target_capital`, `target_ltp`, or `target_daylow` | `chain_snapshot` |
| `POST` | `/api/copilot/compare` | Side-by-side 3m/1m indicator & setup evaluation for CE vs. PE contracts | `manual_copilot` |
| `POST` | `/api/copilot/risk-plan` | Computes SL %, risk `₹`, `1R–5R` ladder, and pre-trade checklist status | Pure math service |
| `POST` | `/api/copilot/ride-tick` | Live position P&L, current R, MFE R, `+2R -> +1R` lock & EMA trail alert | `manual_copilot` |
| `POST` | `/api/journal/log` | Appends completed manual trade to `logs/manual_trades_journal.csv` & returns TSV | CSV writer |

### C. Key Engineering Guardrails

1. **Pure Function Extraction Without Breaking CLIs:** `tools/chain_snapshot.py` aur `tools/manual_copilot.py` ke CLI entrypoints (`argparse` + `main()`) 100% intact rahenge; sirf data-fetching aur calculation functions importable banenge.
2. **Backend Single-Flight & TTL Cache:** `cache.py` mein `3s` TTL cache aur per-key lock hoga, aur `BrokerAdapter.is_rate_limited()` check har endpoint par active rahega (HTTP 429 cooldown ke dauran cached data + cooldown countdown badge UI ko bhejega).
3. **Zero Interference with `algo_sess0`:** Web backend port `8000` (FastAPI) aur `4200` (Angular dev / static build) par chalega, aur `logs/*.json` engine state files ko kabhi write nahi karega.

---

## 4. Phased Implementation Plan (Starting Tomorrow / Monday)

* **Phase 1 — Backend Core & API Layer (~2–3 Hours):**
1. `tools/chain_snapshot.py` aur `tools/manual_copilot.py` se core functions cleanly importable verify karna + unit tests likhna.
2. `web_app/backend/` mein FastAPI endpoints (`/api/health`, `/api/chain/*`, `/api/copilot/*`, `/api/journal/*`) aur TTL cache implement karna.
3. OpenAPI (`/docs`) se saare endpoints test karna.


* **Phase 2 — Angular 19 Cockpit UI (~3–4 Hours):**
1. Angular 19 workspace initialize karna (`standalone`, Angular `Signals` for reactive state, clean dark/light trading grid layout).
2. **Strike Finder + CE/PE Comparator** screens build karke FastAPI se connect karna.
3. **Pre-Trade Risk & R-Ladder Card** + **Live Trade Rider** (with audio/visual `+2R` lock alert aur TSV journal export) complete karna.


* **Phase 3 — Live Market Dry-Run & Hardening (Next Market Session):**
1. Market hours (`09:30–14:45 IST`) mein OpenAlgo ke saath live test (confirming zero HTTP 429 impact on `algo_sess0`).
2. One-command launcher script (`./start_copilot_ui.sh`) add karna.



---

### Aaj Ke Next Steps

Agar aapko yeh architecture aur functional/technical specs sahi lag rahi hain, toh kya main abhi iska ek complete **Markdown Spec Document (`docs/copilot_app_specs.md`)** (ya Google Doc) generate kar doon jise aap kal/Monday seedha **Antigravity** ko as a blueprint feed karke Phase 1 + Phase 2 build karwa sakein?
