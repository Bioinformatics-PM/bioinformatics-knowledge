---
aliases:
  - Hold-Out Set
  - Holdout Method
  - Validation Set Approach
  - Test Set
  - Grouped Split
  - Découpage apprentissage-test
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
  - "[[Binomial Distribution]]"
related:
  - "[[Cross-Validation]]"
  - "[[Overfitting]]"
  - "[[Bias-Variance Tradeoff]]"
  - "[[Data Leakage]]"
  - "[[Feature Selection]]"
  - "[[Classification]]"
  - "[[K-Nearest Neighbors Algorithm]]"
  - "[[Batch Effect]]"
  - "[[Confounding]]"
  - "[[Sequence Homology]]"
  - "[[Protein Family]]"
  - "[[Linkage Disequilibrium]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Stanford - Statistical Learning with Python]]"
  - "[[MIT 6.036 - Introduction to Machine Learning]]"
  - "[[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]]"
  - "[[Whalen 2022 - Navigating the Pitfalls of Applying Machine Learning in Genomics]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Train-Test Split

> [!abstract]
> Set aside part of the labeled data before any modeling, never let the model or the analyst learn from it, and use it once at the end to measure how well the model predicts data it has never seen; in biology, decide what "never seen" means (a new patient, a new protein family, a new chromosome) before splitting.

## Definition

A **train-test split** divides the available labeled observations into a **training set**, used to fit the model, and a **test set** (hold-out set), used only to evaluate it. The error on the test set estimates the error the model will make on new observations, which the training error systematically underestimates.[^isl2] When the held-out part is used to compare models or tune their settings, it is called a **validation set**: the **validation set approach** randomly divides the observations into a training set and a validation set, fits on the first and uses the error on the second as an estimate of the test error.[^isl5]

## Why it matters

- **The training error is not a measure of prediction.** Flexible models drive it toward zero even on noise ([[Supervised Learning]], [[Overfitting]]).
- **The classic design.** Golub and colleagues built their leukemia class predictor on an initial set of 38 samples and then assessed its accuracy on an independent set of samples.[^golub]
- **Genomic data are not independent rows.** Samples from one patient, cells from one donor, overlapping genomic windows, homologous proteins: how the structure of genomic data biases performance evaluations is a central theme of the review of machine-learning pitfalls in genomics by Whalen and colleagues.[^whalen] A random split by row lets the model recognize the patient or the family instead of learning the biology.
- **Batches.** When processing batches line up with the biological groups, a model can predict the batch; a test set from the same batches will not reveal it ([[Batch Effect]], [[Confounding]]).[^leek][^whalen]

## Core (L2)

### The procedure

1. **Decide the unit of independence** (sample, patient, family, chromosome, batch) and the deployment question: on what kind of new data will the model be used?
2. **Split once, at the start**, by that unit; for classification, keep the class proportions similar in both sets (**stratification**).
3. **Fit everything on the training set only**: normalization parameters, gene selection, imputation, hyperparameters, the model itself.
4. **Apply** the fitted pipeline unchanged to the test set and compute the test error once.

Step 3 is where most mistakes hide. "Select the 50 most differential genes, then split" lets the test samples vote on which genes are used; on pure noise this gives near-perfect test accuracy (Exercise 4). Everything that learns from data belongs inside the training side ([[Feature Selection]], [[Data Leakage]]).

### Rows are not always the unit

```mermaid
flowchart TB
    subgraph R["Random split by row"]
        direction LR
        P1a["Patient 1<br/>samples a, b"] --> TR1["Train"]
        P1b["Patient 1<br/>sample c"] --> TE1["Test"]
        P2a["Patient 2<br/>samples a, b, c"] --> TR1
    end
    subgraph G["Split by patient"]
        direction LR
        Q1["Patient 1<br/>all samples"] --> TR2["Train"]
        Q2["Patient 2<br/>all samples"] --> TE2["Test"]
    end
```

In the row split, the test sample of patient 1 has two siblings in the training set; a nearest-neighbor model finds them and copies their label. The common biological groupings:

