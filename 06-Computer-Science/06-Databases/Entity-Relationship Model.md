---
aliases:
  - E-R Model
  - ER Model
  - Entity-Relationship Diagram
  - ERD
  - Crow's Foot Notation
  - Modèle entité-association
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
  - "[[Binary Relation]]"
  - "[[Function]]"
related:
  - "[[Relational Algebra]]"
  - "[[Database Normalization]]"
  - "[[Database Index]]"
  - "[[Laboratory Information Management System]]"
  - "[[Metadata]]"
  - "[[VCF Format]]"
  - "[[Variant Calling]]"
  - "[[Tidy Data]]"
  - "[[NoSQL Database]]"
projects:
  - "[[03-genome-diff]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Chen 1976 - The Entity-Relationship Model - Toward a Unified View of Data]]"
  - "[[Database System Concepts (Silberschatz)]]"
---

# Entity-Relationship Model

> [!abstract]
> The entity-relationship model describes a domain as the things it talks about (samples, runs, variants, genes), the relationships between them and how many of each can be linked, before any table exists; mechanical rules then turn the diagram into a relational schema.

## Definition

The **entity-relationship (E-R) model**, proposed by Chen in 1976, describes data as **entities** (distinguishable things) and **relationships** (associations among entities), grouped into **entity sets** and **relationship sets**, each described by attributes; it comes with a diagram technique for database design.[^chen] A relationship set has a **mapping cardinality** (one-to-one, one-to-many, many-to-many) and **participation** constraints (total if every entity must take part, partial otherwise). A **weak entity set** has no key of its own: its entities are identified through an identifying relationship with an owner entity set plus a **discriminator**. An E-R design is reduced to relational schemas by a fixed set of rules.[^silb]

## Why it matters

- **Questions before tables.** "Can a library be sequenced on several lanes?" and "can a lane carry several libraries?" are cardinality questions. Answered wrongly, the schema cannot store what the lab does (a single `run_id` column in `library`), and the error surfaces months later as comma-separated lists in a cell.
- **Sample tracking.** Donors, samples, libraries, runs and lanes are the backbone of a [[Laboratory Information Management System]] and of the sample metadata of [[10-genomic-pipeline]].
- **Variants are a relationship.** A genotype and its read depth belong neither to the sample nor to the variant but to the pair. A [[VCF Format]] file stores that relationship as one column per sample; the E-R view separates sites, samples and calls, which is what [[03-genome-diff]] needs to compare calls across samples ([[Variant Calling]]).
- **Reading other people's schemas.** Database schemas are documented as E-R diagrams; reading the crow's feet tells you which joins multiply rows ([[SQL]]).

## Core (L2)

**Vocabulary.**[^silb]

| Concept | Meaning | Sequencing example |
|---|---|---|
| Entity set | Things of one kind with the same attributes | `sample`, `run`, `variant`, `gene` |
| Key | Attributes that identify an entity | `sample_id`; `(chrom, pos, ref, alt)` for a variant |
| Relationship set | Associations among entity sets, possibly with attributes | `genotype_call` between sample and variant, with `gt`, `depth` |
| Cardinality | How many entities on each side one entity can be linked to | sample to library: one-to-many |
| Participation | Whether every entity must take part | every sample has a donor (total); a sample may have no library yet (partial) |
| Weak entity set | Identified only through its owner | lane 2 means nothing without its run: key `(run_id, lane_no)` |
| Multivalued or composite attribute | Several values, or a value with parts | gene aliases; a position as `(chrom, pos)` |

**A sequencing facility (requirements invented for the example).** Each donor gives one or more samples; a sample yields zero or more libraries; a run has numbered lanes 1 to 8; a lane carries several libraries, each with its own barcode, and a library may be loaded on several lanes; genotypes are called per sample and variant, with a depth; a variant may be annotated on several genes, with a consequence per (variant, gene) pair.

```mermaid
erDiagram
    DONOR ||--|{ SAMPLE : gives
    SAMPLE ||--o{ LIBRARY : yields
    RUN ||--|{ LANE : has
    LIBRARY ||--o{ LOADING : "loaded as"
    LANE ||--o{ LOADING : carries
    SAMPLE ||--o{ GENOTYPE_CALL : has
    VARIANT ||--o{ GENOTYPE_CALL : "called in"
    VARIANT ||--o{ ANNOTATION : has
    GENE ||--o{ ANNOTATION : "annotated by"
    LANE {
        text run_id PK, FK
        int lane_no PK "discriminator, 1 to 8"
    }
    LOADING {
        text library_id PK, FK
        text run_id PK, FK
        int lane_no PK, FK
        text barcode "unique within a lane"
        int reads
    }
    GENOTYPE_CALL {
        text sample_id PK, FK
        text variant_id PK, FK
        text gt
        int depth
    }
```

