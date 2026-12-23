---
aliases:
  - CV
  - k-Fold Cross-Validation
  - Leave-One-Out Cross-Validation
  - LOOCV
  - Nested Cross-Validation
  - Validation croisée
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
  - "[[Overfitting]]"
  - "[[Bias-Variance Tradeoff]]"
related:
  - "[[Bootstrap]]"
  - "[[Regularization]]"
  - "[[Ridge Regression]]"
  - "[[Lasso]]"
  - "[[Feature Selection]]"
  - "[[Data Leakage]]"
  - "[[Model Selection]]"
  - "[[Multiple Testing Correction]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Stanford - Statistical Learning with Python]]"
  - "[[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]]"
---

# Cross-Validation

> [!abstract]
> Cross-validation estimates how well a learning procedure will predict new samples by rotating which part of the data is held out: fit on the rest, test on the held-out part, repeat, average.

## Definition

**Cross-validation** is a resampling method that estimates the test error of a learning method by repeatedly splitting the data into a part used for fitting and a held-out part used for evaluation, and averaging the held-out errors.[^isl5][^slp] In **$k$-fold** cross-validation the samples are divided at random into $k$ groups (folds) of about equal size; each fold serves once as the validation set while the model is fitted on the other $k - 1$. **Leave-one-out** cross-validation (LOOCV) is the case $k = n$.[^isl5]

## Why it matters

- **Biological data sets are small.** With 80 patients, setting aside 30 % for a single [[Train-Test Split]] wastes data and gives a noisy estimate. Cross-validation uses every sample for testing once and for training $k - 1$ times.
- **Tuning.** The penalty of a [[Lasso]] or [[Ridge Regression]] biomarker model, $k$ in [[K-Nearest Neighbors Algorithm|k-NN]], the depth of a tree: all are chosen by minimizing a cross-validated error ([[Bias-Variance Tradeoff]]).
- **It is easy to do wrong.** Selecting genes on all samples and then cross-validating gives error rates that are far too optimistic.[^ambroise] Selection or preprocessing done outside the folds is a form of [[Data Leakage]].

## Core (L2)

### From one split to k folds

The simplest estimate holds out one random validation set. It has two drawbacks: the estimate depends heavily on which samples landed in the validation set, and the model is fitted on fewer samples than are available, so it tends to overestimate the error of a model fitted on all of them.[^isl5] $k$-fold cross-validation addresses both:

```text
5-fold CV, samples shuffled once, then cut into 5 folds
round 1:  [TEST ] [train] [train] [train] [train]   -> MSE_1
round 2:  [train] [TEST ] [train] [train] [train]   -> MSE_2
round 3:  [train] [train] [TEST ] [train] [train]   -> MSE_3
round 4:  [train] [train] [train] [TEST ] [train]   -> MSE_4
round 5:  [train] [train] [train] [train] [TEST ]   -> MSE_5
CV(5) = average of MSE_1 ... MSE_5
```

For classification, the fold error is the misclassification rate instead of the MSE.[^isl5]

### Leave-one-out

LOOCV fits the model $n$ times, each time leaving out one sample and predicting it. It involves no random partition, so it gives the same result every time.[^isl5] For least-squares linear or polynomial regression it costs a single fit, thanks to a shortcut that uses the leverages $h_i$ (Mathematical representation; checked in Exercise 3).[^isl5]

### Choosing k

| | Bias of the estimate | Variance of the estimate | Cost |
|---|---|---|---|
| Validation set | high (fits on a fraction of the data) | high (one split) | 1 fit |
| $k = 5$ or $10$ | small | moderate | $k$ fits |
| LOOCV ($k = n$) | smallest (fits on $n - 1$) | higher: the $n$ fitted models are almost identical, so their errors are highly correlated | $n$ fits |

$k = 5$ or $k = 10$ is the usual compromise, shown empirically to give estimates with neither excessive bias nor excessive variance.[^isl5]

### Tuning a hyperparameter

