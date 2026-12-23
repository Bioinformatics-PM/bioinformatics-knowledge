---
aliases:
  - K80
  - K2P
  - Kimura 2-Parameter Model
  - Kimura Distance
  - Modèle de Kimura à deux paramètres
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Evolutionary Distance]]"
  - "[[Nucleotide Substitution Model]]"
  - "[[Jukes-Cantor Model]]"
  - "[[Point Mutation]]"
  - "[[Markov Chain]]"
related:
  - "[[General Time-Reversible Model]]"
  - "[[Neighbor Joining]]"
  - "[[UPGMA]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Substitution Model Selection]]"
  - "[[Among-Site Rate Variation]]"
  - "[[Molecular Evolution]]"
projects:
  - "[[08-phylogenetic-engine]]"
sources:
  - "[[Kimura 1980 - A Simple Method for Estimating Evolutionary Rates of Base Substitutions]]"
  - "[[Molecular Evolution (Yang)]]"
  - "[[Inferring Phylogenies (Felsenstein)]]"
---

# Kimura Two-Parameter Model

> [!abstract]
> The Kimura two-parameter model (K80) lets transitions and transversions occur at different rates; counting the two kinds of differences separately gives an evolutionary distance that corrects for multiple hits better than Jukes-Cantor when transitions dominate.

## Definition

The **Kimura two-parameter model** (K80, also K2P) is a continuous-time Markov model of nucleotide substitution in which each base changes to its **transition** partner (A ↔ G, C ↔ T) at rate $\alpha$ and to each of its two **transversion** partners at rate $\beta$, with equal base frequencies at equilibrium. From the proportions $P$ of transition differences and $Q$ of transversion differences between two aligned sequences, it estimates the number of substitutions per site as[^kimura][^yang]

$$\hat d = -\tfrac12 \ln(1 - 2P - Q) - \tfrac14 \ln(1 - 2Q).$$

> [!tip] In plain words
> Two corrections, because transitions and transversions do not pile up at the same pace. With 10 % of transition differences and 5 % of transversion differences, the estimate is about 0.17 substitutions per site, a little above the 0.15 observed.

## Why it matters

- **Transitions are the common changes.** Real DNA accumulates transitions faster than transversions ([[Point Mutation]]), which [[Jukes-Cantor Model|JC69]] ignores; K80 is the simplest model that does not.[^kimura][^yang]
- **Better distance matrices.** [[UPGMA]] and [[Neighbor Joining]] only see the distances they are given; in [[08-phylogenetic-engine]], K80 is the second correction implemented after JC69.
- **A parameter you will meet everywhere.** The transition/transversion rate ratio $\kappa = \alpha/\beta$ reappears in HKY and in the [[General Time-Reversible Model|GTR family]], whose simplest members are JC69 and K80, and it is estimated by likelihood software.[^yang]
- **A saturation diagnostic.** Because transitions saturate first, the two proportions tell you whether a pair of sequences is still informative (figure below).

## Core (L2)

### The model

Order the bases A, C, G, T. The off-diagonal entry $(x, y)$ of the rate matrix is the instantaneous rate of $x \to y$; each diagonal entry makes its row sum to zero:[^yang]

$$
R = \begin{pmatrix}
-(\alpha + 2\beta) & \beta & \alpha & \beta \\
\beta & -(\alpha + 2\beta) & \beta & \alpha \\
\alpha & \beta & -(\alpha + 2\beta) & \beta \\
\beta & \alpha & \beta & -(\alpha + 2\beta)
\end{pmatrix}
$$

> [!tip] In plain words
> Each row is a starting base and each column an arriving one. Of the three possible changes, one is a transition, at rate $\alpha$, and two are transversions, at rate $\beta$. The diagonal is minus the total rate of leaving.

Every base leaves at the same total rate $\alpha + 2\beta$, so over a time $t$ separating two sequences (summed along the path through their ancestor) a site undergoes on average $d = (\alpha + 2\beta)\,t$ substitutions: that is the distance. **JC69 is the special case $\alpha = \beta$** ($\kappa = 1$).[^yang][^fels] As in the [[Nucleotide Substitution Model|general framework]], $\alpha$, $\beta$ and $t$ only appear as the products $\alpha t$ and $\beta t$, so time and rate cannot be separated from one pair of sequences.

### Two kinds of differences

