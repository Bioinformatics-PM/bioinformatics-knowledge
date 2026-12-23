---
aliases:
  - LD
  - Gametic Phase Disequilibrium
  - Allelic Association
  - D prime
  - r squared (LD)
  - Déséquilibre de liaison
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Haplotype]]"
  - "[[Allele Frequency]]"
  - "[[Genetic Recombination]]"
  - "[[Genetic Linkage]]"
  - "[[Correlation]]"
  - "[[Genetic Drift]]"
related:
  - "[[Nucleotide Diversity]]"
  - "[[Population Structure]]"
  - "[[Gene Flow]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Effective Population Size]]"
  - "[[Haplotype Phasing]]"
  - "[[Genotype Imputation]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Fine-Mapping]]"
  - "[[Selective Sweep]]"
  - "[[Identity by Descent]]"
  - "[[Chi-Square Test]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Slatkin 2008 - Linkage Disequilibrium - Understanding the Evolutionary Past and Mapping the Medical Future]]"
  - "[[Sved 1971 - Linkage Disequilibrium and Homozygosity of Chromosome Segments in Finite Populations]]"
  - "[[Auton 2015 - A Global Reference for Human Genetic Variation]]"
---

# Linkage Disequilibrium

> [!abstract]
> Linkage disequilibrium (LD) is the non-random association of alleles at different loci: some combinations occur on the same haplotype more often than their allele frequencies predict. Drift, mutation, selection and admixture create it; recombination erodes it, so it survives mostly between nearby variants.

## Definition

Two loci are in **linkage disequilibrium** when the frequency of a [[Haplotype]] carrying alleles $A$ and $B$ differs from the product of the allele frequencies: $D = p_{AB} - p_A p_B \neq 0$. They are in linkage equilibrium when $D = 0$, that is when knowing the allele at one locus tells nothing about the allele at the other on the same chromosome.[^hartl][^slatkin] Two normalized measures are used alongside $D$: $D'$, which divides $D$ by its largest possible value given the allele frequencies, and $r^2$, the squared correlation between the alleles of the two loci.[^hartl] The name is misleading: LD is a statistical association in a population, and unlinked loci can be in LD while tightly linked ones can be in equilibrium.

## Why it matters

- **Association mapping.** A genotyped SNP stands in for the untyped variants it is associated with, so a [[Genome-Wide Association Study]] detects causal variants it never measured; LD between markers and traits is what allows fine-scale gene mapping.[^slatkin] The same LD makes the signal blurry: all variants correlated with the causal one are associated too, which is the problem of [[Fine-Mapping]].
- **Imputation and phasing.** Reference panels of phased haplotypes, such as the 88 million variants of the 1000 Genomes Project phased onto haplotypes,[^auton] let [[Genotype Imputation]] predict untyped variants from the LD around typed ones; [[Haplotype Phasing]] exploits the same shared haplotypes.
- **A record of history.** LD is a sensitive signal of the forces that shape a genome: it carries information on past events and is used to infer the intensity of selection and the age of alleles.[^slatkin] Inverting the drift-recombination balance estimates the effective population size ([[Effective Population Size]]).[^sved]
- **A nuisance to remove.** Correlated SNPs carry redundant information: before a genotype PCA, SNPs are thinned so that no pair exceeds an $r^2$ threshold, so that one long haplotype block does not weigh as hundreds of independent markers ([[Population Structure]]).

## Core (L2)

### Two loci, four haplotypes

With alleles $A/a$ at the first locus and $B/b$ at the second, every chromosome carries one of four haplotypes:

| | $B$ | $b$ | total |
|---|---|---|---|
| $A$ | $p_{AB}$ | $p_{Ab}$ | $p_A$ |
| $a$ | $p_{aB}$ | $p_{ab}$ | $p_a$ |
| total | $p_B$ | $p_b$ | 1 |

Under linkage equilibrium each cell is the product of its margins. $D$ measures the departure, and the same number appears in all four cells with alternating signs: $p_{AB} = p_Ap_B + D$, $p_{Ab} = p_Ap_b - D$, $p_{aB} = p_ap_B - D$, $p_{ab} = p_ap_b + D$. Equivalently $D = p_{AB}p_{ab} - p_{Ab}p_{aB}$, the determinant of the table (Mathematical representation). Haplotype frequencies are needed: genotypes alone do not tell which alleles sit on the same chromosome ([[Haplotype]]).

