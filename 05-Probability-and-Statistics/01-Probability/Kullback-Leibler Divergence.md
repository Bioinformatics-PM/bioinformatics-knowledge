---
aliases:
  - KL Divergence
  - Relative Entropy
  - Information Divergence
  - D(p||q)
  - Divergence de Kullback-Leibler
  - Entropie relative
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Shannon Entropy]]"
  - "[[Probability Distribution]]"
  - "[[Expected Value]]"
  - "[[Logarithm]]"
related:
  - "[[Mutual Information]]"
  - "[[Substitution Matrix]]"
  - "[[Position Weight Matrix]]"
  - "[[Sequence Logo]]"
  - "[[Sequence Motif]]"
  - "[[Maximum Likelihood Estimation]]"
  - "[[Likelihood Ratio Test]]"
  - "[[Codon Usage Bias]]"
projects: []
sources:
  - "[[Kullback 1951 - On Information and Sufficiency]]"
  - "[[Information Theory, Inference, and Learning Algorithms (MacKay)]]"
  - "[[Altschul 1991 - Amino Acid Substitution Matrices from an Information Theoretic Perspective]]"
  - "[[Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences]]"
---

# Kullback-Leibler Divergence

> [!abstract]
> The Kullback-Leibler divergence $D(p \,\|\, q)$ measures, in bits, how much a distribution $p$ differs from a reference $q$: it is the average log-odds score in favour of $p$ when the data really come from $p$, which is exactly what a motif score or a substitution score measures against a background.

## Definition

For two distributions $p$ and $q$ on the same discrete set, the **Kullback-Leibler divergence** (or **relative entropy**) of $p$ from $q$ is[^kl51][^mackay]

$$D(p \,\|\, q) = \sum_{x} p(x) \log_2 \frac{p(x)}{q(x)},$$

with $0 \log(0/q) = 0$ and $D = \infty$ if $q(x) = 0$ for some $x$ with $p(x) > 0$. It is non-negative, zero only when $p = q$, and **not symmetric**: in general $D(p \,\|\, q) \ne D(q \,\|\, p)$.[^mackay] Kullback and Leibler introduced it as the mean information per observation for discriminating in favour of one distribution against another.[^kl51]

> [!tip] In plain words
> For each outcome, compare its chance under $p$ with its chance under $q$. The $\log_2$ of the ratio is $+1$ for twice as likely and $-1$ for half as likely. Then average these scores, counting each outcome as often as $p$ produces it.

## Why it matters

- **Motif against the genomic background.** The information of a binding site relative to the base composition of its genome is a relative entropy; against a uniform background it reduces to the $2 - H$ of [[Shannon Entropy]] and [[Sequence Logo|sequence logos]] ([[Position Weight Matrix]]).
- **Substitution matrices.** The relative entropy of the target frequencies of aligned residue pairs with respect to chance pairs is the average score per aligned pair, in bits; it measures how much information a matrix carries and guides the choice of matrix ([[Substitution Matrix]]).[^altschul]
- **Score distributions.** The mean log-odds score of true sites is $D(p \,\|\, q)$ and that of background words is $-D(q \,\|\, p)$: the divergence predicts how well a PWM separates sites from noise (Exercise 6).
- **Fitting models.** Maximum likelihood is the minimization of the divergence from the empirical distribution to the model; the cross-entropy loss of classifiers is the same quantity up to a constant ([[Maximum Likelihood Estimation]]).
- **Comparing compositions.** Codon usage of one gene against its genome, k-mer spectra of two samples, amino acid composition of a family against a database ([[Codon Usage Bias]]).

## Core (L2)

### An average log-odds score

For an observation $x$, the **log-odds score** $s(x) = \log_2 \frac{p(x)}{q(x)}$ is the evidence, in bits, that $x$ came from $p$ rather than $q$. Position weight matrices and substitution matrices are tables of such scores. The divergence is its average under $p$:

$$D(p \,\|\, q) = E_p[s(X)], \qquad E_q[s(X)] = \sum_x q(x)\log_2\frac{p(x)}{q(x)} = -D(q \,\|\, p).$$

