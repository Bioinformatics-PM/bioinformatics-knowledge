---
aliases:
  - H-D Method
  - Hypothetico-Deductive Model
  - Hypothetico-Deductivism
  - Méthode hypothético-déductive
tags:
  - type/concept
  - domain/scientific-practice
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hypothesis]]"
  - "[[Deductive Reasoning]]"
  - "[[Inductive Reasoning]]"
  - "[[Falsifiability]]"
  - "[[Controlled Experiment]]"
related:
  - "[[Abductive Reasoning]]"
  - "[[Strong Inference]]"
  - "[[Causality]]"
  - "[[Hypothesis Testing]]"
  - "[[Bayes' Theorem]]"
  - "[[Data-Driven Research]]"
  - "[[In Silico Experiment]]"
projects:
  - "[[05-sequence-search]]"
  - "[[07-evolution-simulator]]"
sources:
  - "[[The Logic of Scientific Discovery (Popper)]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Barrangou 2007 - CRISPR Provides Acquired Resistance Against Viruses in Prokaryotes]]"
  - "[[Platt 1964 - Strong Inference]]"
  - "[[Gelman 2014 - The Statistical Crisis in Science]]"
---

# Hypothetico-Deductive Method

> [!abstract]
> Propose a hypothesis, deduce what you should observe if it is true, run the test that could show it false, and revise: a failed prediction counts against the hypothesis and its assumptions, a successful one supports it without proving it.

## Definition

The **hypothetico-deductive (H-D) method** tests a hypothesis by deducing observable consequences from it, together with auxiliary assumptions and initial conditions, and confronting them with new observations. A failed prediction refutes the premises taken together; a successful one only **corroborates** the hypothesis, which remains open to later tests.[^popper] Biology courses present it as the scientific method: observation, question, hypothesis, prediction, experiment and analysis, followed flexibly rather than as a rigid sequence.[^os1]

## Why it matters

- **Computational results are hypotheses.** A predicted gene function, a candidate regulator from co-expression or a CRISPR spacer matching a viral contig each implies a prediction that a wet-lab or independent-data test can contradict ([[Abductive Reasoning]], [[Data-Driven Research]]).
- **Benchmarks and simulations are tests.** In [[05-sequence-search]] and [[07-evolution-simulator]], the prediction (speed-up, allele trajectory) is written before the run, and the run is designed so that it could fail ([[In Silico Experiment]]).

## Core (L2)

### The cycle

```mermaid
flowchart TD
    O["Observation or pattern<br/>(data, anomaly)"] --> H["Hypothesis H<br/>and its rivals"]
    H --> D["Deduce prediction P<br/>from H + auxiliaries A + conditions C"]
    D --> T["Test designed so that P can fail<br/>(controlled experiment, new data)"]
    T --> Q{"P observed?"}
    Q -->|"no"| F["H and A cannot both hold:<br/>revise H, or test A on its own"]
    Q -->|"yes"| S["H corroborated, not proved:<br/>deduce a riskier prediction"]
    F --> H
    S --> D
```