For $n$ aligned sites compared between two sequences (columns with gaps or ambiguous bases removed):

- $P$ = proportion of sites showing a **transition** difference (A/G or C/T);
- $Q$ = proportion of sites showing a **transversion** difference (a purine against a pyrimidine);
- $p = P + Q$ is the [[Evolutionary Distance|p-distance]].

### The distance and its parts

Kimura's formula above can be split into the expected numbers of transitions $S = \alpha t$ and transversions $V = 2\beta t$ per site, which gives an estimate of $\kappa$:[^kimura][^yang]

$$
\hat S = -\tfrac12 \ln(1 - 2P - Q) + \tfrac14 \ln(1 - 2Q), \qquad
\hat V = -\tfrac12 \ln(1 - 2Q), \qquad
\hat d = \hat S + \hat V, \qquad
\hat\kappa = \frac{2\hat S}{\hat V}.
$$

> [!tip] In plain words
> The total is split in two: $\hat S$ for transitions and $\hat V$ for transversions. $\hat\kappa$ compares the rate of the transition with the rate of one transversion. The 2 is there because each base has two possible transversions but a single transition.

For small $P$ and $Q$, $\ln(1 - x) \approx -x$ gives $\hat d \approx P + Q = p$: correction matters only once multiple hits become likely.

![[k80-transition-transversion-saturation.svg]]

The figure plots the expected $P$ and $Q$ as $d$ grows with $\kappa = 5$ (computed below). Transitions rise fastest, peak and fall back to $1/4$; transversions climb to $1/2$; all differences together tend to $3/4$, as under JC69. When $1 - 2P - Q \le 0$ or $1 - 2Q \le 0$ the logarithm is undefined: the pair is **saturated** and the model gives no finite distance.

## Advanced (L3)

**Transition probabilities.** The rate matrix has eigenvalues $0$, $-4\beta$ and $-2(\alpha + \beta)$ (twice), so $P(t) = e^{Rt}$ is a combination of $e^{-4\beta t}$ and $e^{-2(\alpha + \beta)t}$:[^yang]

$$
p_{\text{same}}(t) = \tfrac14 + \tfrac14 e^{-4\beta t} + \tfrac12 e^{-2(\alpha + \beta)t}, \quad
p_{\text{ts}}(t) = \tfrac14 + \tfrac14 e^{-4\beta t} - \tfrac12 e^{-2(\alpha + \beta)t}, \quad
p_{\text{tv}}(t) = \tfrac14 - \tfrac14 e^{-4\beta t},
$$

where $p_{\text{tv}}$ is the probability of one **given** transversion. The expected proportions are $E[P] = p_{\text{ts}}$ and $E[Q] = 2p_{\text{tv}}$.

> [!tip] In plain words
> Three fates for a site after a time $t$: the same base, its transition partner, or one given transversion. At $t = 0$ the chances are 1, 0 and 0. Then the exponentials fade, and all three settle at one quarter.

**Where the distance comes from.** From these, $1 - 2E[Q] = e^{-4\beta t}$ and $1 - 2E[P] - E[Q] = e^{-2(\alpha + \beta)t}$. Taking logarithms, $\beta t = -\frac14 \ln(1 - 2Q)$ and $(\alpha + \beta)t = -\frac12 \ln(1 - 2P - Q)$; adding them gives $(\alpha + 2\beta)t = d$, Kimura's formula with observed proportions in place of expectations (a method-of-moments estimate).

**Estimation.** The same formula is the maximum-likelihood estimate of $d$ from the counts of identical, transition and transversion sites (Exercise 5).[^yang] Its sampling variance follows from the [[Maximum Likelihood Estimation|delta method]] applied to the multinomial proportions $P$, $Q$:

$$
\operatorname{Var}(\hat d) \approx \frac{a^2 P + b^2 Q - (aP + bQ)^2}{n}, \qquad a = \frac{1}{1 - 2P - Q}, \quad b = \frac12\left(\frac{1}{1 - 2P - Q} + \frac{1}{1 - 2Q}\right),
$$

where $a$ and $b$ are the derivatives of $\hat d$ with respect to $P$ and $Q$ (Exercise 3 checks it by simulation). The variance explodes near saturation, where the denominators approach 0.

> [!tip] In plain words
> How much the estimated distance would vary from one sample of sites to another. $a$ and $b$ say how strongly $\hat d$ reacts to a small change in $P$ or in $Q$. With 4 times more sites $n$, the typical error is halved.

