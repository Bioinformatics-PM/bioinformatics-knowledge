---
aliases:
  - Citation Metrics
  - Journal Impact Factor
  - JIF
  - h-index
  - Hirsch Index
  - Bibliométrie
tags:
  - type/concept
  - domain/scientific-practice
  - domain/statistics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Reference Management]]"
  - "[[Measure of Central Tendency]]"
  - "[[Sorting]]"
related:
  - "[[Power Law]]"
  - "[[Peer Review]]"
  - "[[Open Access]]"
  - "[[Predatory Journal]]"
  - "[[Publication Bias]]"
  - "[[Literature Search]]"
  - "[[Big O Notation]]"
projects: []
sources:
  - "[[Hirsch 2005 - An Index to Quantify an Individual's Scientific Research Output]]"
  - "[[Garfield 2006 - The History and Meaning of the Journal Impact Factor]]"
  - "[[San Francisco Declaration on Research Assessment]]"
  - "[[Piwowar 2018 - The State of OA - A Large-Scale Analysis of the Prevalence and Impact of Open Access Articles]]"
---

# Bibliometrics

> [!abstract]
> Bibliometrics turns citations into numbers: a paper's citation count, a journal's impact factor (a two-year average of citations per article) and a researcher's h-index; each is easy to compute and easy to misread, which is why the DORA declaration warns against judging papers and people by journal metrics.

## Definition

**Bibliometrics** is the quantitative analysis of publications and their citations. Its three most common indicators:

- **Citation count** of a paper: how many later documents cite it, in a given database.
- **Journal impact factor (JIF)** of a journal for year $Y$: the citations received in year $Y$ by items it published in $Y-1$ and $Y-2$, divided by the number of substantive articles and reviews it published in those two years.[^garfield]
- **h-index** of a researcher: the largest $h$ such that $h$ of their papers have at least $h$ citations each, the others having no more than $h$ each.[^hirsch]

## Why it matters

