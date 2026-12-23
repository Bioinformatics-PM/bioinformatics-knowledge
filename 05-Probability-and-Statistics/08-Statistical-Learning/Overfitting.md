---
aliases:
  - Overfit
  - Over-fitting
  - Underfitting
  - Surapprentissage
  - Surajustement
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Supervised Learning]]"
  - "[[Loss Function]]"
  - "[[Train-Test Split]]"
  - "[[Multiple Linear Regression]]"
related:
  - "[[Bias-Variance Tradeoff]]"
  - "[[Cross-Validation]]"
  - "[[Occam's Razor]]"
  - "[[Regularization]]"
  - "[[Feature Selection]]"
  - "[[Curse of Dimensionality]]"
  - "[[Data Leakage]]"
  - "[[Multiple Testing Correction]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[MIT 6.036 - Introduction to Machine Learning]]"
  - "[[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]]"
---

# Overfitting

> [!abstract]
> A model overfits when it learns the noise of its training data along with the signal: it looks excellent on the examples it was fitted to and disappoints on new ones.

## Definition

A fitted model **overfits** when it follows patterns of the training sample that are due to chance rather than to the true relationship between inputs and output, so that it has a small training error but a larger test error than a less flexible model would have.[^isl2][^6036] **Underfitting** is the opposite failure: a model too rigid to capture the signal, with high error on training and test data alike.

## Why it matters

- **Omics data are built to overfit.** An expression study measures about 20,000 genes on tens to hundreds of patients ($p \gg n$). With more parameters than samples, a linear model fits any labels perfectly, informative or not ([[Statistical Learning]], Core below).
- **Selection overfits too.** Choosing the "best" genes, the best model or the best penalty on the same data that measure performance inflates the result. Ambroise and McLachlan showed that gene selection done on all samples before cross-validation gives optimistic error rates for microarray classifiers.[^ambroise]
- **It explains the validation toolbox.** [[Train-Test Split]] and [[Cross-Validation]] exist to detect overfitting, [[Regularization]] and [[Feature Selection]] to limit it, and the [[Bias-Variance Tradeoff]] to explain it.

## Core (L2)

### Training error falls, test error does not

