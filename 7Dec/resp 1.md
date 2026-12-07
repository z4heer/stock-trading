Analyzed DAILY_OPERATIONS_GUIDE_HINGLISH.md:L85-120
Analyzed DAILY_OPERATIONS_GUIDE_HINGLISH.md:L205-295
Ran search target terms in operations manual
Edited DAILY_OPERATIONS_GUIDE_HINGLISH.md
Analyzed DAILY_OPERATIONS_GUIDE_HINGLISH.md:L88-125
Analyzed DAILY_OPERATIONS_GUIDE_HINGLISH.md:L220-300
Edited DAILY_OPERATIONS_GUIDE_HINGLISH.md
Ran commit Run 5 documentation fixes · Exited with code 1
Ran verify Run 5 Markdown consistency
Ran commit Run 5 documentation fixes
Ran inspect Run 5 commit and complete diff
Ran verify all worktrees and baseline hashes · Exited with code 1
Ran verify all worktrees and baseline hashes
Analyzed output.txt:L1-109

Run 5 corrections have been applied exclusively to [DAILY_OPERATIONS_GUIDE_HINGLISH.md](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md) on branch `docs/daily-ops-manual-v2`, committed, and verified clean.

---

### 1. Summary of Run 5 Corrections

1. **OpenAlgo startup decision matrix & HTTP reachability distinction** — [L89–L117](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md#L89-L117)
   - Explicitly labeled `2xx`/`3xx`/`4xx` responses on port `5000` as **HTTP reachable** (not gateway health or broker authentication), keeping Fyers login and Analyze Mode verification as a separate mandatory check in Step 5 ([L119–L120](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md#L119-L120)).
   - Added a 4-case decision table combining `tmux` session (`TMUX_OPENALGO_EXISTS` / `TMUX_OPENALGO_MISSING`) and HTTP status (`Reachable` / `DOWN`):
     - `Exists + Reachable`: Retain running gateway (no `kill-session`); inspect logs and verify Fyers auth in Step 5.
     - `Missing + Reachable`: Inspect existing process (`ss -tulpn '( sport = :5000 )'` and `pgrep -fa app.py`); **do not start a duplicate gateway**.
     - `Missing + Down`: Confirm port `5000` is free (`ss -tulpn | grep :5000 || echo "PORT_5000_FREE"`) before running `tmux new-session -d -s openalgo ... python3 app.py`.
     - `Exists + Down`: Inspect `tmux attach -t openalgo` / logs and process first; run controlled recovery restart only if stuck/crashed is confirmed.

2. **EOD timing vs. NSE exchange market closure** — [L200](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md#L200), [L225–L227](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md#L225-L227), [L252](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md#L252)
   - Removed `"After Market Closure"` from Section 3.D (`L225`).
   - Relabeled `15:20+ IST` as **Post-Engine-Square-Off / Pre-Market-Close Collection** (following configured engine square-offs at `13:30 IST` Equity and `15:15 IST` Options & LIQ_VWAP).
   - Explicitly documented NSE regular market close timings (**Equity: `15:30 IST`**, **Equity Derivatives: `15:40 IST`**) in Section 3.D and in the `algo_sess0` shutdown checklist (`L252`), plus clarified Section 3.C (`L200`) as the active strategy square-off window (`09:15–15:20 IST`).

3. **Quick Command Card aligned** — [L290](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md#L290), [L294](file:////wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo-docs/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md#L294)
   - Updated the `09:05` row (`L290`) to reflect all four `(tmux, HTTP)` cases plus separate Step 5 Fyers login / Analyze Mode verification.
   - Updated the `15:20+` row (`L294`) to label it `post-square-off / pre-close; NSE close 15:30 EQ / 15:40 F&O`.

---

### 2. Git Metadata & Complete Run 5 Diff

- **Worktree:** `\\wsl.localhost\Ubuntu\home\zahsay\trading-projects\option-trailing-algo-docs`
- **Branch:** `docs/daily-ops-manual-v2`
- **New Commit (Run 5):** `4f79b441cdbd96c6f7da16b06db17ed3add73347`
- **Parent Commit (Run 4):** `3b40311f3451df8d3ffd9f9d8a2390a2d5410dd4`
- **Files Changed (Run 5 & cumulative vs `badca1c`):** `docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md` only (`1 file changed, 26 insertions(+), 15 deletions(-)` in `4f79b44`; `git diff --stat badca1c..HEAD -- ":!docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md"` is empty).

```diff
commit 4f79b441cdbd96c6f7da16b06db17ed3add73347
Author: Zahiruddin Sayed <rihazs@gmail.com>
Date:   Mon Dec 7 21:44:20 2026 +0530

    docs(ops): fix Run 5 OpenAlgo startup matrix and EOD market-close timing

diff --git a/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md b/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md
index a2a7823..9aecc35 100644
--- a/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md
+++ b/docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md
@@ -86,24 +86,35 @@ Kuch bhi launch karne se **pehle** yeh sab checks `~/trading-projects/option-tra
    - **Failure condition:** Unapproved `.py` ya config file modification dikhna.
    - **Safe recovery:** Existing files ko clean/overwrite/reset kiye bina `No-Go` declare karein aur Owner review lein.
 
-4. **Check & Boot OpenAlgo Gateway aur Fyers connectivity verify karein (`09:05 IST`):**
-   Pehle existing `openalgo` session aur gateway HTTP health check karein:
+4. **Check & Boot OpenAlgo Gateway aur HTTP Reachability Verify Karein (`09:05 IST`):**
+   Pehle existing `openalgo` tmux session aur port `5000` par HTTP reachability check karein:
    ```bash
    date
    tmux has-session -t openalgo 2>/dev/null && echo "TMUX_OPENALGO_EXISTS" || echo "TMUX_OPENALGO_MISSING"
    curl -s -o /dev/null -w "%{http_code}\n" --max-time 2 http://127.0.0.1:5000/ || echo "DOWN"
    ```
-   - **If already healthy (`TMUX_OPENALGO_EXISTS` aur HTTP `200`/`3xx`/`4xx`):** Running gateway ko **bilkul retain karein** (koi `kill-session` na chalayein); verify karne ke liye `tmux attach -t openalgo` se output dekh kar `Ctrl+B`, `D` se detach karein.
-   - **Sirf agar session missing ho (`TMUX_OPENALGO_MISSING`):** Fresh gateway start karein:
+   *(Note: HTTP `2xx`/`3xx`/`4xx` response sirf yeh prove karta hai ki port `5000` par server **HTTP reachable** hai — yeh gateway ki complete health ya Fyers broker authentication prove **nahi** karta. Step 5 mein Fyers login aur Analyze Mode alag se verify karna mandatory hai.)*
+
+   Dono signals (`tmux` session + HTTP status) ke basis par action lein:
+
+   | `tmux` Session | HTTP (`127.0.0.1:5000`) | Required Action |
+   |---|---|---|
+   | **Exists** (`TMUX_OPENALGO_EXISTS`) | **Reachable** (`200`/`3xx`/`4xx`) | Running gateway ko **bilkul retain karein** (koi `kill-session` na chalayein); `tmux attach -t openalgo` se inspect karke `Ctrl+B`, `D` se detach karein, aur Step 5 mein Fyers login alag se verify karein. |
+   | **Missing** (`TMUX_OPENALGO_MISSING`) | **Reachable** (`200`/`3xx`/`4xx`) | **Duplicate gateway start na karein!** Iska matlab hai ek independent/manual OpenAlgo ya port-5000 process pehle se chal raha hai. Pehle existing process inspect karein (`ss -tulpn '( sport = :5000 )'` aur `pgrep -fa app.py`) aur Step 5 se Fyers login/auth verify karein. |
+   | **Missing** (`TMUX_OPENALGO_MISSING`) | **Down** (`DOWN` / `000`) | Pehle confirm karein ki port `5000` free hai (`ss -tulpn '( sport = :5000 )'` aur `pgrep -fa app.py` empty hon), phir hi niche diya **Fresh Start** command chalayein. |
+   | **Exists** (`TMUX_OPENALGO_EXISTS`) | **Down** (`DOWN` / `000`) | `tmux attach -t openalgo` / pane logs aur running process inspect karein; issue confirm hone par hi controlled recovery restart karein. |
+
+   - **Fresh Start (sirf `TMUX_OPENALGO_MISSING` + `DOWN` aur port `5000` free hone par):**
      ```bash
+     ss -tulpn | grep :5000 || echo "PORT_5000_FREE"
      tmux new-session -d -s openalgo -c ~/trading-projects/openalgo "source venv/bin/activate && python3 app.py; exec bash"
      tmux attach -t openalgo
      ```
-   - **Controlled Recovery Restart (sirf jab gateway stuck/unhealthy ho):** Pehle `tmux attach -t openalgo` / pane logs inspect karein; issue confirm hone par hi controlled recovery ke roop mein `tmux kill-session -t openalgo` chalakar port/process clear verify karne ke baad upar wale `tmux new-session` command se clean restart karein.
-   - **Purpose:** Healthy OpenAlgo gateway retain karna ya missing/verified-unhealthy gateway ko safely start/recover karna (`tmux` `openalgo` session mein).
-   - **Expected output:** `Running on http://127.0.0.1:5000` (aur HTTP check par `2xx`/`3xx`/`4xx`); phir `Ctrl+B`, `D` se safely detach karein.
-   - **Failure condition:** Port conflict, Python traceback, ya gateway URL `DOWN`/unreachable.
-   - **Safe recovery:** Gateway logs inspect karein; duplicate gateway process launch na karein aur healthy gateway ko unnecessarily restart na karein.
+   - **Controlled Recovery Restart (sirf `TMUX_OPENALGO_EXISTS` + `DOWN`/stuck confirm hone par):** Pehle `tmux attach -t openalgo` / pane logs inspect karein; stuck/crashed confirm hone par hi controlled recovery ke roop mein `tmux kill-session -t openalgo` chalakar port `5000` aur process clear verify karne ke baad upar wale `tmux new-session` command se clean restart karein.
+   - **Purpose:** Existing OpenAlgo process ko safe retain/inspect karna aur sirf confirmed free port par gateway safely start/recover karna (`tmux` `openalgo` session mein).
+   - **Expected output:** `Running on http://127.0.0.1:5000` (aur HTTP check par `2xx`/`3xx`/`4xx` = **HTTP reachable**); phir `Ctrl+B`, `D` se safely detach karein aur Step 5 par Fyers authentication verify karein.
+   - **Failure condition:** Port conflict (`Address already in use`), Python traceback, `TMUX_OPENALGO_MISSING` ke bawajood port occupied hona, ya gateway URL `DOWN`/unreachable.
+   - **Safe recovery:** Running process/logs inspect karein; HTTP reachable hone par kabhi duplicate gateway process launch na karein aur healthy gateway ko unnecessarily restart na karein.
 
 5. **Confirm Analyze / Paper mode:**  
    Browser mein `http://127.0.0.1:5000` kholein, Fyers login successful confirm karein, aur verify karein ki **Analyze Mode** active hai (`config.py` mein `MODE="OPENALGO"` Analyze Mode ke through paper routing karta hai; `LIQUIDITY_VWAP_PAPER_MODE` aur `EQUITY_PAPER_MODE` defaults `TRUE` rahein).
@@ -186,7 +197,7 @@ cd ~/trading-projects/option-trailing-algo
 
 ---
 
-### C. During Market Hours (`09:15–15:20 IST`)
+### C. During Market Hours (`09:15–15:20 IST`, Active Strategy Square-Off Window)
 
 > **`09:15–09:30 IST` Initial Observation & Cooldown Rule:** Options Momentum 3m bars hydrate karta hai, Cash Equity session VWAP/Freeze Box observe karta hai, aur LIQ_VWAP opening cooldown mein rehta hai. **Is `09:15–09:30 IST` window mein manual ya forced entry bilkul na karein.**
 
@@ -211,9 +222,9 @@ Agar market hours mein koi critical issue aaye:
 
 ---
 
-### D. End-of-Day Audit & Archival (`15:20+ IST`, After Market Closure)
+### D. End-of-Day Audit & Archival (`15:20+ IST`, Post-Engine-Square-Off / Pre-Market-Close Collection)
 
-Sabhi engines ke square-off (`13:30` Equity / `15:15` Options & LIQ_VWAP) aur EOD handover complete hone ke baad, `algo_sess0` stop karne se **pehle**:
+Sabhi engines ke configured auto-square-off (`13:30 IST` Equity / `15:15 IST` Options & LIQ_VWAP) complete hone ke baad `15:20+ IST` par EOD evidence collection start hota hai. **Dhyan rahe:** `15:20 IST` engine square-off ke baad ka samay hai, **exchange market closure nahi** — NSE regular market close **Equity: `15:30 IST`** aur **Equity Derivatives: `15:40 IST`** par hota hai. `algo_sess0` stop karne se **pehle** aur final post-close check ke saath niche diye gaye steps follow karein:
 
 ```bash
 cd ~/trading-projects/option-trailing-algo
@@ -238,7 +249,7 @@ tail -n 30 logs/liquidity_vwap_telemetry.jsonl logs/equity_sweep_telemetry.jsonl
 - **Failure condition:** Kisi file par `FAILED` checksum, `"broker_status": "NOT_VERIFIED"`, ya non-empty `open_positions`/`open_orders`.
 - **Safe recovery:** `algo_sess0` kill na karein; OpenAlgo position/order book reconcile karein aur discrepancy Project Owner ko escalate karein.
 
-Checklist before closing `algo_sess0`:
+Checklist before closing `algo_sess0` *(engine square-off `13:30`/`15:15 IST` vs NSE close `15:30 IST` Equity / `15:40 IST` Derivatives dhyan mein rakhein; agar exchange close tak wait karna ho toh `15:30/15:40 IST` ke baad final confirmation ke saath band karein)*:
 - [ ] EOD archive (`logs/eod_archive/<IST_DATE>/`) successfully complete hua (`manifest.json` + `SHA256SUMS` match `OK`).
 - [ ] `broker_snapshot.json` aur OpenAlgo UI dono mein broker state `VERIFIED_FLAT` hai (`NOT_VERIFIED` nahi, zero open positions, zero unintended pending orders).
 - [ ] Teeno engines ke results **separately** record aur verify hue hain.
@@ -276,11 +287,11 @@ Checklist before closing `algo_sess0`:
 | Time (IST) | Action | Command |
 |---|---|---|
 | `09:00–09:15` | Repo & checksum verify | `git branch --show-current`, `git rev-parse HEAD`, `sha256sum -c backups/baseline_2026-12-07_round6b/SHA256SUMS.txt` |
-| `09:05` | OpenAlgo gateway check/start | `tmux has-session -t openalgo` + `curl ... http://127.0.0.1:5000/` -> healthy ho toh retain; missing ho toh `tmux new-session -d -s openalgo ... python3 app.py`; login + Analyze Mode verify *(restart sirf unhealthy gateway recovery ke liye)* |
+| `09:05` | OpenAlgo gateway check/start | `tmux has-session -t openalgo` + `curl ... http://127.0.0.1:5000/` -> `Exists+Reachable`: retain; `Missing+Reachable`: existing process inspect karein (duplicate start na karein); `Missing+DOWN` (port `5000` free confirm): `tmux new-session -d -s openalgo ... python3 app.py`; `Exists+DOWN`: logs inspect / controlled recovery; Step 5 mein Fyers login + Analyze Mode alag verify karein |
 | `09:10–09:15` | Pre-launch checks | `python3 engines/liquidity_vwap/forward_test_runner.py` & `python3 morning_launch.py --dry-run` |
 | `09:10–09:15` | Master launch (once) | `python3 morning_launch.py --attach` |
 | `Market Hours` | Health monitoring | `./status.sh` |
-| `15:20+` | EOD collect & hash audit | `./collect_eod.sh` -> `IST_DATE=$(TZ=Asia/Kolkata date +%Y-%m-%d)`, `(cd "logs/eod_archive/${IST_DATE}" && sha256sum -c SHA256SUMS)`, `cat "logs/eod_archive/${IST_DATE}/broker_snapshot.json"` |
+| `15:20+` *(post-square-off / pre-close; NSE close `15:30` EQ / `15:40` F&O)* | EOD collect & hash audit | `./collect_eod.sh` -> `IST_DATE=$(TZ=Asia/Kolkata date +%Y-%m-%d)`, `(cd "logs/eod_archive/${IST_DATE}" && sha256sum -c SHA256SUMS)`, `cat "logs/eod_archive/${IST_DATE}/broker_snapshot.json"` |
 | `After Audit` | Stop engine windows | `tmux kill-session -t algo_sess0` *(positions close nahi karta; `openalgo` gateway chalta rehta hai)* |
 
 ### `tmux` Essential Shortcuts
```

---

### 3. Verification & Governance Confirmation

- **Markdown checks (`docs/DAILY_OPERATIONS_GUIDE_HINGLISH.md`):** `463` total lines, `28` code fences (`even: True`), `12` `## ` headings, `0` occurrences of `"After Market Closure"`, `0` occurrences of `"immutable"`.
- **Worktree & baseline isolation:**
  - `option-trailing-algo-docs` (`docs/daily-ops-manual-v2`): clean working tree (`4f79b441cdbd96c6f7da16b06db17ed3add73347`).
  - `option-trailing-algo` (`dev`): untouched at `badca1cd20084f8b7ed68b7061d1169017dd7892`; `sha256sum -c backups/baseline_2026-12-07_round6b/SHA256SUMS.txt` passed `3/3 OK` (`engines/equity_intraday/engine.py: OK`, `tests/test_equity_sweep_v2.py: OK`, `tests/test_internet_outage_recovery.py: OK`).
  - `option-trailing-algo-p1` (`feature/shadow-observer-p1`): untouched at `1b70436ea0f0ae31ff98bb5ddf13f627b2c5d4e1` (clean working tree).
- **Governance:** No merge, cherry-pick, or push performed; no Python/config/engine/test/runtime changes; no engine launches or broker/API activity; `LIVE` remains **NOT APPROVED**. Application tests were not executed (documentation-only scope).