| Data | Rows | Hold out together | Why |
|---|---|---|---|
| Clinical expression | Samples | Patient (all biopsies, replicates, time points) | Samples of one patient share a genome and a history |
| Single-cell | Cells | Donor | Thousands of cells per donor; the donor, not the cell, is the replicate |
| Regulatory genomics | Genomic windows | Chromosome or large region | Neighboring and overlapping windows share sequence and signal; nearby variants are correlated ([[Linkage Disequilibrium]]) |
| Protein function, structure | Proteins | Family or sequence-identity cluster | Homologs share sequence and function ([[Sequence Homology]], [[Protein Family]]) |
| Multi-site cohorts | Samples | Site or batch, when the model must work at new sites | Site effects are learned like biology |

### How big a test set

The test set must be large enough for its error to mean something. For a test accuracy $\hat a$ on $m$ independent test units, the binomial standard error is $\sqrt{\hat a(1 - \hat a)/m}$ ([[Binomial Distribution]]): about $0.067$ for $\hat a = 0.9$ and $m = 20$, $0.03$ for $m = 100$. With grouped data, $m$ counts groups more than rows: 45 test samples from 9 patients carry little more information than 9. A larger training set gives a better model; a larger test set gives a better estimate. The validation set approach has two known weaknesses: its estimate varies a lot with the particular split, and because the model is fitted on only part of the data, it tends to overestimate the error of a model fitted on all of it.[^isl5] [[Cross-Validation]] reduces both.

### Train, validation, test

Choosing between models or tuning a penalty with the test set turns the test set into training data: the winner was chosen because it did well there. Keep three roles apart: fit on the training set, choose on a validation set (or by [[Cross-Validation]] inside the training set), and report on a test set touched once.

## Advanced (L3)

### What the test error estimates

If the test observations are independent of the training data and drawn from the same distribution as future data, the test error is an unbiased estimate of the risk of the fitted model $\hat f$. Both conditions fail in practice in characteristic ways:

- **Dependence** (shared patients, homologs, overlapping windows) makes test points partly copies of training points: the estimate is optimistic. The Computational representation shows a model with no real signal scoring 100 % under a row split.
- **Distribution shift** (a new hospital, a new sequencing platform, a later time period) makes future data unlike the test set: the estimate is optimistic for deployment even if it is honest for the source data. A **temporal split** (train on older data, test on newer) or a held-out site measures this directly.

### Homology-aware splits

For sequences, "group" is not given: it must be built. Cluster the sequences so that any two sequences in different clusters are below a chosen similarity threshold, then assign whole clusters to train or test. The threshold defines the question: a high one measures performance on close relatives of the training data, a low one on new families. Reporting accuracy as a function of the distance to the nearest training sequence makes the dependence visible instead of averaging it away.

### Confounders survive any split

A split protects against dependence between training and test rows, not against a confounder present in both. If all tumors were sequenced in batch 1 and all normals in batch 2, every split, grouped or not, tests the model on the same confound, and it will look excellent.[^leek] Only the design (balanced batches) or an external test set from another study removes it; the review by Whalen and colleagues treats confounding as a pitfall of its own, addressed by careful cross-validation and independent test sets.[^whalen]

## Mathematical representation

- **Split.** Index sets $\mathcal T \cup \mathcal V = \{1, \dots, n\}$, $\mathcal T \cap \mathcal V = \emptyset$, with $|\mathcal V| = m$. The model $\hat f_{\mathcal T}$ is computed from $\{(x_i, y_i)\}_{i \in \mathcal T}$ only (including every preprocessing step).
- **Test error.** $\widehat{\mathrm{Err}} = \frac{1}{m}\sum_{i \in \mathcal V} L\big(y_i, \hat f_{\mathcal T}(x_i)\big)$ for a [[Loss Function]] $L$. If the $(x_i, y_i)$, $i \in \mathcal V$, are i.i.d. from the target distribution and independent of the training data, $E\big[\widehat{\mathrm{Err}} \mid \mathcal T\big] = R(\hat f_{\mathcal T}) = E\big[L(Y, \hat f_{\mathcal T}(X))\big]$.
- **Precision.** For the 0-1 loss, $m\,\widehat{\mathrm{Err}}$ is binomial given the training data, so $\mathrm{SE}(\widehat{\mathrm{Err}}) = \sqrt{\mathrm{Err}(1 - \mathrm{Err})/m}$.
- **Grouped split.** With a group map $g : \{1, \dots, n\} \to \mathcal G$ (patient, family, chromosome), require $g(\mathcal T) \cap g(\mathcal V) = \emptyset$: no group contributes to both sides.