1. Choose a grid of values (penalties $\lambda$, values of $k$, depths).
2. Compute the cross-validated error for each value, with the **same folds** for all.
3. Pick the value with the smallest error, or the **one-standard-error rule**: the simplest model whose error is within one standard error of the minimum.[^isl6]
4. Refit the model with that value on **all** the data.

> [!example] Bio: choosing a penalty for a biomarker model
> A panel of 60 genes measured on 80 patients predicts a continuous response marker (invented data, 15 informative genes; code and full table in the Computational representation). Over 9 penalties from 0.1 to 1,000, the 10-fold CV error of ridge regression falls from 8.54 to a minimum of 2.72 at $\lambda = 31.6$, then rises to 5.76. On 5,000 simulated new patients, the true error is also lowest at $\lambda = 31.6$ (1.93). CV overestimates the level, most at small $\lambda$, because each CV model is fitted on 72 patients rather than 80 and a nearly unpenalized 60-gene fit is very sensitive to sample size; it still ranks the penalties correctly.

### Folds must respect the structure of the data

The folds play the role of future samples, so each must be as independent of the training folds as a new sample would be:

- **Groups.** Several samples from one patient, relatives, or homologous proteins go into the same fold (grouped CV), as in a [[Train-Test Split]] by patient or protein family.
- **Class balance.** With 10 cases among 100 samples, a random fold of 10 can contain no case at all; stratified folds keep the class proportions in each fold.
- **Order.** Samples sorted by date, batch or outcome must be shuffled before cutting the folds (Worked example).

## Advanced (L3)

### Everything data-driven goes inside the loop

Cross-validation evaluates a **procedure**: everything that looks at the data to make a choice must be repeated inside each training fold, using only that fold. Ambroise and McLachlan showed that selecting genes on all samples before cross-validation produces optimistically biased error rates on microarray data, and that the cross-validation must be external to the selection.[^ambroise] The Computational representation reproduces the effect on pure noise (40 samples, 5,000 genes, labels unrelated to expression): selecting the top 20 genes before CV gives a mean error of 0.02, selecting them inside each fold gives 0.50, the right answer for a coin flip. Normalization parameters, imputation, batch correction and feature filtering follow the same rule; supervised steps (that use the labels) cause the largest bias.

### Nested cross-validation

When cross-validation chooses among models, the minimum CV error is itself selected, so it is optimistic: among many candidates, the winner is partly the one whose folds happened to be easiest, the same mechanism as the best of many p-values in [[Multiple Testing Correction]]. **Nested CV** estimates the error of the whole procedure, selection included: an outer loop holds out folds for assessment, and an inner CV on each outer training set does the selection.

```mermaid
flowchart TD
    D[All samples] --> O{Outer loop: K folds}
    O -->|K-1 folds| T[Outer training set]
    O -->|1 fold| H[Outer test fold, never used for choices]
    T --> I[Inner k-fold CV on the outer training set]
    I --> S[Choose penalty, genes or model]
    S --> F[Refit on the whole outer training set]
    F --> E[Error on the outer test fold]
    H --> E
    E --> A[Average over the K outer folds: estimate for the whole procedure]
```

On pure noise with 100 candidate panels of 10 random genes, the best panel's own CV error is 0.28; the nested estimate of "pick the best panel by CV" is 0.51, close to the true 0.5 (Computational representation). The final model is still obtained by running the inner selection on all the data; the nested loop only provides an honest estimate of how good it is.

### What the estimate means

Each fold fits a different model, so CV estimates the performance of the **method** at a training size of $n(k-1)/k$, not of one particular fitted model. The estimate is itself variable: the standard error across folds (used by the one-standard-error rule) is a rough guide, because folds share training samples and are not independent. Repeating $k$-fold CV with several random partitions and averaging removes the part of the variability that comes from the partition, not the part that comes from the sample.

## Mathematical representation

Let the samples $\{1, \dots, n\}$ be partitioned into folds $F_1, \dots, F_k$ with sizes $n_j$, and let $\hat f^{(-j)}$ be the model fitted without fold $j$. With [[Loss Function|loss]] $\ell$:

