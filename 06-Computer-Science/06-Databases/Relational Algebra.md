---
aliases:
  - Relational Operators
  - Natural Join
  - Semi-Join
  - Anti-Join
  - Relational Division
  - Algèbre relationnelle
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
  - "[[Set]]"
  - "[[Predicate Logic]]"
related:
  - "[[Query Processing]]"
  - "[[Database Index]]"
  - "[[Entity-Relationship Model]]"
  - "[[Database Normalization]]"
  - "[[Data Frame]]"
  - "[[Split-Apply-Combine]]"
  - "[[VCF Format]]"
  - "[[Biological Ontology]]"
  - "[[Gene Ontology]]"
projects:
  - "[[03-genome-diff]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Codd 1970 - A Relational Model of Data for Large Shared Data Banks]]"
  - "[[Database System Concepts (Silberschatz)]]"
  - "[[CMU 15-445 - Database Systems]]"
  - "[[SQLite Documentation]]"
---

# Relational Algebra

> [!abstract]
> Relational algebra is a handful of operators (keep rows, keep columns, combine, subtract, pair up) that each take relations and return a relation, so every query is an expression that a database can rewrite into a cheaper equivalent before running it.

## Definition

**Relational algebra** is a procedural query language: each operator takes one or two relations and returns a relation, so operators compose into expressions.[^silb] Its basic operators are **selection** $\sigma_P$ (the tuples satisfying a predicate $P$), **projection** $\pi_L$ (the attributes listed in $L$), **union** $\cup$, **set difference** $-$, **Cartesian product** $\times$ and **rename** $\rho$; intersection, joins and division are expressed with them.[^silb] Codd's 1970 paper already defined operations on relations such as projection and join.[^codd] A database system translates a SQL query into an algebra expression, which the optimizer rewrites into an equivalent, cheaper one using algebraic equivalence rules.[^silbqp][^cmu]

## Why it matters

- **Knowing what a query means.** Every query of [[SQL]] is a select-project-join expression. Written as algebra, questions such as "can this join change my row count?" are settled before the query runs on $10^8$ rows.
- **Comparing call sets.** Variants from two callers or two genomes, as relations over `(chrom, pos, ref, alt)`, compare with $\cap$, $-$ and $\cup$: shared calls, private calls, Jaccard index ([[03-genome-diff]], [[VCF Format]]).
- **"Never" and "every".** "Samples never sequenced" is an anti-join, "samples measured for every gene of a panel" a division: the two query shapes most often written wrong.
- **Plans and indexes.** The optimizer may reorder joins and push selections down only because the rewritten expression is provably equivalent; an `EXPLAIN` plan is a physical version of the expression tree ([[Database Index]], [[Query Processing]]). Row filters, column selection and merges of data frames are the same operators on bags ([[Data Frame]], [[Split-Apply-Combine]]).

## Core (L2)

| Operator | Notation | SQL | Result attributes | Result size |
|---|---|---|---|---|
| Selection | $\sigma_P(R)$ | `WHERE P` | those of $R$ | $\le \lvert R \rvert$ |
| Projection | $\pi_L(R)$ | `SELECT DISTINCT L` | $L$ | $\le \lvert R \rvert$ |
| Union | $R \cup S$ | `UNION` | those of $R$ (= of $S$) | $\le \lvert R \rvert + \lvert S \rvert$ |
| Difference | $R - S$ | `EXCEPT` | those of $R$ | $\le \lvert R \rvert$ |
| Cartesian product | $R \times S$ | `CROSS JOIN` | those of $R$, then of $S$ | $\lvert R \rvert \cdot \lvert S \rvert$ |
| Rename | $\rho_{a \to b}(R)$ | `AS` | $a$ renamed $b$ | $\lvert R \rvert$ |
| Natural join | $R \bowtie S$ | `JOIN ... USING` | union of both | $0$ to $\lvert R \rvert \cdot \lvert S \rvert$ |
| Semi-join | $R \ltimes S$ | `WHERE EXISTS (...)` | those of $R$ | $\le \lvert R \rvert$ |
| Anti-join | $R \triangleright S$ | `WHERE NOT EXISTS (...)` | those of $R$ | $\le \lvert R \rvert$ |

