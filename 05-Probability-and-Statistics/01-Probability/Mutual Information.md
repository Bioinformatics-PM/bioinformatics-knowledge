---
aliases:
  - MI
  - I(X;Y)
  - Information mutuelle
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Shannon Entropy]]"
  - "[[Kullback-Leibler Divergence]]"
  - "[[Joint Distribution]]"
  - "[[Independence (Probability)]]"
  - "[[Conditional Probability]]"
related:
  - "[[Correlation]]"
  - "[[Covariance]]"
  - "[[Chi-Square Test]]"
  - "[[Likelihood Ratio Test]]"
  - "[[Coevolution]]"
  - "[[RNA Secondary Structure]]"
  - "[[Multiple Sequence Alignment]]"
  - "[[Contact Map]]"
  - "[[Direct Coupling Analysis]]"
  - "[[Gene Co-Expression Network]]"
  - "[[Gene Regulatory Network Inference]]"
  - "[[Monte Carlo Method]]"
projects: []
sources:
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
  - "[[Shannon 1948 - A Mathematical Theory of Communication]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Dunn 2008 - Mutual Information Without the Influence of Phylogeny or Entropy Dramatically Improves Residue Contact Prediction]]"
  - "[[Morcos 2011 - Direct-Coupling Analysis of Residue Coevolution Captures Native Contacts Across Many Protein Families]]"
  - "[[Margolin 2006 - ARACNE - An Algorithm for the Reconstruction of Gene Regulatory Networks in a Mammalian Cellular Context]]"
---

# Mutual Information

> [!abstract]
> Mutual information $I(X; Y)$ is the number of bits that knowing one variable saves you on average about the other: zero exactly when they are independent, and able to detect any kind of dependence, which is why it finds base pairs from compensatory changes in RNA alignments and candidate regulatory links in expression data.

## Definition

For two discrete random variables with joint pmf $p(x, y)$ and marginals $p(x)$, $p(y)$, the **mutual information** is[^mackay][^shannon]

$$I(X; Y) = \sum_{x, y} p(x, y)\log_2\frac{p(x, y)}{p(x)\,p(y)} = H(X) - H(X \mid Y) = H(X) + H(Y) - H(X, Y).$$

> [!tip] In plain words
> Compare how often each pair of values occurs with how often it would if the two variables were unrelated, take the log of the ratio, and average over the pairs. The result is how much, on average, knowing $Y$ reduces the uncertainty about $X$.

It is the [[Kullback-Leibler Divergence|relative entropy]] of the joint distribution from the product of its marginals, $I(X; Y) = D(p_{XY} \,\|\, p_X \otimes p_Y)$. It is symmetric, non-negative, and zero if and only if $X$ and $Y$ are independent.[^mackay]

## Why it matters

- **RNA covariation.** Base-paired positions in a structural RNA change together (a G-C becomes an A-U), so their alignment columns have high mutual information even though each column varies. This comparative signal is how conserved RNA secondary structures are found ([[RNA Secondary Structure]], [[Multiple Sequence Alignment]]).[^durbin]
- **Coevolving residues in proteins.** Residues in contact tend to coevolve; mutual information between columns of a protein family alignment, once corrected for phylogeny and column entropy, predicts contacts ([[Coevolution]], [[Contact Map]]).[^dunn] Global models go further ([[Direct Coupling Analysis]]).[^morcos]
- **Network inference.** Mutual information between expression profiles of genes, pruned of indirect links, proposes regulatory interactions ([[Gene Co-Expression Network]], [[Gene Regulatory Network Inference]]).[^margolin]
- **Beyond correlation.** It detects non-linear and non-monotonic dependence and works for categorical variables such as nucleotides, genotypes or cell types, where [[Correlation]] is undefined or blind.

## Core (L2)

### Three readings of one number

1. **Reduction of uncertainty**: $I(X; Y) = H(X) - H(X \mid Y)$, what $Y$ tells you about $X$, averaged over $Y$.
2. **Shared information**: in the information diagram, $H(X)$ and $H(Y)$ overlap in $I(X; Y)$, and their union is $H(X, Y)$.
3. **Distance from independence**: $D(p_{XY} \,\|\, p_X \otimes p_Y)$, the divergence of the joint distribution from the independent one with the same marginals.

