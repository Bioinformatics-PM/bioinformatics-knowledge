---
aliases:
  - Predatory Publisher
  - Predatory Publishing
  - Predatory Open Access
  - Revue prédatrice
tags:
  - type/concept
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Primary Literature]]"
  - "[[Literature Search]]"
  - "[[Peer Review]]"
  - "[[Open Access]]"
related:
  - "[[Bibliometrics]]"
  - "[[Preprint]]"
  - "[[Critical Appraisal]]"
  - "[[Research Misconduct]]"
  - "[[Bayes' Theorem]]"
  - "[[Sensitivity and Specificity]]"
projects: []
sources:
  - "[[Grudniewicz 2019 - Predatory Journals - No Definition, No Defence]]"
  - "[[Shen 2015 - Predatory Open Access - A Longitudinal Study of Article Volumes and Market Characteristics]]"
  - "[[Coursera Stanford - Writing in the Sciences]]"
---

# Predatory Journal

> [!abstract]
> A predatory journal looks like a scientific journal and takes the author's fee, but puts its own income before scholarship: it misleads about what it is, skips the editorial work it promises and recruits authors by mass email.

## Definition

A 2019 consensus of scholars and publishers from ten countries defined **predatory journals and publishers** as entities that prioritize self-interest at the expense of scholarship and are characterized by false or misleading information, deviation from best editorial and publication practices, a lack of transparency, and/or aggressive and indiscriminate solicitation.[^grud] The typical case is an open-access journal that charges authors a publication fee and publishes fast, with little or no real [[Peer Review]].[^shen][^sciwrite]

## Why it matters

- **As an author.** Your fee buys no review, and the venue tells every later reader and evaluator that nobody checked the work. Choosing a journal is part of the publication module of [[Coursera Stanford - Writing in the Sciences|Writing in the Sciences]].[^sciwrite]
- **As a reader.** A broad search ([[Literature Search]]) can return predatory articles next to reviewed ones. A method, a benchmark or a gene-disease association you build a pipeline on must come from a venue where someone checked it, or be checked by you ([[Critical Appraisal]]).
- **Scale.** Shen and Björk estimated that such journals went from about 53,000 articles in 2010 to about 420,000 in 2014, published by around 8,000 active journals.[^shen]

## Core (L2)

### The business model

Many [[Open Access|open-access]] journals are paid by authors through an article processing charge (APC) instead of by readers' subscriptions. A legitimate journal spends that money on editing, review and archiving; a predatory one keeps the fee and skips the work. In the 2010-2014 sample the average APC was 178 USD and articles were typically published 2 to 3 months after submission.[^shen] Authors were concentrated geographically: Asia and Africa contributed three quarters of them.[^shen] The label itself is debated: Shen and Björk would have preferred "open access journals with questionable marketing and peer review practices".[^shen]

### The four traits as a checklist

The definition is useful because each trait can be checked from outside, before you submit or cite.[^grud]

| Trait | What you check | Example of a failed check (invented) |
|---|---|---|
| False or misleading information | claimed indexing, metrics, editors, address | claims to be in PubMed, but a search of its title finds nothing |
| Deviation from best editorial and publication practices | stated review process, scope, timing, corrections | "peer review in 72 hours", a scope covering all of science |
| Lack of transparency | fees, owner, review policy visible before submission | the fee appears only in the acceptance letter |
| Aggressive and indiscriminate solicitation | how it contacts you | a flattering email inviting a paper outside your field |

```mermaid
flowchart TD
    J["Unknown journal<br/>(to submit to, or to cite)"] --> A{"Claims verifiable?<br/>indexing, metrics, editors"}
    A -- no --> R["Red flag: misleading information"]
    A -- yes --> B{"Fees and review policy<br/>public before submission?"}
    B -- no --> R2["Red flag: lack of transparency"]
    B -- yes --> C{"Review timing and scope<br/>plausible?"}
    C -- no --> R3["Red flag: editorial practice"]
    C -- yes --> D["No red flag: judge the paper itself<br/>(Critical Appraisal)"]
    R --> T["Do not submit;<br/>cite only as unreviewed work"]
    R2 --> T
    R3 --> T
```

### What the definition leaves out

Peer review quality is not one of the four traits, although missing review is the core of the problem. Seen from outside, review is invisible: a definition built on observable conduct can be applied consistently, one built on review quality cannot. Two consequences follow. A journal is not predatory because it is new, small, open access or rarely cited; and a legitimate journal can still run a weak review ([[Peer Review]]). "Predatory" is a judgment about conduct, not about prestige ([[Bibliometrics]]).

## Advanced (L3)

