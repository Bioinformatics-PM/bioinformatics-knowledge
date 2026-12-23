---
aliases:
  - Cost Function
  - Objective Function
  - Squared Error Loss
  - Cross-Entropy Loss
  - Log Loss
  - Hinge Loss
  - Fonction de perte
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Supervised Learning]]"
  - "[[Classification]]"
  - "[[Likelihood Function]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Normal Distribution]]"
  - "[[Bernoulli Distribution]]"
related:
  - "[[Least Squares]]"
  - "[[Linear Regression]]"
  - "[[Logistic Regression]]"
  - "[[Support Vector Machine]]"
  - "[[Gradient Descent]]"
  - "[[Convex Function]]"
  - "[[Optimization Problem]]"
  - "[[Regularization]]"
  - "[[Kullback-Leibler Divergence]]"
  - "[[Shannon Entropy]]"
  - "[[Measure of Central Tendency]]"
  - "[[Generalized Linear Model]]"
  - "[[Neural Network]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Stanford - Statistical Learning with Python]]"
  - "[[MIT 6.036 - Introduction to Machine Learning]]"
---

# Loss Function

> [!abstract]
> A loss function scores how bad a prediction is; training a model means making the average loss on the training data as small as possible, so the choice of loss decides what the model actually learns.

## Definition

A **loss function** $L(y, \hat y) \ge 0$ measures the cost of predicting $\hat y$ when the truth is $y$, with $L = 0$ for a perfect prediction. A supervised learner is fitted by minimizing the average loss over the training data, possibly plus a penalty on model complexity.[^6036][^isl6] The standard choices are:

- **squared error** $(y - \hat y)^2$ for regression, whose average is the mean squared error (MSE);[^isl2]
- **0-1 loss** $I(y \neq \hat y)$ for classification, whose average is the error rate;[^isl2]
- **cross-entropy** (log loss) $-\log \hat p_y$, minus the log of the probability given to the true class, for probabilistic classifiers such as [[Logistic Regression]] and [[Neural Network|neural networks]];[^isl10]
- **hinge loss** $\max(0, 1 - y f(x))$ with $y \in \{-1, +1\}$, the loss of the [[Support Vector Machine]].[^isl9]

## Why it matters

- **The model optimizes the loss, not your question.** A pathogenicity classifier trained with cross-entropy and reported with an AUC was optimized for one criterion and judged by another. Knowing the loss tells you what the model is actually good at.
- **The loss chooses the target.** Squared error estimates a conditional mean, absolute error a conditional median, cross-entropy a probability, hinge loss only a side of the boundary (Advanced). A predictor of expression trained with squared error on raw counts is dominated by the most highly expressed genes; on log-transformed values it targets relative (fold) errors instead.
- **Robustness.** One sample with an aberrant value contributes its squared residual: a residual of 10 weighs 100 times one of 1. Absolute error lets that outlier weigh only 10 times as much ([[Outlier]]).
- **Imbalance and costs.** Weighting the loss of rare positives (variants, binding sites) changes what the model learns, a direct way to encode the costs of [[Classification]].
- **Optimization.** The losses above are [[Convex Function|convex]] in the parameters of a linear model, so [[Gradient Descent]] finds the global minimum; the 0-1 loss is not, and is never optimized directly.

## Core (L2)

### Empirical risk

Given training data $(x_i, y_i)$ and a model $f_\theta$ with parameters $\theta$, fitting means solving the [[Optimization Problem]]

$$\hat\theta = \arg\min_\theta \; \frac{1}{n}\sum_{i=1}^{n} L\big(y_i, f_\theta(x_i)\big) \;\big[+\, \lambda\, \mathrm{penalty}(\theta)\big].$$

> [!tip] In plain words
> Among all the settings $\theta$ of the model, keep those with the lowest average loss between predictions and true answers. The optional last term adds a cost, often for large parameters, and $\lambda$ says how heavy that cost is.

