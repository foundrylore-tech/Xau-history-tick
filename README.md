# XAUUSD 1-Minute Historical Tick-Derived OHLCV Data (2024–2026)

Clean, organized 1-minute (`M1`) historical market data for **Spot Gold / US Dollar (`XAUUSD`)** covering **January 2024 through December 2026** (UTC), aggregated directly from verified Dukascopy Bank SA tick-by-tick quotes.

## Overview

- **Instrument:** `XAUUSD (Spot Gold / US Dollar)`
- **Timeframe:** `1m (M1)` (1-minute bars)
- **Timezone:** `UTC`
- **Coverage:** `2024-01-01 23:00:00` to `2026-12-24 18:43:00` UTC *(36 months / 3 years)*
- **Total 1-Minute Bars:** `1,059,186`
- **Source Ticks Aggregated:** `224,623,488`
- **Price Range (Bid):** `1984.088` – `5596.805` USD/oz
- **Data Sources:** Dukascopy Bank SA historical tick feed via:
  - [`Touhid-HZ/xauusd-tick-data-2024`](https://github.com/Touhid-HZ/xauusd-tick-data-2024) (Jan–Dec 2024)
  - [`Touhid-HZ/xauusd-tick-data-2025`](https://github.com/Touhid-HZ/xauusd-tick-data-2025) (Jan–Dec 2025)
  - [`Touhid-HZ/xauusd-tick-data-2026`](https://github.com/Touhid-HZ/xauusd-tick-data-2026) (Jan–Dec 23, 2026)
  - [`chijing83105-eng/gold-tick-data`](https://github.com/chijing83105-eng/gold-tick-data) (Dec 24, 2026)

## Repository Structure

```text
Xau-history-tick/
├── README.md
├── DATA_SUMMARY.json
└── data/
    ├── XAUUSD_1m_2024-01_to_2026-12.csv.gz   # Full 3-year merged dataset (1,059,186 rows)
    ├── yearly/
    │   ├── XAUUSD_1m_2024.csv               # Full year 2024 (355,893 rows)
    │   ├── XAUUSD_1m_2025.csv               # Full year 2025 (354,375 rows)
    │   └── XAUUSD_1m_2026.csv               # Full year 2026 (348,918 rows)
    └── monthly/
        ├── 2024/                            # XAUUSD_1m_2024-01.csv .. 2024-12.csv
        ├── 2025/                            # XAUUSD_1m_2025-01.csv .. 2025-12.csv
        └── 2026/                            # XAUUSD_1m_2026-01.csv .. 2026-12.csv
```

## CSV Schema

| Column | Type | Description | Example |
| --- | --- | --- | --- |
| `timestamp` | `string` | Bar open time in UTC (`YYYY-MM-DD HH:MM:00`) | `2024-01-01 23:00:00` |
| `open` | `float` | First bid price in the 1-minute bar (USD/oz) | `2062.598` |
| `high` | `float` | Highest bid price in the 1-minute bar (USD/oz) | `2064.525` |
| `low` | `float` | Lowest bid price in the 1-minute bar (USD/oz) | `2062.405` |
| `close` | `float` | Last bid price in the 1-minute bar (USD/oz) | `2064.235` |
| `volume` | `int` | Tick count within the minute | `71` |
| `bid_volume` | `float` | Sum of bid liquidity volume (Dukascopy millions of units) | `0.031540` |
| `ask_volume` | `float` | Sum of ask liquidity volume (Dukascopy millions of units) | `0.031090` |
| `avg_spread` | `float` | Mean `(ask - bid)` spread during the minute (USD/oz) | `1.5649` |

## Yearly Summary

| Year | File | Bars (`1m`) | Source Ticks | Open | High | Low | Close | Avg Spread |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2024` | `data/yearly/XAUUSD_1m_2024.csv` | 355,893 | 56,217,145 | 2062.598 | 2790.005 | 1984.088 | 2624.255 | 0.3897 |
| `2025` | `data/yearly/XAUUSD_1m_2025.csv` | 354,375 | 71,403,972 | 2625.098 | 4549.715 | 2614.365 | 4318.679 | 0.6345 |
| `2026` | `data/yearly/XAUUSD_1m_2026.csv` | 348,918 | 97,002,371 | 4323.698 | 5596.805 | 3426.405 | 3635.716 | 0.6873 |

## Monthly Breakdown

| Month | File | Bars (`1m`) | Source Ticks | Open | High | Low | Close | Avg Spread |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2024-01` | `data/monthly/2024/XAUUSD_1m_2024-01.csv` | 30,268 | 3,059,497 | 2062.598 | 2078.825 | 2001.755 | 2039.825 | 0.3303 |
| `2024-02` | `data/monthly/2024/XAUUSD_1m_2024-02.csv` | 28,808 | 2,126,396 | 2039.855 | 2065.348 | 1984.088 | 2044.185 | 0.3296 |
| `2024-03` | `data/monthly/2024/XAUUSD_1m_2024-03.csv` | 27,649 | 2,733,576 | 2044.165 | 2247.265 | 2038.915 | 2245.885 | 0.3375 |
| `2024-04` | `data/monthly/2024/XAUUSD_1m_2024-04.csv` | 30,359 | 5,252,627 | 2245.935 | 2431.385 | 2228.395 | 2291.265 | 0.3766 |
| `2024-05` | `data/monthly/2024/XAUUSD_1m_2024-05.csv` | 31,463 | 5,054,706 | 2291.185 | 2449.985 | 2277.165 | 2326.995 | 0.3907 |
| `2024-06` | `data/monthly/2024/XAUUSD_1m_2024-06.csv` | 27,567 | 4,639,089 | 2327.425 | 2387.595 | 2286.628 | 2324.825 | 0.3890 |
| `2024-07` | `data/monthly/2024/XAUUSD_1m_2024-07.csv` | 31,587 | 5,651,582 | 2324.815 | 2483.548 | 2318.395 | 2445.638 | 0.3850 |
| `2024-08` | `data/monthly/2024/XAUUSD_1m_2024-08.csv` | 30,240 | 5,987,622 | 2445.615 | 2531.558 | 2364.164 | 2502.925 | 0.3957 |
| `2024-09` | `data/monthly/2024/XAUUSD_1m_2024-09.csv` | 28,945 | 5,121,630 | 2502.435 | 2685.405 | 2471.718 | 2635.595 | 0.3963 |
| `2024-10` | `data/monthly/2024/XAUUSD_1m_2024-10.csv` | 31,671 | 5,562,067 | 2635.595 | 2790.005 | 2601.734 | 2746.545 | 0.3927 |
| `2024-11` | `data/monthly/2024/XAUUSD_1m_2024-11.csv` | 28,572 | 5,938,280 | 2746.545 | 2762.048 | 2536.664 | 2649.945 | 0.3944 |
| `2024-12` | `data/monthly/2024/XAUUSD_1m_2024-12.csv` | 28,764 | 5,090,073 | 2653.075 | 2725.675 | 2582.264 | 2624.255 | 0.4743 |
| `2025-01` | `data/monthly/2025/XAUUSD_1m_2025-01.csv` | 30,197 | 5,798,226 | 2625.098 | 2816.935 | 2614.365 | 2798.085 | 0.5246 |
| `2025-02` | `data/monthly/2025/XAUUSD_1m_2025-02.csv` | 27,440 | 5,815,774 | 2793.987 | 2956.035 | 2771.885 | 2856.998 | 0.5555 |
| `2025-03` | `data/monthly/2025/XAUUSD_1m_2025-03.csv` | 29,073 | 5,394,235 | 2855.205 | 3127.825 | 2855.075 | 3120.348 | 0.5433 |
| `2025-04` | `data/monthly/2025/XAUUSD_1m_2025-04.csv` | 28,954 | 6,162,648 | 3120.265 | 3499.915 | 2956.125 | 3272.545 | 0.6967 |
| `2025-05` | `data/monthly/2025/XAUUSD_1m_2025-05.csv` | 30,087 | 5,325,454 | 3272.575 | 3437.655 | 3120.205 | 3288.865 | 0.7294 |
| `2025-06` | `data/monthly/2025/XAUUSD_1m_2025-06.csv` | 28,949 | 4,752,206 | 3298.375 | 3451.085 | 3244.925 | 3312.298 | 0.6072 |
| `2025-07` | `data/monthly/2025/XAUUSD_1m_2025-07.csv` | 31,499 | 4,192,283 | 3312.249 | 3438.655 | 3267.955 | 3288.355 | 0.5666 |
| `2025-08` | `data/monthly/2025/XAUUSD_1m_2025-08.csv` | 28,971 | 4,332,294 | 3288.375 | 3453.565 | 3281.435 | 3447.685 | 0.5981 |
| `2025-09` | `data/monthly/2025/XAUUSD_1m_2025-09.csv` | 30,209 | 5,823,801 | 3447.685 | 3871.505 | 3436.548 | 3862.765 | 0.6075 |
| `2025-10` | `data/monthly/2025/XAUUSD_1m_2025-10.csv` | 31,620 | 9,296,611 | 3862.775 | 4381.298 | 3819.095 | 4001.505 | 0.7143 |
| `2025-11` | `data/monthly/2025/XAUUSD_1m_2025-11.csv` | 27,358 | 6,537,897 | 3983.498 | 4244.925 | 3928.475 | 4221.805 | 0.6730 |
| `2025-12` | `data/monthly/2025/XAUUSD_1m_2025-12.csv` | 30,018 | 7,972,543 | 4221.655 | 4549.715 | 4163.458 | 4318.679 | 0.6889 |
| `2026-01` | `data/monthly/2026/XAUUSD_1m_2026-01.csv` | 28,828 | 9,135,062 | 4323.698 | 5596.805 | 4309.618 | 4895.118 | 0.8414 |
| `2026-02` | `data/monthly/2026/XAUUSD_1m_2026-02.csv` | 27,430 | 7,538,317 | 4817.598 | 5280.878 | 4401.038 | 5277.419 | 1.1182 |
| `2026-03` | `data/monthly/2026/XAUUSD_1m_2026-03.csv` | 30,476 | 9,433,371 | 5372.198 | 5418.875 | 4098.275 | 4696.065 | 0.8527 |
| `2026-04` | `data/monthly/2026/XAUUSD_1m_2026-04.csv` | 28,977 | 7,470,570 | 4695.965 | 4889.335 | 4509.875 | 4626.395 | 0.7299 |
| `2026-05` | `data/monthly/2026/XAUUSD_1m_2026-05.csv` | 28,822 | 8,330,127 | 4626.305 | 4773.335 | 4366.048 | 4539.335 | 0.6179 |
| `2026-06` | `data/monthly/2026/XAUUSD_1m_2026-06.csv` | 30,119 | 8,201,406 | 4539.295 | 4545.695 | 3941.528 | 4005.485 | 0.6434 |
| `2026-07` | `data/monthly/2026/XAUUSD_1m_2026-07.csv` | 31,379 | 7,415,841 | 4005.755 | 4202.905 | 3959.485 | 4043.235 | 0.6784 |
| `2026-08` | `data/monthly/2026/XAUUSD_1m_2026-08.csv` | 29,100 | 5,170,563 | 4081.935 | 4696.635 | 4018.915 | 4451.865 | 0.6417 |
| `2026-09` | `data/monthly/2026/XAUUSD_1m_2026-09.csv` | 30,208 | 6,529,992 | 4452.165 | 4510.635 | 4110.585 | 4155.675 | 0.6449 |
| `2026-10` | `data/monthly/2026/XAUUSD_1m_2026-10.csv` | 30,240 | 6,481,114 | 4155.755 | 4225.886 | 3869.984 | 3874.585 | 0.5413 |
| `2026-11` | `data/monthly/2026/XAUUSD_1m_2026-11.csv` | 28,755 | 12,458,106 | 3869.055 | 4148.578 | 3426.405 | 3619.665 | 0.5065 |
| `2026-12` | `data/monthly/2026/XAUUSD_1m_2026-12.csv` | 24,584 | 8,837,902 | 3619.785 | 3854.095 | 3567.695 | 3635.716 | 0.4816 |

## Quick Usage (Python)

```python
import pandas as pd

# Load full 2024-2026 dataset directly from compressed CSV
df = pd.read_csv(
    "data/XAUUSD_1m_2024-01_to_2026-12.csv.gz",
    parse_dates=["timestamp"],
    index_col="timestamp",
)
print(df.head())
```