### Three measures, three questions

| Invented sample of 100 haplotypes | $AB$ | $Ab$ | $aB$ | $ab$ | $D$ | $D'$ | $r^2$ |
|---|---:|---:|---:|---:|---:|---:|---:|
| worked example | 50 | 10 | 5 | 35 | 0.17 | 0.773 | 0.487 |
| young mutation $B$ on an $A$ background | 10 | 50 | 0 | 40 | 0.04 | 1 | 0.074 |
| perfect tag | 60 | 0 | 0 | 40 | 0.24 | 1 | 1 |
| independent | 30 | 30 | 20 | 20 | 0 | 0 | 0 |

- **$D$** is in frequency units and its possible range depends on the allele frequencies, so raw $D$ values are hard to compare between pairs of loci.[^hartl]
- **$D' = D/D_{\max}$** asks whether the association is as strong as these allele frequencies allow. $|D'| = 1$ means one of the four haplotypes is missing: no recombinant or recurrent combination has been seen. A new mutation starts this way, on the single haplotype where it arose (second row).
- **$r^2$** asks how well one locus predicts the other. It is the squared [[Correlation]] between the two alleles coded 0/1 on haplotypes, and it reaches 1 only when two haplotypes remain and the two loci have the same allele frequencies (third row). The young mutation has $D' = 1$ but $r^2 = 0.074$: knowing $B$ tells you $A$, but knowing $A$ says little about $B$.

For association studies $r^2$ is the relevant measure: the $\chi^2$ statistic of the $2 \times 2$ haplotype table equals $n r^2$ ([[Chi-Square Test]]; proof below). A marker with $r^2 = 0.5$ to a causal variant therefore carries about half of its association signal: to first approximation, the sample must double to recover the same evidence.

### Where LD comes from

```mermaid
flowchart LR
    M["Mutation<br/>new allele on one haplotype"] --> LD(("LD"))
    G["Drift<br/>random haplotype frequencies"] --> LD
    S["Selection<br/>hitchhiking, epistasis"] --> LD
    X["Admixture and structure<br/>mixing different frequencies"] --> LD
    LD --> R["Recombination<br/>D multiplied by 1 - c per generation"]
    R --> E["Linkage equilibrium<br/>D = 0"]
```

