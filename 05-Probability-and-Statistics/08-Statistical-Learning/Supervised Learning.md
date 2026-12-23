---
aliases:
  - Supervised Machine Learning
  - Predictive Modeling
  - Apprentissage supervisé
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Random Variable]]"
  - "[[Conditional Probability]]"
  - "[[Expected Value]]"
  - "[[Linear Regression]]"
related:
  - "[[Unsupervised Learning]]"
  - "[[Classification]]"
  - "[[Loss Function]]"
  - "[[Train-Test Split]]"
  - "[[Overfitting]]"
  - "[[Bias-Variance Tradeoff]]"
  - "[[Cross-Validation]]"
  - "[[K-Nearest Neighbors Algorithm]]"
  - "[[Logistic Regression]]"
  - "[[Neural Network]]"
  - "[[Statistical Model]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Stanford - Statistical Learning with Python]]"
  - "[[MIT 6.036 - Introduction to Machine Learning]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]]"
---

# Supervised Learning

> [!abstract]
> Supervised learning fits a function from examples whose answer is known (expression profile and phenotype, sequence and label) so that it can predict the answer for new examples; it is called regression when the answer is a number and classification when it is a category.

## Definition

In **supervised learning**, each of $n$ observations comes with predictor measurements $x_i = (x_{i1}, \dots, x_{ip})$ (the **features**) and an associated **response** $y_i$ (the **label**). The goal is to fit a model relating the response to the predictors, either to predict the response of future observations (**prediction**) or to understand how the response depends on the predictors (**inference**).[^isl2] The standard model is

$$Y = f(X) + \varepsilon,$$

where $f$ is a fixed but unknown function of the predictors and $\varepsilon$ is a random error term, independent of $X$, with mean zero.[^isl2] Problems with a **quantitative** response are **regression** problems; problems with a **qualitative** (categorical) response are **classification** problems.[^isl2] When no response is measured, the setting is [[Unsupervised Learning]].

> [!tip] In plain words
> The response is what an unknown rule $f$ makes of the predictors, plus a random part they cannot explain. Learning means guessing $f$ from examples. Even with the exact rule, predictions would still miss by $\varepsilon$.

## Why it matters

- **Phenotypes and subtypes from expression.** The classic case: Golub and colleagues measured 6,817 genes in 38 bone marrow samples of two acute leukemias (27 ALL, 11 AML), built a predictor from 50 informative genes, and assessed it on an independent set of samples. They called this **class prediction**.[^golub]
- **Everywhere in annotation.** Coding versus non-coding transcripts, pathogenic versus benign variants, cell-type labels transferred from a reference atlas, taxonomic assignment of reads: each is a function learned from labeled examples ([[Classification]], [[K-Nearest Neighbors Algorithm]]).
- **Many more features than samples.** Expression data typically have $p$ in the tens of thousands and $n$ in the tens or hundreds (the Golub data: $p = 6{,}817$, $n = 38$). This is the regime where a flexible model fits the training data perfectly and predicts nothing, so honest evaluation is part of the method, not an afterthought ([[Train-Test Split]], [[Overfitting]]).

## Core (L2)

### The data: a feature matrix and a response

The training data are a matrix $\mathbf{X}$ with one row per observation and one column per feature, and a response vector $\mathbf{y}$ of length $n$.

| Biological task | Row (observation) | Features ($p$) | Response | Type |
|---|---|---|---|---|
| Leukemia subtype | Patient sample | Gene expression levels | ALL or AML | Classification |
| Drug sensitivity | Cell line | Expression, mutations | Measured sensitivity (a number) | Regression |
| Coding potential | Transcript | ORF length, codon statistics | Coding or non-coding | Classification |
| Cell-type annotation | Cell | Gene counts | Cell-type label | Classification |

> [!warning] Orientation of expression matrices
> Learning code expects one row per observation. If an expression table is stored genes × samples ([[Count Matrix]]), transpose it before fitting: a model trained on the wrong orientation treats genes as the observations and predicts nothing about patients.

