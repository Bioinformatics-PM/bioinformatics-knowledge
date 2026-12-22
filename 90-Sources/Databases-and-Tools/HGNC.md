---
aliases:
  - HUGO Gene Nomenclature Committee
  - genenames.org
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: database
tier: A
authors: []
institution: HUGO Gene Nomenclature Committee
year: 2023
edition:
url: https://www.genenames.org
access: free
---

# HGNC

> [!abstract]
> The HUGO Gene Nomenclature Committee and its website genenames.org: the authority that approves a unique symbol and name for each human gene and assigns each gene a stable HGNC identifier.

## Why this source

Gene symbols are how biologists talk about genes, and they are also the most error-prone identifiers in data files: they change, have aliases, and collide. HGNC is the reference that says which symbol is approved for a human gene, which symbols it replaced and which aliases point to it, and it provides the stable HGNC ID that should be stored instead of a symbol. It is the source for symbol resolution in [[Identifier Mapping]].

## Coverage

Key publication: Seal RL et al. "Genenames.org: the HGNC resources in 2023". *Nucleic Acids Research* 51(D1) (2023). At that release the database held more than 43,000 approved gene symbols, more than 19,200 of them for protein-coding genes.

| Part | Content | Vault notes |
|---|---|---|
| Symbol reports | Approved symbol and name, HGNC ID, chromosomal location, gene-group membership | [[Identifier Mapping]], [[Gene]] |
| HGNC IDs | Stable identifiers; resources citing human genes at scale are encouraged to use them | [[Identifier Mapping]], [[Accession Number]] |
| Multi-Symbol Checker | Checks input symbols against approved, previous, withdrawn and alias symbols | [[Identifier Mapping]] |
| Licence | All data released under CC0 | [[FAIR Principles]] |

## How to use it

- L2: look up a gene you know, note its HGNC ID, previous symbols and aliases, and check a list of symbols with the Multi-Symbol Checker before merging tables.
- L3: store HGNC IDs in [[bio-core]] objects and resolve user-supplied symbols through approved, previous and alias tables, reporting ambiguous ones.

## Caveats

- Human genes only; other vertebrate nomenclature committees and model-organism databases name other species' genes.
- Symbols change between releases: record the download date with any symbol table.
- Verified in this pass (web search): the 2023 paper's title, journal, volume and issue, first author, the counts above, the HGNC ID recommendation, the Multi-Symbol Checker's behaviour and the CC0 licence. Page numbers and the hosting institution were not checked.
