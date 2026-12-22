---
aliases:
  - Scientific Integrity
  - Good Research Practice
  - Intégrité scientifique
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Method]]"
  - "[[Empirical Evidence]]"
  - "[[Scientific Literature]]"
related:
  - "[[Research Misconduct]]"
  - "[[Questionable Research Practice]]"
  - "[[Reproducibility Crisis]]"
  - "[[Open Science]]"
  - "[[Data Integrity]]"
  - "[[Computational Reproducibility]]"
  - "[[Authorship]]"
  - "[[Conflict of Interest]]"
projects:
  - "[[06-mutation-lab]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[ALLEA European Code of Conduct for Research Integrity]]"
  - "[[On Being a Scientist (National Academies)]]"
  - "[[Office Français de l'Intégrité Scientifique]]"
  - "[[Office of Research Integrity]]"
  - "[[Fanelli 2009 - How Many Scientists Fabricate and Falsify Research - A Systematic Review and Meta-Analysis of Survey Data]]"
  - "[[The Turing Way]]"
---

# Research Integrity

> [!abstract]
> Research integrity means doing and reporting research in a way that deserves trust: reliable methods, honest and complete reporting, respect for everyone involved, and accountability for the whole process; codes of conduct write these duties down and institutions enforce them.

## Definition

**Research integrity** is the adherence to the principles and professional practices that make research trustworthy. The European Code of Conduct for Research Integrity states four principles:[^allea]

- **Reliability** in ensuring the quality of research, in its design, methodology, analysis and use of resources.
- **Honesty** in developing, undertaking, reviewing, reporting and communicating research in a transparent, fair, full and unbiased way.
- **Respect** for colleagues, research participants, research subjects, society, ecosystems, cultural heritage and the environment.
- **Accountability** for the research from idea to publication, for its management and organisation, for training, supervision and mentoring, and for its wider impacts.

The US National Academies present the same duties as norms that researchers owe to each other and to the public that funds and uses their work.[^obas]

## Why it matters

- **Results are reused without being rerun.** A variant call set, a differential-expression table or a database entry is used by people who will never repeat the analysis; an error or an embellishment propagates through every reuse.
- **Pipelines hide choices.** Filters, thresholds, excluded samples and software versions decide the result. Integrity in computational work means recording and reporting them ([[Computational Reproducibility]], [[Data Integrity]]).
- **Code and READMEs are part of the record.** [[06-mutation-lab]] states that it is not a clinical prediction: saying what a tool cannot do is the honesty principle applied to software. [[10-genomic-pipeline]] records the terms of use of its input data.
- **The rules bind you.** The European code is the standard for EU-funded projects,[^allea] French institutions have integrity officers and a national charter,[^ofis] and research funded by the US Public Health Service falls under a federal misconduct regulation.[^ori]

## Core (L2)

### The four principles, made concrete

| Principle | What it asks | Bioinformatics example | Failure it prevents |
|---|---|---|---|
| Reliability | Sound design, methods and resources | Validate a variant caller on a truth set before using it; test your code | Confident results from a buggy pipeline |
| Honesty | Full, fair, unbiased reporting | Report every filter, every excluded sample and why, and the analyses that "did not work" | Selective reporting, [[P-Hacking]] |
| Respect | Duties to people, colleagues, environment | Use human genomic data only within their consent and access terms; credit the tools you use | Consent breaches, [[Plagiarism]] |
| Accountability | Owning the work from idea to publication | Keep the code and data behind every figure; answer questions and correct errors after publication | Results nobody can check or defend |

### Where the rules are written

The rules come in layers, from international frameworks to your own institution:

```mermaid
flowchart TD
    E["European Code of Conduct for Research Integrity<br/>(ALLEA, 2017, revised 2023)"] --> N
    N["National rules"] --> FR["France: national charter (2015),<br/>2020 research law, decree of 3 Dec 2021,<br/>OFIS at the Hcéres"]
    N --> US["USA: 42 CFR Part 93 for<br/>Public Health Service funding, ORI"]
    FR --> I["Institution: integrity officer (RIS),<br/>local procedures"]
    US --> I
    J["Journals and editors:<br/>ICMJE, COPE"] --> R
    I --> R(("You"))
```