### Regression or classification

The distinction is about the **response**, not the method. Some methods handle both ([[K-Nearest Neighbors Algorithm]], trees, [[Neural Network|neural networks]]), and [[Logistic Regression]] is, despite its name, a classification method: it models the probability of a qualitative response.[^isl2] An ordinal response such as tumor stage I to IV sits in between: treating it as a number assumes equal spacing between stages, treating it as classes ignores the order.

### The workflow

```mermaid
flowchart LR
    A["Labeled data<br/>(x_i, y_i)"] --> B["Split<br/>train / test"]
    B --> C["Fit f̂ on train<br/>minimize a loss"]
    C --> D["Predict test<br/>ŷ = f̂(x)"]
    D --> E["Estimate error<br/>on unseen data"]
    E -->|acceptable| F["Predict new<br/>samples"]
    E -->|not acceptable| C
```

Each box is a note of this learning path: fitting minimizes a [[Loss Function]]; the split is the [[Train-Test Split]]; choosing among models and their settings without touching the test set is [[Cross-Validation]].

### Parametric and non-parametric methods

A **parametric** method assumes a form for $f$ (for instance linear, $f(X) = \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p$) and estimates its few parameters, as in [[Linear Regression]]. A **non-parametric** method makes no explicit assumption about the form of $f$ and needs many more observations to estimate it well; [[K-Nearest Neighbors Algorithm|k-nearest neighbors]] is the standard example.[^isl2] More flexible methods can fit more shapes of $f$ but are harder to interpret, and more flexibility does not mean better predictions.[^isl2]

### Training error is not the goal

What matters is the error on observations that were **not** used to fit the model. As flexibility increases, the training error keeps decreasing while the test error eventually rises again; a method with a small training error but a large test error is overfitting.[^isl2] The mechanism and its cure belong to [[Overfitting]] and the [[Bias-Variance Tradeoff]].

## Advanced (L3)

### What the best predictor is

Learning can be written as an optimization problem: choose $\hat f$ in a family of functions $\mathcal F$ to minimize the average loss on the training data,[^6036]

$$\hat f = \arg\min_{f \in \mathcal F} \frac{1}{n} \sum_{i=1}^{n} L\big(y_i, f(x_i)\big),$$

a stand-in for the expected loss on new data, the **risk** $R(f) = E\big[L(Y, f(X))\big]$. The loss decides which target is being estimated:

- With squared loss, the best possible predictor is the conditional mean $f^*(x) = E[Y \mid X = x]$ (derivation in Exercise 4).
- With the 0-1 loss of classification, the best possible classifier is the **Bayes classifier**, which assigns each $x$ to its most probable class $\arg\max_k P(Y = k \mid X = x)$; its error rate, the **Bayes error rate**, is the lowest achievable.[^isl2]

> [!tip] In plain words
> Try the allowed functions, compute for each its average loss on the examples, and keep the one with the lowest: "arg min" means "the one that makes this smallest". A low loss on these examples does not guarantee a low loss on new ones.

### Reducible and irreducible error

For a fixed $\hat f$ and $x$, the expected squared prediction error splits into two parts:[^isl2]

$$E\big[(Y - \hat f(x))^2\big] = \underbrace{\big(f(x) - \hat f(x)\big)^2}_{\text{reducible}} + \underbrace{\operatorname{Var}(\varepsilon)}_{\text{irreducible}}.$$

> [!tip] In plain words
> The error has two sources: how far the model is from the true rule, and the noise. If the model is off by 3 at this point and the noise has variance 4, the average squared error is 9 + 4 = 13.

A better method shrinks only the first term. In biology the second term is often large: two patients with identical expression profiles can still respond differently to a drug, and no model can predict what the features do not contain.

### Labels are measurements too

