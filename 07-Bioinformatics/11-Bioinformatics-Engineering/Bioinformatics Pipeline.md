---
aliases:
  - Analysis Pipeline
  - Bioinformatics Workflow
  - Pipeline Step
  - Chaîne de traitement bioinformatique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Unix Shell]]"
  - "[[Shell Script]]"
  - "[[Read Quality Control]]"
  - "[[Read Trimming]]"
  - "[[Read Mapping]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Reproducibility]]"
related:
  - "[[Software Environment Management]]"
  - "[[Graphical Workflow Platform]]"
  - "[[Workflow Management System]]"
  - "[[Snakemake Workflow]]"
  - "[[Pipeline Configuration]]"
  - "[[Layered Architecture]]"
  - "[[Data Provenance]]"
  - "[[Computational Reproducibility]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Wratten 2021 - Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers]]"
  - "[[Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences]]"
  - "[[Mölder 2021 - Sustainable Data Analysis with Snakemake]]"
  - "[[Roy 2018 - Standards and Guidelines for Validating Next-Generation Sequencing Bioinformatics Pipelines]]"
---

# Bioinformatics Pipeline

> [!abstract]
> A bioinformatics pipeline is an analysis cut into steps, each one a tool run that turns declared input files into declared output files with recorded parameters and a pinned tool version, so that anyone can see, rerun and change exactly how a result was produced.

## Definition

A **bioinformatics pipeline** is a set of computational **steps** whose files connect them: each step runs one tool (at a given version, with given parameters) on input files and writes output files, and the outputs of some steps are the inputs of others, from raw data to final results. This vault uses an operational definition: a step is fully specified by its **contract**, the five items *inputs, outputs, parameters, tool version, resources*. The contract turns the reproducibility rules of Sandve et al. into structure: keep track of how every result was produced, avoid manual data manipulation, archive exact versions of external programs, and version-control your scripts.[^sandve] Pipelines with these properties are what workflow managers execute, scale and share.[^wratten]

## Why it matters

- A sequencing analysis chains many tools ([[Read Quality Control]], [[Read Trimming]], [[Read Mapping]], [[Variant Calling]]), each with options. A methods section that names the tools but not versions, parameters and reference files cannot be rerun.
- Explicit inputs and outputs are what let a [[Workflow Management System]] compute the order of steps, run independent ones in parallel and rerun only what a change affects.
- Separating the four ingredients of a step leads to the rest of this syllabus: the tool version goes in an environment ([[Software Environment Management]]), the parameters and sample lists in configuration ([[Pipeline Configuration]]), the ordering in an engine ([[Snakemake Workflow]], [[Graphical Workflow Platform]]).
- [[10-genomic-pipeline]] is designed this way from its first commit: every output in `results/` is traceable to one step contract.

## Core (L2)

### The step contract

| Item | Question it answers | Example (step `trim`, invented pipeline) |
|---|---|---|
| Inputs | Which files does it read? | `reads.fastq.gz` |
| Outputs | Which files does it write, and only those? | `trimmed.fastq.gz` |
| Parameters | Which options change the result? | minimum read length 30 |
| Tool version | Which program, exactly? | `fastp=0.24.3` |
| Resources | What does it need to run (threads, memory, time)? | 4 threads, 2 GB |

Resources change how fast a step runs, not what it computes (if the tool is deterministic); the other four determine the output. Two rules make the contract trustworthy:

- **Nothing outside the contract.** A step that reads a file it does not declare (a hard-coded path, a file from a previous run) or edits data by hand breaks traceability; Sandve's rule 2 is to avoid manual data manipulation steps.[^sandve]
- **Each file has one producer.** If two steps write `aln.bam`, the result depends on which ran last.

### From steps to a graph

```mermaid
flowchart LR
  R[(reads.fastq.gz)] --> qc --> report
  R --> trim -- trimmed.fastq.gz --> align
  F[(ref.fa)] --> index -- ref.fa.bwt --> align
  F --> align
  align -- aln.sam --> sort -- aln.bam --> variants[call]
  F --> variants
  variants -- calls.vcf.gz --> report
```

