---
aliases:
  - Reproducible Computational Research
  - Rerunnable Analysis
  - Reproductibilité computationnelle
tags:
  - type/concept
  - domain/scientific-practice
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Version Control]]"
  - "[[Command-Line Interface]]"
  - "[[Random Number Generation]]"
  - "[[Hash Function]]"
  - "[[Replicability]]"
related:
  - "[[Dependency Management]]"
  - "[[Container]]"
  - "[[Software Environment Management]]"
  - "[[Workflow Management System]]"
  - "[[Bioinformatics Pipeline]]"
  - "[[Continuous Integration]]"
  - "[[Software Documentation]]"
  - "[[Software Release]]"
  - "[[Computational Notebook]]"
  - "[[Floating-Point Arithmetic]]"
  - "[[Data Integrity]]"
  - "[[Data Provenance]]"
  - "[[Research Compendium]]"
  - "[[Open Science]]"
projects:
  - "[[10-genomic-pipeline]]"
  - "[[07-evolution-simulator]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Reproducibility and Replicability in Science (National Academies)]]"
  - "[[Peng 2011 - Reproducible Research in Computational Science]]"
  - "[[Wilson 2017 - Good Enough Practices in Scientific Computing]]"
  - "[[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]]"
  - "[[Pimentel 2019 - A Large-Scale Study About Quality and Reproducibility of Jupyter Notebooks]]"
  - "[[Python Documentation]]"
  - "[[Bioinformatics Data Skills (Buffalo)]]"
  - "[[The Turing Way]]"
---

# Computational Reproducibility

> [!abstract]
> An analysis is computationally reproducible when someone else, or you next year, can rerun it from the raw data with one command and get the same outputs. Five habits get you there: script every step, never edit data by hand, record versions, seed every random draw, and check the rerun by hashing the outputs.

## Definition

**Computational reproducibility** is obtaining consistent results using the same input data, computational steps, methods, code and conditions of analysis.[^nasem] It differs from [[Replicability]], which asks whether new data answer the same question the same way.[^nasem] Its strictest form is **bitwise reproducibility**: the rerun writes byte-identical files, which you verify by comparing cryptographic digests such as SHA-256 ([[Hash Function]]). Weaker forms accept numbers equal within a stated tolerance, or the same conclusion.

## Why it matters

- A bioinformatics result is the output of raw data, code, parameters, software versions, reference files and random seeds. Change one silently (a new [[Reference Genome]] release, a library update) and the numbers change.
- The first person to rerun your analysis is you: after a bug fix, a reviewer's request or one more sample.
- Manual steps fail silently. Spreadsheets convert gene symbols such as SEPT2 and MARCH1 into dates; Ziemann et al. found such errors in 19.6% of the papers with Excel gene lists they screened.[^ziemann]
- Sharing is not enough. Of the public Jupyter notebooks a large study tried to re-execute, about 24% ran without errors and about 4% gave the same results.[^pimentel]
- In the Lab, [[10-genomic-pipeline]] must rerun from a clean clone with one command, and [[07-evolution-simulator]] must give the same trajectory for the same seed.

## Core (L2)

### How reproducible is a paper?

Peng describes reproducibility as a spectrum, and as the minimum standard for judging a claim when full independent replication is not feasible.[^peng]

```mermaid
flowchart LR
    A["Publication only<br/>(not reproducible)"] --> B["+ code"] --> C["+ code and data"] --> D["Linked and executable<br/>code and data"] --> E["Full replication<br/>(gold standard)"]
```

Unlike a bench experiment, a computation can in principle log every step it takes,[^peng] so reaching the fourth box is a matter of habits, not of luck.

### The rules that make an analysis rerunnable

Sandve and colleagues condensed reproducible computational research into ten rules.[^sandve] Grouped into habits:

| Habit | Sandve rules | In practice | Detailed in |
|---|---|---|---|
| **Script every step** | 1: keep track of how every result was produced; 8, 9: hierarchical output, statements linked to results | One entry point (`make`, `run.sh`, a workflow) goes from raw data to every table and figure; no number is typed into the manuscript by hand | [[Workflow Management System]], [[Bioinformatics Pipeline]], [[Command-Line Interface]] |
| **No manual edits** | 2: avoid manual data manipulation steps | Raw data are read-only; every filter, rename or fix is a line of code | [[Data Integrity]] |
| **Record versions** | 3: archive exact versions of external programs; 4: version control all custom scripts | Commit hash of the code; lock file or container digest for the environment; release numbers of references and databases | [[Version Control]], [[Dependency Management]], [[Container]], [[Software Environment Management]] |
| **Record seeds** | 6: note the random seeds | One seeded generator per run, seed written next to the results | [[Random Number Generation]] |
| **Keep what is behind each figure** | 5: intermediate results in standard formats; 7: raw data behind plots | Each plot has the table it was drawn from | [[Research Compendium]] |
| **Share** | 10: public access to scripts, runs and results | Public repository, release, data accessions | [[Open Science]] |

Raw data should never change, and intermediate files that can be regenerated need not be kept under version control:[^wilson17] regenerate them, do not curate them. Makefiles and robust shell scripts are the simplest entry points;[^buffalo] workflow managers add caching, parallelism and provenance.

### Hidden inputs: why "same code" is not enough

A rerun differs whenever the output depends on something you did not record. The usual culprits:

| Hidden input | Symptom | Fix |
|---|---|---|
| Unseeded random generator | Bootstrap intervals, subsamples or clusters change at each run | Seed once, write the seed with the results[^sandve] |
| String hash randomization (`PYTHONHASHSEED`): Python salts `str` hashes per process[^pydocs] | The iteration order of a `set` changes between runs, so do row order and every random draw that follows | Sort before iterating; never build output from a `set` |
| Directory order: `os.listdir` returns entries in arbitrary order[^pydocs] | Files processed in a different order | `sorted(path.iterdir())` |
| Clock, user or absolute paths written into outputs | Different files every run, identical numbers | Write them to a log, not to result files |
| Parallel floating-point sums | Last digits differ with the number of threads | Fixed reduction order, or compare with a tolerance ([[Floating-Point Arithmetic]]) |
| "Latest" reference or database | Same command, new annotation | Pin the release and record its checksum |
| Notebook hidden state | Cells run out of order give results the saved notebook cannot reproduce[^pimentel] | Restart and run all, or move code to scripts ([[Computational Notebook]]) |

### Checking: hash the outputs

To test reproducibility, rerun in a fresh process and compare the SHA-256 digest of every output file. Equal digests mean byte-identical files; a manifest of digests, one line per file, turns the check into one command ([[Data Integrity]]).

## Advanced (L3)

- **Choose the strength of "same" deliberately.** Demand bitwise identity when the environment is the same (same machine, same container): any difference is then a bug or a hidden input. Across platforms, BLAS libraries or thread counts, compare numbers with a stated tolerance ([[Floating-Point Arithmetic]]). Across tool versions, ask whether the conclusion holds: that is robustness, closer to [[Replicability]].
- **Versions inside the language too.** Python guarantees that `random.random()` gives the same sequence for the same seed across versions, but not the other functions of the `random` module;[^pydocs] NumPy's `Generator` may change its streams between versions ([[Random Number Generation]]). Recording the interpreter and library versions is part of recording the seed.
- **Automate the rerun.** [[Continuous Integration]] can run the pipeline on a small test dataset at every push and compare digests with committed ones. A changed digest is a signal: either an intended change, committed with its explanation, or a regression.
- **Freeze the environment at the right level.** A lock file pins Python packages; a container image digest pins the whole user space ([[Container]], [[Software Environment Management]]); archiving a tagged release with a DOI keeps the code findable after the repository moves ([[Software Release]]).
- **Provenance.** The `run_info.json` written below (input digest, script digest, seed, versions) is a minimal provenance record; [[Data Provenance]] generalizes it to every file of a pipeline, and a [[Research Compendium]] packages the whole study.
- **Reproducible is not correct.** A bug reruns perfectly. Reproducibility is a minimum standard,[^peng] not evidence of correctness; tests check correctness ([[Unit Testing]]). The Turing Way's guide for reproducible research accordingly covers testing next to version control, environments, continuous integration and workflows.[^turing]

