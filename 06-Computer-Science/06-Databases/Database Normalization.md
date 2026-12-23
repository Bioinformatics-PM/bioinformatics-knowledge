---
aliases:
  - Normal Form
  - Functional Dependency
  - Boyce-Codd Normal Form
  - BCNF
  - Third Normal Form
  - 3NF
  - Denormalization
  - Normalisation des bases de données
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Relational Database]]"
  - "[[SQL]]"
  - "[[Relational Algebra]]"
  - "[[Entity-Relationship Model]]"
  - "[[Function]]"
related:
  - "[[Tidy Data]]"
  - "[[Data Frame]]"
  - "[[Columnar Storage]]"
  - "[[Database Index]]"
  - "[[Count Matrix]]"
  - "[[Laboratory Information Management System]]"
  - "[[Accession Number]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Codd 1970 - A Relational Model of Data for Large Shared Data Banks]]"
  - "[[Database System Concepts (Silberschatz)]]"
  - "[[Wickham 2014 - Tidy Data]]"
---

# Database Normalization

> [!abstract]
> Normalization stores each fact once: it finds which columns determine which (functional dependencies) and splits a table until every determinant is a key, so that a renamed gene or a corrected sample label is changed in one row instead of drifting apart in thousands.

## Definition

A **functional dependency** (FD) $X \to Y$ holds on a relation when any two tuples that agree on the attributes $X$ also agree on $Y$.[^silb] Codd's 1970 paper defined a **normal form** in which no value is itself a relation (later called first normal form, 1NF).[^codd] Higher normal forms restrict which dependencies may hold: in **Boyce-Codd normal form** (BCNF), the left side of every non-trivial FD is a superkey; **third normal form** (3NF) also allows $X \to A$ when $A$ belongs to some candidate key; **second normal form** (2NF) forbids non-key attributes that depend on part of a candidate key.[^silb] **Normalization** decomposes a relation into projections that can be joined back exactly (a **lossless** decomposition) and, ideally, still let every dependency be checked within one table (**dependency preservation**).[^silb]

## Why it matters

- **Update anomalies in expression tables.** In a flat table with one row per (sample, gene) that also carries the gene symbol and the sample condition, a symbol appears once per sample. A rename applied to some rows only leaves two symbols for one gene, and a later `GROUP BY symbol` splits the gene in two.
- **QC of merged sample sheets.** "Each sample has one tissue" is an FD; testing it on a merged spreadsheet is a one-line query that catches label conflicts before they reach an analysis ([[10-genomic-pipeline]], [[Laboratory Information Management System]]).
- **Tidy data is normalized data.** Tidy data is Codd's third normal form restated for a single dataset in statistical language ([[Tidy Data]]).[^wickham]
- **Deliberate denormalization.** Model fitting and dashboards want one wide table, and column stores compress the resulting repetition well ([[Columnar Storage]]). The rule is to derive such tables from the normalized source, never to edit them.

## Core (L2)

**Anomalies.** The flat table `expr(sample_id, condition, gene_id, symbol, chrom, count)` (values invented, as in [[Relational Database]]) satisfies

$$\texttt{sample\_id} \to \texttt{condition}, \qquad \texttt{gene\_id} \to \texttt{symbol}, \texttt{chrom}, \qquad (\texttt{sample\_id}, \texttt{gene\_id}) \to \texttt{count}.$$

> [!tip] In plain words
> Read each arrow as "determines": knowing the left side is enough to know the right side. The sample alone gives its condition, the gene alone gives its symbol and chromosome, but a count needs both the sample and the gene.

Its key is `(sample_id, gene_id)`, and it suffers the three classic anomalies:

- **update**: renaming a gene must touch one row per sample, and a partial update leaves two symbols;
- **insertion**: a gene with no measurement yet cannot be stored without inventing a sample;
- **deletion**: deleting the last measurement of a gene deletes its symbol and chromosome.

**The normal forms**, from weakest to strongest; each implies the previous one:[^silb][^codd]

