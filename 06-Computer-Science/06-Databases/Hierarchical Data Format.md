---
aliases:
  - HDF5
  - HDF
  - h5py
  - h5ad
  - Format de données hiérarchique
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Data Serialization]]"
  - "[[Columnar Storage]]"
  - "[[Data Frame]]"
related:
  - "[[Sparse Matrix]]"
  - "[[Chunked Array Storage]]"
  - "[[Embedded Database]]"
  - "[[Genomic File Indexing]]"
  - "[[Memory Hierarchy]]"
  - "[[NoSQL Database]]"
projects: []
sources:
  - "[[HDF5 Documentation]]"
  - "[[Virshup 2024 - anndata - Access and Store Annotated Data Matrices]]"
---

# Hierarchical Data Format

> [!abstract]
> HDF5 is a single-file container that organizes large typed arrays in a tree of groups, like folders, and stores each array in compressed chunks so that a program can read one slice without loading or decompressing the rest.

## Definition

**HDF5** (Hierarchical Data Format, version 5) is a data model, a file format and a library, maintained by The HDF Group. Its two primary objects are **groups**, containers of other objects (including groups), addressed by path names such as `/raw/counts`, and **datasets**, multidimensional arrays of elements with a **datatype** and a **dataspace** (rank and shape). **Attributes** are small named values attached to groups or datasets to describe them. A dataset is stored either **contiguously** (the default) or in **chunks**, equal-sized blocks stored and filtered separately; chunking is required for datasets that can grow and for datasets passed through **filters** such as compression.[^hdf5]

## Why it matters

- **Single-cell data.** AnnData, the annotated matrix of the scverse ecosystem, saves to `.h5ad` files, which are HDF5 files: the count matrix, cell and gene annotations, embeddings and graphs in one container.[^virshup] Any HDF5 tool can open them (shown below).
- **Matrices bigger than memory.** A cells × genes matrix of $10^6 \times 3 \times 10^4$ 32-bit values is 120 GB dense. Chunked, compressed storage lets you read one gene, or one batch of cells, without the rest.
- **Self-describing.** Types, shapes and attributes travel with the data, unlike a headerless binary dump; the C library has bindings in Python (h5py), R and other languages.[^hdf5]
- **Compared with neighbours.** Parquet stores *tables* by column ([[Columnar Storage]]); HDF5 stores *N-dimensional arrays* by chunk; Zarr applies the chunk idea to separate objects in cloud storage ([[Chunked Array Storage]]).

## Core (L2)

### The data model: a file system inside a file

The program in Computational representation writes this file (invented counts):

```mermaid
flowchart TD
  R["/ (root group)<br/>attribute: description"] --> RAW["raw (group)"]
  RAW --> C["counts: dataset 20000 × 2000 int32<br/>chunks 1000 × 200, gzip + shuffle<br/>attribute: units = UMI"]
  RAW --> G["gene_names: dataset 2000 strings"]
  R --> B["by_rows: same matrix, chunks 100 × 2000"]
  R --> CT["contiguous: same matrix, no chunks, no filter"]
```

Groups give structure (`/raw/counts`); datasets hold the numbers; attributes hold units, versions and provenance. HDF5 itself imposes no layout: conventions such as AnnData's decide which groups and datasets a file must contain.[^virshup]

### Chunks, filters and partial reads

A chunked dataset is cut into blocks of a fixed shape; each chunk passes through the **filter pipeline** (for example the shuffle filter, which regroups the bytes of numbers, then gzip/deflate compression) and is stored on its own.[^hdf5] Reading a slice means finding the chunks it intersects, reading and decompressing each of them **whole**, and copying out the requested part. The chunk shape therefore decides the price of each access pattern:

![[hdf5-chunk-shape-partial-read.svg]]

Measured on the 20,000 × 2,000 toy matrix (Computational representation): with chunks of 1,000 × 200, one cell costs 10 chunks and one gene 20; with chunks of 100 × 2,000, one cell costs 1 chunk (1.3 ms) but one gene costs all 200 (234 ms). Compression shrinks the matrix from 160 MB to 8.3 MB, and chunking is what makes compression compatible with partial reads, the same bargain as BGZF blocks in [[Genomic File Indexing]].

### h5ad: AnnData on HDF5

An AnnData object stores a matrix `X` (observations × variables, usually cells × genes), `obs` and `var` data frames annotating its rows and columns, `layers` (other matrices of the same shape), `obsm`/`varm` (per-row or per-column arrays such as embeddings), `obsp`/`varp` (pairwise matrices such as neighbour graphs) and `uns` (anything else).[^virshup] Writing it gives one HDF5 group per component, each labelled by an `encoding-type` attribute; a sparse `X` becomes a group of three 1-D datasets, the compressed sparse row arrays `data`, `indices` and `indptr` ([[Sparse Matrix]]):