![[mutual-information-diagram.svg]]

Consequences: $0 \le I(X; Y) \le \min\big(H(X), H(Y)\big)$; $I(X; X) = H(X)$; relabeling the values of $X$ or $Y$ does not change $I$. Two DNA or RNA columns can share at most 2 bits.

### Mutual information against correlation

The Pearson correlation measures **linear** association between numbers ([[Correlation]], [[Covariance]]). Mutual information measures **any** dependence between values of any type. For a target gene whose expression is high when its regulator is either very low or very high ($y = x^2$ plus noise, invented), the correlation is about 0 while the mutual information is 0.8 bit (code below). For a bivariate normal pair the two agree: $I = -\frac12\log_2(1 - \rho^2)$, so $\rho = 0.5$ gives 0.21 bit and $\rho = 0.9$ gives 1.20 bits.

### Bio: base pairs from compensatory changes

In an alignment of a structural RNA, take two columns $i$ and $j$ with base frequencies $f_i$, $f_j$ and pair frequencies $f_{ij}$. Their mutual information $M_{ij} = \sum f_{ij}(a, b)\log_2\frac{f_{ij}(a, b)}{f_i(a)f_j(b)}$ is maximal, 2 bits, when each column is uniformly random but the two always form a Watson-Crick pair. A perfectly conserved pair gives 0: without variation there is no covariation, whatever the structure.[^durbin] The code below recovers the stem of an invented hairpin from ten sequences.

### Estimating it from data, and its bias

The plug-in estimate replaces probabilities by frequencies. It is **biased upward**: two independent columns almost never have exactly the product frequencies in a finite sample. For independent uniform RNA columns, the average plug-in estimate is 0.70 bit with 10 sequences, 0.15 with 50, 0.03 with 200 (Exercise 2). An observed value means nothing without a null: compare it with the mutual information of shuffled data (a permutation test, [[Monte Carlo Method]]). For continuous data the variables must be discretized or smoothed, and the estimate depends on that choice: binning a bivariate normal with $\rho = 0.9$ (true value 1.20 bits) gives 0.77, 1.00 and 1.11 bits with 4, 8 and 16 bins per axis.

## Advanced (L3)

### Conditional mutual information and the data processing inequality

The conditional mutual information $I(X; Y \mid Z) = H(X \mid Z) - H(X \mid Y, Z)$ is the dependence left between $X$ and $Y$ once $Z$ is known. If $X \to Y \to Z$ is a Markov chain (Z depends on X only through Y), the **data processing inequality** holds: $I(X; Z) \le \min\big(I(X; Y), I(Y; Z)\big)$. Processing cannot create information about $X$.

In a regulatory cascade X → Y → Z, the pair (X, Z) has positive mutual information although X does not act on Z directly. **ARACNE** computes all pairwise mutual informations from expression profiles, keeps edges above a threshold, and in every triangle removes the edge with the smallest value as a probable indirect interaction, justified by the data processing inequality; on synthetic networks it outperformed relevance networks and Bayesian networks.[^margolin] The worked example computes the inequality on a toy cascade.

### Mutual information as a test statistic

With $N$ paired observations, the likelihood ratio statistic for independence in a contingency table is $G = 2\sum O\ln\frac{O}{E}$ with $E$ the counts expected under independence. Since $O/N$ is $\hat p(x, y)$ and $E/N = \hat p(x)\hat p(y)$,

$$G = 2N \ln 2 \cdot \hat I(X; Y) \quad (\hat I \text{ in bits}),$$

so testing independence and estimating mutual information are the same computation ([[Likelihood Ratio Test]], [[Chi-Square Test]]). Exercise 4 checks this with SciPy.

> [!tip] In plain words
> The test statistic $G$ is the mutual information multiplied by the amount of data. The same weak link, 0.01 bit, gives $G$ of about 1.4 with 100 pairs and about 139 with 10,000 pairs.

### Corrections for alignments: phylogeny and entropy

In protein alignments, related sequences share residues by descent, and high-entropy columns give high mutual information with many partners. Dunn and colleagues estimate this background from the alignment itself, the **average product correction**:[^dunn]

