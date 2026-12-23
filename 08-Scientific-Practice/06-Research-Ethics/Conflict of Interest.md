---
aliases:
  - Competing Interest
  - COI
  - Declaration of Interests
  - Disclosure of Interests
  - Conflit d'intérêts
  - Lien d'intérêts
tags:
  - type/concept
  - domain/scientific-practice
  - domain/industry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Research Integrity]]"
  - "[[Authorship]]"
  - "[[Scientific Paper]]"
related:
  - "[[Peer Review]]"
  - "[[Publication Bias]]"
  - "[[Confirmation Bias]]"
  - "[[Bioinformatics Tool Benchmarking]]"
  - "[[Clinical Trial]]"
  - "[[Patent]]"
  - "[[Pharmaceutical Industry]]"
  - "[[Confidence Interval]]"
projects: []
sources:
  - "[[ICMJE Recommendations]]"
  - "[[Lundh 2017 - Industry Sponsorship and Research Outcome]]"
  - "[[ALLEA European Code of Conduct for Research Integrity]]"
  - "[[On Being a Scientist (National Academies)]]"
  - "[[Office Français de l'Intégrité Scientifique]]"
---

# Conflict of Interest

> [!abstract]
> A conflict of interest is a situation in which a secondary interest, such as money, a company, a rivalry or a pet theory, could sway a judgment that should serve the validity of the research; having one is common, hiding it is the problem, and declaring it lets others weigh the work.

## Definition

