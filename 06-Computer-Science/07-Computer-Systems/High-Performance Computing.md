---
aliases:
  - HPC
  - HPC Cluster
  - Computing Cluster
  - Login Node
  - Compute Node
  - Environment Modules
  - Calcul haute performance
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Unix Shell]]"
  - "[[File System]]"
  - "[[Process (Computing)]]"
  - "[[Secure Shell]]"
  - "[[Parallel Computing]]"
related:
  - "[[Job Scheduler]]"
  - "[[Container]]"
  - "[[Cloud Computing]]"
  - "[[Memory Hierarchy]]"
  - "[[Virtual Memory]]"
  - "[[Parallel File System]]"
  - "[[Message Passing Interface]]"
  - "[[GPU Computing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[HPC Carpentry - Introduction to High-Performance Computing]]"
  - "[[Yoo 2003 - SLURM - Simple Linux Utility for Resource Management]]"
  - "[[Slurm Documentation]]"
  - "[[Kurtzer 2017 - Singularity - Scientific Containers for Mobility of Compute]]"
---

# High-Performance Computing

> [!abstract]
> A high-performance computing cluster is many ordinary servers (nodes) joined by a fast network and shared storage: you log in to a shared login node, load software, and ask a scheduler to run your work on compute nodes, which is how a bioinformatician analyzes hundreds of samples at once without owning the hardware.

## Definition

**High-performance computing (HPC)**, in daily bioinformatics practice, means using a **cluster**: a set of computers called **nodes**, each with its own cores, memory and local disk, connected by a high-speed network (the **interconnect**) and sharing file systems. Users connect to **login nodes**; computations run on **compute nodes**, which a **scheduler** (resource manager) allocates to jobs from a queue.[^hpcwhy][^hpcexplore][^yoo]

## Why it matters

- **Scale.** Mapping and variant calling for hundreds of genomes, or assembling one large genome, need more cores, memory and disk than a laptop has, for days.[^hpcwhy] Independent samples run side by side on different nodes ([[Parallel Computing]]).
- **Special hardware.** High-memory nodes for assemblers and large indexes, GPU nodes for deep learning or basecalling ([[GPU Computing]]).
- **Data next to compute.** Sequencing data are written to the cluster's shared storage; analyzing them in place avoids moving terabytes ([[File System]], [[Secure Shell]]).
- **Shared resource.** The machine is shared by hundreds of users: how you use the login node, the queue and the storage affects everyone, and your own throughput.[^hpcresp]
- [[10-genomic-pipeline]] is designed to run one step per sample as cluster jobs ([[Job Scheduler]]).

## Core (L2)

### Anatomy of a cluster

![[hpc-cluster-architecture.svg]]

| Part | What it is for | What not to do there |
|---|---|---|
| Login node | connect by SSH, edit, compile, transfer, submit jobs | run analyses: it is shared by all users |
| Compute node | run jobs allocated by the scheduler | log in directly without an allocation |
| Interconnect | fast network between nodes (and to storage) | assume it makes nodes share memory |
| Home, project, scratch | storage tiers with different size, speed and backup ([[File System]]) | keep the only copy of results on scratch |
| Scheduler | queue of jobs, priorities, limits, accounting | bypass it with `ssh node05 ./run.sh &` |

The components are the HPC Carpentry lesson's;[^hpcwhy][^hpcexplore] the scheduler's role (allocating nodes, starting and monitoring jobs, managing the queue) is what Slurm was designed for.[^yoo]

**Nodes are separate computers.** Each compute node runs its own operating system with its own memory. A single ordinary process, however many threads it starts, runs on one node and sees only that node's cores and RAM ([[Concurrency]]); using several nodes for one computation requires a program written for distributed memory ([[Message Passing Interface]]). For most bioinformatics, the cluster's power comes from running many independent jobs at once.

### Exploring the resources

On a login node, a few commands describe the machine you are on and the cluster behind it:[^hpcexplore]

