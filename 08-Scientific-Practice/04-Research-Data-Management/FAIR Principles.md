---
aliases:
  - FAIR
  - FAIR Data
  - FAIR Guiding Principles
  - Findable, Accessible, Interoperable, Reusable
  - Principes FAIR
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Metadata]]"
  - "[[Persistent Identifier]]"
  - "[[Biological Ontology]]"
  - "[[Biological Database]]"
related:
  - "[[Data Repository]]"
  - "[[Open Science]]"
  - "[[Data License]]"
  - "[[Data Provenance]]"
  - "[[Minimum Information Standard]]"
  - "[[Controlled-Access Data]]"
  - "[[Data Management Plan]]"
  - "[[Research Data Life Cycle]]"
  - "[[Software Release]]"
  - "[[Research Software]]"
projects:
  - "[[10-genomic-pipeline]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]]"
  - "[[ELIXIR RDMkit]]"
  - "[[Barker 2022 - Introducing the FAIR Principles for Research Software]]"
  - "[[Carroll 2020 - The CARE Principles for Indigenous Data Governance]]"
  - "[[European Nucleotide Archive]]"
  - "[[Gene Ontology]]"
  - "[[Brazma 2001 - Minimum Information About a Microarray Experiment]]"
---

# FAIR Principles

> [!abstract]
> The FAIR principles are fifteen short rules that make data Findable, Accessible, Interoperable and Reusable, not only for a person reading a web page but for a program that has to find, fetch, understand and reuse the data without human help.

## Definition

The **FAIR Guiding Principles** (Wilkinson et al., 2016) state that data and their metadata should be **Findable**, **Accessible**, **Interoperable** and **Reusable**, by people and, in particular, by machines. They are fifteen principles grouped under the four letters, each saying what to achieve, not which technology to use.[^fair] FAIR is not "open": data can be FAIR and under controlled access.[^fair]

## Why it matters

- **Machines are the first readers.** Bioinformatics reuses data at a scale no human can browse: a meta-analysis may pull hundreds of studies from GEO, SRA or ENA. The distinctive point of FAIR is **machine-actionability**: a program must be able to find the dataset, fetch it and interpret its metadata on its own.[^fair]
- **Funders and plans ask for it by name.** Data management plans and data policies use FAIR as their vocabulary ([[Data Management Plan]]).[^fair][^rdmkit]
- **It organizes the whole RDM syllabus.** Identifiers ([[Persistent Identifier]]), metadata ([[Metadata]]), repositories ([[Data Repository]]), vocabularies ([[Biological Ontology]]), licenses ([[Data License]]), provenance ([[Data Provenance]]) and reporting standards ([[Minimum Information Standard]]) are each the implementation of one or more principles.
- **In the Lab.** [[10-genomic-pipeline]] consumes FAIR data (public reads by accession) and should produce FAIR outputs: identified, described, licensed and traceable.

## Core (L2)

### The fifteen principles

The principles, as published,[^fair] with what each means for a sequencing dataset:

| | Principle | In practice for a sequencing dataset |
|---|---|---|
| **F1** | (Meta)data are assigned a globally unique and persistent identifier | An accession for the study and each run, a DOI for processed data ([[Persistent Identifier]]) |
| **F2** | Data are described with rich metadata (defined by R1) | Study, sample and run descriptions, not just a title |
| **F3** | Metadata clearly and explicitly include the identifier of the data they describe | The sample record states the accessions of its runs |
| **F4** | (Meta)data are registered or indexed in a searchable resource | Searchable in the archive and in registries of DOIs |
| **A1** | (Meta)data are retrievable by their identifier using a standardized communications protocol | Download by accession over HTTPS or FTP, by hand or by script |
| **A1.1** | The protocol is open, free and universally implementable | Any HTTP client works; no proprietary software needed |
| **A1.2** | The protocol allows for an authentication and authorization procedure, where necessary | Human genomic data behind a login and an access committee ([[Controlled-Access Data]]) |
| **A2** | Metadata are accessible, even when the data are no longer available | A withdrawn dataset keeps a record that says what it was and why it is gone |
| **I1** | (Meta)data use a formal, accessible, shared and broadly applicable language for knowledge representation | Structured records (XML, JSON, RDF), not a PDF table |
| **I2** | (Meta)data use vocabularies that follow FAIR principles | Ontology terms with identifiers, such as Gene Ontology IDs ([[Biological Ontology]])[^go] |
| **I3** | (Meta)data include qualified references to other (meta)data | "derived from run X", "described in paper Y", by identifier |
| **R1** | (Meta)data are richly described with a plurality of accurate and relevant attributes | Protocol, instrument, design, processing |
| **R1.1** | (Meta)data are released with a clear and accessible data usage license | CC0 or CC BY stated in the record ([[Data License]]) |
| **R1.2** | (Meta)data are associated with detailed provenance | Which samples, protocols, software versions ([[Data Provenance]]) |
| **R1.3** | (Meta)data meet domain-relevant community standards | Minimum information checklists such as MIAME for microarrays[^miame] ([[Minimum Information Standard]]) |

