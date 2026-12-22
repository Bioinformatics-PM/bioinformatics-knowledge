---
aliases:
  - NLA
  - Dense Linear Algebra
  - BLAS and LAPACK
  - Algèbre linéaire numérique
tags:
  - type/concept
  - domain/computer-science
  - domain/mathematics
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Floating-Point Arithmetic]]"
  - "[[Vectorization]]"
  - "[[Matrix Multiplication]]"
  - "[[LU Decomposition]]"
  - "[[QR Decomposition]]"
  - "[[Least Squares]]"
  - "[[Condition Number]]"
related:
  - "[[Inverse Matrix]]"
  - "[[Positive Definite Matrix]]"
  - "[[Singular Value Decomposition]]"
  - "[[Eigenvalues and Eigenvectors]]"
  - "[[Numerical Stability]]"
  - "[[Sparse Matrix]]"
  - "[[Performance Profiling]]"
  - "[[Memory Hierarchy]]"
  - "[[Array Memory Layout]]"
  - "[[Multiple Linear Regression]]"
  - "[[Principal Component Analysis]]"
  - "[[Linear Mixed Model]]"
projects: []
sources:
  - "[[LAPACK Users' Guide (Anderson)]]"
  - "[[Numerical Linear Algebra (Trefethen)]]"
  - "[[Harris 2020 - Array Programming with NumPy]]"
  - "[[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]]"
  - "[[Shabalin 2012 - Matrix eQTL]]"
---

# Numerical Linear Algebra

> [!abstract]
> Numerical linear algebra is the craft of solving $Ax = b$, least-squares fits and eigenvalue problems on a computer: pick the factorization the matrix structure allows, let LAPACK and BLAS do the arithmetic, never form an inverse, and know what the answer costs and how accurate it can be.

## Definition

**Numerical linear algebra** studies algorithms for matrix problems in floating-point arithmetic: linear systems, least squares, eigenvalues and singular values, with their operation counts and their stability.[^tref] In practice it is delivered by two libraries: **BLAS** (Basic Linear Algebra Subprograms: vector, matrix-vector and matrix-matrix kernels) and **LAPACK**, which builds factorizations and solvers on top of BLAS.[^lapack] NumPy's `linalg` and SciPy's `scipy.linalg` are interfaces to them.[^scipy]

## Why it matters

- **Every model fit is a linear solve.** Linear models for expression data, the iterations of a GLM fit ([[Generalized Linear Model]]), PCA of a count matrix and the eigendecomposition of a substitution rate matrix all end in a LAPACK call. Knowing which call explains the error messages (`Singular matrix`, `Matrix is not positive definite`) and the warnings.
- **Thousands of fits at once.** A study fits the same [[Design Matrix]] to 20,000 genes, or tests millions of SNP-gene pairs. Matrix eQTL reached speed-ups of 2 to 3 orders of magnitude over the tools of its time by turning these tests into large matrix operations.[^shabalin] The same idea makes a loop over genes in Python 65 times slower than one call (Worked example).
- **Cost decides feasibility.** A covariance or kinship matrix over $n = 20{,}000$ samples takes 3.2 GB and its factorization $\sim 10^{12}$ operations: seconds or hours depending on the algorithm and the threads (Exercise 2).
- **Silent accuracy loss.** The normal equations square the condition number; float32 halves memory but keeps only about 7 digits. Both are choices with measurable consequences ([[Condition Number]], [[Floating-Point Arithmetic]]).

## Core (L2)

### The software stack

```mermaid
flowchart TD
    A["your code: np.linalg.solve(A, B), scipy.linalg.solve(S, b, assume_a='pos')"] --> B["NumPy / SciPy wrapper: checks, dtype, copy to the layout LAPACK expects"]
    B --> C["LAPACK: factorizations and drivers (getrf, potrf, geqrf, gesdd, syevd)"]
    C --> D["BLAS: Level 1 vector, Level 2 matrix-vector, Level 3 matrix-matrix kernels"]
    D --> E["optimized BLAS library (OpenBLAS here): SIMD instructions and threads"]
```