*Invented variant-calling pipeline: raw data in cylinders, steps as boxes, each edge labelled with the file it carries.*

Because files link the steps, the pipeline is a [[Directed Acyclic Graph]]: any [[Topological Sort|topological order]] is a valid serial order, and steps not connected by a path (here `qc`, `trim` and `index`) can run at the same time. Drawing this graph before writing any code is the first design act; it exposes missing inputs (does `align` declare the index?) and merged steps that should be separate.

### Choosing the granularity

A step should be one tool run whose output is worth keeping, checking or reusing. Too coarse (one step "map and call") and a parameter change in calling reruns the mapping; too fine (one step per shell command) and the graph drowns in bookkeeping. Intermediate files are not clutter: Sandve's rule 5 asks to record intermediate results, when possible in standardized formats,[^sandve] which is what [[SAM Format|SAM/BAM]] and [[VCF Format|VCF]] files between steps provide.

### A shell script is a pipeline with hidden structure

```bash
set -euo pipefail
fastp -i reads.fastq.gz -o trimmed.fastq.gz --length_required 30
bwa index ref.fa
bwa mem ref.fa trimmed.fastq.gz > aln.sam
samtools sort -o aln.bam aln.sam
```

The order is right, but it is written by hand; nothing says that line 3 needs lines 1 and 2, so the script cannot skip what is up to date, cannot parallelize, and after a failure in line 4 it reruns everything ([[Shell Script]]). The versions of `fastp`, `bwa` and `samtools` are whatever the machine has. Declaring the contracts is what turns it into a pipeline an engine can manage.

## Advanced (L3)

- **Sustainability, not only reproducibility.** Mölder et al. argue that a reproducible analysis is not enough: it must also be transparent (readable by others) and adaptable (modifiable for new data and questions).[^molder] Explicit contracts serve all three; [[Pipeline Configuration]] serves adaptability.
- **The pipeline has a version.** A result depends on the code of the steps, the environment that pins their tools,[^gruning] the reference data and the configuration. A pipeline release therefore names four things: a commit ([[Version Control]]), a lock file ([[Software Environment Management]]), reference versions ([[Reference Data Management]]) and a config ([[Software Release]]).
- **Clinical pipelines are validated systems.** For clinical NGS, the AMP and CAP recommendations ask each laboratory to validate its own pipeline, to document it according to accreditation standards and to preserve sample identity through every step.[^roy] Validation is performed on the whole chain of contracts, so a change to any step's tool or parameters is a change to the validated system ([[Clinical Pipeline Validation]]).
- **Layers.** Tool invocations (wrappers), step definitions, orchestration and configuration are separate layers ([[Layered Architecture]]): a new aligner replaces one wrapper, a new project replaces one config, and neither touches the engine.

## Mathematical representation

- A pipeline is $P = (S, F, \mathrm{in}, \mathrm{out}, \theta, \tau)$: a finite set of steps $S$, files $F$, maps $\mathrm{in}, \mathrm{out} : S \to 2^F$, parameters $\theta_s$ and tool versions $\tau_s$ for each $s \in S$.
- **Single producer:** $\mathrm{out}(s) \cap \mathrm{out}(t) = \varnothing$ for $s \ne t$. **Raw data:** $R = F \setminus \bigcup_s \mathrm{out}(s)$. **Closure:** $\mathrm{in}(s) \subseteq R \cup \bigcup_t \mathrm{out}(t)$ for all $s$.
- **Dependency graph:** $E = \{(s, t) : \mathrm{out}(s) \cap \mathrm{in}(t) \neq \varnothing\}$; $(S, E)$ must be acyclic.
- **Determinism assumption:** the content of $\mathrm{out}(s)$ is $f_{\tau_s}(\text{content of } \mathrm{in}(s), \theta_s)$. Under it, equal raw data, parameters and versions give equal results; nondeterministic tools (random seeds, thread-dependent order) violate it and must fix a seed or be compared with tolerance.
- **Fingerprint:** with a hash $H$, set $h(f) = H(\text{content})$ for $f \in R$, $h(s) = H(\tau_s, \theta_s, (h(f))_{f \in \mathrm{in}(s)})$ and $h(f) = h(s)$ for $f \in \mathrm{out}(s)$. Changing $\tau_s$, $\theta_s$ or an input of $s$ changes $h(s)$ and, through the recursion, the fingerprint of every descendant of $s$ in $(S, E)$ and of no other step. This is the set an engine must rerun (Exercise 5).