The principles apply to data **and** metadata (hence "(meta)data"), and A2 applies to metadata alone: the description of a dataset should outlive the dataset.

### How a program uses FAIR data

```mermaid
flowchart LR
    Q["Query:<br/>RNA-seq, liver, heat stress"] --> F4["Searchable index<br/>(F4)"]
    F4 --> F1["Persistent identifier<br/>(F1, F3)"]
    F1 --> A1["Resolve and download<br/>over HTTPS (A1, A1.1)"]
    A1 --> I["Parse metadata:<br/>formal language, ontology IDs<br/>(I1, I2), follow links (I3)"]
    I --> R["Check license, provenance,<br/>standards (R1.1-R1.3)"]
    R --> U["Reuse in an analysis"]
```

Every arrow is a place where a human used to intervene: guessing a file name, emailing the author, reading a methods section to understand a column. FAIR removes those steps.

### What FAIR is not

- **Not open.** A1.2 explicitly allows authentication and authorization; patient data under controlled access can be fully FAIR.[^fair]
- **Not a technology.** The principles say what to achieve; implementation depends on community standards and repositories.[^fair] An ENA submission, with study and sample metadata and accessions, implements most of them for sequencing data.[^ena]
- **Not a yes-or-no label.** A dataset is more or less FAIR on each principle; any single score is a local choice (see the Mathematical representation).

## Advanced (L3)

- **Metadata are the core.** Thirteen of the fifteen principles mention metadata (all but A1.1 and A1.2, which concern the protocol). In practice, most FAIR work is writing rich, structured, standard-conforming metadata at the right time ([[Metadata]], [[Research Data Life Cycle]]).
- **Interoperability is the hard part.** F and A are largely solved by depositing in a good repository; I and R require the submitter to use shared vocabularies, link related objects by identifier and record provenance, which no repository can do on their behalf.
- **FAIR and the database landscape.** Public biological databases are where FAIR is implemented at scale: accessions (F1), searchable portals and APIs (F4, A1), ontologies (I2), cross-references (I3) ([[Biological Database]]).
- **Data and code together.** A FAIR dataset produced by unpublished code is reusable but not reproducible: the code needs an identifier, a license and a version too ([[Software Release]]), which the FAIR principles for research software address (Frontier).

## Frontier (M1)

- **FAIR for research software.** The FAIR4RS working group adapted the principles to research software (source code, scripts, workflows, executables), arguing that software is not just another kind of data: it has distinct properties and its own ecosystem of creation, use and distribution. Version 1.0 was approved by the Research Data Alliance in June 2022; like FAIR, the FAIR4RS principles are aspirational, and applying them is the responsibility of the software's owners.[^fair4rs] See [[Research Software]].
- **People and purpose: CARE.** FAIR is data-centric. The CARE principles for Indigenous data governance (Collective benefit, Authority to control, Responsibility, Ethics) add who benefits and who decides, and are meant to be applied alongside FAIR.[^care]
- **Measuring FAIRness.** Because the principles are aspirational,[^fair4rs] any automated assessment must translate each principle into testable indicators, and different translations can rank the same datasets differently (Exercise 4). Treat FAIR scores as diagnostics, not as grades.

## Mathematical representation