```bash
nproc            # cores available to you here
free -g          # memory in GB
df -h ~ /scratch # space on the file systems you will write to
sinfo            # Slurm: partitions, node counts and states
```

On the machine used to write this note (a 4-core sandbox, not a cluster), `nproc` printed `4` and `free -g` a total of 15 GB; `sinfo` is not available outside a Slurm cluster. A login node is often a node like the others, so these numbers say nothing about the compute nodes: ask the scheduler (`sinfo`, `scontrol show node`) or read the center's documentation.[^slurm]

### Software: environment modules

Clusters install many versions of each tool side by side and let each user choose with **environment modules**: `module avail` lists them, `module load samtools/<version>` activates one, `module list` shows what is loaded, `module unload` and `module purge` remove them. Loading a module changes environment variables of your shell, chiefly `PATH`.[^hpcmod] The mechanism by hand, with two fake versions in a scratch directory (shown as `/tmp/mod`):

```bash
SW=$PWD/sw
load() { export PATH="$SW/$1/bin:$PATH"; }
unload() { PATH=$(printf '%s' "$PATH" | tr ':' '\n' | grep -v "^$SW/$1/bin$" | paste -sd:); export PATH; }
command -v samtools; samtools --version | head -1
load samtools/1.17; samtools; echo "PATH starts with: ${PATH%%:*}"
unload samtools/1.17; load samtools/1.21; samtools; command -v samtools
```

```text
/usr/bin/samtools
samtools 1.19.2
samtools 1.17 (fake stand-in)
PATH starts with: /tmp/mod/sw/samtools/1.17/bin
samtools 1.21 (fake stand-in)
/tmp/mod/sw/samtools/1.21/bin/samtools
```

Before any "load", the system's own samtools 1.19.2 answered; after it, the first directory on `PATH` wins ([[Unix Shell]], [[Process (Computing)]]). Two consequences: a job inherits whatever your login shell had loaded unless the script starts with `module purge` and loads exactly what it needs; and the log of a job should record `module list` and `samtools --version`. When the center lacks a tool or version, run it from a [[Container]]: Apptainer was built for exactly this situation on shared clusters.[^kurtzer]

### Using a shared machine responsibly

The HPC Carpentry lesson's rules for shared resources:[^hpcresp]

1. **The login node is for light work.** Check with `top` or `ps ux` what you are running there; stop runaway processes with `kill`. Heavy work goes through the scheduler ([[Job Scheduler]]).
2. **Request what you need.** Cores and memory you reserve but do not use are idle for everyone (see Advanced).
3. **Test small first.** Run one sample, measure, then launch two hundred.
4. **Move data in bundles.** Archive many small files with `tar` before transferring them ([[Secure Shell]]).
5. **Back up what matters.** Scratch is not backed up; results that cannot be regenerated belong on backed-up storage.

## Advanced (L3)

### Packing jobs onto nodes

A node with $C$ cores and $M$ GB of memory can hold only as many identical jobs as both resources allow. A mapping job that asks for 8 cores and 64 GB on a 48-core, 192 GB node leaves 24 cores idle: memory, not cores, decides. Over-asking memory "to be safe" is therefore not free: it halves throughput in the worked example below, and it blocks other users' jobs. The fix is measurement: run a pilot, read the peak memory the scheduler recorded, and ask for that plus a margin ([[Job Scheduler]], [[Virtual Memory]]).

### What the interconnect and the storage are for

Tightly coupled programs (MPI phylogenetics or assembly codes) exchange messages between nodes at every step, so their speed depends on interconnect latency and bandwidth ([[Message Passing Interface]], [[Memory Hierarchy]]). Per-sample bioinformatics jobs barely talk to each other; their bottleneck is the shared storage, which every node reads at once. Shared cluster file systems handle few large files far better than millions of small ones ([[Parallel File System]]): one FASTQ per sample, not one file per read, and temporary files on node-local disk or scratch.

