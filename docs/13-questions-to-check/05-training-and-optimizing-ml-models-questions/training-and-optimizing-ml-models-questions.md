# Training and Optimizing ML Models

## Training Methodology

### Cross-Validation

#### Question 1

How does k-fold cross-validation use each fold for validation, and why is the mean validation score used as an estimate of generalization?

---

#### Question 2

When is stratified k-fold useful, and what class-distribution property does it preserve across folds?

---

#### Question 3

Why can random splitting leak future information in time-series evaluation, and how does an expanding-window split avoid that?

---

### Train-Validation-Test Split

#### Question 1

What distinct roles do the training, validation, and test sets serve, and why should the test set be reserved for final evaluation rather than hyperparameter selection?

---

#### Question 2

When should a classification split be stratified, and how should a time-series split respect the order from past to future?

---

#### Question 3

What is data leakage in a train-validation-test workflow, and how can using test data during model selection compromise the final evaluation?

## Hyperparameter Tuning

### Grid Search

#### Question 1

How does grid search select a configuration when combined with cross-validation, and what does the reported mean validation score represent?

---

#### Question 2

Why can exhaustive grid search become inefficient as the number of hyperparameters or candidate values grows?

---

#### Question 3

If a grid contains three values for each of two hyperparameters, how many configurations must be evaluated, and how does cross-validation multiply the number of model fits?

---

### Random Search

#### Question 1

When can randomly sampling configurations be more efficient than evaluating a full grid, particularly when some hyperparameter ranges are continuous?

---

#### Question 2

What trade-off does random search make between exploration cost and finding the best configuration, and why can its result depend on the sampled configurations?

---

#### Question 3

What is the main limitation of random search compared with exhaustive grid search, and why can a larger search space make random sampling attractive?
