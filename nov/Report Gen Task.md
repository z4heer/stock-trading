### Step 1: EOD Data Collector Script (One-Time Setup)

Apne terminal par ye ek simple script bana lijiye jo saara zaroori telemetry, CSV logs aur safety events ek file mein auto-bundle kar de:

```bash
cat << 'EOF' > ~/trading-projects/option-trailing-algo/collect_eod.sh
#!/bin/bash
DATE=$(date +%Y-%m-%d)
OUT_FILE="logs/today_eod_raw.txt"

echo "=== COLLECTING EOD RAW DATA: $DATE ===" > $OUT_FILE

echo -e "\n--- 1. SYSTEM & OPENALGO STATUS ---" >> $OUT_FILE
./status.sh >> $OUT_FILE 2>&1

echo -e "\n--- 2. TMUX SESSION DUMP ---" >> $OUT_FILE
tmux capture-pane -pt algo_sess0:options -S -100 >> $OUT_FILE 2>&1
tmux capture-pane -pt algo_sess0:equity -S -100 >> $OUT_FILE 2>&1
tmux capture-pane -pt algo_sess0:liq_vwap -S -100 >> $OUT_FILE 2>&1

echo -e "\n--- 3. CSV TRADES SUMMARY ---" >> $OUT_FILE
echo ">> v3_paper_trades_log.csv:" >> $OUT_FILE
tail -n 20 v3_paper_trades_log.csv >> $OUT_FILE 2>&1
echo ">> equity_paper_trades_log.csv:" >> $OUT_FILE
tail -n 20 equity_paper_trades_log.csv >> $OUT_FILE 2>&1

echo -e "\n--- 4. TELEMETRY RECENT EVENTS ---" >> $OUT_FILE
for f in logs/*telemetry.jsonl; do
    echo ">> $f (last 15 lines):" >> $OUT_FILE
    tail -n 15 "$f" >> $OUT_FILE 2>&1
done

echo -e "\n--- 5. SAFETY & ERROR AUDIT ---" >> $OUT_FILE
grep -iE "429|cooldown|fail|critical|orphan|exception" logs/*.log 2>/dev/null | tail -n 30 >> $OUT_FILE || echo "No critical safety logs" >> $OUT_FILE

echo "DONE! Generated $OUT_FILE"
EOF

chmod +x ~/trading-projects/option-trailing-algo/collect_eod.sh
```

---

### Step 2: Roz Shaam Ka 10-Second Kaam (15:20 – 15:35 IST)

Market close hone ke baad terminal par sirf ye command execute karein:

```bash
cd ~/trading-projects/option-trailing-algo
./collect_eod.sh
```

Is command ke chalte hi `logs/today_eod_raw.txt` create ho jayegi jisme aaj ka 100% data hoga.

---

### Step 3: AI Chat se Error-Free Report Generate Karwane Ka Prompt

Aapko bas `logs/today_eod_raw.txt` ka text copy karke ya source mein upload karke mujhe ye prompt dena hai:

```markdown
Hi Gemini Notebook,

Attached is today's raw EOD system log (`today_eod_raw.txt`).
Please parse this data and generate the authoritative "Four-Section Daily Validation Report" for [Session X of 5-6] strictly matching the specification standards:

1. Options Momentum Daily Report (Operational Safety + Strategy Metrics)
2. Equity Intraday Daily Report (Operational Safety + Strategy Metrics)
3. LIQ_VWAP Daily Report (Operational Safety + Strategy Metrics)
4. Consolidated System Daily Report & Validation Verdict (PASS / FAIL)

Rules:
- Mark missing metrics (like Options MFE/MAE/R or Equity R) strictly as `NOT_CAPTURED` (do not fabricate).
- Verify broker flatness and safety invariant checks.
- State clearly if this session qualifies towards the 5-6 session validation count.
```

---

### Iska Fayda:
1. **Zero Math / Log Reading by You:** P&L add karna, trades count karna, ya 429 events ginne ka koi jhanjhat nahi.
2. **Zero Human Bias/Error:** AI exact lines parse karega aur jo data absent hoga use strictly `NOT_CAPTURED` likhega.
3. **Audit Trail Ready:** Roz ka raw data aur generated report dono structured archive ho jayenge.

Ab kal subah (08:55 AM IST) se aap bina kisi tension ke Session 1 start kar sakte hain, aur shaam ko bas `./collect_eod.sh` chala kar raw log yahan share kar dijiye!