> [!tip] In plain words
> Each outcome gets a score: $+3$ if it is 8 times more likely under $p$ than under $q$, $-3$ if it is 8 times less likely. The scores are then averaged twice, once with outcomes as frequent as in $p$, once as in $q$.

Data from $p$ score positive on average, data from $q$ negative, and the two divergences measure how far apart the two score distributions sit.

```mermaid
flowchart TD
    H["entropy H(p)<br/>uncertainty of p"] --> CE["cross-entropy H(p, q) = H(p) + D(p‖q)<br/>bits per symbol when coding p with a code built for q"]
    D["relative entropy D(p‖q)<br/>= mean log-odds score of data from p"] --> CE
    D --> LO["PWM and substitution scores<br/>log2 p(x)/q(x)"]
    D --> ML["maximum likelihood<br/>= minimize D(empirical ‖ model)"]
    D --> MI["mutual information<br/>= D(joint ‖ product of marginals)"]
```

### Properties you use

1. **Gibbs' inequality**: $D(p \,\|\, q) \ge 0$, with equality iff $p = q$ (proof in Mathematical representation).[^mackay]
2. **Asymmetry**: for an invented AT-rich genome $q_{AT}$ = (A 0.35, C 0.15, G 0.15, T 0.35) and the uniform $u$, $D(q_{AT} \,\|\, u) = 0.1187$ bit but $D(u \,\|\, q_{AT}) = 0.1258$ bit (code below). The divergence is not a distance.
3. **Zeros are fatal**: if $q(x) = 0$ where $p(x) > 0$, $D(p \,\|\, q) = \infty$ and the score of $x$ is $+\infty$; if $p(x) = 0$ where $q(x) > 0$, the score of $x$ is $-\infty$. Profiles built from few sites therefore add **pseudocounts** before any log-odds is taken ([[Position Weight Matrix]]).
4. **Uniform reference**: for $q = u$ on $K$ symbols, $D(p \,\|\, u) = \log_2 K - H(p)$. The information content of a logo column, $2 - H$, is a relative entropy against a uniform background.[^schneider]
5. **Additivity**: for independent positions, divergences add; the information of a motif is the sum over its columns.

### Bio: the same motif in two genomes

Against a uniform background a conserved G and a conserved A carry 2 bits each. In an AT-rich genome, a G is rare by chance, so finding one where the factor binds is stronger evidence: $\log_2(1/0.15) = 2.737$ bits, against $\log_2(1/0.35) = 1.515$ bits for an A. The worked example applies this to a whole motif.

## Advanced (L3)

### How many observations to tell $p$ from $q$

For $n$ independent observations from $p$, the log-likelihood ratio $\sum_i \log_2 \frac{p(x_i)}{q(x_i)}$ is a sum of i.i.d. scores with mean $n\,D(p \,\|\, q)$. To accumulate a fixed amount of evidence (say 20 bits, a likelihood ratio of about $10^6$) you need roughly $20 / D(p \,\|\, q)$ observations. Weakly divergent hypotheses need many observations: this is the information-theoretic reading of [[Likelihood Ratio Test|likelihood ratio tests]] and of why short alignments need high-information scoring matrices ([[Substitution Matrix]]). Kullback and Leibler also proved that no statistical transformation of a sample can increase this information, and that it is preserved exactly by sufficient statistics.[^kl51]

### Maximum likelihood minimizes a divergence

Let $\hat p$ be the empirical distribution of a sample $x_1, \dots, x_n$ and $q_\theta$ a model. Then

$$D(\hat p \,\|\, q_\theta) = \sum_x \hat p(x)\log_2 \hat p(x) - \sum_x \hat p(x)\log_2 q_\theta(x) = -H(\hat p) - \frac{1}{n}\sum_{i=1}^n \log_2 q_\theta(x_i).$$

> [!tip] In plain words
> The log of a ratio is a difference, so the divergence splits in two. The first piece depends only on the data. The second is minus the average log-probability that the model gives to the observations: the better it predicts them, the smaller the divergence.

