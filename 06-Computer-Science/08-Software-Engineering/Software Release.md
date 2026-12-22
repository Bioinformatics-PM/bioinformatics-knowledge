---
aliases:
  - Release
  - Semantic Versioning
  - SemVer
  - Publication de logiciel
tags:
  - type/concept
  - domain/computer-science
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Version Control]]"
  - "[[Python Packaging]]"
  - "[[Dependency Management]]"
  - "[[Continuous Integration]]"
related:
  - "[[Software License]]"
  - "[[Research Software]]"
  - "[[Reference Management]]"
  - "[[Software Environment Management]]"
  - "[[Reproducibility]]"
projects:
  - "[[Bioinformatics Lab]]"
  - "[[bio-core]]"
  - "[[01-dna-engine]]"
sources:
  - "[[Semantic Versioning]]"
  - "[[Keep a Changelog]]"
  - "[[Python Packaging User Guide]]"
  - "[[uv]]"
  - "[[Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences]]"
  - "[[Zenodo]]"
  - "[[Citation File Format]]"
  - "[[DOI Handbook]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Python Documentation]]"
  - "[[Research Software Engineering with Python (Irving)]]"
---

# Software Release

> [!abstract]
> A release freezes one state of your software under a version number whose parts say what changed, records the changes for users in a changelog, publishes installable packages (PyPI, Bioconda), and archives the exact code with a DOI and a citation file, so that a paper can say precisely which software produced its results.

## Definition

A **release** is an identified, immutable state of a software project made available to its users. Under **semantic versioning** its number is MAJOR.MINOR.PATCH: MAJOR increases for incompatible changes to the public API, MINOR for functionality added in a backward compatible way, PATCH for backward compatible bug fixes; once a version is released its contents must not be modified, and any change is a new version.[^semver] A complete release of research software has five parts: the version number (a Git tag on the released commit), a **changelog** entry, distributions on a package index, an archived copy with a **DOI**, and up-to-date citation metadata.[^irving]

## Why it matters

- **A result names its software.** "Reads were deduplicated with dna-engine 0.2.0 (doi:...)" can be reproduced; "with our in-house scripts" cannot. Archiving the exact versions of the programs used is one of the rules of reproducible computational research.[^sandve]
- **Users decide from the number.** A pipeline that declares `dna-engine~=0.2` ([[Dependency Management]]) relies on the meaning of each part of the version: a version that breaks it while claiming compatibility breaks every downstream pipeline at once.
- **Credit.** A DOI and a `CITATION.cff` make the software citable like a paper, and give its authors credit for it ([[Reference Management]]).

## Core (L2)

### Choosing the version number

For a scientific library, the public API includes the *results*: a change of default parameter that changes outputs breaks reproducibility as surely as a renamed function. With [[01-dna-engine]] at 1.4.2:

| Change | Next version | Changelog section |
|---|---|---|
| fix a crash on an empty FASTA record | 1.4.3 | Fixed |
| add `kmer_entropy()` | 1.5.0 | Added |
| announce that `gc(seq)` will be removed, keep it working with a warning | 1.5.0 | Deprecated |
| remove `gc(seq)` | 2.0.0 | Removed |
| change the default treatment of lowercase bases (GC values change) | 2.0.0 | Changed |

Minor and patch reset to 0 when the major number increases, and a pre-release such as `2.0.0-rc.1` has lower precedence than `2.0.0`. Major version zero (0.y.z) is for initial development: anything may change and the API is not considered stable,[^semver] which is where every Lab project starts.

### Python's version syntax

PyPI and Python installers compare versions with the Python packaging version scheme (PEP 440), not with the SemVer text: `1.0.0-rc.1` is normalized to `1.0.0rc1`, development and post releases have their own suffixes, and `~=1.4` means `>= 1.4, == 1.*`.[^pypug] Checked with the `packaging` library (26.3):

```python
from packaging.specifiers import SpecifierSet
from packaging.version import Version

print(Version("1.0.0-rc.1"))
print(sorted(Version(s) for s in ["1.0.0", "1.0.0rc1", "0.10.0", "0.9.12", "1.0.0.dev0", "1.0.0.post1"]))
print([v for v in ["1.3.9", "1.4.0", "1.4.2", "1.9.0", "2.0.0"] if v in SpecifierSet("~=1.4")])
```

```text
1.0.0rc1
[<Version('0.9.12')>, <Version('0.10.0')>, <Version('1.0.0.dev0')>, <Version('1.0.0rc1')>, <Version('1.0.0')>, <Version('1.0.0.post1')>]
['1.4.0', '1.4.2', '1.9.0']
```

