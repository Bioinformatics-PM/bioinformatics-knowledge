---
aliases:
  - Data Life Cycle
  - Research Data Lifecycle
  - Data Lifecycle
  - Cycle de vie des données de recherche
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Biological Database]]"
  - "[[Accession Number]]"
  - "[[Experimental Design]]"
related:
  - "[[Data Management Plan]]"
  - "[[Computational Project Organization]]"
  - "[[Data Integrity]]"
  - "[[Data Backup]]"
  - "[[Data Preservation]]"
  - "[[Data Repository]]"
  - "[[FAIR Principles]]"
  - "[[Data Provenance]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[ELIXIR RDMkit]]"
  - "[[Michener 2015 - Ten Simple Rules for Creating a Good Data Management Plan]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Wilson 2017 - Good Enough Practices in Scientific Computing]]"
  - "[[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]]"
  - "[[NIH 2020 - Final NIH Policy for Data Management and Sharing]]"
  - "[[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]]"
---

# Research Data Life Cycle

> [!abstract]
> Research data pass through seven stages, plan, collect, process, analyze, preserve, share and reuse, and each stage fixes decisions that later stages cannot undo: the life cycle is a map of *when* to decide *what*.

## Definition

The **research data life cycle** is a model of the stages that research data go through, from the planning of a project to their reuse in later work. The ELIXIR RDMkit, the life-science reference for research data management, organizes its guidance around seven stages: **plan, collect, process, analyse, preserve, share and reuse**.[^rdmkit] It is drawn as a cycle because data reused by one project become an input of the next project's plan. (The RDMkit spells "analyse"; this vault uses "analyze".)

## Why it matters

- A bioinformatician often **enters at reuse**: downloading reads by [[Accession Number]] from a [[Biological Database]] means depending on what someone else decided at collect and share (metadata, license, consent).
- **Early decisions constrain late ones.** What participants consented to at collect decides whether human data can be shared openly or only as [[Controlled-Access Data]]; a format chosen at collect decides how much work preservation will cost.
- Funders ask for these decisions in advance, in a [[Data Management Plan]]; the NIH policy, for example, expects data to be shared no later than the associated publication or the end of the award.[^nih]
- Every Lab repository runs through all seven stages at small scale; [[10-genomic-pipeline]] does it on real sequencing data.

## Core (L2)

![[research-data-life-cycle.svg]]

| Stage | What is decided | RNA-seq example (invented) | Vault notes |
|---|---|---|---|
| Plan | Which data, how much, in which formats, where they live, who is responsible, what it costs, how they will be shared | 24 libraries, about 100 GB of FASTQ.gz, reads to ENA at publication | [[Data Management Plan]] |
| Collect | Consent scope, sample metadata captured at the source, file formats, checks on arrival | Sample sheet filled in at the bench; facility checksums verified | [[Metadata]], [[Data Integrity]] |
| Process | How raw data become analysis-ready, by which scripted steps; raw data stay unchanged | Quality control, trimming, alignment; `data/` read-only | [[Computational Project Organization]], [[Bioinformatics Pipeline]] |
| Analyze | Methods, parameters, software versions and random seeds, recorded as you go | Differential expression, figures | [[Electronic Lab Notebook]], [[Computational Reproducibility]] |
| Preserve | What to keep, for how long, in which format, where | Keep raw reads, code and counts; drop regenerable alignments | [[Data Preservation]], [[Data Backup]] |
| Share | Repository, identifier, license, access level, timing | Reads to ENA, count matrix to a generalist repository | [[Data Repository]], [[Persistent Identifier]], [[Data License]] |
| Reuse | Whether the data fit a new question, under which terms, with which citation | Cite the accession, check the license and consent | [[FAIR Principles]] |

The decision lists summarize sources for each stage: planning is where the data management plan is written;[^rdmkit] a plan identifies data types, sources, volumes and formats (plan, collect);[^michener] reproducible processing keeps track of how every result was produced and avoids manual data manipulation (process, analyze);[^sandve] reuse needs rich provenance and a clear usage license (share, reuse).[^fair]

Three properties of the model matter in practice:

