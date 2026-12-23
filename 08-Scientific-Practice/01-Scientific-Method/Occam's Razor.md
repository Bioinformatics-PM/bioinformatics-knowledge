---
aliases:
  - Ockham's Razor
  - Principle of Parsimony
  - Law of Parsimony
  - Lex Parsimoniae
  - Rasoir d'Ockham
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis]]"
  - "[[Falsifiability]]"
  - "[[Abductive Reasoning]]"
related:
  - "[[Maximum Parsimony]]"
  - "[[Model Selection]]"
  - "[[Substitution Model Selection]]"
  - "[[Overfitting]]"
  - "[[Bias-Variance Tradeoff]]"
  - "[[Cross-Validation]]"
  - "[[Bayesian Inference]]"
  - "[[Scientific Model]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Stanford Encyclopedia of Philosophy]]"
  - "[[The Logic of Scientific Discovery (Popper)]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
---

# Occam's Razor

> [!abstract]
> Among explanations that fit the evidence equally well, prefer the one with fewer assumptions: in practice, count mechanisms or free parameters, and make a more complex model earn its extra parts with data.

## Definition

**Occam's razor** (or Ockham's razor) is a principle of simplicity, best known in its ontological form: "Entities are not to be multiplied beyond necessity." Simplicity principles appear from ancient to modern times, and modern formulations are connected only very tenuously to William of Ockham himself.[^sep] In science it is a rule of preference: between hypotheses that account for the evidence comparably well, choose the one that posits fewer entities, mechanisms or adjustable parameters. It never licenses a simpler explanation that fits worse.

## Why it matters

- **Phylogenetics.** Maximum parsimony picks the tree that requires the fewest changes,[^durbin] and likelihood methods choose the substitution model by penalized fit ([[Maximum Parsimony]], [[Substitution Model Selection]], [[08-phylogenetic-engine]]).
- **Omics statistics.** With thousands of genes and a hundred samples, a flexible model can fit noise perfectly; penalties and held-out data are the razor in statistical form ([[Overfitting]], [[Cross-Validation]]).
- **Interpretation.** One mechanism explaining several observations beats a separate coincidence for each, unless the data demand them ([[Abductive Reasoning]]).

## Core (L2)

### Adequacy first, then simplicity

The razor is a tie-breaker. Two quantities are worth counting separately: the number of kinds of things an explanation posits (a second gene, an extra regulatory loop), and the number of free parameters a model adjusts to the data. The razor is a methodological preference, not a claim that nature is simple: biology is full of redundancy and exceptions. Its defenses are about the inquirer: Popper preferred simpler theories because they are more testable.[^popper] A straight line through two points is fixed, so a third point can refute it; a parabola needs four points before it can fail.

### More parameters always fit at least as well

When models are **nested** (the simple one is a special case of the complex one), adding parameters can never worsen the fit to the training data. Fit alone therefore always votes for complexity. The polynomial fits in the Computational representation show it: training error falls at every degree, while error on new data is lowest for the true degree, 2. A complex model must be judged on data it did not see, or with a penalty for its parameters ([[Bias-Variance Tradeoff]]).

### Parsimony in phylogenetics

Maximum parsimony scores each candidate tree by the minimum number of character changes it needs, and prefers the tree with the fewest.[^durbin] For one binary character on four taxa:

```text
character:  A=1  B=0  C=1  D=0

tree ((A,B),(C,D))      tree ((A,C),(B,D))
  A   B   C   D            A   C   B   D
   \ /     \ /              \ /     \ /
    +-------+                +-------+
  2 changes needed         1 change needed
```

The razor has a cost here: parsimony can be **statistically inconsistent**, converging on the wrong tree as data accumulate when some branches are much longer than others (long-branch attraction).[^felsenstein] "Fewest changes" is itself a model, adequate only when changes are rare and rates comparable ([[Maximum Likelihood Phylogenetics]]).

## Advanced (L3)

