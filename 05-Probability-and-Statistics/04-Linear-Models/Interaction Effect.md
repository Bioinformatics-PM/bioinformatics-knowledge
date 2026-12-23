---
aliases:
  - Interaction
  - Interaction Term
  - Statistical Interaction
  - Effect Modification
  - Product Term
  - Effet d'interaction
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Multiple Linear Regression]]"
  - "[[Dummy Variable]]"
  - "[[Design Matrix]]"
related:
  - "[[Analysis of Variance]]"
  - "[[Phenotype]]"
  - "[[Epistasis]]"
  - "[[Linear Contrast]]"
  - "[[Factorial Design]]"
  - "[[Differential Expression Analysis]]"
  - "[[Log Fold Change]]"
  - "[[Generalized Linear Model]]"
  - "[[Statistical Power]]"
  - "[[Multiple Testing Correction]]"
  - "[[Expression Quantitative Trait Locus]]"
  - "[[Multicollinearity]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]]"
  - "[[An Introduction to Genetic Analysis (Griffiths)]]"
  - "[[Experimental Design for Laboratory Biologists (Lazic)]]"
  - "[[GTEx Portal]]"
---

# Interaction Effect

> [!abstract]
> Two predictors interact when the effect of one depends on the value of the other: a drug that works in one mouse strain and barely in another, a genotype that helps in one environment and hurts in the next. In a linear model the interaction is a product term, and its coefficient is a difference of differences.

## Definition

An **interaction** is present when the effect of one predictor on the response depends on the value of another. The additive model $Y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \varepsilon$ assumes that a unit change in $x_1$ shifts $Y$ by $\beta_1$ whatever $x_2$; adding the product term,

$$Y = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3\, x_1 x_2 + \varepsilon,$$

makes the effect of $x_1$ equal to $\beta_1 + \beta_3 x_2$.[^isl3] $\beta_3$ is the **interaction effect**; $\beta_3 = 0$ is the additive model.

> [!tip] In plain words
> The first terms add separate effects, each the same whatever the other predictor does. The last term is the extra effect of having both. With coefficients 2, 3, 4 and both predictors at 1, they add 9 instead of 5.

## Why it matters

- **"Does the response differ between strains?"** is an interaction question, and gene expression designs with two factors answer it with an interaction term or an equivalent contrast.[^law] It is how a [[Differential Expression Analysis]] finds genes whose drug response depends on genotype, sex or time.
- **Genotype by environment.** Non-parallel norms of reaction, where the difference between genotypes depends on the environment, are a genotype-by-environment interaction ([[Phenotype]]).[^griffiths]
- **Gene by gene.** In population data, statistical [[Epistasis]] is a non-zero coefficient on the product of two genotype codes.
- **It changes what the other coefficients mean.** Once a product term is in the model, $\beta_1$ is no longer "the effect of $x_1$" but its effect at $x_2 = 0$, a frequent source of misread results.

## Core (L2)

### Two factors: a difference of differences

Two mouse strains (A, the reference, and B) receive vehicle or drug. With dummies $B$ (strain B) and $D$ (drug), the interaction model $\mu = \beta_0 + \beta_1 B + \beta_2 D + \beta_3 BD$ gives the four group means:

| Strain | vehicle | drug | Drug effect |
|---|---|---|---|
| A | $\beta_0$ | $\beta_0 + \beta_2$ | $\beta_2$ |
| B | $\beta_0 + \beta_1$ | $\beta_0 + \beta_1 + \beta_2 + \beta_3$ | $\beta_2 + \beta_3$ |

So $\beta_2$ is the drug effect **in strain A**, $\beta_1$ the strain difference **under vehicle**, and $\beta_3$ the drug effect in B minus the drug effect in A. Four groups, four coefficients: the interaction model fits one mean per group, and the additive model is the special case of parallel lines in an interaction plot.

![[interaction-plot-parallel-crossing.svg]]

In the middle panel both strains respond in the same direction but by different amounts (a quantitative interaction); in the right panel the ranking of the strains reverses (a crossover interaction), as when norms of reaction cross.[^griffiths]

### Bio: a treatment response that differs between strains

Invented data: log2 expression of one gene, 4 mice per strain and treatment, true drug effects +2.0 in strain A and +0.5 in strain B (Computational representation).

| Model | Drug effect reported | Interaction | Residual SS |
|---|---|---|---:|
| `~ strain + treatment` | 1.29, for both strains | assumed 0 | 2.96 |
| `~ strain * treatment` | 2.06 in A, 2.06 − 1.55 = 0.51 in B | −1.55, $F = 52.8$, $p = 10^{-5}$ | 0.55 |

