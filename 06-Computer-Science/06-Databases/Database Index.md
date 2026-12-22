---
aliases:
  - Index (Database)
  - B+ Tree
  - B+ Tree Index
  - Hash Index
  - Covering Index
  - Composite Index
  - Query Plan
  - EXPLAIN QUERY PLAN
  - Index de base de données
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
  - "[[Binary Search]]"
  - "[[Hash Table]]"
  - "[[Balanced Binary Search Tree]]"
  - "[[Big O Notation]]"
related:
  - "[[B-Tree]]"
  - "[[Relational Algebra]]"
  - "[[Query Processing]]"
  - "[[Genomic File Indexing]]"
  - "[[Interval Tree]]"
  - "[[Database Transaction]]"
  - "[[Embedded Database]]"
  - "[[Columnar Storage]]"
  - "[[Memory Hierarchy]]"
  - "[[Logarithm]]"
projects:
  - "[[09-genome-browser]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Database System Concepts (Silberschatz)]]"
  - "[[CMU 15-445 - Database Systems]]"
  - "[[SQLite Documentation]]"
---

# Database Index

> [!abstract]
> A database index is a sorted (or hashed) copy of one or more columns with pointers back to the rows, so that "variants on chr2 between 40.0 and 40.1 Mb" reads a few pages instead of the whole table, at the price of extra work on every write.

## Definition

An **index** is an auxiliary structure that maps values of a **search key** (one or more columns) to the locations of the rows holding them, so that a lookup need not scan the table.[^silb] An **ordered index** keeps the keys sorted, usually in a **B+ tree**: a balanced tree of wide nodes in which internal nodes hold separator keys, every key lives in a leaf, all leaves are at the same depth and are linked in key order; it answers equality and range queries. A **hash index** places keys in buckets through a hash function and answers equality queries only.[^silb][^cmu] Every index must be updated by each insert, update and delete of its table, so indexes trade write time and space for read time.[^silb] In SQLite, every table and every index is stored as a B-tree, and `EXPLAIN QUERY PLAN` shows whether a query scans a table or searches it through an index.[^sqlite]

## Why it matters

- **Region and identifier lookups.** A genome browser asks for the features or variants of one window, thousands of times per session; an index on `(chrom, pos)` turns each request into a tree descent plus a short range read ([[09-genome-browser]]).
- **The same idea as BAI and tabix.** Coordinate-sorted, block-compressed genomic files with an index give random access for the same reason a B+ tree does: sorted data plus a small structure that says where each key range starts ([[Genomic File Indexing]]).
- **Loads and pipelines.** Each index slows inserts; a pipeline that loads millions of calls creates its indexes after the bulk load, not before ([[10-genomic-pipeline]]).
- **Diagnosing slow queries.** A query plan tells you in one line whether your index is used, and why a small change in the `WHERE` clause (a function around a column, a missing leading column) silently turns a search into a full scan.

## Core (L2)

**From scan to search.** Without an index, a selection $\sigma_P$ reads every row: $O(n)$. A B+ tree descends from the root to one leaf, $O(\log_f n)$ node reads for fanout $f$, then reads the $k$ matching keys along the linked leaves ([[Relational Algebra]], [[Binary Search]]):

![[b-plus-tree-range-scan.svg]]

Nodes are disk pages holding hundreds of keys, so the tree is very shallow: the fanout, not the base-2 depth of a binary tree, is what makes it suited to storage ([[Balanced Binary Search Tree]], [[B-Tree]], [[Memory Hierarchy]]). Insertions that overflow a node split it, and the tree stays balanced.[^silb]

**Composite and covering indexes.** An index on `(chrom, pos)` sorts by `chrom`, then by `pos` within each chromosome, like a phone book sorted by surname then first name. It serves equality on `chrom` followed by a range on `pos`, but not a condition on `pos` alone (the **leftmost prefix** rule). An index that contains every column a query needs is **covering**: the query is answered from the index without visiting the table.[^sqlite]

200,000 invented variants in SQLite (3.55.0 here), a region query before and after indexing, then the plans of six typical queries (timings from one run on this machine):

