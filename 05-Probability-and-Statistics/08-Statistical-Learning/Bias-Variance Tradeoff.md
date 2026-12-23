---
aliases:
  - Bias-Variance Decomposition
  - Bias-Variance Trade-off
  - Compromis biais-variance
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Estimator]]"
  - "[[Expected Value]]"
  - "[[Variance]]"
  - "[[Loss Function]]"
  - "[[Overfitting]]"
related:
  - "[[Cross-Validation]]"
  - "[[K-Nearest Neighbors Algorithm]]"
  - "[[Regularization]]"
  - "[[Ridge Regression]]"
  - "[[Bootstrap Aggregating]]"
  - "[[Random Forest]]"
  - "[[Empirical Bayes]]"
  - "[[Occam's Razor]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
---

# Bias-Variance Tradeoff

> [!abstract]
> The expected error of a prediction splits into noise nobody can remove, a bias from a model too rigid for the truth, and a variance from a model too sensitive to its particular training set; choosing model complexity means balancing the last two.

## Definition

For squared-error loss, the expected test error of a learning method at an input $x_0$, averaged over training sets and over the noise of the new observation, equals the sum of the **irreducible error** (variance of the noise), the **squared bias** of the prediction and its **variance**.[^isl2] More flexible methods usually have lower bias and higher variance; the **tradeoff** is that the complexity minimizing the total error is in between.[^isl2]

This note is about the error of a **prediction** $\hat f(x_0)$. The same quantities for an estimator of a parameter (bias, variance, mean squared error of $S^2$, shrinkage) are in [[Estimator]].

## Why it matters