Crow's foot reading, at each end of a line: `||` exactly one, `o|` zero or one, `|{` one or more, `o{` zero or more. Many-to-many relationships (library-lane, sample-variant, variant-gene) are drawn as an associative entity in the middle, because that is the table they will become.

**Reduction to tables.**[^silb]

1. A **strong entity set** becomes a table; its key becomes the primary key.
2. A **one-to-many** relationship becomes a foreign key on the "many" side; total participation adds `NOT NULL`.
3. A **many-to-many** relationship becomes its own table whose primary key combines the keys of both sides, plus the relationship's attributes.
4. A **one-to-one** relationship becomes a foreign key with `UNIQUE` on either side.
5. A **weak entity set** becomes a table keyed by the owner's key plus the discriminator, with a foreign key to the owner (deleting the owner deletes it).
6. A **multivalued attribute** becomes a table of (owner key, value); a **composite** attribute is flattened into columns.

The diagram above, reduced with these rules, in SQLite (3.55.0 here; all data invented):

```python
import sqlite3

SCHEMA = """
CREATE TABLE donor   (donor_id TEXT PRIMARY KEY, species TEXT NOT NULL);
CREATE TABLE sample  (sample_id TEXT PRIMARY KEY,
                      donor_id  TEXT NOT NULL REFERENCES donor,          -- 1:N, total participation
                      tissue    TEXT);
CREATE TABLE library (library_id TEXT PRIMARY KEY,
                      sample_id  TEXT NOT NULL REFERENCES sample,        -- 1:N
                      kit        TEXT NOT NULL);
CREATE TABLE run     (run_id TEXT PRIMARY KEY, instrument TEXT NOT NULL, run_date TEXT NOT NULL);
CREATE TABLE lane    (run_id  TEXT NOT NULL REFERENCES run ON DELETE CASCADE,   -- weak entity
                      lane_no INTEGER NOT NULL CHECK (lane_no BETWEEN 1 AND 8),
                      PRIMARY KEY (run_id, lane_no));
CREATE TABLE loading (library_id TEXT NOT NULL REFERENCES library,       -- M:N library-lane
                      run_id     TEXT NOT NULL,
                      lane_no    INTEGER NOT NULL,
                      barcode    TEXT NOT NULL,
                      reads      INTEGER CHECK (reads >= 0),
                      PRIMARY KEY (library_id, run_id, lane_no),
                      UNIQUE (run_id, lane_no, barcode),
                      FOREIGN KEY (run_id, lane_no) REFERENCES lane ON DELETE CASCADE);
CREATE TABLE variant (variant_id TEXT PRIMARY KEY, chrom TEXT NOT NULL, pos INTEGER NOT NULL,
                      ref TEXT NOT NULL, alt TEXT NOT NULL, UNIQUE (chrom, pos, ref, alt));
CREATE TABLE gene    (gene_id TEXT PRIMARY KEY, symbol TEXT NOT NULL);
CREATE TABLE genotype_call (sample_id  TEXT NOT NULL REFERENCES sample,  -- M:N with attributes
                            variant_id TEXT NOT NULL REFERENCES variant,
                            gt TEXT NOT NULL, depth INTEGER,
                            PRIMARY KEY (sample_id, variant_id));
CREATE TABLE annotation (variant_id TEXT NOT NULL REFERENCES variant,    -- M:N variant-gene
                         gene_id    TEXT NOT NULL REFERENCES gene,
                         consequence TEXT NOT NULL,
                         PRIMARY KEY (variant_id, gene_id));
"""
con = sqlite3.connect(":memory:")
con.execute("PRAGMA foreign_keys = ON")
con.executescript(SCHEMA)
data = {   # all invented
    "donor": [("D1", "Homo sapiens"), ("D2", "Homo sapiens")],
    "sample": [("S1", "D1", "tumour"), ("S2", "D1", "blood"), ("S3", "D2", "blood")],
    "library": [("L1", "S1", "kitA"), ("L2", "S2", "kitA"), ("L3", "S3", "kitB")],
    "run": [("R1", "instrX", "2026-03-02"), ("R2", "instrX", "2026-03-09")],
    "lane": [("R1", 1), ("R1", 2), ("R2", 1)],
    "loading": [("L1", "R1", 1, "ACGTAC", 4_100_000), ("L2", "R1", 1, "TGCATG", 3_900_000),
                ("L1", "R1", 2, "ACGTAC", 4_300_000), ("L3", "R2", 1, "ACGTAC", 5_000_000),
                ("L1", "R2", 1, "GGTTAA", 2_000_000)],
    "variant": [("v1", "chr7", 1200, "A", "G"), ("v2", "chr7", 5310, "C", "T")],
    "gene": [("gA", "geneA"), ("gB", "geneB")],
    "genotype_call": [("S1", "v1", "0/1", 35), ("S2", "v1", "0/0", 40), ("S1", "v2", "1/1", 22), ("S3", "v2", "0/1", 18)],
    "annotation": [("v1", "gA", "missense"), ("v2", "gA", "intron"), ("v2", "gB", "upstream")],
}
with con:
    for table, rows in data.items():
        con.executemany(f"INSERT INTO {table} VALUES ({', '.join('?' * len(rows[0]))})", rows)

print(con.execute("""SELECT s.sample_id, count(DISTINCT lo.run_id) AS runs, sum(lo.reads) AS reads
                     FROM sample s JOIN library l USING (sample_id) JOIN loading lo USING (library_id)
                     GROUP BY s.sample_id ORDER BY s.sample_id""").fetchall())
for name, sql in {
    "same barcode twice on a lane": "INSERT INTO loading VALUES ('L2', 'R1', 2, 'ACGTAC', 10)",
    "lane 9": "INSERT INTO lane VALUES ('R2', 9)",
    "sample without donor": "INSERT INTO sample VALUES ('S4', NULL, 'blood')",
}.items():
    try:
        con.execute(sql); print(name, "accepted")
    except sqlite3.IntegrityError as err:
        print(f"{name}: {err}")
```

