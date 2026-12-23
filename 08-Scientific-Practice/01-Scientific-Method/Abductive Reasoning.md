---
aliases:
  - Abduction
  - Inference to the Best Explanation
  - IBE
  - Raisonnement abductif
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Deductive Reasoning]]"
  - "[[Inductive Reasoning]]"
  - "[[Hypothesis]]"
  - "[[Bayes' Theorem]]"
related:
  - "[[Hypothetico-Deductive Method]]"
  - "[[Occam's Razor]]"
  - "[[Strong Inference]]"
  - "[[Sequence Homology]]"
  - "[[Functional Annotation]]"
  - "[[Variant Prioritization]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[Stanford Encyclopedia of Philosophy]]"
  - "[[Pearson 2013 - An Introduction to Sequence Similarity Searching]]"
  - "[[Altenhoff 2012 - Resolving the Ortholog Conjecture]]"
  - "[[Platt 1964 - Strong Inference]]"
  - "[[Theobald 2010 - A Formal Test of the Theory of Universal Common Ancestry]]"
  - "[[Biology 2e (OpenStax)]]"
---

# Abductive Reasoning

> [!abstract]
> Abduction reasons from what is observed to the hypothesis that would best explain it: it is how a diagnosis or a predicted gene function is reached, and its conclusion is a well-chosen candidate to test, never a proof.

## Definition

**Abductive reasoning**, in its modern sense also called **inference to the best explanation** (IBE), infers from a body of evidence to the hypothesis that, among the competing hypotheses considered, would best explain it. The older sense of the term originates in the work of Charles S. Peirce. Abduction is widely used in everyday and scientific reasoning, while its exact form and normative status are still debated.[^sep]

## Why it matters

- **Annotation is abduction.** A gene in a new genome gets a function because homology to a characterized gene is the best explanation of a significant search hit, and shared function is a plausible consequence of homology ([[Functional Annotation]], [[05-sequence-search]]).[^pearson]
- **Quality control and diagnosis.** An outlier sample, a failed run or a patient's phenotype each has several candidate explanations to rank before acting ([[Variant Prioritization]]).
- **The source of hypotheses.** The [[Hypothetico-Deductive Method]] tests hypotheses but does not produce them; abduction does.

## Core (L2)

### Three forms of inference

| | From | To | Example | Guarantee |
|---|---|---|---|---|
| [[Deductive Reasoning\|Deduction]] | hypothesis + conditions | prediction | "if *g* is essential, its deletion does not grow" | certain, if the premises are true |
| [[Inductive Reasoning\|Induction]] | observed cases | generalization | "the 40 tested strains with spacer *s* resist phage φ, so strains with *s* resist φ" | probable, revisable |
| Abduction | surprising observation | explanatory hypothesis | "this strain resists φ and carries a spacer matching φ: the spacer explains its resistance" | plausible, to be tested |

Abduction is the only one of the three that introduces something not observed (a cause, a mechanism, an ancestry). Not every author separates it sharply from induction: Harman (1965), for one, treats induction as a special type of abduction.[^sep]

### The pattern

1. Evidence $E$ is observed, often a surprise.
2. Rival hypotheses $H_1, \dots, H_k$ would each make $E$ more or less expected.
3. $H^\ast$ explains $E$ best and remains plausible, so $H^\ast$ becomes the working hypothesis.

