# Obesity Data Clustering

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