1. **An order of decisions, not a calendar.** Stages overlap: early samples are processed while others are still being collected, and process and analyze loop many times (a new filter, a rerun).
2. **Decisions propagate forward.** Metadata not captured at collect cannot be invented at share; a manual edit at process breaks the chain from raw data to result.
3. **Irreplaceable versus regenerable.** Raw data should not change, and intermediate files need no version tracking if they can be regenerated.[^wilson] Raw data and metadata must therefore be protected (read-only, checksummed, backed up), whereas intermediates are protected by keeping the code and versions that regenerate them.

## Advanced (L3)

- **Roles.** A plan should assign roles and responsibilities.[^michener] In a sequencing study the facility owns collect, the bioinformatician process and analyze, a data steward or the PI preserve and share; writing the matrix down (Exercise 5) reveals stages that nobody owns.
- **Per dataset, not per project.** A project holds many datasets, each at its own stage: last year's pilot is being shared while this month's run is still being processed. Life-cycle status is a property of each dataset, which is why archives and pipelines record [[Data Provenance]] per file.
- **Machines as reusers.** The FAIR principles were written so that machines, not only people, can find and use data.[^fair] At scale, reuse means automated searches across thousands of archived datasets, which only works if the collect and share stages produced standardized metadata ([[Metadata]], [[Minimum Information Standard]]).

## Mathematical representation

Let $S = (s_1, \dots, s_7)$ be the stages in order (plan, ..., reuse). The life cycle is a directed graph $G = (S, E)$ with
$$E = \{(s_i, s_{i+1}) : 1 \le i \le 6\} \cup \{(s_7, s_1)\} \cup \{(s_4, s_3)\},$$
the forward edges, the closing edge reuse → plan, and the loop analyze → process. The successor along the cycle is $\mathrm{next}(s_i) = s_{(i \bmod 7) + 1}$.

For each stage, $D(s)$ is the set of decisions it requires and $R(s) \subseteq D(s)$ those a project has recorded; the **open decisions** are $O(s) = D(s) \setminus R(s)$. Forward propagation becomes a rule: entering stage $s_k$ is safe only when
$$\bigcup_{i < k} O(s_i) = \varnothing.$$

> [!tip] In plain words
> Before entering a stage, look back at all the earlier ones: none may have a decision still open. $\bigcup$ gathers the open decisions of those stages, and $\varnothing$ means that there are none.

## Computational representation

The model fits in a dictionary of decision sets; an audit lists the open decisions of an invented project three months in:

```python
STAGES = ["plan", "collect", "process", "analyze", "preserve", "share", "reuse"]

# What must be decided at each stage (a teaching checklist, not a standard).
DECISIONS = {
    "plan": {"data types", "volumes", "storage", "costs", "responsibilities"},
    "collect": {"consent scope", "sample metadata", "checksums on arrival"},
    "process": {"scripted steps", "raw data read-only", "tool versions"},
    "analyze": {"parameters", "random seeds", "notebook entries"},
    "preserve": {"retention period", "open formats", "archive location"},
    "share": {"repository", "license", "access level"},
    "reuse": {"citation of reused data", "reuse terms checked"},
}


def next_stage(stage: str) -> str:
    """The stage that follows; reuse feeds the plan of the next project."""
    return STAGES[(STAGES.index(stage) + 1) % len(STAGES)]


def open_decisions(record: dict[str, set[str]]) -> dict[str, list[str]]:
    """Decisions not yet recorded, stage by stage, in life-cycle order."""
    return {s: sorted(DECISIONS[s] - record.get(s, set()))
            for s in STAGES if DECISIONS[s] - record.get(s, set())}


# Invented RNA-seq project, three months in.
record = {
    "plan": {"data types", "volumes", "storage"},
    "collect": {"sample metadata", "checksums on arrival"},
    "process": {"scripted steps", "raw data read-only", "tool versions"},
}
print(next_stage("analyze"), next_stage("reuse"))
for stage, missing in open_decisions(record).items():
    print(f"{stage:9s} {missing}")
```