The average is the **empirical risk** (training loss). [[Least Squares]] is this recipe with squared loss and a linear $f_\theta$; ridge regression adds $\lambda \sum_j \beta_j^2$ ([[Regularization]]).[^isl6] The training loss is what the optimizer sees; the loss on new data is what matters ([[Train-Test Split]], [[Overfitting]]).

### The catalog

| Loss | Formula | Task | Minimizer targets | Likelihood behind it | Used by |
|---|---|---|---|---|---|
| Squared | $(y - \hat y)^2$ | Regression | Conditional mean | Gaussian noise | Least squares, ridge, neural regression |
| Absolute | $\lvert y - \hat y \rvert$ | Regression | Conditional median | Laplace noise | Robust (median) regression |
| 0-1 | $I(y \neq \hat y)$ | Classification | Bayes classifier | none | Evaluation only |
| Cross-entropy | $-[y \log \hat p + (1 - y)\log(1 - \hat p)]$ | Classification | Class probability | Bernoulli, categorical | Logistic regression, neural networks |
| Hinge | $\max(0, 1 - y f(x))$ | Classification | Sign of the boundary | none | Support vector machine |

### From a likelihood to a loss

Minimizing a loss and maximizing a [[Likelihood Function|likelihood]] are often the same operation: if the model specifies a probability distribution for $y$ given $x$, the natural loss is the negative log-likelihood of one observation ([[Maximum Likelihood Estimation]]).

- **Gaussian noise → squared error.** If $y_i = f_\theta(x_i) + \varepsilon_i$ with $\varepsilon_i \sim \mathcal N(0, \sigma^2)$ independent, then $-\log \mathcal L(\theta) = \frac{n}{2}\log(2\pi\sigma^2) + \frac{1}{2\sigma^2}\sum_i (y_i - f_\theta(x_i))^2$. The first term does not depend on $\theta$: maximum likelihood is least squares.
- **Bernoulli labels → cross-entropy.** If $y_i \in \{0, 1\}$ with $P(y_i = 1) = p_\theta(x_i)$, the likelihood is $\prod_i p_\theta(x_i)^{y_i}(1 - p_\theta(x_i))^{1 - y_i}$, which [[Logistic Regression]] maximizes.[^isl4] Its negative log is the sum of cross-entropies.
- **No likelihood → hinge.** The support vector machine can be written as "loss plus penalty" with the hinge loss, which is close to the logistic regression loss but exactly zero for observations on the correct side of the margin.[^isl9] It comes from a geometric criterion, not from a probability model, and gives no class probabilities.

### The losses side by side

With labels $y \in \{-1, +1\}$ and a real-valued score $f(x)$, all classification losses depend on the **margin** $m = y f(x)$: positive when the score is on the correct side, large when it is confidently correct.

![[classification-loss-functions-margin.svg]]

*The 0-1 loss jumps at $m = 0$ (a score of exactly 0 counts as an error) and is flat elsewhere, so it gives no gradient to follow. Hinge and logistic losses are convex upper bounds of it (the logistic loss is drawn in base 2 so that it passes through $(0, 1)$; the natural-log version only rescales it). Both grow linearly for confident mistakes, while the squared loss also penalizes predictions that are "too correct" ($m > 1$), a poor fit for classification.*

## Advanced (L3)

### What each loss estimates

Minimize the expected loss at a fixed $x$ over the prediction:

- **Squared**: $E[(Y - c)^2 \mid x]$ is minimal at $c = E[Y \mid x]$ (proof in [[Supervised Learning]], Exercise 4).
- **Absolute**: $E[\lvert Y - c \rvert \mid x]$ is minimal at the conditional median ([[Measure of Central Tendency]]); its derivative in $c$ is $P(Y < c \mid x) - P(Y > c \mid x)$, zero at the median.
- **Cross-entropy**: with $P(Y = 1 \mid x) = q$, the expected loss of predicting $p$ is $-q\log p - (1 - q)\log(1 - p)$, minimal at $p = q$. The loss rewards honest probabilities: it is a **proper scoring rule**.
- **Hinge**: minimal at $f = +1$ if $q > 1/2$ and $f = -1$ if $q < 1/2$ (Exercise 5). It recovers the Bayes classifier but discards the probability.