The additive model reports a single drug effect of 1.29 log2 units, wrong for both strains. The same question can be asked without a product term: fit one mean per strain-treatment group and test the contrast (drug B − vehicle B) − (drug A − vehicle A); the estimate and its test are identical (Exercise 5). Gene expression design guides present both parameterizations.[^law]

### Continuous predictors

- **Continuous × factor**: one slope per group. Phenotype against temperature, with a genotype-specific slope, is a norm of reaction; unequal slopes are G×E ([[Phenotype]]).
- **Continuous × continuous**: the slope of $x_1$ is $\beta_1 + \beta_3 x_2$. Centre both predictors so that $\beta_1$ is the slope at the mean of $x_2$ rather than at an often meaningless $x_2 = 0$; centring leaves $\hat\beta_3$ and its test unchanged (Exercise 6).

### Working rules

1. **Hierarchy.** If the interaction is in the model, keep both main effects, even when their $p$-values are large.[^isl3]
2. **Every combination must be observed.** Interactions are estimable only in a factorial layout, where each level of one factor meets each level of the other ([[Factorial Design]]).[^lazic] A missing cell or a confounded batch makes $\beta_3$ inestimable ([[Design Matrix]]).
3. **Interactions are expensive.** In a balanced 2 × 2 design with $n$ samples per cell, $\mathrm{SE}(\hat\beta_3) = 2\sigma/\sqrt{n}$, against $\sigma\sqrt{2/n}$ for the drug effect within one strain and $\sigma/\sqrt{n}$ for the drug effect averaged over strains (computed below). Estimating an interaction as precisely as an average main effect takes 4 times the samples; if the interaction is also half as large, 16 times (Exercise 4, [[Statistical Power]]).

## Advanced (L3)

**Interactions live on a scale.** Suppose a drug multiplies a transcript's abundance by 4 in both strains, from 100 to 400 reads in A and from 50 to 200 in B (invented). On the raw scale the drug adds 300 in A and 150 in B: an interaction of −150. On the log2 scale both effects are $+2$: no interaction. Count models for RNA-seq work on the log scale, so "no interaction" there means "the same fold change" ([[Log Fold Change]], [[Generalized Linear Model]]). An interaction that a monotone transformation can remove says something about the scale, not necessarily about biology. A **crossover** interaction cannot be removed: an increasing transformation keeps B below A under vehicle and above A under drug, so the lines still cross. Whether two mutations "interact" depends on the same choice of scale and null model ([[Epistasis]]).

**Statistical versus biological interaction.** $\beta_3 \ne 0$ is a property of a model on a scale. It does not mean that two molecules bind or that two genes share a pathway; conversely, genes acting in one pathway can combine additively on some scale. Interpretation needs the mechanism.

**Factors with more levels.** A factor with $a$ levels and one with $b$ levels give $(a-1)(b-1)$ product columns, tested together with an $F$ test of $(a-1)(b-1)$ degrees of freedom: the interaction line of a two-way [[Analysis of Variance]].

**Product terms and collinearity.** Uncentred $x_1 x_2$ is often strongly correlated with $x_1$ and $x_2$, which inflates the standard errors of the main effects ([[Multicollinearity]]). Centring removes much of that correlation without changing the fit or the interaction test.

## Frontier (M1)

- **Context-specific genetic effects.** An eQTL whose effect depends on cell type, tissue, sex or a treatment is a genotype × context interaction ([[Expression Quantitative Trait Locus]]). In the GTEx atlas, cell type composition proved a key factor in interpreting regulatory effects measured in bulk tissues;[^gtex] a genotype × estimated cell-type proportion term is the regression form of that question, with the sample-size cost of rule 3.
- **Time courses.** In a treatment × time design, the interaction terms carry the question "does the treatment change the trajectory?"; expression design guides cover time-series designs among their layouts.[^law]
- **Genome-wide interaction scans** (gene × gene, gene × environment) multiply the number of tests while each test has little power, so their thresholds are far stricter than for main effects ([[Epistasis]], [[Multiple Testing Correction]]).

## Mathematical representation