LAPACK routine names encode the problem: `d` (double precision), then the matrix type (`ge` general, `po` symmetric positive definite, `sy` symmetric), then the task (`trf` factorize, `trs` solve with the factors, `sv` the driver doing both).[^lapack] So `dgetrf` is the LU factorization of a general double matrix and `dpotrf` its Cholesky counterpart.

**Why Level 3 is fast.** A Level 1 operation (a dot product) does $2n$ flops on $2n$ numbers; a Level 2 operation (matrix-vector) $2n^2$ flops on $n^2$ numbers: about one flop per number loaded, so memory speed limits them. A Level 3 product of $n \times n$ matrices does $2n^3$ flops on $3n^2$ numbers, $2n/3$ flops per number: each value fetched into cache is reused many times. LAPACK is organized as **block algorithms** that do most of their work in Level 3 calls for this reason.[^lapack]

### Choose the factorization from the structure

| Problem | Structure | Factorization | Call | LAPACK | Leading cost (flops) |
|---|---|---|---|---|---|
| $Ax = b$ | general square | $PA = LU$ | `scipy.linalg.solve`, `np.linalg.solve` | `getrf` + `getrs` | $\frac23 n^3$ |
| $Sx = b$ | symmetric positive definite: covariance, kinship, $X^\top X$, Hessian at a minimum | $S = LL^\top$ (Cholesky) | `solve(S, b, assume_a="pos")`, `cho_factor` + `cho_solve` | `potrf` + `potrs` | $\frac13 n^3$ |
| $\min \lVert Ax - b \rVert$ | full column rank, $m \ge n$ | $A = QR$ | `np.linalg.qr` + `solve_triangular` | `geqrf` | $2mn^2 - \frac23 n^3$ |
| $\min \lVert Ax - b \rVert$ | possibly rank-deficient | SVD | `scipy.linalg.lstsq` | `gelsd` (default) | more than QR |
| PCA, rank, pseudo-inverse | any | $A = U\Sigma V^\top$ | `np.linalg.svd` | `gesdd` | more than QR |
| eigenpairs | symmetric | $S = Q\Lambda Q^\top$ | `np.linalg.eigh` | `syevd` | |

The LAPACK names come from the libraries' own docstrings (printed in Computational representation). The operation counts are those of Gaussian elimination, Householder QR and Cholesky,[^tref20][^tref] and a triangular solve costs $n^2$ flops ([[LU Decomposition]], [[QR Decomposition]]). Cholesky needs half the work of LU and no pivoting, and its failure is a test: `potrf` stops when the matrix is not positive definite ([[Positive Definite Matrix]]).[^lapack]

### Solve, never invert; factor once, solve many

`np.linalg.inv(A) @ b` costs about $2n^3$ flops (an LU plus $n$ solves against the identity), three times the $\frac23 n^3$ of `solve`, and it is less accurate ([[Inverse Matrix]]). When many right-hand sides share one matrix, pass them together as the columns of $B$, or keep the factors (`lu_factor`, `cho_factor`, a QR) and reuse them: each extra column then costs $O(n^2)$ instead of $O(n^3)$.

### Accuracy: residual versus error

LU with partial pivoting, Householder QR and Cholesky are **backward stable**: the computed $\hat x$ is the exact solution of a nearby problem $(A + \delta A)\hat x = b$ with $\lVert \delta A \rVert / \lVert A \rVert$ of the order of machine epsilon $\varepsilon$.[^tref] Two consequences:

- the relative **residual** $\lVert A\hat x - b \rVert / \lVert b \rVert$ is always tiny, so a small residual proves nothing about $\hat x$;
- the relative **error** is bounded by about $\kappa(A)\,\varepsilon$: an ill-conditioned problem loses $\log_{10}\kappa$ digits whatever the algorithm ([[Condition Number]], [[Numerical Stability]]).

For partial pivoting the guarantee has a caveat: entries can grow by up to $2^{n-1}$ during elimination, but such growth is rare in practice.[^tref20]

### Threads and precision

The BLAS library runs multithreaded by default (4 threads on the 4-core machine below). Threads help the $O(n^3)$ Level 3 work of large matrices; they do nothing for small matrices or Python loops, and they hurt when several processes each start a full set of threads on the same cores (**oversubscription**, Exercise 3). `threadpoolctl` reports and limits them at run time; the variable `OPENBLAS_NUM_THREADS` does it for a whole process. float32 halves memory and speeds up the arithmetic, at the price of $\varepsilon_{32} \approx 1.2 \times 10^{-7}$ instead of $2.2 \times 10^{-16}$ ([[Floating-Point Arithmetic]]).