Union and difference need **union-compatible** inputs (same attributes, same domains); a product needs disjoint attribute names, which is what rename is for. The last three rows are derived:

$$R \cap S = R - (R - S), \qquad R \bowtie_\theta S = \sigma_\theta(R \times S), \qquad R \ltimes S = \pi_{\mathrm{attrs}(R)}(R \bowtie S), \qquad R \triangleright S = R - (R \ltimes S).$$

> [!tip] In plain words
> Intersection: remove from $R$ whatever is missing from $S$. Join: form all pairs and keep those that satisfy $\theta$. Semijoin ($\ltimes$): the rows of $R$ that have a partner in $S$. Antijoin ($\triangleright$): the rows of $R$ that have none.

The natural join renames the shared attributes of $S$, takes the product, keeps the tuples where shared attributes agree, and projects the copies away. Every operator below is a few lines on Python sets, the derived ones written only with the basic ones (the toy study of [[Relational Database]], reduced to the columns used; values invented):

```python
def rel(attrs, rows):
    return tuple(attrs), frozenset(map(tuple, rows))

def select(r, pred):                      # sigma: keep tuples satisfying pred
    attrs, rows = r
    return attrs, frozenset(t for t in rows if pred(dict(zip(attrs, t))))

def project(r, keep):                     # pi: keep attributes; a set has no duplicates
    attrs, rows = r
    idx = [attrs.index(a) for a in keep]
    return tuple(keep), frozenset(tuple(t[i] for i in idx) for t in rows)

def rename(r, mapping):                   # rho
    return tuple(mapping.get(a, a) for a in r[0]), r[1]

def union(r, s):
    assert r[0] == s[0], "union-compatible schemas required"
    return r[0], r[1] | s[1]

def difference(r, s):
    assert r[0] == s[0], "union-compatible schemas required"
    return r[0], r[1] - s[1]

def product(r, s):
    assert not set(r[0]) & set(s[0]), "rename clashing attributes first"
    return r[0] + s[0], frozenset(t + u for t in r[1] for u in s[1])

def natural_join(r, s):                   # derived: rename, product, select, project
    common = [a for a in r[0] if a in s[0]]
    s2 = rename(s, {a: a + "_2" for a in common})
    matched = select(product(r, s2), lambda t: all(t[a] == t[a + "_2"] for a in common))
    return project(matched, list(r[0]) + [a for a in s[0] if a not in common])

def antijoin(r, s):                       # R minus (R semi-join S)
    return difference(r, project(natural_join(r, s), list(r[0])))

def show(r):
    print(r[0], sorted(r[1], key=repr))

sample = rel(["sample_id", "condition"], [("S1", "control"), ("S2", "control"), ("S3", "heat"), ("S4", "heat")])
gene = rel(["gene_id", "symbol"], [("g1", "alpha"), ("g2", "beta"), ("g3", "gamma"), ("g4", "delta")])
counts = {"S1": (120, 30, 0, 50), "S2": (100, 45, 2, 53), "S3": (400, 10, 1, None)}      # invented
measurement = rel(["sample_id", "gene_id", "count"],
                  [(s, f"g{i + 1}", c) for s, cs in counts.items() for i, c in enumerate(cs)])

heat = select(sample, lambda t: t["condition"] == "heat")
high = select(measurement, lambda t: t["count"] is not None and t["count"] >= 10)
answer = project(natural_join(natural_join(heat, high), gene), ["symbol"])
show(answer)
show(antijoin(heat, measurement))                 # heat samples never measured
print(len(project(sample, ["condition"])[1]), "distinct conditions")
```

```text
('symbol',) [('alpha',), ('beta',)]
('sample_id', 'condition') [('S4', 'heat')]
2 distinct conditions
```

