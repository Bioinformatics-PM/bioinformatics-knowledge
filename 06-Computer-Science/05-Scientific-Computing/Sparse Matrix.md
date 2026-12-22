---
aliases:
  - Sparse Matrices
  - CSR
  - CSC
  - COO
  - Compressed Sparse Row
  - Matrice creuse
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[N-Dimensional Array]]"
  - "[[Array Indexing]]"
  - "[[Matrix Multiplication]]"
  - "[[Big O Notation]]"
  - "[[Integer Representation]]"
  - "[[Numerical Linear Algebra]]"
related:
  - "[[Graph Representation]]"
  - "[[Adjacency Matrix]]"
  - "[[Count Matrix]]"
  - "[[Single-Cell RNA Sequencing]]"
  - "[[Single-Cell Normalization]]"
  - "[[Principal Component Analysis]]"
  - "[[Singular Value Decomposition]]"
  - "[[K-Nearest Neighbors Algorithm]]"
  - "[[LU Decomposition]]"
  - "[[Out-of-Core Computation]]"
projects: []
sources:
  - "[[Iterative Methods for Sparse Linear Systems (Saad)]]"
  - "[[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]]"
  - "[[Wolf 2018 - SCANPY - Large-Scale Single-Cell Gene Expression Data Analysis]]"
  - "[[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]]"
---

# Sparse Matrix

> [!abstract]
> A sparse matrix stores only its nonzero entries with their positions (COO, CSR or CSC), so that a cell-by-gene count matrix that is mostly zeros fits in memory and is multiplied, sliced and normalized in time proportional to its nonzeros, not to its size.

## Definition

A matrix is **sparse** when so many of its entries are zero that storing and processing only the nonzeros pays off. Sparse **storage schemes** keep the nonzero values together with index arrays that locate them: the **coordinate** format (COO), **compressed sparse row** (CSR: values, column indices and row pointers) and **compressed sparse column** (CSC).[^saad] SciPy provides these data structures in `scipy.sparse`.[^scipy]

## Why it matters

- **Single-cell count matrices.** A [[Count Matrix]] has a row per cell and a column per gene; when most counts are zero, only the nonzeros need storing. Scanpy analyses data sets of more than one million cells, such as 1.3 million mouse brain cells;[^wolf] at that scale a dense float32 matrix of all genes would need over 100 GB, a sparse one only the space of its nonzeros (Exercise 2).
- **Graphs are sparse matrices.** A k-nearest-neighbour graph of cells, a protein interaction network or an assembly graph is an [[Adjacency Matrix]] with a few entries per row; CSR is a compact layout for such graphs ([[Graph Representation]]).
- **Algorithms must respect sparsity.** One careless step (centering the genes, adding a constant, calling `.toarray()`) turns a 9 MB matrix into a dense copy of 40 MB in the Worked example, and of hundreds of gigabytes on an atlas.

## Core (L2)

![[sparse-matrix-coo-csr-csc-layout.svg]]

### Three formats

- **COO** stores one triplet (row, column, value) per nonzero, in any order. It is the natural format for *building* a matrix (appending counts as reads are assigned to cells and genes) and for files: the Matrix Market `.mtx` format is a text list of such triplets (Exercise 3).
- **CSR** sorts the nonzeros by row. `data` holds the values, `indices` their column numbers, and `indptr` (length rows + 1) the position where each row starts: row $i$ is `data[indptr[i]:indptr[i+1]]`.[^saad] Reading a row, summing rows and the product $Ax$ are fast.
- **CSC** is CSR of the transpose: values sorted by column, so reading a column (one gene across all cells) is fast.

Convert once to the format the next operations need: build in COO, compute in CSR (cells as rows) or CSC (genes as columns). In the Computational representation, taking 100 rows costs 0.0006 s in CSR and 0.015 s in CSC; taking 100 columns the reverse.

### What it costs

For $m$ rows and $z$ nonzeros, CSR stores $z$ values, $z$ column indices and $m + 1$ pointers. With float32 values and int32 indices that is $8z + 4(m + 1)$ bytes, against $4mn$ for the dense array. The product $y = Ax$ visits each stored entry once: $2z$ flops instead of $2mn$.[^saad]