### Cluster or cloud

A cluster is a fixed, shared, usually free-at-point-of-use resource with a queue; a cloud gives you machines on demand, billed by use ([[Cloud Computing]]). The same containers and workflow definitions can target both, which is why pipelines keep them portable.[^kurtzer]

## Mathematical representation

Let a node have $C$ cores and $M$ GB of memory, and a job request $c$ cores and $m$ GB. The number of jobs per node is

$$k = \min\left(\left\lfloor \frac{C}{c} \right\rfloor, \left\lfloor \frac{M}{m} \right\rfloor\right),$$

with idle cores $C - kc$ and idle memory $M - km$. With $n$ nodes, at most $S = kn$ jobs run at once; a per-user limit of $U$ cores lowers it to $S = \min(kn, \lfloor U/c \rfloor)$. For $N$ independent jobs of walltime $t$, they run in $\lceil N/S \rceil$ waves, so the **makespan** (time to finish all) is

$$T = \left\lceil \frac{N}{S} \right\rceil t,$$

ignoring queue waiting. The reservation they cost is $N c t$ **core-hours** (cores times hours reserved), the unit in which many allocations are counted. If a job's walltime with $c$ cores is $t(c)$, more cores per job shorten $t$ but, for imperfectly parallel tools ([[Parallel Computing]]), raise $c\,t(c)$, and they lower the number of simultaneous jobs.

> [!tip] In plain words
> A node is full as soon as its cores or its memory run out. With 64 cores and 256 GB, jobs of 8 cores and 60 GB fit 8 times by cores but 4 times by memory: 4 jobs, and half the cores stay idle.
>
> Group the jobs into waves of $S$, round up because an incomplete wave takes as long as a full one, and multiply by the time of one job. With 100 jobs, 30 at a time, 2 hours each: 4 waves, 8 hours.

## Computational representation

```python
import math


def jobs_per_node(node_cores: int, node_mem_gb: float, job_cores: int, job_mem_gb: float) -> int:
    """Identical jobs that fit on one node: cores and memory both limit."""
    return min(node_cores // job_cores, int(node_mem_gb // job_mem_gb))


def plan(n_jobs, nodes, node, job, hours_per_job, core_cap=None):
    """Makespan of n_jobs independent jobs in waves, and the core-hours they reserve."""
    per_node = jobs_per_node(*node, *job)
    slots = per_node * nodes
    if core_cap is not None:                      # e.g. a per-user limit on cores in use
        slots = min(slots, core_cap // job[0])
    waves = math.ceil(n_jobs / slots)
    return {"per_node": per_node, "idle_cores_per_node": node[0] - per_node * job[0],
            "slots": slots, "makespan_h": round(waves * hours_per_job, 1),
            "core_hours": round(n_jobs * job[0] * hours_per_job)}


node = (48, 192)                                  # invented node: 48 cores, 192 GB
for job in [(8, 16), (8, 64)]:                    # (cores, GB) asked per mapping job
    print(job, plan(n_jobs=96, nodes=4, node=node, job=job, hours_per_job=2.0))
```

Output:

```text
(8, 16) {'per_node': 6, 'idle_cores_per_node': 0, 'slots': 24, 'makespan_h': 8.0, 'core_hours': 1536}
(8, 64) {'per_node': 3, 'idle_cores_per_node': 24, 'slots': 12, 'makespan_h': 16.0, 'core_hours': 1536}
```

## Worked example