```text
/X: Group, encoding-type=csr_matrix
/layers: Group, encoding-type=dict
/obs: Group, encoding-type=dataframe
/obsm: Group, encoding-type=dict
/obsp: Group, encoding-type=dict
/uns: Group, encoding-type=dict
/var: Group, encoding-type=dataframe
/varm: Group, encoding-type=dict
/varp: Group, encoding-type=dict
/X members: ['data', 'indices', 'indptr'] | nonzeros 1247 | indptr 101 | shape (100, 50)
```

## Advanced (L3)

- **Choosing a chunk shape.** Read amplification (values decoded per value wanted) is the chunk's extent along the dimension you do not slice: about $a$ for a row read and $b$ for a column read with chunks $a \times b$. In the measurements, the ratio of amplifications between the two chunked layouts (10 in both directions) matches the ratio of read times (8.7 for a cell, 9.7 for a gene). Balance the shape against how often each access happens (Worked example, Exercise 5), and keep chunks large enough that per-chunk overhead stays small.
- **Chunk cache.** The library keeps recently decompressed chunks in a per-dataset cache, so a loop reading consecutive rows decompresses each chunk once if the cache can hold a row of chunks; the timings above disable it (`rdcc_nbytes=0`) to show the raw cost.[^hdf5]
- **Sparse inside dense containers.** CSR arrays make "all genes of cell $i$" one contiguous slice (`indptr[i]:indptr[i+1]`), but "one gene in all cells" a scan of `indices`; a gene-oriented workload stores the transposed (CSC) form ([[Sparse Matrix]]).
- **Out-of-core work.** AnnData can open an `.h5ad` file in backed mode, keeping `X` on disk and reading slices on demand, and it can write the same structure to Zarr instead of HDF5.[^virshup] Zarr's chunk-per-object layout is the subject of [[Chunked Array Storage]].
- **Not a database.** HDF5 has no query language, no transactions and no index on values: you address data by path and by array index. A table you filter by value belongs in [[Columnar Storage]] or an [[Embedded Database]].

## Mathematical representation

A dataset of rank $k$ is a function $D : \prod_{d=1}^{k} \{0, \dots, n_d - 1\} \to T$ from index tuples to a datatype $T$ (here $k = 2$, $n_1$ cells, $n_2$ genes, $T$ = 32-bit integers). A chunk shape $(a, b)$ partitions the index space into blocks $B_{pq} = [pa, (p+1)a) \times [qb, (q+1)b)$.

For a rectangular request $[r_0, r_1) \times [c_0, c_1)$, the number of chunks touched is

$$K = \left(\left\lceil \frac{r_1}{a} \right\rceil - \left\lfloor \frac{r_0}{a} \right\rfloor\right) \left(\left\lceil \frac{c_1}{b} \right\rceil - \left\lfloor \frac{c_0}{b} \right\rfloor\right),$$

each chunk decodes $ab$ values, and the **read amplification** is $\alpha = K a b / \big((r_1 - r_0)(c_1 - c_0)\big)$. For one full row ($b$ dividing $n_2$): $K = n_2 / b$, $\alpha = a$. For one full column: $K = n_1 / a$, $\alpha = b$.

> [!tip] In plain words
> Count the chunk rows touched, then the chunk columns, and multiply. The brackets round down to the start of the first chunk and up to the end of the last one. Rows 5 to 24, with chunks of 10 rows, touch 3 chunk rows.

**Weighted design.** If a fraction $f$ of reads are rows and $1 - f$ columns, with a fixed chunk size $ab = C$, the expected amplification $f a + (1 - f) b = f a + (1 - f) C / a$ is minimal at

$$a^* = \sqrt{\frac{(1 - f)\,C}{f}}, \qquad b^* = \sqrt{\frac{f\,C}{1 - f}},$$

so equal frequencies give square chunks.

> [!tip] In plain words
> The more often rows are read, the flatter and wider the best chunk: few rows $a$, many columns $b$. With 80 % of row reads and 10,000 values per chunk, it is 50 rows by 200 columns.

## Computational representation

h5py 3.16.0 (HDF5 2.0.0), NumPy 2.5.3, anndata 0.14.0; the matrix is invented Poisson counts.

