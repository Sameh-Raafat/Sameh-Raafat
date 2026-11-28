# Melbourne Microclimate and Air Quality

[← Portfolio home](../README.md)

## Project brief

Explore City of Melbourne microclimate sensor data to understand air-quality, wind, and noise patterns and prepare the data for further analysis.

## Workflow

- Inspected the dataset structure and quantified missing values.
- Imputed missing numeric observations with medians and reviewed the resulting distributions.
- Examined PM2.5 and PM10 distributions and their relationship.
- Encoded average wind direction and scaled selected continuous features.
- Compared wind observations by month and noise levels by area.

## Analysis focus

The notebook highlights skewed pollutant measurements, the relationship between PM2.5 and PM10, and the effect of outliers on visual interpretation. It also identifies candidate prediction questions for future modelling; it does not claim to train a final predictive model.

## Skills

Data cleaning, missing-value treatment, exploratory data analysis, feature encoding, scaling, and environmental data interpretation.

## Tools

Python, pandas, NumPy, Matplotlib, and scikit-learn.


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