**Lists are judgments.** Shen and Björk sampled 613 journals from Beall's lists of suspected predatory publishers and journals, compiled by one librarian, and present their totals as a rough estimate.[^shen] A list can include a merely young journal or miss a new predatory one: use it to raise a question, never as the verdict.

**Why a definition matters.** Funders, institutions and indexers can only exclude venues consistently if they share criteria; the 2019 consensus was built for that purpose, through a three-round modified Delphi survey and a meeting of 43 participants.[^grud]

## Mathematical representation

A red flag behaves like a diagnostic test ([[Sensitivity and Specificity]]). Let $P$ be the event "the journal is predatory", $F$ "the flag is observed", $\pi = \Pr(P)$ the prior, $s = \Pr(F \mid P)$ the sensitivity and $f = \Pr(F \mid \bar P)$ the false-positive rate. By [[Bayes' Theorem]]:

$$\Pr(P \mid F) = \frac{s\,\pi}{s\,\pi + f\,(1 - \pi)}.$$

> [!tip] In plain words
> Of the journals that show the flag, what share is predatory? If 10 % of journals are, 90 % of those show the flag and so do 20 % of the others, the answer is 33 %: two flagged journals in three are not predatory.

In odds form, each flag multiplies the prior odds by its likelihood ratio $s/f$; two flags multiply the odds by the product of their ratios only if they are conditionally independent, which real flags rarely are.

**Growth.** A quantity going from $N_0$ to $N_T$ in $T$ years at a constant yearly rate $g$ satisfies $N_T = N_0 (1 + g)^T$, so $g = (N_T / N_0)^{1/T} - 1$.

## Computational representation

A checklist is a mapping from traits to pass/fail; the Bayes update makes explicit how much one flag should move your belief. All flag statistics below are invented.

```python
TRAITS = {  # the four traits of the consensus definition, as yes/no checks
    "misleading": "false or misleading information",
    "practice": "deviation from best editorial and publication practices",
    "opaque": "lack of transparency",
    "solicitation": "aggressive and indiscriminate solicitation",
}

def traits_present(checks: dict[str, bool]) -> list[str]:
    """Return the consensus traits for which a check failed."""
    return [TRAITS[k] for k, failed in checks.items() if failed]

def posterior(prior: float, sensitivity: float, false_positive_rate: float) -> float:
    """P(predatory | red flag) by Bayes' theorem."""
    p_flag = sensitivity * prior + false_positive_rate * (1 - prior)
    return sensitivity * prior / p_flag

def annual_growth(n_start: float, n_end: float, years: int) -> float:
    """Constant yearly growth rate g such that n_start * (1 + g) ** years = n_end."""
    return (n_end / n_start) ** (1 / years) - 1

# An invented journal: the result of checking its website and its email
checks = {"misleading": True, "practice": True, "opaque": False, "solicitation": True}
print(traits_present(checks))

# Invented flag statistics: 90 % of predatory and 5 % of legitimate journals send such emails
p1 = posterior(prior=0.10, sensitivity=0.90, false_positive_rate=0.05)
p2 = posterior(prior=p1, sensitivity=0.80, false_positive_rate=0.10)  # second flag, assumed independent
print(round(p1, 3), round(p2, 3))

# Shen and Bjork's estimates: 53,000 articles in 2010, 420,000 in 2014
print(round(420_000 / 53_000, 2), round(annual_growth(53_000, 420_000, 4), 3))
```

Output:

```text
['false or misleading information', 'deviation from best editorial and publication practices', 'aggressive and indiscriminate solicitation']
0.667 0.941
7.92 0.678
```

## Worked example

> [!example] An invitation email (invented)
> "Dear Esteemed Researcher, we read your outstanding paper on RNA-seq normalization and invite you to submit to the *Journal of Imaginary Genomics*, indexed in PubMed, impact factor 4.8. Fast track: peer review in 72 hours. Deadline Friday."
>
> 1. **Solicitation.** Unsolicited, flattering, generic, with a deadline: trait 4.
> 2. **Claims.** Search the journal title in PubMed ([[Literature Search]]) and check the metric with the provider that publishes it ([[Bibliometrics]]). If either check fails: trait 1.
> 3. **Practice.** Finding two reviewers, letting them read and returning their reports takes far more than 72 hours ([[Peer Review]]): trait 2.
> 4. **Transparency.** Look for the fee and the review policy on the website before submitting: if absent, trait 3.
> 5. **Belief.** With the invented numbers of the code, a 10 % prior for an unknown journal becomes 67 % after the email and 94 % after a second, independent flag.
>
> Verdict: do not submit. If one of its articles matters to you, read it as unreviewed work.

## Common misconceptions

> [!warning] "Open-access journals are predatory"
> Charging authors instead of readers is a legitimate model ([[Open Access]]). Predatory journals exploit it; most open-access journals do not.[^shen]

> [!warning] "An ISSN, DOIs and an impact factor on the website prove it is a real journal"
> Identifiers identify; they certify nothing about review. Misleading claims about indexing and metrics are one of the defining traits.[^grud]

> [!warning] "If a journal is not on a list, it is safe"
> Lists are one person's or one organization's judgment and lag behind new titles; even the best-known study of the market calls its numbers a rough estimate.[^shen] Check the four traits yourself.

> [!warning] "Only careless authors are harmed"
> Readers and tools are too: an unchecked claim that gets cited, or copied into a database annotation, travels as if it had been reviewed.

## Exercises

> [!question] Exercise 1 (L2)
> An invented journal is three years old, open access, charges 900 USD, is based abroad, lists an editorial board whose members' own pages do not mention it, and states "acceptance within one week". Which facts are evidence of predatory conduct, and under which trait?

> [!success]- Solution
> Evidence: the board that its members do not acknowledge (misleading information) and acceptance within a week (deviation from editorial practice). Not evidence: age, open access, the fee as such (if it is stated openly), and the country. The definition judges conduct, not features.[^grud]

> [!question] Exercise 2 (L2)
> From Shen and Björk's estimates (53,000 articles in 2010, 420,000 in 2014, about 8,000 active journals in 2014), compute the growth factor, the constant yearly growth rate and the mean number of articles per journal in 2014.

> [!success]- Solution
> Factor $420{,}000 / 53{,}000 = 7.92$. Rate $g = 7.92^{1/4} - 1 = 0.678$, about 68 % per year (code above). Mean $420{,}000 / 8{,}000 = 52.5$ articles per journal: many journals are small, so the volume comes from their number.[^shen]

> [!question] Exercise 3 (L2, Python)
> With `posterior` from the code above and the invented flag statistics (sensitivity 0.90, false-positive rate 0.05), compute the posterior for priors 0.01, 0.10 and 0.50. What does this say about judging a journal on one email?

> [!success]- Solution
> ```python
> for prior in (0.01, 0.10, 0.50):
>     print(prior, round(posterior(prior, 0.90, 0.05), 3))
> # 0.01 0.154
> # 0.1 0.667
> # 0.5 0.947
> ```
>
> The same flag means very different things depending on the prior: for a journal that is a priori unlikely to be predatory, one email leaves it more likely legitimate (15 %). Check several independent traits before concluding.

> [!question] Exercise 4 (L3)
> A variant-disease association that your annotation pipeline would use is published only in a journal you judge predatory. What do you do?

> [!success]- Solution
> Treat the article as unreviewed, like a [[Preprint]]. Appraise it yourself: design, sample size, statistics, whether the data are available ([[Critical Appraisal]]). Look for independent support: a replication, or a curated database entry with its own review criteria. Do not encode it as established evidence; if you must cite it, say that it is unreplicated and why.

> [!question] Exercise 5 (L3)
> The consensus definition does not include "poor peer review". Argue for and against that choice.

> [!success]- Solution
> For: review is confidential and invisible to outsiders, so a criterion based on it could not be applied consistently; observable conduct can.[^grud] Against: missing review is the actual harm, and a journal that is transparent and polite but accepts everything would pass three traits. In practice the deviation from editorial practice (implausible timing, no rejection) is the observable proxy for missing review.

## Mastery checklist

- [ ] 1 Recognized: I can define a predatory journal and name its four traits.
- [ ] 2 Understood: I can explain the business model and why open access, a fee or a young journal are not, by themselves, evidence.
- [ ] 3 Practiced: I can check an unknown journal's claims (indexing, metrics, board, fees, timing) in ten minutes.
- [ ] 4 Applied: I check the venue of every paper my Lab project relies on, and flag unreviewed sources in the references.
- [ ] 5 Explained: I can teach why "predatory" is a judgment about conduct, the limits of blacklists, and how to treat a result found only in such a journal.

## References

[^grud]: [[Grudniewicz 2019 - Predatory Journals - No Definition, No Defence]], *Nature* 576:210-212: consensus definition and Delphi process.
[^shen]: [[Shen 2015 - Predatory Open Access - A Longitudinal Study of Article Volumes and Market Characteristics]], *BMC Medicine* 13:230: sample of Beall's lists, article volumes 2010-2014, fees, publication delay, author geography, terminology.
[^sciwrite]: [[Coursera Stanford - Writing in the Sciences]], module "Publication" (predatory journals).
