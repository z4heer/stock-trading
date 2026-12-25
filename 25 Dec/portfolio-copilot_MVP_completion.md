Yes—all MVP development (Phases 1–6) is 100% complete on the dev branch with 51/51 tests passing, live SQLite WAL database seeded (17 instruments), cron + backup scripts scheduled for 3:45 PM / 3:50 PM IST, and zero coupling to your live option-trailing-algo / OpenAlgo setup.

Here are the 2 requested Markdown runbooks plus 1 bonus Month-1 Go/No-Go Review Sheet so you have everything in docs/ for friction-free daily and weekend operation. Create them inside ~/trading-projects/portfolio-copilot/docs/:

```bash
cd ~/trading-projects/portfolio-copilot
```

## 1. `docs/DEVELOPER_CHEAT_SHEET.md`

Save this for quick startup, testing, DB checks, cron maintenance, and safe Git operations:

# portfolio-copilot — Developer Cheat Sheet

**Repo:** `~/trading-projects/portfolio-copilot` (Branch: `dev`)  
**Backend Port:** `8010` (`http://127.0.0.1:8010`)  
**Database:** `data/portfolio_copilot.db` (SQLite, WAL mode, `foreign_keys=ON`)  
**Isolation:** Zero dependencies on `option-trailing-algo`, OpenAlgo, or Fyers.

---

## 1. Daily / Ad-Hoc Server Startup
```bash
cd ~/trading-projects/portfolio-copilot
PYTHONPATH=. ./backend/.venv/bin/uvicorn backend.app.main:app --host 127.0.0.1 --port 8010
```

Dashboard UI: http://127.0.0.1:8010/

Health Check: http://127.0.0.1:8010/health

API Docs (Swagger): http://127.0.0.1:8010/docs

Stop Server: Ctrl + C

## 2. Running Tests (Always Before Merging/Deploying)

```bash
cd ~/trading-projects/portfolio-copilot
PYTHONPATH=. ./backend/.venv/bin/pytest -v backend/tests
```

Expected baseline: 51 passed (covers config, isolation, WAL/backup, 17-instrument seed, stateless 3rd-party CSV audit, and all 14 acceptance scenarios).

## 3. Manual EOD Sync & Backup Commands

```bash
# Run EOD sync manually (idempotent; guarded by fcntl.flock + SyncRun)
/home/zahsay/trading-projects/portfolio-copilot/scripts/run_eod_sync.sh

# Inspect latest sync log
tail -n 30 ~/trading-projects/portfolio-copilot/logs/eod_sync.log

# Create an atomic SQLite backup
/home/zahsay/trading-projects/portfolio-copilot/scripts/backup_db.sh
ls -lh ~/trading-projects/portfolio-copilot/data/backups/
```

## 4. Database Inspection & Re-Seed One-Liners

```bash
# Check row counts
PYTHONPATH=. ./backend/.venv/bin/python -c "
from backend.app.db.session import init_db, get_session_factory
from backend.app.db.models import Instrument, MarketOHLCV, INavSnapshot, SyncRun, Position, DecisionLock
engine = init_db()
with get_session_factory(engine)() as db:
    print('Instruments:', db.query(Instrument).count())
    print('OHLCV:', db.query(MarketOHLCV).count())
    print('iNAV:', db.query(INavSnapshot).count())
    print('SyncRuns:', db.query(SyncRun).count())
    print('Open Positions:', db.query(Position).filter(Position.status == 'OPEN').count())
    print('Active Locks:', db.query(DecisionLock).filter(DecisionLock.status == 'ACTIVE').count())
"

# Check which instruments are missing OHLCV
PYTHONPATH=. ./backend/.venv/bin/python -c "
from backend.app.db.session import init_db, get_session_factory
from backend.app.db.models import Instrument, MarketOHLCV
engine = init_db()
with get_session_factory(engine)() as db:
    all_syms = {i.symbol for i in db.query(Instrument).all()}
    saved_syms = {i.symbol for m, i in db.query(MarketOHLCV, Instrument).join(Instrument).all()}
    print('Missing/Invalid:', sorted(all_syms - saved_syms))
"

# Idempotent re-seed (safe to run anytime)
PYTHONPATH=. ./backend/.venv/bin/python -c "
from backend.app.db.session import init_db, get_session_factory
from backend.app.db.seed_instruments import seed_instruments
engine = init_db()
with get_session_factory(engine)() as db:
    seed_instruments(db)
print('Seed complete.')
"
```