**Place in the model hierarchy.** K80 keeps equal base frequencies; HKY85 adds unequal frequencies to the $\kappa$ parameter, and GTR gives each pair of bases its own rate. Whether $\kappa = 1$ (JC69) is enough for a data set is a [[Likelihood Ratio Test|likelihood ratio test]] between nested models ([[Substitution Model Selection]]). Like JC69, K80 also assumes one rate for all sites, which [[Among-Site Rate Variation]] relaxes.[^yang][^fels]

## Mathematical representation

- States $\{A, C, G, T\}$, purines $\{A, G\}$, pyrimidines $\{C, T\}$; $x \to y$ is a transition when $x$ and $y$ are in the same class.
- Parameters $\alpha, \beta > 0$, $\kappa = \alpha/\beta$; stationary distribution $\pi = (\frac14, \frac14, \frac14, \frac14)$; $R$ is symmetric, so the chain is reversible ($\pi_x R_{xy} = \pi_y R_{yx}$).
- $d = (\alpha + 2\beta)\,t = (\kappa + 2)\,\beta t$, hence $\beta t = d/(\kappa + 2)$ and $\alpha t = \kappa d/(\kappa + 2)$: the form used in code.
- Data: $n$ sites with $n_{ts}$ transition and $n_{tv}$ transversion differences, $P = n_{ts}/n$, $Q = n_{tv}/n$; the estimators of the Core section exist when $1 - 2P - Q > 0$ and $1 - 2Q > 0$.

## Computational representation

Counting and the distance, standard library only. Sequences are compared column by column; any column with a non-ACGT symbol is skipped (a common convention, called pairwise deletion).

```python
import math

PURINES = set("AG")


def substitution_class(x, y):
    """'same', 'ts' (transition: A<->G or C<->T) or 'tv' (transversion)."""
    if x == y:
        return "same"
    return "ts" if (x in PURINES) == (y in PURINES) else "tv"


def ts_tv_proportions(s1, s2):
    """P, Q and number of compared sites; columns with a gap or N in either sequence are skipped."""
    kinds = [substitution_class(x, y) for x, y in zip(s1, s2) if x in "ACGT" and y in "ACGT"]
    n = len(kinds)
    return kinds.count("ts") / n, kinds.count("tv") / n, n


def k80(P, Q):
    """K80 distance d, transitions per site S, transversions per site V, and kappa = 2S/V."""
    a, b = 1 - 2 * P - Q, 1 - 2 * Q
    if a <= 0 or b <= 0:
        return math.inf, math.inf, math.inf, math.nan      # saturated: no finite estimate
    S = -0.5 * math.log(a) + 0.25 * math.log(b)
    V = -0.5 * math.log(b)
    return S + V, S, V, (2 * S / V if V > 0 else math.inf)


def jc69(p):
    a = 1 - 4 * p / 3
    return -0.75 * math.log(a) if a > 0 else math.inf


s1 = "ATGGCTACGTTAGCCGATCAGGTACCTGAA"     # invented pair of aligned sequences
s2 = "ATGACTACGTTGGCCGATCTGGTACTTGAC"
P, Q, n = ts_tv_proportions(s1, s2)
d, S, V, kappa = k80(P, Q)
print(n, round(P, 4), round(Q, 4))
print("K80", round(d, 4), "S", round(S, 4), "V", round(V, 4), "kappa", round(kappa, 2))
print("JC69", round(jc69(P + Q), 4), "| p", round(P + Q, 4))
print(round(k80(0.30, 0.25)[0], 4), k80(0.10, 0.50)[0])
```

```text
30 0.1 0.0667
K80 0.1909 S 0.1193 V 0.0716 kappa 3.33
JC69 0.1885 | p 0.1667
1.1218 inf
```

The closed-form probabilities agree with the matrix exponential of the rate matrix (SciPy), and plugging the expected $P$ and $Q$ back into the formula returns the true $d$, while JC69 falls further behind as $d$ grows. These numbers draw the figure above.

