# Sparkling Wine Sales Forecasting

[← Portfolio home](../README.md)

## Project brief

Analyze historical sparkling-wine sales to identify trend and seasonal behaviour and explore forecasts for future demand.

## Workflow

- Converted the observations into a time series and visualized the historical pattern.
- Explored trend and seasonality and decomposed the series.
- Prepared the data for forecasting.
- Built and visualized ARIMA- and SARIMA-family forecasts.
- Considered forecast accuracy when comparing model behaviour.

## Analysis focus

The project demonstrates a time-series workflow from visual diagnostics to model-based forecasts. The notebook treats forecast evaluation as part of model selection rather than relying on fit to historical observations alone.

## Skills

Time-series preparation, decomposition, forecasting, model comparison, and visualization.

## Tools

Python, pandas, NumPy, Matplotlib, statsmodels, and scikit-learn.


## Project files

- [Jupyter notebook](notebook.ipynb) — saved outputs, notebook metadata, and embedded images removed for a clean source copy.
- [Dependencies](requirements.txt)

## Dataset and reproducibility

The original dataset is not bundled here. Check the notebook’s data-loading section for the expected files and source details. Obtain the data from its original provider, place it in a local data folder, and adjust any machine-specific path before running.

## How to run

1. Install Python 3.10 or newer and Jupyter.
2. Run `pip install -r requirements.txt` from this folder.
3. Obtain the data described in the notebook and configure its path.
4. Open `notebook.ipynb` and run the cells from top to bottom.

This notebook is a cleaned copy of the local source. Saved outputs were removed; numeric results should be regenerated with the required data.