- Let $\mathcal{P} = \{F1, F2, F3, F4, A1, A1.1, A1.2, A2, I1, I2, I3, R1, R1.1, R1.2, R1.3\}$, with $|\mathcal{P}| = 15$, partitioned by letter into $\mathcal{P}_F, \mathcal{P}_A, \mathcal{P}_I, \mathcal{P}_R$ of sizes 4, 4, 3, 4.
- An **assessment** of a dataset is a vector $x \in \{0, 1\}^{15}$, where $x_p = 1$ if an agreed test for principle $p$ passes. The tests are an operationalization chosen by the assessor, not part of the principles.
- **Per-letter score**: $s_L(x) = \frac{1}{|\mathcal{P}_L|} \sum_{p \in \mathcal{P}_L} x_p \in [0, 1]$ for $L \in \{F, A, I, R\}$.
- **Comparison.** Dataset $x$ **dominates** $y$ if $x_p \ge y_p$ for all $p$ and $x \neq y$. Dominance is a partial order: two datasets can be incomparable. A single score $S_w(x) = \sum_p w_p x_p$ with weights $w_p > 0$ turns it into a total ranking, and different weights $w, w'$ can rank two incomparable datasets in opposite orders. Dominance, unlike the ranking, does not depend on the weights.

## Computational representation

A toy self-assessment of two invented datasets: a spreadsheet supplement on a journal web site, and a repository deposit with a DOI, structured metadata and a license. Each principle gets a crude test of our own choosing:

```python
# Two invented datasets, described as a machine would see them.
supplement = {
    "identifier": None, "metadata": {"title": "Table S3"}, "metadata_format": "xlsx",
    "indexed_in": [], "protocol": "https", "metadata_survives_data": False,
    "term_ids": [], "linked_pids": [], "license": None, "provenance": None, "standard": None,
}
deposit = {
    "identifier": "10.99999/toy-rnaseq.v1",
    "metadata": {"identifier": "10.99999/toy-rnaseq.v1", "title": "RNA-seq of toy yeast strains",
                 "creators": ["Doe, Jane"], "description": "Counts from 4 samples",
                 "keywords": ["heat stress"], "publicationYear": 2026},
    "metadata_format": "json", "indexed_in": ["repository search", "DataCite"],
    "protocol": "https", "metadata_survives_data": True,
    "term_ids": ["ONT:0000123"],                  # invented ontology term
    "linked_pids": ["NM_000546.6"], "license": "CC-BY-4.0",
    "provenance": "pipeline 1.2.0, run 2026-03-10", "standard": "repository checklist",
}

CHECKS = {   # crude, local operationalization of each principle
    "F1": lambda d: d["identifier"] is not None,
    "F2": lambda d: len(d["metadata"]) >= 4,
    "F3": lambda d: d["identifier"] is not None and d["metadata"].get("identifier") == d["identifier"],
    "F4": lambda d: bool(d["indexed_in"]),
    "A1": lambda d: d["identifier"] is not None and d["protocol"] == "https",
    "A1.1": lambda d: d["protocol"] in {"https", "ftp"},
    "A1.2": lambda d: d["protocol"] == "https",        # supports authentication if needed
    "A2": lambda d: d["metadata_survives_data"],
    "I1": lambda d: d["metadata_format"] in {"json", "xml", "rdf"},
    "I2": lambda d: bool(d["term_ids"]),
    "I3": lambda d: bool(d["linked_pids"]),
    "R1": lambda d: len(d["metadata"]) >= 6,
    "R1.1": lambda d: d["license"] is not None,
    "R1.2": lambda d: d["provenance"] is not None,
    "R1.3": lambda d: d["standard"] is not None,
}


def assess(d: dict) -> dict[str, float]:
    passed = {p: check(d) for p, check in CHECKS.items()}
    return {letter: sum(v for p, v in passed.items() if p[0] == letter) /
            sum(1 for p in passed if p[0] == letter) for letter in "FAIR"}


print(len(CHECKS), "principles")
for name, d in (("supplement", supplement), ("deposit", deposit)):
    print(f"{name:11}", {k: round(v, 2) for k, v in assess(d).items()})
```