## Mathematical representation

Model an analysis as a function
$$R = f(D, C, \theta, E, s, Z),$$
where $D$ is the raw data, $C$ the code version (a commit), $\theta$ the parameters, $E$ the environment (interpreter, libraries, references), $s$ the seed, and $Z$ the **hidden inputs** (clock, hash salt, thread schedule, directory order). A run records $(h(D), C, \theta, E, s)$, with $h$ = SHA-256.

> [!tip] In plain words
> An analysis is like a recipe: the same ingredients in the same kitchen give the same dish. If two runs give different results, at least one of the six inputs has changed, and the hidden ones, $Z$, are the hardest to spot.

- **Bitwise reproducibility:** rerunning with the same recorded inputs gives $R'$ with $h(R') = h(R)$. This holds for every value of $Z$ only if $f$ does not depend on $Z$: the rules (seed, sort, no timestamps in results) remove $Z$ from $f$.
- **Why digests suffice:** if $R' = R$ byte for byte then $h(R') = h(R)$; conversely, two different files share a 256-bit digest with negligible probability, so equal digests are taken as equal files ([[Hash Function]]).
- **Tolerance reproducibility:** $\lVert R' - R \rVert_\infty \le \varepsilon$ for numeric outputs, with $\varepsilon$ stated in advance.
- **Manual edits** add an unrecorded function $g$: the published result is $g(f(\cdot))$, and since $g$ is not in the record, no rerun of $f$ can reproduce it.

## Computational representation

A seeded, versioned analysis script (invented counts), run twice in fresh processes with **different** hash salts, then compared by digest. Standard library only.

```python
import hashlib
import os
import subprocess
import sys
import tempfile
import textwrap
from pathlib import Path

ANALYSIS = textwrap.dedent(r'''
    """analysis.py: log2 fold changes with bootstrap 95% intervals (toy data)."""
    import csv
    import hashlib
    import json
    import math
    import platform
    import random
    import sys
    from pathlib import Path

    SEED = 2013          # rule: record the seed, with the results
    N_BOOT = 2000


    def log2_fold_change(treated, control):
        return math.log2((sum(treated) / len(treated) + 1) / (sum(control) / len(control) + 1))


    def bootstrap_interval(rng, treated, control):
        stats = sorted(log2_fold_change(rng.choices(treated, k=len(treated)),
                                        rng.choices(control, k=len(control)))
                       for _ in range(N_BOOT))
        return stats[int(0.025 * N_BOOT)], stats[int(0.975 * N_BOOT) - 1]


    def main(data_path, out_dir):
        rng = random.Random(SEED)                 # one generator, seeded once
        with open(data_path, newline="") as fh:
            by_gene = {row["gene"]: row for row in csv.DictReader(fh, delimiter="\t")}
        genes = sorted(by_gene)                   # fixed order, never a set
        out_dir.mkdir(parents=True, exist_ok=True)
        with open(out_dir / "results.tsv", "w", newline="") as fh:
            fh.write("gene\tlog2fc\tlow\thigh\n")
            for gene in genes:
                row = by_gene[gene]
                control = [int(row[c]) for c in ("c1", "c2", "c3")]
                treated = [int(row[t]) for t in ("t1", "t2", "t3")]
                low, high = bootstrap_interval(rng, treated, control)
                fc = log2_fold_change(treated, control)
                fh.write(f"{gene}\t{fc:.6f}\t{low:.6f}\t{high:.6f}\n")
        info = {"seed": SEED, "n_boot": N_BOOT, "python": platform.python_version(),
                "input_sha256": hashlib.sha256(data_path.read_bytes()).hexdigest(),
                "script_sha256": hashlib.sha256(Path(__file__).read_bytes()).hexdigest()}
        (out_dir / "run_info.json").write_text(json.dumps(info, indent=1, sort_keys=True) + "\n")


    if __name__ == "__main__":
        main(Path(sys.argv[1]), Path(sys.argv[2]))
''')

work = Path(tempfile.mkdtemp())
data = work / "expression.tsv"            # invented raw counts, then made read-only
data.write_text("gene\tc1\tc2\tc3\tt1\tt2\tt3\n"
                "TP53\t120\t135\t110\t60\t72\t55\n"
                "MYC\t40\t38\t45\t160\t150\t172\n"
                "GAPDH\t900\t880\t910\t905\t890\t915\n"
                "EGFR\t15\t22\t18\t30\t41\t35\n"
                "ACTB\t700\t720\t690\t710\t705\t698\n")
data.chmod(0o444)


def sha256(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def run(script_text: str, out: str, hashseed: int) -> dict[str, str]:
    """Run a script in a fresh process and return the SHA-256 of each output file."""
    script = work / f"{out}.py"
    script.write_text(script_text)
    env = {**os.environ, "PYTHONHASHSEED": str(hashseed)}
    subprocess.run([sys.executable, str(script), str(data), str(work / out)],
                   check=True, env=env)
    return {p.name: sha256(p)[:16] for p in sorted((work / out).iterdir())}


first = run(ANALYSIS, "run1", hashseed=1)
second = run(ANALYSIS, "run2", hashseed=2)
print(first)
print("byte-identical:", first == second)
print((work / "run1" / "results.tsv").read_text(), end="")
```

