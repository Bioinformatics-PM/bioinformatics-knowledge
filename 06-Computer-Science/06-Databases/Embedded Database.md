---
aliases:
  - In-Process Database
  - Embeddable Database
  - Serverless Database
  - Base de données embarquée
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
  - "[[Data Frame]]"
related:
  - "[[Database Transaction]]"
  - "[[Database Index]]"
  - "[[Columnar Storage]]"
  - "[[Hierarchical Data Format]]"
  - "[[NoSQL Database]]"
  - "[[Delimited Text Format]]"
  - "[[Query Processing]]"
  - "[[Laboratory Information Management System]]"
projects:
  - "[[09-genome-browser]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Python Documentation]]"
  - "[[SQLite Documentation]]"
  - "[[Gaffney 2022 - SQLite - Past, Present, and Future]]"
  - "[[Raasveldt 2019 - DuckDB - An Embeddable Analytical Database]]"
  - "[[CMU 15-445 - Database Systems]]"
---

# Embedded Database

> [!abstract]
> An embedded database is a database engine that runs as a library inside your own program and keeps everything in one file, so you get SQL, constraints and transactions without installing or administering a server.

## Definition

An **embedded** (in-process) database is a database management system linked into the application as a library: a query is a function call inside the same process, not a message to a server, and the whole database is usually one ordinary file, or lives only in memory. SQLite is the reference example, "a C library that provides a lightweight disk-based database that doesn't require a separate server process";[^sqlite3] it is designed mainly for transactional work (many small reads and writes), with row-oriented execution and B-tree storage.[^gaffney] **DuckDB** applies the same in-process design to analytical queries (scans, joins and aggregations over many rows).[^duckdb]

## Why it matters

- **Zero installation.** Python ships SQLite in its standard library (`sqlite3`),[^sqlite3] so a pipeline gains a real [[Relational Database]] with one `import`.
- **Lab projects.** [[09-genome-browser]] keeps gene annotations in an embedded database queried by chromosome and position; [[10-genomic-pipeline]] keeps sample metadata and QC metrics in one, instead of a folder of CSV files that drift apart ([[Delimited Text Format]]).
- **One file is the unit of work.** The database is copied, archived and versioned like any output of an analysis; SQLite's file format is cross-platform.[^gaffney]
- **Analytics without a cluster.** DuckDB runs SQL directly over CSV and Parquet files and over in-memory [[Data Frame|data frames]] (demonstrated below), which suits long-format count tables and variant tables on a laptop ([[Columnar Storage]]).

## Core (L2)

### In-process versus client-server

```mermaid
flowchart LR
  subgraph CS["Client-server (e.g. PostgreSQL)"]
    A1["analysis script"] -- "SQL over a socket" --> S1[("server process")]
    A2["other users"] -- "SQL over a socket" --> S1
    S1 --> D1["data directory owned by the server"]
  end
  subgraph EM["Embedded (SQLite, DuckDB)"]
    A3["analysis script + engine library"] -- "function call" --> D2[("one file: pipeline.sqlite")]
  end
```

A query costs a function call instead of a network round trip, and there is nothing to install or administer beyond file permissions; in exchange, many users writing at once is not the design target (below). The rule of the learning path follows: when **one user or one process owns the data**, an embedded engine gives you the relational model without the operations work. The Python documentation describes the usual path: prototype on SQLite, then port to a server such as PostgreSQL when the application grows.[^sqlite3]

### SQLite: records in one file

```python
import sqlite3, pathlib, tempfile

workdir = pathlib.Path(tempfile.mkdtemp())
db = workdir / "pipeline.sqlite"
con = sqlite3.connect(db)                     # creates the file if it does not exist
con.executescript("""
CREATE TABLE sample (sample_id TEXT PRIMARY KEY, tissue TEXT NOT NULL, run_date TEXT);
CREATE TABLE qc (
    sample_id TEXT NOT NULL REFERENCES sample(sample_id),
    metric    TEXT NOT NULL,
    value     REAL,
    PRIMARY KEY (sample_id, metric));
""")
samples = [("S1", "liver", "2026-03-02"), ("S2", "liver", "2026-03-02"), ("S3", "brain", "2026-03-09")]
qc = [("S1", "reads", 2.1e7), ("S1", "dup_rate", 0.12), ("S2", "reads", 1.8e7),
      ("S2", "dup_rate", 0.31), ("S3", "reads", 2.5e7), ("S3", "dup_rate", 0.09)]   # invented toy data
with con:                                     # one transaction: commit on success, rollback on error
    con.executemany("INSERT INTO sample VALUES (?, ?, ?)", samples)
    con.executemany("INSERT INTO qc VALUES (?, ?, ?)", qc)
con.close()
print(sorted(p.name for p in workdir.iterdir()), db.stat().st_size, "bytes")

con = sqlite3.connect(db)                     # any later process can reopen the same file
query = """SELECT s.sample_id, s.tissue, q.value FROM sample AS s JOIN qc AS q USING (sample_id)
           WHERE q.metric = 'dup_rate' AND q.value > ?"""
print(con.execute(query, (0.2,)).fetchall())
con.close()
```