- **Model.** $E[Y \mid x_1, x_2] = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_1 x_2$; $\partial E[Y]/\partial x_1 = \beta_1 + \beta_3 x_2$ and $\partial E[Y]/\partial x_2 = \beta_2 + \beta_3 x_1$.
- **2 × 2 design.** With cell means $\mu_{sv}$ (strain $s$, treatment $v$): $\beta_3 = (\mu_{BD} - \mu_{BV}) - (\mu_{AD} - \mu_{AV})$, the contrast $\mathbf{c}^\top\boldsymbol\mu$ with $\mathbf{c} = (1, -1, -1, 1)$ on $(\mu_{AV}, \mu_{AD}, \mu_{BV}, \mu_{BD})$.
- **Test.** $F = \dfrac{(\mathrm{RSS}_{\text{add}} - \mathrm{RSS}_{\text{int}})/q}{\mathrm{RSS}_{\text{int}}/(n - p)}$, with $q$ product columns and $p$ columns in the interaction model; for $q = 1$, $F = t^2$ of $\hat\beta_3$.
- **Precision (balanced 2 × 2, $n$ per cell).** Cell means are independent with variance $\sigma^2/n$. A within-strain effect has two terms: $2\sigma^2/n$. $\hat\beta_3$ has four terms of coefficient $\pm 1$: $4\sigma^2/n$. The averaged main effect $\tfrac12[(\mu_{AD} - \mu_{AV}) + (\mu_{BD} - \mu_{BV})]$ has four terms of coefficient $\pm\tfrac12$: $\sigma^2/n$.
- **Centring.** $(x_1 - a)(x_2 - b) = x_1x_2 - b\,x_1 - a\,x_2 + ab$, so $\{1, x_1, x_2, x_1x_2\}$ and their centred versions span the same space: same fit, same $\hat\beta_3$.

## Computational representation

```python
import numpy as np
from scipy import stats

# invented true cell means (log2 expression) and n = 4 mice per cell
true = {("A", "vehicle"): 6.0, ("A", "drug"): 8.0, ("B", "vehicle"): 6.5, ("B", "drug"): 7.0}
n, sd = 4, 0.3
rng = np.random.default_rng(7)
rows = [(s, t, mu + rng.normal(0, sd)) for (s, t), mu in true.items() for _ in range(n)]
y = np.array([v for *_, v in rows])
B = np.array([s == "B" for s, _, _ in rows], float)       # strain B indicator (reference: A)
D = np.array([t == "drug" for _, t, _ in rows], float)    # drug indicator (reference: vehicle)
one = np.ones_like(y)


def fit(X):
    beta, *_ = np.linalg.lstsq(X, y, rcond=None)
    r = y - X @ beta
    return beta, r @ r


X_add = np.column_stack([one, B, D])
X_int = np.column_stack([one, B, D, B * D])
(b_add, rss_add), (b_int, rss_int) = fit(X_add), fit(X_int)
print("additive    b0, strainB, drug        :", b_add.round(3), " RSS", round(rss_add, 3))
print("interaction b0, strainB, drug, B:drug:", b_int.round(3), " RSS", round(rss_int, 3))

m = {c: y[[(s, t) == c for s, t, _ in rows]].mean() for c in true}
print("cell means", {f"{s}/{t}": round(float(v), 3) for (s, t), v in m.items()})
effA, effB = m["A", "drug"] - m["A", "vehicle"], m["B", "drug"] - m["B", "vehicle"]
print(f"drug effect in A {effA:.3f}, in B {effB:.3f}, difference of differences {effB - effA:.3f}")

df = len(y) - X_int.shape[1]
s2 = rss_int / df
F = (rss_add - rss_int) / s2
se = np.sqrt(s2 * np.diag(np.linalg.inv(X_int.T @ X_int)))
print(f"interaction: F = {F:.1f} on (1, {df}) df, p = {stats.f.sf(F, 1, df):.1g}, t^2 = {(b_int[3] / se[3]) ** 2:.1f}")
print("SE/sigma: drug-in-A", np.sqrt(np.linalg.inv(X_int.T @ X_int)[2, 2]).round(3),
      " interaction", np.sqrt(np.linalg.inv(X_int.T @ X_int)[3, 3]).round(3))
# effect coding (-1/+1 halves): main effect of drug averaged over strains
Xe = np.column_stack([one, B - 0.5, D - 0.5, (B - 0.5) * (D - 0.5)])
print("SE/sigma: drug averaged over strains", np.sqrt(np.linalg.inv(Xe.T @ Xe)[2, 2]).round(3))
```

```text
additive    b0, strainB, drug        : [ 6.323 -0.232  1.285]  RSS 2.961
interaction b0, strainB, drug, B:drug: [ 5.935  0.545  2.061 -1.553]  RSS 0.548
cell means {'A/vehicle': 5.935, 'A/drug': 7.997, 'B/vehicle': 6.48, 'B/drug': 6.988}
drug effect in A 2.061, in B 0.508, difference of differences -1.553
interaction: F = 52.8 on (1, 12) df, p = 1e-05, t^2 = 52.8
SE/sigma: drug-in-A 0.707  interaction 1.0
SE/sigma: drug averaged over strains 0.5
```

