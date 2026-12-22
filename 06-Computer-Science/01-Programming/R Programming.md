---
aliases:
  - R
  - R (Programming Language)
  - R Language
  - Bioconductor Programming
  - Langage R
tags:
  - type/concept
  - domain/computer-science
  - domain/statistics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Python Programming]]"
  - "[[N-Dimensional Array]]"
  - "[[Array Indexing]]"
  - "[[Data Frame]]"
  - "[[Design Matrix]]"
related:
  - "[[Split-Apply-Combine]]"
  - "[[Tidy Data]]"
  - "[[Dummy Variable]]"
  - "[[Genomic Coordinate System]]"
  - "[[Genomic Interval Arithmetic]]"
  - "[[Differential Expression Analysis]]"
  - "[[Computational Reproducibility]]"
  - "[[Value Object]]"
projects: []
sources:
  - "[[An Introduction to R (Venables)]]"
  - "[[Huber 2015 - Orchestrating High-Throughput Genomic Analysis with Bioconductor]]"
  - "[[Bioconductor]]"
  - "[[Coursera JHU - Genomic Data Science Specialization]]"
  - "[[HarvardX PH525x - Data Analysis for the Life Sciences]]"
  - "[[Bioinformatics Data Skills (Buffalo)]]"
  - "[[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]"
  - "[[Robinson 2010 - edgeR - A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data]]"
---

# R Programming

> [!abstract]
> R is the statistical language in which most genomics statistics packages (Bioconductor) are written; a Python developer needs to read and run it, which means mastering a handful of semantics that differ from Python: 1-based inclusive indexing, negative indices that exclude, vector recycling, factors with a reference level, model formulas, copy-on-modify, and the S4 containers of Bioconductor.

## Definition

**R** is "a language and environment for statistical computing and graphics"; its introductory manual derives from notes on the S language.[^rintro] Its basic objects are **vectors** (a number is a vector of length 1), indexed from 1; a **factor** is a categorical vector with a set of levels; a **data frame** is a list of equal-length columns; and statistical models are written as **formulas** such as `y ~ batch + condition`.[^rvec][^rfactor][^rlists][^rmodels] **Bioconductor** is the project of interoperable R packages for high-throughput genomic data, built on shared data structures such as the genomic ranges classes and `SummarizedExperiment`.[^huber][^bioc] The goal at L2 is to read and run that code and to reproduce its numbers in Python, not to become an R developer.

## Why it matters

- **Reference implementations.** DESeq2 and edgeR, standard tools for differential expression, are R/Bioconductor packages; their vignettes, and the methods sections citing them, are R code.[^love][^edger] Reproducing a published analysis means running it ([[Differential Expression Analysis]]).
- **Courses.** The genomic data science courses of [[Programming]] teach Bioconductor in R: the JHU course "Bioconductor for Genomic Data Science", and PH525 from "Statistics and R" to its Bioconductor module.[^jhu][^ph525]
- **A test oracle.** When a Lab project reimplements a statistic in Python, the R package is the reference: same input, same numbers (Worked example).
- **Silent traps.** Every pitfall below (an index off by one, a negative index, a reference level, a coordinate convention) produces plausible numbers, not an error.

## Core (L2)

### Vectors and indexing

```r
x <- c(10, 20, 30, 40, 50)
x[1]
x[2:4]
x[-1]
x[x > 25]
x + c(1, 2)
length(1:0)
seq_len(0)
c(1, NA, 3) > 2
mean(c(1, NA, 3))
mean(c(1, NA, 3), na.rm = TRUE)
```

```text
[1] 10
[1] 20 30 40
[1] 20 30 40 50
[1] 30 40 50
[1] 11 22 31 42 51
Warning message:
In x + c(1, 2) :
  longer object length is not a multiple of shorter object length
[1] 2
integer(0)
[1] FALSE    NA  TRUE
[1] NA
[1] 2
```

