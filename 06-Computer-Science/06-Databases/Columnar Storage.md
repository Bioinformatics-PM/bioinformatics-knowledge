---
aliases:
  - Column Store
  - Column-Oriented Storage
  - Decomposition Storage Model
  - Parquet
  - Apache Arrow
  - Stockage en colonnes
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
  - "[[Delimited Text Format]]"
  - "[[Data Serialization]]"
related:
  - "[[Embedded Database]]"
  - "[[Data Frame]]"
  - "[[Hierarchical Data Format]]"
  - "[[Database Index]]"
  - "[[Query Processing]]"
  - "[[Memory Hierarchy]]"
  - "[[Genomic File Indexing]]"
  - "[[VCF Format]]"
  - "[[Chunked Array Storage]]"
projects: []
sources:
  - "[[CMU 15-445 - Database Systems]]"
  - "[[Apache Parquet Documentation]]"
  - "[[Apache Arrow Documentation]]"
  - "[[Raasveldt 2019 - DuckDB - An Embeddable Analytical Database]]"
  - "[[Gaffney 2022 - SQLite - Past, Present, and Future]]"
---

# Columnar Storage

> [!abstract]
> Columnar storage writes a table column by column instead of row by row, so a query that needs three columns reads only those three, and values of one kind sit side by side where they compress well.

## Definition

**Columnar storage** (the decomposition storage model) stores all values of one attribute contiguously, one column after another; **row storage** (the n-ary storage model) stores all attributes of one record contiguously, one record after another. Row layouts suit transactional workloads that read and write whole records (OLTP); column layouts suit analytical workloads that scan a few attributes of many records (OLAP). Most columnar files are hybrids: rows are cut into horizontal groups, and each group is stored column by column.[^cmu] **Apache Parquet** is the standard columnar *file* format;[^parquet] **Apache Arrow** is the standard columnar *in-memory* format.[^arrow]

## Why it matters

- **Wide tables, narrow questions.** Variant call tables, long-format count tables and annotation tables have many columns, but a QC plot or an aggregate needs two or three of them ([[VCF Format]], [[Data Frame]]).
- **Size.** A sorted chromosome column, a `FILTER` column that is mostly `PASS`, or positions that increase in small steps compress to a fraction of their text size (measured below).
- **Interchange.** pandas, Polars and DuckDB read and write Parquet, and share data in memory through Arrow ([[Embedded Database]]). Parquet replaces CSV for large intermediate tables of a pipeline; CSV stays the exchange format for humans ([[Delimited Text Format]]).
- **Same idea as genomic indexes.** Splitting a sorted file into blocks and keeping a small summary per block, so that a region query skips most blocks, is what BGZF plus an index does for BAM and VCF ([[Genomic File Indexing]]).

## Core (L2)

![[row-store-vs-column-store-layout.svg]]

### Two layouts, two workloads

| | Row store | Column store |
|---|---|---|
| Contiguous unit | one record | one column (per row group) |
| Fast | fetch, insert or update a whole record | scan and aggregate few columns over many rows |
| Slow | scans that need few columns (whole rows are read) | single-record access (one value per column file) |
| Compression | mixed types side by side | one type, similar values side by side |
| Typical engines and files | SQLite, transactional databases, CSV | DuckDB, analytical warehouses, Parquet, Arrow |

SQLite uses row-oriented execution over B-trees, DuckDB vectorized execution over columns ([[Embedded Database]]).[^gaffney][^duckdb] The table is still one relation: the $i$-th value of every column belongs to row $i$, so records are rebuilt by position.

### Measuring both layouts

An invented table of 100,000 variants (chrom, pos, ref, alt, qual, filter), sorted by position, written both ways with the standard library:

```python
import array, random, zlib

random.seed(7)
n = 100_000                                   # invented toy variant table, sorted by (chrom, pos)
chrom, pos, ref, alt, qual, filt = [], [], [], [], [], []
p = 0
for i in range(n):
    if i == 60_000:
        p = 0                                 # positions restart on chr2
    p += random.randint(1, 200)
    chrom.append("chr1" if i < 60_000 else "chr2")
    pos.append(p)
    r = random.choice("ACGT"); ref.append(r)
    alt.append(random.choice([b for b in "ACGT" if b != r]))
    qual.append(round(random.uniform(20, 60), 1))
    filt.append("PASS" if random.random() < 0.95 else "LowQual")

rows = "".join(f"{c}\t{q}\t{r}\t{a}\t{ql}\t{f}\n"
               for c, q, r, a, ql, f in zip(chrom, pos, ref, alt, qual, filt)).encode()
cols = {"chrom": "\n".join(chrom).encode(), "pos": array.array("i", pos).tobytes(),
        "ref": "".join(ref).encode(), "alt": "".join(alt).encode(),
        "qual": array.array("f", qual).tobytes(), "filter": "\n".join(filt).encode()}
print("row-wise text:", len(rows), "bytes; zlib", len(zlib.compress(rows, 6)))
col_z = {k: len(zlib.compress(v, 6)) for k, v in cols.items()}
print("column-wise:", sum(map(len, cols.values())), "bytes; zlib", sum(col_z.values()), col_z)
deltas = [pos[0]] + [b - a for a, b in zip(pos, pos[1:])]
print("pos as deltas; zlib", len(zlib.compress(array.array("i", deltas).tobytes(), 6)))

def rle(values):
    runs = []
    for v in values:
        if runs and runs[-1][0] == v:
            runs[-1][1] += 1
        else:
            runs.append([v, 1])
    return runs

print("chrom runs:", rle(chrom), "| filter runs:", len(rle(filt)))
print("bytes scanned for avg(qual): row-wise", len(rows), "column-wise", len(cols["qual"]))
```

```text
row-wise text: 2693340 bytes; zlib 641833
column-wise: 2015295 bytes; zlib 452305 {'chrom': 761, 'pos': 208913, 'ref': 29627, 'alt': 29630, 'qual': 174639, 'filter': 8735}
pos as deltas; zlib 147661
chrom runs: [['chr1', 60000], ['chr2', 40000]] | filter runs: 9685
bytes scanned for avg(qual): row-wise 2693340 column-wise 400000
```

Three lessons. **Scans**: `avg(qual)` reads 0.4 MB of a column instead of 2.7 MB of rows. **Compression**: the same general-purpose compressor does better on columns (452 KB versus 642 KB), and the sorted `chrom` column shrinks to 761 bytes. **Encoding before compression**: replacing positions by their differences (delta encoding) cuts `pos` from 209 KB to 148 KB, because small gaps repeat where large positions do not.

### Lightweight encodings

Column stores encode each column with cheap, type-aware schemes, then optionally apply a general compressor:[^cmu][^parquet]

| Encoding | Idea | Fits |
|---|---|---|
| run-length | store (value, run length) | sorted or repetitive columns: chrom, filter |
| dictionary | store each distinct value once, then small integer codes | low cardinality: ref, alt, sample, gene |
| delta | store differences between consecutive values | sorted integers: positions, timestamps |
| bit packing | use only as many bits as the largest value needs | small integers, dictionary codes |

### Parquet: columns on disk

A Parquet file is split horizontally into **row groups**; inside a row group each column is one contiguous **column chunk**, itself made of **pages**, the unit of encoding and compression. The file starts and ends with the magic bytes `PAR1`; the **footer** before the final magic holds the file metadata (schema, location of every column chunk, encodings, and optional statistics such as minimum and maximum), with its length, so a reader opens the footer first and fetches only what it needs.[^parquet] Two optimizations follow: **column projection** (read only the named columns) and **predicate pushdown** (skip row groups whose statistics cannot satisfy the filter).

### Arrow: columns in memory

Arrow defines how a column is laid out in RAM, independently of any language: a contiguous values buffer, a **validity bitmap** with one bit per slot marking non-null values, and for variable-length types such as strings an **offsets** buffer of length $n + 1$ into one byte buffer.[^arrow] Two programs that both understand Arrow (DuckDB, pandas, Polars) can hand a table to each other without converting it value by value. Parquet is for storage (encoded, compressed); Arrow is for computation (fixed-width, directly addressable).

