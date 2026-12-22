---
aliases:
  - Workflow Manager
  - Workflow Engine
  - WMS
  - Pipeline Engine
  - Gestionnaire de workflows
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bioinformatics Pipeline]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Topological Sort]]"
  - "[[Shell Script]]"
  - "[[Job Scheduler]]"
related:
  - "[[Snakemake Workflow]]"
  - "[[Nextflow Workflow]]"
  - "[[Graphical Workflow Platform]]"
  - "[[Pipeline Configuration]]"
  - "[[Software Environment Management]]"
  - "[[Container]]"
  - "[[High-Performance Computing]]"
  - "[[Scatter-Gather Parallelism]]"
  - "[[Workflow Provenance]]"
  - "[[Common Workflow Language]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]]"
  - "[[Mölder 2021 - Sustainable Data Analysis with Snakemake]]"
  - "[[Di Tommaso 2017 - Nextflow Enables Reproducible Computational Workflows]]"
  - "[[Wratten 2021 - Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers]]"
  - "[[Snakemake Documentation]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Research Software Engineering with Python (Irving)]]"
---

# Workflow Management System

> [!abstract]
> A workflow management system reads the declared steps of a pipeline, builds the graph of jobs needed for the requested results, runs them in a valid order and in parallel, reruns only the jobs whose inputs, parameters or code changed, and after a failure resumes from what is already done.

## Definition

A **workflow management system** (workflow manager, workflow engine) executes a pipeline described as steps with declared inputs and outputs. From that description it derives a **job graph**, a [[Directed Acyclic Graph]] of concrete tasks, schedules the jobs on local cores or a cluster, tracks which outputs are up to date, and handles failures. Workflow managers are the means by which bioinformatics pipelines become reproducible, scalable and shareable;[^wratten] Snakemake, for example, describes steps as rules whose input and output file names may contain wildcards, and runs the same workflow from a single-core workstation to a compute cluster without modification.[^koster]

## Why it matters