## Computational representation

A grouped split assigns whole groups, then lists their rows. The demonstration uses invented data with **no real signal**: 30 patients, 5 samples each, a patient-specific expression profile, and a responder label drawn at random per patient. A 1-nearest-neighbor classifier ([[K-Nearest Neighbors Algorithm]]) is evaluated with a row split and with a patient split.

```python
import math
import random

def group_split(groups, test_fraction=0.3, seed=0):
    """Assign whole groups (patients, families, chromosomes) to train or test."""
    rng = random.Random(seed)
    unique = sorted(set(groups))
    rng.shuffle(unique)
    n_test_groups = max(1, round(test_fraction * len(unique)))
    test_groups = set(unique[:n_test_groups])
    train = [i for i, g in enumerate(groups) if g not in test_groups]
    test = [i for i, g in enumerate(groups) if g in test_groups]
    return train, test

def row_split(n, test_fraction=0.3, seed=0):
    rng = random.Random(seed)
    idx = list(range(n))
    rng.shuffle(idx)
    k = round(test_fraction * n)
    return sorted(idx[k:]), sorted(idx[:k])

def one_nn_accuracy(X, y, train, test):
    def d2(a, b): return sum((u - v) ** 2 for u, v in zip(a, b))
    hits = 0
    for i in test:
        j = min(train, key=lambda t: d2(X[i], X[t]))
        hits += y[j] == y[i]
    return hits / len(test)

# invented data: 30 patients x 5 samples x 50 genes; each patient has its own profile,
# and the label (responder or not) is a coin flip per patient: there is NO real signal
rng = random.Random(42)
X, y, patient = [], [], []
for pt in range(30):
    profile = [rng.gauss(0, 1) for _ in range(50)]
    label = rng.randint(0, 1)
    for _ in range(5):
        X.append([m + rng.gauss(0, 0.3) for m in profile])
        y.append(label)
        patient.append(pt)

tr, te = row_split(len(X))
print("row split   1-NN accuracy:", round(one_nn_accuracy(X, y, tr, te), 2))
tr, te = group_split(patient)
print("group split 1-NN accuracy:", round(one_nn_accuracy(X, y, tr, te), 2),
      "| patients shared by train and test:", len({patient[i] for i in tr} & {patient[i] for i in te}))

# standard error of a test accuracy
for m in (20, 100, 1000):
    print(m, round(math.sqrt(0.9 * 0.1 / m), 3))
```

Output:

```text
row split   1-NN accuracy: 1.0
group split 1-NN accuracy: 0.36 | patients shared by train and test: 0
20 0.067
100 0.03
1000 0.009
```

The row split reports a perfect classifier for a label that is a coin flip: each test sample's nearest neighbor is a sample of the same patient. The patient split gives an accuracy near chance; 0.36 rather than 0.5 because its 45 test samples come from only 9 patients, so the estimate is as noisy as a test set of 9.

## Worked example

> [!example] Splitting proteins by family (invented data)
> Eight enzymes from three families must be classified as kinase or not: family A (A1 to A4, all kinases), family B (B1 to B2, not kinases), family C (C1 to C2, not kinases).
>
> 1. **Random split by protein**, 6 train and 2 test: suppose A3 and B2 go to test. Each has close homologs in training (A1, A2, A4; B1), so a sequence-similarity classifier labels both correctly. Estimated accuracy: 100 %.
> 2. **What it measured**: whether the model recognizes a family it has seen. That is a legitimate question (annotating a new member of a known family), but not "can it recognize a kinase".
> 3. **Split by family**: train on A and B, test on C. The model never saw C; now the test asks whether it learned something general about kinase function. This accuracy can be much lower, and it is the one that answers the general question.
> 4. **Report both**, labeled by what they test, or report accuracy as a function of similarity to the training set.

## Common misconceptions

