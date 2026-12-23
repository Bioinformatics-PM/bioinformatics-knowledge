---
aliases:
  - ELN
  - Lab Notebook
  - Laboratory Notebook
  - Research Notebook
  - Cahier de laboratoire électronique
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Computational Project Organization]]"
  - "[[Version Control]]"
  - "[[Hash Function]]"
related:
  - "[[Computational Notebook]]"
  - "[[Data Integrity]]"
  - "[[Data Provenance]]"
  - "[[Software Documentation]]"
  - "[[Research Integrity]]"
  - "[[Laboratory Information Management System]]"
  - "[[Computerized System Validation]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Schnell 2015 - Ten Simple Rules for a Computational Biologist's Laboratory Notebook]]"
  - "[[Noble 2009 - A Quick Guide to Organizing Computational Biology Projects]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[FDA 1997 - Electronic Records and Electronic Signatures (21 CFR Part 11)]]"
  - "[[PICS 2021 - Good Practices for Data Management and Integrity]]"
---

# Electronic Lab Notebook

> [!abstract]
> An electronic lab notebook is the dated, append-only record of what you did, when, why, with which inputs and code, and what you concluded, written as you work so that someone else can audit and repeat it.

## Definition

An **electronic lab notebook (ELN)** is a digital record of research organized as dated entries, each written at the time of the work and stating who did what, why, with which materials, what came out and what it means. Entries are added, never silently rewritten: a correction is a new entry that refers to the old one. Purely computational researchers need such a notebook as much as bench scientists, a case argued in a set of ten rules for computational biologists.[^schnell] For computational work an entry also pins the exact inputs, code version, parameters and environment, so that the result can be regenerated.

## Why it matters

- **"How did you get figure 3?"** Months later, Git tells you how the code changed, not which run with which parameters produced the figure, nor why you chose them. Keeping track of how every result was produced, and recording random seeds, are rules of reproducible computational research;[^sandve] the notebook is where that track lives ([[Random Number Generation]]).
- **Handover.** The project should be understandable by someone unfamiliar with it;[^noble] when a student leaves, the notebook is what remains of their reasoning.
- **Institutions have rules.** Which system to use, who owns the notebook and how long it is kept are set by policy: the first rule for a computational biologist's notebook is to learn your institution's or laboratory's notebook policy.[^schnell]
- **Regulated work requires audit trails** (Advanced): clinical genomics and pharmaceutical analyses are inspected record by record.

## Core (L2)

**What an entry contains.**

| Field | Example (invented) | Why |
|---|---|---|
| Date, time, author | 2026-12-02 15:40, A. Martin | attributable, contemporaneous |
| Aim | "Check read quality before trimming" | the *why* that code never records |
| What was done | `results/2026-12-02-fastqc/run.sh`, `src` at commit `3f2a9c1` | regenerable: point to scripts, do not paste them |
| Inputs | `data/2026-12-01-facility/`, manifest `SHA256SUMS` | which exact bytes |
| Software, parameters, seeds | FastQC version, default parameters | the same command on another version may differ |
| Observations | "S7_R2 fails per-base quality" | numbers and failures, not only successes |
| Interpretation, next step | "Trim S7 more aggressively; rerun" | links entries into a line of reasoning |

**Five habits.**

1. **Write at the time**, not at the end of the week: memory rewrites reasons.
2. **Append, do not rewrite.** A wrong conclusion stays visible; the correction is a new dated entry referring to it.
3. **Record failures and dead ends.** They explain why the final method looks the way it does and stop others from repeating them.
4. **Point, do not paste.** Refer to the results directory, commit id and checksum manifest ([[Computational Project Organization]], [[Data Integrity]]); paste only the few numbers that support the conclusion.
5. **Follow the local policy** for the system, access and retention.[^schnell]

**Forms.** A Markdown file `doc/notebook.md` under [[Version Control]] is the minimal ELN: plain text, searchable, diffable, with commit timestamps. Institutional ELN software adds access control, signatures, backups and search across a lab. A [[Computational Notebook]] such as Jupyter is *not* a lab notebook: it shows the current state of some code and outputs, not the dated history of what was tried and why. The records complement each other:

```mermaid
flowchart LR
    E["Notebook entry<br>date, author, aim,<br>observations, conclusion"] -->|commit id| G["src/ in Git<br>what the code was"]
    E -->|results directory| R["results/date-slug/run.sh<br>how outputs were made"]
    E -->|manifest| D["data/ + SHA256SUMS<br>which exact inputs"]
    E -->|refs| E0["earlier entries<br>corrections, reasoning"]
```