```python
import math, pathlib, tempfile, time
import numpy as np, h5py

rng = np.random.default_rng(0)
n_cells, n_genes = 20_000, 2_000
X = rng.poisson(0.3, size=(n_cells, n_genes)).astype(np.int32)    # invented toy UMI counts
path = pathlib.Path(tempfile.mkdtemp()) / "toy.h5"
with h5py.File(path, "w") as f:
    f.attrs["description"] = "invented toy counts"                  # attribute on the root group
    raw = f.create_group("raw")
    d = raw.create_dataset("counts", data=X, chunks=(1000, 200),
                           compression="gzip", compression_opts=4, shuffle=True)
    d.attrs["units"] = "UMI"
    raw.create_dataset("gene_names", data=np.array([f"G{j}" for j in range(n_genes)], dtype="S"))
    f.create_dataset("by_rows", data=X, chunks=(100, 2000), compression="gzip", compression_opts=4, shuffle=True)
    f.create_dataset("contiguous", data=X)                           # default layout, no filter

def show(name, obj):
    if isinstance(obj, h5py.Dataset):
        print(f"/{name}: dataset {obj.shape} {obj.dtype} chunks={obj.chunks} filter={obj.compression}")
    else:
        print(f"/{name}: group")

with h5py.File(path, "r") as f:
    f.visititems(show)
    print("attributes:", dict(f.attrs), dict(f["raw/counts"].attrs))
    for name in ("raw/counts", "by_rows", "contiguous"):
        ds = f[name]
        print(f"{name}: {ds.id.get_storage_size():,} bytes on disk for {X.nbytes:,} in memory")

def chunks_touched(chunks, rows, cols):
    """Chunks intersected by the block rows x cols (Python slices)."""
    r = math.ceil(rows.stop / chunks[0]) - rows.start // chunks[0]
    c = math.ceil(cols.stop / chunks[1]) - cols.start // chunks[1]
    return r * c

def best_read(name, sel, k=5):
    best = math.inf
    for _ in range(k):
        with h5py.File(path, "r", rdcc_nbytes=0) as f:               # no chunk cache
            t0 = time.perf_counter(); f[name][sel]; best = min(best, time.perf_counter() - t0)
    return best * 1e3

for name, ch in (("raw/counts", (1000, 200)), ("by_rows", (100, 2000)), ("contiguous", None)):
    cell, gene = np.s_[5, :], np.s_[:, 7]
    n_cell = chunks_touched(ch, slice(5, 6), slice(0, n_genes)) if ch else "-"
    n_gene = chunks_touched(ch, slice(0, n_cells), slice(7, 8)) if ch else "-"
    print(f"{name:11s} one cell: {n_cell:>3} chunks {best_read(name, cell):7.2f} ms | "
          f"one gene: {n_gene:>3} chunks {best_read(name, gene):7.2f} ms")
```

```text
/by_rows: dataset (20000, 2000) int32 chunks=(100, 2000) filter=gzip
/contiguous: dataset (20000, 2000) int32 chunks=None filter=None
/raw: group
/raw/counts: dataset (20000, 2000) int32 chunks=(1000, 200) filter=gzip
/raw/gene_names: dataset (2000,) |S5 chunks=None filter=None
attributes: {'description': 'invented toy counts'} {'units': 'UMI'}
raw/counts: 8,316,504 bytes on disk for 160,000,000 in memory
by_rows: 8,316,048 bytes on disk for 160,000,000 in memory
contiguous: 160,000,000 bytes on disk for 160,000,000 in memory
raw/counts  one cell:  10 chunks   11.51 ms | one gene:  20 chunks   24.07 ms
by_rows     one cell:   1 chunks    1.32 ms | one gene: 200 chunks  233.77 ms
contiguous  one cell:   - chunks    0.11 ms | one gene:   - chunks   21.85 ms
```

The uncompressed contiguous copy is fastest on a local disk whose pages the operating system has cached, but it is 19 times larger; on a network file system, or for data that does not fit in memory, bytes moved dominate. The h5ad listing in Core comes from:

```python
import anndata as ad, pandas as pd, scipy.sparse as sp

adata = ad.AnnData(X=sp.csr_matrix(X[:100, :50]),                    # 100 cells x 50 genes, sparse
                   obs=pd.DataFrame({"cell_type": ["T"] * 60 + ["B"] * 40}, index=[f"c{i}" for i in range(100)]),
                   var=pd.DataFrame(index=[f"G{j}" for j in range(50)]))
h5ad = path.with_name("toy.h5ad")
adata.write_h5ad(h5ad)
with h5py.File(h5ad, "r") as f:                                      # read it as plain HDF5
    for key in f:
        print(f"/{key}: {type(f[key]).__name__}, encoding-type={f[key].attrs.get('encoding-type')}")
    print("/X members:", list(f["X"]), "| nonzeros", f["X/data"].shape[0], "| indptr", f["X/indptr"].shape[0],
          "| shape", tuple(int(v) for v in f["X"].attrs["shape"]))
```

