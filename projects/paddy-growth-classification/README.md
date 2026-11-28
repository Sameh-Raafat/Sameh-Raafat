# Paddy Growth Classification

[← Portfolio home](../README.md)

## Project brief

Classify paddy-growth outcomes from the dataset features and assess how class imbalance affects model evaluation.

## Workflow

- Reviewed data quality and explored the target and predictor distributions.
- Prepared the dataset for multiclass classification.
- Compared multinomial logistic regression with a random-forest classifier.
- Diagnosed model behaviour and addressed class imbalance.
- Interpreted the comparison in the context of the application.

## Evaluation focus

The project examines performance across classes, since a model can appear strong overall while performing poorly on less common growth categories.

## Skills

Multiclass classification, exploratory analysis, random forests, imbalance analysis, and model diagnosis.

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