### Cross-entropy, entropy and divergence

For a true class distribution $q$ and a predicted one $p$, the expected log loss is the cross-entropy

$$H(q, p) = -\sum_k q_k \log p_k = H(q) + D_{\mathrm{KL}}(q \,\Vert\, p),$$

the [[Shannon Entropy]] of the truth plus the [[Kullback-Leibler Divergence]] from prediction to truth. $H(q)$ does not depend on the model, so minimizing cross-entropy minimizes the divergence, and $D_{\mathrm{KL}} \ge 0$ with equality only at $p = q$. The irreducible part $H(q)$ is the log-loss analog of the Bayes error.

> [!tip] In plain words
> The average loss is a part that no model can avoid, because the outcome itself is uncertain, plus a part paid for wrong probabilities. For a fair coin predicted at 90 % heads (natural logs): 1.20 = 0.69 + 0.51.

### Choosing a loss for biological data

- **Counts.** Read counts are not Gaussian: their variance grows with the mean. Using the negative log-likelihood of a Poisson model, $\mu - y\log\mu$ up to terms free of $\mu$, or of a negative binomial, is the [[Generalized Linear Model]] answer; squared error on log counts is the quick approximation.
- **Unequal noise.** If each $y_i$ has its own known variance $\sigma_i^2$, the Gaussian likelihood gives a weighted squared loss $\sum_i (y_i - \hat y_i)^2/\sigma_i^2$ (weighted least squares): precise measurements count more.
- **Loss plus penalty.** With $p \gg n$, minimizing the training loss alone interpolates the data; adding a penalty ($\lambda \lVert\beta\rVert_2^2$ for ridge, $\lambda\lVert\beta\rVert_1$ for the lasso) trades training loss for stability.[^isl6] The penalty is tuned by [[Cross-Validation]], never by the training loss.

## Mathematical representation

- **Loss.** $L : \mathcal Y \times \hat{\mathcal Y} \to [0, \infty)$, where $\hat{\mathcal Y}$ is the prediction space: real numbers (regression), probabilities $[0, 1]$ or the simplex (probabilistic classification), real scores (margin-based classification).
- **Risk and empirical risk.** $R(f) = E[L(Y, f(X))]$; $\hat R_n(f) = \frac{1}{n}\sum_{i=1}^n L(y_i, f(x_i))$. Learning minimizes $\hat R_n$ (plus a penalty) as a proxy for $R$.[^6036]
- **Negative log-likelihood as loss.** If the model gives a density $p_\theta(y \mid x)$, $L(y, \theta; x) = -\log p_\theta(y \mid x)$, and minimizing $\hat R_n$ is [[Maximum Likelihood Estimation]]. Gaussian: squared error up to constants; Laplace ($p \propto e^{-\lvert y - \mu\rvert/b}$): absolute error; Bernoulli: binary cross-entropy; categorical with softmax probabilities $p_k$: $-\sum_k y_k \log p_k$ with one-hot $y$.[^isl10]
- **Margin form** ($y \in \{-1, +1\}$, $m = y f(x)$). 0-1: $I(m \le 0)$ (counting a score of exactly 0 as an error); hinge: $\max(0, 1 - m)$; logistic: $\log(1 + e^{-m})$, which equals the binary cross-entropy with $\hat p = \sigma(f(x))$.
- **Convexity.** If $L(y, \cdot)$ is convex and $f_\theta(x) = \theta^\top x$ is linear in $\theta$, then $\theta \mapsto L(y, \theta^\top x)$ is convex (a convex function of an affine map), so the empirical risk is convex ([[Convex Function]]).