$$\mathrm{MSE}_j = \frac{1}{n_j} \sum_{i \in F_j} \ell\big(y_i, \hat f^{(-j)}(x_i)\big), \qquad \mathrm{CV}_{(k)} = \frac1k \sum_{j=1}^k \mathrm{MSE}_j.$$

> [!tip] In plain words
> Hide one fold, train on the others, and measure the average loss on the hidden one. Do this until each fold has been hidden once, then average the results. With three folds that give 2, 4 and 3, the answer is 3.

With unequal fold sizes, weighting each fold by $n_j / n$ gives the average error per sample. The standard error used by the one-standard-error rule is $\mathrm{SE} = s / \sqrt{k}$, where $s$ is the standard deviation of $\mathrm{MSE}_1, \dots, \mathrm{MSE}_k$.

**LOOCV for least squares.** With hat matrix $H$, fitted values $\hat y_i$ and leverages $h_i = H_{ii}$:[^isl5]

$$\mathrm{CV}_{(n)} = \frac1n \sum_{i=1}^n \left(\frac{y_i - \hat y_i}{1 - h_i}\right)^2.$$

> [!tip] In plain words
> This gives the leave-one-out error without fitting the model $n$ times. Dividing a residual by $1 - h_i$ gives exactly the error on that point if the fit had not seen it. A residual of 2 with a leverage of 0.5 becomes 4.

High-leverage points ($h_i$ close to 1) pull the fit toward themselves, so their training residual understates their prediction error; dividing by $1 - h_i$ inflates it accordingly.

**Tuning.** For a grid $\Lambda$ of hyperparameter values, $\hat\lambda = \arg\min_{\lambda \in \Lambda} \mathrm{CV}_{(k)}(\lambda)$, and the one-standard-error choice is the simplest $\lambda$ with $\mathrm{CV}_{(k)}(\lambda) \le \mathrm{CV}_{(k)}(\hat\lambda) + \mathrm{SE}(\hat\lambda)$. Because $\mathrm{CV}_{(k)}(\hat\lambda) = \min_\lambda \mathrm{CV}_{(k)}(\lambda)$ is a minimum of noisy estimates, $\mathbb E[\min_\lambda \mathrm{CV}_{(k)}(\lambda)] \le \min_\lambda \mathbb E[\mathrm{CV}_{(k)}(\lambda)]$: the selected value's own CV error is biased downward (Exercise 4).

## Computational representation

$k$-fold CV and ridge regression from scratch (NumPy), on the invented 60-gene panel of the example:

```python
import numpy as np

rng = np.random.default_rng(7)

def kfold(n, k, rng):
    """Randomly partition the indices 0..n-1 into k folds of near-equal size."""
    return np.array_split(rng.permutation(n), k)

def ridge(X, y, lam):
    """Ridge fit with unpenalized intercept, solved in the n x n dual form (cheap when p >> n)."""
    xm, ym = X.mean(axis=0), y.mean()
    Xc = X - xm
    beta = Xc.T @ np.linalg.solve(Xc @ Xc.T + lam * np.eye(len(y)), y - ym)
    return lambda Z: ym + (Z - xm) @ beta

def cv_error(X, y, lams, k, rng):
    """k-fold CV mean squared error for each penalty, and its standard error over the folds."""
    errs = np.empty((k, len(lams)))
    for j, test in enumerate(kfold(len(y), k, rng)):
        train = np.setdiff1d(np.arange(len(y)), test)
        for l, lam in enumerate(lams):
            model = ridge(X[train], y[train], lam)
            errs[j, l] = np.mean((y[test] - model(X[test])) ** 2)
    return errs.mean(axis=0), errs.std(axis=0, ddof=1) / np.sqrt(k)

# Invented biomarker study: a 60-gene panel on 80 patients; 15 genes shift a continuous marker
n, p = 80, 60
beta_true = np.zeros(p)
beta_true[:15] = 0.5
X = rng.normal(size=(n, p))
y = X @ beta_true + rng.normal(0, 1, n)
X_new = rng.normal(size=(5000, p))                # 5,000 future patients, to check the estimate
y_new = X_new @ beta_true + rng.normal(0, 1, 5000)

lams = np.logspace(-1, 3, 9)                      # 0.1 to 1,000
cv, se = cv_error(X, y, lams, 10, rng)
print("  lambda   CV MSE (SE)     true test MSE")
for lam, c, s in zip(lams, cv, se):
    true = np.mean((y_new - ridge(X, y, lam)(X_new)) ** 2)
    print(f"{lam:8.1f}   {c:.3f} ({s:.3f})   {true:.3f}")
best = int(np.argmin(cv))
one_se = max(l for l in range(len(lams)) if cv[l] <= cv[best] + se[best])
print(f"lambda_min = {lams[best]:.1f}, lambda_1se = {lams[one_se]:.1f}")
```

