---
aliases:
  - ANOVA
  - One-Way ANOVA
  - Two-Way ANOVA
  - F-Test for Equal Means
  - Tukey's Method
  - Post Hoc Test
  - Analyse de la variance
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Dummy Variable]]"
  - "[[Multiple Linear Regression]]"
  - "[[F-Distribution]]"
  - "[[Hypothesis Testing]]"
  - "[[Student's t-Test]]"
  - "[[Variance]]"
related:
  - "[[Interaction Effect]]"
  - "[[Linear Contrast]]"
  - "[[Coefficient of Determination]]"
  - "[[Multiple Testing Correction]]"
  - "[[Family-Wise Error Rate]]"
  - "[[False Discovery Rate]]"
  - "[[Nonparametric Statistics]]"
  - "[[Linear Mixed Model]]"
  - "[[Factorial Design]]"
  - "[[Randomized Block Design]]"
  - "[[Phenotype]]"
  - "[[Heritability]]"
  - "[[Differential Expression Analysis]]"
  - "[[Likelihood Ratio Test]]"
  - "[[Generalized Linear Model]]"
projects: []
sources:
  - "[[Introductory Statistics (OpenStax)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Benjamini 1995 - Controlling the False Discovery Rate]]"
  - "[[GTEx Portal]]"
---

# Analysis of Variance

> [!abstract]
> Analysis of variance (ANOVA) asks whether several group means differ by comparing how far the group means spread with how much samples scatter within groups. It is a linear model on dummy variables tested with an $F$ statistic, and it splits the total variation of a measurement into shares due to each factor.

## Definition

**Analysis of variance** tests whether several population means are equal. For $k$ groups, one-way ANOVA tests $H_0: \mu_1 = \dots = \mu_k$ against "not all equal" with

$$F = \frac{\text{MSB}}{\text{MSW}},$$

the mean square between groups over the mean square within groups; under $H_0$, $F$ follows an [[F-Distribution]] with $k - 1$ and $N - k$ degrees of freedom ($N$ observations in total), and the test is right-tailed.[^os13][^1805] It assumes independent random samples from normal populations with equal variances.[^os13] More generally, ANOVA partitions the total sum of squares of a response into components attributable to each factor, their interactions and the residual.

> [!tip] In plain words
> If the means are equal, top and bottom both measure the same noise, and $F$ is around 1. With MSB = 30 and MSW = 5, $F$ is 6: the group means vary six times more, in variance, than the noise inside the groups predicts.

## Why it matters

- **More than two groups.** Expression across tissues, cell types, time points or doses raises one question before any pairwise one: does this gene vary at all? The GTEx atlas, for example, holds RNA-seq samples from 54 tissues.[^gtex]
- **Partitioning variation.** How much of a gene's variation comes from tissue, donor, sex or processing batch tells you what drives the data and what to put in the design ([[Batch Effect]]).
- **The logic of testing a factor.** The $F$ test of ANOVA is the test of all dummy coefficients of a factor at once ([[Dummy Variable]]). Count-based differential expression tools test a whole factor by comparing a full and a reduced model with a likelihood ratio test, the same comparison of nested models.[^love]
- **Factorial experiments.** Two-way ANOVA separates two factors and their [[Interaction Effect]], the analysis that goes with factorial and blocked designs.[^lazic]

## Core (L2)

### One-way: between versus within

Groups $i = 1, \dots, k$ with $n_i$ observations $y_{ij}$, group means $\bar y_i$, grand mean $\bar y$, $N = \sum_i n_i$. The total sum of squares splits exactly into a between part and a within part (proof in Mathematical representation):

$$\underbrace{\sum_{i,j} (y_{ij} - \bar y)^2}_{\text{SST}} = \underbrace{\sum_i n_i (\bar y_i - \bar y)^2}_{\text{SSB}} + \underbrace{\sum_{i,j} (y_{ij} - \bar y_i)^2}_{\text{SSW}}$$

> [!tip] In plain words
> The distance from a value to the overall mean has two parts: from the value to its group mean, then from there to the overall mean. Squared and added up, they give back the total. For the groups 1, 3 and 5, 7: $20 = 16 + 4$.

| Source | SS | df | Mean square | $F$ |
|---|---|---|---|---|
| Between groups | SSB | $k - 1$ | MSB = SSB/$(k - 1)$ | MSB/MSW |
| Within groups | SSW | $N - k$ | MSW = SSW/$(N - k)$ | |
| Total | SST | $N - 1$ | | |