The query is $\pi_{\text{symbol}}\big(\sigma_{\text{condition} = \text{heat}}(\text{sample}) \bowtie \sigma_{\text{count} \ge 10}(\text{measurement}) \bowtie \text{gene}\big)$. The missing count of `S3`/`g4` is `None`: the predicate had to decide what happens to it (excluded), the decision SQL takes with three-valued logic ([[SQL]]). Projecting 4 samples on `condition` gives 2 tuples, because a relation is a set.

## Advanced (L3)

**Equivalences and optimization.** Rewrite rules used by optimizers include:[^silbqp]

1. Cascade and commutation of selections: $\sigma_{P \wedge Q}(R) = \sigma_P(\sigma_Q(R)) = \sigma_Q(\sigma_P(R))$.
2. Selection pushdown: $\sigma_P(R \bowtie S) = \sigma_P(R) \bowtie S$ when $P$ mentions only attributes of $R$.
3. Commutativity and associativity of joins: $R \bowtie S = S \bowtie R$, $(R \bowtie S) \bowtie T = R \bowtie (S \bowtie T)$.
4. Projection pushdown: drop, as early as possible, attributes that no operator above needs.

```mermaid
flowchart BT
    subgraph naive["As a product, then one selection"]
        S1[sample] & M1[measurement] --> X1["×"]
        X1 & G1[gene] --> X2["×"]
        X2 --> F1["σ keys equal ∧ condition = heat ∧ count ≥ 10"] --> P1["π symbol"]
    end
    subgraph pushed["After pushdown"]
        S2[sample] --> F2["σ condition = heat"]
        M2[measurement] --> F3["σ count ≥ 10"]
        F2 & F3 --> J1["⋈ sample_id"]
        J1 & G2[gene] --> J2["⋈ gene_id"] --> P2["π symbol"]
    end
```

Counting the intermediate tuples of both trees with the functions above:

```python
m_r = rename(measurement, {"sample_id": "m_sid", "gene_id": "m_gid"})
print(len(product(product(sample, m_r), gene)[1]),                  # naive product
      len(heat[1]), len(high[1]), len(natural_join(heat, high)[1]))  # pushed-down inputs, first join
```

```text
192 2 8 2
```

The naive tree materializes $4 \times 12 \times 4 = 192$ tuples before selecting; the pushed-down tree never holds more than 8. With $10^3$ samples, $2 \times 10^4$ genes and a full count table ($2 \times 10^7$ rows), the product would hold $4 \times 10^{14}$ tuples: no system materializes it, and the equivalences are what allow skipping it. For $n$ relations there are $n!$ left-deep join orders alone, hence cost-based search ([[Query Processing]]).

**Bags, NULLs and outer joins.** SQL evaluates a multiset version of the algebra: projection keeps duplicates unless `DISTINCT`, and `UNION ALL` adds multiplicities.[^silbsql] Outer joins pad unmatched tuples with NULLs, $R ⟕ S = (R \bowtie S) \cup \big((R \triangleright S) \times \{(\text{NULL}, \dots, \text{NULL})\}\big)$, and a selection on the padded side cannot be moved out of the join condition (Exercise 3). The `NOT IN` trap with NULLs is in [[SQL]].

**Limit: recursion.** A fixed expression with $k$ joins of an `is_a(child, parent)` relation with itself follows paths of at most $k + 1$ edges. Ancestors of a term at any depth of an ontology ([[Biological Ontology]], [[Gene Ontology]]) therefore need iteration, which SQL provides as recursive queries (`WITH RECURSIVE`, Exercise 4).[^silbsql]

## Mathematical representation

Treat a tuple over attribute set $A$ as a function $t : A \to \text{values}$, and write $t|_L$ for its restriction to $L \subseteq A$. For $R$ over $A$ and $S$ over $B$:

- $\sigma_P(R) = \{t \in R : P(t)\}$ and $\pi_L(R) = \{t|_L : t \in R\}$;
- $R \cup S$ and $R - S$ are set operations, defined when $A = B$;
- $R \times S = \{t \cup s : t \in R,\ s \in S\}$ when $A \cap B = \emptyset$ (a union of functions with disjoint domains);
- $R \bowtie S = \{t \cup s : t \in R,\ s \in S,\ t|_{A \cap B} = s|_{A \cap B}\}$;
- for $R$ over $X \cup Y$ and $S$ over $Y$ (disjoint $X$, $Y$), **division** is $R \div S = \{x : \forall s \in S,\ x \cup s \in R\} = \pi_X(R) - \pi_X\big((\pi_X(R) \times S) - R\big)$: candidates minus those missing at least one partner.

Every result is again a relation (**closure**), which is what lets operators nest. Size bounds follow from the definitions: $\lvert \pi_L(R) \rvert \le \lvert R \rvert$, and $\lvert R \bowtie S \rvert = \lvert R \rvert$ when the shared attributes are a foreign key of $R$ referencing a key of $S$ with no dangling value (each tuple of $R$ has exactly one partner). The general join-size formula is in [[SQL]].

## Computational representation

In a database, the logical expression becomes a plan of physical operators. The same query in SQLite (3.55.0 here) through `sqlite3`, with its plan and the bag behaviour of SQL set operators:

```python
import sqlite3

con = sqlite3.connect(":memory:")
con.executescript("""
CREATE TABLE sample (sample_id TEXT PRIMARY KEY, condition TEXT NOT NULL);
CREATE TABLE gene (gene_id TEXT PRIMARY KEY, symbol TEXT NOT NULL);
CREATE TABLE measurement (sample_id TEXT REFERENCES sample, gene_id TEXT REFERENCES gene,
                          count INTEGER, PRIMARY KEY (sample_id, gene_id));
""")
con.executemany("INSERT INTO sample VALUES (?, ?)", sample[1])
con.executemany("INSERT INTO gene VALUES (?, ?)", gene[1])
con.executemany("INSERT INTO measurement VALUES (?, ?, ?)", measurement[1])
sql = """SELECT DISTINCT g.symbol
         FROM sample s JOIN measurement m ON m.sample_id = s.sample_id
                       JOIN gene g ON g.gene_id = m.gene_id
         WHERE s.condition = 'heat' AND m.count >= 10"""
print(sorted(con.execute(sql).fetchall()))
for row in con.execute("EXPLAIN QUERY PLAN " + sql):
    print(row[3])
for q in ("SELECT condition FROM sample",
          "SELECT DISTINCT condition FROM sample",
          "SELECT sample_id FROM measurement UNION ALL SELECT sample_id FROM sample",
          "SELECT sample_id FROM measurement UNION SELECT sample_id FROM sample"):
    print(len(con.execute(q).fetchall()), "rows:", q)
```

```text
[('alpha',), ('beta',)]
SCAN m
SEARCH g USING INDEX sqlite_autoindex_gene_1 (gene_id=?)
SEARCH s USING INDEX sqlite_autoindex_sample_1 (sample_id=?)
USE TEMP B-TREE FOR DISTINCT
4 rows: SELECT condition FROM sample
2 rows: SELECT DISTINCT condition FROM sample
16 rows: SELECT sample_id FROM measurement UNION ALL SELECT sample_id FROM sample
4 rows: SELECT sample_id FROM measurement UNION SELECT sample_id FROM sample
```

The planner starts from `measurement`, not from `sample` as written (join commutativity), reaches each partner through its primary-key index, and removes duplicates with a temporary B-tree: the physical counterpart of $\pi$ on sets.[^sqlite] Without `DISTINCT`, `SELECT` and `UNION ALL` return bags.

## Worked example

