---
aliases:
  - JC69
  - Jukes-Cantor Distance
  - Jukes-Cantor Correction
  - Modèle de Jukes-Cantor
tags:
  - type/concept
  - domain/bioinformatics
  - domain/statistics
  - domain/mathematics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Nucleotide Substitution Model]]"
  - "[[Evolutionary Distance]]"
  - "[[Markov Chain]]"
  - "[[Logarithm]]"
  - "[[Maximum Likelihood Estimation]]"
related:
  - "[[Kimura Two-Parameter Model]]"
  - "[[Molecular Evolution]]"
  - "[[Matrix Exponential]]"
  - "[[Among-Site Rate Variation]]"
  - "[[UPGMA]]"
  - "[[Neighbor Joining]]"
  - "[[General Time-Reversible Model]]"
projects:
  - "[[08-phylogenetic-engine]]"
  - "[[bio-algorithms]]"
sources:
  - "[[Jukes 1969 - Evolution of Protein Molecules]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
---

# Jukes-Cantor Model

> [!abstract]
> The Jukes-Cantor model (JC69) assumes that every base changes to each of the three others at the same rate; from that single assumption follow closed-form substitution probabilities and the correction $d = -\tfrac34\ln(1 - \tfrac43 p)$, which turns the observed proportion of differences into substitutions per site.

## Definition

The **Jukes-Cantor model** (JC69) is the [[Nucleotide Substitution Model]] in which each nucleotide is replaced by each of the other three at the same rate $\alpha$, so that the stationary base frequencies are all $1/4$.[^jc69][^yang] Under it, two sequences that differ at a proportion $p$ of sites are separated by an estimated

$$\hat d = -\tfrac34 \ln\!\left(1 - \tfrac43 \hat p\right)$$

substitutions per site, the **Jukes-Cantor distance**.[^yang][^fels]

> [!tip] In plain words
> Correct the observed difference upward, because several changes at one site show as one or none. At 10 % of differences the estimate is 0.107, hardly more; at 50 % it is 0.82. The logarithm makes the correction explode near 75 %.

## Why it matters

- **The first correction for multiple hits.** It is the simplest way to turn p-distances into additive distances for [[UPGMA]] and [[Neighbor Joining]] ([[Evolutionary Distance]]).[^yang]
- **Building block.** Synonymous and nonsynonymous distances in $d_N/d_S$ counting methods apply the JC formula to each class of sites ([[Molecular Evolution]]).[^yang]
- **Reference model.** Every richer model reduces to JC69 when its extra parameters are fixed (K80 with $\kappa = 1$, F81 with uniform frequencies), so JC69 is the baseline of [[Substitution Model Selection]].[^yang]
- **Lab use.** [[08-phylogenetic-engine]] and [[bio-algorithms]] implement it as their first corrected distance.

## Core (L2)

### The rate matrix

With bases ordered A, C, G, T:

$$Q = \begin{pmatrix} -3\alpha & \alpha & \alpha & \alpha \\ \alpha & -3\alpha & \alpha & \alpha \\ \alpha & \alpha & -3\alpha & \alpha \\ \alpha & \alpha & \alpha & -3\alpha \end{pmatrix} = \alpha(J - 4I),$$

where $J$ is the all-ones matrix. Each base leaves at total rate $3\alpha$; by symmetry $\pi = (\tfrac14, \tfrac14, \tfrac14, \tfrac14)$, and the model is reversible.[^yang]

> [!tip] In plain words
> Each row is a starting base and each column an arriving base: every change happens at the same rate $\alpha$. The diagonal is negative so that each row adds up to zero: whatever leaves one base arrives at another.

### Derivation 1: one differential equation

Let $P_0(t)$ be the probability that a site starting as A is A at time $t$. In $[t, t + \mathrm{d}t]$, an A leaves with probability $3\alpha\,\mathrm{d}t$, and a non-A becomes A with probability $\alpha\,\mathrm{d}t$ (one specific target among three). So

