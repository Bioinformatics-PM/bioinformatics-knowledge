---
aliases:
  - Heat Map
  - Clustered Heatmap
  - Cluster Heat Map
  - Carte de chaleur
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Data Visualization]]"
  - "[[Standard Score]]"
  - "[[Correlation]]"
  - "[[Data Transformation]]"
  - "[[Exploratory Data Analysis]]"
related:
  - "[[Hierarchical Clustering]]"
  - "[[Distance Matrix]]"
  - "[[Distance Metric]]"
  - "[[Cluster Validation]]"
  - "[[Principal Component Analysis]]"
  - "[[Count Matrix]]"
  - "[[Batch Effect]]"
  - "[[Tidy Data]]"
  - "[[Substitution Matrix]]"
projects: []
sources:
  - "[[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[Wong 2011 - Color Blindness]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Heatmap

> [!abstract]
> A heatmap draws a matrix as a grid of colored cells; what it reveals depends on three choices made before drawing: how the values are scaled, how they are mapped to colors, and in which order the rows and columns are placed.

## Definition

A **heatmap** displays a matrix $X$ of $n$ rows and $m$ columns as a grid of $n \times m$ cells, the color of cell $(i, j)$ encoding the value $x_{ij}$. In a **clustered heatmap**, rows (and often columns) are reordered by a hierarchical clustering tree, drawn beside the grid as a dendrogram, so that similar rows sit next to each other and the grouping and the data are seen together.[^eisen][^msmb]

## Why it matters

- **A standard expression figure.** Genes × samples heatmaps of log expression, ordered by clustering, go back to the microarray era: Eisen and colleagues ordered yeast genes by an average-linkage tree, displayed every value as a color, and found that genes of known similar function clustered together.[^eisen]
- **Quality control.** A sample × sample correlation heatmap is one of the first plots of an RNA-seq experiment: replicate groups appear as blocks, and an outlier library or a processing batch shows up as a row and column that do not fit ([[Exploratory Data Analysis]], [[Outlier]], [[Batch Effect]]).[^leek]
- **Any matrix.** Substitution matrices ([[Substitution Matrix]]), pairwise distances between sequences ([[Distance Matrix]]) and linkage disequilibrium between variants ([[Linkage Disequilibrium]]) are all read as heatmaps.
- **A density trade-off.** A heatmap shows thousands of values at once, but the reader sees patterns, not exact numbers: a single value is better read from a table or a [[Scatter Plot]].

## Core (L2)

Drawing a heatmap is a short pipeline of decisions. Each one changes the picture, so each one belongs in the caption.

```mermaid
flowchart LR
  A["matrix<br/>(features x samples)"] --> B["transform<br/>log2(x + 1)"]
  B --> C["filter<br/>e.g. most variable genes"]
  C --> D["scale<br/>none, row or column z-score"]
  D --> E["color map and limits<br/>sequential or diverging"]
  E --> F["order rows and columns<br/>groups or clustering"]
  F --> G["annotate<br/>condition, batch, dendrogram"]
```

**1. Transform and filter.** Counts span orders of magnitude, so they are log-transformed first, otherwise a few huge values use the whole color range ([[Data Transformation]]). Twenty thousand genes cannot be read; a heatmap shows a selection, typically the most variable genes.

**2. Scale.** Unscaled log values show levels: highly expressed genes are dark whatever the samples. Row z-scores show each gene's pattern across samples on a common scale, at the cost of losing levels and amplifying noise in flat genes; this trade-off is worked out in [[Standard Score#Row scaling of an expression matrix]].

**3. Color map and limits.** The map must match what the values mean ([[Data Visualization]]):

| Values | Map | Limits |
|---|---|---|
| magnitudes: log expression, counts, distances | sequential (light to dark, one hue) | data range or robust quantiles |
| deviations from a meaningful center: z-scores, log fold changes, correlations around 0 | diverging (two hues meeting at a neutral color) | symmetric around the center, e.g. $[-2, 2]$ for z-scores |

Values beyond the limits are **clipped** to the end colors, and the legend says so ("≤ −2", "≥ +2"); otherwise one extreme cell compresses every other cell into a narrow band of color (Exercise 2). Avoid a red-green diverging map: red-green color blindness affects up to 8 % of men of Northern European ancestry.[^wong] Blue-to-red maps, as in the figure below, remain readable.