The first term does not depend on $\theta$, so minimizing the divergence is maximizing the log-likelihood ([[Maximum Likelihood Estimation]]). The second term, $H(\hat p, q_\theta)$, is the **cross-entropy** minimized when training classifiers. Note the direction: maximum likelihood minimizes $D(\text{data} \,\|\, \text{model})$, which punishes models that give low probability to observed outcomes.

### Symmetric and bounded variants

The **Jeffreys divergence** $D(p \,\|\, q) + D(q \,\|\, p)$ is symmetric but still infinite with zeros. The **Jensen-Shannon divergence** compares both distributions with their average $m = (p + q)/2$:

$$\mathrm{JS}(p, q) = \tfrac12 D(p \,\|\, m) + \tfrac12 D(q \,\|\, m).$$

> [!tip] In plain words
> Build the distribution $m$ halfway between the two, measure how far each one is from it, and average the two results. Swapping $p$ and $q$ changes nothing. And $m$ is never zero where $p$ or $q$ is positive, so nothing becomes infinite.

Since $m(x) \ge p(x)/2$, each term is at most $\log_2 2 = 1$ bit: JS is symmetric, finite and between 0 and 1 bit. For the uniform distribution and an invariant G column, $D(u \,\|\, g) = \infty$ while $\mathrm{JS} = 0.549$ bit.

### Relative entropy of substitution matrices

A substitution matrix scores a pair $(a, b)$ as $\log \frac{q_{ab}}{p_a p_b}$, with $q_{ab}$ the target frequency in true alignments and $p_a p_b$ the chance frequency. Its relative entropy $\sum_{a,b} q_{ab}\log_2\frac{q_{ab}}{p_a p_b}$ is the average information per aligned pair; matrices for closely related sequences have high relative entropy, matrices for distant homologs low.[^altschul] The computation on real matrices, and the consequences for query length, are in [[Substitution Matrix]].

## Mathematical representation

Let $p, q$ be pmfs on a finite set $\mathcal{X}$.

- **Definition**: $D(p \,\|\, q) = \sum_{x:\,p(x) > 0} p(x)\log_2\frac{p(x)}{q(x)}$; in nats replace $\log_2$ by $\ln$. For densities, $D(p \,\|\, q) = \int p(x)\ln\frac{p(x)}{q(x)}\,dx$.
- **Gibbs' inequality**: using $\ln t \le t - 1$ (equality iff $t = 1$),

$$-D(p \,\|\, q)\ln 2 = \sum_{p(x) > 0} p(x)\ln\frac{q(x)}{p(x)} \le \sum_{p(x) > 0} p(x)\left(\frac{q(x)}{p(x)} - 1\right) = \sum_{p(x) > 0} q(x) - 1 \le 0,$$

with equality iff $q(x) = p(x)$ for all $x$.

> [!tip] In plain words
> The aim is to show that the divergence is never negative. The curve $\ln t$ never rises above the straight line $t - 1$, and touches it only at $t = 1$. Replacing one by the other leaves a sum of probabilities minus 1, which cannot exceed 0.

- **Cross-entropy**: $H(p, q) = -\sum_x p(x)\log_2 q(x) = H(p) + D(p \,\|\, q)$.
- **Uniform reference**: $D(p \,\|\, u) = \log_2 |\mathcal{X}| - H(p)$.
- **Product distributions**: if $p = \prod_\ell p_\ell$ and $q = \prod_\ell q_\ell$ (independent positions), $D(p \,\|\, q) = \sum_\ell D(p_\ell \,\|\, q_\ell)$.
- **Mutual information**: $I(X; Y) = D\big(p_{XY} \,\|\, p_X \otimes p_Y\big)$ ([[Mutual Information]]).
- **Scores**: with $s(x) = \log_2 p(x)/q(x)$, $E_p[s] = D(p \,\|\, q)$ and $E_q[s] = -D(q \,\|\, p)$.

## Computational representation

Distributions as dictionaries; the zero conventions must be coded explicitly. `scipy.stats.entropy(p, q, base=2)` computes the same divergence for arrays.

