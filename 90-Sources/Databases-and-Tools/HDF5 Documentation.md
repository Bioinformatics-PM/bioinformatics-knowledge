---
aliases:
  - HDF5 User Guide
  - HDF Group documentation
  - support.hdfgroup.org
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: tool
tier: A
authors:
  - The HDF Group
institution: The HDF Group
year: 2026
url: "https://support.hdfgroup.org/documentation/hdf5/latest/"
access: free
---

# HDF5 Documentation

> [!abstract]
> The official documentation of HDF5 by The HDF Group, maintainer of the format and its reference C library: data model, file structure, datasets, storage layouts, filters and the C API.

## Why this source

HDF5 is defined by its reference library and its specification, both maintained by The HDF Group; bindings such as h5py and the single-cell formats built on HDF5 inherit its data model and storage rules. The User Guide explains the model and the storage choices (layout, chunking, filters, caching) that decide performance, and is the authority over any binding's documentation.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| User Guide, "HDF5 Data Model and File Structure" | Groups and datasets as the two primary objects; groups as collections of objects including groups; path names; datatypes, dataspaces, attributes | [[Hierarchical Data Format]] |
| User Guide, datasets and attributes | Storage layouts (contiguous default, chunked, compact); chunking mandatory for extendible datasets and for filters; filter pipeline (deflate, shuffle, checksums); attributes as small metadata without partial I/O or compression; chunk cache | [[Hierarchical Data Format]] |
| Introduction and glossary | HDF5 as a data model, a library and a file format | [[Hierarchical Data Format]] |

Cited in [[Hierarchical Data Format]].

## How to use it

- L2: read the introduction and the data model chapter with [[Hierarchical Data Format]], experimenting in h5py.
- L3: read the datasets chapter on chunking, filters and the chunk cache before designing large files.

## Caveats

- Documents the C library; bindings (h5py, rhdf5) choose their own defaults, for example h5py guesses a chunk shape when none is given.
- Older copies of the file-format specification circulate on third-party sites; use the HDF Group's current pages.
- Verified in this pass: groups and datasets as primary objects, attributes' limits, contiguous default layout, chunking mandatory for extendible or filtered datasets, filter pipeline, from the HDF Group's User Guide pages.
