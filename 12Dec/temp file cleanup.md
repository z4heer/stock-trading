Haan, **Monday EOD (`2026-12-14`) ke baad** — new app development start karne se pehle — ek chhota, safe **Log & State Cleanup + Retention Policy** add karna best rahega, taaki aapki `5–6` sessions ki forward-validation (`Session 4` on Monday) ke dauran existing EOD pipeline mein koi mid-run change na aaye.

### 1. Abhi Kya Already Hai vs. Kya Missing Hai

* **Already Working (`EOD Archive`):** Aapke paas 2-stage EOD collection already `logs/eod_archive/YYYY-MM-DD__HHMMSS/` mein `SHA256` verification ke saath daily snapshot save kar raha hai (jaise Friday ka `logs/eod_archive/2026-12-11__154046`).
* **Jo Cleanup Abhi Missing Hai (2 Issues):**
1. **Git Tracking Noise (`M logs/*.json`):** Kuch runtime state/cache files (`active_options_config.json`, `equity_atr_cache.json`, `forward_test_state.json`, `pdh_pdl_cache.json`, etc.) pehle se Git mein tracked hain, isliye har market session ke baad `git status` mein `M logs/...` aur `?? logs/...` clutter dikhta hai.
2. **Unbounded Growth & Old Archive Retention:**
* Active `logs/*.jsonl` (`v3_telemetry.jsonl`, `forward_test_telemetry.jsonl`, `liquidity_vwap_telemetry.jsonl`, `equity_sweep_telemetry.jsonl`) daily append hote rehte hain jab tak EOD ke baad truncate/rotate na hon.
* `logs/eod_archive/*` folders har session ke saath accumulate hote jayenge agar retention policy (e.g., last `14` ya `30` days keep + older tar.gz / prune) na ho.





---

### 2. Recommended Clean Retention & Hygiene Plan (Monday EOD Ke Baad)

| File Category | Examples | Recommended Rule |
| --- | --- | --- |
| **1. Git Untracking (`.gitignore`)** | `logs/*.json`, `logs/*.jsonl`, `logs/eod_archive/` | `.gitignore` mein add karke `git rm --cached` se untrack karein — runtime state files Git history mein commit nahi honi chahiye. |
| **2. Daily EOD Truncate / Reset (Post-Archive)** | `logs/*_telemetry.jsonl`, `logs/*_state.json`, `logs/rest_rate_limit_lock.json` | Stage 2 EOD archive (`SHA256` pass) verify hone ke baad active `logs/*.jsonl` ko reset/truncate karein aur stale `*_state.json` / lock files clear karein, taaki next morning fresh start mile. |
| **3. Long-Lived Caches (Keep or Refresh)** | `logs/pdh_pdl_cache.json`, `logs/equity_pdh_pdl_cache.json`, `logs/equity_atr_cache.json` | Daily EOD par overwrite hone dein (delete mat karein, kyunki next morning fallback ke kaam aate hain), sirf Git se untrack rakhein. |
| **4. `logs/eod_archive/` Retention** | `logs/eod_archive/2026-12-11__154046/` | Last **14 trading days** ke folders uncompressed rakhein; `> 14 days` purane folders ko monthly `.tar.gz` mein compress ya `> 45 days` par prune karne ka simple `--prune-days 14` flag EOD script/CLI mein add karein. |

---

### 3. Best Execution Sequence for Monday (`2026-12-14`)

1. **Monday Market Hours (`09:15–15:30 IST`):** Existing engines untouched rakh kar **Session 4 (`analyze_mode: true`)** run karein.
2. **Monday EOD (`~15:40 IST`):** Normal Stage 1 & Stage 2 EOD archive run karke `VERIFIED_FLAT` + `SHA256 OK` lock karein.
3. **Monday Post-EOD (`~15:50 IST` — 10-Min Cleanup Task):**
* `.gitignore` update + `git rm --cached` for runtime `logs/*.json` & `logs/*.jsonl`
* EOD archive script mein post-archive telemetry reset + `14-day` archive retention add karke commit karein.


4. **Immediately After (`Antigravity`):** Clean `git status` ke saath `docs/copilot_v2_blueprint.md` se **V2.3 Cockpit App** ka Phase 1 implementation start karein!

Abhi weekend par koi change karne ki zaroorat nahi — Monday EOD ke baad ise cleanly nipta lenge.
