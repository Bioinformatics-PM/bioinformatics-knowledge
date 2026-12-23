---
aliases:
  - k-NN
  - KNN
  - k-Nearest Neighbours
  - Nearest Neighbor Classifier
  - k plus proches voisins
tags:
  - type/algorithm
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Distance Metric]]"
  - "[[Supervised Learning]]"
  - "[[Classification]]"
  - "[[Cross-Validation]]"
  - "[[Bias-Variance Tradeoff]]"
related:
  - "[[Standard Score]]"
  - "[[Curse of Dimensionality]]"
  - "[[Cell Type Annotation]]"
  - "[[Single-Cell RNA Sequencing]]"
  - "[[Principal Component Analysis]]"
  - "[[Batch Effect]]"
  - "[[Overfitting]]"
  - "[[Single-Cell Clustering]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Cover 1967 - Nearest Neighbor Pattern Classification]]"
  - "[[Kiselev 2018 - scmap - Projection of Single-Cell RNA-Seq Data Across Data Sets]]"
---

# K-Nearest Neighbors Algorithm

> [!abstract]
> k-NN labels a new sample by a majority vote of the $k$ labelled samples most similar to it: no model is fitted, the reference data are the model.

## Problem

- **Input**: a reference set of $n$ labelled samples $(x_i, y_i)$ with $x_i \in \mathbb R^d$ (or any space with a [[Distance Metric]]); a query $x_0$; the number of neighbours $k$; a distance $d$.
- **Output**: a predicted class for $x_0$ (the most frequent label among its $k$ nearest reference samples) and the vote fraction, an estimate of the class probability. For regression, the mean response of the $k$ neighbours.[^isl2]
- **Biological use**: transferring cell-type labels from an annotated reference atlas to the cells of a new [[Single-Cell RNA Sequencing]] experiment ([[Cell Type Annotation]]). Tools such as scmap project query cells onto the cell types or the individual cells of a reference data set.[^scmap] k-NN is also a standard baseline for expression-based subtype classifiers.

## Intuition

Samples that are close in feature space tend to share their label: two cells with similar expression profiles are probably the same cell type. k-NN takes this literally. To label a new cell, find the $k$ most similar annotated cells and let them vote. A single neighbour ($k = 1$) trusts one cell, which may be mislabelled or atypical; many neighbours smooth the decision but eventually reach into other cell types. $k$ is the [[Bias-Variance Tradeoff|bias-variance]] knob of the method: with $k = 1$ the decision boundary is very flexible, and as $k$ grows it becomes smoother and less flexible.[^isl2]

![[knn-decision-regions-rare-cell-type.svg]]

## Mathematical formulation

Let $N_k(x_0)$ be the indices of the $k$ reference points closest to $x_0$ under $d$. The estimated probability of class $j$ and the k-NN prediction are[^isl2]

$$\hat P(Y = j \mid X = x_0) = \frac1k \sum_{i \in N_k(x_0)} \mathbf 1(y_i = j), \qquad \hat y(x_0) = \arg\max_j \hat P(Y = j \mid X = x_0).$$

> [!tip] In plain words
> The $k$ closest known points vote. The estimated probability of a class is its share of the votes, and the class with the most votes wins: 3 votes out of 5 give 0.6. The bold 1 counts 1 when the condition holds, else 0.

For regression, $\hat f(x_0) = \frac1k \sum_{i \in N_k(x_0)} y_i$. A distance-weighted variant replaces each vote by a weight $w_i = 1 / d(x_i, x_0)$.

The ideal classifier, the **Bayes classifier**, assigns $x_0$ to the class with the largest true conditional probability $P(Y = j \mid X = x_0)$; k-NN estimates those probabilities locally and, despite its simplicity, can come surprisingly close to the Bayes classifier.[^isl2]

## Algorithm

```text
KNN-CLASSIFY(reference X[1..n], labels y[1..n], query q, k, distance d)
1  for i = 1 to n: D[i] = d(X[i], q)
2  N = indices of the k smallest values of D          (sort, heap or selection)
3  count the labels y[i] for i in N
4  winner = most frequent label; on a tie, the tied label of the nearest neighbour
5  return winner, count[winner] / k
```

Choosing $k$: compute the leave-one-out (or $k$-fold) [[Cross-Validation|cross-validated]] error over a grid of values and keep the smallest. In leave-one-out, each reference point must be excluded from its own neighbourhood, otherwise $k = 1$ always scores a perfect training error.

