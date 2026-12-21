---
aliases:
  - Indicator Variable
  - Dummy Coding
  - Treatment Coding
  - Reference Coding
  - One-Hot Encoding
  - Variable indicatrice
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Multiple Linear Regression]]"
  - "[[Design Matrix]]"
  - "[[Linear Independence]]"
  - "[[Matrix Rank]]"
  - "[[Genotype]]"
related:
  - "[[Interaction Effect]]"
  - "[[Analysis of Variance]]"
  - "[[Linear Contrast]]"
  - "[[Multicollinearity]]"
  - "[[Dominance]]"
  - "[[Single Nucleotide Polymorphism]]"
  - "[[Student's t-Test]]"
  - "[[Differential Expression Analysis]]"
  - "[[Expression Quantitative Trait Locus]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Linear Mixed Model]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]]"
  - "[[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]]"
  - "[[Shabalin 2012 - Matrix eQTL]]"
---

# Dummy Variable

> [!abstract]
> A dummy variable is a 0/1 column that says whether a sample belongs to one level of a categorical predictor. A factor with $k$ levels enters a linear model as $k - 1$ dummies plus the intercept: the intercept is the mean of the reference level, and each dummy coefficient is a difference from it.

## Definition

A **dummy** (or **indicator**) **variable** takes the value 1 for observations in a given level of a qualitative predictor and 0 otherwise. A factor with $k$ levels is entered as $k - 1$ dummy variables; the level left without a dummy is the **reference** (baseline) level, whose mean is estimated by the intercept, and each dummy coefficient is the difference between its level and the reference.[^isl3] Indicator columns with a reference level are how design matrices for gene expression experiments encode conditions, tissues and batches.[^law]

## Why it matters

- **Every label in a sample sheet becomes dummies.** Condition, tissue, batch, sex and strain enter the [[Design Matrix]] this way, and the coefficient a [[Differential Expression Analysis]] reports as "the fold change" is a difference from whichever level is the reference.[^law]
- **Genotype is categorical too.** An association or eQTL test can treat the three genotypes of a SNP as groups (two dummies) or as an allele count (one numeric column). Matrix eQTL offers both, as "ANOVA" or "additive" genotype effects;[^shabalin] case-control analyses use the matching 2-df genotypic test and 1-df trend test.[^clarke]
- **The grammar of bigger models.** [[Analysis of Variance]] is regression on dummies, and an [[Interaction Effect]] between two factors is a product of their dummies.

## Core (L2)

### Two levels

