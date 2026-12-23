---
aliases:
  - Simpson's Reversal
  - Yule-Simpson Effect
  - Amalgamation Paradox
  - Paradoxe de Simpson
tags:
  - type/concept
  - domain/statistics
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Contingency Table]]"
  - "[[Correlation]]"
  - "[[Scatter Plot]]"
  - "[[Conditional Probability]]"
  - "[[Law of Total Probability]]"
related:
  - "[[Confounding]]"
  - "[[Causality]]"
  - "[[Batch Effect]]"
  - "[[Batch Effect Correction]]"
  - "[[Population Stratification]]"
  - "[[Multiple Linear Regression]]"
  - "[[Design Matrix]]"
  - "[[Randomized Block Design]]"
  - "[[Linear Mixed Model]]"
  - "[[Meta-Analysis]]"
  - "[[Selection Bias]]"
projects: []
sources:
  - "[[Stanford Encyclopedia of Philosophy]]"
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
  - "[[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]]"
---

# Simpson's Paradox

> [!abstract]
> An association measured on pooled data can vanish or reverse inside every subgroup, because the groups being compared are made of different mixtures of subgroups; whether the pooled or the subgroup answer is right is a causal question, not an arithmetic one.

## Definition

**Simpson's paradox** is the situation where an association between two variables in a population emerges, disappears or reverses when the population is divided into subpopulations.[^sep] The name comes from Simpson's 1951 paper "The interpretation of interaction in contingency tables"; Yule described the phenomenon earlier, in 1903.[^sep] It follows from the [[Law of Total Probability]]: a pooled rate is a weighted average of subgroup rates, and the weights can differ between the groups compared.[^blitz]

## Why it matters

