---
aliases:
  - Population Subdivision
  - Genetic Structure
  - Population Substructure
  - Structure de population
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Principal Component Analysis]]"
  - "[[Fixation Index]]"
  - "[[Allele Frequency]]"
  - "[[Genotype]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Gene Flow]]"
  - "[[Genetic Drift]]"
related:
  - "[[Population Stratification]]"
  - "[[Ancestry Inference]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Inbreeding]]"
  - "[[Heterozygosity]]"
  - "[[Identity by Descent]]"
  - "[[Clustering]]"
  - "[[Linear Mixed Model]]"
  - "[[Nucleotide Diversity]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Novembre 2008 - Genes Mirror Geography Within Europe]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
  - "[[Patterson 2006 - Population Structure and Eigenanalysis]]"
  - "[[Auton 2015 - A Global Reference for Human Genetic Variation]]"
---

# Population Structure

> [!abstract]
> A population is structured when its members do not mate at random across its range, so that allele frequencies differ between groups or change across space; principal component analysis of genome-wide genotypes reveals this structure as clusters, gradients and mixtures.

## Definition

**Population structure** is any departure from random mating across a species' range that makes allele frequencies vary systematically: subdivision into partially isolated subpopulations, which drift apart and are pulled together by gene flow, or mating mostly with neighbours, which produces gradients of differentiation with distance (isolation by distance).[^hartl] A third pattern, **admixture**, arises when individuals draw ancestry from several source populations ([[Gene Flow#Advanced (L3)]]). The amount of differentiation is summarized by $F_{ST}$ ([[Fixation Index]]); its shape, at the level of individuals, is read from a PCA of their genotypes.[^patterson]

## Why it matters

