---
aliases:
  - IMGT unique numbering
  - Lefranc 2003
tags:
  - type/source
  - domain/bioinformatics
  - domain/biology
  - level/L3
  - level/M1
kind: paper
tier: A
authors:
  - Marie-Paule Lefranc
  - Christelle Pommié
  - Manuel Ruiz
  - Véronique Giudicelli
  - et al.
journal: Developmental and Comparative Immunology
year: 2003
url: "https://pubmed.ncbi.nlm.nih.gov/12477501/"
access: free
---

# Lefranc 2003 - IMGT Unique Numbering for Immunoglobulin and T Cell Receptor Variable Domains and Ig Superfamily V-like Domains

> [!abstract]
> The paper that defined the IMGT unique numbering: one fixed set of positions for the variable domains of all antibodies and T cell receptors, of any chain and any jawed vertebrate, so that framework regions, CDRs and conserved residues always fall at the same numbers.

## Why this source

Antibody and T cell receptor sequences differ in the lengths of their hypervariable loops, so residue positions cannot be compared by counting from the start. A numbering scheme aligns them on a common frame. IMGT, the international ImMunoGeneTics information system, uses this scheme in its databases and tools, and repertoire and structure software implements it alongside older schemes. It is the primary reference for [[Antibody]] numbering in this vault.

## Coverage

Citation: Lefranc MP, Pommié C, Ruiz M, Giudicelli V, et al. "IMGT unique numbering for immunoglobulin and T cell receptor variable domains and Ig superfamily V-like domains". *Developmental and Comparative Immunology* 27(1):55-77 (2003). PMID 12477501. A PDF is distributed by IMGT.

| Part | Content | Vault notes |
|---|---|---|
| Scope | One numbering for immunoglobulin and T cell receptor variable regions and domains of all jawed vertebrates, extended to Ig superfamily V-like domains; applicable whatever the chain type or species | [[Antibody]], [[T Cell Receptor]] |
| Basis | High conservation of the variable-domain structure, structural data from X-ray crystallography and the characterization of the hypervariable loops | [[Protein Structure]], [[X-ray Crystallography]] |
| Regions | FR1-IMGT 1-26, CDR1-IMGT 27-38, FR2-IMGT 39-55, CDR2-IMGT 56-65, FR3-IMGT 66-104, CDR3-IMGT 105-117, FR4 from 118 | [[Antibody]], [[V(D)J Recombination]] |
| Conserved positions | 1st-CYS 23, CONSERVED-TRP 41, hydrophobic 89, 2nd-CYS 104, J-PHE or J-TRP 118 | [[Antibody]] |
| Gaps and insertions | Shorter CDR1 and CDR2 leave unoccupied positions at the top of the loops; extra positions (111.1, 112.1, ...) are added when CDR3 is longer than 13 residues | [[Immune Repertoire]] |

Cited in [[Antibody]].

## How to use it

- **L3**: learn the region boundaries and the five conserved positions, then number one antibody variable domain by hand.
- **M1**: before comparing CDRs across tools, check which numbering and which CDR definition each tool uses.

## Caveats

- Other numbering schemes (such as Kabat and Chothia) remain in use and define CDRs differently; results labeled "CDR" are not comparable across schemes without conversion.
- The full author list (abbreviated here) and the detailed gap-filling order inside each loop were not verified.
- Verified in this pass (web search): authors (first four), title, journal, volume, pages, PMID, scope and basis from the abstract, and the region boundaries, conserved positions, gap and insertion rules as given by IMGT's scientific chart pages and protocol chapters that reproduce the scheme.