```text
[('S1', 2, 10400000), ('S2', 1, 3900000), ('S3', 1, 5000000)]
same barcode twice on a lane: UNIQUE constraint failed: loading.run_id, loading.lane_no, loading.barcode
lane 9: CHECK constraint failed: lane_no BETWEEN 1 AND 8
sample without donor: NOT NULL constraint failed: sample.donor_id
```

Library `L1` sits on three lanes of two runs, which no column of `library` could hold. Each requirement sentence became a constraint: a barcode is unique within a lane (`UNIQUE (run_id, lane_no, barcode)`), lanes are numbered 1 to 8, every sample has a donor.

## Advanced (L3)

**Weak entities and deletion.** A lane exists only within its run; the cascading foreign keys make the database enforce it:

```python
with con:
    con.execute("DELETE FROM run WHERE run_id = 'R2'")
print(con.execute("SELECT count(*) FROM lane").fetchone(), con.execute("SELECT count(*) FROM loading").fetchone())
```

```text
(2,) (3,)
```

Lane `R2`/1 and its two loadings went with the run. Cascading is right for weak entities and dangerous elsewhere: deleting a sample should be refused while calls reference it, which is the default behaviour of a foreign key without `ON DELETE CASCADE`.

**Specialization.** Variants come as SNVs, indels and structural variants, each with its own attributes (an SV has an end and a type). E-R models this as specialization of an entity set; the reduction can use one table with a type column and nullable subtype columns, one table per subtype sharing the parent's key, or tables for subtypes only.[^silb] One table is simplest to query but weakens constraints (an SNV with an end coordinate is accepted); a table per subtype keeps constraints exact at the cost of joins.

**Non-binary relationships.** A call made by a given caller for a given sample and variant is a ternary relationship. Replacing it by three binary relationships among the original entity sets loses information (Exercise 5); replacing it by a new entity set (one row per call) linked to the three entity sets by binary relationships keeps it.[^silb]

**Flexible attributes.** Sample metadata vary between projects (tissue, treatment, time point, dozens of optional fields). Storing them as rows of (sample, attribute, value) accepts anything but gives up types, constraints and simple queries; a fixed core of typed columns plus a documented extension table, or a document column, are the usual compromises ([[Metadata]], [[NoSQL Database]]).

## Mathematical representation

An entity set is a finite set $E$; a binary relationship set between $E_1$ and $E_2$ is a relation $R \subseteq E_1 \times E_2$ ([[Binary Relation]]). For $e \in E_1$, let $\deg_R(e) = \lvert \{e_2 : (e, e_2) \in R\} \rvert$.