$$P_0(t + \mathrm{d}t) = P_0(t)(1 - 3\alpha\,\mathrm{d}t) + (1 - P_0(t))\,\alpha\,\mathrm{d}t \;\Rightarrow\; P_0'(t) = \alpha - 4\alpha P_0(t).$$

> [!tip] In plain words
> To be A a moment later, the site either was A and stayed, or was another base and became A. Add up the two cases. Keeping only the change per unit of time gives $P_0'$, the speed at which the chance of A moves.

With $P_0(0) = 1$, the solution is

$$P_0(t) = \tfrac14 + \tfrac34 e^{-4\alpha t}, \qquad P_1(t) = \tfrac13(1 - P_0(t)) = \tfrac14 - \tfrac14 e^{-4\alpha t},$$

where $P_1$ is the probability of ending on one given other base, equal for the three by symmetry.[^yang]

> [!tip] In plain words
> The chance of finding the starting base again goes from 1 down toward one quarter, and the chance of each other base rises from 0 toward one quarter. In the long run the starting base is forgotten, and all four are equally likely.

### Derivation 2: the matrix exponential

Since $J^2 = 4J$, $J^k = 4^{k-1}J$ for $k \ge 1$, and $e^{\alpha J t} = I + \tfrac{e^{4\alpha t} - 1}{4}J$. Because $I$ and $J$ commute, $e^{Qt} = e^{-4\alpha t}\,e^{\alpha J t}$:

$$P(t) = e^{Qt} = e^{-4\alpha t} I + \left(1 - e^{-4\alpha t}\right)\tfrac14 J,$$

the same result, checked against `scipy.linalg.expm` below ([[Matrix Exponential]]).

> [!tip] In plain words
> The whole table of chances is a mix of two tables: $I$, where nothing has changed, and $\tfrac14 J$, where all bases are equally likely. The first fades with time and the second takes over; the two weights always add up to 1.

### In units of substitutions per site

A branch of time $t$ carries $d = 3\alpha t$ expected substitutions per site, so in terms of the branch length,

$$P_0 = \tfrac14 + \tfrac34 e^{-4d/3}, \qquad P(\text{change}) = 3P_1 = \tfrac34\left(1 - e^{-4d/3}\right).$$

> [!tip] In plain words
> The same curves, with time replaced by the average number $d$ of changes per site. With $d = 0.1$, a site shows a different base in about 9.4 % of cases, a little less than 10 %, because some changes fall on the same site.

![[jc69-transition-probabilities.svg]]

*All curves level off at the uniform distribution: after many substitutions, the starting base is forgotten.*

### From two sequences to a distance

