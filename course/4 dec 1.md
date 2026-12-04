Good morning! That dry run confirms **Cash Equity Liquidity Sweep V2.1** is working exactly as designed right out of the gate:

### 1. Dry-Run Verification (`09:54` AM IST — Friday, Dec 4, 2026)

* **Regime-Agnostic Equity V2.1 Screener:** Even with Sensex-30 breadth flat (`+0.09%`, `13` Adv / `17` Dec — `SIDEWAYS`), the new screener ignored the old `±0.30%` block and cleanly selected your Top 4 liquid stocks (`LTP <= ₹5,000`, tight spreads `0.009%–0.035%`, gap `<= 1.26%`):
* **`['HINDUNILVR', 'TECHM', 'BAJFINANCE', 'HCLTECH']`**


* **Deterministic Forward Test:** Passed (`2/2` targets hit, `₹5,785.00` simulated P&L, `0` full SLs).
* **Options Strike Note (`SENSEX` 6 DTE):** Because `SENSEX` (`10-DEC-26`) is 6 DTE with elevated IV, the first 12 OTM strikes (`83600CE`–`84700CE`) are all above `₹275.00` (`₹6,193–₹15,011/lot`), so `options_momentum` safely fell back to `config.CANDIDATE_STRIKES` (where its runtime `[₹4,000, ₹5,500]/lot` guard will still block any out-of-band entry).

---

### 2. Launch Live Paper Session Now (`09:55` IST)

You still have **20 minutes** before `equity` locks its `09:15–10:15` IST Opening Range (`ORH`/`ORL`)—so launching now lets `equity` capture the full `10:15:00` IST OR lock and enter its `10:15–13:15` IST hunt window cleanly.

Run:

```bash
python3 morning_launch.py

```

Then verify all three tmux windows are live:

```bash
./status.sh

```

At **`10:16` IST**, run `tmux capture-pane -pt algo_sess0:equity -S -15` (or `tail -n 15 logs/equity_sweep_telemetry.jsonl`) to confirm `ORH`/`ORL` locked cleanly across `HINDUNILVR`, `TECHM`, `BAJFINANCE`, and `HCLTECH`—and share the output here whenever you're ready!