- **Partial reruns.** Changing one parameter of a 20-step pipeline over 100 samples should rerun only the affected jobs, not recompute days of mapping.
- **Parallelism for free.** Independent jobs (one per sample, one per chromosome) run at the same time without a hand-written job chain ([[Job Scheduler]]).
- **Failures are normal at scale.** On hundreds of cluster jobs, some fail (a node dies, a file is malformed, memory runs out). An engine isolates the failure, keeps what is valid, and resumes; Wratten et al. list re-entrancy, along with provenance, portability and scalability, among the features reviewed.[^wratten]
- **Recorded execution.** Keeping track of how every result was produced and avoiding manual steps (Sandve's rules 1 and 2) becomes the engine's job instead of the analyst's discipline.[^sandve]
- [[10-genomic-pipeline]] is run by an engine from day one; Stage 2 uses Snakemake ([[Snakemake Workflow]]), Stage 3 compares it with Nextflow ([[Nextflow Workflow]]).

## Core (L2)

### What the engine does in one invocation

```mermaid
flowchart TD
  A[read workflow and config] --> B["build job graph<br/>backward from the requested targets"]
  B --> C{"for each job:<br/>up to date?"}
  C -- yes --> D[skip]
  C -- no --> E[queue job]
  E --> F["run ready jobs in parallel<br/>(local cores or cluster)"]
  F --> G{succeeded?}
  G -- yes --> H["record metadata<br/>release dependent jobs"]
  G -- no --> I["delete its outputs<br/>block dependent jobs<br/>(continue independent ones if asked)"]
  H --> F
```

### 1. From declarations to a job graph

A **rule** (or process) is a step template; a **job** is one instance of it, such as "filter the reads of sample `s2`". In a file-driven engine the user asks for target files, and the engine works **backward**: find the rule whose output pattern matches the target, fill its wildcards (`{sample} = s2`), deduce the inputs, and repeat until every input is raw data. Make, the classic build tool, already chains rules through the files they produce;[^irving] Snakemake adds named wildcards and a Python-based language for bioinformatics.[^koster] Nextflow, the other widely used engine, is the subject of [[Nextflow Workflow]].[^ditommaso] Whatever the style, the result must be acyclic, and a missing input with no rule to make it is an error before anything runs.

### 2. Scheduling

Any [[Topological Sort|topological order]] of the job graph is a valid serial order; jobs with all inputs ready can run concurrently, up to the cores or cluster slots granted (`--cores N` in Snakemake caps the jobs run in parallel locally).[^smk] With unlimited workers the run cannot be shorter than the [[Directed Acyclic Graph#Bio 2: workflow dependency graphs|critical path]]. The same graph can be sent to a cluster scheduler, each job becoming a batch job ([[Job Scheduler]]), which is how one workflow runs unchanged on a laptop and a cluster.[^koster]

### 3. Rerunning only what changed

A job must run when one of its outputs is missing, or when something it depends on has changed. The classic test, from Make, compares file modification times: an input newer than the output means the output is stale. Modern engines also record, for each output, the parameters, code and software environment that produced it, and rerun when any of these changes; Snakemake uses all of `code`, `input`, `mtime`, `params` and `software-env` as rerun triggers by default.[^smk] Staleness propagates: when a job reruns, every job downstream of it reruns too. The set is exactly the descendants of the changed jobs ([[Bioinformatics Pipeline#Exercises]]).

### 4. Recovering from failures

Three rules make failures cheap:

- **Never trust a failed job's output.** A job that exits with an error may have written half a file; the engine deletes its outputs (Snakemake prints "Removing output files of failed job … since they might be corrupted").
- **Block only what depends on it.** Descendants of the failed job cannot run; independent jobs can, if asked (`--keep-going`: go on with independent jobs if a job fails during execution).[^smk]
- **Resume from the valid state.** The next invocation finds the completed outputs up to date and schedules only the failed job and its descendants. Outputs the engine recognizes as incomplete (for example those of a job killed mid-run) are rerun with `--rerun-incomplete`.[^smk]

## Advanced (L3)

- **Why not Make?** Make chains rules through files and decides by modification time.[^irving] Bioinformatics also needs several wildcards per file name, Python logic for sample sheets, cluster submission, per-step environments and parameter tracking. Snakemake kept the file-driven rules and added named wildcards, a Python-based language and execution that scales to clusters;[^koster] environments and parameter triggers came in later versions ([[Snakemake Workflow]]).
- **Sustainability.** Mölder et al. argue that an analysis must be reproducible, transparent and adaptable,[^molder] and an engine contributes to all three: the job graph documents the analysis, the rerun logic keeps results consistent with code and configuration, and rules are reusable across projects ([[Pipeline Configuration]]).
- **Choosing an engine.** Wratten et al. compare the commonly used approaches.[^wratten] Four families cover most of them: file-driven rule engines (Snakemake), Nextflow ([[Nextflow Workflow]]), graphical platforms ([[Graphical Workflow Platform]]) and portable standards ([[Common Workflow Language]]). Criteria: the team's language, community pipelines for the analysis, the execution backends available, and how provenance is exported ([[Workflow Provenance]]).
- **Graphs known only at run time.** When the number of outputs depends on the data (split a genome into chunks whose count is known after reading it), the full graph cannot be built before running. An engine must re-evaluate the graph after the splitting job, or stream data through processes as it appears; this is where the two families differ most ([[Scatter-Gather Parallelism]]).

## Mathematical representation

- **Rules** $r \in \mathcal{R}$ have output patterns $o_r$ with wildcards $w_1, \dots, w_k$ and input functions $\mathrm{in}_r(\sigma)$ of a wildcard assignment $\sigma$. A file $f$ **matches** $r$ if some $\sigma$ gives $o_r(\sigma) = f$; the engine requires at most one matching rule (or an explicit priority).
- **Job graph** for targets $T$: the smallest set of jobs $(r, \sigma)$ closed under "for each input $g \in \mathrm{in}_r(\sigma)$ that is not raw data, the job producing $g$ is in the set", with edges from producer to consumer. It is finite and must be acyclic.
- **Local staleness** of job $j$: $L(j) = \text{an output is missing} \lor \exists f \in \mathrm{in}(j): t(f) > \min_{g \in \mathrm{out}(j)} t(g) \lor \text{recorded}(j) \ne \text{current}(j)$, with $t$ the modification time and "recorded" the stored parameters, code and environment.
- **Rerun set**: $\mathrm{run}(j) = L(j) \lor \exists$ predecessor $p$ with $\mathrm{run}(p)$, evaluated in topological order; equivalently the jobs with $L$ true plus all their descendants.
- **Failure**: if job $j$ fails and execution continues, the jobs that cannot complete are $\{j\} \cup \mathrm{desc}(j)$; all others complete (barring other failures).
- **Makespan** with $c$ workers and job durations $d$: $\max\left(\text{critical path}, \tfrac{1}{c}\sum_j d(j)\right) \le \text{makespan}$.

## Computational representation

A toy engine in 70 lines of standard-library Python shows the three mechanisms: backward chaining with wildcards, rerun by modification time and upstream reruns, and failure handling.

```python
import re
import tempfile
from graphlib import TopologicalSorter
from pathlib import Path

BASE = Path(tempfile.mkdtemp())  # scratch workspace for the toy engine


class Rule:
    def __init__(self, name, output, inputs, action):
        self.name, self.output, self.inputs, self.action = name, output, inputs, action
        pattern = re.sub(r"\\\{(\w+)\\\}", r"(?P<\1>[^/]+)", re.escape(output))
        self.regex = re.compile(pattern + "$")   # "counts/{sample}.tsv" -> named group


def build_dag(rules, target, jobs=None):
    """Backward chaining from a target: which rule makes it, from which inputs?"""
    jobs = {} if jobs is None else jobs
    if target in jobs:
        return jobs
    for rule in rules:
        if m := rule.regex.match(target):
            wc = m.groupdict()
            ins = rule.inputs(wc) if callable(rule.inputs) else [p.format(**wc) for p in rule.inputs]
            jobs[target] = (rule, ins)
            for f in ins:
                build_dag(rules, f, jobs)
            return jobs
    if not (BASE / target).exists():
        raise FileNotFoundError(f"no rule produces {target} and it is not raw data")
    return jobs                                  # raw input file


def run(rules, target, keep_going=True):
    jobs = build_dag(rules, target)
    deps = {out: {f for f in ins if f in jobs} for out, (_, ins) in jobs.items()}
    rerun, failed, log = set(), set(), []
    for out in TopologicalSorter(deps).static_order():
        rule, ins = jobs[out]
        if deps[out] & failed:
            failed.add(out)                      # blocked by an upstream failure
            continue
        path = BASE / out
        if (not path.exists() or deps[out] & rerun
                or any((BASE / f).stat().st_mtime > path.stat().st_mtime for f in ins)):
            try:
                path.parent.mkdir(parents=True, exist_ok=True)
                rule.action([BASE / f for f in ins], path)
                rerun.add(out)
                log.append(f"{rule.name}: {out}")
            except Exception as err:
                path.unlink(missing_ok=True)     # never keep a half-written output
                failed.add(out)
                log.append(f"FAILED {rule.name}: {out} ({err})")
                if not keep_going:
                    break
    return log


def filter_reads(ins, out):
    lines = ins[0].read_text().splitlines()
    if any(not header.startswith("@") for header in lines[0::4]):
        raise ValueError("malformed FASTQ")
    records = [lines[i:i + 4] for i in range(0, len(lines), 4) if len(lines[i + 1]) >= 6]
    out.write_text("".join(line + "\n" for rec in records for line in rec))


def count_reads(ins, out):
    out.write_text(f"{ins[0].stem}\t{len(ins[0].read_text().splitlines()) // 4}\n")


def summary(ins, out):
    out.write_text("".join(p.read_text() for p in ins))


SAMPLES = ["s1", "s2"]
RULES = [
    Rule("summary", "summary.tsv", lambda wc: [f"counts/{s}.tsv" for s in SAMPLES], summary),
    Rule("count_reads", "counts/{sample}.tsv", ["filtered/{sample}.fastq"], count_reads),
    Rule("filter_reads", "filtered/{sample}.fastq", ["data/{sample}.fastq"], filter_reads),
]
(BASE / "data").mkdir()                          # invented reads
(BASE / "data/s1.fastq").write_text("@r1\nACGTACGTAC\n+\nIIIIIIIIII\n@r2\nACGT\n+\nIIII\n")
(BASE / "data/s2.fastq").write_text("@r1\nTTGACCA\n+\nIIIIIII\n")

print(run(RULES, "summary.tsv"))
print(run(RULES, "summary.tsv"))
with open(BASE / "data/s2.fastq", "a") as fh:
    fh.write("@r2\nGATTACAGG\n+\nIIIIIIIII\n")
print(run(RULES, "summary.tsv"))
print((BASE / "summary.tsv").read_text(), end="")
```

```text
['filter_reads: filtered/s1.fastq', 'filter_reads: filtered/s2.fastq', 'count_reads: counts/s1.tsv', 'count_reads: counts/s2.tsv', 'summary: summary.tsv']
[]
['filter_reads: filtered/s2.fastq', 'count_reads: counts/s2.tsv', 'summary: summary.tsv']
s1	1
s2	2
```

Five jobs, then none, then the three jobs downstream of the edited file. What the toy lacks, and real engines add: parallel execution, cluster submission, recorded parameters and code, per-job environments and logs.

## Worked example

> [!example] A failure and its recovery in Snakemake
> The toy workflow of [[Snakemake Workflow]] (filter, count, summarize) on three invented samples, where `data/s3.fastq` has a header line without `@`. Real run, Snakemake 9.27.2, excerpt:
> ```text
> $ snakemake --cores 1 --keep-going
>     wildcards: sample=s3
> ValueError: malformed FASTQ record 2: 's3_r2\n'
> Error in rule filter_reads:
> Removing output files of failed job filter_reads since they might be corrupted:
>     wildcards: sample=s2
> 1 of 8 steps (12%) done
> ...
> 4 of 8 steps (50%) done
> Exiting because a job execution failed. Look above for error messages
> ```
> 1. **Isolation.** The s3 filter job failed and its partial output was deleted; with `--keep-going`, the four jobs of s1 and s2 completed anyway (4 of 8 steps).
> 2. **Blocking.** `count_reads` for s3, `summary` and the final target `all` depend on the failed job and did not run: $\{j\} \cup \mathrm{desc}(j)$ = 4 jobs.
> 3. **Recovery.** After fixing the header, a dry run (`snakemake -n`) plans exactly those 4 jobs (`filter_reads` 1, `count_reads` 1, `summary` 1, `all` 1); the s1 and s2 results are kept. The final summary lists `s1 2`, `s2 1`, `s3 1`.

## Common misconceptions

> [!warning] "The engine reruns everything when I relaunch it"
> It reruns only stale jobs and their descendants; "Nothing to be done" is the normal answer when nothing changed. If you want a step recomputed without changing anything, ask explicitly (`--forcerun` in Snakemake).[^smk]

> [!warning] "Newer file date means rerun, always"
> Date comparison is one trigger among several, and engines refine it: Snakemake 9.27.2 did not rerun after `touch` on a small unchanged input, because it also compares checksums of files under 1 MB ([[Snakemake Workflow#Common misconceptions]]). Conversely, a parameter change reruns jobs although no file is newer.

> [!warning] "A workflow manager makes my pipeline reproducible"
> It makes execution systematic and recorded, but the tools still come from somewhere: without pinned environments ([[Software Environment Management]]) and versioned references, rerunning the same workflow next year can give different results.

## Exercises

> [!question] Exercise 1 (L2)
> In the toy workflow (filter → count per sample, then one summary), the engine is asked for `summary.tsv` with samples s1, s2, s3. How many jobs are in the graph, and which can run in parallel at the start?

> [!success]- Solution
> 3 filter + 3 count + 1 summary = 7 jobs (Snakemake adds the target rule `all`, giving 8 in the worked example). At the start only the 3 filter jobs are ready; each count becomes ready when its filter finishes, and the summary needs all three counts.

> [!question] Exercise 2 (L2)
> The parameter `min_length` of the filter rule changes. Which jobs rerun under mtime-only triggers, and which under parameter-aware triggers?

> [!success]- Solution
> Mtime only: none, since no file changed; the results are silently inconsistent with the new configuration. Parameter-aware: every filter job (its recorded parameter differs), hence every count and the summary. This is why modern engines track parameters, and why the toy engine above is not enough.

> [!question] Exercise 3 (L2, Python)
> With the toy engine, add a third sample whose FASTQ is malformed, rerun from scratch, then fix the file and rerun. Which jobs run each time?

> [!success]- Solution
> ```python
> import shutil
>
> for d in ("filtered", "counts"):
>     shutil.rmtree(BASE / d)
> SAMPLES.append("s3")
> (BASE / "data/s3.fastq").write_text("@r1\nACGTTGCA\n+\nIIIIIIII\nr2\nACG\n+\nIII\n")  # header lacks @
> for line in run(RULES, "summary.tsv"):
>     print(line)
> (BASE / "data/s3.fastq").write_text("@r1\nACGTTGCA\n+\nIIIIIIII\n@r2\nACG\n+\nIII\n")
> print(run(RULES, "summary.tsv"))
> ```
> ```text
> filter_reads: filtered/s1.fastq
> filter_reads: filtered/s2.fastq
> FAILED filter_reads: filtered/s3.fastq (malformed FASTQ)
> count_reads: counts/s1.tsv
> count_reads: counts/s2.tsv
> ['filter_reads: filtered/s3.fastq', 'count_reads: counts/s3.tsv', 'summary: summary.tsv']
> ```
> First run: the s1 and s2 branches complete, the s3 filter fails, its count and the summary are blocked. Second run: exactly the failed job and its two descendants, the same behavior as Snakemake in the worked example.

> [!question] Exercise 4 (L3, Python)
> Ask the toy engine for `counts/s4.tsv` when no `data/s4.fastq` exists. Where is the error raised, and why is it better than failing during execution?

> [!success]- Solution
> ```python
> try:
>     build_dag(RULES, "counts/s4.tsv")
> except FileNotFoundError as err:
>     print(err)
> ```
> ```text
> no rule produces data/s4.fastq and it is not raw data
> ```
> The error comes from graph construction, two levels below the target, before any job runs. Failing at planning time costs seconds; discovering a missing input after hours of upstream jobs costs hours. Dry runs (`snakemake -n`) exploit the same property.

> [!question] Exercise 5 (L3)
> A workflow has 200 independent per-sample jobs of 30 min each, then a 20 min merge. Give the shortest possible run time with 50 cluster slots and with unlimited slots, and the effect of one sample job failing near its end with and without `--keep-going`.

> [!success]- Solution
> With 50 slots: 4 waves of 30 min, then the merge: 140 min (the bound $\frac{1}{c}\sum d = 120.4$ min is not reachable because jobs are indivisible). Unlimited: critical path 30 + 20 = 50 min. If one job fails at minute 29 of the first wave: without `--keep-going` the engine stops scheduling new jobs, so the 150 jobs not yet started wait for a relaunch, while completed outputs are kept. With it, the other 199 complete, the merge is blocked, and after the fix only 1 job (30 min) and the merge (20 min) remain.

## Mastery checklist

- [ ] 1 Recognized: I can name the four tasks of a workflow engine (graph, scheduling, reruns, failures).
- [ ] 2 Understood: I can explain backward chaining with wildcards and why staleness propagates to descendants.
- [ ] 3 Practiced: I can implement a toy engine and predict which jobs a change or a failure triggers.
- [ ] 4 Applied: I ran [[10-genomic-pipeline]] under an engine, broke one job on purpose and resumed it.
- [ ] 5 Explained: I can compare rule-based, dataflow and graphical engines and say what each handles badly.

## References

[^koster]: [[Köster 2012 - Snakemake - A Scalable Bioinformatics Workflow Engine]], *Bioinformatics* 28(19):2520-2522.
[^molder]: [[Mölder 2021 - Sustainable Data Analysis with Snakemake]], *F1000Research*.
[^ditommaso]: [[Di Tommaso 2017 - Nextflow Enables Reproducible Computational Workflows]], *Nature Biotechnology*.
[^wratten]: [[Wratten 2021 - Reproducible, Scalable, and Shareable Analysis Pipelines with Bioinformatics Workflow Managers]], *Nature Methods*, and the Genome Institute of Singapore summary of its topics.
[^smk]: [[Snakemake Documentation]], command line interface (`--cores`, `--keep-going`, `--forcerun`, `--rerun-incomplete`, `--rerun-triggers`), checked against `snakemake --help` of version 9.27.2; quoted messages from the run above.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], rules 1 and 2.
[^irving]: [[Research Software Engineering with Python (Irving)]], automation with Make.
