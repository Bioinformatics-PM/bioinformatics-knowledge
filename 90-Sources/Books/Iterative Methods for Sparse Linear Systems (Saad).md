---
aliases:
  - Saad
tags:
  - type/source
  - domain/mathematics
  - domain/computer-science
  - level/L3
  - level/M1
kind: book
tier: S
authors:
  - Yousef Saad
institution: Society for Industrial and Applied Mathematics (SIAM)
year: 2003
edition: "2nd"
url: "https://www-users.cse.umn.edu/~saad/IterMethBook_2ndEd.pdf"
access: free
---

# Iterative Methods for Sparse Linear Systems (Saad)

> [!abstract]
> The reference graduate text on sparse matrices and the iterative methods that solve linear systems with them, including the standard storage schemes such as compressed sparse row (CSR).

## Why this source

It defines the sparse storage formats that numerical libraries, graph libraries and single-cell toolkits share, and it is freely available from the author's page. Its storage-scheme section is the canonical reference for CSR and its column-wise counterpart.

## Coverage

Citation: Saad Y. *Iterative Methods for Sparse Linear Systems*, 2nd ed. SIAM, Philadelphia (2003).

| Part | Content | Vault notes |
|---|---|---|
| Sparse matrices: storage schemes | Coordinate format, compressed sparse row (values, column indices, row pointers), compressed sparse column | [[Sparse Matrix]], [[Graph Representation]] |
| Sparse matrices: basic operations | Matrix-vector products on compressed storage | [[Sparse Matrix]] |
| Iterative methods | Projection and Krylov subspace methods, preconditioning | [[Sparse Matrix]] |

## How to use it

- L3: read the sparse-matrix chapter (graph view of a sparse matrix, storage schemes, matrix-vector product) with [[Sparse Matrix]] and [[Graph Representation]].
- M1: the Krylov and preconditioning chapters, when solving large linear systems.

## Caveats

- Verified in this pass (web search): the second edition (SIAM, copyright 2003) hosted as a free PDF on the author's University of Minnesota page, and a "Storage Schemes" section in the sparse-matrix chapter (section 3.4 in the 1996 printing and the 2000 draft). The second-edition section numbering was not checked: cite the section by name.
- A numerical analysis text: graph algorithms appear only through the graph of a sparse matrix.