## Advanced (L3)

- **Memory layout.** A NumPy array is a buffer plus shape and strides, in C (row-major) or Fortran (column-major) order.[^harris] LAPACK works on column-major arrays,[^lapack] so wrappers may copy a C-ordered input first. SciPy's `overwrite_a=True` and `check_finite=False` avoid the copy and the scan for non-finite values on very large matrices, at the cost of destroying the input or of undefined results on NaN ([[Array Memory Layout]]).
- **Blocking and the memory hierarchy.** A block of size $b$ multiplied by another does $2b^3$ flops on $3b^2$ numbers; choosing $b$ so that three blocks fit in cache turns a memory-bound algorithm into a compute-bound one. This is why a well-tuned BLAS runs near the processor's peak on large products and far below it on matrix-vector work ([[Memory Hierarchy]]).
- **Expert drivers.** LAPACK can estimate the condition number of a factored matrix and improve a solution by iterative refinement, returning error bounds.[^lapack] SciPy's `solve` warns (`LinAlgWarning`) when it detects an ill-conditioned input.
- **Exploit more structure.** A banded matrix (tridiagonal second differences, splines, implicit ODE steps) is factored in $O(n w^2)$ for bandwidth $w$ instead of $O(n^3)$ (`scipy.linalg.solve_banded`). A matrix that is mostly zeros calls for [[Sparse Matrix]] storage and iterative solvers.
- **Generalized least squares by Cholesky.** If errors have covariance $V = LL^\top$ (relatedness between individuals in a [[Linear Mixed Model]]), multiplying the model by $L^{-1}$ whitens it, and ordinary least squares on $L^{-1}X$, $L^{-1}y$ gives the GLS estimate (Exercise 5). With $V = \sigma_g^2 K + \sigma_e^2 I$, one eigendecomposition $K = U\Lambda U^\top$ gives $V = U(\sigma_g^2\Lambda + \sigma_e^2 I)U^\top$ for every variance ratio: an $O(n^3)$ step paid once, then $O(n^2)$ work per evaluation. Sampling a [[Multivariate Normal Distribution]] uses the same factor: $x = \mu + Lz$ with $z$ standard normal.

## Mathematical representation

- $A \in \mathbb{R}^{n \times n}$, $b \in \mathbb{R}^n$; $\varepsilon = 2^{-52}$ for float64 ([[Floating-Point Arithmetic]]); $\kappa(A) = \lVert A \rVert\,\lVert A^{-1} \rVert$.
- **Operation counts** (one flop = one addition or multiplication), leading terms: matrix product $2n^3$ ($n^2$ entries, $n$ multiply-adds each); LU $\frac23 n^3$; Cholesky $\frac13 n^3$; Householder QR of $A \in \mathbb{R}^{m \times n}$ $2mn^2 - \frac23 n^3$; triangular solve $n^2$; explicit inverse $\approx 2n^3$.[^tref20][^tref]
- **Backward stability**: $\hat x$ satisfies $(A + \delta A)\hat x = b$ with $\frac{\lVert \delta A \rVert}{\lVert A \rVert} = O(\varepsilon)$; then $\frac{\lVert \hat x - x \rVert}{\lVert x \rVert} = O(\kappa(A)\,\varepsilon)$.[^tref]
- **Memory**: a dense float64 $n \times n$ matrix takes $8n^2$ bytes.
- **Normal equations**: $\kappa(X^\top X) = \kappa(X)^2$ for full-rank $X$, so solving them loses twice as many digits as QR ([[QR Decomposition]]).

## Computational representation

Inspect what is under NumPy and SciPy, then time the choices. The timings are single runs on a shared 4-core container; rerun them on your machine.

