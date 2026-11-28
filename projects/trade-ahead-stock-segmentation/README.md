# Trade&Ahead Stock Segmentation

[← Portfolio home](../README.md)

## Project brief

Explore stock attributes and group similar stocks to support a market-analysis and portfolio discussion for Trade&Ahead.

## Workflow

- Reviewed the stock data and explored price changes, sector patterns, and feature relationships.
- Prepared the features for distance-based analysis.
- Applied K-Means and hierarchical clustering.
- Compared the resulting groupings and translated the segments into business recommendations.

## Analysis focus

The notebook uses unsupervised learning to discover structure in the data. Cluster labels describe similarity in the selected feature space; they are not investment recommendations or forecasts of future returns.

## Skills

Exploratory analysis, feature scaling, unsupervised learning, cluster comparison, and business communication.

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

This is a complete K-Means and hierarchical-clustering implementation. It reports silhouette scores and segment profiles when run with the required data.
