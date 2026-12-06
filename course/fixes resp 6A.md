Ran search HTTP/SDK calls across workspace
Ran check OpenAlgo installed server deps and docs
Analyzed INSTALL.md:L1-39
Analyzed extensions.py:L1-60
Ran check OpenAlgo git status and install scripts
Ran check screener HTTP and broker calls
Analyzed extensions.py:L61-159
Analyzed README.md:L1-80
Ran check OpenAlgo runtime flags and uv presence
Analyzed __init__.py:L645-680
Ran check OpenAlgo .env debug configuration
Analyzed broker_adapter.py:L725-1105
Analyzed broker_adapter.py:L110-285
Analyzed broker_adapter.py:L505-605
Analyzed broker_adapter.py:L1120-1165
Edited broker_adapter.py
Edited live_runner.py
Editing engine.py
Analyzed engine.py:L425-455
Analyzed live_runner.py:L665-735
Edited engine.py
Created test_r6a_openalgo_boot.sh
Ran test OpenAlgo PTY boot, Analyze probe, and shutdown

Verifying clean OpenAlgo PTY startup/shutdown on `127.0.0.1:5000` (`R6-02`) and probing our `8.0s` REST timeout (`R6-01`) + SDK WebSocket health sync (`R6-03`) against the running local gateway.

Created test_round6a_connectivity.py
Ran run full Round 6A regression suite and forward test · Exited with code 1
Analyzed broker_adapter.py:L600-660
Analyzed test_round6a_connectivity.py:L1-219
Editing broker_adapter.py
Ran locate engine order submission hooks · Exited with code 1
Edited broker_adapter.py
Ran locate engine order submission hooks
Analyzed engine.py:L595-655
Analyzed engine.py:L2200-2295
Analyzed engine.py:L2295-2377
Analyzed engine.py:L540-598
Edited test_round6a_connectivity.py
Edited test_round6a_connectivity.py
Ran run unittest and forward test runner · Exited with code 1
Ran find LiquidityVWAPEngine init line
Analyzed engine.py:L728-780
Analyzed models.py:L45-120
Analyzed models.py:L155-196
Analyzed models.py:L1-45
Edited test_round6a_connectivity.py
Ran run unittest and forward test runner
Ran check git status and diff stat
Ran verify Round 6A symbol line numbers

## Round 6A – Critical Connectivity Remediation Report

All three Round 6A priorities (`R6-01`, `R6-03`, and `R6-02`) are implemented and verified on branch `feat/phase2-engine-alignment` with zero changes to strategy entry/exit logic, risk parameters, position sizing, or live-mode toggles.

---

### 1. Defects, Root Causes & Before/After Behaviour

