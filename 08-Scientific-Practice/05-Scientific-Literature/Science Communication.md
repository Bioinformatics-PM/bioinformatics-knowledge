---
aliases:
  - Public Communication of Science
  - Science Popularization
  - Communicating with the Media
  - Vulgarisation scientifique
  - Médiation scientifique
tags:
  - type/concept
  - domain/scientific-practice
  - level/L2
mastery: 0
prerequisites:
  - "[[Scientific Writing]]"
  - "[[Critical Appraisal]]"
  - "[[Causality]]"
  - "[[Effect Size]]"
related:
  - "[[Scientific Presentation]]"
  - "[[Observational Study]]"
  - "[[Model Organism]]"
  - "[[Hierarchy of Evidence]]"
  - "[[Preprint]]"
  - "[[Genome-Wide Association Study]]"
projects: []
sources:
  - "[[Sumner 2014 - The Association Between Exaggeration in Health Related Science News and Academic Press Releases]]"
  - "[[Coursera Stanford - Writing in the Sciences]]"
---

# Science Communication

> [!abstract]
> Science communication is explaining a result to people outside the field, such as the public, journalists, patients or policymakers, in their words and with their concerns, without claiming more than the study showed.

## Definition

**Science communication** is the communication of research to non-specialist audiences: writing for general readers, working with press offices and journalists, giving interviews, and public talks.[^sciwrite] Its specific difficulty is **calibration**: simplifying the language while keeping the strength of the claim (association or cause, mice or humans, estimate or certainty) exactly as strong as the evidence.

## Why it matters

- Genomics reaches the public through headlines about "genes for" traits, ancestry and health risk, and AI tools for biology; the gap between a [[Genome-Wide Association Study]] result and its headline is a communication problem.
- Exaggeration often starts with scientists and their institutions: in a sample of 462 university press releases, 40 % contained exaggerated advice, 33 % exaggerated causal claims and 36 % exaggerated inference to humans from animal research.[^sumner]
- And it propagates: when the press release exaggerated, 58 %, 81 % and 86 % of the corresponding news stories did too (advice, causal, animal-to-human claims), against 17 % for advice when the release did not exaggerate.[^sumner] Whoever writes or approves the release shapes the news.

## Core (L2)

### Audience and message

The method of [[Scientific Presentation]] applies, with a larger gap: start from what the audience knows and cares about (health, cost, environment, curiosity), and choose one message they can repeat. Replace jargon by everyday words, keep one technical term if it is needed and define it, and lead with the finding and why it matters, before the method.

### Calibrate the claim

The three exaggerations Sumner and colleagues measured are the three checks to run on every sentence.[^sumner]

| Check | Study shows | Exaggerated | Calibrated |
|---|---|---|---|
| Causal language | association in an [[Observational Study]] | "coffee protects the liver" | "coffee drinkers had lower liver enzyme levels; the study cannot say whether coffee is the reason" |
| Species | effect in mice | "a cure for deafness" | "restored some hearing in mice; human trials have not started" |
| Advice | association, no intervention tested | "older adults should eat more fermented food" | "the study did not test whether changing diet helps" |

The vocabulary maps onto [[Causality]] and the [[Hierarchy of Evidence]]: "associated with" for observational data, "caused" only for a design that rules out other explanations, and always the species and population.

### Numbers people can use

A relative risk without the baseline cannot be judged ([[Effect Size]]). "Doubles the risk" may mean 2 to 4 cases in 10,000 people or 1,000 to 2,000 (code below). Give absolute numbers with a denominator ("4 in 10,000 instead of 2"), say how many people would need to be exposed for one extra case, and use the same denominator throughout.

### Uncertainty in plain words

State what is not known, in sentences rather than symbols: "the estimate could plausibly be anywhere from a small to a moderate effect" for a wide [[Confidence Interval]]; "this is one study, not yet repeated"; "a [[Preprint]], not yet peer reviewed". Uncertainty stated clearly is information, not weakness.

### Working with the press

The Stanford course treats working with the media, interviews and writing for general audiences as a module of its own.[^sciwrite] In practice: ask to read the press release before it goes out and correct overstatements, since exaggerated releases are followed by exaggerated news;[^sumner] prepare your one message and two supporting facts before an interview; and offer the journalist to check numbers and technical statements.

## Mathematical representation

Let $r_0$ be the risk (probability of the outcome) without the exposure and $r_1$ with it. The **relative risk** is $\mathrm{RR} = r_1 / r_0$ and the **risk difference** $\Delta = r_1 - r_0 = r_0(\mathrm{RR} - 1)$. The number of people who must be exposed for one extra case is $1/|\Delta|$.