**4. Order.** The file order of genes and samples is arbitrary, and a random order hides structure. Columns are usually ordered by known groups (condition, then replicate); rows by clustering, with the tree computed on the same scaled values that are shown and a stated distance, most often $1 - r$ ([[Correlation]], [[Hierarchical Clustering]]).[^eisen][^msmb] Clustering columns too tests whether the samples group as the design says, which is a quality check rather than a result.

**5. Annotate.** Color bars above the columns, taken from the sample sheet ([[Tidy Data]]), show condition, batch or processing day, so that a block of cells can be attributed to biology or to processing.

![[heatmap-row-ordering-dendrogram.svg]]

Panel A and panel B show the same 72 numbers. In file order (A) the eye finds nothing; ordered by the tree (B), three blocks appear: genes down in treated samples, genes up in treated samples, and four genes high in C1 and T1, which the day bar identifies as the two samples processed on day 1. That third block is a processing artifact, the kind of batch structure that exploratory plots colored by processing date are meant to reveal.[^leek]

## Advanced (L3)

### The tree decides the picture

- **Metric.** Euclidean distance on unscaled log values groups genes by level (all highly expressed genes together); correlation distance $1 - r$ groups them by shape. On row z-scores the two agree: $\lVert z_a - z_b \rVert^2 = 2m(1 - r_{ab})$ (Mathematical representation), so Euclidean clustering of z-scored rows ranks pairs of genes exactly as correlation does.
- **Linkage.** Single, complete and average linkage build different trees from the same distances ([[Hierarchical Clustering]]).
- **A tree is not evidence of clusters.** Clustering returns a tree for any input, noise included; whether the blocks are real is a question for [[Cluster Validation]], and for independent data.

### Leaf order and seriation

A tree does not fix the order of its leaves: each of its $n - 1$ internal nodes can swap its two branches, giving $2^{n-1}$ orders compatible with the same tree. Two leaves can be neighbors in the heatmap and still be joined only at the root. **Optimal leaf ordering** chooses, among these orders, the one minimizing the sum of distances between adjacent rows: it flips branches but never changes the clusters (Computational representation).

### Large matrices

A screen or a printed figure has a few hundred to a thousand pixel rows. With 20,000 genes, each pixel row stands for 20 or more genes, and the renderer silently drops or blends them. Filter first, or aggregate rows by cluster and show the cluster means. Filtering must not use the group labels being displayed, or the heatmap will separate the groups by construction (Exercise 6).

### Sample × sample heatmaps

A correlation or distance matrix between samples is symmetric, with the same order on both axes and the diagonal at its maximum (r = 1) or minimum (distance 0). Correlations between RNA-seq libraries are often all close to 1, so limits from a fixed $[0, 1]$ scale make the matrix uniformly dark: use limits from the data, stated in the legend, or a distance. Blocks along the diagonal are replicate groups; a row lighter than the others is a candidate [[Outlier]]; blocks that follow processing date rather than condition are a [[Batch Effect]].[^leek]

## Mathematical representation

- **Data.** $X \in \mathbb{R}^{n \times m}$, rows are features (genes), columns are samples. A transform $t$ applied elementwise (e.g. $t(x) = \log_2(x + 1)$) and a scaling $s$ give the displayed values $V = s(t(X))$. Row scaling: $v_{ij} = (t_{ij} - \bar t_{i\cdot}) / \sigma_i$, with $\bar t_{i\cdot}$ and $\sigma_i$ the mean and standard deviation of row $i$.
- **Color.** With limits $\ell < h$, each value is normalized and clipped, $u_{ij} = \min\big(1, \max\big(0, (v_{ij} - \ell)/(h - \ell)\big)\big)$, and drawn with color $C(u_{ij})$, where $C : [0, 1] \to \text{RGB}$ is the color map. A diverging map shows its neutral color at $u = 1/2$; the center $c$ of the data lands there if and only if $\ell = c - a$ and $h = c + a$ for some $a > 0$.
- **Order.** Permutations $\pi$ of the rows and $\sigma$ of the columns give the displayed matrix $Y_{kl} = V_{\pi(k)\, \sigma(l)}$. No permutation changes the information; every permutation changes what the eye sees.
- **Z-scores and correlation.** If $z_a, z_b \in \mathbb{R}^m$ are row z-scores computed with divisor $m$, then $\sum_j z_{aj}^2 = m$ and $\frac{1}{m}\sum_j z_{aj} z_{bj} = r_{ab}$, Pearson's correlation. Hence

$$\lVert z_a - z_b \rVert^2 = \sum_j z_{aj}^2 + \sum_j z_{bj}^2 - 2 \sum_j z_{aj} z_{bj} = 2m(1 - r_{ab}).$$