> [!warning] "A random split is always fine"
> Only when rows are independent. With several samples per patient, cells per donor or homologous sequences, a random row split measures memorization (Computational representation).[^whalen]

> [!warning] "Normalizing or selecting genes on the whole data set before splitting is harmless"
> Any step that looks at the test samples leaks information. Gene selection on all samples gives a strong test accuracy on pure noise (Exercise 4). Fit preprocessing on the training set and apply it to the test set.

> [!warning] "I can use the test set to pick the best of my models"
> Then the reported error is the best of several noisy estimates, biased downward. Tune with a validation set or [[Cross-Validation]] inside the training data, and keep the test set for one final measurement.

> [!warning] "A 95/5 split is best, because the model gets more data"
> A tiny test set gives an estimate too noisy to compare models: with 20 test samples, the standard error of an accuracy of 0.9 is almost 0.07. Balance the two needs, or use cross-validation.[^isl5]

## Exercises

> [!question] Exercise 1 (L2)
> Choose the unit to hold out and justify it: (a) predicting disease status from single-cell data of 12 donors; (b) predicting enhancer activity from 1-kb windows tiled every 500 bp along the genome; (c) predicting the subcellular location of proteins from their sequence; (d) predicting relapse from tumor samples taken at diagnosis and at relapse in the same patients.

> [!success]- Solution
> (a) Donor: disease status is a donor property, the 12 donors are the real sample size. (b) Chromosome (or large blocks): tiles overlap by half, and neighboring windows share sequence and signal. (c) Sequence-identity clusters or families: homologs share localization signals. (d) Patient: both samples of a patient must fall on the same side, otherwise the relapse sample "predicts" its own diagnosis sample.

> [!question] Exercise 2 (L2)
> A classifier is correct on 27 of 30 independent test samples. Give the accuracy, its standard error, and an approximate 95 % interval. Is it plausible that its true accuracy is only 0.8?

> [!success]- Solution
> $\hat a = 0.9$, $\mathrm{SE} = \sqrt{0.9 \times 0.1/30} = 0.055$, interval $0.9 \pm 1.96 \times 0.055 \approx [0.79, 1.0]$. Yes, 0.8 is inside: 30 test samples cannot distinguish a 0.8 classifier from a 0.9 one. (The normal approximation is rough this close to 1; an exact binomial interval is preferable.)

> [!question] Exercise 3 (L2)
> Find the problems in this pipeline: "We quantified 120 RNA-seq samples from 40 patients (3 per patient), normalized and batch-corrected all samples together, selected the 100 genes most associated with response, then randomly split the samples 80/20 and trained a random forest. Test accuracy: 0.94."

> [!success]- Solution
> (1) The split is by sample: each test sample probably has one or two samples of the same patient in training. Split by patient. (2) Gene selection used the responses of the test samples: move it inside the training set. (3) Normalization and batch correction were fitted on all samples; methods that estimate parameters from the data (and especially batch correction that uses the outcome) must be fitted on the training set. (4) With 40 patients, a test set of 8 patients is small: report the uncertainty, or use grouped [[Cross-Validation]]. The 0.94 is uninterpretable as it stands.

> [!question] Exercise 4 (L3, Python)
> With 40 samples, 2,000 noise genes and labels unrelated to them, select the 20 genes with the largest mean difference between classes, then evaluate a nearest-centroid classifier on 10 held-out samples. Compare selection on all 40 samples with selection on the 30 training samples, over 200 simulated data sets.

