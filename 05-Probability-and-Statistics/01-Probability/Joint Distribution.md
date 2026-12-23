---
aliases:
  - Joint Probability Distribution
  - Joint PMF
  - Joint PDF
  - Marginal Distribution
  - Conditional Distribution
  - Bivariate Distribution
  - Loi jointe
tags:
  - type/concept
  - domain/statistics
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Random Variable]]"
  - "[[Probability Distribution]]"
  - "[[Conditional Probability]]"
  - "[[Independence (Probability)]]"
  - "[[Law of Total Probability]]"
  - "[[Bayes' Theorem]]"
  - "[[Probability Density Function]]"
  - "[[Multiple Integral]]"
related:
  - "[[Covariance]]"
  - "[[Multinomial Distribution]]"
  - "[[Linkage Disequilibrium]]"
  - "[[Haplotype]]"
  - "[[Haplotype Phasing]]"
  - "[[Genotype Likelihood]]"
  - "[[Beta-Binomial Model]]"
  - "[[Hidden Markov Model]]"
  - "[[Expectation-Maximization Algorithm]]"
  - "[[Conditional Expectation]]"
  - "[[Multivariate Normal Distribution]]"
  - "[[Mutual Information]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]]"
  - "[[Browning 2011 - Haplotype Phasing - Existing Methods and New Developments]]"
  - "[[Biological Sequence Analysis (Durbin)]]"
  - "[[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]]"
---

# Joint Distribution

> [!abstract]
> A joint distribution gives the probability of every combination of values of several random variables at once (the alleles at two loci, a genotype and the reads drawn from it), from which the distribution of each variable alone (marginal) and of one given the other (conditional) follow by summing and by dividing.

## Definition

For discrete random variables $X$ and $Y$, the **joint PMF** is $p_{X,Y}(x, y) = P(X = x, Y = y)$, non-negative and summing to 1 over all pairs. The **marginal** PMF of $X$ sums over $y$, and the **conditional** PMF of $Y$ given $X = x$ divides by it:

$$p_X(x) = \sum_y p_{X,Y}(x, y), \qquad p_{Y \mid X}(y \mid x) = \frac{p_{X,Y}(x, y)}{p_X(x)} \quad (p_X(x) > 0).$$

> [!tip] In plain words
> Picture a table with one row per value of $x$ and one column per value of $y$. Adding up a row gives the total chance of that $x$. Dividing its cells by this total gives the chances of $y$ once $x$ is known.

For continuous variables, a **joint density** $f_{X,Y}$ gives $P((X, Y) \in A) = \iint_A f_{X,Y}(x, y)\,dx\,dy$, with sums replaced by integrals. $X$ and $Y$ are **independent** if and only if the joint factorizes, $p_{X,Y}(x, y) = p_X(x)\,p_Y(y)$ for all $x, y$ (or $f_{X,Y} = f_X f_Y$).[^blitz7][^1805-7a][^6041]

## Why it matters

- **Alleles at two loci.** The frequencies of the four haplotypes `AB`, `Ab`, `aB`, `ab` form the joint distribution of the alleles carried at two loci on one chromosome; the allele frequencies are its marginals, and linkage disequilibrium is its departure from the product of the marginals ([[Linkage Disequilibrium]], [[Haplotype]]).[^hartl]
- **Hidden genotypes.** A genotype caller specifies a joint model of the unobserved genotype and the observed reads: a prior on genotypes times the probability of the reads given each genotype. The genotype posterior is a conditional of this joint, and the probability of the reads alone is a marginal ([[Genotype Likelihood]], [[Variant Calling]]).[^nielsen]
- **Unphased genotypes.** Genotyping and short reads usually report the two alleles at each site without saying which chromosome carries which: the haplotype pair is unobserved and must be summed over or inferred ([[Haplotype Phasing]]).[^browning]
- **Every probabilistic model is a joint distribution.** A hidden Markov model is the joint probability of a sequence and a path of hidden states; a phylogenetic likelihood sums a joint over unobserved ancestral bases ([[Hidden Markov Model]], [[Felsenstein Pruning Algorithm]]).[^durbin3][^f81]

## Core (L2)

### The joint table and its margins

Invented haplotype frequencies at two biallelic loci, with the marginals in the margins (hence the name):

