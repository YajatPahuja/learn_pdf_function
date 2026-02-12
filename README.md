# Learn Probability Density Functions using Roll-Number-Parameterized Non-Linear Model

## Assignment 1 - Data Science

### Overview

This project learns the parameters of a Gaussian-like probability density function from the **India Air Quality** dataset. The NO2 feature is first transformed using a roll-number-dependent non-linear function, and then the PDF parameters are estimated using multiple techniques.

### Dataset

- **Source:** [India Air Quality Data - Kaggle](https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data)
- **Feature used:** NO2 (Nitrogen Dioxide concentration)

### Methodology

**Step 1 - Non-Linear Transformation**

Each NO2 value `x` is transformed to `z` using:

```
z = x + a_r * sin(b_r * x)
```

where `a_r = 0.05 * (r mod 7)` and `b_r = 0.3 * (r mod 5 + 1)`, with `r` being the university roll number.

| Parameter | Value |
|-----------|-------|
| Roll Number (r) | 102303185 |
| a_r | 0.25 |
| b_r | 0.3 |

**Step 2 - PDF Parameter Estimation**

The target PDF has the form:

```
p(z) = c * exp(-lambda * (z - mu)^2)
```

Three methods are used to learn `lambda`, `mu`, and `c`:

1. **Maximum Likelihood Estimation (MLE)** - Analytical closed-form solution
2. **Non-Linear Curve Fitting** - `scipy.optimize.curve_fit` on the normalized histogram
3. **Gradient Descent** - Manual implementation minimizing MSE between histogram and model

### Generated Visualizations

| # | Description |
|---|-------------|
| 1 | Histogram, box plot, and KDE of raw NO2 data |
| 2 | Transformation function and sinusoidal perturbation |
| 3 | Before vs after transformation comparison |
| 4 | Violin plot and Q-Q plot |
| 5 | Gradient descent loss convergence |
| 6 | All three methods compared on histogram |
| 7 | Best fit PDF with residuals |
| 8 | Empirical CDF vs model CDF |
| 9 | 2D density heatmap (x vs z) |
| 10 | 3D surface plot of PDF |
| 11 | Final summary figure |

### Requirements

```
numpy
pandas
scipy
matplotlib
seaborn
kagglehub
```

### Usage

```bash
pip install numpy pandas scipy matplotlib seaborn kagglehub
jupyter notebook Assignment_1_PDF_Learning.ipynb
```

Run all cells sequentially. The dataset is auto-downloaded via `kagglehub`.

### Repository Structure

```
.
├── README.md
└── Assignment_1_PDF_Learning.ipynb
```
