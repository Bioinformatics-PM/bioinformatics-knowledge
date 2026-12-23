---
aliases:
  - Migration
  - Gene Migration
  - Flux génique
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
  - "[[Genetic Drift]]"
  - "[[Effective Population Size]]"
related:
  - "[[Fixation Index]]"
  - "[[Population Structure]]"
  - "[[Speciation]]"
  - "[[Natural Selection]]"
  - "[[Heterozygosity]]"
  - "[[Inbreeding]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Ancestry Inference]]"
  - "[[Human Evolution]]"
  - "[[Coalescent Theory]]"
  - "[[Markov Chain]]"
  - "[[Population Stratification]]"
projects: []
sources:
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Evolution (Futuyma)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Wright 1931 - Evolution in Mendelian Populations]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
---

# Gene Flow

> [!abstract]
> Gene flow is the movement of alleles between populations by migrants that reproduce where they arrive: it pulls allele frequencies toward a common value, and a few migrants per generation are enough to stop drift from making populations very different.

## Definition

**Gene flow** (called migration in population genetics) is the transfer of alleles from one population to another by the movement of individuals, or of gametes such as pollen, that then reproduce in the receiving population.[^os19][^hartl] It is one of the forces that change allele frequencies, with mutation, selection and drift,[^hartl][^futuyma] and was part of Wright's 1931 quantitative theory of evolution in Mendelian populations.[^wright] Its strength is the **migration rate** $m$: the fraction of the gene copies of a population that come from migrants in each generation.[^hartl]

## Why it matters

- **Differentiation between populations.** How different two populations are at neutral loci reflects a balance between drift, which separates them, and gene flow, which pulls them together; $F_{ST}$ summarizes the result ([[Fixation Index]], [[Population Structure]]).[^hartl]
- **Admixed genomes.** When separated populations meet again, individuals carry ancestry from several sources. Estimating these proportions is the task of [[Ancestry Inference]], and the history of modern humans contains such events ([[Human Evolution]]).
- **Confounding in association studies.** Allele-frequency differences between populations, left by limited gene flow, cause spurious associations when cases and controls differ in ancestry; principal components of the genotypes are used to correct for it ([[Population Stratification]], [[Genome-Wide Association Study]]).[^price]
- **Diversity and local adaptation.** Migrants bring back alleles that drift removed from small populations ([[Effective Population Size]]), but they also bring alleles that are maladapted locally. Whether local adaptation persists depends on the ratio of migration to selection (Advanced).[^hartl]

## Core (L2)

### One-way migration: the continent-island model

A large "continent" with allele frequency $P$ sends migrants to an island. Each generation a fraction $m$ of the island's gene copies comes from the continent, so the island frequency $p_t$ becomes[^hartl]

$$p_{t+1} = (1 - m)\,p_t + m\,P.$$

> [!tip] In plain words
> The new island frequency is a blend: mostly the old one, plus a share $m$ of the continent's. With 10 % migrants, an island at 0.2 and a continent at 0.7, it becomes 0.18 + 0.07 = 0.25.

Subtracting $P$ from both sides, the gap shrinks by the factor $1 - m$ every generation:

$$p_t - P = (1 - m)^t\,(p_0 - P).$$

> [!tip] In plain words
> Follow the gap between island and continent. Each generation keeps a share $1 - m$ of it, so after $t$ generations the gap has been multiplied by that share $t$ times. With $m = 0.1$, about 35 % of it is left after 10 generations.

The island converges geometrically to the continent's frequency, whatever its starting value. The gap halves every $\ln 2 / [-\ln(1 - m)] \approx 0.69/m$ generations: 13.5 generations for $m = 0.05$, 34.3 for $m = 0.02$.

![[gene-flow-island-model.svg]]

*Panel A: the continent-island recursion for three migration rates. Panel B: the equilibrium of the island model (below); the dots were simulated with the code of the Computational representation.*

### Two-way exchange

Two populations of equal size that exchange a fraction $m$ of their genes each generation keep their mean frequency, while their difference shrinks by the factor $1 - 2m$ per generation (Exercise 3). With many populations, migration becomes a matrix of exchange fractions and all frequencies converge to one weighted mean (Mathematical representation). Gene flow alone therefore homogenizes: it erases allele-frequency differences between populations.[^hartl][^futuyma]

### Gene flow against drift: the island model

Now add drift. Many populations ("demes") of $N$ diploids each receive a fraction $m$ of migrants per generation from a common pool. Drift makes each deme wander away from the others ([[Genetic Drift]]); migration pulls it back. At equilibrium[^hartl]