Every new mutation is born in complete LD with the haplotype carrying it. Drift makes haplotype frequencies wander, selection on one allele drags its haplotype along, and mixing populations with different allele frequencies creates associations even between loci on different chromosomes ([[Gene Flow#Advanced (L3)]]).[^slatkin][^hartl]

### Decay with recombination

In a large randomly mating population, recombination multiplies $D$ by $1 - c$ every generation, with $c$ the recombination fraction between the loci: $D_t = (1 - c)^t D_0$ ([[Genetic Recombination#Mathematical representation]]).[^hartl] Unlinked loci ($c = 1/2$) halve their LD each generation, so LD between unlinked loci is short-lived; loci 1 cM apart keep half of it for about 69 generations. Because $c$ grows with physical distance along a chromosome ([[Genetic Linkage]]), LD between variants decays with the distance between them, and blocks of strong LD reflect regions where few crossovers have occurred in the population's history.

## Advanced (L3)

### Drift against recombination

Recombination alone would bring every pair to equilibrium, yet LD persists in real genomes because drift keeps recreating it. In a finite population the two forces balance near

$$E[r^2] \approx \frac{1}{1 + 4Nc},$$

> [!tip] In plain words
> The average squared correlation between two sites falls when recombination between them ($c$) is more frequent or when the population ($N$) is larger. With $4Nc = 1$ it is about $1/2$; with $4Nc = 9$, about $1/10$.

Sved's approximation, with $N$ read as the effective size.[^sved] The compound parameter $\rho = 4Nc$ plays for LD the role that $\theta = 4N_e\mu$ plays for diversity ([[Nucleotide Diversity]]). The Wright-Fisher simulation below (500 diploids, 101 loci, 1,000 generations, 200 sampled haplotypes) reproduces it:

![[ld-decay-drift-recombination.svg]]

Two consequences: small populations have long-range LD (fewer haplotypes, more drift), and the observed $r^2$ at a known $c$ estimates $N_e$ by inverting the formula (Exercise 3).[^sved]

### Sampling noise

- **$r^2$ has a floor.** For independent loci, $n\hat r^2$ is a $\chi^2_1$ statistic, whose mean is 1: a sample of $n$ haplotypes gives $E[\hat r^2] \approx 1/n$ with no LD at all. With 10 individuals (20 haplotypes), $\hat r^2 = 0.05$ between unlinked loci is noise. The simulated points sit slightly above Sved's curve by about this amount.
- **$D'$ is inflated for rare alleles.** If an allele has 2 or 3 copies in the sample, it is likely, by chance, that all sit on the same background at the other locus, giving $|D'| = 1$ without any real association (Exercise 5).

### From genotypes to LD

Haplotypes need phase. Under Hardy-Weinberg proportions, the correlation of genotype dosages (0/1/2) at two loci equals the haplotype correlation $r$ (proof below), so $r^2$ is often computed directly from unphased genotype matrices; $D'$ and haplotype frequencies need phasing or an EM estimate ([[Haplotype Phasing]]). An $r^2$ matrix over a region, drawn as a triangular heatmap, shows its blocks.

### LD is a property of a population

The same two SNPs have different LD in populations with different histories: different effective sizes, bottlenecks or admixture. A tag SNP chosen in one population may tag poorly in another, which limits the transfer of association results and imputation panels between ancestries ([[Population Structure]], [[Polygenic Risk Score]]).

## Mathematical representation

- **Definitions.** $D = p_{AB} - p_Ap_B$;[^hartl] since $p_{AB}p_{ab} - p_{Ab}p_{aB} = (p_Ap_B + D)(p_ap_b + D) - (p_Ap_b - D)(p_ap_B - D) = D(p_Ap_B + p_ap_b + p_Ap_b + p_ap_B) = D$, $D$ is the determinant of the haplotype table.
- **Bounds.** All four cells must stay in $[0, 1]$: $D \le D_{\max} = \min(p_Ap_b, p_ap_B)$ if $D > 0$ and $D \ge -\min(p_Ap_B, p_ap_b)$ if $D < 0$. $D' = D/D_{\max}$ with the matching bound, so $|D'| \le 1$.
- **Correlation.** Code the alleles on a haplotype as $X = \mathbf 1[A]$, $Y = \mathbf 1[B]$. Then $\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y] = p_{AB} - p_Ap_B = D$ and $\operatorname{Var}(X) = p_Ap_a$ ([[Covariance]]), so
$$r = \frac{D}{\sqrt{p_Ap_ap_Bp_b}}, \qquad r^2 = \frac{D^2}{p_Ap_ap_Bp_b}.$$
  > [!tip] In plain words
  > $D$ depends on how common the alleles are. Dividing by their two spreads turns it into a correlation, between $-1$ and 1. $r^2 = 1$ means that one allele tells exactly which other one sits next to it; 0 means that it tells nothing.
- **$\chi^2 = nr^2$.** For a $2 \times 2$ table of $n$ haplotypes with cell frequencies $\hat p_{ij}$ and margins $\hat p_i$, $\hat q_j$, Pearson's statistic is $n\sum_{ij}(\hat p_{ij} - \hat p_i\hat q_j)^2/(\hat p_i\hat q_j)$. Each deviation is $\pm\hat D$, and $\sum_{ij} 1/(\hat p_i\hat q_j) = 1/(\hat p_A\hat p_a\hat p_B\hat p_b)$, so $\chi^2 = n\hat D^2/(\hat p_A\hat p_a\hat p_B\hat p_b) = n\hat r^2$. Under independence $\chi^2 \sim \chi^2_1$, mean 1, hence $E[\hat r^2] \approx 1/n$.
- **Genotype dosages.** With dosages $g_A = X_1 + X_2$ and $g_B = Y_1 + Y_2$ over the two haplotypes of an individual, random union of gametes makes the cross terms vanish: $\operatorname{Cov}(g_A, g_B) = \operatorname{Cov}(X_1, Y_1) + \operatorname{Cov}(X_2, Y_2) = 2D$, and $\operatorname{Var}(g_A) = 2p_Ap_a$. The dosage correlation is $2D/\sqrt{4p_Ap_ap_Bp_b} = r$.
- **Recombination.** $D_t = (1 - c)^t D_0$.[^hartl]
- **Drift-recombination balance.** $E[r^2] \approx 1/(1 + 4N_ec)$,[^sved] hence $\hat N_e = (1/r^2 - 1)/(4c)$ after removing the $1/n$ sampling term.

## Computational representation

Haplotypes as two-letter strings, standard library only:

```python
from collections import Counter


def ld_stats(haplotypes: list[str]) -> dict[str, float]:
    """D, D' and r^2 between two biallelic loci; each haplotype is a string such as 'Ab'."""
    n = len(haplotypes)
    counts = Counter(haplotypes)
    p_ab = counts["AB"] / n
    p_a = (counts["AB"] + counts["Ab"]) / n
    p_b = (counts["AB"] + counts["aB"]) / n
    D = p_ab - p_a * p_b
    if D >= 0:
        d_max = min(p_a * (1 - p_b), (1 - p_a) * p_b)
    else:
        d_max = min(p_a * p_b, (1 - p_a) * (1 - p_b))
    r2 = D ** 2 / (p_a * (1 - p_a) * p_b * (1 - p_b))
    return {"D": round(D, 4), "D'": round(D / d_max, 3), "r2": round(r2, 4), "chi2": round(n * r2, 2)}


# Invented samples of 100 haplotypes each.
examples = {
    "worked example": ["AB"] * 50 + ["Ab"] * 10 + ["aB"] * 5 + ["ab"] * 35,
    "young mutation": ["AB"] * 10 + ["Ab"] * 50 + ["ab"] * 40,
    "perfect tag": ["AB"] * 60 + ["ab"] * 40,
    "independent": ["AB"] * 30 + ["Ab"] * 30 + ["aB"] * 20 + ["ab"] * 20,
}
for name, haps in examples.items():
    print(f"{name:15s}", ld_stats(haps))
```

```text
worked example  {'D': 0.17, "D'": 0.773, 'r2': 0.4865, 'chi2': 48.65}
young mutation  {'D': 0.04, "D'": 1.0, 'r2': 0.0741, 'chi2': 7.41}
perfect tag     {'D': 0.24, "D'": 1.0, 'r2': 1.0, 'chi2': 100.0}
independent     {'D': 0.0, "D'": 0.0, 'r2': 0.0, 'chi2': 0.0}
```

At scale, haplotypes form a 0/1 matrix (haplotypes × variants) and all pairwise $r^2$ come from one correlation matrix. The simulation behind the figure: random mating among $2N$ haplotypes (the two parents of each new haplotype are drawn independently), crossovers between neighbouring loci with probability $c$, no new mutation.

```python
import numpy as np


def r2_matrix(H: np.ndarray) -> np.ndarray:
    """Squared correlation between all pairs of columns of a 0/1 haplotype matrix."""
    return np.corrcoef(H, rowvar=False) ** 2


def wright_fisher_ld(two_n: int, m: int, c_adj: float, generations: int, reps: int, rng) -> np.ndarray:
    """Haplotypes after drift and recombination; m loci, recombination fraction c_adj between neighbours."""
    H = rng.integers(0, 2, size=(reps, two_n, m), dtype=np.int8)      # start: p = 0.5, no LD
    rows = np.arange(reps)[:, None]
    for _ in range(generations):
        i = rng.integers(two_n, size=(reps, two_n))                     # first parental haplotype
        j = rng.integers(two_n, size=(reps, two_n))                     # second parental haplotype
        switches = rng.random((reps, two_n, m - 1)) < c_adj             # crossovers between neighbours
        phase = np.concatenate([np.zeros((reps, two_n, 1), dtype=np.int8),
                                np.cumsum(switches, axis=2, dtype=np.int8) % 2], axis=2)
        H = np.where(phase == 0, H[rows, i], H[rows, j])
    return H


rng = np.random.default_rng(2008)
N, m, c_adj, n = 500, 101, 0.0005, 200            # diploids, loci, adjacent c, sampled haplotypes
H = wright_fisher_ld(2 * N, m, c_adj, generations=1000, reps=10, rng=rng)
print("distance  c       4Nc    mean r2   Sved 1/(1+4Nc)")
for d in (1, 2, 5, 10, 20, 50):
    c = (1 - (1 - 2 * c_adj) ** d) / 2                                # no interference
    values = []
    for rep in range(10):
        S = H[rep, rng.choice(2 * N, n, replace=False)]                 # sample n haplotypes
        f = S.mean(axis=0)
        keep = (f > 0.1) & (f < 0.9)                                    # common variants only
        R = r2_matrix(S[:, keep])
        idx = np.flatnonzero(keep)
        for a in range(len(idx)):
            for b in range(a + 1, len(idx)):
                if idx[b] - idx[a] == d:
                    values.append(R[a, b])
    print(f"{d:8d}  {c:.4f}  {4 * N * c:5.1f}  {np.mean(values):.4f}    {1 / (1 + 4 * N * c):.4f}")
print("sampling floor 1/n =", 1 / n)
```

```text
distance  c       4Nc    mean r2   Sved 1/(1+4Nc)
       1  0.0005    1.0  0.5122    0.5000
       2  0.0010    2.0  0.3686    0.3334
       5  0.0025    5.0  0.1830    0.1669
      10  0.0050   10.0  0.0963    0.0913
      20  0.0099   19.8  0.0543    0.0481
      50  0.0244   48.8  0.0277    0.0201
sampling floor 1/n = 0.005
```

Starting from linkage equilibrium, drift alone built $r^2 \approx 0.5$ between neighbours, and $r^2$ falls with distance as $1/(1 + 4Nc)$ plus roughly the sampling floor. The double loop over pairs is $O(m^2)$; genome-scale tools restrict it to pairs within a window.

## Worked example

> [!example] Reading an LD table
> Invented sample of 100 haplotypes: $AB$ 50, $Ab$ 10, $aB$ 5, $ab$ 35.
> 1. **Allele frequencies.** $p_A = 0.60$, $p_B = 0.55$; expected $p_{AB}$ under equilibrium $0.60 \times 0.55 = 0.33$.
> 2. **$D$.** $0.50 - 0.33 = 0.17$. Check with the determinant: $0.50 \times 0.35 - 0.10 \times 0.05 = 0.175 - 0.005 = 0.17$.
> 3. **$D'$.** $D > 0$, so $D_{\max} = \min(0.60 \times 0.45, 0.40 \times 0.55) = \min(0.27, 0.22) = 0.22$ and $D' = 0.773$: recombinant-looking haplotypes ($Ab$, $aB$) are present, but rarer than they would be at equilibrium.
> 4. **$r^2$.** $0.17^2/(0.60 \times 0.40 \times 0.55 \times 0.45) = 0.0289/0.0594 = 0.487$; $\chi^2 = 100 \times 0.487 = 48.7$ on 1 degree of freedom, far beyond chance.
> 5. **Decay.** At $c = 0.01$, after 10 generations of random mating $D = 0.17 \times 0.99^{10} = 0.154$, with allele frequencies unchanged.

## Common misconceptions

> [!warning] "Linkage disequilibrium means the loci are linked"
> LD is an association in a population, linkage a property of meiosis. Admixture creates LD between loci on different chromosomes (Exercise 4), and closely linked loci can be in equilibrium. Linkage only makes LD last: without it, $D$ halves every generation.[^hartl]

> [!warning] "$D' = 1$ means one SNP is a good proxy for the other"
> $D' = 1$ only says that one haplotype is missing. With a rare allele (the young mutation above), $D' = 1$ coexists with $r^2 = 0.07$: the common SNP is a poor proxy. For tagging and association power, use $r^2$.

> [!warning] "LD between two SNPs is a fixed number"
> It depends on the population, whose history sets it,[^slatkin] and on the sample: with $n$ haplotypes, unlinked loci show $r^2 \approx 1/n$ by chance, and rare alleles show $|D'| = 1$ by chance (Exercise 5).

## Exercises

> [!question] Exercise 1 (L2)
> Invented haplotype counts: $AB$ 40, $Ab$ 10, $aB$ 10, $ab$ 40. Compute $D$, $D'$ and $r^2$.

> [!success]- Solution
> $p_A = p_B = 0.5$, $p_{AB} = 0.4$, $D = 0.4 - 0.25 = 0.15$. $D_{\max} = \min(0.25, 0.25) = 0.25$, $D' = 0.6$. $r^2 = 0.0225/0.0625 = 0.36$. With equal allele frequencies, $|D'| = |r|$, here 0.6.

> [!question] Exercise 2 (L2)
> Two loci with $c = 0.05$ start with $D_0 = 0.2$. After how many generations of random mating does $D$ fall below 0.05? What if the loci were on different chromosomes?

> [!success]- Solution
> $(0.95)^t \le 0.25$ gives $t \ge \ln 4/(-\ln 0.95) = 27.03$: 28 generations. Unlinked: $(1/2)^t \le 1/4$, 2 generations. Allele frequencies stay constant throughout; only their association decays.

> [!question] Exercise 3 (L3)
> In a sample of 100 haplotypes, SNP pairs separated by $c = 0.001$ have mean $\hat r^2 = 0.10$. Estimate $N_e$ with Sved's approximation, after removing the sampling floor. Why must the floor be removed?

> [!success]- Solution
> Subtract $1/n = 0.01$: $r^2 \approx 0.09$. Then $N_e = (1/0.09 - 1)/(4 \times 0.001) = 10.11/0.004 \approx 2{,}528$. Without the correction, $N_e = (10 - 1)/0.004 = 2{,}250$: sampling noise looks like extra LD, hence a smaller population. The result is an approximation:[^sved] it assumes equilibrium and no structure, and admixture would add LD and bias $N_e$ downward.

> [!question] Exercise 4 (L3, Python)
> Let two populations of 200 diploids drift apart for 100 generations from the same invented ancestral frequencies at 2,000 pairs of unlinked loci. Pool 2,000 haplotypes of each (no LD within either population). Compare $D$ in the pool with $\alpha(1 - \alpha)(p_1 - p_2)(q_1 - q_2)$ ([[Gene Flow#Advanced (L3)]]), then apply one generation of random mating.

> [!success]- Solution
> ```python
> rng_mix = np.random.default_rng(7)
> n_pairs, N_pop, t_split = 2000, 200, 100
> p_anc = rng_mix.uniform(0.1, 0.9, size=(2, n_pairs))          # loci A and B of each unlinked pair
> freq = []
> for _ in range(2):                                              # two populations drift apart
>     p = p_anc.copy()
>     for _ in range(t_split):
>         p = rng_mix.binomial(2 * N_pop, p) / (2 * N_pop)
>     freq.append(p)
>
>
> def disequilibrium(Hx: np.ndarray) -> np.ndarray:
>     """D for every pair; Hx is haplotypes x 2 loci x pairs, coded 0/1."""
>     return (Hx[:, 0] * Hx[:, 1]).mean(axis=0) - Hx[:, 0].mean(axis=0) * Hx[:, 1].mean(axis=0)
>
>
> # 2,000 haplotypes from each population, loci independent within each population: alpha = 1/2
> Hmix = np.concatenate([(rng_mix.random((2000, 2, n_pairs)) < fk).astype(np.int8) for fk in freq])
> predicted = 0.25 * (freq[0][0] - freq[1][0]) * (freq[0][1] - freq[1][1])
> D0 = disequilibrium(Hmix)
>
> # One generation of random mating; unlinked loci: c = 1/2
> i = rng_mix.integers(len(Hmix), size=len(Hmix))
> j = rng_mix.integers(len(Hmix), size=len(Hmix))
> recombinant = rng_mix.random((len(Hmix), n_pairs)) < 0.5
> H1 = np.stack([Hmix[i, 0], np.where(recombinant, Hmix[j, 1], Hmix[i, 1])], axis=1)
> D1 = disequilibrium(H1)
> print(f"D0 vs predicted: slope {(D0 @ predicted) / (predicted @ predicted):.3f}, "
>       f"correlation {np.corrcoef(D0, predicted)[0, 1]:.3f}")
> print(f"D1 vs D0: slope {(D1 @ D0) / (D0 @ D0):.3f}")
> print(f"mean |D0| {np.abs(D0).mean():.4f}, max |D0| {np.abs(D0).max():.4f}")
> ```
> ```text
> D0 vs predicted: slope 0.999, correlation 0.992
> D1 vs D0: slope 0.502
> mean |D0| 0.0131, max |D0| 0.1355
> ```
> Mixing creates LD between unlinked loci exactly as predicted, largest for loci that drift made most different between the populations, and one generation of random mating halves it. Admixture LD therefore reveals recent mixing and fades within a few generations, except between linked loci, where it decays at rate $c$: the distance over which admixture LD extends along chromosomes shrinks with the time since mixing ([[Ancestry Inference]]).

> [!question] Exercise 5 (L3, Python)
> Draw 2,000 samples of $n$ haplotypes at two independent loci, one common ($p = 0.5$) and one rare ($p = 0.05$). For $n = 50$ and $n = 500$, how often is $|D'| = 1$, and what is the mean $r^2$?

> [!success]- Solution
> ```python
> rng_rare = np.random.default_rng(1)
> for n_hap in (50, 500):
>     d_prime, r2 = [], []
>     for _ in range(2000):
>         a = rng_rare.random(n_hap) < 0.5           # common allele A
>         b = rng_rare.random(n_hap) < 0.05          # rare allele B, independent of A
>         if not b.any():
>             continue
>         stats = ld_stats([("A" if x else "a") + ("B" if y else "b") for x, y in zip(a, b)])
>         d_prime.append(abs(stats["D'"]))
>         r2.append(stats["r2"])
>     print(n_hap, f"P(|D'| = 1) = {np.mean(np.array(d_prime) == 1):.2f}", f"mean r2 = {np.mean(r2):.4f}")
> ```
> ```text
> 50 P(|D'| = 1) = 0.45 mean r2 = 0.0208
> 500 P(|D'| = 1) = 0.00 mean r2 = 0.0020
> ```
> With about 2.5 copies of the rare allele among 50 haplotypes, they all fall on the same background at the other locus 45 % of the time: $|D'| = 1$ with no association at all. The mean $r^2$ matches the floor $1/n$ (0.02 and 0.002). Report $D'$ only with allele counts and sample size.

## Mastery checklist

- [ ] 1 Recognized: I can define LD as $D = p_{AB} - p_Ap_B$ and name $D'$ and $r^2$.
- [ ] 2 Understood: I can explain what $D'$ and $r^2$ each answer, why LD decays as $(1 - c)^t$, and which processes create it.
- [ ] 3 Practiced: I can compute $D$, $D'$, $r^2$ and $\chi^2 = nr^2$ by hand and from haplotype or genotype matrices, and prove the correlation and dosage identities.
- [ ] 4 Applied: I computed an $r^2$ matrix or an LD decay curve on real phased data (a 1000 Genomes region) or on [[07-evolution-simulator]] output, and pruned SNPs by $r^2$ before a PCA.
- [ ] 5 Explained: I can explain the drift-recombination balance, the sampling biases of $r^2$ and $D'$, and why LD drives both the power and the resolution of association mapping.

## References

[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), linkage disequilibrium: definition, measures, its decay by recombination and the processes that create it.
[^slatkin]: [[Slatkin 2008 - Linkage Disequilibrium - Understanding the Evolutionary Past and Mapping the Medical Future]], *Nature Reviews Genetics* 9(6):477-485.
[^sved]: [[Sved 1971 - Linkage Disequilibrium and Homozygosity of Chromosome Segments in Finite Populations]], *Theoretical Population Biology* 2(2):125-141.
[^auton]: [[Auton 2015 - A Global Reference for Human Genetic Variation]], *Nature* 526:68-74: over 88 million variants, all phased onto high-quality haplotypes.