Four working rules make the cycle informative: write the prediction **before** the data exist; derive predictions on which the rivals **disagree**, so that one outcome excludes some of them;[^platt] list the **auxiliary assumptions** the deduction needs ([[Deductive Reasoning#Auxiliary assumptions]]); and design the test as a [[Controlled Experiment]] whenever possible, so that a passed test is not explained by a confounder.

### A full cycle: does CRISPR give bacteria immunity?

| Step | Barrangou et al. (2007), *Streptococcus thermophilus* |
|---|---|
| Observation | CRISPR loci were thought to be involved in resistance against bacteriophages[^barrangou] |
| Hypothesis H | Spacers in the CRISPR array give acquired, sequence-specific resistance |
| Rivals | R1: resistance arises from other mutations only. R2: new spacers accompany resistance but do not cause it (a marker) |
| Auxiliaries | Arrays are sequenced reliably before and after challenge; engineered strains differ only in their spacers |
| P1 | Resistant survivors of a phage challenge carry **new spacers matching that phage** (R1 predicts no systematic change) |
| P2, P3 | **Removing** those spacers restores sensitivity; **adding** a matching spacer confers resistance (R2 predicts no change) |
| P4 | Resistance specificity follows **spacer-phage sequence similarity** |
| Outcome | All four observed: new phage-derived spacers, phenotype changed by removing or adding spacers, specificity by similarity[^barrangou] |
| Revision | Conclusion stated for CRISPR **together with the *cas* genes**; how the resistance works was left open and worked out in later papers[^barrangou] |

P1 alone is a correlation: R2 survives it. Only the interventions P2 and P3 separate cause from marker ([[Causality]]). P4 is the riskiest prediction, because it is specific: an arbitrary resistance mechanism would not track the sequence of one spacer. The revision closes one cycle and opens the next: "how do Cas proteins use spacers?" is a new hypothesis to test ([[CRISPR-Cas System]]).

## Advanced (L3)

**Confirmation is graded.** Popper wanted theories exposed to the severest tests and judged by their degree of corroboration, never by accumulated agreements.[^popper] A Bayesian reading gives the same ranking: a passed test supports H by the likelihood ratio $\Lambda$ below, which is large only when the predicted outcome would be unlikely without H ([[Bayes' Theorem]]).

**Revising after a failure.** Logic alone does not say whether H or an auxiliary failed. Blaming an auxiliary is legitimate only when that auxiliary is then tested on its own; otherwise it is an ad hoc rescue ([[Falsifiability#Deeper (L2)]]).

**H-D with big data.** A hypothesis found in a data set has not been tested by it. When analysis choices depend on the data, a "significant" pattern can arise without deliberate fishing, through the garden of forking paths; the remedy is a test on data the hypothesis did not see, such as a preregistered replication.[^gelman] Held-out samples and replication cohorts play the role of the new observation ([[Cross-Validation]], [[Preregistration]]).

**Limits.** The method says nothing about where hypotheses come from ([[Abductive Reasoning]], [[Inductive Reasoning]]). And no single observation contradicts a probabilistic hypothesis: a statistical test replaces the strict modus tollens ([[Hypothesis Testing]]).

## Mathematical representation

With hypothesis $H$, auxiliary assumptions $A$, initial conditions $C$ and prediction $P$:

$$H \land A \land C \vDash P, \qquad \neg P \vDash \neg H \lor \neg A \lor \neg C, \qquad P \nvDash H.$$

> [!tip] In plain words
> Hypothesis, assumptions and starting conditions together force the prediction. If the prediction fails, at least one of the three is false. If it comes true, the hypothesis is still not proven, because something else could have produced the same result.

The second form is modus tollens on the conjunction; the third says that a successful prediction is not a proof (affirming the consequent). For evidence $E$ (the prediction came true), the odds form of Bayes' theorem quantifies the support:

$$\frac{P(H \mid E)}{P(\neg H \mid E)} = \frac{P(H)}{P(\neg H)} \cdot \Lambda, \qquad \Lambda = \frac{P(E \mid H)}{P(E \mid \neg H)}.$$

> [!tip] In plain words
> Odds tell how many times more probable it is that $H$ is true than false, and the evidence multiplies them by $\Lambda$. Odds of 1 to 4 and a $\Lambda$ of 20 give odds of 5 to 1, a probability of 83 %.

When the deduction is sound and the auxiliaries are trusted, $P(E \mid H) \approx 1$, so the value of the test is set by $P(E \mid \neg H)$: a **risky** prediction has small $P(E \mid \neg H)$ and large $\Lambda$. For conditionally independent tests, the ratios multiply: $\Lambda_{\text{total}} = \prod_i \Lambda_i$.

## Computational representation

Hypotheses as recorded predictions, eliminated by modus tollens, then the graded support of one risky versus one safe passed test (prior and probabilities invented):

```python
EXPERIMENTS = [
    "resistant mutants carry new spacers matching the phage",
    "removing those spacers restores sensitivity",
    "adding a phage-matching spacer confers resistance",
]
PREDICTIONS = {   # written before the tests; True = outcome predicted
    "H  CRISPR spacers cause resistance":      [True, True, True],
    "R1 resistance from other mutations only": [False, False, False],
    "R2 new spacers are a by-product (marker)": [True, False, False],
}
OBSERVED = [True, True, True]   # outcomes reported by Barrangou et al. (2007)

alive = dict(PREDICTIONS)
for i, (name, outcome) in enumerate(zip(EXPERIMENTS, OBSERVED)):
    refuted = [h for h, p in alive.items() if p[i] != outcome]   # modus tollens
    alive = {h: p for h, p in alive.items() if p[i] == outcome}
    print(f"test {i + 1}: {name}")
    print(f"   refuted: {refuted or 'none'}; surviving: {list(alive)}")


def posterior(prior: float, p_e_h: float, p_e_not_h: float) -> float:
    """P(H | E) after a prediction E of H came true."""
    return p_e_h * prior / (p_e_h * prior + p_e_not_h * (1 - prior))


for label, p_e_not_h in (("risky prediction", 0.05), ("safe prediction ", 0.80)):
    lr = 0.95 / p_e_not_h
    print(f"{label}: likelihood ratio {lr:5.2f}, P(H) 0.20 -> {posterior(0.20, 0.95, p_e_not_h):.3f}")
```

```text
test 1: resistant mutants carry new spacers matching the phage
   refuted: ['R1 resistance from other mutations only']; surviving: ['H  CRISPR spacers cause resistance', 'R2 new spacers are a by-product (marker)']
test 2: removing those spacers restores sensitivity
   refuted: ['R2 new spacers are a by-product (marker)']; surviving: ['H  CRISPR spacers cause resistance']
test 3: adding a phage-matching spacer confers resistance
   refuted: none; surviving: ['H  CRISPR spacers cause resistance']
risky prediction: likelihood ratio 19.00, P(H) 0.20 -> 0.826
safe prediction : likelihood ratio  1.19, P(H) 0.20 -> 0.229
```

Test 3 refutes nothing, yet it is not wasted: it could have failed. A passed safe test barely moves belief.

## Worked example

> [!example] One cycle with a failed prediction (invented scenario)
> 1. **Observation.** A genome-wide mutant screen recovers no viable mutant of gene *g*.
> 2. **Hypothesis.** *g* is essential in rich medium. **Rival**: *g* is dispensable, and the screen simply missed it.
> 3. **Deduction.** With auxiliaries A1 (the construct deletes *g* cleanly) and A2 (same medium as the screen): a targeted deletion gives no colonies, while a control deletion of a neutral gene gives many.
> 4. **Test.** Deletion of *g*: 5 colonies. Control: about 300.
> 5. **Do not conclude yet.** $\neg P$ only gives $\neg H \lor \neg A_1 \lor \neg A_2$. Test A1 on its own: PCR shows that all 5 colonies still carry a copy of *g* (a duplication). A1 failed in these colonies; H is untouched. Because A1 was checked independently, this is not an ad hoc rescue.
> 6. **Riskier predictions.** Switching off an inducible copy of *g* stops growth within a few generations, and a plasmid copy of *g* restores the deletion's viability. Both are interventions, and both could fail.
> 7. **Revision.** If both pass, H is corroborated by two independent tests; the next cycle asks *why* *g* is essential.

## Common misconceptions

> [!warning] "The scientific method is a fixed list of five steps"
> It is a loop entered from anywhere: a pattern in data, an anomaly, a failed prediction. Courses present the steps as flexible.[^os1] What matters is that each hypothesis meets a test that could refute it.

> [!warning] "The prediction came true, so the hypothesis is right"
> That is affirming the consequent ([[Deductive Reasoning]]). The support is only as large as $\Lambda$: a prediction that rivals share confirms nothing, as R2 shows after test 1.

> [!warning] "One failed prediction kills the hypothesis"
> It refutes the conjunction of hypothesis, auxiliaries and conditions. The worked example shows a failure traced, by an independent test, to an auxiliary.

## Exercises

> [!question] Exercise 1 (L2)
> RNA-seq shows gene *G* more expressed in drug-resistant than in sensitive tumour cell lines. Write a hypothesis, one rival, two auxiliaries, a deduced prediction for a knockdown experiment, and the result that would refute the hypothesis.

> [!success]- Solution
> H: high *G* expression causes resistance. Rival: *G* is co-regulated with the real cause (a marker). Auxiliaries: the knockdown lowers *G* protein (checked by blot); it has no off-target effect on known resistance genes (second, independent guide). Prediction: knocking down *G* in resistant lines increases drug sensitivity relative to a non-targeting control, and overexpressing *G* in sensitive lines decreases it. Refutation: no change in sensitivity although *G* protein is verifiably reduced.

> [!question] Exercise 2 (L2)
> Suppose that in the CRISPR study, adding a phage-matching spacer had left the strain sensitive. What follows deductively, and what would you check before revising H?

> [!success]- Solution
> Only $\neg(H \land A)$. Auxiliaries to check one by one: the spacer was inserted correctly into the array; the array and the *cas* genes are intact in the engineered strain; the phage used really carries the matching sequence. If all pass independently, H (in its stated form) is refuted and must be revised.

> [!question] Exercise 3 (L3, Python)
> Prior $P(H) = 0.10$ and $P(E \mid H) = 0.9$. Compute $P(H \mid E)$ after one passed test with $P(E \mid \neg H) = 0.3$ (safe) and with $0.02$ (risky), then after three independent passed safe tests.

> [!success]- Solution
> With `posterior` from the Computational representation: `posterior(0.10, 0.90, 0.30)` gives `0.25`, `posterior(0.10, 0.90, 0.02)` gives `0.833`, and applying the safe update three times gives `0.75`. Three safe tests ($\Lambda = 3^3 = 27$) still do less than one risky test ($\Lambda = 45$).

> [!question] Exercise 4 (L3, Python)
> A team finds 20 candidate motifs in one ChIP-seq data set, then "tests" each on the same data at $\alpha = 0.05$. If no motif is real and the tests are independent, what is the probability of at least one significant result, and the expected number? Why is this not an H-D test, and how would you repair it?

> [!success]- Solution
> `1 - 0.95 ** 20` gives `0.642`; the expected number is $20 \times 0.05 = 1.0$. The hypotheses were built from the data that "test" them, so the fit was guaranteed and the prediction could not fail. Repair: fix the motifs and the analysis, then test them on an independent replicate or held-out data, correcting for 20 tests ([[Multiple Testing Correction]]).[^gelman]

## Mastery checklist

- [ ] 1 Recognized: I can name the steps of the H-D cycle and say what corroboration means.
- [ ] 2 Understood: I can explain why a failed prediction refutes a conjunction and a passed one proves nothing, using the CRISPR example.
- [ ] 3 Practiced: I can write rivals, auxiliaries and discriminating predictions for a biological question, and compute the support of risky and safe tests.
- [ ] 4 Applied: before a Lab benchmark or simulation, I record the prediction and its auxiliaries, and I validate data-derived hypotheses on held-out data.
- [ ] 5 Explained: I can teach why interventions, risky predictions and independent tests of auxiliaries make the cycle informative, and its limits for probabilistic hypotheses.

## References

[^popper]: [[The Logic of Scientific Discovery (Popper)]], parts on testing theories (deducing testable consequences and exposing them to refutation) and on corroboration.
[^os1]: [[Biology 2e (OpenStax)]], ch. 1 "The Study of Life", section 1.1 "The Science of Biology" (the scientific method and hypothesis testing).
[^barrangou]: [[Barrangou 2007 - CRISPR Provides Acquired Resistance Against Viruses in Prokaryotes]], Barrangou R et al., *Science* 315(5819):1709-1712.
[^platt]: [[Platt 1964 - Strong Inference]], Platt JR, *Science* 146(3642):347-353.
[^gelman]: [[Gelman 2014 - The Statistical Crisis in Science]], Gelman A, Loken E, *American Scientist* 102:460-465.