### Operations that keep or destroy sparsity

| Keeps zeros zero | Fills the matrix |
|---|---|
| scaling rows or columns (per-cell normalization) | subtracting the column means (centering) |
| $f(x)$ with $f(0) = 0$: `log1p`, `sqrt` | adding a constant, `exp`, `log` |
| products $Ax$, $A^\top y$ | `.toarray()`, most dense library calls |
| slicing, selecting genes or cells | inverse of a sparse matrix (dense in general) |

The trick behind the left column: apply the operation to `data` only. `log1p` maps 0 to 0, so `X.data = np.log1p(X.data)` transforms the whole matrix without touching a zero. SciPy refuses `X + 1` on a sparse array for this reason (output below).

### Two interfaces in SciPy

The older `csr_matrix` and the newer `csr_array` differ where it hurts: for the matrix class `*` is the matrix product and `sum(axis=1)` returns a 2-D `np.matrix`; for the array class `*` is elementwise, as in NumPy (output below). Use sparse arrays and `@` in new code.

## Advanced (L3)

- **Direct solvers and fill-in.** Gaussian elimination on a sparse matrix creates nonzeros where the original had zeros (**fill-in**), so the factors $L$ and $U$ are denser than $A$. Reordering the rows and columns first reduces fill-in: for a 900-unknown grid Laplacian with 4,380 nonzeros, SciPy's `splu` produces 54,058 nonzeros in natural order and 30,338 with the COLAMD ordering (Exercise 4). The factors stay far below the 810,000 entries of a dense matrix, but the inverse would be dense: never invert ([[LU Decomposition]], [[Numerical Linear Algebra]]).
- **Iterative methods.** Krylov methods such as conjugate gradients need only products $Ax$, so they never create fill-in and suit very large sparse systems; preconditioning makes them converge in few iterations.[^saad] `scipy.sparse.linalg` offers them (`cg`, `gmres`), and `eigsh` and `svds` compute a few eigenpairs or singular triplets the same way.
- **Implicit operators.** Centering is a rank-one correction: $(X - \mathbf{1}\mu^\top)v = Xv - \mathbf{1}(\mu^\top v)$. A `LinearOperator` that applies this formula lets `svds` compute principal components of the centered matrix without ever storing it (Worked example), the sparse way to do [[Principal Component Analysis]].
- **Graph view.** The nonzero pattern of $A$ is the adjacency structure of a graph with an edge $i \to j$ for each $a_{ij} \ne 0$.[^saad] Connected components, shortest paths and orderings that reduce fill-in are graph algorithms run on CSR arrays (`scipy.sparse.csgraph`), starting with the sparse k-nearest-neighbour graph of cells that single-cell clustering builds ([[K-Nearest Neighbors Algorithm]]).

## Mathematical representation

- $A \in \mathbb{R}^{m \times n}$, $z = \lvert\{(i, j) : a_{ij} \ne 0\}\rvert$ the number of nonzeros, **density** $d = z / (mn)$.
- **COO**: the set $\{(i, j, a_{ij}) : a_{ij} \ne 0\}$.
- **CSR**: arrays $\text{data} \in \mathbb{R}^z$, $\text{indices} \in \{0, \dots, n-1\}^z$, $\text{indptr} \in \{0, \dots, z\}^{m+1}$ with $\text{indptr}_0 = 0$, $\text{indptr}_m = z$, nondecreasing, such that for $\text{indptr}_i \le k < \text{indptr}_{i+1}$, $a_{i,\text{indices}_k} = \text{data}_k$. The number of nonzeros of row $i$ is $\text{indptr}_{i+1} - \text{indptr}_i$.
- **Product**: $y_i = \sum_{k = \text{indptr}_i}^{\text{indptr}_{i+1} - 1} \text{data}_k\, x_{\text{indices}_k}$, $2z$ flops.
- **Memory**: $z(s_v + s_i) + (m + 1)s_p$ bytes for value, index and pointer sizes $s_v, s_i, s_p$, against $mn\,s_v$ dense. Storage alone breaks even at $d = s_v/(s_v + s_i)$ (1/2 for float32 with int32 indices); speed usually favours sparse only at much lower densities.
- **Index range**: int32 indices and pointers address at most $2^{31} - 1 \approx 2.1 \times 10^9$ entries ([[Integer Representation]]).