> [!example] Planning 96 mapping jobs on four nodes (invented cluster and timings)
> A project has 96 samples. A pilot on one sample took 2 h with 8 cores and peaked at 12 GB of memory. The group may use four nodes of 48 cores and 192 GB.
>
> 1. **Request.** 8 cores and 16 GB (peak 12 GB plus a margin). Per node: $\min(\lfloor 48/8 \rfloor, \lfloor 192/16 \rfloor) = \min(6, 12) = 6$ jobs; 24 at once on four nodes.
> 2. **Makespan.** $\lceil 96/24 \rceil = 4$ waves of 2 h: about 8 h of computing, plus queue time.
> 3. **The cautious request.** 8 cores and 64 GB "in case": $\min(6, 3) = 3$ jobs per node, 24 cores idle per node, 12 at once, 8 waves: 16 h for the same 1,536 core-hours of reservation.
> 4. **Software and storage.** The job script starts with `module purge`, loads the pinned aligner (or uses a SIF image), reads FASTQ from project storage, writes temporary files to scratch, and copies the final BAM back to project storage.
> 5. **Submission.** 96 jobs from one script, indexed by sample: a job array ([[Job Scheduler]]).

## Common misconceptions

> [!warning] "The login node is the cluster"
> It is a shared entry point. A multi-threaded aligner run there slows down, or even freezes, the sessions of the other logged-in users.[^hpcresp] Submit it as a job.

> [!warning] "A cluster is one big computer"
> Each node has its own memory. A program that needs 1.5 TB of RAM in one process cannot use ten 192 GB nodes; it needs a high-memory node, a distributed-memory implementation, or a different algorithm.

> [!warning] "More cores always make my analysis faster"
> Only if the tool is parallel, and with diminishing returns ([[Parallel Computing]]). A single-threaded script given 32 cores reserves 31 idle cores; for many samples, more jobs with fewer cores each usually finish sooner.

> [!warning] "The tool version is whatever `module load` says"
> Only if nothing else is on `PATH` before it: above, the system's samtools 1.19.2 ran until a module was loaded. Record `command -v` and `--version` in job logs.

## Exercises

> [!question] Exercise 1 (L2)
> For each action, say whether it belongs on the login node or in a job: editing a script; compressing 40 FASTQ files with `gzip`; `module avail`; building a BWA index of a 3 Gb genome; `tar` of 10,000 small result files before download; `sbatch run.sh`.

> [!success]- Solution
> Login node: editing, `module avail`, `sbatch`, and (briefly) small housekeeping. Job: compressing 40 FASTQ files and building the BWA index, both long, CPU- and I/O-heavy. The `tar` of 10,000 small files is recommended before a transfer;[^hpcresp] it is light enough for the login node if the files are small, otherwise run it as a short job. The criterion is load and duration, not the command's name.

> [!question] Exercise 2 (L2)
> A colleague's job script runs `samtools sort` without loading any module, and it works on the login node but fails on compute nodes with `samtools: command not found`. Explain, and write the first lines of a robust job script.

> [!success]- Solution
> On the login node, `samtools` was found through `PATH`: a copy installed on the login node only, or a module loaded in the interactive shell. Compute nodes may lack that copy, and the job's environment depends on what happened to be loaded when it was submitted (Slurm passes the submitting shell's environment by default).[^slurm] A job script should set its own environment:
> ```bash
> #!/usr/bin/env bash
> set -euo pipefail
> module purge
> module load samtools/<version>
> command -v samtools; samtools --version | head -1   # recorded in the job log
> ```
> `set -euo pipefail` makes the job fail at the first error ([[Shell Script]]).

> [!question] Exercise 3 (L2, Python)
> With `jobs_per_node`, how many jobs requesting 6 cores and 40 GB fit on a 64-core, 256 GB node? Which resource binds, and what request would use the node fully if the tool really needs 30 GB?

> [!success]- Solution
> $\min(\lfloor 64/6 \rfloor, \lfloor 256/40 \rfloor) = \min(10, 6) = 6$: memory binds, leaving $64 - 36 = 28$ cores idle. With 30 GB: $\min(10, 8) = 8$ jobs, still memory-bound. The node holds 10 jobs only if each needs at most 25.6 GB. Asking for fewer cores does not help ($\min(16, 8) = 8$ with 4 cores and 30 GB): memory is the real constraint, so measure peak memory and ask for it with a small margin.