- **Every model has a complexity knob**: $k$ in [[K-Nearest Neighbors Algorithm|k-NN]], the penalty in [[Ridge Regression]] and [[Lasso]], tree depth, the number of genes. The tradeoff says why an intermediate value wins and [[Cross-Validation]] says which one.
- **Small biological data sets are variance-dominated.** With a few replicates or a hundred patients, a deliberately biased model (shrunken, sparse, linear) often predicts better than a flexible one; the same logic drives shrinkage of noisy per-gene estimates ([[Estimator#Shrinkage: buying precision with bias]], [[Empirical Bayes]]).
- **It explains ensembles.** Averaging many high-variance trees lowers variance without adding much bias ([[Bootstrap Aggregating]], [[Random Forest]]).[^isl8]

## Core (L2)

### Three sources of error

Model the response as $Y = f(X) + \varepsilon$, with noise $\varepsilon$ of mean 0 and variance $\sigma^2$, independent of $X$. A method trained on a random training set returns $\hat f$. At a fixed input $x_0$:[^isl2]

$$\mathbb E\big[(Y_0 - \hat f(x_0))^2\big] = \underbrace{\sigma^2}_{\text{irreducible}} + \underbrace{\big(\mathbb E[\hat f(x_0)] - f(x_0)\big)^2}_{\text{squared bias}} + \underbrace{\operatorname{Var}\big(\hat f(x_0)\big)}_{\text{variance}}.$$

> [!tip] In plain words
> The average squared error adds up three things. Think of darts: the target itself shakes (noise), the throws are centered away from the target (bias), and they scatter around their own center (variance).

- **Irreducible error**: even the true $f$ cannot predict the noise of a new observation.
- **Bias**: how far the *average* prediction, over all training sets the study could have drawn, is from the truth. A straight line fitted to a curved relationship is biased whatever the sample size.
- **Variance**: how much the prediction changes from one training set to another. A model that chases individual points has high variance.

All three are non-negative, so the test error can never fall below $\sigma^2$.

### Flexibility moves error from bias to variance

| Knob | Lower bias, higher variance when |
|---|---|
| $k$ in $k$-NN | $k$ decreases |
| Polynomial degree, number of predictors | it increases |
| Penalty $\lambda$ ([[Regularization]]) | $\lambda$ decreases |
| Tree depth | the tree grows deeper |

More training data lowers variance at fixed flexibility, which is why bigger data sets can afford more flexible models. The figure decomposes the error of $k$-NN regression on a known curve (code in Computational representation):

![[bias-variance-knn-regression.svg]]

With $k = 50$ every prediction is the mean of all 50 responses: almost no variance, but the sine curve is flattened (squared bias 0.53). With $k = 1$ the bias is tiny but each prediction is a single noisy point (variance $\sigma^2 = 0.09$). The total is U-shaped, with its minimum at $k = 8$. This is the U-shaped test error of [[Overfitting]], explained term by term.[^isl2]

### Choosing complexity in practice

The decomposition needs the true $f$, which is unknown in real data. It is a way of thinking, not a computation you run on a data set: in practice the **total** test error is estimated for each candidate complexity, with a [[Train-Test Split]] or [[Cross-Validation]], and the minimum is chosen.[^isl5]

### Classification

With class labels the error is a misclassification rate rather than a squared error. The ideal is the **Bayes classifier**, which assigns each $x_0$ to its most probable class; its error rate, the **Bayes error rate**, plays the role of the irreducible error.[^isl2] The tradeoff remains: a $k$-NN classifier with $k = 1$ draws a jagged, unstable boundary and one with a very large $k$ a boundary that is too smooth, and an intermediate $k$ is closest to the Bayes boundary.[^isl2] The decomposition is no longer a simple sum (Common misconceptions).

## Advanced (L3)

### k-NN regression in closed form

Fix the training inputs $x_1, \dots, x_n$ and let $N_k(x_0)$ be the $k$ nearest. The prediction $\hat f(x_0) = \frac1k \sum_{i \in N_k(x_0)} y_i$ averages $k$ independent responses, so

$$\operatorname{Var}\big(\hat f(x_0)\big) = \frac{\sigma^2}{k}, \qquad \operatorname{Bias}\big(\hat f(x_0)\big) = \frac1k \sum_{i \in N_k(x_0)} f(x_i) - f(x_0).$$

> [!tip] In plain words
> Averaging $k$ neighbors divides the variance of the noise by $k$: from 4 down to 1 with $k = 4$. But the neighbors are not exactly at $x_0$. The bias is the average of the true values where they stand, minus the true value at $x_0$.

Variance falls as $1/k$; bias grows as the neighbourhood reaches inputs where $f$ differs from $f(x_0)$. The code computes both exactly and checks the total by simulation.

### Linear models: variance counts parameters

For least squares with $p$ coefficients and fitted values $\hat{\mathbf y} = H\mathbf y$, the variance of the fit averaged over the training inputs is $\frac1n \sum_i \operatorname{Var}(\hat y_i) = \sigma^2 \operatorname{tr}(H)/n = \sigma^2 p / n$ (Exercise 4). Each parameter adds $\sigma^2/n$ of variance; it pays off only if it removes more than that in squared bias. The optimism formula of [[Overfitting#Counting effective parameters]] is the same computation seen from the training error.

### Averaging lowers variance

If $B$ predictions each have variance $s^2$ and pairwise correlation $\rho$, their average has variance

$$\rho\, s^2 + \frac{1 - \rho}{B}\, s^2,$$

while its bias is that of a single prediction. Bagging averages models fitted to bootstrap samples to reduce variance, and random forests decorrelate the trees (lower $\rho$) to reduce it further.[^isl8] The first term explains why adding trees stops helping: correlation sets a floor.

> [!tip] In plain words
> Averaging only shrinks what differs between the predictions. What they share, the first term, stays however many are averaged. With $s^2 = 1$, $\rho = 0.3$ and 100 predictions, the variance is 0.3 + 0.007 = 0.307, not 0.01.

### Beyond the U

For heavily over-parameterized models that interpolate the training data (neural networks, minimum-norm least squares with $p \gg n$), test error can fall again after the interpolation threshold: **double descent**.[^isl10] The decomposition still holds at each complexity; what changes is that past the threshold, the method's implicit preference for small-norm solutions controls variance. [[Overfitting#Interpolation without disaster]] shows the threshold on simulated expression data.

## Mathematical representation

Let $\mathcal D$ be the random training set, $\hat f = \hat f_{\mathcal D}$, and $Y_0 = f(x_0) + \varepsilon_0$ a new observation with $\varepsilon_0$ independent of $\mathcal D$, $\mathbb E[\varepsilon_0] = 0$, $\operatorname{Var}(\varepsilon_0) = \sigma^2$. Write $\bar f(x_0) = \mathbb E_{\mathcal D}[\hat f(x_0)]$. Then

$$Y_0 - \hat f(x_0) = \varepsilon_0 + \big(f(x_0) - \bar f(x_0)\big) + \big(\bar f(x_0) - \hat f(x_0)\big).$$

> [!tip] In plain words
> The miss on a new observation is cut into three pieces: the noise of that observation, the usual miss of the method, and the luck of this training set. The average prediction $\bar f$ is subtracted once and added once, so the total is unchanged.

Square and take expectations. The three cross terms vanish: $\varepsilon_0$ has mean 0 and is independent of the other two; $f(x_0) - \bar f(x_0)$ is a constant; $\bar f(x_0) - \hat f(x_0)$ has mean 0 by definition of $\bar f$. Hence

$$\mathbb E\big[(Y_0 - \hat f(x_0))^2\big] = \sigma^2 + \big(f(x_0) - \bar f(x_0)\big)^2 + \mathbb E\big[(\hat f(x_0) - \bar f(x_0))^2\big].$$

> [!tip] In plain words
> Squaring the three pieces gives three squares and some cross products. The cross products are zero on average, so only the squares are left: noise, squared bias and variance. The sign $\mathbb E$ means "average over training sets and new observations".

The **expected test error** of the method is this quantity averaged over the distribution of $x_0$. The decomposition is a property of the **method** (training procedure plus sample size), not of one fitted model.

## Computational representation

$k$-NN regression on $f(x) = \sin(2\pi x)$, 50 fixed training inputs on $[0, 1]$, noise $\sigma = 0.3$, 19 test inputs (a toy setting, no real data). Bias and variance are computed exactly from the formulas above; the last column re-estimates the total from 4,000 simulated training sets.

```python
import numpy as np

rng = np.random.default_rng(1)
n, sigma = 50, 0.3
x = np.linspace(0, 1, n)                          # fixed training inputs
def f(t):
    return np.sin(2 * np.pi * t)                  # true function (invented example)
x0 = np.linspace(0.05, 0.95, 19)                  # test inputs

def neighbours(k):
    """Indices of the k training inputs closest to each test input."""
    return np.argsort(np.abs(x0[:, None] - x[None, :]), axis=1, kind="stable")[:, :k]

def decomposition(k):
    """Squared bias and variance of k-NN regression, averaged over the test inputs."""
    idx = neighbours(k)
    bias2 = np.mean((f(x0) - f(x)[idx].mean(axis=1)) ** 2)
    return bias2, sigma ** 2 / k

def simulated_error(k, reps=4000):
    """Monte Carlo test MSE: new training sets and new responses at x0."""
    idx = neighbours(k)
    Y = f(x) + rng.normal(0, sigma, (reps, n))
    pred = Y[:, idx].mean(axis=2)
    y0 = f(x0) + rng.normal(0, sigma, (reps, len(x0)))
    return np.mean((y0 - pred) ** 2)

print(" k   bias^2  variance  noise   total  simulated")
for k in (1, 3, 5, 9, 15, 25, 50):
    b2, v = decomposition(k)
    print(f"{k:2d}  {b2:.4f}   {v:.4f}   {sigma**2:.2f}  {b2 + v + sigma**2:.4f}   {simulated_error(k):.4f}")
```

Output:

```text
 k   bias^2  variance  noise   total  simulated
 1  0.0009   0.0900   0.09  0.1809   0.1793
 3  0.0009   0.0300   0.09  0.1209   0.1214
 5  0.0011   0.0180   0.09  0.1091   0.1091
 9  0.0049   0.0100   0.09  0.1049   0.1052
15  0.0259   0.0060   0.09  0.1219   0.1229
25  0.0716   0.0036   0.09  0.1652   0.1651
50  0.5263   0.0018   0.09  0.6181   0.6179
```

The simulated totals agree with the decomposition to within Monte Carlo error. Between $k = 1$ and $k = 9$, variance falls from 0.090 to 0.010 while squared bias barely moves; beyond, bias takes over.

## Worked example

> [!example] One test point, three choices of k (invented values)
> At $x_0$, $f(x_0) = 1.0$ and $\sigma^2 = 0.09$. The nearest training inputs, in order of distance, have true values $f = 1.0, 0.9, 0.8, 0.5, 0.4$.
>
> | $k$ | Mean of $f$ over neighbours | Squared bias | Variance $\sigma^2/k$ | Total ($+\,\sigma^2$) |
> |---:|---:|---:|---:|---:|
> | 1 | 1.00 | 0 | 0.090 | 0.180 |
> | 3 | 0.90 | 0.010 | 0.030 | 0.130 |
> | 5 | 0.72 | 0.078 | 0.018 | 0.186 |
>
> Going from 1 to 3 neighbours costs 0.010 in bias and saves 0.060 in variance; going to 5 costs 0.068 more in bias to save only 0.012. $k = 3$ wins at this point. The best $k$ depends on how fast $f$ changes near $x_0$ and on $\sigma^2$, which is why it is tuned on data.

## Common misconceptions

> [!warning] "I can compute the bias and variance of my model on my data"
> Both terms need the true $f$ and the spread over many training sets, neither of which a real study has. On real data one estimates the total error ([[Cross-Validation]]); the split into bias and variance is computed only in simulations like the one above, or approximated (for example the variance by refitting on [[Bootstrap]] samples).

> [!warning] "An unbiased model is the best model"
> Total error is what matters. A biased model with low variance often predicts better, exactly as a shrunken estimator can have lower mean squared error than an unbiased one ([[Estimator]]).

> [!warning] "Variance here is the variance of the data"
> The variance term is the spread of the **prediction** $\hat f(x_0)$ across possible training sets. The spread of the data around $f$ is the separate, irreducible $\sigma^2$.

> [!warning] "Bias and variance add up for any loss"
> The additive split comes from expanding a square. With 0-1 loss, only the side of the decision threshold matters: if $P(Y = 1 \mid x_0) = 0.9$, a model that always outputs probability 0.6 is biased, yet it classifies $x_0$ exactly as the true probabilities would, at no extra cost. Bias and variance still guide intuition for classifiers, but they interact instead of adding.

## Exercises

> [!question] Exercise 1 (L2)
> For each change, say whether bias or variance typically increases: (a) increasing $k$ in $k$-NN; (b) increasing the ridge penalty $\lambda$; (c) adding interaction terms to a regression; (d) doubling the number of training samples at fixed model.

> [!success]- Solution
> (a) Bias increases (larger neighbourhoods average over inputs where $f$ differs), variance decreases. (b) Bias increases (coefficients are pulled toward 0), variance decreases. (c) Variance increases (more parameters to estimate, each adding about $\sigma^2/n$), bias decreases or stays. (d) Variance decreases; bias is unchanged for a fixed model class, since it measures the gap between the average fit and the truth.

> [!question] Exercise 2 (L2)
> At $x_0$, $f(x_0) = 2.0$ and $\sigma^2 = 0.25$. The nearest training inputs have $f = 2.0, 1.8, 1.6, 1.2$. Compute the expected test error at $x_0$ for $k = 1, 2, 4$ and choose $k$.

> [!success]- Solution
> - $k = 1$: bias 0, variance 0.25, total $0.25 + 0 + 0.25 = 0.500$.
> - $k = 2$: mean 1.9, squared bias 0.01, variance 0.125, total 0.385.
> - $k = 4$: mean 1.65, squared bias 0.1225, variance 0.0625, total 0.435.
>
> $k = 2$ is best: the fourth neighbour (1.2) brings more bias than the variance it removes.

> [!question] Exercise 3 (L2)
> In the figure, why is the expected test error about 0.62 at $k = 50$, and why does the variance curve reach exactly 0.09 at $k = 1$?

> [!success]- Solution
> At $k = 50$ all training points are neighbours of every test point, so the prediction is the overall mean of $y$, close to 0 for a full sine period. The squared bias is then about the average of $\sin^2$ over the test inputs (0.53), plus noise 0.09 and a tiny variance $0.09/50$: about 0.62. At $k = 1$ the prediction is one response, whose variance is the noise variance $\sigma^2 = 0.3^2 = 0.09$.

> [!question] Exercise 4 (L3, Python)
> With the same $x$, $f$ and $\sigma$ as in the code, fit polynomials of degree 1, 3, 5 and 9 by least squares. Using the hat matrix $H$, compute the squared bias $\frac1n\|\mathbf f - H\mathbf f\|^2$ and the average variance $\sigma^2 \operatorname{tr}(H)/n$ at the training inputs. Which degree minimizes the total, and why does variance grow linearly with degree?

> [!success]- Solution
> ```python
> fx = f(x)
> for d in (1, 3, 5, 9):
>     A = np.vander(x, d + 1)                       # columns x^d, ..., x, 1
>     H = A @ np.linalg.pinv(A)                     # projection onto polynomials of degree d
>     bias2 = np.mean((fx - H @ fx) ** 2)
>     var = sigma ** 2 * np.trace(H) / n
>     print(f"degree {d}: bias^2 {bias2:.4f}  variance {var:.4f}  total {bias2 + var + sigma**2:.4f}")
> # degree 1: bias^2 0.2103  variance 0.0036  total 0.3039
> # degree 3: bias^2 0.0051  variance 0.0072  total 0.1023
> # degree 5: bias^2 0.0000  variance 0.0108  total 0.1008
> # degree 9: bias^2 0.0000  variance 0.0180  total 0.1080
> ```
>
> Degree 5 wins narrowly. $\operatorname{Var}(H\mathbf y) = \sigma^2 H H^\top = \sigma^2 H$ because $H$ is a symmetric projection, so the average variance is $\sigma^2 \operatorname{tr}(H)/n = \sigma^2 (d + 1)/n$: each coefficient adds $0.09/50 = 0.0018$. Past degree 5 the sine is already fitted almost exactly, so extra coefficients add only variance.

> [!question] Exercise 5 (L3)
> Derive the variance of the average of $B$ predictions with common variance $s^2$ and pairwise correlation $\rho$. Evaluate it for $s^2 = 1$, $\rho = 0.3$, $B = 10$ and $B = 100$, and explain what this says about bagging and random forests.

> [!success]- Solution
> $\operatorname{Var}\big(\frac1B \sum_b T_b\big) = \frac{1}{B^2}\big(B s^2 + B(B - 1)\rho s^2\big) = \rho s^2 + \frac{1 - \rho}{B} s^2$. With $\rho = 0.3$: $0.3 + 0.07 = 0.37$ for $B = 10$ and $0.3 + 0.007 = 0.307$ for $B = 100$. Adding models quickly reaches the floor $\rho s^2$; lowering it requires less correlated models, which is what random forests do by restricting each split to a random subset of predictors.[^isl8]

## Mastery checklist

- [ ] 1 Recognized: I can name the three terms of the decomposition and say which one no model can remove.
- [ ] 2 Understood: I can explain, for $k$-NN, polynomial degree and a penalty, which direction moves bias and which moves variance.
- [ ] 3 Practiced: I can derive the decomposition and compute bias and variance by simulation for a known function.
- [ ] 4 Applied: I choose the complexity of a real model by estimating its test error over a grid, and I can say whether the chosen model is bias- or variance-limited.
- [ ] 5 Explained: I can teach why averaging helps, why the additive form is special to squared error, and how double descent fits with the classical U.

## References

[^isl2]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 2 "Statistical Learning" (the bias-variance trade-off; the Bayes classifier and Bayes error rate; K-nearest neighbors with small and large K).
[^isl5]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 5 "Resampling Methods" (estimating test error by cross-validation).
[^isl8]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 8 "Tree-Based Methods" (bagging as variance reduction by averaging; random forests decorrelate the trees).
[^isl10]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 10 "Deep Learning" (interpolation and double descent).
