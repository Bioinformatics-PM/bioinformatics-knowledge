---
aliases:
  - Sensitivity
  - Specificity
  - True Positive Rate
  - True Negative Rate
  - Positive Predictive Value
  - Negative Predictive Value
  - PPV
  - NPV
  - Diagnostic Accuracy
  - Sensibilité et spécificité
tags:
  - type/concept
  - domain/statistics
  - domain/bioinformatics
  - domain/industry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Conditional Probability]]"
  - "[[Bayes' Theorem]]"
  - "[[Contingency Table]]"
  - "[[Hypothesis Testing]]"
  - "[[Confidence Interval]]"
  - "[[Binomial Distribution]]"
related:
  - "[[Confusion Matrix]]"
  - "[[Precision and Recall]]"
  - "[[Receiver Operating Characteristic Curve]]"
  - "[[Statistical Power]]"
  - "[[False Discovery Rate]]"
  - "[[Genetic Testing]]"
  - "[[Newborn Screening]]"
  - "[[Clinical Pipeline Validation]]"
  - "[[Clinical Validity]]"
  - "[[Variant Calling]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Introduction to Probability (Blitzstein)]]"
  - "[[MIT 18.05 - Introduction to Probability and Statistics]]"
  - "[[An Introduction to Statistical Learning (James)]]"
  - "[[Jennings 2017 - Guidelines for Validation of Next-Generation Sequencing-Based Oncology Panels]]"
  - "[[Roy 2018 - Standards and Guidelines for Validating Next-Generation Sequencing Bioinformatics Pipelines]]"
---

# Sensitivity and Specificity

> [!abstract]
> Sensitivity is how often a test detects what is there; specificity is how often it stays silent when nothing is there. Whether a positive result can be trusted (the predictive value) also depends on how common the condition is, which is why screening for a rare disease produces mostly false alarms.

## Definition

For a binary test compared with a reference standard (the true status $D$ or $D^c$):[^blitz][^isl]

- **sensitivity** $= P(+ \mid D)$, the fraction of affected individuals (or true variants) that test positive, also called the true positive rate or recall;
- **specificity** $= P(- \mid D^c)$, the fraction of unaffected individuals that test negative; $1 -$ specificity is the false positive rate;
- **positive predictive value** $\mathrm{PPV} = P(D \mid +)$ and **negative predictive value** $\mathrm{NPV} = P(D^c \mid -)$, the probabilities that a result is right, read in the other direction.

