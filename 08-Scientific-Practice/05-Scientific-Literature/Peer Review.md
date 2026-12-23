---
aliases:
  - Refereeing
  - Referee Process
  - Journal Peer Review
  - Évaluation par les pairs
tags:
  - type/concept
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Primary Literature]]"
  - "[[Reading a Scientific Paper]]"
related:
  - "[[Preprint]]"
  - "[[Critical Appraisal]]"
  - "[[Predatory Journal]]"
  - "[[Publication Process]]"
  - "[[Retraction]]"
  - "[[Open Science]]"
  - "[[Publication Bias]]"
  - "[[Research Misconduct]]"
  - "[[Conflict of Interest]]"
projects: []
sources:
  - "[[Coursera Stanford - Writing in the Sciences]]"
  - "[[Smith 2006 - Peer Review - A Flawed Process at the Heart of Science and Journals]]"
  - "[[Ross-Hellauer 2017 - What Is Open Peer Review - A Systematic Review]]"
---

# Peer Review

> [!abstract]
> Before a journal publishes a paper, an editor asks independent experts to judge whether its question, methods and evidence hold up; their reports improve and filter papers, but they cannot certify that a result is true.

## Definition

**Peer review** is the evaluation of a manuscript by independent experts in its field (the **reviewers** or **referees**), organized by a journal **editor**, who decides whether to accept, request revisions or reject, using the reviewers' reports as advice.[^sciwrite] It is the step that separates a journal article from a [[Preprint]], yet it resists a precise operational definition, which makes its effectiveness hard to test.[^smith]

## Why it matters

- "Peer reviewed" is the label attached to most sources you cite. Knowing what reviewers did and did not check tells you how much weight the label carries ([[Critical Appraisal]]).
- Bioinformatics papers describe tools, databases and analyses; a reviewer may never run the code. Whether the software works is often settled only after publication, by users and [[Benchmarking|benchmarks]].
- You will write reviews: as a student in journal clubs, then for journals. A good review is a structured piece of [[Scientific Writing]].

## Core (L2)

### The process

```mermaid
flowchart LR
    S["Submission"] --> E{"Editor:<br/>in scope, sound?"}
    E -->|no| D["Desk rejection"]
    E -->|yes| R["Two or more reviewers<br/>write reports"]
    R --> E2{"Editor's decision"}
    E2 --> A["Accept"]
    E2 --> M["Minor or major revision<br/>+ response to reviewers"]
    E2 --> X["Reject"]
    M --> R
```

Revision rounds and the response letter are detailed in [[Publication Process]] (L3).

### Who knows whom

| Model | Reviewers know the authors | Authors know the reviewers | Reports published |
|---|---|---|---|
| Single-blind (single-anonymous) | yes | no | no |
| Double-blind (double-anonymous) | no | no | no |
| Open | depends on the journal | often yes | often yes |

"Open peer review" is not one model: a systematic review found 122 definitions, combining seven traits in 22 configurations. **Open identities** (names disclosed), **open reports** (reports published with the paper) and **open participation** (anyone may comment) are independent: a journal can publish anonymous reports, or reveal names without publishing reports.[^rh] Each model trades something: anonymity protects a junior reviewer who criticizes a senior author but removes accountability; double-blinding hides names but not a distinctive line of work or a preprint already online.

### What reviewers check

Reviewers ask whether the paper deserves to be published, and how to make it better:[^sciwrite]

1. **Question and novelty**: is the question important, and is the answer new relative to the literature?
2. **Design**: controls, sample size, replicates, confounders ([[Experimental Design]]).
3. **Analysis**: appropriate statistics, multiple testing, effect sizes with uncertainty.
4. **Conclusions**: does each claim follow from the data shown, or does the abstract overstate them?
5. **Reproducibility**: are methods, data and code described and available enough for someone to repeat the work ([[Reproducibility]])?
6. **Presentation and ethics**: readable figures, cited prior work, ethics approvals, declared conflicts ([[Conflict of Interest]]).

### Writing a review

A review report is a short, structured document:[^sciwrite]

- **Summary** (3 to 5 sentences): the claim and the evidence, in your words. It proves you understood the paper and lets the editor spot a misreading.
- **Overall assessment**: is the main conclusion supported?
- **Major concerns**, numbered: each states the problem, why it matters for the conclusion, and what would resolve it (an analysis, a control, a softer claim).
- **Minor points**: clarity, figures, typos, missing references.
- **Confidential comments to the editor**, if any.

Comment on the work, not the authors; keep the manuscript confidential and do not use its unpublished results; decline if you have a conflict of interest or lack the expertise.[^sciwrite]

## Advanced (L3)

### What peer review cannot guarantee

- **Truth.** Reviewers judge the manuscript, not the raw data. Review works on trust and detects fraud only by chance,[^smith] so fabricated or manipulated data can pass ([[Research Misconduct]]); errors surface later, through replication, corrections and [[Retraction|retractions]].
- **Consistency.** Review is subjective, so two reviewers often disagree on the same paper.[^smith] The computational section below shows how little noise it takes for acceptance to become partly a lottery.
- **An unbiased literature.** Review filters what is submitted, and journals and authors favor positive results; the literature that survives is skewed ([[Publication Bias]]).
- **Working software.** A reviewer who does not run the code cannot vouch for it; journals that require code and data deposit make checking possible, not automatic.

