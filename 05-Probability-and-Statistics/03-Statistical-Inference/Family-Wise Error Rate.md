---
aliases:
  - FWER
  - Familywise Error Rate
  - Bonferroni Correction
  - Holm-Bonferroni Method
  - Holm Procedure
  - Taux d'erreur familial
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Multiple Testing Correction]]"
  - "[[P-Value]]"
  - "[[Hypothesis Testing]]"
  - "[[Probability Space]]"
related:
  - "[[False Discovery Rate]]"
  - "[[Benjamini-Hochberg Procedure]]"
  - "[[Statistical Power]]"
  - "[[Permutation Test]]"
  - "[[Genome-Wide Association Study]]"
  - "[[Inclusion-Exclusion Principle]]"
projects: []
sources:
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Holm 1979 - A Simple Sequentially Rejective Multiple Test Procedure]]"
  - "[[Benjamini 1995 - Controlling the False Discovery Rate]]"
  - "[[Risch 1996 - The Future of Genetic Studies of Complex Human Diseases]]"
---

# Family-Wise Error Rate

> [!abstract]
> The family-wise error rate is the probability that a list of results contains even one false positive; Bonferroni and Holm keep it below 5 % by asking each individual test for much stronger evidence.

## Definition

In a family of $m$ tested hypotheses, the **family-wise error rate (FWER)** is the probability of rejecting at least one true null hypothesis: $\mathrm{FWER} = P(V \ge 1)$, where $V$ counts the false positives ([[Multiple Testing Correction#The outcome table]]).[^isl13] A procedure controls the FWER **strongly** at level $\alpha$ if $P(V \ge 1) \le \alpha$ whatever the set of true nulls, and **weakly** if this holds only when all nulls are true. Holm's procedure gives the prescribed protection for any combination of true hypotheses, that is, strong control.[^holm]

## Why it matters

- **Genome-wide significance is FWER control.** The $5 \times 10^{-8}$ threshold of association studies came from a Bonferroni-type correction for the number of tests in a genome-wide screen.[^risch] A variant passing it is reported as a finding, not a candidate ([[Genome-Wide Association Study]]).
- **Confirmatory and clinical claims.** When a few markers are validated for a diagnostic panel, or a handful of pre-registered hypotheses are tested, a single false positive is costly, and the FWER is the right guarantee.
- **It is the strict end of a trade-off.** FWER control costs power: about four times more replicates for 20,000 genes than for one test ([[Statistical Power#Multiple testing raises the bar]]). Screens therefore control the [[False Discovery Rate]] instead.[^bh]

## Core (L2)

### Bonferroni

Reject $H_i$ when $p_i \le \alpha/m$. By the union bound, the probability that any of the $m_0$ true nulls falls below $\alpha/m$ is at most $m_0 \alpha/m \le \alpha$, **with no assumption on the dependence** between tests (Mathematical representation).[^isl13] The Bonferroni adjusted p-value is $\min(1, m\,p_i)$.

Under independence, the exact per-test level giving FWER $= \alpha$ is $1 - (1 - \alpha)^{1/m}$ (Šidák). It is barely larger than $\alpha/m$: $2.5647 \times 10^{-6}$ against $2.5 \times 10^{-6}$ for $m = 20{,}000$. The union bound costs almost nothing, which is why Bonferroni is the standard form.

### Holm's step-down procedure

Bonferroni uses the same strict threshold for every test, even after some hypotheses have been rejected. Holm's sequentially rejective procedure relaxes the threshold step by step:[^holm]

1. Sort the p-values: $p_{(1)} \le p_{(2)} \le \dots \le p_{(m)}$.
2. For $k = 1, 2, \dots$: if $p_{(k)} \le \dfrac{\alpha}{m - k + 1}$, reject $H_{(k)}$ and continue; otherwise **stop** and reject nothing further.

```mermaid
flowchart LR
    S["sort p-values<br/>k = 1"] --> C{"p(k) ≤ α / (m − k + 1) ?"}
    C -- yes --> R["reject H(k)<br/>k = k + 1"]
    R --> C
    C -- no --> E["stop: H(k), ..., H(m)<br/>not rejected"]
```

The first threshold is Bonferroni's $\alpha/m$, the last is $\alpha$. Holm therefore rejects everything Bonferroni rejects, and sometimes more: it is uniformly more powerful, and still controls the FWER strongly under any dependence.[^holm] Its adjusted p-values are $\tilde p_{(k)} = \max_{j \le k} \min\big(1, (m - j + 1)\,p_{(j)}\big)$; the running maximum makes them monotone, so the decision "adjusted $\le \alpha$" reproduces the stopping rule.

### Bio: validating eight candidate genes

Eight genes from a screen are re-measured by qPCR on new samples, and the lab wants at most a 5 % chance that any of the confirmed genes is a false positive. The p-values (invented) are $0.001, 0.004, 0.008, 0.012, 0.030, 0.046, 0.21, 0.64$. Bonferroni (threshold $0.05/8 = 0.00625$) confirms 2 genes; Holm confirms 3 (worked example). Unadjusted, 6 genes would pass 0.05, and with 8 null genes the chance of at least one false confirmation would be $1 - 0.95^8 = 0.34$.

## Advanced (L3)

- **Why the Holm proof needs no independence.** If any true null is rejected, look at the first one rejected, at step $k$. The $k - 1$ hypotheses rejected before it are false nulls, so $k - 1 \le m - m_0$ and its threshold $\alpha/(m - k + 1) \le \alpha/m_0$. Hence some true null has $p \le \alpha/m_0$, an event of probability at most $\alpha$ by the union bound over the $m_0$ true nulls.
- **Dependence makes Bonferroni and Holm conservative.** With correlated statistics (variants in linkage disequilibrium, co-expressed genes), the real FWER falls below $\alpha$ ([[Multiple Testing Correction#Advanced (L3)]]). Max-statistic [[Permutation Test|permutation]] thresholds recover power by estimating the null distribution of $\max_j |T_j|$ with the correlation included; their basic guarantee is derived under the complete null (weak control).
- **The gain of Holm depends on the number of real effects.** Thresholds only relax after rejections, so with few false nulls Holm and Bonferroni nearly coincide (2.52 against 2.45 true rejections on average with 5 real effects among 20 tests, Exercise 5); with many strong effects, Holm's later thresholds approach $\alpha$.
- **FWER and FDR.** When all nulls are true, $V \ge 1$ exactly when the false discovery proportion is 1, so FDR = FWER; otherwise FDR $\le$ FWER. Any FWER-controlling procedure also controls the FDR, but not the reverse.[^bh]

## Mathematical representation

- **Setting**: p-values $p_1, \dots, p_m$, true nulls $I_0$, $m_0 = |I_0|$, each $p_i$ valid: $P(p_i \le u) \le u$ for $i \in I_0$ and $u \in [0, 1]$ ([[P-Value]]).
- **FWER** of a rejection rule $\mathcal R$: $P(\mathcal R \cap I_0 \neq \emptyset)$.
- **Bonferroni**: $\mathcal R = \{i : p_i \le \alpha/m\}$ and, by Boole's inequality $P(\bigcup A_i) \le \sum P(A_i)$ ([[Probability Space]], [[Inclusion-Exclusion Principle]]),
$$P(V \ge 1) = P\Big(\bigcup_{i \in I_0} \{p_i \le \tfrac{\alpha}{m}\}\Big) \le \sum_{i \in I_0} \frac{\alpha}{m} = \frac{m_0}{m}\,\alpha \le \alpha.$$
  > [!tip] In plain words
  > The chance of at least one false alarm is at most the sum of the chances of each one ($\bigcup$ means "at least one of them"). Each test gets a share $\alpha/m$ of the allowed risk: 0.0025 each for 20 tests at 0.05.
- **Šidák** (independent tests): per-test level $c$ with $1 - (1 - c)^m = \alpha$, i.e. $c = 1 - (1 - \alpha)^{1/m}$; $c \ge \alpha/m$ since $(1 - \alpha/m)^m \ge 1 - \alpha$ (Bernoulli's inequality).
- **Holm**: $k^* = \min\{k : p_{(k)} > \alpha/(m - k + 1)\}$ (or $m + 1$ if none), reject $H_{(1)}, \dots, H_{(k^* - 1)}$.
- **Adjusted p-values**: Bonferroni $\tilde p_i = \min(1, m p_i)$; Holm $\tilde p_{(k)} = \max_{j \le k} \min(1, (m - j + 1) p_{(j)})$. Holm's are never larger than Bonferroni's.

## Computational representation

Bonferroni and Holm adjusted p-values in the standard library, on the eight invented p-values of the Bio example:

```python
def bonferroni_adjust(p):
    m = len(p)
    return [min(1.0, m * x) for x in p]


def holm_adjust(p):
    """Holm step-down adjusted p-values, returned in the original order."""
    m = len(p)
    order = sorted(range(m), key=p.__getitem__)
    adj, running = [0.0] * m, 0.0
    for rank, i in enumerate(order):                 # rank 0 = smallest p-value
        running = max(running, min(1.0, (m - rank) * p[i]))   # enforce monotonicity
        adj[i] = running
    return adj


p = [0.001, 0.004, 0.008, 0.012, 0.030, 0.046, 0.21, 0.64]   # invented, already sorted
alpha, m = 0.05, len(p)
print("Holm thresholds:", [round(alpha / (m - k), 5) for k in range(m)])
print("Bonferroni adjusted:", [round(x, 3) for x in bonferroni_adjust(p)])
print("Holm adjusted:      ", [round(x, 3) for x in holm_adjust(p)])
print("rejected at 0.05: Bonferroni", sum(x <= alpha for x in bonferroni_adjust(p)),
      "| Holm", sum(x <= alpha for x in holm_adjust(p)))
for m in (8, 20_000):
    print(f"m = {m}: Bonferroni level {alpha / m:.4e}, Sidak level {1 - (1 - alpha) ** (1 / m):.4e}")
```

```text
Holm thresholds: [0.00625, 0.00714, 0.00833, 0.01, 0.0125, 0.01667, 0.025, 0.05]
Bonferroni adjusted: [0.008, 0.032, 0.064, 0.096, 0.24, 0.368, 1.0, 1.0]
Holm adjusted:       [0.008, 0.028, 0.048, 0.06, 0.12, 0.138, 0.42, 0.64]
rejected at 0.05: Bonferroni 2 | Holm 3
m = 8: Bonferroni level 6.2500e-03, Sidak level 6.3912e-03
m = 20000: Bonferroni level 2.5000e-06, Sidak level 2.5647e-06
```

## Worked example

> [!example] Holm on the eight candidate genes
> 1. **Sort**: the p-values are already in order, $m = 8$, $\alpha = 0.05$.
> 2. **Step 1**: $0.001 \le 0.05/8 = 0.00625$: reject.
> 3. **Step 2**: $0.004 \le 0.05/7 = 0.00714$: reject.
> 4. **Step 3**: $0.008 \le 0.05/6 = 0.00833$: reject. Bonferroni stops before this gene, since $0.008 > 0.00625$.
> 5. **Step 4**: $0.012 > 0.05/5 = 0.01$: stop. Genes 4 to 8 are not confirmed, gene 6 among them although $0.046 < 0.05$.
> 6. **Adjusted p-values** agree: $0.008, 0.028, 0.048$ are at most 0.05; the fourth is $\max(0.048, 5 \times 0.012) = 0.06$.

## Common misconceptions

> [!warning] "Bonferroni assumes independent tests"
> The union bound holds under any dependence. Independence is needed only for the exact Šidák level; under positive dependence Bonferroni is valid but conservative.

> [!warning] "Each gene that passes has a 5 % chance of being false"
> FWER control bounds the probability that the **list** contains any false positive. It says nothing direct about one gene, and a gene just below its threshold can be much weaker evidence than one far below it.

> [!warning] "Not significant after Bonferroni means no effect"
> Gene 6 ($p = 0.046$) is not confirmed, but FWER control makes misses frequent: 883 of 1,000 real effects in the screen of [[Multiple Testing Correction]]. Absence of a call is not evidence of absence.

## Exercises

> [!question] Exercise 1 (L2)
> Apply Bonferroni and Holm at $\alpha = 0.05$ to the five p-values $0.004, 0.009, 0.011, 0.020, 0.300$.

> [!success]- Solution
> Bonferroni: threshold $0.01$, rejects $0.004$ and $0.009$. Holm: $0.004 \le 0.01$; $0.009 \le 0.0125$; $0.011 \le 0.0167$; $0.020 \le 0.025$; $0.300 > 0.05$: rejects four. Holm adjusted: $0.02, 0.036, 0.036$ (running maximum of $0.033$ and $0.036$), $0.04, 0.30$.

> [!question] Exercise 2 (L2)
> With $m_0 = 900$ true nulls among $m = 1{,}000$ tests and Bonferroni at $\alpha = 0.05$, give an upper bound on the FWER and the exact value if the null p-values are independent.

> [!success]- Solution
> Union bound: $900 \times 0.05/1{,}000 = 0.045$. Exact: $1 - (1 - 0.00005)^{900} = 0.0440$. The procedure spends only $m_0/m$ of the error budget, one reason adaptive methods estimate $m_0$.

> [!question] Exercise 3 (L3)
> Show that Holm never rejects fewer hypotheses than Bonferroni, and give p-values where it rejects strictly more.

> [!success]- Solution
> Bonferroni rejects the $r$ smallest p-values with $p_{(k)} \le \alpha/m$. For $k \le r$, $p_{(k)} \le \alpha/m \le \alpha/(m - k + 1)$, so Holm does not stop before step $r + 1$ and rejects at least the same $r$. Strictly more: $m = 2$, $p = (0.02, 0.04)$ at $\alpha = 0.05$: Bonferroni (0.025) rejects one, Holm rejects both ($0.04 \le 0.05$).

> [!question] Exercise 4 (L3)
> Explain why the FDR equals the FWER when every null hypothesis is true, and why FDR $\le$ FWER otherwise.

> [!success]- Solution
> The false discovery proportion is $Q = V/\max(R, 1)$, with $0 \le Q \le 1$ and $Q = 0$ when $V = 0$, so $Q \le \mathbf 1\{V \ge 1\}$ and $E[Q] \le P(V \ge 1)$. If all nulls are true, every rejection is false, so $Q = 1$ whenever $V \ge 1$, and the two are equal.[^bh]

> [!question] Exercise 5 (L3, Python)
> Simulate 20,000 experiments of 20 two-sided z tests: first all null, then 15 null and 5 with mean $z = 3$. Estimate the FWER and the mean number of true rejections without correction, with Bonferroni and with Holm.

> [!success]- Solution
> ```python
> import numpy as np
> from scipy.stats import norm
>
> rng = np.random.default_rng(1979)
> reps, alpha = 20_000, 0.05
>
>
> def holm_reject(p, alpha):
>     """Boolean matrix of Holm rejections, one row per simulated experiment."""
>     m = p.shape[1]
>     order = np.argsort(p, axis=1)
>     ps = np.take_along_axis(p, order, axis=1)
>     passes = ps <= alpha / (m - np.arange(m))
>     k = np.where(passes.all(axis=1), m, np.argmin(passes, axis=1))   # first failure stops
>     rej_sorted = np.arange(m) < k[:, None]
>     rej = np.zeros_like(rej_sorted)
>     np.put_along_axis(rej, order, rej_sorted, axis=1)
>     return rej
>
>
> for m0, m1 in ((20, 0), (15, 5)):
>     z = rng.normal(size=(reps, m0 + m1))
>     z[:, m0:] += 3.0                                  # the last m1 hypotheses are false
>     p = 2 * norm.sf(np.abs(z))
>     for name, rej in (("unadjusted", p <= alpha), ("Bonferroni", p <= alpha / (m0 + m1)),
>                       ("Holm", holm_reject(p, alpha))):
>         fwer = rej[:, :m0].any(axis=1).mean()
>         true_rej = rej[:, m0:].sum(axis=1).mean()
>         print(f"m0 = {m0:2d}, m1 = {m1}: {name:10s} FWER {fwer:.3f}, mean true rejections {true_rej:.2f}")
> ```
> Output: all null, FWER 0.643 unadjusted, 0.049 for Bonferroni and Holm. With 5 real effects: unadjusted FWER 0.538 and 4.26 true rejections; Bonferroni 0.038 and 2.45; Holm 0.044 and 2.52. Both corrections hold the FWER below 0.05, Holm spends a little more of it and gains a little power.

## Mastery checklist

- [ ] 1 Recognized: I can define the FWER as the probability of at least one false positive.
- [ ] 2 Understood: I can prove Bonferroni's guarantee with the union bound and explain strong versus weak control.
- [ ] 3 Practiced: I can run Bonferroni and Holm by hand and in code, including adjusted p-values.
- [ ] 4 Applied: I used a family-wise threshold where it was the right guarantee (a validation panel, a genome-wide association threshold) and justified it.
- [ ] 5 Explained: I can explain Holm's proof, why dependence makes these methods conservative, and when the FDR is the better criterion.

## References

[^isl13]: [[An Introduction to Statistical Learning (James)]], Python edition, ch. 13 "Multiple Testing" (family-wise error rate, Bonferroni and Holm).
[^holm]: [[Holm 1979 - A Simple Sequentially Rejective Multiple Test Procedure]], *Scandinavian Journal of Statistics* 6(2):65-70.
[^bh]: [[Benjamini 1995 - Controlling the False Discovery Rate]], *J R Stat Soc B* 57(1):289-300 (FDR equals the FWER when all nulls are true, smaller otherwise).
[^risch]: [[Risch 1996 - The Future of Genetic Studies of Complex Human Diseases]], *Science* 273:1516-1517.
