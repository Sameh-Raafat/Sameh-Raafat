# INN Hotels Booking Cancellations

[← Portfolio home](../README.md)

## Project brief

Help INN Hotels understand booking cancellations and identify reservations that are more likely to be cancelled, so the business can plan occupancy and customer-retention actions.

## Workflow

- Reviewed booking data and explored cancellation patterns and booking characteristics.
- Prepared features and examined multicollinearity.
- Built logistic-regression and decision-tree classifiers.
- Evaluated and compared model performance, including the effect of tree pruning.
- Summarized useful signals and actionable recommendations.

## Models

The notebook compares a linear classification baseline with a decision tree. This provides a view of both model performance and the value of interpretable decision rules for hotel operations.

## Skills

Classification, feature preparation, exploratory analysis, model comparison, and business interpretation.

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

This notebook is a cleaned copy of the local source. Saved outputs were removed; numeric results should be regenerated with the required data.