In the ICMJE definition, a **conflict of interest** exists when professional judgment concerning a primary interest (such as patients' welfare or the validity of research) may be influenced by a secondary interest (such as financial gain). Perceived conflicts matter as much as actual ones, because they affect trust in the same way.[^icmje] The relationships to consider are **financial** (employment, consultancy, shares, honoraria, patents, grants) and **non-financial** (personal relationships or rivalries, academic competition, intellectual commitments).[^icmje]

## Why it matters

- **Bioinformaticians have stakes in tools.** A developer who benchmarks their own method, founds a company selling an analysis service, or holds a patent on a scoring method has a secondary interest in the result.
- **Reviewers are competitors.** In a small field, the expert asked to review a new aligner may maintain the main rival aligner ([[Peer Review]]).
- **Industry is a normal partner.** Sequencing vendors, pharmaceutical companies and biotech start-ups fund and employ bioinformaticians ([[Pharmaceutical Industry]], [[Patent]]); the relationship is legitimate when it is declared and managed.
- **Funding is associated with conclusions.** Industry-sponsored drug and device studies more often reach favourable conclusions than independent ones.[^lundh]

## Core (L2)

### A situation, not a wrongdoing

Having a conflict of interest is not misconduct: almost every active researcher has some. What breaches integrity is hiding it, or letting it decide the work. The European code counts allowing funders or sponsors to compromise the independence of research or the reporting of its results among unacceptable practices,[^allea] and competing interests are a standard topic of responsible conduct.[^obas]

### Financial and non-financial

| Kind | Examples for a bioinformatician |
|---|---|
| Financial | Salary or consultancy from a company whose product is evaluated; shares or stock options in a start-up; a patent or licence income on the method; speaker fees; a grant from a company with an interest in the result |
| Non-financial | Developer of one of the tools in your benchmark; personal relationship with an author you review; rivalry with a competing group; strong public commitment to a hypothesis; membership of an advocacy group on the topic |

### Who declares, where

| Role | What to do |
|---|---|
| Author | Complete the journal's disclosure form (the ICMJE Disclosure Form in member journals) and publish a competing-interests statement[^icmje] |
| Reviewer | Tell the editor about any relationship that could bias the review; decline if the potential for bias is real[^icmje] |
| Editor | Recuse from decisions on manuscripts where they have a conflict[^icmje] |
| Integrity officer | Withdraw from a case involving a conflict (in France, OFIS recommendations on the withdrawal of integrity officers)[^ofis] |

```mermaid
flowchart TD
    A["A relationship or interest"] --> B{"Could the work, or my<br/>judgment about it, affect it?"}
    B -->|"no"| C["Nothing to declare"]
    B -->|"yes, or a reader<br/>might think so"| D["Declare it"]
    D --> E{"Am I deciding on something<br/>in which I have a direct stake?<br/>(reviewing, editing, evaluating)"}
    E -->|"yes"| F["Recuse: decline the review<br/>or the decision"]
    E -->|"no"| G["Declare, and protect the<br/>analysis (preregistration,<br/>independent check)"]
```

The middle branch follows from the definition: perception counts,[^icmje] so the test is not "am I biased?" (people cannot see their own bias, see [[Confirmation Bias]]) but "would a reasonable reader want to know?".

### The evidence

A Cochrane methodology review found that industry-sponsored drug and device studies more often had favourable overall conclusions than non-industry studies (risk ratio 1.34, 95 % CI 1.19 to 1.51, 29 papers), and showed less agreement between their results and their conclusions (risk ratio 0.83, 95 % CI 0.70 to 0.98, 6 papers). Standard risk-of-bias assessments did not explain the difference.[^lundh] Disclosure is therefore information that readers need, not a formality.

## Advanced (L3)

- **Disclosure is not a cure.** Declaring an interest lets readers weigh the work but does not remove the bias; since the bias was not captured by usual risk-of-bias domains,[^lundh] stronger tools are used: independent data analysis, preregistered protocols ([[Preregistration]]), publication of all results whatever their direction ([[Publication Bias]]), recusal and divestment.
- **Intellectual conflicts in methods research.** A method paper in which the authors' tool wins is the norm, partly through honest familiarity (the developers tune their own tool best) and partly through choices of datasets and metrics. Neutral benchmarks run by groups with no tool in the comparison remove this conflict by design ([[Bioinformatics Tool Benchmarking]]).
- **Institutional conflicts.** Universities hold patents and shares in spin-offs too, so the institution itself can have an interest in a result; integrity procedures must then be independent of the institution's commercial side ([[Intellectual Property]]).

## Mathematical representation

Studies compare the proportion of favourable conclusions $p_1 = a/n_1$ among $n_1$ sponsored studies with $p_2 = c/n_2$ among $n_2$ independent ones. The **risk ratio** is

$$
\mathrm{RR} = \frac{p_1}{p_2} = \frac{a / n_1}{c / n_2}.
$$

> [!tip] In plain words
> Divide one proportion by the other. If 60 of 80 sponsored studies are favorable (75 %) and 50 of 100 independent ones (50 %), the ratio is 1.5: favorable conclusions are 1.5 times as frequent among the sponsored studies.

Its sampling distribution is skewed, so the confidence interval is built on the log scale. By the delta method, $\operatorname{Var}(\ln \hat p) \approx \frac{1 - p}{n p}$ for a binomial proportion, hence

$$
\operatorname{SE}(\ln \widehat{\mathrm{RR}}) = \sqrt{\frac{1}{a} - \frac{1}{n_1} + \frac{1}{c} - \frac{1}{n_2}}, \qquad
\mathrm{CI}_{95\%} = \widehat{\mathrm{RR}} \times e^{\pm 1.96\,\mathrm{SE}}.
$$

> [!tip] In plain words
> Few favorable studies make $1/a$ or $1/c$ large and the interval wide. The limits come from dividing and multiplying, not from subtracting and adding: a ratio of 2 with a factor of 1.5 gives an interval from 1.33 to 3.

$\mathrm{RR} = 1$ means no association; an interval that excludes 1 is evidence of an association at the 5 % level ([[Confidence Interval]]).

## Computational representation

The risk ratio and its interval, on invented counts:

```python
import math

def risk_ratio(a: int, n1: int, c: int, n2: int, z: float = 1.96) -> tuple[float, float, float]:
    """Risk ratio (a/n1)/(c/n2) with a confidence interval computed on the log scale."""
    rr = (a / n1) / (c / n2)
    se = math.sqrt(1 / a - 1 / n1 + 1 / c - 1 / n2)
    return rr, rr * math.exp(-z * se), rr * math.exp(z * se)

# Invented: trials with a favourable conclusion, industry-funded (84/120) vs independent (52/100).
print([round(v, 2) for v in risk_ratio(84, 120, 52, 100)])
```

```text
[1.35, 1.08, 1.68]
```

A disclosure can be checked like any other record: list the relationships, then compare with what the draft declares.

```python
# Invented relationships of one author over the reporting period, and what the draft declares.
relationships = {
    "co-founder and shareholder, Helix Analytics": "financial",
    "paid consultancy, a sequencing-kit vendor": "financial",
    "pending patent on the scoring method": "financial",
    "spouse employed by a competing tool vendor": "non-financial",
    "developer of one of the benchmarked tools": "non-financial",
}
declared = {"co-founder and shareholder, Helix Analytics"}
for item in sorted(set(relationships) - declared):
    print(f"undeclared ({relationships[item]}): {item}")
```

```text
undeclared (non-financial): developer of one of the benchmarked tools
undeclared (financial): paid consultancy, a sequencing-kit vendor
undeclared (financial): pending patent on the scoring method
undeclared (non-financial): spouse employed by a competing tool vendor
```

## Worked example

> [!example] A start-up founder writes a benchmark (invented case)
> Dr. K co-founded Helix Analytics (invented), which sells a variant-prioritization service built on her tool. She writes a paper benchmarking five prioritization tools, including hers, and is invited to review a competitor's paper.
>
> 1. **Identify.** Financial: shares and role in Helix, the pending patent, consultancy fees. Non-financial: developer of one benchmarked tool.
> 2. **Declare.** All of them go in the disclosure form and the competing-interests statement of the benchmark paper, not only the shares.
> 3. **Protect the analysis.** Fix datasets and metrics before running the tools, run every tool with its developers' recommended settings, and publish code and results so that anyone can rerun them ([[Bioinformatics Tool Benchmarking]]); ideally, a co-author without a tool in the comparison runs the analysis.
> 4. **Recuse.** She declines to review the competitor's paper and tells the editor why: she would be judging a direct rival of her company.

## Common misconceptions

> [!warning] "A conflict of interest means the work is biased or dishonest"
> It is a risk, not a verdict. Declared conflicts are normal; the breach is concealment or letting the interest decide.[^allea]

> [!warning] "Only money counts"
> Rivalries, personal relationships and intellectual commitments are conflicts too.[^icmje]

> [!warning] "I know I am not influenced, so I need not declare"
> Perceived conflicts matter as much as actual ones,[^icmje] and nobody can audit their own bias.

> [!warning] "Once declared, the problem is solved"
> Disclosure informs; it does not remove bias, which persisted in sponsored studies beyond what risk-of-bias tools detected.[^lundh] Recusal, independent analysis and preregistration do more.

## Exercises

> [!question] Exercise 1 (L2)
> Financial, non-financial or no conflict, for a paper evaluating RNA-seq quantification tools? (a) You own shares in the company selling one of the tools; (b) your former PhD supervisor wrote one of the tools; (c) you used the tools in an earlier, unrelated paper; (d) you received a travel grant from a learned society; (e) you hold a patent on a quantification method that is not in the comparison.

> [!success]- Solution
> (a) Financial: declare. (b) Non-financial (personal and academic relationship): declare. (c) No conflict: using a tool is not an interest in its success. (d) Not related to the topic: usually nothing to declare, unless the journal's form asks for all funding. (e) Financial and related (a competing method): declare.

> [!question] Exercise 2 (L2)
> Write the competing-interests statement for the worked example.

> [!success]- Solution
> "K. is a co-founder, shareholder and scientific adviser of Helix Analytics, which sells a variant-prioritization service based on tool X evaluated in this study, and is an inventor on a pending patent application on its scoring method. K. received consulting fees from [vendor]. K. is a developer of tool X. The other authors declare no competing interests." Every relationship, its kind, and its link to the work.

> [!question] Exercise 3 (L2, Python)
> With `risk_ratio`, compute the risk ratio of favourable conclusions if 45 of 60 sponsored and 30 of 60 independent studies conclude favourably. Is the association significant at the 5 % level?

> [!success]- Solution
> ```python
> print([round(v, 2) for v in risk_ratio(45, 60, 30, 60)])
> # [1.5, 1.12, 2.01]
> ```
>
> RR = 0.75 / 0.50 = 1.5, interval 1.12 to 2.01, which excludes 1: yes, at the 5 % level.

> [!question] Exercise 4 (L3, Python)
> Keep the proportions of the invented example (70 % vs 52 %) and change only the numbers of studies: 30 vs 25, 120 vs 100, 1200 vs 1000. What happens to the risk ratio and to the interval? What does this say about one small study claiming "no effect of funding"?

> [!success]- Solution
> ```python
> for a, n1, c, n2 in [(21, 30, 13, 25), (84, 120, 52, 100), (840, 1200, 520, 1000)]:
>     print(n1, n2, [round(v, 2) for v in risk_ratio(a, n1, c, n2)])
> # 30 25 [1.35, 0.86, 2.1]
> # 120 100 [1.35, 1.08, 1.68]
> # 1200 1000 [1.35, 1.25, 1.44]
> ```
>
> The risk ratio is the same; the interval shrinks as $1/\sqrt{n}$. With 55 studies it includes 1, so "no significant association" is uninformative, not evidence of no association. This is why the Cochrane review pools many studies before concluding.[^lundh]

> [!question] Exercise 5 (L3)
> You are invited to review a paper presenting a new aligner that competes with the one your group maintains, and the paper claims your aligner is slower. Discuss the options and choose one.

> [!success]- Solution
> Options: (1) decline and tell the editor about the competing tool; (2) accept, declare the conflict to the editor and let them decide; (3) accept silently. Option 3 is a breach: a reviewer must disclose relationships that could bias the review.[^icmje] Between 1 and 2, the test is whether you have a direct stake in the outcome: a paper whose claim is about your own tool is a direct stake, so declining (option 1) is the clean choice. You may offer to answer a factual question on how your tool should be run, which helps the authors without judging the paper.

## Mastery checklist

- [ ] 1 Recognized: I can define a conflict of interest and give financial and non-financial examples.
- [ ] 2 Understood: I can explain why perceived conflicts matter, why disclosure is not an accusation, and when to recuse.
- [ ] 3 Practiced: I can write a complete competing-interests statement and compute a risk ratio with its confidence interval.
- [ ] 4 Applied: my reports, Lab benchmarks and reviews carry an accurate declaration, and I declined a task where I had a direct stake.
- [ ] 5 Explained: I can present the evidence on sponsorship and conclusions, the limits of disclosure, and the stronger safeguards (independent analysis, preregistration, neutral benchmarks).

## References

[^icmje]: [[ICMJE Recommendations]], "Disclosure of Financial and Non-Financial Relationships and Activities, and Conflicts of Interest" (version updated April 2025).
[^lundh]: [[Lundh 2017 - Industry Sponsorship and Research Outcome]], *Cochrane Database of Systematic Reviews*, MR000033.pub3.
[^allea]: [[ALLEA European Code of Conduct for Research Integrity]], revised edition 2023, other unacceptable practices.
[^obas]: [[On Being a Scientist (National Academies)]], 3rd ed. (2009), competing interests.
[^ofis]: [[Office Français de l'Intégrité Scientifique]], recommendations on the withdrawal of research integrity officers.