## 5. Cron Schedule Verification

```bashcrontab -l
# Expected:
# 45 15 * * 1-5 /home/zahsay/trading-projects/portfolio-copilot/scripts/run_eod_sync.sh
# 50 15 * * 1-5 /home/zahsay/trading-projects/portfolio-copilot/scripts/backup_db.sh

# Confirm WSL system clock is IST
date
```

## 6. Key Files & Pending P2 Enhancements

| Area | File Path |
|---|---|| Config / Month-1 Defaults | `backend/app/config.py` || DB Session / Backup / Restore | `backend/app/db/session.py` || ORM Models | `backend/app/db/models.py` || 17-Instrument Seed | `backend/app/db/seed_instruments.py` || EOD Sync & Lockfile | `backend/app/jobs/eod_sync.py` || Data Quality / iNAV Freshness | `backend/app/modules/data_quality.py, etf_intel.py` || Macro / Regime / Risk / Alloc | `backend/app/modules/macro.py, regime.py, risk.py, allocation.py` || Smart Accumulation & Locks | `backend/app/modules/stock_intel.py, decision_intel.py` || Execution & Reconciliation | `backend/app/modules/execution_journal.py, discipline.py` || Stateless 3rd-Party Audit | `backend/app/modules/portfolio_audit.py, backend/app/api/audit.py` || 5-Tab UI | `frontend/index.html` |Deferred P2 items (optional after Week 1–2 of live EOD data):Wire GET /api/v1/dashboard/home (backend/app/api/dashboard.py) to compute live ^NSEI regime from regime.py instead of the default "NEUTRAL" placeholder.

Verify NSEPrimaryINavProvider / AMCSecondaryINavProvider live quotes after a regular NSE trading day.
---

## 2. `docs/TRADER_OPERATIONS_CHEAT_SHEET.md`
Your step-by-step, low-screen-time (**≤ 45 min/day**) routine across all 5 tabs:

# portfolio-copilot — Trader Operations Cheat Sheet

**Mode:** Manual Execution Only (Zero Auto-Orders)  
**Month-1 Capital:** ₹15,000 (50% of ₹30,000 starter pool)  
**Daily Time Cap:** ≤ 45 minutes/day  
**Core Rule:** *"Less monitoring. Less confusion. Fewer impulsive decisions. Capital protection first."*

---

## 1. Daily Operating Rhythm (Mon–Fri)

### Morning Review (`9:30–10:30 AM IST` | Max 15 min)
1. Start the dashboard (`http://127.0.0.1:8010/`) and open **Tab 1: Home**.
2. Check **Portfolio Risk**:
   - Green (`Within Limits`) → No urgent drawdown action.
   - Red (`DEFENSIVE`) → Drawdown ≥ `8.0%` from HWM; pause all fresh stock buys.
3. Open **Tab 2: Portfolio** to check existing holdings:
   - Verify your broker GTT / hard stop-loss orders are active for every open stock.
   - If any holding hit its `hard_sl` or `trailing_sl`, **exit manually in your broker app immediately** (protective exits never wait for regime hysteresis).
4. Close the dashboard.

### No-Touch Mode (`10:30 AM–3:00 PM IST` | 0 min)
- Do **not** watch portfolio P&L or intraday candles during this window.

### Afternoon Entry Review (`3:00–3:30 PM IST` | Max 20–25 min)
1. Open **Tab 1: Home** → read **Today's Decision**:
   - If it says **`No action required today.`** → Close the app. No-trade days are valid and expected.
2. If active setups exist, open **Tab 3: Locks** and verify:
   - Price is **inside** the locked Entry Range (`entry_low – entry_high`).
   - Lock has **not expired** (valid for 2 trading sessions).
   - For ETFs (`SENSEXIETF`, `GOLDIETF`, `MAFANG`, `HNGSNGBEES`), confirm `iNAV` premium is **≤ `2.0%`** and data is fresh.
3. Place **manual LIMIT order** in your broker app (Zerodha Kite / Sahi / Fyers) for no more than `max_qty`.
4. Immediately set the locked **hard stop-loss GTT** once filled.
5. Close the dashboard.