```text
{'results.tsv': '411c0e899ee32a4b', 'run_info.json': 'c51f535615e0fec6'}
byte-identical: True
gene	log2fc	low	high
ACTB	0.002047	-0.031305	0.030835
EGFR	0.910203	0.591915	1.234465
GAPDH	0.010675	-0.018664	0.040070
MYC	1.944561	1.799586	2.091024
TP53	-0.953706	-1.183757	-0.721167
```

The two runs are byte-identical although each process had a different hash salt: the script never lets $Z$ in. `run_info.json` records the Python version (3.13 here), so its digest differs on another interpreter by design, and `results.tsv` may too (see Advanced). Fixed-width float formatting (`:.6f`) keeps the text output stable.

## Worked example

> [!example] Auditing "how I made Figure 2" (invented project notes)
> 1. "Downloaded the latest human annotation." No release recorded: **record versions**, pin the release and its checksum.
> 2. "Opened `counts.csv` in a spreadsheet, deleted the low-count genes, saved." A manual edit, and a spreadsheet that may turn SEPT2 into a date:[^ziemann] **no manual edits**, the filter becomes code (Exercise 3).
> 3. "Ran `python de.py`." No package versions: a lock file or container digest.
> 4. "Bootstrap intervals in a notebook, cells re-run until it worked." Unseeded draws and hidden state: **seed**, and restart-and-run-all or a script.
> 5. "Copied the numbers into the manuscript." **Script every step**: the table in the paper is generated.
>
> What do the hidden inputs actually do? Break the script of the previous section on purpose, then rerun:
>
> ```python
> def patch(text: str, old: str, new: str) -> str:
>     assert old in text, old
>     return text.replace(old, new)
>
>
> SET_ORDER = patch(ANALYSIS, "genes = sorted(by_gene)", "genes = set(by_gene)")
> BROKEN = patch(patch(patch(SET_ORDER,
>     "rng = random.Random(SEED)", "rng = random.Random()"),              # no seed
>     "import csv\n", "import csv\nimport time\n"),
>     '"seed": SEED,', '"seed": SEED, "finished": time.time(),')         # timestamp
>
> a, b = run(BROKEN, "broken1", hashseed=1), run(BROKEN, "broken2", hashseed=1)
> print("broken script, same hash seed:", {f: a[f] == b[f] for f in a})
> c, d = run(SET_ORDER, "order1", hashseed=1), run(SET_ORDER, "order2", hashseed=2)
> e = run(SET_ORDER, "order3", hashseed=1)
> print("set order, PYTHONHASHSEED 1 vs 2:", c == d, "| 1 vs 1:", c == e)
> for out in ("order1", "order2"):
>     genes = [line.split("\t")[0] for line in (work / out / "results.tsv").read_text().splitlines()[1:]]
>     print(out, genes)
> ```
>
> ```text
> broken script, same hash seed: {'results.tsv': False, 'run_info.json': False}
> set order, PYTHONHASHSEED 1 vs 2: False | 1 vs 1: True
> order1 ['EGFR', 'GAPDH', 'MYC', 'TP53', 'ACTB']
> order2 ['GAPDH', 'MYC', 'EGFR', 'TP53', 'ACTB']
> ```
>
> Without a seed the numbers change; with a timestamp the metadata change even when the numbers do not. The `set` bug is the treacherous one: it passes every check run with a fixed `PYTHONHASHSEED`, and fails as soon as the salt changes, which by default happens at every new process. Because the generator is shared across genes, a different gene order also changes every bootstrap interval, not just the row order.