```python
import numpy as np
from scipy.linalg import expm

BASES = "ACGT"


def k80_rate_matrix(kappa):
    """K80 rate matrix (transitions kappa, transversions 1), scaled to 1 substitution per unit time."""
    R = np.array([[kappa if substitution_class(x, y) == "ts" else 1.0 for y in BASES] for x in BASES])
    np.fill_diagonal(R, 0.0)
    np.fill_diagonal(R, -R.sum(axis=1))
    return R / (kappa + 2)


def k80_probabilities(d, kappa):
    """Closed form: P(same), P(the transition), P(one given transversion) after distance d."""
    bt = d / (kappa + 2)            # beta * t
    at = kappa * bt                 # alpha * t
    e1, e2 = math.exp(-4 * bt), math.exp(-2 * (at + bt))
    return 0.25 + 0.25 * e1 + 0.5 * e2, 0.25 + 0.25 * e1 - 0.5 * e2, 0.25 - 0.25 * e1


print(expm(k80_rate_matrix(5.0) * 0.3)[0].round(5))         # from A to A, C, G, T
print([round(x, 5) for x in k80_probabilities(0.3, 5.0)])
print(np.sort(np.linalg.eigvals(k80_rate_matrix(5.0) * 7).real).round(6) + 0.0)  # in units of beta
for dist in (0.1, 0.5, 1.0, 2.0, 5.0):
    _, ts, tv = k80_probabilities(dist, 5.0)
    print(dist, "P", round(ts, 3), "Q", round(2 * tv, 3), "P/Q", round(ts / (2 * tv), 2),
          "K80 back", round(k80(ts, 2 * tv)[0], 3), "JC69", round(jc69(ts + 2 * tv), 3))
```

```text
[0.75958 0.03938 0.16165 0.03938]
[0.75958, 0.16165, 0.03938]
[-12. -12.  -4.   0.]
0.1 P 0.065 Q 0.028 P/Q 2.34 K80 back 0.1 JC69 0.099
0.5 P 0.226 Q 0.124 P/Q 1.82 K80 back 0.5 JC69 0.471
1.0 P 0.301 Q 0.218 P/Q 1.38 K80 back 1.0 JC69 0.883
2.0 P 0.314 Q 0.341 P/Q 0.92 K80 back 2.0 JC69 1.542
5.0 P 0.264 Q 0.471 P/Q 0.56 K80 back 5.0 JC69 2.962
```

With $\kappa = 5$ and $\beta = 1$, the eigenvalues are $0$, $-4\beta = -4$ and $-2(\alpha + \beta) = -12$ twice, as stated in the Advanced section.

## Worked example

> [!example] K80 distance of an invented pair, by hand
> ```text
> s1  ATGGCTACGTTAGCCGATCAGGTACCTGAA
> s2  ATGACTACGTTGGCCGATCTGGTACTTGAC
>        *       *       *     *   *
> ```
> 1. **Classify the 5 differences** (positions 4, 12, 20, 26, 30): G/A, A/G and C/T are transitions; A/T and A/C are transversions.
> 2. **Proportions**: $n = 30$, $P = 3/30 = 0.1$, $Q = 2/30 = 0.0667$, $p = 0.1667$.
> 3. **Arguments**: $1 - 2P - Q = 0.7333$ and $1 - 2Q = 0.8667$.
> 4. **Distance**: $-\frac12 \ln 0.7333 = 0.1551$ and $-\frac14 \ln 0.8667 = 0.0358$, so $\hat d = 0.1909$ substitutions per site, against $\hat d_{JC} = -\frac34 \ln(1 - \frac43 \times 0.1667) = 0.1885$.
> 5. **Parts**: $\hat S = 0.1551 - 0.0358 = 0.1193$, $\hat V = 2 \times 0.0358 = 0.0716$, $\hat\kappa = 2 \times 0.1193 / 0.0716 = 3.33$.
>
> Thirty sites is far too few to trust $\hat\kappa$: with 2 transversions, one more or one fewer would change it by a factor of about 2. Real estimates use hundreds of sites or, better, the whole alignment at once in a likelihood analysis.

## Common misconceptions

> [!warning] "$\kappa$ is the transition/transversion ratio"
> $\kappa = \alpha/\beta$ compares the rate of **one** transition pathway with the rate of **one** transversion pathway. Each base has one transition partner and two transversion partners, so the expected ratio of transitions to transversions among substitutions is $\alpha / (2\beta) = \kappa / 2$ ([[Point Mutation]]). Software reports either quantity: check which.

