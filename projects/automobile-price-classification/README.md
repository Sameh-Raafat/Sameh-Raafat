# Automobile Price and Luxury Classification

[← Portfolio home](../README.md)

## Project brief

Use the UCI Automobile dataset to study two related questions: how vehicle attributes relate to price, and whether a car can be classified as a luxury vehicle from its features.

## Workflow

- Replaced missing-value markers and prepared numeric and categorical variables.
- Used median imputation for numeric features and most-frequent imputation for categorical features.
- One-hot encoded categorical predictors.
- Built a linear-regression model for vehicle price.
- Built a logistic-regression classifier for luxury status and evaluated both tasks.

## Models

Linear regression addresses a continuous target; logistic regression addresses a categorical target. The paired design makes the distinction between regression and classification concrete on one dataset.

## Skills

Data preprocessing, encoding, regression, classification, and model evaluation.

## Tools

Python, pandas, NumPy, Matplotlib, ucimlrepo, and scikit-learn.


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
