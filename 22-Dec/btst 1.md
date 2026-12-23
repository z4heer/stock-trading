Attachment ke TradingView **S&P BSE Sensex Index Stock Heatmap** (`Change 1h, %`) ke hisaab se green / positive momentum wale **BTST verification candidates** ye hain (strongest se descending order mein):

### Comma-Separated List (Copy-Paste Ready for BTST Tab)

```text
HDFCBANK,ICICIBANK,ITC,KOTAKBANK,SHRIRAMFIN,BHARTIARTL,SBIN,RELIANCE,MARUTI,HCLTECH,ADANIPORTS,BAJFINANCE,ULTRACEMCO,TCS

```

*(Note: Heatmap par `Change 1h, %` laga hai — ye sirf intraday short-term strength dikhata hai. Inhe **BTST** tab ke 5-gate evaluator se verify karna zaroori hai, jisme `CNC` product, gross gain `>= +1.2%` or `>= +1.2R` with positive net after delivery friction + `₹15.93` DP, close-in-range `<= 0.25`, index regime `<= 0.35`, aur VIX/event/feed hygiene check hota hai.)*

### Screenshot se Nikle Strongest Positive Movers (`Change 1h, %`)

* **Finance:** `HDFCBANK` (`+0.36%`), `ICICIBANK` (`+0.36%`), `KOTAKBANK` (`+0.29%`), `SHRIRAMFIN` (`+0.29%`), `SBIN` (`+0.19%`), `BAJFINANCE` (`+0.13%`)
* **Consumer Non-Durables:** `ITC` (`+0.36%`)
* **Communications:** `BHARTIARTL` (`+0.20%`)
* **Energy Minerals:** `RELIANCE` (`+0.18%`)
* **Consumer Durables:** `MARUTI` (`+0.17%`), `M_M` (`+0.07%`) — *(agar `M&M` bhi check karna ho toh add kar sakte hain)*
* **Tech / Transport / Cement:** `HCLTECH` (`+0.16%`), `ADANIPORTS` (`+0.16%`), `ULTRACEMCO` (`+0.11%`), `TCS` (`+0.10%`)

### Next Step (`15:05–15:15 IST` BTST Window)

1. **BTST** tab par upar wali comma-separated list paste kijiye.
2. **`Allow Outside Window (Dry Run)`** ko uncheck kijiye.
3. **`Auto-fetch before Gate Check`** ON rakh kar **`Run BTST Gate Check`** click kijiye.
4. Sirf **`PROMOTE_TO_BTST`** wale candidates ko hi paper `CNC` ledger (`logs/btst_paper_state.json`) mein promote kijiyega.