- **Europe.** The European Code of Conduct, written by ALLEA (the federation of European academies), addresses researchers, their institutions, funders and journals. Its 2023 revision covers data management, the GDPR, open science, research assessment and research culture.[^allea]
- **France.** A national charter of research ethics (Charte nationale de déontologie des métiers de la recherche) dates from January 2015. The French Office for Research Integrity (OFIS), created in 2017 within the Hcéres, carries the integrity missions given by the research programming law of 24 December 2020; a decree of 3 December 2021 sets the integrity requirements of public research institutions, and each institution designates a research integrity officer (référent intégrité scientifique, RIS).[^ofis]
- **United States.** A federal regulation defines research misconduct for research funded by the Public Health Service; the Office of Research Integrity oversees it.[^ori]
- **Journals.** Editors apply their own layer: authorship and disclosure rules ([[Authorship]], [[Conflict of Interest]]) and procedures for suspected misconduct ([[Research Misconduct]]).

### A spectrum, not a line

Integrity is a positive standard. Below it lies a spectrum:

```mermaid
flowchart LR
    A["Good practice"] --- B["Honest error<br/>(correct it)"] --- C["Questionable research<br/>practices (grey zone)"] --- D["Misconduct: fabrication,<br/>falsification, plagiarism"]
```

Honest error is not misconduct.[^ori] Fabrication, falsification and plagiarism are the most serious violations, and the European code also lists other unacceptable practices, such as manipulating authorship or self-plagiarism.[^allea] The grey zone is much larger than the black one: in a meta-analysis of surveys, about 2 % of scientists admitted fabricating or falsifying data at least once, but up to 33.7 % admitted other questionable practices.[^fanelli] Most damage to the literature therefore comes from [[Questionable Research Practice|questionable practices]] and carelessness, not from fraud ([[Reproducibility Crisis]]).

In this vault, [[Research Ethics]] is the umbrella; integrity is the part about how research is done and reported. The two overlap, since the European code counts respect for research participants among its principles.[^allea]

### When something goes wrong

- **Your own error.** Correct it: tell your co-authors, then the journal or the repository (a correction, or a [[Retraction]] if the conclusions fall). Correcting is the accountability principle at work, not an admission of misconduct.
- **Someone else's suspected breach.** Write down the facts, keep copies of the evidence, and seek confidential advice; in France the institutional integrity officer is the contact point.[^ofis] Responding to suspected violations is part of every researcher's responsibility.[^obas]

## Advanced (L3)

- **Culture and incentives.** Integrity failures are also system failures: pressure to publish, metrics that reward quantity ([[Bibliometrics]]) and journals that reward positive results ([[Publication Bias]]). This is why the 2023 European code added research culture and research assessment.[^allea]
- **Integrity of computational work.** Version control, code review, tests, shared data and code turn honesty and accountability into checkable artefacts: anyone can see what was run.[^turing] The practices are developed in [[Open Science]], [[Computational Reproducibility]] and [[Data Provenance]].
- **Proportionate response.** National systems distinguish breaches that are handled by correction and training from proven misconduct, which requires an investigation and a finding ([[Research Misconduct]]).[^ori]

## Computational representation

Integrity has no formula. Its computational form is a record that lets someone else check a result: which exact input, which code version, which parameters, which exclusions.