| | `B` | `b` | locus 1 marginal |
|---|---:|---:|---:|
| `A` | 0.40 | 0.10 | $P(A) = 0.50$ |
| `a` | 0.20 | 0.30 | $P(a) = 0.50$ |
| locus 2 marginal | $P(B) = 0.60$ | $P(b) = 0.40$ | 1 |

- **Marginalize: sum out.** $P(B) = 0.40 + 0.20 = 0.60$: the [[Law of Total Probability]] applied over the alleles at the other locus.
- **Condition: slice and renormalize.** $P(B \mid A) = 0.40/0.50 = 0.8$ but $P(B \mid a) = 0.20/0.50 = 0.4$. Each conditional is a full distribution (0.8 and 0.2 sum to 1).
- **Check independence on every cell.** $P(A)P(B) = 0.30 \ne 0.40$, so the loci are dependent, with $D = P(AB) - P(A)P(B) = 0.10$.[^hartl] One cell suffices to prove dependence; independence needs all four (for a $2 \times 2$ table, one cell and the margins determine the others).
- **Rebuild with the chain rule.** $p_{X,Y}(x, y) = p_X(x)\,p_{Y\mid X}(y \mid x)$: the joint is a marginal times a conditional, in either order ([[Conditional Probability]]). Models are usually written this way, from causes to observations.

The marginals do not determine the joint: the table with every cell equal to the product of the margins (0.30, 0.20, 0.20, 0.20) has the same allele frequencies and no disequilibrium. How the dependence between the two loci arises through recombination is in [[Independence (Probability)]].

### Discrete, continuous and mixed

For two continuous variables, region probabilities are double integrals of the joint density ([[Multiple Integral]]); the probability that one exponential waiting time ends before another is an example ([[Exponential Distribution]]). Many biological models mix both kinds: a continuous allele frequency $p$ with a density $f(p)$, and a discrete read count $K$ given $p$, binomial. Their joint is $f(p)\,P(K = k \mid p)$; the marginal of $K$ integrates $p$ out, $P(K = k) = \int_0^1 f(p)\,P(K = k \mid p)\,dp$, and the conditional of $p$ given $K = k$ is the posterior ([[Beta Distribution]], [[Beta-Binomial Model]], Exercise 4).

### Expectations of functions of two variables

$E[g(X, Y)] = \sum_x \sum_y g(x, y)\,p_{X,Y}(x, y)$ (two-dimensional LOTUS), with a double integral in the continuous case.[^blitz7] With $g(x, y) = xy$ it gives $E[XY]$, the ingredient of the [[Covariance]].

## Advanced (L3)

### Marginalizing over unobserved genotypes

At a biallelic site, let individual $i$ have unobserved genotype $G_i \in \{0, 1, 2\}$ (copies of the alternative allele) and observed reads $R_i$. With a Hardy-Weinberg prior given the population frequency $q$ ([[Hardy-Weinberg Equilibrium]]) and reads independent given the genotype, the model is a joint distribution built from conditionals:

```mermaid
flowchart LR
    Q["allele frequency q"] --> G1["genotype G₁<br/>(unobserved)"] --> R1["reads R₁"]
    Q --> G2["genotype G₂<br/>(unobserved)"] --> R2["reads R₂"]
    Q --> Gn["… genotype G_n"] --> Rn["reads R_n"]
```

$$P(R_1, \dots, R_n \mid q) = \prod_{i=1}^{n} \sum_{g=0}^{2} P(G_i = g \mid q)\,P(R_i \mid G_i = g).$$

> [!tip] In plain words
> For one person, the genotype $g$ is hidden, so add over the three possibilities, 0, 1 or 2 copies: how likely it is, times how well it explains the reads. Then multiply over the $n$ people (Π), who are independent once $q$ is given.

Each factor marginalizes one hidden genotype; maximizing over $q$ estimates the allele frequency without calling any genotype, and conditioning on the reads gives each individual's genotype posterior.[^nielsen] At low depth, calling genotypes first and counting alleles afterwards throws away the uncertainty of each call (Exercise 5).

### Joint models and the cost of marginalizing