Use MAJOR.MINOR.PATCH with PEP 440 pre-release suffixes (`2.0.0rc1`): the number then means the same thing to SemVer readers and to Python tools.

### The changelog

`CHANGELOG.md` is written for people. Keep a Changelog groups each version's entries under Added, Changed, Deprecated, Removed, Fixed and Security, with an Unreleased section at the top that collects changes as they are merged.[^kac]

```markdown
# Changelog

## [Unreleased]

## [0.2.0] - 2026-12-21
### Added
- `kmer_counts(seq, k)` with canonical k-mers.
### Fixed
- `gc_content` ignored lowercase (soft-masked) bases.
```

The section names justify the number: an entry under Removed, or a Changed entry that alters results, means a major increment (a minor one in 0.y.z).

### The release sequence

```mermaid
flowchart LR
    G["main green in CI"] --> V["uv version --bump"] --> C["changelog:<br/>Unreleased to 0.2.0"]
    C --> T["commit, tag v0.2.0, push"] --> B["uv build"] --> P["publish:<br/>PyPI or Bioconda"]
    T --> R["GitHub release"] --> Z["Zenodo archive:<br/>version DOI"]
```

uv reads and bumps the version in `pyproject.toml`, builds the distributions and uploads them (`uv publish`):[^uv]

```text
$ uv version
dna-engine 0.1.0
$ uv version --bump minor --dry-run
dna-engine 0.1.0 => 0.2.0
```

(uv 0.11.32; without `--dry-run` the file is rewritten.) The version lives only in `pyproject.toml`, and code reads it from the installed metadata ([[Python Packaging]]).

### Where users install it: PyPI or Bioconda

**PyPI** is the default index of Python packages, from which pip and uv install.[^pypug] **Bioconda** is a distribution of bioinformatics software built on the conda package manager: it packages tools whatever their language, and lets users create isolated environments with pinned versions, which supports reproducibility.[^bioconda] A pure-Python library goes to PyPI; a command-line tool meant for pipelines that combine it with non-Python programs is also worth a Bioconda recipe ([[Software Environment Management]]).

### Archive and cite: DOI and `CITATION.cff`

A Git tag can be moved or deleted with the repository. **Zenodo** archives each GitHub release once the repository is enabled, and mints a DOI for it: the first archived release receives a *version DOI* and a *concept DOI*, each later release its own version DOI, and the concept DOI stands for all versions.[^zenodo] A DOI name is a prefix (`10.` then a registrant code) and a suffix separated by a slash.[^doi]

A `CITATION.cff` at the repository root states how to cite the software; Zenodo uses it to describe archived software.[^zenodo] Schema 1.2.0 requires `cff-version`, `message`, `title` and `authors`.[^cff] An example (invented author, placeholder DOI):

```yaml
cff-version: 1.2.0
message: "If you use this software, please cite it as below."
title: "dna-engine: DNA sequence utilities"
type: software
authors:
  - family-names: "Doe"
    given-names: "Jane"
version: 0.2.0
date-released: 2026-12-21
doi: 10.5281/zenodo.0000000
license: MIT
repository-code: "https://github.com/Bioinformatics-PM/01-dna-engine"
```

```text
$ cffconvert --validate
Citation metadata are valid according to schema version 1.2.0.
```

Removing `message` makes validation fail with `'message' is a required property`, and `cffconvert -f bibtex` turns the file into a BibTeX entry (cffconvert 2.0.0). Choose the license before the first release ([[Software License]]).

## Advanced (L3)

### Deprecating instead of breaking

Users need time to adapt. Announce a removal in a minor release, keep the old behaviour working with a `DeprecationWarning` (a warning category meant for other Python developers, ignored by default unless triggered in `__main__`),[^warnings] list it under Deprecated, and remove it in the next major release:

```python
import warnings


def gc_content(seq: str, *, count_n: bool | None = None) -> float:
    if count_n is not None:
        warnings.warn(
            "count_n is deprecated and will be removed in 1.0.0; N is never counted",
            DeprecationWarning,
            stacklevel=2,
        )
    s = seq.upper()
    n = sum(s.count(b) for b in "ACGT")
    return (s.count("G") + s.count("C")) / n
```

A test with `pytest.warns(DeprecationWarning, match="removed in 1.0.0")` around `gc_content("GCAN", count_n=False)` passes, and running with `python -W error::DeprecationWarning` turns the warning into an error, which is how a downstream project finds every deprecated call before upgrading.

### Which DOI to cite