- **Batches.** When processing batches are unbalanced across conditions, pooled comparisons mix batch and biology; batch effects aligned with outcomes lead to false conclusions in high-throughput studies.[^leek] See [[Batch Effect]].
- **Populations.** In a genetic association study, cases and controls drawn in different proportions from populations with different allele frequencies produce associations with no biological link; principal components of the genotypes are used to correct for this stratification.[^price] See [[Population Stratification]], [[Contingency Table#Deeper (L2)]].
- **Any pooled sample.** Correlations across cells of several types, across tissues, or across studies can reflect differences between the groups rather than a relation within any of them, one reason to combine studies through within-study estimates rather than pooled raw data ([[Meta-Analysis]]).
- **Beyond biology.** The paradox is a standard objection in analyses of discrimination, such as admissions data, and a central example of why statistical regularities do not license causal conclusions on their own.[^sep]

## Core (L2)

### A reversal in a table

Invented quality-control results for a new and an old library protocol, in two tissues:

| Tissue | Old protocol: passed / total | New protocol: passed / total |
|---|---|---|
| blood | 180 / 200 = 0.90 | 47 / 50 = 0.94 |
| biopsy | 30 / 50 = 0.60 | 130 / 200 = 0.65 |
| **pooled** | **210 / 250 = 0.84** | **177 / 250 = 0.708** |

The new protocol does better in blood **and** in biopsies, yet worse overall. The reason is the mixture: 80 % of the new protocol's samples are biopsies, the hard tissue, against 20 % of the old one's. Each pooled rate is a weighted average of the two tissue rates, with weights that differ between protocols.

Two conditions are needed for the pooled comparison to mislead: the third variable (tissue) must affect the outcome (biopsies fail more), **and** it must be distributed differently between the groups compared (the new protocol got more biopsies). If either is absent, no reversal can occur (Mathematical representation).

### A reversal in a scatter plot

![[simpsons-paradox-batch-correlation.svg]]

Within each processing batch, gene B falls when gene A rises (r between −0.79 and −0.90). Each batch also shifts both genes up, so across batches high A goes with high B, and the pooled correlation is +0.81. Read on the pooled data, "A and B are co-expressed" is a statement about batches.

### What to do

1. **Look for it.** Color or facet every scatter plot and split every table by the known grouping variables: batch, population, tissue, sex, sequencing run ([[Exploratory Data Analysis]]).
2. **Compare within groups.** Report stratum-specific associations, or a summary that combines them (a model with the stratum as a covariate, Advanced).
3. **Decide which answer answers the question.** If the third variable is a cause of both the grouping and the outcome (tissue drives protocol choice and failure; batch shifts both genes), compare within strata. If it lies on the path from cause to outcome (a mediator), stratifying removes part of the effect you want. If it is a consequence of both (a collider, such as passing a selection step), stratifying on it creates an association. These rules are developed in [[Causality#Advanced (L3)]] and [[Confounding]].

## Advanced (L3)

### Balance prevents reversal

If the subgroup weights are the same in the two groups, $P(k \mid T) = P(k \mid C)$ for every stratum $k$, the pooled difference is a weighted average of the stratum differences with common weights, so it cannot have the opposite sign to all of them. This is the statistical content of balanced and randomized allocation: process controls and treated samples together in every batch ([[Randomized Block Design]], [[Design Matrix#Core (L2)]]). When batch and condition are completely confounded, no analysis can separate them.[^leek]

### Within and between

For continuous variables the law of total covariance splits the pooled covariance into a within-group part and a between-group part:

$$\operatorname{Cov}(A, B) = \mathbb{E}\big[\operatorname{Cov}(A, B \mid G)\big] + \operatorname{Cov}\big(\mathbb{E}[A \mid G], \mathbb{E}[B \mid G]\big).$$

> [!tip] In plain words
> Within each batch, B falls as A rises, so the first term is negative. Between batches, those with more A on average also have more B, so the second is positive, and much larger here. The pooled data show a rise that no batch shows.

In the figure the within part is $-0.255$ and the between part $+2.768$ (Computational representation): the batch means dominate. Regressing B on A with one intercept per batch (`~ batch + A`) estimates the common within-batch slope ($-0.55$ instead of $+0.66$ pooled); a [[Linear Mixed Model]] treats the batch intercepts as random. Crude and adjusted coefficients answer different questions ([[Multiple Linear Regression]]), and centering each gene within its batch, the simplest batch correction, removes the between part entirely (Exercise 4, [[Batch Effect Correction]]).

### No stopping rule

Splitting by tissue can reverse an association; splitting each tissue by sex can reverse it again. The data contain no rule saying which partition is the right one: that choice comes from the causal structure of the problem, which is why the paradox is a problem for any inference from statistical regularities to causes.[^sep]

## Mathematical representation

- **Rates and weights.** Groups $T$ and $C$, strata $k = 1, \dots, K$, binary outcome $S$. Stratum rates $p_{gk} = P(S \mid g, k)$ and weights $w_{gk} = P(k \mid g)$, $\sum_k w_{gk} = 1$. By the law of total probability,[^blitz]
$$P(S \mid g) = \sum_{k=1}^{K} w_{gk}\, p_{gk}.$$
  > [!tip] In plain words
  > The overall rate averages the stratum rates, weighted by how the group is spread over the strata. With the same rates, 90 % and 50 %, a group with 80 % of its members in the first stratum gets 82 %, one with 20 % there gets 58 %.
- **Reversal.** $p_{Tk} > p_{Ck}$ for every $k$, yet $\sum_k w_{Tk} p_{Tk} < \sum_k w_{Ck} p_{Ck}$.
- **Proposition.** If $w_{Tk} = w_{Ck} = w_k$ for all $k$, no reversal is possible. *Proof:* $P(S \mid T) - P(S \mid C) = \sum_k w_k (p_{Tk} - p_{Ck})$, a sum of terms that are all $\ge 0$ when every stratum favors $T$, and $> 0$ for at least one $k$ with $w_k > 0$. $\square$
- **Standardization.** Applying both groups' stratum rates to one common set of weights $v_k$ (a reference mixture) gives comparable summaries $\sum_k v_k p_{gk}$.
- **Law of total covariance.** With $\mu_A(G) = \mathbb{E}[A \mid G]$ and $\mu_B(G) = \mathbb{E}[B \mid G]$, write $A - \mathbb{E}A = (A - \mu_A(G)) + (\mu_A(G) - \mathbb{E}A)$ and the same for $B$. Expanding $\mathbb{E}[(A - \mathbb{E}A)(B - \mathbb{E}B)]$, the cross terms vanish because $\mathbb{E}[A - \mu_A(G) \mid G] = 0$, leaving the within and between terms above. The pooled correlation takes the sign of their sum, which can be opposite to the sign of every within-group covariance.

## Computational representation

The table reversal and the scatter-plot reversal of the figure, with invented data.

```python
# Part 1: proportions (invented: samples passing QC, by protocol and tissue)
table = {("blood", "old"): (180, 200), ("blood", "new"): (47, 50),
         ("biopsy", "old"): (30, 50), ("biopsy", "new"): (130, 200)}

def rate(pairs):
    passed, total = map(sum, zip(*pairs))
    return passed / total

for tissue in ("blood", "biopsy"):
    print(tissue, {p: round(rate([table[(tissue, p)]]), 3) for p in ("old", "new")})
print("pooled", {p: round(rate([table[(t, p)] for t in ("blood", "biopsy")]), 3) for p in ("old", "new")})
print("share of biopsies", {p: table[("biopsy", p)][1] / 250 for p in ("old", "new")})

# Part 2: two genes measured in 24 samples from 3 batches (invented)
import numpy as np
rng = np.random.default_rng(3)
batch = np.repeat([0, 1, 2], 8)
shift = np.array([5.0, 7.0, 9.0])[batch]                  # batch moves both genes up
u = rng.normal(0, 0.6, 24)
a = shift + u                                             # gene A, log2 expression
b = shift - 0.6 * u + rng.normal(0, 0.25, 24)             # gene B falls as A rises, within a batch

r = lambda x, y: round(float(np.corrcoef(x, y)[0, 1]), 2)
print("pooled r", r(a, b), "| within-batch r", [r(a[batch == k], b[batch == k]) for k in range(3)])
X_pool = np.column_stack([np.ones(24), a])
X_adj = np.column_stack([np.eye(3)[batch], a])            # one intercept per batch, common slope
print("slope pooled", round(np.linalg.lstsq(X_pool, b, rcond=None)[0][1], 2),
      "| adjusted for batch", round(np.linalg.lstsq(X_adj, b, rcond=None)[0][3], 2))
# law of total covariance: Cov(A, B) = E[Cov(A, B | batch)] + Cov(E[A | batch], E[B | batch])
cov = lambda x, y: float(np.mean((x - x.mean()) * (y - y.mean())))
within = np.mean([cov(a[batch == k], b[batch == k]) for k in range(3)])
mA = np.array([a[batch == k].mean() for k in range(3)])[batch]
mB = np.array([b[batch == k].mean() for k in range(3)])[batch]
print("total", round(cov(a, b), 3), "= within", round(within, 3), "+ between", round(cov(mA, mB), 3))
```

Output:

```text
blood {'old': 0.9, 'new': 0.94}
biopsy {'old': 0.6, 'new': 0.65}
pooled {'old': 0.84, 'new': 0.708}
share of biopsies {'old': 0.2, 'new': 0.8}
pooled r 0.81 | within-batch r [-0.9, -0.79, -0.82]
slope pooled 0.66 | adjusted for batch -0.55
total 2.513 = within -0.255 + between 2.768
```

The batch-adjusted fit uses the design matrix of `~ 0 + batch + A`: three batch indicator columns and A ([[Design Matrix]]). Its slope is the common within-batch slope; the pooled fit mixes it with the line through the batch means.

## Worked example

> [!example] Which protocol should the lab adopt? (invented data of the table)
> 1. **Stratify.** In blood, new 0.94 against old 0.90; in biopsies, 0.65 against 0.60. The new protocol is better by 4 to 5 points in both tissues.
> 2. **Explain the pooled result.** Pooled, new 0.708 against old 0.84, because 80 % of new-protocol samples were biopsies against 20 % for the old one. Tissue drives both the protocol used and the chance of failure: it is a common cause, so the within-tissue comparison answers "which protocol is better?".
> 3. **Standardize.** For a planned mix of half blood, half biopsies: old $0.5 \times 0.90 + 0.5 \times 0.60 = 0.75$, new $0.5 \times 0.94 + 0.5 \times 0.65 = 0.795$. Same mixture, fair comparison.
> 4. **Answer the other question too.** "What fraction of next month's samples will pass?" needs next month's tissue mixture, not the past one of either protocol.
> 5. **Prevent it next time.** Assign protocols within each tissue at random, in equal proportions: with equal weights, no reversal is possible.

## Common misconceptions

> [!warning] "The stratified table is always the right one"
> Only when the stratifying variable is a common cause of grouping and outcome. Stratifying on a mediator removes part of the effect; stratifying on a collider, or on a variable that defines which samples were kept, creates an association ([[Selection Bias]]).

> [!warning] "A larger sample would remove the paradox"
> The reversal is a bias from unequal mixtures, not random error. With ten times more samples in the same proportions, the pooled and stratified answers disagree just as much, only more precisely.

> [!warning] "It is a rare curiosity"
> It needs only a variable that affects the outcome and is unevenly distributed between the groups compared. Unbalanced batches, recruitment from several populations and samples pooled across cell types provide exactly that in everyday omics data.

## Exercises

> [!question] Exercise 1 (L2)
> Invented response rates of cell lines to drugs A and B. Haematological lines: A 19/20, B 90/100. Solid-tumour lines: A 30/100, B 4/20. Compute the rates by lineage and pooled. Then compare the drugs on a reference mixture of 50 % of each lineage.

> [!success]- Solution
> Haematological: A 0.95, B 0.90. Solid: A 0.30, B 0.20. A is better in both lineages. Pooled: A $49/120 = 0.408$, B $94/120 = 0.783$: B looks far better, because 83 % of A's lines are solid tumours (hard to treat) against 17 % of B's. Standardized to 50/50: A $0.5 \times 0.95 + 0.5 \times 0.30 = 0.625$, B $0.5 \times 0.90 + 0.5 \times 0.20 = 0.55$: A is better, as in each stratum.

> [!question] Exercise 2 (L2)
> Prove that if every stratum has the same share of samples in both groups, the pooled difference in rates lies between the smallest and the largest stratum difference.

> [!success]- Solution
> With common weights $w_k \ge 0$, $\sum_k w_k = 1$: $P(S \mid T) - P(S \mid C) = \sum_k w_k \Delta_k$ with $\Delta_k = p_{Tk} - p_{Ck}$. A weighted average with non-negative weights summing to 1 lies between $\min_k \Delta_k$ and $\max_k \Delta_k$. In particular, if all $\Delta_k > 0$ the pooled difference is positive: balance rules out reversal.

> [!question] Exercise 3 (L2)
> Stratify or not? (a) Comparing two genes' co-expression across samples from four sequencing runs that shift all genes. (b) Estimating the effect of a drug on survival, when the drug works by shrinking tumours, and you consider adjusting for tumour size measured after treatment. (c) Studying the association between RNA quality and condition using only libraries that passed a QC filter which depends on both.

> [!success]- Solution
> (a) Stratify (or adjust for run): the run is a common cause of both genes' levels. (b) Do not adjust if the question is the drug's total effect: post-treatment tumour size is a mediator, and adjusting removes the very path by which the drug works. (c) The filter is a collider: restricting to passed libraries can create an association between quality and condition that does not exist among all libraries. Analyze all libraries, or model the selection. Details in [[Causality#Advanced (L3)]].

> [!question] Exercise 4 (L3, Python)
> With `a`, `b` and `batch` from the code above, center each gene within its batch (subtract the batch mean) and recompute the pooled correlation. Relate the result to the law of total covariance and to batch correction.

> [!success]- Solution
> ```python
> ac = a - np.array([a[batch == k].mean() for k in range(3)])[batch]   # centre each gene within its batch
> bc = b - np.array([b[batch == k].mean() for k in range(3)])[batch]
> print("pooled r after within-batch centring", round(float(np.corrcoef(ac, bc)[0, 1]), 2))
> # pooled r after within-batch centring -0.84
> ```
>
> Centering sets every batch mean to 0, so the between term $\operatorname{Cov}(\mathbb{E}[A \mid G], \mathbb{E}[B \mid G])$ becomes 0 and only the within term remains: the pooled correlation turns negative, close to the within-batch values. This is what the simplest batch correction does, and why it is safe only when batches are balanced across conditions: if one batch held all treated samples, centering would also remove the treatment effect ([[Batch Effect Correction]]).

> [!question] Exercise 5 (L3)
> A colleague splits the protocol data by tissue, sees the reversal, then splits each tissue by operator and finds the old protocol better again in three of four cells. Which comparison is correct? What would settle it?

> [!success]- Solution
> The data alone cannot say: each further split can flip the comparison, and nothing in the counts identifies the right partition. The answer depends on how operator and tissue relate to protocol and outcome: if operators chose the protocol and also differ in skill, operator is a further common cause and the finer split is the relevant one; if operators were assigned after the protocol and do not affect failure, the finer cells only add noise. The clean solution is design: randomize protocols within tissue and operator, so that weights are equal in every stratum.[^sep]

## Mastery checklist

- [ ] 1 Recognized: I can state the paradox and give one table and one scatter-plot example.
- [ ] 2 Understood: I can explain it as unequal weights in a weighted average, and why balance prevents it.
- [ ] 3 Practiced: I can compute stratified, pooled and standardized rates, within and between covariance, and a batch-adjusted slope in Python.
- [ ] 4 Applied: on a real dataset I color plots and split tables by batch, population or tissue before reporting any pooled association.
- [ ] 5 Explained: I can teach why the right answer depends on causal structure (confounder, mediator, collider) and why no stratification rule can be read from the data.

## References

[^sep]: [[Stanford Encyclopedia of Philosophy]], entry "Simpson's Paradox" (first published 2021, substantive revision 2026): definition; Simpson 1951 as the origin of the name and Yule 1903 as a precursor; relevance to analyses of discrimination (Bickel, Hammel and O'Connell 1975) and to causal inference from statistical regularities.
[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 2 "Conditional Probability" (law of total probability; Simpson's paradox).
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], Leek JT et al., *Nature Reviews Genetics* 11(10):733-739 (batch effects confounded with outcomes; balanced design).
[^price]: [[Price 2006 - Principal Components Analysis Corrects for Stratification in Genome-Wide Association Studies]], Price AL et al., *Nature Genetics* 38(8):904-909.