## Computational representation

A step contract is a small record, and checking a pipeline is a few set operations; `graphlib` (standard library) gives a topological order.

```python
from dataclasses import dataclass, field
from graphlib import TopologicalSorter


@dataclass
class Step:
    name: str
    tool: str                      # "name=version"; a bare name is not pinned
    inputs: tuple[str, ...]
    outputs: tuple[str, ...]
    params: dict = field(default_factory=dict)


def check(steps: list[Step], raw: set[str]) -> dict[str, set[str]]:
    """Validate the step contracts; return step -> steps it depends on."""
    producer: dict[str, str] = {}
    for s in steps:
        if "=" not in s.tool:
            print(f"warning: {s.name}: tool version not pinned ({s.tool})")
        for f in s.outputs:
            if f in producer or f in raw:
                raise ValueError(f"{f} written by {producer.get(f, 'raw data')} and {s.name}")
            producer[f] = s.name
    deps = {}
    for s in steps:
        missing = [f for f in s.inputs if f not in producer and f not in raw]
        if missing:
            raise ValueError(f"{s.name}: no step produces {missing}")
        deps[s.name] = {producer[f] for f in s.inputs if f in producer}
    return deps


RAW = {"reads.fastq.gz", "ref.fa"}  # invented pipeline, illustrative versions
PIPELINE = [
    Step("qc", "fastqc=0.12.1", ("reads.fastq.gz",), ("qc/reads_fastqc.html",)),
    Step("trim", "fastp=0.24.3", ("reads.fastq.gz",), ("trimmed.fastq.gz",),
         {"length_required": 30}),
    Step("index", "bwa", ("ref.fa",), ("ref.fa.bwt",)),
    Step("align", "bwa=0.7.18", ("trimmed.fastq.gz", "ref.fa", "ref.fa.bwt"), ("aln.sam",)),
    Step("sort", "samtools=1.21", ("aln.sam",), ("aln.bam",)),
    Step("call", "bcftools=1.21", ("aln.bam", "ref.fa"), ("calls.vcf.gz",), {"min_MQ": 20}),
    Step("report", "multiqc=1.25", ("qc/reads_fastqc.html", "calls.vcf.gz"), ("report.html",)),
]
deps = check(PIPELINE, RAW)
print(deps["align"] == {"trim", "index"}, sorted(deps["report"]))
print(list(TopologicalSorter(deps).static_order()))
```

```text
warning: index: tool version not pinned (bwa)
True ['call', 'qc']
['qc', 'trim', 'index', 'align', 'sort', 'call', 'report']
```

The checker caught the unpinned `index` step, which the shell script above would have run silently. In real engines the contract is written in the workflow language (a Snakemake rule, a Nextflow process, a Galaxy tool form) and the same checks happen when the job graph is built.

## Worked example