```text
['pipeline.sqlite'] 20480 bytes
[('S2', 'liver', 0.31)]
```

Two tables, their keys and six rows live in one 20 KB file. The connection used as a context manager commits the block on success and rolls it back on an exception, and `?` placeholders bind values safely ([[SQL]]).[^sqlite3]

### One writer at a time

Continuing the program above (Python 3.13, SQLite 3.55):

```python
writer = sqlite3.connect(db, timeout=0, isolation_level=None)   # timeout=0: fail at once instead of waiting
other = sqlite3.connect(db, timeout=0, isolation_level=None)
writer.execute("BEGIN IMMEDIATE")                               # take the write lock now
writer.execute("UPDATE qc SET value = 0.30 WHERE sample_id = 'S2' AND metric = 'dup_rate'")
read = "SELECT value FROM qc WHERE sample_id = 'S2' AND metric = 'dup_rate'"
print("reader during the write:", other.execute(read).fetchone())
try:
    other.execute("BEGIN IMMEDIATE")
except sqlite3.OperationalError as err:
    print("second writer:", err)
writer.execute("COMMIT")
print("reader after commit:", other.execute(read).fetchone())
writer.close(); other.close()
```

```text
reader during the write: (0.31,)
second writer: database is locked
reader after commit: (0.3,)
```

The reader sees the last committed value; a second writer is refused (with the default `timeout` of 5 seconds, it would wait before raising the same error).[^sqlite3] SQLite makes its transactions serializable by allowing a single writer at a time.[^sqlitedoc] Ten pipeline jobs writing into one SQLite file therefore queue behind one another: give writes to a single process, or write one file per job and merge, or use a server ([[Database Transaction]]).

### DuckDB: analytics in the same process

DuckDB is embedded like SQLite but built for analytical SQL, with vectorized execution over columnar data and transactions through multi-version concurrency control.[^duckdb] It reads a pandas data frame by its variable name and a CSV file by its path, without an import step (Computational representation, Exercise 4). Choose by workload:

| Need | Engine |
|---|---|
| sample sheets, QC metrics, annotations; many small reads and updates | SQLite |
| group-bys and joins over millions of rows, Parquet or CSV in place | DuckDB |
| many concurrent writers, network access, per-user permissions | client-server database |

## Advanced (L3)

- **Row engine versus column engine, same process.** The timing in Computational representation (one run on our machine; ratios vary) shows a 2-million-row group-by about 30 times faster in DuckDB, and a primary-key lookup several hundred times faster in SQLite. A row store reads whole rows through a B-tree, ideal for fetching one record; a column store scans only the columns a query names, in vectors ([[Columnar Storage]], [[Query Processing]]).[^gaffney][^cmu] Gaffney and colleagues measured SQLite against DuckDB on analytical, transactional and blob benchmarks, identified SQLite's analytical bottlenecks, and made it up to 4.2 times faster on the Star Schema Benchmark, without changing its row-oriented design.[^gaffney]
- **Durability has a price per commit.** Each committed transaction must reach stable storage ([[Database Transaction]]).[^cmu] Exercise 2 measures 10,000 inserts: about 7 s with one commit per row, 0.02 s in a single transaction. Batch writes; the cost model below explains why.
- **Backups.** A plain file copy taken while a transaction is writing is not guaranteed to be consistent; `Connection.backup` copies a database even while other clients are using it.[^sqlite3]
- **Embedded storage without an engine.** [[Hierarchical Data Format|HDF5]] and Parquet files are also single-user, in-process containers, but they store arrays or columns with no SQL or transactions; DuckDB can query Parquet directly, joining the two worlds.

## Mathematical representation

**Latency.** Let $q$ be the number of queries, $t_e$ the execution time of one query, $t_c$ the cost of a library call and $t_{rt}$ the network round trip to a server. Then