The interaction model reproduces the cell means exactly, and $\hat\beta_3$ is the difference of the two observed drug effects.

## Worked example

> [!example] Reading `~ strain * treatment`
> 1. **Coefficients.** $\hat\beta_0 = 5.94$ (strain A, vehicle), $\hat\beta_1 = 0.55$ (B minus A under vehicle), $\hat\beta_2 = 2.06$ (drug effect in A), $\hat\beta_3 = -1.55$ (how much smaller the drug effect is in B).
> 2. **Drug effect in B.** $\hat\beta_2 + \hat\beta_3 = 0.51$ log2 units, about 1.4-fold, against about 4.2-fold in A.
> 3. **Test.** $F = 52.8$ on $(1, 12)$ degrees of freedom: the response differs between strains. The SE of $\hat\beta_3$ is $\sigma$ itself, twice that of the averaged drug effect.
> 4. **What not to report.** The additive model's 1.29 is an average of two different responses, true for neither strain.

## Common misconceptions

> [!warning] "Significant in one strain and not in the other, so the strains respond differently"
> Invented estimates: drug effect $0.80 \pm 0.30$ in strain A ($z = 2.67$, $p = 0.008$) and $0.35 \pm 0.30$ in strain B ($z = 1.17$, $p = 0.24$). Their difference is $0.45 \pm 0.42$ ($z = 1.06$, $p = 0.29$): no evidence of an interaction. The difference between "significant" and "not significant" is not itself significant; test $\beta_3$.

