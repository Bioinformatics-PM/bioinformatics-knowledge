---
aliases:
  - Snakemake
  - Snakefile
  - Snakemake Rule
  - Workflow Snakemake
tags:
  - type/technique
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Workflow Management System]]"
  - "[[Bioinformatics Pipeline]]"
  - "[[Python Programming]]"
  - "[[Unix Shell]]"
  - "[[Job Scheduler]]"
related:
  - "[[Pipeline Configuration]]"
  - "[[Software Environment Management]]"
  - "[[Nextflow Workflow]]"
  - "[[High-Performance Computing]]"
  - "[[Container]]"
  - "[[Topological Sort]]"
  - "[[Pipeline Testing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]]"
  - "[[Mölder 2021 - Sustainable Data Analysis with Snakemake]]"
  - "[[Snakemake Documentation]]"
---

# Snakemake Workflow

> [!abstract]
> A Snakemake workflow is a file of rules, each saying which output files it makes from which inputs, with wildcards such as `{sample}` in the names; Snakemake fills the wildcards from the files you ask for, builds the job graph and runs it on your cores or, through a profile, on a cluster.

## Purpose

How do I write the step contracts of a [[Bioinformatics Pipeline]] so that an engine can plan, run, rerun and scale them? Snakemake answers with a readable Python-based language in which rules name input and output files with named wildcards, and the same workflow runs from a single-core workstation to a cluster without modification.[^koster] The modern tool emphasizes analyses that are reproducible, transparent and adaptable.[^molder]

## Why it matters

- It is one of the two most used workflow managers in bioinformatics, and the engine of Stage 2 of [[10-genomic-pipeline]].
- Rules are Python plus shell: sample sheets, conditions and helper functions are ordinary Python, so the learning cost after [[Python Programming]] is small.
- A dry run explains, job by job, **why** each job would run, which makes the rerun logic of a [[Workflow Management System]] visible and debuggable.

## Principle

- **Rule = contract.** `input`, `output`, `params`, `log`, `resources` and an action (`shell`, `script` or `run`) are the five contract items of a pipeline step written as code.
- **Wildcards are filled backward.** A rule with output `results/filtered/{sample}.fastq` is a template; Snakemake instantiates it when some requested file matches, with `sample` taken from that file name. Nothing is discovered by scanning the disk: the list of samples comes from your code, usually a sample sheet ([[Pipeline Configuration]]).
- **The first rule is the default target**, conventionally named `all` and listing the final outputs (`--force` acts on "the selected target or the first rule").[^smk]

## Protocol overview

```mermaid
flowchart LR
  A["write Snakefile<br/>+ config + sample sheet"] --> B["snakemake -n<br/>(dry run: plan + reasons)"]
  B --> C["snakemake --cores N<br/>(local run)"]
  C --> D["change data, params or code"]
  D --> B
  B --> E["snakemake --profile profiles/slurm<br/>(cluster run)"]
```

## Core (L2)

### A complete toy workflow

Invented data: two FASTQ files (`s1`: 3 reads of 10, 4 and 8 bases; `s2`: 2 reads of 7 and 4 bases), a sample sheet and a config file. The workflow filters short reads, counts reads per sample and gathers the counts. Run with Snakemake 9.27.2 (installed with pip) in a scratch directory.

```text
config/config.yaml      samples: config/samples.tsv
                        min_length: 6
config/samples.tsv      sample  fastq
                        s1      data/s1.fastq
                        s2      data/s2.fastq
```

`Snakefile`:

```snakemake
import csv

configfile: "config/config.yaml"

with open(config["samples"]) as fh:
    SAMPLES = {row["sample"]: row["fastq"] for row in csv.DictReader(fh, delimiter="\t")}


rule all:
    input:
        "results/summary.tsv",


rule filter_reads:
    input:
        lambda wildcards: SAMPLES[wildcards.sample],
    output:
        "results/filtered/{sample}.fastq",
    params:
        min_len=config["min_length"],
    log:
        "logs/filter_reads/{sample}.log",
    resources:
        mem_mb=500,
        runtime=10,
    script:
        "scripts/filter_reads.py"


rule count_reads:
    input:
        "results/filtered/{sample}.fastq",
    output:
        "results/counts/{sample}.tsv",
    shell:
        "printf '%s\\t%s\\n' {wildcards.sample} $(( $(wc -l < {input}) / 4 )) > {output}"


rule summary:
    input:
        expand("results/counts/{sample}.tsv", sample=SAMPLES),
    output:
        "results/summary.tsv",
    shell:
        "cat {input} > {output}"
```

Snakemake syntax is Python extended with rule declarations, so this block runs only under `snakemake`. Reading it:

- `configfile` loads YAML into the global `config` dictionary; the sample sheet is read with plain Python.[^smk]
- `filter_reads` gets its input from a **function of the wildcards**: the FASTQ path comes from the sheet, not from a naming convention.
- In `shell`, `{input}`, `{output}` and `{wildcards.sample}` are filled in by Snakemake; a literal brace or backslash must be doubled (`\\t`).
- `expand(pattern, sample=SAMPLES)` lists one file per sample (iterating a dict gives its keys); this is how an aggregation step names all its inputs.
- `script:` runs a Python file that receives a `snakemake` object: `scripts/filter_reads.py` reads `snakemake.input[0]` and `snakemake.params.min_len`, writes `snakemake.output[0]` and reports `kept 2 of 3 reads (min_len=6)` to `snakemake.log[0]`.

### Running locally

```text
$ snakemake -n
Job stats:
job             count
------------  -------
filter_reads        2
count_reads         2
summary             1
all                 1
total               6
$ snakemake --cores 2
...
6 of 6 steps (100%) done
$ cat results/summary.tsv logs/filter_reads/s1.log
s1	2
s2	1
kept 2 of 3 reads (min_len=6)
$ snakemake -n
Nothing to be done (all requested files are present and up to date).
```

(Header and per-job lines omitted.) The dry run also prints each planned job with its wildcards and a `reason`, and ends with "The order of jobs does not reflect the order of execution."

### Reruns, read from the dry run

```text
# min_length: 6 -> 8 in config/config.yaml
$ snakemake -n
rule filter_reads:
    reason: Params have changed since last execution: Union of exclusive params before and now across all output: before: 6 now: 8
total               6
# back to 6, then one read appended to data/s2.fastq
$ snakemake -n
rule filter_reads:
    reason: Updated input files: data/s2.fastq
    wildcards: sample=s2
rule count_reads:
    reason: Input files updated by another job: results/filtered/s2.fastq
rule summary:
    reason: Input files updated by another job: results/counts/s2.tsv
total               4
```

(Excerpts.) A parameter change reruns all 6 jobs although no file changed; a data change in one sample reruns only its branch, the summary and `all`. Overriding the value on the command line, `snakemake -n --config min_length=8`, plans the same 6 jobs without editing the file.[^smk]

### Running on a cluster

Cluster support comes from executor plugins: the SLURM plugin is used as `snakemake --executor slurm --default-resources --jobs N`, must be installed on the submitting machine and needs access to `sbatch`.[^smk-slurm] Settings live in a **profile**, a YAML file whose keys become command-line options:

```yaml
# profiles/slurm/config.yaml
executor: slurm
jobs: 50
default-resources:
  mem_mb: 1000
  runtime: 30
```

With snakemake-executor-plugin-slurm 2.8.0 installed, a dry run with this profile shows the resources each job would request:

```text
$ snakemake --profile profiles/slurm -n
rule filter_reads:
    resources: tmpdir=/tmp, disk_mb=1000, disk=1 GB, disk_mib=954, mem_mb=500, mem=500 MB, mem_mib=477, runtime=10
rule count_reads:
    resources: tmpdir=/tmp, disk_mb=1000, disk=1 GB, disk_mib=954, mem_mb=1000, mem=1 GB, mem_mib=954, runtime=30
```

