---
aliases:
  - Unsupervised Machine Learning
  - Class Discovery
  - Apprentissage non supervisé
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
  - "[[Distance Matrix]]"
  - "[[Covariance Matrix]]"
  - "[[Clustering]]"
  - "[[Dimensionality Reduction]]"
related:
  - "[[Principal Component Analysis]]"
  - "[[K-Means Clustering]]"
  - "[[Hierarchical Clustering]]"
  - "[[Mixture Model]]"
  - "[[Kernel Density Estimation]]"
  - "[[Single-Cell Clustering]]"
  - "[[Cell Type Annotation]]"
  - "[[Batch Effect]]"
  - "[[Classification]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Stanford - Statistical Learning with Python]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]]"
  - "[[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]]"
  - "[[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Unsupervised Learning

> [!abstract]
> Unsupervised learning looks for structure in data that carry no answer: groups of similar cells or samples, a few directions that summarize thousands of genes, regions where observations concentrate.

## Definition

**Unsupervised learning** is the set of statistical tools for the setting where only features $X_1, \dots, X_p$ are measured on $n$ observations, with no associated response $Y$. The goal is not prediction but discovery: an informative way to visualize the data, or subgroups among the observations or among the variables. Its two main tools are [[Principal Component Analysis]] and [[Clustering]].[^isl12] It is more subjective than [[Supervised Learning]]: there is no simple goal, and no way to check the result against a true answer, so it is often part of exploratory data analysis.[^isl12]

## Why it matters

- **Discovering cell types.** In single-cell RNA-seq, cells are clustered after quality control, normalization, feature selection and dimensionality reduction, and clusters are then annotated with marker genes ([[Single-Cell Clustering]], [[Cell Type Annotation]]).[^luecken] No cell carries a label when it enters the sequencer.
- **Discovering disease classes.** Golub and colleagues grouped leukemia samples with self-organizing maps, without telling the algorithm the classes, and found two clusters that matched AML and ALL. They called it **class discovery**, the counterpart of class prediction.[^golub]
- **Co-expression.** Hierarchical clustering of genes by expression profile, shown as a heatmap, groups genes of known similar function together in yeast ([[Hierarchical Clustering]], [[Heatmap]]).[^eisen]
- **Quality control.** Exploratory analysis such as a PCA plot reveals batch structure; when batches line up with the biological groups, technical variation masquerades as biology ([[Batch Effect]]).[^leek]

## Core (L2)

### Three questions without labels

```mermaid
flowchart TD
    U["Unsupervised learning<br/>data X only, no Y"] --> C["Which observations<br/>belong together?"]
    U --> D["Which few directions<br/>summarize the variation?"]
    U --> E["Where do observations<br/>concentrate?"]
    C --> C1["Clustering<br/>k-means, hierarchical, mixtures"]
    D --> D1["Dimensionality reduction<br/>PCA, t-SNE, UMAP"]
    E --> E1["Density estimation<br/>KDE, mixture models"]
```

- **[[Clustering]]** partitions observations (or variables) into groups that are similar within and different between ([[K-Means Clustering]], [[Hierarchical Clustering]], [[Mixture Model|mixture models]]).
- **[[Dimensionality Reduction]]** replaces $p$ correlated features by a few new variables that keep most of the structure: [[Principal Component Analysis]] linearly, [[t-Distributed Stochastic Neighbor Embedding|t-SNE]] and [[Uniform Manifold Approximation and Projection|UMAP]] non-linearly for visualization.
- **Density estimation** describes where observations concentrate ([[Kernel Density Estimation]]); a mixture model does density estimation and clustering at once.

Clustering can run on either axis of an expression matrix: clustering samples finds subtypes, clustering genes finds co-expressed modules.[^isl12][^eisen]

### Supervised versus unsupervised

