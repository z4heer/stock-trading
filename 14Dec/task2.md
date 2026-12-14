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
