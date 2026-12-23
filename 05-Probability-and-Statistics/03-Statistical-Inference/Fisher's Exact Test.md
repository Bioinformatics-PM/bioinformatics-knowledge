---
aliases:
  - Fisher Exact Test
  - Fisher's Exact Probability Test
  - Exact Test of Independence
  - Test exact de Fisher
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypergeometric Distribution]]"
  - "[[Contingency Table]]"
  - "[[Hypothesis Testing]]"
  - "[[P-Value]]"
  - "[[Chi-Square Test]]"
related:
  - "[[Over-Representation Analysis]]"
  - "[[Gene Ontology]]"
  - "[[Gene Set Enrichment Analysis]]"
  - "[[Multiple Testing Correction]]"
  - "[[Permutation Test]]"
  - "[[Effect Size]]"
  - "[[Hardy-Weinberg Equilibrium]]"
  - "[[Genome-Wide Association Study]]"
projects: []
sources:
  - "[[The Design of Experiments (Fisher)]]"
  - "[[Rivals 2007 - Enrichment or Depletion of a GO Category Within a Class of Genes - Which Test]]"
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[Gene Ontology]]"
  - "[[Wigginton 2005 - A Note on Exact Tests of Hardy-Weinberg Equilibrium]]"
---

# Fisher's Exact Test

> [!abstract]
> Fisher's exact test decides whether two yes/no properties are associated in a 2×2 table by computing, exactly, how probable the observed table and more extreme ones would be if they were not. It needs no large-sample approximation, which makes it the standard test for small counts and for Gene Ontology enrichment.

## Definition

**Fisher's exact test** tests independence of the two factors of a 2×2 table **conditionally on its margins**. Given the row and column totals, the table is determined by one cell, and under independence that cell follows a [[Hypergeometric Distribution]]; the p-value is the total probability of the tables at least as extreme as the observed one.[^rivals][^fisher] Applied to a gene list and a Gene Ontology term, the one-sided version is the same test as the hypergeometric test.[^rivals]

## Why it matters

- **Gene Ontology enrichment.** "Are genes annotated to this term over-represented in my list?" is a 2×2 table of genes (in the list or not, annotated or not), tested with Fisher's exact test or the equivalent hypergeometric test ([[Over-Representation Analysis]], [[Gene Ontology]]).[^rivals][^go] The probabilities behind it, and the choice of the gene universe, are in [[Hypergeometric Distribution]]; this note is about the test itself.
- **Small counts.** The chi-square test of independence needs expected counts of at least 5 in each cell;[^os] GO terms, rare variants and small experiments rarely provide them, and the chi-square and binomial approximations are then unreliable.[^rivals]
- **Exact means valid at any sample size.** The test never relies on asymptotics, so its type I error never exceeds the nominal level; the price is conservatism (Core).
- **The same idea elsewhere.** Conditioning on margins to obtain an exact null distribution also gives the exact test of [[Hardy-Weinberg Equilibrium]], which avoids the inflated type I error of the chi-square test on genotype counts.[^wigginton]

## Core (L2)

### The lady tasting tea

Fisher's classic illustration: a lady claims she can tell whether milk or tea was poured first into a cup. She is given 8 cups in random order, 4 of each kind, knows this, and must name the 4 milk-first cups.[^fisher] If she cannot tell the difference, every choice of 4 cups among 8 is equally likely: $\binom{8}{4} = 70$ choices, so naming all 4 correctly has probability $1/70 = 0.014$.[^fisher] The number $k$ of milk-first cups she names correctly is hypergeometric (code below):

| $k$ correct | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| $P(k)$ | 1/70 | 16/70 | 36/70 | 16/70 | 1/70 |

Four correct gives $p = 1/70 = 0.014$; three correct gives $p = P(k \ge 3) = 17/70 = 0.243$, no evidence at all. The design fixes the power before the tea is poured: with 8 cups, one mistake already makes success indistinguishable from guessing.

![[fisher-exact-null-distributions.svg]]

### From a table to a p-value

Write the table and its margins:

|  | Factor B yes | Factor B no | Total |
|---|---|---|---|
| Factor A yes | $a$ | $b$ | $r_1 = a + b$ |
| Factor A no | $c$ | $d$ | $r_2 = c + d$ |
| Total | $c_1 = a + c$ | $c_2 = b + d$ | $n$ |

