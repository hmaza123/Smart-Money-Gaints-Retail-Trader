# How Smart Money Traps Retail Traders

## The two lines

| Line | Color | COT group | Who they are |
|------|-------|-----------|--------------|
| **Smart Money** | Green | Commercials | Producers, hedgers, institutions hedging real business risk |
| **Retail** | Red | Nonreportable positions | Small traders below the CFTC reporting threshold |

Both lines are plotted as a **0–100 index** of their net futures positioning over a lookback window (default 52 weeks). High = historically net-long vs that window. Low = historically net-short.

## What a trap looks like

A trap is **extreme divergence** between the two camps:

1. **Bearish trap (retail trapped long)**  
   - Red retail line spikes into the **upper** extreme zone  
   - Green smart-money line collapses into the **lower** extreme zone  
   - Retail is crowded long while commercials are heavily short / hedging the other way  
   - Often appears near market tops or before sharp selloffs  

2. **Bullish trap (retail trapped short)**  
   - Red retail line sits in the **lower** extreme zone  
   - Green smart-money line sits in the **upper** extreme zone  
   - Retail is crowded short while commercials are accumulating  
   - Often appears near market bottoms  

This matches the classic screenshot pattern: retail rockets up while commercials dump — the crowd is on the wrong side.

## Why this happens

- Commercials hedge and position with longer horizons and better information about physical/supply demand.
- Retail tends to chase recent price (FOMO at highs, panic at lows).
- When retail positioning is one-sided at a multi-month extreme **and** commercials are on the opposite extreme, the crowd is vulnerable to a squeeze or reversal.

## How to use it in the real market

1. Prefer **futures** charts with CFTC coverage (`GC1!`, `ES1!`, `CL1!`, `6E1!`, etc.), or FX pairs that map to a currency future (`EURUSD` → Euro FX).
2. Treat traps as **context**, not standalone entries. Confirm with:
   - Market structure (break of structure / key level)
   - Momentum failure or divergence on price
   - Higher-timeframe trend
3. Weekly COT is published **Fridays** (positions as of Tuesday). The indicator updates weekly; do not expect intraday COT changes.
4. If the symbol has no COT mapping, the script falls back to a **synthetic proxy** (labeled `SYN` on the dashboard). Prefer COT mode for real positioning.

## Recommended defaults

- Index lookback: **52** weeks (try 26 for faster turns)
- Upper extreme: **80**
- Lower extreme: **20**
- Best timeframes on chart: **Daily** or **Weekly** (COT itself is weekly)