A methods section cites the **version DOI** of the release actually run, since the concept DOI resolves to the latest version, which may give other numbers;[^zenodo] the concept DOI is for statements about the software in general ("dna-engine is maintained at ..."). Tools whose results matter should print their version in their logs, so that the version can be recovered from an old analysis ([[Reproducibility]]). Maintenance across many releases (support policy, cadence, archiving) belongs to [[Research Software]].

## Mathematical representation

A version is a triple $v = (M, m, p) \in \mathbb{N}^3$. Precedence is the lexicographic order: $v < v'$ iff $M < M'$, or $M = M'$ and $m < m'$, or $M = M'$, $m = m'$ and $p < p'$; a pre-release of $v$ precedes $v$.[^semver] Under SemVer, a release $v'$ can replace a required $v$ without breaking callers iff $M' = M \ge 1$ and $v' \ge v$: the compatible set of $v = (1, 4, 2)$ is the interval $[1.4.2,\, 2.0.0)$. In 0.y.z nothing is promised; a common convention treats the minor number as the major one. The increments are maps on $\mathbb{N}^3$: $\mathrm{major}(M, m, p) = (M+1, 0, 0)$, $\mathrm{minor}(M, m, p) = (M, m+1, 0)$, $\mathrm{patch}(M, m, p) = (M, m, p+1)$, each strictly increasing in the order.

## Computational representation

Compare versions as tuples of integers, never as strings:

```python
def parse(version: str) -> tuple[int, int, int]:
    major, minor, patch = (int(x) for x in version.split("."))
    return major, minor, patch


def bump(version: str, kind: str) -> str:
    major, minor, patch = parse(version)
    if kind == "major":
        return f"{major + 1}.0.0"
    if kind == "minor":
        return f"{major}.{minor + 1}.0"
    if kind == "patch":
        return f"{major}.{minor}.{patch + 1}"
    raise ValueError(f"unknown kind: {kind}")


tags = ["1.10.0", "1.9.3", "1.2.10", "1.2.9"]
print(bump("1.4.2", "major"), bump("1.4.2", "minor"), bump("1.4.2", "patch"))
print(sorted(tags))
print(sorted(tags, key=parse))
```

```text
2.0.0 1.5.0 1.4.3
['1.10.0', '1.2.10', '1.2.9', '1.9.3']
['1.2.9', '1.2.10', '1.9.3', '1.10.0']
```

String sorting puts 1.10.0 first and 1.2.10 before 1.2.9; tuple sorting gives the release order. For real projects use `packaging.version.Version`, which also orders pre-, post- and development releases (above).

## Worked example

> [!example] Releasing dna-engine 0.2.0
> 1. **Decide the number.** The Unreleased section lists one Added and one Fixed entry, nothing Removed: a minor release, 0.1.0 to 0.2.0.
> 2. **Bump**: `uv version --bump minor` rewrites `pyproject.toml` (`0.1.0 => 0.2.0`).
> 3. **Changelog**: rename Unreleased to `[0.2.0] - 2026-12-21`, open a new empty Unreleased.
> 4. **Citation**: set `version: 0.2.0` and `date-released` in `CITATION.cff`; `cffconvert --validate` passes.
> 5. **Commit, tag `v0.2.0`, push**; CI is green on the tag ([[Continuous Integration]]).
> 6. **Build and publish**: `uv build`, then `uv publish` to PyPI.
> 7. **GitHub release** from the tag: Zenodo archives it and mints the version DOI; add the concept DOI to the README badge once, the version DOI to papers that used 0.2.0.

## Common misconceptions

> [!warning] "A fix can be pushed into the released version"
> A released version must not change;[^semver] a corrected build under the same number makes "version 0.2.0" mean two different programs. Release 0.2.1.

> [!warning] "The Git tag is the archive"
> Tags live in a repository that can be renamed, rewritten or deleted. The archived copy with a DOI is what a paper should point to.[^zenodo]

## Exercises

> [!question] Exercise 1 (L2)
> `align-lib` is at 2.3.1. Give the next version for each release taken alone: (a) a fix for an off-by-one in traceback coordinates; (b) a new `semiglobal` mode; (c) the default gap-open penalty changes from 10 to 11; (d) the deprecated `score_only` argument is removed.

> [!success]- Solution
> (a) 2.3.2 (Fixed; but announce it clearly, since coordinates in published outputs were wrong). (b) 2.4.0 (Added). (c) 3.0.0: a changed default changes alignments and scores for every caller who relied on it (Changed). (d) 3.0.0 (Removed).

