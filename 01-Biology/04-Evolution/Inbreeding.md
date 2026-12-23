---
aliases:
  - Inbreeding Coefficient
  - Coefficient of Inbreeding
  - Consanguinity
  - Autozygosity
  - Consanguinité
tags:
  - type/concept
  - domain/biology
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Allele Frequency]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Heterozygosity]]"
  - "[[Mendelian Inheritance]]"
  - "[[Pedigree Analysis]]"
  - "[[Genetic Drift]]"
related:
  - "[[Effective Population Size]]"
  - "[[Fixation Index]]"
  - "[[Population Structure]]"
  - "[[Gene Flow]]"
  - "[[Identity by Descent]]"
  - "[[Genetic Recombination]]"
  - "[[Haplotype]]"
  - "[[Dominance]]"
  - "[[Natural Selection]]"
  - "[[Genotype]]"
projects: []
sources:
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Wright 1931 - Evolution in Mendelian Populations]]"
---

# Inbreeding

> [!abstract]
> Inbreeding is mating between relatives; its coefficient $F$ is the probability that the two alleles of an individual at a locus are copies of one ancestral allele, which turns a fraction $F$ of the expected heterozygotes into homozygotes without changing allele frequencies.

## Definition

**Inbreeding** is mating between individuals that are related by common ancestry.[^hartl] Two alleles are **identical by descent** (IBD) when both are copies of one allele carried by a common ancestor. The **inbreeding coefficient** $F$ of an individual is the probability that its two alleles at a locus are identical by descent, measured relative to a base population in which all alleles are taken as unrelated ($F = 0$).[^hartl] Wright developed the quantitative theory of inbreeding, together with that of drift and migration, in his work on evolution in Mendelian populations.[^wright]

## Why it matters

