---
aliases:
  - Project Layout
  - Project Directory Structure
  - Organizing Computational Projects
  - Organisation d'un projet computationnel
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[File System]]"
  - "[[Unix Shell]]"
  - "[[Version Control]]"
  - "[[Research Data Life Cycle]]"
related:
  - "[[Electronic Lab Notebook]]"
  - "[[Data Integrity]]"
  - "[[Software Documentation]]"
  - "[[Computational Reproducibility]]"
  - "[[Research Compendium]]"
  - "[[Bioinformatics Pipeline]]"
  - "[[Pipeline Configuration]]"
  - "[[Data Provenance]]"
projects:
  - "[[10-genomic-pipeline]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[Noble 2009 - A Quick Guide to Organizing Computational Biology Projects]]"
  - "[[Wilson 2017 - Good Enough Practices in Scientific Computing]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Bioinformatics Data Skills (Buffalo)]]"
---

# Computational Project Organization

> [!abstract]
> Give every kind of file its own place: raw data that never change, code under version control, results that can always be regenerated and are filed by date, and notes that say what was done and why, so that a stranger, or you in a year, can follow the project.

## Definition

**Computational project organization** is the arrangement of the files of one research project in a directory structure, with naming rules, that separates raw data, code, results and documentation. Its test, in Noble's formulation: someone unfamiliar with the project should be able to look at the files and understand in detail what was done and why.[^noble] A widely taught layout puts text documents in `doc/`, raw data and metadata in `data/`, files generated during cleanup and analysis in `results/`, the project's source code in `src/` and external scripts or compiled programs in `bin/`, and names every file after its content or function.[^wilsonorg]

## Why it matters

- **Projects are redone.** Data are corrected and parameters change, so an analysis is rerun many times; a layout built for rerunning makes that cheap.[^noble]
- **The layout decides what Git tracks.** Code belongs in [[Version Control]]; raw data, regenerable files and large files do not,[^wilsonvc] which is easiest when they live in separate directories.
- **It is where provenance starts.** A results directory that contains the command which produced it answers "how was this made?", the first rule of reproducible computational research.[^sandve]
- **Bioinformatics data are big and shared.** Raw reads must be protected ([[Data Integrity]]) and may sit on other storage tiers ([[File System]]); a clear layout lets scripts find them by stable relative paths.
- Every Lab repository follows this layout; [[10-genomic-pipeline]] applies it to real sequencing data.[^buffalo]

## Core (L2)

```mermaid
flowchart LR
    D["data/<br>raw data + metadata<br>read-only"] --> R["results/YYYY-MM-DD-slug/<br>outputs + run.sh<br>regenerable"]
    S["src/<br>project code<br>in Git"] --> R
    B["bin/<br>external tools"] --> R
    R --> P["doc/<br>notebook, manuscript"]
    S -.->|commit id recorded in| P
```

Six rules turn the layout into a working habit.

1. **Raw data are sacred.** Files in `data/` are stored as received, with their metadata, and made read-only ([[File System]]); every transformation writes a new file under `results/`. Raw data should not change, which is also why they need no version tracking.[^wilsonvc]
2. **Data and results are filed chronologically.** The data area holds fixed datasets and the results area tracks computational experiments, both organized by date;[^noble] name subdirectories `YYYY-MM-DD-slug` (zero-padded year, month, day), the only order in which alphabetical sorting equals chronological sorting (Exercise 2).
3. **Every results directory says how it was made.** It contains the script (`run.sh`) that regenerates everything in it, so that no result depends on an unrecorded command or a manual edit.[^sandve]
4. **Code lives in `src/`, under Git.** Results record which commit of `src/` produced them ([[Electronic Lab Notebook]]).
5. **Names describe content or function**,[^wilsonorg] not versions: `trim_adapters.py`, not `script2_final.py`. Versions are Git's job.
6. **The notebook in `doc/` connects everything**: dated entries saying what was run, why, and what was concluded ([[Electronic Lab Notebook]]).

Hierarchical output, from a summary down to per-sample details, makes results inspectable at increasing depth.[^sandve]

## Advanced (L3)

- **From dated scripts to workflows.** When results depend on other results (counts on alignments, figures on counts), the `run.sh` files form a dependency graph. A [[Workflow Management System]] makes that graph explicit and reruns only what changed; sample sheets, parameters and reference paths then move out of the code into configuration ([[Pipeline Configuration]]), and the layout becomes that of a [[Bioinformatics Pipeline]].
- **Storage tiers.** On a cluster, `data/` may be a symbolic link to read-only project storage and intermediate results may live on scratch space, while `src/`, `doc/` and small results stay in the backed-up home or project directory ([[File System]], [[Data Backup]]).
- **Packaging for others.** At publication, the same layout, plus an environment specification and a license, becomes a [[Research Compendium]] that others can download and rerun ([[Computational Reproducibility]]).
- **Formal check.** The rules imply an invariant that software can verify: every result descends only from raw data and code (Mathematical representation, Exercise 4).