The same RR gives differences that vary with the baseline: for $\mathrm{RR} = 2$, $\Delta = r_0$. A headline that gives only RR hides the factor $r_0$, which can range over orders of magnitude.

For a case-control study that reports an odds ratio OR, the exposed risk is $r_1 = \mathrm{OR}\, r_0 / (1 - r_0 + \mathrm{OR}\, r_0)$, close to $\mathrm{OR}\, r_0$ when the outcome is rare ([[Effect Size]]).

## Computational representation

Two tools for checking your own text: a translator from relative to absolute risk, and a toy keyword checker for the three exaggerations (a rough aid, not a judge: keyword rules miss paraphrases).

```python
import re

def risk_summary(r0: float, relative_risk: float, per: int = 10_000) -> str:
    """Translate a relative risk into absolute numbers per `per` people."""
    r1 = r0 * relative_risk
    diff = r1 - r0
    return (f"{r0 * per:.0f} -> {r1 * per:.0f} cases per {per:,} people "
            f"({diff * per:+.0f}); one extra case per {1 / abs(diff):,.0f} people exposed")

print(risk_summary(r0=0.0002, relative_risk=2.0))   # rare outcome, "risk doubles"
print(risk_summary(r0=0.10, relative_risk=2.0))     # common outcome, same relative risk

CAUSAL = r"\b(causes?|caused|prevents?|protects?|reduces?|increases?|boosts?|drives?|cures?|leads? to)\b"
HEDGED = r"\b(may|might|could)\b"
HUMAN = r"\b(people|humans?|patients?|women|men|children)\b"

def claim_flags(sentence: str, design: str, species: str) -> list[str]:
    """Flag the exaggerations described by Sumner et al. (toy keyword rules)."""
    s = sentence.lower()
    flags = []
    if design == "observational" and re.search(CAUSAL, s) and not re.search(HEDGED, s):
        flags.append("causal claim from correlational data")
    if species != "human" and re.search(HUMAN, s):
        flags.append(f"inference to humans from {species} research")
    if re.search(r"\b(should|must)\b", s):
        flags.append("advice: check that the study tested it")
    return flags

claims = [  # invented headlines
    ("Coffee drinking is associated with lower liver enzyme levels", "observational", "human"),
    ("Coffee protects your liver", "observational", "human"),
    ("Gene therapy cures deafness in people", "experimental", "mouse"),
    ("Older adults should eat more fermented food to boost their gut bacteria", "observational", "human"),
]
for text, design, species in claims:
    print(f"{text!r}: {claim_flags(text, design, species) or 'ok'}")
```

Output:

```text
2 -> 4 cases per 10,000 people (+2); one extra case per 5,000 people exposed
1000 -> 2000 cases per 10,000 people (+1000); one extra case per 10 people exposed
'Coffee drinking is associated with lower liver enzyme levels': ok
'Coffee protects your liver': ['causal claim from correlational data']
'Gene therapy cures deafness in people': ['inference to humans from mouse research']
'Older adults should eat more fermented food to boost their gut bacteria': ['causal claim from correlational data', 'advice: check that the study tested it']
```

## Worked example

> [!example] Rewriting a press release (invented)
> **Study.** A genome-wide association study of 50,000 people finds a variant associated with migraine, odds ratio 1.10 per allele; the baseline lifetime risk in the cohort is taken as 1 % for the example.
>
> **Draft headline.** "Scientists discover the migraine gene: carriers twice as likely to suffer."
>
> 1. **"The migraine gene"**: one variant with a small effect among many; association, not mechanism ([[Genome-Wide Association Study]], [[Causality]]).
> 2. **"Twice as likely"**: false; OR 1.10 at a 1 % baseline gives a risk of about 1.1 %, 10 extra cases per 10,000 carriers (Exercise 4).
> 3. **Advice?** None given, and none should be: the study tested no intervention.
>
> **Rewrite.** "A common DNA variant slightly raises migraine risk, about 11 instead of 10 people in 1,000. It is one of many genetic and environmental factors, and it points researchers to biology worth studying; it is not useful for testing individuals."

## Common misconceptions

> [!warning] "Hype is the journalists' fault"
> Much of it is already in the press release written by the institution and approved by the scientists, and exaggerated releases are followed by exaggerated news.[^sumner]

