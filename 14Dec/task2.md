## s 2
Antigravity ne poora **V2.4 Pre-Trade Decision Cockpit** end-to-end build aur verify kar diya hai:

* **Backend (`web_app/backend/`):** Natural-language contract parser (`GET /api/setup/inspect`), 1-lot virtual lifecycle state machine, dual entry plan (`Pullback-Rejection` + `Breakout Continuation`), aur updated late-entry math (`POST /api/setup/late-entry`) complete hain aur **9/9 offline `pytest` tests** pass ho chuke hain.
* **Angular 19 Frontend (`web_app/frontend/`):** Standalone + Signals dark-mode 3-column cockpit (`proxy.conf.json` -> `:8000`) cleanly compile ho gaya hai (`npm run build` passed, `227.42 kB`).
* **Launcher (`./start_copilot_ui.sh`):** `start`, `stop`, aur `status` commands ke saath ready hai.

---

### Quick Smoke Verification & Git Push (`dev`)

1. **Local UI & Health Smoke Check (Off-Market Safe):**
```bash
./start_copilot_ui.sh start
./start_copilot_ui.sh status
curl -s http://127.0.0.1:8000/api/health

```


*(Browser mein `http://localhost:4200` khol kar Top Regime bar, Budget tabs `<=6K / <=8K / <=10K`, Quick Strike Inspector search box, aur Late-Entry drawer ka layout ek baar dekh lein—market closed hone ki wajah se OpenAlgo `DOWN` dikhega, jo expected hai.)*
2. **Stop UI & Commit Everything Cleanly to `dev`:**
```bash
./start_copilot_ui.sh stop
git status -sb
git add .gitignore docs/ tests/ web_app/ start_copilot_ui.sh
git commit -m "feat(cockpit): build V2.4 FastAPI inspector, Angular 19 cockpit, and UI launcher"
git push

```



---

### Tomorrow Morning (`Tuesday, 2026-12-15` — NIFTY Expiry Day) Live Test Plan

* **Strict Rule Verification:** Kal Tuesday hai (`NIFTY` weekly expiry -> `DTE == 0`), toh cockpit automatically **`NIFTY` ko `NO TRADE (DTE == 0)` block** karega aur sirf **`SENSEX` (`17DEC26`, `2 DTE`)** aur **Liquid Stock Options (`29DEC26`, `14 DTE`)** ko eligible dikhayega.
* **Launch Sequence:** Morning mein `openalgo` aur `algo_sess0` start hone ke baad `./start_copilot_ui.sh start` run karke `http://localhost:4200` par live regime, paginated batch finder, aur Quick Strike Inspector (`"sensex 84000 pe"`, `"reliance 1330 ce"`) test kar sakte hain.

Smoke check aur `git push` run karke bataiye agar koi UI tweak ya adjustment chahiye!
---
Badhiya progress! Backend V2.4 endpoints (`/api/setup/inspect`, virtual lifecycle, dual entry plans, aur updated `/api/setup/late-entry`) complete ho gaye hain aur **9/9 offline `pytest` tests** pass ho chuke hain. Ab Antigravity `web_app/frontend/` mein Angular 19 workspace scaffold (`ng new`) kar raha hai.

Jab `ng new` finish ho jaye aur AG single-screen cockpit + `./start_copilot_ui.sh` build kar le, toh aap yeh **3 quick smoke checks** kar sakte hain (bina Fyers ko heavy call kiye):

1. **Angular Production Build Verification:**
```bash
cd web_app/frontend && npm run build && cd ../..

```


*(Confirm karein ki zero TypeScript/template errors ke saath build pass ho.)*
2. **Start Cockpit UI & Test Offline/Health Endpoints:**
```bash
./start_copilot_ui.sh start
curl -s http://127.0.0.1:8000/api/health

```


*(Browser mein `http://localhost:4200` khol kar Top Regime bar, Budget tabs (`<=6K / <=8K / <=10K`), Quick Strike Inspector input, aur Late-Entry drawer ka layout verify kar lein.)*
3. **Clean Commit & Push (`dev`):**
Jab AG ka output aur build verify ho jaye:
```bash
./start_copilot_ui.sh stop
git status -sb
git add web_app/ tests/ start_copilot_ui.sh docs/
git commit -m "feat(cockpit): add V2.4 FastAPI inspector + Angular 19 decision cockpit"
git push

```



AG ka frontend build finish hone par output share karein, hum verify karke final polish check kar lenge!
