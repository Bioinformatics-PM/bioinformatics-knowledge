---
aliases:
  - Galaxy Workflow
  - Web-Based Workflow Platform
  - No-Code Workflow
  - Plateforme de workflows graphique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bioinformatics Pipeline]]"
  - "[[Read Quality Control]]"
  - "[[Read Mapping]]"
related:
  - "[[Workflow Management System]]"
  - "[[Snakemake Workflow]]"
  - "[[Software Environment Management]]"
  - "[[Data Provenance]]"
  - "[[FAIR Workflow]]"
  - "[[Computational Notebook]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Goecks 2010 - Galaxy - A Comprehensive Approach for Supporting Accessible, Reproducible, and Transparent Computational Research in the Life Sciences]]"
  - "[[Galaxy Community 2024 - The Galaxy Platform for Accessible, Reproducible, and Collaborative Data Analyses - 2024 Update]]"
  - "[[Galaxy Training Network - Training Material]]"
  - "[[Coursera JHU - Genomic Data Science Specialization]]"
  - "[[Wratten 2021 - Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers]]"
---

# Graphical Workflow Platform

> [!abstract]
> A graphical workflow platform such as Galaxy lets you run bioinformatics tools through web forms, records every job and dataset automatically, and turns the analysis into a reusable, shareable workflow, without writing code; the price is less control over tools, scale, versioning and automation than a scripted pipeline.

## Definition

A **graphical workflow platform** is a server, used through a web browser, that wraps command-line tools in forms, runs them on the server's compute resources, keeps every input, output and job in a recorded **history**, and lets users assemble steps into **workflows** that can be rerun on new data and shared. [[Galaxy]] is the reference example: an open, web-based platform designed to make computational analyses accessible to scientists without programming, reproducible by automatically tracking data provenance, and transparent by sharing analyses with their context.[^goecks]

## Why it matters

- **Access.** A biologist can run a QC, mapping and calling analysis on real data from a browser; courses teach genomic data science with Galaxy before the command line.[^jhu] The Galaxy Training Network offers step-by-step tutorials runnable on public servers.[^gtn]
- **Provenance for free.** The platform records, for each dataset, the job that produced it, which is the step contract of a [[Bioinformatics Pipeline]] captured while the user clicks.[^goecks]
- **A common language with collaborators.** A shared workflow or history shows a wet-lab partner exactly what was done, step by step, without asking them to read code.
- **A benchmark for your own pipeline.** Rebuilding a Galaxy analysis as code in [[10-genomic-pipeline]] shows what Galaxy recorded for you and what a script must record explicitly.[^gtn]

## Core (L2)

### The objects

```mermaid
flowchart LR
  D1[(dataset)] --> J1["job: tool + version<br/>+ parameters"] --> D2[(dataset)]
  D2 --> J2[job] --> D3[(dataset)]
  subgraph H["history (what happened)"]
    D1
    J1
    D2
    J2
    D3
  end
  H -- "abstract inputs" --> W["workflow (what to do)"]
  W -- "run on new datasets" --> H2["new history"]
  W -- "share / publish" --> S["other users"]
```

- **Datasets** are files with a declared format; **tools** are forms generated from a tool definition, listing inputs and parameters. Tool discovery is organized through the ToolShed and topic-specific Galaxy Labs.[^galaxy2024]
- A **history** is the ordered record of datasets and of the jobs that produced them; Galaxy tracks this provenance automatically.[^goecks]
- A **workflow** chains tools with their connections and parameters. It is the reusable template; running it on new inputs creates a new history. Histories, datasets and workflows are taught together in the Galaxy Training Network topic "Using Galaxy and Managing your Data".[^gtn]
- **Sharing.** Data and workflows can be shared and published securely,[^galaxy2024] and Pages are interactive web documents describing a whole experiment, through which readers can inspect intermediate data and steps.[^goecks]

### A first workflow, in practice

1. Upload two small FASTQ files and a reference to a new history.
2. Run QC, trimming and mapping, one form at a time, checking each output (see [[Read Quality Control]], [[Read Trimming]], [[Read Mapping]]).
3. Turn the history into a workflow, mark the reads and reference as workflow inputs, and give the steps clear labels.
4. Rerun the workflow on a third sample and compare the two histories: same tools, versions and parameters, different data.
5. Share the workflow and one history with a collaborator.

No screenshot is reproduced here: interfaces change between Galaxy releases, so follow a current introductory tutorial for the exact menus.[^gtn]

### What it trades away

| Concern | Graphical platform | Scripted pipeline with an engine |
|---|---|---|
| Learning cost | low: forms and a canvas | shell, a workflow language, environments |
| Provenance | automatic per job | explicit, by declaring contracts |
| Tools | those installed on the server; a custom script must first be wrapped as a tool | anything you can install |
| Versions | chosen among those the server offers; may change when the server is updated | pinned by you in a lock ([[Software Environment Management]]) |
| Version control and review | workflow lives on a server; exported as a file to be versioned | text files in [[Version Control]], reviewed like code |
| Scale and automation | the server's quotas and queue; batch runs through the interface | your cluster or cloud, hundreds of samples from one command |
| Data location | data must be uploaded to the server | data stays where it is computed |

