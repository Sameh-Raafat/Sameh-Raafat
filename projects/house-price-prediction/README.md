# House Price Prediction

[← Portfolio home](../README.md)

## Project brief

Prepare housing data and model property prices to support more consistent price estimation.

## Workflow

- Inspected property and target data and explored price patterns over time.
- Treated missing values, engineered features, and used a KNN imputer for selected numeric fields.
- Investigated and handled outliers.
- Explored relationships between property characteristics and price.
- Built a tree-based price-prediction workflow, including an XGBoost model, and assessed model performance.

## Analysis focus

The project brings data preparation, feature engineering, exploratory analysis, and predictive modelling together. Its notebook provides a practical basis for studying how property attributes contribute to price estimates.

## Skills

Regression, feature engineering, imputation, outlier analysis, and model evaluation.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, and XGBoost.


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