## Computational representation

By hand first: COO triplets of the toy matrix in the figure, converted to CSR by a counting sort, then a CSR product.

```python
# Toy count matrix: 4 cells (rows) x 6 genes (columns), invented
rows = [0, 0, 1, 2, 2, 3, 3]          # COO: one (row, column, value) triplet per nonzero
cols = [1, 4, 0, 3, 5, 1, 5]
vals = [3, 1, 2, 5, 1, 1, 4]
n_rows, n_cols = 4, 6

def coo_to_csr(rows, cols, vals, n_rows):
    """Counting sort of the triplets by row: data, column indices, row pointers."""
    indptr = [0] * (n_rows + 1)
    for r in rows:
        indptr[r + 1] += 1
    for i in range(n_rows):
        indptr[i + 1] += indptr[i]              # prefix sums: row i is data[indptr[i]:indptr[i+1]]
    nxt, data, indices = indptr[:-1].copy(), [0] * len(vals), [0] * len(vals)
    for r, c, v in zip(rows, cols, vals):
        data[nxt[r]], indices[nxt[r]] = v, c
        nxt[r] += 1
    return data, indices, indptr

def csr_matvec(data, indices, indptr, x):
    """y = A x touching only the nonzeros: O(nnz) work."""
    return [sum(data[k] * x[indices[k]] for k in range(indptr[i], indptr[i + 1]))
            for i in range(len(indptr) - 1)]

data, indices, indptr = coo_to_csr(rows, cols, vals, n_rows)
print("CSR data   ", data)
print("CSR indices", indices)
print("CSR indptr ", indptr)
print("row sums (library sizes):", csr_matvec(data, indices, indptr, [1] * n_cols))

import numpy as np
from scipy import sparse
A = sparse.coo_array((vals, (rows, cols)), shape=(n_rows, n_cols)).tocsr()
print("SciPy CSR:", A.data.tolist(), A.indices.tolist(), A.indptr.tolist(), A.indices.dtype)
C = A.tocsc()
print("SciPy CSC:", C.data.tolist(), C.indices.tolist(), C.indptr.tolist())
print(A.toarray())
```

```text
CSR data    [3, 1, 2, 5, 1, 1, 4]
CSR indices [1, 4, 0, 3, 5, 1, 5]
CSR indptr  [0, 2, 3, 5, 7]
row sums (library sizes): [4, 2, 6, 5]
SciPy CSR: [3, 1, 2, 5, 1, 1, 4] [1, 4, 0, 3, 5, 1, 5] [0, 2, 3, 5, 7] int64
SciPy CSC: [2, 3, 1, 5, 1, 1, 4] [1, 0, 3, 2, 0, 2, 3] [0, 1, 3, 3, 4, 5, 7]
[[0 3 0 0 1 0]
 [2 0 0 0 0 0]
 [0 0 0 5 0 1]
 [0 1 0 0 0 4]]
```

Then scale, slicing and the interface pitfalls (5,000 × 20,000 random matrix, 7 % nonzero, invented; CPU times):

