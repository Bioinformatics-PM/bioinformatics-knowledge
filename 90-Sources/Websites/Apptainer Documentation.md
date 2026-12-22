---
aliases:
  - Apptainer User Guide
  - Singularity documentation
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - Apptainer contributors
institution: Apptainer project
year:
edition:
url: "https://apptainer.org/docs/user/latest/"
access: free
---

# Apptainer Documentation

> [!abstract]
> The official user guide of Apptainer, the container system formerly called Singularity, used on most HPC clusters.

## Why this source

It is the reference for the definition-file syntax and the commands (`build`, `pull`, `exec`, `run`) that a bioinformatician uses on a cluster, maintained by the developers and versioned per release.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Definition Files | Header (`Bootstrap`, `From`) and optional `%` sections such as `%post` (build-time commands), `%environment` (runtime variables) and `%runscript` (default action of `apptainer run`) | [[Container]] |
| Environment and Metadata | How container environment variables are set at build time and run time | [[Container]], [[Process (Computing)]] |
| Building and running | Building SIF images, pulling from Docker registries, executing commands | [[Container]], [[High-Performance Computing]] |

## How to use it

- L2: read the definition files page, then convert one Dockerfile of a Lab project into a definition file.
- Use the guide version that matches `apptainer --version` on your cluster.

## Caveats

- One guide per release (1.0 to 1.5 seen in this pass); the older Singularity 3.x user guides are hosted on the same site.
- Verified in this pass: site, versioned user guides, the definition-file structure and the roles of `%post`, `%environment` and `%runscript`.
