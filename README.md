# Elia Wind Power Forecast Pipeline

A small, dependency-light Python pipeline that fetches near real-time wind power forecasts from the Elia Open Data API (Belgium's transmission system operator), reshapes the raw JSON into a tidy table, and returns a forecast pivoted by timestamp and grid region.

## What it does

The pipeline queries Elia dataset **ods086** (Wind power production estimation and forecast on Belgian grid, near real-time), which publishes intraday, day-ahead, and week-ahead wind forecasts updated every quarter-hour.

The output is a table indexed by UTC timestamp in descending order (most recent first), with one column per Belgian grid region: **Federal** (offshore North Sea capacity), **Flanders**, and **Wallonia**. All forecast values are in MW.

## How it works

The code is organised as four single-responsibility functions so each stage can be tested and reused on its own.

| Function | Responsibility |
| --- | --- |
| `fetch_records` | Calls the Elia records endpoint with query parameters and returns the raw JSON. |
| `records_to_dataframe` | Extracts the results array and loads it into a pandas DataFrame. |
| `pivot_forecast_table` | Parses timestamps and pivots the long-format data into a wide table (timestamp by region). |
| `get_wind_forecast_table` | Orchestrates the three steps and returns the final table. |

**Request parameters.** The fetch step sends three parameters to the API: a limit that controls how many records are pulled, an order that returns the newest records first, and a filter that restricts results to the Elia grid connection type.

**Reshaping logic.** The raw feed arrives in long format (one row per region per timestamp). The pivot step converts it to wide format using the timestamp as the index, the region as the columns, and the most recent forecast as the values, then sorts by timestamp descending so the latest forecast sits at the top.

## Requirements

Python 3.9 or newer, plus the `requests` and `pandas` libraries.

## Usage

Run the script directly to print the current forecast table, or import the orchestration function into your own code to work with the table as a pandas DataFrame.

## Notes on the data

- **Units:** all values are in MW. Elia notes that it is the user's responsibility to interpret the values accordingly.
- **Timezone:** timestamps are timezone-aware and returned in UTC.
- **Missing values:** some cells may appear as NaN when a region has no published value for a given timestamp. This is expected at the edges of the returned window and should be handled before any aggregation.
- **Refresh rate:** the source dataset updates every quarter-hour, so re-running the pipeline returns fresh forecasts.

## Possible extensions

- Add pagination to pull more than the API's per-request record cap.
- Cache responses locally (SQLite or Parquet) to build a forecast history for backtesting.
- Add validation on the returned columns and a retry or backoff wrapper around the request.
- Schedule the fetch and append results to a rolling store.
- Plot the three regional series or compute a total Belgian wind forecast per timestamp.

## Data source

Elia Open Data Portal, dataset ods086: Wind power production estimation and forecast on Belgian grid (near real-time). See the dataset page at https://opendata.elia.be/explore/dataset/ods086/ for the full schema and licensing terms.
