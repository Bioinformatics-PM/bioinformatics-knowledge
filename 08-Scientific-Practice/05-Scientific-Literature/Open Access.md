---
aliases:
  - OA
  - Gold Open Access
  - Green Open Access
  - Diamond Open Access
  - Libre accès
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Literature Search]]"
  - "[[Preprint]]"
related:
  - "[[Open Science]]"
  - "[[Predatory Journal]]"
  - "[[Persistent Identifier]]"
  - "[[Software License]]"
  - "[[Reference Management]]"
  - "[[Bibliometrics]]"
  - "[[Confidence Interval]]"
projects: []
sources:
  - "[[Piwowar 2018 - The State of OA - A Large-Scale Analysis of the Prevalence and Impact of Open Access Articles]]"
  - "[[Bosman 2021 - OA Diamond Journals Study - Part 1 - Findings]]"
  - "[[PubMed Central]]"
  - "[[PubMed]]"
  - "[[Europe PMC]]"
  - "[[arXiv]]"
---

# Open Access

> [!abstract]
> An open-access paper can be read online for free; whether it is free because the journal is open (gold, diamond), because the publisher opened one article (hybrid, bronze) or because a copy sits in a repository (green) changes who paid and what you may do with it.

## Definition

**Open access (OA)** literature is free to read online, without a subscription. It is reached by several **routes**:[^piwowar][^bosman]

- **Gold**: published in a fully OA journal. Many gold journals fund themselves by **article processing charges (APCs)** paid by authors or their funders.
- **Diamond**: a gold journal that charges neither authors nor readers, funded by institutions, governments or volunteers.
- **Hybrid**: an article made free, under an open license, in an otherwise subscription journal.
- **Bronze**: free to read on the publisher's site but without an explicit open license, so the publisher can close it again and reuse rights are unclear.
- **Green**: the publisher's version is paywalled, but a free copy sits in an OA repository such as [[PubMed Central]] or [[arXiv]].
- **Closed**: none of the above.

## Why it matters

- **Reading.** After your studies, you may lose institutional subscriptions; knowing the legal routes to free copies keeps the literature open to you.
- **Text mining.** Building a corpus for a literature-mining project requires articles whose license allows bulk download: in PMC, only designated subsets may be retrieved in bulk.[^pmc] Free to read is not free to mine.
- **Publishing.** Where your paper goes decides who can read it and who pays, and APC-funded models are what [[Predatory Journal|predatory journals]] exploit.
- **Same logic as data.** Openly licensed papers are the literature counterpart of FAIR data and open code ([[Open Science]]).

## Core (L2)

### Classifying an article

```mermaid
flowchart TD
    Q1{"Free on the<br/>publisher site?"} -->|yes| Q2{"Fully OA<br/>journal?"}
    Q1 -->|no| Q5{"Free copy in<br/>a repository?"}
    Q2 -->|yes| Q3{"Charges authors<br/>an APC?"}
    Q3 -->|yes| G["Gold"]
    Q3 -->|no| D["Diamond"]
    Q2 -->|no| Q4{"Open license?"}
    Q4 -->|yes| H["Hybrid"]
    Q4 -->|no| B["Bronze"]
    Q5 -->|yes| GR["Green"]
    Q5 -->|no| C["Closed"]
```

This tree gives the publisher copy precedence: a gold article that is also in PMC counts as gold. An article can therefore be open by several routes at once.

| Route | Free copy | Who pays | Reuse |
|---|---|---|---|
| Gold | publisher | authors or funders (APC), or nobody for diamond | usually an open license |
| Hybrid | publisher | authors or funders, on top of subscriptions | open license |
| Bronze | publisher | nobody, at the publisher's discretion | unclear, may be withdrawn |
| Green | repository | nobody (self-archiving) | depends on the repository copy |

The repository copy of a green article may be a preprint or the accepted manuscript rather than the typeset version: check which version you are reading before quoting it.

### Finding a legal free copy

1. **Publisher page** from the DOI ([[Persistent Identifier]]): gold, hybrid or bronze articles open there.
2. **PubMed**: records with a PMC copy link to the free full text.[^pubmed] [[PubMed Central]] is the NLM's free full-text archive, online since 2000, with about 11.8 million articles; some appear after an embargo.[^pmc]
3. **Europe PMC** searches full text and links free copies, including preprints.[^epmc]
4. **Preprint servers**: an earlier version may be on [[arXiv]] or bioRxiv ([[Preprint]]).
5. **Aggregators**: Unpaywall locates free legal copies from a DOI; its data underlies the largest study of OA prevalence.[^piwowar]
6. **Ask the authors**: most are glad to send their paper.

Copies on sites that bypass publishers' copyright are not legal copies, whatever their convenience.

## Advanced (L3)