$$F_{ST} \approx \frac{1}{1 + 4Nm},$$

where $F_{ST}$ is the fraction of the genetic variance that lies between demes ([[Fixation Index]]). The formula depends on $N$ and $m$ only through their product $Nm$, the **number of migrants per generation**: a large deme drifts slowly, so a lower migration rate keeps it similar to the others.[^hartl]

> [!tip] In plain words
> The more migrants, the more alike the demes. With one migrant per generation ($Nm = 1$), about 20 % of the genetic variance lies between demes; with ten, about 2 %; with none, all of it in the end.

| $Nm$ | 0.1 | 0.5 | 1 | 5 | 10 |
|---|---:|---:|---:|---:|---:|
| $F_{ST}$ at equilibrium | 0.71 | 0.33 | 0.20 | 0.048 | 0.024 |

With one migrant per generation, $F_{ST} = 0.2$: demes share their alleles at different frequencies instead of fixing different ones. Below $Nm \approx 0.1$, drift wins and each deme ends up nearly fixed for its own alleles.

### What gene flow does, compared with the other forces

| Force | Within a population | Between populations |
|---|---|---|
| Gene flow | brings alleles in, raises heterozygosity | reduces differences ($F_{ST}$ down) |
| Drift | removes alleles, lowers heterozygosity ([[Heterozygosity]]) | creates differences ($F_{ST}$ up) |
| Mutation | creates new alleles | creates differences (alleles private to one population) |

Because it homogenizes, gene flow also opposes [[Speciation]]: once it stops, separated populations diverge by mutation, selection and drift.[^futuyma]

## Advanced (L3)

