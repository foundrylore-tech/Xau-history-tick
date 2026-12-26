# XAUUSD 1-Minute Historical Tick-Derived OHLCV Data (Oct 2025 – Dec 2026)

Clean 1-minute (`M1`) historical market data for **Spot Gold / US Dollar (`XAUUSD`)** covering **October 1, 2025 through December 24, 2026** (UTC), aggregated directly from verified Dukascopy Bank SA tick-by-tick quotes.

## Overview

- **Instrument:** `XAUUSD` (Spot Gold / US Dollar)
- **Timeframe:** `1m` (`M1`, 1-minute bars)
- **Timezone:** `UTC`
- **Coverage:** `2025-10-01 00:00:00` to `2026-12-24 18:43:00` UTC *(15 months; markets closed Dec 25 for Christmas and Dec 26 for weekend)*
- **Total 1-Minute Bars:** `437,914`
- **Source Ticks Aggregated:** `120,809,422`
- **Price Basis:** Bid price (USD per troy ounce, 3 decimals)
- **Data Sources:** Dukascopy Bank SA historical tick feed via:
  - [`Touhid-HZ/xauusd-tick-data-2025`](https://github.com/Touhid-HZ/xauusd-tick-data-2025) (Oct–Dec 2025)
  - [`Touhid-HZ/xauusd-tick-data-2026`](https://github.com/Touhid-HZ/xauusd-tick-data-2026) (Jan–Dec 23, 2026)
  - [`chijing83105-eng/gold-tick-data`](https://github.com/chijing83105-eng/gold-tick-data) (Dec 24, 2026)

## Repository Structure

```text
Xau-history-tick/
├── README.md
├── DATA_SUMMARY.json
└── data/
    ├── XAUUSD_1m_2025-10_to_2026-12.csv   # Full combined 1-minute dataset (437,914 rows)
    └── monthly/
        ├── XAUUSD_1m_2025-10.csv
        ├── XAUUSD_1m_2025-11.csv
        ├── ...
        └── XAUUSD_1m_2026-12.csv
```

## CSV Schema

| Column | Type | Description | Example |
| --- | --- | --- | --- |
| `timestamp` | `string` | Bar open time in UTC (`YYYY-MM-DD HH:MM:00`) | `2025-10-01 00:00:00` |
| `open` | `float` | First bid price in the 1-minute bar (USD/oz) | `3862.775` |
| `high` | `float` | Highest bid price in the 1-minute bar (USD/oz) | `3863.205` |
| `low` | `float` | Lowest bid price in the 1-minute bar (USD/oz) | `3862.245` |
| `close` | `float` | Last bid price in the 1-minute bar (USD/oz) | `3863.155` |
| `volume` | `int` | Tick count within the minute | `255` |
| `bid_volume` | `float` | Sum of bid liquidity volume (Dukascopy millions of units) | `0.030750` |
| `ask_volume` | `float` | Sum of ask liquidity volume (Dukascopy millions of units) | `0.070970` |
| `avg_spread` | `float` | Mean `(ask - bid)` spread during the minute (USD/oz) | `0.6218` |

## Monthly Breakdown

| Month | File | Bars (`1m`) | Source Ticks | Open | High | Low | Close | Avg Spread |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2025-10` | `data/monthly/XAUUSD_1m_2025-10.csv` | 31,620 | 9,296,611 | 3862.775 | 4381.298 | 3819.095 | 4001.505 | 0.7143 |
| `2025-11` | `data/monthly/XAUUSD_1m_2025-11.csv` | 27,358 | 6,537,897 | 3983.498 | 4244.925 | 3928.475 | 4221.805 | 0.6730 |
| `2025-12` | `data/monthly/XAUUSD_1m_2025-12.csv` | 30,018 | 7,972,543 | 4221.655 | 4549.715 | 4163.458 | 4318.679 | 0.6889 |
| `2026-01` | `data/monthly/XAUUSD_1m_2026-01.csv` | 28,828 | 9,135,062 | 4323.698 | 5596.805 | 4309.618 | 4895.118 | 0.8414 |
| `2026-02` | `data/monthly/XAUUSD_1m_2026-02.csv` | 27,430 | 7,538,317 | 4817.598 | 5280.878 | 4401.038 | 5277.419 | 1.1182 |
| `2026-03` | `data/monthly/XAUUSD_1m_2026-03.csv` | 30,476 | 9,433,371 | 5372.198 | 5418.875 | 4098.275 | 4696.065 | 0.8527 |
| `2026-04` | `data/monthly/XAUUSD_1m_2026-04.csv` | 28,977 | 7,470,570 | 4695.965 | 4889.335 | 4509.875 | 4626.395 | 0.7299 |
| `2026-05` | `data/monthly/XAUUSD_1m_2026-05.csv` | 28,822 | 8,330,127 | 4626.305 | 4773.335 | 4366.048 | 4539.335 | 0.6179 |
| `2026-06` | `data/monthly/XAUUSD_1m_2026-06.csv` | 30,119 | 8,201,406 | 4539.295 | 4545.695 | 3941.528 | 4005.485 | 0.6434 |
| `2026-07` | `data/monthly/XAUUSD_1m_2026-07.csv` | 31,379 | 7,415,841 | 4005.755 | 4202.905 | 3959.485 | 4043.235 | 0.6784 |
| `2026-08` | `data/monthly/XAUUSD_1m_2026-08.csv` | 29,100 | 5,170,563 | 4081.935 | 4696.635 | 4018.915 | 4451.865 | 0.6417 |
| `2026-09` | `data/monthly/XAUUSD_1m_2026-09.csv` | 30,208 | 6,529,992 | 4452.165 | 4510.635 | 4110.585 | 4155.675 | 0.6449 |
| `2026-10` | `data/monthly/XAUUSD_1m_2026-10.csv` | 30,240 | 6,481,114 | 4155.755 | 4225.886 | 3869.984 | 3874.585 | 0.5413 |
| `2026-11` | `data/monthly/XAUUSD_1m_2026-11.csv` | 28,755 | 12,458,106 | 3869.055 | 4148.578 | 3426.405 | 3619.665 | 0.5065 |
| `2026-12` | `data/monthly/XAUUSD_1m_2026-12.csv` | 24,584 | 8,837,902 | 3619.785 | 3854.095 | 3567.695 | 3635.716 | 0.4816 |

## Quick Usage (Python)

```python
import pandas as pd

df = pd.read_csv(
    "data/XAUUSD_1m_2025-10_to_2026-12.csv",
    parse_dates=["timestamp"],
    index_col="timestamp",
)
print(df.head())
```