MSW estimates the noise variance $\sigma^2$ whatever the means. MSB estimates $\sigma^2$ plus a term that grows with the spread of the true means. Under $H_0$ both estimate $\sigma^2$ and $F$ is near 1; a large $F$ means the group means are further apart than noise alone explains. $\eta^2 = \text{SSB}/\text{SST}$ is the share of variation explained by the groups.

![[anova-between-within-variation.svg]]

### Bio: one gene across four tissues

Invented log2 expression, 5 samples per tissue, group means liver 6.00, kidney 6.70, brain 8.24, muscle 6.28 (figure above): SSB = 14.97 on 3 df and SSW = 1.20 on 16 df give $F = 4.99/0.075 = 66.5$, $p = 3.0 \times 10^{-9}$ (Worked example). Tissue explains $\eta^2 = 93\%$ of this gene's variation.

### ANOVA is regression on dummy variables

Regress $y$ on an intercept and $k - 1$ dummies. The coefficients are the reference mean and the differences from it (6.00, +0.70, +2.24, +0.28 with liver as reference), SSB is the drop in residual sum of squares from the intercept-only model, and the ANOVA $F$ is the partial $F$ test of the $k - 1$ dummy coefficients ([[Multiple Linear Regression]]). So $\eta^2$ is the $R^2$ of that regression ([[Coefficient of Determination]]). With $k = 2$, $F = t^2$ of the pooled two-sample [[Student's t-Test]] (both 2.7606 for liver versus muscle, below).

### After the $F$ test: which groups differ?

A significant $F$ says only that the means are not all equal. Four tissues give $\binom{4}{2} = 6$ pairwise comparisons; testing each at 0.05 raises the chance of at least one false positive, the [[Family-Wise Error Rate]]. Two standard controls:[^isl13]

- **Bonferroni**: multiply each $p$-value by the number of comparisons $m$ (here 6), valid for any set of tests and conservative.
- **Tukey's method** (honestly significant difference): controls the family-wise error rate over all pairwise comparisons of group means, and is less conservative than Bonferroni for that family.

| Comparison | Difference | Tukey $p$ | Bonferroni $p$ |
|---|---:|---:|---:|
| kidney − liver | +0.70 | 0.0047 | 0.0057 |
| brain − liver | +2.24 | < 0.0001 | < 0.0001 |
| muscle − liver | +0.28 | 0.40 | 0.75 |
| brain − kidney | +1.54 | < 0.0001 | < 0.0001 |
| muscle − kidney | −0.42 | 0.11 | 0.17 |
| muscle − brain | −1.96 | < 0.0001 | < 0.0001 |

Brain differs from every other tissue and kidney from liver; muscle cannot be separated from liver or kidney. If only a few comparisons were planned before seeing the data (each tissue against liver, say), test those as contrasts and correct for fewer tests ([[Linear Contrast]]).

### Two-way ANOVA: partitioning variation between factors

With two crossed factors A ($a$ levels) and B ($b$ levels) and $n$ samples per cell (balanced), the total splits into four parts, $\text{SST} = \text{SS}_A + \text{SS}_B + \text{SS}_{AB} + \text{SS}_{\text{res}}$, with $a - 1$, $b - 1$, $(a-1)(b-1)$ and $ab(n - 1)$ degrees of freedom; each term is tested by its mean square over the residual mean square. The formulas, worked for genotype × environment, are in [[Phenotype#Mathematical representation]].

Invented example: one gene in three tissues of female and male mice, 4 per cell, with a sex difference only in kidney.

| Source | SS | df | Share | $F$ | $p$ |
|---|---:|---:|---:|---:|---|
| Tissue | 14.94 | 2 | 0.869 | 150.6 | $5.8 \times 10^{-12}$ |
| Sex | 0.685 | 1 | 0.040 | 13.8 | 0.0016 |
| Tissue × sex | 0.670 | 2 | 0.039 | 6.76 | 0.0065 |
| Residual | 0.893 | 18 | 0.052 | | |

Tissue dominates the variation. The interaction is significant: the sex difference is 0.81 in kidney against 0.06 and 0.14 in liver and brain (cell means below). The "sex" line averages over tissues, so here it mostly reports the kidney difference; read main effects through the interaction when it is present.

### Assumptions and what to do when they fail

- **Independence** of the experimental units: technical replicates or cells from one animal entered as separate samples inflate $N - k$ and the false-positive rate ([[Pseudoreplication]]).[^lazic]
- **Normal residuals with equal variances** across groups.[^os13] Check the residuals by group ([[Regression Diagnostics]]); for expression data, analyse log-transformed values.
- With outliers or clearly non-normal data, rank-based methods are a robust alternative ([[Nonparametric Statistics]]).[^ph525]

## Advanced (L3)

**Unbalanced designs: the order of terms matters.** In a balanced two-way design the factor columns are orthogonal and each factor's sum of squares is unique. When cell sizes differ, the factors become correlated ([[Multicollinearity]]) and part of the explained variation can be credited to either. In an invented 8-sample example with males over-represented in kidney, SS(sex) is 2.000 when sex is entered first and 0.375 when entered after tissue (Exercise 3). A table that adds terms sequentially gives the shared part to whichever factor comes first; to test a factor adjusted for the others, compare the full model with the model without that factor (the partial $F$ test).

**Random effects and variance components.** When the groups are a sample from a population (donors, plates, litters), the question is not whether these particular means differ but how much variance the grouping contributes. In $y_{ij} = \mu + a_i + \varepsilon_{ij}$ with $a_i \sim \mathcal N(0, \sigma_a^2)$ and $n$ observations per group, $E[\text{MSW}] = \sigma^2$ and $E[\text{MSB}] = \sigma^2 + n\sigma_a^2$, so

$$\hat\sigma_a^2 = \frac{\text{MSB} - \text{MSW}}{n}, \qquad \text{ICC} = \frac{\sigma_a^2}{\sigma_a^2 + \sigma^2}.$$

> [!tip] In plain words
> Even with no real difference, group means vary a little by noise, which MSW measures. What MSB shows beyond that, divided by $n$, estimates the real variance between groups. With 3 between and 1 within, the ICC is 0.75.

The intraclass correlation is the share of variance between groups; measured on clones grown in a common environment, this between-genotype share is a broad-sense [[Heritability]] ([[Phenotype]]). [[Linear Mixed Model|Linear mixed models]] generalize this to several random factors and unbalanced data.

**Genome-wide ANOVA.** The design is shared by all genes, so the $F$ statistic of every gene comes from a few matrix operations (Exercise 5). With 20,000 genes and no true differences, about 1,000 would pass $p < 0.05$: rank genes by $p$-value and control the [[False Discovery Rate]] instead.[^bh] For RNA-seq counts, the $F$ test gives way to a likelihood ratio test between generalized linear models with and without the factor ([[Likelihood Ratio Test]], [[Generalized Linear Model]]).[^love]

**Blocking removes variance.** Entering a nuisance factor (litter, batch, donor) as a block moves its variation out of the residual mean square, which makes the treatment test more sensitive ([[Randomized Block Design]]).[^lazic]

## Mathematical representation

- **Model.** $y_{ij} = \mu_i + \varepsilon_{ij}$, $\varepsilon_{ij}$ independent $\mathcal N(0, \sigma^2)$; $H_0: \mu_1 = \dots = \mu_k$.
- **Decomposition.** $y_{ij} - \bar y = (y_{ij} - \bar y_i) + (\bar y_i - \bar y)$. Squaring and summing, the cross term is $2\sum_i (\bar y_i - \bar y)\sum_j (y_{ij} - \bar y_i) = 0$, since deviations from a group mean sum to zero within the group.
- **Expected mean squares.** $E[\text{MSW}] = \sigma^2$; $E[\text{MSB}] = \sigma^2 + \frac{1}{k-1}\sum_i n_i(\mu_i - \bar\mu)^2$ with $\bar\mu = \sum_i n_i\mu_i/N$. Under $H_0$, $F = \text{MSB}/\text{MSW} \sim F_{k-1,\,N-k}$.
- **Regression form.** $\text{SSB} = \text{RSS}_0 - \text{RSS}_1$ (intercept-only versus dummies), $F = \dfrac{(\text{RSS}_0 - \text{RSS}_1)/(k - 1)}{\text{RSS}_1/(N - k)}$, $\eta^2 = R^2$.
- **Two groups.** $F = t^2$, and $F_{1,\nu}$ is the distribution of the square of a $t_\nu$ variable.
- **Random effects (balanced).** $\bar y_i = \mu + a_i + \bar\varepsilon_i$ has variance $\sigma_a^2 + \sigma^2/n$, so $E\big[\sum_i(\bar y_i - \bar y)^2\big] = (k - 1)(\sigma_a^2 + \sigma^2/n)$ and $E[\text{MSB}] = n\sigma_a^2 + \sigma^2$.

## Computational representation

The table by hand, checked against SciPy and against the regression on dummies, then post hoc comparisons and a balanced two-way table.

```python
import numpy as np
from itertools import combinations
from scipy import stats

# invented log2 expression of one gene, 5 samples per tissue
data = {
    "liver":  [6.1, 5.8, 6.4, 6.0, 5.7],
    "kidney": [6.5, 6.9, 6.3, 7.0, 6.8],
    "brain":  [8.2, 7.9, 8.6, 8.1, 8.4],
    "muscle": [6.2, 6.6, 5.9, 6.4, 6.3],
}


def one_way(groups):
    """One-way ANOVA table from a dict of samples."""
    allv = [v for g in groups.values() for v in g]
    N, k, grand = len(allv), len(groups), sum(allv) / len(allv)
    ssb = sum(len(g) * (sum(g) / len(g) - grand) ** 2 for g in groups.values())
    ssw = sum((v - sum(g) / len(g)) ** 2 for g in groups.values() for v in g)
    msb, msw = ssb / (k - 1), ssw / (N - k)
    F = msb / msw
    return {"SSB": ssb, "SSW": ssw, "df": (k - 1, N - k), "MSB": msb, "MSW": msw, "F": F,
            "p": stats.f.sf(F, k - 1, N - k), "eta2": ssb / (ssb + ssw)}


tab = one_way(data)
print({k: (round(float(v), 4) if k != "df" else v) for k, v in tab.items() if k != "p"}, f"p = {tab['p']:.1e}")
print("scipy f_oneway:", stats.f_oneway(*data.values()))

# the same test as a regression on k - 1 dummy variables (reference: liver)
y = np.array([v for g in data.values() for v in g])
labels = [t for t, g in data.items() for _ in g]
X = np.column_stack([np.ones(len(y))] + [[1.0 if l == t else 0.0 for l in labels] for t in ("kidney", "brain", "muscle")])
beta, *_ = np.linalg.lstsq(X, y, rcond=None)
rss = np.sum((y - X @ beta) ** 2)
rss0 = np.sum((y - y.mean()) ** 2)
print("dummy coefficients", beta.round(3), " F from nested models", round(((rss0 - rss) / 3) / (rss / 16), 3))

# post hoc: Tukey HSD and Bonferroni-corrected pooled t-tests
res = stats.tukey_hsd(*data.values())
names = list(data)
m = len(names) * (len(names) - 1) // 2
for i, j in combinations(range(len(names)), 2):
    a, b = data[names[i]], data[names[j]]
    diff = np.mean(b) - np.mean(a)
    t = diff / np.sqrt(tab["MSW"] * (1 / len(a) + 1 / len(b)))
    p_bonf = min(1.0, m * 2 * stats.t.sf(abs(t), tab["df"][1]))
    print(f"{names[j]:>6} - {names[i]:<6} {diff:+.2f}  Tukey p {res.pvalue[i, j]:.4f}  Bonferroni p {p_bonf:.4f}")

# k = 2: F equals t squared
t2 = stats.ttest_ind(data["liver"], data["muscle"]).statistic ** 2
print("two groups: t^2 =", round(t2, 4), " F =", round(one_way({k: data[k] for k in ("liver", "muscle")})["F"], 4))

print("---- two-way: tissue x sex, 4 samples per cell (invented)")
rng = np.random.default_rng(7)
cellmean = {("liver", "F"): 6.0, ("liver", "M"): 6.0, ("kidney", "F"): 6.6, ("kidney", "M"): 7.4,
            ("brain", "F"): 8.2, ("brain", "M"): 8.2}
rows = [(t, s, mu + rng.normal(0, 0.3)) for (t, s), mu in cellmean.items() for _ in range(4)]


def two_way(rows):
    """Balanced two-way ANOVA with interaction."""
    A = sorted({r[0] for r in rows}); B = sorted({r[1] for r in rows})
    yv = np.array([r[2] for r in rows]); grand = yv.mean()
    cell = {(a, b): np.mean([r[2] for r in rows if r[:2] == (a, b)]) for a in A for b in B}
    ma = {a: np.mean([cell[a, b] for b in B]) for a in A}
    mb = {b: np.mean([cell[a, b] for a in A]) for b in B}
    nc = len(rows) // len(cell)
    print("cell means", {f"{a}/{b}": round(float(v), 2) for (a, b), v in cell.items()})
    ss = {"tissue": nc * len(B) * sum((ma[a] - grand) ** 2 for a in A),
          "sex": nc * len(A) * sum((mb[b] - grand) ** 2 for b in B),
          "tissue:sex": nc * sum((cell[a, b] - ma[a] - mb[b] + grand) ** 2 for a in A for b in B),
          "residual": sum((r[2] - cell[r[:2]]) ** 2 for r in rows)}
    df = {"tissue": len(A) - 1, "sex": len(B) - 1, "tissue:sex": (len(A) - 1) * (len(B) - 1),
          "residual": len(rows) - len(cell)}
    total = np.sum((yv - grand) ** 2)
    for term in ss:
        line = f"{term:<11} SS {ss[term]:7.3f}  df {df[term]:>2}  share {ss[term] / total:.3f}"
        if term != "residual":
            F = (ss[term] / df[term]) / (ss["residual"] / df["residual"])
            line += f"  F {F:7.2f}  p {stats.f.sf(F, df[term], df['residual']):.1e}"
        print(line)
    print("sum of SS", round(sum(ss.values()), 6), " total SS", round(float(total), 6))


two_way(rows)
```

```text
{'SSB': 14.9695, 'SSW': 1.2, 'df': (3, 16), 'MSB': 4.9898, 'MSW': 0.075, 'F': 66.5311, 'eta2': 0.9258} p = 3.0e-09
scipy f_oneway: F_onewayResult(statistic=np.float64(66.53111111111124), pvalue=np.float64(2.968946241472622e-09))
dummy coefficients [6.   0.7  2.24 0.28]  F from nested models 66.531
kidney - liver  +0.70  Tukey p 0.0047  Bonferroni p 0.0057
 brain - liver  +2.24  Tukey p 0.0000  Bonferroni p 0.0000
muscle - liver  +0.28  Tukey p 0.3976  Bonferroni p 0.7531
 brain - kidney +1.54  Tukey p 0.0000  Bonferroni p 0.0000
muscle - kidney -0.42  Tukey p 0.1122  Bonferroni p 0.1651
muscle - brain  -1.96  Tukey p 0.0000  Bonferroni p 0.0000
two groups: t^2 = 2.7606  F = 2.7606
---- two-way: tissue x sex, 4 samples per cell (invented)
cell means {'brain/F': 7.83, 'brain/M': 7.97, 'kidney/F': 6.58, 'kidney/M': 7.39, 'liver/F': 5.94, 'liver/M': 6.0}
tissue      SS  14.940  df  2  share 0.869  F  150.60  p 5.8e-12
sex         SS   0.685  df  1  share 0.040  F   13.80  p 1.6e-03
tissue:sex  SS   0.670  df  2  share 0.039  F    6.76  p 6.5e-03
residual    SS   0.893  df 18  share 0.052
sum of SS 17.187999  total SS 17.187999
```

In the balanced two-way design the four sums of squares add up exactly to the total; that is what fails in unbalanced designs (Advanced).

## Worked example

> [!example] Four tissues, by hand
> 1. **Means.** Liver 6.00, kidney 6.70, brain 8.24, muscle 6.28; grand mean 6.805.
> 2. **Between.** $\text{SSB} = 5[(6.00 - 6.805)^2 + (6.70 - 6.805)^2 + (8.24 - 6.805)^2 + (6.28 - 6.805)^2] = 5 \times 2.994 = 14.97$, on $4 - 1 = 3$ df: MSB = 4.99.
> 3. **Within.** $\text{SSW} = 0.30 + 0.34 + 0.29 + 0.27 = 1.20$ (liver, kidney, brain, muscle), on $20 - 4 = 16$ df: MSW = 0.075, a residual SD of 0.27 log2 units.
> 4. **Test.** $F = 4.99/0.075 = 66.5$, far above the 5 % critical value $F_{3,16} = 3.24$: $p = 3.0 \times 10^{-9}$.
> 5. **Follow-up.** Tukey's method: brain differs from all three, kidney from liver ($p = 0.005$); muscle is not distinguishable from liver ($p = 0.40$).

## Common misconceptions

> [!warning] "A significant $F$ means every group differs"
> It means the means are not all equal. Here $F$ is huge, yet muscle and liver are indistinguishable ($p = 0.40$). Which groups differ is the job of post hoc tests or planned contrasts.

> [!warning] "Skip ANOVA and run all pairwise $t$ tests at 0.05"
> With 6 comparisons, the chance of at least one false positive is far above 5 % (about $1 - 0.95^6 = 0.26$ if the tests were independent). Correct for the family, with Tukey's method for all pairs.

> [!warning] "ANOVA compares variances"
> It compares **means**, using two estimates of one variance. A large $F$ says the between-group estimate is inflated by differences in means.

> [!warning] "The sums of squares table is unique"
> Only in balanced designs. With unequal cell sizes, sequential sums of squares depend on the order of the factors (Exercise 3); test each factor adjusted for the others.

## Exercises

> [!question] Exercise 1 (L2)
> Three groups of 6 samples give SSB = 12 and SSW = 30. Complete the ANOVA table and decide at the 5 % level ($F_{2,15}$ critical value 3.68).

> [!success]- Solution
> df: between $3 - 1 = 2$, within $18 - 3 = 15$. MSB $= 12/2 = 6$, MSW $= 30/15 = 2$, $F = 3.0 < 3.68$: do not reject ($p = 0.080$). $\eta^2 = 12/42 = 0.29$: the groups explain 29 % of the variation in this sample, too little to be distinguished from noise with 18 samples.

> [!question] Exercise 2 (L2)
> Five tissues are compared pairwise. How many comparisons are there, and what per-comparison threshold does Bonferroni give for a family-wise level of 0.05? Why is Tukey's method preferred for this family?

> [!success]- Solution
> $\binom{5}{2} = 10$ comparisons, threshold $0.05/10 = 0.005$. Bonferroni is valid for any family but ignores the structure of pairwise comparisons among means; Tukey's method is built for exactly this family and is less conservative, so it detects more true differences at the same family-wise level.

> [!question] Exercise 3 (L3, Python)
> An invented unbalanced dataset: liver has 3 females and 1 male, kidney 1 female and 3 males. Compute the sum of squares of sex entered first and entered after tissue, and the same for tissue. Run after the code above.

> [!success]- Solution
> ```python
> def rss_of(cols, yv):
>     Xm = np.column_stack(cols)
>     b, *_ = np.linalg.lstsq(Xm, yv, rcond=None)
>     return np.sum((yv - Xm @ b) ** 2)
>
> # invented: sex effect 0.5, kidney +1, and males over-represented in kidney
> ub = [("liver", "F", 6.0), ("liver", "F", 6.3), ("liver", "F", 5.8), ("liver", "M", 6.6),
>       ("kidney", "F", 7.1), ("kidney", "M", 7.4), ("kidney", "M", 7.7), ("kidney", "M", 7.5)]
> yu = np.array([r[2] for r in ub]); one = np.ones(len(ub))
> kid = np.array([r[0] == "kidney" for r in ub], float); male = np.array([r[1] == "M" for r in ub], float)
> r0, rt, rs, rts = rss_of([one], yu), rss_of([one, kid], yu), rss_of([one, male], yu), rss_of([one, kid, male], yu)
> print(f"SS(sex) alone {r0 - rs:.3f}, SS(sex | tissue) {rt - rts:.3f}; SS(tissue) alone {r0 - rt:.3f}, SS(tissue | sex) {rs - rts:.3f}")
> ```
> ```text
> SS(sex) alone 2.000, SS(sex | tissue) 0.375; SS(tissue) alone 3.125, SS(tissue | sex) 1.500
> ```
> Because males are mostly kidney samples, sex alone absorbs part of the kidney effect (2.000), and tissue alone part of the sex effect (3.125). Adjusted for each other, sex keeps 0.375 and tissue 1.500. A sequential table would report 2.000 for sex if it came first and 0.375 if it came second: test each factor adjusted for the other.

> [!question] Exercise 4 (L3, Python)
> Six donors, three replicate measurements each (invented). Estimate the between-donor variance and the intraclass correlation with `one_way`.

> [!success]- Solution
> ```python
> donors = {"D1": [5.2, 5.4, 5.1], "D2": [6.0, 5.8, 6.1], "D3": [5.5, 5.7, 5.6],
>           "D4": [6.4, 6.2, 6.5], "D5": [5.0, 5.3, 5.1], "D6": [5.9, 6.1, 5.8]}
> tv = one_way(donors)
> s2a = (tv["MSB"] - tv["MSW"]) / 3
> print(f"MSB {tv['MSB']:.4f}  MSW {tv['MSW']:.4f}  sigma_a^2 {s2a:.4f}  ICC {s2a / (s2a + tv['MSW']):.3f}")
> ```
> ```text
> MSB 0.6712  MSW 0.0211  sigma_a^2 0.2167  ICC 0.911
> ```
> $\hat\sigma_a^2 = (0.6712 - 0.0211)/3 = 0.217$: 91 % of the variance is between donors. Replicate measurements of one donor add little information; more donors would.

> [!question] Exercise 5 (L3, Python)
> Simulate 2,000 genes with no tissue effect (4 tissues × 5 samples) and compute all $F$ tests at once. What share has $p < 0.05$, and how many pass Bonferroni? Run after the two-way code (it reuses `rng`).

> [!success]- Solution
> ```python
> Y = rng.normal(0, 1, (2000, 20))
> grp = np.repeat(np.arange(4), 5)
> G = np.stack([Y[:, grp == g].mean(1) for g in range(4)], 1)
> ssb = 5 * np.sum((G - Y.mean(1, keepdims=True)) ** 2, 1)
> ssw = np.sum((Y - G[:, grp]) ** 2, 1)
> F = (ssb / 3) / (ssw / 16)
> p = stats.f.sf(F, 3, 16)
> print("share p < 0.05:", np.mean(p < 0.05).round(3), " smallest p:", f"{p.min():.1e}", " Bonferroni hits:", int(np.sum(p < 0.05 / 2000)))
> ```
> ```text
> share p < 0.05: 0.05  smallest p: 5.1e-04  Bonferroni hits: 0
> ```
> The test is calibrated: 5 % of null genes fall below 0.05, about 100 false positives here, 1,000 for a 20,000-gene genome. None passes $0.05/2000 = 2.5 \times 10^{-5}$. Genome-wide, rank by $p$ and control the false discovery rate ([[Multiple Testing Correction]]).

## Mastery checklist

- [ ] 1 Recognized: I can state what one-way ANOVA tests and name the two mean squares in its $F$ statistic.
- [ ] 2 Understood: I can derive SST = SSB + SSW, explain why $F \approx 1$ under $H_0$, and explain why ANOVA is a regression on dummy variables with $F = t^2$ for two groups.
- [ ] 3 Practiced: I can compute one-way and balanced two-way tables by hand and in Python, run Tukey and Bonferroni post hoc tests, and estimate a variance component.
- [ ] 4 Applied: on public multi-tissue expression data, I tested genes for tissue effects, controlled the false discovery rate and partitioned variation between tissue, sex and donor.
- [ ] 5 Explained: I can teach post hoc versus planned comparisons, order-dependent sums of squares in unbalanced designs, random effects and the link to likelihood ratio tests for counts.

## References

[^os13]: [[Introductory Statistics (OpenStax)]], 2nd ed., ch. 13 "F Distribution and One-Way ANOVA" (assumptions of one-way ANOVA, section 13.2 "The F Distribution and the F-Ratio", right-tailed test).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Spring 2022, Reading 19 "Null Hypothesis Significance Testing III" (one-way ANOVA as the $F$ test for equal means).
[^isl13]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 13 "Multiple Testing": the family-wise error rate, the Bonferroni correction and Tukey's method for pairwise comparisons (chapter number checked against the ISLP lab notebooks, as cited in other notes of the vault).
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], experimental units and pseudoreplication, common designs (factorial, randomized block) and their analysis.
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]], PH525.1x (robust and non-parametric statistics).
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]], *Genome Biology* 15(12):550: per-gene negative binomial GLMs and their hypothesis tests.
[^bh]: [[Benjamini 1995 - Controlling the False Discovery Rate]].
[^gtex]: [[GTEx Portal]]: the V8 release (17,382 RNA-sequencing samples from 54 tissues of 948 donors).