## Advanced (L3)

- **What auditable means in law.** For FDA-regulated electronic records, 21 CFR Part 11 requires secure, computer-generated, time-stamped audit trails that independently record the date and time of operator entries and actions that create, modify or delete records, and record changes shall not obscure previously recorded information.[^part11] An "append, do not rewrite" notebook is the informal version of the same idea.
- **ALCOA+.** Regulated records should be attributable, legible, contemporaneous, original, accurate, complete, consistent, enduring and available;[^pics] each attribute maps onto a habit above (author, plain text, written at the time, raw data pointed to, and so on). See [[Data Integrity]].
- **Tamper evidence.** If each entry stores the hash of the previous entry, editing an old entry breaks every later link: a **hash chain**, the structure Git uses for commits ([[Version Control]], [[Hash Function]]). A chain is tamper-*evident*, not tamper-proof: someone with write access can recompute all hashes. The defense is to publish the latest hash somewhere the forger cannot change (a shared remote, a dated email, a signed export): Exercise 4.
- **Beyond the notebook.** Validated ELN systems add electronic signatures and controlled access ([[Computerized System Validation]]); sample tracking belongs to a [[Laboratory Information Management System]], to which notebook entries refer by sample identifier.

## Mathematical representation

A notebook is a sequence of entries $e_1, \dots, e_n$ with $e_i = (i, t_i, a_i, x_i, r_i)$: number, timestamp, author, text and the set $r_i \subseteq \{1, \dots, i-1\}$ of earlier entries it refers to. Timestamps must not decrease: $t_1 \le t_2 \le \dots \le t_n$.

With a cryptographic hash $H$ (SHA-256), a fixed $h_0 = 0^{256}$ and a canonical encoding $\mathrm{enc}$, the chain is
$$h_i = H\bigl(h_{i-1} \,\Vert\, \mathrm{enc}(e_i)\bigr), \quad i = 1, \dots, n.$$

> [!tip] In plain words
> Each fingerprint is computed from the new entry glued ($\Vert$) to the previous fingerprint. Every link therefore depends on all the entries before it: change an old one, and the recomputed fingerprints no longer match from there on.

Each stored record keeps $(e_i, p_i, h_i)$ with $p_i$ the claimed previous hash. The notebook is valid when, for all $i$, $p_i = h_{i-1}$ and $h_i = H(p_i \Vert \mathrm{enc}(e_i))$. Changing $e_j$ changes $h_j$; to stay valid a forger must recompute $h_j, \dots, h_n$, which changes $h_n$. If $h_n$ was published at time $t_n$, the forgery is detected.

## Computational representation

An append-only notebook in JSON Lines, one entry per line, with a SHA-256 chain ([[Hash Function]]); the entries are invented and the timestamps fixed so the output is reproducible:

```python
import hashlib
import json
from pathlib import Path

GENESIS = "0" * 64
FIELDS = ("n", "when", "author", "text", "refs")


def digest(prev: str, entry: dict) -> str:
    """SHA-256 of the previous hash followed by the entry in canonical JSON."""
    payload = json.dumps(entry, sort_keys=True, ensure_ascii=False)
    return hashlib.sha256((prev + payload).encode()).hexdigest()


def append_entry(book: Path, when: str, author: str, text: str, refs: tuple = ()) -> str:
    """Append one entry (never rewrite old ones) and return its hash."""
    lines = book.read_text().splitlines() if book.exists() else []
    prev = json.loads(lines[-1])["hash"] if lines else GENESIS
    entry = {"n": len(lines) + 1, "when": when, "author": author, "text": text, "refs": list(refs)}
    with book.open("a") as fh:
        fh.write(json.dumps({**entry, "prev": prev, "hash": digest(prev, entry)}) + "\n")
    return digest(prev, entry)


def verify(book: Path) -> list[str]:
    """Report entries whose content or position changed after they were written."""
    problems, prev = [], GENESIS
    for line in book.read_text().splitlines():
        r = json.loads(line)
        if r["prev"] != prev:
            problems.append(f"entry {r['n']}: does not follow the previous entry")
        if r["hash"] != digest(r["prev"], {k: r[k] for k in FIELDS}):
            problems.append(f"entry {r['n']}: content changed after it was written")
        prev = r["hash"]
    return problems


book = Path("notebook.jsonl")
book.unlink(missing_ok=True)
# Invented entries; in real use, when = datetime.now(timezone.utc).isoformat(timespec="seconds").
append_entry(book, "2026-12-01T09:14:00+00:00", "A. Martin",
             "Received run 2026-12-01 from the facility; md5sum -c: 48 OK. Made data/ read-only.")
append_entry(book, "2026-12-02T15:40:00+00:00", "A. Martin",
             "FastQC on all files (results/2026-12-02-fastqc, src at 3f2a9c1). S7_R2 fails per-base quality.")
h3 = append_entry(book, "2026-12-03T10:05:00+00:00", "A. Martin",
                  "Correction to entry 2: S7_R2 failure is adapter content, not quality.", refs=(2,))
print(verify(book), h3[:12])
```

