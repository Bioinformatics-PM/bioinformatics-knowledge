---
aliases:
  - Tidy Format
  - Long Format
  - Long and Wide Data
  - Données rangées
tags:
  - type/concept
  - domain/statistics
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Level of Measurement]]"
  - "[[Sampling]]"
  - "[[Exploratory Data Analysis]]"
  - "[[Data Frame]]"
related:
  - "[[Split-Apply-Combine]]"
  - "[[Relational Database]]"
  - "[[Database Normalization]]"
  - "[[Count Matrix]]"
  - "[[Design Matrix]]"
  - "[[Delimited Text Format]]"
  - "[[Missing Data]]"
  - "[[Heatmap]]"
  - "[[Data Visualization]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Wickham 2014 - Tidy Data]]"
  - "[[Python for Data Analysis (McKinney)]]"
---

# Tidy Data

> [!abstract]
> A table is tidy when each column is one variable, each row is one observation, and each kind of observational unit (sample, gene, measurement) has its own table: the layout that joins, group-bys, plots and models expect.

## Definition

A dataset is a collection of **values**; each value belongs to a **variable** (all values measuring the same attribute across units) and to an **observation** (all values measured on the same unit across attributes). A dataset is **tidy** when:[^wickham]

1. each variable forms a column;
2. each observation forms a row;
3. each type of observational unit forms a table.

Any other arrangement is **messy**. Tidy datasets are easy to manipulate, model and visualize, and a small set of operations turns messy datasets into tidy ones.[^wickham]

## Why it matters

- **Every analysis starts by joining.** Counts are useless without the sample sheet that says which sample is which condition, batch and individual. The join works only if both tables share a clean key, the sample ID ([[Data Frame]]).
- **Tools assume the layout.** Grouped summaries take one column as the key ([[Split-Apply-Combine]]); plotting maps one column to each aesthetic ([[Data Visualization]]); model formulas such as `~ batch + condition` name columns of the sample table ([[Design Matrix]]).
- **Messy layouts fail silently.** A variable hidden in a sample name, a condition typed differently in two places, or a sample missing from the sheet does not raise an error: it drops rows or mislabels them.
- **Exchange formats.** Sample sheets, count tables, VCF genotype columns and result tables are delimited text files ([[Delimited Text Format]]); knowing which rule each one breaks, and why, tells you what to reshape before analysis.

## Core (L2)

### Three observational units of an RNA-seq experiment

An expression experiment measures one thing (a count) on one unit (a gene in a sample), and describes two other units: samples (condition, batch, RNA quality) and genes (symbol, length, biotype). Tidy storage gives each unit its table, linked by keys:

```mermaid
erDiagram
  SAMPLE ||--o{ MEASUREMENT : "sample_id"
  GENE ||--o{ MEASUREMENT : "gene_id"
  SAMPLE {
    string sample_id PK
    string condition
    string batch
    float rin
  }
  GENE {
    string gene_id PK
    string symbol
    int length
  }
  MEASUREMENT {
    string gene_id FK
    string sample_id FK
    int count
  }
```

The sheet has one row per sample; the gene table one row per gene; the measurement table one row per (gene, sample) pair, the **long** layout. The familiar count matrix, one row per gene and one column per sample, is the **wide** layout of the measurement table ([[Count Matrix]]).

### Five common ways to be messy

Wickham lists five recurring problems.[^wickham] Each has a bioinformatics instance:

| Problem | Instance | Tidy fix |
|---|---|---|
| Column headers are values, not variable names | count matrix with sample IDs as headers | melt to (gene, sample, count) |
| Multiple variables stored in one column | sample name `liver_heat_2` holds tissue, condition and replicate | split into three columns, or keep the name as a key and store the variables in the sheet |
| Variables stored in both rows and columns | qPCR export with a row per (sample, metric) and metrics `Ct`, `Tm` as values | pivot the metric names into columns: (sample, gene, Ct, Tm) |
| Multiple types of observational unit in one table | long count table repeating gene length and patient age on every row | one table per unit, joined on demand |
| One observational unit stored in multiple tables | counts of the same library in one file per sequencing lane | stack the files, with a `lane` column, then sum per sample |

### Wide is not wrong

The wide count matrix breaks rule 1 (sample IDs are values stored as headers), yet it is the standard exchange format, for good reasons: a fully crossed design (every gene in every sample) fits a rectangle with no repetition, and matrix computations (normalization, [[Principal Component Analysis]], [[Heatmap]]) need exactly that rectangle. The working rule is to keep the matrix **together with** a tidy sample table and a tidy gene table, keyed by the matrix's column and row names, and to reshape to long whenever you join, group or plot. The reshaping operations (`melt`, `pivot`, and why `pivot_table` can silently average) are in [[Split-Apply-Combine]].[^mck8]

