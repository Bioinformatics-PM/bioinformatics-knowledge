---
aliases:
  - SemVer
  - Semantic Versioning 2.0.0
tags:
  - type/source
  - domain/computer-science
  - level/L2
kind: website
tier: B
authors:
  - Tom Preston-Werner
institution:
year:
edition: "2.0.0"
url: "https://semver.org/"
access: free
---

# Semantic Versioning

> [!abstract]
> The specification of the MAJOR.MINOR.PATCH version-number scheme, in which each part of the number tells users what kind of change a release contains.

## Why this source

The short, normative text that most software ecosystems refer to when they say "semantic versioning". It defines when to increment each number, so that a version constraint in a dependent project ([[Dependency Management]]) means something.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Summary | Given MAJOR.MINOR.PATCH, increment MAJOR for incompatible API changes, MINOR for functionality added in a backward compatible manner, PATCH for backward compatible bug fixes; labels for pre-release and build metadata extend the format | [[Software Release]] |
| Specification items | A released version must not be modified (changes go into a new version); major version zero (0.y.z) is for initial development, with no stability promise; minor and patch reset to 0 when major is incremented; a pre-release (for example `1.0.0-rc.1`) has lower precedence than the normal version | [[Software Release]] |

Cited in [[Software Release]].

## How to use it

Read the summary and the numbered specification once (ten minutes). For Python distributions, combine it with the version scheme of the [[Python Packaging User Guide]], which governs how versions are written and compared on PyPI.

## Caveats

- A convention, not a guarantee: nothing checks that a project follows it, and "incompatible" must be defined by the project (for scientific software, changed results count).
- Python's packaging standards use their own version syntax (PEP 440): `1.0.0-rc.1` is normalized to `1.0.0rc1`.
- Verified in this pass (web search): the URL, the 2.0.0 version, the MAJOR/MINOR/PATCH increment rules, the reset of minor and patch on a major increment and the lower precedence of pre-releases. The immutability and major-version-zero items are quoted from the specification's numbered list without a separate check in this pass.