```text
preserve plan
plan      ['costs', 'responsibilities']
collect   ['consent scope']
analyze   ['notebook entries', 'parameters', 'random seeds']
preserve  ['archive location', 'open formats', 'retention period']
share     ['access level', 'license', 'repository']
reuse     ['citation of reused data', 'reuse terms checked']
```

Open decisions of *future* stages are normal; open decisions of *past* stages (here costs, responsibilities and consent scope) are debts that will block a later stage.

## Worked example

> [!example] One invented study through the cycle
> RNA-seq of blood from 12 patients and 12 controls (invented).
> 1. **Plan.** 24 libraries of 30 million read pairs: about 95 GB of compressed FASTQ (computed in [[Data Management Plan]]). Raw reads will go to a domain archive with controlled access, counts to a generalist repository.
> 2. **Collect.** The consent form must say that de-identified sequence data may be deposited in a controlled-access archive; if it does not, step 6 is blocked and no later stage can repair it. The facility's checksum list is verified on arrival ([[Data Integrity]]).
> 3. **Process.** Raw files are made read-only; quality control and alignment run from scripts in `src/` ([[Computational Project Organization]]).
> 4. **Analyze.** Each run is recorded with its parameters, tool versions and seed ([[Electronic Lab Notebook]]). A reviewer's request sends the project back to process: the loop $s_4 \to s_3$.
> 5. **Preserve.** Keep raw reads, metadata, code, environment file and count matrix; alignments are regenerable from these and are not kept.
> 6. **Share.** Deposit, obtain accessions, cite them in the paper, at the latest at publication.[^nih]
> 7. **Reuse.** Two years later another group combines these counts with theirs: they can only do so because steps 2 and 6 recorded the condition of each sample and a license.

## Common misconceptions

> [!warning] "Data management starts when the paper is written"
> By then consent, metadata and formats are fixed. The cycle starts at plan, and most of its cost is avoided by deciding early.

> [!warning] "Preserving data means having a backup"
> A backup protects active data against loss during the project ([[Data Backup]]). Preservation is a separate stage of the cycle:[^rdmkit] choosing what is worth keeping after the project and keeping it usable, in documented and open formats ([[Data Preservation]]).

> [!warning] "The cycle is a sequence you go through once"
> Process and analyze loop many times, and each dataset of a project sits at its own stage. The cycle orders decisions, not weeks.

> [!warning] "Reuse is what other people do with my data"
> The first reuser is usually you, months later, with a reviewer's question. Everything that helps a stranger (metadata, provenance, a license) helps you first.

## Exercises

> [!question] Exercise 1 (L2)
> Assign each task to a stage: (a) estimate the storage needed; (b) fill in a sample sheet at the bench; (c) trim adapters; (d) choose a license; (e) verify the facility's checksums; (f) record the random seed of a clustering; (g) convert spreadsheets to CSV for long-term keeping; (h) check the terms of a public dataset before combining it with yours.

> [!success]- Solution
> (a) plan; (b) collect; (c) process; (d) share; (e) collect (arrival checks); (f) analyze; (g) preserve (open formats); (h) reuse. Several tasks also prepare a later stage: (b) is what makes (d) and (h) possible for the next user.

> [!question] Exercise 2 (L2)
> A group sequenced 200 human exomes. At submission time they discover that the consent form only mentions "use by the research team". Which stage made the decision, which stages are blocked, and what can still be done?

> [!success]- Solution
> The decision was made at **collect** (consent scope). **Share** is blocked for the individual-level data, and therefore **reuse** by others. Options: re-contact participants for new consent, or share only aggregate results if the consent and the ethics committee allow it ([[Informed Consent]], [[Controlled-Access Data]]). Nothing done at process or analyze can repair a collect decision.

> [!question] Exercise 3 (L2)
> Classify as irreplaceable or regenerable, and say how each is protected: raw FASTQ files; sample metadata table; sorted BAM files; the alignment script; the count matrix; the final figures.

> [!success]- Solution
> Irreplaceable: raw FASTQ and sample metadata (read-only, checksums, backup, deposit). The script is irreplaceable too, but as code: [[Version Control]]. Regenerable from raw data plus code: BAM, count matrix and figures, protected by recording versions and parameters; the count matrix and figures are kept anyway because they are small and cited in the paper.[^wilson]

