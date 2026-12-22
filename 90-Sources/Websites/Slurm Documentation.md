---
aliases:
  - Slurm Workload Manager documentation
  - SchedMD documentation
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - SchedMD
institution: SchedMD
year:
edition:
url: "https://slurm.schedmd.com/documentation.html"
access: free
---

# Slurm Documentation

> [!abstract]
> The official documentation of the Slurm workload manager: command manual pages (`sbatch`, `squeue`, `sacct`, `scancel`, `sinfo`) and guides to features such as job arrays and job states.

## Why this source

It is the authoritative reference for every option a bioinformatician writes in an `#SBATCH` line, maintained by the developers. University cluster pages summarize it, often with local defaults; this is the text they derive from.

## Coverage

| Part | Content | Vault notes |
|---|---|---|
| Job Array Support | `--array` ranges and steps, `%` limit on simultaneously running tasks, `SLURM_ARRAY_TASK_ID`, `%A` and `%a` in output file names, index range limited by `MaxArraySize` | [[Job Scheduler]] |
| Job State Codes | PENDING, RUNNING, COMPLETING, COMPLETED, FAILED, TIMEOUT, OUT_OF_MEMORY, CANCELLED and others | [[Job Scheduler]] |
| Man pages | `sbatch` options (cores, memory, time limit), `squeue`, `sacct` accounting fields, `scancel`, `sinfo` | [[Job Scheduler]], [[High-Performance Computing]] |

## How to use it

- L2: read the job array page and the `sbatch` man page while writing your first array job.
- Check the documentation version against `sbatch --version` on your cluster, and your center's pages for local defaults and limits.

## Caveats

- Versioned with Slurm releases; older clusters may lack recent options.
- Sites configure partitions, limits and defaults differently: the documentation says what an option means, not what your cluster allows.
- Verified in this pass: the job array page (the `0-15%4` example, `SLURM_ARRAY_TASK_ID`, minimum index 0, `%A` and `%a`) and the job state codes page (including TIMEOUT and OUT_OF_MEMORY). Man-page details were not re-checked line by line.