As a deduction, step 3 commits the fallacy of affirming the consequent ([[Deductive Reasoning]]): the conclusion is **defeasible** and new evidence can overturn it. What makes an explanation best: it accounts for **all** the evidence, not a convenient part; it makes the evidence expected where rivals make it surprising; it fits background knowledge; it does not add unneeded assumptions ([[Occam's Razor]]); and it yields new predictions that could fail.

```mermaid
flowchart LR
    E["Surprising observation"] --> A["Abduction:<br/>list rivals, pick the best"]
    A --> D["Deduction:<br/>what else must be true?"]
    D --> T["Test on new evidence"]
    T -->|"prediction fails"| A
    T -->|"prediction holds"| K["Provisionally accepted,<br/>next test"]
```

### Predicting a gene's function: two abductions in a row

**Why are two sequences so similar?** Candidate explanations: chance, common ancestry, convergence, an artifact such as a contaminated database entry. The [[E-Value]] measures chance directly, as the expected number of hits this good among unrelated sequences. Pearson's argument for homology is an inference to the best explanation: statistically significant, excess similarity reflects common ancestry, and protein:protein expectation values below 0.001 reliably indicate homology ([[Sequence Homology]]).[^pearson]

**Do homologs share a function?** This second step is weaker. Orthologs are only weakly, though significantly, more similar in function than paralogs ([[Ortholog]], [[Paralog]]).[^altenhoff] The transferred function is therefore a ranked hypothesis, which the annotation should label as predicted until a test supports it.

## Advanced (L3)

**A Bayesian reading.** "Makes the evidence expected" is the likelihood $P(E \mid H)$, "fits background knowledge" is the prior $P(H)$, and the best explanation is roughly the hypothesis of highest posterior. Whether IBE reduces to Bayesian updating, or adds something to it, is part of the open debate on its normative status.[^sep]

**The best of a bad lot.** IBE picks the best among the hypotheses **considered**. If the true explanation is missing from the list, the winner can be false however well it beats its rivals. Two safeguards: keep a catch-all hypothesis ("none of the above") with its own share of probability, and watch the marginal probability $P(E)$, which collapses when no listed hypothesis expected the evidence. Platt's advice to devise several alternative hypotheses before testing serves the same purpose.[^platt]

**Abduction made formal.** Theobald framed universal common ancestry and multiple independent ancestries as competing statistical models of conserved protein sequences, and found common ancestry favoured by a very large margin:[^theobald] an inference to the best explanation carried out as [[Model Selection]].

## Mathematical representation

Let $H_1, \dots, H_k$ be the named hypotheses and $H_0$ the catch-all, together exclusive and exhaustive. For evidence $E$:

$$P(H_i \mid E) = \frac{P(E \mid H_i)\,P(H_i)}{P(E)}, \qquad P(E) = \sum_{j=0}^{k} P(E \mid H_j)\,P(H_j).$$

> [!tip] In plain words
> For each explanation, multiply how plausible it was beforehand by how well it predicts the evidence. Then divide each product by the sum of all of them, so that the probabilities add up to 1.

- The best explanation is $H^\ast = \arg\max_i P(H_i \mid E)$; two rivals compare through their posterior odds, prior odds times the likelihood ratio $P(E \mid H_i) / P(E \mid H_j)$.
- Pieces of evidence $E_1, \dots, E_m$ that are conditionally independent given each hypothesis update in sequence: $P(H_i \mid E_1, \dots, E_m) \propto P(H_i) \prod_r P(E_r \mid H_i)$.
- **Chance as a rival.** If chance hits scoring at least $S$ occur as a Poisson count with mean $E_v$ (the E-value), then $P(\text{at least one chance hit}) = 1 - e^{-E_v} \approx E_v$ when $E_v$ is small.

## Computational representation

Competing functions for an uncharacterized protein, updated by three pieces of evidence; all probabilities are invented:

```python
import math

PRIOR = {"kinase": 0.05, "phosphatase": 0.03, "transporter": 0.10, "other": 0.82}
EVIDENCE = {   # P(evidence | hypothesis), invented
    "significant hit to a characterized kinase": {"kinase": 0.60, "phosphatase": 0.02, "transporter": 0.001, "other": 0.005},
    "kinase domain profile match":               {"kinase": 0.90, "phosphatase": 0.05, "transporter": 0.010, "other": 0.010},
    "no predicted transmembrane helix":          {"kinase": 0.95, "phosphatase": 0.90, "transporter": 0.050, "other": 0.700},
}


def update(belief: dict[str, float], likelihood: dict[str, float]) -> tuple[dict[str, float], float]:
    """Posterior over the listed hypotheses, and P(e) = how expected the evidence was."""
    joint = {h: belief[h] * likelihood[h] for h in belief}
    p_e = sum(joint.values())
    return {h: j / p_e for h, j in joint.items()}, p_e


belief = dict(PRIOR)
for name, lik in EVIDENCE.items():
    belief, p_e = update(belief, lik)
    ranked = ", ".join(f"{h} {p:.3f}" for h, p in sorted(belief.items(), key=lambda kv: -kv[1]))
    print(f"{name:42s} P(e)={p_e:.4f} | {ranked}")

# Chance as an explanation of a database hit: P(at least one chance hit) = 1 - exp(-E)
for e_value in (2.0, 1e-3, 1e-30):
    print(f"E = {e_value:g}: P(>= 1 chance hit) = {-math.expm1(-e_value):.3g}")
```

```text
significant hit to a characterized kinase  P(e)=0.0348 | kinase 0.862, other 0.118, phosphatase 0.017, transporter 0.003
kinase domain profile match                P(e)=0.7779 | kinase 0.997, other 0.002, phosphatase 0.001, transporter 0.000
no predicted transmembrane helix           P(e)=0.9495 | kinase 0.998, other 0.001, phosphatase 0.001, transporter 0.000
E = 2: P(>= 1 chance hit) = 0.865
E = 0.001: P(>= 1 chance hit) = 0.001
E = 1e-30: P(>= 1 chance hit) = 1e-30
```

The first, surprising piece of evidence ($P(e) = 0.035$) does most of the work; the third barely moves the ranking because every rival but "transporter" expected it. The output is a ranking under the stated model, not the protein's function.

## Worked example

> [!example] An outlier sample in an RNA-seq study (invented scenario)
> **Observation.** Sample S7, labelled as a male patient, sits far from its group on a PCA plot.
> 1. **Rivals.** A: S7 was mislabelled or swapped. B: a batch effect. C: a real biological subtype. D: degraded RNA.
> 2. **Evidence.** (i) S7 has almost no reads from Y-chromosome genes, which males carry and females lack.[^bio2e] (ii) The other samples of S7's batch cluster normally. (iii) S7's RNA quality metrics are normal.
> 3. **Score each rival.** A explains (i), (ii) and (iii). B predicts that the whole batch shifts, contradicted by (ii). D is contradicted by (iii). C explains the PCA position but not (i), unless the metadata are also wrong, an extra assumption.
> 4. **Best explanation:** A, a sample swap.
> 5. **Deduce a test.** If S7 is swapped, the variants called from its reads will not match the patient's DNA genotypes. A mismatch confirms A; a match sends you back to step 1 with C, now with a new puzzle about (i).

## Common misconceptions

> [!warning] "Abduction is just guessing"
> A guess has no competitors. Abduction ranks explicit rivals against all the evidence, and each step of the ranking can be checked.

> [!warning] "The best explanation is the true one"
> It is the best of the hypotheses considered, and only provisionally. Keep a catch-all and test the winner's new predictions.

> [!warning] "A homolog's annotation is the gene's function"
> Homology is a strong inference from a significant hit;[^pearson] shared function is a further, weaker inference.[^altenhoff] Two abductions in a row compound their uncertainty.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each inference as deductive, inductive or abductive. (a) All 12 sequenced isolates of a species carry gene *X*, so the species carries *X*. (b) If the gene were essential, the deletion would not grow; it grew, so (given the auxiliaries) it is not essential. (c) A tissue sample's reads contain *E. coli* sequences, and so does the blank control processed alongside it: contamination during library preparation explains this better than an infection.

> [!success]- Solution
> (a) Inductive: a generalization from observed cases. (b) Deductive: modus tollens. (c) Abductive: a cause is inferred because it explains both observations, the blank control being the evidence that discriminates between the rivals.

> [!question] Exercise 2 (L2)
> A query protein hits a characterized kinase with E-value 2 in one search and with $10^{-25}$ in another. Which explanations of the similarity survive in each case, and what can you conclude about function?

> [!success]- Solution
> With $E = 2$, chance alone predicts at least one hit this good with probability $1 - e^{-2} = 0.865$: chance is fully adequate, no inference is warranted. With $10^{-25}$, chance is untenable and homology is the best explanation (protein E-values below 0.001 indicate homology).[^pearson] Function remains a hypothesis: check orthology, domain architecture and experimental data before transferring it.[^altenhoff]

> [!question] Exercise 3 (L3, Python)
> After the three updates of the Computational representation, a new observation arrives that none of the named functions expected: likelihoods kinase 0.002, phosphatase 0.001, transporter 0.001, other 0.5 (invented). Update with and without the catch-all "other" (renormalize the named hypotheses first), and compare $P(e)$.

> [!success]- Solution
> ```python
> surprise = {"kinase": 0.002, "phosphatase": 0.001, "transporter": 0.001, "other": 0.50}
> with_catch_all, p1 = update(belief, surprise)
> named = {h: p for h, p in belief.items() if h != "other"}
> total = sum(named.values())
> named = {h: p / total for h, p in named.items()}
> without, p2 = update(named, surprise)
> print({h: round(p, 3) for h, p in with_catch_all.items()}, f"P(e)={p1:.4f}")
> print({h: round(p, 3) for h, p in without.items()}, f"P(e)={p2:.4f}")
> ```
> Output: `{'kinase': 0.781, 'phosphatase': 0.0, 'transporter': 0.0, 'other': 0.218} P(e)=0.0026`, then `{'kinase': 0.999, 'phosphatase': 0.001, 'transporter': 0.0} P(e)=0.0020`. With the catch-all, "other" rises from 0.001 to 0.218. Without it, renormalization keeps "kinase" at 0.999 and hides the misfit; only the tiny $P(e)$ still warns that no listed hypothesis expected the observation.

> [!question] Exercise 4 (L3)
> A lab explains a puzzling expression pattern with a regulatory model built after looking at the data; the model fits every data point. In the Bayesian reading, why is it not automatically the best explanation, and what would make it so?

> [!success]- Solution
> A model tailored to the data can fit many other data sets as well, so its fit is not evidence that it, rather than its rivals, is right: before the data, it spread its predictions widely (low likelihood for any particular outcome, see [[Occam's Razor#Advanced (L3)]]), and its extra assumptions lower its prior. It earns its place when it predicts something it was not built to fit, for example the effect of knocking out one regulator, and that prediction holds ([[Hypothetico-Deductive Method]]).

## Mastery checklist

- [ ] 1 Recognized: I can define abduction and inference to the best explanation, and tell them from deduction and induction.
- [ ] 2 Understood: I can explain why homology inference and function transfer are two abductions of different strength.
- [ ] 3 Practiced: I can rank rival explanations with priors and likelihoods in Python, including a catch-all.
- [ ] 4 Applied: when a sample, run or annotation surprises me, I list rivals, score them against all the evidence and deduce a discriminating test before acting.
- [ ] 5 Explained: I can teach the bad-lot problem, the relation between IBE and Bayesian updating, and why accommodation is weaker than prediction.

## References

[^sep]: [[Stanford Encyclopedia of Philosophy]], entry "Abduction" (Igor Douven): abduction in the modern sense as inference to the best explanation, the historical sense originating with Peirce, its use in everyday and scientific reasoning, the open questions about its form and normative status, and Harman (1965) on induction as a special type of abduction.
[^pearson]: [[Pearson 2013 - An Introduction to Sequence Similarity Searching]], *Current Protocols in Bioinformatics* 42:3.1.1-3.1.8.
[^altenhoff]: [[Altenhoff 2012 - Resolving the Ortholog Conjecture]], *PLoS Computational Biology* 8(5):e1002514.
[^platt]: [[Platt 1964 - Strong Inference]], Platt JR, *Science* 146(3642):347-353.
[^theobald]: [[Theobald 2010 - A Formal Test of the Theory of Universal Common Ancestry]], *Nature* 465(7295):219-222.
[^bio2e]: [[Biology 2e (OpenStax)]], material on sex chromosomes (human males XY, females XX).