```text
15 principles
supplement  {'F': 0.0, 'A': 0.5, 'I': 0.0, 'R': 0.0}
deposit     {'F': 1.0, 'A': 1.0, 'I': 1.0, 'R': 1.0}
```

The supplement passes only the protocol principles (A1.1, A1.2): a web page is reachable, but without an identifier, structured metadata or a license, a program can do nothing with it. The tests are deliberately simple; real assessments need tests per community and data type.

## Worked example

> [!example] "Data available upon request" versus a deposit
> A paper (invented) states "RNA-seq data are available from the authors upon request". A second paper deposits its reads in ENA and its count matrix in a generalist repository.
> 1. **F.** Request: no identifier, nothing indexed (F1-F4 fail). Deposit: run accessions and a DOI, indexed by the archive and the DOI registry.
> 2. **A.** Request: retrieval depends on an email being answered, which is not a standardized protocol (A1 fails). Deposit: download by accession over HTTPS (A1, A1.1).
> 3. **I.** Request: whatever file arrives. Deposit: sample metadata as structured records with controlled terms (I1, I2), each sample linked to its runs and study (I3).[^ena]
> 4. **R.** Request: license and provenance unknown. Deposit: a license on the count matrix (R1.1), protocol and pipeline version in the metadata (R1.2), the archive's checklist satisfied (R1.3).
> 5. **Verdict.** The first dataset is not FAIR on any letter, even if the authors are generous. The second is FAIR on all four, and would remain so even if the samples were human and access were controlled (A1.2).

## Common misconceptions

> [!warning] "FAIR means open data"
> A1.2 allows authentication and authorization "where necessary": controlled-access human data can be FAIR, and open data posted as an unlabeled PDF table are not.[^fair] Openness is a separate choice ([[Open Science]], [[Controlled-Access Data]]).

> [!warning] "FAIR is for humans browsing a portal"
> The paper's emphasis is the reverse: machines must be able to find and use the data automatically, because humans increasingly rely on computational support to deal with data volume.[^fair]

> [!warning] "Uploading the files makes them FAIR"
> Upload gives an identifier and a protocol (F1, A1). Interoperability and reusability depend on what the submitter writes: controlled vocabularies, links, license, provenance, community standards. A repository cannot invent them.

> [!warning] "FAIR is a certification you pass or fail"
> The principles are guiding principles, aspirational by design;[^fair4rs] assessments operationalize them in different ways, and their scores are not comparable across tools.

## Exercises

> [!question] Exercise 1 (L2)
> Name the principle each practice implements: (a) a sample record uses `GO:0005739` instead of "mitochondria"; (b) a dataset page says "CC BY 4.0"; (c) after a dataset is withdrawn, its landing page explains why; (d) the processed counts link to the raw run accessions; (e) a dataset receives a DOI.

> [!success]- Solution
> (a) I2, vocabularies that follow FAIR principles (an ontology term with a persistent identifier).[^go] (b) R1.1, clear usage license. (c) A2, metadata accessible when data are not. (d) I3, qualified references to other (meta)data (and R1.2, provenance). (e) F1, globally unique and persistent identifier.[^fair]

> [!question] Exercise 2 (L2)
> Whole-genome sequences of patients are stored in a controlled-access archive: anyone can see the study description, but downloading requires approval by a data access committee. Is the dataset FAIR? Which principle makes room for this?

> [!success]- Solution
> It can be fully FAIR: the study has identifiers and searchable metadata (F), the data are retrievable through a standard protocol once authorized (A1, with A1.2 allowing authentication and authorization where necessary), and the study description stays public, so the dataset remains findable (F2-F4). FAIR is about clarity of the conditions of access and reuse, not about absence of conditions.[^fair]

> [!question] Exercise 3 (L2, Python)
> The `I3` test above accepts any string. Make it stricter: require that every linked identifier is a DOI (`10.` followed by digits, a slash and a suffix) or a versioned RefSeq accession, and rerun the assessment of `deposit` with an extra link `"see paper"`.