Sensitivity and specificity condition on the truth and describe the test; predictive values condition on the result and depend on the **prevalence** $P(D)$ of the tested population ([[Bayes' Theorem]]).[^blitz][^1805]

## Why it matters

- **Validating a clinical test.** A laboratory that offers NGS testing validates its own pipeline before use;[^roy] for oncology panels, the AMP/CAP recommendations ask laboratories to establish the positive percentage agreement and the positive predictive value for each variant type, using reference materials and a minimum number of samples.[^jennings] These are the quantities of this note, estimated on samples of known status ([[Clinical Pipeline Validation]]).
- **Screening a rare disease.** A test that is excellent in a clinic can return mostly false positives in a population screen, because the unaffected majority is enormous ([[Newborn Screening]], [[Genetic Testing]]). This is the base rate fallacy.[^1805]
- **Benchmarking variant callers.** Sensitivity is recall and PPV is precision ([[Precision and Recall]]); specificity is almost never reported, because a genome has billions of true negatives (Core).
- **The same algebra as hypothesis testing.** Sensitivity is the power of a test, $1 -$ specificity its type I error rate, and $1 - \mathrm{PPV}$ the false discovery proportion among its positives ([[Statistical Power]], [[False Discovery Rate]]).[^isl]

## Core (L2)

### The 2×2 table of a test

|  | Truly affected ($D$) | Truly unaffected ($D^c$) | Row reading |
|---|---|---|---|
| Test positive | TP | FP | PPV $= \frac{TP}{TP + FP}$ |
| Test negative | FN | TN | NPV $= \frac{TN}{TN + FN}$ |
| Column reading | sensitivity $= \frac{TP}{TP + FN}$ | specificity $= \frac{TN}{TN + FP}$ | |

Columns describe the test, rows describe the results ([[Contingency Table]], [[Confusion Matrix]]). With 100 affected and 900 unaffected invented people, TP = 95, FN = 5, FP = 10, TN = 890 give sensitivity 0.95, specificity 0.989, PPV 0.905 and NPV 0.994 (code below). The PPV here is only valid for a population where 10 % are affected, like this sample.

### Prevalence moves the predictive values, not the test

Take a test with sensitivity 0.99 and specificity 0.995 (invented values) and use it in four populations (code below; the formula is derived in [[Bayes' Theorem#Bio: positive predictive value of a screening test]]):

| Prevalence | PPV | NPV |
|---|---|---|
| 1 in 5 (referred patients) | 0.980 | 0.9975 |
| 1 in 100 | 0.667 | 0.99990 |
| 1 in 1,000 | 0.165 | 0.99999 |
| 1 in 10,000 (population screen) | 0.019 | 0.999999 |

At 1 in 10,000, 98 % of positives are false. Out of a million people, 99 of the 100 affected test positive, but so do 0.5 % of the 999,900 unaffected: about 5,000 false positives. The cure is not a better sensitivity but a higher specificity, or a second, independent confirmatory test on the positives ([[Bayes' Theorem#Updating in steps]]).

![[ppv-versus-prevalence.svg]]

### A cutoff trades one for the other

Many tests threshold a continuous score: an analyte concentration, a variant quality, a classifier probability. Moving the cutoff exchanges sensitivity for specificity. If unaffected scores follow $\mathcal N(0, 1)$ and affected scores $\mathcal N(2, 1)$ (code below):

| Cutoff | Sensitivity | Specificity | PPV at 1 % prevalence |
|---|---|---|---|
| 1.0 | 0.841 | 0.8413 | 0.051 |
| 2.0 | 0.500 | 0.9772 | 0.182 |
| 3.0 | 0.159 | 0.9987 | 0.543 |

The curve of all (1 − specificity, sensitivity) pairs is the ROC curve ([[Receiver Operating Characteristic Curve]]).[^isl] Choosing the cutoff is a decision about costs: a first-line screen can favour sensitivity and leave the false positives to a confirmatory test, which in turn must favour specificity.

### Bio: analytical validation of a genetic test

A validation study runs the test on samples of known status (reference materials, or samples characterized by an orthogonal method) and estimates the rates as binomial proportions, **with confidence intervals**.[^jennings] Two lessons follow from the arithmetic (code below):

1. **Perfect results are not perfect evidence.** If all 60 known variants are detected, the estimate is 1.000 but the exact 95 % interval is [0.940, 1.000]; the one-sided 95 % lower bound is $0.05^{1/60} = 0.951$. With zero failures in $n$ trials, the error rate is below about $3/n$ with 95 % confidence (the "rule of three", Mathematical representation).
2. **Precision costs samples.** 588 detected out of 600 gives 0.980, 95 % CI [0.965, 0.990]. Each variant type (SNVs, small indels, copy-number changes) needs its own count, since a pipeline can be excellent on one and poor on another.[^jennings]

The guidelines speak of **positive percentage agreement**.[^jennings] When the reference is another method rather than the unknowable truth, "agreement" is the honest word: a disagreement can be an error of either method.

### Bio: why variant callers report PPV, not specificity

Suppose a 30 Mb target contains 25,000 true variants (invented numbers). Caller A finds 24,500 and makes 500 false calls; caller B finds the same 24,500 but makes 5,000 false calls (code below):

| | Sensitivity | Specificity | PPV |
|---|---|---|---|
| Caller A | 0.980 | 0.999983 | 0.980 |
| Caller B | 0.980 | 0.999833 | 0.831 |

With about 30 million true negative positions, specificity barely moves while one call in six from caller B is false. PPV (precision) shows the difference; specificity hides it. The same reasoning applies to any search through a large space: peaks, motifs, database hits ([[Precision and Recall]]).

## Advanced (L3)

### Sensitivity is not a constant of the test

Sensitivity is estimated on a particular set of affected people. If the validation used clinic patients with clear-cut disease, scores $\mathcal N(2, 1)$, but the screened population's cases are milder, $\mathcal N(1.2, 1)$, the same cutoff of 2.0 detects 50 % of the clinic cases and only 21 % of the screened ones (code below). Sensitivity and specificity therefore transfer only to populations with the same mix of cases (the **spectrum**) as the validation set; a validation must use samples that resemble the intended use, a requirement for [[Clinical Validity]].

### A good ROC curve can hide a useless positive

The binormal test above has an area under the ROC curve of $\Phi(2/\sqrt 2) = 0.921$, an excellent discrimination. At a prevalence of 1 %, its best PPV in the table is still 0.54, and at 1 in 1,000 it is far lower. ROC curves are blind to prevalence because both of their axes condition on the truth; when positives are rare, the precision-recall curve shows what users of the positives will experience ([[Precision and Recall]]).

### Likelihood ratios separate the test from the population

$\Lambda_+ = \text{sensitivity}/(1 - \text{specificity})$ and $\Lambda_- = (1 - \text{sensitivity})/\text{specificity}$ summarize the test alone; the population enters only through the prior odds, and the posterior odds are their product ([[Bayes' Theorem#Odds form: prior odds times likelihood ratio]]). For sensitivity 0.99 and specificity 0.995, $\Lambda_+ = 198$: a positive multiplies the odds of disease by 198, whatever the prevalence.

## Mathematical representation

With prevalence $\pi = P(D)$, sensitivity $s_e = P(+ \mid D)$ and specificity $s_p = P(- \mid D^c)$, Bayes' theorem gives

$$\mathrm{PPV} = \frac{s_e\,\pi}{s_e\,\pi + (1 - s_p)(1 - \pi)}, \qquad \mathrm{NPV} = \frac{s_p(1 - \pi)}{s_p(1 - \pi) + (1 - s_e)\,\pi}.$$

> [!tip] In plain words
> PPV: among positive results, the share that is right. NPV: among negative results, the share that is right. Both change with the prevalence $\pi$, even for the same test. With $s_e = s_p = 0.9$ and $\pi = 0.1$, PPV is only 0.5, but NPV is 0.99.

As $\pi \to 0$, $\mathrm{PPV} \approx s_e\,\pi/(1 - s_p)$: the PPV is proportional to the prevalence and inversely proportional to the false positive rate.

**Estimation.** In a validation with $n_1$ affected samples of which $x$ test positive, $X \sim \mathrm{Bin}(n_1, s_e)$ and $\hat s_e = x/n_1$ ([[Binomial Distribution]]). The exact (Clopper-Pearson) $1 - \alpha$ interval has bounds given by Beta quantiles: lower $= B^{-1}(\alpha/2;\ x,\ n_1 - x + 1)$, upper $= B^{-1}(1 - \alpha/2;\ x + 1,\ n_1 - x)$. When $x = n_1$, the one-sided lower bound solves $s^{n_1} = \alpha$, so $s = \alpha^{1/n_1}$, and since $\ln 0.05 \approx -3$, the error rate $1 - s \approx 3/n_1$ (the rule of three).

**Threshold model.** With scores $\mathcal N(0, 1)$ in unaffected and $\mathcal N(\mu, 1)$ in affected individuals and cutoff $c$: $s_p(c) = \Phi(c)$, $s_e(c) = 1 - \Phi(c - \mu)$, and the area under the ROC curve is $P(\text{affected score} > \text{unaffected score}) = \Phi(\mu/\sqrt 2)$.

## Computational representation

```python
from statistics import NormalDist

from scipy import stats

Z = NormalDist()


def diagnostic_rates(tp, fp, fn, tn):
    """Rates of a binary test against a reference standard (the truth or a reference method)."""
    return {"sensitivity": tp / (tp + fn), "specificity": tn / (tn + fp),
            "PPV": tp / (tp + fp), "NPV": tn / (tn + fn)}


def predictive_values(sens, spec, prev):
    """PPV and NPV of a test used in a population with the given prevalence (Bayes' theorem)."""
    ppv = sens * prev / (sens * prev + (1 - spec) * (1 - prev))
    npv = spec * (1 - prev) / (spec * (1 - prev) + (1 - sens) * prev)
    return ppv, npv


def clopper_pearson(x, n, level=0.95):
    """Exact (Clopper-Pearson) two-sided interval for a binomial proportion x / n."""
    alpha = 1 - level
    lo = stats.beta.ppf(alpha / 2, x, n - x + 1) if x > 0 else 0.0
    hi = stats.beta.ppf(1 - alpha / 2, x + 1, n - x) if x < n else 1.0
    return lo, hi


# 1. One test, four rates (invented counts from 100 affected and 900 unaffected people)
print({k: round(v, 3) for k, v in diagnostic_rates(tp=95, fp=10, fn=5, tn=890).items()})

# 2. The same test (sensitivity 0.99, specificity 0.995) in populations of different prevalence
for prev in (0.2, 0.01, 0.001, 0.0001):
    ppv, npv = predictive_values(0.99, 0.995, prev)
    print(f"prevalence {prev:<6}: PPV {ppv:.3f}, NPV {npv:.6f}")

# 3. Moving the cutoff of a continuous score: unaffected ~ N(0, 1), affected ~ N(2, 1)
for cut in (1.0, 2.0, 3.0):
    sens, spec = 1 - Z.cdf(cut - 2), Z.cdf(cut)
    print(f"cutoff {cut}: sensitivity {sens:.3f}, specificity {spec:.4f}, "
          f"PPV at prevalence 1 %: {predictive_values(sens, spec, 0.01)[0]:.3f}")

# 4. Analytical validation: 60 of 60 known variants detected
lo, hi = clopper_pearson(60, 60)
print(f"60/60 detected: sensitivity 1.000, 95 % CI [{lo:.3f}, {hi:.3f}]; one-sided 95 % lower bound {0.05 ** (1 / 60):.3f}")
lo, hi = clopper_pearson(588, 600)
print(f"588/600 detected: sensitivity {588 / 600:.3f}, 95 % CI [{lo:.3f}, {hi:.3f}]")

# 5. Variant calling on a 30 Mb target with 25,000 true variants (invented): two callers
for name, tp, fp in (("caller A", 24_500, 500), ("caller B", 24_500, 5_000)):
    fn = 25_000 - tp
    tn = 30_000_000 - 25_000 - fp
    r = diagnostic_rates(tp, fp, fn, tn)
    print(f"{name}: sensitivity {r['sensitivity']:.3f}, specificity {r['specificity']:.6f}, PPV {r['PPV']:.3f}")

# 6. Spectrum: the same cutoff (2.0) when affected people in a screened population are milder, N(1.2, 1)
print(f"sensitivity at cutoff 2.0: clinic cases {1 - Z.cdf(2.0 - 2.0):.3f}, screened cases {1 - Z.cdf(2.0 - 1.2):.3f}")
print(f"AUC of the binormal test: {Z.cdf(2 / 2 ** 0.5):.3f}")
```

```text
{'sensitivity': 0.95, 'specificity': 0.989, 'PPV': 0.905, 'NPV': 0.994}
prevalence 0.2   : PPV 0.980, NPV 0.997494
prevalence 0.01  : PPV 0.667, NPV 0.999898
prevalence 0.001 : PPV 0.165, NPV 0.999990
prevalence 0.0001: PPV 0.019, NPV 0.999999
cutoff 1.0: sensitivity 0.841, specificity 0.8413, PPV at prevalence 1 %: 0.051
cutoff 2.0: sensitivity 0.500, specificity 0.9772, PPV at prevalence 1 %: 0.182
cutoff 3.0: sensitivity 0.159, specificity 0.9987, PPV at prevalence 1 %: 0.543
60/60 detected: sensitivity 1.000, 95 % CI [0.940, 1.000]; one-sided 95 % lower bound 0.951
588/600 detected: sensitivity 0.980, 95 % CI [0.965, 0.990]
caller A: sensitivity 0.980, specificity 0.999983, PPV 0.980
caller B: sensitivity 0.980, specificity 0.999833, PPV 0.831
sensitivity at cutoff 2.0: clinic cases 0.500, screened cases 0.212
AUC of the binormal test: 0.921
```

## Worked example

> [!example] From a validation report to a screening program (invented figures)
> A laboratory validates a targeted assay for a recessive disease variant. On 300 samples with the variant confirmed by an orthogonal method, the assay is positive 297 times; on 2,000 samples without it, it is positive 4 times.
> 1. **Sensitivity** $297/300 = 0.990$, exact 95 % CI about [0.971, 0.998]. **Specificity** $1{,}996/2{,}000 = 0.998$, CI about [0.9949, 0.9995] (`clopper_pearson(297, 300)` and `clopper_pearson(1996, 2000)`).
> 2. **Referral setting**, half of the tested patients carry the variant: $\mathrm{PPV} = \frac{0.99 \times 0.5}{0.99 \times 0.5 + 0.002 \times 0.5} = 0.998$.
> 3. **Population screen**, carrier frequency 1 in 2,000: $\mathrm{PPV} = \frac{0.99/2000}{0.99/2000 + 0.002 \times 1999/2000} = \frac{0.000495}{0.000495 + 0.001999} = 0.198$. Four positives in five are false, from the same assay.
> 4. **Uncertainty matters.** The upper end of the specificity interval (0.9995) gives a PPV of about 0.50; the lower end (0.9949) about 0.09. The validation size, not only the point estimate, decides whether the assay can screen without a confirmatory test.

## Common misconceptions

> [!warning] "A 99.5 % specific test is right 99.5 % of the time when it is positive"
> Specificity is $P(- \mid D^c)$; the question is $P(D \mid +)$, the PPV, which at a prevalence of 1 in 10,000 is 0.019 for this test.[^1805]

> [!warning] "Sensitivity and specificity are fixed properties of the test"
> They depend on the cutoff and on the case mix of the population: a test validated on severe cases loses sensitivity on mild ones (Advanced).

> [!warning] "100 % sensitivity in the validation means the test never misses"
> With 60 of 60 detected, the data are compatible with a sensitivity of 0.95. Report the interval and the number of samples per variant type.[^jennings]

> [!warning] "Specificity is a good summary for a variant caller"
> With tens of millions of true negative positions, a caller can make thousands of false calls with a specificity above 0.9998. Report PPV (precision) and sensitivity (recall).

## Exercises

> [!question] Exercise 1 (L2)
> A test is run on 50 affected and 450 unaffected people: 45 and 18 are positive. Compute the four rates. Which of them would change if the test were used where 1 % are affected?

> [!success]- Solution
> TP = 45, FN = 5, FP = 18, TN = 432. Sensitivity 0.90, specificity $432/450 = 0.96$, PPV $45/63 = 0.714$, NPV $432/437 = 0.989$. Sensitivity and specificity condition on the truth and do not depend on the prevalence (as long as the case mix is the same); PPV and NPV do. At 1 %: PPV $= 0.009/(0.009 + 0.04 \times 0.99) = 0.185$.

> [!question] Exercise 2 (L2)
> Show that when the prevalence is small, $\mathrm{PPV} \approx s_e\,\pi/(1 - s_p)$. By what factor does the PPV of a rare-disease screen improve if the false positive rate is divided by 10? If the sensitivity rises from 0.90 to 0.99?

> [!success]- Solution
> When $\pi \ll 1$ and the PPV is small, the denominator $s_e\pi + (1 - s_p)(1 - \pi) \approx (1 - s_p)$ dominates, giving the approximation. Dividing the false positive rate by 10 multiplies the PPV by about 10; raising sensitivity from 0.90 to 0.99 multiplies it by only 1.1. For screening, specificity is the lever.

> [!question] Exercise 3 (L3, Python)
> How many known positive samples must a validation include so that, if all are detected, the one-sided 95 % lower bound on sensitivity reaches 0.95? And if one is missed (use the Beta quantile `stats.beta.ppf(0.05, n - 1, 2)`)?

> [!success]- Solution
> ```python
> n = 1
> while 0.05 ** (1 / n) < 0.95:
>     n += 1
> print("all detected, n needed:", n)              # all detected, n needed: 59
> n = 2
> while stats.beta.ppf(0.05, n - 1, 2) < 0.95:
>     n += 1
> print("one miss allowed, n needed:", n)          # one miss allowed, n needed: 93
> ```
> With 59 samples and no miss, the lower bound reaches 0.95 ($0.95^{59} = 0.049$). Allowing for one miss raises the requirement to 93: claims of 95 % sensitivity need roughly a hundred positives per variant type.

> [!question] Exercise 4 (L3, Python)
> In the binormal model (unaffected $\mathcal N(0, 1)$, affected $\mathcal N(2, 1)$), choose the cutoff that gives specificity 0.999, then 0.99. Compute the sensitivity and the PPV at a prevalence of 1 in 2,000 for each. Which cutoff would you choose for a first-line screen followed by a confirmatory test, and why?

> [!success]- Solution
> ```python
> for spec in (0.999, 0.99):
>     cut = Z.inv_cdf(spec)
>     sens = 1 - Z.cdf(cut - 2)
>     print(round(cut, 3), round(sens, 3), round(predictive_values(sens, spec, 1 / 2000)[0], 3))
> # 3.09 0.138 0.064
> # 2.326 0.372 0.018
> ```
> Even the strict cutoff gives a PPV of 6 % and misses 86 % of cases: this score separates the groups too poorly for screening a 1 in 2,000 condition. A first-line screen must not miss cases, so it would use a lower cutoff (higher sensitivity) and rely on the confirmatory test to remove the many false positives; the numbers show that here even that strategy sends most of the population to confirmation, and a better marker is needed.

## Mastery checklist

- [ ] 1 Recognized: I can define sensitivity, specificity, PPV and NPV and place them in the 2×2 table.
- [ ] 2 Understood: I can explain why predictive values depend on prevalence and why screening a rare disease gives many false positives.
- [ ] 3 Practiced: I can compute the four rates, their exact confidence intervals and the predictive values at any prevalence in Python.
- [ ] 4 Applied: I benchmarked a variant caller or a pipeline in [[10-genomic-pipeline]] against known variants and reported sensitivity and PPV with intervals per variant type.
- [ ] 5 Explained: I can teach the spectrum effect, the cutoff trade-off, the blindness of ROC curves to prevalence and why specificity is uninformative for variant calling.

## References

[^blitz]: [[Introduction to Probability (Blitzstein)]], 2nd ed., ch. 2 "Conditional Probability" (diagnostic testing: sensitivity, specificity and the posterior probability of disease).
[^1805]: [[MIT 18.05 - Introduction to Probability and Statistics]], Reading 3 "Conditional Probability, Independence and Bayes' Theorem" (the base rate fallacy).
[^isl]: [[An Introduction to Statistical Learning (James)]], treatment of classification (sensitivity, specificity, false positive rate, positive predictive value and their synonyms; the ROC curve).
[^jennings]: [[Jennings 2017 - Guidelines for Validation of Next-Generation Sequencing-Based Oncology Panels]], *The Journal of Molecular Diagnostics* 19(3):341-365: positive percentage agreement and positive predictive value for each variant type; reference materials and minimum sample numbers.
[^roy]: [[Roy 2018 - Standards and Guidelines for Validating Next-Generation Sequencing Bioinformatics Pipelines]], *The Journal of Molecular Diagnostics*: each laboratory offering NGS testing validates its own pipeline.
