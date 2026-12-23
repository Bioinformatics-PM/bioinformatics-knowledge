---
aliases:
  - NoSQL
  - Non-Relational Database
  - Key-Value Store
  - Document Store
  - Wide-Column Store
  - Base de données NoSQL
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
  - "[[Data Serialization]]"
  - "[[Hash Table]]"
related:
  - "[[Database Normalization]]"
  - "[[Database Transaction]]"
  - "[[Embedded Database]]"
  - "[[Columnar Storage]]"
  - "[[Graph Database]]"
  - "[[Resource Description Framework]]"
  - "[[Programmatic Database Access]]"
  - "[[Accession Number]]"
  - "[[Sparse Matrix]]"
projects: []
sources:
  - "[[Cattell 2010 - Scalable SQL and NoSQL Data Stores]]"
  - "[[DeCandia 2007 - Dynamo - Amazon's Highly Available Key-Value Store]]"
  - "[[Chang 2006 - Bigtable - A Distributed Storage System for Structured Data]]"
  - "[[Python Documentation]]"
  - "[[UniProt]]"
---

# NoSQL Database

> [!abstract]
> A NoSQL database gives up some of what relational databases guarantee (a fixed schema, joins, multi-record transactions) to store records by key, as flexible documents or in huge sparse tables spread over many machines.

## Definition

**NoSQL** ("Not Only SQL", or non-relational) names a family of data stores designed to scale simple operations, reads and writes of single records, over many servers. Cattell's survey lists their shared features: horizontal scaling of simple operations, replication and partitioning of data across servers, a simple call-level interface instead of SQL, a weaker concurrency model than ACID transactions, and the ability to add attributes to records dynamically. He sorts them by data model:[^cattell]

- **key-value stores**: a value, opaque to the store, found by a key;
- **document stores**: self-describing, nested records (JSON-like), indexed and queried by their fields;
- **extensible record stores**, also called **wide-column stores**: rows with a variable set of columns, partitioned by rows and by groups of columns, after Google's Bigtable.

Graph databases, a fourth non-relational model, have their own note ([[Graph Database]]).

## Why it matters

- **Know when not to use one.** Most bioinformatics data (sample sheets, annotations, count tables, variant tables) is tabular, fits on one machine, and is better served by an [[Embedded Database]], [[Columnar Storage]] or a relational server, with joins and transactions.
- **Heterogeneous records.** API responses from biological databases are nested JSON whose fields vary from record to record ([[Programmatic Database Access]], [[Data Serialization]]): the document model stores them as they come.
- **Caches by identifier.** Memoizing lookups by [[Accession Number]] is a key-value problem.
- **Very large, sparse tables.** Genotype calls of thousands of samples at millions of positions form a table where most cells are empty and access goes by genomic range: the wide-column model fits ([[Sparse Matrix]]).

## Core (L2)

### Four models, four units of access

