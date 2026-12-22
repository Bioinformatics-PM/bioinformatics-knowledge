---
aliases:
  - ChimeraX
  - Pettersen 2021
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: tool
tier: A
authors:
  - Eric F. Pettersen
  - Thomas D. Goddard
  - Conrad C. Huang
  - Elaine C. Meng
  - Gregory S. Couch
  - Tristan I. Croll
  - John H. Morris
  - Thomas E. Ferrin
institution: University of California, San Francisco (Resource for Biocomputing, Visualization, and Informatics)
year: 2021
url: "https://www.rbvi.ucsf.edu/chimerax/"
access: free
---

# UCSF ChimeraX

> [!abstract]
> A molecular visualization program from UCSF, the successor of UCSF Chimera, driven by a mouse interface and a documented command language: the reference viewer used in [[Molecular Visualization]].

## Why this source

ChimeraX is free for noncommercial use, runs on Windows, Linux and macOS, and ships with full user documentation, so every step of a structure inspection can be written as a command and replayed. Its key publication is a peer-reviewed paper by the development team.

## Coverage

Key publication: Pettersen EF, Goddard TD, Huang CC, Meng EC, Couch GS, Croll TI, Morris JH, Ferrin TE. "UCSF ChimeraX: Structure visualization for researchers, educators, and developers". *Protein Science* 30(1):70-82 (2021). doi:10.1002/pro.3943. PubMed 32881101, PMC7737788. The abstract presents ChimeraX as the successor of UCSF Chimera from the Resource for Biocomputing, Visualization, and Informatics (RBVI); version 1.0 does not have all the tools of Chimera but adds new capabilities and improves visualization, usability and performance.

| Part | Content | Vault notes |
|---|---|---|
| Key publication | Scope, history (successor of Chimera), availability and licensing | [[Molecular Visualization]] |
| User Guide, command index | `hbonds` (hydrogen bonds from atom types and geometric criteria), `clashes` and `contacts` (interatomic clashes or contacts), `interfaces` (chain-chain network from interface surface areas) | [[Molecular Visualization]], [[Hydrogen Bond]] |
| User Guide, atom specification | Specifiers such as `:EST` (residue name), `@C*` (atom names), zones such as `:<5` (residues within 5 Å), and the built-in `ligand` and `protein` classes used with `restrict` | [[Molecular Visualization]] |

Cited in [[Molecular Visualization]].

## How to use it

- L2: open a PDB entry, then type the commands of [[Molecular Visualization]] one by one and read what each changes; save them as a command file.
- L3: measure contacts and hydrogen bonds around a ligand with `hbonds` and `contacts`, and compare with your own distance computations.

## Caveats

- Free for noncommercial use only; check the licence for other uses.
- Verified in this pass (web search): the paper's metadata and abstract; the command-index entries above; the usage examples `hbonds ligand restrict protein reveal true`, `show :EST :<5` and `contacts ... restrict both distance 3.8`, seen in tutorials that quote the guide. The User Guide pages could not be opened directly (host not reachable from the writing environment); default thresholds of `contacts` and `hbonds` are therefore not cited.