> [!success]- Solution
> ```python
> import re
>
> LINK_RE = re.compile(r"^(10\.\d+(?:\.\d+)*/\S+|[NX][CGMRPTW]_\d+\.\d+)$")
> CHECKS["I3"] = lambda d: bool(d["linked_pids"]) and all(LINK_RE.match(x) for x in d["linked_pids"])
>
> sloppy = dict(deposit, linked_pids=["NM_000546.6", "see paper"])
> print(assess(deposit)["I"], round(assess(sloppy)["I"], 2))
> ```
> ```text
> 1.0 0.67
> ```
> A free-text reference ("see paper") is useful to a human and opaque to a program: I3 asks for **qualified** references, i.e. typed links by identifier.

> [!question] Exercise 4 (L3, Python)
> Build two variants: `a`, the deposit without license, provenance or standard; `b`, the supplement with a license, provenance, a standard and six metadata fields. Show that neither dominates the other, and that equal weights and "reuse-first" weights (R principles count 3) rank them in opposite orders.

> [!success]- Solution
> ```python
> def vector(d: dict) -> tuple[int, ...]:
>     return tuple(int(check(d)) for check in CHECKS.values())
>
>
> def dominates(x: tuple, y: tuple) -> bool:
>     return all(p >= q for p, q in zip(x, y)) and x != y
>
>
> a = dict(deposit, license=None, provenance=None, standard=None)
> b = dict(supplement, license="CC-BY-4.0", provenance="script v1", standard="MIAME-like",
>          metadata={"title": "Table S3", "creators": ["Doe, Jane"], "description": "x",
>                    "keywords": [], "methods": "y", "units": "z"})
> va, vb = vector(a), vector(b)
> print(dominates(va, vb), dominates(vb, va))
> for w_name, w in (("equal", {p: 1 for p in CHECKS}),
>                   ("reuse-first", {p: (3 if p.startswith("R") else 1) for p in CHECKS})):
>     print(w_name, sum(w[p] * x for p, x in zip(CHECKS, va)),
>           sum(w[p] * x for p, x in zip(CHECKS, vb)))
> ```
> ```text
> False False
> equal 12 7
> reuse-first 14 15
> ```
> `a` wins on F, A, I; `b` wins on R1.1-R1.3: they are incomparable, and the ranking flips with the weights. A FAIR "score" encodes the assessor's priorities; report the per-principle vector, not just a total.

> [!question] Exercise 5 (M1)
> Take one repository of the [[Bioinformatics Lab]]. Using the FAIR4RS paper, list what has to change when going from FAIR data to FAIR software, and check the repository against your list.

> [!success]- Solution
> Software differs from data in ways the FAIR4RS authors stress: it is executable, versioned and embedded in an ecosystem of dependencies and distribution channels.[^fair4rs] Practical consequences for a Lab repository: identify each release (version DOI) and the software as a whole (concept DOI) ([[Software Release]]); describe it with citation metadata (`CITATION.cff`) and a README; state a license; declare dependencies with versions so it can be rerun; link it by identifier to the data it produces and the paper that uses it. The FAIR4RS paper's worked examples show how the principles apply to different kinds of research software;[^fair4rs] the responsibility lies with the repository's owners.

## Mastery checklist

- [ ] 1 Recognized: I can expand FAIR and say that it targets machines as well as humans.
- [ ] 2 Understood: I can state the fifteen principles, give a sequencing example for each, and explain why FAIR is not open.
- [ ] 3 Practiced: I can operationalize the principles as tests, assess datasets in code, and explain why scores depend on weights.
- [ ] 4 Applied: I made one real dataset and one Lab repository FAIR (identifier, metadata, vocabulary, links, license, provenance) and assessed them.
- [ ] 5 Explained: I can teach FAIR with its limits, and relate it to FAIR4RS for software and CARE for people and purpose.

## References

[^fair]: [[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]], *Scientific Data*, the principles and their rationale.
[^rdmkit]: [[ELIXIR RDMkit]], FAIR pages.
[^fair4rs]: [[Barker 2022 - Introducing the FAIR Principles for Research Software]], *Scientific Data*.
[^care]: [[Carroll 2020 - The CARE Principles for Indigenous Data Governance]], *Data Science Journal*.
[^ena]: [[European Nucleotide Archive]], study and sample metadata.
[^go]: [[Gene Ontology]].
[^miame]: [[Brazma 2001 - Minimum Information About a Microarray Experiment]], *Nature Genetics*.