> [!example] From a methods sentence to step contracts
> Invented methods sentence: "Reads were quality-trimmed, aligned to the human reference with BWA, and variants were called with bcftools."
> 1. **List the steps and their files.** trim (reads → trimmed reads), index (reference → index), align (trimmed reads + reference + index → SAM), sort (SAM → BAM), call (BAM + reference → VCF). The sentence hides two steps (index, sort).
> 2. **Fill the contract table and mark the gaps.**
>
> | Step | Tool version | Parameters | Gap in the sentence |
> |---|---|---|---|
> | trim | ? | quality threshold, minimum length, adapters | tool not even named |
> | index | BWA ? | none | version |
> | align | BWA ? | algorithm (`mem`?), read group | version, mode |
> | call | bcftools ? | minimum mapping and base quality, ploidy | version, all parameters |
>
> 3. **Name the raw data.** Which reads (accession, checksum) and which "human reference" (build, patch, with or without alternate contigs)? A different reference changes every coordinate in the VCF.
> 4. **Result.** Five contracts with about a dozen recorded values replace one sentence; this table is exactly what [[Pipeline Configuration]] and an environment file will hold.

## Common misconceptions

> [!warning] "A pipeline is a script that runs from start to finish"
> A script fixes one order and hides why it is valid. A pipeline declares dependencies, so the order is derived, independent steps run in parallel, and after a change or a failure only affected steps rerun ([[Workflow Management System]]).