```python
import random, sqlite3, time

random.seed(1)
CHROMS = [f"chr{i}" for i in range(1, 6)]
rows = [(f"v{i}", random.choice(CHROMS), random.randrange(1, 50_000_000),
         random.choice("ACGT"), random.choice("ACGT"),
         "PASS" if random.random() < 0.9 else "LowQual", round(random.uniform(1, 99), 1))
        for i in range(200_000)]                                       # invented variants
con = sqlite3.connect(":memory:")
con.execute("""CREATE TABLE variant (variant_id TEXT PRIMARY KEY, chrom TEXT, pos INTEGER,
               ref TEXT, alt TEXT, filter TEXT, qual REAL)""")
with con:
    con.executemany("INSERT INTO variant VALUES (?, ?, ?, ?, ?, ?, ?)", rows)

def plan(sql, params=()):
    return [r[3] for r in con.execute("EXPLAIN QUERY PLAN " + sql, params)]

def timed(sql, params_list):
    t0 = time.perf_counter()
    for p in params_list:
        con.execute(sql, p).fetchall()
    return (time.perf_counter() - t0) / len(params_list) * 1e3      # ms per query

region = "SELECT variant_id FROM variant WHERE chrom = ? AND pos BETWEEN ? AND ?"
probes = [(random.choice(CHROMS), p, p + 100_000) for p in random.sample(range(1, 49_000_000), 50)]
print(plan(region, probes[0]), f"{timed(region, probes):.2f} ms")
con.execute("CREATE INDEX variant_chrom_pos ON variant (chrom, pos)")
print(plan(region, probes[0]), f"{timed(region, probes):.3f} ms")
print(len(con.execute(region, probes[0]).fetchall()), "rows in one 100 kb window")
print(con.execute("PRAGMA page_size").fetchone())

for sql in ("SELECT variant_id FROM variant WHERE pos = 1234567",
            "SELECT variant_id FROM variant WHERE chrom = 'chr2' AND pos + 0 = 1234567",
            "SELECT pos FROM variant WHERE chrom = 'chr2' AND pos > 40000000",
            "SELECT * FROM variant WHERE chrom = 'chr2' ORDER BY pos LIMIT 5",
            "SELECT * FROM variant ORDER BY qual LIMIT 5",
            "SELECT * FROM variant WHERE variant_id = 'v42'"):
    print(plan(sql), "<-", sql)
```

```text
['SCAN variant'] 8.95 ms
['SEARCH variant USING INDEX variant_chrom_pos (chrom=? AND pos>? AND pos<?)'] 0.152 ms
72 rows in one 100 kb window
(4096,)
['SCAN variant'] <- SELECT variant_id FROM variant WHERE pos = 1234567
['SEARCH variant USING INDEX variant_chrom_pos (chrom=?)'] <- SELECT variant_id FROM variant WHERE chrom = 'chr2' AND pos + 0 = 1234567
['SEARCH variant USING COVERING INDEX variant_chrom_pos (chrom=? AND pos>?)'] <- SELECT pos FROM variant WHERE chrom = 'chr2' AND pos > 40000000
['SEARCH variant USING INDEX variant_chrom_pos (chrom=?)'] <- SELECT * FROM variant WHERE chrom = 'chr2' ORDER BY pos LIMIT 5
['SCAN variant', 'USE TEMP B-TREE FOR ORDER BY'] <- SELECT * FROM variant ORDER BY qual LIMIT 5
['SEARCH variant USING INDEX sqlite_autoindex_variant_1 (variant_id=?)'] <- SELECT * FROM variant WHERE variant_id = 'v42'
```

**Reading the plans.**[^sqlite]

| Plan line | Meaning |
|---|---|
| `SCAN variant` | every row is read: no usable index |
| `SEARCH ... USING INDEX i (chrom=? AND pos>? AND pos<?)` | descent to the first key, then a range read; the parenthesis lists the constraints the index serves |
| `USING COVERING INDEX` | answered from the index alone (here only `pos` was requested) |
| `USE TEMP B-TREE FOR ORDER BY` | rows are sorted after reading; an index on the sort key would deliver them in order |
| `sqlite_autoindex_variant_1` | the index SQLite created for the `PRIMARY KEY` |

The region query went from about 9 ms to 0.15 ms (60 times faster) on 200,000 rows; the gap grows with $n$, since the scan is linear and the search logarithmic. `pos = ?` alone cannot use the `(chrom, pos)` index, and `pos + 0 = ?` uses only its `chrom` part: an expression around a column hides it from the index.

## Advanced (L3)

**Where the rows live.** A SQLite table is a B-tree keyed by its integer `rowid`; an index is a separate B-tree whose entries hold the indexed columns plus the `rowid`. A lookup through a non-covering index therefore makes two descents per row, one in the index and one in the table, which is why covering indexes pay off.[^sqlite] Other engines store the table itself sorted by its primary key (a **clustered** index) and differ in the details: the trade-off between one sorted copy of the rows and secondary indexes pointing into it is general.[^silb]