## Mathematical representation

Let $F$ be the files of the project, partitioned into raw data $D$, code $S$, results $R$ and documentation. Provenance is a directed acyclic graph on $F$: an edge $u \to f$ means $u$ was an input of the step that produced $f$. Write $\mathrm{pa}(f)$ for the parents of $f$ and define its **roots**
$$\rho(f) = \begin{cases} \{f\} & \text{if } \mathrm{pa}(f) = \varnothing,\\ \bigcup_{u \in \mathrm{pa}(f)} \rho(u) & \text{otherwise.} \end{cases}$$

> [!tip] In plain words
> To find where a file comes from, look at the files it was made from, then at what those were made from, and so on. Files made from nothing else are the roots; $\bigcup$ gathers those found along every branch.

The layout is sound when every result is traceable:
$$\forall f \in R:\ \rho(f) \subseteq D \cup S.$$

> [!tip] In plain words
> For every result file ($\forall$ means "for every"), go back to its starting points. All of them must be raw data or code of the project; $\subseteq$ means "is contained in".

A root outside $D \cup S$ (a hand-edited spreadsheet on a desktop, a file downloaded without a record) is a break in provenance ([[Data Provenance]]). Dated names make a second property checkable: if names are $d$-$s$ with $d$ a zero-padded date, lexicographic order on names equals chronological order on $d$.

## Computational representation

A skeleton generator, run on an invented project. It refuses to overwrite an existing directory, writes a README in each directory, ignores data and outputs in Git while keeping each `run.sh`, and makes a delivery read-only:

```python
import datetime
import shutil
import stat
from pathlib import Path

DIRS = {
    "data": "Raw data and their metadata, as received. Read-only, never edited.",
    "results": "One dated subdirectory per computational experiment. Regenerable.",
    "src": "Source code of this project, under version control.",
    "bin": "External scripts and compiled programs.",
    "doc": "Notebook, notes and manuscripts.",
}
GITIGNORE = "data/*\n!data/README.md\nresults/*/*\n!results/*/run.sh\n"


def make_project(root: Path, title: str, today: datetime.date) -> Path:
    """Create the skeleton; refuse to touch an existing directory."""
    root.mkdir(parents=True, exist_ok=False)
    for name, purpose in DIRS.items():
        (root / name).mkdir()
        (root / name / "README.md").write_text(f"# {name}/\n\n{purpose}\n")
    (root / "README.md").write_text(f"# {title}\n\nStarted {today.isoformat()}. "
                                    "Layout: see the README of each directory.\n")
    (root / ".gitignore").write_text(GITIGNORE)
    (root / "doc" / "notebook.md").write_text(f"# Notebook\n\n## {today.isoformat()}\n\n"
                                              "Created the project skeleton.\n")
    return root


def new_result(root: Path, slug: str, today: datetime.date, command: str) -> Path:
    """results/YYYY-MM-DD-slug/ holding the script that produces its content."""
    out = root / "results" / f"{today.isoformat()}-{slug}"
    out.mkdir()
    (out / "run.sh").write_text(f"#!/bin/sh\n# Regenerates every file in this directory.\nset -eu\n{command}\n")
    return out


def freeze(path: Path) -> None:
    """Remove all write bits from a directory tree (see File System)."""
    for p in [*path.rglob("*"), path]:
        p.chmod(p.stat().st_mode & ~(stat.S_IWUSR | stat.S_IWGRP | stat.S_IWOTH))


def remove(path: Path) -> None:
    """Delete a demo project, restoring write permission first."""
    if path.exists():
        for p in [path, *path.rglob("*")]:
            p.chmod(p.stat().st_mode | stat.S_IWUSR)
        shutil.rmtree(path)


def show(root: Path) -> None:
    for p in sorted(root.rglob("*")):
        depth = len(p.relative_to(root).parts) - 1
        mode = stat.filemode(p.stat().st_mode) if p.is_relative_to(root / "data") else ""
        print(f"{'    ' * depth}{p.name}{'/' if p.is_dir() else ''}  {mode}".rstrip())


day = datetime.date(2026, 12, 22)
proj = Path("heat-shock-rnaseq")
remove(proj)
make_project(proj, "Heat shock RNA-seq in yeast (invented project)", day)
delivery = proj / "data" / "2026-12-01-facility"
delivery.mkdir()
(delivery / "S1_R1.fastq.gz").write_bytes(b"")     # stand-in for a delivered file
freeze(delivery)
new_result(proj, "fastqc", day, "fastqc -o . ../../data/2026-12-01-facility/*.fastq.gz")
show(proj)
```

