---
aliases:
  - Kircher et al. 2012
  - Double indexing paper
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Martin Kircher
  - Susanna Sawyer
  - Matthias Meyer
journal: Nucleic Acids Research
year: 2012
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC3245947"
access: free
---

# Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform

> [!abstract]
> Putting a sample index in both adapters of a library makes sample misidentification in pooled runs measurable; it was about 0.3 %, far higher than expected, mostly caused by mixed clusters, and double indexing removes it.

## Why this source

Pooling many indexed libraries in one run is standard, and a read assigned to the wrong sample is invisible unless the design can detect it. This paper quantified the problem, named its causes and proposed the fix (an index in each adapter), which became the usual design for sensitive applications.

## Coverage

Citation: Kircher M, Sawyer S, Meyer M. "Double indexing overcomes inaccuracies in multiplex sequencing on the Illumina platform". *Nucleic Acids Research* 40(1):e3 (2012; online 21 October 2011). PubMed 22021376. Free at PMC3245947.

| Part | Content | Vault notes |
|---|---|---|
| Design | Sample indexes in both library adapters (double indexing) | [[Sequencing Library Preparation]], [[Demultiplexing]] |
| Measurement | Sample misidentification of about 0.3 % with single indexing, orders of magnitude above expectation; a risk for rare-variant studies such as cancer genomics | [[Demultiplexing]], [[Somatic Variant Calling]] |
| Causes | Mixed clusters on the flow cell as the predominant source; also cross-contaminated indexed oligonucleotides and bulk amplification of pooled indexed libraries | [[Next-Generation Sequencing]] |
| Remedy | Double indexing removes these errors | [[Demultiplexing]] |

## How to use it

- L2: read the abstract with [[Sequencing Library Preparation]] and [[Demultiplexing]].
- L3: read the analysis of causes before pooling samples for low-frequency variant detection.

## Caveats

- Verified in this pass (web search): authors, title, journal, volume, issue, article number, dates, PubMed and PMC identifiers, and the abstract's statements in the table. The DOI was not checked, so the URL points to the PMC copy.
- Instruments with patterned flow cells introduced another mechanism of misassignment ("index hopping") after this paper; not covered here.
