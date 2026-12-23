---
aliases:
  - Authorship Criteria
  - Contributorship
  - Gift Authorship
  - Ghost Authorship
  - Honorary Authorship
  - Qualité d'auteur
tags:
  - type/concept
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Research Integrity]]"
related:
  - "[[Plagiarism]]"
  - "[[Conflict of Interest]]"
  - "[[Research Misconduct]]"
  - "[[Persistent Identifier]]"
  - "[[Software Release]]"
  - "[[Research Software]]"
  - "[[Publication Process]]"
  - "[[Confidence Interval]]"
projects: []
sources:
  - "[[ICMJE Recommendations]]"
  - "[[CRediT - Contributor Role Taxonomy]]"
  - "[[Wislar 2011 - Honorary and Ghost Authorship in High Impact Biomedical Journals - A Cross Sectional Survey]]"
  - "[[ALLEA European Code of Conduct for Research Integrity]]"
  - "[[On Being a Scientist (National Academies)]]"
  - "[[Committee on Publication Ethics]]"
  - "[[Citation File Format]]"
  - "[[Coursera Stanford - Writing in the Sciences]]"
---

# Authorship

> [!abstract]
> Being an author means two things at once: credit for the work and responsibility for it. The ICMJE criteria say who qualifies, CRediT records who did what, and gift and ghost authorship are the two ways of getting the list wrong.

## Definition

An **author** is a person credited on the byline of a publication and accountable for its content. In biomedical publishing, the International Committee of Medical Journal Editors (ICMJE) recommends that authorship rest on four criteria, **all** of which an author must meet:[^icmje]

1. substantial contributions to the conception or design of the work, or to the acquisition, analysis or interpretation of data for the work;
2. drafting the work or reviewing it critically for important intellectual content;
3. final approval of the version to be published;
4. agreement to be accountable for all aspects of the work, so that questions about the accuracy or integrity of any part are appropriately investigated and resolved.

Everyone who meets the four criteria should be an author; contributors who do not are acknowledged. Acquiring funding, general supervision of a group or general administrative support do not, alone, justify authorship.[^icmje]

## Why it matters

- **Credit is a career currency.** Hiring, promotion and funding look at publications, so authorship decisions have consequences, and responsibility follows credit.[^obas]
- **Bioinformaticians are exposed.** The analyst who ran the pipeline is easily left out of a biology paper ("they just ran the software") or listed without seeing the final text. Both are failures of the criteria.
- **Software and data deserve credit too.** CRediT has explicit roles for Software and Data curation,[^credit] and a `CITATION.cff` file lists the authors of a software release.[^cff]
- **Manipulating authorship is a breach.** The European code lists it among unacceptable practices.[^allea]

## Core (L2)

### The four ICMJE criteria in practice

| Criterion | Meaning | Bioinformatics example |
|---|---|---|
| 1. Substantial contribution | Design, data, analysis or interpretation | Designed the variant-filtering strategy; wrote and ran the analysis |
| 2. Drafting or critical review | Wrote or substantively revised the text | Wrote the methods and results of the analysis; corrected the interpretation |
| 3. Final approval | Approved the submitted version | Read and approved the final manuscript |
| 4. Accountability | Can answer for the work and knows who did what | Can explain every figure built from the analysis and who to ask about the rest |

The criteria are not a tool to exclude: people who meet criterion 1 should be given the opportunity to take part in drafting, review and final approval.[^icmje] Each author should also know which co-authors are responsible for the other parts of the work.[^icmje]

### CRediT: who did what

The **Contributor Role Taxonomy (CRediT)** is a standard of 14 roles, first described in 2015 and adopted as ANSI/NISO Z39.104-2022; it complements authorship rather than replacing it.[^credit] Journals that use it publish a contribution statement listing each person's roles.

| Roles | Typical bioinformatics contribution |
|---|---|
| Conceptualization, Methodology | The research question; the analysis strategy |
| Software, Formal analysis, Data curation | The pipeline; the statistics; cleaning and annotating the data |
| Investigation, Validation, Visualization | Running experiments; checking results; figures |
| Resources, Funding acquisition, Supervision, Project administration | Samples or compute; grants; mentoring; coordination |
| Writing – original draft, Writing – review & editing | The first text; revisions |

