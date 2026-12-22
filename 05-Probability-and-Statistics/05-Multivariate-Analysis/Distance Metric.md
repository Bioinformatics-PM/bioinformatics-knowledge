---
aliases:
  - Metric
  - Dissimilarity
  - Dissimilarity Measure
  - Distance Function
  - Métrique
  - Distance (mathématiques)
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Vector Norm]]"
  - "[[Correlation]]"
  - "[[Standard Score]]"
  - "[[Hamming Distance]]"
  - "[[Set]]"
  - "[[Covariance Matrix]]"
related:
  - "[[Distance Matrix]]"
  - "[[Jaccard Index]]"
  - "[[Edit Distance]]"
  - "[[Dot Product]]"
  - "[[Clustering]]"
  - "[[Hierarchical Clustering]]"
  - "[[Mahalanobis Distance]]"
  - "[[Multidimensional Scaling]]"
  - "[[Evolutionary Distance]]"
  - "[[UPGMA]]"
projects: []
sources:
  - "[[Encyclopedia of Distances (Deza)]]"
  - "[[Modern Statistics for Modern Biology (Holmes)]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]]"
  - "[[Bioinformatics Algorithms (Compeau)]]"
---

# Distance Metric

> [!abstract]
> A metric is a distance that obeys four rules (never negative, zero only between identical objects, symmetric, and no shortcut through a third point); Euclidean, Manhattan, correlation, Hamming and Jaccard distances each define "close" differently, and the choice decides which genes, cells or samples end up together.

## Definition

A **dissimilarity** (or distance in the broad sense) on a set $\mathcal{X}$ is a function $d : \mathcal{X} \times \mathcal{X} \to \mathbb{R}$ with $d(x, y) \ge 0$, $d(x, y) = d(y, x)$ and $d(x, x) = 0$. It is a **metric** if, in addition, $d(x, y) = 0$ only when $x = y$, and the **triangle inequality** $d(x, z) \le d(x, y) + d(y, z)$ holds for all $x, y, z$.[^deza] Every [[Vector Norm]] defines a metric $d(x, y) = \lVert x - y \rVert$; many useful dissimilarities of statistics and bioinformatics are not metrics.

## Why it matters

- **It defines the result.** Clustering, trees and neighbour graphs only see the distances; the same data clustered with another distance gives other groups. The choice of dissimilarity has a strong effect on the clustering obtained and should follow from the data type and the scientific question.[^isl][^holmes]
- **Genes by pattern.** Eisen and colleagues clustered yeast and human genes with a correlation-based similarity, so that genes rising and falling together grouped regardless of their expression level, and genes of related function fell into the same clusters.[^eisen]
- **Each data type has its own distance.** Log expression profiles (Euclidean, correlation), presence/absence of species or k-mers ([[Jaccard Index]]), equal-length barcodes and SNP profiles ([[Hamming Distance]]), sequences with indels ([[Edit Distance]]), aligned sequences under a mutation model ([[Evolutionary Distance]]).[^holmes]
- **Algorithms rely on the axioms.** Nearest-neighbour searches prune candidates with the triangle inequality (Mathematical representation), and tree methods assume tree-like distances (Advanced). Feeding them a non-metric silently voids those guarantees.

## Core (L2)

### Checking the four axioms

| Axiom | Statement | Typical failure |
|---|---|---|
| Nonnegativity, $d(x, x) = 0$ | no negative distances, zero to itself | rarely fails |
| Identity of indiscernibles | $d(x, y) = 0 \Rightarrow x = y$ | $1 - r$ is 0 for two different profiles with the same shape |
| Symmetry | $d(x, y) = d(y, x)$ | directional scores (alignment score of a read against a reference, containment) |
| Triangle inequality | $d(x, z) \le d(x, y) + d(y, z)$ | squared Euclidean, $1 - r$, $1 - \cos$ |

A dissimilarity that fails only the identity axiom (distinct objects at distance 0) is a pseudometric: it treats as identical the objects it cannot tell apart, which is often exactly the intention (two genes with the same pattern).

### A catalogue