$$\mathrm{MIp}(a, b) = \mathrm{MI}(a, b) - \frac{\overline{\mathrm{MI}}(a)\;\overline{\mathrm{MI}}(b)}{\overline{\mathrm{MI}}},$$

where $\overline{\mathrm{MI}}(a)$ is the mean mutual information of column $a$ with all other columns and $\overline{\mathrm{MI}}$ the mean over all pairs. MIp identified substantially more coevolving positions than earlier methods.[^dunn]

> [!tip] In plain words
> Take the link measured between two columns, and subtract what their usual level of linkage with all columns predicts. If the two columns average 0.2 and 0.3, and the whole alignment 0.2, the amount subtracted is 0.3. Only pairs linked beyond their habits stay high.

## Frontier (M1)

### From pairwise scores to global models

Mutual information is a pairwise quantity: if residues A-B and B-C are in contact, A and C covary too, and their mutual information can be as high as that of a true contact. Direct coupling analysis fits a single statistical model to all single-site and pair frequencies of the alignment (21 states: 20 amino acids and the gap) and separates direct couplings from indirect correlations; its top couplings reproduce the contact map for the majority of the protein domains tested.[^morcos] This step, from correlations to direct couplings, is developed in [[Direct Coupling Analysis]] and [[Contact Map]]. The same direct-versus-indirect problem is what ARACNE addresses for networks, with a cheaper, local rule ([[Gene Regulatory Network Inference]]).

## Mathematical representation

