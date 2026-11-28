# Car Evaluation with Tree Ensembles

[← Portfolio home](../README.md)

## Project brief

Classify car acceptability from vehicle attributes and compare a single decision tree with ensemble methods.

## Workflow

- Explored and encoded the categorical car-evaluation features.
- Built a baseline decision tree and examined its decision structure.
- Studied tree complexity and the bias-variance trade-off.
- Compared the baseline with a random forest (bagging) and AdaBoost (boosting).
- Evaluated the models and considered the trade-off between interpretability and ensemble performance.

## Models

The notebook compares three complementary approaches: an interpretable tree, a bagged collection of trees, and a boosted ensemble.

## Skills

Categorical preprocessing, classification, decision-tree interpretation, ensemble learning, and model comparison.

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