> [!warning] "Simplifying means dropping the uncertainty"
> Jargon can go; the strength of the claim cannot. "Linked to", "in mice" and "one study" are plain words that keep the calibration.

> [!warning] "The relative risk is the striking, hence the useful, number"
> It is striking because it hides the baseline. Without $r_0$ the reader cannot tell 2 extra cases in 10,000 from 1,000 (Mathematical representation).

> [!warning] "A mouse result is a human result when the gene is conserved"
> Conservation makes a human effect plausible, not shown ([[Model Organism]]). Animal-to-human inference was one of the three most frequent exaggerations in press releases.[^sumner]

## Exercises

> [!question] Exercise 1 (L2)
> Rewrite this headline for an observational study (invented): "Walking 10,000 steps a day prevents dementia."

> [!success]- Solution
> "People who walked more had lower rates of dementia over 10 years; the study cannot tell whether walking itself protects, as healthier people may simply walk more." The association is kept, the causal verb removed, and the main alternative explanation (reverse causation or [[Confounding]]) named in plain words.

> [!question] Exercise 2 (L2)
> A drug "raises the risk of a rare side effect by 50 %". The baseline risk is 2 in 10,000 (invented). Give the absolute risks, the difference, and the number of patients treated for one extra case.

> [!success]- Solution
> $r_1 = 1.5 \times 2 = 3$ in 10,000; difference 1 in 10,000; one extra case per 10,000 patients treated. Whether that is acceptable depends on the drug's benefit, which the relative figure alone cannot inform.

> [!question] Exercise 3 (L2, Python)
> Run `claim_flags` on "Drinking coffee may lower the risk of liver disease" and "Coffee lowers liver disease risk", both from an observational study in humans. Explain both results and fix the checker.

> [!success]- Solution
> ```python
> print(claim_flags("Drinking coffee may lower the risk of liver disease", "observational", "human"))
> print(claim_flags("Coffee lowers liver disease risk", "observational", "human"))
> # []
> # []
> ```
>
> The first is correctly not flagged as a firm causal claim (hedged with "may"), although "may lower" still suggests causation and "is associated with" is safer. The second is a missed exaggeration: "lowers" is not in the word list. Adding `lowers?` to `CAUSAL` fixes this case, but no list catches every paraphrase: the checker helps, the reader decides.

> [!question] Exercise 4 (L2, Python)
> For the worked example, compute the carrier risk for a baseline risk of 1 % and OR = 1.10, and the extra cases per 10,000 carriers.

> [!success]- Solution
> ```python
> def risk_from_odds_ratio(r0: float, odds_ratio: float) -> float:
>     return odds_ratio * r0 / (1 - r0 + odds_ratio * r0)
>
> r1 = risk_from_odds_ratio(0.01, 1.10)
> print(f"{r1:.4f}", f"{(r1 - 0.01) * 10_000:.0f} extra per 10,000")
> # 0.0110 10 extra per 10,000
> ```
>
> About 1.1 % instead of 1 %: 11 instead of 10 people per 1,000, which is the number the rewrite uses. For a rare outcome the OR is close to the relative risk ([[Effect Size]]).

> [!question] Exercise 5 (L2)
> A journalist asks you, about your [[Preprint]] showing that a gene's expression is higher in tumors than in normal tissue: "So this gene causes cancer?" Answer in three sentences.

> [!success]- Solution
> "No, we found that the gene is more active in tumors, which tells us it is associated with cancer, not that it causes it: it could be a consequence of the tumor. Testing cause needs experiments that change the gene's activity. Also, this is a preprint, so other scientists have not yet formally reviewed it." The answer corrects the claim, gives the reason in plain words and states the status of the evidence ([[Causality]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the three exaggerations (advice, causal, animal-to-human) and why press releases matter.
- [ ] 2 Understood: I can explain why a relative risk needs its baseline and how to state uncertainty in plain words.
- [ ] 3 Practiced: I can rewrite an exaggerated headline into a calibrated one and convert relative to absolute risk.
- [ ] 4 Applied: I have written a plain-language summary of a Lab project for a non-specialist and had it checked by one.
- [ ] 5 Explained: I can teach calibration with real press releases and coach a colleague before an interview.

## References

[^sumner]: [[Sumner 2014 - The Association Between Exaggeration in Health Related Science News and Academic Press Releases]], *BMJ* 349:g7015: sample of 462 press releases, rates of the three exaggerations in releases and in news.
[^sciwrite]: [[Coursera Stanford - Writing in the Sciences]], module "Science communication" (working with the media, interviews, writing for general audiences).
