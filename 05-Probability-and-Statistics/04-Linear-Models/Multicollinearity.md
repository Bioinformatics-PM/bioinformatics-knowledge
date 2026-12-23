---
aliases:
  - Collinearity
  - Variance Inflation Factor
  - VIF
  - Near-Collinearity
  - Multicolinéarité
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
  - "[[Correlation]]"
  - "[[Coefficient of Determination]]"
  - "[[Linear Independence]]"
  - "[[Matrix Rank]]"
related:
  - "[[Linkage Disequilibrium]]"
  - "[[Haplotype]]"
  - "[[Single Nucleotide Polymorphism]]"
  - "[[Fine-Mapping]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Batch Effect]]"
  - "[[Confounding]]"
  - "[[Condition Number]]"
  - "[[Ridge Regression]]"
  - "[[Regularization]]"
  - "[[Principal Component Analysis]]"
  - "[[Dummy Variable]]"
  - "[[Interaction Effect]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Principles of Population Genetics (Hartl)]]"
  - "[[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]]"
---

# Multicollinearity

> [!abstract]
> Predictors are collinear when some of them can be predicted from the others. The model still fits, but it cannot tell how to share the effect between them: coefficients become imprecise and unstable. Two SNPs in linkage disequilibrium, or a batch that mostly coincides with the condition, are the genomic cases.

## Definition

**Multicollinearity** (collinearity) is a strong linear relationship among two or more predictors of a regression, so that one predictor is well predicted by the others. It reduces the accuracy of the coefficient estimates, inflates their standard errors and so lowers the power of their $t$ tests.[^isl3] Its standard measure for predictor $j$ is the **variance inflation factor**

$$\mathrm{VIF}_j = \frac{1}{1 - R_j^2},$$

where $R_j^2$ is the [[Coefficient of Determination]] of $x_j$ regressed on all the other predictors. The minimum is 1 (no collinearity); values above 5 or 10 are a common rule of thumb for a problematic amount.[^isl3] **Exact** collinearity, $R_j^2 = 1$, is linear dependence of the columns of $X$: the design is rank-deficient and the coefficients are not identifiable ([[Design Matrix]], [[Matrix Rank]]).

> [!tip] In plain words
> Try to predict $x_j$ from the other predictors. The better this works, the less $x_j$ brings of its own, and the less certain its coefficient. With $R_j^2 = 0.9$, the variance of that coefficient is 10 times what it would be without any overlap.

## Why it matters

- **Linked SNPs.** Nearby variants are inherited together on [[Haplotype|haplotypes]], so their genotype dosages are correlated ([[Linkage Disequilibrium]]). A joint model of two such SNPs cannot say which one carries the association: the statistical side of [[Fine-Mapping]].
- **Batch and condition.** When processing batches line up with biological groups, the condition effect is estimated from the few samples where they disagree; when they coincide completely, it cannot be estimated at all.[^leek] The VIF of the condition coefficient prices the imbalance in samples ([[Batch Effect]]).
- **Covariates that travel together.** Age and disease duration, $x$ and $x^2$, a main effect and its product term, cell-type proportions that sum to 1 (exactly collinear with the intercept).
- **Numerics.** A nearly singular $X^\top X$ makes naive solvers lose precision ([[Condition Number]]).

## Core (L2)

### What it does, and what it does not