With the margins fixed, $a$ determines the table and under independence

$$P(a) = \frac{\binom{r_1}{a}\binom{r_2}{c_1 - a}}{\binom{n}{c_1}}, \qquad \max(0, r_1 + c_1 - n) \le a \le \min(r_1, c_1).$$

> [!tip] In plain words
> Count the ways to pick the $c_1$ members of the first column with exactly $a$ from the first row, and divide by all the ways. With two rows of 4 and $c_1 = 4$, all 4 come from the first row 1 time in 70.

- **One-sided, enrichment** ($H_1$: positive association): $p = P(X \ge a)$.
- **One-sided, depletion**: $p = P(X \le a)$.
- **Two-sided**: the hypergeometric distribution is usually asymmetric, so "twice the smaller tail" is not used; the usual rule, followed by SciPy, adds the probabilities of all tables **no more probable** than the observed one (code below).

The test is a permutation test in disguise: fixing the margins and shuffling which items carry factor B gives exactly this distribution ([[Permutation Test]]).

### Bio: Gene Ontology term enrichment

An invented RNA-seq experiment tested 8,000 expressed genes, called 200 differentially expressed, and a GO term annotates 60 of the tested genes, 7 of them in the list:

|  | Annotated to the term | Not annotated | Total |
|---|---|---|---|
| In the list | 7 | 193 | 200 |
| Not in the list | 53 | 7,747 | 7,800 |
| Total | 60 | 7,940 | 8,000 |

If the list ignored the term, $200 \times 60/8{,}000 = 1.5$ annotated genes would be expected in it. Fisher's exact test (code below):

1. **One-sided (enrichment)**: $p = P(X \ge 7) = 6.9 \times 10^{-4}$, identical to the hypergeometric upper tail and to SciPy's `fisher_exact(..., alternative="greater")`.[^rivals]
2. **Two-sided**: also $6.9 \times 10^{-4}$ here, because every table with fewer than 7 overlapping genes is more probable than the observed one.
3. **Effect size**: the odds ratio is about 5.3 (conditional maximum likelihood 5.30, 95 % CI [2.01, 11.90]): the term's genes have about five times the odds of being in the list. Report it, or the fold enrichment $7/1.5 = 4.7$, next to the p-value ([[Effect Size]]).
4. **Not the chi-square.** The chi-square test on the same table gives $p = 5.0 \times 10^{-6}$, about 140 times smaller, because the expected count of 1.5 is far below 5: the approximation is invalid and anti-conservative here.[^os][^rivals]

**Depletion.** A term of 400 genes with only 3 in the list (10 expected) is depleted: lower-tail $p = 0.0085$, two-sided $p = 0.0196$. Depletion is the other one-sided alternative (the lower tail): an analysis that computes only upper tails can never report it.[^rivals]