$$T_{\text{server}} = q\,(t_e + t_{rt}), \qquad T_{\text{embedded}} = q\,(t_e + t_c), \qquad \frac{T_{\text{server}}}{T_{\text{embedded}}} \approx \frac{t_e + t_{rt}}{t_e} \text{ when } t_c \ll t_e .$$

> [!tip] In plain words
> Both sides run the same queries, but the server adds a network trip to each one. If a query takes 3 units of time and a trip 300, the server is about 100 times slower. If queries take much longer than trips, the gap disappears.

Point lookups have tiny $t_e$ (about 3 µs measured below), so for them latency, not computation, dominates once a network is involved.

**Write throughput.** With one writer at a time, a transaction holding the lock for $t_w$ caps the system at $1/t_w$ transactions per second, however many processes try to write. A batch of $b$ rows in one transaction costs about $t_0 + b\,t_r$ (a fixed commit cost $t_0$ plus a per-row cost $t_r$), so the row throughput $b/(t_0 + b\,t_r)$ tends to $1/t_r$ as $b$ grows: batching amortizes $t_0$.

## Computational representation

DuckDB 2.0.1, pandas 3.0.5 and SQLite 3.55 on Python 3.13; continuing the first program (`workdir`, `sqlite3`).

```python
import random, timeit
import duckdb, pandas as pd

counts = pd.DataFrame({                       # invented toy counts, long format
    "sample_id": ["S1"] * 3 + ["S2"] * 3 + ["S3"] * 3,
    "gene": ["TP53", "GAPDH", "ALB"] * 3,
    "count": [120, 900, 4000, 80, 750, 3900, 300, 1100, 10]})
duck = duckdb.connect(str(workdir / "analysis.duckdb"))        # one file, like SQLite
duck.execute("CREATE TABLE counts AS SELECT * FROM counts")    # 'counts' resolves to the pandas variable
print(duck.sql("SELECT sample_id, sum(count) AS library_size FROM counts GROUP BY sample_id ORDER BY 1").fetchall())
duck.close()

random.seed(1)
N = 2_000_000                                  # invented rows: (id, sample, gene, count)
rows = [(i, f"S{i % 50}", f"G{i % 20000}", random.randint(0, 1000)) for i in range(N)]
lite = sqlite3.connect(":memory:")
lite.execute("CREATE TABLE c (id INTEGER PRIMARY KEY, sample TEXT, gene TEXT, n INTEGER)")
lite.executemany("INSERT INTO c VALUES (?, ?, ?, ?)", rows)
df = pd.DataFrame(rows, columns=["id", "sample", "gene", "n"])
dk = duckdb.connect()                          # in-memory DuckDB
dk.execute("CREATE TABLE c AS SELECT * FROM df")

agg = "SELECT sample, sum(n) FROM c GROUP BY sample"
point = "SELECT * FROM c WHERE id = 1234567"
for label, sql in (("aggregate", agg), ("point lookup", point)):
    ts = min(timeit.repeat(lambda: lite.execute(sql).fetchall(), number=1, repeat=5))
    td = min(timeit.repeat(lambda: dk.execute(sql).fetchall(), number=1, repeat=5))
    print(f"{label:12s} SQLite {ts * 1e3:8.3f} ms   DuckDB {td * 1e3:8.3f} ms")
print(lite.execute(agg + " ORDER BY 1 LIMIT 2").fetchall() == dk.execute(agg + " ORDER BY 1 LIMIT 2").fetchall())
```

```text
[('S1', 5020), ('S2', 4730), ('S3', 1410)]
aggregate    SQLite  935.504 ms   DuckDB   27.395 ms
point lookup SQLite    0.003 ms   DuckDB    1.163 ms
True
```

Same SQL, same answer, opposite strengths. Times are the best of five runs on one machine.

## Worked example