## Advanced (L3)

- **Settings matter.** The default writer below tries dictionary encoding on every column; for `pos`, whose values are all distinct, the result (510 KB) is larger than the raw 400 KB integers. Declaring `DELTA_BINARY_PACKED` for `pos` brings it to 100 KB and the whole file from 690 KB to 280 KB (Computational representation, Exercise 4).
- **Sort for skipping.** Min/max statistics only help if the data is clustered on the filter columns. Sorted by (chrom, pos), a region query reads one row group of four (Worked example); sorted by quality, it reads all four (Exercise 3). This is the logic of zone maps in analytical engines and of the linear index of [[Genomic File Indexing]].
- **Vectorized execution.** Analytical engines process a column in batches of values with tight loops instead of one row at a time through an operator tree, which keeps data in CPU caches ([[Memory Hierarchy]], [[Query Processing]]).[^cmu][^duckdb]
- **Write once.** A Parquet footer is written after all chunks, so files are produced in one pass and rewritten rather than updated record by record; transactional updates belong in a row store ([[Database Transaction]]).
- **Nested data.** Parquet encodes nested records (lists, structs) column by column with the record shredding of Google's Dremel; Arrow has matching nested types.[^parquet][^arrow]

## Mathematical representation

Let a table have $n$ rows and columns $j = 1, \dots, m$ of width $w_j$ bytes, and let a query read the set $S \subseteq \{1, \dots, m\}$. Ignoring compression, the bytes read by a full scan are

$$B_{\text{row}} = n \sum_{j=1}^{m} w_j, \qquad B_{\text{col}} = n \sum_{j \in S} w_j, \qquad \frac{B_{\text{col}}}{B_{\text{row}}} = \frac{\sum_{j \in S} w_j}{\sum_{j=1}^{m} w_j}.$$

> [!tip] In plain words
> A row store reads every column of every row; a column store reads only the columns asked for. The ratio is the share of the row width that the query needs: with 100 columns of equal width and 3 asked for, 3 % of the bytes.

**Encoded sizes** for one column of $n$ values:

- run-length with $r$ runs: $r\,(w + c)$ bytes, with $c$ the size of a count; worth it when $r \ll n$;
- dictionary with $d$ distinct values: $n \lceil \log_2 d \rceil$ bits plus the dictionary; a DNA base column has $d = 4$, so 2 bits per value;
- delta plus bit packing, for sorted integers with maximal gap $g$: about $n \lceil \log_2 (g + 1) \rceil$ bits. In the toy table $g \le 200$, so 8 bits per position: $10^5$ bytes, against $4 \times 10^5$ for raw 32-bit integers.

**Skipping.** With row groups $G_1, \dots, G_k$ and statistics $[\min_g, \max_g]$ of a column $x$, the filter $a \le x < b$ must read $G_g$ only if $\min_g < b$ and $\max_g \ge a$.

## Computational representation

The same toy table with pyarrow 27.0.0 (Parquet files with four row groups of 25,000 rows, zstd compression), continuing the program above:

