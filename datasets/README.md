# Data acquisition

The raw flight files are ~450 MB in total and are not committed to this repository. The weather
files and the stratified modelling sample are committed, since they are small.

## What is in this repo

| Path | Committed | Approx. size | Notes |
|---|---|---|---|
| `weather/*.csv` | Yes | ~5 MB | 61,222 hourly ASOS observations, 6 airports, 2024 |
| `flights_2024_*.csv` | **No** | ~438 MB | Must be downloaded, see below |

## 1. Flight data (Bureau of Transportation Statistics)

Source: [TranStats - Reporting Carrier On-Time Performance (1987-present)](https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ&QO_fu146_anzr=b0-gvzr)

Download one file per month for 2024 (12 files), selecting exactly these fields:

```
DAY_OF_WEEK, FL_DATE, OP_UNIQUE_CARRIER, ORIGIN, DEST,
CRS_DEP_TIME, DEP_DELAY, ARR_DELAY, CANCELLED, DIVERTED, WEATHER_DELAY
```

Notes on using the download page:

- Set **Filter Year** and **Filter Period** to one month at a time.
- The field checkboxes are grouped into sections (Time Period, Airline, Origin, Destination,
  Departure Performance, Arrival Performance, Cancellations and Diversions, Cause of Delay). The
  eleven fields above are spread across those groups. Leave everything else unticked.
- The exported CSV uses these underscore names verbatim as its headers, so no renaming is needed.

Unzip each download and rename to the pattern the notebook expects:

```
datasets/flights_2024_01.csv
datasets/flights_2024_02.csv
...
datasets/flights_2024_12.csv
```

Note: BTS exports include a trailing comma on each row, which pandas reads as an unnamed empty
column. It is harmless here because the notebook selects columns by name.

## 2. Weather data (Iowa Environmental Mesonet ASOS)

Source: [IEM ASOS-AWOS-METAR Data Download](https://mesonet.agron.iastate.edu/request/download.phtml)

Already committed under `weather/`. To regenerate: request stations ATL, ORD, DEN, PHX, BOS, SEA
for 2024-01-01 to 2024-12-31, with timestamps **in UTC**, one file per station, and these variables:

```
tmpc, dwpc, sknt, p01m, vsby, gust,
skyc1-skyc4, skyl1-skyl4, wxcodes,
peak_wind_gust, peak_wind_drct, peak_wind_time
```

Missing values are represented as `M` in IEM exports; the notebook converts these to `NaN`.

Save as `datasets/weather/<STATION>_weather_2024.csv`.

## 3. Verifying the ingest

The notebook's first validation cell checks that every monthly file contains the expected number of
distinct days (including 29 for February 2024). If any month reports "Missing days", re-download
that file before proceeding.