### Gift, guest and ghost authors

- **Gift (honorary, guest) author**: listed without meeting the criteria, for example a department head added by default or a famous name added to help acceptance.
- **Ghost author**: someone who made a substantial contribution (often to the writing, sometimes paid by a sponsor) but is neither listed nor acknowledged.

In a survey of corresponding authors of 896 articles in six high-impact medical journals (2008), 21.0 % of articles had an honorary author, a ghost author or both, down from 29.2 % in 1996; honorary authorship alone was 17.6 % and ghost authorship 7.9 %.[^wislar] Disputes and changes in the author list after submission are handled by editors with COPE flowcharts.[^cope]

```mermaid
flowchart TD
    A["Contributor"] --> B{"Meets all four<br/>ICMJE criteria?"}
    B -->|"yes"| C{"On the byline?"}
    C -->|"yes"| D["Author: correct"]
    C -->|"no"| E["Ghost author: add"]
    B -->|"no"| F{"On the byline?"}
    F -->|"yes"| G["Gift author: remove,<br/>or let them meet the criteria"]
    F -->|"no"| H["Acknowledge, with<br/>CRediT roles if relevant"]
```

### Order, software and AI

- **Order.** There is no universal rule for author order; conventions differ between fields, so agree on it early and revisit it when roles change.[^obas][^sciwrite]
- **Software papers and releases.** The authors of a `CITATION.cff` are the people credited for a software release; the file is required to list them.[^cff] A tool paper should not omit the developers who wrote the code ([[Software Release]], [[Research Software]]).
- **AI tools are not authors.** A chatbot cannot take responsibility for the accuracy, integrity and originality of the work, so it cannot be listed; its use is disclosed instead.[^icmje]

## Advanced (L3)

- **Authorship versus contributorship.** Authorship bundles credit and responsibility into one byline; CRediT unbundles the credit into roles, which makes invisible work (data curation, software, validation) visible without changing who answers for the paper.[^credit]
- **Large collaborations.** In consortium papers with hundreds of contributors, criterion 3 (each author approves the final text) and criterion 4 (each author can answer for the whole) are hard to meet literally; that is why the ICMJE asks authors to know who is responsible for each part.[^icmje]
- **Machine-readable credit.** ORCID iDs ([[Persistent Identifier]]) and CRediT roles let contributions be counted per person and per role, which is how software and data work can enter research assessment.

## Mathematical representation

Let $X$ be the set of contributors, $L \subseteq X$ those on the byline, $A \subseteq X$ those acknowledged, and $c_k(x)$ the statement "$x$ meets criterion $k$". The qualified set is

$$
Q = \{x \in X : c_1(x) \wedge c_2(x) \wedge c_3(x) \wedge c_4(x)\}.
$$

> [!tip] In plain words
> The qualified set holds the contributors who meet all four criteria at once ($\wedge$ means "and"). Someone who meets three out of four is not in it.

A correct list has $L = Q$. **Gift authors** are $L \setminus Q$; **ghost authors** are substantial contributors in $X \setminus (L \cup A)$; and the people to **invite** are $\{x \notin L : c_1(x)\}$, who must be offered the chance to meet $c_2$ to $c_4$.

## Computational representation

The rules applied to an invented team; CRediT roles produce the contribution statement.

