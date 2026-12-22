---
aliases:
  - Ziemann et al. 2016
  - Excel gene name errors
tags:
  - type/source
  - domain/bioinformatics
  - domain/scientific-practice
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Mark Ziemann
  - Yotam Eren
  - Assam El-Osta
journal: Genome Biology
year: 2016
url: "https://doi.org/10.1186/s13059-016-1044-7"
access: free
---

# Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature

> [!abstract]
> A systematic screen of supplementary spreadsheets showing that about one fifth of papers with Excel gene lists contain gene symbols silently converted into dates or numbers.

## Why this source

It quantifies a failure that every bioinformatician meets: opening a gene list in a spreadsheet converts symbols such as `SEPT2` and `MARCH1` into dates. The paper turns an anecdote into a measured error rate in published data, and is the reference for why gene identifiers must be validated after any spreadsheet step ([[Identifier Mapping]], [[Reproducibility]]).

## Coverage

Citation: Ziemann M, Eren Y, El-Osta A. "Gene name errors are widespread in the scientific literature". *Genome Biology* 17:177 (2016). doi:10.1186/s13059-016-1044-7.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Spreadsheet software converts some gene symbols to dates (`SEPT2` → `2-Sep`, `MARCH1` → `1-Mar`) | [[Identifier Mapping]] |
| Method | Programmatic screen of 35,175 supplementary Excel files from 18 journals (2005-2015), containing 7,467 gene lists attached to 3,597 papers | [[Identifier Mapping]] |
| Result | Gene name errors in 19.6 % of the papers with Excel gene lists | [[Reproducibility]] |

## How to use it

- L2: read the abstract and the examples, then check one of your own gene lists for date-like values.
- L3: add a validation step to any pipeline that reads tables edited by people ([[10-genomic-pipeline]]).

## Caveats

- Measures one error class (automatic conversion by spreadsheets) in supplementary files, not errors in the analyses themselves.
- A later study by the same group reported that the problem persisted; it is not cited here because it was not verified in this pass.
- Verified in this pass (web search): authors' surnames, title, journal, article number, year, DOI, the screen's size and journals, the error rate and the two examples. Authors' first names were not checked against the article.