> [!success]- Solution
> ```python
> import numpy as np
> rng = np.random.default_rng(0)
> n, p, k = 40, 2000, 20
> Xn = rng.normal(size=(n, p))
> yn = np.array([0, 1] * (n // 2))                    # labels unrelated to features
> tr = np.arange(0, 30); te = np.arange(30, 40)
>
> def top_k_genes(X, y, k):
>     diff = X[y == 1].mean(axis=0) - X[y == 0].mean(axis=0)
>     return np.argsort(-np.abs(diff))[:k]
>
> def centroid_accuracy(X, y, tr, te, genes):
>     c0 = X[tr][y[tr] == 0][:, genes].mean(axis=0)
>     c1 = X[tr][y[tr] == 1][:, genes].mean(axis=0)
>     d0 = ((X[te][:, genes] - c0) ** 2).sum(axis=1)
>     d1 = ((X[te][:, genes] - c1) ** 2).sum(axis=1)
>     return float(((d1 < d0).astype(int) == y[te]).mean())
>
> leaky = top_k_genes(Xn, yn, k)                      # selection sees the test samples
> honest = top_k_genes(Xn[tr], yn[tr], k)             # selection on training samples only
> print("leaky selection test accuracy:", centroid_accuracy(Xn, yn, tr, te, leaky))
> print("honest selection test accuracy:", centroid_accuracy(Xn, yn, tr, te, honest))
> accs = []
> for seed in range(200):
>     r = np.random.default_rng(seed)
>     Xs = r.normal(size=(n, p))
>     accs.append((centroid_accuracy(Xs, yn, tr, te, top_k_genes(Xs, yn, k)),
>                  centroid_accuracy(Xs, yn, tr, te, top_k_genes(Xs[tr], yn[tr], k))))
> print("mean over 200 data sets: leaky", round(np.mean([a for a, _ in accs]), 2),
>       "honest", round(np.mean([b for _, b in accs]), 2))
> # leaky selection test accuracy: 1.0
> # honest selection test accuracy: 0.4
> # mean over 200 data sets: leaky 0.96 honest 0.5
> ```
>
> Among 2,000 noise genes, some differ between the classes by chance in all 40 samples, test samples included; selecting them on all samples builds the test labels into the features. Selected inside the training set, the same procedure scores 0.5 on average, the truth for random labels. This is the most common leak in expression-based classifiers ([[Feature Selection]], [[Data Leakage]]).

> [!question] Exercise 5 (L3)
> Explain why a single validation split tends to overestimate the test error of the final model fitted on all the data, and why two different random splits of the same data can give very different estimates. Which method addresses both?

> [!success]- Solution
> The model evaluated on the validation set was fitted on only part of the observations; models fitted on fewer observations tend to predict worse, so its error is pessimistic for the final model that uses all of them. The estimate also depends on which observations happen to land in each part: with small data sets, one split may put the hard cases in the validation set and another in training, so the estimate is highly variable.[^isl5] k-fold [[Cross-Validation]] fits on a larger fraction of the data each time and averages over $k$ validation folds, reducing both problems; with grouped data, the folds must be grouped too.

## Mastery checklist

- [ ] 1 Recognized: I can define training, validation and test sets and say why the training error is not a measure of prediction.
- [ ] 2 Understood: I can explain the unit of independence, stratification, the precision of a test estimate and why every data-driven preprocessing step belongs to the training side.
- [ ] 3 Practiced: I can implement row and grouped splits in Python and reproduce the leakage of row splits and of feature selection on noise.
- [ ] 4 Applied: on a real data set (patients, donors, genomic windows or proteins), I can choose and justify the split, report test performance with its uncertainty, and check for batch confounding.
- [ ] 5 Explained: I can teach the conditions under which a test error is unbiased, homology-aware and temporal splits, and why no split removes a confounder present on both sides.

## References

[^isl2]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 2 "Statistical Learning": training versus test mean squared error, and why the training error underestimates the test error (chapter number checked against the ISLP lab notebooks, as in [[Statistical Learning]]). Generalization is also a foundation topic of [[MIT 6.036 - Introduction to Machine Learning]].
[^isl5]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 5 "Resampling Methods": the validation set approach, its variability and its tendency to overestimate the test error, motivating cross-validation (chapter number as in [[Statistical Learning]]). Taught in the resampling module of [[Stanford - Statistical Learning with Python]].
[^golub]: [[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]], Golub TR et al., *Science* 286(5439):531-537 (predictor built on an initial set of 38 samples, assessed on an independent set).
[^whalen]: [[Whalen 2022 - Navigating the Pitfalls of Applying Machine Learning in Genomics]], Whalen S et al., *Nature Reviews Genetics* 23(3) (how the structure of genomics data biases performance evaluations; confounding, addressed with cross-validation and independent test sets).
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739 (batch effects confounded with outcomes; balanced design).
