# Parametric vs. Nonparametric Methods

## TL;DR

**Parametric methods** use a model family described by a fixed, finite number of parameters. **Nonparametric methods** allow effective model complexity to grow with the data rather than fixing a finite-dimensional family in advance.

Nonparametric does **not** mean free of parameters, hyperparameters, or assumptions.

---

## Parametric Methods

In a parametric model, the number of parameters is fixed as the sample size grows, with the features and model structure held fixed. Data is used to estimate those parameters.

For example, linear regression with a fixed set of features models the mean outcome as a weighted sum of those features. Logistic regression similarly uses a fixed set of coefficients to model the log-odds of a binary outcome.

These models can be efficient when their structure is a good approximation, but a poor choice of structure can introduce systematic error.

---

## Nonparametric Methods

Nonparametric methods can adapt their effective complexity to the data:

* [Isotonic regression](../../../06-evaluation/06-calibration/isotonic-regression.md) fits a monotonic function without specifying a fixed functional form.
* **k-nearest neighbors (kNN)** predicts using nearby observations; the stored data and possible local patterns can grow with the sample.
* **Kernel density estimation (KDE)** estimates a density by combining kernels centered on observed data points.

These methods still make choices and assumptions. For example, isotonic regression assumes monotonicity, kNN depends on a distance metric and the choice of $k$, and KDE requires a kernel and bandwidth.

---

## Practical Tradeoffs

A well-specified parametric model can often estimate a relationship with less data and lower variance, but a restrictive model may have high bias if its form is wrong. More flexible nonparametric methods can reduce bias for complex relationships, but may have higher variance and need more data, especially with many features.

These are tendencies, not guarantees: performance depends on the problem, assumptions, tuning, and amount and quality of data. Regularization or smoothing can also change the bias-variance tradeoff.

---

## Bootstrap Example

The distinction also appears in the [bootstrap](../06-computational-statistics/bootstrap.md#parametric-vs-nonparametric-bootstrap). A parametric bootstrap samples from a fitted parametric distribution; a nonparametric bootstrap samples with replacement from the empirical distribution of the observations. Both rely on assumptions about how well their sampling procedure represents the data-generating process.
