# City Bike-Share Analysis

## Overview

This project explores a fictional city's bike-share trip records to understand how the service is used. The analysis examines trip duration, rider type, starting hours, bike type, and popular stations.

The dataset is synthetic and was created for learning and portfolio purposes. It does not describe a real bike-share operator.

## Project objectives

- Clean and validate trip records.
- Calculate average trip duration and rider totals.
- Compare member and casual rider activity.
- Explore usage patterns by starting hour.
- Identify the most frequently used starting stations.
- Compare classic and electric bike usage.
- Export a cleaned dataset and visualizations.

## Technologies

- Python
- pandas
- matplotlib
- unittest

## Project structure

```text
city_bike_share_analysis/
├── data/
│   └── bike_trips.csv
├── src/
│   └── bike_share_analysis.py
├── tests/
│   └── test_bike_share_analysis.py
├── outputs/
├── requirements.txt
└── README.md
```

## Analysis workflow

1. Load the trip dataset from CSV.
2. Standardize text fields and parse timestamps.
3. Remove incomplete and duplicate records.
4. Calculate trip duration and remove records outside the accepted duration range.
5. Create time-based features such as starting hour, weekday, and ride date.
6. Calculate summary metrics.
7. Generate charts and export the cleaned dataset.
8. Run automated tests to verify data integrity.

## Main metrics

- Total rides analyzed
- Average trip duration
- Number of member and casual rides
- Percentage of rides made with electric bikes
- Number of unique starting stations

## Generated outputs

Running the analysis creates these files in `outputs/`:

- `cleaned_bike_trips.csv`
- `trips_by_hour.png`
- `trips_by_rider_type.png`
- `popular_start_stations.png`

## How to run

Install the dependencies:

```bash
pip install -r requirements.txt
```

Run the analysis from the project root:

```bash
python src/bike_share_analysis.py
```

Run the automated tests:

```bash
python -m unittest discover -s tests -v
```

## Data quality rules

The pipeline removes records with missing required fields and duplicate ride IDs. Trip durations must be greater than zero and no longer than 180 minutes. Rider and bike categories are restricted to the values documented in the analysis code.

## Possible improvements

- Analyze seasonal patterns using a full year of data.
- Add station coordinates and geographic visualizations.
- Calculate ride demand by weekday and month.
- Compare trip duration across rider and bike categories.
- Build an interactive dashboard for operational monitoring.