| R | Python (NumPy) | Trap |
|---|---|---|
| `x[1]` | `x[0]` | indexing starts at 1[^rindex] |
| `x[2:4]` | `x[1:4]` | `a:b` includes both ends |
| `x[-1]` | `x[1:]` | a negative index **excludes**; Python's `x[-1]` is the last element[^rindex] |
| `x[length(x)]` | `x[-1]` | last element |
| `x[x > 25]` | `x[x > 25]` | logical index, same idea ([[Array Indexing]]) |
| `x + c(1, 2)` | error | the shorter vector is **recycled**; R warns only when lengths are not multiples[^rvec] |
| `1:0` | `range(1, -1, -1)` | `1:0` counts down to `c(1, 0)`; use `seq_len(n)` and `seq_along(x)` |
| `NA` | `np.nan`, `pd.NA` | comparisons with `NA` give `NA`; `na.rm = TRUE` to skip them[^rvec] |

### Data frames, factors and the reference level

```r
samples <- data.frame(
  sample    = c("s1", "s2", "s3", "s4", "s5", "s6"),
  condition = c("WT", "KO", "WT", "KO", "WT", "KO"),
  batch     = c("A", "A", "B", "B", "A", "B"),
  expr      = c(5.1, 7.0, 5.3, 6.8, 4.9, 7.2)   # invented log2 expression of one gene
)
str(samples)
samples$condition <- factor(samples$condition)
levels(samples$condition)
X <- model.matrix(~ batch + condition, data = samples)
X[, ]
round(coef(lm(expr ~ batch + condition, data = samples)), 3)
samples$condition <- factor(samples$condition, levels = c("WT", "KO"))
round(coef(lm(expr ~ batch + condition, data = samples)), 3)
tapply(samples$expr, samples$condition, mean)
```

```text
'data.frame':	6 obs. of  4 variables:
 $ sample   : chr  "s1" "s2" "s3" "s4" ...
 $ condition: chr  "WT" "KO" "WT" "KO" ...
 $ batch    : chr  "A" "A" "B" "B" ...
 $ expr     : num  5.1 7 5.3 6.8 4.9 7.2
[1] "KO" "WT"
  (Intercept) batchB conditionWT
1           1      0           1
2           1      0           0
3           1      1           1
4           1      1           0
5           1      0           1
6           1      1           0
(Intercept)      batchB conditionWT 
       6.90        0.15       -1.85 
(Intercept)      batchB conditionKO 
       5.05        0.15        1.85 
 WT  KO 
5.1 7.0 
```

- `$` selects a column, `df[rows, cols]` indexes both dimensions; a data frame is a list of columns of equal length, like a pandas `DataFrame` ([[Data Frame]]).[^rlists]
- `factor()` stores the levels in alphabetical order unless they are given explicitly.[^rfactor] The first level is the **reference**: `model.matrix` gives an intercept and one indicator column per other level (treatment contrasts), so each coefficient is a difference from the reference.[^rmodels] Here alphabetical order made the knockout the reference: `conditionWT = -1.85` reads "wild type minus knockout". Setting `levels = c("WT", "KO")` gives the intended `conditionKO = 1.85`. Any tool that builds its design from a formula inherits this choice, including the sign of its reported fold changes ([[Design Matrix]], [[Dummy Variable]]).
- `tapply` splits a vector by a factor and applies a function to each group ([[Split-Apply-Combine]]).

### Formulas

| Formula | Columns of the design | Meaning |
|---|---|---|
| `y ~ a + b` | intercept, indicators of `a`, indicators of `b` | additive main effects |
| `~ a * b` | `a + b + a:b` | main effects plus interaction (products of indicator columns) |
| `~ 0 + a` | one indicator per level, no intercept | one mean per group |
| `~ a` with `a` numeric | intercept, `a` | a slope |

The left side is the response; a formula with no left side (`~ batch + condition`) describes only the design, as passed to `model.matrix`.[^rmodels]

### Functions do not modify their arguments