| | Supervised | Unsupervised |
|---|---|---|
| Data | $(x_i, y_i)$ | $x_i$ only |
| Goal | Predict $y$ for new $x$ | Describe structure in $x$ |
| Success criterion | Test error on held-out data | No ground truth; stability, interpretability, external validation |
| Bio example | Predict ALL or AML for a new patient | Find that the samples form two groups |

The two are often chained: discover classes without labels, name them, then train a classifier that assigns new samples to them. Golub's study did exactly that,[^golub] and so does every single-cell atlas whose labels are later transferred to new data sets ([[K-Nearest Neighbors Algorithm]]).

### Choices that change the answer

"No labels" does not mean "no assumptions". The analyst chooses:

- **The features and their scale.** Distances are dominated by the variables with the largest variance; whether to standardize each variable to standard deviation one changes the PCA and the clusters.[^isl12] A gene measured in thousands of counts outweighs one measured in tens unless the data are transformed.
- **The dissimilarity.** Euclidean distance groups profiles of similar magnitude; a correlation-based distance groups profiles of similar shape, as in co-expression clustering ([[Distance Matrix]]).[^eisen]
- **The number of groups and the algorithm.** k-means needs $K$ in advance and finds a local, not global, optimum that depends on the random start, so it is run several times.[^isl12]

### Checking the result without a ground truth

Because there is no test error, unsupervised results are checked indirectly: a labeled reference can be compared after the fact (the NCI60 cancer cell lines, 64 lines with 6,830 measured genes, are clustered without their cancer-type labels, which are only used to read the result),[^isl12] clusters are annotated with known markers,[^luecken] and the result should survive resampling the cells or the genes ([[Bootstrap]]).

## Advanced (L3)

### Unsupervised learning as modeling $p(x)$

Formally, unsupervised learning estimates aspects of the distribution $p(x)$ of the features: a density ([[Kernel Density Estimation]]), a latent discrete variable (cluster membership in a [[Mixture Model]]), or a low-dimensional latent space ([[Principal Component Analysis]] keeps the directions of largest variance).[^holmes] The latent-variable view turns clustering into a statistical model with a likelihood, so the number of clusters can be compared with model-selection tools instead of by eye.

### Algorithms always find clusters

A clustering algorithm returns $K$ groups whether or not the data contain groups. On pure noise, k-means still splits the cells (Computational representation). The question "are there clusters?" is separate from "what are the clusters?".

### Double dipping

Testing for differences between clusters found on the same data uses the data twice. The clusters were chosen to differ, so a $t$-test on the genes used for clustering is not calibrated: on pure noise it returns small p-values. Genes not used to define the clusters behave normally (Exercise 4). This is why marker-gene p-values in single-cell analyses rank genes rather than prove that two clusters are distinct populations.

## Mathematical representation

- **Data.** $\mathbf X \in \mathbb R^{n \times p}$, rows $x_i$; no response.
- **Clustering.** A partition $C_1, \dots, C_K$ of $\{1, \dots, n\}$. k-means minimizes the total within-cluster variation[^isl12]

$$\min_{C_1, \dots, C_K} \sum_{k=1}^{K} \frac{1}{|C_k|} \sum_{i, i' \in C_k} \lVert x_i - x_{i'} \rVert^2 = \min_{C_1, \dots, C_K} \sum_{k=1}^{K} 2 \sum_{i \in C_k} \lVert x_i - \bar x_k \rVert^2,$$

where $\bar x_k$ is the centroid of cluster $k$. The equality follows from expanding $x_i - x_{i'} = (x_i - \bar x_k) - (x_{i'} - \bar x_k)$ and using $\sum_{i \in C_k} (x_i - \bar x_k) = 0$.

> [!tip] In plain words
> Two scores for a grouping: compare the members of each cluster with each other and divide by their number, or compare them with their center and double. The totals are always equal. For a cluster with points 0 and 4, both give 16.