With $x_i = 1$ for treated and $0$ for control samples, $y = \beta_0 + \beta_1 x + \varepsilon$ gives $E[y \mid \text{control}] = \beta_0$ and $E[y \mid \text{treated}] = \beta_0 + \beta_1$. Least squares returns $\hat\beta_0 = \bar y_{\text{control}}$ and $\hat\beta_1 = \bar y_{\text{treated}} - \bar y_{\text{control}}$, and the $t$ test of $\beta_1$ is the equal-variance two-sample [[Student's t-Test]] (Exercise 3).

### $k$ levels: one reference, $k - 1$ dummies

Invented log2 expression of one gene in liver, brain and muscle (4 samples each), with liver as reference:

| Tissue | intercept | brain | muscle | Mean in the model | Fitted |
|---|---:|---:|---:|---|---:|
| liver | 1 | 0 | 0 | $\beta_0$ | 5.05 |
| brain | 1 | 1 | 0 | $\beta_0 + \beta_{\text{brain}}$ | 8.15 |
| muscle | 1 | 0 | 1 | $\beta_0 + \beta_{\text{muscle}}$ | 6.05 |

![[dummy-variable-reference-offsets.svg]]

$\hat\beta_{\text{brain}} = 3.10$ says brain exceeds liver by 3.10 log2 units, about 8.6-fold. Three consequences of reading coefficients this way:

- Each dummy's $t$ test compares **one level with the reference**, nothing else.
- Brain versus muscle is $\beta_{\text{brain}} - \beta_{\text{muscle}} = 2.10$, a [[Linear Contrast]].
- "Does tissue matter at all?" is a joint $F$ test of the $k - 1$ dummy coefficients ([[Analysis of Variance]]).

**Choosing the reference.** Pick the natural comparator: untreated, wild type, healthy tissue. A program given text labels must pick one somehow (the code below takes the first in alphabetical order), so set it explicitly. Changing the reference changes the coefficients, not the fitted values ([[Design Matrix#Reparameterizing changes the coefficients, not the fit|reparameterization]]).

### Why $k - 1$: the dummy variable trap

With an intercept and all $k$ dummies, every row's dummies sum to 1, so the dummy columns add up to the intercept column. The columns are linearly dependent ([[Linear Independence]]): the $12 \times 4$ tissue matrix has rank 3 ([[Matrix Rank]]), and no unique least-squares solution exists. Two valid repairs: drop one dummy (reference coding, above) or drop the intercept and keep $k$ dummies, one mean per group ([[Design Matrix]]).

### Never code categories as 1, 2, 3

One numeric column with liver = 1, brain = 2, muscle = 3 forces the tissues into that order with equal steps. On the same data it fits 5.92, 6.42 and 6.92 instead of 5.05, 8.15 and 6.05 (Computational representation): the labels became a fake dose.

### Bio: genotype as a factor or as a count

At a biallelic SNP each sample is 0/0, 0/1 or 1/1, summarized by its allele count $g \in \{0, 1, 2\}$ ([[Genotype]], [[Single Nucleotide Polymorphism]]). Four codings are in use; the genotypic and the additive (trend) codings are the two standard association tests of case-control SNP data:[^clarke]

| Coding | Columns | df | Constraint on the means $\mu_0, \mu_1, \mu_2$ |
|---|---|---:|---|
| Genotypic (reference 0/0) | $\mathbb{1}[g = 1]$, $\mathbb{1}[g = 2]$ | 2 | none |
| Additive (trend) | $g$ | 1 | $\mu_1 = (\mu_0 + \mu_2)/2$ |
| Dominant | $\mathbb{1}[g \ge 1]$ | 1 | $\mu_1 = \mu_2$ |
| Recessive | $\mathbb{1}[g = 2]$ | 1 | $\mu_0 = \mu_1$ |

The genotypic, dominant and recessive codings are dummies. The additive column is **not**: it is a count, and it assumes each copy of the allele adds the same amount, so the heterozygote sits halfway. Each 1-df coding is the genotypic model with one constraint, so it can be tested against it with a 1-df $F$ test (Exercise 4); which constraint holds is a question about [[Dominance]]. The additive coding spends one degree of freedom and loses little when effects are close to additive; the genotypic coding is robust to dominance but spends two, and its $\mathbb{1}[g = 2]$ coefficient is noisy for a rare allele, since few samples are homozygous.

## Advanced (L3)

**Coding matrices.** Let $Z$ be the $n \times k$ one-hot matrix of a factor (one column per level, each row summing to 1). Any coding is $X = [\mathbf{1}, ZC]$ with $C$ a $k \times (k - 1)$ matrix such that $[\mathbf{1}_k, C]$ is invertible; all such codings span the same column space and give the same fit. Treatment (reference) coding takes the rows of the identity with a zero row for the reference. **Sum-to-zero** (deviation) coding gives the last level the row $(-1, \dots, -1)$: the intercept becomes the unweighted mean of the group means and each coefficient a deviation from it (Exercise 5). The choice matters once factors interact: under treatment coding the "main effect" of one factor is its effect at the reference level of the other, under sum coding it is the average over the other's levels ([[Interaction Effect]]).

**Precision depends on the reference.** $\operatorname{Var}(\hat\beta_j) = \sigma^2(1/n_j + 1/n_{\text{ref}})$: every comparison reuses the reference group, so a poorly replicated reference makes all coefficients noisy.

**Many levels.** A donor factor with 40 levels costs 39 degrees of freedom and gives noisy per-donor coefficients; when donors are a sample from a population rather than levels of interest, model them as a random effect ([[Linear Mixed Model]]). A level with no samples produces a zero column (rank-deficient design); a level with one sample is fitted exactly and contributes no residual degree of freedom.

**Dummies of different factors can be correlated.** If tissues are unevenly spread across batches, the batch and tissue dummies overlap and their coefficients lose precision ([[Multicollinearity]]).

## Mathematical representation

- Factor with levels $1, \dots, k$ (level 1 the reference); $D_{ij} = \mathbb{1}[\text{sample } i \text{ is in level } j]$ for $j = 2, \dots, k$.
- Model: $y_i = \beta_0 + \sum_{j=2}^{k} \beta_j D_{ij} + \varepsilon_i$, so $\mu_1 = \beta_0$ and $\mu_j = \beta_0 + \beta_j$.
- **Estimates.** The model allows one free mean per group, and $\mathrm{RSS} = \sum_j \sum_{i \in j} (y_i - \mu_j)^2$ is minimized group by group at $\mu_j = \bar y_j$. Hence $\hat\beta_0 = \bar y_1$, $\hat\beta_j = \bar y_j - \bar y_1$ and $\operatorname{Var}(\hat\beta_j) = \sigma^2(1/n_j + 1/n_1)$.
- **Trap.** $\sum_{j=1}^{k} D_{ij} = 1$ for every $i$, so with all $k$ indicators and an intercept, $X\mathbf{v} = \mathbf{0}$ for $\mathbf{v} = (1, -1, \dots, -1)^\top$.
- **Additivity as a constraint.** Genotypic means $\mu_0$, $\mu_0 + \beta_1$, $\mu_0 + \beta_2$ (coefficients of $\mathbb{1}[g=1]$ and $\mathbb{1}[g=2]$); the additive model is the case $\beta_2 = 2\beta_1$, a single linear constraint, hence a 1-df test.

## Computational representation

Dummies are built from labels; least squares then recovers group means and differences.

```python
import numpy as np

# invented log2 expression of one gene, 4 samples per tissue
tissue = ["liver"] * 4 + ["brain"] * 4 + ["muscle"] * 4
y = np.array([5.1, 4.8, 5.3, 5.0, 7.9, 8.4, 8.1, 8.2, 6.0, 6.3, 5.7, 6.2])


def dummies(labels, reference):
    """Intercept plus one 0/1 column per non-reference level."""
    levels = [lv for lv in sorted(set(labels)) if lv != reference]
    cols = [np.ones(len(labels))] + [np.array([1.0 if lab == lv else 0.0 for lab in labels]) for lv in levels]
    return np.column_stack(cols), ["intercept"] + levels


def fit(X, y):
    beta, *_ = np.linalg.lstsq(X, y, rcond=None)
    return beta


for ref in ("liver", "brain"):
    X, names = dummies(tissue, ref)
    print(f"reference {ref:<6}", {n: round(float(b), 3) for n, b in zip(names, fit(X, y))})
means = {t: round(float(y[[lab == t for lab in tissue]].mean()), 3) for t in ("liver", "brain", "muscle")}
print("group means      ", means)

X_trap = np.column_stack([np.ones(12)] + [[1.0 if lab == lv else 0.0 for lab in tissue] for lv in ("brain", "liver", "muscle")])
print("intercept + 3 indicators: rank", np.linalg.matrix_rank(X_trap), "of", X_trap.shape[1])

codes = {"liver": 1, "brain": 2, "muscle": 3}
b = fit(np.column_stack([np.ones(12), [codes[t] for t in tissue]]), y)
print("codes 1/2/3, fitted means", {t: round(float(b[0] + b[1] * c), 3) for t, c in codes.items()})
```

```text
reference liver  {'intercept': 5.05, 'brain': 3.1, 'muscle': 1.0}
reference brain  {'intercept': 8.15, 'liver': -3.1, 'muscle': -2.1}
group means       {'liver': 5.05, 'brain': 8.15, 'muscle': 6.05}
intercept + 3 indicators: rank 3 of 4
codes 1/2/3, fitted means {'liver': 5.917, 'brain': 6.417, 'muscle': 6.917}
```

## Worked example

> [!example] Reading a three-tissue fit
> 1. **Reference liver.** $\hat\beta_0 = 5.05$ is the liver mean; $\hat\beta_{\text{brain}} = 3.10$ and $\hat\beta_{\text{muscle}} = 1.00$ are the brain and muscle means minus 5.05.
> 2. **Reference brain.** The intercept becomes 8.15, liver $-3.10$, muscle $-2.10$. Brain minus muscle was $3.10 - 1.00 = 2.10$ in the first fit: the same number, now a single coefficient.
> 3. **Precision.** With 4 samples per tissue, each coefficient has $\mathrm{SE} = \sigma\sqrt{1/4 + 1/4} = 0.71\,\sigma$ whichever reference is used.
> 4. **Trap check.** Adding a liver column to the liver-reference design gives rank 3 of 4: the fit is no longer unique.
> 5. **Overall question.** Whether expression differs between tissues at all is not any single coefficient; it is the $F$ test of both dummies together ([[Analysis of Variance]]).

## Common misconceptions

> [!warning] "Coding a factor as 1, 2, 3 is a compact dummy"
> A single numeric column imposes an order and equal spacing that the labels do not have. In the example it misplaces brain by 1.7 log2 units. Only ordered quantities (doses, allele counts) belong in one numeric column, and even then the linearity is an assumption.

> [!warning] "A non-significant dummy means that level is like all the others"
> Each dummy compares its level with the reference only. Muscle can match liver and still differ from brain; other comparisons need contrasts, and the overall question needs the joint $F$ test.

> [!warning] "Including every level gives the model more information"
> With an intercept, $k$ dummies are linearly dependent: the model loses identifiability, not gains information. Software either refuses, drops a column silently, or returns one arbitrary solution among infinitely many.

> [!warning] "The 0/1/2 genotype column is a dummy variable"
> It is a count with a linearity assumption (equal steps per allele). The dummy-based genotypic coding makes no such assumption, at the cost of one more degree of freedom.

## Exercises

> [!question] Exercise 1 (L2)
> A knockout screen has four strains: WT, KO1, KO2, KO3, three replicates each. With WT as reference, write the row of $X$ for one replicate of each strain. How many columns does $X$ have, what does each coefficient mean, and how do you get KO1 versus KO2?

> [!success]- Solution
> Columns: intercept, KO1, KO2, KO3 (4 columns; 12 rows). WT $(1, 0, 0, 0)$, KO1 $(1, 1, 0, 0)$, KO2 $(1, 0, 1, 0)$, KO3 $(1, 0, 0, 1)$. $\beta_0$ is the WT mean; $\beta_{\text{KO}j}$ is knockout $j$ minus WT. KO1 versus KO2 is $\beta_{\text{KO1}} - \beta_{\text{KO2}}$, a contrast: the WT mean cancels.

> [!question] Exercise 2 (L2)
> The liver-reference fit gives $\hat\beta_0 = 5.05$, $\hat\beta_{\text{brain}} = 3.10$, $\hat\beta_{\text{muscle}} = 1.00$. Without refitting, give the coefficients with muscle as reference.

> [!success]- Solution
> Group means: liver 5.05, brain 8.15, muscle 6.05. With muscle as reference: intercept 6.05, brain $8.15 - 6.05 = 2.10$, liver $5.05 - 6.05 = -1.00$. The fitted values are unchanged; only the differences printed change.

> [!question] Exercise 3 (L2)
> Show that regressing $y$ on an intercept and a 0/1 treatment dummy gives $\hat\beta_1 = \bar y_1 - \bar y_0$, and that its $t$ statistic is the pooled two-sample $t$ statistic.

> [!success]- Solution
> The model has one free mean per group, so least squares fits $\bar y_0$ to controls and $\bar y_1$ to treated samples (Mathematical representation): $\hat\beta_0 = \bar y_0$, $\hat\beta_1 = \bar y_1 - \bar y_0$. The residuals are deviations from the group means, so $s^2 = \mathrm{RSS}/(n_0 + n_1 - 2)$ is the pooled variance, and $\operatorname{Var}(\hat\beta_1) = \sigma^2(1/n_0 + 1/n_1)$. Hence $t = (\bar y_1 - \bar y_0)/\big(s\sqrt{1/n_0 + 1/n_1}\big)$ with $n_0 + n_1 - 2$ degrees of freedom: the equal-variance two-sample $t$ test.

> [!question] Exercise 4 (L3, Python)
> Simulate 300 people with allele frequency 0.3 under Hardy-Weinberg proportions and a trait raised by 0.8 in carriers of at least one allele (a dominant effect, invented). Fit the additive, dominant and genotypic codings, compare their residual sums of squares, and test additivity with a 1-df $F$ test. Run after the code above.

> [!success]- Solution
> ```python
> from scipy import stats
>
> rng = np.random.default_rng(3)
> n, p = 300, 0.3
> g = rng.binomial(1, p, n) + rng.binomial(1, p, n)           # allele counts under Hardy-Weinberg
> trait = 10 + 0.8 * (g >= 1) + rng.normal(0, 1, n)           # invented: allele dominant
> one = np.ones(n)
> codings = {
>     "additive  (g)": np.column_stack([one, g]),
>     "dominant  (g>=1)": np.column_stack([one, g >= 1]),
>     "genotypic (2 dummies)": np.column_stack([one, g == 1, g == 2]),
> }
> rss = {}
> for name, X in codings.items():
>     X = X.astype(float)
>     beta = fit(X, trait)
>     r = trait - X @ beta
>     rss[name] = r @ r
>     print(f"{name:<22} beta {np.round(beta, 3)}  RSS {rss[name]:.1f}")
> print("genotype counts", np.bincount(g))
> df = n - 3
> F = (rss["additive  (g)"] - rss["genotypic (2 dummies)"]) / (rss["genotypic (2 dummies)"] / df)
> print(f"additive vs genotypic: F = {F:.2f} on (1, {df}) df, p = {stats.f.sf(F, 1, df):.2g}")
> ```
> ```text
> additive  (g)          beta [10.058  0.501]  RSS 309.0
> dominant  (g>=1)       beta [9.977 0.795]  RSS 297.4
> genotypic (2 dummies)  beta [9.977 0.821 0.717]  RSS 297.2
> genotype counts [158 107  35]
> additive vs genotypic: F = 11.83 on (1, 297) df, p = 0.00066
> ```
> The genotypic coefficients for 0/1 and 1/1 are close (0.82 and 0.72): carrying one copy does as much as two, and the dominant coding fits almost as well with one column. The additive slope, 0.50 per allele, puts heterozygotes halfway and fits worse; the 1-df test rejects additivity ($p = 0.0007$). The additive model would still detect the association, with a misleading per-allele effect.

> [!question] Exercise 5 (L3, Python)
> Code the tissue factor with sum-to-zero coding (muscle last), fit it, and check that the intercept is the mean of the three group means, that each coefficient is a deviation from it, and that the fitted values equal those of reference coding.

> [!success]- Solution
> ```python
> Z = np.column_stack([[1.0 if lab == lv else 0.0 for lab in tissue] for lv in ("brain", "liver", "muscle")])
> C = np.array([[1, 0], [0, 1], [-1, -1]], float)                # sum-to-zero coding, muscle last
> Xs = np.column_stack([np.ones(12), Z @ C])
> bs = fit(Xs, y)
> print("sum coding coefficients", np.round(bs, 3))
> gm = np.mean([means["brain"], means["liver"], means["muscle"]])
> print("mean of group means", round(float(gm), 3), " brain - it", round(means["brain"] - gm, 3), " liver - it", round(means["liver"] - gm, 3))
> Xt, _ = dummies(tissue, "liver")
> print("same fitted values:", np.allclose(Xs @ bs, Xt @ fit(Xt, y)))
> ```
> ```text
> sum coding coefficients [ 6.417  1.733 -1.367]
> mean of group means 6.417  brain - it 1.733  liver - it -1.367
> same fitted values: True
> ```
> The muscle deviation is not a coefficient but follows from the constraint: $-(1.733 - 1.367) = -0.367 = 6.05 - 6.417$. Same column space, same fit, different questions answered by the coefficients.

## Mastery checklist

- [ ] 1 Recognized: I can say what a dummy variable is and what the reference level is.
- [ ] 2 Understood: I can read intercept and dummy coefficients as a reference mean and differences, and explain the dummy variable trap and why 1, 2, 3 codes are wrong.
- [ ] 3 Practiced: I can build dummies from labels in Python, change the reference, use sum-to-zero coding, and compare genotypic, additive and dominant codings with an $F$ test.
- [ ] 4 Applied: on a public RNA-seq sample sheet, I set the reference levels of condition and tissue explicitly and identified which comparison each reported fold change is.
- [ ] 5 Explained: I can teach coding matrices, why precision depends on the reference group, and when a factor with many levels should become a random effect.

## References

[^isl3]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 3 "Linear Regression": qualitative predictors, dummy variables and the baseline level (chapter number as checked in [[Linear Models]]).
[^law]: [[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]], *F1000Research* 9:1444.
[^clarke]: [[Clarke 2011 - Basic Statistical Analysis in Genetic Case-Control Studies]], *Nature Protocols* 6(2):121-133: genotypic test and Cochran-Armitage trend test of SNP data.
[^shabalin]: [[Shabalin 2012 - Matrix eQTL]], *Bioinformatics* 28(10):1353-1358: additive or ANOVA genotype effects.