The trade is accessibility and automatic provenance against control. Workflow managers address users with and without programming experience,[^wratten] and both families of tools are legitimate; the choice depends on who maintains the analysis and how often it runs.

## Advanced (L3)

- **Histories as provenance graphs.** A history is a bipartite graph of datasets and jobs; a workflow is that graph with its source datasets replaced by input slots (Mathematical representation). Extracting one from the other is exactly the generalization from a single run to a pipeline.
- **Beyond the browser.** Recent Galaxy development adds GPU access for advanced methods and support for licensed tools, and links training learning paths to tools.[^galaxy2024]
- **Publishing workflows.** A workflow published with a paper is a research object of its own; making it findable and reusable is the subject of [[FAIR Workflow]], and recording runs as structured provenance that of [[Workflow Provenance]].

## Mathematical representation

- A **history** is a bipartite directed graph $H = (D \cup J, E)$ with datasets $D$, jobs $J$, edges $d \to j$ ($j$ reads $d$) and $j \to d$ ($j$ wrote $d$); each dataset has at most one producing job, and each job carries a label $\ell(j) = (\text{tool}, \text{version}, \theta)$.
- **Source datasets** $D_0 = \{d \in D : d \text{ has no producer}\}$ are the uploads.
- A **workflow** is the labelled graph obtained by replacing each $d \in D_0$ by an input slot $x_1, \dots, x_k$ and forgetting dataset identities: $W = \mathrm{abstract}(H)$. Running $W$ on datasets $(d'_1, \dots, d'_k)$ yields a new history $H'$ with $\mathrm{abstract}(H') = W$.
- Two histories are runs of the **same workflow** iff their abstractions are equal: same labels (tools, versions, parameters) and same links, whatever the data. Changing one parameter changes $W$.

## Computational representation

The platform stores job records; extracting a workflow keeps tools, versions, parameters and links and turns uploads into input slots.

```python
# Invented history: each job as a platform records it (tool, version, parameters, datasets).
HISTORY_A = [
    {"tool": "fastp", "version": "0.24.3", "params": {"length_required": 30},
     "inputs": ["#1 reads_A.fastq"], "outputs": ["#2 trimmed"]},
    {"tool": "bwa_mem", "version": "0.7.18", "params": {},
     "inputs": ["#2 trimmed", "#3 hg38.fa"], "outputs": ["#4 aln.bam"]},
    {"tool": "samtools_stats", "version": "1.21", "params": {},
     "inputs": ["#4 aln.bam"], "outputs": ["#5 stats"]},
]


def extract_workflow(history: list[dict]) -> tuple[list[tuple], list[str]]:
    """Abstract a history: datasets not produced by a job become input slots."""
    producer = {d: i for i, job in enumerate(history) for d in job["outputs"]}
    slots: dict[str, str] = {}
    steps = []
    for job in history:
        links = []
        for d in job["inputs"]:
            if d in producer:
                links.append(f"step{producer[d] + 1}")
            else:
                links.append(slots.setdefault(d, f"input{len(slots) + 1}"))
        steps.append((job["tool"], job["version"],
                      tuple(sorted(job["params"].items())), tuple(links)))
    return steps, list(slots)


wf_a, inputs_a = extract_workflow(HISTORY_A)
for step in wf_a:
    print(step)
print(inputs_a)
```

```text
('fastp', '0.24.3', (('length_required', 30),), ('input1',))
('bwa_mem', '0.7.18', (), ('step1', 'input2'))
('samtools_stats', '1.21', (), ('step2',))
['#1 reads_A.fastq', '#3 hg38.fa']
```

The dataset numbers and names vanish; what remains is the pipeline. Real platforms store the same information in their own workflow file format, which is what you export and version.

## Worked example

> [!example] Choosing where an analysis should live
> Three invented situations, decided with the trade-off table:
> 1. **A biologist checks the quality of 6 RNA-seq samples once, for a grant report.** Graphical platform: no installation, provenance recorded, results shareable with the team. Scripting would cost more than the analysis.
> 2. **A core facility runs the same QC and mapping on every sequencing run, 50 to 500 samples a week.** Scripted pipeline on its cluster: data stays local, runs start automatically, versions are pinned and reviewed. The Galaxy workflow can serve as the specification to reimplement.
> 3. **A thesis project whose methods must be rerun by reviewers.** Either works if versions and parameters are recorded; a graphical platform gives a shareable history, a scripted pipeline gives a repository with a lock file. The deciding question: will the student need tools or scale the server does not offer?

## Common misconceptions

> [!warning] "Graphical platforms are only for beginners"
> They were designed for accessibility, but their core argument is reproducibility and transparency: automatic provenance and shareable, inspectable analyses.[^goecks] Experienced bioinformaticians use them to share analyses with people who will not read code.