- **Recessive disease.** A child of related parents has an increased chance of receiving two copies of one ancestral allele, which raises the risk of recessive disorders, the more so the rarer the allele ([[Pedigree Analysis#Consanguinity]]).[^hartl]
- **Genotype quality control.** An individual's $F$ estimated from its heterozygosity across thousands of variants flags consanguinity, but also sample contamination or mixing, which push the estimate below zero ([[Heterozygosity]], Exercise 3).
- **Small populations.** Every finite population becomes inbred at the rate at which it loses heterozygosity by drift, a central concern for captive and endangered populations ([[Genetic Drift]], [[Effective Population Size]]).[^hartl]
- **Structure versus mating system.** A heterozygote deficit can come from inbreeding within populations or from pooling different populations; Wright's $F$-statistics separate the two ([[Fixation Index]], [[Hardy-Weinberg Equilibrium]]).[^hartl]

## Core (L2)

### Genotype frequencies under inbreeding

Draw an individual from a population with allele frequency $p$. With probability $F$ its two alleles are IBD, hence identical: it is AA with probability $p$ and aa with probability $q$. With probability $1 - F$ they are independent draws, giving Hardy-Weinberg proportions. Summing the two cases:[^hartl]

| Genotype | Frequency | Change from random mating |
|---|---|---:|
| AA | $p^2(1 - F) + pF = p^2 + Fpq$ | $+Fpq$ |
| Aa | $2pq(1 - F)$ | $-2Fpq$ |
| aa | $q^2(1 - F) + qF = q^2 + Fpq$ | $+Fpq$ |

Three consequences follow directly.

1. **Allele frequencies do not change**: $p^2 + Fpq + pq(1 - F) = p$. Inbreeding repackages alleles into homozygotes; it creates no allele and removes none.[^hartl]
2. **Heterozygosity falls by the factor $1 - F$**, so $F = 1 - H_O/H_E$, the estimator already met in [[Heterozygosity]] and [[Hardy-Weinberg Equilibrium#Mathematical representation]].
3. **Rare recessive homozygotes increase most.** Relative to random mating, aa is multiplied by $1 + Fp/q$. With $q = 0.01$ (code below):

| Parents | $F$ | $P(\text{aa})$ | Ratio to random mating |
|---|---:|---:|---:|
| unrelated | 0 | $1.0 \times 10^{-4}$ | 1 |
| second cousins | 1/64 | $2.5 \times 10^{-4}$ | 2.5 |
| first cousins | 1/16 | $7.2 \times 10^{-4}$ | 7.2 |
| full sibs | 1/4 | $2.6 \times 10^{-3}$ | 25.8 |
| self-fertilization | 1/2 | $5.1 \times 10^{-3}$ | 50.5 |

### Computing F from a pedigree: path counting

Find every common ancestor $A$ of the two parents, and every path that goes up from one parent to $A$ and down to the other parent without passing twice through the same individual. If the path contains $n$ individuals (both parents and $A$ included), it contributes $(1/2)^n(1 + F_A)$:[^hartl]

$$F_I = \sum_{A}\ \sum_{\text{paths through } A} \left(\tfrac12\right)^{n}\,(1 + F_A).$$

> [!tip] In plain words
> For each route that links the two parents through a common ancestor, halve once per individual on the route, then add up the routes. If the parents are half sibs, the route has 3 individuals: with a non-inbred ancestor, $F$ is 1/8.

Each of the $n - 1$ individuals other than $A$ passes on the allele received along the path with probability 1/2. The two copies that leave $A$ are IBD with probability $\tfrac12(1 + F_A)$: half the time they copy the same allele, and otherwise they copy its two alleles, already IBD with probability $F_A$.

```mermaid
flowchart TB
    G1(("G1")) --> A["A"]
    G2(("G2")) --> A
    G1 --> B["B"]
    G2 --> B
    SA["spouse of A"] --> C1["C1"]
    A --> C1
    B --> C2["C2"]
    SB["spouse of B"] --> C2
    C1 --> I["I: child of first cousins"]
    C2 --> I
    classDef anc fill:#fde68a,stroke:#b45309,color:#1f2937
    classDef path fill:#dbeafe,stroke:#1d4ed8,color:#1f2937
    class G1,G2 anc
    class A,B,C1,C2 path
```

For the child $I$ of first cousins C1 and C2, the paths are C1-A-G1-B-C2 and C1-A-G2-B-C2, 5 individuals each: $F_I = 2 \times (1/2)^5 = 1/16$. The same rule gives the standard values:

| Mating | Paths | $F$ of the child |
|---|---|---:|
| self-fertilization | 1 path of 1 individual | 1/2 |
| parent × offspring, full sibs | 1 path of 2; 2 paths of 3 | 1/4 |
| half sibs, uncle × niece | 1 path of 3; 2 paths of 4 | 1/8 |
| first cousins | 2 paths of 5 | 1/16 |
| second cousins | 2 paths of 7 | 1/64 |

### Systematic inbreeding and finite populations

- **Self-fertilization.** A selfed individual's two alleles are IBD if the same parental allele was drawn twice (probability 1/2), or if two different parental alleles were drawn that were already IBD (probability $F/2$): $F' = (1 + F)/2$, so $1 - F_t = (1/2)^t(1 - F_0)$. Heterozygosity halves every generation.[^hartl]
- **Repeated full-sib mating** follows $F_t = (1 + 2F_{t-1} + F_{t-2})/4$: 1/4, 3/8, 1/2, 19/32, ... (Exercise 5).[^hartl] Inbred laboratory lines are made this way.
- **A finite population of $N$ diploids, mating at random,** still becomes inbred, because everyone eventually descends from a few ancestors: $F_t = \frac{1}{2N} + \left(1 - \frac{1}{2N}\right)F_{t-1}$, so $1 - F_t = (1 - 1/2N)^t$.[^hartl] This is the decay of heterozygosity under drift seen from the other side ([[Genetic Drift]]); the size that sets its pace is the inbreeding effective size ([[Effective Population Size]]).

### Inbreeding depression

Inbred individuals often have lower survival and fertility, because inbreeding exposes deleterious recessive alleles in homozygotes.[^hartl] One locus shows the mechanism. With fitnesses 1, $1 - hs$ and $1 - s$ for AA, Aa and aa, and the genotype frequencies above, mean fitness is

$$\bar w(F) = \bar w(0) - F\,pq\,s\,(1 - 2h),$$

a linear decline with $F$ whenever the harmful allele is partly recessive ($h < 1/2$). With additive effects ($h = 1/2$), inbreeding changes nothing on average. Summed over many loci, small per-locus effects add up (Exercise 6).

> [!tip] In plain words
> Inbreeding replaces heterozygotes with equal numbers of the two homozygotes. If the heterozygote sits exactly halfway between them, gains and losses cancel. If it is closer to the healthy one, the losses win, and the mean falls in a straight line as $F$ rises.

## Advanced (L3)

- **Kinship coefficients.** The kinship (coancestry) coefficient $\varphi_{XY}$ is the probability that an allele drawn at random from $X$ and one from $Y$ are IBD; the inbreeding coefficient of a child is the kinship of its parents, $F_I = \varphi_{PQ}$.[^hartl] Kinship obeys a recursion through parents that computes $F$ for any pedigree, including loops and inbred ancestors, without listing paths (Computational representation).
- **Wright's $F$-statistics.** In a subdivided population, the heterozygote deficit of individuals relative to the whole ($F_{IT}$) combines inbreeding within subpopulations ($F_{IS}$) and differentiation between them ($F_{ST}$): $1 - F_{IT} = (1 - F_{IS})(1 - F_{ST})$.[^hartl] A deficit that disappears when each subpopulation is analysed separately is structure (the Wahlund effect, [[Hardy-Weinberg Equilibrium#Advanced (L3)]]), not inbreeding ([[Fixation Index]], [[Gene Flow]]).
- **Inbreeding acts on every locus, assortative mating does not.** Mating with phenotypically similar partners raises homozygosity only at loci that affect the trait, while inbreeding raises it across the whole genome.[^hartl] Likewise, a genotyping artifact affects single sites; a genome-wide excess of homozygosity points to the mating system.
- **Runs of homozygosity.** Alleles are inherited in chromosome blocks, so IBD comes in segments: an inbred genome carries long stretches that are homozygous because both copies descend from one ancestral chromosome ([[Identity by Descent]], [[Haplotype]]). Along a loop of $k$ meioses (first cousins: 3 from the common ancestor down each side, $k = 6$), a segment survives intact only where none of the $k$ meioses placed a crossover. With crossovers as a Poisson process of rate 1 per Morgan per meiosis ([[Genetic Recombination]]), the segment length is exponential with mean $1/k$ Morgans: about 17 cM for first cousins, 12.5 cM for second cousins ($k = 8$), 50 cM after one selfing ($k = 2$). Long runs therefore reveal recent inbreeding, short ones distant shared ancestry; and the realized fraction of the genome in IBD segments scatters around the pedigree value, so siblings of one consanguineous couple differ in their actual $F$.

## Mathematical representation

- **Definition.** For individual $I$ with alleles $g_1, g_2$ at a locus: $F_I = P(g_1 \equiv g_2)$, where $\equiv$ means identical by descent relative to the base population.
- **Path formula.** $F_I = \sum_A \sum_{\text{paths}} (1/2)^{n}(1 + F_A)$.[^hartl]
- **Kinship recursion.** With founders unrelated and not inbred, and $X$ not an ancestor of $Y$:
$$\varphi_{XX} = \tfrac12(1 + F_X),\qquad \varphi_{XY} = \tfrac12\left(\varphi_{X_1Y} + \varphi_{X_2Y}\right),\qquad F_X = \varphi_{X_1X_2},$$
where $X_1, X_2$ are the parents of $X$. Drawing "an allele of $X$" means drawing one of its parents' transmitted alleles with probability 1/2 each.
  > [!tip] In plain words
  > To compare $X$ with $Y$, step back to the two parents of $X$ and average their kinship with $Y$; repeat until the founders. The inbreeding of $X$ is the kinship between its parents. Comparing $X$ with itself gives 1/2, or more if $X$ is inbred.
- **Inbreeding depression.** $\bar w(F) - \bar w(0) = Fpq\left[1 - 2(1 - hs) + (1 - s)\right] = -Fpq\,s(1 - 2h)$.

## Computational representation

A pedigree is a dictionary from each individual to its two parents, parents listed before children. The kinship recursion, memoized, gives $F$ for any pedigree in exact fractions; selfing is simply an individual listed as both parents.

```python
from fractions import Fraction
from functools import lru_cache

# individual: (parent 1, parent 2); founders have (None, None); parents are listed before children
PEDIGREE = {
    "G1": (None, None), "G2": (None, None), "G3": (None, None),
    "A": ("G1", "G2"), "B": ("G1", "G2"),          # full sibs
    "H": ("G1", "G3"),                             # half sib of A and B through G1
    "SA": (None, None), "SB": (None, None), "S1": (None, None), "S2": (None, None),
    "C1": ("A", "SA"), "C2": ("SB", "B"),          # first cousins
    "D1": ("C1", "S1"), "D2": ("S2", "C2"),        # second cousins
    "self": ("G1", "G1"),                          # G1 self-fertilized
    "sibs": ("A", "B"), "half_sibs": ("A", "H"), "uncle_niece": ("A", "C2"),
    "cousins": ("C1", "C2"), "second_cousins": ("D1", "D2"),
}
ORDER = {name: i for i, name in enumerate(PEDIGREE)}


@lru_cache(maxsize=None)
def kinship(x: str | None, y: str | None) -> Fraction:
    """Probability that an allele drawn from x and one drawn from y are identical by descent."""
    if x is None or y is None:                     # unknown parent of a founder: unrelated
        return Fraction(0)
    if x == y:
        return Fraction(1, 2) * (1 + kinship(*PEDIGREE[x]))     # (1 + F_x) / 2
    if ORDER[x] < ORDER[y]:                        # recurse through the younger individual
        x, y = y, x
    p1, p2 = PEDIGREE[x]
    return (kinship(p1, y) + kinship(p2, y)) / 2


def inbreeding(x: str) -> Fraction:
    """F of x = kinship of its two parents."""
    return kinship(*PEDIGREE[x])


for name in ("self", "sibs", "half_sibs", "uncle_niece", "cousins", "second_cousins"):
    print(f"{name:15s} F = {inbreeding(name)}")


def genotype_frequencies(p: float, F: float) -> tuple[float, float, float]:
    """AA, Aa, aa under inbreeding coefficient F."""
    q = 1 - p
    return p * p + F * p * q, 2 * p * q * (1 - F), q * q + F * p * q


q = 0.01
for label, F in (("random mating", 0), ("second cousins", 1 / 64), ("first cousins", 1 / 16),
                 ("full sibs", 1 / 4), ("selfing", 1 / 2)):
    aa = genotype_frequencies(1 - q, F)[2]
    print(f"{label:14s} F={F:.4f} P(aa)={aa:.2e} ratio={aa / q ** 2:.1f}")
```

```text
self            F = 1/2
sibs            F = 1/4
half_sibs       F = 1/8
uncle_niece     F = 1/8
cousins         F = 1/16
second_cousins  F = 1/64
random mating  F=0.0000 P(aa)=1.00e-04 ratio=1.0
second cousins F=0.0156 P(aa)=2.55e-04 ratio=2.5
first cousins  F=0.0625 P(aa)=7.19e-04 ratio=7.2
full sibs      F=0.2500 P(aa)=2.58e-03 ratio=25.8
selfing        F=0.5000 P(aa)=5.05e-03 ratio=50.5
```

The recursion visits each pair of individuals once thanks to the cache, so its cost grows with the square of the pedigree size, instead of with the number of paths, which explodes in deep pedigrees with many loops.

## Worked example

> [!example] Child of first cousins whose common grandfather was himself inbred (invented family)
> Pedigree of the Mermaid diagram; the disease allele has $q = 0.01$.
> 1. **Paths.** The parents C1 and C2 share two ancestors, G1 and G2. Each path, C1-A-G1-B-C2 and C1-A-G2-B-C2, has $n = 5$ individuals.
> 2. **Non-inbred ancestors.** $F_I = (1/2)^5 + (1/2)^5 = 1/16 = 0.0625$.
> 3. **Inbred grandfather.** If G1 was himself the child of full sibs ($F_{G1} = 1/4$), his path counts $(1/2)^5(1 + 1/4)$, so $F_I = \frac{1}{32} \times \frac{5}{4} + \frac{1}{32} = \frac{9}{128} = 0.0703$. Inbreeding in earlier generations adds to the recent one.
> 4. **Risk.** With $F = 1/16$: $P(\text{aa}) = q^2 + Fpq = 0.0001 + 0.0625 \times 0.99 \times 0.01 = 7.19 \times 10^{-4}$, 7.2 times the risk of a child of unrelated parents, and 86% of it ($6.19 \times 10^{-4}$) comes from the IBD term.
> 5. **Reading.** $F$ is a probability per locus: the child is expected to be autozygous over about 1/16 of the genome, in a few long segments (Advanced), and may or may not carry a recessive disease allele in one of them.

## Common misconceptions

> [!warning] "Inbreeding changes allele frequencies"
> It does not: $p^2 + Fpq + pq(1 - F) = p$.[^hartl] It changes how alleles are combined into genotypes. Allele frequencies change only if selection then acts on the extra homozygotes.

> [!warning] "Inbreeding creates harmful mutations"
> It creates none. It exposes recessive alleles that already exist, by putting them in homozygotes; this is the cause of inbreeding depression.[^hartl]

> [!warning] "F is the fraction of homozygous loci"
> $F$ is a probability of identity by descent relative to a base population. Unrelated parents also produce homozygotes, by state, at frequency $p^2 + q^2$; $F$ measures only the excess over that, $F = 1 - H_O/H_E$.

> [!warning] "A heterozygote deficit proves inbreeding"
> Pooled subpopulations (the Wahlund effect), genotyping errors and allelic dropout also remove heterozygotes ([[Hardy-Weinberg Equilibrium]]). Inbreeding affects all loci of an individual alike; a deficit confined to a few sites, or that vanishes when populations are analysed separately, has another cause.

## Exercises

> [!question] Exercise 1 (L2)
> In a population with $p = 0.6$ and $F = 0.25$, give the genotype frequencies, the heterozygote deficit, and the allele frequency of the next generation if mating remains the same.

> [!success]- Solution
> AA $= 0.36 + 0.25 \times 0.24 = 0.42$; Aa $= 0.48 \times 0.75 = 0.36$; aa $= 0.16 + 0.06 = 0.22$. Deficit: $0.48 - 0.36 = 0.12 = 2Fpq$. Allele frequency $0.42 + 0.36/2 = 0.6$: unchanged.

> [!question] Exercise 2 (L2)
> By path counting, compute $F$ for the child of half sibs and for the child of an uncle and his niece. Check against the table.

> [!success]- Solution
> Half sibs share one parent $A$: one path P1-A-P2 of 3 individuals, $F = (1/2)^3 = 1/8$. Uncle U and niece N: N's parent S is U's full sib, so U and N share U's two parents; each path U-G-S-N has 4 individuals: $F = 2 \times (1/2)^4 = 1/8$. Both match the table and the code.

> [!question] Exercise 3 (L2)
> One person is genotyped at 10,000 SNPs (invented data); summing $2p_iq_i$ with population frequencies predicts 3,200 heterozygous sites. Estimate $F$ if 3,000 are observed, then if 3,600 are observed. What could explain each?

> [!success]- Solution
> $\hat F = 1 - 3000/3200 = 0.0625$, the value expected for a child of first cousins (or for a sample from a population with less diversity than the reference frequencies). $\hat F = 1 - 3600/3200 = -0.125$: more heterozygotes than random mating allows, typical of a sample contaminated with DNA from another person or of mixed ancestry relative to the reference ([[Heterozygosity]]). Negative $\hat F$ is a quality-control flag, not a biological inbreeding coefficient.

> [!question] Exercise 4 (L3, Python)
> Extend `PEDIGREE` from the code above with (a) double first cousins: two sibs of one family marry two sibs of another family, and $I$ is the child of their children; (b) a child after two generations of full-sib mating. Compute $F$ with `inbreeding` and check (b) against the full-sib recursion.

> [!success]- Solution
> ```python
> PEDIGREE.update({
>     "E1": ("G1", "G2"), "E2": ("G1", "G2"),        # family E: sibs
>     "K1": (None, None), "K2": (None, None),
> })
> PEDIGREE.update({"K3": ("K1", "K2"), "K4": ("K1", "K2")})   # family K: sibs
> PEDIGREE.update({"X1": ("E1", "K3"), "X2": ("K4", "E2")})   # double first cousins
> PEDIGREE.update({"double_cousins": ("X1", "X2")})
> PEDIGREE.update({"sib2a": ("A", "B"), "sib2b": ("A", "B")})
> PEDIGREE.update({"sib_mating_2": ("sib2a", "sib2b")})       # second generation of full-sib mating
> ORDER.clear(); ORDER.update({name: i for i, name in enumerate(PEDIGREE)})
> kinship.cache_clear()
> print(inbreeding("double_cousins"), inbreeding("sib_mating_2"))
> ```
> ```text
> 1/8 3/8
> ```
> (a) X1 and X2 are cousins through both families: four paths of 5 individuals, $4/32 = 1/8$. (b) $F_2 = (1 + 2 \times 1/4 + 0)/4 = 3/8$, as the recursion predicts. `ORDER` must be rebuilt and the cache cleared after the pedigree changes.

> [!question] Exercise 5 (L3, Python)
> Starting from $F = 0$, how many generations of selfing, and how many of full-sib mating, are needed before less than 1% of the initial heterozygosity remains?

> [!success]- Solution
> ```python
> F_self, t = 0.0, 0
> while 1 - F_self >= 0.01:
>     F_self, t = (1 + F_self) / 2, t + 1
> print("selfing", t, round(F_self, 4))
> F_prev, F_cur, t = 0.0, 0.0, 0                     # F_{t-1}, F_t for full-sib mating
> while 1 - F_cur >= 0.01:
>     F_prev, F_cur, t = F_cur, (1 + 2 * F_cur + F_prev) / 4, t + 1
> print("sibs", t, round(F_cur, 4))
> ```
> ```text
> selfing 7 0.9922
> sibs 22 0.9911
> ```
> Selfing halves heterozygosity each generation, $(1/2)^7 < 0.01$; sib mating removes only about 19% per generation once the recursion settles, and takes 22 generations. Organisms that cannot self need many generations of sib mating to become nearly homozygous.

> [!question] Exercise 6 (L3)
> A genome carries 1,000 independent loci, each with a recessive-lethal-like allele ($s = 1$, $h = 0.1$) at $q = 0.01$ (invented values). Using the depression formula and multiplying fitness across loci, estimate the fitness of children of first cousins and of full sibs relative to children of unrelated parents.

> [!success]- Solution
> Per locus, fitness drops by $F\,pq\,s(1 - 2h) = F \times 0.99 \times 0.01 \times 0.8 = 0.00792F$. Across 1,000 loci, relative fitness $\approx e^{-7.92F}$: $e^{-7.92/16} = 0.61$ for first cousins and $e^{-7.92/4} = 0.14$ for full sibs. Many individually rare recessive alleles make inbreeding costly even though each locus contributes little.

## Mastery checklist

- [ ] 1 Recognized: I can define identity by descent and the inbreeding coefficient, and give $F$ for first cousins.
- [ ] 2 Understood: I can derive $p^2 + Fpq$, $2pq(1 - F)$, $q^2 + Fpq$, explain why allele frequencies do not change, and why rare recessives are most affected.
- [ ] 3 Practiced: I can compute $F$ by path counting and with a kinship recursion in code, and iterate selfing and sib-mating recurrences.
- [ ] 4 Applied: I estimated per-individual $F$ from real genotypes, separated plausible inbreeding from contamination, and checked it against runs of homozygosity.
- [ ] 5 Explained: I can teach inbreeding depression, $F$-statistics versus inbreeding, and why IBD comes in segments whose length dates the common ancestor.

## References

[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), treatment of inbreeding (identity by descent, the inbreeding coefficient and its computation from pedigrees, genotype frequencies with inbreeding, regular systems of mating, inbreeding in finite populations, inbreeding depression) and of $F$-statistics.
[^wright]: [[Wright 1931 - Evolution in Mendelian Populations]], *Genetics* 16:97-159.