**The write cost, measured.** Inserting 100,000 of the rows above into fresh tables with 0, 1 or 3 secondary indexes:

```python
for n_idx in (0, 1, 3):
    w = sqlite3.connect(":memory:")
    w.execute("CREATE TABLE variant (variant_id TEXT PRIMARY KEY, chrom TEXT, pos INTEGER, "
              "ref TEXT, alt TEXT, filter TEXT, qual REAL)")
    for ddl in ["CREATE INDEX i1 ON variant (chrom, pos)", "CREATE INDEX i2 ON variant (qual)",
                "CREATE INDEX i3 ON variant (filter, chrom)"][:n_idx]:
        w.execute(ddl)
    t0 = time.perf_counter()
    with w:
        w.executemany("INSERT INTO variant VALUES (?, ?, ?, ?, ?, ?, ?)", rows[:100_000])
    print(n_idx, "indexes:", f"{time.perf_counter() - t0:.2f} s")
```

```text
0 indexes: 0.15 s
1 indexes: 0.19 s
3 indexes: 0.35 s
```

Three indexes more than double the load time here, in memory; on disk each index adds page writes and journal traffic ([[Database Transaction]]). For bulk loads: load, then `CREATE INDEX` (building from data sorts once instead of inserting key by key), and index only the columns your queries filter, join or sort on.

**Selectivity.** An index helps when the predicate keeps a small fraction of rows. For a predicate matching most rows, an index lookup per row costs more than one sequential pass (Exercise 5); planners estimate selectivity from statistics, and can be wrong.

**Partial and expression indexes.** An index restricted by a `WHERE` clause (only `PASS` variants) is smaller and cheaper to maintain, and is used only by queries whose conditions imply it (Exercise 4). An index on an expression such as `lower(symbol)` serves queries written with the same expression.

**Overlap is not a range.** A B+ tree orders one key. "Genes overlapping $[a, b)$" constrains both `start < b` and `end > a`, so an index on `start` narrows the candidates but still checks `end` row by row, as shown in [[SQL]]. Genomic tools use binning schemes and interval structures instead ([[Genomic File Indexing]], [[Interval Tree]]).

## Mathematical representation

Let $n$ be the number of keys, $f$ the fanout (child pointers per internal node), and $b$ the number of entries per leaf page.

- **Height.** Every node except the root is at least half full,[^silb] so there are at most $n / \lceil b/2 \rceil$ leaves and the height (levels of nodes, leaves included) is about $h \le \lceil \log_{\lceil f/2 \rceil}(n / \lceil b/2 \rceil) \rceil + 1$; with full nodes $h \approx \lceil \log_f (n / b) \rceil + 1$. A point lookup reads $h$ nodes, a range query returning $k$ keys reads $h + \lceil k / b \rceil$ leaves.
- **Scan versus index.** A table of $n$ rows in pages of $r$ rows costs $n / r$ sequential page reads to scan. A non-covering index returning a fraction $s$ (the **selectivity**) costs about $h + s\,n$ random row fetches. The index wins roughly when $s\,n < n / r$, that is $s < 1/r$, adjusted by the speed ratio of random to sequential reads ([[Memory Hierarchy]]). With 50 rows per page, the break-even selectivity is on the order of 2 %.
- **Hash index.** Expected $O(1)$ probes for equality ([[Hash Table]]), but hashing destroys order, so no range query, no `ORDER BY`, no prefix match.
- **Composite key.** An index on $(a_1, \dots, a_m)$ sorts tuples lexicographically; a query can use it for equality on $a_1, \dots, a_{j-1}$ and optionally a range on $a_j$, for any $j \le m$: the leftmost prefix rule.

## Computational representation

Indexes are named schema objects. Their list, and the columns each covers, can be read from the catalog:

```python
for seq, name, unique, origin, partial in con.execute("PRAGMA index_list(variant)"):
    cols = [r[2] for r in con.execute(f"PRAGMA index_info({name})")]
    print(name, cols, "unique" if unique else "", origin)
```

```text
variant_chrom_pos ['chrom', 'pos']  c
sqlite_autoindex_variant_1 ['variant_id'] unique pk
```

