---
aliases:
  - SciPy paper
  - SciPy 1.0
tags:
  - type/source
  - domain/computer-science
  - domain/mathematics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Pauli Virtanen
  - Ralf Gommers
  - Travis E. Oliphant
  - SciPy 1.0 Contributors
journal: Nature Methods
year: 2020
url: "https://doi.org/10.1038/s41592-019-0686-2"
access: free
---

# Virtanen 2020 - SciPy 1.0 - Fundamental Algorithms for Scientific Computing in Python

> [!abstract]
> The reference paper of SciPy: what the library contains (optimization, integration, interpolation, eigenvalue problems, algebraic and differential equations, statistics, sparse matrices), where its algorithms come from, and how the project is developed.

## Why this source

The citable, peer-reviewed description of SciPy, the library behind most numerical Python code in bioinformatics. It explains that much of SciPy wraps long-tested Fortran and C libraries, which tells a user which algorithm a function really runs.

## Coverage

Citation: Virtanen P, Gommers R, Oliphant TE, et al. (SciPy 1.0 Contributors). "SciPy 1.0: fundamental algorithms for scientific computing in Python". *Nature Methods* 17(3):261-272 (2020), a Perspective. doi:10.1038/s41592-019-0686-2. Free at PMC7056644 and arXiv:1907.10121.

| Part | Content | Vault notes |
|---|---|---|
| Scope | Algorithms for optimization, integration, interpolation, eigenvalue problems, algebraic equations, differential equations and statistics; specialized data structures such as sparse matrices and k-dimensional trees | [[Scientific Python Ecosystem]], [[Sparse Matrix]], [[Root Finding]] |
| History | SciPy 1.0 released in late 2017, about 16 years after version 0.1; its predecessor Multipack wrapped Fortran and C libraries such as ODEPACK, QUADPACK and MINPACK | [[Numerical Integration]], [[Root Finding]], [[Ordinary Differential Equation]] |
| Linear algebra | `scipy.linalg` as the interface to compiled linear algebra libraries | [[Numerical Linear Algebra]] |

## How to use it

- L2: read the overview and the history once, to know what SciPy is made of, then use the module documentation for each function.
- L3: the architecture and development sections, when contributing to scientific software or choosing between libraries.

## Caveats

- Describes SciPy 1.0 (2017-2019); later releases changed APIs (for example the sparse array interface). Check the documentation of the installed version.
- Verified in this pass (web search): citation, volume, pages, DOI, PMC and arXiv records, the abstract's list of functionality, the 1.0 release date, and the Multipack history naming ODEPACK, QUADPACK (with a reference to the QUADPACK book by Piessens et al.) and MINPACK. The paper's detailed treatment of individual modules (sparse formats, BLAS and LAPACK wrappers) was not read; that row is cited at paper level.