```python
import hashlib
import json

raw = b"sample,gene,count\nS1,BRCA1,523\nS2,BRCA1,498\nS3,BRCA1,12\n"   # invented counts
rows = [line.split(",") for line in raw.decode().splitlines()[1:]]
min_count = 50                     # exclusion rule fixed before looking at the result
kept = [r for r in rows if int(r[2]) >= min_count]
record = {
    "result": f"mean BRCA1 count = {sum(int(r[2]) for r in kept) / len(kept)}",
    "input_sha256": hashlib.sha256(raw).hexdigest(),
    "code_version": "toy-pipeline 0.3.1",      # invented; in a real project, the Git tag
    "parameters": {"min_count": min_count},
    "excluded": [r[0] for r in rows if r not in kept],
}
print(json.dumps(record, indent=2))
```

```text
{
  "result": "mean BRCA1 count = 510.5",
  "input_sha256": "8be938fa2f2746ff9d3894a9a08de0d399a5193799a17844c124afe412fd0a97",
  "code_version": "toy-pipeline 0.3.1",
  "parameters": {
    "min_count": 50
  },
  "excluded": [
    "S3"
  ]
}
```

The `excluded` field is the honesty principle in code: the exclusion is reported even though it changes the mean from 344.3 to 510.5. Checksums and provenance are developed in [[Data Integrity]] and [[Data Provenance]].

## Worked example

> [!example] Three outlier samples (invented case)
> You analyse 12 RNA-seq samples (6 treated, 6 control) for a collaborator. With all samples, the gene of interest has an adjusted p-value of 0.12; without three samples that look odd on the PCA plot, it drops to 0.01.
>
> 1. **Reliability.** Is there a technical reason? Check the quality metrics *before* looking at the gene: low mapping rate, low library size or degraded RNA justify exclusion; "they spoil the result" does not.
> 2. **Honesty.** If you exclude, state the criterion, apply it to all samples, and report the result with and without the excluded samples. Choosing the exclusion because it gives p < 0.05 is a [[Questionable Research Practice]] ([[P-Hacking]]).
> 3. **Accountability.** Record the decision, the criterion and both results in the analysis log, as in the record above.
> 4. **Respect.** Discuss with the collaborator; do not drop samples silently, and do not let pressure for a positive result decide.

## Common misconceptions

> [!warning] "Integrity just means not committing fraud"
> Fraud is the extreme. About 2 % of surveyed scientists admitted fabrication or falsification, but up to a third admitted other questionable practices,[^fanelli] which distort the literature quietly.

> [!warning] "An honest mistake is misconduct"
> Honest error is explicitly excluded from the definition of misconduct.[^ori] The integrity duty is to correct it once found.

> [!warning] "Codes of conduct are for senior researchers and institutions"
> The European code addresses researchers as well as their institutions, funders and journals.[^allea] A student who runs an analysis for a paper is a researcher.

> [!warning] "Computational results are objective, so integrity is not an issue"
> The computer runs what it is told. The choice of filters, parameters, reference, run and figure is human, and so is the decision to report or omit them.

## Exercises

> [!question] Exercise 1 (L2)
> For each action, name the principle it upholds or violates: (a) sharing the exact code that produced each figure; (b) deleting a failed replicate without mentioning it; (c) using a dataset outside its consent terms; (d) validating a classifier on an independent test set; (e) adding a well-known professor as author to help acceptance.

> [!success]- Solution
> (a) Accountability (and honesty): the work can be checked. (b) Honesty violated: omitting data so that the record is not accurate is falsification if done to mislead ([[Research Misconduct]]). (c) Respect for participants violated. (d) Reliability. (e) Honesty and accountability violated: gift authorship is a form of manipulating authorship, which the European code lists as unacceptable ([[Authorship]]).

> [!question] Exercise 2 (L2)
> A PhD student in a French university works on an EU-funded project with a US laboratory funded by the National Institutes of Health. Which texts apply to the student, and whom should the student contact first about a suspected data manipulation in the French team?

> [!success]- Solution
> The European Code of Conduct (EU funding), the French national charter and the 2021 decree through the university, and the university's own procedures. The US regulation applies to the US laboratory's federally funded work. The first contact is the university's research integrity officer (RIS), confidentially, with written facts.