| Distance | Data | Formula | Metric? | Bio use |
|---|---|---|---|---|
| Euclidean | numeric profiles | $\sqrt{\sum_k (x_k - y_k)^2}$ | yes | samples on log scale, PCA space ([[Vector Norm]]) |
| Manhattan | numeric profiles | $\sum_k \lvert x_k - y_k \rvert$ | yes | less dominated by one large difference |
| Correlation | profiles | $1 - r(x, y)$ | no | co-expression patterns ([[Correlation]]) |
| Root correlation | profiles | $\sqrt{2(1 - r(x, y))}$ | pseudometric | Euclidean distance of z-scored profiles |
| Hamming | equal-length strings, binary vectors | number of differing positions | yes | barcodes, SNP profiles ([[Hamming Distance]]) |
| Jaccard | sets, presence/absence | $1 - \lvert A \cap B \rvert / \lvert A \cup B \rvert$ | yes | k-mer sets, species lists ([[Jaccard Index]]) |
| Edit | strings | minimum number of edits | yes | reads, sequences with indels ([[Edit Distance]]) |

Euclidean, Manhattan, maximum and their generalization (Minkowski), Hamming and edit distances, and Jaccard distance for binary data are the standard menu of biological data analysis.[^holmes][^deza]

### Choosing

1. **Level or shape?** If two genes that rise and fall together should be neighbours whatever their mean expression, use a correlation-based distance, or Euclidean distance after z-scoring each gene ([[Standard Score]]); if absolute levels matter (sample QC on log counts), use Euclidean.[^isl]
2. **Scale.** Euclidean distance on raw counts is dominated by the most expressed genes; transform first ([[Vector Norm]]).
3. **Presence or abundance?** For presence/absence data, shared presences are informative while shared absences usually are not, which is what the Jaccard distance encodes.[^holmes]
4. **Sequences.** Hamming for equal lengths without indels, edit distance otherwise, a model-based distance for evolution.

![[distance-choice-gene-profiles.svg]]

## Advanced (L3)