(Excerpt; no cluster was available here, so nothing was submitted.) The rule's own `resources` override the profile defaults; the Snakefile did not change. Per-rule overrides without editing the workflow use `--set-resources`, and SLURM-specific values such as `slurm_partition` are resources too.[^smk-slurm] Memory and time requests follow the sizing rules of [[Job Scheduler#Sizing a request]].

## Data produced

| Path | Content |
|---|---|
| `results/…` | the outputs declared by rules (here 2 filtered FASTQ, 2 count files, 1 summary) |
| `logs/…` | per-job logs declared with `log:` |
| `.snakemake/` | the engine's state: `metadata/` (what the rerun triggers compare), `log/` (one log per run), `incomplete/` (markers of unfinished jobs), and directories for conda and container deployments |

Commit the Snakefile, scripts, config and sample sheet; never commit `results/`, `logs/` or `.snakemake/`.

## Analysis

- **Inspect the graph.** `snakemake --rulegraph` prints the rule graph in Graphviz DOT; for the toy workflow its edges are `filter_reads → count_reads → summary → all`. `--dag` prints the job graph, one node per job (for three samples: 3 filter, 3 count, `summary`, `all`).
- **Read reasons before running.** Every unexpected rerun has a `reason` line; fix its cause instead of deleting files by hand.
- **Check the logs** of failed jobs in `logs/` and the error block Snakemake prints (rule, wildcards, message) ([[Workflow Management System#Worked example]]).

## Mathematical representation

- An output pattern $o$ with wildcards $w_1, \dots, w_k$ defines a partial function $\mathrm{match}_o$ from file names to assignments $\sigma : \{w_i\} \to \text{strings}$, with $o(\sigma) = f$.
- `expand` with lists $V_1, \dots, V_k$ produces $\{o(\sigma) : \sigma \in V_1 \times \dots \times V_k\}$, the Cartesian product, $\prod_i |V_i|$ file names.
- **Ambiguity**: a file $f$ is ambiguous if two rules have $\mathrm{match}_{o_r}(f)$ defined; Snakemake checks for ambiguous rules unless told to pick the first one (`--allow-ambiguity`).[^smk]
- **Job count** of the toy workflow for $n$ samples: $J(n) = 2n + 2$ (filter and count per sample, plus `summary` and `all`): $J(2) = 6$ and $J(3) = 8$, as in the dry runs here and in the failure example.

## Computational representation

Snakemake's `expand` and wildcard matching can be modelled with `itertools` and regular expressions (a model, not Snakemake's implementation; `expand` of Snakemake 9.27.2 returned the same two lists):

```python
import itertools
import re


def expand(pattern: str, **values: list[str]) -> list[str]:
    """Fill a pattern with every combination of the given wildcard values."""
    keys = list(values)
    return [pattern.format(**dict(zip(keys, combo)))
            for combo in itertools.product(*(values[k] for k in keys))]


def match(pattern: str, path: str) -> dict[str, str] | None:
    """Wildcard values that make `pattern` equal to `path`, or None."""
    regex = re.sub(r"\\\{(\w+)\\\}", r"(?P<\1>.+)", re.escape(pattern))
    m = re.fullmatch(regex, path)
    return m.groupdict() if m else None


def n_jobs(n_samples: int) -> int:
    """filter_reads and count_reads per sample, plus summary and all."""
    return 2 * n_samples + 2


print(expand("results/counts/{sample}.tsv", sample=["s1", "s2"]))
print(expand("results/{sample}.{ext}", sample=["s1", "s2"], ext=["bam", "bai"]))
print(match("results/filtered/{sample}.fastq", "results/filtered/s2.fastq"))
print(match("results/filtered/{sample}.fastq", "results/counts/s2.tsv"))
print(n_jobs(2), n_jobs(3))
```

```text
['results/counts/s1.tsv', 'results/counts/s2.tsv']
['results/s1.bam', 'results/s1.bai', 'results/s2.bam', 'results/s2.bai']
{'sample': 's2'}
None
6 8
```

## Worked example

> [!example] Adding a per-sample statistic
> Goal: also compute the GC content of the filtered reads of each sample and put it in the summary.
> 1. **Contract.** Input `results/filtered/{sample}.fastq`, output `results/gc/{sample}.tsv`, no parameter.
> 2. **Rule.**
> ```text
> rule gc_content:
>     input:
>         "results/filtered/{sample}.fastq",
>     output:
>         "results/gc/{sample}.tsv",
>     script:
>         "scripts/gc_content.py"
> ```
> 3. **Connect it.** Add `expand("results/gc/{sample}.tsv", sample=SAMPLES)` to the inputs of `summary` (and its action). Nothing else: no order to specify, `gc_content` will run after `filter_reads` because it needs its output.
> 4. **Predict, then check with `snakemake -n`.** On the existing results: $n$ `gc_content` jobs plus `summary` and `all` (their set of inputs changed), so $n + 2 = 4$ for two samples; filter and count stay up to date.

## Limitations and biases

> [!warning] Where Snakemake's model strains
> - **Everything is a file.** Steps that communicate through a database or produce an unpredictable number of files need directory outputs or a graph re-evaluated during the run.
> - **Python runs at every invocation.** Code at the top of the Snakefile (reading the sheet) runs at every invocation, dry runs included; keep it fast and free of side effects.
> - **Shared file system.** Runs print "Assuming unrestricted shared filesystem usage"; cluster jobs must see the same files as the submitting node, and slow file systems need `--latency-wait` (wait for outputs to appear, default 5 s).[^smk]
> - **Very large graphs** (hundreds of thousands of jobs) make planning slow; group work into fewer, larger jobs.

## Common misconceptions

> [!warning] "Touching an input forces a rerun"
> In Snakemake 9.27.2, `touch data/s2.fastq` gave "Nothing to be done": an input newer than the output counts as updated only if its checksum also differs from the recorded one, and checksums are computed for files under `--max-checksum-file-size` (default 1 MB).[^smk] Editing the file's content triggered the rerun. To recompute on purpose, use `--forcerun filter_reads` (`-R`).[^smk]

> [!warning] "Rules run in the order they are written"
> Order in the file only decides the default target (the first rule). Execution order is derived from inputs and outputs; the dry run itself warns that its listing "does not reflect the order of execution".

> [!warning] "Wildcards find my files like `*.fastq`"
> Wildcards are filled from requested targets, backward. If `rule all` does not request a sample's output, that sample is never processed. Sample lists belong in a sheet or config ([[Pipeline Configuration]]), not in the file system's current content.

## History and variants

- **2012:** the application note introduces the Python-based language with named wildcards and cluster scaling.[^koster]
- **2021:** the F1000Research overview frames Snakemake around sustainable analyses; its second version expanded the sections on scheduling and workflow modules.[^molder]
- **Executor plugins:** cluster and cloud backends are separate plugins (SLURM above); pages using `--cluster` describe older releases.[^smk-slurm]

## Advanced (L3)

- **Software per rule.** A rule can name a conda environment file (`conda:` directive), used when Snakemake runs with `--software-deployment-method conda` (or `--use-conda`); `apptainer` and `env-modules` are the other deployment methods.[^smk] Combined with locked environment files, each step has pinned tools ([[Software Environment Management]], [[Pipeline Containerization]]).
- **Profiles as the portability layer.** The Snakefile describes *what*; a profile per site describes *where* (executor, job limits, default resources, partitions). Moving to a new cluster means writing a profile, not editing rules.
- **Testing.** Small invented inputs and expected outputs, run in CI with a dry run and a real run, catch broken wildcards and missing inputs early ([[Pipeline Testing]]).

## Exercises

> [!question] Exercise 1 (L2)
> How many jobs does the toy workflow plan from scratch for 10 samples? And after the GC rule of the worked example is added?

> [!success]- Solution
> $J(10) = 2 \cdot 10 + 2 = 22$. With `gc_content`: $3 \cdot 10 + 2 = 32$.

> [!question] Exercise 2 (L2, Python)
> With `match`, find which rules can produce `results/s1.bam` and `results/s1.sorted.bam` if rule `map` outputs `results/{sample}.bam` and rule `sort` outputs `results/{sample}.sorted.bam`. Then match `{sample}.fastq` against `results/filtered/s2.fastq`. What do you conclude?

> [!success]- Solution
> ```python
> OUTPUTS = {"map": "results/{sample}.bam", "sort": "results/{sample}.sorted.bam"}
>
>
> def producers(path: str) -> dict[str, dict]:
>     return {rule: wc for rule, pat in OUTPUTS.items() if (wc := match(pat, path)) is not None}
>
>
> print(producers("results/s1.bam"))
> print(producers("results/s1.sorted.bam"))
> print(match("{sample}.fastq", "results/filtered/s2.fastq"))
> ```
> ```text
> {'map': {'sample': 's1'}}
> {'map': {'sample': 's1.sorted'}, 'sort': {'sample': 's1'}}
> {'sample': 'results/filtered/s2'}
> ```
> `results/s1.sorted.bam` matches both rules (with `sample = s1.sorted` for `map`): an ambiguity, which Snakemake reports unless told otherwise. A wildcard can also swallow dots and slashes. Fixes: distinct directories per rule (`mapped/`, `sorted/`) or constraints on wildcard values.

> [!question] Exercise 3 (L3)
> Write a profile for a cluster where jobs go to partition `short` by default, at most 100 run at once, and default memory is 2 GB; then say how `filter_reads` alone could get 4 GB without editing the Snakefile.

> [!success]- Solution
> ```yaml
> executor: slurm
> jobs: 100
> default-resources:
>   mem_mb: 2000
>   slurm_partition: "short"
> ```
> On the command line (or under `set-resources:` in the profile), `--set-resources filter_reads:mem_mb=4000` overrides that rule's request.[^smk-slurm] The rule's own `resources` would otherwise win over the defaults, as the dry run above showed.

> [!question] Exercise 4 (L3)
> A colleague replaced a buggy `scripts/filter_reads.py` with a fixed version and wants all filtered files regenerated. Which rerun trigger should notice, and what command forces it if in doubt?

> [!success]- Solution
> The `code` trigger, part of the default set `code input mtime params software-env`, covers changes to a rule's code;[^smk] a dry run shows whether it was detected (look for a `reason` line about code). If in doubt, `snakemake --forcerun filter_reads --cores N` reruns that rule for all samples and, through the `input` trigger, everything downstream.

## Mastery checklist

- [ ] 1 Recognized: I can read a Snakefile and name each rule's contract items.
- [ ] 2 Understood: I can explain how wildcards are filled backward from targets and what each dry-run reason means.
- [ ] 3 Practiced: I wrote and ran a multi-rule workflow with a sample sheet, config, logs and an aggregation step.
- [ ] 4 Applied: [[10-genomic-pipeline]] runs with Snakemake locally and on a cluster through a profile, with per-rule environments.
- [ ] 5 Explained: I can teach rerun triggers, ambiguity and profiles, and when Snakemake's file model is the wrong fit.

## References

[^koster]: [[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]], *Bioinformatics* 28(19):2520-2522.
[^molder]: [[Mölder 2021 - Sustainable Data Analysis with Snakemake]], *F1000Research* 10:33 (versions 1 and 2).
[^smk]: [[Snakemake Documentation]], command line interface, checked against `snakemake --help` of version 9.27.2 (`--config`, `--configfile`, `--force`, `--forcerun`, `--allow-ambiguity`, `--latency-wait`, `--max-checksum-file-size`, `--rerun-triggers`, `--software-deployment-method`, `--use-conda`); checksum rule read in the 9.27.2 source. All terminal outputs above from runs in December 2026.
[^smk-slurm]: [[Snakemake Documentation]], plugin catalog, executor "slurm" (plugin 2.8.0).
