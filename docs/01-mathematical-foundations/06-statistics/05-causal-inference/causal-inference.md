# Causal Inference

Causal inference aims to estimate how an outcome would change under an intervention, rather than merely predict the outcome from observed variables.

## Association vs. intervention

- **Association:** What is the expected outcome among people who received a treatment?
- **Causation:** What would happen if the same population were assigned that treatment?

Pearl's intervention notation distinguishes the observational distribution $P(Y | X=x)$ from the interventional distribution $P(Y | do(X=x))$. They need not be equal.

For example, employees attending a training program may earn more afterwards. Motivation could influence both their decision to attend and their later earnings. The observed difference may therefore reflect both the training effect and selection bias.

## Potential outcomes

For a binary treatment $T ∈ \{0,1\}$, let $Y(1)$ and $Y(0)$ denote the potential outcomes with and without treatment. The observed outcome is $Y=TY(1)+(1-T)Y(0)$ under consistency. Only one of the two outcomes is observed for each individual (the fundamental problem of causal inference).

The individual treatment effect is $Y(1)-Y(0)$. Common population-level estimands are:

$$\mathrm{ATE}=\mathbb E[Y(1)-Y(0)]$$

$$\mathrm{ATT}=\mathbb E[Y(1)-Y(0)\mid T=1]$$

The conditional average treatment effect (CATE), $\mathbb E[Y(1)-Y(0)\mid X=x]$, describes how effects vary across observable subgroups. A CATE is not an observed individual counterfactual.

## Causal directed acyclic graphs (DAGs)

A DAG represents assumptions about causal relationships. Arrows point from cause to effect. Common structures include:

| Structure | Example | Adjustment for Z when estimating the total effect of T on Y |
|---|---|---|
| Confounder | T ← Z → Y | May be necessary to block a backdoor path |
| Mediator | T → Z → Y | Generally blocks part of the total causal effect |
| Collider | T → Z ← Y | Can introduce a spurious association if conditioned on |

A confounder is a common cause of treatment and outcome. The backdoor criterion states that an adjustment set must contain no descendant of treatment and must block every path between treatment and outcome that starts with an arrow into treatment. It is not generally appropriate to adjust for every available feature.

## Identification and assumptions

An estimand is the causal quantity of interest. **Identification** determines whether it can be expressed using the observed data distribution under stated assumptions; estimation then approximates that quantity from finite data.

With pre-treatment covariates $Z$, a common adjustment strategy requires:

- **Consistency:** the observed outcome equals the potential outcome under the treatment actually received (well-defined treatments).
- **Conditional exchangeability:** $\{Y(0),Y(1)\}\perp T\mid Z$ (no unmeasured confounding given Z).
- **Positivity:** $0<P(T=1\mid Z=z)<1$ for relevant covariate values.
- **No interference:** one individual's treatment does not change another individual's outcome, unless such effects are modeled explicitly.

Under these assumptions, the adjustment formula is:

$$\mathrm{ATE}=\mathbb E_Z[\mathbb E(Y\mid T=1,Z)-\mathbb E(Y\mid T=0,Z)]$$

Exchangeability is not generally testable from observational data alone. Statistical significance, large samples and accurate prediction do not establish it.

## Estimation methods

| Method | Idea | Important caveat |
|---|---|---|
| Randomized controlled trial | Random assignment breaks systematic pre-treatment differences in expectation. | Noncompliance, attrition and interference can complicate interpretation. |
| Outcome regression / g-computation | Model the conditional outcome under both treatments and average predicted differences over the target population. | Relies on an appropriate outcome model or estimator. |
| Matching | Compare treated and untreated individuals with similar measured covariates. | Overlap and balance must be checked; unmeasured confounding remains. |
| Inverse probability weighting (IPW) | Estimate the propensity score $e(Z)=P(T=1\mid Z)$ and weight observations by inverse treatment probabilities. | Very small probabilities can lead to unstable weights and high variance. |
| Double machine learning | Use flexible nuisance models with orthogonal scores and cross-fitting. | Does not remove the need for identification assumptions. |
| Instrumental variables | Use a variable that changes treatment but influences the outcome only through treatment, under additional independence and relevance assumptions. | Often identifies a local effect, not the ATE. |
| Difference-in-differences | Compare changes over time between treated and comparison groups. | Requires suitable parallel-trend and design assumptions. |

## A small simulation

Generate a standard normal confounder Z, assign treatment T with probability sigmoid(Z), and generate the outcome $Y=2T+3Z+ε$, where ε is independent standard normal noise. The true ATE is 2. Compare the naive difference in group means against regression adjusted for Z or inverse probability weighting. Repeat over several seeds to assess bias and variability; inspect propensity-score overlap.

This setup makes the causal effect known, enabling evaluation of estimators rather than pretending that real-world counterfactuals are observed.

## Further reading

- Judea Pearl: *Causality* (2nd ed.).
- Miguel A. Hernán and James M. Robins: *Causal Inference: What If*.
- Scott Cunningham: *Causal Inference: The Mixtape*.

See the existing [statistics quiz questions](../../../13-questions-to-check/01-mathematical-foundations-questions/statistics-questions.md#causal-inference).