### New models

Review of [[Preprint|preprints]] separates dissemination from evaluation; open reports let readers judge the review itself; post-publication commenting continues review after acceptance ([[Open Science]]). None removes the need to appraise each paper yourself ([[Critical Appraisal]]).

## Mathematical representation

Peer review is a social process, but one property can be measured: **agreement between reviewers**. For $n$ manuscripts each rated by reviewers $A$ and $B$ on categories $k$, the observed agreement is $p_o = \frac{1}{n}\#\{i : a_i = b_i\}$. If the two reviewers rated independently with their own marginal frequencies $p_k^A$ and $p_k^B$, they would agree by chance with probability

$$p_e = \sum_k p_k^A\, p_k^B,$$

and the chance-corrected agreement $\kappa = \dfrac{p_o - p_e}{1 - p_e}$ is $1$ for perfect agreement and $0$ for agreement no better than chance.

> [!tip] In plain words
> For each category, multiply how often one reviewer uses it by how often the other does, then add up. If both accept half of the papers at random, they agree half of the time by luck: 0.25 on accepting plus 0.25 on rejecting.

A toy model of scores explains why noise matters: if reviewer $j$ scores paper $i$ as $s_{ij} = q_i + \varepsilon_{ij}$, with true quality $q_i \sim \mathcal{N}(0, 1)$ and independent errors $\varepsilon_{ij} \sim \mathcal{N}(0, \sigma^2)$, the correlation between two reviewers' scores is $1/(1 + \sigma^2)$: with $\sigma = 1$, half of the score variance is noise.

## Computational representation

```python
from collections import Counter

# Invented recommendations of two reviewers on the same 12 manuscripts.
R1 = ["accept", "major", "reject", "major", "minor", "reject",
      "major", "minor", "reject", "major", "accept", "major"]
R2 = ["minor", "major", "major", "reject", "minor", "reject",
      "accept", "major", "reject", "minor", "major", "major"]


def agreement(a: list[str], b: list[str]) -> tuple[float, float, float]:
    """Observed agreement, agreement expected by chance, chance-corrected ratio."""
    n = len(a)
    p_obs = sum(x == y for x, y in zip(a, b)) / n
    ca, cb = Counter(a), Counter(b)
    p_chance = sum(ca[k] * cb[k] for k in ca) / n**2
    return p_obs, p_chance, (p_obs - p_chance) / (1 - p_chance)


print([round(v, 3) for v in agreement(R1, R2)])
```

```text
[0.417, 0.292, 0.176]
```

The reviewers agree on 5 of 12 papers, barely above the 29 % expected by chance. Simulating the toy score model shows how often two reviewers would pick the same top 20 % of 1,000 papers:

```python
import random
import statistics


def shared_top(n_papers: int, noise_sd: float, top: float, seed: int) -> float:
    """Toy model: score = quality + noise. Fraction of reviewer A's top papers
    that reviewer B also puts in the top."""
    rng = random.Random(seed)
    quality = [rng.gauss(0, 1) for _ in range(n_papers)]
    score_a = [q + rng.gauss(0, noise_sd) for q in quality]
    score_b = [q + rng.gauss(0, noise_sd) for q in quality]
    k = int(top * n_papers)
    best = lambda s: set(sorted(range(n_papers), key=s.__getitem__)[-k:])
    return len(best(score_a) & best(score_b)) / k


for sd in (0.0, 0.5, 1.0, 2.0):
    runs = [shared_top(1000, sd, 0.2, seed) for seed in range(20)]
    print(f"noise sd {sd}: {statistics.mean(runs):.2f} of A's top 20% also in B's")
```

```text
noise sd 0.0: 1.00 of A's top 20% also in B's
noise sd 0.5: 0.65 of A's top 20% also in B's
noise sd 1.0: 0.44 of A's top 20% also in B's
noise sd 2.0: 0.29 of A's top 20% also in B's
```

Pure chance would give 0.20. With noise as large as the spread of true quality ($\sigma = 1$), fewer than half of one reviewer's top papers are also the other's: an invented model, but it shows why decisions near the threshold are partly luck.

## Worked example

> [!example] Reviewing a toy tool paper (invented)
> *Abstract*: "We present QuickMap, a short-read aligner 10 times faster than existing tools with equal accuracy. On a simulated human dataset of one million 100 bp reads, QuickMap aligned 99.1 % of reads correctly in 2 minutes."
>
> **Summary.** The authors propose a new aligner and claim a tenfold speed-up at equal accuracy, based on one simulated dataset.
>
> **Major concerns.**
> 1. *One simulated dataset cannot support "equal accuracy" in general.* Simulated reads lack many real error patterns. Please add real datasets with a known truth set and report accuracy by mapping quality.
> 2. *The comparison is not specified.* Which tools, versions, parameters and thread counts were used, on which hardware? Please provide the benchmark scripts ([[Benchmarking]]).
> 3. *Availability.* The code is "available on request". Please deposit it with a version and license so that reviewers and readers can test it.
>
> **Minor points.** Report memory use; define "aligned correctly"; give the read simulator and its settings.
>
> Each concern states the problem, why it matters for the claim, and what would fix it. None attacks the authors.