> [!warning] "If it ran in Galaxy, it is automatically reproducible"
> The history records what was run, but rerunning it later depends on the server still offering the same tool versions and reference data. Export the workflow with its versions and keep the history accessible, as you would keep a lock file.

> [!warning] "A workflow and a history are the same thing"
> A history is one run, with concrete datasets; a workflow is the template, with input slots. Sharing only a history shows what happened; sharing only a workflow shows what to do but not the result it gave.

## Exercises

> [!question] Exercise 1 (L2)
> List what Galaxy records for one job without any effort from the user, and what the same step in a shell script records unless you add code for it.

> [!success]- Solution
> Galaxy: input datasets, output datasets, tool, tool version and parameter values, linked in the history.[^goecks] Shell script: nothing beyond the command line itself; versions, parameters actually used and the link between inputs and outputs must be logged explicitly (or declared in a workflow manager).

> [!question] Exercise 2 (L2, Python)
> Rerun `extract_workflow` on a history of a second sample (same jobs, other datasets) and on a history where trimming used `length_required = 50`. Which one is the same workflow?

> [!success]- Solution
> ```python
> def rename(history: list[dict], mapping: dict[str, str]) -> list[dict]:
>     """Same jobs on other datasets (a second sample)."""
>     return [{**job, "inputs": [mapping.get(d, d) for d in job["inputs"]],
>              "outputs": [mapping.get(d, d) for d in job["outputs"]]} for job in history]
>
>
> HISTORY_B = rename(HISTORY_A, {"#1 reads_A.fastq": "#11 reads_B.fastq", "#2 trimmed": "#12 trimmed",
>                                "#4 aln.bam": "#14 aln.bam", "#5 stats": "#15 stats"})
> HISTORY_C = [dict(HISTORY_A[0], params={"length_required": 50})] + HISTORY_A[1:]
> print(extract_workflow(HISTORY_B)[0] == wf_a, extract_workflow(HISTORY_C)[0] == wf_a)
> ```
> ```text
> True False
> ```
> The second sample is the same workflow on other data; the changed threshold is a different workflow, even though the tools are the same. Parameters belong to the workflow, data does not.

> [!question] Exercise 3 (L2)
> For the trade-off table, give one concrete reason a hospital laboratory might not use a public Galaxy server for patient exomes, and one way to keep Galaxy's advantages.

> [!success]- Solution
> Patient genomic data is sensitive; uploading it to a public server may be incompatible with consent and data-protection rules, and the laboratory must control its validated software versions ([[Clinical Pipeline Validation]]). It can run its own Galaxy instance on internal servers, or keep the Galaxy workflow as the specification of a scripted, locally run pipeline.

> [!question] Exercise 4 (L3)
> Translate the abstracted workflow `wf_a` into a list of [[Bioinformatics Pipeline|step contracts]]: name each step's inputs and outputs as files with wildcards for the sample, so that it could become a [[Snakemake Workflow]]. What information is missing from the Galaxy record for that translation?

> [!success]- Solution
> `trim`: `reads/{sample}.fastq` → `trimmed/{sample}.fastq` (fastp 0.24.3, length 30); `map`: `trimmed/{sample}.fastq` + `ref/hg38.fa` → `aln/{sample}.bam` (BWA-MEM 0.7.18); `stats`: `aln/{sample}.bam` → `stats/{sample}.txt` (samtools 1.21). Missing: the index step and its files (the platform built or provided the index implicitly), the exact reference build and source, resource needs (threads, memory), and the environment that provides each tool on your machine.

## Mastery checklist

- [ ] 1 Recognized: I can name datasets, tools, histories, workflows and pages, and what each holds.
- [ ] 2 Understood: I can explain the difference between a history and a workflow, and what a platform records automatically.
- [ ] 3 Practiced: I built, reran and shared a three-step workflow on a public server, and implemented history abstraction.
- [ ] 4 Applied: I reimplemented a Galaxy workflow as the first version of [[10-genomic-pipeline]] and compared the outputs.
- [ ] 5 Explained: I can argue, for a given team and dataset, whether a graphical platform or a scripted pipeline fits, naming what each trades away.

## References

[^goecks]: [[Goecks 2010 - Galaxy - A Comprehensive Approach for Supporting Accessible, Reproducible, and Transparent Computational Research in the Life Sciences]], *Genome Biology*.
[^galaxy2024]: [[Galaxy Community 2024 - The Galaxy Platform for Accessible, Reproducible, and Collaborative Data Analyses - 2024 Update]], *Nucleic Acids Research*.
[^gtn]: [[Galaxy Training Network - Training Material]], topics "Introduction to Galaxy Analyses" and "Using Galaxy and Managing your Data".
[^jhu]: [[Coursera JHU - Genomic Data Science Specialization]], course "Genomic Data Science with Galaxy".
[^wratten]: [[Wratten 2021 - Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers]], *Nature Methods*.
