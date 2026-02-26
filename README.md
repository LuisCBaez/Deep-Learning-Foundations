# Deep Learning Foundations

A hands-on learning repository covering deep learning fundamentals with **PyTorch** and **TensorFlow/Keras**. Built step-by-step from gradient descent basics to applied projects (CNNs, LSTMs, image & text classification).

---

## Overview

This repo documents my journey learning deep learning, from first principles (derivatives, gradients, backpropagation) to practical applications. It's designed for learners who want to understand both the *math* and the *code*.

**Framework coverage:**
- **PyTorch** — 6 notebooks (basics → CNNs → LSTMs)
- **TensorFlow/Keras** — 5 notebooks (tensors → Sequential & Functional APIs)
- **Projects** — End-to-end applications (FashionMNIST, IMDB sentiment)

---

## Repository Structure

```
Deep-Learning-Foundations/
├── notebooks/           # PyTorch fundamentals
│   ├── data/           # Datasets (e.g., Iris)
│   ├── 01_understanding_gradient_descent.ipynb
│   ├── 02_intro_neural_networks.ipynb
│   ├── 03_neural_network_training_backpropagation.ipynb
│   ├── 04_multi_input_outputs.ipynb
│   ├── 05_Convolutional_NN.ipynb
│   └── 06_LSTM.ipynb
│
├── tensorflow_keras/    # TensorFlow/Keras learning path
│   ├── 01_tensorflow_intro.ipynb
│   ├── 02_nn_concepts_numpy.ipynb
│   ├── 03_shallow_nn_sequential_api_keras.ipynb
│   ├── 04_multi_layer_dense_nn_keras.ipynb
│   └── 05_functional_api_keras.ipynb
│
└── projects/           # Applied projects
    ├── clothing_classifier.ipynb   # FashionMNIST CNN
    └── oreily.ipynb                # IMDB sentiment analysis
```

---

## Learning Path

### PyTorch Track (`notebooks/`)

| # | Notebook | Topic |
|---|----------|-------|
| 1 | `01_understanding_gradient_descent` | Derivatives, gradients, chain rule, linear regression |
| 2 | `02_intro_neural_networks` | NN structure, forward pass |
| 3 | `03_neural_network_training_backpropagation` | Training, backprop, drug dose example |
| 4 | `04_multi_input_outputs` | Multi I/O, Iris classification, softmax |
| 5 | `05_Convolutional_NN` | CNNs, X/O image classification |
| 6 | `06_LSTM` | LSTM for stock/sequential prediction |

### TensorFlow/Keras Track (`tensorflow_keras/`)

| # | Notebook | Topic |
|---|----------|-------|
| 1 | `01_tensorflow_intro` | Tensors, operations, NumPy conversion |
| 2 | `02_nn_concepts_numpy` | NN from scratch with NumPy |
| 3 | `03_shallow_nn_sequential_api_keras` | Sequential API, MPG regression |
| 4 | `04_multi_layer_dense_nn_keras` | Deep dense networks |
| 5 | `05_functional_api_keras` | Functional API, Titanic classification |

### Projects (`projects/`)

| Project | Dataset | Task |
|---------|---------|------|
| `clothing_classifier` | FashionMNIST | 10-class image classification (CNN) |
| `oreily` | IMDB reviews | Binary sentiment analysis |

---

## Setup

**Prerequisites:** Python ≥ 3.12

### Option 1: Using uv (recommended)

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/Deep-Learning-Foundations.git
cd Deep-Learning-Foundations

# Create venv and install dependencies
uv sync
uv run jupyter notebook
```

### Option 2: Using pip

```bash
git clone https://github.com/YOUR_USERNAME/Deep-Learning-Foundations.git
cd Deep-Learning-Foundations

python -m venv .venv
.venv\Scripts\activate   # Windows
# source .venv/bin/activate   # macOS/Linux

pip install -e .
```

### TensorFlow notebooks

Notebooks in `tensorflow_keras/` require TensorFlow. Add it with:

```bash
pip install tensorflow
# or: uv add tensorflow
```

---

## Dependencies

| Package | Purpose |
|---------|---------|
| `torch` | PyTorch deep learning |
| `jupyter` | Notebook environment |
| `numpy`, `pandas` | Data handling |
| `matplotlib`, `seaborn` | Visualization |
| `scikit-learn` | ML utilities |
| `ipywidgets` | Interactive widgets |
| `tensorflow` | For `tensorflow_keras/` notebooks |

See `pyproject.toml` for versions.

---

## Images for Notebooks

Notebooks reference diagrams in `images/` (from StatQuest, Keras docs, etc.). See [images/README.md](images/README.md) for the mapping of images to notebooks.

---

## Inspiration & Credits

- [StatQuest (Joshua Starmer)](https://www.youtube.com/c/joshstarmer) — Gradient descent, neural networks, CNNs, LSTMs
- [DataCamp](https://www.datacamp.com) — E-commerce clothing classifier project
- PyTorch & TensorFlow documentation

---

## Status

This repo is **actively maintained** and used for learning. New notebooks and projects are added over time.

---

## License

MIT (or your preferred license — add a `LICENSE` file if you publish)
