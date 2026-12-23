---
aliases:
  - Open Research
  - Open Scholarship
  - Science ouverte
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Peer Review]]"
  - "[[Version Control]]"
  - "[[Replicability]]"
  - "[[Questionable Research Practice]]"
related:
  - "[[Open Access]]"
  - "[[Preprint]]"
  - "[[FAIR Principles]]"
  - "[[Data Repository]]"
  - "[[Software License]]"
  - "[[Data License]]"
  - "[[Preregistration]]"
  - "[[Computational Reproducibility]]"
  - "[[Controlled-Access Data]]"
  - "[[Persistent Identifier]]"
projects:
  - "[[Bioinformatics Lab]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[UNESCO Recommendation on Open Science]]"
  - "[[Nosek 2015 - Promoting an Open Research Culture]]"
  - "[[Ross-Hellauer 2017 - What Is Open Peer Review - A Systematic Review]]"
  - "[[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]]"
  - "[[Pimentel 2019 - A Large-Scale Study About Quality and Reproducibility of Jupyter Notebooks]]"
  - "[[Peng 2011 - Reproducible Research in Computational Science]]"
---

# Open Science

> [!abstract]
> Open science makes the outputs and the process of research available to others (data, code, articles, peer review) so that a claim can be checked, rerun and reused instead of being taken on trust.

## Definition

**Open science** is the set of practices that make scientific knowledge openly available, accessible and reusable, and that open the processes of research to scrutiny and participation. UNESCO's member states adopted an international definition in its 2021 Recommendation on Open Science, whose "open scientific knowledge" covers publications, research data, software and source code, educational resources and hardware.[^unesco] This note treats four components as **reproducibility tools**: open data, open code, open access and open peer review.

## Why it matters

- Rerunning a published analysis needs its data and its code. Peng's reproducibility spectrum ranks papers precisely by what they share, from the publication alone to linked, executable code and data.[^peng]
- Journals increasingly require data and code; the TOP guidelines grade how strictly (below).[^nosek]
- Shared files make errors findable. Ziemann and colleagues could screen 35,175 supplementary spreadsheets only because they were downloadable, and found gene name errors in 19.6% of the papers with Excel gene lists.[^ziemann]
- In the Lab, a public repository with a license, a pinned environment and a README is open code at L2 ([[Bioinformatics Lab]], [[10-genomic-pipeline]]).

## Core (L2)

### Four components, one purpose

| Component | What is opened | What another researcher can then check | Detailed in |
|---|---|---|---|
| Open data | Raw and processed data in a repository, with identifiers, metadata and a license | Rerun the analysis, try another one, spot errors in the data | [[FAIR Principles]], [[Data Repository]] |
| Open code | Scripts, notebooks and pipelines, versioned and licensed | Rerun exactly what was done; read what the methods section leaves out | [[Version Control]], [[Software License]] |
| Open access | The article, free to read | Read the methods and supplementary material without a subscription | [[Open Access]], [[Preprint]] |
| Open peer review | Reviewers' names, their reports, or wider participation | See what was checked, what was questioned and how the authors answered | [[Peer Review]] |

