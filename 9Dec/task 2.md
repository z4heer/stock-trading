Screenshot se exact readable numbers extract karke aapke teeno templates (`manual_eod_template.csv`, `manual_morning_template.csv`, aur `manual_bars_template.csv`) ke exact column format mein ready-to-save CSV blocks neeche diye gaye hain.

### 1. Screenshot Se Kya Exactly Read Hua Hai (Zero Guesswork)

* **Left Pane (`NIFTY 50 · 5 · INDICES`):**
* **Crosshair Timestamp:** `09 Dec '26 12:45` IST (`2026-12-09T12:45:00+05:30`) — header OHLC isi single 5-minute bar ka hai: `O: 25957.70`, `H: 25957.75`, `L: 25930.25`, `C: 25935.40` (`-20.15 / -0.08%`).
* **Price Axis Labels:** Current/Close dashed price line **`25,911.40`**, horizontal red line **`25,937.00`** ("Day high" label), aur horizontal red line **`25,840.00`** ("Day low" label).
* **Note:** `2026-12-08` (prior day) ka full daily OHLC, `2026-12-09 09:15–09:28` ka exact morning opening price/range, aur multi-bar OHLCV series screenshot mein header/data-window ke roop mein visible nahi hain, isliye un cells ko strictly **blank** rakha gaya hai.


* **Right Pane (`INDIA VIX · 5 · INDICES`):**
* **Crosshair (`09 Dec '26 12:45`) Bar OHLC:** `O: 14.34`, `H: 14.46`, `L: 14.33`, `C: 14.45` (`+0.10 / +0.70%`).
* **Price Axis Labels:** `14.46` (dotted red line) aur `14.33` (crosshair level). `2026-12-08` EOD India VIX close aur `2026-12-09 09:28` morning India VIX screenshot mein exact value ke roop mein visible nahi hain, isliye unhe bhi **blank** chhoda gaya hai.





---

### 2. Ready-to-Save CSV Blocks (Exact Template Headers)

#### A. `manual_eod_template.csv` (Instrument: `NIFTY`, EOD Date: `2026-12-08`)

*(Kyunki screenshot `09 Dec '26` ka intraday 5m chart hai, `2026-12-08` ke daily OHLC/VIX/IV fields blank hain; `expiry_date` aapke active NIFTY contract `2026-12-15` ke hisaab se populated hai):*

```csv
instrument,trading_date,source_timestamp_ist,index_open,index_high,index_low,index_close,prior_daily_closes,india_vix,india_vix_prev_close,atm_iv_pct,expiry_date
NIFTY,2026-12-08,2026-12-08T15:30:00+05:30,,,,,,,,,2026-12-15

```

#### B. `manual_morning_template.csv` (Instrument: `NIFTY`, Morning Date: `2026-12-09`)

*(09:28 IST morning snapshot ke exact values header mein visible nahi hain, isliye unhe blank rakha gaya hai):*

```csv
instrument,trading_date,source_timestamp_ist,open_price,morning_high,morning_low,morning_price,india_vix,atm_iv_pct,atm_ce_premium,atm_pe_premium,futures_or_option_volume,expiry_date
NIFTY,2026-12-09,2026-12-09T09:28:00+05:30,,,,,,,,,,2026-12-15

```

#### C. `morning_bars.csv` (`manual_bars_template.csv` format)

*(Screenshot mein sirf `2026-12-09T12:45:00+05:30` bar ka exact OHLC header mein visible hai; `INDICES` chart par `volume` available nahi hai isliye blank hai):*

```csv
timestamp_ist,open,high,low,close,volume
2026-12-09T12:45:00+05:30,25957.70,25957.75,25930.25,25935.40,

```

#### D. `eod_bars.csv` (`manual_bars_template.csv` format)

*(2026-12-08 ke intraday bars screenshot mein numeric OHLC ke roop mein visible nahi hain, isliye header + blank placeholder row di gayi hai):*

```csv
timestamp_ist,open,high,low,close,volume
2026-12-08T09:15:00+05:30,,,,,

```

---

### 3. Missing Fields Summary (Jo Screenshot Mein Visible Nahi Hain)

Fail-closed bar/snapshot validation ke liye yeh fields blank chhode gaye hain aur agar aapke paas Kite/NSE EOD bhavcopy ya option chain se available hon toh aap fill kar sakte hain:

1. **`manual_eod_template.csv` (`2026-12-08`):** `index_open`, `index_high`, `index_low`, `index_close`, `prior_daily_closes` (e.g. semicolon/pipe-separated prior closes jo bhi aapka parser expect karta hai), `india_vix`, `india_vix_prev_close`, `atm_iv_pct`.


2. **`manual_morning_template.csv` (`2026-12-09` @ `09:28 IST`):** `open_price`, `morning_high`, `morning_low`, `morning_price` (09:28 LTP), `india_vix` (09:28 value), `atm_iv_pct`, `atm_ce_premium`, `atm_pe_premium`, `futures_or_option_volume`.


3. **`eod_bars.csv` & `morning_bars.csv`:** `2026-12-08` ke intraday bars aur `2026-12-09` ke `09:15–09:28 IST` (ya baaki session bars) ke exact OHLC values + `volume` (kyunki Kite spot `INDICES` chart volume plot nahi karta).



*(Tip: Aapke system mein `2026-12-08` ka prior-day `PDH = 26142.05` aur `PDL = 25873.95` aaj subah `LIQ_VWAP` ke `[PRE-MARKET | HISTORY]` log mein record hua tha, lekin `open`/`close` wahan nahi the isliye `manual_eod_template.csv` mein unhe bhi blank hi rakha gaya hai).*