Output:

```text
  lambda   CV MSE (SE)     true test MSE
     0.1   8.544 (1.348)   4.047
     0.3   7.181 (1.009)   3.790
     1.0   5.263 (0.639)   3.266
     3.2   3.591 (0.472)   2.604
    10.0   2.737 (0.469)   2.091
    31.6   2.720 (0.594)   1.926
   100.0   3.445 (0.760)   2.361
   316.2   4.692 (0.853)   3.296
  1000.0   5.755 (0.887)   4.147
lambda_min = 31.6, lambda_1se = 31.6
```

Here the one-standard-error rule keeps $\lambda = 31.6$: the next larger penalty (3.445) exceeds $2.720 + 0.594$.

The wrong and the right way to combine gene selection with CV, then nested CV, on pure noise (continuing the same session):

```python
def nearest_centroid(X_tr, y_tr, X_te):
    """Assign each test sample to the closer class mean (Euclidean)."""
    c0, c1 = X_tr[y_tr == 0].mean(axis=0), X_tr[y_tr == 1].mean(axis=0)
    return (((X_te - c1) ** 2).sum(axis=1) < ((X_te - c0) ** 2).sum(axis=1)).astype(int)

def top_genes(X, y, m):
    """The m genes with the largest |difference of class means| / pooled SD."""
    d = X[y == 1].mean(axis=0) - X[y == 0].mean(axis=0)
    s = np.sqrt((X[y == 1].var(axis=0, ddof=1) + X[y == 0].var(axis=0, ddof=1)) / 2)
    return np.argsort(-np.abs(d / s))[:m]

def cv_nc(X, y, folds, choose=None):
    """CV misclassification of nearest centroid; choose(X_train, y_train) picks genes inside each fold."""
    errors = 0
    for test in folds:
        train = np.setdiff1d(np.arange(len(y)), test)
        cols = choose(X[train], y[train]) if choose else slice(None)
        errors += np.sum(nearest_centroid(X[train][:, cols], y[train], X[test][:, cols]) != y[test])
    return errors / len(y)

y_noise = np.repeat([0, 1], 20)                   # 40 samples, two classes of 20
before, inside, flat, nested = [], [], [], []
for rep in range(20):                             # 20 data sets of pure noise, 5,000 genes
    X_noise = rng.normal(size=(40, 5000))
    folds = kfold(40, 5, rng)
    before.append(cv_nc(X_noise[:, top_genes(X_noise, y_noise, 20)], y_noise, folds))  # WRONG
    inside.append(cv_nc(X_noise, y_noise, folds, lambda A, b: top_genes(A, b, 20)))
    panels = [rng.choice(5000, 10, replace=False) for _ in range(100)]       # 100 candidate panels
    flat.append(min(cv_nc(X_noise[:, P], y_noise, folds) for P in panels))
    def best_panel(A, b):                         # inner CV, on the outer training set only
        inner = kfold(len(b), 5, rng)
        return panels[int(np.argmin([cv_nc(A[:, P], b, inner) for P in panels]))]
    nested.append(cv_nc(X_noise, y_noise, folds, best_panel))
for name, v in (("gene selection before CV", before), ("gene selection inside CV", inside),
                ("best of 100 panels, its own CV error", flat), ("nested CV of choosing the best panel", nested)):
    print(f"{name}: {np.mean(v):.2f}")
```