## Common misconceptions

> [!warning] "I used Git, so my analysis is reproducible"
> [[Version Control]] records the code, one of six inputs. Without the data digests, the environment, the parameters and the seed, the same commit can produce different results.[^sandve]

> [!warning] "Setting a seed makes a script deterministic"
> The seed fixes the random stream, not the order in which the stream is consumed. Iterating over a `set`, listing a directory or running threads can reorder the draws, as the broken script shows.

> [!warning] "Reproducible means correct"
> A wrong normalization reruns as reliably as a right one. Reproducibility makes errors findable and fixable;[^peng] tests and review find them.

> [!warning] "Bitwise identity is always the goal"
> Across platforms or thread counts floating-point results can legitimately differ in the last digits ([[Floating-Point Arithmetic]]). Demand bitwise identity within one environment, and a stated tolerance across environments.

## Exercises

> [!question] Exercise 1 (L2)
> Place each case on Peng's spectrum: (a) a paper whose methods section names the tools; (b) a GitHub link to the scripts, data "available on request"; (c) scripts plus a GEO accession; (d) scripts, data accession, container image and a Makefile that regenerates every figure; (e) another lab collects new samples and finds the same effect.

> [!success]- Solution
> (a) Publication only. (b) Publication plus code. (c) Code and data. (d) Linked and executable code and data, the most reproducible level short of replication.[^peng] (e) Full replication: new data, so it tests [[Replicability]], not reproducibility.[^nasem]

> [!question] Exercise 2 (L2)
> For the script of the Computational representation, which digests (`results.tsv`, `run_info.json`) change if you: (a) add a comment to the script; (b) change `SEED`; (c) rerun next week; (d) fix a typo in one count of `expression.tsv`?

> [!success]- Solution
> (a) Only `run_info.json`, through `script_sha256`: the computation is unchanged. (b) Both: new seed field, new bootstrap draws. (c) Neither: no clock enters the outputs. (d) Both: `input_sha256` changes, and the fold change of that gene changes. The record makes each cause visible, which is the point of writing digests next to results.

> [!question] Exercise 3 (L2, Python)
> Replace step 2 of the worked example (deleting low-count genes in a spreadsheet) by code: keep the genes of `expression.tsv` whose total count is at least 200, without modifying the raw file.

> [!success]- Solution
> ```python
> import csv
>
> MIN_TOTAL = 200                      # the filter rule, in code, not in a spreadsheet
> with open(data, newline="") as fh:
>     rows = list(csv.DictReader(fh, delimiter="\t"))
> kept = [r for r in rows if sum(int(v) for k, v in r.items() if k != "gene") >= MIN_TOTAL]
> print("kept   :", [r["gene"] for r in kept])
> print("removed:", sorted(r["gene"] for r in rows if r not in kept))
> ```
> ```text
> kept   : ['TP53', 'MYC', 'GAPDH', 'ACTB']
> removed: ['EGFR']
> ```
> The threshold is now a named parameter that can be logged, reviewed and changed; the raw file stays read-only; and gene symbols never pass through a spreadsheet.[^sandve][^ziemann]

