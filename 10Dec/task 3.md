**Index Smart Premium Copilot (V1.1)** ka step-by-step workflow simple Hinglish mein — aap aur aapke partner milkar easily discuss kar sakte hain ki **Copilot** kya check karega aur **Operator (aap)** manually kya execute karenge.

---

### Core Rule (Golden Principle)

**Copilot sirf analyze aur validate karega; trade lena ya na lena aur Zerodha Kite par order place karna 100% aapke control mein rahega.** Koi auto-order nahi lagega.

---

### Step-by-Step Workflow (Subah Setup se EOD Journal Tak)

#### Phase 1: Session Setup aur Index Selection (Market Open ke baad ~9:15–9:30 AM)

* **Step 1 — Session Initialize karna:**
* Aaj ki date, **NIFTY** aur **SENSEX** ka opening spot, futures price, aur upcoming expiry dates enter karni hain.
* **Smart Index Rule (`DTE >= 2`):** Copilot dono index ka DTE check karega. Jis index ka **sabse kam valid DTE (`>= 2`)** hoga, wahi select hoga (jaise aaj Thursday ko SENSEX `0 DTE` tha isliye reject hoga aur **NIFTY `5 DTE**` select hoga; Monday/Tuesday ko SENSEX `3/2 DTE` select hoga).
* **Risk & Capital Cap Lock:** Aaj ke liye apna **Max 1-Lot Risk** (e.g., `₹1,200`) aur **Max Premium Outlay** (e.g., `₹8,000–₹10,000`) confirm karna hai.


* **Step 2 — Morning Monitoring Contracts Lock karna:**
* Selected index ke opening spot ke hisaab se **ATM strike** nikal kar uske bilkul bagal wale **1 OTM CE** aur **1 OTM PE** lock karne hain:
* Agar **NIFTY** hai (50-pt step): e.g., ATM `25,900` -> **`25950 CE`** aur **`25850 PE`** lock.
* Agar **SENSEX** hai (100-pt step): e.g., ATM `84,400` -> **`84500 CE`** aur **`84300 PE`** lock.


* Ek baar lock hone ke baad poore din ye dono monitoring strikes change nahi honge.



---

#### Phase 2: Midday Setup Hunt (`11:30 AM – 1:30 PM` Manual Window)

* **Step 3 — Underlying Market Direction Check:**
* Kite chart se Spot aur Futures ka current LTP, **VWAP**, **9 EMA**, **26 EMA**, aur **1H structure** (Higher High / Lower Low) update karna hai.
* Copilot batayega ki market **`BULLISH_CONTINUATION`**, **`BEARISH_CONTINUATION`**, ya **`NEUTRAL/CONFLICTING`** hai. Agar Spot aur Futures opposite bol rahe hain ya data purana (stale) hai, toh Copilot **`WAIT`** dikhayega.


* **Step 4 — Dono Fixed Contracts (`CE` aur `PE`) ka Behaviour Update:**
* Locked CE aur PE ka current premium, VWAP, 9/26 EMA, aur volume status daalna hai.
* **Pullback-Rejection Pattern (8 Stages):** Copilot check karega ki kya option premium ne ye sequence poora kiya hai:
1. Pehle ek strong up-move (**Impulse**) aaya,
2. Phir thoda neeche aaya (**Pullback**),
3. Purane support ko test kiya (**Support Test**),
4. Support ke neeche jaane ki koshish fail hui (**Failed Breakdown**),
5. Wapas support aur VWAP/9 EMA ke upar close diya (**Reclaim + Recovery Candle**).


* Agar pattern adhoora hai (jaise sirf sharp V-shape bounce hai bina support reclaim ke), toh Copilot **`WAIT`** bolega aur jaldbazi wali entry rokega.



---

#### Phase 3: Execution Strike Selection & Risk Validation

* **Step 5 — Execution Strike Choose karna:**
* Jab monitoring side confirm ho jaye (e.g., Bearish market mein PE side confirm), tab aap option chain se **`0.25 se 0.60 |Delta|`** ke beech ka koi liquid strike (jaise aaj `NIFTY 25850 PE @ ₹137`) enter karenge.
* Copilot check karega ki **is execution strike ne bhi apna independent pullback-reclaim poora kiya hai ya nahi** (sirf monitoring contract ke bharose entry nahi milegi).


* **Step 6 — Risk, Outlay aur Late-Entry Guard:**
* Aap proposed **Entry Price** (e.g., `₹137`) aur **Structural Stop-Loss** (e.g., `₹121`) daalenge.
* Copilot calculate karega:
* **1-Lot Outlay:** `₹137 × 65 = ₹8,905` (Outlay limit ke andar? PASS)
* **1-Lot Risk:** `(137 - 121) × 65 = ₹1,040` (Max Risk cap ke andar? PASS)
* **Minimum 1:2 RR Target:** `137 + (16 × 2) = ₹169` (Minimum 1:2 available? PASS)
* **Late-Entry Check:** Kya premium already bahut bhaag chuka hai? Agar bhaag chuka hai toh **`REJECT_LATE_ENTRY`**.


* Sab pass hone par dashboard par green **`ENTRY_ELIGIBLE`** aur exact **Entry / Hard SL / +2R Target** dikhega.



---

#### Phase 4: Manual Execution & Trend-Riding (V1.1 Ka Sabse Important Part)

* **Step 7 — Kite par Manual Order + Hard SL:**
* Aap Zerodha Kite par 1-lot buy order lagayenge aur turant Copilot wala **Hard SL (`₹121`)** system mein daal denge.


* **Step 8 — Active Trade Mode (Trend ko Ride Kaise Karein):**
* Entry ke baad Copilot **Trend-Ride Manager** ban jayega taaki aap na jaldi ghabra kar niklein (jaise `₹87.90` par) aur na 0-DTE jaise collapse mein phansein:
* **`+1R` aane tak (`₹137 -> ₹153`):** Chupchaap hold karein jab tak candle **VWAP / 26 EMA** ke upar hai.
* **`+1R` (`₹153`) touch hote hi:** Copilot bolega **`MOVE SL TO BREAKEVEN (₹138)`** — ab trade risk-free hai.
* **`+2R` (`₹169`) par:** Copilot bolega **`LOCK +1R PROFIT (SL -> ₹153)`** aur ab exit rule sirf **9 EMA Trailing** ho jayega — jab tak 3m/5m candle **9 EMA ke neeche close** na de, trend ko poora ride karein (`₹169 -> ₹218+`).





---

#### Phase 5: Session Close & Journal (`3:30 PM` ke baad)

* **Step 9 — Trade & Rejected Signal Record karna:**
* Trade ka actual entry, exit, brokerage, aur P&L save hoga.
* Saath hi jo setups Copilot ne **`REJECT`** kiye, unka reason bhi save hoga — taaki week ke end mein aap aur aapke partner review kar sakein ki kaunse filters ne loss bachaya aur kahan threshold tune karna hai.





---

### Partner ke Saath Discussion ke Liye 3 Quick Points

1. **Daily Max Risk & Outlay:** Ek 1-lot trade mein maximum kitna risk (`₹1,000` ya `₹1,200`) aur kitna capital (`₹8,000` ya `₹10,000`) allow karna hai?
2. **Daily Trade Limit:** Din mein sirf **1 high-conviction trade** (`MAX_TRADES = 1`) rakhna hai ya **2**?
3. **UI Format:** Kya aap dono ke liye ek simple browser dashboard (**Streamlit** local app) banayein jisme left side par inputs aur right side par clean **PASS / WAIT / REJECT** checklist aur **Trend-Ride SL tracker** dikhe?
