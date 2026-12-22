---
aliases:
  - Zenodo repository
tags:
  - type/source
  - domain/scientific-practice
  - domain/computer-science
  - level/L2
  - level/L3
kind: database
tier: A
authors: []
institution: CERN
year:
edition:
url: "https://zenodo.org/"
access: free
---

# Zenodo

> [!abstract]
> A general-purpose open research repository that archives datasets, software and documents and assigns them DOIs; its GitHub integration archives each release of a repository.

## Why this source

The usual way to make a release of research software citable and preserved independently of the code-hosting platform. Its help pages document the GitHub integration and the versioning of DOIs used in [[Software Release]].

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Help, GitHub integration | Once a repository is enabled, publishing a GitHub release archives it in Zenodo and mints a DOI; the first archived release creates both a version DOI and a concept DOI; each later release gets its own version DOI, and the concept DOI represents all versions | [[Software Release]] |
| Help, "CITATION.cff file" (`https://help.zenodo.org/docs/github/describe-software/citation-file/`) | A `CITATION.cff` file in the repository describes the software archived from GitHub | [[Software Release]], [[Citation File Format]] |

Cited in [[Software Release]].

## How to use it

Enable the repository in Zenodo before the first release you want archived, add a `CITATION.cff`, then publish releases as usual. Cite a version DOI in a methods section, the concept DOI when referring to the software in general.

## Caveats

- A DOI cannot be reserved in advance for a GitHub release: it is minted when the release is archived. Starting with a manual upload and enabling the integration later creates two separate records.
- When both `.zenodo.json` and `CITATION.cff` are present, which one takes precedence has changed over time; check the current help pages.
- Verified in this pass (web search): the help page on `CITATION.cff`, the GitHub-release archiving workflow and the concept versus version DOI distinction, from Zenodo's help and from institutional guides describing the integration. Operation by CERN is cited from general knowledge of the service, not from a page checked in this pass.