**Stronger than metric.** Tree methods need more than the triangle inequality.
- An **ultrametric** satisfies $d(x, z) \le \max\{d(x, y), d(y, z)\}$. Distances between the leaves of a rooted tree whose leaves all sit at the same distance from the root (a molecular clock) are ultrametric, and [[UPGMA]] builds such trees.[^compeau]
- A **tree metric** (additive distance) is one where every distance is the length of the path between two leaves of a weighted tree; it is characterized by the four-point condition, tested on a matrix in [[Distance Matrix#Advanced (L3)]].[^compeau] [[Neighbor Joining]] recovers the tree exactly from an additive matrix.[^compeau]

**Metric does not mean Euclidean.** Take a star tree: a center $c$ at distance 1 from three leaves, the leaves at distance 2 from each other. It is a metric, but no points of any $\mathbb{R}^m$ realize it: the leaves would form an equilateral triangle of side 2, whose circumradius $2/\sqrt3 \approx 1.155$ exceeds 1. Ordination methods that embed a distance matrix in Euclidean space must then distort it ([[Multidimensional Scaling]]).

**Useful non-metrics.** Squared Euclidean distance fails the triangle inequality, yet it is the quantity k-means and Ward linkage minimize, because sums of squares decompose nicely ([[K-Means Clustering]], [[Hierarchical Clustering]]). Non-metric dissimilarities are fine for methods that only rank or sum distances; they break methods that prune or build trees with the axioms. Correlations between variables, rather than between profiles, lead to the [[Mahalanobis Distance]].

## Mathematical representation

- **Metric space**: a pair $(\mathcal{X}, d)$ satisfying the four axioms of the Definition.[^deza]
- **Reverse triangle inequality**: $\lvert d(x, y) - d(y, z) \rvert \le d(x, z)$. If $d(q, p)$ and $d(p, x)$ are known for a pivot $p$, then $d(q, x) \ge \lvert d(q, p) - d(p, x) \rvert$: a nearest-neighbour search can discard $x$ without computing $d(q, x)$ when that bound already exceeds the best distance found.
- **Correlation as a distance.** For profiles over $n$ samples z-scored to $z_x, z_y$, $\lVert z_x - z_y \rVert^2 = 2(n - 1)(1 - r)$ ([[Standard Score#Mathematical representation]]). Hence $\sqrt{2(1 - r)} = \lVert z_x - z_y \rVert / \sqrt{n - 1}$ inherits the triangle inequality from the Euclidean norm; it is a metric on z-scored profiles and a pseudometric on raw ones.
- **$1 - r$ is not a metric.** The invented profiles $x = (6, 4, 5)$, $y = (6, 5, 4)$, $z = (5, 6, 4)$ have centered versions $(1, -1, 0)$, $(1, 0, -1)$, $(0, 1, -1)$, so $r_{xy} = r_{yz} = 1/2$ and $r_{xz} = -1/2$. Then $d(x, z) = 1.5 > d(x, y) + d(y, z) = 0.5 + 0.5$. The same three vectors at 60°, 60° and 120° break $1 - \cos\theta$ ([[Dot Product]]).
- **Squared Euclidean is not a metric.** On the line, points $0, 1, 2$: $(2 - 0)^2 = 4 > 1 + 1$.
- **Ultrametric implies metric**: $\max\{a, b\} \le a + b$ for $a, b \ge 0$.

## Computational representation

A checker that tests the axioms on a finite set of objects ($O(m^3)$ for $m$ objects), and the distances of the figure, by hand and with SciPy.

```python
import math
from statistics import correlation    # Python 3.10+

profiles = {                          # invented log2 expression, 6 time points
    "G1": [2, 3, 5, 6, 5, 3],
    "G2": [6, 7, 9, 10, 9, 7],        # G1 shifted up by 4: same shape, higher level
    "G3": [5, 4, 3, 2, 3, 4],         # near G1's level, opposite shape
    "G4": [1, 2, 6, 8, 6, 2],         # G1's shape, larger amplitude
}

def euclidean(x, y):
    return math.sqrt(sum((a - b) ** 2 for a, b in zip(x, y)))

def manhattan(x, y):
    return sum(abs(a - b) for a, b in zip(x, y))

def correlation_distance(x, y):       # 1 - r: a dissimilarity, not a metric
    return 1 - correlation(x, y)

def check_metric(names, d, tol=1e-12):
    """Report which metric axioms a dissimilarity d fails on the given points."""
    fails = set()
    for x in names:
        if abs(d(x, x)) > tol:
            fails.add("d(x,x)=0")
        for y in names:
            if d(x, y) < -tol: fails.add("nonnegative")
            if x != y and d(x, y) <= tol: fails.add("d(x,y)>0 for x!=y")
            if abs(d(x, y) - d(y, x)) > tol: fails.add("symmetric")
            for z in names:
                if d(x, z) > d(x, y) + d(y, z) + tol:
                    fails.add("triangle")
    return sorted(fails) or ["metric on these points"]

names = list(profiles)
for f in (euclidean, manhattan, correlation_distance):
    row = {g: round(f(profiles["G1"], profiles[g]), 3) for g in names[1:]}
    print(f.__name__, row, "nearest to G1:", min(row, key=row.get))

trio = {"x": [6, 4, 5], "y": [6, 5, 4], "z": [5, 6, 4]}   # invented 3-sample profiles
for f in (correlation_distance, lambda u, v: math.sqrt(2 * (1 - correlation(u, v))),
          lambda u, v: euclidean(u, v) ** 2, euclidean):
    print(check_metric(list(trio), lambda a, b: f(trio[a], trio[b])))
print([round(correlation_distance(trio[a], trio[b]), 3) for a, b in ("xy", "yz", "xz")])
dup = {"a": [1, 2, 3], "b": [2, 4, 6]}
print(check_metric(list(dup), lambda a, b: correlation_distance(dup[a], dup[b])))

import numpy as np
from scipy.spatial.distance import pdist, squareform
X = np.array(list(profiles.values()), float)
for m in ("euclidean", "cityblock", "correlation"):
    print(m, squareform(pdist(X, metric=m))[0].round(3))
B = np.array([[1, 0, 1, 1, 0], [1, 1, 1, 0, 0]], bool)   # invented presence/absence
print(pdist(B, "hamming"), pdist(B, "jaccard"))
```

```text
euclidean {'G2': 9.798, 'G3': 5.916, 'G4': 3.0} nearest to G1: G4
manhattan {'G2': 24, 'G3': 13, 'G4': 7} nearest to G1: G4
correlation_distance {'G2': 0.0, 'G3': 1.985, 'G4': 0.006} nearest to G1: G2
['triangle']
['metric on these points']
['triangle']
['metric on these points']
[0.5, 0.5, 1.5]
['d(x,y)>0 for x!=y']
euclidean [0.    9.798 5.916 3.   ]
cityblock [ 0. 24. 13.  7.]
correlation [0.    0.    1.985 0.006]
[0.4] [0.5]
```

SciPy names Manhattan `cityblock`, and its `correlation` metric is $1 - r$. Its `hamming` returns the **proportion** of differing positions (2 of 5 = 0.4), not the count; its `jaccard` ignores positions absent in both vectors (2 mismatches among the 4 positions present in either = 0.5). A checker on a few points can only refute the axioms, never prove them: proofs are in the Mathematical representation.

## Worked example

> [!example] Who is G1's neighbour? (figure and code above, invented data)
> 1. **Euclidean.** $G1 - G2 = (-4, \dots, -4)$, so $d = 4\sqrt6 = 9.80$. $G1 - G3 = (-3, -1, 2, 4, 2, -1)$, $d = \sqrt{35} = 5.92$. $G1 - G4 = (1, 1, -1, -2, -1, 1)$, $d = \sqrt9 = 3$. Ranking: G4, G3, G2.
> 2. **Correlation.** G2 is G1 plus a constant: $r = 1$, $d = 0$. G4 has G1's shape with a larger swing: $r = 0.994$, $d = 0.006$. G3 moves opposite: $r = -0.985$, $d = 1.985$. Ranking: G2, G4, G3.
> 3. **Read it.** Under Euclidean distance, G3 (opposite regulation) is closer to G1 than G2 (identical regulation at a higher level). Clustering by Euclidean distance groups genes by expression level, by correlation it groups them by pattern, which is what co-regulation analysis wants.[^eisen]
> 4. **The price.** $d(G1, G2) = 0$ although the genes differ: correlation distance cannot see level, and it violates the triangle inequality (code). Z-scoring each gene and using Euclidean distance gives the same ranking with a true metric on the scaled profiles.

## Common misconceptions

> [!warning] "Correlation distance is a metric"
> $1 - r$ fails the triangle inequality and gives 0 between different profiles. Use $\sqrt{2(1 - r)}$, or Euclidean distance on z-scores, when an algorithm needs a metric.

> [!warning] "The distance is a technical detail of the clustering function"
> It is the definition of similarity. In the worked example, Euclidean and correlation distances give opposite answers about the same gene; the default of a function is not a biological decision.[^isl]

> [!warning] "Any sensible-looking score of difference is a metric"
> Overlap scores, squared distances and one-directional alignment scores fail axioms (Exercise 4). Check before handing a dissimilarity to a method that assumes a metric or a tree.

## Exercises

> [!question] Exercise 1 (L2)
> Which axioms hold for: (a) $d(x, y) = \lvert x - y \rvert$ on $\mathbb{R}$; (b) $d(x, y) = (x - y)^2$; (c) $d(s, t) = \lvert \operatorname{len}(s) - \operatorname{len}(t) \rvert$ on DNA strings; (d) $d(x, y) = 1 - r(x, y)$ on expression profiles?

> [!success]- Solution
> (a) All four: a metric. (b) All but the triangle inequality ($0, 1, 2$ gives $4 > 2$). (c) Nonnegative, symmetric, triangle inequality (from (a)), but `ACG` and `TTT` are at distance 0: a pseudometric. (d) Nonnegative ($r \le 1$), symmetric, $d(x, x) = 0$, but distinct profiles can be at 0 and the triangle inequality fails.

> [!question] Exercise 2 (L2)
> For the invented profiles $x = (1, 3, 2, 5)$ and $y = (2, 4, 4, 6)$, compute the Euclidean, Manhattan and correlation distances. Recompute after adding 3 to every value of $y$. Which distances changed, and what does that mean for a sample sequenced deeper (a constant shift on the log scale)?

> [!success]- Solution
> Differences $(-1, -1, -2, -1)$: Euclidean $\sqrt7 = 2.646$, Manhattan 5, and $r = 0.956$, so $1 - r = 0.044$. After the shift, differences $(-4, -4, -5, -4)$: Euclidean $\sqrt{73} = 8.544$, Manhattan 17, correlation unchanged at 0.044 (correlation ignores additive shifts). A global log-scale shift, such as a deeper library without normalization, moves a sample away under Euclidean distance but not under correlation; normalize before Euclidean QC distances.

> [!question] Exercise 3 (L2)
> Choose a distance and justify it: (a) clustering genes by their temporal pattern in a time course; (b) comparing soil samples by which bacterial genera are present; (c) assigning reads to 8-nt sample barcodes with substitution errors only; (d) checking that RNA-seq replicates resemble each other on log-normalized counts.

> [!success]- Solution
> (a) Correlation-based, or Euclidean after z-scoring each gene: shape matters, not level. (b) Jaccard: presence/absence, shared absences uninformative. (c) Hamming: equal lengths, substitutions only. (d) Euclidean on log-normalized values: absolute differences between samples are what QC looks for.

> [!question] Exercise 4 (L3, Python)
> The overlap dissimilarity $1 - \lvert A \cap B \rvert / \min(\lvert A \rvert, \lvert B \rvert)$ is used to say that a short sequence is contained in a longer one. Using `check_metric` from above, test it and the Jaccard distance on the 2-mer sets of the invented sequences A = `ACGTAC`, B = `TTGGTT`, C = `ACGTACGGTT`.

> [!success]- Solution
> ```python
> def kmers(s, k=2):
>     return {s[i:i + k] for i in range(len(s) - k + 1)}
>
> seqs = {"A": "ACGTAC", "B": "TTGGTT", "C": "ACGTACGGTT"}     # invented
> K = {n: kmers(s) for n, s in seqs.items()}
> overlap = lambda a, b: 1 - len(K[a] & K[b]) / min(len(K[a]), len(K[b]))
> jacc = lambda a, b: 1 - len(K[a] & K[b]) / len(K[a] | K[b])
> print(round(overlap("A", "C"), 3), round(overlap("C", "B"), 3), round(overlap("A", "B"), 3))
> print(check_metric(list(K), overlap), check_metric(list(K), jacc))
> ```
> Output: `0.0 0.25 0.75`, then `['d(x,y)>0 for x!=y', 'triangle'] ['metric on these points']`. A's 2-mers are all in C (distance 0) and C covers 3 of B's 4 (0.25), yet A and B share one 2-mer (0.75 > 0 + 0.25). Containment is a useful score, but not a distance; the Jaccard distance is a metric ([[Jaccard Index#Advanced (L3)]]).

> [!question] Exercise 5 (L3)
> Prove that in an ultrametric every triangle is isosceles, with its two largest sides equal.

> [!success]- Solution
> Let the sides be $a = d(x, y) \le b = d(y, z) \le c = d(x, z)$, after renaming. The ultrametric inequality gives $c \le \max\{a, b\} = b$, so $c = b$. On a clock-like tree, the two most distant leaves of any triple are equally far from the third, because both join its lineage at the same, deepest, common ancestor.

## Mastery checklist

- [ ] 1 Recognized: I can state the four metric axioms and name five distances used in bioinformatics.
- [ ] 2 Understood: I can explain why $1 - r$ and squared Euclidean are not metrics, and when level or shape should define closeness.
- [ ] 3 Practiced: I can check axioms in code, compute Euclidean, Manhattan, correlation, Hamming and Jaccard distances, and know SciPy's conventions for each.
- [ ] 4 Applied: on a real expression dataset, I compared the nearest neighbours of a gene or sample under two distances and explained the differences.
- [ ] 5 Explained: I can teach ultrametric and tree metrics, why a metric need not be Euclidean, and which algorithms break on non-metric input.

## References

[^deza]: [[Encyclopedia of Distances (Deza)]], 2nd ed. (2013), ch. 1 "General Definitions".
[^holmes]: [[Modern Statistics for Modern Biology (Holmes)]], exploration and structure part (clustering: measures of distance).
[^isl]: [[An Introduction to Statistical Learning (James)]], unsupervised learning chapter (choice of dissimilarity measure).
[^eisen]: [[Eisen 1998 - Cluster Analysis and Display of Genome-Wide Expression Patterns]], *PNAS*.
[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "Which Animal Gave Us SARS?" (distance-based phylogeny).
