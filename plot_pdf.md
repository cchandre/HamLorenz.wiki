# `plot_pdf` Function

## Purpose

Plots the probability density function (PDF) of the system state `X` and its transformed version `Y = φ(X)`, comparing them with a Gaussian fit.

## Signature

```python
def plot_pdf(self, sol)
```

## Parameters

* `sol`: A `solve_ivp` solution object containing the time evolution of the system.

## Description

This function performs the following steps:

1. Flattens and standardizes the state `X(t)` and its transformed counterpart `Y(t) = φ(X)` using z-scores.
2. Estimates their PDFs using **Gaussian kernel density estimation (KDE)**.
3. Computes a **Gaussian fit** (mean and standard deviation) for `X(t)`.
4. Plots the PDFs of `X`, `Y`, and the Gaussian fit on a logarithmic y-axis for better visibility of tails.

## Plot Details

* KDE estimates for `X` and `Y`.
* Dashed red line for the Gaussian fit of `X`.
* Log-scaled y-axis ranging from `1e-4` to `1`.
* Labeled axes and legend.

## Notes

* `self.N` must be defined as the number of spatial points.
* `self.phi` is a transformation function defined by the class.
* Useful for checking non-Gaussian features or symmetry properties of the system's state distribution.