- **It breaks random-mating models.** Pooling subpopulations creates a heterozygote deficit (the Wahlund effect) and associations between unlinked loci, so Hardy-Weinberg tests and LD statistics on a structured sample measure structure, not only the loci ([[Hardy-Weinberg Equilibrium#Advanced (L3)]], [[Linkage Disequilibrium]]).[^hartl]
- **It confounds association studies.** When cases and controls differ in ancestry, every variant whose frequency differs between ancestral populations looks associated; principal components of the genotypes describe ancestry along continuous axes, and adjusting for them removes these spurious associations ([[Population Stratification]], [[Genome-Wide Association Study]]).[^price]
- **It records history and geography.** In about 3,000 Europeans genotyped at over half a million sites, a two-dimensional PCA summary resembles a map of Europe and places individuals near their reported origin, although average differentiation is low.[^novembre]
- **It organizes reference data.** Reference panels are sampled by population: the 1000 Genomes Project sequenced 2,504 individuals from 26 populations,[^auton] the frame on which new samples are placed for ancestry checks ([[Ancestry Inference]]).

## Core (L2)

### Three patterns and their signatures

```mermaid
flowchart TD
    S["Non-random mating<br/>across the range"] --> D["Discrete subpopulations<br/>(isolation, then drift)"]
    S --> C["Isolation by distance<br/>(mating with neighbours)"]
    S --> A["Admixture<br/>(mixing of sources)"]
    D --> D1["PCA: separate clusters,<br/>K - 1 informative PCs for K groups"]
    C --> C1["PCA: continuous gradient,<br/>axes can mirror geography"]
    A --> A1["PCA: individuals between the sources,<br/>at positions set by their ancestry"]
```

Real samples mix the three, and the sampling design adds a fourth effect: PCA axes maximize variance over the individuals in the matrix, so heavily sampled groups pull the axes toward their own variation ([[Principal Component Analysis#Advanced (L3)]]). Continuous variation sampled at a few distant places looks like discrete clusters.

### From genotypes to a relationship matrix

Code the $n \times m$ genotype matrix $G$ as 0/1/2 copies of an allele ([[Genotype]]), estimate each SNP's frequency $\hat p_j$, and standardize:

$$X_{ij} = \frac{g_{ij} - 2\hat p_j}{\sqrt{2\hat p_j(1 - \hat p_j)}}, \qquad \Psi = \frac{1}{m}XX^\top.$$

> [!tip] In plain words
> For each SNP, subtract the average genotype and divide by its typical spread, which puts rare and common variants on one scale. $\Psi$ then averages the products of two individuals' values: positive when they tend to depart from the average on the same side.

The denominator is the binomial standard deviation of a genotype under Hardy-Weinberg proportions, so every SNP has expected variance 1 whatever its frequency. $\Psi$ is an $n \times n$ **genetic relationship matrix**: $\Psi_{ij} > 0$ when $i$ and $j$ share more alleles than two random members of the sample, $\Psi_{ij} < 0$ when they share fewer, and its diagonal is about $1 + F_i$ for an individual with inbreeding coefficient $F_i$ (Mathematical representation). The principal components of the genotypes are the leading eigenvectors of $\Psi$, the Gram-matrix route of PCA that suits $n \ll m$ ([[Principal Component Analysis#Advanced (L3)]]).

### Reading the PCA

![[population-structure-pca-admixture.svg]]

The figure is the simulation below: three populations isolated for 60 generations (40 sampled individuals each, 3,000 SNPs) and 20 individuals whose genomes come from A with probability $\alpha$ and from B otherwise.

- **Clusters.** Three populations give two eigenvalues far above the rest (6.08 and 5.86, then 1.42, 1.39, ...): $K$ group means span $K - 1$ directions once the overall mean is removed. The remaining eigenvalues are noise of similar size.
- **Admixture.** An admixed individual's expected genotype is $2[\alpha p_A + (1 - \alpha)p_B]$, linear in $\alpha$, and PC scores are linear in genotypes: admixed individuals fall on the segment between the A and B clusters, at a position that estimates $\alpha$ (Exercise 4). Three-way admixture fills the triangle.
- **Clines.** Isolation by distance makes differentiation grow with distance,[^hartl] so the leading PCs order samples along the gradient; in Europe they reproduce the map.[^novembre]

### Weak differentiation, clear structure

Each SNP differs only slightly between populations, but PCA adds up the small consistent differences over thousands of SNPs. Patterson, Price and Reich showed a **phase change**: for a given dataset size, structure below a threshold of divergence is essentially undetectable, and just above it becomes easy to detect; the threshold sits at the same place for PCA and for the model-based method STRUCTURE, and it tells how much data is needed to detect a given $F_{ST}$.[^patterson] The simulation below (100 individuals in two populations, 2,000 SNPs) shows it: PC1 separates the populations barely better than chance up to $F_{ST} \approx 0.001$, then 79 % correctly at 0.003 and 98 % at 0.006. In this run the onset lies near $1/\sqrt{nm} = 0.0022$, and more individuals or more SNPs move it down. Whether an eigenvalue is larger than noise is decided by a formal test based on Tracy-Widom theory.[^patterson]

## Advanced (L3)

### Why structure confounds association

Let a fraction $w$ of the sample belong to population 2, where the trait mean is higher by $\delta$ for non-genetic reasons, and let a SNP with no effect differ in frequency by $\Delta p$. Then $\operatorname{Cov}(g, y) = 2\Delta p\,\delta\,w(1 - w) \ne 0$ (Mathematical representation): every differentiated SNP is "associated", and the genome-wide distribution of test statistics is inflated. Adjusting each test for the leading PCs removes the part of genotype and trait explained by ancestry;[^price] in Exercise 5 the mean $\chi^2$ of null SNPs falls from 2.47 to 1.05 after removing PC1. Mixed models extend the correction to relatedness ([[Population Stratification]], [[Linear Mixed Model]]).

### What else PCs capture

- **Long LD blocks.** Hundreds of SNPs in one high-LD region behave as one marker counted hundreds of times, and a component can end up describing the haplotypes of that region instead of genome-wide ancestry. SNPs are therefore pruned by $r^2$ before PCA ([[Linkage Disequilibrium]]).
- **Relatives.** A parent-child or sibling pair shares far more than population-level ancestry ($\Psi_{ij}$ near 0.5 instead of near 0), enough to pull a component toward the pair; related individuals are removed before computing PCs, then projected ([[Identity by Descent]]).
- **Technical batches.** Genotyping batches with different error profiles create structure of their own: a component aligned with batch is an artifact, not ancestry.

### PCA and model-based ancestry

PCA describes structure without a model and without choosing a number of groups; it yields continuous coordinates. Model-based methods such as STRUCTURE assume $K$ source populations and estimate each individual's ancestry proportions ([[Ancestry Inference]]); both detect structure from the same amount of data.[^patterson] Group-level differentiation remains summarized by $F_{ST}$ ([[Fixation Index]]), whereas PCA and ancestry models work at the level of individuals ([[Clustering]] for the generic problem).

## Mathematical representation

- **Data.** $G \in \{0, 1, 2\}^{n \times m}$; $\hat p_j = \frac{1}{2n}\sum_i g_{ij}$; standardized $X$ and $\Psi = XX^\top/m$ as above; PCs: $\Psi u_k = \lambda_k u_k$, $\lambda_1 \ge \lambda_2 \ge \dots$
- **Diagonal.** For an individual with inbreeding coefficient $F$: $P(\text{het}) = 2pq(1 - F)$ and $P(AA) = p^2 + Fpq$ ([[Inbreeding]]), so $E[g] = 2p$, $E[g^2] = 4p^2 + 2pq(1 + F)$ and $\operatorname{Var}(g) = 2pq(1 + F)$. Hence $E[X_{ij}^2] \approx 1 + F_i$ and $E[\Psi_{ii}] \approx 1 + F_i$.
- **Admixture.** If individual $i$ draws each allele copy from A with probability $\alpha_i$: $E[g_{ij}] = 2[\alpha_ip_{Aj} + (1 - \alpha_i)p_{Bj}]$. The score of individual $i$ on a component with loadings $v$ is linear in $g_i$, so its expectation is $\alpha_is_A + (1 - \alpha_i)s_B$, with $s_A$, $s_B$ the expected scores of unadmixed members of A and B.
- **Discrete groups.** With $K$ groups, $E[X]$ has rows equal to group means; after centering, these $K$ means satisfy one linear constraint, so $E[X]$ has rank at most $K - 1$: at most $K - 1$ eigenvalues exceed the noise level.
- **Confounding.** With $Z \in \{0, 1\}$ the population, $P(Z = 1) = w$, $y = \delta Z + \varepsilon$ and $E[g \mid Z] = 2p_1 + 2\Delta p\,Z$: $\operatorname{Cov}(g, y) = \operatorname{Cov}(E[g \mid Z], E[y \mid Z]) = 2\Delta p\,\delta\operatorname{Var}(Z) = 2\Delta p\,\delta\,w(1 - w)$.

## Computational representation

PCA through the relationship matrix, checked on the worked example, then on simulated populations:

```python
import numpy as np


def drift(p0: np.ndarray, N: int, t: int, rng) -> np.ndarray:
    """Allele frequencies after t generations of Wright-Fisher drift in N diploids."""
    p = p0.copy()
    for _ in range(t):
        p = rng.binomial(2 * N, p) / (2 * N)
    return p


def genotype_pca(G: np.ndarray, k: int = 4) -> tuple[np.ndarray, np.ndarray]:
    """Top-k eigenvalues and eigenvectors of the genetic relationship matrix of a 0/1/2 matrix."""
    p_hat = G.mean(axis=0) / 2
    poly = (p_hat > 0) & (p_hat < 1)                                   # drop monomorphic SNPs
    X = (G[:, poly] - 2 * p_hat[poly]) / np.sqrt(2 * p_hat[poly] * (1 - p_hat[poly]))
    psi = X @ X.T / X.shape[1]                                          # n x n relationship matrix
    lam, U = np.linalg.eigh(psi)                                        # ascending order
    return lam[::-1][:k], U[:, ::-1][:, :k]


# Worked example: 4 invented individuals x 3 SNPs.
G_toy = np.array([[2, 2, 0], [2, 1, 0], [0, 0, 2], [0, 1, 2]])
p_toy = G_toy.mean(axis=0) / 2
X_toy = (G_toy - 2 * p_toy) / np.sqrt(2 * p_toy * (1 - p_toy))
print((X_toy @ X_toy.T / 3).round(3))
lam_toy, U_toy = genotype_pca(G_toy, k=1)
print(lam_toy.round(3), U_toy[:, 0].round(3))
```

```text
[[ 2.     1.333 -2.    -1.333]
 [ 1.333  1.333 -1.333 -1.333]
 [-2.    -1.333  2.     1.333]
 [-1.333 -1.333  1.333  1.333]]
[6.082] [-0.557 -0.435  0.557  0.435]
```

Three invented populations drift apart from common ancestral frequencies; 20 more individuals are admixed between A and B:

```python
rng = np.random.default_rng(2006)
m, N, t, n = 3_000, 500, 60, 40               # SNPs, diploids, generations, sampled per population
p_anc = rng.uniform(0.05, 0.95, size=m)       # invented ancestral frequencies
freqs = {name: drift(p_anc, N, t, rng) for name in "ABC"}     # three isolated populations
alpha = rng.uniform(0, 1, size=20)            # admixed individuals: fraction alpha from A, rest from B
p_admixed = alpha[:, None] * freqs["A"] + (1 - alpha[:, None]) * freqs["B"]
G = np.vstack([rng.binomial(2, freqs[name], size=(n, m)) for name in "ABC"]
              + [rng.binomial(2, p_admixed)])
labels = np.array(list("A" * n + "B" * n + "C" * n + "X" * 20))  # X = admixed

lam, U = genotype_pca(G, k=5)
print("top eigenvalues:", lam.round(2))
for name in "ABC":
    print(name, "centroid PC1, PC2:", U[labels == name, :2].mean(axis=0).round(3))
```

```text
top eigenvalues: [6.08 5.86 1.42 1.39 1.37]
A centroid PC1, PC2: [-0.094 -0.068]
B centroid PC1, PC2: [0.001 0.123]
C centroid PC1, PC2: [ 0.119 -0.059]
```

The phase change: two populations of 10,000 diploids separated for an increasing number of generations, 50 individuals sampled from each, 5 replicates per point. Accuracy is the fraction of individuals that the sign of PC1 assigns to their true population (0.5 is chance; the best of the two labelings is taken, so chance reads slightly above 0.5).

```python
rng_pc = np.random.default_rng(22)
n_half, m_pc, N_big = 50, 2_000, 10_000       # 50 + 50 individuals, 2,000 SNPs, 10,000 diploids
truth = np.repeat([0, 1], n_half)
print("F_ST     top eigenvalue  PC1 accuracy")
for t_pc in (0, 10, 20, 40, 60, 80, 120, 160):
    top, acc = [], []
    for _ in range(5):
        base = rng_pc.uniform(0.05, 0.95, size=m_pc)
        p_two = [drift(base, N_big, t_pc, rng_pc) for _ in range(2)]
        G_pc = np.vstack([rng_pc.binomial(2, p_two[k], size=(n_half, m_pc)) for k in (0, 1)])
        lam_pc, U_pc = genotype_pca(G_pc, k=1)
        split = (U_pc[:, 0] > 0).astype(int)
        top.append(lam_pc[0])
        acc.append(max(np.mean(split == truth), np.mean(split != truth)))
    print(f"{1 - (1 - 1 / (2 * N_big)) ** t_pc:.5f}  {np.mean(top):6.2f}          {np.mean(acc):.2f}")
print("1/sqrt(n m) =", round(1 / np.sqrt(2 * n_half * m_pc), 5))
```

```text
F_ST     top eigenvalue  PC1 accuracy
0.00000    1.49          0.53
0.00050    1.48          0.54
0.00100    1.47          0.57
0.00200    1.51          0.64
0.00300    1.50          0.79
0.00399    1.56          0.87
0.00598    1.72          0.98
0.00797    1.93          0.99
1/sqrt(n m) = 0.00224
```

The top eigenvalue stays at its no-structure value (about 1.5, the largest eigenvalue of pure noise for this matrix shape) until $F_{ST} \approx 0.004$, while PC1 starts sorting individuals a little earlier. Eigen-decomposition of the $n \times n$ matrix costs $O(n^2m + n^3)$; for very large samples, iterative methods that compute only the top few components avoid the full decomposition.

## Worked example

> [!example] A relationship matrix by hand
> Invented genotypes of four individuals at three SNPs: I1 = (2, 2, 0), I2 = (2, 1, 0), I3 = (0, 0, 2), I4 = (0, 1, 2).
> 1. **Frequencies.** Each SNP has 4 copies out of 8: $\hat p = 0.5$, so $2\hat p = 1$ and $\sqrt{2\hat p\hat q} = 0.707$.
> 2. **Standardize.** $X = (g - 1)/0.707$: a homozygote gives $\pm 1.414$, a heterozygote 0. I1 = (1.414, 1.414, −1.414), I2 = (1.414, 0, −1.414), I3 = (−1.414, −1.414, 1.414), I4 = (−1.414, 0, 1.414).
> 3. **Products over $m = 3$.** $\Psi_{11} = (2 + 2 + 2)/3 = 2$; $\Psi_{12} = (2 + 0 + 2)/3 = 1.333$; $\Psi_{13} = -2$; $\Psi_{14} = -1.333$; $\Psi_{34} = 1.333$. The matrix has positive blocks {I1, I2} and {I3, I4} and negative entries between them.
> 4. **PC1** (eigenvalue 6.08): $(-0.557, -0.435, 0.557, 0.435)$. The sign separates the two pairs; I2 and I4 sit closer to the center because their heterozygous SNP carries no information about the split. The diagonal (2, 1.333, ...) exceeds 1 because three SNPs and four people are far too few: $\Psi_{ii} \approx 1 + F_i$ only on average over many SNPs.

## Common misconceptions

> [!warning] "Clusters on a PCA plot are discrete populations"
> A continuous gradient sampled at a few places produces clusters, and the axes depend on who was sampled. In Europe, PCA recovers a map, not a set of boxes.[^novembre] Interpret clusters together with the sampling design.

> [!warning] "PC1 explains 1 % of the variance, so there is no structure"
> Ancestry components explain a small share of genotype variance even when they separate populations perfectly ([[Principal Component Analysis#Advanced (L3)]]). Compare each eigenvalue with its noise level, with a formal test.[^patterson]

> [!warning] "Structure only matters for evolutionary studies"
> It inflates association statistics genome-wide,[^price] creates Hardy-Weinberg deviations and LD between unlinked loci in pooled samples,[^hartl] and biases any analysis that assumes one randomly mating population.

> [!warning] "An individual between two clusters is a genotyping error"
> It is usually admixed: its expected genotype is a weighted average of the sources, which places it on the segment between them (Exercise 4).

## Exercises

> [!question] Exercise 1 (L2)
> At three SNPs, population A has frequencies (0.9, 0.2, 0.5) and population B (0.1, 0.6, 0.5). Give the expected genotypes of an individual with $\alpha = 0.25$ of A ancestry, and its expected place on a PCA plot. Which SNP is useless for ancestry?

> [!success]- Solution
> $E[g] = 2(0.25p_A + 0.75p_B) = 2 \times (0.3, 0.5, 0.5) = (0.6, 1.0, 1.0)$. Expected scores are linear in $\alpha$: one quarter of the way from the B cluster to the A cluster. SNP 3 has the same frequency in both populations, so its genotypes carry no information about ancestry.

> [!question] Exercise 2 (L2)
> A cohort samples five discrete populations. How many principal components should show eigenvalues above the noise? Where do individuals with ancestry from three of the populations fall?

> [!success]- Solution
> $K - 1 = 4$ components (Mathematical representation). Three-way admixed individuals lie inside the triangle whose corners are the three source clusters, at the weighted average of the corners given by their ancestry proportions.

> [!question] Exercise 3 (L2)
> A case-control study recruits cases 75 % from population 2 and 25 % from population 1, controls the reverse. A neutral SNP has frequency 0.2 in population 1 and 0.5 in population 2. What allele frequencies do you expect in cases and in controls?

> [!success]- Solution
> Cases: $0.25 \times 0.2 + 0.75 \times 0.5 = 0.425$; controls: $0.75 \times 0.2 + 0.25 \times 0.5 = 0.275$. A large difference with no causal effect: the SNP marks ancestry, and ancestry differs between cases and controls. Every SNP differentiated between the populations behaves the same way, which is population stratification.[^price]

> [!question] Exercise 4 (L3, Python)
> Estimate the ancestry fraction $\alpha$ of the 20 simulated admixed individuals from their position along the segment between the A and B centroids in the PC1-PC2 plane. Compare with the true values.

> [!success]- Solution
> ```python
> cA, cB = U[labels == "A", :2].mean(axis=0), U[labels == "B", :2].mean(axis=0)
> pos = U[labels == "X", :2]
> alpha_hat = (pos - cB) @ (cA - cB) / ((cA - cB) @ (cA - cB))     # projection on the B -> A segment
> print("correlation with true alpha:", round(np.corrcoef(alpha, alpha_hat)[0, 1], 3))
> print("mean absolute error:", round(np.mean(np.abs(alpha_hat - alpha)), 3))
> ```
> ```text
> correlation with true alpha: 0.992
> mean absolute error: 0.037
> ```
> The projection recovers ancestry within about 4 percentage points with 3,000 SNPs. It works because the expected score is linear in $\alpha$; model-based methods estimate the same proportions with an explicit likelihood ([[Ancestry Inference]]).

> [!question] Exercise 5 (L3, Python)
> Take the individuals of populations A and C, simulate a trait whose mean is 1 unit higher in C with no causal SNP, and compute the mean association statistic $nr^2$ over all SNPs, before and after removing PC1 from both trait and genotypes.

> [!success]- Solution
> ```python
> rng_gwas = np.random.default_rng(5)
> in_AC = np.isin(labels, ["A", "C"])
> G_ac, pop_c = G[in_AC], (labels[in_AC] == "C").astype(float)
> G_ac = G_ac[:, G_ac.std(axis=0) > 0]                            # polymorphic SNPs only
> trait = 1.0 * pop_c + rng_gwas.normal(size=len(pop_c))          # trait mean differs by population; no causal SNP
>
>
> def mean_chi2(y: np.ndarray, Gm: np.ndarray) -> float:
>     """Mean over SNPs of n r^2, the 1-df association statistic of each SNP with the trait."""
>     Gc = Gm - Gm.mean(axis=0)
>     yc = y - y.mean()
>     r = (Gc.T @ yc) / np.sqrt((Gc ** 2).sum(axis=0) * (yc ** 2).sum())
>     return float(np.mean(len(y) * r ** 2))
>
>
> _, U_ac = genotype_pca(G_ac, k=1)
> Z = np.column_stack([np.ones(len(trait)), U_ac[:, 0]])           # intercept + PC1
>
>
> def resid(A: np.ndarray) -> np.ndarray:
>     """Remove from A (vector or matrix) what an intercept and PC1 explain, by least squares."""
>     return A - Z @ np.linalg.lstsq(Z, A, rcond=None)[0]
>
>
> print("mean chi2, no correction:", round(mean_chi2(trait, G_ac), 2))
> print("mean chi2, PC1 removed:  ", round(mean_chi2(resid(trait), resid(G_ac.astype(float))), 2))
> ```
> ```text
> mean chi2, no correction: 2.47
> mean chi2, PC1 removed:   1.05
> ```
> Under the null a 1-df statistic has mean 1. Without correction the mean is 2.47: thousands of false associations, all carried by ancestry. Regressing PC1 out of trait and genotypes, the principle of the EIGENSTRAT correction,[^price] brings it back to 1.05. With more populations or continuous structure, more PCs are needed ([[Population Stratification]]).

> [!question] Exercise 6 (L3)
> Show that $E[\Psi_{ii}] \approx 1 + F_i$ for an individual with inbreeding coefficient $F_i$, and predict $\Psi_{ii}$ for the child of first cousins ($F = 1/16$). What would you expect for $\Psi_{ij}$ between two siblings from the same population?

> [!success]- Solution
> With $P(AA) = p^2 + Fpq$, $P(Aa) = 2pq(1 - F)$: $E[g^2] = 4(p^2 + Fpq) + 2pq(1 - F) = 4p^2 + 2pq(1 + F)$, so $\operatorname{Var}(g) = 2pq(1 + F)$ and the standardized square has mean $1 + F$. First cousins' child: about 1.0625. Siblings share half their alleles identical by descent on average, so their genotypes covary at half the variance: $\Psi_{ij} \approx 0.5$, against about 0 for unrelated members of one population, which is why close relatives can capture a component of their own.

## Mastery checklist

- [ ] 1 Recognized: I can define population structure and name its three patterns (subdivision, clines, admixture).
- [ ] 2 Understood: I can explain how a genotype PCA is computed from the relationship matrix, why $K$ groups give $K - 1$ components, where admixed individuals fall, and why structure confounds association.
- [ ] 3 Practiced: I can build $\Psi$ by hand, run a genotype PCA, estimate admixture fractions from PCs and show the stratification inflation and its correction by simulation.
- [ ] 4 Applied: I ran a PCA on real genotypes (a 1000 Genomes subset or a cohort projected on it) after LD pruning and removal of relatives, and interpreted each component.
- [ ] 5 Explained: I can explain the phase change in detecting structure, what PCs capture besides ancestry, and how PCA relates to $F_{ST}$ and to model-based ancestry inference.

## References

[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), population structure: subdivision, isolation by distance, the Wahlund effect and F-statistics.
[^novembre]: [[Novembre 2008 - Genes Mirror Geography Within Europe]], *Nature* 456:98-101.
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], *Nature Genetics* 38(8):904-909.
[^patterson]: [[Patterson 2006 - Population Structure and Eigenanalysis]], *PLoS Genetics* 2(12):e190.
[^auton]: [[Auton 2015 - A Global Reference for Human Genetic Variation]], *Nature* 526:68-74: 2,504 individuals from 26 populations.
