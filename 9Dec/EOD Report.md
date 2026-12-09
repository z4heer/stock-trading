## Stage 1
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ tmux capture-pane -pt algo_sess0:2 -S -10
[BROKER] OpenAlgo WebSocket connected (Zero-429 real-time stream, REST timeout=8.0s).
=== 1-LOT LIQUIDITY SWEEP + VWAP ENGINE [PAPER | OPENALGO] ===
[INIT] Index: NIFTY (NFO) | Expiry: 15DEC26 (6 DTE) | 1 Lot = 65 | Cooldown: 1.5s | Telemetry: /home/zahsay/trading-projects/option-trailing-algo/logs/liquidity_vwap_telemetry.jsonl
[PRE-MARKET | HISTORY] Prior Day (2026-12-08 00:00:00) -> PDH: 26142.05 | PDL: 25873.95
[HYDRATED] 1 1m bars | Levels: ['PDH', 'PDL'] | Daily P&L: ₹0.00 (Cap: ₹-1200)
  [15:14:59] NIFTY 25908.75 | Levels 26 | SCANNING_LIQUIDITY
[EOD] Reached 15:15 IST square-off. Exiting.
zahsay@zahsay:~/trading-projects/option-trailing-algo$
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ ./status.sh
OpenAlgo: UP(200) | tmux: [algo_sess0:0:options,algo_sess0:1:equity,algo_sess0:2:liq_vwap,openalgo:0:bash] | Options: 0T ₹0.00 (state: SESSION_HANDOVER, last: SESSION_END) | Equity: 0T ₹0.00 (state: SESSION_HANDOVER, last: SESSION_HANDOVER_1315_NO_POSITION) | LiqVWAP: 0T ₹0.00 (state: SESSION_HANDOVER, last: DAILY_HALT)
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ ./collect_eod.sh 
[EOD COLLECT] Date=2026-12-09 | Completeness=COMPLETE | Archive=/home/zahsay/trading-projects/option-trailing-algo/logs/eod_archive/2026-12-09
[EOD COLLECT] Files hashed=30 | Warnings=0
---
## Stage 2