```text
.gitignore
README.md
bin/
    README.md
data/  drwxr-xr-x
    2026-12-01-facility/  dr-xr-xr-x
        S1_R1.fastq.gz  -r--r--r--
    README.md  -rw-r--r--
doc/
    README.md
    notebook.md
results/
    2026-12-22-fastqc/
        run.sh
    README.md
src/
    README.md
```

Git then sees exactly the files that should be versioned. After adding one output file by hand to the results directory:

```console
$ cd heat-shock-rnaseq && touch results/2026-12-22-fastqc/S1_R1_fastqc.html
$ git init -q && git status --short --untracked-files=all
?? .gitignore
?? README.md
?? bin/README.md
?? data/README.md
?? doc/README.md
?? doc/notebook.md
?? results/2026-12-22-fastqc/run.sh
?? results/README.md
?? src/README.md
$ git check-ignore -v results/2026-12-22-fastqc/S1_R1_fastqc.html data/2026-12-01-facility/S1_R1.fastq.gz
.gitignore:3:results/*/*	results/2026-12-22-fastqc/S1_R1_fastqc.html
.gitignore:1:data/*	data/2026-12-01-facility/S1_R1.fastq.gz
```

`results/*/*` ignores the content of each dated directory but not the directory itself, so `!results/*/run.sh` can re-include the script; a pattern `results/` would have hidden the scripts too.

## Worked example

> [!example] Reorganizing an invented messy folder
> A student's folder contains: `reads.fq.gz`, `analysis.py`, `analysis_final_v3.py`, `counts.xlsx` (gene names corrected by hand), `fig1.png`, `notes.docx` and a downloaded `fastqc` program.
>
> | Before | After | Why |
> |---|---|---|
> | `reads.fq.gz` | `data/2026-12-01-facility/S1_R1.fastq.gz`, read-only, with the facility's checksum list | raw data are sacred |
> | `analysis.py`, `analysis_final_v3.py` | `src/count_reads.py`, history in Git | names describe function; versions are Git's job |
> | `counts.xlsx` (hand-edited) | `results/2026-12-22-counts/counts.tsv` + `run.sh` | a hand edit is not regenerable; redo it as a scripted step |
> | `fig1.png` | `results/2026-12-23-figures/volcano.png` + `run.sh` | every result says how it was made |
> | `notes.docx` | `doc/notebook.md`, dated entries | plain text, under Git, readable by anyone |
> | `fastqc` | `bin/` or, better, a pinned environment | external tools are not project code |
>
> The hand-edited spreadsheet is the real problem: until the correction is a script, `fig1.png` descends from a file that cannot be regenerated ($\rho(f) \not\subseteq D \cup S$).

## Common misconceptions

> [!warning] "Put everything in Git, data included"
> Version control is built for text that changes. Raw data should not change, regenerable files need no tracking, and large files do not fit version control systems.[^wilsonvc] Track code and documentation; protect data with permissions and checksums ([[Data Integrity]]).

> [!warning] "A result I fixed by hand is still a result"
> It is no longer reproducible: the next rerun silently undoes the fix. Manual data manipulation is what reproducible practice tells you to avoid;[^sandve] turn the fix into a script.

> [!warning] "`final_v2` and `final_v3` are a version history"
> They record neither what changed nor why, and nobody knows which one produced the figure. Use [[Version Control]] for code and dated results directories for outputs.

## Exercises

> [!question] Exercise 1 (L2)
> Where does each file go: a sample sheet from the facility; a Snakemake file you wrote; a reference genome downloaded from Ensembl; an HTML quality-control report; a draft manuscript; a conda environment file; a precompiled aligner binary?

> [!success]- Solution
> Sample sheet: `data/` with the delivery (metadata of raw data). Snakemake file: `src/` (project code, in Git). Reference genome: `data/` in its own dated directory with its source URL and checksum, read-only, since it is an input you did not produce. QC report: `results/YYYY-MM-DD-qc/`. Manuscript: `doc/`. Environment file: project root or `src/`, in Git ([[Dependency Management]]). Aligner binary: `bin/`, or better a pinned environment.

> [!question] Exercise 2 (L2)
> Explain the output below (lines 2 and 3 of the block run after the generator), and why the date goes first in a directory name.
> ```python
> iso = ["2026-12-22-fastqc", "2026-01-05-pilot", "2025-11-30-design"]
> day_first = ["22-12-2026-fastqc", "05-01-2026-pilot", "30-11-2025-design"]
> print(sorted(iso))
> print(sorted(day_first))
> ```