If the model is correct, collinearity does **not** bias the estimates. It **inflates their variance**: $\operatorname{Var}(\hat\beta_j)$ is multiplied by $\mathrm{VIF}_j$ and $\mathrm{SE}(\hat\beta_j)$ by $\sqrt{\mathrm{VIF}_j}$, compared with a predictor uncorrelated with the others ([[Multiple Linear Regression#Advanced (L3)]] derives $\operatorname{Var}(\hat\beta_j) = \sigma^2/\big(S_{jj}(1 - R_j^2)\big)$). Symptoms:

- large standard errors, coefficients that change a lot when a few samples or a predictor are added or removed, signs that contradict the marginal associations;
- individual $t$ tests non-significant while the joint $F$ test of the same predictors is highly significant;
- strongly negatively correlated estimates: what one coefficient gains, the other loses.

Unaffected: the fitted values, predictions for new samples with the same correlation structure, the joint test, and well-determined combinations such as the sum of the two coefficients (Advanced).

### Reading the VIF

With two predictors, $R_j^2 = r^2$, the squared correlation between them:

| $r$ | 0.5 | 0.8 | 0.9 | 0.95 | 0.99 |
|---|---:|---:|---:|---:|---:|
| VIF | 1.33 | 2.78 | 5.26 | 10.3 | 50.3 |
| SE inflation $\sqrt{\mathrm{VIF}}$ | 1.15 | 1.67 | 2.29 | 3.20 | 7.09 |

A VIF of 5 means the coefficient is as precise as it would be with one fifth of the samples and an uncorrelated predictor. With three or more predictors, a pairwise correlation matrix can miss collinearity that involves several variables at once; the VIF, which regresses each predictor on all the others, does not.[^isl3]

### Bio: two SNPs in linkage disequilibrium

An invented region: two SNPs with allele frequencies 0.3 and haplotype frequencies chosen so that their dosage correlation is about 0.9; only SNP 1 affects the trait (+0.3 per allele, 500 people). Under random union of gametes the correlation of the two dosages equals the LD correlation $r$ between the alleles on haplotypes (Mathematical representation).[^hartl]

| Model | SNP 1: estimate (SE), $p$ | SNP 2: estimate (SE), $p$ |
|---|---|---|
| SNP 1 alone | 0.337 (0.070), $1.8 \times 10^{-6}$ | |
| SNP 2 alone | | 0.306 (0.070), $1.6 \times 10^{-5}$ |
| Both | 0.325 (0.158), 0.04 | 0.013 (0.159), 0.93 |

Joint $F$ test of both SNPs: $F = 11.6$, $p = 1.1 \times 10^{-5}$. VIF = 5.13 for each SNP, and the joint standard errors are $\sqrt{5.13} = 2.26$ times the marginal ones.

- SNP 2 is strongly associated on its own **only through LD** with SNP 1.
- Jointly, the region is clearly associated, but the split between the SNPs is uncertain: here the data favour SNP 1, yet in repeated studies SNP 2 gets the larger estimate 18 % of the time (Exercise 4).
- Only data in which the two dosages disagree more often (more samples, or a population with weaker LD between them) sharpen the split.

![[multicollinearity-coefficient-ellipses.svg]]

### Bio: batch partly confounded with condition

Allocations of control and treated samples to two processing batches (columns intercept, batch, condition):

| Controls/treated in batch A, in batch B | $r$(batch, condition) | VIF of condition |
|---|---:|---:|
| 2/2, 2/2 | 0 | 1.00 |
| 3/1, 1/3 | 0.5 | 1.33 |
| 5/1, 1/5 | 0.667 | 1.80 |
| 6/0, 0/6 | 1 | infinite (rank-deficient) |

The VIFs are the variance ratios found for the same allocations in [[Design Matrix]] ($0.816^2/0.707^2 = 1.33$, $0.775^2/0.577^2 = 1.80$): imbalance costs samples, complete confounding costs the question.[^leek]

### What to do

1. **Prevent it by design**: balance conditions across batches, sexes across groups ([[Design Matrix]]).
2. **Ignore it if it only concerns nuisance covariates.** What matters is the VIF of the coefficient you test; correlated adjustment variables can stay.
3. **Test the group, not the members**: an $F$ test for the block of correlated predictors, or report the well-determined combination.
4. **Drop or combine redundant predictors**, such as one SNP per tightly linked group, or an average of replicate measurements.
5. **Centre before forming powers and products** ([[Multiple Linear Regression]], [[Interaction Effect]]).
6. **Shrink**: ridge regression or regression on principal components trade a little bias for a large drop in variance ([[Ridge Regression]], [[Principal Component Analysis]]).[^isl]

## Advanced (L3)

**The geometry of the inflation.** For two standardized predictors with correlation $r$, $X^\top X/n$ is the correlation matrix $R = \begin{pmatrix} 1 & r \\ r & 1 \end{pmatrix}$, whose inverse is $\frac{1}{1 - r^2}\begin{pmatrix} 1 & -r \\ -r & 1 \end{pmatrix}$. Hence $\operatorname{Var}(\hat\beta_j) = \sigma^2/\big(n(1 - r^2)\big)$ and $\operatorname{corr}(\hat\beta_1, \hat\beta_2) = -r$. $R$ has eigenvalues $1 + r$ along $(1, 1)/\sqrt2$ and $1 - r$ along $(1, -1)/\sqrt2$: the sum $\beta_1 + \beta_2$ is estimated with variance $2\sigma^2/\big(n(1 + r)\big)$, smaller than with uncorrelated predictors, while the difference has $2\sigma^2/\big(n(1 - r)\big)$, huge as $r \to 1$. The data say "together the two SNPs add about 0.3 per allele" precisely (SE 0.072 in the example, against 0.158 for each) and almost nothing about the split: the elongated ellipse above.

**Condition number.** $\kappa = \sqrt{\lambda_{\max}/\lambda_{\min}}$ of the predictor correlation matrix summarizes collinearity of the whole design: $\sqrt{(1 + r)/(1 - r)} = 4.3$ for the SNP pair. Forming $X^\top X$ squares the condition number of $X$ (its singular values are squared), which is why least-squares software solves through QR or the SVD instead of inverting $X^\top X$ ([[Condition Number]], [[Singular Value Decomposition]]).

**Collinearity is not confounding.** Collinearity is a property of the predictors; [[Confounding]] is a causal structure. A confounder is usually collinear with the exposure, and adjusting for it is necessary despite the VIF cost: the alternative is a biased estimate. A collinear variable that is not a confounder (a precision covariate correlated with the exposure, say) costs precision without removing bias. The VIF says how much an adjustment costs, not whether it is needed.

**Exact collinearity in genomic designs.** Indicators of every level of a factor plus an intercept ([[Dummy Variable]]); proportions that sum to 1; a sample-level variable constant within blocks; more predictors than samples. Each makes $X$ rank-deficient; the fix is a different parameterization, a different design, or [[Regularization]].

## Mathematical representation

- $\mathrm{VIF}_j = 1/(1 - R_j^2) = [R^{-1}]_{jj}$, with $R$ the correlation matrix of the predictors (checked numerically below). $\operatorname{Var}(\hat\beta_j) = \sigma^2\,\mathrm{VIF}_j / S_{jj}$, where $S_{jj} = \sum_i (x_{ij} - \bar x_j)^2$.
- **Two standardized predictors**: $\operatorname{Var}(\hat\beta_j) = \dfrac{\sigma^2}{n(1 - r^2)}$, $\operatorname{corr}(\hat\beta_1, \hat\beta_2) = -r$, $\kappa = \sqrt{(1 + r)/(1 - r)}$.
- **Dosage correlation is LD.** Let $a_h, b_h \in \{0, 1\}$ indicate the alleles $A$ and $B$ on haplotype $h \in \{1, 2\}$ of a person, with $P(a_h = 1) = p_A$ and $P(a_h = b_h = 1) = p_{AB}$, so $\operatorname{Cov}(a_h, b_h) = p_{AB} - p_Ap_B = D$.[^hartl] Dosages are $x_A = a_1 + a_2$, $x_B = b_1 + b_2$. With the two haplotypes independent (random union of gametes), $\operatorname{Cov}(x_A, x_B) = 2D$ and $\operatorname{Var}(x_A) = 2p_A(1 - p_A)$, so
$$\operatorname{corr}(x_A, x_B) = \frac{D}{\sqrt{p_A(1 - p_A)\,p_B(1 - p_B)}} = r,$$
the correlation of the two alleles on a haplotype. In the example $D = 0.279 - 0.3 \times 0.3 = 0.189$ and $r = 0.189/0.21 = 0.9$.
  > [!tip] In plain words
  > The factor 2, for the two haplotypes of a person, appears above and below and cancels. What is left is $D$, how far the two alleles travel together more (or less) often than chance predicts, rescaled to lie between −1 and 1.

## Computational representation

The VIF by its definition (regress each column on the others) and by the inverse correlation matrix, on the invented SNP pair and on the batch allocations.

```python
import numpy as np
from scipy import stats

# invented haplotype frequencies for SNP1 (A/a) and SNP2 (B/b): p_A = p_B = 0.3, D = 0.189, r = 0.9
haps = {(1, 1): 0.279, (1, 0): 0.021, (0, 1): 0.021, (0, 0): 0.679}
keys, probs = list(haps), list(haps.values())
rng = np.random.default_rng(11)
n = 500
h = rng.choice(len(keys), size=(n, 2), p=probs)            # two haplotypes per person (random mating)
g1 = np.array([keys[a][0] + keys[b][0] for a, b in h], float)
g2 = np.array([keys[a][1] + keys[b][1] for a, b in h], float)
y = 0.3 * g1 + rng.normal(0, 1, n)                          # invented: only SNP1 is causal
one = np.ones(n)


def ols(X, y):
    beta, *_ = np.linalg.lstsq(X, y, rcond=None)
    r = y - X @ beta
    s2 = r @ r / (len(y) - X.shape[1])
    cov = s2 * np.linalg.inv(X.T @ X)
    return beta, np.sqrt(np.diag(cov)), r @ r, cov


def vif(X):
    """VIF of each non-intercept column: 1 / (1 - R^2 of that column on all the others)."""
    out = []
    for j in range(1, X.shape[1]):
        others = np.delete(X, j, axis=1)
        b, *_ = np.linalg.lstsq(others, X[:, j], rcond=None)
        e = X[:, j] - others @ b
        r2 = 1 - e @ e / np.sum((X[:, j] - X[:, j].mean()) ** 2)
        out.append(1 / (1 - r2))
    return np.round(out, 2)


print(f"dosage correlation r = {np.corrcoef(g1, g2)[0, 1]:.3f}")
for name, X in (("SNP1 alone", np.column_stack([one, g1])), ("SNP2 alone", np.column_stack([one, g2])),
                ("joint", np.column_stack([one, g1, g2]))):
    b, se, rss, _ = ols(X, y)
    t = b[1:] / se[1:]
    p = 2 * stats.t.sf(np.abs(t), n - X.shape[1])
    print(f"{name:<11} beta {np.round(b[1:], 3)}  SE {np.round(se[1:], 3)}  p {np.array2string(p, precision=2)}")
Xj = np.column_stack([one, g1, g2])
b, se, rss, cov = ols(Xj, y)
print("VIF by regression", vif(Xj), " VIF = diag of inverse correlation matrix",
      np.round(np.diag(np.linalg.inv(np.corrcoef(g1, g2))), 2))
c = np.array([0, 1, 1.0])
print(f"SE(b1 + b2) = {np.sqrt(c @ cov @ c):.3f}, corr(b1, b2) = {cov[1, 2] / np.sqrt(cov[1, 1] * cov[2, 2]):.2f}")
_, _, rss0, _ = ols(one[:, None], y)
F = ((rss0 - rss) / 2) / (rss / (n - 3))
print(f"joint F test of both SNPs: F = {F:.1f}, p = {stats.f.sf(F, 2, n - 3):.1e}")
lam = np.linalg.eigvalsh(np.corrcoef(g1, g2))
print("eigenvalues of the correlation matrix", np.round(lam, 3), " condition number", round(float(np.sqrt(lam[-1] / lam[0])), 2))

print("---- batch and condition")
def batch_design(alloc):
    """alloc: (controls in batch A, treated in A, controls in B, treated in B)."""
    cA, tA, cB, tB = alloc
    batch = [0] * (cA + tA) + [1] * (cB + tB)
    cond = [0] * cA + [1] * tA + [0] * cB + [1] * tB
    return np.column_stack([np.ones(len(batch)), batch, cond]).astype(float)


for alloc in ((2, 2, 2, 2), (3, 1, 1, 3), (5, 1, 1, 5), (6, 0, 0, 6)):
    X = batch_design(alloc)
    if np.linalg.matrix_rank(X) < X.shape[1]:
        print(alloc, "rank-deficient: VIF infinite")
    else:
        print(alloc, "r(batch, condition) =", round(float(np.corrcoef(X[:, 1], X[:, 2])[0, 1]), 3), " VIF", vif(X))
```

```text
dosage correlation r = 0.897
SNP1 alone  beta [0.337]  SE [0.07]  p [1.82e-06]
SNP2 alone  beta [0.306]  SE [0.07]  p [1.63e-05]
joint       beta [0.325 0.013]  SE [0.158 0.159]  p [0.04 0.93]
VIF by regression [5.13 5.13]  VIF = diag of inverse correlation matrix [5.13 5.13]
SE(b1 + b2) = 0.072, corr(b1, b2) = -0.90
joint F test of both SNPs: F = 11.6, p = 1.1e-05
eigenvalues of the correlation matrix [0.103 1.897]  condition number 4.3
---- batch and condition
(2, 2, 2, 2) r(batch, condition) = 0.0  VIF [1. 1.]
(3, 1, 1, 3) r(batch, condition) = 0.5  VIF [1.33 1.33]
(5, 1, 1, 5) r(batch, condition) = 0.667  VIF [1.8 1.8]
(6, 0, 0, 6) rank-deficient: VIF infinite
```

## Worked example

> [!example] How much does LD cost a joint model?
> 1. **From LD to VIF.** Two SNPs with $r^2 = 0.8$: in a model with both, $R_j^2 = 0.8$ and $\mathrm{VIF} = 1/(1 - 0.8) = 5$.
> 2. **Precision.** Each SE is $\sqrt5 = 2.24$ times what it would be for unlinked SNPs; matching that precision with unlinked SNPs would take a fifth of the samples.
> 3. **What stays precise.** The sum $\beta_1 + \beta_2$, the regional effect, has variance $2\sigma^2/\big(n(1 + r)\big)$ for standardized dosages: with $r = 0.89$, about half of what it would be without LD.
> 4. **Reading the output.** In the table above, SNP 2 is highly significant alone ($p = 1.6 \times 10^{-5}$) but not jointly ($p = 0.93$), while the joint $F$ test is strong ($p = 1.1 \times 10^{-5}$): the region is associated, and SNP 1 is favoured but not proven.

## Common misconceptions

> [!warning] "Multicollinearity biases the coefficients"
> Under a correct model the estimates stay unbiased; they become imprecise. Across replicate studies they scatter widely around the truth (mean 0.295 and 0.004 for true values 0.3 and 0, Exercise 4), along the direction the data cannot resolve.

> [!warning] "No large pairwise correlation, no multicollinearity"
> With four independent standardized predictors and a fifth equal to their sum, every pairwise correlation is at most 0.5, yet the fifth is exactly predictable from the others (Exercise 6). Use VIFs, not the correlation matrix alone.[^isl3]

> [!warning] "Of two linked SNPs, the one that stays significant in the joint model is the causal one"
> Which one keeps significance can flip between studies of the same population (18 % of replicates in Exercise 4). The joint model shows that the data cannot cleanly separate them; deciding needs fine-mapping evidence, other populations or function.

> [!warning] "A collinear model is useless for prediction"
> Fitted values and predictions for new samples drawn from the same population (same LD, same batch structure) are unaffected. Only the attribution of the effect to individual predictors suffers.

## Exercises

> [!question] Exercise 1 (L2)
> Two predictors have correlation $r = 0.5$, $0.9$, then $0.99$. Give the VIF, the SE inflation, and how many samples would give the same precision with uncorrelated predictors if you have 1,000.

> [!success]- Solution
> VIF $= 1/(1 - r^2)$: 1.33, 5.26, 50.3; SE inflation $\sqrt{\mathrm{VIF}}$: 1.15, 2.29, 7.09. Variance scales as $1/n$, so 1,000 collinear samples are worth $1000/\mathrm{VIF}$ uncorrelated ones: 750, 190 and 20.

> [!question] Exercise 2 (L2)
> In the SNP table, SNP 2 has $p = 1.6 \times 10^{-5}$ alone and $p = 0.93$ jointly. Explain both numbers, and say what the joint $F$ test adds.

> [!success]- Solution
> Alone, SNP 2's dosage stands in for SNP 1's ($r = 0.9$), so it picks up most of SNP 1's effect: $0.306 \approx 0.9 \times 0.337$. Jointly, its coefficient measures its effect with SNP 1 held fixed, which is zero here, and its SE is 2.3 times larger because few people have discordant genotypes. The joint $F$ test ($p = 1.1 \times 10^{-5}$) shows that the pair explains the trait even though neither coefficient is precisely attributed: the region is associated.

> [!question] Exercise 3 (L2)
> Sixteen samples in two batches of eight: batch A has 6 treated and 2 controls, batch B has 2 treated and 6 controls. Compute the correlation between the batch-B and treated indicators and the VIF of the condition coefficient.

> [!success]- Solution
> Both indicators have mean $1/2$. Treated samples in batch B: 2 of 16, so $\operatorname{Cov} = 2/16 - 1/4 = -1/8$, and each variance is $1/4$: $r = -0.5$. VIF $= 1/(1 - 0.25) = 1.33$, the same price as the 3/1, 1/3 allocation: about a third more samples than a balanced design for the same precision.

> [!question] Exercise 4 (L3, Python)
> Repeat the SNP study 2,000 times (same haplotype frequencies and effect, new samples) and summarize the joint estimates: means, SDs, their correlation and how often SNP 2 gets the larger estimate. Run after the code above.

> [!success]- Solution
> ```python
> est = []
> for _ in range(2000):
>     h = rng.choice(len(keys), size=(n, 2), p=probs)
>     a1 = np.array([keys[a][0] + keys[b][0] for a, b in h], float)
>     a2 = np.array([keys[a][1] + keys[b][1] for a, b in h], float)
>     yy = 0.3 * a1 + rng.normal(0, 1, n)
>     bb, *_ = np.linalg.lstsq(np.column_stack([one, a1, a2]), yy, rcond=None)
>     est.append(bb[1:])
> est = np.array(est)
> print("mean of estimates", est.mean(0).round(3), " SD", est.std(0).round(3),
>       " corr", round(float(np.corrcoef(est.T)[0, 1]), 2), " share with b2 > b1", round(float(np.mean(est[:, 1] > est[:, 0])), 3))
> ```
> ```text
> mean of estimates [0.295 0.004]  SD [0.163 0.162]  corr -0.9  share with b2 > b1 0.178
> ```
> Unbiased (means close to 0.3 and 0), imprecise (SD 0.16, matching the SE 0.158 of one study), and anticorrelated at $-0.9 = -r$. In 18 % of studies the non-causal SNP gets the larger effect.

> [!question] Exercise 5 (L3)
> For two standardized predictors with correlation $r$, show that $\operatorname{corr}(\hat\beta_1, \hat\beta_2) = -r$ and compute the variances of $\hat\beta_1 + \hat\beta_2$ and $\hat\beta_1 - \hat\beta_2$. Relate them to the eigenvalues of $R$ and to the shape of the confidence ellipse.

> [!success]- Solution
> $\operatorname{Var}(\hat{\boldsymbol\beta}) = \frac{\sigma^2}{n}R^{-1} = \frac{\sigma^2}{n(1 - r^2)}\begin{pmatrix} 1 & -r \\ -r & 1\end{pmatrix}$, so the correlation is $-r$. For $\mathbf{c} = (1, \pm 1)$: $\mathbf{c}^\top R^{-1}\mathbf{c} = \frac{2 \mp 2r}{1 - r^2}$, giving $\frac{2\sigma^2}{n(1 + r)}$ for the sum and $\frac{2\sigma^2}{n(1 - r)}$ for the difference. These are $2\sigma^2/(n\lambda)$ with $\lambda = 1 \pm r$ the eigenvalues of $R$: the ellipse's axes point along $(1, 1)$ and $(1, -1)$, with length ratio $\sqrt{(1 + r)/(1 - r)} = \kappa$, 4.36 for $r = 0.9$.

> [!question] Exercise 6 (L3)
> Let $x_1, \dots, x_4$ be independent with variance 1 and $x_5 = x_1 + x_2 + x_3 + x_4$. Compute all pairwise correlations and $\mathrm{VIF}_5$. What changes if $x_5$ has independent noise of variance 0.04 added?

> [!success]- Solution
> $\operatorname{corr}(x_i, x_j) = 0$ for $i \ne j \le 4$, and $\operatorname{corr}(x_i, x_5) = 1/\sqrt{4} = 0.5$. Yet $x_5$ is an exact linear combination of the others: $R_5^2 = 1$, VIF infinite, $X$ rank-deficient. With noise, $\operatorname{Var}(x_5) = 4.04$ and $R_5^2 = 4/4.04$, so $\mathrm{VIF}_5 = 4.04/0.04 = 101$, while every pairwise correlation is still below 0.5.

## Mastery checklist

- [ ] 1 Recognized: I can say what multicollinearity is and name two genomic situations where it occurs.
- [ ] 2 Understood: I can explain why collinearity inflates variance without biasing estimates, read a VIF, and explain marginal versus joint results for linked SNPs.
- [ ] 3 Practiced: I can compute VIFs by regression and by the inverse correlation matrix, and show by simulation that estimates scatter along the poorly determined direction.
- [ ] 4 Applied: on public genotype data for one region, I computed the LD between candidate SNPs, fitted them jointly and reported what the data can and cannot attribute.
- [ ] 5 Explained: I can teach the eigen-geometry of collinearity, the condition number, the difference between collinearity and confounding, and when ridge regression or design changes are the remedy.

## References

[^isl3]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 3 "Linear Regression", potential problems of the linear model: collinearity and the variance inflation factor (chapter number as checked in [[Linear Models]]).
[^isl]: [[An Introduction to Statistical Learning (James)]], Python edition (2023), shrinkage methods and dimension reduction (ridge regression, principal components regression).
[^hartl]: [[Principles of Population Genetics (Hartl)]], 4th ed. (2006), linkage disequilibrium: gametic (haplotype) frequencies and $D$.
[^leek]: [[Leek 2010 - Tackling the Widespread and Critical Impact of Batch Effects]], *Nature Reviews Genetics* 11(10):733-739.
