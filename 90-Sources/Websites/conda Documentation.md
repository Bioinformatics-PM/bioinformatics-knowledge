---
aliases:
  - conda user guide
  - docs.conda.io
tags:
  - type/source
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - conda contributors
institution: conda project
year:
edition:
url: "https://docs.conda.io/projects/conda/en/latest/"
access: free
---

# conda Documentation

> [!abstract]
> The official user guide and command reference of conda, the cross-language package and environment manager on which Bioconda is built.

## Why this source

It is the reference for creating, exporting and rebuilding environments, maintained by the developers and versioned per release; [[Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences]] explains why Bioconda exists, this guide explains how environments behave.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| User guide, "Managing environments" | Creating environments (including from an `environment.yml` file); building an identical environment from an explicit spec file made by `conda list --explicit > spec-file.txt` and installed with `conda create --name <env> --file <file>`; conda does not check architecture or dependencies when installing from such a file, so it must be used on the same platform (e.g. `linux-64`), recorded in its `# platform:` comment; explicit files are usually limited to one platform, whereas lockfiles can cover several | [[Software Environment Management]] |
| Commands, `conda export` | Newer export command; `--format=explicit` produces the explicit spec format | [[Software Environment Management]] |

## How to use it

- L2: read "Managing environments" while creating the first environment of a project; keep the explicit-file section for archiving.
- Use the guide version matching `conda --version`; commands have been renamed across releases.

## Caveats

- Verified in this pass (web search): the "Managing environments" page, the explicit spec-file workflow and its single-platform limitation, the lockfile remark and the `conda export --format=explicit` command. Other pages were not checked.