Two sequences separated by a path of total length $d$ (both lineages added) differ at a site with probability $p = \tfrac34(1 - e^{-4d/3})$: by reversibility, the path behaves like one branch of length $d$ ([[Tree Rooting#Mathematical representation]]). The same expression follows from counting Poisson hits ([[Evolutionary Distance#How much is hidden: counting hits]]). Solving for $d$ and replacing $p$ by the observed $\hat p$:

$$\hat d = -\tfrac34 \ln\!\left(1 - \tfrac43 \hat p\right), \qquad 0 \le \hat p < \tfrac34.$$

> [!tip] In plain words
> The previous curve read backward: from the share of differing sites to the number of changes. At 75 % or more there is no answer, because that is the level where two random sequences, with equal base frequencies, would already be.

| $\hat p$ | 0.01 | 0.1 | 0.3 | 0.5 | 0.7 | 0.74 |
|---|---:|---:|---:|---:|---:|---:|
| $\hat d$ | 0.0101 | 0.1073 | 0.3831 | 0.824 | 2.031 | 3.238 |

For small $\hat p$, $\hat d \approx \hat p$; near $3/4$ the correction explodes, and for $\hat p \ge 3/4$ it is undefined.[^yang]

### Assumptions, and what breaks them

| Assumption | Real data | Model that relaxes it |
|---|---|---|
| All substitution types at the same rate | transitions more frequent than transversions | [[Kimura Two-Parameter Model]] |
| Equal base frequencies | GC-rich or AT-rich genomes | F81, HKY85 ([[Nucleotide Substitution Model]]) |
| Same rate at every site | conserved and variable sites | [[Among-Site Rate Variation]] |
| Independent sites, constant process | codon structure, composition shifts | codon and non-stationary models |

When an assumption fails, the JC distance is still computable but biased, typically too small for distant pairs.[^yang][^fels]

## Advanced (L3)

- **It is the maximum likelihood estimate.** For two sequences of $n$ sites with $k$ differences, each identical site has probability $\tfrac14 P_0(d)$ and each differing site $\tfrac14 P_1(d)$; the log-likelihood depends on the data only through $k$, is maximized where $1 - P_0(d) = k/n$, and therefore $\hat d_{\text{ML}}$ is the JC distance (Exercise 4, numerical check below).[^yang]
- **Its uncertainty grows fast.** By the delta method, $\operatorname{Var}(\hat d) \approx \hat p(1 - \hat p)/[n(1 - 4\hat p/3)^2]$ ([[Molecular Evolution#Mathematical representation]]): the denominator vanishes at saturation.[^yang]
- **Rate variation.** If site rates follow a gamma distribution with shape $a$ and mean 1, averaging $e^{-4dr/3}$ over rates gives the JC+Γ distance $\hat d = \tfrac34 a\left[(1 - \tfrac43\hat p)^{-1/a} - 1\right]$, larger than the JC distance for the same $\hat p$ (Exercise 5).
- **Other alphabets.** The same algebra with $c$ states gives $\hat d = -\tfrac{c - 1}{c}\ln\!\left(1 - \tfrac{c}{c - 1}\hat p\right)$; for proteins ($c = 20$) this is a JC-type amino acid distance, and $c \to \infty$ gives the Poisson correction ([[Protein Substitution Model]], Exercise 6).

## Mathematical representation

- **Model**: states $\{A, C, G, T\}$, $Q = \alpha(J - 4I)$, $\pi_i = \tfrac14$, branch length $d = 3\alpha t$.
- **Transition probabilities**: $P_{ii}(d) = \tfrac14 + \tfrac34 e^{-4d/3}$, $P_{ij}(d) = \tfrac14 - \tfrac14 e^{-4d/3}$ ($i \ne j$); eigenvalues of $Q$: $0$ (once) and $-4\alpha$ (three times).
- **Two sequences**: $p(d) = \tfrac34(1 - e^{-4d/3})$; $\hat d = -\tfrac34\ln(1 - \tfrac43\hat p)$ for $\hat p < \tfrac34$.
- **Likelihood**: $\ell(d) = n\ln\tfrac14 + (n - k)\ln P_{ii}(d) + k\ln P_{ij}(d)$.
- **JC+Γ**: $p(d) = \tfrac34\left[1 - (1 + \tfrac{4d}{3a})^{-a}\right]$, inverted as above.

## Computational representation

The closed form against the matrix exponential, then the distance function:

```python
import numpy as np
from math import exp, log
from scipy.linalg import expm

def jc_rate_matrix(alpha: float) -> np.ndarray:
    """JC69: every off-diagonal rate alpha, diagonal -3 alpha."""
    return alpha * (np.ones((4, 4)) - 4 * np.eye(4))

def jc_p_matrix(alpha: float, t: float) -> np.ndarray:
    """Closed form e^{Qt} = e^{-4 alpha t} I + (1 - e^{-4 alpha t}) J/4, J the all-ones matrix."""
    e = exp(-4 * alpha * t)
    return e * np.eye(4) + (1 - e) * np.ones((4, 4)) / 4

ALPHA = 1 / 3          # scaled model: 3 alpha = 1 expected substitution per unit time
for t in (0.05, 0.5, 2.0):
    P = jc_p_matrix(ALPHA, t)
    print(t, P[0].round(4), "matches expm:", np.abs(P - expm(jc_rate_matrix(ALPHA) * t)).max() < 1e-12)

def jc_distance(p: float) -> float:
    """JC69 distance (substitutions per site) from the proportion p of differing sites."""
    if not 0 <= p < 0.75:
        raise ValueError("p must be in [0, 0.75): the sequences are saturated")
    return -0.75 * log(1 - 4 * p / 3)

for p in (0.01, 0.1, 0.3, 0.5, 0.7, 0.74):
    print(p, round(jc_distance(p), 4))
```

Output:

```text
0.05 [0.9516 0.0161 0.0161 0.0161] matches expm: True
0.5 [0.6351 0.1216 0.1216 0.1216] matches expm: True
2.0 [0.3021 0.2326 0.2326 0.2326] matches expm: True
0.01 0.0101
0.1 0.1073
0.3 0.3831
0.5 0.824
0.7 2.031
0.74 3.2381
```

The distance of an invented pair of 60-nt sequences, by the formula and by numerical maximization of the likelihood:

```python
# invented pair of 60-nt sequences
X = "ATGGCGTACGTTAGCCTAGGATCCAGTACGATCGTAGCTAGGCTTACGATCGGATCCTAA"
Y = "ATGACGTACGTCAGCCTGGGATCAAGTACGTTCGTAGCAAGGCTTACGCTCGGTTCCTGA"
n = len(X)
k = sum(a != b for a, b in zip(X, Y))
p_hat = k / n

def log_likelihood(d: float) -> float:
    """log L(d) for two sequences with k differences among n sites under JC69."""
    e = exp(-4 * d / 3)
    same, each_other = 0.25 + 0.75 * e, 0.25 - 0.25 * e
    return n * log(0.25) + (n - k) * log(same) + k * log(each_other)

from scipy.optimize import minimize_scalar
fit = minimize_scalar(lambda d: -log_likelihood(d), bounds=(1e-6, 5), method="bounded")
print(n, k, round(p_hat, 4), "closed form:", round(jc_distance(p_hat), 4), " numerical MLE:", round(fit.x, 4))
```

Output:

```text
60 9 0.15 closed form: 0.1674  numerical MLE: 0.1674
```

## Worked example

> [!example] JC distance of the invented pair
> ```text
> X  ATGGCGTACGTTAGCCTAGGATCCAGTACGATCGTAGCTAGGCTTACGATCGGATCCTAA
> Y  ATGACGTACGTCAGCCTGGGATCAAGTACGTTCGTAGCAAGGCTTACGCTCGGTTCCTGA
>       *       *     *     *      *       *         *    *    *
> ```
> 1. **Count.** 9 differences in 60 sites: $\hat p = 0.15$.
> 2. **Correct.** $1 - \tfrac43 \times 0.15 = 0.8$, $\hat d = -\tfrac34\ln 0.8 = 0.167$ substitutions per site, 12 % more than $\hat p$: about 10 substitutions are inferred where 9 differences are visible.
> 3. **Uncertainty.** $\operatorname{Var}(\hat d) \approx \dfrac{0.15 \times 0.85}{60 \times 0.8^2} = 0.0033$, a standard error of 0.058: with 60 sites, $\hat d$ is known only to within roughly 0.05 to 0.28.
> 4. **Per lineage.** If both lineages evolved at the same rate, each carries about 0.084 substitutions per site since the common ancestor.
> 5. **Check the model.** Of the 9 differences, 4 are transitions (G/A, T/C and A/G twice) and 5 transversions. Under equal rates, 1 difference in 3 is expected to be a transition, so 4 of 9 is unremarkable with so few sites; but on real genes the transition excess usually calls for [[Kimura Two-Parameter Model|K80]].

## Common misconceptions

> [!warning] "$\alpha$ is the substitution rate"
> $\alpha$ is the rate toward one particular base; a site leaves its base at rate $3\alpha$, and the branch length is $d = 3\alpha t$. Between two sequences, both lineages add up: with time $t$ since their ancestor, $d = 6\alpha t$.

> [!warning] "The correction is small, so it barely matters"
> It is small only for close sequences: $\hat p = 0.5$ gives $\hat d = 0.82$, and $\hat p = 0.7$ gives 2.03. Distance trees of divergent sequences change when the correction is applied.

> [!warning] "The formula always returns a number"
> For $\hat p \ge 3/4$ the logarithm is undefined: the sequences look as different as unrelated random ones. Programs may return an error, infinity or an arbitrary cap; such pairs carry no distance information.

> [!warning] "JC69 is wrong, so its distances are useless"
> Its assumptions are violated by most real data, but for closely related sequences all models give nearly the same distance. The model matters most at large distances, exactly where richer models also have larger variance.[^yang]

## Exercises

> [!question] Exercise 1 (L2)
> Compute the JC distance for $\hat p = 0.1$, $0.3$ and $0.6$, and the ratio $\hat d/\hat p$ for each. What does the trend say?

> [!success]- Solution
> $\hat d = 0.107$, $0.383$ and $-\tfrac34\ln 0.2 = 1.207$; ratios 1.07, 1.28 and 2.01. The hidden fraction of substitutions grows with divergence: at $\hat p = 0.6$, half of the substitutions are invisible.

> [!question] Exercise 2 (L2)
> From $P_0(t) = \tfrac14 + \tfrac34 e^{-4\alpha t}$, derive $P_1(t)$ and check that each row of $P(t)$ sums to 1 and that $P(t) \to$ the uniform distribution.

> [!success]- Solution
> The three other bases are equally likely by symmetry, so $P_1 = (1 - P_0)/3 = \tfrac14 - \tfrac14 e^{-4\alpha t}$. Row sum: $P_0 + 3P_1 = \tfrac14 + \tfrac34 e^{-4\alpha t} + \tfrac34 - \tfrac34 e^{-4\alpha t} = 1$. As $t \to \infty$, $e^{-4\alpha t} \to 0$ and every entry tends to $\tfrac14$.

> [!question] Exercise 3 (L2, Python)
> Using `jc_distance`, compute distances for the proportions 0.2, 0.74 and 0.8, catching the error for saturated pairs.

> [!success]- Solution
> ```python
> for p in (0.2, 0.74, 0.8):
>     try:
>         print(p, round(jc_distance(p), 4))
>     except ValueError as err:
>         print(p, "->", err)
> # 0.2 0.2326
> # 0.74 3.2381
> # 0.8 -> p must be in [0, 0.75): the sequences are saturated
> ```
>
> A pair at 0.74 gets a distance above 3, with a huge variance; a pair at 0.8 has none. A pipeline should flag both rather than silently use a capped value.

> [!question] Exercise 4 (L3)
> Show that the maximum likelihood estimate of $d$ from two sequences under JC69 is the JC distance.

> [!success]- Solution
> Write $q(d) = 1 - P_0(d) = \tfrac34(1 - e^{-4d/3})$, the probability that a site differs. Then $P_0 = 1 - q$ and $P_1 = q/3$, so $\ell = n\ln\tfrac14 + (n - k)\ln(1 - q) + k\ln(q/3)$. As a function of $q$, this is a binomial log-likelihood maximized at $\hat q = k/n$. Since $q(d)$ is a one-to-one increasing map from $[0, \infty)$ onto $[0, \tfrac34)$, the maximum in $d$ is at $q(\hat d) = k/n$ (invariance of the MLE, [[Maximum Likelihood Estimation]]), that is $\hat d = -\tfrac34\ln(1 - \tfrac43 k/n)$ when $k/n < \tfrac34$. The numerical maximization above agrees (0.1674).

> [!question] Exercise 5 (L3, Python)
> Site rates $r$ follow a gamma distribution with mean 1 and shape $a$. Show that $E[e^{-4dr/3}] = (1 + \tfrac{4d}{3a})^{-a}$, check it numerically for $a = 0.5$, $d = 0.4$, derive the JC+Γ distance and compute it for $\hat p = 0.3$ and several shapes.

> [!success]- Solution
> The moment generating function of a gamma variable with shape $a$ and rate $a$ is $E[e^{sr}] = (1 - s/a)^{-a}$; with $s = -4d/3$ this gives the formula. Then $p = \tfrac34[1 - (1 + \tfrac{4d}{3a})^{-a}]$, inverted as $\hat d = \tfrac34 a[(1 - \tfrac43\hat p)^{-1/a} - 1]$.
>
> ```python
> from scipy.integrate import quad
> from scipy.stats import gamma
>
> a, d = 0.5, 0.4
> mean_e = quad(lambda r: exp(-4 * d * r / 3) * gamma.pdf(r, a, scale=1 / a), 0, np.inf)[0]
> print(round(mean_e, 6), round((1 + 4 * d / (3 * a)) ** -a, 6))
>
> def jc_gamma_distance(p: float, a: float) -> float:
>     return 0.75 * a * ((1 - 4 * p / 3) ** (-1 / a) - 1)
>
> for shape in (0.25, 0.5, 1.0, 100.0):
>     print(shape, round(jc_gamma_distance(0.3, shape), 4))
> print(round(jc_distance(0.3), 4))
> # 0.695608 0.695608
> # 0.25 1.2593
> # 0.5 0.6667
> # 1.0 0.5
> # 100.0 0.3841
> # 0.3831
> ```
>
> The stronger the rate variation (small $a$), the larger the distance for the same $\hat p$: slow sites barely change, so the visible differences come from fast sites that have saturated. As $a \to \infty$ all sites share one rate and JC+Γ tends to JC ([[Among-Site Rate Variation]]).

> [!question] Exercise 6 (L3)
> Redo Derivation 1 for an alphabet of $c$ states with equal rates, and give the distance formula for $c = 20$ (amino acids) and its limit as $c \to \infty$.

> [!success]- Solution
> With rate $\alpha$ toward each of the $c - 1$ other states, $P_0' = \alpha - c\alpha P_0$, so $P_0 = \tfrac1c + \tfrac{c-1}{c}e^{-c\alpha t}$. With $d = (c - 1)\alpha t$, $p = \tfrac{c-1}{c}\left(1 - e^{-cd/(c-1)}\right)$ and $\hat d = -\tfrac{c-1}{c}\ln\!\left(1 - \tfrac{c}{c-1}\hat p\right)$. For $c = 20$: $\hat d = -\tfrac{19}{20}\ln(1 - \tfrac{20}{19}\hat p)$, saturating at $\hat p = 0.95$. As $c \to \infty$, $\hat d \to -\ln(1 - \hat p)$, the Poisson correction of [[Evolutionary Distance]]: with infinitely many states, a changed site never returns.

## Mastery checklist

- [ ] 1 Recognized: I can state the JC69 assumptions and write the distance formula.
- [ ] 2 Understood: I can derive $P_0(t)$ from the differential equation and from $e^{Qt}$, and explain why the correction diverges at $p = 3/4$.
- [ ] 3 Practiced: I can implement the distance, check $P(t)$ against `expm` and maximize the likelihood numerically.
- [ ] 4 Applied: in [[08-phylogenetic-engine]], I build JC distance matrices from real alignments and compare the trees with p-distance trees.
- [ ] 5 Explained: I can teach why the JC distance is the MLE, how its variance grows, and how K80, F81 and gamma rates generalize it.

## References

[^jc69]: [[Jukes 1969 - Evolution of Protein Molecules]], in *Mammalian Protein Metabolism*, vol. III (H. N. Munro, ed.), Academic Press, pp. 21-132.
[^yang]: [[Molecular Evolution (Yang)]], models of nucleotide substitution: the JC69 model, its transition probabilities, distance and variance, maximum likelihood estimation of distances, and richer models.
[^fels]: [[Inferring Phylogenies (Felsenstein)]], models of DNA evolution and corrected distances; chapter numbers not verified.
