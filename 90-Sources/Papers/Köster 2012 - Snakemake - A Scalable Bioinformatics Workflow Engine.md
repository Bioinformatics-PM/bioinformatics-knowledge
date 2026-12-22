---
aliases:
  - Snakemake paper
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: paper
tier: A
authors:
  - Johannes Köster
  - Sven Rahmann
journal: Bioinformatics
year: 2012
url: "https://doi.org/10.1093/bioinformatics/bts480"
access: paid
---

# Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine

> [!abstract]
> The application note introducing Snakemake, a workflow engine whose rules, written in a Python-based language, describe how output files are made from input files.

## Why this source

The primary reference for one of the two most used workflow managers in bioinformatics. It is short and shows the rule-based, file-driven style of workflow definition that turns a pipeline into a dependency graph.

## Coverage

Citation: Köster J, Rahmann S. *Bioinformatics* 28(19):2520-2522 (2012). doi:10.1093/bioinformatics/bts480.

| Part | Content | Vault notes |
|---|---|---|
| Language | Readable Python-based workflow definition language; rules with named wildcards in input and output file names | [[Workflow Management System]], [[Snakemake Workflow]] |
| Execution | The same workflow runs from a single-core workstation to a compute cluster without modification | [[Workflow Management System]], [[Directed Acyclic Graph]] |

## How to use it

- L2: read with [[Directed Acyclic Graph]] to see why steps linked by files form an acyclic dependency graph.
- L3: pair with the current Snakemake documentation, since the tool has changed much since 2012.

## Caveats

- 2012 description; later versions added many features. A companion paper in the German Conference on Bioinformatics 2012 proceedings ("Building and Documenting Workflows with Python-Based Snakemake") gives more detail.
- Only abstract-level content was verified in this pass; open-access status not verified.