```python
import time
import numpy as np
from scipy import sparse

rng = np.random.default_rng(0)
n_cells, n_genes = 5_000, 20_000
X = sparse.random_array((n_cells, n_genes), density=0.07, format="csr",
                        dtype=np.float32, rng=rng)          # invented, 7 % nonzero
dense_bytes = n_cells * n_genes * 4
csr_bytes = X.data.nbytes + X.indices.nbytes + X.indptr.nbytes
print(f"nnz {X.nnz:,}  dense {dense_bytes / 1e6:.0f} MB  CSR {csr_bytes / 1e6:.0f} MB")

Xc = X.tocsc()
def cpu(f, reps=3):
    best = float("inf")
    for _ in range(reps):
        t0 = time.process_time(); f(); best = min(best, time.process_time() - t0)
    return best
print(f"100 rows    : CSR {cpu(lambda: X[:100, :]):.5f} s  CSC {cpu(lambda: Xc[:100, :]):.5f} s")
print(f"100 columns : CSR {cpu(lambda: X[:, :100]):.5f} s  CSC {cpu(lambda: Xc[:, :100]):.5f} s")

small = np.array([[1.0, 2.0], [0.0, 3.0]])
M = sparse.csr_matrix(small)                        # old matrix interface
Ar = sparse.csr_array(small)                        # array interface (recommended)
print(type(M.sum(axis=1)).__name__, type(Ar.sum(axis=1)).__name__)
print("matrix * :", (M * M).toarray().tolist(), "| array * :", (Ar * Ar).toarray().tolist())
try:
    Ar + 1                                          # would make every zero nonzero
except NotImplementedError as e:
    print("NotImplementedError:", e)
```

```text
nnz 7,000,000  dense 400 MB  CSR 56 MB
100 rows    : CSR 0.00063 s  CSC 0.01498 s
100 columns : CSR 0.01091 s  CSC 0.00008 s
matrix ndarray
matrix * : [[1.0, 8.0], [0.0, 9.0]] | array * : [[1.0, 4.0], [0.0, 9.0]]
NotImplementedError: adding a nonzero scalar to a sparse array is not supported
```

## Worked example

> [!example] Normalize and project a sparse count matrix without densifying it (invented data)
> 2,000 cells × 5,000 genes of Poisson counts with low gene means. Steps: library sizes, per-cell scaling to 10,000 counts, `log1p`, then principal components of the gene-centered matrix ([[Single-Cell Normalization]] describes the biology of these choices[^luecken]).
>
> ```python
> import numpy as np
> from scipy import sparse
> from scipy.sparse.linalg import LinearOperator, svds
>
> rng = np.random.default_rng(42)
> n_cells, n_genes = 2_000, 5_000
> means = rng.gamma(0.25, 0.6, n_genes)                      # invented gene means: most genes low
> size = rng.lognormal(0, 0.5, n_cells)                      # invented cell size factors
> counts = rng.poisson(np.outer(size, means)).astype(np.float32)
> X = sparse.csr_array(counts)
> print(f"density {X.nnz / np.prod(X.shape):.3f}, CSR {(X.data.nbytes + X.indices.nbytes + X.indptr.nbytes) / 1e6:.1f} MB, dense {counts.nbytes / 1e6:.1f} MB")
>
> lib = X.sum(axis=1)                                        # library size per cell
> scale = np.repeat(1e4 / lib, np.diff(X.indptr))            # one factor per stored value
> N = X.copy()
> N.data = np.log1p(N.data * scale)                          # log1p(0) = 0: zeros stay implicit
> print(f"after normalize + log1p: nnz {N.nnz:,} (unchanged), first row sum of exp-1: {np.expm1(N[[0], :].data).sum():.1f}")
>
> mu = np.asarray(N.mean(axis=0)).ravel()
> D = N.toarray() - mu                                       # explicit centering: every entry nonzero
> print(f"centered dense copy: {D.nbytes / 1e6:.1f} MB, nonzero fraction {np.count_nonzero(D) / D.size:.3f}")
>
> # implicit centering: (N - 1 mu^T) v = N v - 1 (mu . v), never stored
> ones = np.ones(n_cells)
> op = LinearOperator((n_cells, n_genes), dtype=np.float64,
>                     matvec=lambda v: N @ v - ones * (mu @ v),
>                     rmatvec=lambda u: N.T @ u - mu * (ones @ u))
> s_implicit = np.sort(svds(op, k=5, rng=rng)[1])[::-1]
> s_dense = np.linalg.svd(D, compute_uv=False)[:5]
> print("top singular values, implicit:", s_implicit.round(3))
> print("top singular values, dense   :", s_dense.round(3))
> ```
>
> ```text
> density 0.113, CSR 9.1 MB, dense 40.0 MB
> after normalize + log1p: nnz 1,132,431 (unchanged), first row sum of exp-1: 10000.0
> centered dense copy: 40.0 MB, nonzero fraction 0.831
> top singular values, implicit: [385.9   109.082 108.791 108.322 107.458]
> top singular values, dense   : [385.9   109.082 108.791 108.322 107.458]
> ```
>
> 1. **Storage**: 11 % nonzero, so CSR takes 9.1 MB against 40 MB dense.
> 2. **Row scaling**: `np.diff(indptr)` is the number of stored values per row, so `np.repeat` builds one factor per entry of `data`; each cell now sums to 10,000 before the log, and no zero was stored.
> 3. **Centering** subtracts each gene's mean from every cell: 83 % of entries become nonzero (only genes never detected stay at zero), and the dense copy is 4.4 times larger. On an atlas this step alone exhausts memory.
> 4. **Implicit centering** gives the same singular values to all printed digits while storing nothing but $N$ and $\mu$.