### Joining the sample sheet to the counts

The join is many-to-one: many measurements per sample, one sheet row per sample. It is correct only if:

1. **the key is unique in the sheet** (a duplicated sample row multiplies measurement rows);
2. **the key sets match**: every count column has a sheet row and, if not, you decide what a sample without counts (a failed library) or counts without a sample row means;
3. **the spellings match**: `S01` and `S1`, or `heat` and `Heat`, are different keys;
4. **the order matches** whenever a tool pairs matrix columns with sheet rows by position instead of by name.

[[Data Frame]] shows how to make pandas enforce rule 1 with `validate="many_to_one"`; the checks themselves come from the tidy principle, not from the library.[^mck8]

## Advanced (L3)

### Tidy data and normal forms

Tidy data is Codd's third normal form restated in statistical language, for a single dataset rather than the many connected tables of a relational database.[^wickham] Rule 3 has a precise meaning: in the long table keyed by (gene, sample), a symbol depends on the gene alone and a condition on the sample alone. Attributes that depend on only part of a composite key are exactly what normalization moves to their own table ([[Database Normalization]], [[Relational Database]]). Storing them in the long table repeats each fact once per row, and repeated facts can disagree (Exercise 5).

### What counts as an observation depends on the question

Six patients each give a tumour and a normal sample. For a paired difference, the observation is the patient and "expression in tumour" and "expression in normal" are two variables: one row per patient is tidy, and the difference is a column operation. For a model `~ patient + tissue`, the observation is the sample and tissue is a variable: one row per sample is tidy. The same numbers are tidy in two layouts, for two analyses. Tidiness is a property of a table relative to the unit you analyze, which is why the choice of unit ([[Sampling]]) comes first.

### Over-long tables

The opposite error stacks everything into (entity, attribute, value) triples: a `metric` column holding `count`, `TPM` and `RIN` and a `value` column of mixed meaning. Different variables now share a column, with different units and levels of measurement ([[Level of Measurement]]), and every analysis must pivot them back. Long is tidy only when each row is one observation of the same variables.

## Mathematical representation