> [!warning] "The observed ratio $P/Q$ measures the transition bias"
> Only for closely related sequences. Transitions saturate first, so $P/Q$ falls as divergence grows even when $\kappa$ is fixed: 2.34 at $d = 0.1$ but 0.56 at $d = 5$ with $\kappa = 5$ (code above), and it tends to $1/2$ whatever $\kappa$ is. Use $\hat\kappa$ from the corrected $\hat S$ and $\hat V$ instead.

> [!warning] "JC69 is the cautious choice"
> On the same counts, the K80 distance is never smaller than the JC69 distance, and they are equal only when $P = Q/2$, the split JC69 expects (Exercise 4). With a transition bias, JC69 systematically **under**estimates divergence, and the error grows with distance (0.471 against 0.5 at $d = 0.5$ with $\kappa = 5$ in the table above, 0.478 on average in Exercise 3).

> [!warning] "K80 corrects for base composition"
> K80 assumes all four bases at frequency $1/4$. AT- or GC-rich sequences need a model with unequal frequencies (HKY85, [[General Time-Reversible Model|GTR]]).[^yang]

## Exercises

> [!question] Exercise 1 (L2)
> Two aligned genes of 500 sites differ by 40 transitions and 15 transversions. Compute $p$, the JC69 distance, the K80 distance and $\hat\kappa$.

> [!success]- Solution
> $P = 0.08$, $Q = 0.03$, $p = 0.11$. $\hat d_{K80} = -\frac12 \ln(0.81) - \frac14 \ln(0.94) = 0.1054 + 0.0155 = 0.1208$; $\hat d_{JC} = -\frac34 \ln(1 - 0.1467) = 0.119$. $\hat S = 0.1054 - 0.0155 = 0.0899$, $\hat V = 0.0309$, $\hat\kappa = 5.81$.
> ```python
> print([round(x, 4) for x in k80(40 / 500, 15 / 500)], round(jc69(55 / 500), 4))
> ```
> ```text
> [0.1208, 0.0899, 0.0309, 5.8111] 0.119
> ```
> The two distances differ by only 1.5 % at this divergence; the gap widens with $d$.

> [!question] Exercise 2 (L2)
> Set $\alpha = \beta$. Show that the expected proportions satisfy $E[P] = E[Q]/2$ and that Kimura's formula then reduces to the JC69 distance $-\frac34 \ln(1 - \frac43 p)$.

> [!success]- Solution
> With $\alpha = \beta$, $e^{-2(\alpha + \beta)t} = e^{-4\beta t}$, so $p_{\text{ts}} = \frac14 - \frac14 e^{-4\beta t} = p_{\text{tv}}$: each of the three possible changes is equally likely and $E[Q] = 2E[P]$. Then $1 - 2P - Q = 1 - 2Q$ and $\hat d = -\frac34 \ln(1 - 2Q)$. Since $Q = \frac23 p$, $1 - 2Q = 1 - \frac43 p$: the JC69 formula. JC69 is K80 with $\kappa = 1$.

> [!question] Exercise 3 (L3, Python)
> Simulate 5000 alignments of 1000 sites at $d = 0.5$, $\kappa = 4$ (draw the counts of identical, transition and transversion sites from a multinomial). Compare the mean K80 and JC69 estimates with the truth, and the simulated standard deviation of $\hat d$ with the delta-method formula.

> [!success]- Solution
> ```python
> rng = np.random.default_rng(1)
> n, d_true, kappa_true = 1000, 0.5, 4.0
> same, ts, tv = k80_probabilities(d_true, kappa_true)
> counts = rng.multinomial(n, [same, ts, 2 * tv], size=5000)       # 5000 simulated alignments
> est = np.array([k80(c[1] / n, c[2] / n)[::3] for c in counts])   # (d, kappa) per replicate
> jc = np.array([jc69((c[1] + c[2]) / n) for c in counts])
> P, Q = ts, 2 * tv
> a, b = 1 / (1 - 2 * P - Q), 0.5 * (1 / (1 - 2 * P - Q) + 1 / (1 - 2 * Q))
> var_delta = (a * a * P + b * b * Q - (a * P + b * Q) ** 2) / n
> print("mean d K80", est[:, 0].mean().round(4), "mean d JC69", jc.mean().round(4),
>       "median kappa", np.median(est[:, 1]).round(2))
> print("SD simulated", est[:, 0].std().round(4), "SD formula", round(math.sqrt(var_delta), 4))
> ```
> ```text
> mean d K80 0.5006 mean d JC69 0.4784 median kappa 4.0
> SD simulated 0.0328 SD formula 0.0323
> ```
> K80 is nearly unbiased and the median $\hat\kappa$ sits on the true value; JC69 underestimates by about 4 %, a systematic error larger than half the standard error. The delta-method standard deviation matches the simulation to within 2 %.