## Common misconceptions

> [!warning] "Sparse storage is always faster"
> It saves memory below a density of about one half, but each stored value carries an index and every access an indirection. Operations that fill the matrix (centering, `exp`, adding a constant) or need random column access in CSR are slower than on a dense array. Choose by density and by the operations that follow.

> [!warning] "CSR and CSC are interchangeable"
> They hold the same numbers, but slicing along the compressed dimension is fast and along the other one slow: 100 columns from CSR took 140 times longer than from CSC above. Convert once (`.tocsc()`) before many column operations.

> [!warning] "`A * B` multiplies sparse matrices"
> Only with the old `csr_matrix` interface. With sparse arrays, as with NumPy, `*` is elementwise and `@` is the matrix product: the same line of code gives different numbers depending on the class.

## Exercises

> [!question] Exercise 1 (L2)
> Write the CSR and CSC arrays (`data`, `indices`, `indptr`) of $\begin{pmatrix} 0 & 2 & 0 & 0 \\ 1 & 0 & 0 & 3 \\ 0 & 0 & 0 & 0 \end{pmatrix}$. What does the empty last row look like in CSR?

> [!success]- Solution
> CSR (row by row): `data = [2, 1, 3]`, `indices = [1, 0, 3]`, `indptr = [0, 1, 3, 3]`. CSC (column by column): `data = [1, 2, 3]`, `indices = [1, 0, 1]`, `indptr = [0, 1, 2, 2, 3]`. The empty row 2 appears as two equal consecutive pointers (`3, 3`): it occupies the empty slice `data[3:3]`, as the empty column 2 does in CSC (`2, 2`).

> [!question] Exercise 2 (L2)
> An atlas has 1.3 million cells. Assume (for the exercise) 28,000 genes and on average 2,000 nonzero genes per cell. Compute the dense float32 size, the number of nonzeros, and the CSR size with float32 values. Can the indices be int32?

> [!success]- Solution
> Dense: $1.3 \times 10^6 \times 28{,}000 \times 4 = 1.46 \times 10^{11}$ bytes, about 146 GB. Nonzeros: $z = 1.3 \times 10^6 \times 2000 = 2.6 \times 10^9$. This exceeds $2^{31} - 1 \approx 2.15 \times 10^9$, so the row pointers (which count up to $z$) must be int64; column indices below 28,000 would fit in int32, but libraries usually use one index type for both. With int64: $z(4 + 8) + 8(m + 1) \approx 31$ GB; with int32 column indices and int64 pointers: about 21 GB. Sparse storage divides memory by 5 to 7 here, and the index type is a real design decision ([[Integer Representation]]).

> [!question] Exercise 3 (L2, Python)
> Write the matrix of Exercise 1 to Matrix Market format in memory, read it back and explain the header.