> [!example] A sample sheet arrives with a typo (invented data)
> Two kidney samples S4 and S5 are added, with QC rows for `S4` and `S9` (a typo for S5). Continuing the first program:
>
> ```python
> con = sqlite3.connect(db)
> sheet = [("S4", "kidney", "2026-03-16"), ("S5", "kidney", "2026-03-16")]
> late_qc = [("S4", "reads", 1.9e7), ("S9", "reads", 2.2e7)]      # S9: typo for S5
> with con:
>     con.executemany("INSERT INTO sample VALUES (?, ?, ?)", sheet)
>     con.executemany("INSERT INTO qc VALUES (?, ?, ?)", late_qc)
> print("orphans:", con.execute("SELECT sample_id FROM qc WHERE sample_id NOT IN (SELECT sample_id FROM sample)").fetchall())
> con.execute("DELETE FROM qc WHERE sample_id IN ('S4', 'S9')")
> con.commit()
> con.execute("PRAGMA foreign_keys = ON")                         # per connection, off by default
> try:
>     with con:
>         con.executemany("INSERT INTO qc VALUES (?, ?, ?)", late_qc)
> except sqlite3.IntegrityError as err:
>     print("with foreign_keys=ON:", err)
> print("S4 rows kept:", con.execute("SELECT count(*) FROM qc WHERE sample_id = 'S4'").fetchone())
> ```
>
> ```text
> orphans: [('S9',)]
> with foreign_keys=ON: FOREIGN KEY constraint failed
> S4 rows kept: (0,)
> ```
>
> 1. Without the pragma, the `REFERENCES` clause was accepted but not enforced: the orphan `S9` row went in silently.
> 2. With `PRAGMA foreign_keys = ON`, the insert fails, and because both rows were in one transaction, the valid `S4` row is rolled back too (atomicity). Fix the data (S9 → S5), and open every connection of the pipeline with the pragma on.

## Common misconceptions

> [!warning] "Embedded means in-memory, or a toy"
> The file persists, the SQL is complete, and commits are transactional. SQLite is the most widely deployed database engine, found in phones, browsers and cars.[^gaffney] `:memory:` is an option, not the definition.

> [!warning] "SQLite enforces my column types and foreign keys"
> Not by default. SQLite 3.55 stores a string in an `INTEGER` column of an ordinary table, and refuses it in a `STRICT` one:
>
> ```python
> m = sqlite3.connect(":memory:")
> m.executescript("CREATE TABLE loose (n INTEGER); CREATE TABLE strict_t (n INTEGER) STRICT;")
> m.execute("INSERT INTO loose VALUES ('abc'), ('42'), (4.0)")
> print(m.execute("SELECT n, typeof(n) FROM loose").fetchall())
> m.execute("INSERT INTO strict_t VALUES ('abc')")    # raises sqlite3.IntegrityError
> ```
>
> ```text
> [('abc', 'text'), (42, 'integer'), (4, 'integer')]
> sqlite3.IntegrityError: cannot store TEXT value in INTEGER column strict_t.n
> ```
>
> Foreign keys are not enforced either until the connection turns them on (Worked example). A file exported from R with `"NA"` in a numeric column loads silently into a loose table.

> [!warning] "Parallel pipeline jobs can all write to the same SQLite file"
> Writers are serialized: the second one waits, then fails with `database is locked`. Readers are fine; concurrent writers need a single writer process, per-job files or a server.

> [!warning] "DuckDB is a faster SQLite"
> It is faster for scans and aggregations, and much slower for single-row lookups (1.163 ms versus 0.003 ms above). They serve different workloads, and many projects use both.

## Exercises

> [!question] Exercise 1 (L2)
> Choose SQLite, DuckDB or a client-server database, with one reason each: (a) one analyst's QC metrics for 40 samples; (b) a sample-tracking system that 15 lab members update during the day; (c) summing a 300-million-row long-format count table on a laptop; (d) annotation lookups by gene identifier inside a desktop genome browser.

> [!success]- Solution
> (a) SQLite: one owner, small transactional records, a single file to archive. (b) Client-server: many concurrent writers and per-user permissions ([[Laboratory Information Management System]]). (c) DuckDB: a scan-and-aggregate workload over a few columns, in process ([[Columnar Storage]]). (d) SQLite: many point lookups through an index ([[Database Index]]), read-only, shipped with the application ([[09-genome-browser]]).

> [!question] Exercise 2 (L2, Python)
> Insert 10,000 rows into a file database twice: committing after every row, then in one transaction. Explain the difference with the write-throughput model.

> [!success]- Solution
> ```python
> import time
> rows = [(i, i / 7) for i in range(10_000)]
>
> def load(path, per_row_commit):
>     con = sqlite3.connect(path)
>     con.execute("CREATE TABLE m (k INTEGER, v REAL)")
>     t0 = time.perf_counter()
>     if per_row_commit:
>         for r in rows:
>             con.execute("INSERT INTO m VALUES (?, ?)", r)
>             con.commit()                         # one durable transaction per row
>     else:
>         with con:                                # one transaction for all rows
>             con.executemany("INSERT INTO m VALUES (?, ?)", rows)
>     return time.perf_counter() - t0
>
> print(f"per-row commits: {load(workdir / 'a.sqlite', True):.3f} s")
> print(f"one transaction: {load(workdir / 'b.sqlite', False):.3f} s")
> ```
>
> ```text
> per-row commits: 7.350 s
> one transaction: 0.016 s
> ```
>
> Here $t_0 \approx 7.35 / 10^4 \approx 0.7$ ms per commit (the wait for stable storage) and $t_r \approx 1.6$ µs per row: with $b = 1$ the commit cost dominates; with $b = 10^4$ it is paid once. Exact times depend on the disk; the gap of more than two orders of magnitude does not.

