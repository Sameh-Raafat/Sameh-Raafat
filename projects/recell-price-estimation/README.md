# ReCell Used-Device Price Estimation

[← Portfolio home](../README.md)

## Project brief

Estimate the resale value of refurbished phones and tablets to help ReCell develop more consistent pricing guidance for used devices.

## Workflow

- Explored device features and their relationship to resale price.
- Prepared the data for regression.
- Built and evaluated a linear-regression model.
- Checked regression assumptions and reviewed a final model.
- Translated the analysis into pricing insights and recommendations.

## Evaluation focus

The notebook checks model performance and regression assumptions before using the model for interpretation. The project focuses on understanding which device characteristics inform price rather than presenting an unsupported universal price rule.

## Skills

Regression, feature analysis, model diagnostics, exploratory data analysis, and business recommendations.

## Tools

Python, pandas, NumPy, visualization libraries, and scikit-learn.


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

This is a complete, focused model implementation based on the project specification and dataset schema. It reports metrics when run with the required data.