**Penalized fit.** The Akaike and Bayesian information criteria trade fit against the number of parameters $k$; BIC penalizes each parameter more heavily for large samples and so tends to select smaller models.[^islr] Cross-validation reaches a similar goal empirically, by estimating error on held-out data ([[Model Selection]]).

**The Bayesian Occam's razor.** In Bayesian model comparison, no penalty has to be added: a complex model can predict a greater variety of data sets, so it spreads its probability thinly and pays an **Occam factor** for its extra parameters.[^mackay] The figure shows the mechanism for a Mendelian question: a model with no free parameter concentrates its predictions; a flexible one cannot.

![[bayesian-occam-razor-segregation.svg]]

## Mathematical representation

- **Nested fit.** If $\mathcal{M}_1 \subset \mathcal{M}_2$, then $\min_{\theta \in \mathcal{M}_2} \mathrm{RSS}(\theta) \le \min_{\theta \in \mathcal{M}_1} \mathrm{RSS}(\theta)$, where $\mathrm{RSS}$ is the residual sum of squares on the training data.
- **Information criteria.** With maximized likelihood $\hat L$, $k$ free parameters and $n$ observations:[^islr]
$$\mathrm{AIC} = 2k - 2\ln \hat L, \qquad \mathrm{BIC} = k \ln n - 2\ln \hat L,$$
smaller is better. BIC's penalty per parameter exceeds AIC's when $\ln n > 2$, that is $n \ge 8$. For Gaussian errors, $-2\ln \hat L = n \ln(\mathrm{RSS}/n)$ plus a constant shared by all models.
  > [!tip] In plain words
  > Both scores add a price per parameter to a measure of misfit, so an extra parameter must earn its place by improving the fit enough. AIC charges 2 per parameter; with 100 observations, BIC charges about 4.6.
- **Evidence and Bayes factor.** For model $H$ with parameters $\theta$ and prior $p(\theta \mid H)$:
$$P(D \mid H) = \int P(D \mid \theta, H)\, p(\theta \mid H)\, d\theta, \qquad B_{01} = \frac{P(D \mid H_0)}{P(D \mid H_1)}.$$
MacKay approximates the evidence as the best-fit likelihood times an Occam factor, the ratio of the posterior to the prior width of $\theta$, always below 1 for a parameter that the data constrain.[^mackay]
  > [!tip] In plain words
  > Instead of judging a model on its best setting, average how well it predicts the data over all its possible settings, each weighted by how plausible it was beforehand. $B_{01}$ divides this average for one model by the same average for the other.
- **Segregation example.** A heterozygous parent transmits allele A to $k$ of $n$ offspring. $H_0$: Mendelian, $p = 1/2$. $H_1$: unknown $p$ with a uniform prior. Then $P(k \mid H_0) = \binom{n}{k} 2^{-n}$ and, by the Beta integral, $P(k \mid H_1) = \int_0^1 \binom{n}{k} p^k (1-p)^{n-k}\, dp = \frac{1}{n+1}$, so $B_{01} = \binom{n}{k}\, 2^{-n} (n+1)$.

## Computational representation

Polynomials of increasing degree fitted to invented data generated by a quadratic plus noise:

```python
import math
import numpy as np

rng = np.random.default_rng(12)
def truth(x):
    return 1.0 + 2.0 * x - 3.0 * x ** 2
x_train = rng.uniform(0, 1, 30)
y_train = truth(x_train) + rng.normal(0, 0.1, 30)
x_test = rng.uniform(0, 1, 2000)
y_test = truth(x_test) + rng.normal(0, 0.1, 2000)

n = len(x_train)
print("degree  k   train MSE   AIC      BIC      test MSE")
for degree in range(0, 8):
    coef = np.polyfit(x_train, y_train, degree)
    rss = float(np.sum((np.polyval(coef, x_train) - y_train) ** 2))
    k = degree + 2                                   # coefficients + noise variance
    minus2loglik = n * math.log(rss / n)             # Gaussian, up to an additive constant
    aic = minus2loglik + 2 * k
    bic = minus2loglik + k * math.log(n)
    test_mse = float(np.mean((np.polyval(coef, x_test) - y_test) ** 2))
    print(f"{degree:4d} {k:3d}   {rss / n:.5f}  {aic:8.2f} {bic:8.2f}   {test_mse:.5f}")
```

