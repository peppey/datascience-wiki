# Statistics — Questions to Check

## Parametric vs. Nonparametric Methods

### Question 1

How does the model complexity of a parametric method differ from that of a nonparametric method as the sample size grows?

---

### Question 2

How do logistic regression with fixed features and isotonic regression differ in the form they assume for a relationship?

---

### Question 3

How can flexibility affect the data requirements and bias-variance tradeoff of a method?

---

## Confidence Intervals

### Question 1

What does a confidence interval estimate, and how is it different from reporting a single sample statistic?

---

### Question 2

Why does a 95% confidence level describe the long-run behavior of the interval procedure rather than a 95% probability for the fixed parameter in one computed interval?

---

### Question 3

How do increasing the confidence level and increasing the sample size affect the width of a confidence interval?

---

### Question 4

How does a confidence interval for a population parameter differ from a prediction interval for a future observation?

---

## Causal Inference

### Question 1

How does a causal question about changing \(X\) differ from predicting \(Y\) after observing \(X\)?

---

### Question 2

Why does a statistical association between two variables not by itself establish that one causes the other?

---

### Question 3

How can a confounder create an apparent relationship between an input and an outcome?

---

### Question 4

Why can the individual treatment effect not normally be observed directly for the same person?

---

### Question 5

How does random assignment in a controlled trial help support a causal conclusion?

---

### Question 6

How can a directed acyclic graph help identify confounders and non-causal paths?

---

## Bias

### Question 1

How is the bias of an estimator defined, and what condition makes an estimator unbiased?

---

### Question 2

How can fitting a linear model to a nonlinear relationship produce high bias and underfitting?

---

### Question 3

How does the bias-variance decomposition of expected prediction error explain why reducing bias alone may not minimize error?

---

## Consistency

### Question 1

What does it mean for an estimator to be consistent as sample size increases?

---

### Question 2

Why is the sample mean a consistent estimator of the population mean under the article's assumptions?

---

### Question 3

How can an estimator be biased at every finite sample size and still be consistent as the sample size grows?

---

## Efficiency

### Question 1

Why does lower variance make one unbiased estimator more efficient than another for the same parameter?

---

### Question 2

If estimator \(A\) has variance 2 and estimator \(B\) has variance 5, what is the relative efficiency of \(A\) compared with \(B\) using the article's definition?

---

### Question 3

What does it mean for an unbiased estimator to attain the Cramér-Rao lower bound?

---

### Question 4

Why can variance alone be insufficient for comparing biased estimators, and how can mean squared error help?

---

## Estimators

### Question 1

How does an estimator differ from the particular estimate calculated from one observed sample?

---

### Question 2

Which sample statistics in the article estimate the population mean, variance, and proportion?

---

### Question 3

How does maximum likelihood estimation choose a parameter value from the observed data?

---

### Question 4

Under squared-error loss, how can a biased estimator be preferable if its reduction in variance is large enough?

---

## Expectation-Maximization

### Question 1

What kind of parameter-estimation problems are addressed by the Expectation-Maximization algorithm?

---

### Question 2

How do the E-step and M-step alternate when latent or missing variables are present?

---

### Question 3

Why does EM repeat the E-step and M-step, and what convergence criterion can be used to stop?

---

### Question 4

Why can different initializations of EM lead to different parameter estimates, even though the observed-data likelihood does not decrease at each iteration?

---

## Statistical Power

### Question 1

What probability does statistical power represent in a hypothesis test?

---

### Question 2

How is power related to the probability of a Type II error?

---

### Question 3

How do sample size, effect size, variability, and significance level affect power, and how can power analysis guide sample-size planning?

---

## t-Test

### Question 1

How do one-sample, independent two-sample, and paired t-tests differ in the mean comparisons they test?

---

### Question 2

When should Welch's t-test be preferred to the equal-variance two-sample t-test?

---

### Question 3

Why does a t-test use the Student's t-distribution when the population variance is estimated from the sample?

---

### Question 4

What assumptions does a t-test make about observations and the outcome, and how should its p-value be interpreted relative to a chosen significance level?

---

## Bayesian Inference

### Question 1

How does Bayesian inference combine existing knowledge with newly observed data?

---

### Question 2

How do the prior, likelihood, evidence, and posterior appear in Bayes' theorem?

---

### Question 3

How does maximum a posteriori estimation differ from maximum likelihood estimation and from retaining the full posterior distribution?

---

### Question 4

How does a prior connect Bayesian inference to regularization, and what risk does an unsuitable prior introduce?

---

## Bootstrap

### Question 1

How does bootstrap resampling estimate uncertainty without requiring a known analytical distribution?

---

### Question 2

How can bootstrap replicates be used to estimate a standard error or percentile confidence interval?

---

### Question 3

How does a parametric bootstrap differ from resampling directly from the empirical distribution?

---

### Question 4

Why can an ordinary bootstrap perform poorly with very small or dependent samples, and what can a block bootstrap address?

---

## Markov Chain Monte Carlo

### Question 1

How does Markov Chain Monte Carlo generate samples from a distribution that is difficult to sample from directly?

---

### Question 2

How does Metropolis-Hastings use a proposal distribution and acceptance probability to construct transitions?

---

### Question 3

Why are burn-in and convergence diagnostics used, and how does autocorrelation affect effective sample size?

---

### Question 4

When can Gibbs sampling be useful, and how does it differ from a gradient-based method such as Hamiltonian Monte Carlo?

---

## Monte Carlo Simulations

### Question 1

How can repeated random sampling approximate a quantity that is difficult to compute analytically?

---

### Question 2

How can random points in a square be used to estimate \(\pi\) from the fraction that fall inside a unit circle?

---

### Question 3

How does the typical \(O(1/\sqrt{N})\) error rate affect the number of samples needed to improve an estimate?

---

### Question 4

How can importance sampling, stratified sampling, or control variates reduce the variance of a Monte Carlo estimate?

---

## Random Number Generation

### Question 1

How do truly random numbers differ from pseudorandom numbers?

---

### Question 2

How does a seed make a pseudorandom sequence reproducible, and what is the period of a generator?

---

### Question 3

How can a uniform random value be transformed through an inverse CDF to sample from another distribution?

---

### Question 4

Why should ordinary simulation PRNGs not automatically be used to generate cryptographic keys or tokens?
