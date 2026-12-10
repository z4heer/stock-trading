Is rule ka main purpose hai **trade ko "scalp" se "trend-runner" mein convert karna** — jismein aapka profit bhi safe rahe aur bada move bhi miss na ho. Aaj ke `NIFTY 25850 PE` chart (`₹137 -> ₹218+`) ke example se isko 3 simple parts mein samajhte hain:

---

### 1. Math & Logic Breakdown (`Entry ₹137` | `Hard SL ₹121`)

* **Initial Risk (`1R`):** `₹137 - ₹121 = ₹16` per unit (`₹16 × 65 qty = ₹1,040` total risk).
* **`+1R` Level (`₹137 + ₹16 = ₹153`):** Jab option `₹153` touch karta hai, tab aap SL ko cost-to-cost (`₹138`) par laate hain — matlab ab loss zero hai.
* **`+2R` Level (`₹137 + ₹32 = ₹169`):** Jab premium `₹169` (`+₹32/pt` ya `+₹2,080` profit) cross karta hai, tab **two-layer protection** activate hoti hai:
1. **Floor Lock (`SL -> ₹153`):** Broker terminal mein apna SL `₹138` se badha kar **`₹153`** (`+1R` = `+₹1,040` profit) par shift kar dein. Agar market achanak reverse bhi ho jaye, toh kam se kam `+1R` profit account mein lock rahega.
2. **Dynamic 9 EMA Trailing Mode ON:** Ab koi fixed target limit order (jaise `₹170` par sell limit) nahi rakhna hai — balki **9 EMA** ko apna trailing guard banana hai.



---

### 2. "Closed Candle Below 9 EMA" Rule Kaise Kaam Karta Hai?

Strong trend mein option premium bar-bar 9 EMA (aapke chart ki green line) ko touch karta hai, neeche wick maarta hai, aur phir wapas upar bhaagta hai.

* **Intrabar Wick par Exit NAHI Karna Hai:** Agar 3m ya 5m candle chalti hui (forming) 9 EMA ke neeche dip kare, toh panic mein exit nahi karna hai — jab tak **candle poori close** na ho jaye.
* **Exit Trigger Kab Milega:** Jab koi poori **3m ya 5m candle 9 EMA ke neeche close de** (aur aap chahein toh safety ke liye us red candle ke low ke 1–2 point neeche exit rakhein).
* **Aaj ke `NIFTY 25850 PE` Chart par Kya Hua:**
* `₹169` cross karne ke baad around `13:45–14:30 IST`, price `₹200` tak gaya aur phir ek chhota pullback aaya (`~₹180–₹185` zone).


* Us pullback mein candles ne green **9 EMA** ko touch toh kiya, lekin ek bhi 5m candle **9 EMA ke neeche close nahi hui**.


* Result: Aap `₹169` ya `₹180` par jaldi bahar nahi nikalte, aur poora move **`₹218+`** (`+₹81/pt` = **`+₹5,265`** on 1 lot) tak ride kar paate.





---

### 3. Zerodha Kite par Practical Execution (Do-Order Discipline)

1. **System SL (`₹153` -> Ratchet Up):** Jaise-jaise har nayi 5m/3m candle upar close hoti jaye aur **9 EMA** upar shift ho (e.g., `9 EMA = ₹162`, phir `₹175`, phir `₹192`), aap Kite mein apna **SL-M / SL limit order** manually 9 EMA se `₹2–₹3` neeche trail karte rahein.
2. **Hard Floor Kabhi Neeche Nahi Laana:** Ek baar SL `₹153` (`+1R`) lock ho gaya, toh use kabhi wapas neeche nahi khisakana — sirf upar ki taraf trail karna hai.
3. **Time Cutoff Guard (`15:10 IST`):** Agar 9 EMA ke neeche close na bhi aaye, toh intraday discipline ke hisaab se **`15:10 IST`** ke aas-paas manually position close kar deni hai taaki closing volatility mein profit wapas na jaye.

Kya aap aur aapke partner is trailing timeframe ko **3-minute** par rakhna chahenge (aapke SwingPilot setup ke saath sync rakhne ke liye) ya **5-minute** par?
