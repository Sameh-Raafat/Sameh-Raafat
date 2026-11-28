# Fashion-MNIST Neural Network

[← Portfolio home](../README.md)

## Project brief

Classify Fashion-MNIST clothing images with a multilayer perceptron and examine how network architecture affects classification performance.

## Workflow

- Loaded training and testing images and reviewed representative examples.
- Normalized pixel values and prepared image arrays for the network.
- Established a one-hidden-layer MLP baseline.
- Compared network depth and width in controlled experiments.
- Evaluated the architecture variants on held-out data.

## Analysis focus

The experiments isolate two design choices—number of hidden layers and number of units—to make their effect on model complexity and image classification visible.

## Skills

Image preprocessing, neural networks, controlled model experiments, and held-out evaluation.

## Tools

Python, NumPy, Matplotlib, and scikit-learn.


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