> [!success]- Solution
> ```text
> ['2025-11-30-design', '2026-01-05-pilot', '2026-12-22-fastqc']
> ['05-01-2026-pilot', '22-12-2026-fastqc', '30-11-2025-design']
> ```
> String sorting compares character by character from the left. With year, then month, then day, all zero-padded, the most significant unit comes first, so alphabetical order is chronological order; `ls` then lists experiments in the order they were done. Day-first names sort by day of the month. Putting the date before the slug keeps the whole directory in time order.

> [!question] Exercise 3 (L2, Python)
> Using `proj` and `Path` from the generator, write `undocumented(root)` that lists results directories without a `run.sh`. Test it after creating an empty `results/2026-12-23-quick-test`.

> [!success]- Solution
> ```python
> def undocumented(root: Path) -> list[str]:
>     """Result directories that do not contain the script that produced them."""
>     return [d.name for d in sorted((root / "results").iterdir())
>             if d.is_dir() and not (d / "run.sh").exists()]
>
>
> (proj / "results" / "2026-12-23-quick-test").mkdir(exist_ok=True)
> print(undocumented(proj))
> ```
> Output: `['2026-12-23-quick-test']`. Run such a check before each commit: an undocumented directory is either deleted or given its script.

> [!question] Exercise 4 (L3, Python)
> Implement $\rho(f)$ and the soundness check of the Mathematical representation on the invented provenance below. Which result is untraceable, and why?

> [!success]- Solution
> ```python
> def roots(f: str, parents: dict[str, list[str]]) -> set[str]:
>     """Files with no recorded parents from which f is derived."""
>     if not parents.get(f):
>         return {f}
>     return set().union(*(roots(p, parents) for p in parents[f]))
>
>
> def untraceable(parents: dict[str, list[str]]) -> dict[str, set[str]]:
>     """Derived files whose ancestry leaves data/ and src/."""
>     bad = {}
>     for f in parents:
>         outside = {r for r in roots(f, parents) if not r.startswith(("data/", "src/"))}
>         if outside:
>             bad[f] = outside
>     return bad
>
>
> parents = {  # invented provenance of three results
>     "results/2026-12-22-counts/counts.tsv": ["data/2026-12-01-facility/S1_R1.fastq.gz", "src/count.py"],
>     "results/2026-12-23-de/de.tsv": ["results/2026-12-22-counts/counts.tsv", "src/de.py"],
>     "results/2026-12-23-de/volcano.png": ["results/2026-12-23-de/de.tsv", "~/Desktop/genes_fixed.xlsx"],
> }
> print(untraceable(parents))
> ```
> Output: `{'results/2026-12-23-de/volcano.png': {'~/Desktop/genes_fixed.xlsx'}}`. The counts and the differential expression table descend only from raw data and code. The volcano plot also depends on a spreadsheet outside the project with no recorded origin: if that file changes or disappears, the figure cannot be regenerated. Workflow engines and provenance records automate this check ([[Data Provenance]]).

> [!question] Exercise 5 (L3)
> Your cluster offers a small backed-up home, a large read-only-capable project space without backup, and a fast scratch space purged after 30 days. Map the layout onto these tiers.

> [!success]- Solution
> `data/`: project space, read-only, with a second copy elsewhere (it is not backed up). Intermediate results (BAM, temporary files): scratch, since they are regenerable and large. `src/`, `doc/` and small final results: home (backed up) and Git remote. In the project directory, `data` and a `scratch` entry are symbolic links to the other tiers, so scripts keep using the same relative paths ([[File System]], [[Data Backup]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the directories of the layout and what goes in each.
- [ ] 2 Understood: I can justify each rule (read-only raw data, dated results with their script, code in Git, names by function).
- [ ] 3 Practiced: I can generate a skeleton, write a correct `.gitignore`, and check results for missing scripts or untraceable inputs.
- [ ] 4 Applied: [[10-genomic-pipeline]] follows the layout, and someone else rebuilt one of its figures from the repository alone.
- [ ] 5 Explained: I can teach how the layout evolves into a workflow with configuration and a research compendium, and map it onto cluster storage tiers.

## References

[^noble]: [[Noble 2009 - A Quick Guide to Organizing Computational Biology Projects]], *PLoS Computational Biology*.
[^wilsonorg]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], *PLoS Computational Biology*, project organization recommendations.
[^wilsonvc]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], "What not to put under version control".
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology*, Rules 1, 2 and 8.
[^buffalo]: [[Bioinformatics Data Skills (Buffalo)]], project organization and reproducibility.