```python
import os, pathlib, tempfile
import pyarrow as pa, pyarrow.parquet as pq, pyarrow.compute as pc

tbl = pa.table({"chrom": chrom, "pos": pa.array(pos, pa.int32()), "ref": ref, "alt": alt,
                "qual": pa.array(qual, pa.float32()), "filter": filt})
d = pathlib.Path(tempfile.mkdtemp())
pq.write_table(tbl, d / "default.parquet", row_group_size=25_000, compression="zstd")
pq.write_table(tbl, d / "delta.parquet", row_group_size=25_000, compression="zstd",
               use_dictionary=["chrom", "ref", "alt", "qual", "filter"],
               column_encoding={"pos": "DELTA_BINARY_PACKED"})
for name in ("default", "delta"):
    meta = pq.ParquetFile(d / f"{name}.parquet").metadata
    pos_bytes = sum(meta.row_group(g).column(1).total_compressed_size for g in range(meta.num_row_groups))
    print(f"{name:8s} {os.path.getsize(d / f'{name}.parquet'):7d} bytes; pos column {pos_bytes:6d} bytes,",
          meta.row_group(0).column(1).encodings)

meta = pq.ParquetFile(d / "delta.parquet").metadata
print(meta.num_rows, "rows,", meta.num_row_groups, "row groups,", meta.num_columns, "columns")
for g in range(meta.num_row_groups):
    c, q = meta.row_group(g).column(0).statistics, meta.row_group(g).column(1).statistics
    print(f"  row group {g}: chrom [{c.min}, {c.max}]  pos [{q.min}, {q.max}]")
two = pq.read_table(d / "delta.parquet", columns=["pos", "qual"])
print("read", two.num_columns, "of", meta.num_columns, "columns:", two.num_rows, "rows")
region = pq.read_table(d / "delta.parquet",
                       filters=[("chrom", "=", "chr2"), ("pos", ">=", 100_000), ("pos", "<", 101_000)])
print("chr2:100000-101000 ->", region.num_rows, "rows, mean qual", round(pc.mean(region["qual"]).as_py(), 2))

import struct
ints = pa.array([1, None, 3, 4], type=pa.int32())
validity, data = ints.buffers()
print("null_count", ints.null_count, "| validity byte", format(validity.to_pybytes()[0], "08b"),
      "| data buffer", data.size, "bytes")
strs = pa.array(["A", "GT", None, "TTA"])
_, offsets, values = strs.buffers()
print("offsets", list(struct.unpack("<5i", offsets.to_pybytes()[:20])), "| values", values.to_pybytes())
```

```text
default   689937 bytes; pos column 509892 bytes, ('PLAIN', 'RLE', 'RLE_DICTIONARY')
delta     280303 bytes; pos column 100306 bytes, ('RLE', 'DELTA_BINARY_PACKED')
100000 rows, 4 row groups, 6 columns
  row group 0: chrom [chr1, chr1]  pos [83, 2525726]
  row group 1: chrom [chr1, chr1]  pos [2525788, 5029176]
  row group 2: chrom [chr1, chr2]  pos [137, 6037153]
  row group 3: chrom [chr2, chr2]  pos [1516550, 4019482]
read 2 of 6 columns: 100000 rows
chr2:100000-101000 -> 12 rows, mean qual 40.05
null_count 1 | validity byte 00001101 | data buffer 16 bytes
offsets [0, 1, 3, 3, 6] | values b'AGTTTA'
```

The validity byte is read from its least significant bit: slots 0, 2 and 3 are valid, slot 1 is null. The null string occupies no bytes: offsets 3 to 3.

## Worked example

> [!example] Which row groups does `chr2:100000-101000` read? (toy data above)
> Filter: `chrom = 'chr2' AND 100000 <= pos < 101000`. Apply the skipping rule to each row group's statistics:
>
> | Row group | chrom [min, max] | can be chr2? | pos [min, max] | overlaps [100000, 101000)? | read? |
> |---:|---|---|---|---|---|
> | 0 | [chr1, chr1] | no | | | skip |
> | 1 | [chr1, chr1] | no | | | skip |
> | 2 | [chr1, chr2] | yes | [137, 6037153] | yes | **read** |
> | 3 | [chr2, chr2] | yes | [1516550, 4019482] | no: 1516550 > 101000 | skip |
>
> Only row group 2, where chromosome 1 ends and chromosome 2 begins, is decoded, and within it only the chunks of the needed columns. The 12 matching rows are then found by evaluating the filter on that group. Statistics are per column, so they cannot tell that row group 2's small positions belong to chr2: skipping is conservative, never wrong.

## Common misconceptions

> [!warning] "Column stores are faster, full stop"
> They are faster for scans over few columns. Fetching or updating one complete record touches every column (and every column file), which is why transactional systems stay row-oriented: SQLite answered a primary-key lookup hundreds of times faster than DuckDB in [[Embedded Database]].