```python
from dataclasses import dataclass, field

ICMJE = ("contribution", "drafting_or_review", "final_approval", "accountability")

@dataclass
class Contributor:
    name: str
    roles: list[str]                                 # CRediT roles
    criteria: set[str] = field(default_factory=set)  # ICMJE criteria met
    listed: bool = False                             # on the byline
    acknowledged: bool = False

    def qualifies(self) -> bool:
        return set(ICMJE) <= self.criteria

# An invented team.
team = [
    Contributor("A. Head", ["Funding acquisition", "Supervision"], {"final_approval"}, listed=True),
    Contributor("B. Postdoc", ["Conceptualization", "Investigation", "Writing – original draft"],
                set(ICMJE), listed=True),
    Contributor("C. Analyst", ["Software", "Formal analysis", "Visualization"], {"contribution"}),
    Contributor("D. Writer", ["Writing – original draft"], {"drafting_or_review"}),
    Contributor("E. Technician", ["Resources"], acknowledged=True),
]

def audit(team: list[Contributor]) -> None:
    for c in team:
        issues = []
        if c.listed and not c.qualifies():
            issues.append("gift: listed without meeting all four criteria")
        if not c.listed and not c.acknowledged and (c.criteria or "Writing – original draft" in c.roles):
            issues.append("ghost: substantial contribution, not named")
        if "contribution" in c.criteria and not c.listed:
            issues.append("invite to draft, approve and take responsibility")
        print(f"{c.name:13s} {'; '.join(issues) or 'ok'}")

audit(team)
print(" ".join(f"{c.name}: {', '.join(c.roles)}." for c in team if c.listed))
```

```text
A. Head       gift: listed without meeting all four criteria
B. Postdoc    ok
C. Analyst    ghost: substantial contribution, not named; invite to draft, approve and take responsibility
D. Writer     ghost: substantial contribution, not named
E. Technician ok
A. Head: Funding acquisition, Supervision. B. Postdoc: Conceptualization, Investigation, Writing – original draft.
```

## Worked example

> [!example] Fixing the invented author list
> 1. **A. Head** secured the grant and supervises, and approved the text: funding and supervision alone do not qualify.[^icmje] Either A. Head contributes intellectually (interpretation, critical revision) and takes responsibility, or moves to the acknowledgments.
> 2. **C. Analyst** wrote the software and did the formal analysis (criterion 1) but was not invited to the manuscript. The fix is to send the draft, ask for critical revision and approval, and add C. Analyst as an author.
> 3. **D. Writer** drafted the text for a sponsor and is invisible: a ghost. At minimum, name D. Writer in the acknowledgments with the role and the funding of the writing ([[Conflict of Interest]]).
> 4. **E. Technician** provided samples and is acknowledged: correct.
> 5. The final CRediT statement lists the roles of B. Postdoc and C. Analyst (and A. Head if criteria are met).

## Common misconceptions

> [!warning] "The head of the lab is always an author"
> Funding acquisition and general supervision do not, alone, qualify.[^icmje] Adding them anyway is gift authorship.

> [!warning] "Running the analysis automatically makes me an author"
> It satisfies criterion 1. You must also revise the text, approve it and accept accountability; the others must give you the chance to.[^icmje]

> [!warning] "CRediT replaces the authorship criteria"
> CRediT describes contributions; it complements authorship and does not decide who is accountable.[^credit]

> [!warning] "The AI tool that drafted the text should be credited as an author"
> A tool cannot be accountable, so it cannot be an author; disclose its use instead.[^icmje]

## Exercises

> [!question] Exercise 1 (L2)
> Apply the four criteria: (a) a statistician designed the analysis, wrote the statistics section and approved the paper; (b) a sequencing-platform engineer ran the sequencer as a paid service; (c) a PhD student did all experiments but was abroad when the paper was submitted and never saw the final version; (d) a collaborator provided a cell line and nothing else.

> [!success]- Solution
> (a) Author, if they also accept accountability. (b) Acknowledgment (CRediT: Investigation or Resources) unless they contributed to design or interpretation and the text. (c) Meets criterion 1, so must be given the opportunity to review and approve: delay the submission or send the final version; excluding them would make them a ghost. (d) Acknowledgment (Resources).

> [!question] Exercise 2 (L2)
> Write the CRediT roles of this bioinformatician: "She cleaned and annotated the public datasets, wrote the Snakemake pipeline, ran the differential-expression analysis, made figures 2 to 4 and revised the manuscript."

> [!success]- Solution
> Data curation, Software, Formal analysis, Visualization, Writing – review & editing. With criteria 3 and 4 she is an author.

> [!question] Exercise 3 (L2, Python)
> A. Head revises the interpretation critically, approves the final version and accepts accountability; C. Analyst is invited, revises the text and approves it. Update the toy team and rerun `audit`. What remains?