```r
center <- function(df) {
  df$expr <- df$expr - mean(df$expr)
  df
}
centered <- center(samples)
c(samples$expr[1], centered$expr[1])
```

```text
[1]  5.10 -0.95
```

Assignments inside an R function are local:[^rintro] modifying `df` leaves the caller's `samples` intact, and the result must be returned and reassigned. The same function in pandas mutates the caller's frame (Computational representation). Code ported in either direction changes behaviour silently.

## Advanced (L3)

### Bioconductor containers are S4 classes

```r
suppressPackageStartupMessages({
  library(GenomicRanges)
  library(SummarizedExperiment)
})
gr <- GRanges("chr7", IRanges(start = c(101, 251), end = c(300, 400)),
              strand = c("+", "-"))
gr
width(gr)
is(gr, "GenomicRanges")
isVirtualClass("GenomicRanges")
isGeneric("width")
```

```text
GRanges object with 2 ranges and 0 metadata columns:
      seqnames    ranges strand
         <Rle> <IRanges>  <Rle>
  [1]     chr7   101-300      +
  [2]     chr7   251-400      -
  -------
  seqinfo: 1 sequence from an unspecified genome; no seqlengths
[1] 200 150
[1] TRUE
[1] TRUE
[1] TRUE
```

- **Ranges.** Bioconductor's ranges infrastructure provides classes and algorithms for genomic intervals (arithmetic, set operations, summaries).[^huber][^buffalo] Its coordinates are **1-based and closed**: `101-300` has width 200. A BED interval `100 300` becomes `IRanges(101, 300)`, and the Lab's 0-based [[Value Object|`Interval`]] is `Interval("chr7", 100, 300)` ([[Genomic Coordinate System]]).
- **S4.** `GRanges` is a formal class, and `GenomicRanges` is a virtual class it extends; functions such as `width` are generics (`isGeneric`) dispatched on the class. Loading the package also attaches `BiocGenerics`, which announces that it masks base functions such as `intersect`, `union` and `sapply`: in Bioconductor code, those names may not mean base R.
- **`SummarizedExperiment`** holds the data of a multi-sample experiment:[^huber] assays (features × samples matrices) aligned with `rowRanges` or `rowData` (one row per feature) and `colData` (one row per sample).

![[summarized-experiment-layout.svg]]

```r
counts <- matrix(c(120L, 0L, 33L, 98L, 2L, 41L, 130L, 1L, 29L, 87L, 0L, 52L),
                 nrow = 3,
                 dimnames = list(c("geneA", "geneB", "geneC"), paste0("s", 1:4)))
cd <- DataFrame(condition = factor(c("WT", "KO", "WT", "KO"), levels = c("WT", "KO")),
                row.names = paste0("s", 1:4))
se <- SummarizedExperiment(assays = list(counts = counts), colData = cd,
                           rowRanges = GRanges("chr7", IRanges(c(101, 5001, 9001), width = 1000)))
se
assay(se[, se$condition == "KO"])
```

```text
class: RangedSummarizedExperiment 
dim: 3 4 
metadata(0):
assays(1): counts
rownames(3): geneA geneB geneC
rowData names(0):
colnames(4): s1 s2 s3 s4
colData names(1): condition
      s2 s4
geneA 98 87
geneB  2  0
geneC 41 52
```

The container enforces the invariant a hand-managed pair of tables (a count matrix and a sample sheet) does not: one subset operation cuts the assay, the sample annotations and the feature ranges together. `matrix()` fills by column, hence the order of the counts vector.

### Reproducible use from a Python project

Run R scripts non-interactively (`Rscript analysis.R`) as one step of a workflow, exchange tables through files (TSV, Parquet) rather than through a language bridge, and save `sessionInfo()` output, which records the R and package versions, next to the results ([[Computational Reproducibility]]). Pin the R version and the package versions together, and read each package's vignette for the release you use.

## Mathematical representation

