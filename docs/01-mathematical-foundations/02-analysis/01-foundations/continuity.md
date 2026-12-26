# Continuity

## TL;DR

A function $f$ is **continuous** at a point $x_0$ if:

$$
\boxed{
\lim_{x\to x_0}f(x)=f(x_0)
}
$$

This means that the function has no gap, jump, or undefined value at $x_0$.

---

## Definition

A function is continuous at $x_0$ if all three conditions hold:

1. $f(x_0)$ exists.
2. $\lim_{x\to x_0}f(x)$ exists.
3. The limit equals the function value:

$$
\lim_{x\to x_0}f(x)=f(x_0)
$$

A function is **continuous** if it is continuous at every point of its domain.

---

## Uniform Continuity

Ordinary continuity allows the choice of $\delta$ to depend on the point $x$. A function $f:D\to Y$ between metric spaces is **uniformly continuous** on $D$ if:

$$
\boxed{\forall\varepsilon>0\;\exists\delta>0\;\forall x,y\in D:\quad d_D(x,y)<\delta\;\Rightarrow\;d_Y(f(x),f(y))<\varepsilon}
$$

For real-valued functions on a subset of $\mathbb{R}$, the distances are absolute differences. The important distinction is the quantifier order:

* **Continuity on $D$:** $\forall x\in D\;\forall\varepsilon>0\;\exists\delta>0\;\forall y\in D$.
* **Uniform continuity on $D$:** $\forall\varepsilon>0\;\exists\delta>0\;\forall x,y\in D$.

The same $\delta$ must work throughout the domain, independently of $x$ and $y$. Uniform continuity implies continuity, but not conversely.

### Heine–Cantor Theorem

Every continuous function from a **compact metric space** to a metric space is uniformly continuous. In $\mathbb{R}$, closed bounded intervals are compact.

### Example

The function $f(x)=x^2$ is continuous on $\mathbb{R}$ but not uniformly continuous there. Take $x_n=n$ and $y_n=n+\frac{1}{n}$ for positive integers $n$. Then

$$
|x_n-y_n|=\frac{1}{n}\to0,
\qquad
|f(y_n)-f(x_n)|=2+\frac{1}{n^2}\to2.
$$

The inputs become arbitrarily close while their outputs stay separated, contradicting uniform continuity (for example, for $\varepsilon=1$). On any closed bounded interval $[a,b]$, however, $x^2$ is uniformly continuous by Heine–Cantor.

The [Universal Approximation Theorem](../../../02-ml-models-theory/04-deep-learning-models/01-foundations/universal-approximation-theorem.md) often assumes a compact input domain and uses uniform approximation of continuous functions. Uniform continuity on that domain follows from Heine–Cantor; it does not itself guarantee that a trained network achieves a desired approximation error.

---

## Typical Functions

Many common functions are continuous on their domains:

* **Polynomials**, e.g. $f(x)=x^2+3x+1$
* **Exponential functions**, e.g. $f(x)=e^x$
* **Trigonometric functions**, e.g. $\sin(x)$ and $\cos(x)$
* **Rational functions**, as long as the denominator is not zero
* **Roots**, wherever they are defined

For example,

$$
f(x)=\frac{1}{x}
$$

is continuous on

$$
(-\infty,0)\cup(0,\infty)
$$

but is not defined at $x=0$.

---

## Piecewise Functions

For a piecewise-defined function, the transition points need to be checked separately.

For example:

$$
f(x)=
\begin{cases}
x^2 & x<1\
2x-1 & x\geq1
\end{cases}
$$

At $x=1$, continuity requires:

$$
\lim_{x\to1^-}f(x)
=\lim_{x\to1^+}f(x)
=f(1)
$$

Here:

$$
\lim_{x\to1^-}x^2=1
$$

and

$$
\lim_{x\to1^+}(2x-1)=1
$$

while:

$$
f(1)=1.
$$

Therefore, $f$ is continuous at $x=1$.

---

## Key Idea

To check continuity:

$$
\boxed{
\text{Limit exists}
\quad+\quad
\text{Function value exists}
\quad+\quad
\text{Both are equal}
}
$$

For piecewise functions, the **transition points** are particularly important.
