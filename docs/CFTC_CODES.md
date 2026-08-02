# Common CFTC codes (Legacy COT)

Use these in the indicator’s **Manual CFTC code** field when auto-mapping misses your symbol.

| Market | Root / pair | CFTC code |
|--------|-------------|-----------|
| Bitcoin (CME) | `BTCUSDT`, `BTC1!` | `133741` |
| Ethereum (CME Micro) | `ETHUSDT`, `ETH1!` | `146022` |
| E-mini S&P 500 | `ES1!` | `13874A` |
| E-mini Nasdaq | `NQ1!` | `209742` |
| Gold | `GC1!`, XAU | `088691` |
| Silver | `SI1!`, XAG | `084691` |
| Copper | `HG1!` | `085692` |
| WTI Crude | `CL1!` | `067651` |
| Natural Gas | `NG1!` | `023651` |
| Euro FX | `6E1!`, EURUSD | `099741` |
| Yen | `6J1!`, USDJPY | `097741` |
| Sterling | `6B1!`, GBPUSD | `096742` |
| Aussie | `6A1!`, AUDUSD | `232741` |
| Corn | `ZC1!` | `002602` |
| Soybeans | `ZS1!` | `005602` |
| Wheat | `ZW1!` | `001602` |

Best practice: open the matching **futures continuous contract** (e.g. `GC1!`) so Commercials / Retail COT lines use real CFTC positioning.