> [!example] Concordance of two variant callers (invented calls)
> Caller A: `chr1:1200 A>G`, `chr1:5310 C>T`, `chr2:870 G>GA`, `chr2:4021 T>C`. Caller B: `chr1:1200 A>G`, `chr1:5310 C>A`, `chr2:4021 T>C`, `chr3:77 G>T`. Both are relations over `(chrom, pos, ref, alt)`.
> 1. **Shared**: $A \cap B = A - (A - B)$ = {`chr1:1200 A>G`, `chr2:4021 T>C`}.
> 2. **Private**: $A - B$ = {`chr1:5310 C>T`, `chr2:870 G>GA`}; $B - A$ = {`chr1:5310 C>A`, `chr3:77 G>T`}.
> 3. **Jaccard**: $\lvert A \cap B \rvert / \lvert A \cup B \rvert = 2/6 \approx 0.33$.
> 4. **Same site, different allele**: $\pi_{\text{chrom,pos}}(A - B) \cap \pi_{\text{chrom,pos}}(B - A)$ = {`chr1:5310`}: a discordant genotype, not a missed site.
>
> Set operators on exact tuples assume both callers write variants identically; the same indel can be written at different positions, so real comparisons normalize representation first ([[VCF Format]]).

## Common misconceptions

> [!warning] "SQL is relational algebra"
> SQL works on bags, has NULLs and ordered output: `SELECT condition` returns 4 rows where $\pi_{\text{condition}}$ has 2, so counting rows after a projection counts observations in SQL but distinct values in the algebra. `DISTINCT` and `UNION` give set semantics, plain `SELECT` and `UNION ALL` do not.

> [!warning] "The database runs the joins in the order I wrote them"
> A query states the result, not the order. Above, SQLite scanned `measurement` first although `sample` was written first. Write for clarity; check the plan for speed.

> [!warning] "A natural join joins on the key"
> It joins on **every** attribute with the same name. Two tables that both have a `length` or `name` column gain a silent extra condition and lose rows. Name the join columns explicitly (`JOIN ... ON` or `USING (gene_id)`).

## Exercises

> [!question] Exercise 1 (L2)
> Write an algebra expression for the IDs of heat-treated samples that have no measurement at all, first with difference, then with an anti-join.

> [!success]- Solution
> $\pi_{\text{sample\_id}}(\sigma_{\text{condition} = \text{heat}}(\text{sample})) - \pi_{\text{sample\_id}}(\text{measurement})$; projecting both sides on `sample_id` makes them union-compatible. With an anti-join: $\pi_{\text{sample\_id}}(\sigma_{\text{condition} = \text{heat}}(\text{sample}) \triangleright \text{measurement})$. On the toy data both give {S4}, as `antijoin(heat, measurement)` printed above.

> [!question] Exercise 2 (L2, Python)
> Implement division with the basic operators and find the samples that have a non-NULL count for every gene of the panel {g1, g4}.

> [!success]- Solution
> ```python
> def divide(r, s):
>     x = [a for a in r[0] if a not in s[0]]
>     candidates = project(r, x)
>     missing = project(difference(project(product(candidates, s), list(r[0])), r), x)
>     return difference(candidates, missing)
>
> measured = project(select(measurement, lambda t: t["count"] is not None), ["sample_id", "gene_id"])
> panel = rel(["gene_id"], [("g1",), ("g4",)])
> show(divide(measured, panel))
> ```
> ```text
> ('sample_id',) [('S1',), ('S2',)]
> ```
> `candidates × panel` lists every (sample, panel gene) pair that should exist; removing the pairs actually measured leaves the missing ones, here (S3, g4), whose sample is subtracted. A join cannot express "for all"; division (or a double `NOT EXISTS` in SQL) can.

> [!question] Exercise 3 (L3)
> Compare `sample LEFT JOIN measurement ON m.sample_id = s.sample_id AND m.count > 100` with the same left join whose `count > 100` condition is moved to `WHERE`. Explain the difference algebraically.