- **Open data.** FAIR data are findable through persistent identifiers and rich metadata, accessible through a standard protocol, interoperable through shared vocabularies, and reusable thanks to provenance and a clear license.[^wilkinson] FAIR is not a synonym of open: data can be FAIR and still under controlled access.[^wilkinson]
- **Open code.** Sandve's tenth rule is to provide public access to scripts, runs and results.[^sandve] Code turns "the counts were normalized" into the exact operation, which is why the TOP guidelines make analytic methods (code) transparency a standard of its own.[^nosek]
- **Open access** removes the paywall in front of the methods. It is necessary for checking but not sufficient: a free article that says "code available on request" is still not reproducible.
- **Open peer review** is not one thing. A systematic review found 122 definitions, combining seven traits in 22 configurations;[^rosshellauer] among the traits are open identities (authors and reviewers know each other's names), open reports (review reports published with the article) and open participation (the wider community can contribute).[^rosshellauer] Published reports make the checking itself checkable.

```mermaid
flowchart LR
    A["Plan<br/>preregistration"] --> B["Data<br/>open data, FAIR"] --> C["Analysis<br/>open code"] --> D["Article<br/>open access"] --> E["Evaluation<br/>open peer review"]
    B --> F["Others rerun, reanalyse,<br/>find errors, reuse"]
    C --> F
    D --> F
    E --> F
```

Open materials and [[Preregistration]] complete the picture; both are TOP standards too.[^nosek]

### Journal policies: the TOP guidelines

The Transparency and Openness Promotion (TOP) guidelines define eight standards (citation; data, code and materials transparency; design and analysis transparency; preregistration of studies and of analysis plans; replication), each adoptable at three levels of increasing stringency, plus a Level 0 for policies that do not meet them. Journals adopt them standard by standard.[^nosek] For data (paraphrased):

| Level | Journal data policy | What a reader can rely on |
|---|---|---|
| 0 | Encourages sharing, or says nothing | Nothing |
| 1 | The article must state whether and where data are available | Knows whether to look |
| 2 | Data must be posted in a trusted repository | Can download the data |
| 3 | Data are posted and the analysis is reproduced independently before publication | The reported numbers were rerun once |

### Open is necessary, not sufficient

In a study of about 1.4 million Jupyter notebooks collected from GitHub, about 24% of the notebooks the authors tried to re-execute ran without errors and about 4% gave the same results; missing dependencies, hidden state and out-of-order execution, and inaccessible data were the causes.[^pimentel] Sharing code without its environment, data and run order moves a paper along Peng's spectrum, not to its end.[^peng] Making shared code actually rerunnable is [[Computational Reproducibility]].

## Advanced (L3)

- **From sharing to verification.** TOP level 3 moves the check before publication: someone other than the authors reruns the analysis.[^nosek] It is the institutional form of [[Computational Reproducibility]], and it is possible only if the verifier can get the data and code.
- **Open is not the same as public.** Human genomes identify people and their relatives ([[Genomic Data Privacy]], [[Re-Identification]]), so they are shared under controlled access, which can still be FAIR.[^wilkinson] Openness then applies to the code, the metadata, safe summaries and the access procedure ([[Controlled-Access Data]]).
- **Visible is not reusable.** What others may do with shared code or data is set by its license ([[Software License]], [[Data License]]); a citable identifier and a release make the shared version stable ([[Persistent Identifier]], [[Software Release]]).
- **Openness against QRPs.** Open data and code let readers run the analyses that were not reported, and a public plan exposes switched outcomes and HARKing ([[Questionable Research Practice]]). TOP includes preregistration and replication standards next to data and code.[^nosek]

## Mathematical representation

A rerun needs every ingredient at once. Let $A_d, A_c, A_e, A_m$ be the events "the data", "the code", "the software versions" and "the method details" of a paper are available. Reproduction is possible only on the intersection
$$A = A_d \cap A_c \cap A_e \cap A_m, \qquad P(A) \le \min\big(P(A_d), P(A_c), P(A_e), P(A_m)\big).$$

> [!tip] In plain words
> All four must be available at the same time (this is what $\cap$ means). Having everything cannot be more frequent than having the rarest item: if only 30 % of papers share their code, at most 30 % can be rerun.

If each ingredient is available independently with probability $p$, then $P(A) = p^4$: with $p = 0.8$, only $0.41$. Openness is a **weakest-link** property: the least-shared ingredient caps reproducibility, and improving an ingredient that is already shared helps little.

## Computational representation

Two uses of open material on invented data: screening a shared gene list for spreadsheet date conversions (the error class measured by Ziemann et al.), and auditing which papers share every ingredient.

```python
import re

MONTHS = "Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec"
DATE_LIKE = re.compile(rf"^\d{{1,2}}-({MONTHS})$")


def date_like(symbols: list[str]) -> list[str]:
    """Entries that look like a spreadsheet date, not a gene symbol."""
    return [s for s in symbols if DATE_LIKE.match(s)]


# Invented supplementary gene list, as a reader would download it
shared = ["TP53", "2-Sep", "BRCA1", "GAPDH", "1-Mar", "ACTB"]
print(date_like(shared))

# Invented audit of five papers: which elements are openly available?
papers = {
    "A": {"data": True, "code": True, "versions": True, "methods": True},
    "B": {"data": True, "code": False, "versions": False, "methods": True},
    "C": {"data": False, "code": True, "versions": True, "methods": True},
    "D": {"data": True, "code": True, "versions": False, "methods": True},
    "E": {"data": True, "code": True, "versions": True, "methods": False},
}
parts = ["data", "code", "versions", "methods"]
for part in parts:
    print(part, sum(p[part] for p in papers.values()) / len(papers))
checkable = [name for name, p in papers.items() if all(p[x] for x in parts)]
print("rerunnable:", checkable, len(checkable) / len(papers))
print("if independent, 0.8 ** 4 =", round(0.8 ** 4, 3))
```

```text
['2-Sep', '1-Mar']
data 0.8
code 0.8
versions 0.6
methods 0.8
rerunnable: ['A'] 0.2
if independent, 0.8 ** 4 = 0.41
```

`2-Sep` and `1-Mar` are what the symbols SEPT2 and MARCH1 become after automatic conversion.[^ziemann] Anyone can run such a screen, but only on files that were shared. In the audit, each ingredient is shared by 60 to 80% of the papers, yet only one paper in five can be rerun.

## Worked example

> [!example] Reading the availability statements of a paper (invented)
> "Reads are deposited in GEO under accession GSE000000 [placeholder]. Code is available from the authors upon request. The article is open access under CC BY. Review reports are published with the article."
> 1. **Open data:** yes, in a domain repository with an accession ([[Data Repository]]). In a TOP level 2 journal this deposit is compulsory.[^nosek]
> 2. **Open code:** no. "Upon request" is not public access to scripts, runs and results.[^sandve]
> 3. **Open access:** yes, the methods can be read by anyone.
> 4. **Open peer review:** open reports, one of the seven traits.[^rosshellauer]
> 5. **Verdict.** A reader can reanalyse the reads with their own pipeline, a test of robustness ([[Replicability]]), but cannot reproduce the reported numbers. On Peng's spectrum the paper does not reach "publication plus code".[^peng]
> 6. **Fix.** A public repository with a tagged release and a DOI, an environment file, and the exact command that produced each figure ([[Software Release]], [[Computational Reproducibility]]).

## Common misconceptions

> [!warning] "Open science means open access"
> Articles are one component. UNESCO's definition also covers data, software and source code, educational resources, hardware and infrastructures.[^unesco] A free article without data or code cannot be rerun.

> [!warning] "Open data means anyone can download human genomes"
> Data can be FAIR under controlled access.[^wilkinson] Responsible openness for human data means documented access procedures, open code and safe summaries, not public genotypes.

> [!warning] "If the code is on GitHub, the paper is reproducible"
> Only about 4% of the GitHub notebooks re-executed in a large study gave the same results.[^pimentel] Sharing is the first step; environment, data access and run order are the rest.

> [!warning] "Open peer review means anyone can review, so there is no quality control"
> Open participation is only one of seven traits; many open review models keep invited expert reviewers and simply publish their names or reports.[^rosshellauer]

## Exercises

> [!question] Exercise 1 (L2)
> Which open practice would have exposed each problem? (a) Gene symbols in a supplementary table were converted to dates. (b) The methods say "default parameters" of a tool whose defaults changed between versions. (c) A reviewer requested a control that was never done, and the paper was accepted anyway. (d) The reported primary outcome differs from the one planned.

> [!success]- Solution
> (a) Open data: the screen that measures this error needs the shared files.[^ziemann] (b) Open code with recorded versions: the exact call and version, not a prose description ([[Computational Reproducibility]]). (c) Open reports: the request and the answer become visible to readers. (d) A public protocol or [[Preregistration]], against which the report can be compared ([[Questionable Research Practice]]).

> [!question] Exercise 2 (L2)
> Give the TOP data level of each journal policy: (i) "Authors are encouraged to share their data." (ii) "Every article must include a data availability statement." (iii) "Data must be deposited in a public repository before acceptance." (iv) "Our data editor reruns the code on the deposited data before acceptance."

> [!success]- Solution
> (i) Level 0, encouragement only. (ii) Level 1, disclosure. (iii) Level 2, required deposit. (iv) Level 3, independent verification.[^nosek] Only (iv) guarantees that someone other than the authors has reproduced the numbers.

> [!question] Exercise 3 (L2, Python)
> Using `date_like`, find which papers of this invented set have at least one converted symbol in their supplementary gene list, and the fraction of affected papers (the metric reported by Ziemann et al.).

> [!success]- Solution
> ```python
> supplements = {                                   # invented gene lists
>     "paper1": ["TP53", "MYC", "EGFR"],
>     "paper2": ["2-Sep", "KRAS", "PTEN"],
>     "paper3": ["BRCA2", "1-Mar", "4-Mar", "CDK2"],
>     "paper4": ["ACTB", "GAPDH"],
> }
> affected = {name: date_like(genes) for name, genes in supplements.items() if date_like(genes)}
> print(affected)
> print(f"{len(affected)}/{len(supplements)} papers affected = {len(affected) / len(supplements):.0%}")
> ```
> ```text
> {'paper2': ['2-Sep'], 'paper3': ['1-Mar', '4-Mar']}
> 2/4 papers affected = 50%
> ```
> The unit is the paper, not the gene: one corrupted symbol is enough to flag a list. The real screen also had to decide which spreadsheets contain gene lists at all, the denominator of its 19.6%.[^ziemann]

> [!question] Exercise 4 (L3)
> In a field, data are shared for 90% of papers, code for 50%, software versions for 40% and adequate methods for 90%. Assuming independence, what fraction of papers can be rerun? Which single policy helps more: making data sharing universal, or doubling the reporting of versions?

> [!success]- Solution
> $0.9 \times 0.5 \times 0.4 \times 0.9 = 0.162$. Universal data sharing gives $1 \times 0.5 \times 0.4 \times 0.9 = 0.18$; versions at 80% give $0.9 \times 0.5 \times 0.8 \times 0.9 = 0.324$. Doubling the weakest ingredient doubles the result, while perfecting an already common one barely moves it: the weakest-link bound $P(A) \le 0.4$ points to where effort pays.

> [!question] Exercise 5 (L3)
> You analyse controlled-access human genomes from a dbGaP or EGA study. List what you can still make open, and what you must not.

> [!success]- Solution
> Open: the analysis code with a license and environment file, the accession of the controlled dataset and how to request access, the analysis plan, the article (open access or preprint), and summary results judged safe to release. Not open: individual genotypes or anything that allows re-identification ([[Re-Identification]], [[Genomic Data Privacy]]). The result is FAIR without being public:[^wilkinson] another authorized team can rerun the code on the same data.

## Mastery checklist

- [ ] 1 Recognized: I can name open data, open code, open access and open peer review.
- [ ] 2 Understood: I can explain what each lets another researcher check, why FAIR is not open, and what the TOP levels mean.
- [ ] 3 Practiced: I can audit a paper's availability statements, place it on Peng's spectrum, and screen a shared file for errors in Python.
- [ ] 4 Applied: a Lab repository of mine is public, licensed, versioned and linked from its write-up, with data accessions.
- [ ] 5 Explained: I can teach why openness is a weakest-link property, why sharing is not reproducing, and how to be open with controlled-access human data.

## References

[^unesco]: [[UNESCO Recommendation on Open Science]], 2021.
[^nosek]: [[Nosek 2015 - Promoting an Open Research Culture]], *Science*, the TOP guidelines.
[^rosshellauer]: [[Ross-Hellauer 2017 - What Is Open Peer Review - A Systematic Review]], *F1000Research*.
[^wilkinson]: [[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]], *Scientific Data*.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology*, rule 10.
[^ziemann]: [[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]], *Genome Biology*.
[^pimentel]: [[Pimentel 2019 - A Large-Scale Study About Quality and Reproducibility of Jupyter Notebooks]], MSR 2019.
[^peng]: [[Peng 2011 - Reproducible Research in Computational Science]], *Science*, figure 1.