> [!success]- Solution
> ```python
> import io
> import numpy as np
> from scipy import sparse
> from scipy.io import mmread, mmwrite
>
> X = sparse.csr_array(np.array([[0, 2, 0, 0], [1, 0, 0, 3], [0, 0, 0, 0]], dtype=np.int64))
> buf = io.BytesIO()
> mmwrite(buf, X)
> print(buf.getvalue().decode().splitlines()[:5])
> buf.seek(0)
> Y = mmread(buf, spmatrix=False)
> print(type(Y).__name__, Y.format, (Y != X).nnz)
> ```
>
> ```text
> ['%%MatrixMarket matrix coordinate integer general', '%', '3 4 3', '1 2 2', '2 1 1']
> coo_array coo 0
> ```
>
> The banner says a matrix in **coordinate** (COO) layout with integer values and no symmetry; `3 4 3` gives rows, columns and nonzeros; each following line is one triplet with **1-based** indices (`1 2 2` is $a_{12} = 2$, the entry at 0-based (0, 1)). Reading gives back COO, equal to the original (0 differing entries); convert to CSR before computing. The empty third row is invisible in the file, which is why the header states the shape.

> [!question] Exercise 4 (L3, Python)
> Factor the 5-point Laplacian of a $30 \times 30$ grid (a diffusion operator) with `splu`, in natural order and with the COLAMD column ordering. Compare the nonzeros of $L + U$ with those of $A$ and of a dense matrix.

> [!success]- Solution
> ```python
> from scipy import sparse
> from scipy.sparse.linalg import splu
>
> m = 30
> T = sparse.diags_array([-1.0, 2.0, -1.0], offsets=[-1, 0, 1], shape=(m, m))
> A = (sparse.kron(sparse.eye_array(m), T) + sparse.kron(T, sparse.eye_array(m))).tocsc()
> for spec in ("NATURAL", "COLAMD"):
>     lu = splu(A, permc_spec=spec)
>     print(f"{spec:8s} nnz(A) {A.nnz}  nnz(L)+nnz(U) {lu.L.nnz + lu.U.nnz}  dense {m**4}")
> ```
>
> ```text
> NATURAL  nnz(A) 4380  nnz(L)+nnz(U) 54058  dense 810000
> COLAMD   nnz(A) 4380  nnz(L)+nnz(U) 30338  dense 810000
> ```
>
> Elimination fills in: the factors have 12 times more nonzeros than $A$ in natural order, 7 times with a fill-reducing ordering, still 15 to 27 times fewer than a dense $900 \times 900$ matrix. For finer grids fill-in grows faster than $z$, which is when iterative solvers that only multiply by $A$ take over.[^saad]

## Mastery checklist

- [ ] 1 Recognized: I can name COO, CSR and CSC and say what `data`, `indices` and `indptr` hold.
- [ ] 2 Understood: I can explain which operations each format makes fast, which operations destroy sparsity, and why `log1p` can be applied to `data` alone.
- [ ] 3 Practiced: I can build CSR from triplets by hand, compute memory and index-type requirements, and normalize a sparse count matrix without densifying it.
- [ ] 4 Applied: I loaded a real single-cell count matrix (`.mtx` or `.h5ad`), checked its density and memory, and ran normalization and PCA while keeping it sparse.
- [ ] 5 Explained: I can teach fill-in and reordering, implicit centering with a linear operator, and the trade-offs between sparse direct and iterative solvers.

## References

[^saad]: [[Iterative Methods for Sparse Linear Systems (Saad)]], 2nd ed. (2003), sparse-matrix chapter: graph view of a sparse matrix, "Storage Schemes" (coordinate, compressed sparse row and column), basic operations such as the matrix-vector product; Krylov methods and preconditioning in later chapters.
[^scipy]: [[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]], *Nature Methods* 17:261-272: SciPy's specialized data structures, including sparse matrices.
[^wolf]: [[Wolf 2018 - SCANPY - Large-Scale Single-Cell Gene Expression Data Analysis]], *Genome Biology* 19:15: analysis of data sets of more than one million cells, including 1.3 million E18 mouse brain cells released by 10x Genomics, and the AnnData class for annotated data matrices.
[^luecken]: [[Luecken 2019 - Current Best Practices in Single-Cell RNA-Seq Analysis - A Tutorial]], *Molecular Systems Biology* 15:e8746: normalization and the other pre-processing steps of single-cell analysis.
