# Tourism Demand Forecasting

[← Portfolio home](../README.md)

## Project brief

Build a reproducible forecasting workflow for the public TULIP Lab ISF-TDF2023 tourism-demand data. The group notebook covers 20 destination series and a 12-month forecast horizon from August 2023 through July 2024.

## Workflow

- Loaded and validated the year-month series and destination data.
- Implemented a general naive-lag forecast generator.
- Aligned forecasts with actual observations for consistent comparison.
- Calculated forecast-accuracy measures from the aligned tables.
- Applied the pipeline to destination-level forecasting and interpretation.

## Project context

This is a group forecasting project (Group G5). Its emphasis is on reusable forecast generation, clear validation splits, and consistent evaluation across multiple destinations.

## Skills

Time-series data handling, validation design, baseline forecasting, forecast alignment, and accuracy measurement.

## Tools

Python, pandas, NumPy, and Matplotlib.


## Project files

- [Dependencies](requirements.txt)

## Dataset and reproducibility

This group project documents a multi-destination tourism forecasting workflow. The original group notebook is not included in this public folder; the summary above describes its scope and evaluation approach.

## How to run

Install Python 3.10 or newer, then install the listed dependencies with `pip install -r requirements.txt`. Obtain the public ISF-TDF2023 tourism dataset from TULIP Lab before reproducing the workflow.