Writing a joint as a product of small conditionals (the chain rule) is how [[Hidden Markov Model|hidden Markov models]], phylogenetic models and pedigrees are specified. Marginalizing naively means summing over every combination of hidden values: $3^n$ genotype combinations in a pedigree of $n$ people, $K^L$ state paths in an HMM with $K$ states over $L$ positions, $4^{m}$ assignments of bases to $m$ ancestral nodes of a tree. Dynamic programming exploits the factorization to do these sums in polynomial time: the forward algorithm for HMMs and the pruning algorithm for trees.[^durbin3][^f81]

### Independence of random variables

$X$ and $Y$ are independent when **every** event about $X$ is independent of every event about $Y$, which for the joint means factorization in every cell. Then $E[g(X)h(Y)] = E[g(X)]\,E[h(Y)]$ for all functions $g, h$.[^blitz7] A zero [[Covariance]] is much weaker: it only says that $E[XY] = E[X]E[Y]$. Quantifying how far a joint is from the product of its marginals is the job of [[Mutual Information]].

## Frontier (M1)

**Phasing and imputation as marginalization over haplotypes.** A double heterozygote `AaBb` comes from `AB/ab` or `Ab/aB`; its probability is the sum of both, and the haplotype frequencies themselves can be estimated from unphased genotypes by alternating between computing phase posteriors and re-counting haplotypes, an instance of the [[Expectation-Maximization Algorithm]] (Exercise 6). Statistical phasing methods scale this idea to many linked sites and large samples, using the shared haplotypes of the population; experimental phasing and family data are the alternatives ([[Haplotype Phasing]], [[Genotype Imputation]]).[^browning]

## Mathematical representation