## Complexity

| | Time | Space |
|---|---|---|
| "Training" | none beyond storing the reference | $O(nd)$ |
| One query, distances + full sort | $O(nd + n \log n)$ | $O(n)$ |
| One query, distances + partial selection (heap of size $k$) | $O(nd + n \log k)$ | $O(n)$ |
| $m$ queries, brute force | $O(mnd)$, dominated by the distances | $O(nd)$ |
| Best known alternative | spatial indexes (k-d trees) and approximate nearest-neighbour search avoid scanning all $n$ points | index size |

The cost sits entirely at prediction time, the opposite of most models ([[Big O Notation]], [[Heap]]). For an atlas of $10^6$ cells and $10^5$ query cells in 50 dimensions, brute force needs $5 \times 10^{12}$ coordinate operations, which is why indexing the reference pays off for large atlases.

## Implementation

Standard library first, on a toy atlas of six cells placed in a two-dimensional embedding (coordinates invented):

```python
import math
from collections import Counter

def knn_classify(reference, labels, query, k, dist=math.dist):
    """Majority vote among the k reference points nearest to query.
    A tie between labels goes to the tied label whose member is nearest."""
    nearest = sorted(range(len(reference)), key=lambda i: dist(reference[i], query))[:k]
    votes = Counter(labels[i] for i in nearest)
    top = max(votes.values())
    winner = next(labels[i] for i in nearest if votes[labels[i]] == top)
    return winner, votes[winner] / k

# Toy reference atlas: cells in a 2-D embedding (e.g. two principal components), invented
reference = [(1, 1), (2, 1), (1, 2), (4, 1), (4, 2), (3, 4)]
labels = ["T cell", "T cell", "T cell", "B cell", "B cell", "monocyte"]
query = (3, 2)
for k in (1, 3, 5):
    print(k, knn_classify(reference, labels, query, k))
```

Output:

```text
1 ('B cell', 1.0)
3 ('B cell', 0.6666666666666666)
5 ('B cell', 0.4)
```

Then a vectorized version (NumPy) on a simulated reference of 300 cells: T cells (150), B cells (120) and a rare type (30, i.e. 10 %), all invented. $k$ is chosen by leave-one-out on the reference; 3,000 new cells from the same distribution measure the real error and how many rare cells are recovered.

```python
import numpy as np

rng = np.random.default_rng(5)
centres = np.array([[0.0, 0.0], [3.0, 0.0], [1.5, 2.0]])   # invented: T cells, B cells, a rare type
spreads = np.array([1.0, 1.0, 0.5])
sizes = np.array([150, 120, 30])                            # the rare type is 10 % of the reference

def sample_cells(scale):
    X = np.vstack([c + rng.normal(0, s, (n * scale, 2)) for c, s, n in zip(centres, spreads, sizes)])
    return X, np.repeat([0, 1, 2], sizes * scale)

X_ref, y_ref = sample_cells(1)              # annotated reference: 300 cells
X_query, y_query = sample_cells(10)         # 3,000 new cells (true labels used only for scoring)

def knn_predict(X_train, y_train, X_new, k, exclude_self=False):
    """Vectorized majority vote; with exclude_self, each training point ignores itself (LOOCV)."""
    d = ((X_new[:, None, :] - X_train[None, :, :]) ** 2).sum(axis=2)
    if exclude_self:
        np.fill_diagonal(d, np.inf)
    idx = np.argsort(d, axis=1, kind="stable")[:, :k]
    counts = np.apply_along_axis(np.bincount, 1, y_train[idx], minlength=3)
    return counts.argmax(axis=1), counts.max(axis=1) / k

print("  k   LOOCV error   query error   rare cells found")
for k in (1, 3, 7, 15, 31, 61, 151):
    loo = np.mean(knn_predict(X_ref, y_ref, X_ref, k, exclude_self=True)[0] != y_ref)
    pred = knn_predict(X_ref, y_ref, X_query, k)[0]
    rare = np.mean(pred[y_query == 2] == 2)
    print(f"{k:3d}      {loo:.3f}        {np.mean(pred != y_query):.3f}          {rare:.2f}")
```

Output:

```text
  k   LOOCV error   query error   rare cells found
  1      0.140        0.150          0.74
  3      0.113        0.108          0.76
  7      0.087        0.104          0.79
 15      0.077        0.104          0.83
 31      0.087        0.103          0.85
 61      0.083        0.109          0.72
151      0.150        0.167          0.00
```

Leave-one-out picks $k = 15$, inside the flat optimum of the real query error (0.103 to 0.104 for $k$ from 7 to 31). At $k = 151$ the rare type disappears entirely (Exercise 3), as the right panel of the figure shows.

## Worked example

> [!example] Labelling one query cell by hand (toy atlas above)
> Query $q = (3, 2)$; Euclidean distances to the six reference cells:
>
> | Cell | Coordinates | Label | Distance to $q$ |
> |---|---|---|---:|
> | E | (4, 2) | B cell | $\sqrt{1} = 1.000$ |
> | B | (2, 1) | T cell | $\sqrt{2} = 1.414$ |
> | D | (4, 1) | B cell | $\sqrt{2} = 1.414$ |
> | C | (1, 2) | T cell | $\sqrt{4} = 2.000$ |
> | F | (3, 4) | monocyte | $\sqrt{4} = 2.000$ |
> | A | (1, 1) | T cell | $\sqrt{5} = 2.236$ |
>
> - $k = 1$: the nearest cell is E, so **B cell** with agreement 1.0.
> - $k = 3$: E, B, D give B cell 2, T cell 1: **B cell**, agreement $2/3$.
> - $k = 5$: E, B, D, C, F give B cell 2, T cell 2, monocyte 1, a tie. The rule gives the tied label of the nearest neighbour (E): **B cell**, agreement only $2/5$. A distance-weighted vote resolves it without a rule: B cell $1/1 + 1/1.414 = 1.71$, T cell $1/1.414 + 1/2 = 1.21$, monocyte $0.5$.
>
> The label is stable, but the falling agreement says this query sits between populations: in a real atlas it would deserve a closer look.

## Limitations

> [!warning] Scale and distance decide everything
> A feature with a large spread dominates Euclidean distance even if it carries no information (Exercise 5). Standardize features first ([[Standard Score]]), as ISL does before applying k-NN,[^isl4] and choose the distance to match the biology: correlation-based distances for expression profiles whose shape matters more than their level ([[Distance Metric]]).

> [!warning] High dimensions
> With many features and few samples, the nearest neighbours of a point are no longer near: k-NN degrades as the number of predictors grows, and a parametric model can beat it.[^isl3] Single-cell label transfer therefore works in a reduced space (for example [[Principal Component Analysis|principal components]] of selected genes), not on 20,000 raw genes ([[Curse of Dimensionality]]).

> [!warning] Rare classes are outvoted
> A plain majority vote favours abundant classes as $k$ grows: in the simulation, the rare type falls from 85 % recovered at $k = 31$ to none at $k = 151$. Keep $k$ well below the size of the smallest class that matters, weight votes by distance, or report low-agreement cells as unassigned.

> [!warning] Reference and query must be comparable
> k-NN assumes query cells live in the same space as the reference. A [[Batch Effect]] between the atlas and the new experiment shifts every query cell, and the nearest reference cells may then be the wrong type. Data must be normalized consistently, and often integrated, before transfer.

> [!warning] No model to inspect
> k-NN yields no coefficients or rules that explain which genes drive a prediction, and it must keep the whole reference at prediction time.

## Variants and successors

- **Distance-weighted k-NN**: closer neighbours count more; it softens ties and the dependence on $k$.
- **k-NN regression**: average the neighbours' responses; its bias and variance are computed in [[Bias-Variance Tradeoff#k-NN regression in closed form]].
- **Nearest centroid**: summarize each class by one centroid and assign the query to the most similar one. scmap's cluster-level projection does this with cell-type centroids (median expression) and Pearson, Spearman or cosine similarity.[^scmap]
- **k-NN graphs**: connecting every sample to its $k$ nearest neighbours, without using labels, gives a graph that clustering methods can partition ([[Single-Cell Clustering]]).
- **Indexed and approximate search** for large references (Complexity).

## Advanced (L3)

### How good can one neighbour be?

