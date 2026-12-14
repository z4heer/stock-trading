Analyzed copilot_v2_blueprint.md:L1-66
Ran list workspace root files
Analyzed chain_snapshot.py:L1-150
Analyzed manual_copilot.py:L1-150
Analyzed broker_adapter.py:L1-150
Analyzed chain_snapshot.py:L151-320
Analyzed chain_snapshot.py:L321-449
Analyzed manual_copilot.py:L151-325
Ran list BrokerAdapter methods
Ran locate OpenAlgo SQLite database · Exited with code 1
Ran list home directory in WSL
Ran find SQLite DB files in openalgo-setup
Analyzed config.py:L1-100
Ran list openalgo-setup and projects directories
Ran list openalgo-setup contents
Ran list trading-projects directory
Canceled find OpenAlgo SQLite DB files
Analyzed broker_adapter.py:L919-1060
Analyzed broker_adapter.py:L1154-1212
Ran list OpenAlgo db directory
Listed 1 task
Killed task Find OpenAlgo SQLite DB files
Ran inspect OpenAlgo SQLite tables read-only · Exited with code 1
Ran check available Python executables
Ran check Python and pytest versions · Exited with code 1
Ran list tables in openalgo.db read-only · Exited with code 1
Ran check available CLI tools on Windows · Exited with code 1
Ran list existing tests directory
Ran inspect OpenAlgo SQLite tables read-only · Exited with code 1
Ran list OpenAlgo SQLite tables read-only · Exited with code 1
Created inspect_db.py
Ran inspect OpenAlgo SQLite symbol master schema · Exited with code 1
Edited inspect_db.py
Ran inspect symtoken schema and sample rows
Edited inspect_db.py
Ran inspect symtoken CE/PE rows for NIFTY/SENSEX/stocks
Ran check installed Python packages in venv · Exited with code 1
Ran check installed Python packages in venv
Ran check if pytest is available in WSL · Exited with code 1
Created ag_code_readiness_audit.md
Created copilot_v2_tech_spec.md
Created __init__.py
Created requirements.txt
Created config.py
Created cache.py
Created schemas.py
Created __init__.py
Created symbol_master.py
Created regime.py
Created risk_math.py
Created screener.py
Created setup_gate.py
Created __init__.py
Created screener.py
Created setup.py
Created main.py
Created test_copilot_v2_offline.py
Ran run offline V2.4 cockpit unit tests · Exited with code 1
Edited test_copilot_v2_offline.py
Ran re-run offline V2.4 cockpit unit tests
Ran verify git status of modified/new files

Completed the V2.4 Pre-Trade Decision Cockpit preliminary audit, technical spec, backend scaffolding, and offline unit tests with **zero live OpenAlgo/Fyers API calls** and **zero modifications** to running engines or `logs/*`.

### 1. Code Readiness & Gap Analysis + OpenAlgo SQLite Inspection
- **Audit Report:** [ag_code_readiness_audit.md](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/ag_code_readiness_audit.md)
- **Inspected:** [chain_snapshot.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tools/chain_snapshot.py), [manual_copilot.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tools/manual_copilot.py), [broker_adapter.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py), and OpenAlgo's local SQLite DB (`openalgo/db/openalgo.db?mode=ro`).
- **Key `symtoken` Findings:**
  - `instrumenttype` for options is `'CE'` / `'PE'` (not `'OPTIDX'`/`'OPTSTK'`).
  - Stock options appear in both `NFO` and `BFO`, so stock queries must filter `exchange = 'NFO'`, `NIFTY` `exchange = 'NFO'`, and `SENSEX` `exchange = 'BFO'`.
  - `lotsize` varies by expiry (`SENSEX`: `20` -> `25` from `07-JAN-27`; `INFY`: `400` -> `500` from `25-JAN-27`), requiring per-expiry resolution.

### 2. Detailed Technical Spec & API Contract
- **Spec Document:** [copilot_v2_tech_spec.md](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/copilot_v2_tech_spec.md)
- Defines the `web_app/backend/` layout, Pydantic v2 schemas, `3s–15s` tiered `SingleFlightTTLCache`, REST endpoints (`/api/health`, `/api/screener/regime`, `/api/screener/batch`, `/api/setup/evaluate`, `/api/setup/late-entry`, `/api/setup/shadow-replay`), and Angular 19 Standalone + Signals state architecture (`web_app/frontend/`).

### 3. Backend Scaffolding & Offline Unit Tests
- **Backend (`web_app/backend/`):**
  - Core & Cache: [config.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/config.py), [cache.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/cache.py), [schemas.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/schemas.py), [main.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/main.py), [requirements.txt](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/requirements.txt)
  - Services: [symbol_master.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/services/symbol_master.py), [regime.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/services/regime.py), [screener.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/services/screener.py), [setup_gate.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/services/setup_gate.py), [risk_math.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/services/risk_math.py)
  - Routers: [screener.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/routers/screener.py), [setup.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/web_app/backend/routers/setup.py)
- **Offline Tests:** [test_copilot_v2_offline.py](file:///wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_copilot_v2_offline.py)
  - Executed via `venv/bin/python -m unittest -v tests/test_copilot_v2_offline.py`: **8/8 tests passed (`0.087s`)** covering `DTE == 0` hard block, `India VIX <= 16` routing, `<=6K -> <=8K -> <=10K` progressive waterfall, stock OTM/volume/spread guardrails, `?mode=ro` SQLite lookup, single-flight TTL cache coalescing, Stage 2/3 setup gate + deterministic `3m` shadow replay, and late-entry SL/reward-room math.
  - Note: `fastapi`, `uvicorn`, `pydantic`, and `pytest` are not yet installed in `venv` (left untouched during live market hours; listed in `web_app/backend/requirements.txt`).