- **Joint CDF.** $F_{X,Y}(x, y) = P(X \le x, Y \le y)$; for densities, $f_{X,Y} = \partial^2 F_{X,Y}/\partial x\,\partial y$.[^blitz7]
- **Marginals and conditionals (continuous).** $f_X(x) = \int f_{X,Y}(x, y)\,dy$ and $f_{Y\mid X}(y \mid x) = f_{X,Y}(x, y)/f_X(x)$, which integrates to 1 in $y$ for each $x$.
- **Bayes' rule for random variables.** $p_{X\mid Y}(x \mid y) = \dfrac{p_{Y\mid X}(y \mid x)\,p_X(x)}{\sum_{x'} p_{Y\mid X}(y \mid x')\,p_X(x')}$, also with densities, or mixed (continuous $X$, discrete $Y$) as in the beta posterior ([[Bayes' Theorem]]).
- **Factorization criterion.** If $f_{X,Y}(x, y) = g(x)\,h(y)$ on a product region (a rectangle), then $X$ and $Y$ are independent; on a non-rectangular support, such as $0 < y < x < 1$, they never are (Exercise 2).
- **Several variables.** For $(X_1, \dots, X_n)$, $p(x_1, \dots, x_n) = p(x_1)\,p(x_2 \mid x_1)\cdots p(x_n \mid x_1, \dots, x_{n-1})$, and marginalizing a subset sums over all the others. The [[Multinomial Distribution]] is the joint PMF of category counts.

## Computational representation

A discrete joint is a dictionary keyed by tuples or a 2D array: marginals are sums along an axis, conditionals are rows divided by their sum.

```python
from itertools import product

# Haplotype frequencies at two biallelic loci (invented): the joint distribution of the two alleles on a chromosome
hap = {("A", "B"): 0.40, ("A", "b"): 0.10, ("a", "B"): 0.20, ("a", "b"): 0.30}


def marginal(joint: dict, axis: int) -> dict:
    """Sum the joint probabilities over the other variable."""
    out = {}
    for key, p in joint.items():
        out[key[axis]] = out.get(key[axis], 0.0) + p
    return out


def conditional(joint: dict, given_axis: int, value: str) -> dict:
    """Keep the entries where one variable equals `value`, then renormalize."""
    kept = {k: p for k, p in joint.items() if k[given_axis] == value}
    total = sum(kept.values())
    return {k[1 - given_axis]: round(p / total, 4) for k, p in kept.items()}


m1, m2 = marginal(hap, 0), marginal(hap, 1)
print("locus 1:", {k: round(v, 4) for k, v in m1.items()}, "| locus 2:", {k: round(v, 4) for k, v in m2.items()})
print("locus 2 given A:", conditional(hap, 0, "A"), "| given a:", conditional(hap, 0, "a"))
print(f"D = P(A, B) - P(A)P(B) = {hap[('A', 'B')] - m1['A'] * m2['B']:.2f}")

import numpy as np
J = np.array([[0.40, 0.10], [0.20, 0.30]])         # rows: A, a; columns: B, b
print("row sums", J.sum(axis=1), "| column sums", J.sum(axis=0), "| P(B | row)", (J / J.sum(axis=1, keepdims=True))[:, 0])
print("equal to the product of its marginals?", np.allclose(J, np.outer(J.sum(axis=1), J.sum(axis=0))))
```

```text
locus 1: {'A': 0.5, 'a': 0.5} | locus 2: {'B': 0.6, 'b': 0.4}
locus 2 given A: {'B': 0.8, 'b': 0.2} | given a: {'B': 0.4, 'b': 0.6}
D = P(A, B) - P(A)P(B) = 0.10
row sums [0.5 0.5] | column sums [0.6 0.4] | P(B | row) [0.8 0.4]
equal to the product of its marginals? False
```

## Worked example

> [!example] From haplotypes to two-locus genotypes, and back to phase
> Under random union of gametes, an individual carries two haplotypes drawn independently from the table above.[^hartl] Continuing the code:
>
> ```python
> geno = {}
> for h1, h2 in product(hap, repeat=2):              # two haplotypes drawn independently (random union of gametes)
>     g = ("".join(sorted(h1[0] + h2[0])), "".join(sorted(h1[1] + h2[1])))   # e.g. ("Aa", "Bb")
>     geno[g] = geno.get(g, 0.0) + hap[h1] * hap[h2]
> print("   " + "  ".join(f"{g2:<6}" for g2 in ("BB", "Bb", "bb")) + " | locus 1")
> for g1 in ("AA", "Aa", "aa"):
>     row = [geno.get((g1, g2), 0.0) for g2 in ("BB", "Bb", "bb")]
>     print(g1, "  ".join(f"{p:.4f}" for p in row), f"| {sum(row):.4f}")
> print("Σ ", "  ".join(f"{sum(geno.get((g1, g2), 0.0) for g1 in ('AA', 'Aa', 'aa')):.4f}" for g2 in ("BB", "Bb", "bb")))
> coupling, repulsion = 2 * hap[("A", "B")] * hap[("a", "b")], 2 * hap[("A", "b")] * hap[("a", "B")]
> print(f"P(AaBb) = {geno[('Aa', 'Bb')]:.2f} = {coupling:.2f} (AB/ab) + {repulsion:.2f} (Ab/aB) | P(AB/ab | AaBb) = {coupling / geno[('Aa', 'Bb')]:.4f}")
> ```
>
> ```text
>    BB      Bb      bb     | locus 1
> AA 0.1600  0.0800  0.0100 | 0.2500
> Aa 0.1600  0.2800  0.0600 | 0.5000
> aa 0.0400  0.1200  0.0900 | 0.2500
> Σ  0.3600  0.4800  0.1600
> P(AaBb) = 0.28 = 0.24 (AB/ab) + 0.04 (Ab/aB) | P(AB/ab | AaBb) = 0.8571
> ```
>
> 1. **A joint of joints.** The 16 ordered haplotype pairs collapse into a $3 \times 3$ table of unphased two-locus genotypes, a new joint distribution.
> 2. **Marginals.** Row sums are $0.25, 0.50, 0.25 = (P(A)^2, 2P(A)P(a), P(a)^2)$ and column sums $0.36, 0.48, 0.16$: each locus alone is in Hardy-Weinberg proportions, although the table is not the product of its margins ($0.28 \ne 0.5 \times 0.48$).
> 3. **The hidden phase.** The double heterozygote `AaBb` (0.28) sums two phases, $2P(AB)P(ab) = 0.24$ and $2P(Ab)P(aB) = 0.04$. Conditioning on the observed genotype gives $P(\text{AB/ab} \mid \text{AaBb}) = 0.24/0.28 = 0.857$: linkage disequilibrium makes one phase much more likely. Without disequilibrium both phases would be equally likely (Exercise 3).

## Common misconceptions

> [!warning] "The marginals determine the joint"
> Two loci with allele frequencies 0.5 and 0.6 can have any $D$ compatible with the margins (here from $-0.20$ to $+0.20$). Allele frequencies estimated separately say nothing about haplotypes; the joint must be measured or modelled.

> [!warning] "A conditional distribution is a slice of the table"
> A slice must be divided by its total. The row `A` of the haplotype table (0.40, 0.10) is $P(A, \cdot)$; $P(\cdot \mid A)$ is (0.8, 0.2). Forgetting to renormalize gives "probabilities" that do not sum to 1, a frequent bug when slicing arrays.

> [!warning] "Marginalizing and conditioning are the same operation"
> Marginalizing a hidden genotype averages over its values, weighted by their probabilities; conditioning on an observed genotype fixes it. Plugging in the most likely genotype as if observed (calling, then counting) is neither, and it biases estimates when calls are uncertain (Exercise 5).

## Exercises

> [!question] Exercise 1 (L2)
> Invented haplotype frequencies are `AB` 0.30, `Ab` 0.20, `aB` 0.10, `ab` 0.40. Give both marginals, $P(B \mid A)$, $P(B \mid a)$ and $D$. Are the loci independent?

> [!success]- Solution
> $P(A) = 0.5$, $P(a) = 0.5$, $P(B) = 0.4$, $P(b) = 0.6$. $P(B \mid A) = 0.30/0.50 = 0.6$ and $P(B \mid a) = 0.10/0.50 = 0.2$. $D = 0.30 - 0.5 \times 0.4 = 0.10$: dependent, since knowing the allele at locus 1 changes the distribution at locus 2.

> [!question] Exercise 2 (L2)
> Two enzymes cut a DNA fragment of length 1 at independent uniform positions; let $X$ be the rightmost cut and $Y$ the leftmost. Their joint density is $f(x, y) = 2$ on $0 < y < x < 1$. Find both marginals, the conditional of $Y$ given $X = x$, and decide whether $X$ and $Y$ are independent.

> [!success]- Solution
> $f_X(x) = \int_0^x 2\,dy = 2x$ and $f_Y(y) = \int_y^1 2\,dx = 2(1-y)$: $\mathrm{Beta}(2, 1)$ and $\mathrm{Beta}(1, 2)$, the order statistics of two uniforms ([[Beta Distribution]]). $f_{Y\mid X}(y \mid x) = 2/(2x) = 1/x$ on $(0, x)$: given the right cut, the left one is uniform to its left. Not independent: $f_X f_Y = 4x(1-y) \ne 2$, and the support is a triangle, not a rectangle (if $X = 0.1$, $Y$ cannot be 0.5).

> [!question] Exercise 3 (L2)
> With allele frequencies $P(A) = 0.5$ and $P(B) = 0.6$ and no linkage disequilibrium, compute the haplotype frequencies and $P(\text{AB/ab} \mid \text{AaBb})$. Why is phasing harder for loci in equilibrium?

> [!success]- Solution
> $D = 0$ gives the product table: $P(AB) = 0.30$, $P(Ab) = 0.20$, $P(aB) = 0.30$, $P(ab) = 0.20$. Coupling $2 \times 0.30 \times 0.20 = 0.12$, repulsion $2 \times 0.20 \times 0.30 = 0.12$, so the posterior is exactly 1/2. With $D = 0$ the population carries no information about phase; statistical phasing relies on disequilibrium between nearby sites, and loci in equilibrium need reads spanning both sites or family data.

> [!question] Exercise 4 (L3)
> Let $p \sim \mathrm{Beta}(a, b)$ and $K \mid p \sim \mathrm{Bin}(n, p)$. Write the joint of $(p, K)$, derive the marginal PMF of $K$ and the conditional of $p$ given $K = k$. Evaluate the marginal for $a = b = 1$.

> [!success]- Solution
> Joint: $f(p, k) = \dfrac{p^{a-1}(1-p)^{b-1}}{B(a,b)}\binom{n}{k}p^k(1-p)^{n-k}$. Integrating $p$ out with the beta integral: $P(K = k) = \binom{n}{k}\dfrac{B(a + k, b + n - k)}{B(a, b)}$ ([[Beta-Binomial Model]]). Dividing the joint by it: $p \mid K = k \sim \mathrm{Beta}(a + k, b + n - k)$. For $a = b = 1$, $B(1 + k, 1 + n - k) = \frac{k!\,(n-k)!}{(n+1)!}$ and $B(1, 1) = 1$, so $P(K = k) = \frac{1}{n+1}$ for every $k$: if the frequency is uniformly unknown, every count from 0 to $n$ is equally likely.

> [!question] Exercise 5 (L3, Python)
> Eight individuals are sequenced at low depth at one site (invented counts of alternative reads over depth below), with a per-read error rate of 1 %. Estimate the allele frequency $q$ by maximizing the marginal likelihood over unobserved genotypes, compare with "call each genotype, then count", and give the genotype posteriors of two ambiguous individuals.

> [!success]- Solution
> ```python
> import math
> from math import comb
>
> reads = [(0, 4), (1, 3), (2, 5), (0, 2), (3, 3), (1, 6), (0, 5), (4, 7)]   # invented (alternative reads, depth)
> eps = 0.01                                         # per-read error rate
> p_alt = {0: eps, 1: 0.5, 2: 1 - eps}               # P(alternative read | number of alternative alleles g)
>
>
> def read_lik(k: int, n: int, g: int) -> float:
>     return comb(n, k) * p_alt[g] ** k * (1 - p_alt[g]) ** (n - k)
>
>
> def log_lik(q: float) -> float:
>     """log P(all reads | q): for each individual, sum over its unobserved genotype (Hardy-Weinberg prior)."""
>     prior = {0: (1 - q) ** 2, 1: 2 * q * (1 - q), 2: q * q}
>     return sum(math.log(sum(prior[g] * read_lik(k, n, g) for g in prior)) for k, n in reads)
>
>
> q_hat = max((i / 1000 for i in range(1, 1000)), key=log_lik)
> calls = [max((0, 1, 2), key=lambda g: read_lik(k, n, g)) for k, n in reads]
> print(f"marginal-likelihood estimate q = {q_hat:.3f} | called genotypes {calls} -> q = {sum(calls) / (2 * len(calls)):.3f}")
> prior = {0: (1 - q_hat) ** 2, 1: 2 * q_hat * (1 - q_hat), 2: q_hat**2}
> for k, n in [(0, 2), (1, 6)]:
>     joint = {g: prior[g] * read_lik(k, n, g) for g in prior}      # P(G = g, reads)
>     tot = sum(joint.values())
>     print(f"reads {k}/{n}: P(G | reads) =", {g: round(p / tot, 3) for g, p in joint.items()})
> ```
>
> ```text
> marginal-likelihood estimate q = 0.347 | called genotypes [0, 1, 1, 0, 2, 1, 0, 1] -> q = 0.375
> reads 0/2: P(G | reads) = {0: 0.787, 1: 0.213, 2: 0.0}
> reads 1/6: P(G | reads) = {0: 0.364, 1: 0.636, 2: 0.0}
> ```
>
> The individual with 0 alternative reads out of 2 is called homozygous, yet has a 21 % posterior probability of being heterozygous (a heterozygote shows no alternative read in 2 reads with probability 1/4); the one with 1 of 6 is called heterozygous with only 64 % support. Calling discards these weights, and the two estimates of $q$ differ (0.347 against 0.375). With so few individuals neither is precise; the point is that the marginal likelihood uses every read with its uncertainty.

> [!question] Exercise 6 (M1, Python)
> Continuing the code of the worked example, simulate 400 individuals from the haplotype table, keep only their unphased genotypes, and estimate the four haplotype frequencies by EM: the E-step splits each double heterozygote between its two phases according to the current frequencies; the M-step re-counts haplotypes.

> [!success]- Solution
> ```python
> import random
>
> rng = random.Random(6)
> haps = list(hap)
> N = 400
> counts = {}
> for _ in range(N):
>     h1, h2 = rng.choices(haps, weights=[hap[h] for h in haps], k=2)
>     g = ("".join(sorted(h1[0] + h2[0])), "".join(sorted(h1[1] + h2[1])))
>     counts[g] = counts.get(g, 0) + 1
>
>
> def em_haplotypes(counts: dict, n_iter: int = 50) -> dict:
>     """EM estimate of two-locus haplotype frequencies from unphased genotype counts."""
>     freq = {h: 0.25 for h in haps}
>     n = sum(counts.values())
>     for _ in range(n_iter):
>         hc = {h: 0.0 for h in haps}                 # expected haplotype counts
>         for (g1, g2), c in counts.items():
>             if g1 == "Aa" and g2 == "Bb":           # phase unknown: AB/ab or Ab/aB
>                 w = freq[("A", "B")] * freq[("a", "b")]
>                 w = w / (w + freq[("A", "b")] * freq[("a", "B")])            # E-step: P(AB/ab | AaBb)
>                 for h, x in ((("A", "B"), w), (("a", "b"), w), (("A", "b"), 1 - w), (("a", "B"), 1 - w)):
>                     hc[h] += c * x
>             else:                                   # at most one heterozygous locus: haplotypes determined
>                 if g1[0] == g1[1]:
>                     pair = [(g1[0], g2[0]), (g1[0], g2[1])]
>                 else:
>                     pair = [(g1[0], g2[0]), (g1[1], g2[1])]
>                 for h in pair:
>                     hc[h] += c
>         freq = {h: hc[h] / (2 * n) for h in haps}   # M-step: haplotype counts / number of chromosomes
>     return freq
>
>
> print("double heterozygotes:", counts.get(("Aa", "Bb"), 0), "of", N)
> print("EM estimates:", {"".join(h): round(p, 3) for h, p in em_haplotypes(counts).items()})
> ```
>
> ```text
> double heterozygotes: 113 of 400
> EM estimates: {'AB': 0.399, 'Ab': 0.112, 'aB': 0.217, 'ab': 0.272}
> ```
>
> The estimates are close to the true 0.40, 0.10, 0.20, 0.30, within the sampling noise of 800 chromosomes, although the phase of 113 individuals was never observed. Each E-step is a conditional of the joint (phase given genotype); each M-step re-estimates the joint from the completed counts. A genotype with at most one heterozygous locus fixes its haplotypes, which is why the sorted alleles can be paired directly.

## Mastery checklist

- [ ] 1 Recognized: I can define a joint PMF or density, its marginals and conditionals, and the factorization criterion for independence.
- [ ] 2 Understood: I can explain why the marginals do not determine the joint, how haplotype frequencies relate to allele frequencies and $D$, and why a genotype caller is a joint model of genotypes and reads.
- [ ] 3 Practiced: I can compute marginals, conditionals and phase posteriors from tables and densities by hand and with dictionaries or NumPy arrays.
- [ ] 4 Applied: I estimated an allele frequency or haplotype frequencies from real genotype or read data while marginalizing over what was not observed.
- [ ] 5 Explained: I can teach how marginalizing differs from conditioning and from plugging in a best guess, and why dynamic programming is needed to marginalize hidden variables in HMMs, trees and pedigrees.

## References

[^blitz7]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 7 "Joint Distributions" (joint, marginal and conditional distributions, discrete, continuous and mixed; independence of random variables; two-dimensional LOTUS).
[^1805-7a]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Reading 7a "Joint Distributions, Independence".
[^6041]: [[MIT 6.041SC - Probabilistic Systems Analysis and Applied Probability]], joint distributions of discrete and continuous random variables.
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed., material on random mating and linkage disequilibrium (haplotype frequencies, $D$, genotype frequencies from the union of gametes).
[^nielsen]: [[Nielsen 2011 - Genotype and SNP Calling from Next-Generation Sequencing Data]], *Nat Rev Genet* 12:443-451: genotype likelihoods from reads combined with priors into probabilistic genotype calls, especially at low coverage.
[^browning]: [[Browning 2011 - Haplotype Phasing - Existing Methods and New Developments]], *Nat Rev Genet* 12:703-714: experimental, family-based and population-based statistical approaches to phase.
[^durbin3]: [[Biological Sequence Analysis (Durbin)]], ch. 3 "Markov chains and hidden Markov models" (joint probability of a sequence and a state path; the forward algorithm).
[^f81]: [[Felsenstein 1981 - Evolutionary Trees from DNA Sequences]], *J Mol Evol* 17(6):368-376: likelihood of a site computed recursively from the tips to the root, summing over ancestral bases.