> [!tip] In plain words
> The distance between two rows of z-scores depends only on their correlation: 0 when $r_{ab} = 1$, larger as the correlation drops, largest at $r_{ab} = -1$. The closest rows are therefore the most correlated ones.

- **Seriation.** For a distance $d$ between rows, the cost of an order is $L(\pi) = \sum_{k=1}^{n-1} d\big(\pi(k), \pi(k+1)\big)$; optimal leaf ordering minimizes $L$ over the $2^{n-1}$ orders compatible with a given tree.

## Computational representation

A matrix with row and column labels, a function from value to color, and two orders. The color function can be tested in text: here a five-symbol diverging scale (`==` low, `..` near 0, `##` high) with limits $\pm 2$. The data are invented: 12 genes in 6 samples (C = control, T = treated), with three hidden groups stored interleaved.

```python
import numpy as np
from scipy.cluster.hierarchy import linkage, leaves_list, optimal_leaf_ordering
from scipy.spatial.distance import pdist, squareform

samples = ["C1", "C2", "C3", "T1", "T2", "T3"]           # invented design
treated = np.array([0, 0, 0, 1, 1, 1])
day1 = np.array([1, 0, 0, 1, 0, 0])                       # C1 and T1 processed on day 1
groups = ["up", "down", "day1"] * 4                       # file order interleaves the groups
genes = [f"g{i:02d}" for i in range(1, 13)]
effect = {"up": 1.5 * treated, "down": -1.5 * treated, "day1": 1.5 * day1}
rng = np.random.default_rng(42)
base = rng.uniform(4, 10, size=12)                        # log2 expression levels
X = np.array([base[i] + effect[g] for i, g in enumerate(groups)]) + rng.normal(0, 0.3, (12, 6))
Z = (X - X.mean(axis=1, keepdims=True)) / X.std(axis=1, keepdims=True)   # row z-scores

def shade(z: float, lim: float = 2.0) -> str:
    """Diverging text color map: clip to [-lim, lim], five equal bins centred on 0."""
    u = (min(max(z, -lim), lim) + lim) / (2 * lim)        # map to [0, 1]
    return "=-.+#"[min(int(u * 5), 4)] * 2

def show(M, rows, cols):
    print("     " + " ".join(samples[j] for j in cols))
    for i in rows:
        print(genes[i], " ".join(shade(M[i, j]) for j in cols), groups[i])

D = pdist(Z, metric="correlation")                       # 1 - r between genes
tree = linkage(D, method="average")
order = leaves_list(optimal_leaf_ordering(tree, D))
show(Z, range(12), range(6))
print()
show(Z, order, range(6))

Dm = squareform(D)
adjacent = lambda o: round(sum(Dm[a, b] for a, b in zip(o[:-1], o[1:])), 2)
print("adjacent 1 - r: file", adjacent(list(range(12))), "| tree", adjacent(leaves_list(tree)),
      "| optimal", adjacent(order))
print(np.allclose(pdist(Z, "sqeuclidean"), 2 * Z.shape[1] * D))   # ||z_a - z_b||^2 = 2m(1 - r)
```

Output:

```text
     C1 C2 C3 T1 T2 T3
g01 == -- -- ++ ## ++ up
g02 ## ++ ++ == -- -- down
g03 ## -- -- ## -- -- day1
g04 .. == == ++ ++ ## up
g05 ## ++ ++ -- -- -- down
g06 ++ -- -- ## -- -- day1
g07 -- -- -- ## ++ ++ up
g08 ++ ++ ++ -- == -- down
g09 ++ -- -- ## -- -- day1
g10 -- -- -- ## ++ ++ up
g11 ++ ## ++ -- == -- down
g12 ## -- -- ++ -- -- day1

     C1 C2 C3 T1 T2 T3
g02 ## ++ ++ == -- -- down
g05 ## ++ ++ -- -- -- down
g11 ++ ## ++ -- == -- down
g08 ++ ++ ++ -- == -- down
g12 ## -- -- ++ -- -- day1
g06 ++ -- -- ## -- -- day1
g03 ## -- -- ## -- -- day1
g09 ++ -- -- ## -- -- day1
g01 == -- -- ++ ## ++ up
g10 -- -- -- ## ++ ++ up
g07 -- -- -- ## ++ ++ up
g04 .. == == ++ ++ ## up
adjacent 1 - r: file 13.84 | tree 2.37 | optimal 2.03
True
```