> [!success]- Solution
> ```python
> for q in ("""SELECT s.sample_id, m.gene_id FROM sample s LEFT JOIN measurement m
>              ON m.sample_id = s.sample_id AND m.count > 100 ORDER BY s.sample_id""",
>           """SELECT s.sample_id, m.gene_id FROM sample s LEFT JOIN measurement m
>              ON m.sample_id = s.sample_id WHERE m.count > 100 ORDER BY s.sample_id"""):
>     print(con.execute(q).fetchall())
> ```
> ```text
> [('S1', 'g1'), ('S2', None), ('S3', 'g1'), ('S4', None)]
> [('S1', 'g1'), ('S3', 'g1')]
> ```
> In `ON`, the condition is part of the join: $\text{sample} ⟕ \sigma_{\text{count} > 100}(\text{measurement})$, and every sample survives (S2's best count is exactly 100). In `WHERE`, the selection applies after padding: on padded rows `count > 100` is unknown, so they disappear and the outer join degenerates into an inner join. Selections commute with inner joins, not with the padded side of outer joins.

> [!question] Exercise 4 (L3)
> In the invented ontology `is_a = {(T6,T5), (T5,T3), (T5,T4), (T4,T2), (T3,T1), (T2,T1)}`, list the ancestors of T6 with an expression of two levels (parents and grandparents), then with `WITH RECURSIVE`. Why can no fixed expression work for every ontology?

> [!success]- Solution
> ```python
> con.execute("CREATE TABLE is_a (child TEXT, parent TEXT)")
> con.executemany("INSERT INTO is_a VALUES (?, ?)",
>                 [("T6", "T5"), ("T5", "T3"), ("T5", "T4"), ("T4", "T2"), ("T3", "T1"), ("T2", "T1")])
> two_steps = """SELECT parent FROM is_a WHERE child = 'T6'
>                UNION SELECT b.parent FROM is_a a JOIN is_a b ON b.child = a.parent WHERE a.child = 'T6'"""
> print(sorted(con.execute(two_steps).fetchall()))
> recursive = """WITH RECURSIVE anc(term) AS (
>                    SELECT parent FROM is_a WHERE child = 'T6'
>                    UNION
>                    SELECT i.parent FROM is_a i JOIN anc ON i.child = anc.term)
>                SELECT term FROM anc ORDER BY term"""
> print(con.execute(recursive).fetchall())
> ```
> ```text
> [('T3',), ('T4',), ('T5',)]
> [('T1',), ('T2',), ('T3',), ('T4',), ('T5',)]
> ```
> The two-level expression misses T2 (3 edges away) and T1 (3 or 4 edges). Each join adds one edge, so an expression with $k$ joins stops at depth $k + 1$, whatever the data; the recursive query repeats the join until no new term appears (a fixpoint), which is how annotation tools propagate a gene's terms to all ancestors.

## Mastery checklist

- [ ] 1 Recognized: I can name the six basic operators and their SQL counterparts.
- [ ] 2 Understood: I can derive intersection, joins, semi-joins, anti-joins and division from the basic operators, and explain union compatibility.
- [ ] 3 Practiced: I can translate a SQL query into an expression tree, apply selection pushdown, and implement the operators on Python sets.
- [ ] 4 Applied: in [[03-genome-diff]], I compare two variant sets with intersection and differences, and in [[10-genomic-pipeline]] I check that each join keeps the expected row count.
- [ ] 5 Explained: I can teach the equivalence rules behind optimization, the bag and NULL departures of SQL, outer-join pitfalls, and why recursion lies outside the algebra.

## References

[^silb]: [[Database System Concepts (Silberschatz)]], 7th ed. (2019): relational algebra, its fundamental operations (select, project, union, set difference, Cartesian product, rename) and the operations defined from them.
[^silbqp]: [[Database System Concepts (Silberschatz)]], 7th ed.: query processing and optimization, translation of SQL into relational algebra and equivalence rules between expressions.
[^silbsql]: [[Database System Concepts (Silberschatz)]], 7th ed.: SQL's multiset semantics (duplicates, `UNION ALL`), outer joins and recursive queries.
[^codd]: [[Codd 1970 - A Relational Model of Data for Large Shared Data Banks]], *Communications of the ACM* 13(6):377-387, section 2: operations on relations (permutation, projection, join, composition).
[^cmu]: [[CMU 15-445 - Database Systems]], lecture 1 on the relational model and relational algebra, and course topics on query execution and optimization.
[^sqlite]: [[SQLite Documentation]], "EXPLAIN QUERY PLAN": SCAN and SEARCH records, index use, and temporary B-trees for `DISTINCT`, `ORDER BY` and `GROUP BY`; the output format may change between versions.