- **Migration-selection balance.** Let allele $a$ be fixed on the continent but have fitness $1 - s$ on the island (haploid model). Selection then migration give $q' = (1 - m)\,\dfrac{q(1 - s)}{1 - sq} + m$. Setting $q' = q$ gives $sq^2 - (s + m)q + m = 0$, that is $(sq - m)(q - 1) = 0$: the locally harmful allele is held at $\hat q = m/s$ when $m < s$, and swamps the island ($\hat q = 1$) when $m \ge s$ (Exercise 5). Local adaptation survives gene flow only where selection is strong relative to migration.[^hartl]
- **Isolation by distance.** Real migrants come mostly from neighbours, not from a common pool. In a chain of demes that exchange genes only with adjacent ones (a stepping-stone arrangement), distant demes are connected only through intermediate ones, and differentiation increases with geographic distance.[^hartl] Structure then looks like a gradient rather than discrete groups ([[Population Structure]]).
- **Reading $F_{ST}$ backward is risky.** Inverting the island formula, $\widehat{Nm} = (1/F_{ST} - 1)/4$, assumes the island model, neutrality and equilibrium. Two populations that split $t$ generations ago and never exchanged a migrant reach $F_{ST} = 1 - (1 - 1/2N)^t$ by drift alone ([[Genetic Drift#Mathematical representation]]); after $t \approx 0.45N$ generations this is 0.2, the value that $Nm = 1$ gives at equilibrium. One $F_{ST}$ value cannot tell recent separation from ongoing gene flow; genealogies can ([[Coalescent Theory]]).
- **A pulse of gene flow: admixture.** If a population draws a fraction $\alpha$ of its genes from source 1 and $1 - \alpha$ from source 2, its frequency at each locus is $p = \alpha p_1 + (1 - \alpha)p_2$, and $\alpha$ can be estimated across loci by least squares (Exercise 6). Mixing also creates associations between loci: for two loci with frequencies $p_k$ and $r_k$ in source $k$, each source in linkage equilibrium, the admixed population starts with $D = \alpha(1 - \alpha)(p_1 - p_2)(r_1 - r_2)$, the two-locus analogue of the Wahlund effect ([[Hardy-Weinberg Equilibrium#Advanced (L3)]]), which recombination then erodes ([[Linkage Disequilibrium]]).

## Mathematical representation

- **Continent-island.** $p_{t+1} - P = (1 - m)(p_t - P)$, hence $p_t = P + (1 - m)^t(p_0 - P)$.
- **Migration matrix.** With $K$ demes, let $M_{ij}$ be the fraction of genes of deme $i$ that come from deme $j$; each row sums to 1 (a stochastic matrix, as in a [[Markov Chain]]). Without drift, $\mathbf p_{t+1} = M\,\mathbf p_t$. If every deme is connected to every other through some chain of migration (and the chain is aperiodic), $M^t \to \mathbf 1\,\boldsymbol\pi^\top$, so every deme converges to the same value $\boldsymbol\pi^\top \mathbf p_0$, with $\boldsymbol\pi$ the stationary distribution of $M$. For two demes, $M = \begin{pmatrix} 1 - m & m \\ m & 1 - m \end{pmatrix}$ has eigenvalues 1 and $1 - 2m$: the difference decays as $(1 - 2m)^t$ ([[Eigenvalues and Eigenvectors]]).
- **Island model with drift.** Let $F_t$ be the probability that two genes drawn from the same deme are identical by descent, migrants coming from an infinite pool and never identical to residents. Both genes must be non-migrants, probability $(1 - m)^2$, and then come from the same parental gene ($1/2N$) or from two parental genes already identical ($F_t$):[^hartl]
$$F_{t+1} = (1 - m)^2\left[\frac{1}{2N} + \left(1 - \frac{1}{2N}\right)F_t\right], \qquad \hat F = \frac{(1 - m)^2}{2N - (2N - 1)(1 - m)^2} \approx \frac{1}{1 + 4Nm}$$
for small $m$ and large $N$ (expand $(1 - m)^2 \approx 1 - 2m$ in the denominator). At equilibrium, the variance of allele frequency among demes is $F_{ST}\,\bar p\bar q$.
  > [!tip] In plain words
  > Two genes are copies of one ancestral gene if neither is a migrant (the squared factor) and they share a parent gene, or have two parent genes already identical. The second formula is the level that no longer changes with time.

## Computational representation

Deterministic migration is one line; the island model adds one binomial draw per deme per generation ([[Genetic Drift#Computational representation]]). Standard library only (`random.binomialvariate` needs Python 3.12 or later).

```python
import random


def continent_island(p0: float, P: float, m: float, generations: int) -> list[float]:
    """Island allele frequency when a fraction m of its genes comes each generation from a continent at P."""
    p = [p0]
    for _ in range(generations):
        p.append((1 - m) * p[-1] + m * P)
    return p


def island_model(demes: int, n: int, m: float, generations: int, rng: random.Random,
                 p0: float = 0.5) -> list[float]:
    """Island model: each deme of n diploids takes a fraction m of migrants from the common pool, then drifts."""
    p = [p0] * demes
    for _ in range(generations):
        pool = sum(p) / demes                                        # migrant pool: mean of all demes
        p = [(1 - m) * x + m * pool for x in p]                      # migration
        p = [rng.binomialvariate(2 * n, x) / (2 * n) for x in p]     # drift: 2n copies sampled
    return p


def fst(loci: list[list[float]]) -> float:
    """F_ST as a ratio of averages over loci: variance among demes / (mean p * mean q)."""
    num = den = 0.0
    for p in loci:
        mean = sum(p) / len(p)
        num += sum((x - mean) ** 2 for x in p) / len(p)
        den += mean * (1 - mean)
    return num / den


traj = continent_island(0.1, 0.8, 0.02, 50)
print({t: round(traj[t], 3) for t in (0, 10, 25, 50)})

rng = random.Random(1)
n = 50
for m in (0.001, 0.005, 0.02, 0.1):
    loci = [island_model(20, n, m, 300, rng) for _ in range(200)]   # 200 independent loci, 20 demes
    print(f"Nm={n * m:5.2f}  simulated F_ST={fst(loci):.3f}  1/(1+4Nm)={1 / (1 + 4 * n * m):.3f}")
```

```text
{0: 0.1, 10: 0.228, 25: 0.378, 50: 0.545}
Nm= 0.05  simulated F_ST=0.803  1/(1+4Nm)=0.833
Nm= 0.25  simulated F_ST=0.498  1/(1+4Nm)=0.500
Nm= 1.00  simulated F_ST=0.195  1/(1+4Nm)=0.200
Nm= 5.00  simulated F_ST=0.050  1/(1+4Nm)=0.048
```

The simulation has 20 demes and finite time, the formula assumes infinitely many demes at equilibrium; they agree within a few percent. Averaging over loci matters: at a single locus, $F_{ST}$ fluctuates widely from one generation to the next.

## Worked example

> [!example] An island of 100 diploids next to a continent (invented numbers)
> The continent has $P = 0.8$; the island starts at $p_0 = 0.1$; 2% of its genes come from the continent each generation ($m = 0.02$), so $Nm = 2$.
> 1. **Deterministic approach.** $p_t = 0.8 - 0.7 \times 0.98^t$: 0.228 after 10 generations, 0.378 after 25, 0.545 after 50 (code above). The gap halves every 34.3 generations.
> 2. **Equilibrium with drift.** The island keeps drifting around $P$. Its frequency has variance $F\,P(1 - P)$ with $F \approx 1/(1 + 4 \times 2) = 0.111$ (exact recursion: 0.108), that is $0.111 \times 0.16 = 0.018$, a standard deviation of 0.13.
> 3. **Simulation.** 2,000 islands, 300 generations each:
> ```python
> rng = random.Random(5)
> N, m, P = 100, 0.02, 0.8
> finals = []
> for _ in range(2000):
>     p = 0.1
>     for _ in range(300):
>         p = (1 - m) * p + m * P                              # migration
>         p = rng.binomialvariate(2 * N, p) / (2 * N)          # drift
>     finals.append(p)
> mean = sum(finals) / len(finals)
> var = sum((x - mean) ** 2 for x in finals) / len(finals)
> print(round(mean, 3), round(var, 4), round(var / (P * (1 - P)), 3))
> ```
> ```text
> 0.802 0.0182 0.114
> ```
> 4. **Reading.** Two migrants per generation keep the island's average on the continent's value, but at any moment the island typically differs by about ±0.13. Gene flow sets the mean; drift sets the scatter, and $Nm$ sets their balance.

## Common misconceptions

> [!warning] "Gene flow needs massive migration to matter"
> One migrant per generation holds $F_{ST}$ near 0.2 in the island model, whatever the deme size: a trickle of migrants is enough to keep populations sharing their alleles.[^hartl]

> [!warning] "Migration and gene flow are the same thing"
> Migrants that do not reproduce transfer no alleles, and gametes such as pollen transfer alleles without any individual moving.[^os19] Gene flow is measured in genes that enter the next generation.

> [!warning] "Gene flow always increases diversity"
> It raises diversity within the receiving population but erases differences between populations, and it can swamp locally adapted alleles when $m \ge s$ (Advanced).

> [!warning] "An $F_{ST}$ value gives the migration rate"
> The conversion $Nm = (1/F_{ST} - 1)/4$ holds only in the island model at equilibrium. A recent split without any migration produces the same $F_{ST}$ (Advanced).

## Exercises

> [!question] Exercise 1 (L2)
> An island starts at $p_0 = 0.2$, the continent is at $P = 0.6$, and $m = 0.05$. Give the island frequency after 10 generations and the number of generations needed to halve the gap.

> [!success]- Solution
> $p_{10} = 0.6 - 0.4 \times 0.95^{10} = 0.6 - 0.4 \times 0.599 = 0.360$. Halving time: $\ln 2 / [-\ln 0.95] = 13.5$ generations, close to $0.69/m = 13.9$. The approximation $0.69/m$ is good for small $m$.

> [!question] Exercise 2 (L2)
> Compute the equilibrium $F_{ST}$ of the island model for (a) $N = 1{,}000$, $m = 0.001$; (b) $N = 10$, $m = 0.1$; (c) $N = 1{,}000$, $m = 0.01$. What does the comparison of (a) and (b) show?

> [!success]- Solution
> (a) $Nm = 1$: $F_{ST} = 0.2$. (b) $Nm = 1$: $0.2$. (c) $Nm = 10$: $1/41 = 0.024$. A large deme with a tiny migration rate and a small deme with a high one are equally differentiated: drift scales with $1/N$, and the number of migrants $Nm$ is what counters it.

> [!question] Exercise 3 (L2)
> Two populations of equal size exchange 10% of their genes each generation; they start at $p_1 = 0.9$ and $p_2 = 0.1$. Give both frequencies after 5 generations.

> [!success]- Solution
> The mean stays 0.5; the difference $0.8$ is multiplied by $1 - 2m = 0.8$ each generation: $0.8 \times 0.8^5 = 0.262$. So $p_1 = 0.5 + 0.131 = 0.631$ and $p_2 = 0.369$. Iterating $p_1' = 0.9p_1 + 0.1p_2$, $p_2' = 0.9p_2 + 0.1p_1$ five times gives the same values.

> [!question] Exercise 4 (L3, Python)
> Using `island_model` and `fst` from the code above, check that equilibrium $F_{ST}$ depends on $N$ and $m$ only through $Nm$: compare $N = 25$, $m = 0.04$ with $N = 100$, $m = 0.01$, and with $N = 100$, $m = 0.04$.

> [!success]- Solution
> ```python
> rng = random.Random(11)
> for n_, m_ in ((25, 0.04), (100, 0.01), (100, 0.04)):
>     loci = [island_model(20, n_, m_, 300, rng) for _ in range(200)]
>     print(f"N={n_:3d} m={m_:.2f} Nm={n_ * m_:.0f} F_ST={fst(loci):.3f} theory={1 / (1 + 4 * n_ * m_):.3f}")
> ```
> ```text
> N= 25 m=0.04 Nm=1 F_ST=0.199 theory=0.200
> N=100 m=0.01 Nm=1 F_ST=0.196 theory=0.200
> N=100 m=0.04 Nm=4 F_ST=0.060 theory=0.059
> ```
> The first two cases differ fourfold in both $N$ and $m$ but give the same $F_{ST}$; raising $m$ at constant $N$ lowers it.

> [!question] Exercise 5 (L3, Python)
> Iterate the migration-selection recursion of the Advanced section for 2,000 generations from $q = 0$, for $(m, s) = (0.01, 0.1)$, $(0.05, 0.1)$ and $(0.1, 0.05)$, and compare with $\hat q = m/s$.

> [!success]- Solution
> ```python
> def island_selection(q0: float, m: float, s: float, generations: int) -> float:
>     q = q0
>     for _ in range(generations):
>         q = q * (1 - s) / (1 - s * q)          # haploid selection against a on the island
>         q = (1 - m) * q + m                    # migration from a continent fixed for a
>     return q
>
> for m_, s_ in ((0.01, 0.1), (0.05, 0.1), (0.1, 0.05)):
>     print(m_, s_, round(island_selection(0.0, m_, s_, 2000), 4))
> ```
> ```text
> 0.01 0.1 0.1
> 0.05 0.1 0.5
> 0.1 0.05 1.0
> ```
> The equilibria are $m/s = 0.1$ and $0.5$, exactly as the factorization predicts. With $m > s$ the continental allele takes over the island: gene flow swamps local adaptation.

> [!question] Exercise 6 (L3, Python)
> Invented allele frequencies at six loci in two source populations and in an admixed population:
> `p1 = [0.90, 0.20, 0.65, 0.10, 0.55, 0.30]`, `p2 = [0.30, 0.70, 0.15, 0.60, 0.05, 0.80]`, `p_adm = [0.72, 0.34, 0.50, 0.26, 0.41, 0.44]`. Estimate the admixture proportion $\alpha$ by least squares and give the fitted frequencies.

> [!success]- Solution
> Write $p_{\text{adm}} - p_2 = \alpha(p_1 - p_2)$; minimizing the squared residuals over loci gives $\hat\alpha = \sum (p_{\text{adm}} - p_2)(p_1 - p_2) / \sum (p_1 - p_2)^2$ ([[Least Squares]]).
> ```python
> p1 = [0.90, 0.20, 0.65, 0.10, 0.55, 0.30]
> p2 = [0.30, 0.70, 0.15, 0.60, 0.05, 0.80]
> padm = [0.72, 0.34, 0.50, 0.26, 0.41, 0.44]
> alpha = (sum((a - y) * (x - y) for x, y, a in zip(p1, p2, padm))
>          / sum((x - y) ** 2 for x, y in zip(p1, p2)))
> print(round(alpha, 3), [round(alpha * x + (1 - alpha) * y, 3) for x, y in zip(p1, p2)])
> ```
> ```text
> 0.706 [0.724, 0.347, 0.503, 0.247, 0.403, 0.447]
> ```
> About 71% of the admixed gene pool comes from source 1. Real methods use thousands of loci, account for sampling error in each frequency, and estimate proportions per individual ([[Ancestry Inference]]).

## Mastery checklist

- [ ] 1 Recognized: I can define gene flow and the migration rate $m$, and say that it homogenizes allele frequencies.
- [ ] 2 Understood: I can derive the continent-island solution and explain why the island-model equilibrium depends on $Nm$.
- [ ] 3 Practiced: I can simulate drift with migration, estimate $F_{ST}$ over loci and compare it with $1/(1 + 4Nm)$.
- [ ] 4 Applied: on real genotype data, I compared $F_{ST}$ between pairs of populations and interpreted it with the caveats of the island model.
- [ ] 5 Explained: I can teach migration-selection balance, isolation by distance, admixture and why $F_{ST}$ alone cannot separate recent divergence from ongoing gene flow.

## References

[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), treatment of migration (continent-island and island models, equilibrium between migration and drift, migration and selection) and of population subdivision.
[^futuyma]: [[Evolution (Futuyma)]], 5th ed. (2023), gene flow among the evolutionary processes, and its role in speciation (chapter numbers not verified).
[^os19]: [[Biology 2e (OpenStax)]], ch. 19 "The Evolution of Populations", section "Population Genetics" (gene flow).
[^wright]: [[Wright 1931 - Evolution in Mendelian Populations]], *Genetics* 16:97-159.
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], *Nature Genetics* 38(8):904-909.