## Computational representation

Losses are plain functions of a truth and a prediction; the empirical risk is their average. The code checks three claims of this note on invented data: which constant each loss chooses, that cross-entropy is a negative log-likelihood, and how one confident mistake moves accuracy and cross-entropy.

```python
import math

def squared(y, yhat):            return (y - yhat) ** 2
def absolute(y, yhat):           return abs(y - yhat)
def cross_entropy(y, p):         return -(y * math.log(p) + (1 - y) * math.log(1 - p))  # y in {0,1}
def hinge(y, score):             return max(0.0, 1 - y * score)                          # y in {-1,+1}
def zero_one(y, yhat):           return int(y != yhat)

def mean_loss(loss, ys, preds):
    return sum(loss(y, f) for y, f in zip(ys, preds)) / len(ys)

# 1. which constant prediction minimizes each loss? invented log-expression, one outlier
expr = [5.1, 5.4, 5.0, 5.3, 5.2, 9.8]
grid = [i / 100 for i in range(400, 1001)]
best_sq = min(grid, key=lambda c: mean_loss(squared, expr, [c] * len(expr)))
best_abs = min(grid, key=lambda c: mean_loss(absolute, expr, [c] * len(expr)))
print("mean:", round(sum(expr) / len(expr), 2), "argmin squared:", best_sq)
print("median:", sorted(expr)[2:4], "argmin absolute:", best_abs)

# 2. cross-entropy = negative Bernoulli log-likelihood
y = [1, 0, 1, 1, 0]
p = [0.9, 0.2, 0.6, 0.99, 0.01]
ce = mean_loss(cross_entropy, y, p)
loglik = sum(math.log(pi if yi == 1 else 1 - pi) for yi, pi in zip(y, p))
print("mean cross-entropy:", round(ce, 4), " -loglik/n:", round(-loglik / len(y), 4))

# 3. one confident mistake
p_bad = [0.9, 0.2, 0.6, 0.99, 0.99]           # last sample: predicted 0.99, truth 0
acc = lambda ps: sum((pi >= 0.5) == yi for yi, pi in zip(y, ps)) / len(y)
print("accuracy:", acc(p), "->", acc(p_bad), "| cross-entropy:", round(ce, 3), "->", round(mean_loss(cross_entropy, y, p_bad), 3))
```

Output:

```text
mean: 5.97 argmin squared: 5.97
median: [5.2, 5.3] argmin absolute: 5.2
mean cross-entropy: 0.1719  -loglik/n: 0.1719
accuracy: 1.0 -> 0.8 | cross-entropy: 0.172 -> 1.091
```

The outlier 9.8 drags the squared-loss constant to 5.97, above five of the six values; the absolute loss picks the median (any value from 5.2 to 5.3 is optimal, the grid search returns the first). One confident mistake costs one fifth of the accuracy but multiplies the mean cross-entropy by six: $-\ln 0.01 = 4.6$ for that single sample.

## Worked example

> [!example] Cross-entropy by hand
> A classifier gives coding probabilities $0.9$, $0.6$ and $0.2$ to three transcripts whose true labels are coding, coding and non-coding.
>
> 1. Losses (natural log): $-\ln 0.9 = 0.105$; $-\ln 0.6 = 0.511$; for the non-coding transcript, the probability of the true class is $1 - 0.2 = 0.8$, so $-\ln 0.8 = 0.223$.
> 2. Mean cross-entropy: $(0.105 + 0.511 + 0.223)/3 = 0.280$.
> 3. All three are classified correctly at threshold 0.5, so the 0-1 loss is 0, yet the cross-entropy still rewards making the second prediction more confident: moving $0.6$ to $0.9$ lowers its loss from $0.511$ to $0.105$.
> 4. Had the second transcript received $0.01$, its loss would be $-\ln 0.01 = 4.61$, sixteen times the current mean: cross-entropy punishes confident errors much more than hesitant ones.

