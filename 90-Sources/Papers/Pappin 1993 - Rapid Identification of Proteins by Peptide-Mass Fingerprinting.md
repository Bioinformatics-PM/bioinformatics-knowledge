---
aliases:
  - Pappin et al. 1993
  - MOWSE paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/chemistry
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Darryl J. C. Pappin
  - Peter Hojrup
  - Alan J. Bleasby
journal: Current Biology
year: 1993
url: "https://doi.org/10.1016/0960-9822(93)90195-t"
access: partial
---

# Pappin 1993 - Rapid Identification of Proteins by Peptide-Mass Fingerprinting

> [!abstract]
> A founding paper of peptide-mass fingerprinting: a protein is identified by comparing the measured masses of its proteolytic peptides with peptide masses computed from a sequence database, scored with the MOWSE program.

## Why this source

One of the founding papers of database-driven protein identification by mass spectrometry, and the origin of the MOWSE score, whose idea (a match counts more when the peptide mass is rare in the database) carried over into later search engines.

## Coverage

Citation: Pappin DJC, Hojrup P, Bleasby AJ. "Rapid identification of proteins by peptide-mass fingerprinting". *Current Biology* 3(6):327-332 (1993). PMID 15335725.

| Part | Content | Vault notes |
|---|---|---|
| Method | Identification of a protein from the masses of its proteolytic peptides, compared with a peptide-mass database derived from protein sequences (MOWSE, built at the SERC Daresbury Laboratory) | [[Peptide Mass Fingerprinting]] |
| Scoring | MOWSE takes the non-uniform distribution of peptide masses produced by enzymatic digestion into account instead of counting matches equally | [[Peptide Mass Fingerprinting]], [[Peptide-Spectrum Match]] |
| Result | Proteins uniquely identified from as few as three or four peptide masses against a database of more than 50,000 proteins; fingerprints can be as discriminating as linear sequence, with less time and less protein | [[Peptide Mass Fingerprinting]] |

## How to use it

- L2: read the abstract alongside [[Peptide Mass Fingerprinting]].
- L3: read the scoring section before [[Peptide-Spectrum Match]], to see the first frequency-weighted score.

## Caveats

- Verified in this pass (search-engine extracts of PubMed and of the Mascot "history of Mascot and Mowse" page): authors, title, journal, volume, issue, pages, year, PMID, DOI and the abstract's claims listed above. The full text was not read: cite at article level, and do not quote the exact MOWSE formula from this note.
- Several groups published database searches by peptide masses in 1993; this note covers only this paper.
- Access status not verified.