The response $y_i$ is itself a measurement: a histological subtype assigned by a pathologist, an annotation copied from a database, a phenotype scored by eye. Label errors set a ceiling on test accuracy, and a model can learn the labeling process instead of the biology. Between supervised and unsupervised lies **semi-supervised** learning, where only some observations carry a response.[^isl2]

## Mathematical representation

- **Data.** $\mathcal D = \{(x_i, y_i)\}_{i=1}^n$, with $x_i \in \mathbb R^p$ and $y_i \in \mathbb R$ (regression) or $y_i \in \{1, \dots, K\}$ (classification). $\mathbf X \in \mathbb R^{n \times p}$ stacks the $x_i$ as rows.
- **Model.** $Y = f(X) + \varepsilon$, $E[\varepsilon] = 0$, $\varepsilon$ independent of $X$; $\hat f$ is an estimate of $f$ computed from $\mathcal D$, and $\hat y = \hat f(x)$ a prediction.
- **Training and test error.** $\mathrm{MSE}_{\text{train}} = \frac{1}{n}\sum_{i \in \mathcal D} (y_i - \hat f(x_i))^2$; the test error uses observations $(x_0, y_0)$ not in $\mathcal D$. For classification the error rate is $\frac{1}{n}\sum_i I(y_i \neq \hat y_i)$, with $I$ the indicator function.[^isl2]
- **Linear family.** $f(x) = \beta_0 + \beta^\top x$ with $\beta \in \mathbb R^p$: $p + 1$ parameters. With $p + 1 \ge n$ and features in general position, the training equations can be solved exactly: zero training error whatever the response (Exercise 5).

## Computational representation

Every supervised learner exposes the same two operations: **fit** on $(\mathbf X, \mathbf y)$, **predict** on new $x$. Below, a regression learner (least squares, with NumPy) and a classification learner (nearest centroid, standard library) on invented toy data.

```python
import numpy as np

rng = np.random.default_rng(0)
n, p = 20, 3                               # invented toy data: 20 samples x 3 genes
X = rng.normal(5.0, 1.0, size=(n, p))      # log-expression
y = 2.0 * X[:, 0] - 1.0 * X[:, 1] + rng.normal(0, 0.5, n)   # quantitative phenotype
train, test = np.arange(14), np.arange(14, 20)

def fit_least_squares(X, y):
    A = np.column_stack([np.ones(len(X)), X])            # intercept column
    beta, *_ = np.linalg.lstsq(A, y, rcond=None)
    return beta

def predict_linear(beta, X):
    return beta[0] + X @ beta[1:]

beta = fit_least_squares(X[train], y[train])
mse = lambda a, b: float(np.mean((a - b) ** 2))
print("beta:", np.round(beta, 2))
print("train MSE:", round(mse(predict_linear(beta, X[train]), y[train]), 3),
      "test MSE:", round(mse(predict_linear(beta, X[test]), y[test]), 3))

# classification: nearest centroid, standard library only
def fit_centroids(X, labels):
    groups = {}
    for x, lab in zip(X, labels):
        groups.setdefault(lab, []).append(x)
    return {lab: [sum(col) / len(rows) for col in zip(*rows)] for lab, rows in groups.items()}

def predict_centroid(centroids, x):
    return min(centroids, key=lambda lab: sum((a - b) ** 2 for a, b in zip(x, centroids[lab])))

Xc = [(8, 2), (7, 3), (9, 1), (3, 6), (4, 7), (2, 5)]     # invented: gene A, gene B
yc = ["tumor"] * 3 + ["normal"] * 3
cent = fit_centroids(Xc, yc)
print(cent)
print(predict_centroid(cent, (6, 4)))
```

Output:

```text
beta: [-2.17  2.18 -0.56 -0.16]
train MSE: 0.14 test MSE: 0.796
{'tumor': [8.0, 2.0], 'normal': [3.0, 6.0]}
tumor
```