> [!question] Exercise 3 (L2, Python)
> Write `verify(record, data)` that returns `True` only if `data` has the checksum stored in `record`, and show that it catches a silent manual edit of sample S3.

> [!success]- Solution
> ```python
> def verify(record: dict, data: bytes) -> bool:
>     """True if `data` are the exact bytes the recorded result was computed from."""
>     return hashlib.sha256(data).hexdigest() == record["input_sha256"]
>
> edited = raw.replace(b"S3,BRCA1,12", b"S3,BRCA1,512")   # a silent manual edit
> print(verify(record, raw), verify(record, edited))
> # True False
> ```
>
> One changed byte changes the hash completely, so a result cannot be silently attached to edited data.

> [!question] Exercise 4 (L3, Python)
> Take the pooled self-admission rate of 1.97 % at face value. In a department of $n$ researchers, what is the expected number who have fabricated or falsified at least once, and the probability that at least one has, for $n = 1, 10, 30, 100$? Which assumptions make this calculation fragile?

> [!success]- Solution
> Expected number $np$; probability of at least one $1 - (1 - p)^n$.
>
> ```python
> p = 0.0197                         # pooled self-admission rate of fabrication or falsification
> for n in (1, 10, 30, 100):
>     print(n, round(n * p, 2), round(1 - (1 - p) ** n, 3))
> # 1 0.02 0.02
> # 10 0.2 0.18
> # 30 0.59 0.449
> # 100 1.97 0.863
> ```
>
> The assumptions are strong: one rate for all fields and career stages (rates differ by field), independence between researchers, and honest answers to a sensitive survey (likely under-reporting, so the true rate may be higher).[^fanelli] The point is qualitative: in a large department, misconduct is not a remote possibility, so procedures must exist before a case arises.

> [!question] Exercise 5 (L3)
> Write the "Limitations and integrity" paragraph of the README of [[06-mutation-lab]] in five sentences.

> [!success]- Solution
> A model answer: "This tool predicts the molecular consequence of a variant (synonymous, missense, nonsense, frameshift); it is not a clinical prediction and must not be used for diagnosis. Results depend on the reference sequence and genetic code given as input, which are recorded in every output file. The test suite covers the cases listed in `tests/`; other cases are untested. Known limitations are listed below and in the issue tracker. Report errors through the issue tracker; corrections are recorded in the changelog." Each sentence applies a principle: honesty about scope, accountability for inputs, reliability through tests, and a channel for correction.

## Mastery checklist

- [ ] 1 Recognized: I can name the four principles of the European code and say what research integrity is.
- [ ] 2 Understood: I can place honest error, questionable practices and misconduct on one spectrum, and name the texts that apply in France, Europe and the USA.
- [ ] 3 Practiced: I can apply the four principles to a concrete analysis decision (exclusions, filters, figures) and keep a record that makes it checkable.
- [ ] 4 Applied: a Lab project ([[06-mutation-lab]] or [[10-genomic-pipeline]]) states its limits, records its inputs and parameters, and has a correction channel.
- [ ] 5 Explained: I can explain why integrity is a system property (incentives, culture) and not only an individual virtue, with the survey evidence and its limits.

## References

[^allea]: [[ALLEA European Code of Conduct for Research Integrity]], revised edition 2023: principles, scope and violations.
[^obas]: [[On Being a Scientist (National Academies)]], 3rd ed. (2009).
[^ofis]: [[Office Français de l'Intégrité Scientifique]], Hcéres pages on the OFIS, the national charter, the 2020 law, decree 2021-1572 and integrity officers.
[^ori]: [[Office of Research Integrity]], definition of research misconduct (42 CFR Part 93).
[^fanelli]: [[Fanelli 2009 - How Many Scientists Fabricate and Falsify Research - A Systematic Review and Meta-Analysis of Survey Data]], *PLoS ONE* 4(5):e5738.
[^turing]: [[The Turing Way]], guide for reproducible research and guide for ethical research.