```python
import math

def kl(p: dict, q: dict, base: float = 2.0) -> float:
    """D(p || q) in bits; infinite if p puts mass where q has none."""
    total = 0.0
    for x, px in p.items():
        if px == 0:
            continue                        # 0 log(0/q) = 0
        if q.get(x, 0) == 0:
            return math.inf
        total += px * math.log(px / q[x], base)
    return total

def cross_entropy(p: dict, q: dict, base: float = 2.0) -> float:
    return -sum(px * math.log(q[x], base) for x, px in p.items() if px > 0)

def entropy(p: dict, base: float = 2.0) -> float:
    return -sum(px * math.log(px, base) for px in p.values() if px > 0)

def js(p: dict, q: dict) -> float:
    """Jensen-Shannon divergence in bits: symmetric, finite, at most 1."""
    m = {x: (p.get(x, 0) + q.get(x, 0)) / 2 for x in set(p) | set(q)}
    return 0.5 * kl(p, m) + 0.5 * kl(q, m)

uniform = {b: 0.25 for b in "ACGT"}
at_rich = {"A": 0.35, "C": 0.15, "G": 0.15, "T": 0.35}         # invented AT-rich genome
g_col = {"A": 0.0, "C": 0.0, "G": 1.0, "T": 0.0}               # invariant G column
print(round(kl(at_rich, uniform), 4), round(kl(uniform, at_rich), 4))   # asymmetry
print(round(kl(g_col, uniform), 3), round(kl(g_col, at_rich), 3))       # rare letters weigh more
print(kl(uniform, g_col), round(js(uniform, g_col), 3))                 # infinite vs finite
p = {"A": 0.7, "C": 0.1, "G": 0.1, "T": 0.1}
print(round(cross_entropy(p, at_rich), 4), round(entropy(p) + kl(p, at_rich), 4))
```

Output:

```text
0.1187 0.1258
2.0 2.737
inf 0.549
1.7591 1.7591
```

## Worked example