- **Definition**: $I(X; Y) = \sum_{x,y} p(x,y)\log_2\frac{p(x,y)}{p(x)p(y)} = D(p_{XY} \,\|\, p_X \otimes p_Y)$.
- **Identities**: $I(X; Y) = H(X) - H(X \mid Y) = H(Y) - H(Y \mid X) = H(X) + H(Y) - H(X, Y)$ (from the chain rule of [[Shannon Entropy]]).
- **Bounds**: $0 \le I(X; Y) \le \min(H(X), H(Y))$; $I = 0 \iff p(x, y) = p(x)p(y)$ for all $x, y$ (Gibbs' inequality); $I(X; Y) = H(X)$ iff $X$ is a function of $Y$.
- **Conditional**: $I(X; Y \mid Z) = \sum_z p(z)\, I(X; Y \mid Z = z) \ge 0$; chain rule $I(X; Y, Z) = I(X; Z) + I(X; Y \mid Z)$.
- **Data processing**: if $X \to Y \to Z$, then $I(X; Y \mid Z) \ge 0$ and $I(X; Z \mid Y) = 0$ in the chain rule give $I(X; Z) \le I(X; Y)$.
- **Gaussian pair**: for a bivariate normal with correlation $\rho$, $I = -\tfrac12\log_2(1 - \rho^2)$.
- **Test statistic**: $G = 2N\ln 2\,\hat I$ (bits).
- **Alignment columns** $i, j$ with frequencies $f$: $M_{ij} = \sum_{a,b} f_{ij}(a,b)\log_2\frac{f_{ij}(a,b)}{f_i(a)f_j(b)}$, at most 2 bits for nucleotides.

## Computational representation

Mutual information from paired observations is three entropies; the alignment version runs it over all pairs of columns.

```python
import math
from collections import Counter

def entropy(counts) -> float:
    n = sum(counts.values())
    return 0.0 - sum(c / n * math.log2(c / n) for c in counts.values() if c > 0)

def mutual_information(xs, ys) -> float:
    """Plug-in I(X;Y) in bits from paired observations: H(X) + H(Y) - H(X,Y)."""
    return entropy(Counter(xs)) + entropy(Counter(ys)) - entropy(Counter(zip(xs, ys)))

# invented hairpin alignment: stem 1-4 pairs with 13-10, loop 5-9 (1-based columns)
P1 = ["GC", "CG", "AU", "UA", "GC", "CG", "AU", "UA", "GC", "CG"]       # varies, always paired
P2 = ["GC"] * 10                                                         # conserved pair
P3 = ["CG", "CG", "GC", "GC", "AU", "UA", "CG", "GC", "AU", "UA"]
P4 = ["CG", "GU", "GC", "GC", "CG", "AU", "UA", "AU", "AU", "UA"]       # one G-U wobble
LOOP = ["UUCGA", "UACGA", "UUCGA", "GAAAA", "UUCGA", "GCAAA", "UUCGC", "GAAAA", "UUAGA", "GCAAA"]
ALN = [a[0] + b[0] + c[0] + d[0] + loop + d[1] + c[1] + b[1] + a[1]
       for a, b, c, d, loop in zip(P1, P2, P3, P4, LOOP)]
for s in ALN[:3]:
    print(s)
cols = list(zip(*ALN))
scores = sorted(((mutual_information(cols[i], cols[j]), i + 1, j + 1)
                 for i in range(len(cols)) for j in range(i + 1, len(cols))), reverse=True)
for mi, i, j in scores[:5]:
    print(f"columns {i:2d}-{j:2d}  MI = {mi:.3f} bits")
print("conserved pair 2-12:", round(mutual_information(cols[1], cols[11]), 3))
```

Output:

```text
GGCCUUCGAGGCC
CGCGUACGAUGCG
AGGGUUCGACCCU
columns  3-11  MI = 1.971 bits
columns  1-13  MI = 1.971 bits
columns  4-10  MI = 1.646 bits
columns 11-13  MI = 1.220 bits
columns  3-13  MI = 1.220 bits
conserved pair 2-12: 0.0
```

The three variable base pairs come first (1.97 bits is the entropy of a column using four pairs in proportions 3:3:2:2; the G-U wobble lowers the 4-10 pair). Pairs 11-13 and 3-13 belong to different stem pairs: with only 10 sequences, chance correlations between columns reach 1.2 bits. The conserved pair 2-12 is invisible.

For continuous data, discretize and compare with a permutation null:

```python
import numpy as np
rng = np.random.default_rng(42)
n = 500
x = rng.uniform(-1, 1, n)
y = x ** 2 + rng.normal(0, 0.05, n)            # invented: expression of a target peaking at both extremes
z = rng.uniform(-1, 1, n)                      # an unrelated gene

def bins(v, k=4):
    """Discretize into k equal-frequency bins (labels 0..k-1)."""
    edges = np.quantile(v, np.linspace(0, 1, k + 1)[1:-1])
    return np.searchsorted(edges, v).tolist()

print("Pearson r(x, y) =", round(float(np.corrcoef(x, y)[0, 1]), 3))
print("MI(x, y) =", round(mutual_information(bins(x), bins(y)), 3), "bits")
print("MI(x, z) =", round(mutual_information(bins(x), bins(z)), 3), "bits")
null = [mutual_information(bins(x), bins(rng.permutation(z))) for _ in range(1000)]
print("permutation null: 95th percentile", round(float(np.quantile(null, 0.95)), 3))
```

Output:

```text
Pearson r(x, y) = -0.058
MI(x, y) = 0.808 bits
MI(x, z) = 0.011 bits
permutation null: 95th percentile 0.025
```

The unrelated gene has a small positive estimate (0.011 bit), below the 95th percentile of the null; the quadratic target is far above it, although its correlation is near zero.

## Worked example

> [!example] A regulatory cascade, by hand (invented)
> A regulator X is on or off with probability 1/2. Its target Y copies X except with probability 0.1; a second target Z copies Y except with probability 0.1.
>
> 1. **Joint table of X and Y**: $p(0,0) = p(1,1) = 0.45$, $p(0,1) = p(1,0) = 0.05$; marginals 1/2 each.
> 2. **Mutual information**: $I(X; Y) = 2(0.45)\log_2\frac{0.45}{0.25} + 2(0.05)\log_2\frac{0.05}{0.25} = 0.9 \times 0.848 - 0.1 \times 2.322 = 0.531$ bit. Equivalently $H(Y) - H(Y \mid X) = 1 - H_b(0.1) = 1 - 0.469 = 0.531$ bit, the numbers of the information diagram.
> 3. **X and Z**: Z differs from X when exactly one of the two copies fails: $2 \times 0.1 \times 0.9 = 0.18$. So $I(X; Z) = 1 - H_b(0.18) = 0.320$ bit.
> 4. **Data processing**: $I(X; Z) = 0.320 < I(X; Y) = I(Y; Z) = 0.531$. Correlation-style screening would report all three edges; ARACNE's rule removes the weakest edge of the triangle, X-Z, and recovers the true cascade.[^margolin]
> 5. **Limit**: if Z were also directly regulated by X, the X-Z edge would be removed all the same: the rule trades some true edges for far fewer indirect ones.

## Common misconceptions

> [!warning] "Zero correlation means no dependence"
> Correlation only sees linear trends. The quadratic target above has $r \approx -0.06$ and 0.8 bit of mutual information. Conversely, mutual information does not say whether the relation is increasing or decreasing.

> [!warning] "High mutual information between two columns means the residues touch"
> Shared phylogeny, high column entropy and chains of contacts (A-B, B-C make A-C covary) all produce high mutual information. Corrections (APC) and global models (DCA) exist because raw mutual information mixes direct and indirect signals.[^dunn][^morcos]

> [!warning] "Independent variables give zero estimated mutual information"
> The plug-in estimate is positive for almost every finite sample: 0.70 bit on average for independent RNA columns with 10 sequences. Judge an estimate against a permutation null, not against 0.

> [!warning] "A conserved base pair shows strong covariation"
> A column that never varies has zero entropy and zero mutual information with anything. Covariation detects pairs only where evolution has changed them in compensatory ways.[^durbin]

## Exercises

> [!question] Exercise 1 (L2)
> In 100 haplotypes, two biallelic loci show AB 40, Ab 10, aB 10, ab 40 (invented counts). Compute the mutual information between the two loci.

> [!success]- Solution
> $p(AB) = p(ab) = 0.4$, $p(Ab) = p(aB) = 0.1$, all marginals 1/2. $I = 2(0.4)\log_2\frac{0.4}{0.25} + 2(0.1)\log_2\frac{0.1}{0.25} = 0.8 \times 0.678 - 0.2 \times 1.322 = 0.278$ bit. The loci are in linkage disequilibrium: knowing one allele saves 0.28 of the 1 bit needed to guess the other.

> [!question] Exercise 2 (L2, Python)
> Simulate the plug-in mutual information between two independent, uniformly random RNA columns for 10, 50, 200 and 1,000 sequences (500 replicates each). What does the result imply for covariation analysis of small alignments?

> [!success]- Solution
> ```python
> import random
> random.seed(2)
> for n_seq in (10, 50, 200, 1000):
>     vals = []
>     for _ in range(500):
>         a = [random.choice("ACGU") for _ in range(n_seq)]
>         b = [random.choice("ACGU") for _ in range(n_seq)]
>         vals.append(mutual_information(a, b))
>     print(n_seq, round(sum(vals) / len(vals), 3))
> # 10 0.704
> # 50 0.151
> # 200 0.033
> # 1000 0.006
> ```
>
> With 10 sequences, unrelated columns average 0.7 bit, a third of the 2-bit maximum: spurious pairs like 11-13 in the toy alignment are expected. The bias decreases roughly like $1/n$, so covariation analysis needs many diverse sequences, and every score needs a null (shuffled columns).

> [!question] Exercise 3 (L3)
> In the cascade of the worked example, replace both copy-error probabilities by $\varepsilon$. Express $I(X; Y)$ and $I(X; Z)$ with the binary entropy $H_b$, and show that the data processing inequality holds for every $\varepsilon \in [0, 1/2]$.

> [!success]- Solution
> $I(X; Y) = 1 - H_b(\varepsilon)$ and, since Z differs from X with probability $\varepsilon' = 2\varepsilon(1 - \varepsilon)$, $I(X; Z) = 1 - H_b(\varepsilon')$. For $\varepsilon \in [0, 1/2]$, $\varepsilon' - \varepsilon = \varepsilon(1 - 2\varepsilon) \ge 0$ and $\varepsilon' \le 1/2$; $H_b$ increases on $[0, 1/2]$, so $H_b(\varepsilon') \ge H_b(\varepsilon)$ and $I(X; Z) \le I(X; Y)$. Equality only at $\varepsilon = 0$ (perfect copies) or $\varepsilon = 1/2$ (no information at all).

> [!question] Exercise 4 (L3, Python)
> For the haplotype table of Exercise 1, compute $G = 2N\ln 2\,\hat I$ and compare it with SciPy's likelihood ratio (G) test of independence.

> [!success]- Solution
> ```python
> from scipy.stats import chi2_contingency
> hap = ["AB"] * 40 + ["Ab"] * 10 + ["aB"] * 10 + ["ab"] * 40
> i_bits = mutual_information([h[0] for h in hap], [h[1] for h in hap])
> print(round(i_bits, 4), round(2 * len(hap) * math.log(2) * i_bits, 2))   # 0.2781 38.55
> g, p, dof, _ = chi2_contingency([[40, 10], [10, 40]], correction=False, lambda_="log-likelihood")
> print(round(g, 2), dof, f"{p:.1e}")                                        # 38.55 1 5.3e-10
> ```
>
> Identical statistics: the G-test of independence is a rescaled mutual information. The p-value comes from the test's reference distribution with 1 degree of freedom: 0.28 bit over 100 haplotypes is overwhelming evidence of dependence.

> [!question] Exercise 5 (M1, Python)
> Apply the average product correction to the toy hairpin alignment (columns with zero entropy included) and list the five best pairs. Does the correction help here, and what limits it?

> [!success]- Solution
> ```python
> L = len(cols)
> MI = [[mutual_information(cols[i], cols[j]) if i != j else 0.0 for j in range(L)] for i in range(L)]
> row_mean = [sum(MI[i][j] for j in range(L) if j != i) / (L - 1) for i in range(L)]
> overall = sum(MI[i][j] for i in range(L) for j in range(L) if i != j) / (L * (L - 1))
> mip = sorted(((MI[i][j] - row_mean[i] * row_mean[j] / overall, i + 1, j + 1)
>               for i in range(L) for j in range(i + 1, L)), reverse=True)
> for v, i, j in mip[:5]:
>     print(f"columns {i:2d}-{j:2d}  MIp = {v:.3f}")
> ```
>
> ```text
> columns  4-10  MIp = 1.016
> columns  3-11  MIp = 0.786
> columns  1-13  MIp = 0.659
> columns  5- 8  MIp = 0.529
> columns  7- 8  MIp = 0.255
> ```
>
> The three true pairs stay on top and the cross-stem pairs 11-13 and 3-13 leave the top five, because their columns covary with many partners and APC subtracts that background. But a loop pair (5-8) rises to fourth place: with 10 sequences, the noise is in the sample itself, and no correction replaces more, and more diverse, sequences.

## Mastery checklist

- [ ] 1 Recognized: I can write $I(X; Y)$ in its three forms and say that it is zero exactly for independent variables.
- [ ] 2 Understood: I can read an information diagram, explain why a conserved pair has zero mutual information, and why mutual information detects dependence that correlation misses.
- [ ] 3 Practiced: I can compute mutual information between alignment columns and between discretized expression profiles in Python, with a permutation null.
- [ ] 4 Applied: I can run a covariation analysis on a real RNA family alignment (for example from Rfam) and recover its stems, or build a pruned mutual-information network from expression data.
- [ ] 5 Explained: I can teach the data processing inequality and ARACNE, the G-test identity, the phylogeny and entropy biases (APC), and why direct coupling analysis improves on pairwise scores.

## References

[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], part on probability and entropy (mutual information, conditional entropy, relation to relative entropy).
[^shannon]: [[Shannon 1948 - A Mathematical Theory of Communication]], joint and conditional entropy and their relations.
[^durbin]: [[Biological Sequence Analysis (Durbin)]], ch. 10 "RNA structure analysis" (covariation: mutual information between alignment columns, maximal 2 bits for random but perfectly base-paired columns, zero for conserved columns).
[^dunn]: [[Dunn 2008 - Mutual Information Without the Influence of Phylogeny or Entropy Dramatically Improves Residue Contact Prediction]], *Bioinformatics* 24(3):333-340 (average product correction, MIp).
[^morcos]: [[Morcos 2011 - Direct-Coupling Analysis of Residue Coevolution Captures Native Contacts Across Many Protein Families]], *PNAS* 108(49):E1293-E1301 (direct couplings versus indirect correlations; contacts recovered for most domains).
[^margolin]: [[Margolin 2006 - ARACNE - An Algorithm for the Reconstruction of Gene Regulatory Networks in a Mammalian Cellular Context]], *BMC Bioinformatics* 7(Suppl 1):S7 (pairwise mutual information, pruning with the data processing inequality, validation on synthetic and B-cell data).