> [!question] Exercise 3 (L3)
> A script fetches 10⁶ annotation records one at a time. Each lookup executes in 2 µs. Using the latency model, compare an embedded engine with a server reached with an assumed 0.5 ms round trip, and give two ways to remove the gap.

> [!success]- Solution
> Embedded: $10^6 \times 2\ \mu s = 2$ s. Server: $10^6 \times (2\ \mu s + 500\ \mu s) \approx 502$ s, about 250 times slower, almost all of it waiting. Fixes: (1) send one set-oriented query (a join with the list of wanted identifiers, or `WHERE id IN (...)` in batches), so $q$ drops from $10^6$ to a few; (2) move the data next to the computation, here an embedded copy of the annotation table. The anti-pattern, one query per item inside a loop, is the classic "N+1 queries" problem.

> [!question] Exercise 4 (L3, Python)
> With DuckDB, write `counts` to `counts.csv`, then compute counts per million (CPM, $10^6 \times$ count / library size) directly from the file with a window function.

> [!success]- Solution
> ```python
> csv = workdir / "counts.csv"
> counts.to_csv(csv, index=False)
> cpm = duckdb.sql(f"""
>     SELECT sample_id, gene, count,
>            round(1e6 * count / sum(count) OVER (PARTITION BY sample_id), 1) AS cpm
>     FROM read_csv('{csv}') ORDER BY sample_id, gene""").df()
> print(cpm.head(3).to_string(index=False))
> ```
>
> ```text
> sample_id  gene  count      cpm
>        S1   ALB   4000 796812.7
>        S1 GAPDH    900 179282.9
>        S1  TP53    120  23904.4
> ```
>
> S1's library size is 5,020, so ALB gets $10^6 \times 4000 / 5020 = 796{,}812.7$, as pandas `counts.groupby("sample_id")["count"].transform("sum")` would give. `sum(count) OVER (PARTITION BY sample_id)` is the library size repeated on each row, the SQL form of pandas `groupby(...).transform("sum")` ([[SQL]], [[Count Normalization]]). The CSV never had to be imported.

## Mastery checklist

- [ ] 1 Recognized: I can say what "embedded" means and name SQLite and DuckDB with the workload each targets.
- [ ] 2 Understood: I can explain in-process versus client-server, the one-writer rule and why commits cost time.
- [ ] 3 Practiced: I can create a SQLite file with keys, `STRICT` tables and foreign keys on, and query CSV or a data frame with DuckDB.
- [ ] 4 Applied: in [[10-genomic-pipeline]] or [[09-genome-browser]], sample metadata or annotations live in an embedded database with batched writes and enforced constraints.
- [ ] 5 Explained: I can teach when to move to a server, the row versus column engine trade-off, and the latency and throughput models.

## References

[^sqlite3]: [[Python Documentation]], 3.13, Library Reference, `sqlite3`: SQLite as a library needing no separate server process, prototyping before porting to PostgreSQL or Oracle; the connection as a context manager (commit or rollback), placeholders, the `timeout` parameter, the `:memory:` database and `Connection.backup`.
[^sqlitedoc]: [[SQLite Documentation]], "Isolation In SQLite": serializable transactions obtained by serializing writes, one writer at a time; `BEGIN IMMEDIATE`.
[^gaffney]: [[Gaffney 2022 - SQLite - Past, Present, and Future]], *PVLDB* 15(12):3535-3547: SQLite as the most widely deployed database engine; in-process design and cross-platform file format; primarily designed for transactional processing with row-oriented execution and B-tree storage; comparison with DuckDB; up to 4.2 times faster on the Star Schema Benchmark after the authors' optimizations.
[^duckdb]: [[Raasveldt 2019 - DuckDB - An Embeddable Analytical Database]], *SIGMOD '19*, pp. 1981-1984: a system designed to run analytical SQL queries while embedded in another process, motivated by the success of SQLite; vectorized execution over columnar storage, multi-version concurrency control.
[^cmu]: [[CMU 15-445 - Database Systems]], course topics on storage models, query execution and crash recovery; lecture numbers not verified.