> [!example] The invented binding site against two backgrounds
> Take the ten toy sites of [[Transcription Factor]] (no pseudocounts) and compute the divergence of each column from the uniform background and from the invented AT-rich background $q_{AT}$:
>
> ```python
> SITES = ["ATGACGTA", "ATGACGTC", "GTGACGTA", "ATGACGCA", "ATGACTTA",
>          "CTGACGTA", "ATGACGTA", "ATTACGTA", "TTGACGTG", "ATGACGTA"]   # invented (Transcription Factor)
>
> def profile(sites, pseudocount=0.0):
>     n = len(sites)
>     return [{b: (col.count(b) + pseudocount) / (n + 4 * pseudocount) for b in "ACGT"} for col in zip(*sites)]
>
> cols = profile(SITES)
> tot_u = tot_a = 0.0
> for i, col in enumerate(cols, start=1):
>     du, da = kl(col, uniform), kl(col, at_rich)
>     tot_u += du; tot_a += da
>     top = max(col, key=col.get)
>     print(i, top, round(col[top], 1), f"uniform {du:.3f}  AT-rich {da:.3f}")
> print("total", round(tot_u, 2), round(tot_a, 2))
> ```
>
> ```text
> 1 A 0.7 uniform 0.643  AT-rich 0.402
> 2 T 1.0 uniform 2.000  AT-rich 1.515
> 3 G 0.9 uniform 1.531  AT-rich 2.146
> 4 A 1.0 uniform 2.000  AT-rich 1.515
> 5 C 1.0 uniform 2.000  AT-rich 2.737
> 6 G 0.9 uniform 1.531  AT-rich 2.146
> 7 T 0.9 uniform 1.531  AT-rich 1.168
> 8 A 0.8 uniform 1.078  AT-rich 0.837
> total 12.31 12.46
> ```
>
> 1. **Uniform column**: values equal $2 - H$, the information content of [[Shannon Entropy#Worked example]].
> 2. **AT-rich background**: the C and G columns (3, 5, 6) gain information, the A and T columns (1, 2, 4, 7, 8) lose it. The ranking of positions changes: in this genome, column 5 is the most informative, not columns 2 and 4.
> 3. **Whole site**: the totals happen to be close (12.31 against 12.46 bits) because gains and losses cancel; a motif made only of A and T would lose much more. Always state the background when quoting the information of a motif.

## Common misconceptions

> [!warning] "KL divergence is a distance between distributions"
> It is not symmetric ($0.1187 \ne 0.1258$ bit above), and it can be infinite. Use it with a direction in mind: $D(\text{truth} \,\|\, \text{model})$. For a symmetric, bounded comparison use Jensen-Shannon.

> [!warning] "A motif has a fixed information content"
> Information is relative to a background. The $2 - H$ of a logo assumes uniform bases; in a genome with biased composition the same profile carries a different number of bits, position by position.

> [!warning] "A zero in a profile is just a small number"
> One zero makes a log-odds score $-\infty$ and can make the divergence infinite: a single unseen base would veto a true site. Pseudocounts are not cosmetic; they encode the belief that unseen bases are possible.

> [!warning] "A high-information motif is easy to find in a genome"
> Divergence is per site. The number of false hits also scales with genome length: in Exercise 6, 0.36 % of background 8-mers score at least 5 bits, which is about 3,600 false hits per strand in 1 Mb.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by hand $D(p \,\|\, q)$ and $D(q \,\|\, p)$ for $p = (1/2, 1/2)$ and $q = (1/4, 3/4)$.

> [!success]- Solution
> $D(p \,\|\, q) = \frac12\log_2 2 + \frac12\log_2\frac{2}{3} = 0.5 - 0.2925 = 0.2075$ bit.
> $D(q \,\|\, p) = \frac14\log_2\frac12 + \frac34\log_2\frac32 = -0.25 + 0.4387 = 0.1887$ bit. Different values: the divergence depends on which distribution is taken as the truth.

> [!question] Exercise 2 (L2)
> A motif position always shows G. What is its information relative to a uniform background, and relative to a genome with 30 % GC (G = C = 0.15)? Same question for a position that always shows A in that genome. Interpret.

> [!success]- Solution
> For an invariant column, $D = \log_2\frac{1}{q(b)}$. Uniform: 2 bits for either base. 30 % GC: G gives $\log_2(1/0.15) = 2.737$ bits, A gives $\log_2(1/0.35) = 1.515$ bits. A rare base at a conserved position is more surprising under the background, hence stronger evidence of a site.

> [!question] Exercise 3 (L2)
> Using the code above, explain why `kl(uniform, g_col)` is infinite while `kl(g_col, uniform)` is 2 bits, and what this means for scoring a background word containing an A against a profile estimated without pseudocounts.

> [!success]- Solution
> $D(u \,\|\, g)$ averages $\log_2\frac{u(x)}{g(x)}$ under $u$, which gives weight to A, C, T where $g = 0$: infinite. $D(g \,\|\, u)$ only evaluates the G, where $u = 1/4$: $\log_2 4 = 2$ bits. In scoring terms, a word with an A at that position gets $\log_2 0 = -\infty$ and can never be called a site, however good the rest. Pseudocounts make all probabilities positive; the Jensen-Shannon divergence (0.549 bit here) stays finite without them.

> [!question] Exercise 4 (L3)
> Prove Gibbs' inequality $D(p \,\|\, q) \ge 0$ and deduce that the entropy of a distribution on $K$ symbols is at most $\log_2 K$.

> [!success]- Solution
> See Mathematical representation: with $\ln t \le t - 1$, $-D\ln 2 \le \sum_{p > 0} q(x) - 1 \le 0$. Equality needs $q(x)/p(x) = 1$ wherever $p > 0$ and no mass of $q$ elsewhere, that is $p = q$. With $q = u$, $0 \le D(p \,\|\, u) = \log_2 K - H(p)$, so $H(p) \le \log_2 K$, with equality iff $p$ is uniform.

> [!question] Exercise 5 (L3)
> Show that, for a sample with empirical distribution $\hat p$, minimizing $D(\hat p \,\|\, q_\theta)$ over $\theta$ gives the maximum likelihood estimate. Check numerically for 7 heads in 10 coin flips with a Bernoulli($\theta$) model, $\theta$ on a grid of step 0.01.

> [!success]- Solution
> $D(\hat p \,\|\, q_\theta) = -H(\hat p) - \frac1n\log_2 L(\theta)$ (Advanced section): the first term is constant, so the minimizer maximizes $L$.
>
> ```python
> emp = {"H": 0.7, "T": 0.3}
> best = min((kl(emp, {"H": t / 100, "T": 1 - t / 100}), t / 100) for t in range(1, 100))
> print(best[1])   # 0.7
> ```
>
> The minimum is at $\theta = 0.7 = 7/10$, the maximum likelihood estimate, where the divergence is 0 because the model reproduces the data exactly.

> [!question] Exercise 6 (L3, Python)
> Build a log-odds PWM (pseudocount 0.5) from the toy sites against the AT-rich background, $w_\ell(b) = \log_2 \frac{p_\ell(b)}{q_{AT}(b)}$. Simulate 20,000 true sites from the profile and 20,000 background 8-mers, and compare their mean scores with $D(p \,\|\, q)$ and $-D(q \,\|\, p)$ summed over columns. What fraction of each group scores at least 5 bits?

> [!success]- Solution
> ```python
> import random
> random.seed(5)
> prof = profile(SITES, pseudocount=0.5)
> w = [{b: math.log2(c[b] / at_rich[b]) for b in "ACGT"} for c in prof]
> def score(word): return sum(wi[b] for wi, b in zip(w, word))
> def draw(dist): return random.choices("ACGT", weights=[dist[b] for b in "ACGT"])[0]
> sites = ["".join(draw(c) for c in prof) for _ in range(20000)]
> background = ["".join(draw(at_rich) for _ in prof) for _ in range(20000)]
> d_pq = sum(kl(c, at_rich) for c in prof)
> d_qp = sum(kl(at_rich, c) for c in prof)
> print(round(sum(map(score, sites)) / len(sites), 2), round(d_pq, 2))             # 8.15 8.15
> print(round(sum(map(score, background)) / len(background), 2), round(-d_qp, 2))  # -9.43 -9.48
> print(round(sum(score(s) >= 5 for s in background) / len(background), 4),
>       round(sum(score(s) >= 5 for s in sites) / len(sites), 4))                   # 0.0036 0.7968
> ```
>
> The means match the divergences (up to simulation noise for the background): true sites average $+D(p \,\|\, q) = 8.15$ bits, background words $-D(q \,\|\, p) = -9.48$ bits. A threshold of 5 bits keeps 80 % of true sites and 0.36 % of background words; the larger the two divergences, the further apart the score distributions and the better any threshold works.

## Mastery checklist

- [ ] 1 Recognized: I can write $D(p \,\|\, q)$, name it relative entropy, and say that it is non-negative and asymmetric.
- [ ] 2 Understood: I can explain it as an average log-odds score, why zeros make it infinite, and why motif information depends on the background.
- [ ] 3 Practiced: I can compute divergences, cross-entropies and Jensen-Shannon divergences in Python, with correct handling of zeros and pseudocounts.
- [ ] 4 Applied: I can compute the information of a real motif against the composition of its own genome and predict the separation of PWM scores for sites and background.
- [ ] 5 Explained: I can prove Gibbs' inequality, derive maximum likelihood as divergence minimization, and teach the link with substitution-matrix relative entropy and mutual information.

## References

[^kl51]: [[Kullback 1951 - On Information and Sufficiency]], *The Annals of Mathematical Statistics* 22(1):79-86 (the divergence as information for discrimination between two distributions; information is not increased by statistical operations and is preserved by sufficient statistics).
[^mackay]: [[Information Theory, Inference, and Learning Algorithms (MacKay)]], part on probability and entropy (relative entropy, Gibbs' inequality, asymmetry).
[^altschul]: [[Altschul 1991 - Amino Acid Substitution Matrices from an Information Theoretic Perspective]], *Journal of Molecular Biology* 219(3):555-565 (log-odds matrices with an implied target distribution, scores in bits, information per aligned pair, matrices adapted to different purposes).
[^schneider]: [[Schneider 1990 - Sequence Logos - A New Way to Display Consensus Sequences]], *Nucleic Acids Research* 18(20):6097-6100 (information content per position in bits, against equiprobable bases).