> [!warning] "Naming the tool and its version is enough"
> A tool links libraries that are versions too. The same environment file resolved `samtools 1.21` with `htslib 1.24` on `linux-64` and with `htslib 1.21` on `osx-arm64` ([[Software Environment Management#Worked example]]). Record the full resolved environment, not only the top-level tool.

> [!warning] "Default parameters do not need recording"
> A default is a parameter whose value you did not choose; it can differ between versions of a tool. Record the effective values used, or at least the version that defines them.

> [!warning] "Intermediate files are clutter to delete"
> They are the checkpoints that let you inspect a step, resume after a failure and avoid recomputing upstream steps; keeping them in standard formats is a reproducibility rule.[^sandve] Delete them deliberately (an engine can mark files as temporary), not by default.

## Exercises

> [!question] Exercise 1 (L2)
> In the invented pipeline, step `align` reads `ref.fa.bwt`. What could go wrong if that input were not declared, with the steps run in parallel?

> [!success]- Solution
> Without that input, nothing orders `index` before `align`: both depend only on raw files, so a parallel executor may start `align` while the index is missing or half-written. BWA would fail or, worse, read an old index from a previous run. Every file a step reads must be in its contract.

> [!question] Exercise 2 (L2)
> A colleague's step table: `filter` reads `calls.vcf.gz` and writes `calls.vcf.gz`; `annotate` reads `filtered.vcf` and writes `annotated.vcf`; `stats` reads `annotated.vcf` and writes `filtered.vcf`. Find the two structural errors.

> [!success]- Solution
> (1) `filter` overwrites its own input: `calls.vcf.gz` has two producers (`call` and `filter`), and rerunning `filter` would filter already-filtered data. Write `filtered.vcf.gz` instead. (2) `annotate` → `stats` → `annotate` is a cycle through `filtered.vcf` and `annotated.vcf`: no step can start. The single-producer rule and acyclicity are the two invariants of the Mathematical representation.

> [!question] Exercise 3 (L2, Python)
> Replace `report` by a step that reads `qc/summary.txt` and run `check`. Which error do you get, and what are the two possible fixes?

> [!success]- Solution
> ```python
> broken = PIPELINE[:-1] + [Step("report", "multiqc=1.25", ("qc/summary.txt",), ("report.html",))]
> try:
>     check(broken, RAW)
> except ValueError as err:
>     print("error:", err)
> ```
> ```text
> warning: index: tool version not pinned (bwa)
> error: report: no step produces ['qc/summary.txt']
> ```
> Either add a step that produces `qc/summary.txt` (from the FastQC report), or declare it as raw data if it truly comes from outside the pipeline, in which case it needs a recorded origin like any raw file.

> [!question] Exercise 4 (L3, Python)
> Write `downstream(deps, changed)` returning the steps whose outputs become stale when the steps in `changed` change. Apply it to a new trimming threshold, then to a new reference genome.

> [!success]- Solution
> ```python
> def downstream(deps: dict[str, set[str]], changed: set[str]) -> set[str]:
>     """Steps whose outputs are stale once the steps in `changed` change."""
>     children = {s: set() for s in deps}
>     for s, parents in deps.items():
>         for p in parents:
>             children[p].add(s)
>     stale, stack = set(changed), list(changed)
>     while stack:
>         for c in children[stack.pop()]:
>             if c not in stale:
>                 stale.add(c)
>                 stack.append(c)
>     return stale
>
>
> deps_ok = check(PIPELINE, RAW)
> print(sorted(downstream(deps_ok, {"trim"})))
> readers_of_ref = {s.name for s in PIPELINE if "ref.fa" in s.inputs}
> print(sorted(readers_of_ref), sorted(downstream(deps_ok, readers_of_ref)))
> ```
> ```text
> warning: index: tool version not pinned (bwa)
> ['align', 'call', 'report', 'sort', 'trim']
> ['align', 'call', 'index'] ['align', 'call', 'index', 'report', 'sort']
> ```
> A new threshold reruns 5 of 7 steps (`qc` and `index` stay valid). A new reference reruns everything except `qc` and `trim`, which never read it. This reachability computation is what an engine does on every invocation.

> [!question] Exercise 5 (L3, Python)
> Implement the fingerprint recursion of the Mathematical representation with `hashlib` on toy raw data, change the trimming threshold to 50, and list the steps whose fingerprint changed. Compare with Exercise 4.

> [!success]- Solution
> ```python
> import hashlib
> import json
>
>
> def fingerprints(steps: list[Step], raw_content: dict[str, bytes]) -> dict[str, str]:
>     """h(file) = hash of content for raw data, producer's fingerprint otherwise."""
>     h_file = {f: hashlib.sha256(c).hexdigest()[:8] for f, c in raw_content.items()}
>     h_step = {}
>     by_name = {s.name: s for s in steps}
>     for name in TopologicalSorter(check(steps, set(raw_content))).static_order():
>         s = by_name[name]
>         record = json.dumps([s.tool, s.params, [h_file[f] for f in s.inputs]], sort_keys=True)
>         h_step[name] = hashlib.sha256(record.encode()).hexdigest()[:8]
>         for f in s.outputs:
>             h_file[f] = h_step[name]
>     return h_step
>
>
> raw = {"reads.fastq.gz": b"@r1\nACGT\n+\nIIII\n", "ref.fa": b">chr1\nACGTACGT\n"}  # toy
> before = fingerprints(PIPELINE, raw)
> PIPELINE[1].params["length_required"] = 50
> after = fingerprints(PIPELINE, raw)
> print(sorted(n for n in before if before[n] != after[n]))
> ```
> ```text
> warning: index: tool version not pinned (bwa)
> warning: index: tool version not pinned (bwa)
> ['align', 'call', 'report', 'sort', 'trim']
> ```
> The same five steps as Exercise 4: the fingerprint recursion computes the descendant set without an explicit graph traversal. Engines that rerun on parameter or code changes, not only on file dates, rely on recorded fingerprints of this kind ([[Snakemake Workflow]]).

## Mastery checklist

- [ ] 1 Recognized: I can define a pipeline step by its five contract items.
- [ ] 2 Understood: I can explain why files make a pipeline a DAG and why the single-producer rule matters.
- [ ] 3 Practiced: I can turn a methods paragraph into a step table, and implement the checker, the stale set and fingerprints.
- [ ] 4 Applied: [[10-genomic-pipeline]] has a step graph drawn before its code, with every output traceable to one contract.
- [ ] 5 Explained: I can teach what a pipeline version consists of and why clinical pipelines are validated as whole systems.

## References

[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], rules 1 to 5.
[^wratten]: [[Wratten 2021 - Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers]], *Nature Methods*.
[^gruning]: [[Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences]], *Nature Methods*.
[^molder]: [[Mölder 2021 - Sustainable Data Analysis with Snakemake]], *F1000Research*.
[^roy]: [[Roy 2018 - Standards and Guidelines for Validating Next-Generation Sequencing Bioinformatics Pipelines]], *The Journal of Molecular Diagnostics*.