## Worked example

> [!example] Choosing chunks for a cells × genes matrix
> A 20,000 × 2,000 matrix is read by cell (per-cell QC) and by gene (expression plots) equally often. Chunks of $C = 200{,}000$ values (800 KB of int32) are wanted.
>
> 1. **Candidates.** $(100, 2000)$: amplification 100 for a cell, 2,000 for a gene. $(1000, 200)$: 1,000 and 200. Expected cost with $f = 0.5$: $0.5(100 + 2000) = 1050$ and $0.5(1000 + 200) = 600$.
> 2. **Optimum.** $a^* = b^* = \sqrt{200{,}000} \approx 447$: amplification 447 both ways, expected cost 447.
> 3. **Round to the data.** $(500, 400)$ divides $20{,}000 \times 2{,}000$ exactly: cost $0.5(500 + 400) = 450$, $40 \times 5 = 200$ chunks.
> 4. **Check.** If 90 % of reads were by cell ($f = 0.9$): $a^* = \sqrt{0.1 \times 200{,}000 / 0.9} \approx 149$, $b^* \approx 1342$: favour long rows, as `by_rows` does.

## Common misconceptions

> [!warning] "Any chunk shape will do"
> The same compressed matrix answered a gene query in 24 ms or 234 ms depending only on chunk shape. Chunks are fixed at creation; changing them means rewriting the dataset.

> [!warning] "Opening an HDF5 file loads it into memory"
> Opening reads metadata; data moves only when you slice a dataset, and then only the chunks you touch. This is what makes `f["raw/counts"][:, 7]` cheap on a 160 MB matrix, and backed AnnData objects possible.

