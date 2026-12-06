[FEED DEAD | INFY] Recovery failed after 3 attempts (34.0s stale)
ok
test_recovery_via_approved_path_and_rate_limit_respect (test_ws2_equity_feed_health.TestWS2EquityFeedHealth.test_recovery_via_approved_path_and_rate_limit_respect) ... 
[FEED STALE | INFY] FEED_LIVE -> FEED_STALE (reason=empty_or_non_dict_quote)

[FEED RESUMED | INFY] FEED_RECOVERING -> FEED_LIVE @ ₹1180.20
ok
test_rejects_invalid_and_stale_ticks_and_tracks_timestamps (test_ws2_equity_feed_health.TestWS2EquityFeedHealth.test_rejects_invalid_and_stale_ticks_and_tracks_timestamps) ... 
[FEED STALE | INFY] FEED_LIVE -> FEED_STALE (reason=empty_or_non_dict_quote)
ok
test_verify_protective_exit_requires_order_and_broker_position_flat (test_ws2_equity_feed_health.TestWS2EquityFeedHealth.test_verify_protective_exit_requires_order_and_broker_position_flat) ... ok
test_capital_band_boundaries_for_nifty_65_qty (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_capital_band_boundaries_for_nifty_65_qty) ... ok
test_final_trigger_rejects_live_spike_out_of_band_without_substitution (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_final_trigger_rejects_live_spike_out_of_band_without_substitution) ... ok
test_final_trigger_rejects_stale_or_zero_ltp (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_final_trigger_rejects_stale_or_zero_ltp) ... [CAPITAL BAND REJECT | NIFTY08DEC2625300PE] Missing or stale LTP at final order trigger — skipping entry.
[CAPITAL BAND REJECT | NIFTY08DEC2625300PE] Missing or stale LTP at final order trigger — skipping entry.
[CAPITAL BAND REJECT | NIFTY08DEC2625300PE] Missing or stale LTP at final order trigger — skipping entry.
ok
test_final_trigger_submits_order_when_in_band (test_ws3_options_capital_band.TestWS3OptionsCapitalBand.test_final_trigger_submits_order_when_in_band) ... ok
test_accounts_for_concurrent_pending_order_risk (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_accounts_for_concurrent_pending_order_risk) ... ok
test_rejects_oversized_25pct_sl_on_first_trade_and_accepts_tight_structural_sl (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_rejects_oversized_25pct_sl_on_first_trade_and_accepts_tight_structural_sl) ... [RISK HEADROOM REJECT | NIFTY08DEC2625300PE] Remaining headroom ₹1200.00 < Planned 1R risk ₹1387.50 (SL ₹61.50, Charges+Slip ₹55.00) — skipping entry.
ok
test_rejects_second_trade_when_headroom_below_planned_1r_risk (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_rejects_second_trade_when_headroom_below_planned_1r_risk) ... ok
test_releases_pending_risk_on_order_rejection_or_exception (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_releases_pending_risk_on_order_rejection_or_exception) ... ok
test_remaining_headroom_formula_with_positive_zero_and_negative_pnl (test_ws4_options_headroom.TestWS4OptionsHeadroom.test_remaining_headroom_formula_with_positive_zero_and_negative_pnl) ... ok
test_broker_adapter_ws_tick_age_and_resubscribe_cooldown (test_ws5_liq_vwap_watchdog.TestWS5LiqVWAPWatchdog.test_broker_adapter_ws_tick_age_and_resubscribe_cooldown) ... ok
test_watchdog_logs_feed_stale_blocks_stale_cache_and_respects_60s_rest_cooldown (test_ws5_liq_vwap_watchdog.TestWS5LiqVWAPWatchdog.test_watchdog_logs_feed_stale_blocks_stale_cache_and_respects_60s_rest_cooldown) ... 
[FEED STALE] NSE_INDEX:NIFTY tick_age=46.0s (>= 30s) — blocking stale updates; attempting controlled recovery.

[FEED STALE] NSE_INDEX:NIFTY tick_age=61.0s (>= 30s) — blocking stale updates; attempting controlled recovery.

[FEED STALE] NSE_INDEX:NIFTY tick_age=95.0s (>= 30s) — blocking stale updates; attempting controlled recovery.

[FEED DEAD] NSE_INDEX:NIFTY recovery exhausted (4 attempts, 64.0s stale).

[FEED RESUMED] Fresh WebSocket ticks confirmed for NSE_INDEX:NIFTY @ 25620.00.
ok

----------------------------------------------------------------------
Ran 87 tests in 5.196s

OK
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ python3 engines/liquidity_vwap/forward_test_runner.py
[INIT] Selected Index: NIFTY | Expiry: 03DEC26 | DTE: 3 (>= 2) | Lot Size: 65 | Telemetry: /home/zahsay/trading-projects/option-trailing-algo/logs/forward_test_telemetry.jsonl

=== FORWARD TEST SUMMARY ===
T01 | NIFTY03DEC2625500CE | Qty: 65 | Liq: PDL | Entry: 75.0 -> Exit: 118.0 (TARGET_3R_HIT) | BE Armed: True | PnL: Rs 2,740.00
T02 | NIFTY03DEC2625600PE | Qty: 65 | Liq: FRESH_SWING_HIGH | Entry: 78.0 -> Exit: 124.0 (TARGET_3R_HIT) | BE Armed: True | PnL: Rs 2,935.00
Total Session Realized PnL: Rs 5,675.00 | Full SLs: 0/2
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ git branch
  dev
  feat/equity-liquidity-sweep
* feat/phase2-engine-alignment
  main
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ git add .
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ git commit -m "feat(phase2): implement liq_vwap P0 safety, outage recovery, and unified telemetry

- Add 15:15 EOD force_squareoff_eod lock and FeedHealthMachine watchdog
- Implement _verify_protective_exit try/except and residual quantity reconciliation
- Add T18 CONFLICTING_SIGNALS_REJECT and 13:30 MSS level pruning
- Fix unknown entry order status handling and multiple orphan position halt
- Wire TelemetryWriter IST (+05:30) projection across engines
- Add unified status.sh multi-engine reporting
- Pass 87 unit and acceptance tests cleanly"
[feat/phase2-engine-alignment 2a367d5] feat(phase2): implement liq_vwap P0 safety, outage recovery, and unified telemetry
 24 files changed, 9482 insertions(+), 399 deletions(-)
 create mode 100644 docs/INTERNET_DISCONNECT_RECOVERY_GUIDE_HINGLISH.md
 create mode 100644 docs/SWINGPILOT_AI_HANDOFF_STATUS.md
 create mode 100644 logs/forward_test_state.json
 create mode 100644 logs/liquidity_vwap_state.json
 create mode 100644 phase2_changes.patch
 create mode 100644 tests/test_internet_outage_recovery.py
 create mode 100644 tests/test_liq_vwap_acceptance.py
 create mode 100644 tests/test_phase2_alignment.py
 create mode 100644 tests/test_round6a_connectivity.py
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ git push
Enumerating objects: 58, done.
Counting objects: 100% (58/58), done.
Delta compression using up to 8 threads
Compressing objects: 100% (34/34), done.
Writing objects: 100% (34/34), 109.41 KiB | 5.76 MiB/s, done.
(venv) zahsay@zahsay:~/trading-projects/option-trailing-algo$ 
 *  History restored tas: 100% (17/17), completed with 17 local objects.
To https://github.com/zahiruddinsayed99-sys/option-trailing-algo.git
