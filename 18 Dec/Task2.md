**Antigravity (AG)** mein rate limits hit na hon aur heavy SwingPilot V3.0 Step 0 (Repository Audit) + development smoothly chale, uske liye **single heavy chat mein sab kuch daalne ke bajay tasks ko `plan` / fast model vs. deep thinking model mein divide karna** sabse effective strategy hoti hai.

### 1. AG Rate-Limit & Model Quota Reality

* **Shared 5-Hour & Weekly Quotas:** Google AI plans par quotas typically har 5 ghante mein refresh hote hain (weekly cap ke saath) — straightforward tasks kam quota consume karte hain aur complex multi-step tasks zyada.
* **Turn on the Live Quota Indicator:** AG App mein **Settings > Appearance > Advanced Settings > Chat Layout > Context and quota indicator** on kar lein. Is se ek ring dikhegi jisme **Context Window %** aur **5-hour / weekly remaining quota** real time mein monitor ho jayega.
* **AI Credit Overages Toggle:** **Settings > Models** mein *Enable AI credit overages* ko **Off** rakhein agar aap sirf baseline quota use karna chahte hain (ya **On** agar backup credits use karne hain).
* **BYO Gemini API Key Option:** Desktop v2.38.0+ mein aap **Settings > Models > API Keys** se apni Gemini API key add karke local conversations ke liye quota pressure kam kar sakte hain.

---

### 2. Best Settings to Divide AG Tasks (Audit vs. Coding vs. Tests)

| Task Type | Recommended Mode / Model | Kyun Effective Hai |
| --- | --- | --- |
| **Step 0: Read-Only Repo Audit** | `plan` mode (`agentMode: "plan"`) + **Fast / Lightweight model** (`Gemini 4 Hydrogen` ya `LOW`/`MEDIUM` thinking) | Code edit nahi hota, sirf file search aur mapping hoti hai — high-thinking model waste karne ki zaroorat nahi. |
| **Architecture & Complex Backend Logic** (`/api/analytics/option-intel`, Regime, S/R, Greeks) | **Heavy / Thinking model** (`Gemini 4 Neon` / `Carbon` ya `HIGH` thinking) | Multi-file design, math/Black-Scholes accuracy, aur strict FSD compliance. |
| **Focused Edits, Angular UI & Unit Tests** (`pytest`, `ng build`) | `accept-edits` mode + **Fast / Balanced model** (`Gemini 4 Hydrogen`, `MEDIUM` thinking) | Well-scoped diffs aur boilerplate tests jaldi aur kam quota mein complete hote hain. |

*(CLI users `~/.gemini/antigravity-cli/settings.json` mein `agentMode` aur `verbosity: "low"` set karke tool-output context bloat bhi kam kar sakte hain.)*

---

### 3. Practical Workflow Rules (Rate Limit Bachane Ke Liye)

1. **Fresh Chat Per Phase:** Step 0 Audit khatam hone ke baad uska concise markdown summary save karke **new conversation** start karein Step 1 coding ke liye — purani lambi chat history har prompt ke saath context tokens aur quota multiply karti hai.
2. **Restrict File Scope Explicitly:** Har prompt mein exact file paths mention karein (`web_app/backend/routers/screener.py`, `web_app/backend/services/symbol_master.py`) taaki agent poora repo (aur `engines/`, `logs/`) baar-baar scan na kare.
3. **Batch Related Edits:** Chhote-chhote 5 prompts bhejne ke bajay 1 clear, structured prompt mein specs + offline test verification saath dein.

---

### 4. Ready to Run: Step 0 (AG Read-Only Audit)

AG mein **`plan` mode** (ya fast/hydrogen model) select karein aur yeh concise prompt paste karein — isme scope strictly `web_app/backend/` tak limited hai taaki quota kam use ho aur `engines/` untouched rahein:

```text
Mode: Read-only audit (DO NOT edit any files).
Scope: Inspect ONLY `web_app/backend/` (skip `engines/`, `logs/`, and `web_app/frontend/`).

Task (SwingPilot V3.0 Step 0 Audit against BA/FSD):
1. List existing files/functions in `web_app/backend/` for:
   - Market data & caching (LTP, OHLC, 1m/3m/5m/15m/Daily candles, Bid/Ask, OI, timestamps/freshness).
   - Indicators & setup evaluation (EMA 9/21, VWAP, RSI, ATR, ADX, RVOL, current setup states).
   - Contract metadata & OpenAlgo responses (strikes, lot size, DTE, Greeks/IV if any).
2. Summarize concisely in 3 short tables:
   - Reusable as-is
   - Missing for V3.0 Phase 1 (Freshness gate, Two-Tier Buyer Regime, 15m HTF + PDH/PDL/ORH/ORL, Black-Scholes Greeks + IVP, Dual-Horizon Targets, Lifecycle states)
   - Proposed new/updated files inside `web_app/backend/` (zero changes to `engines/`).

```

Jaise hi Step 0 audit output aaye, yahan paste kar dijiyega — hum uske basis par **Step 1 (Backend Option-Intel)** ka focused prompt ready karenge!
