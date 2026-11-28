# ReneWind Predictive Maintenance

[← Portfolio home](../README.md)

## Project brief

Use wind-turbine sensor and operational data to identify patterns associated with generator failures and support more targeted maintenance planning.

## Workflow

- Inspected training and test data, data types, missing values, duplicates, and target balance.
- Explored feature distributions and relationships with the failure outcome.
- Prepared data for classification.
- Compared classification approaches while accounting for class imbalance.
- Interpreted model performance in the context of early fault detection.

## Evaluation focus

For a rare failure event, overall accuracy alone can hide missed failures. The project therefore considers class-aware evaluation and imbalance-handling techniques when comparing candidate models.

## Skills

Predictive maintenance, imbalanced classification, feature preparation, model evaluation, and operational interpretation.

## Tools

Python, pandas, NumPy, Seaborn, scikit-learn, imbalanced-learn, and XGBoost.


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
