---
aliases:
  - Preprints
  - Preprint Server
  - E-print
  - Prépublication
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Primary Literature]]"
  - "[[Scientific Paper]]"
  - "[[Peer Review]]"
related:
  - "[[Open Access]]"
  - "[[Open Science]]"
  - "[[Reference Management]]"
  - "[[Literature Search]]"
  - "[[Critical Appraisal]]"
  - "[[Science Communication]]"
  - "[[Persistent Identifier]]"
  - "[[Version Control]]"
  - "[[Survival Analysis]]"
projects: []
sources:
  - "[[arXiv]]"
  - "[[Sever 2019 - bioRxiv - The Preprint Server for Biology]]"
  - "[[Rawlinson 2019 - New Preprint Server for Medical Research]]"
  - "[[Europe PMC]]"
---

# Preprint

> [!abstract]
> A preprint is a complete manuscript that its authors post publicly on a server such as bioRxiv, medRxiv or arXiv before peer review: you can read it months before the journal version, but nobody has yet certified it.

## Definition

A **preprint** is a full research manuscript made public by its authors on a **preprint server** before, or in parallel with, journal [[Peer Review]]. Servers screen submissions for scope and basic suitability, give each one a permanent identifier and a date, and keep successive **versions**; they do not evaluate whether the conclusions are right. Preprint servers thus decouple the dissemination of a paper from its evaluation and certification by a journal.[^sever][^arxiv]

## Why it matters

- **New methods appear there first.** Computational methods are posted on bioRxiv and on arXiv's quantitative biology and computer science sections,[^arxiv] so a literature search that ignores preprints misses the most recent tools. Europe PMC indexes preprints next to journal articles ([[Literature Search]]).[^epmc]
- **Citing them needs care.** A preprint may be revised, published in a journal under another DOI, or withdrawn. A reference list must say which version was read ([[Reference Management]]).
- **Your own work.** Posting a preprint of a Lab report or thesis chapter makes it citable and dated, like a [[Software Release]] for code.

## Core (L2)

### The main servers

| Server | Started | Scope | Operator | Screening |
|---|---|---|---|---|
| [[arXiv]] | 1991 | physics, mathematics, computer science, quantitative biology, statistics and more | Cornell University | volunteer moderators[^arxiv] |
| bioRxiv | 2013 | the life sciences | Cold Spring Harbor Laboratory, non-profit | posted before journal evaluation[^sever] |
| medRxiv | 2019 | medical and health sciences | Cold Spring Harbor Laboratory, Yale, BMJ | extra caution: if in doubt, not posted[^medrxiv] |

medRxiv labels every article as not yet peer reviewed and states that posting implies no endorsement of its methods or conclusions.[^medrxiv] The same holds, label or not, for every server.

### The life of a preprint

```mermaid
flowchart LR
    V1["Posted: v1<br/>DOI + date"] --> F["Comments,<br/>feedback"]
    F --> V2["Revised: v2, v3..."]
    V1 --> J["Submitted to<br/>a journal"]
    V2 --> J
    J --> PR["Peer review"]
    PR --> P["Journal article<br/>(new DOI, linked)"]
    V1 -.-> W["Withdrawn<br/>or never published"]
```

Every version stays readable: arXiv appends `v1`, `v2`... to the identifier (the h-index paper of [[Bibliometrics]] is `physics/0508025`, with versions up to `v5`); bioRxiv DOIs start with the prefix `10.1101`, as in Sever 2019's own `10.1101/833400`.[^sever]

### Reading and citing a preprint

1. **Find the latest status.** Is there a newer version, a journal version, or a withdrawal? Check the server page, and search Europe PMC, which flags withdrawn and removed preprints.[^epmc]
2. **Appraise it yourself.** No reviewer has checked it: apply the full [[Critical Appraisal]], with extra care for clinical claims.[^medrxiv]
3. **Cite precisely.** Authors, title, server, year, DOI and version, marked as a preprint. Before submitting your own manuscript, replace preprints that have since been published by their journal versions, after checking that the conclusions did not change.
4. **Talk about it carefully.** Say "a preprint, not yet peer reviewed" when presenting it to a general audience ([[Science Communication]]).

## Advanced (L3)