> [!question] Exercise 2 (L2)
> Write the changelog entry for 0.3.0 of dna-engine, given these merged changes: canonical k-mers by default in `kmer_counts` (results change), a new `--threads` option, and a fix for a crash on empty input. Is 0.3.0 the right number?

> [!success]- Solution
> ```markdown
> ## [0.3.0] - (release date)
> ### Added
> - `--threads` option.
> ### Changed
> - `kmer_counts` returns canonical k-mers by default; counts differ from 0.2.x.
> ### Fixed
> - Crash on empty input.
> ```
>
> Yes: in 0.y.z a breaking change is allowed in a minor release.[^semver] After 1.0.0 the Changed entry would force 2.0.0.

> [!question] Exercise 3 (L2, Python)
> Write `is_compatible(installed, required)` returning whether `installed` can replace `required` under semantic versioning, treating 0.y.z as compatible only within the same minor version. Test it on (1.5.0, 1.4.2), (1.4.1, 1.4.2), (2.0.0, 1.4.2), (0.3.1, 0.3.0), (0.4.0, 0.3.0).

> [!success]- Solution
> ```python
> def is_compatible(installed: str, required: str) -> bool:
>     """True if `installed` can replace `required` under semantic versioning."""
>     i, r = parse(installed), parse(required)
>     if r[0] == 0:                       # 0.y.z: same minor only (a convention)
>         return i[:2] == r[:2] and i >= r
>     return i[0] == r[0] and i >= r
>
> for inst, req in [("1.5.0", "1.4.2"), ("1.4.1", "1.4.2"), ("2.0.0", "1.4.2"), ("0.3.1", "0.3.0"), ("0.4.0", "0.3.0")]:
>     print(inst, req, is_compatible(inst, req))
> ```
>
> Prints `True`, `False`, `False`, `True`, `False`: a lower patch lacks fixes the caller may need, a higher major may break it, and in 0.y.z a minor change may break.

> [!question] Exercise 4 (L3)
> Why does the Lab write pre-releases as `2.0.0rc1` rather than `2.0.0-rc.1`, and does the choice change the order of versions?

> [!success]- Solution
> Python tools use the PEP 440 scheme;[^pypug] they accept `2.0.0-rc.1` but normalize it to `2.0.0rc1` (checked above with `packaging`), so writing the normalized form keeps the tag, `pyproject.toml` and the uploaded file identical. The order is the same in both schemes: the release candidate precedes 2.0.0.

## Mastery checklist

- [ ] 1 Recognized: I can state what each part of MAJOR.MINOR.PATCH means and name the parts of a complete release.
- [ ] 2 Understood: I can explain why changed results are breaking changes, the role of 0.y.z, and the difference between a version DOI and a concept DOI.
- [ ] 3 Practiced: I can bump a version with uv, write a Keep a Changelog entry, and validate a `CITATION.cff`.
- [ ] 4 Applied: a Lab library ([[bio-core]] or [[01-dna-engine]]) has tagged releases on PyPI with a changelog, a Zenodo DOI and a citation file.
- [ ] 5 Explained: I can teach a deprecation policy, which DOI to cite, and how releases connect to reproducibility of published results.

## References

[^semver]: [[Semantic Versioning]], 2.0.0: summary (MAJOR, MINOR, PATCH increments) and specification items on immutability of released versions, major version zero, resetting minor and patch, and pre-release precedence.
[^irving]: [[Research Software Engineering with Python (Irving)]], publishing part: packaging and releasing Python code; chapters not verified.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], rule 3: archive the exact versions of all external programs used.
[^pypug]: [[Python Packaging User Guide]], specifications "Version specifiers" (version syntax and normalization, compatible release `~=`) and the role of PyPI as the default package index.
[^kac]: [[Keep a Changelog]], 1.1.0: the six types of changes and the Unreleased section.
[^uv]: [[uv]], project commands `uv version` (with `--bump`), `uv build` and `uv publish` (behaviour checked with uv 0.11.32).
[^bioconda]: [[Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences]], *Nature Methods* 15(7):475-476: Bioconda as a bioinformatics software distribution built on conda, with isolated environments and pinned versions for reproducibility.
[^zenodo]: [[Zenodo]], help on the GitHub integration (archiving releases, version and concept DOIs) and on `CITATION.cff`.
[^doi]: [[DOI Handbook]], section 2.2: DOI name syntax (prefix with directory indicator `10` and registrant code, slash, suffix).
[^cff]: [[Citation File Format]], schema 1.2.0: required keys `cff-version`, `message`, `title`, `authors`.
[^warnings]: [[Python Documentation]], 3.13, Library Reference, `warnings`: the `DeprecationWarning` category and its default filter.