> [!warning] "Parquet compresses well whatever the settings"
> With default settings the toy `pos` column took 510 KB, more than its 400 KB of raw integers, because dictionary encoding of all-distinct values only adds overhead. Encoding, sort order and row-group size are design decisions.

> [!warning] "Parquet and Arrow are the same thing"
> Both are columnar, but Parquet is an encoded, compressed file format for storage, and Arrow a fixed-width in-memory layout for computation and zero-conversion exchange. Reading Parquet into Arrow decodes and decompresses.

> [!warning] "Splitting by column loses which values belong together"
> Row identity is positional: value $i$ of each column is row $i$. A column store reconstructs records exactly; it just pays for it.

## Exercises

> [!question] Exercise 1 (L2)
> A table of $10^8$ rows has 40 columns: 30 of 8 bytes and 10 of 4 bytes. A query averages two 8-byte columns grouped by one 4-byte column. How many bytes does a full scan read in a row store and in a column store (no compression)?

> [!success]- Solution
> Row width: $30 \times 8 + 10 \times 4 = 280$ bytes, so $B_{\text{row}} = 2.8 \times 10^{10}$ bytes (28 GB). Columns read: $8 + 8 + 4 = 20$ bytes per row, so $B_{\text{col}} = 2 \times 10^9$ bytes (2 GB), 14 times less, before any compression.

> [!question] Exercise 2 (L2)
> For each column of a variant table sorted by position (chrom, pos, ref, alt, qual, filter, sample identifier), propose an encoding and justify it. Encode by hand the column `PASS PASS PASS LowQual PASS PASS` with run-length and with a dictionary.

> [!success]- Solution
> chrom: run-length (few long runs when sorted). pos: delta, then bit packing (small positive gaps). ref, alt: dictionary with 2-bit codes when single bases (a dictionary of observed alleles otherwise). qual: plain or dictionary if values are rounded (few distinct values), then general compression. filter: dictionary plus run-length (mostly `PASS`). sample identifier: dictionary (few distinct strings repeated). Run-length: `(PASS, 3) (LowQual, 1) (PASS, 2)`. Dictionary: `{0: PASS, 1: LowQual}`, codes `0 0 0 1 0 0`, 1 bit each.

> [!question] Exercise 3 (L2, Python)
> Sort `tbl` by `qual`, write it with the same row-group size, and decide for each row group whether the region filter of the Worked example must read it.

> [!success]- Solution
> ```python
> by_qual = tbl.sort_by("qual")
> pq.write_table(by_qual, d / "by_qual.parquet", row_group_size=25_000, compression="zstd")
> m = pq.ParquetFile(d / "by_qual.parquet").metadata
> for g in range(m.num_row_groups):
>     c, q = m.row_group(g).column(0).statistics, m.row_group(g).column(1).statistics
>     can_match = c.min <= "chr2" <= c.max and q.min < 101_000 and q.max >= 100_000
>     print(f"row group {g}: chrom [{c.min}, {c.max}] pos [{q.min}, {q.max}] -> read: {can_match}")
> ```
>
> ```text
> row group 0: chrom [chr1, chr2] pos [524, 6036728] -> read: True
> row group 1: chrom [chr1, chr2] pos [276, 6036978] -> read: True
> row group 2: chrom [chr1, chr2] pos [83, 6037153] -> read: True
> row group 3: chrom [chr1, chr2] pos [137, 6036620] -> read: True
> ```
>
> Every row group now spans both chromosomes and almost all positions, so nothing can be skipped. Sort a table on the columns you filter by, as genomic files are sorted by coordinate before indexing.

> [!question] Exercise 4 (L3)
> Explain why the default file stores `pos` in 509,892 bytes, more than the raw $4 \times 10^5$, and predict the delta-encoded size from the Mathematical representation.