```python
import os, subprocess, sys, time
import numpy as np
import scipy.linalg as sl
from threadpoolctl import threadpool_info, threadpool_limits   # pip install threadpoolctl

for info in threadpool_info():                     # which BLAS is loaded, with how many threads
    print(info["internal_api"], info["version"], "threads:", info["num_threads"])
child = "from threadpoolctl import threadpool_info; import numpy; print([i['num_threads'] for i in threadpool_info()])"
env = dict(os.environ, OPENBLAS_NUM_THREADS="1")    # set when the process starts
print("child process:", subprocess.run([sys.executable, "-c", child], env=env,
                                       capture_output=True, text=True).stdout.strip())
for f, key in ((sl.solve, "GETRF"), (sl.lstsq, "Options are"), (np.linalg.svd, "LAPACK"), (np.linalg.eigh, "LAPACK")):
    print(f.__name__, [s.strip() for s in f.__doc__.splitlines() if key in s][:1])

def best(f, reps=3, clock=time.perf_counter):
    """Minimum time of reps calls, in seconds (wall clock by default)."""
    times = []
    for _ in range(reps):
        t0 = clock(); f(); times.append(clock() - t0)
    return min(times)

rng = np.random.default_rng(0)
A = rng.standard_normal((4000, 4000))
for k in (1, 2, 4):
    with threadpool_limits(limits=k, user_api="blas"):
        t = best(lambda: A @ A)
    print(f"matmul n=4000, {k} thread(s): {t:.2f} s, {2 * 4000**3 / t / 1e9:.0f} GFLOP/s")

n = 3000
M = rng.standard_normal((n, n))
S = M @ M.T + n * np.eye(n)                  # symmetric positive definite (invented)
B = rng.standard_normal((n, 100))            # 100 right-hand sides
with threadpool_limits(limits=1, user_api="blas"):          # one thread, CPU time: robust to other jobs
    for name, f in (("inv(S) @ B", lambda: np.linalg.inv(S) @ B),
                    ("LU solve", lambda: sl.solve(S, B, assume_a="gen")),
                    ("Cholesky solve", lambda: sl.solve(S, B, assume_a="pos"))):
        print(f"{name:15s} {best(f, clock=time.process_time):.2f} s CPU")
```

```text
openblas 0.3.31.dev threads: 4
openblas 0.3.34.106.0 threads: 4
child process: [1]
solve ['obtained via calling ?GETRF/?GETRS, ?SYSV, ?HESV, and ?POTRF/?POTRS routines of']
lstsq ["Options are ``'gelsd'``, ``'gelsy'``, ``'gelss'``. Default"]
svd ['The decomposition is performed using LAPACK routine ``_gesdd``.']
eigh ['The eigenvalues/eigenvectors are computed using LAPACK routines ``_syevd``,']
matmul n=4000, 1 thread(s): 2.23 s, 57 GFLOP/s
matmul n=4000, 2 thread(s): 1.30 s, 98 GFLOP/s
matmul n=4000, 4 thread(s): 1.18 s, 109 GFLOP/s
inv(S) @ B      2.32 s CPU
LU solve        0.56 s CPU
Cholesky solve  0.42 s CPU
```

The inverse cost 4 times the LU solve and Cholesky three quarters of it, where operation counts predict 2.8 and 0.55: the trend holds, the rest is data movement and fixed overheads (input checks, copies, a condition estimate). Two OpenBLAS copies are loaded: the pip wheels of NumPy and SciPy each ship their own, so a thread limit must reach both (`threadpool_limits` does). Four threads gave less than twice the one-thread speed, because other jobs shared the machine; in earlier runs of the same code they gave nothing at all. Measure before relying on threads ([[Performance Profiling]], [[Benchmarking]]).

Accuracy: residual and error are different quantities.

```python
import numpy as np
import scipy.linalg as sl

t = np.linspace(0, 1, 12)
V = np.vander(t, increasing=True)            # degree-11 polynomial through 12 time points
x_true = np.ones(12)
b = V @ x_true
x = np.linalg.solve(V, b)
rel = lambda u, v: np.linalg.norm(u - v) / np.linalg.norm(v)
kappa, eps = np.linalg.cond(V), np.finfo(float).eps
print(f"cond {kappa:.1e} | residual {rel(V @ x, b):.1e} | error {rel(x, x_true):.1e} | cond*eps {kappa * eps:.1e}")

rng = np.random.default_rng(0)
M = rng.standard_normal((500, 500)); S = M @ M.T + 500 * np.eye(500); c = rng.standard_normal(500)
x64 = sl.solve(S, c, assume_a="pos")
x32 = sl.solve(S.astype(np.float32), c.astype(np.float32), assume_a="pos")
print(x32.dtype, f"relative difference to float64: {rel(x32, x64):.1e}", f"eps32 = {np.finfo(np.float32).eps:.1e}")
```