> [!success]- Solution
> ```python
> team[0].criteria = set(ICMJE)
> team[2].criteria = set(ICMJE)
> team[2].listed = True
> audit(team)
> # A. Head       ok
> # B. Postdoc    ok
> # C. Analyst    ok
> # D. Writer     ghost: substantial contribution, not named
> # E. Technician ok
> ```
>
> Only the ghost writer remains: acknowledging D. Writer (with the funding source of the writing) resolves it.

> [!question] Exercise 4 (L3, Python)
> The survey reported 21.0 % (95 % CI 18.0 to 24.3) of articles with honorary or ghost authors. Assuming the denominator is the 630 responding authors, recompute the interval with the Wald formula and with the Wilson score interval ([[Confidence Interval]]). Which one did the authors use?

> [!success]- Solution
> ```python
> import math
>
> def wilson(k: int, n: int, z: float = 1.96) -> tuple[float, float]:
>     """Wilson score interval for a binomial proportion k/n."""
>     p = k / n
>     centre = (p + z * z / (2 * n)) / (1 + z * z / n)
>     half = z / (1 + z * z / n) * math.sqrt(p * (1 - p) / n + z * z / (4 * n * n))
>     return centre - half, centre + half
>
> k = round(0.210 * 630)            # assumption: denominator = the 630 respondents
> p = k / 630
> wald = (p - 1.96 * math.sqrt(p * (1 - p) / 630), p + 1.96 * math.sqrt(p * (1 - p) / 630))
> print(k, [round(100 * x, 1) for x in wald], [round(100 * x, 1) for x in wilson(k, 630)])
> # 132 [17.8, 24.1] [18.0, 24.3]
> ```
>
> The Wilson interval reproduces the published 18.0 to 24.3 exactly, the symmetric Wald interval does not; the published interval is asymmetric around 21.0, a sign of a score or exact method.[^wislar] The match also supports the assumption about the denominator.

> [!question] Exercise 5 (L3)
> Your Lab library is used in a collaborator's paper; two students contributed code to it. Who goes in the library's `CITATION.cff`, and are you or the students authors of the collaborator's paper?

> [!success]- Solution
> The `CITATION.cff` lists everyone credited for the software, including the two students.[^cff] The paper cites the library (with its version and DOI). Authorship of the paper is a separate question: you are authors only if you meet the four criteria for that paper (for example, by adapting the software for it, interpreting results and revising the text). Otherwise, the citation of the software is the credit.

## Mastery checklist

- [ ] 1 Recognized: I can state the four ICMJE criteria and define gift and ghost authorship.
- [ ] 2 Understood: I can explain why authorship couples credit and accountability, and how CRediT complements it.
- [ ] 3 Practiced: I can audit an author list against the criteria and write a CRediT statement.
- [ ] 4 Applied: on my first co-authored paper or report, authorship and order were agreed early and the contribution statement is accurate, including software and data work.
- [ ] 5 Explained: I can discuss authorship in large consortia, software credit, AI tools, and the evidence on gift and ghost authorship.

## References

[^icmje]: [[ICMJE Recommendations]], "Defining the Role of Authors and Contributors" and "Use of AI by Authors" (version updated April 2025).
[^credit]: [[CRediT - Contributor Role Taxonomy]], the 14 roles (ANSI/NISO Z39.104-2022; Brand et al. 2015).
[^wislar]: [[Wislar 2011 - Honorary and Ghost Authorship in High Impact Biomedical Journals - A Cross Sectional Survey]], *BMJ* 343:d6128.
[^allea]: [[ALLEA European Code of Conduct for Research Integrity]], revised edition 2023, other unacceptable practices (manipulating authorship).
[^obas]: [[On Being a Scientist (National Academies)]], 3rd ed. (2009), authorship and credit.
[^cope]: [[Committee on Publication Ethics]], flowcharts on changes in authorship.
[^cff]: [[Citation File Format]], schema 1.2.0: `authors` is a required key.
[^sciwrite]: [[Coursera Stanford - Writing in the Sciences]], publication module (authorship).
