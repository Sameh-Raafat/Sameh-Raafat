# Clustering and PCA: Obesity and Gene Expression

[← Portfolio home](../README.md)

## Project brief

Explore whether observations in an obesity-related dataset form useful groups based on their recorded behaviours and attributes, without using the provided category label to construct the clusters.

## Workflow

- Prepared numeric and categorical features with scaling and one-hot encoding.
- Excluded the known obesity category from unsupervised model inputs.
- Compared K-Means and K-Means++ initialization.
- Selected a candidate number of clusters using silhouette scores and checked stability across repeated runs.
- Applied DBSCAN as a density-based comparison.

## Interpretation

Unsupervised clusters are geometric groupings in the chosen feature space; they do not automatically correspond to clinical categories. The notebook explicitly compares discovered groups with the held-out label rather than treating the two as interchangeable.

## Skills

Unsupervised learning, feature encoding, scaling, silhouette analysis, clustering stability, and responsible interpretation.

## Tools

Python, pandas, NumPy, Matplotlib, and scikit-learn.


---

# Gene-Expression PCA

[← Portfolio home](../README.md)

## Project brief

Use principal component analysis to reduce the dimensionality of gene-expression data and explore how observations appear in a lower-dimensional representation.

## Workflow

- Prepared the expression matrix for dimensionality reduction.
- Projected observations onto three principal components.
- Examined the variance explained by those components.
- Used the low-dimensional representation as a basis for visualization and clustering exploration.

## Analysis focus

PCA summarizes correlated high-dimensional measurements into a smaller set of components. The explained-variance view helps assess how much of the original variation is represented by the first three components.

## Skills

Dimensionality reduction, PCA, variance analysis, data preparation, and visualization.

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