- **Two cultures, one model.** Physicists and mathematicians have posted on arXiv since 1991;[^arxiv] biology adopted the practice only with bioRxiv in 2013, which had posted its 64,000th manuscript by late 2019.[^sever] The difference is a community norm, not a technical one.
- **Priority and openness.** A preprint is a public, dated record of a result, independent of how long journal review takes; it is also a free copy, one route of green [[Open Access]].
- **Review moves to the preprint.** Review of preprints (public reports posted next to the preprint, journals that only review preprints) separates dissemination from evaluation entirely ([[Peer Review#New models]], [[Open Science]]).
- **Counting publication is a censored-data problem.** "What fraction of preprints are published?" depends on how long each has been observed: a preprint posted last month has not had time. Treat unpublished preprints as censored, as in [[Survival Analysis]], or restrict to those observed long enough (Mathematical representation).

## Mathematical representation

For preprint $i$, let $t_i$ be its posting date, $P_i$ its journal publication date ($P_i = \infty$ if never), and $\tau$ the observation date. The delay is $d_i = P_i - t_i$, and preprint $i$ is **observed** as published when $P_i \le \tau$. The naive estimate

$$\hat\pi_{\text{naive}} = \frac{\#\{i : P_i \le \tau\}}{n}$$

is biased downward, because recent preprints have had less time. For a horizon $h$ (say one year), an unbiased estimate of $\pi(h) = P(d \le h)$ uses only the preprints with $\tau - t_i \ge h$ (assuming that delays do not change with the posting date):

$$\hat\pi(h) = \frac{\#\{i : \tau - t_i \ge h,\ d_i \le h\}}{\#\{i : \tau - t_i \ge h\}}.$$

> [!tip] In plain words
> Count the preprints already published on the day of the survey and divide by the total. If 40 out of 100 are published, the estimate is 40 %, even if half of the 100 were posted the week before.
>
> Keep only the preprints old enough to have had the whole period $h$ to be published, and count those that made it in time. If 80 are over a year old and 48 of them came out within a year, the estimate is 60 %.

The full delay distribution is estimated with censored-data methods such as the [[Kaplan-Meier Estimator]].

## Computational representation

A version suffix separates the work from the version you read:

```python
import re
from datetime import date
from statistics import median


def split_version(identifier: str) -> tuple[str, int | None]:
    """'physics/0508025v5' -> ('physics/0508025', 5); no suffix -> version None."""
    m = re.fullmatch(r"(.+?)v(\d+)", identifier)
    return (m.group(1), int(m.group(2))) if m else (identifier, None)


print(split_version("physics/0508025v5"), split_version("1706.04188v1"),
      split_version("10.1101/833400"))
```

```text
('physics/0508025', 5) ('1706.04188', 1) ('10.1101/833400', None)
```

Updating a reference list from preprint metadata (the records are **invented**, identifiers `pp-..` and `journal-..` are placeholders):

```python
# Invented preprints: posting date, journal version (date, id) or None, withdrawn flag.
PREPRINTS = {
    "pp-01": (date(2023, 1, 10), (date(2023, 9, 1), "journal-01"), False),
    "pp-02": (date(2023, 3, 5), (date(2024, 2, 20), "journal-02"), False),
    "pp-03": (date(2023, 6, 1), None, False),
    "pp-04": (date(2023, 8, 15), (date(2024, 1, 5), "journal-04"), False),
    "pp-05": (date(2024, 2, 1), None, True),
    "pp-06": (date(2024, 5, 20), None, False),
}


def update_reference(pid: str) -> str:
    """What to cite now for a preprint in a reference list."""
    posted, journal, withdrawn = PREPRINTS[pid]
    if withdrawn:
        return f"{pid}: WITHDRAWN, do not rely on it"
    if journal:
        return f"{pid}: cite the journal version {journal[1]}"
    return f"{pid}: still a preprint, cite as such with its version"


for pid in ["pp-02", "pp-05", "pp-06"]:
    print(update_reference(pid))

delays = [(j[0] - p).days for p, j, w in PREPRINTS.values() if j]
print("delays (days):", delays, "median:", median(delays))
print("fraction published:", round(len(delays) / len(PREPRINTS), 2))
```

```text
pp-02: cite the journal version journal-02
pp-05: WITHDRAWN, do not rely on it
pp-06: still a preprint, cite as such with its version
delays (days): [234, 352, 143] median: 234
fraction published: 0.5
```

## Worked example

> [!example] Correcting for censoring (same invented records, observed on 1 September 2024)
> The naive answer above is 3 published out of 6, i.e. 0.5. But `pp-05` and `pp-06` were posted less than a year before the observation date.
> ```python
> cutoff = date(2024, 9, 1)
> old_enough = {k: v for k, v in PREPRINTS.items() if (cutoff - v[0]).days >= 365}
> pub_within_year = sum(1 for p, j, w in old_enough.values() if j and (j[0] - p).days <= 365)
> print(len(old_enough), "preprints observed >= 1 year;", pub_within_year, "published within a year")
> ```
> ```text
> 4 preprints observed >= 1 year; 3 published within a year
> ```
> 1. Among preprints that had a full year to be published, 3 of 4 were: $\hat\pi(1\text{ yr}) = 0.75$.
> 2. The naive 0.5 mixed preprints that had a year with preprints that had three months.
> 3. Real studies of "how many preprints get published" face the same bias: check the observation window before quoting a percentage.

## Common misconceptions

> [!warning] "Screened means reviewed"
> Servers check scope and basic suitability; posting implies no endorsement of the methods or conclusions.[^medrxiv][^arxiv] A preprint has the evidential status of a manuscript nobody has refereed.

> [!warning] "A preprint is a rough draft"
> It is a complete manuscript that its authors chose to make public. Its quality is not certified, in either direction: appraise it like any paper.

> [!warning] "The DOI pins the content"
> A preprint can have several versions under one identifier. Record the version you read, and check whether a later one changed the result.

> [!warning] "A preprint that is not in a journal after a year was rejected"
> It may still be under review, published under a different title, or never submitted. Absence of a journal link is not evidence of a flaw.

## Exercises

> [!question] Exercise 1 (L2)
> Place each on the table of servers and say whether it has been peer reviewed: (a) a new single-cell clustering method on bioRxiv; (b) a clinical trial result on medRxiv; (c) a neural network for protein structure on arXiv `q-bio`; (d) the journal version of (a).

> [!success]- Solution
> (a) bioRxiv, not peer reviewed. (b) medRxiv, not peer reviewed, and labeled as such:[^medrxiv] treat clinical claims with extra caution. (c) arXiv, moderated, not peer reviewed.[^arxiv] (d) peer reviewed; cite it rather than (a), after checking that the conclusions did not change.

> [!question] Exercise 2 (L2)
> Your Lab report cites a bioRxiv preprint read in 2024. Before submitting in 2026, list what you check and what the final reference contains.

> [!success]- Solution
> Check for newer versions, a journal version and a withdrawal (the server page; Europe PMC flags withdrawn and removed preprints).[^epmc] If published, cite the journal article, after checking that the result you rely on survived review. If not, cite authors, title, *bioRxiv*, year, DOI and version, marked as a preprint.

> [!question] Exercise 3 (L2, Python)
> With `split_version`, group the identifiers `["2101.00001v1", "2101.00001v3", "2203.01234v2", "2101.00001v2"]` (invented) by work and keep only the latest version of each.

> [!success]- Solution
> ```python
> latest: dict[str, int] = {}
> for ident in ["2101.00001v1", "2101.00001v3", "2203.01234v2", "2101.00001v2"]:
>     work, version = split_version(ident)
>     latest[work] = max(latest.get(work, 0), version or 0)
> print({w: f"{w}v{v}" for w, v in latest.items()})
> # {'2101.00001': '2101.00001v3', '2203.01234': '2203.01234v2'}
> ```

> [!question] Exercise 4 (L3)
> An (invented) news story says "only 50 % of COVID-19 preprints were ever published", based on all preprints posted until the week of the analysis. Explain the bias and propose a better statistic.

> [!success]- Solution
> Preprints posted shortly before the analysis had no time to be published: they are censored, not failures, so the 50 % underestimates the true fraction. Report the fraction published within a fixed horizon (say 12 months) among preprints observed for at least 12 months, $\hat\pi(h)$, or estimate the delay distribution with a censored-data method ([[Kaplan-Meier Estimator]]). Also say which matching method linked preprints to journal versions, since missed links bias the estimate downward too.

> [!question] Exercise 5 (L3, Python)
> On the invented records, compute $\hat\pi(h)$ for $h$ = 180 days and 300 days, observed on 1 September 2024. Why do the denominators differ?

> [!success]- Solution
> ```python
> def pi_hat(h: int, tau: date = date(2024, 9, 1)) -> tuple[int, int]:
>     eligible = [v for v in PREPRINTS.values() if (tau - v[0]).days >= h]
>     published = [v for v in eligible if v[1] and (v[1][0] - v[0]).days <= h]
>     return len(published), len(eligible)
>
> print(pi_hat(180), pi_hat(300))
> # (1, 5) (2, 4)
> ```
> $\hat\pi(180) = 1/5$ and $\hat\pi(300) = 2/4$. A longer horizon needs a longer observation, so fewer preprints qualify: the price of an unbiased estimate is a smaller sample.

## Mastery checklist

- [ ] 1 Recognized: I can name arXiv, bioRxiv and medRxiv, their fields and operators.
- [ ] 2 Understood: I can explain why screening is not peer review and what versions and journal links are.
- [ ] 3 Practiced: I can check a preprint's status, cite it with its version, and correct a publication rate for censoring.
- [ ] 4 Applied: I used a preprint in a Lab project and recorded its version, then checked for a journal version before finishing.
- [ ] 5 Explained: I can explain the benefits and risks of preprints, especially for health claims, to a non-specialist.

## References

[^arxiv]: [[arXiv]], About page (scope, moderation) and history (1991, Cornell).
[^sever]: [[Sever 2019 - bioRxiv - The Preprint Server for Biology]], abstract: rationale, 2013 launch, 64,000th manuscript.
[^medrxiv]: [[Rawlinson 2019 - New Preprint Server for Medical Research]], *BMJ* 365:l2301.
[^epmc]: [[Europe PMC]], "Europe PMC in 2023": preprint indexing, enriched metadata, flags for withdrawn and removed preprints.
