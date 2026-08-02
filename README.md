# Smart Money vs Retail Trader Indicator

TradingView Pine Script indicator that plots **Smart Money (Commercials)** in green and **Retail traders** in red — the same commercial-vs-retail trap structure shown in classic COT positioning charts.

## What it shows

- **Green line — Smart Money**: CFTC *Commercial* net-position index (0–100)
- **Red line — Retail**: CFTC *Nonreportable* net-position index (0–100)
- **Extreme zones**: upper / lower bands where positioning is historically stretched
- **Trap markers**: when retail is at one extreme and smart money is at the opposite extreme
- **Dashboard**: live readings, divergence, bias, and whether COT or synthetic data is active

## How smart money traps retail

Retail often chases price into crowded extremes. Commercials frequently sit on the other side. When the red line spikes into the top zone while the green line crashes into the bottom zone (or the reverse), retail is positioned for a potential trap/reversal.

Full explanation: [docs/HOW_THE_TRAP_WORKS.md](docs/HOW_THE_TRAP_WORKS.md)

## Install on TradingView

1. Open [TradingView Pine Editor](https://www.tradingview.com/)
2. Create a new indicator and paste the contents of [`indicators/SmartMoneyRetailTrap.pine`](indicators/SmartMoneyRetailTrap.pine)
3. Click **Save** → **Add to chart**
4. Use a futures root with COT coverage (`GC1!`, `SI1!`, `CL1!`, `ES1!`, `NQ1!`, `6E1!`, …) or an FX pair that maps to a currency future

## Settings that matter

| Input | Suggested | Notes |
|-------|-----------|--------|
| Mode | Auto (COT then Synthetic) | Uses real CFTC data when available |
| COT symbol mapping | Auto / Root | Root on futures; Auto on FX |
| Index lookback | 52 | Williams-style COT Index window |
| Upper / Lower extreme | 80 / 20 | Trap thresholds |
| Manual CFTC code | optional | Force a market, e.g. `088691` gold |

## Alerts

- Bearish Retail Trap — retail extreme long + smart money extreme short
- Bullish Retail Trap — retail extreme short + smart money extreme long
- Smart Money crossed above / below Retail

## Important

- COT is **weekly** official positioning, not tick-by-tick order flow.
- This is a **context / sentiment** tool. Combine with price structure before trading.
- Synthetic mode is only a fallback when no CFTC mapping exists; prefer COT for real-market positioning.
- Not financial advice.

## Files

```
indicators/SmartMoneyRetailTrap.pine   # TradingView indicator
docs/HOW_THE_TRAP_WORKS.md             # Trap logic explained
docs/CFTC_CODES.md                     # Common market → CFTC code map
```