```text
degree  k   train MSE   AIC      BIC      test MSE
   0   2   0.18433    -46.73   -43.93   0.14495
   1   3   0.05211    -82.63   -78.43   0.06120
   2   4   0.00855   -134.86  -129.25   0.01053
   3   5   0.00842   -133.30  -126.29   0.01096
   4   6   0.00839   -131.41  -123.01   0.01114
   5   7   0.00822   -130.05  -120.24   0.01147
   6   8   0.00817   -128.21  -117.00   0.01168
   7   9   0.00748   -128.88  -116.27   0.01898
```

Training error decreases at every degree; AIC, BIC and test error all reach their minimum at degree 2, the true model. Beyond it, the extra coefficients fit noise.

## Worked example

> [!example] Segregation distortion or Mendel? (invented counts)
> A heterozygous parent transmits allele A to $k = 14$ of $n = 20$ offspring.
> 1. **Best fit.** $H_1$ fits best at $\hat p = 0.7$. Its maximized likelihood ratio over $H_0$ is $0.7^{14}\, 0.3^{6} / 0.5^{20} = 5.18$: fit alone favors the flexible model, as it always does (the ratio is 1 only at $k = 10$).
> 2. **Evidence of $H_0$.** $\binom{20}{14} 2^{-20} = 38{,}760 / 1{,}048{,}576 = 0.0370$.
> 3. **Evidence of $H_1$.** $1/21 = 0.0476$, whatever $k$ is: the flexible model bets equally on every outcome.
> 4. **Bayes factor.** $B_{01} = 0.0370 / 0.0476 = 0.776$, so the data favor $H_1$ by only $1/0.776 = 1.29$: inconclusive, far weaker than the 5.18 of step 1.
> 5. **Reading the figure.** $H_0$ wins whenever $7 \le k \le 13$, where its bars rise above the flat line of $H_1$. At $k = 17$, $B_{01} = 0.023$ and distortion is favored about 44 to 1.

## Common misconceptions

> [!warning] "Occam's razor says the simplest explanation is usually true"
> It ranks explanations that fit comparably well; it says nothing about how often nature is simple. A simple explanation that misfits the data loses.

> [!warning] "Simpler means shorter to state"
> Simplicity depends on what is counted. For statistical models, count the free parameters adjusted to the data, not the length of the formula.

> [!warning] "Parsimony methods are the safe default because of the razor"
> Maximum parsimony can converge on the wrong tree under long-branch attraction.[^felsenstein] Minimizing changes is an assumption about evolution, not a neutral principle.

> [!warning] "Adding a parameter is overfitting"
> Only if the improvement in fit is smaller than what chance would give. When the gain exceeds the penalty (AIC, BIC, Bayes factor) or held-out error drops, the parameter is earned.

## Exercises

> [!question] Exercise 1 (L2)
> For the two trees in the Core section, count the minimum number of changes for a second character, A=1, B=1, C=0, D=0. Combining both characters, which tree does parsimony prefer?

> [!success]- Solution
> On ((A,B),(C,D)) one change on the internal branch suffices; on ((A,C),(B,D)) two are needed. Totals: tree 1, $2 + 1 = 3$; tree 2, $1 + 2 = 3$. A tie: the razor cannot decide, and more characters (or a model of change) are needed.

> [!question] Exercise 2 (L2)
> On $n = 200$ alignment columns, model A has $k = 2$ and $\ln \hat L = -520.4$; model B has $k = 5$ and $\ln \hat L = -516.1$ (invented). Compute AIC and BIC. Which model does each choose?

