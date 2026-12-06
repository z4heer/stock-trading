Ran check OpenAlgo tmux and date

Checking OpenAlgo tmux session, localhost port `5000`, and current system time before assessing Round 6B preconditions.

Analyzed config.py:L1-90

## Round 6B – Status: Stopped at Preconditions (Market Closed & Interactive Fyers Auth Required)

I checked the environment right now (`Sun Dec 6 15:42:11 IST 2026`) and am stopping before executing Phases 1–5 because Round 6B requires live authenticated OpenAlgo/Fyers connectivity during a market weekday, and mocked/offline tests cannot be used to declare Round 6B success.

### 1. Current Environment & Precondition Status

| Precondition | Observed Status | Details |
| :--- | :--- | :--- |
| **Market Hours (Weekday)** | **BLOCKED (Weekend)** | System time is `Sun Dec 6 15:42:11 IST 2026`. Live NSE/BSE/NFO/BFO market ticks are unavailable until the next market weekday (`09:15–15:30 IST`). |
| **1. Fyers Daily Access Token** | **BLOCKED (User Action Required)** | Per the Round 6A localhost probe, the stored Fyers token is expired (`Failed to extract HSM key from access token — access token has expired or is invalid`). Interactive Fyers OAuth login must be completed by you in the OpenAlgo web UI. |
| **2. OpenAlgo tmux/PTY Gateway** | **Stopped (`HTTP=000`)** | `tmux ls` returned `no server running on /tmp/tmux-1001/default` and `http://127.0.0.1:5000/` returned `HTTP=000` (cleanly shut down after Round 6A). |
| **3. Paper / Live Safety Defaults** | **SAFE** | In [config.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py#L12-L44), `LIQUIDITY_VWAP_PAPER_MODE` defaults to `True` and `EQUITY_PAPER_MODE` defaults to `True`; OpenAlgo was confirmed in `analyze` mode (`analyze_mode: True`) during the prior gateway probe. |

---

### 2. Per-Engine Round 6B Assessment

- **Options Momentum:** `NOT_RUN` (Blocked on market weekday + Fyers interactive authentication)
- **Equity Intraday:** `NOT_RUN` (Blocked on market weekday + Fyers interactive authentication)
- **LIQ_VWAP:** `NOT_RUN` (Blocked on market weekday + Fyers interactive authentication)

---

### 3. Next Steps on the Next Market Weekday

1. Start OpenAlgo in an interactive `tmux` PTY (per [DAILY_LAUNCH_CHEATSHEET.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/DAILY_LAUNCH_CHEATSHEET.md)):
   ```bash
   tmux new-session -d -s openalgo -c ~/trading-projects/openalgo "source venv/bin/activate && python3 app.py; exec bash"
   ```
2. Complete the daily Fyers login in the OpenAlgo UI at `http://127.0.0.1:5000` and confirm **Analyze Mode** (`analyze_mode: true`) is active.
3. Let me know once OpenAlgo is authenticated during market hours (`09:15–15:30 IST`) so I can run **Round 6B Phases 1–5** and collect the live logs, `positionbook`/`orderbook` snapshots, WS recovery traces, and per-engine PASS/FAIL verdicts.
