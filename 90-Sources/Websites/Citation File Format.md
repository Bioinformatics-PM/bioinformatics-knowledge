---
aliases:
  - CFF
  - CITATION.cff
tags:
  - type/source
  - domain/scientific-practice
  - domain/computer-science
  - level/L2
  - level/L3
kind: website
tier: B
authors:
  - Citation File Format contributors
institution:
year:
edition: "1.2.0"
url: "https://citation-file-format.github.io/"
access: free
---

# Citation File Format

> [!abstract]
> A human- and machine-readable YAML format for the citation metadata of software and datasets, stored as `CITATION.cff` at the root of a repository.

## Why this source

It is the format through which a repository says how it should be cited: code-hosting platforms and archives such as [[Zenodo]] read it, and tools convert it to BibTeX and other formats ([[Reference Management]]).

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Schema 1.2.0 (`https://citation-file-format.github.io/1.2.0/schema.json`) | Required keys `cff-version` (pattern `1.2.0`), `message`, `title`, `authors`; optional keys including `version`, `date-released`, `doi`, `identifiers`, `license`, `repository-code`, `preferred-citation`, `references`; `type` is `software` (default) or `dataset` | [[Software Release]] |

Cited in [[Software Release]]. The validation and BibTeX outputs shown there come from `cffconvert` 2.0.0.

## How to use it

Write the minimal file (the four required keys plus `version`, `date-released` and `doi`), validate it with `cffconvert --validate`, and update `version` and `date-released` at each release.

## Caveats

- Schema versions change; the `cff-version` key fixes which one a file follows.
- How a given platform uses the file (which keys it shows or exports) is decided by that platform, not by the format.
- Verified in this pass: the schema 1.2.0 bundled with `cffconvert` 2.0.0 (its `$id`, required keys, properties and `type` values listed above). The project's authorship and history were not checked; it is cited for the schema only.