The true coefficients were $(2, -1, 0)$ and the noise variance $0.25$: with only 14 training samples, the estimates are rough and the test error is several times the training error.

## Worked example

> [!example] Nearest-centroid prediction by hand (invented data)
> Two genes are measured in three tumor samples, $(8, 2), (7, 3), (9, 1)$, and three normal samples, $(3, 6), (4, 7), (2, 5)$.
>
> 1. **Fit**: the class centroids are the feature means: tumor $(8, 2)$, normal $(3, 6)$.
> 2. **Predict** a new sample $x_0 = (6, 4)$: squared distance to the tumor centroid $(6 - 8)^2 + (4 - 2)^2 = 8$; to the normal centroid $(6 - 3)^2 + (4 - 6)^2 = 13$.
> 3. **Answer**: tumor, the closer centroid. This is the output of the code above.
> 4. **What was learned**: two numbers per class and per gene. A model this simple cannot overfit much, but it also assumes that each class forms one roughly spherical cloud.

## Common misconceptions

> [!warning] "Supervised learning means deep learning"
> [[Linear Regression]] fitted by least squares is supervised learning: labeled data, a fitted function, predictions for new inputs. Neural networks are one family of supervised learners among many, and on small tabular omics data simple models are often hard to beat.

> [!warning] "A model that fits the training data well is a good model"
> Training error decreases as flexibility increases, whatever the test error does.[^isl2] With $p > n$, a linear model reaches zero training error on pure noise (Exercise 5). Only data held out from fitting measure prediction ([[Train-Test Split]]).

> [!warning] "Regression and classification are different methods"
> They are different responses. Logistic regression is a classification method, and k-nearest neighbors does both.[^isl2]

> [!warning] "The labels are the truth"
> Labels come from assays, annotators and databases, with their own errors. A predictor can only be as reliable as the labels used to train and to test it.

## Exercises

> [!question] Exercise 1 (L2)
> For each task, say whether it is regression, classification, or not supervised at all: (a) predicting a patient's survival time from a tumor's expression; (b) predicting whether a missense variant is pathogenic; (c) grouping 10,000 cells into populations without any annotation; (d) predicting a transcription factor's binding signal (a continuous track) from DNA sequence.

> [!success]- Solution
> (a) Regression: the response is a number (with the complication of censored times, handled by [[Survival Analysis]]). (b) Classification: two categories. (c) Not supervised: there is no response, this is [[Unsupervised Learning]] ([[Clustering]]). (d) Regression: the response is quantitative, even though it is measured along a sequence.

> [!question] Exercise 2 (L2)
> In the Golub study, $n = 38$ training samples and $p = 6{,}817$ genes.[^golub] Write the shapes of $\mathbf X$ and $\mathbf y$. How many parameters does a linear model with all genes have, and what does that imply for least squares?

> [!success]- Solution
> $\mathbf X$ is $38 \times 6{,}817$, $\mathbf y$ has length 38 (coded ALL or AML). A linear model has $6{,}818$ parameters for 38 equations: the system is underdetermined, infinitely many coefficient vectors fit the training data exactly, and the training error says nothing. The authors reduced the problem to 50 genes before predicting;[^golub] doing that selection inside the training data only is the subject of [[Feature Selection]].

> [!question] Exercise 3 (L2, Python)
> In the regression code above, refit using only the first gene (`X[:, :1]`), then using the three genes, and compare training and test MSE. What do you expect, and why?

> [!success]- Solution
> Replace `X[train]` by `X[train][:, :1]` (and `X[test]` by `X[test][:, :1]`) in the fit and predictions. The one-gene model must have a training MSE at least as large as the three-gene model, because least squares with more features can always set the extra coefficients to zero and do at least as well on the training data. Its test MSE may be better or worse: it ignores the real effect of gene 2 (more bias) but estimates fewer coefficients from 14 samples (less variance). That trade is the [[Bias-Variance Tradeoff]].