## Common misconceptions

> [!warning] "The lowest training loss gives the best model"
> The training loss can always be lowered by a more flexible model, down to zero when $p \ge n$. It measures fit, not prediction; the loss that matters is computed on held-out data ([[Train-Test Split]], [[Overfitting]]).

> [!warning] "Cross-entropy and accuracy measure the same thing"
> Accuracy counts mistakes; cross-entropy also measures confidence. Two models with the same accuracy can differ widely in cross-entropy, and one confidently wrong prediction can dominate the mean (Computational representation).

> [!warning] "Squared error is a neutral default"
> It assumes symmetric noise of constant variance, targets the mean, and lets outliers dominate. For counts, proportions or heavy-tailed data, another loss (or a transformation) matches the data better.

> [!warning] "A support vector machine outputs probabilities"
> The hinge loss is minimized by a score of $\pm 1$, whatever the true probability, as long as it is on the right side of $1/2$ (Advanced). Its scores rank and classify, and must be calibrated separately if probabilities are needed.[^isl9]

## Exercises

> [!question] Exercise 1 (L2)
> True expression values $y = (2, 4, 6)$; predictions $\hat y = (3, 4, 9)$. Compute the MSE and the mean absolute error. Which observation dominates each?

> [!success]- Solution
> Residuals $-1, 0, -3$. MSE $= (1 + 0 + 9)/3 = 3.33$; MAE $= (1 + 0 + 3)/3 = 1.33$. The third observation contributes 9 of 10 units of squared error but only 3 of 4 units of absolute error: squaring amplifies the largest residuals.

> [!question] Exercise 2 (L2)
> Show that the constant $c$ minimizing $\sum_{i=1}^n (y_i - c)^2$ is the sample mean, by setting a derivative to zero.

> [!success]- Solution
> $\frac{d}{dc}\sum_i (y_i - c)^2 = -2\sum_i (y_i - c) = -2\left(\sum_i y_i - nc\right)$, zero at $c = \bar y$. The second derivative $2n > 0$ confirms a minimum. This is least squares with no predictor: the model's intercept-only fit is the mean.

> [!question] Exercise 3 (L2)
> A classifier gives $\hat p = 0.7$ to a positive example. Compute its cross-entropy, hinge loss (score $f = \ln\frac{0.7}{0.3}$, label $+1$) and 0-1 loss at threshold 0.5.

> [!success]- Solution
> Cross-entropy $-\ln 0.7 = 0.357$. Score $f = \ln(7/3) = 0.847$, margin $m = 0.847$, hinge $\max(0, 1 - 0.847) = 0.153$. 0-1 loss: $0$, the prediction is on the correct side. The hinge loss is still positive because the margin is below 1: the SVM wants correct predictions with a margin, not just correct ones.

> [!question] Exercise 4 (L3)
> Assume $y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$ with independent $\varepsilon_i \sim \mathcal N(0, \sigma_i^2)$ and known $\sigma_i$. Derive the loss that maximum likelihood minimizes. What changes if all $\sigma_i$ are equal?

> [!success]- Solution
> $-\log\mathcal L = \sum_i \left[\tfrac12\log(2\pi\sigma_i^2) + \frac{(y_i - \beta_0 - \beta_1 x_i)^2}{2\sigma_i^2}\right]$. The first terms do not depend on $\beta$, so maximum likelihood minimizes $\sum_i (y_i - \beta_0 - \beta_1 x_i)^2/\sigma_i^2$: weighted least squares, each observation weighted by its precision $1/\sigma_i^2$. With equal $\sigma_i$, the weights are equal and factor out: ordinary least squares ([[Linear Regression]]).

> [!question] Exercise 5 (L3)
> Let $q = P(Y = +1 \mid x)$. Show that the expected hinge loss $q\max(0, 1 - f) + (1 - q)\max(0, 1 + f)$ is minimized at $f = +1$ if $q > 1/2$ and at $f = -1$ if $q < 1/2$.

