# Bank Marketing Response Prediction

[← Portfolio home](../README.md)

## Project brief

Predict whether a bank-marketing contact results in a term-deposit subscription using the Bank Marketing dataset.

## Workflow

- Loaded the required bank-additional-full data and reviewed data quality and class balance.
- Standardized numeric features and one-hot encoded categorical features.
- Used a stratified split to preserve the target-class distribution.
- Evaluated a linear SVM and compared settings, including the regularization parameter C and nonlinear kernels.
- Interpreted class-aware performance for an imbalanced response problem.

## Evaluation focus

Subscription is the less common outcome, so precision, recall, and the balance between missed likely subscribers and unnecessary follow-up are useful alongside aggregate metrics.

## Skills

Support vector machines, preprocessing pipelines, stratified evaluation, hyperparameter comparison, and imbalanced classification.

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