- **Dimensionality reduction.** Find $W \in \mathbb R^{p \times q}$, $q \ll p$, and scores $\mathbf Z = \mathbf X W$. PCA chooses orthonormal columns of $W$ that successively maximize the variance of the scores, computed from the singular value decomposition of the centered $\mathbf X$ ([[Principal Component Analysis]]).
- **Density estimation.** Estimate $p(x)$; a mixture model writes $p(x) = \sum_{k=1}^{K} \pi_k\, p_k(x)$ with weights $\pi_k \ge 0$, $\sum_k \pi_k = 1$.

## Computational representation

k-means (Lloyd's algorithm: assign each point to its nearest center, move each center to the mean of its points, repeat) and PCA through the SVD, in NumPy, on invented single-cell-like data.

```python
import numpy as np
from scipy import stats

def kmeans(X, k, seed=0, n_iter=100):
    """Lloyd's algorithm: alternate assignment and centroid update until stable."""
    rng = np.random.default_rng(seed)
    centers = X[rng.choice(len(X), size=k, replace=False)]
    for _ in range(n_iter):
        d2 = ((X[:, None, :] - centers[None, :, :]) ** 2).sum(axis=2)   # n x k distances
        labels = d2.argmin(axis=1)
        new = np.array([X[labels == j].mean(axis=0) for j in range(k)])
        if np.allclose(new, centers):
            break
        centers = new
    wss = float(((X - centers[labels]) ** 2).sum())                     # within-cluster SS
    return labels, centers, wss

def pca_scores(X, q=2):
    Xc = X - X.mean(axis=0)                     # center each gene
    U, S, Vt = np.linalg.svd(Xc, full_matrices=False)
    return Xc @ Vt[:q].T, S**2 / (S**2).sum()  # scores, variance fractions

# invented toy data: 60 cells x 20 genes, two hidden populations differing in genes 0-4
rng = np.random.default_rng(0)
hidden = np.repeat([0, 1], 30)
X = rng.normal(0, 1, size=(60, 20))
X[hidden == 1, :5] += 3.0                     # population 1 expresses 5 marker genes

scores, frac = pca_scores(X)
labels, centers, wss = kmeans(X, k=2)
print("variance explained by PC1, PC2:", np.round(frac[:2], 2))
print("cluster sizes:", np.bincount(labels))
agree = max((labels == hidden).mean(), (labels != hidden).mean())   # cluster ids are arbitrary
print("agreement with hidden populations:", agree)
print("marker genes, mean per cluster:", np.round(centers[:, :5].mean(axis=1), 2))

# clusters in pure noise, and double dipping
noise = rng.normal(0, 1, size=(60, 20))
lab, _, _ = kmeans(noise, k=2)
p = [stats.ttest_ind(noise[lab == 0, j], noise[lab == 1, j]).pvalue for j in range(20)]
print("noise cluster sizes:", np.bincount(lab))
print("genes with p < 0.05 between noise clusters:", sum(pj < 0.05 for pj in p), "of 20")
print("smallest p-value:", f"{min(p):.1e}")
```

Output:

```text
variance explained by PC1, PC2: [0.4  0.07]
cluster sizes: [30 30]
agreement with hidden populations: 1.0
marker genes, mean per cluster: [0.02 2.91]
noise cluster sizes: [27 33]
genes with p < 0.05 between noise clusters: 8 of 20
smallest p-value: 1.7e-04
```

With real structure, PC1 carries 40 % of the variance and k-means recovers the hidden populations exactly; the cluster centers identify the marker genes. On noise, k-means still returns two clusters, and 8 of 20 genes look "differentially expressed" between them at $p < 0.05$ where about 1 would be expected by chance: double dipping.

## Worked example

> [!example] k-means by hand (invented marker expression)
> Six cells have expression $1, 2, 3, 8, 9, 10$ of one marker gene; $K = 2$, starting centers $2$ and $3$.
>
> 1. **Assign**: $1, 2 \to$ center 2; $3, 8, 9, 10 \to$ center 3. **Update**: centers $1.5$ and $(3 + 8 + 9 + 10)/4 = 7.5$.
> 2. **Assign**: $3$ is now closer to $1.5$ (distance $1.5$) than to $7.5$ (distance $4.5$): clusters $\{1, 2, 3\}$ and $\{8, 9, 10\}$. **Update**: centers $2$ and $9$.
> 3. **Assign**: nothing changes, the algorithm has converged.
> 4. **Objective**: within-cluster sum of squares $(1 + 0 + 1) + (1 + 0 + 1) = 4$.
>
> The algorithm found a low-expressing and a high-expressing group. Whether these are two cell types, or one cell type in two states, is a biological question that the algorithm cannot answer.

## Common misconceptions

> [!warning] "A cluster is a cell type"
> A cluster is a partition chosen by an algorithm under a resolution, a distance and a feature set. It becomes a cell type only after annotation with known markers and biological validation.[^luecken] Changing the resolution splits or merges clusters; the cells do not change.

> [!warning] "Unsupervised means assumption-free"
> Scaling, the distance, the number of clusters and the starting point all change the result.[^isl12] An unsupervised analysis is as opinionated as a supervised one; its choices are just less visible.

> [!warning] "Two well-separated groups on a PCA plot are biology"
> They may be processing batches. If the batches coincide with the conditions, the plot cannot tell them apart.[^leek] Color the same plot by every technical variable before interpreting it.

> [!warning] "Testing genes between my clusters gives valid p-values"
> The clusters were defined to make the groups differ; on noise the test still finds "significant" genes (Advanced). The p-values are useful for ranking markers, not as evidence that the populations exist.

## Exercises

> [!question] Exercise 1 (L2)
> Supervised or unsupervised? (a) Assigning reads to taxa with a database of labeled genomes. (b) Finding groups of patients with similar gut microbiome composition. (c) Ordering genes so that co-expressed genes are adjacent in a heatmap. (d) Predicting the cell type of new cells from an annotated atlas.

> [!success]- Solution
> (a) Supervised: the reference genomes provide the labels ([[Taxonomic Classification]]). (b) Unsupervised: no response, the groups are to be discovered ([[Clustering]]). (c) Unsupervised: hierarchical clustering of genes orders the rows.[^eisen] (d) Supervised: the atlas labels are the response, the new cells the test inputs ([[Cell Type Annotation]]).

> [!question] Exercise 2 (L2)
> Repeat the worked example starting from centers $1$ and $2$. Do you reach the same partition? What does the result say about running k-means only once on real data?

> [!success]- Solution
> Assign: $1 \to 1$; $2, 3, 8, 9, 10 \to 2$. Update: $1$ and $(2 + 3 + 8 + 9 + 10)/5 = 6.4$. Assign: $2$ (distance 1 versus 4.4) and $3$ (2 versus 3.4) move to the first center: $\{1, 2, 3\}$, $\{8, 9, 10\}$. Update: $2$ and $9$, then stable. Same partition here, because the data have one obvious structure. On real data, k-means reaches a local optimum that depends on the start, so it is run from several random starts and the solution with the smallest objective is kept.[^isl12]

> [!question] Exercise 3 (L2)
> Two genes are measured in raw counts: gene A ranges from 0 to 5,000, gene B from 0 to 20. Which gene dominates the Euclidean distance between cells? Give two ways to fix this and one reason not to standardize blindly.

> [!success]- Solution
> Gene A: a difference of a few hundred counts dwarfs any difference in gene B, so clusters reflect gene A alone. Fixes: a log or variance-stabilizing transformation, then standardizing each gene to mean 0 and standard deviation 1.[^isl12] Caution: standardizing gives every gene the same weight, including genes that are pure noise; this is why single-cell workflows include a feature-selection step that keeps informative genes before reducing dimensions.[^luecken]

> [!question] Exercise 4 (L3, Python)
> With the `kmeans` function and `noise` matrix of the code above, cluster the cells using genes 0 to 9 only, then test genes 0 to 9 and genes 10 to 19 between the two clusters. Explain the difference.

> [!success]- Solution
> ```python
> lab2, _, _ = kmeans(noise[:, :10], k=2)
> p_used = [stats.ttest_ind(noise[lab2 == 0, j], noise[lab2 == 1, j]).pvalue for j in range(10)]
> p_new = [stats.ttest_ind(noise[lab2 == 0, j], noise[lab2 == 1, j]).pvalue for j in range(10, 20)]
> print("p < 0.05, genes used:", sum(x < 0.05 for x in p_used), "/ 10; held-out genes:", sum(x < 0.05 for x in p_new), "/ 10")
> print("held-out p-values:", [round(float(x), 2) for x in p_new])
> # p < 0.05, genes used: 6 / 10; held-out genes: 0 / 10
> # held-out p-values: [0.45, 0.78, 0.53, 0.23, 0.59, 0.68, 0.82, 0.29, 0.82, 0.84]
> ```
>
> The genes used to build the clusters differ between them by construction (6 of 10 "significant" in pure noise). Genes 10 to 19 are independent of the clustering, so their $t$-tests are valid and show nothing. Splitting the data (here, the genes; in practice often the cells or the molecules) into one part for discovery and one for testing restores calibration, the same logic as the [[Train-Test Split]].

> [!question] Exercise 5 (L3)
> A team clusters 200 tumors into 4 expression subtypes, then trains a classifier to predict the subtype from expression and reports 98 % cross-validated accuracy. What does this number show, and what would be a meaningful validation?

> [!success]- Solution
> It mostly shows that the clustering is reproducible from the same features: the labels were derived from the expression data, so predicting them from the same data is close to circular. A meaningful validation tests something the clustering did not use: the subtypes should replicate in an independent cohort (cluster it separately and compare), and they should differ in an external variable such as survival, treatment response or histology. Class discovery followed by class prediction is valid when each step is checked on data the other did not see.[^golub]

## Mastery checklist

- [ ] 1 Recognized: I can define unsupervised learning and name its three tasks (clustering, dimensionality reduction, density estimation).
- [ ] 2 Understood: I can explain why there is no test error, which analyst choices change the result, and how class discovery feeds class prediction.
- [ ] 3 Practiced: I can implement k-means and PCA in NumPy and check a clustering against hidden labels.
- [ ] 4 Applied: on a real single-cell or bulk expression data set, I can cluster, annotate clusters with markers, and check the result against batches and resampling.
- [ ] 5 Explained: I can teach why algorithms always find clusters, what double dipping does to marker-gene p-values, and how to validate a discovered subtype.

## References

[^isl12]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 12 "Unsupervised Learning": the unsupervised setting and its challenges, principal components analysis, k-means and hierarchical clustering (local optima and random starts, scaling of variables, choice of dissimilarity), the NCI60 lab (6,830 genes, 64 cancer cell lines, labels used only to read the result). Chapter checked against the ISLP lab notebooks; the same material is in the unsupervised part of [[Stanford - Statistical Learning with Python]].
[^luecken]: [[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]], *Molecular Systems Biology* 15:e8746 (pre-processing steps before clustering: quality control, normalization, feature selection, dimensionality reduction; cluster annotation with marker genes).
[^golub]: [[Golub 1999 - Molecular Classification of Cancer - Class Discovery and Class Prediction by Gene Expression Monitoring]], Golub TR et al., *Science* 286(5439):531-537 (class discovery with self-organizing maps).
[^eisen]: [[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]], *PNAS* 95(25):14863-14868 (average-linkage hierarchical clustering with a correlation-based similarity; genes of similar function cluster together).
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739 (exploratory detection of batch structure; batches aligned with outcomes).
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (mixture models, clustering, multivariate analysis).