```text
cond 8.8e+08 | residual 2.4e-16 | error 1.4e-08 | cond*eps 2.0e-07
float32 relative difference to float64: 2.3e-07 eps32 = 1.2e-07
```

The residual is at machine precision, the error eight orders of magnitude larger and below the bound $\kappa\varepsilon$: the solver did its job, the problem lost the digits. On a well-conditioned matrix, float32 is accurate to about $\varepsilon_{32}$.

## Worked example

> [!example] One design matrix, 20,000 genes (invented data)
> 24 samples, a design with intercept, treatment, batch and one covariate; a log-expression matrix $Y$ of $24 \times 20{,}000$, one column per gene. Three ways to get the $4 \times 20{,}000$ coefficient matrix, timed on one thread:
>
> ```python
> import time
> import numpy as np
> import scipy.linalg as sl
> from threadpoolctl import threadpool_limits
>
> rng = np.random.default_rng(1)
> n, G = 24, 20_000                                   # 24 samples, 20,000 genes (invented)
> X = np.column_stack([np.ones(n),                    # intercept
>                      np.repeat([0, 1], 12),         # treatment
>                      np.tile([0, 1], 12),           # batch
>                      rng.normal(0, 1, n)])          # a continuous covariate
> Y = X @ rng.normal(0, 1, (4, G)) + rng.normal(0, 0.5, (n, G))   # one column per gene
>
> def per_gene():                     # what a for loop over genes does
>     return np.column_stack([np.linalg.lstsq(X, Y[:, g])[0] for g in range(G)])
> def one_call():                     # all genes as right-hand sides of one problem
>     return np.linalg.lstsq(X, Y)[0]
> def qr_once():                      # factor X once, then one triangular solve for all genes
>     Q, R = np.linalg.qr(X)
>     return sl.solve_triangular(R, Q.T @ Y)
>
> with threadpool_limits(limits=1, user_api="blas"):
>     for f in (per_gene, one_call, qr_once):
>         t0 = time.process_time(); coef = f(); t = time.process_time() - t0
>         print(f"{f.__name__:9s} {t:.4f} s CPU  coefficient matrix {coef.shape}")
> print(f"max |difference| per_gene vs qr_once: {np.abs(per_gene() - qr_once()).max():.1e}")
> ```
>
> ```text
> per_gene  0.6366 s CPU  coefficient matrix (4, 20000)
> one_call  0.0098 s CPU  coefficient matrix (4, 20000)
> qr_once   0.0017 s CPU  coefficient matrix (4, 20000)
> max |difference| per_gene vs qr_once: 4.4e-15
> ```
>
> 1. **The loop** pays Python overhead and a fresh SVD-based solve 20,000 times.
> 2. **One call** treats the genes as 20,000 right-hand sides of the same problem: 65 times faster.
> 3. **QR once**: $X$ is $24 \times 4$, so its factorization is trivial; the work left is $Q^\top Y$, one Level 3 product, and a $4 \times 4$ triangular solve with 20,000 columns. Another factor of 6, identical results to rounding.
> 4. **Lesson**: the structure "same matrix, many right-hand sides" is the speed-up, the same one Matrix eQTL exploits at genome scale.[^shabalin] QR is safe here because the design has full rank; with a confounded design (batch equal to treatment) use the SVD-based `lstsq`, which reports the rank ([[Inverse Matrix]], Exercise 5 there).

## Common misconceptions

> [!warning] "A small residual means an accurate solution"
> Backward-stable solvers always return a small residual. The error is the residual amplified by up to $\kappa(A)$: check the condition number, not only $\lVert A\hat x - b \rVert$.

> [!warning] "NumPy's linear algebra is slow because it is Python"
> Python only dispatches; the arithmetic runs in compiled BLAS and LAPACK at tens of GFLOP/s per core. What is slow is calling them thousands of times on tiny problems from a Python loop.