```text
[] ac8f17f9f3c4
```

Now someone edits entry 2 to claim that all samples passed, first naively, then recomputing that entry's hash:

```python
lines = book.read_text().splitlines()
forged = json.loads(lines[1])
forged["text"] = forged["text"].replace("S7_R2 fails", "all samples pass")
book.write_text("\n".join([lines[0], json.dumps(forged), lines[2]]) + "\n")
print(verify(book))                       # silent edit of entry 2
forged["hash"] = digest(forged["prev"], {k: forged[k] for k in FIELDS})
book.write_text("\n".join([lines[0], json.dumps(forged), lines[2]]) + "\n")
print(verify(book))                       # entry 2 rehashed by the forger
```

```text
['entry 2: content changed after it was written']
['entry 3: does not follow the previous entry']
```

The honest way to change a conclusion was entry 3: a new entry with `refs=(2,)`, leaving entry 2 readable.

## Worked example

> [!example] From a useless entry to an auditable one (invented)
> **Before:** "Ran the pipeline again, results look better."
>
> **After:**
> ```text
> ## 2026-12-05 14:20, A. Martin
> Aim: test whether stronger adapter trimming rescues S7 (see entries of 12-02 and 12-03).
> Done: results/2026-12-05-trim-s7/run.sh, src at commit 8be41d0, cutadapt with
>       adapter list v2 and minimum length 30 (previous run: 20).
> Inputs: data/2026-12-01-facility/S7_R1.fastq.gz, S7_R2.fastq.gz (manifest OK this morning).
> Observed: reads kept 91.2 % (was 74.5 %); adapter content warning gone in FastQC.
> Conclusion: keep v2 for all samples; rerun counts for every sample, not only S7,
>             so that all samples share one method.
> Next: rerun results/…-counts with v2; compare gene counts of S1-S6 before and after.
> ```
> Every line answers a question an auditor or a coauthor would ask: what changed (minimum length 20 → 30), on which bytes (manifest checked), with which code (commit), and why the decision extends to all samples.

## Common misconceptions

> [!warning] "My Jupyter notebook is my lab notebook"
> A computational notebook shows the code and outputs as they are now; cells get edited and rerun out of order ([[Computational Notebook]]). It has no dated history of what was tried and why. Link it from the notebook entry instead.

> [!warning] "Git history is enough"
> Commits record changes to code. Runs with different command-line parameters, data deliveries, failed attempts and the reasons for decisions leave no commit. The notebook records them and cites commit ids.

> [!warning] "Fixing an old entry is fine as long as it ends up correct"
> The original statement is part of the record: it may explain a decision taken in between. In regulated work, changes must not obscure what was recorded before;[^part11] in any work, a correction is a new entry.

## Exercises

> [!question] Exercise 1 (L2)
> List five questions that the entry "Ran the pipeline again, results look better" cannot answer.

> [!success]- Solution
> Which pipeline version (commit)? Which parameters changed, and from what to what? On which input files, and were they verified? What does "better" mean, measured how? Who ran it and when exactly? Also: why was it rerun, and what was decided afterwards? The worked example answers all of them.

> [!question] Exercise 2 (L2)
> Entry 2 of the invented notebook says the S7 failure was about base quality; you later found it was adapter content. Write the correction entry and explain why you do not edit entry 2.

> [!success]- Solution
> "2026-12-03 10:05, A. Martin. Correction to entry 2: the S7_R2 failure in FastQC is adapter content, not per-base quality (module 'Adapter Content' fails, 'Per base sequence quality' passes). Consequence: trimming, not filtering." Entry 2 stays because the trimming decision of 12-02 was taken on its basis; erasing it would hide why that run exists. In the code above, entry 3 does exactly this with `refs=(2,)`.