- **Cardinality as bounds.** "Each $e_1$ is linked to at most one $e_2$" ($\deg_R(e) \le 1$ for all $e \in E_1$) makes $R$ the graph of a partial function $E_1 \rightharpoonup E_2$: many-to-one, implemented as a foreign key in $E_1$ ([[Function]]). Many-to-many imposes no bound.
- **Participation.** Total participation of $E_1$ means $\deg_R(e) \ge 1$ for every $e$; with the bound above, $R$ is a total function, hence `NOT NULL`. Crow's foot symbols are the pair $(\min, \max)$ of $\deg_R$: `||` is $(1, 1)$, `o{` is $(0, \infty)$.
- **Weak entity.** Entities of $W$ are identified by $(k, d)$ with $k$ the owner's key and $d$ the discriminator: the key of $W$ is the composite $(k, d)$.
- **Ternary relationships.** For $T \subseteq E_1 \times E_2 \times E_3$, the three binary projections $\pi_{12}, \pi_{13}, \pi_{23}$ satisfy $T \subseteq \pi_{12}(T) \bowtie \pi_{13}(T) \bowtie \pi_{23}(T)$, with equality not guaranteed: the join may add tuples ([[Relational Algebra]]).

## Computational representation

An E-R design lives as text (Mermaid `erDiagram`, as above) next to the SQL it maps to, and the mapping can be checked in the other direction: the foreign keys stored in the catalog are the edges of the diagram.

```python
tables = [r[0] for r in con.execute("SELECT name FROM sqlite_schema WHERE type = 'table' ORDER BY name")]
for t in tables:
    fks = {}
    for fk_id, seq, target, col, *_ in con.execute(f"PRAGMA foreign_key_list({t})"):
        fks.setdefault((fk_id, target), []).append(col)
    for (_, target), cols in sorted(fks.items(), key=lambda kv: kv[0][1]):
        print(f"{t}({', '.join(cols)}) -> {target}")
```

```text
annotation(gene_id) -> gene
annotation(variant_id) -> variant
genotype_call(sample_id) -> sample
genotype_call(variant_id) -> variant
lane(run_id) -> run
library(sample_id) -> sample
loading(run_id, lane_no) -> lane
loading(library_id) -> library
sample(donor_id) -> donor
```

Tables with two outgoing edges and a composite key (`annotation`, `genotype_call`, `loading`) are many-to-many relationships; `lane` is the weak entity. The same walk over an inherited database recovers its diagram.

## Worked example

> [!example] From a VCF layout back to entities
> A multi-sample VCF ([[VCF Format]]) has one line per site and one column per sample holding `GT:DP` (invented: `chr7 1200 A G 0/1:35 0/0:40 .`).
> 1. **Entities**: the site and allele, `variant(chrom, pos, ref, alt)`; the `sample`, from the header.
> 2. **Relationship**: the cell at (site, sample) is a `genotype_call` with attributes `gt` and `depth`; sample to variant is many-to-many.
> 3. **Missing cells**: `.` (no call) becomes no row, not a row with NULLs, a convention to document.
> 4. **Mapping**: `genotype_call(sample_id, variant_id, gt, depth)`, key `(sample_id, variant_id)`, two foreign keys (rule 3).
> 5. **Back to wide** when a tool needs the VCF shape:
>
> ```python
> print(con.execute("""SELECT v.chrom, v.pos, v.ref, v.alt,
>                             max(CASE WHEN c.sample_id = 'S1' THEN c.gt END) AS S1,
>                             max(CASE WHEN c.sample_id = 'S2' THEN c.gt END) AS S2,
>                             max(CASE WHEN c.sample_id = 'S3' THEN c.gt END) AS S3
>                      FROM variant v LEFT JOIN genotype_call c USING (variant_id)
>                      GROUP BY v.variant_id ORDER BY v.pos""").fetchall())
> ```
>
> ```text
> [('chr7', 1200, 'A', 'G', '0/1', '0/0', None), ('chr7', 5310, 'C', 'T', '1/1', None, '0/1')]
> ```
>
> Adding a sample adds rows to `genotype_call` and changes no table definition; the wide shape is a view computed on demand ([[Tidy Data]]).

## Common misconceptions

> [!warning] "One table per entity is enough"
> Many-to-many relationships need their own table. A `runs` column holding `R1,R2` cannot be joined, indexed or constrained, and breaks the first normal form ([[Database Normalization]]).

> [!warning] "Relationship attributes belong to one of the entities"
> A read depth stored in `variant` holds one value where there is one per sample; stored in `sample`, one per variant. Attributes that depend on the pair go on the relationship.

> [!warning] "The E-R diagram is the database"
> It is the conceptual design. Indexes, deliberate denormalization for analytics and storage layout are later, physical decisions ([[Database Index]], [[Columnar Storage]]).

## Exercises

