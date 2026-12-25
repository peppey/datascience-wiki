## PAC Learning

### Question 1

What do the terms **"Probably"** and **"Approximately"** mean in the PAC model?

---

### Question 2

Why does a hypothesis class with a high VC dimension require more data?

---

### Question 3

How is PAC learning related to ERM?

---

### Question 4

Why does a small training error not automatically guarantee PAC learning?

---

## Bias-Variance Trade-off & Regularization

### Question 5

Why does a very complex model often have high variance?

---

### Question 6

Why can regularization help even though the training error increases?

---

### Question 7

What is the difference between underfitting and overfitting?

---

### Question 8

Why can more training data improve generalization?

---

## Empirical Risk Minimization (ERM)

### Question 9

What does ERM optimize directly: true risk or empirical risk?

---

### Question 10

Why can a model with perfect training error still generalize poorly?

---

### Question 11

What role does the hypothesis class play in ERM?

---

### Question 12

Why does ERM require generalization bounds?

---

## Kernel Methods

### Question 13

Why does a kernel not need to explicitly compute the feature space?

---

### Question 14

What does a kernel describe intuitively?

---

### Question 15

Why can kernel SVMs learn nonlinear decision boundaries?

---

### Question 16

What role does regularization play in SVMs?

---

## Regularization

### Question 17

Why can a model with higher training error generalize better?

---

### Question 18

What is the difference between L1 and L2 regularization?

---

### Question 19

Why can regularization reduce overfitting?

---

### Question 20

How is Structural Risk Minimization related to regularization?

---

## Uniform Convergence

### Question 21

Why is it not sufficient to only consider the training error of a model?

---

### Question 22

What does the Hoeffding inequality describe intuitively?

---

### Question 23

Why does a large hypothesis class require more data for Uniform Convergence to hold?

---

### Question 24

How are Uniform Convergence and overfitting related?

---

## Universal Approximation Theorem

### Question 25

What does the Universal Approximation Theorem state intuitively?

---

### Question 26

Why does the theorem not mean that neural networks automatically create good models?

---

### Question 27

Why do neural networks require activation functions?

---

### Question 28

How is model expressiveness related to overfitting?

---

## VC-Dimension & Rademacher Complexity

### Question 29

Why does a linear classifier in two-dimensional space have a VC dimension of 3?

---

### Question 30

Why does a hypothesis class with a larger VC dimension generally require more training data?

---

### Question 31

What advantages does Rademacher Complexity have over VC dimension for modern machine learning models?

---

## No Free Lunch Theorem

### Question 32

What does the No Free Lunch Theorem say about the average performance of learning algorithms when no assumptions are made about the data distribution?

---

### Question 33

How do the assumptions of a linear model and a neural network affect which data patterns each may learn well?

---

### Question 34

Why does learning require inductive bias, and how can model assumptions support generalization to unseen examples?

---

## Double Descent

### Question 35

How does the double-descent pattern differ from the classical relationship between model size and test error?

---

### Question 36

How can test error behave as model size becomes very large, contrary to the classical expectation of continued overfitting?

---

### Question 37

What conclusion about generalization would be premature if test error rises for a range of model sizes but later decreases again?