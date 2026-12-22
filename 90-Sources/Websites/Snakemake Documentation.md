---
aliases:
  - Snakemake docs
  - Snakemake plugin catalog
tags:
  - type/source
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - Johannes Köster
  - Snakemake contributors
institution: Snakemake project
year:
edition:
url: "https://snakemake.readthedocs.io/"
access: free
---

# Snakemake Documentation

> [!abstract]
> The official documentation of the Snakemake workflow manager, with its command-line reference and the catalog of executor plugins for clusters and clouds.

## Why this source

The papers ([[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]], [[Mölder 2021 - Sustainable Data Analysis with Snakemake]]) explain the design; the documentation is the reference for exact syntax and options of the release you run, maintained by the developers.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Command line interface | `--dry-run`, `--cores`, `--keep-going` (continue with independent jobs after a runtime failure), `--forcerun`, `--rerun-incomplete`; `--rerun-triggers` with default `code input mtime params software-env`; `--max-checksum-file-size` (default 1 MB); `--config` and `--configfile` to set or overwrite the global `config` dictionary; `--profile` (each YAML key becomes the matching option, e.g. `executor: slurm` → `--executor slurm`); `--software-deployment-method` (`conda`, `apptainer`, `env-modules`) | [[Snakemake Workflow]], [[Workflow Management System]], [[Pipeline Configuration]] |
| Plugin catalog, executor "slurm" | Usage `snakemake --executor slurm --default-resources --jobs N`; the plugin must be installed and `sbatch` reachable on the submitting machine; standard resources are mapped to SLURM options; per-rule overrides with `--set-resources`; SLURM-specific resources such as `slurm_partition`; settings usually kept in a profile, command-line flags override profile values | [[Snakemake Workflow]], [[Job Scheduler]] |

## How to use it

- L2: follow the tutorial, then keep the CLI page open; read `snakemake --help` of your installed version, which reproduces it.
- L3: read the executor plugin page of your cluster's scheduler before the first cluster run.

## Caveats

- Snakemake 8 moved cluster support into executor plugins; pages and tutorials using `--cluster` describe older releases.
- Verified in this pass: the CLI options above against `snakemake --help` of Snakemake 9.27.2, and the SLURM plugin page (web search, plugin 2.8.0 installed); other pages were not checked.
