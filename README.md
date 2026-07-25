# Flight Arrival Delay Prediction from Airport Weather Conditions

Can weather at the departure airport predict how late a flight arrives? This project merges
~7.08 million US flight records with hourly airport weather observations to find out, and the
honest answer is mostly no.

Weather explains about 5% of the variance in arrival delay (R² = 0.048), and a classifier for
"delayed by 15+ minutes" reaches only ROC AUC = 0.56. Rather than tune toward a better-looking
number, the analysis quantifies what the signal is good for: flights departing in severe weather
are **4.5x more likely** to be significantly delayed (odds ratio 4.48). Weather belongs in
operational risk flagging, not general-purpose delay estimation.

## Results

| Model | Features | RMSE (min) | MAE (min) | R² |
|---|---|---|---|---|
| Mean baseline | — | 31.15 | 20.39 | -0.0001 |
| Median baseline | — | 32.45 | 18.77 | -0.0855 |
| Linear regression | 9 | 30.50 | 19.91 | 0.0412 |
| **Polynomial (degree 2)** | **6 → 27 terms** | **30.39** | **19.84** | **0.0484** |
| Polynomial (degree 3) | 6 → 83 terms | 30.33 | 19.81 | 0.0517 |

Degree 3 posts the higher test R², but 10-fold cross-validation shows it is unstable
(CV mean 0.0278, SD 0.0234) against degree 2 (CV mean 0.0392, SD 0.0096). Degree 2 is selected as the higher test score came from a favourable split, not a better model.

Classification at the 15-minute industry threshold reaches 0.8062 accuracy against a
majority-class baseline of 0.8023, with recall of 0.042. Barely distinguishable from predicting
"on time" for everything, which is itself the finding.

Mean arrival delay by condition: clear 5.60 min, rain 19.46, fog 21.55, snow 47.24,
thunderstorm 62.19, freezing 67.07.

## Data

Two independent public sources, joined on time:

- **Flights**: Bureau of Transportation Statistics On-Time Performance, calendar year 2024
  (7,079,081 rows), filtered to six large-hub origin airports: ATL, ORD, DEN, PHX, BOS, SEA.
- **Weather**: Iowa Environmental Mesonet ASOS hourly observations for the same six airports
  (61,222 rows).

The merge was the main engineering challenge. Flight times are local and stored as HHMM integers;
ASOS timestamps are UTC. Both were converted to UTC and floored to the hour to form a join key,
with DST handled per-airport via `zoneinfo` (Phoenix does not observe it). This achieved a
**99.6% merge rate**, yielding 1,406,470 matched records.

The ASOS `wxcodes` field packs simultaneous phenomena into space-separated tokens with intensity
prefixes (`"RA BR"` = rain and mist, `"+SN"` = heavy snow), which were parsed into binary condition
flags. Modelling used a stratified 50,000-row sample, proportional by airport, which preserves rare
events: thunderstorms (0.61%) and freezing conditions (0.08%) appear within 0.05 percentage points
of their population frequency.

Two exclusions shaped the result. `DEP_DELAY` was dropped despite r = 0.96 with the target: keeping
it produces a high-R² model that answers a trivial question and hides any weather signal.
`WEATHER_DELAY` was dropped as a post-hoc carrier attribution rather than a predictive input.

## Repository

```
.
├── flight_delay_weather_analysis.ipynb   # full analysis
├── datasets/
│   ├── README.md                         # how to obtain the raw data
│   ├── weather/                          # 6 ASOS CSVs (committed)
│   └── flights_2024_01.csv ... _12.csv   # BTS files (not committed)
├── requirements.txt
└── README.md
```

The notebook renders with all outputs on GitHub and can be read without running anything. To
execute it, download the BTS flight files first, see `datasets/README.md` for the exact field
selection. Expect ~438 MB on disk and a few GB of peak memory. Developed on Python 3.12.3.

All data sources are public.

- [BTS On-Time Reporting Carrier Performance](https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr)
- [Iowa Environmental Mesonet ASOS Download](https://mesonet.agron.iastate.edu/request/download.phtml)