> [!question] Exercise 1 (L2)
> Give the crow's foot ends and the table design for: "a library may be loaded on several lanes; a lane carries one or more libraries".

> [!success]- Solution
> Many-to-many, with participation total on the lane side (a lane carries at least one library) and partial on the library side: `LIBRARY ||--o{ LOADING` and `LANE ||--|{ LOADING`. Table `loading(library_id, run_id, lane_no, ...)` with key `(library_id, run_id, lane_no)`. "At least one library per lane" is not expressible with keys alone; it needs a check in the loading procedure or a trigger.

> [!question] Exercise 2 (L2)
> A colleague proposes `variant(variant_id, chrom, pos, ref, alt, sample_id, gt, depth)`. Name two problems and give the fix.

> [!success]- Solution
> The site attributes repeat for every sample carrying it (redundancy, risk of inconsistent copies), and a variant not yet called in any sample cannot be stored without NULL `sample_id`. `variant_id` is no longer a key. Fix: `variant(variant_id, chrom, pos, ref, alt)` plus `genotype_call(sample_id, variant_id, gt, depth)` (rule 3).

> [!question] Exercise 3 (L2, Python)
> On the facility database, after the deletion of run `R2` above, list the libraries loaded on more than one lane, then explain why the query needs no join.

> [!success]- Solution
> ```python
> print(con.execute("""SELECT library_id, count(*) FROM loading GROUP BY library_id HAVING count(*) > 1""").fetchall())
> ```
> ```text
> [('L1', 2)]
> ```
> `L1` keeps its two lanes of `R1`. Each row of the relationship table is one (library, lane) pair, so counting rows per library counts lanes directly.

> [!question] Exercise 4 (L3)
> Variants are SNVs, indels or structural variants; SVs add `end` and `sv_type`. Compare one table with a `kind` column against a table per subtype, for a pipeline that mostly runs "all variants in a region" queries.

> [!success]- Solution
> One table answers region queries with one index on `(chrom, pos)` and no join; the price is nullable SV columns and constraints written as `CHECK (kind = 'SV' OR end IS NULL)`. A table per subtype (each keyed by `variant_id`) keeps exact constraints but region queries touch every subtype table. For region-heavy workloads the single table with checks is the usual choice; the subtype tables pay off when subtypes have many specific attributes.

> [!question] Exercise 5 (L3, Python)
> Calls (invented): (S1, v1, callerA), (S1, v2, callerB), (S2, v1, callerB). Store them as three binary relationships (sample-variant, sample-caller, variant-caller), rebuild the triples by joining, and compare.

> [!success]- Solution
> ```python
> calls = {("S1", "v1", "callerA"), ("S1", "v2", "callerB"), ("S2", "v1", "callerB")}    # invented
> sv = {(s, v) for s, v, c in calls}
> sc = {(s, c) for s, v, c in calls}
> vc = {(v, c) for s, v, c in calls}
> rebuilt = {(s, v, c) for s, v in sv for s2, c in sc if s2 == s if (v, c) in vc}
> print(sorted(rebuilt - calls))
> ```
> ```text
> [('S1', 'v1', 'callerB')]
> ```
> Each pair of the spurious triple exists (S1 has v1, S1 was run through callerB, callerB called v1 somewhere), but callerB never called v1 in S1. A `call` entity (or table) with three foreign keys keeps the fact. Whether a decomposition can be rejoined exactly is the lossless-join question of [[Database Normalization]].

## Mastery checklist

- [ ] 1 Recognized: I can name entity set, relationship set, cardinality, participation and weak entity, and read crow's foot symbols.
- [ ] 2 Understood: I can explain why attributes of a pair belong on the relationship and why many-to-many needs its own table.
- [ ] 3 Practiced: I can turn requirement sentences into a diagram and reduce it to SQLite tables with keys, foreign keys and cascades.
- [ ] 4 Applied: the sample metadata of [[10-genomic-pipeline]] and the calls compared in [[03-genome-diff]] follow a schema I designed from an E-R diagram.
- [ ] 5 Explained: I can teach cardinalities as functional constraints, specialization strategies and the loss of information when ternary relationships are split.

## References

[^chen]: [[Chen 1976 - The Entity-Relationship Model - Toward a Unified View of Data]], *ACM Transactions on Database Systems* 1(1):9-36: entities and relationships, entity sets and relationship sets, attributes, and the entity-relationship diagram as a design technique.
[^silb]: [[Database System Concepts (Silberschatz)]], 7th ed. (2019): the E-R model (mapping cardinalities, participation, weak entity sets and discriminators, specialization, non-binary relationships) and its reduction to relational schemas.
