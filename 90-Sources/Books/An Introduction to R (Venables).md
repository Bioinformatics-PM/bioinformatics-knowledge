---
aliases:
  - R-intro
  - An Introduction to R
  - Notes on R
tags:
  - type/source
  - domain/computer-science
  - domain/statistics
  - level/L1
  - level/L2
kind: book
tier: A
authors:
  - W. N. Venables
  - D. M. Smith
  - R Core Team
institution: R Core Team (The R Project for Statistical Computing)
year: 2026
edition: "manual for R 4.6.1"
url: "https://cran.r-project.org/doc/manuals/r-release/R-intro.html"
access: free
---

# An Introduction to R (Venables)

> [!abstract]
> The official introductory manual of R, maintained by the R Core Team and distributed with every R release: vectors and indexing, factors, arrays, lists and data frames, functions, statistical models and graphics.

## Why this source

It is the R counterpart of the Python Tutorial in [[Python Documentation]]: written and versioned by the developers of the language, so it is where statements about R's semantics (indexing, recycling, missing values, factor levels, model formulae) are checked. It derives from notes on S and S-PLUS written by Bill Venables and David M. Smith at the University of Adelaide in 1990-1992, later maintained by the R Core Team. The release copy describes R as "a language and environment for statistical computing and graphics".

## Coverage

Sections are cited by title: their numbering differs between editions.

| Section | Content | Vault notes |
|---|---|---|
| "Simple manipulations; numbers and vectors" | Vectors and assignment, vector arithmetic and recycling, sequences, logical vectors, missing values | [[R Programming]] |
| "Index vectors; selecting and modifying subsets of a data set" | Logical, positive, negative (exclusion) and character index vectors | [[R Programming]], [[Array Indexing]] |
| "Ordered and unordered factors" | Factors and their levels | [[R Programming]], [[Dummy Variable]] |
| "Lists and data frames" | Lists, data frames as lists of equal-length columns | [[R Programming]], [[Data Frame]] |
| "Statistical models in R" | Model formulae, contrasts, linear models and generic functions | [[R Programming]], [[Design Matrix]] |

## How to use it

- L2: read the vector, indexing, factor and data frame sections in one sitting with an R console open, then "Statistical models in R" with [[Design Matrix]].
- Use the release copy matching your R version; the manual is also installed locally with R.

## Caveats

- Terse, and it predates the tidyverse and Bioconductor idioms; pair it with the courses of [[Programming]] for applied work.
- Verified in this pass: title, authors and the S/S-PLUS origin, R Core Team copyright, the release URL (manual for R 4.6.1, 2026-06-24), the one-line description of R, and the five section titles above (checked in more than one edition).