The tree order cuts the sum of adjacent distances from 13.84 to 2.37, and optimal leaf ordering, which only flips branches, lowers it to 2.03. Plotting libraries wrap the same steps (scaling, distance, linkage, ordering, colors) in one clustered-heatmap function: read which defaults it uses before trusting its picture.

## Worked example

> [!example] Reading the clustered heatmap of the figure (invented data)
> 1. **Scale and limits.** Row z-scores, diverging map clipped at ±2: colors compare samples within a gene, not genes with each other. A red cell means "high for this gene", not "highly expressed".
> 2. **Columns.** Ordered by design (C1-C3, then T1-T3) with two annotation bars: condition and processing day (day 1: C1 and T1).
> 3. **Row blocks.** Four genes are red in controls and blue in treated samples (down in treated), four the reverse (up). Four more are red in C1 and T1 only: the samples share a processing day, not a condition.
> 4. **Tree heights.** The day-1 block joins the up block at $1 - r = 0.86$ and the down block only at the root ($1.49$): the up and down patterns are almost exact opposites (their mean profiles have $r = -0.99$), and the day-1 pattern is nearly unrelated to both.
> 5. **Conclusion.** Eight genes follow the treatment; four follow the processing day and must not be reported as biology. The next step is a model with both terms, `~ day + condition` ([[Design Matrix]]), rather than a judgment from colors.

## Common misconceptions

> [!warning] "Rows next to each other are similar"
> Only within a subtree. The tree allows $2^{n-1}$ leaf orders, and two neighbors at the boundary of two blocks may be joined only at the root. Read the dendrogram heights, not the adjacency.

> [!warning] "The heatmap of my differential genes confirms that the groups differ"
> Genes selected because they differ between groups will separate the groups on any data, pure noise included (Exercise 6). Such a heatmap illustrates a result; it cannot support it.

> [!warning] "Colors can be compared between two heatmaps"
> Only if both use the same transform, the same scaling and the same color limits. Two row-scaled heatmaps each use their full color range, whatever the size of the effects.

## Exercises

> [!question] Exercise 1 (L2)
> Choose a color map (sequential or diverging) and limits for: (a) log2(CPM + 1) of 50 genes, values 0 to 14; (b) log2 fold changes from −3.5 to +6.2; (c) correlations between 12 RNA-seq libraries, from 0.91 to 1; (d) row z-scores.

> [!success]- Solution
> (a) Sequential, limits 0 to 14 (magnitudes, no meaningful center). (b) Diverging centered on 0 with symmetric limits, for example $\pm 4$ with values beyond clipped and the legend saying "≥ +4"; asymmetric limits $[-3.5, 6.2]$ would put the neutral color at $+1.35$, so unchanged genes would look down-regulated. (c) Sequential with limits 0.9 to 1, stated in the legend: on $[0, 1]$ every cell would be nearly the same dark color. (d) Diverging, symmetric, for example $\pm 2$ with clipping.

> [!question] Exercise 2 (L2)
> A matrix of z-scores lies in $[-2, 2]$ except one cell at $+9$. The plotting function sets the limits to the data range $[-2, 9]$ with a diverging map. What fraction of the color range do the other cells use, and where does $z = 0$ fall?

> [!success]- Solution
> The bulk spans 4 of 11 units: $4/11 = 0.364$ of the range. $z = 0$ maps to $u = (0 - (-2))/11 = 0.182$, far from the neutral color at $u = 0.5$: every gene with no change appears colored as low, and genes truly low and high are squeezed into a third of the map. Fix: symmetric limits $\pm 2$, with clipping of the $+9$ cell stated in the legend, and a look at that cell's raw value.

> [!question] Exercise 3 (L2)
> In the figure, a colleague proposes to report the twelve genes as "treatment-responsive" because all of them have strong colors in some treated sample. Which ones would you keep, and what would you check before reporting any?

> [!success]- Solution
> Keep the eight genes of the up and down blocks, whose colors change with condition across all three pairs. The four day-1 genes are red in C1 and T1, a control and a treated sample processed the same day: their pattern follows processing, not condition. Before reporting, fit a model with day and condition and test the condition effect, and check unscaled values: row scaling makes a gene with a tiny change look as strong as one with a large change ([[Standard Score]]).

> [!question] Exercise 4 (L3)
> Prove that for row z-scores computed with divisor $m$, $\lVert z_a - z_b\rVert^2 = 2m(1 - r_{ab})$. Deduce that average-linkage clustering of z-scored rows with squared Euclidean distance and with correlation distance $1 - r$ give the same tree shape.

