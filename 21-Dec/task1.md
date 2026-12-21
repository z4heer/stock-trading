Code dekh kar exact root cause mil gaya hai!

### Why `1 → 8` Hits Happened in `broker_adapter.py`

1. **No Per-Symbol Backoff in `fetch_on_demand_depth()`:** Har cycle mein jab `depth()` call fail hoti hai (especially `429` ya empty/non-success response par), `broker_adapter.py` use next poll pe turant dobara hit karta hai.
2. **Double-Hit Fallback (`depth()` → `quotes()`):** OpenAlgo andar hi andar `429` pe `1s -> 2s -> 4s` (**4 hits**) retry karta hai. Jab woh fail hota hai, agar response mein exact `"429"` string na ho (e.g. generic error / empty), to `fetch_on_demand_depth()` turant `self.client.quotes()` call kar deta hai (**4 more hits = 8 total**).

---

### Minimal Copy-Paste Patch: `broker_adapter.py`

#### 1. Add `_depth_backoff_until` in `__init__` (right below line 30 `self._rate_limit_until = 0.0`)

```python
    self._rate_limit_until = 0.0
    self._depth_backoff_until = {}

```

#### 2. Replace `fetch_on_demand_depth()` (lines 1154–1215)

Yeh patch:

* `depth()` fail/429 hone par us symbol ke liye **120s depth backoff** lagata hai.
* Agar `depth()` mein error/429 aata hai, to turant **`quotes()` fallback skip** karta hai (taaki `1 -> 8` amplification ruk jaye).
* Existing valid `ltp` / `bid` / `ask` parsing aur caching bilkul unchanged rakhta hai.

```python
  def fetch_on_demand_depth(self, symbol, exchange):
    """Makes at most 1 single on-demand REST depth()/quotes() call with per-symbol backoff on failure/429."""
    if self.mode == "SIMULATION":
      return self.get_quote(symbol, exchange, advance_sim=False)
    if self.is_rate_limited() or not self.client:
      return None

    key = (symbol, exchange)
    now_m = time.monotonic()
    with self._quote_lock:
      if not hasattr(self, "_depth_backoff_until"):
        self._depth_backoff_until = {}
      if now_m < self._depth_backoff_until.get(key, 0.0):
        return None
      self._last_rest_quote_ts = now_m

    try:
      depth_ltp_fallback = None
      if hasattr(self.client, "depth"):
        resp = self.client.depth(symbol=symbol, exchange=exchange)
        if isinstance(resp, dict) and resp.get("status") == "success":
          d = resp.get("data", {}) if isinstance(resp.get("data"), dict) else {}
          bids = d.get("bids") or []
          asks = d.get("asks") or []
          bid_px = self._extract_top_book_price(bids) or float(d.get("bid", 0) or 0)
          ask_px = self._extract_top_book_price(asks) or float(d.get("ask", 0) or 0)
          ltp_px = float(d.get("ltp", 0) or 0)
          if ltp_px <= 0:
            cached = self._get_cached_quote(symbol, exchange, max_age_sec=30.0)
            if cached:
              ltp_px = float(cached.get("ltp", 0) or 0)
          if ltp_px > 0 and bid_px > 0 and ask_px >= bid_px:
            payload = dict(d)
            payload["ltp"] = ltp_px
            payload["bid"] = bid_px
            payload["ask"] = ask_px
            return self._cache_and_return_quote(symbol, exchange, payload)
          if ltp_px > 0:
            depth_ltp_fallback = dict(d)
            depth_ltp_fallback["ltp"] = ltp_px
        else:
          err = resp.get("message") if isinstance(resp, dict) else str(resp)
          if self._is_429_error(err):
            self._trigger_429_cooldown(60.0)
            with self._quote_lock:
              self._depth_backoff_until[key] = time.monotonic() + 120.0
            return None
          # Short-circuit: do NOT fall through to quotes() after a failed depth() call
          with self._quote_lock:
            self._depth_backoff_until[key] = time.monotonic() + 60.0
          return None

      if depth_ltp_fallback:
        return self._cache_and_return_quote(symbol, exchange, depth_ltp_fallback)

      if not self.is_rate_limited() and hasattr(self.client, "quotes"):
        resp = self.client.quotes(symbol=symbol, exchange=exchange)
        if isinstance(resp, dict) and resp.get("status") == "success":
          d = resp.get("data", {}) if isinstance(resp.get("data"), dict) else {}
          parsed_q = self._cache_and_return_quote(symbol, exchange, d)
          if parsed_q:
            return parsed_q
        err = resp.get("message") if isinstance(resp, dict) else str(resp)
        if self._is_429_error(err):
          self._trigger_429_cooldown(60.0)
          with self._quote_lock:
            self._depth_backoff_until[key] = time.monotonic() + 120.0
          return None
        with self._quote_lock:
          self._depth_backoff_until[key] = time.monotonic() + 60.0
    except Exception as e:
      if self._is_429_error(e):
        self._trigger_429_cooldown(60.0)
      with self._quote_lock:
        self._depth_backoff_until[key] = time.monotonic() + 120.0
    return None

```

---

### Verify & Commit

Patch lagane ke baad offline tests run karke confirm kar lo:

```bash
cd ~/trading-projects/option-trailing-algo
./venv/bin/pytest tests/test_copilot_v2_offline.py tests/test_copilot_v3_offline.py tests/test_journal_v31_offline.py -v

```

*(Note: Iske alawa OpenAlgo server ke andar jo Fyers retry (`1s -> 2s -> 4s`) hai, uska cap off-market mein OpenAlgo config/adapter se hi kam hoga, lekin `broker_adapter.py` ka yeh short-circuit client side se double-hit aur repeated polling ko rok dega.)*