`origin` says how each index was born: `c` by `CREATE INDEX`, `pk` for a primary key. In Python, a `dict` is a hash index (equality only) and a sorted list searched with `bisect` an ordered one (equality and ranges, Exercise 3). A pandas index is a lookup structure on labels but enforces no uniqueness by default ([[Data Frame]]).

## Worked example

> [!example] Sizing an index on 10⁸ variant calls
> A cohort table holds $n = 10^8$ rows; the index on `(chrom, pos)` stores a short chromosome name, a position and a row pointer, about 20 bytes per entry (an estimate).
> 1. **Fanout**: a 4096-byte page (SQLite's page size above) holds about $4096 / 20 \approx 200$ entries.
> 2. **Height**: $200^3 = 8 \times 10^6 < 10^8 \le 200^4 = 1.6 \times 10^9$, so 4 levels of nodes: a point lookup reads 4 pages, and the top two levels (1 + 200 pages, under 1 MB) stay cached.
> 3. **Range**: a 100 kb window with 500 calls reads the descent plus $\lceil 500/200 \rceil = 3$ leaves, then up to 500 row fetches; a covering index skips the fetches.
> 4. **Scan**: at about 50 rows per 4 kB page, the table spans $2 \times 10^6$ pages, roughly 8 GB to read for each query without an index.
> 5. **Cost**: the index occupies about $10^8 \times 20$ bytes = 2 GB and must be updated by every insert.

## Common misconceptions

> [!warning] "An index always speeds up a query"
> Only selective predicates benefit. On a condition matching most rows, an index adds random reads to a job a scan does sequentially (Exercise 5); on small tables, the scan is already fast.

> [!warning] "An index on (chrom, pos) helps any query on pos"
> The index is sorted by `chrom` first. `WHERE pos = ?` scans the whole table (plan above); order the columns of a composite index by how queries constrain them: equality columns first, the range column last.

> [!warning] "Rewriting the condition does not matter"
> `pos + 0 = ?`, `substr(chrom, 4) = '2'` or a comparison between mismatched types can hide a column from its index. Check the plan after changing a `WHERE` clause.

> [!warning] "More indexes are safer"
> Each one slows every write (measured above), takes space and can mislead the planner. Index the access paths that queries actually use, and drop the rest.

## Exercises

> [!question] Exercise 1 (L2)
> Propose one index for each query and say which plan line you expect: (a) `WHERE chrom = ? AND pos BETWEEN ? AND ?`; (b) `WHERE sample_id = ? ORDER BY chrom, pos` on a calls table; (c) `WHERE gene_id = ?` on `measurement(sample_id, gene_id, count)` with primary key `(sample_id, gene_id)`.

> [!success]- Solution
> (a) `(chrom, pos)`: `SEARCH ... (chrom=? AND pos>? AND pos<?)`. (b) `(sample_id, chrom, pos)`: one search, rows already ordered, no `USE TEMP B-TREE FOR ORDER BY`. (c) The primary key index starts with `sample_id`, so it cannot serve `gene_id` alone; add an index on `(gene_id)`, or `(gene_id, sample_id, count)` to make it covering.

> [!question] Exercise 2 (L2)
> With a fanout of 200 and full leaves of 200 entries, how many levels does a B+ tree need for every position of a 3.1 × 10⁹ bp genome? And a binary search tree?

> [!success]- Solution
> $200^4 = 1.6 \times 10^9 < 3.1 \times 10^9 \le 200^5 = 3.2 \times 10^{11}$: 5 levels, so 5 page reads per lookup. A balanced binary tree needs $\lceil \log_2(3.1 \times 10^9) \rceil = 32$ levels, each potentially a separate page read ([[Logarithm]]).

> [!question] Exercise 3 (L2, Python)
> On the chr2 positions of the invented variants, answer the range query 40.0 to 40.1 Mb with a sorted list and `bisect`, check the count against SQLite, and explain why a `dict` keyed by position cannot answer it efficiently.

> [!success]- Solution
> ```python
> import bisect
> chr2 = sorted(r[2] for r in rows if r[1] == "chr2")
> by_pos = {r[2]: r[0] for r in rows if r[1] == "chr2"}
> lo, hi = bisect.bisect_left(chr2, 40_000_000), bisect.bisect_right(chr2, 40_100_000)
> print(len(chr2), hi - lo, chr2[lo:lo + 3])
> print(con.execute("SELECT count(*) FROM variant WHERE chrom = 'chr2' AND pos BETWEEN 40000000 AND 40100000").fetchone())
> ```
> ```text
> 40294 84 [40001170, 40003071, 40003619]
> (84,)
> ```
> Two binary searches ($O(\log n)$) delimit the 84 positions, read contiguously, exactly what a B+ tree leaf chain does. `by_pos` answers `pos == x` in expected $O(1)$, but hashing scatters neighbouring positions, so a range would require testing every key: the hash index limitation.

> [!question] Exercise 4 (L3, Python)
> Create a partial index on `qual` for `PASS` variants only. Which of these queries can use it: `WHERE filter = 'PASS' AND qual > 98`, `WHERE qual > 98`? Why?

> [!success]- Solution
> ```python
> con.execute("CREATE INDEX variant_pass_qual ON variant (qual) WHERE filter = 'PASS'")
> print(plan("SELECT variant_id FROM variant WHERE filter = 'PASS' AND qual > 98"))
> print(plan("SELECT variant_id FROM variant WHERE qual > 98"))
> ```
> ```text
> ['SEARCH variant USING INDEX variant_pass_qual (qual>?)']
> ['SCAN variant']
> ```
> The index contains only `PASS` rows. The second query also asks for `LowQual` rows, which the index does not hold, so using it would return a wrong answer; the planner uses a partial index only when the query's `WHERE` implies the index's.

> [!question] Exercise 5 (L3, Python)
> Index `filter`, then time a count over `PASS` rows (90 %) and over `LowQual` rows (10 %), forcing the index (`INDEXED BY`) and then a scan (`NOT INDEXED`). Interpret with the cost model.

> [!success]- Solution
> ```python
> con.execute("CREATE INDEX variant_filter ON variant (filter)")
> def best_ms(sql, reps=5):
>     times = []
>     for _ in range(reps):
>         t0 = time.perf_counter(); con.execute(sql).fetchall(); times.append(time.perf_counter() - t0)
>     return min(times) * 1e3
> print(con.execute("SELECT filter, count(*) FROM variant GROUP BY filter").fetchall())
> for f in ("PASS", "LowQual"):
>     via_index = f"SELECT count(qual) FROM variant INDEXED BY variant_filter WHERE filter = '{f}'"
>     via_scan = f"SELECT count(qual) FROM variant NOT INDEXED WHERE filter = '{f}'"
>     print(f, f"index {best_ms(via_index):.1f} ms, scan {best_ms(via_scan):.1f} ms")
> ```
> ```text
> [('LowQual', 19985), ('PASS', 180015)]
> PASS index 11.1 ms, scan 8.6 ms
> LowQual index 4.3 ms, scan 6.4 ms
> ```
> For `PASS` ($s = 0.9$) the index path is slower: it fetches 180,015 rows one by one through their `rowid`, where the scan reads every row once in order. For `LowQual` ($s = 0.1$) the index wins, modestly. In memory random access is cheap, so the gap is small; on disk, with $s \gg 1/r$, it becomes large. A low-selectivity column such as a filter flag rarely deserves an index of its own; as the last column of a composite or a partial index it can.

## Mastery checklist

- [ ] 1 Recognized: I can say what an index is, name B+ tree and hash indexes, and read `SCAN` versus `SEARCH` in a plan.
- [ ] 2 Understood: I can explain why B+ trees are shallow, the leftmost prefix rule, covering indexes, and why hashing gives no ranges.
- [ ] 3 Practiced: I can create composite, covering and partial indexes in SQLite, check them with `EXPLAIN QUERY PLAN`, and measure read and write costs.
- [ ] 4 Applied: [[09-genome-browser]] serves region queries through an index whose plan I verified, and [[10-genomic-pipeline]] builds its indexes after bulk loads.
- [ ] 5 Explained: I can teach the height and selectivity cost models, clustered versus secondary storage, and why interval overlap needs more than one B+ tree.

## References

[^silb]: [[Database System Concepts (Silberschatz)]], 7th ed. (2019): indexing: ordered indexes, B+ tree structure (separator keys, linked leaves, nodes at least half full, splits on insertion), hash indexes, the cost of index maintenance, clustering and secondary indexes.
[^cmu]: [[CMU 15-445 - Database Systems]], course topics on indexes: hash tables and B+ trees.
[^sqlite]: [[SQLite Documentation]], "Query Planning" and "EXPLAIN QUERY PLAN": tables and indexes as B-trees, rowid lookups, index use for equality and range constraints, covering indexes, temporary B-trees for `ORDER BY`; the plan output format may change between versions.
