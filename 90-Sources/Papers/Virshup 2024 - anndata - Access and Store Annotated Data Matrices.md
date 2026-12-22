---
aliases:
  - Virshup 2024
  - anndata paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Isaac Virshup
  - Sergei Rybakov
  - Fabian J. Theis
  - Philipp Angerer
  - F. Alexander Wolf
journal: Journal of Open Source Software
year: 2024
url: "https://doi.org/10.21105/joss.04371"
access: free
---

# Virshup 2024 - anndata - Access and Store Annotated Data Matrices

> [!abstract]
> The peer-reviewed description of anndata, the Python package for annotated data matrices in memory and on disk that underlies the `.h5ad` single-cell file format and the scverse ecosystem.

## Why this source

AnnData is the de facto container of single-cell analysis in Python (Scanpy and the scverse packages). This short reviewed paper states its data model and its storage choices, and is the citable reference for what an `.h5ad` file holds; a bioRxiv preprint (2021) preceded it.

## Coverage

Citation: Virshup I, Rybakov S, Theis FJ, Angerer P, Wolf FA. "anndata: Access and store annotated data matrices". *Journal of Open Source Software* 9(101):4371, 2024. doi:10.21105/joss.04371.

| Part | Content | Vault notes |
|---|---|---|
| Data model | Data matrix `X` with observation (`obs`) and variable (`var`) annotations; `layers`, `obsm`, `varm`, `obsp`, `varp`, `uns`; dense and sparse matrices | [[Hierarchical Data Format]], [[Sparse Matrix]], [[Data Frame]] |
| Storage | On-disk formats based on HDF5 (`.h5ad`) and Zarr; backed (out-of-core) access | [[Hierarchical Data Format]], [[Chunked Array Storage]] |

Cited in [[Hierarchical Data Format]].

## How to use it

- L2: read it with [[Hierarchical Data Format]], then open an `.h5ad` file with h5py to see the structure on disk.
- L3: use it with [[Chunked Array Storage]] when moving single-cell data to Zarr.

## Caveats

- Software paper: the package evolves faster than the paper; the on-disk specification is maintained in the anndata documentation.
- Verified in this pass: authors, journal, volume, issue, article number, DOI, publication date (16 September 2024) and the summary (handling annotated data matrices in memory and on disk). The structure listed in Coverage was also checked by writing an `.h5ad` file with anndata 0.14.0.
