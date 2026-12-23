This looks super clean and ready for your first shadow forward-test session:

* **Tests & Builds Green:** `158 passed` (all 151 existing + 7 new PPA test suites), `runner.py --dry-run` verified (`mode=SHADOW`, `live_orders_enabled=False`, `capital_band=₹6000-₹10000`), and Angular `ng build` succeeded cleanly.
* **Isolation Intact:** `logs/btst_paper_state.json`, legacy engine code, and `feature/shadow-observer-p1` remain untouched.

### 1. Commit Cleanly on `feat/swingpilot-ppa-p1`

Note that `git status` shows 5 unrelated modified files (`collect_eod.sh`, `scripts/eod_collect.py`, `start_copilot_ui.sh`, `status.sh`, `tools/manual_copilot.py`). Check those first so you don't accidentally mix unrelated edits into your PPA commit:

```bash
git diff --stat collect_eod.sh scripts/eod_collect.py start_copilot_ui.sh status.sh tools/manual_copilot.py

```

Then stage and commit **only the PPA deliverables**:

```bash
git add docs/swingpilot_ppa_v1_1_spec.md \
        engines/premium_price_action/ \
        web_app/backend/routers/ppa.py \
        web_app/backend/main.py \
        web_app/frontend/src/app/ppa-selector.component.ts \
        web_app/frontend/src/app/app.component.ts \
        web_app/frontend/src/app/app.component.html \
        tests/test_ppa_engine.py

git commit -m "feat(ppa): implement P1 SHADOW engine, ₹6K-₹10K daily selector API & UI"
git push origin feat/swingpilot-ppa-p1

```

### 2. Tomorrow Morning Launch Flow (Shadow Test Day 1)

1. Start OpenAlgo + Copilot UI (`:8000` & `:4200`) as usual.
2. Open the new **PPA Daily Selector** widget on `:4200`:
* Click `NIFTY`, `SENSEX`, or enter a liquid `Stock`.
* Review candidate strikes inside the `₹6,000–₹10,000` lot-cost range (`DTE >= 2`).
* Click **Lock for Today** before `09:30 IST`.


3. Launch the PPA runner in `SHADOW` mode:
```bash
./venv/bin/python engines/premium_price_action/runner.py --interval-sec 5

```


*(All 3 legacy engines stay paused via `ENABLE_*=FALSE`, so OpenAlgo rate limits will stay quiet.)*
4. Monitor `logs/ppa_telemetry.jsonl`, `logs/ppa_state.json`, and `logs/ppa_trades.csv` across the 3 IST windows (`09:30–10:30`, `11:30–12:30`, `13:30–14:30`) with auto square-off at `15:15 IST`.

Once you run the commit/push, let me know if you also want to add `ppa` into `status.sh` / `collect_eod.sh` so tomorrow's EOD hash bundle automatically picks up `logs/ppa_*`.