### Automated Post-Market Sync (`3:45 PM IST` | 0 min manual)
- `run_eod_sync.sh` fetches finalized EOD candles & iNAV snapshots automatically.
- `backup_db.sh` creates a clean SQLite backup at `3:50 PM IST`.

---

## 2. Feature-by-Feature Quick Steps

| Feature / Tab | When to Use | What to Do |
| :--- | :--- | :--- |
| **Tab 1: Home** | Morning & Afternoon | Read 5 answers: Portfolio Value, Cash, Regime, Risk Status, Today's Decision / What to Avoid. |
| **Tab 2: Portfolio** | Morning Review | Check open personal holdings, qty, avg price, and verify GTT SLs in broker. |
| **Tab 3: Locks** | Afternoon (`3:00–3:30 PM`) | Review active Decision Locks (`Entry`, `Max Qty`, `SL`). Never chase above range or after expiry. |
| **Tab 4: Audit (3rd-Party)** | Anytime (ad-hoc) | Upload **anyone's** holdings CSV (`symbol,qty,avg_price` + optional `market_price,sector,sl,broker`). Generates a read-only JSON/Markdown Audit Report in memory with **zero effect** on your ₹15,000 DB. |
| **Tab 5: Settings** | Weekend Review | Confirm locked Month-1 guardrails (`₹15,000` capital, `1.25%` risk, `max 2 stocks`, `₹2,500` stock min / `₹1,000` ETF min, `2.0%` iNAV cap). |

---

## 3. Non-Negotiable Anti-Impulse Rules
- **Never average down** on a losing position (`market_price < avg_price`).
- **Never chase** a price above the locked Entry Range or after the 2-session expiry.
- **Never split** stock orders below `₹2,500` (fixed sell-side DP charges eat into returns).
- **Never force** cash deployment just to match target allocation percentages.
- **Never bypass** a `STALE` / `MISSING` iNAV block on `MAFANG.NS` or `HNGSNGBEES.NS`.
## 3. Bonus Recommended Doc: `docs/MONTH_1_REVIEW_CHECKLIST.md`

Because you are doing a 1-month ₹15,000 live forward test (50% capital) before deciding to scale to ₹30,000, having a 1-page scorecard ready for your 60-minute end-of-month review keeps the scaling decision objective:

# portfolio-copilot — Month-1 Forward-Test Review Checklist (₹15,000)

**Test Window:** ~4 weeks (50% of ₹30,000 starter pool)  
**Target Scale-Up:** ₹15,000 → ₹30,000 (Month 2) → ₹50,000 (future)

## 4 Objective Go/No-Go Gates

| # | Gate | Target | Result (Pass / Fail) | Notes |
| :---: | :--- | :--- | :---: | :--- |
| 1 | **Operational Discipline** | Stayed within `≤ 45 min/day`; respected `10:30 AM–3:00 PM` No-Touch Mode | ☐ Pass / ☐ Fail | |
| 2 | **Rule Compliance** | `≥ 80%–90%` of trades followed Decision Lock (no chasing, no averaging down, no skipped SLs) | ☐ Pass / ☐ Fail | |
| 3 | **System & Data Integrity** | Clean post-3:45 PM `eod_sync.log`, zero duplicate signals, zero impact on `option-trailing-algo` | ☐ Pass / ☐ Fail | |
| 4 | **Friction & Risk Control** | Real brokerage/DP/STT charges matched estimates; drawdown stayed within `8.0%` HWM limit | ☐ Pass / ☐ Fail | |

## Scaling Decision
- **All 4 Gates Passed:** Update `TOTAL_CAPITAL=30000` in `.env`, verify `test_config.py`, and begin Month 2.
- **Any Gate Failed:** Keep `TOTAL_CAPITAL=15000`, fix the single root cause, and run 1 additional forward-test month before adding capital.

## Save & Commit All 3 Docs

Once you create those 3 files in docs/:

```bashgit add docs/DEVELOPER_CHEAT_SHEET.md docs/TRADER_OPERATIONS_CHEAT_SHEET.md docs/MONTH_1_REVIEW_CHECKLIST.md
git commit -m "docs: add developer, trader operations, and month-1 review cheat sheets"
git push origin dev
```

You're completely set for Monday—clean code, passing tests, automated sync/backup, and concise runbooks. Let me know whenever you want to review Monday's first live eod_sync.log.