Output:

```text
gene selection before CV: 0.02
gene selection inside CV: 0.50
best of 100 panels, its own CV error: 0.28
nested CV of choosing the best panel: 0.51
```

## Worked example

> [!example] 3-fold CV by hand, and why folds must be shuffled (invented data)
> Six measurements, recorded in increasing order of a time trend: $y = 2, 4, 3, 5, 7, 9$ (mean 5). The "model" predicts the mean of its training values.
>
> 1. **Contiguous folds** $\{2, 4\}$, $\{3, 5\}$, $\{7, 9\}$:
>    - test $\{2, 4\}$, training mean of $3, 5, 7, 9$ is 6: MSE $= (16 + 4)/2 = 10$;
>    - test $\{3, 5\}$, training mean 5.5: MSE $= (6.25 + 0.25)/2 = 3.25$;
>    - test $\{7, 9\}$, training mean 3.5: MSE $= (12.25 + 30.25)/2 = 21.25$;
>    - $\mathrm{CV}_{(3)} = (10 + 3.25 + 21.25)/3 = 11.5$.
> 2. **LOOCV**: leaving out $y_i$ changes the mean to $(30 - y_i)/5$, so the error is $y_i - (30 - y_i)/5 = \frac65 (y_i - 5)$. The squared deviations from 5 sum to 34, so $\mathrm{CV}_{(6)} = \frac{36}{25} \cdot \frac{34}{6} = 8.16$.
> 3. **Training MSE** (fit and evaluate on all six): $34/6 = 5.67$.
>
> The training error is the most optimistic, as expected. The contiguous folds are the most pessimistic: each test fold lies at one end of the trend, so the model must extrapolate. Shuffling before cutting the folds avoids this artefact; if future samples will really come from a later period, a split by time is the honest design instead.

## Common misconceptions

> [!warning] "The CV error of the selected model estimates its future error"
> The minimum over many candidates is biased downward: on pure noise, the best of 100 gene panels shows a CV error of 0.28 although no panel can beat 0.5. Report a nested CV estimate, or the error on an untouched test set.

> [!warning] "Preprocessing on all samples before CV is harmless"
> Any step that uses the labels (gene selection, supervised filtering) must be redone inside each training fold; done beforehand, it drove the error from 0.50 to 0.02 on noise.[^ambroise] Unsupervised steps (scaling, variance filters, imputation) leak less, but fitting them on training folds only is the safe default.

> [!warning] "A good cross-validated score replaces an external validation"
> CV assumes future samples resemble the folds. A new hospital, sequencing platform or batch is a different distribution ([[Batch Effect]]), and only an independent cohort tests that.

## Exercises

> [!question] Exercise 1 (L2)
> 5-fold CV of a classifier gives fold MSEs 2.1, 1.8, 2.6, 2.0 and 2.5 (equal fold sizes). Compute $\mathrm{CV}_{(5)}$ and its standard error.

> [!success]- Solution
> $\mathrm{CV}_{(5)} = 11.0 / 5 = 2.2$. Deviations $-0.1, -0.4, 0.4, -0.2, 0.3$; squares sum to 0.46; $s^2 = 0.46/4 = 0.115$, $s = 0.339$; $\mathrm{SE} = 0.339/\sqrt5 = 0.152$. A competing model with CV error 2.3 is within one standard error: the data cannot really tell the two apart.

> [!question] Exercise 2 (L2)
> A pipeline: (a) normalize all 120 samples together; (b) keep the 5,000 most variable genes; (c) keep the 100 genes with the smallest t-test p-values between responders and non-responders, computed on all samples; (d) report the 10-fold CV accuracy of a classifier on those 100 genes. Which steps must move inside the CV loop, and which matters most?