> [!warning] "More threads always help"
> Threads speed up large Level 3 work only when cores are free. Small matrices, matrix-vector work and parallel worker processes that each start a full BLAS thread pool gain nothing or slow down.

> [!warning] "`np.linalg.solve` notices that my matrix is symmetric positive definite"
> NumPy's `solve` always uses the general LU driver. Ask for Cholesky explicitly (`scipy.linalg.solve(..., assume_a="pos")` or `cho_factor`) to halve the factorization cost.

## Exercises

> [!question] Exercise 1 (L2)
> Name the factorization and the call for: (a) $\Sigma w = \mu$ with $\Sigma$ a $500 \times 500$ sample covariance of full rank; (b) a cubic fit to 50 time points; (c) a design where batch is identical to treatment; (d) the principal components of a $2000 \times 2000$ cell-by-gene matrix; (e) the eigenvalues of a symmetric distance-derived matrix.

> [!success]- Solution
> (a) Cholesky: a full-rank covariance is symmetric positive definite, `solve(S, mu, assume_a="pos")` or `cho_factor`. (b) QR (`np.linalg.qr` + `solve_triangular`), or `lstsq`; never the normal equations in low precision (Exercise 4). (c) The design is rank-deficient: SVD-based `scipy.linalg.lstsq` (`gelsd`), whose returned rank exposes the confounding; no method can separate the two effects. (d) SVD (`np.linalg.svd`, `gesdd`) of the centered matrix ([[Principal Component Analysis]]). (e) `np.linalg.eigh` (`syevd`): symmetric routines are faster and return real eigenvalues and orthonormal eigenvectors.

> [!question] Exercise 2 (L2)
> A symmetric positive definite matrix over $n = 20{,}000$ samples is stored in float64. Estimate its memory, the time of a Cholesky factorization and of an explicit inverse at 60 GFLOP/s, and the time of each further solve with the factor.

> [!success]- Solution
> Memory $8n^2 = 8 \times 4 \times 10^8 = 3.2$ GB. Cholesky $\frac13 n^3 = 2.7 \times 10^{12}$ flops: about 44 s. An inverse $\approx 2n^3 = 1.6 \times 10^{13}$ flops: about 4.4 min, and 3.2 GB more to store it. Each solve with the factor: two triangular solves, $2n^2 = 8 \times 10^8$ flops, about 13 ms. Factor once, keep the factor, never invert.

> [!question] Exercise 3 (L3)
> A workflow runs 4 worker processes on a 4-core machine; each calls `np.linalg.solve` on $2000 \times 2000$ matrices, and the BLAS starts 4 threads per process. What happens, and how do you fix it?

> [!success]- Solution
> 16 compute threads compete for 4 cores: they are descheduled in the middle of blocked kernels, evict each other's cache blocks and synchronize at every block, so the total can be slower than 4 single-threaded workers. Give each worker one BLAS thread: set `OPENBLAS_NUM_THREADS=1` (or the variable of your BLAS) in the workers' environment before they start, or wrap the work in `threadpool_limits(limits=1)`. Rule: processes × BLAS threads ≤ cores, and measure both layouts.

> [!question] Exercise 4 (L3, Python)
> Fit a cubic trend to 50 invented time points in float32, by the normal equations and by QR, and compare with a float64 reference. Explain with condition numbers.