**Index maps.** For a vector of length $n$, R index $i \in \{1, \dots, n\}$ is Python index $i - 1$; R's `a:b` is $\{a, \dots, b\}$, Python's `range(a - 1, b)`. R's $x[-i]$ is $x$ without element $i$; Python's `x[-i]` is element $n - i$ (0-based). This is the same arithmetic as 1-based closed versus 0-based half-open intervals: $[a, b] \mapsto [a - 1, b)$, width $b - a + 1$.

**Recycling.** For $x$ of length $m$ and $y$ of length $n \ge m$, R computes $z_k = x_{((k - 1) \bmod m) + 1} \oplus y_k$ for $k = 1, \dots, n$, and warns iff $m \nmid n$. A logical index is recycled the same way, so `x[c(TRUE, FALSE)]` takes the odd positions.

**Formula to design matrix.** A factor $f$ with levels $\ell_1$ (reference), $\ell_2, \dots, \ell_K$ contributes the columns $\mathbb{1}[f = \ell_k]$ for $k = 2, \dots, K$. `y ~ a + b` gives $X = [\mathbf{1}, A, B]$ and the least-squares coefficients $\hat\beta = \arg\min_\beta \lVert y - X\beta \rVert^2$; `a:b` adds the elementwise products of the columns of $A$ and $B$. In a one-factor model, $\hat\beta_k = \bar y_{\ell_k} - \bar y_{\ell_1}$: changing the reference changes every coefficient's meaning and the sign of a two-level contrast.

## Computational representation

The R outputs above come from R 4.3.3 with GenomicRanges 1.54.1 and SummarizedExperiment 1.32.0. The same operations in NumPy and pandas:

```python
import numpy as np
import pandas as pd

x = np.array([10, 20, 30, 40, 50])
print(x[0], x[1:4], x[1:], x[x > 25])     # R: x[1], x[2:4], x[-1], x[x > 25]
print(x[-1])                              # Python -1 is the LAST element
try:
    x + np.array([1, 2])
except ValueError as e:
    print("ValueError:", e)

samples = pd.DataFrame({
    "sample": ["s1", "s2", "s3", "s4", "s5", "s6"],
    "condition": pd.Categorical(["WT", "KO", "WT", "KO", "WT", "KO"], categories=["WT", "KO"]),
    "batch": ["A", "A", "B", "B", "A", "B"],
    "expr": [5.1, 7.0, 5.3, 6.8, 4.9, 7.2],          # invented, as in R
})
X = pd.get_dummies(samples[["batch", "condition"]], drop_first=True, dtype=float)
X.insert(0, "Intercept", 1.0)
beta, *_ = np.linalg.lstsq(X.to_numpy(), samples["expr"].to_numpy(), rcond=None)
print(dict(zip(X.columns, beta.round(3).tolist())))


def center(df: pd.DataFrame) -> pd.DataFrame:
    df["expr"] = df["expr"] - df["expr"].mean()
    return df


centered = center(samples)
print(samples["expr"].iloc[0], centered["expr"].iloc[0])
```

```text
10 [20 30 40] [20 30 40 50] [30 40 50]
50
ValueError: operands could not be broadcast together with shapes (5,) (2,) 
{'Intercept': 5.05, 'batch_B': 0.15, 'condition_KO': 1.85}
-0.9500000000000011 -0.9500000000000011
```

NumPy refuses to recycle ([[Broadcasting]] needs compatible shapes); the coefficients match R's once the reference level is the same (`categories` plays the role of `levels`, `drop_first` of treatment contrasts); and the pandas `center` changed the caller's frame.

## Worked example