- **How much is open.** At least 28 % of the scholarly literature (19 million articles) was OA in 2018, with growth driven by gold and hybrid; bronze was common enough to need its own name, coined in that study. Among articles that readers actually looked up with Unpaywall, 47 % were OA.[^piwowar]
- **The citation advantage is not causal.** OA articles received 18 % more citations than average after accounting for age and discipline, an effect driven mainly by green and hybrid OA.[^piwowar] But authors may choose to open their strongest papers: the comparison is observational, and the study's authors build the tool that measured it.
- **Who pays shapes behavior.** APCs move the cost from readers to authors, which favors well-funded groups and creates an incentive to accept papers for the fee ([[Predatory Journal]]). Diamond journals avoid fees but are mostly small, and their economy depends on volunteers, universities and governments.[^bosman]
- **Licenses decide reuse.** Hybrid articles carry an explicit open license; bronze articles do not.[^piwowar] For a text-mining project, filter on license, not on free availability ([[Software License]]).

## Mathematical representation

Represent an article by booleans: $f$ (free at publisher), $j$ (fully OA journal), $\ell$ (open license), $a$ (APC charged), $r$ (repository copy). The route is the function

$$\mathrm{route}(f, j, \ell, a, r) = \begin{cases} \text{gold} & f \wedge j \wedge a \\ \text{diamond} & f \wedge j \wedge \neg a \\ \text{hybrid} & f \wedge \neg j \wedge \ell \\ \text{bronze} & f \wedge \neg j \wedge \neg \ell \\ \text{green} & \neg f \wedge r \\ \text{closed} & \neg f \wedge \neg r \end{cases}$$

whose six cases partition the input space. A prevalence like "28 % OA" is estimated from a random sample of $n$ articles of which $k$ are open: $\hat p = k/n$, with approximate 95 % interval $\hat p \pm 1.96\sqrt{\hat p(1-\hat p)/n}$ ([[Confidence Interval]]). Halving the interval width requires four times as many articles.

> [!tip] In plain words
> Read it as a chain of yes or no questions. Free at the publisher: the type of journal decides, then the fee or the license. Not free: a repository copy makes it green, no copy makes it closed.

## Computational representation

```python
from collections import Counter


def oa_status(free_at_publisher: bool, oa_journal: bool, open_license: bool,
              apc: bool, repository_copy: bool) -> str:
    """OA route of one article; the publisher copy takes precedence."""
    if free_at_publisher:
        if oa_journal:
            return "gold" if apc else "diamond"
        return "hybrid" if open_license else "bronze"
    return "green" if repository_copy else "closed"


# Invented articles: (free_at_publisher, oa_journal, open_license, apc, repository_copy)
ARTICLES = [
    (True, True, True, True, False), (True, True, True, False, True),
    (True, False, True, True, True), (True, False, False, False, False),
    (False, False, False, False, True), (False, False, False, False, False),
    (False, False, False, False, True), (False, False, False, False, False),
    (True, True, True, True, True), (False, False, False, False, False),
]
routes = Counter(oa_status(*a) for a in ARTICLES)
print(routes.most_common())
print("open:", sum(n for r, n in routes.items() if r != "closed"), "of", len(ARTICLES))
```

```text
[('closed', 3), ('gold', 2), ('green', 2), ('diamond', 1), ('hybrid', 1), ('bronze', 1)]
open: 7 of 10
```

Real tools fill these booleans from metadata: journal lists, license fields of the publisher record, and repository searches by DOI.

## Worked example

> [!example] Finding the free copies of a real paper
> Target: Hirsch's h-index paper, *PNAS* 102(46):16569 (2005), cited in [[Bibliometrics]].
> 1. **PubMed record** → it links a PMC copy: PMC1283832.[^pmc]
> 2. **Preprint**: the paper is also on arXiv as `physics/0508025`, in several versions ([[Preprint]]).[^arxiv]
> 3. **Route**: at least green (repository copies in PMC and arXiv), whatever the status of the publisher page.
> 4. **Which to quote**: the PNAS version of record. The arXiv versions may differ from it; use them to read, then check page numbers and wording against the journal version.
>
> Estimating a prevalence from an invented sample: 280 OA articles out of 1,000 sampled.
> ```python
> from math import sqrt
>
>
> def proportion_ci(k: int, n: int, z: float = 1.96) -> tuple[float, float, float]:
>     """Estimate and normal-approximation 95 % interval of a proportion."""
>     p = k / n
>     half = z * sqrt(p * (1 - p) / n)
>     return round(p, 3), round(p - half, 3), round(p + half, 3)
>
>
> print(proportion_ci(280, 1000))
> ```
> ```text
> (0.28, 0.252, 0.308)
> ```
> A sample of 1,000 pins the share to within about ±3 percentage points.

## Common misconceptions

> [!warning] "Open access journals are not peer reviewed"
> OA describes who can read, not how papers are evaluated: gold and diamond journals run [[Peer Review]] like subscription journals. Predatory journals that skip review exist, and they are a problem of fee-based publishing, not of openness ([[Predatory Journal]]).