- **You will be measured by them.** Hiring, promotion and funding committees use these numbers, and the San Francisco Declaration on Research Assessment (DORA) asks them not to use journal metrics as a surrogate for the quality of articles or scientists.[^dora] Knowing the limits lets you read your own numbers and argue for better assessment.
- **Choosing what to read and use.** A tool's citation count measures its adoption, not its accuracy; for that you need [[Benchmarking|benchmarks]] and your own [[Critical Appraisal]].
- **Citation data are data.** Citations form a directed graph ([[Literature Search#Advanced (L3)]]) with heavily skewed counts, a classic case for medians, ranks and [[Power Law|power-law]] thinking rather than means.

## Core (L2)

### The journal impact factor

Garfield first proposed the idea of an impact factor in 1955.[^garfield] It was created to help librarians decide which journals to buy, not to measure the quality of the research in an article.[^dora]

$$\mathrm{JIF}_Y = \frac{\text{citations in } Y \text{ to items published in } Y-1 \text{ and } Y-2}{\text{substantive articles and reviews published in } Y-1 \text{ and } Y-2}$$

> [!tip] In plain words
> It is close to an average: how many times, in one year, an article from the two previous years is cited. A few very cited articles can pull it up, so it says little about any single article.

Example (invented): 200 articles and reviews in 2023-2024, cited 600 times in 2025, give $\mathrm{JIF}_{2025} = 3.0$.

### The h-index

![[h-index-rank-citation-plot.svg]]

Rank papers from most to least cited. The h-index is the last rank $r$ at which the paper still has at least $r$ citations: the side of the largest square that fits under the bars. For one person, $h$ is expected to grow roughly linearly with time, so Hirsch proposed the slope $m$ ($h$ divided by the years since the first paper) to compare researchers of different seniority.[^hirsch]

### DORA

DORA's general recommendation: **do not use journal-based metrics, such as journal impact factors, as a surrogate measure of the quality of individual research articles, to assess an individual scientist's contributions, or in hiring, promotion or funding decisions.**[^dora] The reasons it lists against the JIF:[^dora]

| Limitation | Consequence |
|---|---|
| Citation distributions within journals are highly skewed | the average is driven by a few papers; most papers are cited less than the JIF |
| Its properties are field-specific, mixing article types such as research papers and reviews | values cannot be compared across fields or article types |
| It can be manipulated by editorial policy | a target invites gaming |
| Its data are neither transparent nor openly available | the number cannot be checked by those it judges |

## Advanced (L3)

- **Skew makes the mean misleading.** In the invented journal below, one paper with 145 citations lifts the JIF to 12 while the median paper has 3 citations and 17 of 20 papers sit below the JIF. Summarize citation distributions with medians and percentiles ([[Measure of Central Tendency]]); heavy-tailed distributions are the subject of [[Power Law]].
- **What the h-index ignores.** Citations of the top $h$ papers beyond $h$ and the papers with fewer than $h$ citations do not move it: one landmark paper counts like any paper with $h$ citations. It also ignores author order and share of contribution.
- **What it depends on.** Career length (linear growth, hence $m$),[^hirsch] the field's citation habits and the database that supplies the counts: the same person can have different $h$ values in different databases. Self-citation inflates it at low cost.
- **The numerator trick.** The JIF counts citations to *all* items in the numerator but only "substantive" articles and reviews in the denominator,[^garfield] so citations to editorials and letters raise it for free (Exercise 2).
- **Normalization.** Fair comparison divides a paper's citations by the average of papers of the same field, year and type; even then, citations measure attention, not truth. Open-access status alone is associated with more citations, an observational difference that is not a quality signal ([[Open Access]]).[^piwowar]

## Mathematical representation

Let a researcher have $N_p$ papers with citation counts sorted in decreasing order, $c_{(1)} \ge c_{(2)} \ge \dots \ge c_{(N_p)}$. Then

$$h = \max\{\, r \in \{0, \dots, N_p\} : c_{(r)} \ge r \,\}, \qquad c_{(0)} := \infty.$$

> [!tip] In plain words
> Sort the papers from most to least cited and go down the list as long as the citations are at least equal to the rank. With counts of 10, 8, 5, 4 and 1, the fourth paper still passes, the fifth does not: $h = 4$.

Consequences: $0 \le h \le N_p$; since each of the top $h$ papers has at least $h$ citations, the total satisfies $C = \sum_r c_{(r)} \ge h^2$, i.e. $h \le \sqrt{C}$. Hirsch's growth model $h(n) \approx m\,n$ after $n$ years defines $m = h/n$.[^hirsch]

For a journal with $A$ citable items in the two previous years, receiving $C_A$ citations, plus $C_O$ citations to other items (editorials, letters), $\mathrm{JIF} = (C_A + C_O)/A$. With citation counts $x_1, \dots, x_A$ of the citable items, $\mathrm{JIF} \ge \bar{x}$, and for a right-skewed distribution the mean $\bar{x}$ typically already exceeds the median.

## Computational representation

Sorting gives the h-index in $O(n \log n)$ ([[Sorting]], [[Big O Notation]]):

```python
def h_index(citations: list[int]) -> int:
    """Largest h such that h papers have at least h citations each."""
    ranked = sorted(citations, reverse=True)
    h = 0
    while h < len(ranked) and ranked[h] >= h + 1:
        h += 1
    return h


# Invented citation counts of one researcher's 11 papers.
PAPERS = [3, 25, 0, 7, 12, 1, 6, 18, 2, 9, 4]
print(sorted(PAPERS, reverse=True))
print("h =", h_index(PAPERS), "| total =", sum(PAPERS), "| h^2 <= total:", h_index(PAPERS) ** 2 <= sum(PAPERS))
print(h_index([]), h_index([0, 0]), h_index([100]), h_index([5, 5, 5, 5, 5]))
```

```text
[25, 18, 12, 9, 7, 6, 4, 3, 2, 1, 0]
h = 6 | total = 87 | h^2 <= total: True
0 0 1 5
```

The impact factor, and why its mean misleads, on an invented journal:

```python
from statistics import mean, median


def impact_factor(citations_to_prev2: int, citable_prev2: int) -> float:
    """Citations in year Y to items of Y-1 and Y-2, over citable items of Y-1 and Y-2."""
    return citations_to_prev2 / citable_prev2


# Invented journal: citations received in 2025 by each of its 2023-2024 research papers.
JOURNAL = [0, 0, 1, 1, 1, 2, 2, 2, 3, 3, 3, 4, 4, 5, 6, 7, 9, 12, 30, 145]
jif = impact_factor(sum(JOURNAL), len(JOURNAL))
print(f"JIF = {jif:.2f}, median = {median(JOURNAL)}, "
      f"papers below the JIF: {sum(c < jif for c in JOURNAL)} of {len(JOURNAL)}")
print(f"without the top paper: mean = {mean(JOURNAL[:-1]):.2f}")
```

```text
JIF = 12.00, median = 3.0, papers below the JIF: 17 of 20
without the top paper: mean = 5.00
```

One paper out of twenty more than doubles the journal's number. Publishing in this journal says almost nothing about how a given paper will be cited.

## Worked example

> [!example] Two invented researchers
> Researcher A: 5 papers cited 1000, 4, 3, 2, 1 times. Researcher B: 10 papers cited 15, 14, 12, 11, 10, 9, 8, 8, 7, 6 times.
> ```python
> for name, c in (("A", [1000, 4, 3, 2, 1]), ("B", [15, 14, 12, 11, 10, 9, 8, 8, 7, 6])):
>     print(name, "papers", len(c), "total", sum(c), "h", h_index(c))
> ```
> ```text
> A papers 5 total 1010 h 3
> B papers 10 total 100 h 8
> ```
> 1. **A**: ranked 1000, 4, 3, 2, 1. Rank 3 has 3 citations, rank 4 only 2: $h = 3$. The landmark paper counts like a paper with 3 citations.
> 2. **B**: rank 8 has 8 citations, rank 9 only 7: $h = 8$, with a tenth of A's citations.
> 3. **Bound check**: $3^2 = 9 \le 1010$ and $8^2 = 64 \le 100$.
> 4. **Reading**: the h-index rewards steady output and is blind to a single major contribution; the total rewards one hit. Neither says which work is better: that takes reading it.

## Common misconceptions

> [!warning] "A paper in a high-impact-factor journal is a highly cited, high-quality paper"
> Within a journal, citations are highly skewed, so most papers get fewer citations than the JIF; DORA rejects the JIF as a surrogate for the quality of individual articles.[^dora]

> [!warning] "The h-index compares any two scientists"
> It grows with career length[^hirsch] and depends on the field and on the citation database. Compare like with like, or not at all.

> [!warning] "More citations means more correct"
> Citations count attention, including critical citations and citations of work later refuted. Correctness is judged by the evidence ([[Critical Appraisal]]), not by popularity.

> [!warning] "The JIF is a simple average over the journal's papers"
> Its numerator counts citations to all items, its denominator only substantive articles and reviews,[^garfield] so it is not the mean of any list of papers.

## Exercises

> [!question] Exercise 1 (L2)
> Compute by hand the h-index and the total citations for the lists 10, 8, 5, 4, 3 and 25, 8, 5, 3, 3. Which researcher "wins" on each indicator?

> [!success]- Solution
> First list: rank 4 has 4 citations, rank 5 has 3: $h = 4$, total 30. Second: rank 3 has 5 citations, rank 4 has 3: $h = 3$, total 44. The second wins on total citations, the first on $h$: extra citations to the top paper cannot raise $h$, what matters is the depth of the list.

> [!question] Exercise 2 (L2)
> A journal published 200 articles and reviews in 2023-2024, which received 600 citations in 2025. Its 2023-2024 editorials received another 90 citations. Compute the JIF with and without counting those 90 citations. What does this reveal?

> [!success]- Solution
> $600/200 = 3.00$; with editorials, $690/200 = 3.45$. Citations to items that are not in the denominator raise the JIF by 15 % here,[^garfield] one of the ways editorial policy can manipulate it.[^dora]
> ```python
> print(round(impact_factor(600, 200), 2), round(impact_factor(600 + 90, 200), 2))
> # 3.0 3.45
> ```

> [!question] Exercise 3 (L2, Python)
> Use `h_index` on `[6, 6, 6, 6, 6, 6]`, `[1] * 50` and `[50]`. Explain each value with the rank picture.

> [!success]- Solution
> ```python
> print(h_index([6] * 6), h_index([1] * 50), h_index([50]))
> # 6 1 1
> ```
> Six papers with 6 citations fill a $6 \times 6$ square exactly. Fifty papers with 1 citation give $h = 1$: rank 2 has only 1 citation. One paper with 50 citations gives $h = 1$, since $h \le N_p$.

> [!question] Exercise 4 (L3, Python)
> Sorting is not needed: since $h \le n$, counts above $n$ can be capped at $n$. Write an $O(n)$ h-index with buckets and check it against `h_index` on random inputs.

> [!success]- Solution
> ```python
> import random
>
>
> def h_index_counting(citations: list[int]) -> int:
>     """O(n): bucket papers by min(citations, n), then scan from the top."""
>     n = len(citations)
>     buckets = [0] * (n + 1)
>     for c in citations:
>         buckets[min(c, n)] += 1
>     at_least = 0
>     for h in range(n, -1, -1):
>         at_least += buckets[h]
>         if at_least >= h:
>             return h
>     return 0
>
>
> rng = random.Random(1)
> tests = [[rng.randint(0, 50) for _ in range(rng.randint(0, 30))] for _ in range(1000)]
> print(all(h_index(t) == h_index_counting(t) for t in tests), h_index_counting(PAPERS))
> # True 6
> ```
> `at_least` is the number of papers with at least `h` citations; the first `h` from the top where it reaches `h` is the answer. This is counting sort's idea ([[Sorting]]).

> [!question] Exercise 5 (L3)
> A hiring committee ranks candidates by the mean JIF of the journals they published in. Using DORA, give three objections and propose an assessment that follows its recommendation.

> [!success]- Solution
> (1) The JIF describes a journal, not an article: skewed distributions mean a candidate's papers may be cited far less, or more, than their journal's average; (2) JIFs are field-specific, so candidates from different fields are not comparable; (3) the JIF can be gamed and its data are not open.[^dora] Instead, assess research on its own merits:[^dora] ask each candidate for a few key outputs (papers, software, datasets) with a statement of their contribution, and have experts read them, as in [[Peer Review]].

> [!question] Exercise 6 (L3, Python)
> Simulate 10,000 papers with log-normal citation counts (`int(rng.lognormvariate(1.5, 1.2))`, seed 42). Report mean, median, the fraction of papers below the mean, and the share of all citations going to the top 10 % of papers.

> [!success]- Solution
> ```python
> rng = random.Random(42)
> cites = [int(rng.lognormvariate(1.5, 1.2)) for _ in range(10_000)]
> m = mean(cites)
> print(f"mean {m:.2f}, median {median(cites)}, below mean: {sum(c < m for c in cites) / len(cites):.2f}")
> top = sorted(cites, reverse=True)[: len(cites) // 10]
> print(f"share of citations in the top 10 % of papers: {sum(top) / sum(cites):.2f}")
> ```
> ```text
> mean 8.87, median 4.0, below mean: 0.72
> share of citations in the top 10 % of papers: 0.50
> ```
> In this toy model, 72 % of papers are below average and a tenth of the papers collect half of the citations: the mean is a poor summary, which is DORA's first objection to the JIF.[^dora]

## Mastery checklist

- [ ] 1 Recognized: I can define citation count, journal impact factor and h-index.
- [ ] 2 Understood: I can explain the JIF formula, the h-index rank picture, and DORA's general recommendation and reasons.
- [ ] 3 Practiced: I can compute an h-index in $O(n \log n)$ and $O(n)$, a JIF by hand, and show the effect of skew on the mean.
- [ ] 4 Applied: I chose a tool for a Lab project on benchmarks and appraisal, and can explain why its citation count was not my criterion.
- [ ] 5 Explained: I can argue, with DORA, why journal metrics should not judge individual papers or scientists, and what to use instead.

## References

[^hirsch]: [[Hirsch 2005 - An Index to Quantify an Individual's Scientific Research Output]], *PNAS* 102(46):16569-16572: definition and time dependence.
[^garfield]: [[Garfield 2006 - The History and Meaning of the Journal Impact Factor]], *JAMA* 295(1):90-93: history and calculation.
[^dora]: [[San Francisco Declaration on Research Assessment]], general recommendation and limitations of the journal impact factor.
[^piwowar]: [[Piwowar 2018 - The State of OA - A Large-Scale Analysis of the Prevalence and Impact of Open Access Articles]], citation analysis of OA articles.