> [!example] Checking a published-style coefficient in both languages
> 1. **Question.** In the six invented samples, how much higher is the knockout, adjusting for batch?
> 2. **R.** With `levels = c("WT", "KO")`, `lm(expr ~ batch + condition)` gives `conditionKO = 1.85`; with default levels the same model prints `conditionWT = -1.85`. Same fit, opposite reading.
> 3. **Python.** `Categorical(..., categories=["WT", "KO"])`, indicator columns with the first level dropped, and least squares give `condition_KO = 1.85`.
> 4. **By hand.** The raw group means differ by $7.0 - 5.1 = 1.9$. Within batch A the knockout exceeds the wild-type mean by $7.0 - 5.0 = 2.0$, within batch B by $7.0 - 5.3 = 1.7$. With one factor of two batches, least squares averages the within-batch differences with weights $n_{WT} n_{KO} / (n_{WT} + n_{KO})$, here $2/3$ in both batches, so $\hat\beta = (2.0 + 1.7)/2 = 1.85$. The batch adjustment, not a bug, explains $1.85 \ne 1.9$ ([[Design Matrix]]).
> 5. **Lesson.** Before comparing numbers across languages, align the reference level, the contrasts and the model; then agreement to rounding is the test.

## Common misconceptions

> [!warning] "`x[-1]` drops the last element"
> In R it drops the **first**. The last element is `x[length(x)]`, or `tail(x, 1)`.

> [!warning] "`for (i in 1:length(x))` is the idiom for a loop"
> On an empty vector `1:length(x)` is `1:0`, so the loop runs twice, on `x[1]` (`NA`) and `x[0]` (empty). Use `seq_along(x)` (Exercise 2).

> [!warning] "The order of factor levels is cosmetic"
> The first level is the reference of every coefficient. Alphabetical order made `KO` the reference above and flipped the sign of the effect.

> [!warning] "R functions modify their arguments like Python methods do"
> Assignments inside a function are local; the caller's data frame is unchanged unless the result is reassigned. Python code mutating a pandas frame behaves the other way.

## Exercises

> [!question] Exercise 1 (L2)
> With `x <- c(10, 20, 30, 40, 50)`, give the result and the NumPy equivalent of `x[length(x)]`, `x[c(TRUE, FALSE)]` and `x[-(1:2)]`.

> [!success]- Solution
> R prints `50`, `10 30 50` and `30 40 50`. NumPy: `x[-1]`, `x[::2]`, `x[2:]`. The middle case is recycling of a logical index: `c(TRUE, FALSE)` is repeated to length 5, with no warning although 5 is not a multiple of 2, so it keeps positions 1, 3 and 5.

> [!question] Exercise 2 (L2)
> Predict, then run: `v <- numeric(0); for (i in 1:length(v)) print(v[i])`, the same loop with `seq_along(v)`, and, for `y <- c(1, NA, 3)`, `which(y == NA)` and `which(is.na(y))`.

> [!success]- Solution
> ```text
> [1] NA
> numeric(0)
> integer(0)
> [1] 2
> ```
> The first loop runs for `i = 1` (`v[1]` is `NA`, out of range) and `i = 0` (`v[0]` is an empty vector). The `seq_along` loop prints nothing. `y == NA` is `NA` everywhere, so `which` finds nothing; `is.na` is the test for missing values.[^rvec]

> [!question] Exercise 3 (L2, R)
> For the six samples, list the columns of `model.matrix(~ batch * condition)` and `model.matrix(~ 0 + condition)` with default levels, and say what each coefficient of the second model estimates.

> [!success]- Solution
> `(Intercept) batchB conditionWT batchB:conditionWT`, and `conditionKO conditionWT`. Without intercept each level gets its own column, so the coefficients are the mean of each group, and the effect is the contrast `conditionKO - conditionWT`. In the interaction model, `conditionWT` is the WT-minus-KO difference in batch A (the reference batch) and `batchB:conditionWT` how much that difference changes in batch B.[^rmodels]

> [!question] Exercise 4 (L3)
> A peak caller writes the BED line `chr1 999 2000`. Give the `GRanges` that holds the same bases and its width, the Lab `Interval`, and the Python slice of the chromosome string. Then convert the `GRanges` `chr1:1-500` back to BED.

