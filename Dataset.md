
## Schema

The data is essentially a single massive table, regardless of how it is encoded
or partitioned, in whatever file format. The columns included are detailed in
the following tables.

There are 18 features from more 26 thousand weather stations over the nearly
century of recorded history, totaling nearly 3 _billion_ data points.

**Table 1:** Weather variables provided by the dataset.

| Column   | Description                  | Precision | Missing | Engineering Units |
|:---------|:-----------------------------|:----------|--------:|:------------------|
| `TEMP`   | mean temperature             |  0.1      | 9999.9  | Fahrenheit        |
| `DEWP`   | mean dew point               |  0.1      | 9999.9  | Fahrenheit        |
| `SLP`    | mean sea level pressure      |  0.1      | 9999.9  | mbar              |
| `STP`    | mean station pressure        |  0.1      | 9999.9  | mbar              |
| `VISIB`  | mean visibility              |  0.1      |  999.9  | miles             |
| `WDSP`   | mean wind speed              |  0.1      |  999.9  | knots             |
| `MXSPD`  | maximum sustained wind speed |  0.1      |  999.9  | knots             |
| `GUST`   | maximum wind gust            |  0.1      |  999.9  | knots             |
| `MAX`    | maximum temperature          |  0.1      | 9999.9  | Fahrenheit        |
| `MIN`    | minimum temperature          |  0.1      | 9999.9  | Fahrenheit        |
| `PRCP`   | precipitation amount         |  0.01     |   99.99 | inches            |
| `SNDP`   | snow depth                   |  0.1      |  999.9  | inches            |
| `FRSHTT` | weather event indicator      |           |         |                   |

All 9's in a field (e.g., 99.99 for PRCP) indicates no report or insufficient data.

Indicators for occurrence of: Fog, Rain or Drizzle, Snow or Ice Pellets, Hail,
Thunder, Tornado/Funnel are included as such:

- Fog ('F' - 1st digit).
- Rain or Drizzle ('R' - 2nd digit).
- Snow or Ice Pellets ('S' - 3rd digit).
- Hail ('H' - 4th digit).
- Thunder ('T' - 5th digit).
- Tornado or Funnel Cloud ('T' - 6th digit).

<br>

**Table 2:** Additional indicators provided in the dataset.

| Column             | Description                                                        |
|:-------------------|:-------------------------------------------------------------------|
| `TEMP_ATTRIBUTES`  | Number of observations used in calculating mean temperature        |
| `DEWP_ATTRIBUTES`  | Number of observations used in calculating mean dew point          |
| `SLP_ATTRIBUTES`   | Number of observations used in calculating mean sea level pressure |
| `STP_ATTRIBUTES`   | Number of observations used in calculating mean station pressure   |
| `VISIB_ATTRIBUTES` | Number of observations used in calculating mean visibility         |
| `WDSP_ATTRIBUTES`  | Number of observations used in calculating mean wind speed         |
| `MAX_ATTRIBUTES`   | Categorical indicator on maximum temperature (1)                   |
| `MIN_ATTRIBUTES`   | Categorical indicator on minimum temperature (2)                   |
| `PRCP_ATTRIBUTES`  | Categorical indicator on precipitation (3)                         |

1. Blank indicates maximum temperature was taken from the explicit maximum temperature report and not from the 'hourly' data, `*` indicates maximum temperature was derived from the hourly data.
2. Blank indicates minimum temperature was taken from the explicit minimum temperature report and not from the 'hourly' data, `*` indicates minimum temperature was derived from the hourly data.
3. Precipitation codes.

    - `A` = 1 report of 6-hour precipitation amount.
    - `B` = Summation of 2 reports of 6-hour precipitation amount.
    - `C` = Summation of 3 reports of 6-hour precipitation amount.
    - `D` = Summation of 4 reports of 6-hour precipitation amount.
    - `E` = 1 report of 12-hour precipitation amount.
    - `F` = Summation of 2 reports of 12-hour precipitation amount.
    - `G` = 1 report of 24-hour precipitation amount.
    - `H` = Station reported '0' as the amount for the day (eg, from 6-hour reports), but also reported at least one occurrence of precipitation in hourly observations. This could indicate a trace occurred, but should be considered as incomplete data for the day.
    - `I` = Station did not report any precipitation data for the day and did not report any occurrences of precipitation in its hourly observations. It's still possible that precipitation occurred but was not reported.

<br>

Each _station_ is associated with an identifier, location and host country information,
precise geographic coordinates, elevation, and a common name.

**Table 4:** Station reference data.

| Column          | Description                                                      |
|:----------------|:-----------------------------------------------------------------|
| `STATION`       | Station identifier (WMO/DATSAV3 possibly combined w/WBAN number) |
| `LATITUDE`      | Decimated degrees (Southern Hemisphere values are negative)      |
| `LONGITUDE`     | Decimated degrees (Western Hemisphere values are negative)       |
| `ELEVATION`     | Meters above sea level                                           |
| `NAME`          | Name of station/airport/military base                            |

<br>

## Data Access

The full archive of data is available online: https://www.ncei.noaa.gov/data/global-summary-of-the-day/archive/

There is a compressed archive (`.tar.gz` file) for each year of data starting in
1929. Each archive when extracted contains a CSV file for each station on record
that year --- 557,876 files in all.

Essentially, if you were to extract all of these files into directories by year,
and literally concatonate them (taking care to deal with headers) it would
represent the full table.

<br>

---

Previous: **[Overview](Overview)** &nbsp; | &nbsp;
Next: **[Challenge](Challenge)**