| Form | Condition | Violated in `expr` by |
|---|---|---|
| 1NF | Every value is atomic (no lists, no nested tables) | (holds, unless `count` held a list per replicate) |
| 2NF | 1NF, and no non-key attribute depends on a proper part of a candidate key | `sample_id → condition`, `gene_id → symbol` |
| 3NF | For every non-trivial $X \to A$: $X$ is a superkey or $A$ is part of a candidate key | the same two FDs (also any transitive chain key → $B$ → $C$) |
| BCNF | For every non-trivial $X \to Y$: $X$ is a superkey | the same two FDs |

**Decomposing.** Each FD whose left side is not a key gets its own table, keyed by that left side:

```mermaid
flowchart LR
    E["expr(sample_id, condition, gene_id, symbol, chrom, count)"]
    E -->|"sample_id → condition"| S["sample(sample_id, condition)"]
    E -->|"gene_id → symbol, chrom"| G["gene(gene_id, symbol, chrom)"]
    E -->|"(sample_id, gene_id) → count"| M["measurement(sample_id, gene_id, count)"]
```

The result is the three-table schema of [[Relational Database]]; every determinant is now a key, so it is in BCNF. A decomposition of $R$ into $R_1, R_2$ is lossless if the shared attributes $R_1 \cap R_2$ functionally determine all of $R_1$ or all of $R_2$, that is, if they form a key of one side.[^silb] Here `sample_id` is the key of `sample` and `gene_id` of `gene`.

**Reasoning with FDs in code.** The **closure** $X^+$ is the set of attributes determined by $X$: start from $X$ and add the right side of every FD whose left side is already included, until nothing changes. $X$ is a superkey iff $X^+$ contains every attribute, which gives keys and BCNF tests:

```python
from itertools import combinations

def closure(attrs, fds):
    """Attribute closure X+ under functional dependencies fds = [(lhs, rhs), ...]."""
    result = set(attrs)
    changed = True
    while changed:
        changed = False
        for lhs, rhs in fds:
            if set(lhs) <= result and not set(rhs) <= result:
                result |= set(rhs)
                changed = True
    return result

def candidate_keys(schema, fds):
    keys = []
    for k in range(1, len(schema) + 1):
        for combo in combinations(sorted(schema), k):
            if closure(combo, fds) >= set(schema) and not any(set(key) <= set(combo) for key in keys):
                keys.append(combo)
    return keys

def bcnf_violations(schema, fds):
    return [(l, r) for l, r in fds
            if not set(r) <= set(l) and not closure(l, fds) >= set(schema)]

def third_nf_violations(schema, fds):
    prime = {a for key in candidate_keys(schema, fds) for a in key}
    return [(l, r) for l, r in bcnf_violations(schema, fds) if not set(r) - set(l) <= prime]

EXPR = ["sample_id", "condition", "gene_id", "symbol", "chrom", "count"]
F = [(["sample_id"], ["condition"]),
     (["gene_id"], ["symbol", "chrom"]),
     (["sample_id", "gene_id"], ["count"])]
print(sorted(closure(["gene_id"], F)))
print(candidate_keys(EXPR, F))
print(bcnf_violations(EXPR, F))
```

```text
['chrom', 'gene_id', 'symbol']
[('gene_id', 'sample_id')]
[(['sample_id'], ['condition']), (['gene_id'], ['symbol', 'chrom'])]
```

The two violations are exactly the two tables split off above. Candidate keys are searched by increasing size and only minimal ones kept; the search is exponential in the number of attributes, which is irrelevant for real schemas of a dozen columns.

## Advanced (L3)

**3NF or BCNF.** A lab rule (invented): each sample is processed for a given assay by one technician, and each technician is trained on exactly one assay. On `assignment(sample_id, assay, technician)`:

```python
ASSIGN = ["sample_id", "assay", "technician"]
H = [(["sample_id", "assay"], ["technician"]), (["technician"], ["assay"])]
print(candidate_keys(ASSIGN, H))
print("BCNF:", bcnf_violations(ASSIGN, H), "3NF:", third_nf_violations(ASSIGN, H))

def project_fds(sub, fds):
    """FDs implied on the attribute subset sub (exponential in |sub|: fine for small schemas)."""
    out = []
    for k in range(1, len(sub)):
        for lhs in combinations(sorted(sub), k):
            rhs = (closure(lhs, fds) & set(sub)) - set(lhs)
            if rhs:
                out.append((list(lhs), sorted(rhs)))
    return out

parts = [["technician", "assay"], ["sample_id", "technician"]]
local = [fd for p in parts for fd in project_fds(p, H)]
print(local)
print("preserved:", [(l, r) for l, r in H if set(r) <= closure(l, local)])
```

```text
[('assay', 'sample_id'), ('sample_id', 'technician')]
BCNF: [(['technician'], ['assay'])] 3NF: []
[(['technician'], ['assay'])]
preserved: [(['technician'], ['assay'])]
```

`technician → assay` violates BCNF but not 3NF, because `assay` belongs to the key `(assay, sample_id)`. The BCNF decomposition into `(technician, assay)` and `(sample_id, technician)` is lossless, yet the rule "one technician per (sample, assay)" no longer lives in any single table: checking it needs a join on every insert. This is the general trade-off: a lossless BCNF decomposition always exists but may lose dependencies, whereas a 3NF decomposition that is both lossless and dependency-preserving always exists.[^silb] Choose BCNF when no dependency is lost, 3NF when the lost one is a business rule you must enforce.

**Beyond BCNF.** A table `gene(gene_id, alias, go_term)` with no FD at all is in BCNF, yet stores every alias × term combination: aliases and terms are independent facts about the gene. Such **multivalued dependencies** are removed by **fourth normal form**, here two tables `gene_alias` and `gene_go`.[^silb]

**Denormalizing for analytics.** Analytical workloads read many rows and few columns and rarely update. Data warehouses organize data as a central **fact table** (one row per measurement) surrounded by **dimension tables** (samples, genes, runs): the **star schema**.[^silbdw] Going further, a fully joined wide table spares every query its joins. Three rules keep it safe: build it with a query from the normalized tables (`CREATE TABLE ... AS SELECT` or a view), version it with the source it came from, and never correct a value in it. With column storage, the repeated `condition` or `symbol` values of such a table compress to almost nothing ([[Columnar Storage]]).

## Mathematical representation

Let $R$ be a relation over attribute set $U$ and $X, Y \subseteq U$.

- **FD**: $R \models X \to Y \iff \forall t_1, t_2 \in R:\ t_1[X] = t_2[X] \Rightarrow t_1[Y] = t_2[Y]$. Equivalently, $\pi_{X \cup Y}(R)$ is the graph of a function from $\pi_X(R)$ to $\pi_Y(R)$ ([[Function]]). An FD is **trivial** if $Y \subseteq X$.
- **Armstrong's axioms**: reflexivity ($Y \subseteq X \Rightarrow X \to Y$), augmentation ($X \to Y \Rightarrow XZ \to YZ$), transitivity ($X \to Y,\ Y \to Z \Rightarrow X \to Z$). They are sound and complete: every FD implied by a set $F$ is derivable from $F$ with them.[^silb]
- **Closure and keys**: $X^+_F = \{A \in U : F \vdash X \to A\}$; $X$ is a superkey iff $X^+_F = U$; a candidate key is a minimal superkey.
- **Lossless binary decomposition**: $R = \pi_{U_1}(R) \bowtie \pi_{U_2}(R)$ is guaranteed when $U_1 \cap U_2 \to U_1$ or $U_1 \cap U_2 \to U_2$ is in $F^+$. Without it, the join may only add tuples: $R \subseteq \pi_{U_1}(R) \bowtie \pi_{U_2}(R)$ always.
- **BCNF**: $\forall (X \to Y) \in F^+$ non-trivial, $X^+_F = U$. **3NF**: the same, or every attribute of $Y - X$ belongs to some candidate key.