> [!success]- Solution
> `GRanges("chr1", IRanges(1000, 2000))`, width $2000 - 1000 + 1 = 1001$; `Interval("chr1", 999, 2000)`, length $2000 - 999 = 1001$; `chrom_seq[999:2000]`. Back: `chr1 0 500`. Rule: start $+1$ into R, $-1$ out; the end keeps its value ([[Genomic Coordinate System]], [[Genomic Interval Arithmetic]]). Check that the importer you use performs this shift; a hand-written parser must do it itself.

> [!question] Exercise 5 (L3)
> You port a per-gene statistic from an R package into a Lab library. Design the test that proves the port correct.

> [!success]- Solution
> Freeze a small fixture (a few genes, invented or public), run the R function once with `Rscript`, and commit its output table and `sessionInfo()`. The Python test reads the fixture, runs the port, and compares with a tolerance, since the two languages may use different numerical algorithms ([[Unit Testing]], [[Numerical Testing]]). Before trusting a mismatch or a match, align what differs silently: the reference level, the contrasts, the handling of `NA`, and 1-based positions in any coordinates.

## Mastery checklist

- [ ] 1 Recognized: I can read R vectors, indexing, data frames, factors and formulas, and name what Bioconductor provides.
- [ ] 2 Understood: I can explain 1-based inclusive and negative indexing, recycling, `NA` propagation, reference levels and copy-on-modify, each against its Python counterpart.
- [ ] 3 Practiced: I can run an R script that builds a design with `model.matrix`, fits `lm`, and manipulates `GRanges` and a `SummarizedExperiment`, and reproduce its numbers in Python.
- [ ] 4 Applied: I reran the R code of a published differential expression analysis and checked one result against a Python reimplementation.
- [ ] 5 Explained: I can teach the traps of porting between R and Python (indices, levels, coordinates, mutation) and how a test catches each.

## References

[^rintro]: [[An Introduction to R (Venables)]]: R as a language and environment for statistical computing and graphics, derived from notes on S and S-PLUS; assignments within functions are local.
[^rvec]: [[An Introduction to R (Venables)]], "Simple manipulations; numbers and vectors": vector arithmetic with recycling of shorter vectors, missing values (`NA`, `is.na`).
[^rindex]: [[An Introduction to R (Venables)]], "Index vectors; selecting and modifying subsets of a data set": logical, positive, negative (excluding) and character index vectors.
[^rfactor]: [[An Introduction to R (Venables)]], "Ordered and unordered factors": factors and their levels, sorted alphabetically unless specified.
[^rlists]: [[An Introduction to R (Venables)]], "Lists and data frames": data frames as lists of equal-length columns.
[^rmodels]: [[An Introduction to R (Venables)]], "Statistical models in R": formulae, contrasts (treatment contrasts relative to the first level), `lm` and model matrices.
[^huber]: [[Huber 2015 - Orchestrating High-Throughput Genomic Analysis with Bioconductor]], *Nature Methods* 12(2):115-121: Bioconductor as interoperable R packages; the ranges infrastructure; the `SummarizedExperiment` class for multi-sample experiments.
[^bioc]: [[Bioconductor]]: project description and goals.
[^buffalo]: [[Bioinformatics Data Skills (Buffalo)]]: R for exploratory data analysis and working with genomic ranges (chapters not verified).
[^jhu]: [[Coursera JHU - Genomic Data Science Specialization]]: course "Bioconductor for Genomic Data Science".
[^ph525]: [[HarvardX PH525x - Data Analysis for the Life Sciences]]: PH525.1x "Statistics and R" (no R background assumed), PH525.5x introduction to Bioconductor.
[^love]: [[Love 2014 - Moderated Estimation of Fold Change and Dispersion for RNA-Seq Data with DESeq2]]: DESeq2, an R/Bioconductor package.
[^edger]: [[Robinson 2010 - edgeR - A Bioconductor Package for Differential Expression Analysis of Digital Gene Expression Data]], *Bioinformatics* 26(1):139-140.