> [!question] Exercise 3 (L2, Python)
> Using `book`, `json`, `Path` and `append_entry` from above, write `corrections(book)` returning, for each entry, the later entries that refer to it. Add an entry by a second author that refers to entries 2 and 3, then run it.

> [!success]- Solution
> ```python
> def corrections(book: Path) -> dict[int, list[int]]:
>     """For each entry, the later entries that refer to it."""
>     cited: dict[int, list[int]] = {}
>     for line in book.read_text().splitlines():
>         r = json.loads(line)
>         for n in r["refs"]:
>             cited.setdefault(n, []).append(r["n"])
>     return cited
>
>
> append_entry(book, "2026-12-04T11:30:00+00:00", "B. Diallo",
>              "Reran trimming with adapter list v2 after entries 2 and 3.", refs=(2, 3))
> print(corrections(book))
> ```
> Output: `{2: [3, 4], 3: [4]}`. Reading entry 2, a reader is sent to the entries that revised or built on it: the reasoning becomes navigable in both directions.

> [!question] Exercise 4 (L3, Python)
> A forger with write access rewrites entry 2 *and* recomputes every hash after it. Show that `verify` then passes, and how publishing `h3` (the hash returned when entry 3 was written) still exposes the forgery.

> [!success]- Solution
> ```python
> def rewrite_all(book: Path) -> None:
>     """What a forger with write access does: recompute every link of the chain."""
>     prev, out = GENESIS, []
>     for line in book.read_text().splitlines():
>         r = json.loads(line)
>         entry = {k: r[k] for k in FIELDS}
>         out.append(json.dumps({**entry, "prev": prev, "hash": digest(prev, entry)}))
>         prev = digest(prev, entry)
>     book.write_text("\n".join(out) + "\n")
>
>
> rewrite_all(book)
> stored_h3 = json.loads(book.read_text().splitlines()[2])["hash"]
> print(verify(book), stored_h3 == h3)     # chain consistent again, but entry 3 no longer matches its anchor
> ```
> Output: `[] False`. The rewritten chain is internally consistent, so internal verification alone proves nothing against someone who controls the file. But the forged entry 2 changed $h_2$, hence the hash stored for entry 3, which no longer equals the value $h_3$ published elsewhere on 3 December. Anchoring a recent hash outside the forger's reach, such as a commit pushed to a protected shared remote, turns tamper evidence into detection.

> [!question] Exercise 5 (L3)
> Compare a Markdown notebook in a Git repository pushed daily to a shared remote with the Part 11 audit-trail requirement. What does it provide, and what is missing?

> [!success]- Solution
> Provided: a computer-generated history of every change (who committed, when, what changed), and the old text stays visible in the history, so changes need not obscure previous information. Missing: **security** and **independence**. Commit dates and author names are written by the committer's own tool and can be set by hand; history can be rewritten locally and force-pushed unless the remote forbids it; nothing records who *read* or exported records, and there is no electronic signature. A Part 11 audit trail is secure, computer-generated and independent of the operator.[^part11] Protected branches and a server-side log narrow the gap; regulated work uses a validated system ([[Computerized System Validation]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what an ELN is and how it differs from a computational notebook and from Git history.
- [ ] 2 Understood: I can list the fields of a good entry and explain append-only corrections.
- [ ] 3 Practiced: I write entries that point to commit, results directory and manifest, and I can build and verify a hash-chained notebook.
- [ ] 4 Applied: I kept a dated notebook for [[10-genomic-pipeline]] that allowed someone else to explain one of my figures.
- [ ] 5 Explained: I can teach what makes a record auditable, the difference between tamper evidence and tamper proof, and what Part 11 and ALCOA+ add in regulated work.

## References

[^schnell]: [[Schnell 2015 - Ten Simple Rules for a Computational Biologist's Laboratory Notebook]], *PLoS Computational Biology*, Rule 1 and rationale.
[^noble]: [[Noble 2009 - A Quick Guide to Organizing Computational Biology Projects]], *PLoS Computational Biology*.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology*, Rules 1 and 6.
[^part11]: [[FDA 1997 - Electronic Records and Electronic Signatures (21 CFR Part 11)]], § 11.10(e).
[^pics]: [[PICS 2021 - Good Practices for Data Management and Integrity]], PI 041-1, ALCOA+.