## Computational representation

A dependency declared in a schema is enforced by a key; a dependency suspected in data is tested by grouping. The test, in SQLite and in pandas, on the flat table after a rename applied to one row only:

```python
import sqlite3
con = sqlite3.connect(":memory:")
con.execute("CREATE TABLE expr (sample_id TEXT, condition TEXT, gene_id TEXT, symbol TEXT, chrom TEXT, count INTEGER)")
genes = {"g1": ("alpha", "chr1"), "g2": ("beta", "chr1"), "g3": ("gamma", "chr2")}
cond = {"S1": "control", "S2": "control", "S3": "heat"}
rows = [(s, cond[s], g, *genes[g], n) for s, g, n in
        [("S1", "g1", 120), ("S1", "g2", 30), ("S1", "g3", 0), ("S2", "g1", 100), ("S2", "g2", 45),
         ("S2", "g3", 2), ("S3", "g1", 400), ("S3", "g2", 10), ("S3", "g3", 1)]]      # invented
con.executemany("INSERT INTO expr VALUES (?, ?, ?, ?, ?, ?)", rows)
con.execute("UPDATE expr SET symbol = 'alpha1' WHERE gene_id = 'g1' AND sample_id = 'S1'")   # rename applied to one row

def fd_violations(con, table, lhs, rhs):
    """Groups of lhs values that map to more than one rhs value: X -> Y fails on these."""
    l, r = ", ".join(lhs), " || '|' || ".join(rhs)
    return con.execute(f"SELECT {l}, count(DISTINCT {r}) FROM {table} GROUP BY {l} "
                       f"HAVING count(DISTINCT {r}) > 1").fetchall()

print(fd_violations(con, "expr", ["gene_id"], ["symbol"]))
print(fd_violations(con, "expr", ["sample_id"], ["condition"]))

import pandas as pd
df = pd.read_sql("SELECT * FROM expr", con)
print(df.groupby("gene_id")["symbol"].nunique().loc[lambda s: s > 1])
```

```text
[('g1', 2)]
[]
gene_id
g1    2
Name: symbol, dtype: int64
```

`g1` now has two symbols: the update anomaly, detected. (The helper builds SQL from trusted column names; never pass user input into it.) Repairing and decomposing, then checking losslessness by rejoining, against a decomposition on a non-key attribute:

```python
con.execute("UPDATE expr SET symbol = 'alpha' WHERE gene_id = 'g1'")
con.executescript("""
CREATE TABLE sample AS SELECT DISTINCT sample_id, condition FROM expr;
CREATE TABLE gene AS SELECT DISTINCT gene_id, symbol, chrom FROM expr;
CREATE TABLE measurement AS SELECT sample_id, gene_id, count FROM expr;
""")
rejoined = """SELECT sample_id, condition, gene_id, symbol, chrom, count
              FROM measurement JOIN sample USING (sample_id) JOIN gene USING (gene_id)"""
print(len(con.execute(rejoined).fetchall()),
      con.execute(f"SELECT count(*) FROM (SELECT * FROM expr EXCEPT {rejoined})").fetchone(),
      con.execute(f"SELECT count(*) FROM ({rejoined} EXCEPT SELECT * FROM expr)").fetchone())
lossy = """SELECT a.sample_id, a.condition, b.gene_id, b.count
           FROM (SELECT DISTINCT sample_id, condition FROM expr) a
           JOIN (SELECT DISTINCT condition, gene_id, count FROM expr) b USING (condition)"""
print(len(con.execute(lossy).fetchall()), "rows from a lossy decomposition of", len(rows))
```

```text
9 (0,) (0,)
15 rows from a lossy decomposition of 9
```

The good decomposition rejoins to the same 9 rows (both differences empty). Splitting on `condition`, which is not a key of either side, pairs every control sample with every control count: 15 rows, 6 of them spurious.

