# Evaluation

## Classification Metrics

### Accuracy

#### Question 1

How can a classifier achieve high accuracy on an imbalanced dataset while failing to identify the less common class?

---

#### Question 2

How is accuracy calculated from the four confusion-matrix counts, and which counts contribute to the numerator?

---

#### Question 3

If a classifier makes 84 correct predictions out of 100, how do you calculate its accuracy, and what does that number summarize?

---

### Confusion Matrix

#### Question 1

How can the entries and off-diagonal errors in a confusion matrix be used to diagnose a classifier, including in a multiclass problem?

---

#### Question 2

How can the confusion-matrix counts be used to calculate accuracy, precision, and recall?

---

#### Question 3

How can changing a classifier's decision threshold change the false-positive and false-negative counts in its confusion matrix?

---

### Precision

#### Question 1

What does precision measure about predicted positive cases, and why is it especially relevant when false positives are costly?

---

#### Question 2

How is precision calculated from true positives and false positives?

---

#### Question 3

If a model predicts 20 cases as positive and 15 are truly positive, what is its precision, and what do the remaining predictions represent?

---

### Recall

#### Question 1

What does recall measure about actual positive cases, and why is it important when missing a positive case is costly?

---

#### Question 2

How is recall calculated from true positives and false negatives?

---

#### Question 3

If 18 of 24 actual positive cases are detected, what is the recall, and how many positives were missed?

---

### Specificity

#### Question 1

How does specificity measure performance on actual negative cases, and how does that focus differ from recall's focus on actual positives?

---

#### Question 2

How is specificity calculated from true negatives and false positives?

---

#### Question 3

If 45 of 50 actual negative cases are correctly identified, what is the specificity, and what does the remainder represent?

---

### F1 Score

#### Question 1

Why does the harmonic mean used by F1 strongly penalize a classifier when either precision or recall is low?

---

#### Question 2

How is the F1 score calculated from precision and recall?

---

#### Question 3

Why can F1 be useful when balancing precision and recall, and which confusion-matrix information does it not directly include?

---

### Log Loss

#### Question 1

Why can two classifiers with the same correct class predictions receive different log-loss values?

---

#### Question 2

How does log loss penalize a confident incorrect probability differently from accuracy, and when is that distinction useful?

---

#### Question 3

For a correctly labeled example, how does assigning a lower probability to the true class affect its log-loss contribution?

## Regression Metrics

### MAE

#### Question 1

When might MAE be preferable to RMSE, and how do its units and response to large errors affect its interpretation?

---

#### Question 2

How is mean absolute error calculated from a set of observed and predicted values?

---

#### Question 3

If predictions differ from observations by 2, 1, and 3 units, what is the MAE, and how should it be interpreted in the target's units?

---

### MSE

#### Question 1

What effect does squaring residuals have on MSE's sensitivity to large errors, and why are its squared target units less intuitive?

---

#### Question 2

How is mean squared error calculated from observed and predicted values?

---

#### Question 3

If the residuals are 1, 2, and 3, what is the MSE, and why does the largest residual contribute disproportionately?

---

### RMSE

#### Question 1

How does RMSE combine the stronger penalty on large errors associated with squared residuals with an interpretation in the target's original units?

---

#### Question 2

How is RMSE obtained from MSE, and why does taking the square root restore the target's units?

---

#### Question 3

When comparing MAE and RMSE on the same predictions, what does a relatively large RMSE suggest about the error distribution?

---

### R²

#### Question 1

How does R² compare a regression model with predicting the target mean, and what does a negative R² indicate?

---

#### Question 2

Why can R² alone be insufficient for judging practical prediction error, and how does adjusted R² change when an unnecessary predictor is added?

---

#### Question 3

How does R² compare the residual variation with the variation around the target mean, and why is it not expressed in the target's units?

## Calibration

### Platt Scaling

#### Question 1

How does Platt scaling transform a classifier's score into a probability, and what roles do the learned parameters and sigmoid play?

---

#### Question 2

Why should Platt scaling be fitted on data separate from the original model's training data, and does calibration necessarily change the predicted class?

---

#### Question 3

What limitation can arise when a flexible relationship between model scores and probabilities cannot be represented well by a sigmoid?

---

### Isotonic Regression

#### Question 1

What monotonic constraint does isotonic regression impose when mapping model scores to probabilities, and how does that differ from assuming a sigmoid-shaped mapping?

---

#### Question 2

Why can isotonic regression's greater flexibility be useful with more calibration data but increase overfitting risk with little calibration data?

---

#### Question 3

What does the monotonic constraint imply about the relative calibrated probabilities assigned to two model scores?

## LLM Evaluation

### Golden Datasets

#### Question 1

What makes a golden dataset a trusted reference beyond simply being a test set, and why can carefully reviewed labels matter more than dataset size?

---

#### Question 2

How can a versioned golden dataset support reproducible regression testing, and why should evaluation inspect changed examples as well as aggregate metrics?

---

#### Question 3

How can a golden dataset cover common, rare, difficult, and failure cases without confusing balanced class coverage with the production data distribution?