> [!success]- Solution
> Step (c) is the serious leak: it uses the labels of the test folds to choose the genes, which is exactly the selection bias described by Ambroise and McLachlan.[^ambroise] It must be redone on each training fold ([[Student's t-Test]] on training samples only). Steps (a) and (b) do not use labels and leak much less, but the safe design also fits them on training folds (normalization parameters and the variance ranking estimated without the test fold) and applies them to the test fold.

> [!question] Exercise 3 (L3, Python)
> Check the LOOCV shortcut for least squares: simulate 30 points from $y = 2 + 0.5x + \varepsilon$, compute LOOCV by refitting 30 times and by the leverage formula, and compare with the training MSE.

> [!success]- Solution
> ```python
> import numpy as np
> rng = np.random.default_rng(3)
> n = 30
> x = rng.uniform(0, 10, n)
> y = 2 + 0.5 * x + rng.normal(0, 1, n)            # invented data
> A = np.column_stack([np.ones(n), x])
>
> brute = np.mean([(y[i] - A[i] @ np.linalg.lstsq(np.delete(A, i, 0), np.delete(y, i), rcond=None)[0]) ** 2
>                  for i in range(n)])
> H = A @ np.linalg.pinv(A)
> h = np.diag(H)
> shortcut = np.mean(((y - H @ y) / (1 - h)) ** 2)
> print(round(brute, 6), round(shortcut, 6), round(np.mean((y - H @ y) ** 2), 6))
> # 1.098608 1.098608 0.971168
> ```
>
> The two LOOCV values agree to every digit: the identity is exact for least squares. The training MSE (0.971) is lower because each point helped fit the line that predicts it.

> [!question] Exercise 4 (L3)
> Two models have the same true error 0.30. Their CV estimates are independent and normally distributed with mean 0.30 and standard deviation 0.05. What is the expected CV error of the model you select by taking the smaller estimate? Relate the answer to the 0.28 obtained with 100 noise panels.

> [!success]- Solution
> Write $\min(A, B) = \frac{A + B}{2} - \frac{|A - B|}{2}$. $A - B \sim \mathcal N(0, 2 \cdot 0.05^2)$, and $\mathbb E|Z| = \sigma_Z \sqrt{2/\pi}$, so $\mathbb E|A - B| = 0.05\sqrt2 \cdot \sqrt{2/\pi} = 0.1/\sqrt\pi$. Hence $\mathbb E[\min] = 0.30 - 0.05/\sqrt\pi = 0.30 - 0.028 = 0.272$. Choosing between just two equally good models already makes the winner look 0.028 better than it is; with 100 candidates the bias grows, which is how noise panels reach 0.28 instead of 0.5. The nested loop measures the winner on data that played no part in choosing it.

## Mastery checklist

- [ ] 1 Recognized: I can describe $k$-fold CV and LOOCV and say what each estimates.
- [ ] 2 Understood: I can explain the bias and variance of the CV estimate as a function of $k$, and why the minimum CV error of a selected model is optimistic.
- [ ] 3 Practiced: I can implement $k$-fold CV and a hyperparameter search from scratch, and reproduce the wrong-versus-right gene selection experiment.
- [ ] 4 Applied: on a real omics data set, I tune a penalized model with grouped or stratified folds, with every data-driven step inside the loop, and report a nested estimate.
- [ ] 5 Explained: I can teach selection bias, nested CV and the limits of CV against an external cohort.

## References

[^isl5]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 5 "Resampling Methods" (validation set approach, leave-one-out and $k$-fold cross-validation, bias-variance trade-off for the choice of $k$, the LOOCV formula for least squares, cross-validation for classification).
[^isl6]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 6 "Linear Model Selection and Regularization" (choosing the tuning parameter by cross-validation; one-standard-error rule).
[^slp]: [[Stanford - Statistical Learning with Python]], resampling part (cross-validation and the bootstrap).
[^ambroise]: [[Ambroise 2002 - Selection Bias in Gene Extraction on the Basis of Microarray Gene-Expression Data]], Ambroise C, McLachlan GJ, *PNAS* 99(10):6562-6566: gene selection before cross-validation biases the error estimate; cross-validation must be external to the selection.