## Worked example

> [!example] A merged sample sheet (invented)
> Columns: `library_id, sample_id, kit, donor_id, tissue, sex`, one row per library. The facility states: a library comes from one sample with one kit; a sample comes from one donor and one tissue; a donor has one recorded sex.
> 1. **FDs**: `library_id → sample_id, kit`; `sample_id → donor_id, tissue`; `donor_id → sex`.
> 2. **Key**: $\{\texttt{library\_id}\}^+$ = all six columns, so `library_id` is the only candidate key (computed below). With a single-attribute key, 2NF holds automatically.
> 3. **3NF fails** through transitive chains: `library_id → sample_id → tissue` and `sample_id → donor_id → sex`. Sex is stored once per library, so two libraries of one donor can disagree.
> 4. **Decompose**: `library(library_id, sample_id, kit)`, `sample(sample_id, donor_id, tissue)`, `donor(donor_id, sex)`; each shared attribute is the key of the table it points to, so the decomposition is lossless and every FD lives in one table (BCNF).
>
> ```python
> SHEET = ["library_id", "sample_id", "kit", "donor_id", "tissue", "sex"]
> G = [(["library_id"], ["sample_id", "kit"]),
>      (["sample_id"], ["donor_id", "tissue"]),
>      (["donor_id"], ["sex"])]
> print(candidate_keys(SHEET, G), sorted(closure(["library_id"], G)))
> print(third_nf_violations(SHEET, G))
> ```
>
> ```text
> [('library_id',)] ['donor_id', 'kit', 'library_id', 'sample_id', 'sex', 'tissue']
> [(['sample_id'], ['donor_id', 'tissue']), (['donor_id'], ['sex'])]
> ```

## Common misconceptions

> [!warning] "Functional dependencies can be read off the data"
> Data can refute an FD (a sample with two tissues) but never prove one: the current rows may agree by chance. FDs are statements about the domain, to be confirmed with the people who produce the data, then enforced by keys.

> [!warning] "Normalized means more joins, so it is slow"
> Joins on keys are what databases optimize best ([[Database Index]]). The costs of redundancy, inconsistent copies and wrong aggregates, are paid in correctness. Denormalize for measured analytical needs, from the normalized source.

> [!warning] "A surrogate ID column makes a table normalized"
> Adding `row_id` as primary key does not remove `gene_id → symbol`. Normal forms consider every candidate key and every dependency, not just the declared primary key.

> [!warning] "BCNF is always the goal"
> A BCNF decomposition can lose a dependency (Advanced). 3NF that keeps every rule checkable in one table is sometimes the better design.

## Exercises

> [!question] Exercise 1 (L2)
> `variant_call(sample_id, chrom, pos, ref, alt, gene_symbol, gt, depth)`, where a variant (chrom, pos, ref, alt) determines its gene symbol. Give the key, the highest normal form and a BCNF decomposition.

> [!success]- Solution
> ```python
> VC = ["sample_id", "chrom", "pos", "ref", "alt", "gene_symbol", "gt", "depth"]
> K = [(["chrom", "pos", "ref", "alt"], ["gene_symbol"]),
>      (["sample_id", "chrom", "pos", "ref", "alt"], ["gt", "depth"])]
> print(candidate_keys(VC, K), third_nf_violations(VC, K))
> ```
> ```text
> [('alt', 'chrom', 'pos', 'ref', 'sample_id')] [(['chrom', 'pos', 'ref', 'alt'], ['gene_symbol'])]
> ```
> The key is `(sample_id, chrom, pos, ref, alt)`; `gene_symbol` depends on part of it, so the table is in 1NF only. Decompose into `variant(chrom, pos, ref, alt, gene_symbol)` and `call(sample_id, chrom, pos, ref, alt, gt, depth)`; better still, give variants a key and store the gene in an annotation table, since one variant can lie in several genes ([[Entity-Relationship Model]]).