> [!question] Exercise 4 (L3, Python)
> Write `write_manifest(folder)` producing a `MANIFEST.sha256` in the format read by `sha256sum -c`, and `verify(manifest, folder)` returning the files whose digest changed. Check `run2` against the manifest of `run1`, then simulate a manual edit.

> [!success]- Solution
> ```python
> def write_manifest(folder: Path) -> Path:
>     """One 'digest  name' line per file, the format read by `sha256sum -c`."""
>     lines = [f"{sha256(p)}  {p.name}" for p in sorted(folder.iterdir()) if p.name != "MANIFEST.sha256"]
>     manifest = folder / "MANIFEST.sha256"
>     manifest.write_text("\n".join(lines) + "\n")
>     return manifest
>
>
> def verify(manifest: Path, folder: Path) -> list[str]:
>     """Names of files whose current digest differs from the manifest."""
>     bad = []
>     for line in manifest.read_text().splitlines():
>         digest, name = line.split("  ", 1)
>         if sha256(folder / name) != digest:
>             bad.append(name)
>     return bad
>
>
> manifest = write_manifest(work / "run1")
> print(manifest.read_text(), end="")
> print("run2 against run1's manifest:", verify(manifest, work / "run2"))
> with open(work / "run2" / "results.tsv", "a") as fh:
>     fh.write("BRCA1\t0.0\t0.0\t0.0\n")          # a silent manual edit
> print("after a manual edit:", verify(manifest, work / "run2"))
> ```
> ```text
> 411c0e899ee32a4b9a61ef562272c0ea61b64bb5c40683aca29fab0d325cee4a  results.tsv
> c51f535615e0fec66635b97b0b03fa8a7c5053b0b7c5d3656167efe4c00bc1dd  run_info.json
> run2 against run1's manifest: []
> after a manual edit: ['results.tsv']
> ```
> The manifest is sorted, so it is itself reproducible. Committing it next to the code makes "same results" checkable by anyone, and a CI job can run `verify` after each rerun ([[Continuous Integration]]).

## Mastery checklist

- [ ] 1 Recognized: I can define computational reproducibility and distinguish it from replicability.
- [ ] 2 Understood: I can state the habits (scripted steps, no manual edits, versions, seeds) with the Sandve rules behind them, and place a paper on Peng's spectrum.
- [ ] 3 Practiced: I can write a seeded script whose rerun is byte-identical, prove it with SHA-256 digests, and find the hidden input that breaks it.
- [ ] 4 Applied: [[10-genomic-pipeline]] reruns from a clean clone with one command, and a committed manifest of digests is checked in CI.
- [ ] 5 Explained: I can teach the levels of sameness (bitwise, tolerance, conclusion), why seeds and versions go together, and why reproducible does not mean correct.

## References

[^nasem]: [[Reproducibility and Replicability in Science (National Academies)]], definitions of reproducibility and replicability.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology*, rules 1 to 10.
[^peng]: [[Peng 2011 - Reproducible Research in Computational Science]], *Science*, figure 1 and text.
[^wilson17]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], *PLoS Computational Biology*, "What not to put under version control".
[^ziemann]: [[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]], *Genome Biology*.
[^pimentel]: [[Pimentel 2019 - A Large-Scale Study About Quality and Reproducibility of Jupyter Notebooks]], MSR 2019.
[^pydocs]: [[Python Documentation]], Python 3.13.
[^buffalo]: [[Bioinformatics Data Skills (Buffalo)]], O'Reilly (2015).
[^turing]: [[The Turing Way]], guide for reproducible research.