## Common misconceptions

> [!warning] "Peer reviewed means correct"
> Review is a filter run on trust: it catches some errors, few frauds,[^smith] and published papers are still corrected and retracted ([[Retraction]]). It raises the prior that a paper is sound; it does not replace your appraisal.

> [!warning] "Reviewers reran the analysis"
> Reviewers usually read the manuscript and its supplements. Unless data and code were deposited and actually run, the computations were not checked.

> [!warning] "The reviewers accept or reject the paper"
> Reviewers advise; the editor decides, and may overrule a reviewer or ask another.[^sciwrite]

> [!warning] "Open peer review is one thing"
> Open identities, open reports and open participation are independent traits.[^rh] Say which one a journal uses.

## Exercises

> [!question] Exercise 1 (L2)
> Classify each journal: (a) reviewers see author names, reports stay private; (b) neither side sees names; (c) reports are published with the paper but reviewers stay anonymous; (d) reviewers sign their reports, which stay private.

> [!success]- Solution
> (a) Single-blind. (b) Double-blind. (c) Open reports without open identities. (d) Open identities without open reports. Cases (c) and (d) show that the traits of open review are independent.[^rh]

> [!question] Exercise 2 (L2)
> An invented abstract: "Gene X drives metastasis: knocking it down in one cell line reduced migration by 30 % (p = 0.04, n = 3)." Write two major concerns in the form problem, why it matters, fix.

> [!success]- Solution
> (1) One cell line, three replicates: the effect may be specific to that line or a false positive; add independent lines and replicate experiments. (2) Migration in vitro is not metastasis: the title overstates the evidence; either test metastasis in a model organism or soften the claim to "regulates migration". Each concern names the gap between the evidence and the conclusion ([[Critical Appraisal]]).

> [!question] Exercise 3 (L2, Python)
> Two reviewers rate four papers: A = accept, reject, reject, accept; B = accept, reject, accept, reject. Compute $p_o$, $p_e$ and $\kappa$ with `agreement`, and interpret.

> [!success]- Solution
> ```python
> print([round(v, 3) for v in agreement(["accept", "reject", "reject", "accept"],
>                                       ["accept", "reject", "accept", "reject"])])
> # [0.5, 0.5, 0.0]
> ```
> They agree on half the papers, exactly what two independent reviewers who each accept half would achieve by chance: $\kappa = 0$, no agreement beyond chance.

> [!question] Exercise 4 (L3)
> A paper reports a bioinformatics analysis whose figures were produced from data the authors never deposited. Explain why peer review could not detect a fabricated figure here, and list two practices that would make detection possible.

> [!success]- Solution
> Reviewers see only the figure; review works on trust and detects fraud only by chance.[^smith] Detection needs access to what produced the figure: (1) deposit raw data with accession numbers and the analysis code, so that anyone can regenerate the figure ([[Reproducibility]]); (2) independent replication on new data. Open reports add accountability for the review itself but not access to the data.

> [!question] Exercise 5 (L3, Python)
> In the toy model, the correlation between two reviewers' scores is $1/(1+\sigma^2)$. Find the noise level for which this correlation is $0.25$, and run `shared_top` at that level to see the overlap of top 20 % lists.

> [!success]- Solution
> $1/(1+\sigma^2) = 0.25 \Rightarrow \sigma^2 = 3$, $\sigma = \sqrt{3} \approx 1.73$.
> ```python
> runs = [shared_top(1000, 3 ** 0.5, 0.2, seed) for seed in range(20)]
> print(round(statistics.mean(runs), 2))
> ```
> Output: `0.31`, close to the chance level of 0.20: with that much noise, which papers make the cut depends mostly on which reviewers were drawn.

## Mastery checklist

- [ ] 1 Recognized: I can define peer review and name the roles of editor and reviewers.
- [ ] 2 Understood: I can distinguish single-blind, double-blind and the traits of open review, and list what reviewers check.
- [ ] 3 Practiced: I can write a structured review (summary, major and minor concerns) of a short paper and compute reviewer agreement.
- [ ] 4 Applied: I reviewed a real paper or preprint for a journal club and compared my report with the published reviews, if any.
- [ ] 5 Explained: I can explain what peer review cannot guarantee (truth, consistency, unbiased literature, working code) and what complements it.

## References

[^sciwrite]: [[Coursera Stanford - Writing in the Sciences]], publication module: peer review, ethical issues, writing a peer review.
[^smith]: [[Smith 2006 - Peer Review - A Flawed Process at the Heart of Science and Journals]], *Journal of the Royal Society of Medicine* 99(4):178-182.
[^rh]: [[Ross-Hellauer 2017 - What Is Open Peer Review - A Systematic Review]], *F1000Research* 6:588.