Cover and Hart proved that, as the reference grows without limit, the error rate $R$ of the 1-NN rule satisfies $R^* \le R \le 2R^*$ for any number of classes, where $R^*$ is the Bayes error rate; for two classes the sharper bound is $R \le 2R^*(1 - R^*)$.[^cover] The two-class form can be read off a heuristic argument. Let $\eta(x) = P(Y = 1 \mid X = x)$. With an infinite reference, the nearest neighbour of $x_0$ is essentially at $x_0$, and its label is an independent draw with the same probability $\eta(x_0)$. The 1-NN rule errs when the two labels differ:

$$P(\text{error at } x_0) = \eta(1 - \eta) + (1 - \eta)\eta = 2\eta(1 - \eta) \le 2\min(\eta, 1 - \eta),$$

and $\min(\eta, 1 - \eta)$ is the Bayes error at $x_0$. One neighbour captures half of the information an infinite sample contains about the label.[^cover] Larger $k$ moves the vote toward the majority label, closer to the Bayes decision, provided the neighbourhood stays small; the bounds say nothing about finite references, where $k$ must be tuned.

> [!tip] In plain words
> The new point and its neighbor are like two tosses of the same loaded coin, and the rule fails when they differ. With $\eta = 0.9$, that is 2 × 0.9 × 0.1 = 0.18, against 0.1 for the best possible rule: less than twice as much.

### Vote fractions are rough probabilities

$\hat P$ takes only the values $0, 1/k, \dots, 1$ and is biased toward the classes that dominate the neighbourhood. It is useful for flagging ambiguous cells (Exercise 4), less so as a calibrated probability.

## Exercises

> [!question] Exercise 1 (L2)
> With the toy atlas of the Implementation, classify the query $(2, 3)$ for $k = 1, 3, 5$ by hand. What is special about $k = 1$?

> [!success]- Solution
> Distances: C $(1, 2)$ and F $(3, 4)$ both $\sqrt2 = 1.414$; B $(2, 1)$ 2.000; A $(1, 1)$ and E $(4, 2)$ both $\sqrt5 = 2.236$; D $(4, 1)$ $\sqrt8 = 2.828$.
> - $k = 1$: a **distance tie** between C (T cell) and F (monocyte). The answer depends on how ties are broken (the code keeps the first in input order, C, so T cell): report the query as ambiguous rather than trust either.
> - $k = 3$: C, F, B give T cell 2, monocyte 1: T cell, agreement $2/3$.
> - $k = 5$: C, F, B, A, E (A and E tie at positions 4 and 5, both included): T cell 3, monocyte 1, B cell 1: T cell, agreement $3/5$.

> [!question] Exercise 2 (L2)
> Why does `knn_predict` set the diagonal of the distance matrix to infinity when computing the leave-one-out error? What would the training error of $k = 1$ be otherwise?

> [!success]- Solution
> Each reference cell is at distance 0 from itself, so it would always be its own nearest neighbour. With $k = 1$ the training error would be exactly 0 whatever the data, which is the [[Overfitting]] trap of evaluating on the training set; for larger $k$ every vote would also include a guaranteed correct label.[^isl2] Excluding self turns the computation into leave-one-out [[Cross-Validation]].

> [!question] Exercise 3 (L2)
> In the simulation, the reference holds 150 T cells, 120 B cells and 30 rare cells. Show that with $k = 151$ no query cell can ever be labelled as the rare type.

> [!success]- Solution
> Among 151 neighbours, at most 30 are rare cells, so at least 121 belong to the two other types, and one of them has at least $\lceil 121/2 \rceil = 61 > 30$ votes. The rare type can never win a plurality: its recovery is exactly 0.00, as in the table. Any $k \ge 91$ makes a rare win impossible (then at least 61 non-rare votes, so one of the two types gets at least 31). This is a property of the vote, not of the data.

> [!question] Exercise 4 (L3, Python)
> Label transfer often leaves ambiguous cells unassigned. Continuing the code, use $k = 15$ and keep only query cells whose agreement is at least 0.6, then 0.8. Report the fraction of cells labelled and the error among them.