> [!success]- Solution
> A z-scored row has mean 0 and variance 1 with divisor $m$, so $\sum_j z_{aj}^2 = m$; Pearson's $r$ is the mean product of z-scores, $r_{ab} = \frac1m \sum_j z_{aj} z_{bj}$. Expanding the square gives $m + m - 2m r_{ab}$. The squared Euclidean distance is $2m$ times $1 - r$, a positive constant factor; average linkage averages distances, so every merge height is multiplied by $2m$ and the order of merges, hence the tree shape, is unchanged. (With plain, unsquared Euclidean distance and average linkage the heights are averages of square roots, so the trees can differ.)

> [!question] Exercise 5 (L3)
> The toy tree has 12 leaves. How many leaf orders are compatible with it? The output above gives adjacent sums 13.84 (file), 2.37 (tree) and 2.03 (optimal). Does optimal leaf ordering change the clusters you would cut from the tree?

> [!success]- Solution
> $2^{11} = 2048$ orders, one choice per internal node. Optimal leaf ordering picks among them the one with the smallest sum of adjacent distances (2.03), by flipping branches; the merges and their heights are untouched, so any cut of the tree gives the same clusters. Only the placement of blocks and of the rows within them changes, which can make gradients within a block easier to see.

> [!question] Exercise 6 (L3, Python)
> Simulate 2,000 genes × 6 samples of pure noise, label samples 1-3 "control" and 4-6 "treated", select the 20 genes with the largest $|t|$ between groups, and cluster the samples (row z-scores, average linkage, correlation distance) into two groups. Do the same with 20 random genes. Explain.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.stats import ttest_ind
> from scipy.cluster.hierarchy import linkage, fcluster
>
> rng = np.random.default_rng(1)
> noise = rng.normal(0, 1, (2000, 6))                    # 2000 genes, no true difference
> group = np.array([0, 0, 0, 1, 1, 1])
> t = ttest_ind(noise[:, group == 1], noise[:, group == 0], axis=1).statistic
>
> def column_clusters(M):
>     Zs = (M - M.mean(axis=1, keepdims=True)) / M.std(axis=1, keepdims=True)
>     return fcluster(linkage(Zs.T, method="average", metric="correlation"), 2, "maxclust")
>
> top = noise[np.argsort(-np.abs(t))[:20]]               # the 20 "most differential" genes
> rand = noise[rng.choice(2000, 20, replace=False)]      # 20 genes chosen at random
> print("selected:", column_clusters(top), "random:", column_clusters(rand))
> print("min |t| among selected:", round(np.sort(np.abs(t))[-20], 2))
> # selected: [2 2 2 1 1 1] random: [2 1 1 2 1 2]
> # min |t| among selected: 4.67
> ```
>
> The selected genes split the samples exactly into "control" and "treated", although no gene differs: among 2,000 noise genes, some have $|t| \ge 4.67$ by chance, and they were chosen precisely because they separate the labels. Random genes give a meaningless split. Heatmaps of genes selected by a group comparison prove nothing about the groups; the evidence must come from a test with multiple-testing control ([[Multiple Testing Correction]]) or from independent samples.

## Mastery checklist

- [ ] 1 Recognized: I can say what a heatmap encodes and name its three choices: scaling, color map with limits, order.
- [ ] 2 Understood: I can explain when to use a sequential or a diverging map, why limits must be symmetric and clipped, what row scaling hides, and why leaf order is not unique.
- [ ] 3 Practiced: I can compute row z-scores, a correlation-distance tree and an optimal leaf order in Python, and draw a clustered heatmap with annotation bars.
- [ ] 4 Applied: on a real RNA-seq dataset I draw a sample × sample correlation heatmap and a clustered heatmap of variable genes annotated with condition and batch, and identify batch structure.
- [ ] 5 Explained: I can teach the identity between Euclidean distance on z-scores and correlation distance, the selection circularity of DE-gene heatmaps, and how to caption a heatmap completely.

## References

[^eisen]: [[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]], Eisen MB, Spellman PT, Brown PO, Botstein D, *PNAS* 95(25):14863-14868 (average-linkage clustering with a correlation-based similarity; the tree orders the genes of the data table; each value shown as a color; genes of similar function cluster together).
[^msmb]: [[Modern Statistics for Modern Biology (Holmes)]], graphics (heatmaps and color palettes) and clustering.
[^wong]: [[Wong 2011 - Color Blindness]], Wong B, *Nature Methods* 8(6):441 (prevalence of red-green color blindness).
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739 (exploratory detection of batch structure; batches aligned with outcomes).