> [!question] Exercise 2 (L2)
> Explain, with the losslessness criterion, why splitting `expr` into `(sample_id, condition)` and `(condition, gene_id, count)` produced 15 rows instead of 9.

> [!success]- Solution
> The shared attribute is `condition`. It determines neither `sample_id` (two samples are controls) nor `(gene_id, count)`, so the criterion fails. On rejoining, each control sample matches the count rows of both control samples: $2 \times 6 = 12$ rows for the controls plus $1 \times 3$ for the heat sample, 15 in total, of which 6 never existed.

> [!question] Exercise 3 (L2, Python)
> With `fd_violations`, write the check you would run on a merged sample sheet before loading it, for the FDs of the worked example.

> [!success]- Solution
> One call per FD: `fd_violations(con, "sheet", ["library_id"], ["sample_id", "kit"])`, `fd_violations(con, "sheet", ["sample_id"], ["donor_id", "tissue"])`, `fd_violations(con, "sheet", ["donor_id"], ["sex"])`. An empty list for each means the data does not contradict the rules; any returned group is a conflict to resolve with the lab, not by keeping the first value. Load into the decomposed tables afterwards, so the keys keep the rules true.

> [!question] Exercise 4 (L3)
> In the technician example, the lab insists that "one technician per (sample, assay)" must never be violated. Which design do you choose, and how is the rule enforced?

> [!success]- Solution
> Keep `assignment(sample_id, assay, technician)` in 3NF with `PRIMARY KEY (sample_id, assay)`, which enforces the rule directly, and add a table `technician(technician PRIMARY KEY, assay, UNIQUE (technician, assay))` with a composite foreign key `(technician, assay)` from `assignment`, so a technician can only be assigned to the assay of their training. The residual redundancy (the assay repeated per assignment) is checked by that foreign key instead of being free to drift. The BCNF alternative would need a trigger or a join on every insert.

> [!question] Exercise 5 (L3)
> A team wants a single wide table (sample metadata, gene annotation and count per row) for model fitting. Write the rules under which you accept it.

> [!success]- Solution
> Accept it as a derived artifact: generated by a query (or a view) from the normalized tables, stored with the source versions and the generating code, read-only, and regenerated after any correction upstream. Prefer a columnar format for it, where repeated values compress well ([[Columnar Storage]]); corrections made in the wide table would be lost at the next regeneration and would desynchronize it from the source.

## Mastery checklist

- [ ] 1 Recognized: I can define functional dependency, key, 1NF, 3NF and BCNF, and name the three anomalies.
- [ ] 2 Understood: I can explain lossless decomposition, why a key on the shared attributes guarantees it, and the 3NF versus BCNF trade-off.
- [ ] 3 Practiced: I can compute closures and candidate keys in Python, test FDs on data with SQL or pandas, and decompose a flat table.
- [ ] 4 Applied: in [[10-genomic-pipeline]], the sample sheet is checked against its FDs and loaded into normalized tables, and analysis tables are derived from them.
- [ ] 5 Explained: I can teach Armstrong's axioms, dependency preservation, multivalued dependencies and the rules for safe denormalization.

## References

[^silb]: [[Database System Concepts (Silberschatz)]], 7th ed. (2019): relational database design: functional dependencies, Armstrong's axioms, attribute closure, lossless decomposition, BCNF, 3NF and dependency preservation, multivalued dependencies and fourth normal form.
[^silbdw]: [[Database System Concepts (Silberschatz)]], 7th ed.: data analytics and data warehousing, fact tables, dimension tables and the star schema.
[^codd]: [[Codd 1970 - A Relational Model of Data for Large Shared Data Banks]], *Communications of the ACM* 13(6):377-387: the normal form that removes relations nested as values (nonsimple domains).
[^wickham]: [[Wickham 2014 - Tidy Data]], Wickham H, *Journal of Statistical Software* 59(10):1-23: tidy data as Codd's third normal form in statistical language.