> [!question] Exercise 4 (L2, Python)
> Using `STAGES`, `open_decisions` and `record` from the code above, write `blocking(record, stage)` that returns the open decisions of all stages *before* `stage`. What blocks entering share? What remains after the team records the consent scope, costs and responsibilities?

> [!success]- Solution
> ```python
> def blocking(record: dict[str, set[str]], stage: str) -> dict[str, list[str]]:
>     """Open decisions of the stages that come before `stage`."""
>     earlier = STAGES[:STAGES.index(stage)]
>     return {s: m for s, m in open_decisions(record).items() if s in earlier}
>
>
> print(blocking(record, "share"))
> record["collect"].add("consent scope")
> record["plan"] |= {"costs", "responsibilities"}
> print(blocking(record, "share"))
> ```
> ```text
> {'plan': ['costs', 'responsibilities'], 'collect': ['consent scope'], 'analyze': ['notebook entries', 'parameters', 'random seeds'], 'preserve': ['archive location', 'open formats', 'retention period']}
> {'analyze': ['notebook entries', 'parameters', 'random seeds'], 'preserve': ['archive location', 'open formats', 'retention period']}
> ```
> Analyze and preserve decisions remain: the share stage cannot cite how results were produced, nor which files will stay available, until they are recorded.

> [!question] Exercise 5 (L3)
> A project has a PI, a sequencing facility, a bioinformatician and the institute's data steward. Write a one-line responsibility for each stage, and name the stage most likely to have no owner.

> [!success]- Solution
> Plan: PI with the data steward. Collect: facility (reads, checksums) and lab (sample metadata). Process and analyze: bioinformatician. Preserve: data steward with the PI. Share: bioinformatician prepares the submission, PI approves. Reuse: whoever reuses checks terms and cites. **Preserve** is the usual orphan: it happens after the funding ends, when the bioinformatician has left. Assigning it in the plan is what Michener's rule on roles asks for.[^michener]

> [!question] Exercise 6 (L3)
> Spreadsheet software silently converted gene symbols such as `SEPT2` into dates, and a screen of supplementary Excel files found such errors in 19.6 % of the papers with Excel gene lists.[^ziemann] At which stage do these errors enter, at which stage are they discovered, and which practice at each stage prevents them?

> [!success]- Solution
> They enter at **process** or **analyze**, when a table is opened and saved in a spreadsheet: a manual, unscripted step, exactly what reproducible practice forbids.[^sandve] They are discovered at **reuse**, by others, years later. Prevention: at collect, keep gene identifiers as stable accessions next to symbols ([[Identifier Mapping]]); at process, transform tables with scripts, never by hand; at share, deposit plain-text files whose checksums were recorded before any manual opening ([[Data Integrity]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the seven stages in order and say what each one is for.
- [ ] 2 Understood: I can explain why early decisions (consent, metadata, formats) constrain later stages, and the difference between irreplaceable and regenerable data.
- [ ] 3 Practiced: I can audit a project's open decisions per stage, by hand or with the code above.
- [ ] 4 Applied: I mapped [[10-genomic-pipeline]] onto the cycle, with an owner and a list of decisions for each stage.
- [ ] 5 Explained: I can teach why the cycle orders decisions rather than weeks, and trace a real data error to the stage where it entered.

## References

[^rdmkit]: [[ELIXIR RDMkit]], "Data life cycle" section (stages plan, collect, process, analyse, preserve, share, reuse; the plan stage includes the data management plan).
[^michener]: [[Michener 2015 - Ten Simple Rules for Creating a Good Data Management Plan]], *PLoS Computational Biology*, Rule 2 (identify the data: types, sources, volume, formats) and Rule 9 (assign roles and responsibilities).
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology*, Rules 1 and 2.
[^wilson]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], *PLoS Computational Biology*, "What not to put under version control".
[^fair]: [[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]], *Scientific Data*.
[^nih]: [[NIH 2020 - Final NIH Policy for Data Management and Sharing]], NOT-OD-21-013, sharing timeline.
[^ziemann]: [[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]], *Genome Biology*.