> [!warning] "Attributes are a good place for big metadata"
> Attributes are for small descriptive values: they cannot be compressed, extended or read partially.[^hdf5] A cell annotation table belongs in datasets (as AnnData's `obs` group does).

> [!warning] "HDF5 is a database"
> It is a container for arrays: no queries by value, no joins, no transactions. Combine it with a table store when you need those.

## Exercises

> [!question] Exercise 1 (L2)
> Sketch an HDF5 hierarchy for a study with 3 sequencing runs, each producing a cells × genes count matrix, a per-cell QC table and a UMAP embedding, plus one shared gene list. Where do you put the sequencing date, the reference genome version and the gene list?

> [!success]- Solution
> One possibility: `/genes` (dataset of gene identifiers, shared), and per run a group `/runs/run1` containing `counts` (2-D dataset, chunked and compressed), `qc` (a group with one 1-D dataset per QC column, all of length $n_{\text{cells}}$) and `umap` ($n_{\text{cells}} \times 2$). The sequencing date is an attribute of `/runs/run1`; the reference genome version an attribute of `/genes` or of the root. Alternatively, concatenate the three runs into one matrix with a `run` column in the cell table: this is the AnnData choice, and it keeps one shared index of genes.

> [!question] Exercise 2 (L2, Python)
> Continuing the program above, create a dataset that can grow along the cell axis, append three batches of 1,000 cells, and check one row. What chunk shape does h5py choose if you give none?

> [!success]- Solution
> ```python
> with h5py.File(path.with_name("growing.h5"), "w") as f:
>     auto = f.create_dataset("auto", shape=(0, n_genes), maxshape=(None, n_genes), dtype="i4")
>     print("no chunks given ->", auto.chunks)
>     g = f.create_dataset("cells", shape=(0, n_genes), maxshape=(None, n_genes), dtype="i4",
>                          chunks=(500, n_genes), compression="gzip")
>     for start in range(0, 3000, 1000):                                # three batches of 1,000 cells
>         batch = X[start:start + 1000]
>         g.resize(g.shape[0] + len(batch), axis=0)
>         g[-len(batch):] = batch
>     print(g.shape, g.chunks, g.id.get_num_chunks(), np.array_equal(g[1500], X[1500]))
> ```
>
> ```text
> no chunks given -> (64, 125)
> (3000, 2000) (500, 2000) 6 True
> ```
>
> An extendible dataset must be chunked,[^hdf5] so h5py picked a shape itself, (64, 125), small and unrelated to your access pattern: choose it explicitly. With chunks of 500 full rows, appending cell batches fills whole chunks, 6 for 3,000 cells.

> [!question] Exercise 3 (L2)
> With chunks of 1,000 × 200, how many chunks does `counts[995:1005, 150:250]` touch, and what is the read amplification?

> [!success]- Solution
> Rows: $\lceil 1005/1000 \rceil - \lfloor 995/1000 \rfloor = 2 - 0 = 2$. Columns: $\lceil 250/200 \rceil - \lfloor 150/200 \rfloor = 2 - 0 = 2$. $K = 4$ chunks, $4 \times 200{,}000 = 800{,}000$ values decoded for $10 \times 100 = 1{,}000$ requested: $\alpha = 800$. The block straddles chunk boundaries in both directions; shifted to `[1000:1010, 200:300]` it would touch one chunk ($\alpha = 200$).

> [!question] Exercise 4 (L3, Python)
> From the toy `.h5ad` file, compute the density of `X` and the bytes of its CSR arrays against a dense int32 matrix. Derive the density below which CSR with 32-bit values and indices is smaller.

> [!success]- Solution
> ```python
> dense_bytes = 100 * 50 * 4
> with h5py.File(h5ad, "r") as f:
>     csr_bytes = sum(f["X"][k].size * f["X"][k].dtype.itemsize for k in ("data", "indices", "indptr"))
>     print("density", f["X/data"].shape[0] / (100 * 50), "| dense", dense_bytes, "bytes | CSR", csr_bytes, "bytes",
>           "|", f["X/data"].dtype, f["X/indices"].dtype, f["X/indptr"].dtype)
> ```
>
> ```text
> density 0.2494 | dense 20000 bytes | CSR 10380 bytes | int32 int32 int32
> ```
>
> CSR stores $4\,\text{nnz}$ bytes of values, $4\,\text{nnz}$ of column indices and $4(n + 1)$ of row pointers: $(1247 + 1247 + 101) \times 4 = 10{,}380$. It beats dense ($4nm$) when $8\,\text{nnz} + 4(n+1) < 4nm$, i.e. density $\text{nnz}/(nm) < \tfrac{1}{2} - \tfrac{n+1}{2nm} \approx 0.5$. Here, with Poisson(0.3) counts, 25 % of entries are non-zero ($1 - e^{-0.3} \approx 0.26$), so CSR halves the size; sparser matrices gain more.

> [!question] Exercise 5 (L3)
> Derive $a^*$ in the weighted design by calculus, and say what goes wrong if you choose $C$ = one value per chunk.

> [!success]- Solution
> Minimize $g(a) = f a + (1 - f) C / a$ for $a > 0$: $g'(a) = f - (1 - f) C / a^2 = 0$ gives $a^* = \sqrt{(1 - f) C / f}$, a minimum since $g''(a) = 2 (1 - f) C / a^3 > 0$. Amplification is minimal for $C = 1$ (no waste), but each chunk carries its own index entry, filter call and disk request, and compression has nothing to work with: millions of tiny chunks make metadata and per-chunk overhead dominate. Chunk size trades amplification against per-chunk overhead; the shape then distributes it between access patterns.

## Mastery checklist

- [ ] 1 Recognized: I can name groups, datasets, attributes and chunks, and say that `.h5ad` files are HDF5.
- [ ] 2 Understood: I can explain why compression requires chunking and how chunk shape sets the cost of a slice.
- [ ] 3 Practiced: I can create, inspect and slice chunked compressed datasets with h5py and list the structure of an `.h5ad` file.
- [ ] 4 Applied: I choose chunk shapes for a real single-cell or imaging matrix from its access pattern and verify read times.
- [ ] 5 Explained: I can teach the read-amplification model, the weighted chunk design, CSR inside HDF5, and when to prefer Parquet, Zarr or a database.

## References

[^hdf5]: [[HDF5 Documentation]], HDF5 User Guide, "HDF5 Data Model and File Structure" and the datasets chapter: groups and datasets as primary objects, path names, datatype and dataspace, attributes (small metadata, no partial I/O, no compression), contiguous and chunked layouts, chunking required for extendible and filtered datasets, filter pipeline (deflate, shuffle), chunk cache.
[^virshup]: [[Virshup 2024 - anndata - Access and Store Annotated Data Matrices]], *Journal of Open Source Software* 9(101):4371: the AnnData structure (`X`, `obs`, `var`, `layers`, `obsm`, `varm`, `obsp`, `varp`, `uns`), sparse matrices, on-disk storage in HDF5 (`.h5ad`) and Zarr, backed mode.
