---
aliases:
  - ScanProsite
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
kind: database
tier: A
authors: []
institution: SIB Swiss Institute of Bioinformatics
year:
edition:
url: "https://prosite.expasy.org"
access: free
---

# PROSITE

> [!abstract]
> The SIB database of protein domains, families and functional sites, described by patterns (a regular-expression-like syntax) and profiles, with the ScanProsite tool to search them.

## Why this source

The classic, curated example of protein motifs written as patterns. Each entry pairs a pattern with documentation of the biology and of its limits, which makes it the reference for motif syntax in [[Sequence Motif]] and [[State Machine]].

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Pattern syntax (user manual, ScanProsite documentation) | `x` for any amino acid, `[ST]` for a set of allowed residues, `{P}` for excluded residues, `-` between positions | [[Sequence Motif]], [[Regular Expression]], [[State Machine]] |
| Entry PS00001 (ASN_GLYCOSYLATION) | N-glycosylation site, pattern `N-{P}-[ST]-{P}`; a proline between Asn and Ser/Thr inhibits glycosylation; a match does not prove the site is glycosylated | [[Sequence Motif]], [[Post-Translational Modification]] |
| Profiles and ProRules | Weighted descriptions of domains and annotation rules | [[Profile Hidden Markov Model]] |

## How to use it

- L2: read the pattern syntax in the user manual, then open PS00001 and its documentation page (PDOC00001).
- L3: scan a protein with ScanProsite and compare pattern hits with the documented false-positive caveats.

## Caveats

- Patterns with high probability of occurrence, like PS00001, match many sites that are not functional: read each entry's documentation.
- Distributed by SIB under a Creative Commons Attribution-NonCommercial-NoDerivatives license.
- Verified in this pass: the `x`, `[ ]` and `-` syntax in the ScanProsite documentation, the PS00001 entry and its documentation; the `{ }` exclusion syntax was confirmed through the PS00001 pattern itself.
