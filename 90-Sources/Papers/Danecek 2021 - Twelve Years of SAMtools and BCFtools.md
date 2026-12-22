---
aliases:
  - SAMtools and BCFtools paper
  - bcftools norm
tags:
  - type/source
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Petr Danecek
  - James K. Bonfield
  - Jennifer Liddle
  - John Marshall
  - Valeriu Ohan
  - Martin O. Pollard
  - Andrew Whitwham
  - Thomas Keane
  - Shane A. McCarthy
  - Robert M. Davies
  - Heng Li
journal: GigaScience
year: 2021
url: "https://doi.org/10.1093/gigascience/giab008"
access: free
---

# Danecek 2021 - Twelve Years of SAMtools and BCFtools

> [!abstract]
> The reference paper for the SAMtools and BCFtools suites, which describes their history, design and main commands; with the bcftools manual it is the citation for `bcftools norm`.

## Why this source

BCFtools is the standard command-line toolkit for VCF and BCF files, and `bcftools norm` is the most common way to normalize, split and join variant records before comparing or annotating them. The paper is the citable description of the suite; the manual documents the exact behaviour of each option.

## Coverage

Citation: Danecek P, Bonfield JK, Liddle J, Marshall J, Ohan V, Pollard MO, Whitwham A, Keane T, McCarthy SA, Davies RM, Li H. "Twelve years of SAMtools and BCFtools". *GigaScience* 10(2):giab008 (2021). doi:10.1093/gigascience/giab008. Free at PMC7931819. Manual: samtools.github.io/bcftools (source `doc/bcftools.txt` in the samtools/bcftools repository).

| Part | Content | Vault notes |
|---|---|---|
| Paper | History and scope of SAMtools and BCFtools, MIT licence, wide use (over a million Bioconda installs) | [[Variant Calling]], [[VCF Format]] |
| Manual, `bcftools norm` | Left-alignment and normalization with `-f`; REF checks (`-c`); duplicate removal (`-d`); split and join of multiallelic records (`-m`, `--multi-overlaps`); atomization of MNVs (`-a`, `--atom-overlaps`); deatomization (`-A`, not a lossless inverse); HGVS 3' rule with `-g`; `--no-realign`, `--old-rec-tag` | [[Variant Normalization]] |

## How to use it

- L2: read the `norm` section of the manual with [[Variant Normalization]] and run `bcftools norm -f ref.fa -m -both` on a small VCF.
- L3: compare atomized and deatomized output on phased and unphased genotypes.

## Caveats

- Options change between releases; the manual read here is the development branch (December 2026). Report the bcftools version used.
- Verified in this pass: bibliographic details, licence and installation figure of the paper (web search), and the `norm` section of the manual read directly in the repository.