> [!success]- Solution
> AIC: A $= 4 + 1040.8 = 1044.8$, B $= 10 + 1032.2 = 1042.2$, so AIC picks B. BIC, with $\ln 200 = 5.298$: A $= 10.6 + 1040.8 = 1051.4$, B $= 26.5 + 1032.2 = 1058.7$, so BIC picks A. B gains 8.6 in $-2\ln \hat L$ for 3 extra parameters: worth more than AIC's penalty of 6, less than BIC's 15.9. Report the disagreement rather than hide it.

> [!question] Exercise 3 (L3, Python)
> Write `bayes_factor_mendel(k, n)` and evaluate it for $n = 20$ and $k = 10, 14, 17$, next to the maximized likelihood ratio of $H_1$ over $H_0$.

> [!success]- Solution
> ```python
> import math
>
> def bayes_factor_mendel(k: int, n: int) -> float:
>     """B01 = P(k | p = 1/2) / P(k | p ~ Uniform(0, 1))."""
>     return math.comb(n, k) * 0.5 ** n * (n + 1)
>
> for k in (10, 14, 17):
>     p_hat = k / 20
>     lr_ml = (p_hat ** k * (1 - p_hat) ** (20 - k)) / 0.5 ** 20
>     print(f"k={k}: B01 = {bayes_factor_mendel(k, 20):.3f}, max-likelihood ratio H1/H0 = {lr_ml:.2f}")
> ```
> Output: `k=10: B01 = 3.700, max-likelihood ratio H1/H0 = 1.00`, `k=14: B01 = 0.776, max-likelihood ratio H1/H0 = 5.18`, `k=17: B01 = 0.023, max-likelihood ratio H1/H0 = 223.35`. The best-fit ratio never favors $H_0$; the evidence does at $k = 10$, by 3.7 to 1. That asymmetry is the Occam factor at work.

> [!question] Exercise 4 (L3)
> In the polynomial table, degree 7 has the lowest training error but the highest test error of all models of degree 2 or more. Explain this with the razor, then say why BIC is stricter than AIC here.

> [!success]- Solution
> The degree-7 model has enough freedom to follow the noise of 30 training points; what it learned about the noise does not transfer to new points, so test error rises ([[Overfitting]]). With $n = 30$, BIC charges $\ln 30 = 3.40$ per parameter against AIC's 2, so its values rise faster with degree. Both still select degree 2: going to degree 3 lowers $-2\ln \hat L$ by only 0.44 (from the AIC column, $1.56 - 2$), below either penalty.

## Mastery checklist

- [ ] 1 Recognized: I can state Occam's razor and say that it ranks explanations of comparable fit.
- [ ] 2 Understood: I can explain why nested models always fit better and why parsimony in phylogenetics can mislead.
- [ ] 3 Practiced: I can compute AIC, BIC and a simple Bayes factor, and read the Occam factor from them.
- [ ] 4 Applied: I choose model complexity in Lab analyses with held-out data or penalized criteria, and report when criteria disagree.
- [ ] 5 Explained: I can teach the Bayesian Occam's razor with the segregation figure, and the limits of the razor in biology.

## References

[^sep]: [[Stanford Encyclopedia of Philosophy]], entry "Simplicity": the ontological formulation of Occam's razor, simplicity principles from ancient to modern times, and the tenuous connection of modern formulations to William of Ockham.
[^popper]: [[The Logic of Scientific Discovery (Popper)]], part on simplicity (preferring more testable theories) and corroboration.
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 7 "Building phylogenetic trees" (parsimony methods).
[^felsenstein]: [[Inferring Phylogenies (Felsenstein)]], material on parsimony and its statistical consistency.
[^islr]: [[An Introduction to Statistical Learning (James)]], material on model selection (AIC, BIC and cross-validation).
[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], ch. 28 "Model Comparison and Occam's Razor".
