---
aliases:
  - Daylight manual
  - Daylight SMILES, SMARTS and SMIRKS theory
tags:
  - type/source
  - domain/chemistry
  - domain/bioinformatics
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - Daylight Chemical Information Systems, Inc.
institution: Daylight Chemical Information Systems
year: 2011
edition: "Daylight Version 4.9 (08/01/11)"
url: "https://www.daylight.com/dayhtml/doc/theory/index.html"
access: free
---

# Daylight Theory Manual

> [!abstract]
> The reference manual of the company that created SMILES: how molecules and reactions are represented in a computer, the SMILES line notation, the SMARTS pattern language and the SMIRKS reaction-transform language.

## Why this source

SMILES was introduced by David Weininger ([[Weininger 1988 - SMILES, a Chemical Language and Information System]]) and developed by Daylight, which also defined the extensions that cheminformatics toolkits still follow: **reaction SMILES** (molecules grouped as reactants, agents and products), **atom maps** that link each reactant atom to its product atom, **SMARTS** for substructure patterns and **SMIRKS** for generic reaction rules. For plain molecules, the open [[OpenSMILES Specification]] is the community standard; for reactions and patterns, this manual is the original definition.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Ch. 2 "Molecules and Reactions in A Computer" | A molecule as a graph of atoms and bonds; a reaction as a set of molecules with roles | [[Molecular Representation]], [[Graph]] |
| Ch. 3 "SMILES - A Simplified Chemical Language" | SMILES specification rules, isomeric SMILES, conventions, reaction atom maps | [[Skeletal Formula]], [[Nucleophilic Addition]] |
| Ch. 4 SMARTS | Pattern language for substructure search | [[Functional Group]], [[Carbonyl Group]] |
| Ch. 5 "SMIRKS - A Reaction Transform Language" | Generic transformations written as reactant and product patterns | [[Nucleophilic Acyl Substitution]] |

Reaction SMILES, as described in Daylight's documentation: the reactant, agent and product molecules are separated by the "greater-than" symbol, `reactants>agents>products`; any of the three groups may be empty, so `>>` is legal; atom maps are numbers written in bracket atoms (`[CH3:1]`) whose values have no meaning beyond pairing atoms on the two sides; atoms of agents are not mapped; a mapped hydrogen must be written explicitly.

## How to use it

- L2: read the reaction section of ch. 3 after the basic SMILES rules ([[Skeletal Formula]]), then write the reactions of a metabolic pathway as atom-mapped reaction SMILES.
- L3: ch. 4 (SMARTS) for substructure search and ch. 5 (SMIRKS) for reaction rules, the basis of template-based reaction prediction.

## Caveats

- Daylight is a commercial vendor; the manual is free to read online. Version 4.9 is dated 08/01/11 on the HTML edition.
- The chapter titles of ch. 2, 3 and 5 and the list of ch. 3 subsections were verified; the reaction-SMILES rules above were verified on Daylight's documentation pages but not quoted from a numbered section, and the exact title of ch. 4 was not checked.
- Toolkits (RDKit, Open Babel, CDK) follow these conventions with small differences, for example in how they treat unmapped atoms; test strings across tools.
