# regression-and-spectral-analysis

### Computational Methods for Regression, Eigenvalue Analysis, and Data Exploration

## Overview

EigenSpace is a Python-based computational project exploring important concepts of linear algebra through practical numerical implementations and real-world datasets.

The project focuses on two major areas:

- **Linear Regression:** Implementing and evaluating different regression techniques using matrix operations and numerical optimization.
- **Rayleigh Quotient and Eigenvalue Applications:** Exploring eigenvalue algorithms and applying them to dimensionality reduction, classification, and graph partitioning.

The goal is to demonstrate how mathematical concepts from linear algebra can be translated into computational methods and used to solve practical problems.

## Project Components

### Part A — Linear Regression from Scratch

This part explores the mathematical foundations and computational implementation of linear regression using the **Auto MPG dataset**.

It covers:

1. Data preparation, missing-value handling, and feature encoding.
2. Feature correlation and multicollinearity analysis.
3. Feature standardization and design matrix construction.
4. Linear regression using the Normal Equations.
5. Modified Gram–Schmidt QR decomposition and back substitution.
6. Batch Gradient Descent with different learning rates.
7. Comparison of custom implementations with Scikit-learn.
8. Model evaluation using MSE, RMSE, MAE, and R².
9. Residual analysis and geometric interpretation of least-squares solutions.

**File:** `part a.ipynb`

### Part B — Rayleigh Quotient and Its Applications

This part investigates the Rayleigh quotient, eigenvalue algorithms, and their applications using the **Wine dataset**.

It covers:

1. Properties and numerical evaluation of the Rayleigh quotient.
2. Power Iteration and Rayleigh Quotient Iteration (RQI).
3. Principal Component Analysis (PCA) using eigenvalue decomposition through power iteration and deflation.
4. Fisher's Linear Discriminant (LDA) using generalized Rayleigh quotient optimization.
5. Spectral graph partitioning using graph Laplacians and the Fiedler vector.
6. Comparison and verification of results using Scikit-learn and NumPy.

**File:** `part b.ipynb`

## Datasets

The project uses two datasets:

| Dataset | Application |
|---|---|
| Auto MPG | Linear regression and predictive analysis |
| Wine | Eigenvalue analysis, PCA, LDA, and spectral partitioning |

The Auto MPG dataset is loaded using Seaborn, while the Wine dataset is provided through Scikit-learn.

## Technologies and Libraries

- Python 3.10+
- NumPy — numerical and matrix operations
- Pandas — data preparation and manipulation
- Matplotlib — data visualization
- Seaborn — statistical visualization and dataset loading
- Scikit-learn — datasets, model comparisons, and verification
- Jupyter Notebook — interactive implementation and analysis

## Getting Started

### 1. Prerequisites

Install Python 3.10 or later and Jupyter Notebook.

### 2. Install Dependencies

Install the required libraries using:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 3. Download the Project

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/EigenSpace.git
```

Alternatively, download the repository as a ZIP file and extract it.

### 4. Open the Notebooks

Navigate to the downloaded project directory and launch Jupyter:

```bash
jupyter notebook
```

Open the notebooks individually:

- `part a.ipynb` — to explore linear regression.
- `part b.ipynb` — to explore the Rayleigh quotient and its applications.

### 5. Execute the Notebooks

Run the cells sequentially from top to bottom to reproduce the computations, numerical results, comparisons, and visualizations.

**Note:** An internet connection is required when loading the Auto MPG dataset through Seaborn for the first time.

## Results and Visualizations

The notebooks generate numerical outputs, comparisons, and visualizations, including:

- Feature correlation heatmaps.
- Gradient descent convergence plots.
- Regression prediction and residual plots.
- Regression model comparison tables.
- Rayleigh quotient distributions and eigenvalue convergence plots.
- PCA and LDA two-dimensional projections.
- Spectral graph partitioning results and visualizations.

These results demonstrate the practical relationship between linear algebra, numerical computation, and data analysis.

## Project Report

`report.pdf` contains the written documentation of the project, including mathematical derivations, theoretical explanations, implementation methods, experimental results, visualizations, and discussion.

## Contributors

- Maheen Furqan
- Sabahat Javed

