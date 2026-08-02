# TradingView pe install kaise karein (BTCUSDT ke liye bhi)

Aapke screenshot mein jo **blue price line** thi (`My script` ≈ 63079) woh yeh indicator **nahi** hai.  
Sahi indicator mein **do lines** honi chahiye:

- **Green** = Smart Money / Commercials  
- **Red** = Retail  

Scale **0 se 100** hota hai — kabhi raw BTC price nahi.

## Steps

1. TradingView kholo → neeche **Pine Editor**
2. Naya script banao (purana `My script` delete / replace karo)
3. Repo se poora file paste karo: `indicators/SmartMoneyRetailTrap.pine`
4. **Save** → naam rakho: `Smart Money vs Retail Trap`
5. **Add to chart**
6. Chart: `BINANCE:BTCUSDT` Daily theek hai

## Check

Agar sahi lag gaya ho to:

| Dekho | Sahi | Galat |
|-------|------|-------|
| Pane name | `SM vs Retail` | `My script` |
| Lines | Green + Red | Sirf ek blue |
| Scale | 0–100 | 25,000–125,000 (price) |
| Dashboard | `COT` ya `MODEL` | kuch nahi |

## BTC ke liye

- Mode = **Auto** (default)  
- BTC auto-map hota hai CME Bitcoin COT code `133741` par  
- Agar COT na mile to **Trap Model** chalega — phir bhi green/red trap graph dikhega  

## Trap ka matlab

- Red upar extreme + Green neeche extreme → **Retail trapped LONG**  
- Red neeche extreme + Green upar extreme → **Retail trapped SHORT**  

Yahi aapke reference picture wala concept hai.
