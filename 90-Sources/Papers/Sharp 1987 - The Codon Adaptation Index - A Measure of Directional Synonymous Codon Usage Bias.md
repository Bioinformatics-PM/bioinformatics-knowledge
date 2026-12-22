---
aliases:
  - Sharp and Li 1987
  - CAI paper
  - Codon Adaptation Index
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: paper
tier: S
authors:
  - Paul M. Sharp
  - Wen-Hsiung Li
journal: Nucleic Acids Research
year: 1987
url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC340524"
access: free
---

# Sharp 1987 - The Codon Adaptation Index - A Measure of Directional Synonymous Codon Usage Bias

> [!abstract]
> The paper that defined the codon adaptation index (CAI): a gene's codons scored against the codon usage of a reference set of highly expressed genes of the same species.

## Why this source

CAI is the most used single number for how strongly a gene uses the codons favoured in highly expressed genes, and the paper also sets out its intended uses.

## Coverage

Citation: Sharp PM, Li WH. "The codon Adaptation Index: a measure of directional synonymous codon usage bias, and its potential applications". *Nucleic Acids Research* 15(3):1281-1295 (1987). PMID 3547335, free at PMC340524.

| Part | Content | Vault notes |
|---|---|---|
| Definition | Weights of codons from a reference set of highly expressed genes; a gene's index from the codons it uses | [[Codon Usage Bias]] |
| Applications | Predicting expression level, assessing the adaptation of viral genes to their hosts, comparing codon usage across organisms | [[Codon Usage Bias]], [[Gene Expression]] |

## How to use it

- L2: read the definition section with [[Codon Usage Bias]] and recompute an index by hand.

## Caveats

- The relative synonymous codon usage (RSCU) on which CAI builds was introduced earlier by Sharp and colleagues (1986); that paper is not a vault source.
- A small reference set can leave some codon weights at zero, a known practical problem; implementations differ in how they handle it.
- Verified in this pass (web search): citation, PMID and PMC record, the definition from a reference set of highly expressed genes and the applications listed in the abstract. The exact formula is given in the vault in its standard form.
