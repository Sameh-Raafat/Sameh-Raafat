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
