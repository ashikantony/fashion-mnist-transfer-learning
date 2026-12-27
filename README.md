# Fashion-MNIST Transfer Learning

Feature transfer from an MNIST-trained CNN to Fashion-MNIST with an SVM comparison.

## Project overview

The notebook trains a source CNN on MNIST, extracts features for Fashion-MNIST, and compares an SVM trained on those features with an SVM trained on raw pixels.

## Notebooks

- [Inductive Transfer](inductive_transfer.ipynb)

## Setup

Use a TensorFlow-supported Python version such as 3.11. Create and activate a virtual environment, then run

~~~bash
python -m pip install -r requirements.txt
python -m jupyter notebook
~~~

Open the notebook and run the cells in order. Training time depends on your hardware.

## Data and evaluation notes

The Keras dataset loaders download MNIST and Fashion-MNIST on first use. The feature and raw-pixel SVMs use the first 6,000 target examples for training and the remaining target examples for evaluation.

Saved outputs are from the original notebooks. The notebooks have not been rerun for this repository.

## Related work

[Deep Learning Notebook Portfolio](https://github.com/ashikantony/deep-learning-notebook-portfolio)
