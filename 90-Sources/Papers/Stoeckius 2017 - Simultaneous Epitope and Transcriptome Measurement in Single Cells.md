---
aliases:
  - CITE-seq
  - Stoeckius 2017
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Marlon Stoeckius
  - Christoph Hafemeister
  - William Stephenson
  - Brian Houck-Loomis
  - Pratip K. Chattopadhyay
  - Harold Swerdlow
  - Rahul Satija
  - Peter Smibert
journal: Nature Methods
year: 2017
url: "https://pubmed.ncbi.nlm.nih.gov/28759029/"
access: free
---

# Stoeckius 2017 - Simultaneous Epitope and Transcriptome Measurement in Single Cells

> [!abstract]
> The paper that introduced CITE-seq: antibodies tagged with DNA oligonucleotides let a single-cell sequencing run count surface proteins and transcripts in the same cells.

## Why this source

Immune cell types were defined for decades by surface proteins (CD markers) measured by flow cytometry, while single-cell RNA-seq measures transcripts. CITE-seq puts both readouts on the same cell, which makes it the reference point whenever a note must explain how protein markers and marker genes relate in single-cell data.

## Coverage

Citation: Stoeckius M, Hafemeister C, Stephenson W, Houck-Loomis B, Chattopadhyay PK, Swerdlow H, Satija R, Smibert P. "Simultaneous epitope and transcriptome measurement in single cells". *Nature Methods* 14(9):865-868 (2017). doi:10.1038/nmeth.4380. PMID 28759029.

| Part | Content | Vault notes |
|---|---|---|
| Method | Oligonucleotide-labeled antibodies against surface proteins, read out by sequencing together with the transcriptome of each cell | [[Single-Cell RNA Sequencing]], [[Antibody]] |
| Compatibility | Works with existing droplet-based single-cell workflows and scales with their throughput | [[Single-Cell RNA Sequencing]] |
| Application | Surface proteins and transcriptomes of immune cells profiled together | [[Lymphocyte]], [[Cell Type Annotation]] |

Cited in [[Lymphocyte]].

## How to use it

- **L3**: read the abstract and the first figure after [[Lymphocyte]], to see how a cytometry panel becomes a count matrix.
- **M1**: before annotating a multimodal dataset, compare clusters built from RNA alone with clusters built from the protein counts.

## Caveats

- The method has since been extended and commercialized in several variants; check current protocols before planning an experiment.
- Verified in this pass (web search of the PubMed record and abstract excerpts): authors, title, journal, volume, issue, pages, DOI, PMID, the principle of oligonucleotide-tagged antibodies, compatibility with existing workflows and the application to immune cells. Quantitative results in the body (number of proteins and cells, resolution of specific subsets) were not checked.
