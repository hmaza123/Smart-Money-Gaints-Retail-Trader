# Smart Money vs Retail Trader Indicator

TradingView indicator with **two lines** (not price):

- **Green** = Smart Money / Commercials  
- **Red** = Retail traders  

When retail hits one extreme and smart money hits the opposite extreme → **TRAP**.

## Important

Agar chart pe ek blue line dikhe jo BTC price (jaise `63079`) ke barabar ho, to galat script lagi hai.  
Sahi pane ka naam `SM vs Retail` hota hai, scale `0–100`, aur **green + red** dono lines.

Install guide: [docs/INSTALL_TRADINGVIEW.md](docs/INSTALL_TRADINGVIEW.md)

## Install

1. Open TradingView → **Pine Editor**
2. Paste all of [`indicators/SmartMoneyRetailTrap.pine`](indicators/SmartMoneyRetailTrap.pine)
3. Save → **Add to chart**
4. Works on `BTCUSDT`, gold, FX, index futures, etc.

## Modes

| Mode | What it uses |
|------|----------------|
| **Auto** (default) | Real CFTC COT if available (BTC → CME `133741`), else Trap Model |
| **COT Only** | Official Commercials vs Nonreportable retail only |
| **Trap Model Only** | Opposing-flow green/red model on any symbol |

## Trap reading

- **Retail Long Trap**: red ≥ 80 and green ≤ 20  
- **Retail Short Trap**: red ≤ 20 and green ≥ 80  

Confirm with price structure. COT is weekly context, not a standalone entry signal.

## Docs

- [How the trap works](docs/HOW_THE_TRAP_WORKS.md)
- [Install on TradingView](docs/INSTALL_TRADINGVIEW.md)
- [CFTC codes](docs/CFTC_CODES.md)