> [!success]- Solution
> ```python
> pred, agreement = knn_predict(X_ref, y_ref, X_query, 15)
> for threshold in (0.0, 0.6, 0.8):
>     keep = agreement >= threshold
>     print(f"agreement >= {threshold}: {keep.mean():.2f} of cells labelled, error among them {np.mean(pred[keep] != y_query[keep]):.3f}")
> # agreement >= 0.0: 1.00 of cells labelled, error among them 0.104
> # agreement >= 0.6: 0.95 of cells labelled, error among them 0.080
> # agreement >= 0.8: 0.84 of cells labelled, error among them 0.049
> ```
>
> Requiring 80 % agreement halves the error at the cost of leaving 16 % of the cells unlabelled. The excluded cells lie between populations, where errors concentrate. The threshold is a choice between coverage and reliability, and unassigned cells are a result to report (doublets, transitional states, or types absent from the atlas), not a failure.

> [!question] Exercise 5 (L3, Python)
> Add to every cell an uninformative feature with standard deviation 30 (for example a technical covariate on a large scale). Compare the query error at $k = 15$ on the raw features, after standardization with the reference means and standard deviations, and with the two informative features only.

> [!success]- Solution
> ```python
> depth_ref = rng.normal(0, 30, (len(X_ref), 1))       # an uninformative feature with a large spread
> depth_query = rng.normal(0, 30, (len(X_query), 1))
> A, B = np.hstack([X_ref, depth_ref]), np.hstack([X_query, depth_query])
> mu, sd = A.mean(axis=0), A.std(axis=0)
> for name, R, Q in (("raw", A, B), ("standardized", (A - mu) / sd, (B - mu) / sd),
>                    ("informative features only", X_ref, X_query)):
>     print(f"{name}: query error {np.mean(knn_predict(R, y_ref, Q, 15)[0] != y_query):.3f}")
> # raw: query error 0.309
> # standardized: query error 0.117
> # informative features only: query error 0.104
> ```
>
> On the raw scale the noise feature dominates every distance, and the error triples. Standardization puts it on the same footing as the others, but it still adds noise to the distances (0.117 against 0.104): scaling fixes units, only feature choice removes irrelevant features. The query is standardized with the **reference** statistics, as a new cell would be.

> [!question] Exercise 6 (L3)
> In a two-class problem the Bayes error rate is 10 %. What do Cover and Hart's bounds say about the large-sample error of the 1-NN rule? Why can 1-NN on a finite atlas still do worse?

> [!success]- Solution
> General bound: $R \le 2R^* = 0.20$. Two-class bound: $R \le 2 \cdot 0.1 \cdot 0.9 = 0.18$. So $0.10 \le R \le 0.18$.[^cover] Both are limits for an infinite reference. With a finite atlas the nearest neighbour can be far from the query (especially in many dimensions) and its label then follows a different conditional probability; mislabelled reference cells add errors too. In practice $k$ and the feature space are tuned by cross-validation.

## Mastery checklist

- [ ] 1 Recognized: I can state what k-NN predicts and name its two choices, $k$ and the distance.
- [ ] 2 Understood: I can explain how $k$ moves the bias-variance balance, why features must be scaled, and why rare classes suffer at large $k$.
- [ ] 3 Practiced: I can implement k-NN from scratch, choose $k$ by leave-one-out and add an agreement threshold.
- [ ] 4 Applied: I transfer cell-type labels from a public single-cell reference to a new data set in a shared, batch-corrected embedding, and check the unassigned cells.
- [ ] 5 Explained: I can teach the Cover-Hart bound, the cost of brute-force search, and when a nearest-centroid or parametric classifier is the better choice.

## References

[^isl2]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 2 "Statistical Learning" (the K-nearest neighbors classifier, its conditional-probability estimate, flexibility as a function of K, comparison with the Bayes classifier; K = 1 has zero training error).
[^isl3]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 3 "Linear Regression" (comparison of linear regression with K-nearest neighbors; deterioration of KNN as the number of predictors grows).
[^isl4]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 4 "Classification" (lab: K-nearest neighbors after standardizing the variables).
[^cover]: [[Cover 1967 - Nearest Neighbor Pattern Classification]], Cover TM, Hart PE, *IEEE Transactions on Information Theory* 13(1):21-27: large-sample error of the nearest-neighbour rule at most twice the Bayes error; two-class bound $2R^*(1 - R^*)$.
[^scmap]: [[Kiselev 2018 - scmap - Projection of Single-Cell RNA-Seq Data Across Data Sets]], Kiselev VY, Yiu A, Hemberg M, *Nature Methods* (2018): projection of query cells onto the cell types or cells of a reference; cluster-level projection to cell-type centroids with Pearson, Spearman and cosine similarities.