> [!question] Exercise 4 (L3, Python)
> On a grid of $(P, Q)$ values, check that $\hat d_{K80} \ge \hat d_{JC}(P + Q)$ whenever the K80 distance is finite, and find where equality holds.

> [!success]- Solution
> ```python
> grid = [(i / 100, j / 100) for i in range(50) for j in range(50)]
> gaps = [(k80(p, q)[0] - jc69(p + q), p, q) for p, q in grid if math.isfinite(k80(p, q)[0])]
> print(len(gaps), min(g[0] for g in gaps) >= -1e-12)
> print([(p, q) for g, p, q in gaps if abs(g) < 1e-12][:5])
> ```
> ```text
> 1907 True
> [(0.0, 0.0), (0.01, 0.02), (0.02, 0.04), (0.03, 0.06), (0.04, 0.08)]
> ```
> Equality holds exactly on the line $P = Q/2$ (Exercise 2). Off that line, K80 corrects more: if transitions are over-represented, they are also the hits most likely to be hidden by multiple substitutions at the same site.

> [!question] Exercise 5 (L3, Python)
> The likelihood of a pair of sequences under K80 is $L \propto p_{\text{same}}^{n - n_{ts} - n_{tv}}\, p_{\text{ts}}^{n_{ts}}\, p_{\text{tv}}^{n_{tv}}$. Maximize it numerically over $(d, \kappa)$ for the counts of Exercise 1 and compare with Kimura's formulas.

> [!success]- Solution
> ```python
> from scipy.optimize import minimize
>
>
> def neg_log_lik(params, n_ts, n_tv, n_sites):
>     d, kappa = params
>     if d <= 0 or kappa <= 0:
>         return math.inf
>     same, ts, tv = k80_probabilities(d, kappa)
>     return -((n_sites - n_ts - n_tv) * math.log(same) + n_ts * math.log(ts) + n_tv * math.log(tv))
>
>
> fit = minimize(neg_log_lik, x0=[0.1, 1.0], args=(40, 15, 500), method="Nelder-Mead",
>                options={"xatol": 1e-8, "fatol": 1e-10})
> print(fit.x.round(4), [round(x, 4) for x in k80(40 / 500, 15 / 500)[::3]])
> ```
> ```text
> [0.1208 5.8111] [0.1208, 5.8111]
> ```
> Identical: the model has two free parameters and the data two free proportions, so the likelihood is maximized by matching expected and observed $P$ and $Q$, which is exactly how the formula was derived. With more sequences on a tree this shortcut disappears and $\kappa$ must be estimated jointly with the branch lengths ([[Maximum Likelihood Phylogenetics]]).

## Mastery checklist

- [ ] 1 Recognized: I can state what K80 adds to JC69 and write the distance formula with $P$ and $Q$.
- [ ] 2 Understood: I can explain $\kappa$ versus the Ts/Tv ratio, why transitions saturate first, and when the formula is undefined.
- [ ] 3 Practiced: I can compute $\hat d$, $\hat S$, $\hat V$ and $\hat\kappa$ by hand and in code, and check $P(t)$ against the matrix exponential.
- [ ] 4 Applied: I built JC69 and K80 distance matrices from a real alignment in [[08-phylogenetic-engine]] and compared the resulting [[Neighbor Joining|NJ]] trees.
- [ ] 5 Explained: I can derive the distance from the eigenstructure, justify its variance, and place K80 in the JC69, HKY, GTR hierarchy with a test for $\kappa = 1$.

## References

[^kimura]: [[Kimura 1980 - A Simple Method for Estimating Evolutionary Rates of Base Substitutions]], *Journal of Molecular Evolution* 16(2):111-120.
[^yang]: [[Molecular Evolution (Yang)]], models of nucleotide substitution (K80 rate matrix, transition probabilities and distance, the ratio kappa, and the JC69, K80, HKY85, GTR family).
[^fels]: [[Inferring Phylogenies (Felsenstein)]], models of DNA evolution (Jukes-Cantor and Kimura two-parameter models).