An enrichment analysis repeats this test for thousands of terms, so its p-values go through [[Multiple Testing Correction]], with the caveats of correlated GO terms discussed in [[Hypergeometric Distribution#Many related terms]].

### Exact, therefore conservative

Because $a$ takes few values, the p-value takes few values, and the test can rarely reject at exactly 5 %. Comparing two groups of 10 with a common success probability $\pi$ (no true difference), the one-sided Fisher test at nominal 5 % actually rejects with probability 0.0045 ($\pi = 0.1$), 0.0186 ($\pi = 0.3$) and 0.0211 ($\pi = 0.5$) (code below): valid, but with a type I error two to ten times below 5 %, and a matching loss of power. The **mid-p** variant counts only half the probability of the observed table, bringing the size to 0.0399 and 0.0439 for $\pi = 0.3$ and 0.5, at the cost of no longer guaranteeing the nominal level. For the same reason, small GO terms can never reach small p-values ([[Hypergeometric Distribution#Discreteness and small terms]]).

## Advanced (L3)

### Why condition on the margins?

Under independence, the probability that an item has factor B is an unknown nuisance parameter $\theta$. Conditioning on the column total removes it: the conditional distribution of $a$ is hypergeometric whatever $\theta$ (Mathematical representation). In the tea experiment the margins are fixed by design (4 and 4); in a GO analysis the list size and the term size are taken as given. Conditioning is justified when the margins say little about the association itself; when they do say something, conditioning wastes information, which is one source of the conservatism above.

### Unconditional alternatives

Tests that do not condition on both margins, such as Barnard's test, maximize the p-value over the nuisance parameter instead. They are also exact (their type I error never exceeds $\alpha$) and less discrete. On the table $\begin{pmatrix} 7 & 3 \\ 2 & 8 \end{pmatrix}$, Fisher's two-sided $p = 0.070$ and Barnard's $p = 0.034$ (code below). They cost more computation, and the conditional test remains the one whose equivalence with the hypergeometric enrichment test is established.[^rivals]

### Effect size inside the test

Under the alternative, the conditional distribution of $a$ is a **noncentral** hypergeometric distribution indexed by the odds ratio $\psi$: $P(a) \propto \binom{r_1}{a}\binom{r_2}{c_1 - a}\psi^a$. Maximizing this conditional likelihood gives the conditional maximum likelihood estimate of $\psi$, and inverting the test gives an exact confidence interval: the values reported by `scipy.stats.contingency.odds_ratio`. With zero cells, the sample odds ratio is 0 or infinite while the exact interval stays informative (Exercise 5).

### Beyond 2×2

The same conditioning defines exact tests for larger $r \times c$ tables, where enumeration becomes expensive and the null distribution is often sampled by Monte Carlo instead ([[Permutation Test]], [[Monte Carlo Method]]).

## Mathematical representation

Let $X_1 \sim \mathrm{Bin}(r_1, \theta)$ and $X_2 \sim \mathrm{Bin}(r_2, \theta)$ be independent (counts of factor B in the two rows, same probability under $H_0$). Then $X_1 + X_2 \sim \mathrm{Bin}(n, \theta)$ and, for $X_1 + X_2 = c_1$,

$$P(X_1 = a \mid X_1 + X_2 = c_1) = \frac{\binom{r_1}{a}\theta^a(1-\theta)^{r_1 - a}\binom{r_2}{c_1 - a}\theta^{c_1 - a}(1-\theta)^{r_2 - c_1 + a}}{\binom{n}{c_1}\theta^{c_1}(1-\theta)^{n - c_1}} = \frac{\binom{r_1}{a}\binom{r_2}{c_1 - a}}{\binom{n}{c_1}}:$$

> [!tip] In plain words
> The unknown probability $\theta$ appears the same number of times on top and at the bottom. Once the total $c_1$ is fixed, only counting is left: in how many ways can $c_1$ items be split between the two rows, with $a$ in the first.

$\theta$ cancels. **p-values**, with $f(x) = P(X = x)$ on the support $S$: $p_{\ge} = \sum_{x \ge a} f(x)$, $p_{\le} = \sum_{x \le a} f(x)$, $p_{2} = \sum_{x \in S:\ f(x) \le f(a)} f(x)$, and mid-p $= p_{\ge} - \tfrac12 f(a)$. **Size**: for a rejection region $R = \{(x_1, x_2) : p(x_1, x_2) \le \alpha\}$, the actual type I error at $\theta$ is $\sum_{R} \mathrm{Bin}(x_1; r_1, \theta)\,\mathrm{Bin}(x_2; r_2, \theta) \le \alpha$.

## Computational representation

```python
from math import comb

import numpy as np
from scipy import stats


def table_probability(a, row1, col1, n):
    """P(top-left cell = a) given the margins: row 1 total, column 1 total, grand total n."""
    return comb(row1, a) * comb(n - row1, col1 - a) / comb(n, col1)


def fisher_exact_2x2(a, b, c, d):
    """Fisher's exact test of [[a, b], [c, d]]: one-sided (greater, less) and two-sided p-values."""
    row1, col1, n = a + b, a + c, a + b + c + d
    support = range(max(0, row1 + col1 - n), min(row1, col1) + 1)
    probs = {x: table_probability(x, row1, col1, n) for x in support}
    greater = sum(p for x, p in probs.items() if x >= a)
    less = sum(p for x, p in probs.items() if x <= a)
    # two-sided: all tables at most as probable as the observed one (small tolerance for rounding)
    two_sided = sum(p for p in probs.values() if p <= probs[a] * (1 + 1e-7))
    return greater, less, min(1.0, two_sided)


# 1. The lady tasting tea: 8 cups, 4 with milk first; she names 4 as milk first
for k in range(5):
    print(f"{k} correct: probability {table_probability(k, 4, 4, 8) * 70:.0f}/70")
print("p for 4 correct:", round(fisher_exact_2x2(4, 0, 0, 4)[0], 4), "| p for 3 correct:", round(fisher_exact_2x2(3, 1, 1, 3)[0], 4))

# 2. GO enrichment (invented): 8,000 tested genes, 200 in the list, 60 annotated to the term, 7 in both
table = [[7, 193], [53, 7_747]]      # rows: in list / not; columns: annotated / not
greater, less, two = fisher_exact_2x2(7, 193, 53, 7_747)
print(f"expected overlap {200 * 60 / 8000}; one-sided p {greater:.2e}, two-sided p {two:.2e}")
print(f"scipy greater {stats.fisher_exact(table, alternative='greater').pvalue:.2e}, "
      f"two-sided {stats.fisher_exact(table).pvalue:.2e}, hypergeometric sf {stats.hypergeom.sf(6, 8000, 60, 200):.2e}")
res = stats.contingency.odds_ratio(table)            # conditional maximum likelihood estimate
ci = res.confidence_interval()
print(f"sample OR {7 * 7747 / (193 * 53):.2f}; conditional MLE {res.statistic:.2f}, 95 % CI [{ci.low:.2f}, {ci.high:.2f}]")
print(f"chi-square without correction p {stats.chi2_contingency(table, correction=False).pvalue:.2e}, "
      f"expected counts min {stats.contingency.expected_freq(table).min():.1f}")

# 3. Depletion: a term of 400 genes with only 3 in the list (expected 10)
greater, less, two = fisher_exact_2x2(3, 197, 397, 7_403)
print(f"depletion: expected {200 * 400 / 8000}, lower-tail p {less:.4f}, two-sided p {two:.4f}, "
      f"scipy two-sided {stats.fisher_exact([[3, 197], [397, 7_403]]).pvalue:.4f}")

# 4. Exact but conservative: true type I error of the one-sided test, 10 vs 10, common probability pi
def size(pi, n=10, alpha=0.05, mid=False):
    total = 0.0
    for x1 in range(n + 1):
        for x2 in range(n + 1):
            g = fisher_exact_2x2(x1, n - x1, x2, n - x2)[0]
            if mid:   # mid-p: count only half of the probability of the observed table
                g -= 0.5 * table_probability(x1, n, x1 + x2, 2 * n)
            if g <= alpha:
                total += stats.binom.pmf(x1, n, pi) * stats.binom.pmf(x2, n, pi)
    return total


for pi in (0.1, 0.3, 0.5):
    print(f"pi = {pi}: actual size of the 5 % Fisher test {size(pi):.4f}, mid-p version {size(pi, mid=True):.4f}")

# 5. Conditional (Fisher) and unconditional (Barnard) exact tests on one small table
small = [[7, 3], [2, 8]]
print(f"Fisher two-sided {stats.fisher_exact(small).pvalue:.4f}, Barnard two-sided {stats.barnard_exact(small).pvalue:.4f}")
```

```text
0 correct: probability 1/70
1 correct: probability 16/70
2 correct: probability 36/70
3 correct: probability 16/70
4 correct: probability 1/70
p for 4 correct: 0.0143 | p for 3 correct: 0.2429
expected overlap 1.5; one-sided p 6.91e-04, two-sided p 6.91e-04
scipy greater 6.91e-04, two-sided 6.91e-04, hypergeometric sf 6.91e-04
sample OR 5.30; conditional MLE 5.30, 95 % CI [2.01, 11.90]
chi-square without correction p 4.99e-06, expected counts min 1.5
depletion: expected 10.0, lower-tail p 0.0085, two-sided p 0.0196, scipy two-sided 0.0196
pi = 0.1: actual size of the 5 % Fisher test 0.0045, mid-p version 0.0051
pi = 0.3: actual size of the 5 % Fisher test 0.0186, mid-p version 0.0399
pi = 0.5: actual size of the 5 % Fisher test 0.0211, mid-p version 0.0439
Fisher two-sided 0.0698, Barnard two-sided 0.0335
```

The hand-written function agrees with SciPy's `fisher_exact` and with the hypergeometric survival function. Note the argument order of `stats.hypergeom(M, n, N)`: population, marked items, draws ([[Hypergeometric Distribution#Computational representation]]).

## Worked example

> [!example] Rare-variant carriers in a small case-control study (invented)
> Among 500 cases, 6 carry a rare loss-of-function variant; among 500 controls, none do.
> 1. **Table**: $\begin{pmatrix} 6 & 494 \\ 0 & 500 \end{pmatrix}$, margins 500, 500 and 6 carriers in total. The expected number of carriers among cases is 3, below 5 in two cells: use the exact test.[^os]
> 2. **Null distribution**: given 6 carriers among 1,000 people, the number among cases is hypergeometric. All 6 in cases has probability $\binom{500}{6}/\binom{1000}{6} = 0.0154$; by symmetry, all 6 in controls has the same probability.
> 3. **p-values**: one-sided $p = 0.0154$; two-sided $p = 0.0308$, the two equally extreme tables (code in Exercise 5).
> 4. **Effect size**: the sample odds ratio is infinite (a zero cell), but the exact 95 % interval is $[1.18, \infty)$: the data say "some increase in odds", not "infinite risk".
> 5. **Fragility**: with one control carrier the two-sided p becomes 0.124. Six carriers are a thin basis; rare-variant studies therefore pool variants across a gene, and still need [[Multiple Testing Correction]] across genes.

## Common misconceptions

> [!warning] "Exact means the type I error is exactly 5 %"
> Exact means the p-value is computed from the exact null distribution, so the type I error is **at most** 5 %. With discrete data it is usually well below (0.0045 to 0.021 in the example above): the test is conservative.[^rivals]

> [!warning] "Fisher's test is only for small samples"
> It is valid at any sample size; the chi-square test is a large-sample approximation to it. With modern computers the exact test is cheap for most 2×2 tables, including GO tables with thousands of genes.

> [!warning] "The two-sided p-value is twice the one-sided one"
> The null distribution is asymmetric. For the depleted GO term, twice the lower tail is 0.0169, the two-sided p-value 0.0196; for the enriched term, two-sided and one-sided coincide.

> [!warning] "A smaller p-value means a more enriched term"
> A large term with a modest enrichment can get a smaller p-value than a small term with a large one. Report the odds ratio or fold enrichment with the p-value ([[Effect Size]]).

## Exercises

> [!question] Exercise 1 (L2)
> Fisher's tea experiment is redone with 6 cups (3 milk-first), and the lady names all 3 correctly. What is the p-value? Can this design ever give $p < 0.05$?

> [!success]- Solution
> There are $\binom{6}{3} = 20$ equally likely choices, so all correct has $p = 1/20 = 0.05$. No outcome is more extreme, so the design can never give $p < 0.05$: like a rank test with 3 against 3 ([[Student's t-Test]], [[Wilcoxon Rank-Sum Test]]), it cannot succeed at that level whatever happens.

> [!question] Exercise 2 (L2)
> Compute by hand the one-sided p-value of $\begin{pmatrix} 3 & 0 \\ 1 & 4 \end{pmatrix}$ (enrichment).

> [!success]- Solution
> Margins: $r_1 = 3$, $c_1 = 4$, $n = 8$. $a$ can be at most $\min(3, 4) = 3$, so $p = P(a = 3) = \binom{3}{3}\binom{5}{1}/\binom{8}{4} = 5/70 = 0.0714$.

> [!question] Exercise 3 (L2, Python)
> For the enriched (7 of 60) and the depleted (3 of 400) GO terms, compare the two-sided p-value of `fisher_exact_2x2` with twice the relevant one-sided p-value. Explain the difference.

> [!success]- Solution
> ```python
> g, l, t = fisher_exact_2x2(7, 193, 53, 7_747)
> print(f"{t:.3e} {2 * g:.3e}")          # 6.906e-04 1.381e-03
> g, l, t = fisher_exact_2x2(3, 197, 397, 7_403)
> print(f"{l:.4f} {t:.4f} {2 * l:.4f}")  # 0.0085 0.0196 0.0169
> ```
> For the enriched term, the lower tail contains no table as improbable as the observed one, so the two-sided p equals the one-sided p; doubling would double it for nothing. For the depleted term, the upper tail (large overlaps) contains improbable tables whose probabilities add more than the lower tail did. Two-sided p-values follow the shape of the distribution, not a factor of 2.

> [!question] Exercise 4 (L3)
> Using the Mathematical representation, explain why the p-value of Fisher's test does not depend on the unknown overall frequency $\theta$ of factor B, and what would go wrong if one instead plugged in an estimate of $\theta$ and used two binomial distributions.

> [!success]- Solution
> Conditionally on $X_1 + X_2 = c_1$, all factors involving $\theta$ cancel, so the null distribution of $a$ is the same for every $\theta$: the p-value is exact. Plugging in $\hat\theta = c_1/n$ treats an estimate as known; with small counts the binomial tail probabilities then depend on a noisy $\hat\theta$ and the type I error is no longer controlled. Unconditional exact tests avoid this by taking the worst case over $\theta$ instead.

> [!question] Exercise 5 (L3, Python)
> For the worked example (6 carriers among 500 cases), compute Fisher's two-sided p-value, the uncorrected chi-square p-value and the conditional odds ratio with its exact interval, for 0, 1 and 2 carriers among 500 controls.

> [!success]- Solution
> ```python
> for ctrl_carriers in (0, 1, 2):
>     t = [[6, 494], [ctrl_carriers, 500 - ctrl_carriers]]
>     res = stats.contingency.odds_ratio(t)
>     ci = res.confidence_interval()
>     print(f"6 vs {ctrl_carriers} carriers: Fisher two-sided p {stats.fisher_exact(t).pvalue:.4f}, "
>           f"chi-square p {stats.chi2_contingency(t, correction=False).pvalue:.4f}, "
>           f"conditional OR {res.statistic:.2f}, 95 % CI [{ci.low:.2f}, {ci.high:.2f}]")
> # 6 vs 0 carriers: Fisher two-sided p 0.0308, chi-square p 0.0140, conditional OR inf, 95 % CI [1.18, inf]
> # 6 vs 1 carriers: Fisher two-sided p 0.1237, chi-square p 0.0579, conditional OR 6.05, 95 % CI [0.73, 279.33]
> # 6 vs 2 carriers: Fisher two-sided p 0.2871, chi-square p 0.1556, conditional OR 3.02, 95 % CI [0.54, 30.75]
> ```
> The chi-square p-values are about half the exact ones: with expected counts of 3 to 4 the approximation is anti-conservative. The exact intervals show how little six carriers say: the odds ratio is compatible with anything from no effect to a several-hundred-fold increase once a single control carrier appears.

## Mastery checklist

- [ ] 1 Recognized: I can state what Fisher's exact test tests, on which table, and name its null distribution.
- [ ] 2 Understood: I can explain conditioning on the margins, the one- and two-sided p-values, and why the test is conservative.
- [ ] 3 Practiced: I can compute the test by hand for small tables and in Python, with the conditional odds ratio and its interval.
- [ ] 4 Applied: I ran an enrichment analysis of a real gene list, chose the universe and the alternative deliberately, and reported odds ratios with adjusted p-values.
- [ ] 5 Explained: I can teach why the exact test and the hypergeometric test coincide, when the chi-square approximation fails, and what mid-p and unconditional tests change.

## References

[^fisher]: [[The Design of Experiments (Fisher)]], 1935: the lady tasting tea (8 cups, 4 of each kind; probability 1/70 of a fully correct guess).
[^rivals]: [[Rivals 2007 - Enrichment or Depletion of a GO Category Within a Class of Genes - Which Test]], *Bioinformatics* 23(4):401-407: equivalence of the hypergeometric and Fisher's exact tests; the chi-square and binomial tests as large-sample approximations; one- and two-sided p-values, enrichment and depletion; discreteness and conservatism.
[^os]: [[Introductory Statistics (OpenStax)]], 2nd ed., chi-square test of independence (expected counts of at least 5 in each cell).
[^go]: [[Gene Ontology]], the knowledgebase of terms and gene annotations.
[^wigginton]: [[Wigginton 2005 - A Note on Exact Tests of Hardy-Weinberg Equilibrium]]: exact test from the probability of each heterozygote count given the allele counts; inflated type I error of the chi-square test.