- **Values, variables, observations.** A dataset is a set $V$ of values with two maps, $\mathrm{var} : V \to A$ (attributes) and $\mathrm{obs} : V \to O$ (observations). A tidy table is the array $T_{o,a}$ = the value $v$ with $\mathrm{obs}(v) = o$ and $\mathrm{var}(v) = a$: rows indexed by $O$, columns by $A$, at most one value per cell.
- **Wide and long.** A count matrix is a function $x : G \times S \to \mathbb{N}$ on genes $G$ and samples $S$. Its long form is the set of triples $\{(g, s, x(g, s))\}$, with $|G|\,|S|$ rows; going back requires (gene, sample) to be a key ([[Split-Apply-Combine#Mathematical representation]]).
- **Keys and dependencies.** In the long table with key $(g, s)$, the functional dependencies $g \to \text{symbol}$ and $s \to \text{condition}$ are **partial dependencies** on the key. Rule 3 removes them: the gene table has key $g$, the sample table key $s$.
- **The join.** With a sheet $f : S' \to \text{attributes}$, joining the long table to the sheet on $s$ is well defined (many-to-one) if $s$ is a key of the sheet, and keeps all $|G|\,|S|$ rows if and only if $S \subseteq S'$.

## Computational representation

Standard library first, on an invented count export and sample sheet: melt the matrix, check the sample names against the sheet, check the key sets, join and summarize.

```python
import csv, io
from collections import defaultdict

counts_csv = """gene_id,symbol,liver_ctrl_1,liver_ctrl_2,liver_heat_1,liver_heat_2
g1,hspA,50,61,900,870
g2,actB,400,380,410,395
g3,orfX,0,3,1,0
"""
sheet_csv = """sample_id,tissue,condition,replicate,batch,rin
liver_ctrl_1,liver,ctrl,1,A,9.1
liver_ctrl_2,liver,ctrl,2,B,8.7
liver_heat_1,liver,heat,1,A,9.0
liver_heat_2,liver,heat,2,B,
liver_heat_3,liver,heat,3,B,8.8
"""
rows = list(csv.DictReader(io.StringIO(counts_csv)))
sample_cols = [c for c in rows[0] if c not in ("gene_id", "symbol")]   # values hidden in headers

# Rule 3: one table per type of observational unit
genes = {r["gene_id"]: r["symbol"] for r in rows}                         # unit: gene
long = [(r["gene_id"], s, int(r[s])) for r in rows for s in sample_cols]  # unit: gene x sample
sheet = {r["sample_id"]: r for r in csv.DictReader(io.StringIO(sheet_csv))}  # unit: sample

# The sample name packs three variables: check them against the sheet
for s in sample_cols:
    tissue, condition, rep = s.split("_")
    assert (tissue, condition, rep) == (sheet[s]["tissue"], sheet[s]["condition"], sheet[s]["replicate"]), s

print(len(long), "rows | only in sheet:", sorted(set(sheet) - set(sample_cols)),
      "| only in counts:", sorted(set(sample_cols) - set(sheet)))

by = defaultdict(list)                                    # many-to-one join, then group
for g, s, n in long:
    by[(genes[g], sheet[s]["condition"])].append(n)
print({k: sum(v) / len(v) for k, v in by.items() if k[0] == "hspA"})

import pandas as pd
wide = pd.read_csv(io.StringIO(counts_csv))
tidy = wide.drop(columns="symbol").melt(id_vars="gene_id", var_name="sample_id", value_name="count")
sh = pd.read_csv(io.StringIO(sheet_csv), dtype={"replicate": str})
ann = tidy.merge(sh, on="sample_id", how="left", validate="many_to_one")
print(ann.shape, "missing rin:", int(ann["rin"].isna().sum()))
print(ann.pivot_table(index="gene_id", columns="condition", values="count", aggfunc="mean"))
```

Output:

```text
12 rows | only in sheet: ['liver_heat_3'] | only in counts: []
{('hspA', 'ctrl'): 55.5, ('hspA', 'heat'): 885.0}
(12, 8) missing rin: 3
condition   ctrl   heat
gene_id                
g1          55.5  885.0
g2         390.0  402.5
g3           1.5    0.5
```

`liver_heat_3` has a sheet row but no counts (a failed library): the key check reports it instead of letting it vanish. The one missing RIN of `liver_heat_2` appears three times in the joined table, once per gene: sample-level facts belong in the sample table, and are summarized there ([[Missing Data]]).

## Worked example

> [!example] Tidying a messy expression export (invented)
> A core facility returns one file: `gene_id, symbol, length, liver_ctrl_1, liver_ctrl_2, liver_heat_1, liver_heat_2`, and the lab keeps a sheet with RIN and batch per sample.
>
> 1. **Units.** Genes (`symbol`, `length`), samples (tissue, condition, replicate, batch, RIN), measurements (count per gene and sample).
> 2. **Problems.** Headers are values (sample IDs, problem 1); the sample name stores three variables (problem 2); gene attributes share a table with measurements (problem 4).
> 3. **Gene table.** `gene_id, symbol, length`, one row per gene, `gene_id` unique.
> 4. **Measurement table.** Melt the sample columns: `gene_id, sample_id, count`, $|G| \times 4$ rows. Keep the wide matrix too if the next step is normalization or PCA.
> 5. **Sample table.** The sheet, keyed by `sample_id`; parse the names and assert that tissue, condition and replicate agree with it.
> 6. **Checks before analysis.** Unique keys in the sheet and gene table; same sample set in counts and sheet; spelling of conditions; for tools that pair by position, matrix columns reordered to the sheet's order.

## Common misconceptions

> [!warning] "Tidy means long"
> Long is tidy only if each row is one observation of the same variables. A table with a `metric` column mixing counts, TPM and RIN is long and messy: variables are stored in rows.

> [!warning] "A wide count matrix is messy, so it must be converted"
> The matrix breaks rule 1, but it is the right structure for a fully crossed design and for linear algebra. What must not happen is storing sample attributes inside it (in names) or beside it in the same table; keep a tidy sample table keyed by the column names.

> [!warning] "Tidying is cosmetic"
> Layout decides whether joins keep or drop rows, whether a group-by sees one condition or two spellings of it, and whether a model can find its covariates. Most silent errors of an analysis begin in an untidy sample sheet.

## Exercises

> [!question] Exercise 1 (L2)
> For each table, name the observational units and which of the five problems it has: (a) a VCF genotype section, one row per variant and one column per sample; (b) qPCR results with columns `sample, condition, A_Ct, A_Tm, B_Ct, B_Tm` for genes A and B; (c) a long table `gene_id, sample_id, count, gene_length, patient_age`; (d) `lane1_counts.tsv` and `lane2_counts.tsv` with identical layouts.

> [!success]- Solution
> (a) Units: variant, sample, genotype call (variant × sample); headers are values, problem 1. As for count matrices, this is a deliberate wide storage format. (b) Units: sample, and measurement (sample × gene); headers combine a value (gene A or B) and a variable name (Ct, Tm), problems 1 and 2. Tidy: sample table `sample, condition` and measurement table `sample, gene, Ct, Tm`. (c) Three units (gene, sample or patient, measurement) in one table, problem 4: `gene_length` belongs to a gene table and `patient_age` to a sample or patient table. (d) One unit in two tables, problem 5: stack them with a `lane` column, then sum per gene and sample.

> [!question] Exercise 2 (L2)
> A study has 3 tissues × 2 conditions × 3 replicates, and 15,000 genes. How many rows do the long measurement table and the sample table have? If the condition were stored as a column of the long table, how many copies of how many facts would it hold?

> [!success]- Solution
> $3 \times 2 \times 3 = 18$ samples, so the sample table has 18 rows and the long table $15\,000 \times 18 = 270\,000$ rows. A condition column in the long table would store 270,000 copies of 18 facts (15,000 per sample). One typo among them creates a third condition for some genes only: the tidy design stores each fact once.

> [!question] Exercise 3 (L2)
> Sample names follow `tissue_condition_replicate`, but one is `liver_heat-shock_2`. What happens if you split names on `_` to get the variables? What is the safer design?

> [!success]- Solution
> Splitting gives `liver`, `heat-shock`, `2` for that sample and `heat` for the others: a new condition level appears, and grouping by condition creates a group of one. If a name contains an extra `_`, the split even yields four fields and shifts the variables. Safer: treat the sample name as an opaque key and record tissue, condition and replicate as columns of the sheet, with controlled vocabularies; if names are parsed, assert that the parsed values agree with the sheet, as in the code above.

> [!question] Exercise 4 (L3)
> Six patients each give a tumour and a normal sample of one protein. Write the tidy table for a paired difference and the tidy table for a model `~ patient + tissue`. Are both tidy?

> [!success]- Solution
> Paired difference: one row per patient, columns `patient, normal, tumour`, and the difference is `tumour - normal` (6 rows). Model: one row per sample, columns `patient, tissue, value` (12 rows). Both are tidy, for different observational units: the patient in the first analysis, the sample in the second. Choosing the unit is part of the analysis, not of the file.

> [!question] Exercise 5 (L3, Python)
> A long table stores `(gene_id, sample_id, count, symbol, condition)` on every row. Write a function that finds keys mapped to more than one value, and apply it to check $\text{gene\_id} \to \text{symbol}$ and $\text{sample\_id} \to \text{condition}$ on the invented rows below. What does rule 3 prevent?

> [!success]- Solution
> ```python
> from collections import defaultdict
> long_rows = [  # (gene_id, sample_id, count, symbol, condition), invented
>     ("g1", "S1", 50, "hspA", "ctrl"), ("g1", "S2", 900, "hspA", "heat"),
>     ("g2", "S1", 400, "actB", "ctrl"), ("g2", "S2", 410, "ACTB", "heat"),
>     ("g3", "S1", 0, "orfX", "ctrl"), ("g3", "S2", 1, "orfX", "ctrl"),
> ]
>
> def violations(rows, key, attr):
>     """Values of `key` that map to more than one value of `attr` (broken dependency key -> attr)."""
>     seen = defaultdict(set)
>     for r in rows:
>         seen[r[key]].add(r[attr])
>     return {k: sorted(v) for k, v in seen.items() if len(v) > 1}
>
> print(violations(long_rows, 0, 3), violations(long_rows, 1, 4))
> # {'g2': ['ACTB', 'actB']} {'S2': ['ctrl', 'heat']}
> ```
>
> Gene g2 has two spellings of its symbol, and sample S2 is "heat" on two rows and "ctrl" on one: a group-by condition would put part of S2 in each group. These contradictions exist only because gene and sample facts are repeated on measurement rows. With one gene table and one sample table (rule 3), each fact is stored once and cannot disagree with itself.

## Mastery checklist

- [ ] 1 Recognized: I can state the three rules and name the observational units of a sequencing experiment.
- [ ] 2 Understood: I can name the five common messy layouts, explain why the wide count matrix is acceptable and what a many-to-one join requires.
- [ ] 3 Practiced: I can reshape between long and wide, split packed variables, check keys and join a sample sheet to counts, in plain Python and in pandas.
- [ ] 4 Applied: in [[10-genomic-pipeline]], sample sheets, count tables and result tables follow the three rules, and every join is checked for key uniqueness and matching sets.
- [ ] 5 Explained: I can teach the link between tidy data and normal forms, why the observational unit depends on the analysis, and why over-long tables are as messy as wide ones.

## References

[^wickham]: [[Wickham 2014 - Tidy Data]], Wickham H, *Journal of Statistical Software* 59(10):1-23 (values, variables and observations; the three rules; the five common problems of messy datasets; tidy data as Codd's third normal form in statistical language).
[^mck8]: [[Python for Data Analysis (McKinney)]], 3rd ed. (2022), ch. 8 "Data Wrangling: Join, Combine, and Reshape" (database-style joins with `merge`, `melt` and `pivot`).