> [!warning] "Gold means the author paid"
> Diamond journals are gold journals with no fee for anyone.[^bosman] Gold describes where the free copy is, not who paid.

> [!warning] "Free to read means free to reuse"
> Bronze articles have no open license,[^piwowar] and PMC material stays under its rights holders' copyright: bulk download is allowed only for designated subsets.[^pmc] Check the license before reusing figures or mining text.

> [!warning] "OA papers are cited more because they are open"
> The 18 % difference is observational;[^piwowar] better papers may be opened more often. Only a randomized design could separate the effect of openness from that selection.

## Exercises

> [!question] Exercise 1 (L2)
> Classify: (a) an article in a subscription journal, free on the publisher site with a CC BY license; (b) the same journal, free to read with no license statement; (c) a paywalled article whose accepted manuscript is in PMC; (d) an article in an OA journal run by a university that charges no fees.

> [!success]- Solution
> (a) Hybrid. (b) Bronze: it can be closed again and reuse is unclear. (c) Green. (d) Diamond.[^piwowar][^bosman]

> [!question] Exercise 2 (L2)
> You have the DOI of a paywalled paper you need. List, in order, the legal routes to a free copy, and say what to check before quoting it.

> [!success]- Solution
> Publisher page; PubMed record and its PMC link;[^pubmed][^pmc] Europe PMC;[^epmc] preprint servers; an aggregator such as Unpaywall;[^piwowar] the authors. Before quoting, check which version you have (preprint, accepted manuscript, version of record) and quote the version of record when possible.

> [!question] Exercise 3 (L2, Python)
> Using `oa_status`, count how many of `ARTICLES` would be open if the publishers of all hybrid and bronze articles closed them (set `free_at_publisher` to `False` for those).

> [!success]- Solution
> ```python
> def after_closing(a: tuple) -> str:
>     if oa_status(*a) in ("hybrid", "bronze"):
>         a = (False,) + a[1:]
>     return oa_status(*a)
>
> print(Counter(after_closing(a) for a in ARTICLES).most_common())
> # [('closed', 4), ('green', 3), ('gold', 2), ('diamond', 1)]
> ```
> The hybrid article survives as green because a repository copy exists; the bronze one becomes closed. Repository copies make access durable.

> [!question] Exercise 4 (L3)
> A department wants to "publish only in high-APC gold journals because OA papers are cited 18 % more". Give two objections based on the evidence, and a cheaper route with the same access benefit.

> [!success]- Solution
> (1) The 18 % is observational and driven mainly by green and hybrid OA, not by gold;[^piwowar] (2) selection: authors may open their best work, so the difference is not caused by openness. Green self-archiving (accepted manuscript in a repository) or a diamond journal gives free access at no fee.[^bosman]

> [!question] Exercise 5 (L3, Python)
> With `proportion_ci`, compute the 95 % interval for an OA share of 28 % with samples of 1,000, 10,000 and 100,000 articles, and the sample size needed for a half-width of 1 percentage point.

> [!success]- Solution
> ```python
> for n in (1000, 10_000, 100_000):
>     print(n, proportion_ci(int(0.28 * n), n))
> print(round(1.96 ** 2 * 0.28 * 0.72 / 0.01 ** 2))
> ```
> ```text
> 1000 (0.28, 0.252, 0.308)
> 10000 (0.28, 0.271, 0.289)
> 100000 (0.28, 0.277, 0.283)
> 7745
> ```
> The half-width shrinks as $1/\sqrt{n}$; about 7,700 articles give ±1 point. Sampling error then becomes small compared with classification errors (missed repository copies), which no sample size removes.

## Mastery checklist

- [ ] 1 Recognized: I can name the gold, diamond, hybrid, bronze and green routes.
- [ ] 2 Understood: I can explain who pays in each route and why free to read is not free to reuse.
- [ ] 3 Practiced: I can classify an article and find a legal free copy from its DOI.
- [ ] 4 Applied: I built a reading list or text-mining corpus for a Lab project using only legally open, suitably licensed articles.
- [ ] 5 Explained: I can explain why the OA citation advantage is not causal and how APCs shape publishing incentives.

## References

[^piwowar]: [[Piwowar 2018 - The State of OA - A Large-Scale Analysis of the Prevalence and Impact of Open Access Articles]], *PeerJ* 6:e4375: route definitions, prevalence, citation analysis, Unpaywall data.
[^bosman]: [[Bosman 2021 - OA Diamond Journals Study - Part 1 - Findings]], definition and economy of diamond journals.
[^pmc]: [[PubMed Central]], overview pages: launch, size, embargoes, copyright and bulk-retrieval subsets.
[^pubmed]: [[PubMed]], About page: links to full text on publisher sites and PubMed Central.
[^epmc]: [[Europe PMC]], "Europe PMC in 2023": abstracts, full-text articles and preprints.
[^arxiv]: [[arXiv]], About page.
