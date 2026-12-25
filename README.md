# Deep Learning Journey

A public learning repository for deep-learning study notes and notebook experiments. The goal is to document concepts progressively and keep explanations, runnable notebooks, and supporting resources easy to navigate.

## Current contents

| Path | Description |
| --- | --- |
| [`learning-logs/day-01.md`](learning-logs/day-01.md) | Initial learning log |
| [`notebooks/first-notebook.ipynb`](notebooks/first-notebook.ipynb) | Kaggle notebook scaffold with NumPy/Pandas imports and Kaggle input-directory exploration |

The notebook is currently an environment starter, not a completed deep-learning implementation. No model training, evaluation results, or Kaggle dataset download are included yet.

## Learning roadmap

Topics planned for future notes and implementations:

1. Perceptrons and artificial neural network fundamentals
2. Activation functions and forward propagation
3. Loss functions, backpropagation, and gradient descent
4. Practical neural-network experiments
5. CNNs and other advanced architectures

Entries will be added as the topics are studied; the roadmap does not imply they are already covered in this repository.

## Repository organization

```text
learning-logs/   Short dated or numbered concept notes
notebooks/       Jupyter/Kaggle experiments, organized by topic
```

For each future notebook, document the objective, data source, setup, key steps, and findings. Avoid committing private datasets, credentials, or generated artifacts that should not be shared.

## Running notebooks

Open a notebook in Jupyter or Kaggle. The current notebook includes a Kaggle-provided `kagglehub` import and assumes the Kaggle notebook environment for `/kaggle/input`; it has no declared dependencies or dataset attached in its metadata. To run it outside Kaggle, install Jupyter and the libraries used by the notebook (`numpy`, `pandas`, and `kagglehub`) in your own environment. Kaggle-specific input paths will not exist locally without configuring a dataset.

## Progress

Learning notes and experiments will be added incrementally. Results and claims will be documented only after an experiment is implemented and run.
