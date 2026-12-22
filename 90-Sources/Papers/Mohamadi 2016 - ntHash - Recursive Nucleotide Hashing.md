---
aliases:
  - ntHash
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L3
  - level/M1
kind: paper
tier: S
authors:
  - Hamid Mohamadi
  - Justin Chu
  - Benjamin P. Vandervalk
  - Inanc Birol
journal: Bioinformatics
year: 2016
url: "https://doi.org/10.1093/bioinformatics/btw397"
access: free
---

# Mohamadi 2016 - ntHash - Recursive Nucleotide Hashing

> [!abstract]
> The paper that introduced ntHash, a hash function for DNA and RNA sequences that computes the hash values of consecutive k-mers recursively (a rolling hash), faster than general-purpose hash functions in that setting.

## Why this source

A short applications note that turns the textbook rolling hash into a tool tuned for nucleotide sequences, used where every k-mer of large read sets or genomes must be hashed (k-mer counting, Bloom filters).

## Coverage

Citation: Mohamadi H, Chu J, Vandervalk BP, Birol I. "ntHash: recursive nucleotide hashing". *Bioinformatics* 32(22):3492-3494 (2016). doi:10.1093/bioinformatics/btw397. PubMed 27423894; free at PMC5181554.

| Part | Content | Vault notes |
|---|---|---|
| Problem | Hashing every k-mer of DNA or RNA sequences | [[Rolling Hash]], [[K-mer]] |
| Method | Recursive computation of the hash of each k-mer from the hash of the previous one | [[Rolling Hash]] |
| Evaluation | Faster than the alternatives tested when hashing adjacent k-mers of a sequence | [[Rolling Hash]] |

## How to use it

- L3 or M1: after [[Rolling Hash]], read the method section and compare its recursive update with the polynomial and cyclic rolling hashes of the note.

## Caveats

- Verified in this pass: authors, title, journal, volume, issue, pages, DOI, PubMed and PMC identifiers, and the abstract's claims (recursive hashing of consecutive k-mers; speed advantage for adjacent k-mers).
- The details of its seed tables and of its strand-independent (canonical) mode were not verified here; read them in the full text before relying on them.