> [!success]- Solution
> The writer builds a dictionary per column chunk. All positions are distinct, so each row group's dictionary holds its 25,000 values in full ($25{,}000 \times 4 = 100{,}000$ bytes), and the data pages add one code per row of $\lceil \log_2 25{,}000 \rceil = 15$ bits ($\approx 46{,}875$ bytes): about 147 KB per row group, 587,500 bytes for four, which zstd reduces only to the measured 509,892. The dictionary stores the data once and then indexes it again. With deltas, gaps are at most 200, so 8 bits each: $10^5$ bytes, against 100,306 measured (page headers and block metadata add the rest).

> [!question] Exercise 5 (L3, Python)
> Write, with the standard library, the validity bitmap and the string offsets Arrow would use for `["ACGT", None, "", "GG", None, "T"]`, and compare with pyarrow's buffers. Why must an empty string and a null be distinguished by the bitmap rather than by the offsets?

> [!success]- Solution
> ```python
> def validity_bitmap(values):
>     bits = 0
>     for i, v in enumerate(values):
>         if v is not None:
>             bits |= 1 << i                     # bit i (least significant first) = slot i is valid
>     return bits.to_bytes((len(values) + 7) // 8, "little")
>
> def string_offsets(values):
>     offsets, data = [0], b""
>     for v in values:
>         data += (v or "").encode()             # a null slot adds no bytes
>         offsets.append(len(data))
>     return offsets, data
>
> seqs = ["ACGT", None, "", "GG", None, "T"]
> arr = pa.array(seqs)
> v, o, data = arr.buffers()
> print(format(validity_bitmap(seqs)[0], "08b"), format(v.to_pybytes()[0], "08b"))
> print(string_offsets(seqs), list(struct.unpack("<7i", o.to_pybytes()[:28])), data.to_pybytes())
> ```
>
> ```text
> 00101101 00101101
> ([0, 4, 4, 4, 6, 6, 7], b'ACGTGGT') [0, 4, 4, 4, 6, 6, 7] b'ACGTGGT'
> ```
>
> Both slot 1 (null) and slot 2 (empty string) have length 0 in the offsets (4 to 4), so only the bitmap (bit 1 = 0, bit 2 = 1) separates "unknown" from "known to be empty", the same distinction as `NULL` versus `''` in [[SQL]].

## Mastery checklist

- [ ] 1 Recognized: I can say what a column store is and name Parquet and Arrow with their roles.
- [ ] 2 Understood: I can explain why column layouts scan and compress better, and why they are poor at single-record updates.
- [ ] 3 Practiced: I can write Parquet with chosen encodings and row groups, read selected columns with a filter, and inspect metadata and statistics.
- [ ] 4 Applied: I store a large intermediate table of a real pipeline as sorted Parquet and query it with DuckDB or pandas, measuring size and read time against CSV.
- [ ] 5 Explained: I can teach the storage models, the encodings and their size formulas, statistics-based skipping, and the Parquet/Arrow division of labour.

## References

[^cmu]: [[CMU 15-445 - Database Systems]], storage part of the course (storage models: row-oriented, column-oriented and hybrid layouts, compression) and query execution; lecture numbers not verified.
[^parquet]: [[Apache Parquet Documentation]], "File Format" and "Encodings" pages: row groups, column chunks and pages, `PAR1` magic and footer metadata with column statistics, plain, dictionary, run-length/bit-packing and delta encodings, compression codecs, nested data after Dremel.
[^arrow]: [[Apache Arrow Documentation]], "Arrow Columnar Format": language-independent in-memory columnar layout, validity bitmaps (least significant bit first), offsets buffers of length $n + 1$ for variable-size types, buffer alignment, nested types.
[^duckdb]: [[Raasveldt 2019 - DuckDB - An Embeddable Analytical Database]], *SIGMOD '19*, pp. 1981-1984: vectorized query execution over columnar storage in an embedded analytical engine.
[^gaffney]: [[Gaffney 2022 - SQLite - Past, Present, and Future]], *PVLDB* 15(12):3535-3547: SQLite's row-oriented execution and B-tree storage, designed mainly for transactional processing, compared with DuckDB.