As a model becomes more flexible (more parameters, fewer constraints), its **training error** keeps decreasing; its **test error** on new data from the same population first decreases, then rises again, a U shape.[^isl2] For nested models the first half is guaranteed: the bigger model contains the smaller one, so its best training fit can only be as good or better ([[Occam's Razor]] shows it with polynomials of increasing degree). Training error therefore cannot choose complexity; only data the model did not see, or a penalty for complexity, can.[^isl2][^isl6]

### What "complexity" means

| Model | Complexity knob | More flexible when |
|---|---|---|
| [[Multiple Linear Regression]] | number of predictors, polynomial degree | more terms |
| [[K-Nearest Neighbors Algorithm]] | number of neighbours $k$ | $k$ smaller |
| [[Ridge Regression]], [[Lasso]] | penalty $\lambda$ | $\lambda$ smaller |
| [[Decision Tree]] | depth, leaf size | deeper tree |
| Gene-expression classifier | number of genes used | more genes |

### Bio: 20,000 genes and 100 patients

A linear classifier with an intercept and $p$ genes has $p + 1$ coefficients. With $n = 100$ patients, as soon as $p + 1 \ge n$ (and the expression profiles are linearly independent, which is the generic case), the system "fitted value = label" has an exact solution ([[System of Linear Equations]], [[Matrix Rank]]): every patient is classified correctly, whatever the labels. ISL makes the same point for least squares: with $p \ge n$ the fit has zero residuals even when the predictors are unrelated to the response.[^isl6]

In the simulation of the Computational representation, only 5 genes carry signal. The figure averages 20 simulated data sets:

![[overfitting-genes-versus-patients.svg]]

Training accuracy reaches 1.00 at 80 to 90 genes; test accuracy peaks at about 0.80 with the 5 true genes and falls toward chance as noise genes are added. A perfect training fit is the **expected** outcome in $p \gg n$ data, so it is not evidence of anything.

### How to recognize it

- A large gap between training and validation performance (the definition, made operational by a [[Train-Test Split]]).
- Training accuracy at or near 100 % on noisy biological labels.
- Coefficients or selected genes that change completely when a few samples are removed (high variance, see [[Bias-Variance Tradeoff]]).
- Performance that collapses on an independent cohort.

### What to do

More data, a simpler model, a penalty ([[Regularization]]), fewer features chosen honestly ([[Feature Selection]] inside [[Cross-Validation]]), and averaging many models ([[Bootstrap Aggregating]]) all reduce overfitting. Each trades some flexibility for stability; how much to trade is chosen on held-out data.

## Advanced (L3)

### Overfitting by selection

Parameters are not the only thing a data set can be fitted to. Any choice guided by the data (which genes, which normalization, which model, which penalty) is a fit, and its quality must be measured on data that did not guide it. Ambroise and McLachlan analysed two microarray data sets (colon cancer and leukemia): selecting genes on all samples and then cross-validating the classifier gave optimistic error rates, while performing the selection inside each cross-validation fold gave estimates of about 15 % and 5 %.[^ambroise] The mechanism is the one behind [[Multiple Testing Correction]]: among thousands of genes, some correlate with the labels by chance, and picking the best of many noisy scores guarantees an optimistic score. Reusing a test set to compare many models has the same effect ([[Cross-Validation#Advanced (L3)|nested cross-validation]], [[Data Leakage]]).

### Counting effective parameters

For least squares the optimism has an exact form (derived below): with $k$ fitted coefficients and noise variance $\sigma^2$, the expected training error is lower than the in-sample prediction error by $2\sigma^2 k / n$. This is why Mallows' $C_p$ adds $2 d \hat\sigma^2 / n$ to the training error of a model with $d$ predictors.[^isl6] For a linear smoother $\hat{\mathbf y} = S \mathbf y$ (ridge regression, splines, $k$-NN regression), the trace of $S$ plays the role of $k$: an effective number of parameters, or degrees of freedom.

### Interpolation without disaster

The figure shows something the U-shaped picture does not predict: test accuracy is worst exactly when parameters equal patients, and partially recovers beyond. Past that threshold, `lstsq` returns the **minimum-norm** solution among all exact fits, which spreads the weight over thousands of genes and is less erratic than the unique fit at the threshold. This "double descent" is discussed in ISL for neural networks that interpolate their training data yet generalize.[^isl10] It does not rescue the gene classifier here (0.54 with 20,000 genes, against 0.80 with the right 5), and it does not make training error informative.

## Mathematical representation

**Errors.** Training data $\mathcal D = \{(x_i, y_i)\}_{i=1}^n$ are drawn independently from a distribution $P$; a learning method returns $\hat f_{\mathcal D}$; $\ell$ is the [[Loss Function]].

$$\overline{\mathrm{err}} = \frac{1}{n} \sum_{i=1}^n \ell\big(y_i, \hat f_{\mathcal D}(x_i)\big), \qquad \mathrm{Err} = \mathbb E_{(X, Y) \sim P}\Big[\ell\big(Y, \hat f_{\mathcal D}(X)\big)\Big].$$

> [!tip] In plain words
> Both are average losses. The first is measured on the data used for training, like testing a student on exercises already solved in class. The second ($\mathbb E$ means "average") is over new cases, like the exam.

$\overline{\mathrm{err}}$ is the training error, $\mathrm{Err}$ the test (generalization) error; $\mathrm{Err} - \overline{\mathrm{err}}$ is the **generalization gap**. A model $\hat f_2$ overfits relative to a simpler $\hat f_1$ when $\overline{\mathrm{err}}(\hat f_2) < \overline{\mathrm{err}}(\hat f_1)$ but $\mathrm{Err}(\hat f_2) > \mathrm{Err}(\hat f_1)$.

**Exact fit when $p + 1 \ge n$.** Let $A \in \mathbb R^{n \times (p+1)}$ be the design matrix (a column of ones and the $p$ genes). If $\operatorname{rank} A = n$, the columns of $A$ span $\mathbb R^n$, so $A\beta = \mathbf y$ has a solution for **every** label vector $\mathbf y$. Zero training error is then a property of the shapes of the matrices, not of the data.

**Optimism of least squares.** Assume $\mathbf y = \mathbf f + \boldsymbol\varepsilon$ with $\mathbb E[\boldsymbol\varepsilon] = 0$, $\operatorname{Cov}(\boldsymbol\varepsilon) = \sigma^2 I_n$, and $\mathbf f$ in the column space of $A$, which has rank $k$. The fit is $\hat{\mathbf y} = H \mathbf y$, where $H$ is the [[Orthogonal Projection]] onto that space, so $H\mathbf f = \mathbf f$ and $\operatorname{tr} H = k$.

- Residuals: $\mathbf y - \hat{\mathbf y} = (I - H)\boldsymbol\varepsilon$, so $\mathbb E\,\|\mathbf y - \hat{\mathbf y}\|^2 = \sigma^2 \operatorname{tr}(I - H) = \sigma^2 (n - k)$.
- New responses $\mathbf y' = \mathbf f + \boldsymbol\varepsilon'$ at the same inputs: $\mathbf y' - \hat{\mathbf y} = \boldsymbol\varepsilon' - H\boldsymbol\varepsilon$, so $\mathbb E\,\|\mathbf y' - \hat{\mathbf y}\|^2 = n\sigma^2 + \sigma^2 k$.

Dividing by $n$:

$$\mathbb E[\text{training MSE}] = \sigma^2\,\frac{n - k}{n}, \qquad \mathbb E[\text{in-sample test MSE}] = \sigma^2\,\frac{n + k}{n}, \qquad \text{gap} = \frac{2\sigma^2 k}{n}.$$

> [!tip] In plain words
> Each extra parameter absorbs a little of the noise: the training error goes down, and the error on new measurements goes up by the same amount. With $\sigma^2 = 1$, $n = 50$ and $k = 5$, they are 0.9 and 1.1, a gap of 0.2.

At $k = n$ the training error is 0 and the test error $2\sigma^2$: the fit reproduces the noise exactly and adds it to every prediction.

## Computational representation

A toy version of the expression study: 100 training patients, 1,000 new patients, 20,000 standardized genes, a subtype driven by genes 0 to 4 plus noise (all data invented). The classifier is least squares on labels $\pm 1$, using the first $m$ genes.

```python
import numpy as np

rng = np.random.default_rng(0)
n_train, n_test, p = 100, 1000, 20_000          # patients, new patients, genes (invented data)

def simulate(n):
    """Toy standardized expression matrix; the subtype depends on genes 0-4 only."""
    X = rng.normal(size=(n, p))
    score = X[:, :5].sum(axis=1) + rng.normal(0, 1.5, n)
    return X, np.where(score > 0, 1, -1)

X_tr, y_tr = simulate(n_train)
X_te, y_te = simulate(n_test)

def accuracy(m, labels):
    """Least-squares linear classifier on the first m genes (minimum-norm solution if m + 1 > n)."""
    A_tr = np.column_stack([np.ones(n_train), X_tr[:, :m]])
    A_te = np.column_stack([np.ones(n_test), X_te[:, :m]])
    beta = np.linalg.lstsq(A_tr, labels, rcond=None)[0]
    return np.mean(np.sign(A_tr @ beta) == labels), np.mean(np.sign(A_te @ beta) == y_te)

print("genes  parameters  train acc  test acc")
for m in (5, 20, 50, 90, 99, 1000, 20_000):
    tr, te = accuracy(m, y_tr)
    print(f"{m:6d}  {m + 1:9d}     {tr:.2f}      {te:.2f}")

shuffled = rng.permutation(y_tr)                  # labels no longer linked to expression
tr, te = accuracy(20_000, shuffled)
print(f"shuffled labels, all genes: train {tr:.2f}, test {te:.2f}")
```

Output:

```text
genes  parameters  train acc  test acc
     5          6     0.78      0.81
    20         21     0.82      0.76
    50         51     0.94      0.67
    90         91     1.00      0.60
    99        100     1.00      0.59
  1000       1001     1.00      0.55
 20000      20001     1.00      0.54
shuffled labels, all genes: train 1.00, test 0.47
```

With shuffled labels, which carry no biology at all, training accuracy is still 1.00. The figure above repeats this simulation on 20 data sets and averages the curves.

## Worked example

> [!example] Three points, two models (invented data)
> Observations $(x, y)$: $(0, 1.0)$, $(1, 2.9)$, $(2, 3.1)$.
>
> 1. **Line** (2 parameters), least squares: $\bar x = 1$, $\bar y = 2.333$, slope $= \frac{\sum (x - \bar x)(y - \bar y)}{\sum (x - \bar x)^2} = \frac{1.333 + 0 + 0.767}{2} = 1.05$, intercept $= 2.333 - 1.05 = 1.283$. Residuals $-0.283, 0.567, -0.283$; training RSS $= 0.482$.
> 2. **Quadratic** (3 parameters = 3 points): solve $a = 1$, $a + b + c = 2.9$, $a + 2b + 4c = 3.1$, giving $b = 2.75$, $c = -0.85$. It passes through every point: training RSS $= 0$.
> 3. **New observation** $(3, 4.2)$: the line predicts $1.283 + 3.15 = 4.43$ (error 0.23); the quadratic predicts $1 + 8.25 - 7.65 = 1.60$ (error 2.60).
> 4. **Reading**: the quadratic spent its third parameter bending toward the noise in $y = 2.9$; with as many parameters as points, a zero training error was guaranteed and said nothing about the curve.

## Common misconceptions

> [!warning] "100 % training accuracy shows the genes are informative"
> With more parameters than samples, any labels can be fitted exactly, including shuffled ones (output above). Only performance on samples that played no part in fitting or choosing the model is evidence.

> [!warning] "Overfitting is a deep-learning problem"
> A linear model on 20,000 genes overfits, and so does a simple classifier whose genes were selected on all the data.[^ambroise] The cause is the ratio of flexibility (including choices) to information, not the type of model.

> [!warning] "Adding a variable can only help, since the fit improves"
> The training fit improves by construction; the test error can rise ([[Coefficient of Determination]] increases with every added predictor). Improvement must be measured on held-out data or with a penalized criterion.[^isl6]

> [!warning] "A model checked on a validation set cannot be overfitted"
> If the same validation set was used to compare many models, genes or settings, the winner has been fitted to it. Keep a final test set untouched, or use nested [[Cross-Validation]].

## Exercises

> [!question] Exercise 1 (L2)
> Four classifiers of tumour subtype give these mean squared errors (invented): A train 0.10, validation 0.12; B train 0.05, validation 0.09; C train 0.01, validation 0.30; D train 0.20, validation 0.22. Which overfits, which underfits, and which would you keep?

> [!success]- Solution
> C overfits: the lowest training error and by far the largest gap (0.29). D underfits: both errors are high and close, so it misses signal rather than learning noise. B has the lowest validation error and a small gap: keep B, and confirm it on a test set that was not used for this comparison.

> [!question] Exercise 2 (L2)
> A study fits a linear classifier with an intercept to 20,000 genes measured on 100 patients and reports 100 % training accuracy. How many coefficients does the model have, why was 100 % essentially guaranteed, and what should be reported instead?

> [!success]- Solution
> 20,001 coefficients for 100 equations. If the 100 patient profiles (with the intercept column) are linearly independent, which is the generic case for continuous measurements, the design matrix has rank 100 and the equations "fitted value = label" have exact solutions for any labels. Report the accuracy on held-out patients ([[Train-Test Split]]) or a cross-validated estimate with all gene selection inside the folds ([[Cross-Validation]]).

> [!question] Exercise 3 (L2, Python)
> After running the code above, fit the classifier to the shuffled labels with 5 genes and with 99 genes. Predict the training accuracy in each case before running, then explain the test accuracies.

> [!success]- Solution
> ```python
> for m in (5, 99):
>     tr, te = accuracy(m, shuffled)
>     print(f"shuffled labels, {m} genes: train {tr:.2f}, test {te:.2f}")
> # shuffled labels, 5 genes: train 0.63, test 0.46
> # shuffled labels, 99 genes: train 1.00, test 0.56
> ```
>
> With 6 parameters the model can fit only a little noise (0.63 instead of 0.50); with 100 parameters it fits all of it. Test accuracy measures the agreement of a classifier fitted to noise with the true subtypes: around 0.5, but a single fit can land a few points above or below, because its random weights on genes 0 to 4 may happen to point with or against the real signal. Training accuracy here measures capacity, not biology.

> [!question] Exercise 4 (L3)
> A team ranks 20,000 genes by their correlation with relapse in all 100 patients, keeps the top 50, and reports a 10-fold cross-validated accuracy of 0.95 for a classifier on those 50 genes. Explain why this estimate is biased and how to obtain an honest one.

> [!success]- Solution
> The ranking used the labels of every patient, including those later placed in each test fold, so the test folds helped choose the features: among 20,000 genes, about 1,000 reach $p < 0.05$ by chance alone, and the top 50 include genes that correlate with relapse only in this sample. Honest estimate: inside each fold, rank and select genes on the training part only, fit, then evaluate on the held-out part; the selection is part of the method being validated. Ambroise and McLachlan showed this bias on microarray data and recommended exactly this external cross-validation (or bootstrap).[^ambroise]

> [!question] Exercise 5 (L3)
> For least squares with $n = 100$ observations, $k = 20$ coefficients and $\sigma^2 = 1$, compute the expected training MSE and the expected in-sample test MSE. Check with a simulation, then give the number of coefficients at which the training MSE is half the noise variance.

> [!success]- Solution
> From the optimism formula: training $= (100 - 20)/100 = 0.80$, test $= (100 + 20)/100 = 1.20$, gap $2 \cdot 20/100 = 0.40$.
>
> ```python
> import numpy as np
> rng = np.random.default_rng(0)
> n, k = 100, 20
> A = np.column_stack([np.ones(n), rng.normal(size=(n, k - 1))])
> H = A @ np.linalg.pinv(A)                         # projection onto the column space
> train, test = [], []
> for _ in range(4000):
>     y, y_new = rng.normal(size=n), rng.normal(size=n)   # f = 0: pure noise, sigma^2 = 1
>     fit = H @ y
>     train.append(np.mean((y - fit) ** 2))
>     test.append(np.mean((y_new - fit) ** 2))
> print(round(np.mean(train), 3), round(np.mean(test), 3))   # 0.801 1.199
> ```
>
> Training MSE $= \sigma^2/2$ when $(n - k)/n = 1/2$, i.e. $k = 50$: half the observations' worth of noise has been absorbed by the fit, and the test MSE is then 1.5.

## Mastery checklist

- [ ] 1 Recognized: I can define overfitting and underfitting in terms of training and test error.
- [ ] 2 Understood: I can explain why training error always falls with complexity and why $p + 1 \ge n$ guarantees a perfect fit.
- [ ] 3 Practiced: I can simulate a $p \gg n$ data set and show the gap between training and test accuracy, including with shuffled labels.
- [ ] 4 Applied: on a real expression data set, I report held-out performance with every data-driven choice (genes, penalty) made inside the training data.
- [ ] 5 Explained: I can teach selection bias, the optimism formula $2\sigma^2 k/n$ and why interpolation does not always mean disaster.

## References

[^isl2]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 2 "Statistical Learning" (training versus test MSE, flexibility, overfitting).
[^isl6]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 6 "Linear Model Selection and Regularization" ($C_p$ and the training-error correction; considerations in high dimensions, perfect fit when $p \ge n$).
[^isl10]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 10 "Deep Learning" (interpolation and double descent).
[^6036]: [[MIT 6.036 - Introduction to Machine Learning]], foundations (representation, over-fitting, generalization).
[^ambroise]: [[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]], Ambroise C, McLachlan GJ, *PNAS* 99(10):6562-6566: selection bias when genes are chosen before cross-validation; corrected error estimates of about 15 % (colon) and 5 % (leukemia).