> [!question] Exercise 4 (L3, Python)
> 200 samples; a user may hold at most 100 cores at once on ten 48-core, 192 GB nodes. Option A: 4 cores, 16 GB, 2.5 h per sample. Option B: 16 cores, 48 GB, 0.9 h per sample. Compare makespan and core-hours with `plan`, and explain.

> [!success]- Solution
> ```python
> for job, hours in [((4, 16), 2.5), ((16, 48), 0.9)]:
>     print(job, plan(n_jobs=200, nodes=10, node=node, job=job, hours_per_job=hours, core_cap=100))
> # (4, 16) {'per_node': 12, 'idle_cores_per_node': 0, 'slots': 25, 'makespan_h': 20.0, 'core_hours': 2000}
> # (16, 48) {'per_node': 3, 'idle_cores_per_node': 0, 'slots': 6, 'makespan_h': 30.6, 'core_hours': 2880}
> ```
> The per-user cap binds in both cases (25 versus 6 simultaneous jobs). Option B is faster per sample but its speed-up from 4 to 16 cores is only $2.5/0.9 \approx 2.8$ for 4 times the cores, so it costs 44 % more core-hours and, with only 6 slots, finishes 10 h later. For many independent samples, prefer the request with the best core-hours per sample ([[Parallel Computing]]).

> [!question] Exercise 5 (L3)
> A de novo assembly needs about 1 TB of RAM in one process; the cluster has 200 nodes of 192 GB and two nodes of 2 TB. Discuss the options and what each costs.

> [!success]- Solution
> The 200 standard nodes are useless for this single process: memory is not pooled across nodes. Options: (1) request one of the two high-memory nodes, accepting a long queue because they are scarce and in demand; (2) reduce the memory need (k-mer filtering, a memory-efficient assembler, subsampling coverage) so it fits 192 GB; (3) use an assembler written for distributed memory over the interconnect ([[Message Passing Interface]]); (4) rent a large-memory machine for a few days ([[Cloud Computing]]). Relying on swap is not an option: paging to disk makes such a job orders of magnitude slower ([[Virtual Memory]], [[Memory Hierarchy]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the parts of a cluster (login and compute nodes, interconnect, storage tiers, scheduler, modules).
- [ ] 2 Understood: I can explain why nodes do not share memory, what a module load changes, and why the login node is off-limits for analyses.
- [ ] 3 Practiced: I can explore a cluster's resources, load and record software versions, and compute packing, makespan and core-hours for a batch of jobs.
- [ ] 4 Applied: I run [[10-genomic-pipeline]] on a real cluster with measured requests, pinned software and data on the right storage tier.
- [ ] 5 Explained: I can teach when a cluster, a high-memory node, MPI or the cloud is the right tool, and the etiquette of a shared machine.

## References

[^hpcwhy]: [[HPC Carpentry - Introduction to High-Performance Computing]], episode "Why use a cluster?".
[^hpcexplore]: [[HPC Carpentry - Introduction to High-Performance Computing]], episode "Exploring remote resources" (nodes, cores, memory, storage).
[^hpcmod]: [[HPC Carpentry - Introduction to High-Performance Computing]], episode "Accessing software via modules".
[^hpcresp]: [[HPC Carpentry - Introduction to High-Performance Computing]], episode "Using shared resources responsibly" (login node etiquette, `top` and `ps ux`, archiving files before transfer).
[^yoo]: [[Yoo 2003 - SLURM - Simple Linux Utility for Resource Management]], in *Job Scheduling Strategies for Parallel Processing*, LNCS 2862 (role and design of a cluster resource manager).
[^slurm]: [[Slurm Documentation]], man pages of `sinfo`, `scontrol` and `sbatch` (environment propagation).
[^kurtzer]: [[Kurtzer 2017 - Singularity - Scientific Containers for Mobility of Compute]], *PLoS ONE* 12(5):e0177459.
