---
aliases:
  - False-Positive Psychology
  - Simmons, Nelson and Simonsohn 2011
  - Researcher degrees of freedom
tags:
  - type/source
  - domain/scientific-practice
  - domain/statistics
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Joseph P. Simmons
  - Leif D. Nelson
  - Uri Simonsohn
journal: Psychological Science
year: 2011
url: "https://doi.org/10.1177/0956797611417632"
access: partial
---

# Simmons 2011 - False-Positive Psychology - Undisclosed Flexibility in Data Collection and Analysis Allows Presenting Anything as Significant

> [!abstract]
> The paper that named "researcher degrees of freedom" and showed, with simulations and two experiments, that undisclosed flexibility in collecting and analysing data makes the actual false positive rate far higher than the nominal 5 %.

## Why this source

It turned a vague worry into a demonstration. By simulating a few ordinary choices (which dependent variable to report, whether to add observations, whether to control for a covariate, which conditions to report), it showed that a researcher can obtain a significant result from noise much more often than $\alpha$ suggests, without any single choice looking dishonest. It also gave a short list of disclosure requirements, a precursor of [[Preregistration]].

## Coverage

Citation: Simmons JP, Nelson LD, Simonsohn U. "False-positive psychology: undisclosed flexibility in data collection and analysis allows presenting anything as significant". *Psychological Science* 22(11):1359-1366 (2011). doi:10.1177/0956797611417632. PubMed 22006061.

| Part | Content | Vault notes |
|---|---|---|
| Researcher degrees of freedom | Flexibility in data collection, analysis and reporting raises the actual false positive rate well above the nominal one | [[P-Hacking]], [[Analytical Flexibility]] |
| Simulations | Choosing among dependent variables, choosing the sample size, using covariates, reporting subsets of conditions, alone and combined | [[P-Hacking]], [[Questionable Research Practice]] |
| Solution | Six requirements for authors and four guidelines for reviewers, centred on disclosure | [[Open Science]], [[Preregistration]], [[Reporting Guideline]] |

## How to use it

- L2: read the abstract and the simulation section, then reproduce the combined effect with [[P-Hacking#Computational representation]].
- L3: compare its disclosure requirements with preregistration and registered reports.

## Caveats

- The simulations use psychology-style designs; the exact rates depend on the design, the correlations between outcomes and the number of choices, so reproduce rather than quote them.
- Verified in this pass (web search): authors, title, journal, volume, issue, pages, year, DOI, PubMed record, the four simulated degrees of freedom, the abstract's claim of dramatically increased false positive rates, and the six requirements and four guidelines. The percentages in its simulation table were not verified and are not quoted in the vault.