> [!success]- Solution
> Outside $[-1, 1]$ the expected loss only grows: for $f > 1$ it is $(1 - q)(1 + f)$, increasing; for $f < -1$ it is $q(1 - f)$, decreasing in $f$, so larger as $f$ goes down. On $[-1, 1]$ both hinges are active: $q(1 - f) + (1 - q)(1 + f) = 1 + f(1 - 2q)$, linear in $f$. If $q > 1/2$ the slope $1 - 2q$ is negative and the minimum is at $f = 1$; if $q < 1/2$, at $f = -1$. The minimizer only says which class is more probable: the hinge loss estimates the Bayes classifier, not $q$.

> [!question] Exercise 6 (L3, Python)
> With $q = 0.7$, minimize numerically over a grid of scores $f \in [-3, 3]$ the expected logistic loss $q\ln(1 + e^{-f}) + (1 - q)\ln(1 + e^{f})$ and the expected hinge loss, using the functions of the code above. Compare the logistic minimizer with $\ln\frac{q}{1 - q}$.

> [!success]- Solution
> ```python
> q = 0.7
> fs = [i / 1000 for i in range(-3000, 3001)]
> exp_log = lambda f: q * math.log(1 + math.exp(-f)) + (1 - q) * math.log(1 + math.exp(f))
> exp_hinge = lambda f: q * hinge(1, f) + (1 - q) * hinge(-1, f)
> f_log = min(fs, key=exp_log)
> f_hinge = min(fs, key=exp_hinge)
> print("log loss minimizer:", f_log, "-> sigmoid:", round(1 / (1 + math.exp(-f_log)), 3), "| log-odds:", round(math.log(q / (1 - q)), 3))
> print("hinge minimizer:", f_hinge)
> # log loss minimizer: 0.847 -> sigmoid: 0.7 | log-odds: 0.847
> # hinge minimizer: 1.0
> ```
>
> The logistic loss is minimized at the true log-odds, and the sigmoid of the optimal score returns $q = 0.7$ exactly: the loss recovers the probability. The hinge loss returns $f = 1$, the same answer it would give for $q = 0.51$ or $q = 0.99$ (Exercise 5).

## Mastery checklist

- [ ] 1 Recognized: I can write the squared, absolute, 0-1, cross-entropy and hinge losses and say which task each serves.
- [ ] 2 Understood: I can explain empirical risk, why training minimizes a surrogate instead of the 0-1 loss, and how squared error and cross-entropy come from Gaussian and Bernoulli likelihoods.
- [ ] 3 Practiced: I can compute these losses in Python and show numerically which constant or score each one selects.
- [ ] 4 Applied: for a real model (expression predictor, variant classifier), I can say which loss it was trained with, whether that matches the question, and how class weights or a count likelihood would change it.
- [ ] 5 Explained: I can teach what each loss estimates (mean, median, probability, sign), the cross-entropy and KL divergence identity, and why convexity makes these losses trainable.

## References

[^isl2]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 2 "Statistical Learning": the mean squared error and the error rate as measures of quality of fit (chapter number checked against the ISLP lab notebooks, as in [[Statistical Learning]]).
[^isl4]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 4 "Classification": logistic regression coefficients estimated by maximum likelihood.
[^isl6]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 6 "Linear Model Selection and Regularization": ridge regression and the lasso as the residual sum of squares plus a penalty. Taught in the model-selection module of [[Stanford - Statistical Learning with Python]].
[^isl9]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 9 "Support Vector Machines": the support vector classifier written as loss plus penalty, the hinge loss and its closeness to the logistic regression loss.
[^isl10]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 10 "Deep Learning": squared error for quantitative responses and cross-entropy for classification with a softmax output.
[^6036]: [[MIT 6.036 - Introduction to Machine Learning]]: learning formulated as optimization of a loss on training data, with a regularizer; gradient-based training of classifiers and neural networks.
