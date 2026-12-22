---
aliases:
  - RepeatMasker Open-4.0
  - Smit RepeatMasker
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: tool
tier: B
authors:
  - Arian F. A. Smit
  - Robert Hubley
  - Phil Green
institution:
year: 2026
edition: "version 4.2.6 (program manual `repeatmasker.help` and README, rmhubley/RepeatMasker GitHub repository)"
url: "https://www.repeatmasker.org"
access: free
---

# RepeatMasker

> [!abstract]
> The standard program for finding interspersed repeats and low-complexity DNA in genomic sequence, whose manual documents its search method, masking options and output formats.

## Why this source

RepeatMasker is the repeat annotator used by most genome projects and behind the repeat tracks of genome browsers. Its manual, written by its developers, is the primary description of how matches are scored and filtered, what each `.out` column means and which pitfalls masking creates for gene prediction.

## Coverage

Recommended citation: Smit AFA, Hubley R, Green P. "RepeatMasker" at http://www.repeatmasker.org. Source and manual: github.com/rmhubley/RepeatMasker.

| Part | Content | Vault notes |
|---|---|---|
| README | Purpose (interspersed repeats and low-complexity DNA), default masking with `N`, search engines (RMBlast, crossmatch, NHMMER, ABBLAST), libraries (Dfam through FamDB, RepBase under licence, user libraries), TRF dependency, open-source licence | [[Repeat Masking]] |
| Manual §0, §1 | Outputs (`.masked`, `.out`, `.tbl`); options `-nolow`, `-noint`, `-alu`, `-div`, `-cutoff` (default 225), `-xsmall` (lowercase), `-x` | [[Repeat Masking]] |
| Manual §2.3, §2.5, §2.6 | RepBase history; conservative cutoff scores (225, 300, 180); simple repeats (di- to pentameric, at least 20 bp) and low-complexity thresholds | [[Repeat Masking]], [[Low-Complexity Region]] |
| Manual §3.1, §3.3 | `.out` columns and interpretation of nested insertions with IDs; `.tbl` summary | [[Repeat Masking]], [[Transposable Element]] |
| Manual §4.4 | Use with gene prediction programs, primer design and assembly | [[Repeat Masking]], [[Gene Annotation]] |

## How to use it

- L2: read §0, §3.1 and §3.3 with [[Repeat Masking]], then run RepeatMasker on a small sequence and read your own `.out` file.
- L3: read §2.5, §2.6 and §4.4 before masking a genome for annotation.

## Caveats

- Tool documentation by its developers, not peer reviewed: tier B. It backs facts about the program, not general biology.
- Behaviour depends on the version, the search engine and the library (Dfam release, RepBase, custom); report all three. The manual's examples come from older library versions and their consensus coordinates need not match current ones.
- Verified in this pass: README and `repeatmasker.help` read directly in the rmhubley/RepeatMasker GitHub repository (December 2026), version number (4.2.6) and Dfam version (4.0) from `RepeatMaskerConfig.pm`; recommended citation and authors from the README.
