# Fremont Bridge bike counter: analysis and 7-day forecast

Kovai.co Data Science campus drive task. The data is the hourly Seattle Fremont Bridge bicycle and scooter counter, analysed from 1 Jan 2023 to 30 Nov 2026.

- **Task 1:** explore the data, handle missing values, and report insights.
- **Task 2:** forecast the daily Total for 1-7 Dec 2026 and compare it with a seasonal naive baseline (same weekday last week).
- **Optional task:** an hourly forecast for the same week.

## Files

| File | What it is |
| --- | --- |
| `01_analysis_and_daily_forecast.ipynb` | Main notebook: data quality, gap filling, Task 1 numbers, and the Task 2 model, backtest and forecast. Every number in the reports comes from here. |
| `02_hourly_forecast.ipynb` | Optional task: hourly forecast for 1-7 Dec 2026. |
| `Task 1 Insights.pdf` | Task 1 report: insights and missing-value treatment. |
| `Task 2 Forecast Report.pdf` | Task 2 technical report: model, metric, training window, comparison with the baseline and other models. |
| `Optional Task - Hourly Forecast.pdf` | Report for the optional hourly forecast. |
| `forecast_2026-12-01_to_07.csv` | Daily forecast with 80% range and the seasonal naive baseline (written by notebook 01). |
| `forecast_hourly_2026-12-01_to_07.csv` | 168 hourly forecasts with the hourly baseline (written by notebook 02). |
| `Fremont_Bridge_-_Combined_Bicycle_and_Scooter_Counter_20261214.csv` | Raw data from Seattle Open Data, downloaded 14 Dec 2026. |
| `requirements.txt` | Python packages. |

## How to run

1. Keep the raw data file in this folder under the exact name `Fremont_Bridge_-_Combined_Bicycle_and_Scooter_Counter_20261214.csv`.
2. Install the packages: `pip install -r requirements.txt`
3. Run `01_analysis_and_daily_forecast.ipynb` top to bottom. It writes the daily forecast CSV.
4. Run `02_hourly_forecast.ipynb` top to bottom. It reads the daily forecast CSV, so run it after 01.

## Headline results

Both results come from a leak-free backtest over 53 past weeks. Each week was forecast using only data from before that week.

- **Daily forecast:** average error of 582 riders/day, against 779 for seasonal naive (25% lower). The 1-7 Dec 2026 forecast totals 15,355 riders.
- **Hourly forecast:** average error of 30.2 riders/hour, against 39.3 for the same hour last week (23% lower).