> [!warning] "In the interaction model, the drug coefficient is the drug effect"
> With reference coding it is the drug effect in the reference strain only. The average effect over strains is a combination of coefficients, or a single coefficient under sum-to-zero coding ([[Dummy Variable#Advanced (L3)]]).

> [!warning] "No interaction on the log scale means none on the raw scale"
> Equal fold changes are additive on the log scale and interacting on the raw scale (Advanced). State the scale with every claim about interaction.

> [!warning] "Drop the main effects that are not significant once the interaction is in"
> Without $x_1$ and $x_2$, the product term is forced to carry their effects, and its meaning changes with the coding of the predictors. Keep the lower-order terms.[^isl3]

## Exercises

> [!question] Exercise 1 (L2)
> Invented cell means (log2): wild type vehicle 5.0, wild type drug 6.5, mutant vehicle 5.2, mutant drug 5.4. With wild type and vehicle as references, give $\beta_0, \dots, \beta_3$ and the drug effect in each genotype.

> [!success]- Solution
> $\beta_0 = 5.0$; $\beta_1 = 5.2 - 5.0 = 0.2$ (mutant minus wild type under vehicle); $\beta_2 = 6.5 - 5.0 = 1.5$ (drug effect in wild type); $\beta_3 = (5.4 - 5.2) - 1.5 = -1.3$. Drug effect: 1.5 in wild type, $1.5 - 1.3 = 0.2$ in the mutant. The mutation nearly abolishes the response.

> [!question] Exercise 2 (L2)
> A model of a trait on dose (continuous) and genotype $G$ (1 for the mutant) gives $\hat y = 1.0 + 0.8\,\text{dose} + 0.5\,G - 0.6\,\text{dose} \times G$. Give the dose slope in each genotype, the genotype difference at dose 0 and at dose 2, and the dose at which the two lines cross.

> [!success]- Solution
> Slopes: 0.8 in wild type, $0.8 - 0.6 = 0.2$ in the mutant. Genotype difference $0.5 - 0.6\,\text{dose}$: 0.5 at dose 0, $0.5 - 1.2 = -0.7$ at dose 2. The lines cross at $\text{dose} = 0.5/0.6 \approx 0.83$: a crossover interaction within the dose range, so "the mutant has a higher trait" is true only at low doses.

> [!question] Exercise 3 (L2)
> Reads for one gene (invented): strain A 100 (vehicle) and 400 (drug); strain B 50 and 200. Is there an interaction on the raw scale? On the log2 scale? Which one does a count-based differential expression model look at?

> [!success]- Solution
> Raw: $(200 - 50) - (400 - 100) = -150$, an interaction. Log2: $(\log_2 200 - \log_2 50) - (\log_2 400 - \log_2 100) = 2 - 2 = 0$, none (the code above prints `0.0`). Count models use a log link, so the coefficients are log fold changes and this gene shows no strain × drug interaction there: both strains respond 4-fold.

> [!question] Exercise 4 (L3)
> In a balanced 2 × 2 design with $n$ samples per cell, show that $\operatorname{Var}(\hat\beta_3) = 4\sigma^2/n$ and that the drug effect averaged over strains has variance $\sigma^2/n$. How many samples per cell does an interaction half the size of the average drug effect need for the same $z$ as that effect with $n = 4$?

> [!success]- Solution
> Each cell mean has variance $\sigma^2/n$, independently. $\hat\beta_3 = \bar y_{BD} - \bar y_{BV} - \bar y_{AD} + \bar y_{AV}$: variance $4\sigma^2/n$. The averaged effect has four terms with coefficients $\pm\frac12$: $4 \times \frac14\,\sigma^2/n = \sigma^2/n$. For an effect $\delta$ with $n = 4$, $z = \delta/(\sigma/2)$. For an interaction $\delta/2$: $z = (\delta/2)/(2\sigma/\sqrt{n'})$; equality gives $\sqrt{n'}/4 = 2$, so $n' = 64$ per cell, 16 times more.

> [!question] Exercise 5 (L3, Python)
> Refit the strain × drug data with one mean per group (four indicators, no intercept) and test the contrast $(1, -1, -1, 1)$ on (A vehicle, A drug, B vehicle, B drug). Check that estimate and SE equal those of $\hat\beta_3$. Run after the code above.

> [!success]- Solution
> ```python
> G = np.column_stack([[(s, t) == c for s, t, _ in rows] for c in true]).astype(float)  # A/veh, A/drug, B/veh, B/drug
> mu, *_ = np.linalg.lstsq(G, y, rcond=None)
> c = np.array([1, -1, -1, 1.0])                       # (B drug - B vehicle) - (A drug - A vehicle)
> se_c = np.sqrt(s2 * c @ np.linalg.inv(G.T @ G) @ c)
> print("group means", mu.round(3), " contrast", round(float(c @ mu), 3), " SE", round(float(se_c), 3),
>       " same as B:drug coefficient:", np.isclose(c @ mu, b_int[3]), np.isclose(se_c, se[3]))
> ```
> ```text
> group means [5.935 7.997 6.48  6.988]  contrast -1.553  SE 0.214  same as B:drug coefficient: True True
> ```
> Both designs span the same column space (one free mean per group), so the residual variance and every estimable combination agree. The group-means form makes the biological question explicit as a [[Linear Contrast]].

> [!question] Exercise 6 (L3)
> Show that centring $x_1$ and $x_2$ before forming the product leaves $\hat\beta_3$ unchanged, and say which coefficients change and why.

> [!success]- Solution
> $(x_1 - a)(x_2 - b) = x_1x_2 - b\,x_1 - a\,x_2 + ab$: the centred columns are invertible linear combinations of $\{1, x_1, x_2, x_1x_2\}$, so the fitted values are the same. Matching the coefficient of $x_1x_2$ in both parameterizations gives $\beta_3' = \beta_3$. The main effects change: after centring, $\beta_1'$ is the slope of $x_1$ at $x_2 = b$ (the mean), $\beta_1' = \beta_1 + \beta_3 b$, instead of the slope at $x_2 = 0$.

## Mastery checklist

- [ ] 1 Recognized: I can say what an interaction is and recognize parallel versus non-parallel lines in an interaction plot.
- [ ] 2 Understood: I can read $\beta_0, \dots, \beta_3$ of a 2 × 2 model as cell means and a difference of differences, and explain why the additive model's single effect can be wrong for every group.
- [ ] 3 Practiced: I can fit additive and interaction models in Python, test the interaction with an $F$ test or a contrast, and compute its precision for a planned design.
- [ ] 4 Applied: on a public two-factor RNA-seq dataset (genotype × treatment), I tested the interaction gene by gene and examined the genes whose response depends on genotype.
- [ ] 5 Explained: I can teach scale dependence, crossover versus quantitative interactions, the sample-size cost of interactions and why "significant here, not there" is not a test.

## References

[^isl3]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 3 "Linear Regression": removing the additive assumption with interaction terms, the hierarchical principle (chapter number as checked in [[Linear Models]]).
[^law]: [[Law 2020 - A Guide to Creating Design Matrices for Gene Expression Experiments]], *F1000Research* 9:1444: models with interactions and time-series designs.
[^griffiths]: [[An Introduction to Genetic Analysis (Griffiths)]], 7th ed. (2000), treatment of genotype, phenotype and environment (norm of reaction).
[^lazic]: [[Experimental Design for Laboratory Biologists (Lazic)]], common designs (factorial designs).
[^gtex]: [[GTEx Portal]], key publication: The GTEx Consortium, *Science* 369(6509) (2020).