> [!question] Exercise 4 (L3)
> Show that the constant $c$ minimizing $E[(Y - c)^2]$ is $c = E[Y]$. Deduce that, under squared loss, the best predictor of $Y$ given $X = x$ is $E[Y \mid X = x]$.

> [!success]- Solution
> Write $Y - c = (Y - \mu) + (\mu - c)$ with $\mu = E[Y]$. Expanding, $E[(Y - c)^2] = \operatorname{Var}(Y) + 2(\mu - c)E[Y - \mu] + (\mu - c)^2 = \operatorname{Var}(Y) + (\mu - c)^2$, since $E[Y - \mu] = 0$. This is minimal at $c = \mu$. For a predictor $g$, $E[(Y - g(X))^2] = E\big[E[(Y - g(X))^2 \mid X]\big]$; for each $x$, the inner expectation is minimized by the constant $g(x) = E[Y \mid X = x]$, by the same argument applied to the conditional distribution. Other losses give other targets ([[Loss Function]]).

> [!question] Exercise 5 (L3, Python)
> Generate 20 training samples with 30 features of pure noise and a response of pure noise, independent of the features. Fit least squares and compare the training MSE with the test MSE on 200 new samples and with the test MSE of predicting the training mean.

> [!success]- Solution
> ```python
> rng = np.random.default_rng(1)
> n_train, n_test, p = 20, 200, 30
> Xtr, Xte = rng.normal(size=(n_train, p)), rng.normal(size=(n_test, p))
> ytr, yte = rng.normal(size=n_train), rng.normal(size=n_test)   # labels are pure noise
> b = fit_least_squares(Xtr, ytr)
> print("p=30 train MSE:", round(mse(predict_linear(b, Xtr), ytr), 6),
>       "test MSE:", round(mse(predict_linear(b, Xte), yte), 2))
> print("predict-the-mean test MSE:", round(mse(np.full(n_test, ytr.mean()), yte), 2))
> # p=30 train MSE: 0.0 test MSE: 2.0
> # predict-the-mean test MSE: 0.92
> ```
>
> With 31 parameters and 20 equations, least squares interpolates: zero training error. On new data the model is worse than ignoring the features altogether (2.0 against 0.92). This is the $p > n$ trap of genomic prediction in its purest form, and why the training error can never be reported as performance ([[Overfitting]]).

## Mastery checklist

- [ ] 1 Recognized: I can define features, response, training data, and say whether a task is regression or classification.
- [ ] 2 Understood: I can explain $Y = f(X) + \varepsilon$, prediction versus inference, parametric versus non-parametric methods, and why training error is not the target.
- [ ] 3 Practiced: I can write fit and predict functions for least squares and nearest centroid, and compare training and test error in Python.
- [ ] 4 Applied: I can frame a real omics question (subtype, phenotype, annotation) as a supervised problem: unit of observation, features, response, and an honest evaluation plan.
- [ ] 5 Explained: I can teach why the conditional mean and the Bayes classifier are the ideal targets, what the irreducible error means for biological prediction, and why $p \gg n$ makes the training error worthless.

## References

[^isl2]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 2 "Statistical Learning": $Y = f(X) + \varepsilon$, prediction and inference, reducible and irreducible error, parametric and non-parametric methods, flexibility and interpretability, supervised, unsupervised and semi-supervised learning, regression versus classification, training and test error, the Bayes classifier (chapter number checked against the ISLP lab notebooks, as in [[Statistical Learning]]). [[Stanford - Statistical Learning with Python]] teaches from the same book.
[^6036]: [[MIT 6.036 - Introduction to Machine Learning]]: formulation of learning problems; learning formulated as optimization of a loss on training data.
[^golub]: [[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]], Golub TR et al., *Science* 286(5439):531-537. Supervised learning on biological data is also treated in [[Modern Statistics for Modern Biology (Holmes)]], learning and design part.
