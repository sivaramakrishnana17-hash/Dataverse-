[README.md.md](https://github.com/user-attachments/files/36142854/README.md.md)
# CivicLine -- Public Service Request Analysis

CivicLine is a Python-based data analysis script for examining public
service requests. It cleans and validates a request dataset, calculates
sample-weighted performance metrics, produces grouped CSV reports,
generates charts, and prints a summary of overall request volume and
closure performance.

## Features

-   **Data validation:** Checks that all required columns are present
    and reports missing values and selected data-quality issues.
-   **Data cleaning:** Parses date and numeric fields, standardizes
    categorical values, fills missing sample weights with `1`, and
    removes duplicate records using `Unique Key`.
-   **Weighted analysis:** Uses `Sample Weight` to estimate request
    volume, closed requests, requests not closed, and closure rates.
-   **Performance breakdowns:** Summarizes metrics by agency, borough,
    complaint type, reporting channel, borough/channel combination,
    agency/complaint combination, community board, and ZIP code.
-   **Trend and pressure analysis:** Creates daily request trends and
    identifies high-volume/low-closure complaint types and borough
    pressure points.
-   **Visualizations:** Saves horizontal bar charts, a
    complaint-volume-versus-closure scatter plot, and a daily request
    trend line chart.
-   **Console summary:** Prints overall weighted request volume,
    estimated closed requests, closure rate, resolution-time statistics,
    and selected performance tables.

## Requirements

-   Python 3.9 or later
-   pandas
-   NumPy
-   Matplotlib

## Installation

Clone or download this project, then install the dependencies:

``` bash
python -m pip install pandas numpy matplotlib
```

## Input dataset

The script expects a CSV file containing the following columns:

  Column                 Purpose
  ---------------------- ------------------------------------------------
  `Unique Key`           Unique identifier used for duplicate removal
  `Created Date`         Request creation date
  `Closed Date`          Request closure date
  `Resolution Hours`     Time taken to resolve a request, in hours
  `Agency`               Responsible agency
  `Complaint Type`       Request or complaint category
  `Descriptor`           More detailed complaint description
  `Location Type`        Type of location
  `Borough`              Borough associated with the request
  `Zip Code`             ZIP code associated with the request
  `Community Board`      Community board associated with the request
  `Latitude`             Geographic latitude
  `Longitude`            Geographic longitude
  `Channel`              Channel through which the request was reported
  `Status`               Current request status
  `Resolution Summary`   Summary of the resolution
  `Sample Weight`        Weight used to estimate request counts

The script currently reads the dataset from this Google Colab/Drive
path:

``` python
df = pd.read_csv("/content/drive/MyDrive/IIT Madras/dataverse_r2_oct2026.csv")
```

Update that path to the location of your CSV file before running the
script outside the original Colab environment. For example:

``` python
df = pd.read_csv("data/dataverse_r2_oct2026.csv")
```

The script raises a `ValueError` if any required column is absent.

## How to run

Run the script from a terminal:

``` bash
python dataverse.py
```

If you are using Google Colab, mount Google Drive first and ensure the
CSV exists at the path configured in the script.

The script creates the output directory automatically if it does not
already exist.

## Data processing and metric definitions

1.  The `Created Date` and `Closed Date` fields are parsed as dates.
    `Resolution Hours` and `Sample Weight` are converted to numeric
    values.

2.  Invalid date and resolution-hour values become missing values.
    Missing or invalid sample weights are replaced with `1`.

3.  Duplicate rows are removed by `Unique Key`, keeping the first
    occurrence.

4.  Categorical fields are converted to pandas string values, whitespace
    is stripped, and empty strings are treated as missing.

5.  A request is considered closed when `Status` equals `Closed`.

6.  Weighted request counts are calculated by summing `Sample Weight`.
    Weighted closed and not-closed counts are calculated using the
    request status.

7.  The weighted closure rate is:

    `Weighted Closed / Weighted Requests * 100`

8.  Mean and median resolution hours are calculated for closed records
    with a non-missing `Resolution Hours` value. These resolution-time
    statistics are not sample-weighted.

Some grouped reports apply minimum weighted-request thresholds to focus
on groups with sufficient volume.

## Generated outputs

All generated files are saved in the `civicline_outputs/` directory.

### CSV reports

  ------------------------------------------------------------------------------
  File                                       Description
  ------------------------------------------ -----------------------------------
  `data_quality.csv`                         Missing-value counts and
                                             percentages for each column
  csv file link: https://drive.google.com/file/d/1efu4Fd3Kl4Vw8lhUjAwTT8_7TfGxZCyc/view?usp=sharing

  `status_counts_raw.csv`                    Raw row counts by status
  csv file link: https://drive.google.com/file/d/1mJtATJgB7sW9T6ccZi6kR1O22nAcqFJE/view?usp=sharing

  `validation_checks.csv`                    Results of the script's validation
                                             checks
  csv file link: https://drive.google.com/file/d/1KnuYc8ok_wGrQP5ETlr7aYxZxYxP0Dbn/view?usp=sharing
  `agency_performance.csv`                   Weighted request and closure
                                             metrics by agency
  csv file link: https://drive.google.com/file/d/1DirLY2Di3O-9sg6jYHXIXqunjsYOMXHg/view?usp=sharing
  `borough_performance.csv`                  Weighted request and closure
                                             metrics by borough
  csv file link: https://drive.google.com/file/d/10eOZG_8fKhsXzdFlluYbV54IDhNKMMnA/view?usp=sharing
  `complaint_performance.csv`                Metrics by complaint type (minimum
                                             weighted volume: 500)
  csv file link: https://drive.google.com/file/d/1EvfNSP08mKDahB2fx_sapCkzBxai0vUw/view?usp=sharing
  `channel_performance.csv`                  Metrics by reporting channel
  csv file link: https://drive.google.com/file/d/1o36txayxRT7NPlItMswbTufeiWg81neO/view?usp=sharing
  `borough_channel_performance.csv`          Metrics by borough and channel
                                             (minimum weighted volume: 100)
  csv file link: https://drive.google.com/file/d/1ESUzMx1kekIwM57mSjV8dvLagcW1fZGR/view?usp=sharing
  `agency_complaint_performance.csv`         Metrics by agency and complaint
                                             type (minimum weighted volume: 500)
  csv file link: https://drive.google.com/file/d/1FPlonRicB-1MGw_dR5uxG0XjKpEhNPYB/view?usp=sharing
  `community_board_performance.csv`          Metrics by community board (minimum
                                             weighted volume: 500)
  csv file link: https://drive.google.com/file/d/1KcVR5qhFAvog20YXvE6SPSkviVOi4NXH/view?usp=sharing
  `zip_performance.csv`                      Metrics by ZIP code (minimum
                                             weighted volume: 500)
  csv file link: https://drive.google.com/file/d/1r7U8iTiTOdnfrzuY4EGTuXrnpGV3fU3u/view?usp=sharing
  `status_weighted_distribution.csv`         Weighted request distribution by
                                             status
  csv file link: https://drive.google.com/file/d/1o9w8pnvvrryMZDX0FqMv8hnvq0_fKHc5/view?usp=sharing
  `daily_request_trend.csv`                  Raw and weighted request counts by
                                             creation date
  csv file link: https://drive.google.com/file/d/1JN-NIz7hQzSuCEGy3Cv1dVJse3ZsVLpL/view?usp=sharing
  `high_volume_low_closure_complaints.csv`   Complaint types meeting the
                                             script's high-volume and
                                             low-closure quartile criteria
  csv file link: https://drive.google.com/file/d/1VOcIYQ80Ahu0iiEUBmUdzfZeg-0zNkJD/view?usp=sharing
  `borough_pressure_points.csv`              Borough metrics sorted by weighted
                                             request volume and median
                                             resolution hours
  csv file link: https://drive.google.com/file/d/1m_37hFbUqmakITOj7-1_dQhCj8rMkr2R/view?usp=sharing
  
  ------------------------------------------------------------------------------

Grouped performance reports include raw row counts, weighted requests,
weighted closed requests, weighted not-closed requests, weighted closure
rate, and mean/median resolution hours where available.

### Charts

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `top_complaints_volume.png`         Top complaint types by estimated
                                      weighted request volume
  png link: https://drive.google.com/file/d/1gPUoUTFyEQn7A6wy_QD8qLCMnuZVBOhY/view?usp=sharing
  `agency_closure_rate.png`           Agency weighted closure rates
  png link: https://drive.google.com/file/d/1pspPmnTACTU_hSR1AeLb5MLHcafv0Zf8/view?usp=sharing
  `borough_median_resolution.png`     Median resolution hours by borough
                                      for closed requests
  png link: https://drive.google.com/file/d/1yUJhLtD0V9RXUuL_Im5NXbR4-aPkV9TY/view?usp=sharing
  `channel_volume.png`                Estimated request volume by
                                      reporting channel
  png link: https://drive.google.com/file/d/1Zjzr02CZhZEGqwdLOiJ7msUB9AuTd2bZ/view?usp=sharing
  `complaint_volume_vs_closure.png`   Complaint volume versus weighted
                                      closure rate
  png link: https://drive.google.com/file/d/1CTcgSqtXhDSJtATBt4tuF18IwCMTgRpf/view?usp=sharing
  `daily_request_trend.png`           Daily weighted request intake trend
  png link: https://drive.google.com/file/d/136E0ekQVKTSPGiDdfPdHp6p_yZR-FQTc/view?usp=sharing
  
  -----------------------------------------------------------------------

## Notes and limitations

-   The script is configured for a particular CSV location; change the
    input path when using a different environment or dataset location.
-   `Sample Weight` is used for request-volume and closure-rate
    estimates. Resolution-time averages and medians are calculated from
    the available closed records without applying sample weights.
-   Missing `Sample Weight` values are assigned a weight of `1`, as
    implemented in the script.
-   Duplicate handling keeps the first row for each `Unique Key`.
-   The high-volume/low-closure classification uses the 75th percentile
    of weighted complaint volume and the 25th percentile of weighted
    closure rate within the complaint-performance results.
-   The daily chart title is hard-coded as "October 2026"; update it if
    the input dataset covers a different period.
-   The script produces CSV reports and PNG charts; it does not create a
    web dashboard.

## Project structure

``` text
.
├── dataverse.py
└── civicline_outputs/
    ├── *.csv
    └── *.png
```

## License

No license is specified in the supplied code. Add a license file if you
intend to distribute or reuse this project publicly.