| ID | Defect & Root Cause | Before | After |
| :--- | :--- | :--- | :--- |
| **R6-01** | `openalgo.api` (`openalgo==2.2.1`) defaults `timeout=120.0` when `timeout` is omitted. A stalled OpenAlgo `:5000` endpoint blocked `BrokerAdapter` REST calls (`positionbook`, `orderbook`, quotes, history, order placement/cancel) for up to 120s. `modify_order` was missing on `BrokerAdapter`, and `fetch_intraday_history` could ignore structured error dicts (`timeout_error`). | `api(api_key=..., host=...)` used SDK 120s default timeout; stalled REST calls hung threads >12s–120s. | `BrokerAdapter` configures `self._rest_timeout_sec` (default `8.0` via `OPENALGO_HTTP_TIMEOUT`) on `api(..., timeout=self._rest_timeout_sec)`. All REST methods (`get_positions`, `get_orderbook`, `get_quote`, `get_multiquotes`, `fetch_intraday_history`, `fetch_on_demand_depth`, `place_market_order`, `place_limit_order`, `place_stoploss_order`, `modify_order`, `cancel_order`, `_fetch_executed_price`, `_is_analyze_or_paper_mode`) use this bounded client. Timeouts return `None`/`[]`/`error` cleanly and preserve `submission_unknown` / `EXIT_SUBMISSION_UNKNOWN` without automatic duplicate `BUY`/`SELL` retries. (`engines/options_momentum/screener.py` HTTP call already uses `timeout=6`.) |
| **R6-03** | `BrokerAdapter` cached `self.ws_connected = True` independently of `openalgo.api` SDK flags `.connected` and `.authenticated` (`openalgo/feed.py#L44-L51`). Ping/pong drops (`connected=False`) or broker token expiry (`authenticated=False` while `connected=True`) left `ws_connected=True` stale, skipping reconnects; repeated reconnect/resubscribe paths could also issue duplicate `subscribe_quote` calls. | `ws_connected` stayed `True` when SDK dropped auth/socket; `resubscribe_quote` could re-subscribe immediately after `_replay_subscriptions`. | Added `is_ws_healthy()` checking both `client.connected` and `client.authenticated` and clearing `self.ws_connected` on desync. Added `self._reconnect_lock`, `_attempt_single_ws_connect()`, `_ws_conn_generation`, and `_ws_replayed_generation` so reconnects are single-flight, replay subscriptions once per connection generation, and `resubscribe_quote()` skips redundant unsubscribe/subscribe when reconnect replay already subscribed `(symbol, exchange)`. Wired `FeedHealthWatchdog.poll_fresh_ltp` and `SharedBrokerBridge.fetch_ws_ltp` to `is_ws_healthy()`. |
| **R6-02** | OpenAlgo gateway (`openalgoUI 2.0.3.4`, `Flask-SocketIO==5.6.1`, `async_mode="threading"` in `extensions.py`, `FLASK_DEBUG='False'` in `.env`) raises `RuntimeError: The Werkzeug web server is not designed to run in production` inside `flask_socketio/__init__.py` when launched without a TTY (`not sys.stdin.isatty()`), e.g. non-interactive background pipes. No `gunicorn`/`eventlet`/`uv` is installed in `~/trading-projects/openalgo/venv`. | Non-TTY background launches failed at Werkzeug production guard; caused confusion vs actual app errors. | Inspected OpenAlgo without altering app code or installing packages. Verified that launching under an interactive PTY (matching `tmux new-session` in [DAILY_LAUNCH_CHEATSHEET.md](file:///C:/Users/HP/../../wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/DAILY_LAUNCH_CHEATSHEET.md)) boots cleanly (`HTTP=200` in 5s) and shuts down cleanly on `SIGINT` (`HTTP=000`). Note: exact UNC path `\\wsl.localhost\Ubuntu\home\zahsay\trading-projects\openalgo` is OpenAlgo's separate repo and remains untouched. |

---

### 2. Files & Functions Modified in Round 6A

- [broker_adapter.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py):
  - `__init__` ([lines 33–140](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L33-L140)): `_rest_timeout_sec` (`8.0`), `_reconnect_lock`, `_ws_conn_generation`, `_ws_replayed_generation`, passed `timeout=self._rest_timeout_sec` to `api(...)` and logged `connected=False`/`authenticated=False` on startup failure.
  - `is_ws_healthy` ([line 150](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L150)), `_replay_subscriptions` ([lines 171–184](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L171-L184)), `_attempt_single_ws_connect` ([lines 192–210](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L192-L210)), `reconnect_ws` / `maybe_reconnect_ws` / `ensure_subscribed` ([lines 242–324](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L242-L324)).
  - `subscribe_batch` ([line 564](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L564)), `resubscribe_quote` ([lines 615–648](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L615-L648)), `_try_ws_quote` / `get_quote` ([line 814](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L814)).
  - `fetch_intraday_history` & `modify_order` ([line 1526](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py#L1526)).
- [engines/liquidity_vwap/live_runner.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py):
  - `FeedHealthWatchdog.poll_fresh_ltp` ([line 140](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py#L140)) updated to check `rb.is_ws_healthy()`.
- [engines/liquidity_vwap/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py):
  - `SharedBrokerBridge.fetch_ws_ltp` ([lines 436–437](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py#L436-L437)) updated to check `self.root_broker.is_ws_healthy()`.
- [tests/test_round6a_connectivity.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_round6a_connectivity.py) (new test file):
  - `test_r6_01_broker_adapter_configures_bounded_8s_rest_timeout_and_handles_timeouts_safely`
  - `test_r6_01_lost_order_response_and_delayed_timeout_prevent_duplicate_buy_or_sell`
  - `test_r6_03_ws_desync_ping_pong_timeout_and_auth_failure_recovery`
  - `test_r6_03_watchdog_detects_sdk_desync_and_recovers_once_without_duplicate_subs`

---

### 3. Verification Results

1. **Full Unit Test Suite (Mocked SDK + Local Slow HTTP Server — after final edit):**
   - Command: `./venv/bin/python -m unittest discover -s tests -v`
   - Result: **Ran 87 tests in 5.288s — `OK`** (0 failures, 0 errors, 0 skipped), including all existing Equity, Options Momentum, LIQ_VWAP, outage recovery, and the 4 new Round 6A connectivity tests (verifying `timeout=8.0`, REST `timeout_error` across endpoints, slow HTTP server timeout in `< 1.0s` with `timeout=0.4s`, lost `BUY`/`SELL` non-duplication via `submission_unknown` / `EXIT_SUBMISSION_UNKNOWN`, SDK ping/pong `connected=False` & auth `authenticated=False` recovery, and single subscription replay).
2. **Offline Forward-Test Runner (after final edit):**
   - Command: `./venv/bin/python engines/liquidity_vwap/forward_test_runner.py`
   - Result: Completed cleanly (`T01 ... +Rs 2,740.00`, `T02 ... +Rs 2,935.00`, `Total Session Realized PnL: Rs 5,675.00 | Full SLs: 0/2`).
3. **Real Localhost OpenAlgo PTY Gateway Probe (earlier probe on `2026-12-06 15:32:59–15:33:10 IST`, analyze mode):**
   - Booted OpenAlgo under an interactive PTY -> `BOOT_OK HTTP=200 after 5s`.
   - `BrokerAdapter()` caught `(connect=False, connected=True, authenticated=False)` on expired Fyers token (`FeedServerError: BROKER_CONNECTION_ERROR: Failed to extract HSM key from access token — access token has expired or is invalid`).
   - `analyzerstatus()` returned `{'data': {'analyze_mode': True, 'mode': 'analyze', 'total_logs': 23}, 'status': 'success'}`; `get_positions()` -> `[]`; `get_orderbook()` -> `list(len=0)`; `get_quote()` Fyers 401 -> `None` + 60s REST cooldown cleanly.
   - `SIGINT` shutdown -> `POST_SHUTDOWN_HTTP=000`.

---

### 4. Repository State (`git diff --stat`)

Total working tree delta across all Phase 2 + Round 6A edits (`feat/phase2-engine-alignment`):
- Tracked modified (`14 files`, `3856 insertions(+)`, `393 deletions(-)`): [broker_adapter.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/broker_adapter.py) (`+353`), [config.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/config.py) (`+4`), [docs/DAILY_LAUNCH_CHEATSHEET.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/DAILY_LAUNCH_CHEATSHEET.md) (`+4`), [engines/common/feed_health.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/common/feed_health.py) (`+222`), [engines/equity_intraday/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/equity_intraday/engine.py) (`+488`), [engines/liquidity_vwap/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/engine.py) (`+1748`), [engines/liquidity_vwap/forward_test_runner.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/forward_test_runner.py) (`+1`), [engines/liquidity_vwap/liquidity_tracker.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/liquidity_tracker.py) (`+228`), [engines/liquidity_vwap/live_runner.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/live_runner.py) (`+348`), [engines/liquidity_vwap/models.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/liquidity_vwap/models.py) (`+30`), [engines/options_momentum/engine.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/engine.py) (`+706`), [engines/options_momentum/screener.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/engines/options_momentum/screener.py) (`+24`), [logs/forward_test_telemetry.jsonl](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/logs/forward_test_telemetry.jsonl), [status.sh](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/status.sh) (`+70`).
- Untracked: [docs/INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/docs/INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md), `logs/forward_test_state.json`, `logs/liquidity_vwap_state.json`, `phase2_changes.patch`, [tests/test_internet_outage_recovery.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_internet_outage_recovery.py), [tests/test_liq_vwap_acceptance.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_liq_vwap_acceptance.py), [tests/test_phase2_alignment.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_phase2_alignment.py), [tests/test_round6a_connectivity.py](file://wsl.localhost/Ubuntu/home/zahsay/trading-projects/option-trailing-algo/tests/test_round6a_connectivity.py).

---

### 5. Remaining Limitations & Verdict

- **Remaining Limitations:**
  1. Fyers access token was expired at the time of the weekend localhost probe (`HSM key ... expired`), and markets are closed, so authenticated live tick streaming, real broker WS reconnect replay with live ticks, and live Fyers analyze-mode order submission have not yet been observed end-to-end against OpenAlgo + Fyers.
  2. OpenAlgo gateway still requires an interactive PTY (`tmux new-session`, as documented in `DAILY_LAUNCH_CHEATSHEET.md`) unless switched to a production WSGI/ASGI worker (`gunicorn` + `eventlet`/`gevent`) in OpenAlgo's venv later.
- **Verdict — Round 6A: `PASS` (Software & Localhost Gateway Boot Readiness)**
  - **Recommendation:** Round 6A connectivity defects (`R6-01`, `R6-02`, `R6-03`) are resolved cleanly and verified across 87/87 unit tests + localhost PTY OpenAlgo analyze-mode boot/REST checks. Keep `LIVE` trading disabled and proceed to **market-hours / authenticated Analyze-mode validation** once the Fyers daily access token is refreshed and OpenAlgo is started inside `tmux`.