| Model | Unit | Query by | Systems in Cattell's survey[^cattell] |
|---|---|---|---|
| relational (reference) | row of a table, joined at query time | any predicate, joins ([[SQL]]) | MySQL Cluster, VoltDB (scalable relational) |
| key-value | opaque value | key only | Voldemort, Riak, Redis (after Amazon's Dynamo) |
| document | nested record | key, or indexed fields | SimpleDB, CouchDB, MongoDB |
| extensible record (wide-column) | cell in a sparse row | row key, row range, column family | HBase, Cassandra (after Google's Bigtable) |

### Key-value: get and put

Dynamo, Amazon's key-value store, exposes a primary-key-only interface, `get(key)` and `put(key, value)`, and treats the value as an opaque blob.[^dynamo] Python's standard library has a local key-value store, `dbm`, whose default backend in Python 3.13 is SQLite:[^dbm]

```python
import dbm, json, pathlib, tempfile

tmp = pathlib.Path(tempfile.mkdtemp())
with dbm.open(str(tmp / "cache"), "c") as kv:          # bytes key -> bytes value, nothing else
    kv["P04637"] = json.dumps({"gene": "TP53", "length": 393})
    kv["P38398"] = json.dumps({"gene": "BRCA1", "length": 1863})
    print(json.loads(kv["P04637"]), "P99999" in kv, sorted(kv.keys()))
print(dbm.whichdb(str(tmp / "cache")))
```

```text
{'gene': 'TP53', 'length': 393} False [b'P04637', b'P38398']
dbm.sqlite3
```

The keys are UniProt accessions, the lengths those of the human proteins in UniProt.[^uniprot] The store cannot answer "all proteins longer than 1,000 residues" without reading every value: the value is opaque, so there is no secondary index.

### Document: records that describe themselves

A document store keeps each record as a self-describing document whose fields may differ from one record to the next, indexes some fields, and offers a simple query mechanism.[^cattell] SQLite's JSON functions are enough to see the model at work (invented records shaped like API responses):

```python
import sqlite3

docs = [  # invented records: fields vary from record to record
    {"id": "g1", "symbol": "TP53", "organism": {"name": "Homo sapiens", "taxid": 9606},
     "transcripts": [{"id": "t1", "length": 2512}, {"id": "t2", "length": 2331}]},
    {"id": "g2", "symbol": "Trp53", "organism": {"name": "Mus musculus", "taxid": 10090},
     "transcripts": [{"id": "t3", "length": 1801}], "synonyms": ["p53"]},
    {"id": "g3", "symbol": "BRCA1", "organism": {"name": "Homo sapiens", "taxid": 9606}},
]
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE gene_doc (doc TEXT NOT NULL CHECK (json_valid(doc)))")
db.executemany("INSERT INTO gene_doc VALUES (?)", [(json.dumps(d),) for d in docs])
db.execute("CREATE INDEX by_taxid ON gene_doc (json_extract(doc, '$.organism.taxid'))")
print(db.execute("""SELECT json_extract(doc, '$.symbol'), json_array_length(doc, '$.transcripts')
                    FROM gene_doc WHERE json_extract(doc, '$.organism.taxid') = 9606""").fetchall())
print(db.execute("""SELECT json_extract(d.doc, '$.symbol'), json_extract(t.value, '$.length')
                    FROM gene_doc AS d, json_each(d.doc, '$.transcripts') AS t ORDER BY 2 DESC""").fetchall())
print(db.execute("EXPLAIN QUERY PLAN SELECT doc FROM gene_doc WHERE json_extract(doc, '$.organism.taxid') = 9606").fetchall())
```

```text
[('TP53', 2), ('BRCA1', None)]
[('TP53', 2512), ('TP53', 2331), ('Trp53', 1801)]
[(3, 0, 61, 'SEARCH gene_doc USING INDEX by_taxid (<expr>=?)')]
```

Three properties of the model show up: a missing field is simply absent (`BRCA1` has no transcripts, `None`), nested arrays are part of the record instead of a second table, and an index on a field path turns a scan into a search ([[Database Index]]). The cost is the relational one in reverse: the transcripts are duplicated inside each gene document, and a question across documents (all transcripts longer than 2,000 nt) needs an unnesting step.

### Wide-column: a sorted, sparse map

Bigtable is "a sparse, distributed, persistent multi-dimensional sorted map", indexed by a row key, a column key and a timestamp, each value an uninterpreted array of bytes. Rows are kept in lexicographic order of their keys, and columns are grouped into **column families** (`family:qualifier`).[^bigtable] A minimal in-memory version:

```python
import bisect

class WideColumnTable:
    """(row key, 'family:qualifier', timestamp) -> value, rows kept sorted by key."""
    def __init__(self):
        self.keys, self.cells = [], {}
    def put(self, row, column, value, ts):
        if row not in self.cells:
            bisect.insort(self.keys, row)
            self.cells[row] = {}
        self.cells[row].setdefault(column, []).append((ts, value))
    def get(self, row, column):
        return max(self.cells[row][column])[1]            # newest version wins
    def scan(self, start, stop):                          # rows with start <= key < stop
        i, j = bisect.bisect_left(self.keys, start), bisect.bisect_left(self.keys, stop)
        return [(k, sorted(self.cells[k])) for k in self.keys[i:j]]

def rowkey(chrom, pos):
    return f"{chrom}:{pos:010d}"                         # zero-padded: string order = numeric order

t = WideColumnTable()                                     # invented genotype calls
t.put(rowkey("chr7", 1_250_000), "call:S1", "0/1", ts=1)
t.put(rowkey("chr7", 1_250_000), "call:S1", "1/1", ts=2)   # re-called later: new version
t.put(rowkey("chr7", 1_250_000), "info:depth", "35", ts=1)
t.put(rowkey("chr7", 1_100_000), "call:S2", "0/1", ts=1)
t.put(rowkey("chr7", 12_000_000), "call:S3", "1/1", ts=1)
print(t.get(rowkey("chr7", 1_250_000), "call:S1"))
for row, columns in t.scan(rowkey("chr7", 1_000_000), rowkey("chr7", 2_000_000)):
    print(row, columns)
print(sorted(["chr7:1250000", "chr7:12000000"]), sorted([rowkey("chr7", 1_250_000), rowkey("chr7", 12_000_000)]))
```

```text
1/1
chr7:0001100000 ['call:S2']
chr7:0001250000 ['call:S1', 'info:depth']
['chr7:12000000', 'chr7:1250000'] ['chr7:0001250000', 'chr7:0012000000']
```

The only fast queries are by row key and by row-key range, so the **row key design** is the schema design. Unpadded, `chr7:12000000` sorts before `chr7:1250000`; padded, string order equals position order and a region is one contiguous scan. Rows hold only the columns they have: a sample absent at a position costs nothing.

### Choosing

```mermaid
flowchart TD
  Q1{"Do queries join entities or need multi-record transactions?"} -- yes --> REL["relational (embedded or server)"]
  Q1 -- no --> Q2{"How is data accessed?"}
  Q2 -- "by one key, value opaque" --> KV["key-value"]
  Q2 -- "whole nested records, queried by fields" --> DOC["document"]
  Q2 -- "row-key ranges over huge sparse rows" --> WC["wide-column"]
  Q2 -- "paths between entities" --> GR["graph database"]
  REL -.->|"outgrows one machine?"| Q3["partition it, or accept a NoSQL model's limits"]
```

NoSQL schemas are designed **from the queries**: you duplicate data so that each frequent question reads one record or one range, the opposite of [[Database Normalization]], and pay with harder updates and weaker integrity.

## Advanced (L3)

- **Replication and the CAP trade-off.** Proponents of NoSQL systems often cite Brewer's CAP theorem: a distributed system cannot have consistency, availability and partition tolerance all at once, so many of them relax consistency (BASE: "basically available, soft state, eventually consistent") rather than ACID.[^cattell] Dynamo was built to stay writable: it sacrifices consistency under some failure scenarios, reconciles diverging versions of an object with vector clocks and application-assisted conflict resolution, and guarantees only that updates eventually reach all replicas.[^dynamo]
- **Quorums.** Dynamo replicates each key on $N$ nodes; a write waits for $W$ acknowledgements and a read for $R$ responses, and choosing $R + W > N$ yields a quorum-like system (the simulation in Computational representation measures stale reads).[^dynamo]
- **Partitioning.** Dynamo spreads keys with **consistent hashing**: nodes and keys sit on a ring, a key belongs to the next node clockwise, and adding a node moves only the keys of one arc (Exercise 4).[^dynamo] Bigtable instead splits the sorted row space into ranges called **tablets**, the unit of distribution and load balancing, which preserves range scans.[^bigtable]
- **Log-structured storage.** Bigtable writes go to a commit log and an in-memory buffer (memtable), periodically frozen into immutable sorted files (SSTables) that are merged in the background: writes are sequential, and reads consult the memtable and a few SSTables.[^bigtable]
- **Convergence.** Cattell's fourth category, scalable relational systems, partitions SQL databases across servers while keeping SQL and transactions;[^cattell] meanwhile many document stores have added secondary indexes, query languages and transactions. The categories describe data models more than products.

## Mathematical representation

**Quorum intersection.** Let replicas be $\{1, \dots, N\}$, a write acknowledged by a set $\mathcal{W}$ with $|\mathcal{W}| = W$ and a read answered by $\mathcal{R}$ with $|\mathcal{R}| = R$. Then $|\mathcal{R} \cap \mathcal{W}| \ge R + W - N$. If $R + W > N$, every read contacts at least one replica holding the latest acknowledged write. If $R + W \le N$ and both sets are chosen uniformly at random, the read misses the write with probability

$$P(\text{stale}) = \frac{\binom{N - W}{R}}{\binom{N}{R}} .$$

> [!tip] In plain words
> Among all the ways to choose $R$ replicas out of $N$, take the share that picks only replicas that missed the write. With 5 replicas, 2 up to date and 2 asked: 3 choices out of 10, a 30 % chance of a stale answer.

For $N = 3$: $(R, W) = (1, 1)$ gives $2/3$, $(1, 2)$ gives $1/3$.

**Rehashing cost.** With keys hashed uniformly and $n$ nodes, placement by $h(k) \bmod n$ keeps a key on the same node after adding one node only if $h \bmod n = h \bmod (n+1)$, which for $n = 4$ happens when $h \bmod 20 \in \{0, 1, 2, 3\}$: probability $4/20$, so 80 % of keys move. On a consistent-hashing ring, the new node takes over one arc, on average a fraction $1/(n + 1)$ of the keys, and only those move.

## Computational representation

Quorum reads simulated with the standard library ($N = 3$ replicas, one write then one read per trial):

```python
import random

def stale_fraction(n, r, w, trials=20_000, seed=0):
    rng = random.Random(seed)
    stale = 0
    for _ in range(trials):
        version = [0] * n                                  # every replica holds version 0
        for i in rng.sample(range(n), w):                  # the write is acknowledged by w replicas
            version[i] = 1
        if max(version[i] for i in rng.sample(range(n), r)) < 1:
            stale += 1
    return stale / trials

for r, w in ((1, 1), (1, 2), (2, 2), (1, 3), (3, 1)):
    print(f"N=3 R={r} W={w} R+W>N={r + w > 3} stale={stale_fraction(3, r, w):.3f}")
```

```text
N=3 R=1 W=1 R+W>N=False stale=0.666
N=3 R=1 W=2 R+W>N=False stale=0.329
N=3 R=2 W=2 R+W>N=True stale=0.000
N=3 R=1 W=3 R+W>N=True stale=0.000
N=3 R=3 W=1 R+W>N=True stale=0.000
```

The simulation matches the formula ($0.667$, $0.333$, then 0). $(R, W) = (1, 3)$ makes reads fast and writes fragile (one node down blocks writes); $(3, 1)$ the reverse; $(2, 2)$ balances them. In this model replicas never catch up; real systems also propagate writes in the background, so staleness is a window, not a permanent state.

## Worked example

> [!example] Genotype calls for 5,000 samples at 2 million positions, three ways
> Three frequent questions: (Q1) all calls of sample S12; (Q2) all samples' calls in chr7:1.20-1.30 Mb; (Q3) number of variant calls per gene, joining gene annotations.
>
> | Design | Q1 | Q2 | Q3 |
> |---|---|---|---|
> | relational: `call(sample, chrom, pos, gt)` + `gene(chrom, start, end, name)` | index on sample | index on (chrom, pos) | one SQL join and GROUP BY |
> | document: one document per sample with a nested array of calls | one read | read all 5,000 documents | application code |
> | wide-column: row key `chrom:pos` (padded), column `call:<sample>` | scan all rows for one column | one row-key range scan | application code |
>
> 1. Each NoSQL design makes one question a single read or range, and pushes the others to full scans or code: the schema encodes the access pattern.
> 2. With both Q1 and Q2 frequent at scale, wide-column stores keep **two** tables (one keyed by position, one by sample), duplicating every call: denormalization on purpose.
> 3. At $10^{10}$ possible cells with mostly reference calls, the wide-column layout stores only non-empty cells, like a [[Sparse Matrix]]. On one machine, a sorted [[Columnar Storage|Parquet]] table queried by DuckDB answers all three questions, which is why NoSQL is a choice of scale, not of data type.

## Common misconceptions

> [!warning] "NoSQL means no schema"
> The schema moves from the database into the code that reads the data ("schema on read"). Fields still have names and types; nobody checks them on write, so inconsistent records (`taxid` as a number here, a string there) are found late.

> [!warning] "NoSQL is faster than SQL"
> Speed comes from restricting operations (by key, by range) and from partitioning over machines. On one machine, the embedded SQL engines of [[Embedded Database]] answer point lookups in microseconds; a distributed store adds network round trips.

> [!warning] "Eventually consistent means I will read my write"
> Not necessarily: with $R + W \le N$ a read can miss the latest write (2 times in 3 for $N = 3$, $R = W = 1$). Read-your-writes needs a quorum or a guarantee from the system.

## Exercises

> [!question] Exercise 1 (L2)
> Choose a data model for each, with one reason: (a) caching UniProt entries fetched by accession; (b) storing heterogeneous JSON responses of a gene-annotation API, queried by organism; (c) a laboratory sample-tracking system with transfers between freezers; (d) protein-protein interactions queried as paths.

> [!success]- Solution
> (a) Key-value: access is only by accession, the value is the whole entry. (b) Document: nested, variable records, with an index on the organism field. (c) Relational: entities linked by keys and multi-record updates that must be atomic ([[Database Transaction]], [[Laboratory Information Management System]]). (d) Graph database: queries follow edges ([[Graph Database]]).

> [!question] Exercise 2 (L2)
> In the wide-column example, what goes wrong with the row key `f"{pos}:{chrom}"`, and with an unpadded `f"{chrom}:{pos}"`? Propose a key for scans by sample within a region.

> [!success]- Solution
> `pos:chrom` sorts by position first, mixing chromosomes, so a region of chr7 is scattered across the key space. Unpadded keys sort as strings: `chr7:12000000` comes before `chr7:1250000` (as the output shows), so a numeric range is not a key range. For scans by sample within a region, a second table keyed by `sample:chrom:pos` (padded) makes each sample's region one range.

> [!question] Exercise 3 (L3)
> With $N = 5$ replicas, compute $P(\text{stale})$ for $R = W = 2$, and the smallest $R$ that guarantees fresh reads when $W = 3$. What does $W = 3$ cost when two nodes are down?

> [!success]- Solution
> $P = \binom{3}{2} / \binom{5}{2} = 3/10 = 0.3$. With $W = 3$, $R + W > 5$ requires $R \ge 3$. With two nodes down, three remain: writes and reads still succeed, but a third failure blocks both. Larger quorums buy consistency with availability.

> [!question] Exercise 4 (L3, Python)
> Measure the fraction of 20,000 keys that change node when a fifth node joins four, with modulo hashing and with consistent hashing, then with 100 virtual nodes per server. Compare with the formulas.

> [!success]- Solution
> ```python
> import hashlib
>
> def h(x):
>     return int.from_bytes(hashlib.md5(x.encode()).digest()[:8], "big")
>
> def ring_owner(key, nodes):
>     """Consistent hashing: the first node clockwise from the key's position on the ring."""
>     points = sorted((h(n), n) for n in nodes)
>     i = bisect.bisect_right([p for p, _ in points], h(key)) % len(points)
>     return points[i][1]
>
> keys = [f"sample{i}" for i in range(20_000)]
> four, five = ["A", "B", "C", "D"], ["A", "B", "C", "D", "E"]
> moved_mod = sum(h(k) % 4 != h(k) % 5 for k in keys) / len(keys)
> moved_ring = sum(ring_owner(k, four) != ring_owner(k, five) for k in keys) / len(keys)
> print(f"modulo hashing: {moved_mod:.3f} of keys move; consistent hashing: {moved_ring:.3f}")
> vnodes = lambda nodes: [f"{n}#{v}" for n in nodes for v in range(100)]   # 100 virtual nodes each
> moved_v = sum(ring_owner(k, vnodes(four)).split("#")[0] != ring_owner(k, vnodes(five)).split("#")[0] for k in keys) / len(keys)
> print(f"consistent hashing, 100 virtual nodes per server: {moved_v:.3f}")
> ```
>
> ```text
> modulo hashing: 0.799 of keys move; consistent hashing: 0.176
> consistent hashing, 100 virtual nodes per server: 0.194
> ```
>
> Modulo hashing moves 80 % of keys ($1 - 4/20$), almost a full reshuffle. Consistent hashing moves only the keys of the arc taken by node E: $1/(n+1) = 0.2$ on average, here 0.176 because with one point per node the arcs are uneven. Many virtual nodes per server even out the arcs (0.194, close to 0.2) and the load, which is why Dynamo assigns several positions on the ring to each node.[^dynamo]

## Mastery checklist

- [ ] 1 Recognized: I can name the key-value, document and wide-column models with one example system each.
- [ ] 2 Understood: I can explain what each model gives up relative to relational databases and why schemas are designed from queries.
- [ ] 3 Practiced: I can store and query JSON documents, design a sortable row key, and compute quorum and rehashing probabilities.
- [ ] 4 Applied: I can justify, for a real dataset or service, whether a NoSQL store is needed or whether an embedded, columnar or relational solution suffices.
- [ ] 5 Explained: I can teach CAP and eventual consistency, quorums, consistent hashing and tablets, and the denormalization trade-off.

## References

[^cattell]: [[Cattell 2010 - Scalable SQL and NoSQL Data Stores]], *ACM SIGMOD Record* 39(4):12-27: definition and shared features of NoSQL data stores; key-value, document, extensible record and scalable relational categories with example systems; CAP theorem and BASE versus ACID.
[^dynamo]: [[DeCandia 2007 - Dynamo - Amazon's Highly Available Key-Value Store]], *SOSP '07*: primary-key `get`/`put` interface with opaque values; always-writeable design that sacrifices consistency under some failures; vector clocks and application-assisted reconciliation; eventual consistency; consistent hashing with virtual nodes; $N$, $R$, $W$ quorum with $R + W > N$.
[^bigtable]: [[Chang 2006 - Bigtable - A Distributed Storage System for Structured Data]], *OSDI '06*: the sparse, distributed, persistent multidimensional sorted map indexed by row key, column key and timestamp; lexicographic row order; column families; tablets as the unit of distribution; commit log, memtable and SSTables.
[^dbm]: [[Python Documentation]], 3.13, Library Reference, `dbm`: interfaces to key-value database backends; `dbm.sqlite3` as the default backend for new files since Python 3.13; `whichdb`.
[^uniprot]: [[UniProt]], entries P04637 (cellular tumor antigen p53, human, 393 amino acids) and P38398 (BRCA1, human, 1,863 amino acids).