> [!success]- Solution
> ```python
> import numpy as np
> import scipy.linalg as sl
>
> rng = np.random.default_rng(2)
> t = np.linspace(0, 10, 50)                                   # invented time course
> X = np.column_stack([np.ones(50), t, t**2, t**3])            # cubic trend
> y = X @ np.array([1.0, -0.5, 0.2, -0.01]) + rng.normal(0, 0.1, 50)
> ref = np.linalg.lstsq(X, y)[0]                               # float64 reference
> print(f"cond(X) {np.linalg.cond(X):.1e}  cond(X^T X) {np.linalg.cond(X.T @ X):.1e}  1/eps32 {1 / np.finfo(np.float32).eps:.1e}")
> X32, y32 = X.astype(np.float32), y.astype(np.float32)
> ne = np.linalg.solve(X32.T @ X32, X32.T @ y32)
> Q, R = np.linalg.qr(X32)
> qr = sl.solve_triangular(R, Q.T @ y32)
> for name, est in (("normal equations", ne), ("QR", qr)):
>     print(f"float32 {name:17s} relative error {np.linalg.norm(est - ref) / np.linalg.norm(ref):.1e}")
> ```
>
> ```text
> cond(X) 1.9e+03  cond(X^T X) 3.5e+06  1/eps32 8.4e+06
> float32 normal equations  relative error 6.6e-05
> float32 QR                relative error 6.0e-07
> ```
>
> Forming $X^\top X$ squares $\kappa$ to $3.5 \times 10^6$, within a factor 2.4 of $1/\varepsilon_{32}$: almost all float32 digits are lost, and the coefficients are 100 times less accurate than with QR, which works with $\kappa(X)$. A slightly worse design (more time points, a quartic term) would make the float32 normal equations meaningless.

> [!question] Exercise 5 (L3)
> Errors have covariance $V = LL^\top$ (Cholesky, $V$ positive definite). Show that ordinary least squares on $\tilde X = L^{-1}X$, $\tilde y = L^{-1}y$ gives the generalized least-squares estimate $\hat\beta = (X^\top V^{-1}X)^{-1}X^\top V^{-1}y$, and say how to compute it without any inverse.

> [!success]- Solution
> $\tilde X^\top\tilde X = X^\top L^{-\top}L^{-1}X = X^\top (LL^\top)^{-1}X = X^\top V^{-1}X$ and likewise $\tilde X^\top\tilde y = X^\top V^{-1}y$, so the OLS normal equations of the whitened problem are the GLS equations. The whitened errors $L^{-1}\epsilon$ have covariance $L^{-1}VL^{-\top} = I$, which is why OLS is now appropriate. Computation: `cho_factor(V)` once ($\frac13 n^3$), `solve_triangular(L, X, lower=True)` and the same for $y$ ($O(n^2 p)$), then QR on $\tilde X$. No $V^{-1}$ is ever formed.

## Mastery checklist

- [ ] 1 Recognized: I can say what BLAS and LAPACK are and name the factorization behind `solve`, `lstsq`, `svd` and `eigh`.
- [ ] 2 Understood: I can explain why Level 3 BLAS is fast, why inverting is wasteful, and why a small residual does not imply a small error.
- [ ] 3 Practiced: I can choose LU, Cholesky, QR or SVD from the structure, reuse a factorization for many right-hand sides, and predict costs from operation counts.
- [ ] 4 Applied: I fitted a model to thousands of genes with one factorization and controlled BLAS threads in a parallel workflow, measuring both choices.
- [ ] 5 Explained: I can teach backward stability, the $\kappa\varepsilon$ rule, the precision trade-off of float32 and the oversubscription trap, with measurements.

## References

[^lapack]: [[LAPACK Users' Guide (Anderson)]], 3rd ed. (1999): routine naming, linear-equation routines (`getrf`, `getrs`, `gesv`, `potrf`), block algorithms built on Level 3 BLAS, column-major storage, condition estimation, iterative refinement and error bounds.
[^tref]: [[Numerical Linear Algebra (Trefethen)]], lectures on QR factorization and least squares (Householder operation count) and on conditioning and stability (backward stability and the accuracy of backward-stable algorithms).
[^tref20]: [[Numerical Linear Algebra (Trefethen)]], lectures 20-23 "Gaussian Elimination", "Pivoting", "Stability of Gaussian Elimination" (growth factor up to $2^{m-1}$, rare in practice) and "Cholesky Factorization": operation counts of elimination and Cholesky.
[^harris]: [[Harris 2020 - Array Programming with NumPy]], *Nature* 585:357-362: arrays as a data buffer with dtype, shape and strides, in C or Fortran memory order.
[^scipy]: [[Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python]], *Nature Methods* 17:261-272: SciPy's scope, including linear algebra, built on wrapped compiled libraries.
[^shabalin]: [[Shabalin 2012 - Matrix eQTL]], *Bioinformatics* 28(10):1353-1358: eQTL testing through large matrix operations, 2 to 3 orders of magnitude faster than the tools of the time.
