---
aliases:
  - Data Fixity
  - Fixity
  - ALCOA+
  - ALCOA
  - Intégrité des données
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - domain/computer-science
  - domain/industry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Hash Function]]"
  - "[[File System]]"
  - "[[Unix Shell]]"
  - "[[Computational Project Organization]]"
related:
  - "[[Secure Shell]]"
  - "[[Data Backup]]"
  - "[[Electronic Lab Notebook]]"
  - "[[Data Provenance]]"
  - "[[Data Preservation]]"
  - "[[GxP]]"
  - "[[Computerized System Validation]]"
  - "[[Research Misconduct]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[PICS 2021 - Good Practices for Data Management and Integrity]]"
  - "[[GNU Coreutils Manual]]"
  - "[[Bioinformatics Data Skills (Buffalo)]]"
  - "[[Wilson 2017 - Good Enough Practices in Scientific Computing]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[FDA 1997 - Electronic Records and Electronic Signatures (21 CFR Part 11)]]"
  - "[[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]]"
---

# Data Integrity

> [!abstract]
> Data integrity means that data stay complete, consistent and accurate from collection to reuse: in daily bioinformatics, raw data are kept read-only and every copy is verified against a recorded checksum; in regulated work, records must also meet the ALCOA+ attributes.

## Definition

**Data integrity** is the degree to which data are complete, consistent, accurate, trustworthy and reliable throughout the data life cycle.[^pics] Two practices carry most of it in a computational project:

1. **Raw data are never modified.** They are kept as received, read-only, and every processing step writes new files.
2. **Every file has a recorded checksum** (a digest of its bytes by a [[Hash Function]]), and every copy is verified against it; the list of digests is a **manifest**, and checking it is a **fixity check**.

In regulated environments, records are expected to be attributable, legible, contemporaneous, original, accurate, complete, consistent, enduring and available: **ALCOA+** (Advanced).[^pics]

## Why it matters

- **Transfers and disks fail silently.** Data providers publish MD5 or SHA checksums so that a download can be checked;[^buffalo] a transfer tool that reports success may still have skipped a damaged file ([[Secure Shell]]).
- **Software damages data too.** A script that writes into its own input, a `sed -i` on the wrong file, or a spreadsheet that turns gene symbols such as `SEPT2` into dates: such conversions affected gene lists in 19.6 % of the papers screened with Excel supplementary files.[^ziemann]
- **Raw data are irreplaceable** and every result inherits their integrity ([[Research Data Life Cycle]]). A manifest made on arrival is the reference that later copies, backups and deposits are compared with.
- [[10-genomic-pipeline]] starts by downloading public data, verifying it against published checksums and making it read-only.

## Core (L2)

**Read-only raw data.** Raw data should not change, which is why they need no version tracking.[^wilson] Make the files *and* their directory read-only (`chmod -R a-w data/2026-12-01-facility`): without write permission on the directory, files cannot be deleted or renamed ([[File System]]). Permissions prevent accidents, not malice: the owner can restore them, and root ignores them. Process into `results/` ([[Computational Project Organization]]), never in place, and avoid manual edits of data files.[^sandve]

**Checksum manifests.** A manifest has one line per file, `digest  relative/path`, the format written by `md5sum` and `sha256sum` and checked with their `--check` (`-c`) option.[^coreutils] Keep it next to the data (`SHA256SUMS`) and record its own digest in the notebook ([[Electronic Lab Notebook]]).

| When | Check against | Catches |
|---|---|---|
| On arrival | The provider's list (often MD5) | Damaged or incomplete downloads |
| After each copy or transfer | Your manifest | Transfer errors ([[Secure Shell]]) |
| Before an analysis or deposit | Your manifest | Accidental edits since arrival |
| Periodically, on archives | Your manifest | Silent disk corruption, lost files ([[Data Backup]], [[Data Preservation]]) |

**What a manifest check does not catch.**

- **Unlisted files.** `sha256sum -c` checks the files named in the manifest and says nothing about extra files (Worked example).
- **Errors made before the manifest.** A checksum certifies that a file is unchanged, not that it was right: a file corrupted before its digest was recorded verifies perfectly.
- **A forger who controls both.** Whoever can rewrite the data can rewrite a manifest stored beside it. Store the manifest's own digest somewhere else, and use SHA-256 when deliberate tampering matters ([[Hash Function]]).

```mermaid
flowchart TD
    A["Delivery arrives"] --> B{"Provider's checksums match?"}
    B -- no --> C["Request a new transfer"]
    B -- yes --> D["Write SHA256SUMS, make data read-only,<br>record manifest digest in the notebook"]
    D --> E["Copy, back up, analyze, deposit"]
    E --> F{"Fixity check: OK for every file,<br>nothing missing or unlisted?"}
    F -- yes --> E
    F -- no --> G["Restore damaged or missing files from a verified copy;<br>investigate unlisted files"]
    G --> F
```

## Advanced (L3)

**ALCOA+ in a computational project.** The guidance of PIC/S (the cooperation scheme of medicines inspectorates), in force since 1 July 2021, lists nine attributes of data.[^pics] The right-hand column is an interpretation for pipelines, not part of the guidance.

| Attribute | Question | In a computational project |
|---|---|---|
| Attributable | Who did it, and when? | Notebook author, commit author, user running the pipeline |
| Legible | Can it be read, now and later? | Plain-text and open formats, documented columns |
| Contemporaneous | Recorded when it happened? | Notebook written during the work, logs with timestamps |
| Original | Is this the first record, or a verified copy? | Raw data as delivered, read-only; copies verified by checksum |
| Accurate | Is it correct? | Validated pipeline, tested code, no manual edits |
| Complete | Is anything missing? | Manifest with no MISSING files; failed runs recorded |
| Consistent | Do dates, versions and order agree? | Same pipeline version for all samples; monotone timestamps |
| Enduring | Will it survive? | Backups and preservation in durable formats |
| Available | Can it be retrieved when needed? | Known location, access for auditors, documented retrieval |

**Audit trails.** For FDA-regulated electronic records, systems must keep secure, computer-generated, time-stamped audit trails of the actions that create, modify or delete records, and changes must not obscure previously recorded information.[^part11] A checksum manifest proves *that* a file changed; an audit trail records *who changed it, when and how*. Validated systems provide both ([[Computerized System Validation]], [[GxP]]).

**Integrity is not truth.** Integrity guarantees that data are what was recorded; whether the recording was honest is research integrity. Fabricated data can have flawless checksums ([[Research Misconduct]]).

## Mathematical representation

Let $M$ be a manifest, a map from paths to digests with domain $P_M$, and let $P$ be the set of paths present now, with digest $h(p)$ computed from the current bytes. The fixity check partitions $P_M \cup P$ into four sets:
$$\begin{aligned}
\mathrm{OK} &= \{p \in P_M \cap P : h(p) = M(p)\}, &\quad \mathrm{FAILED} &= \{p \in P_M \cap P : h(p) \ne M(p)\},\\
\mathrm{MISSING} &= P_M \setminus P, &\quad \mathrm{UNLISTED} &= P \setminus P_M.
\end{aligned}$$

> [!tip] In plain words
> Compare the list with the disk. In both, with the same fingerprint: OK; in both, with different fingerprints: FAILED; only on the list: MISSING; only on the disk: UNLISTED.

The directory **verifies** iff $\mathrm{FAILED} = \mathrm{MISSING} = \mathrm{UNLISTED} = \varnothing$. A pair $p \in \mathrm{MISSING}$, $q \in \mathrm{UNLISTED}$ with $h(q) = M(p)$ is a **rename**. For a $b$-bit digest, an accidental change goes undetected with probability about $2^{-b}$ ([[Secure Shell#Mathematical representation]]). `sha256sum -c` reports OK, FAILED and MISSING, but not UNLISTED.

## Computational representation

A manifest writer and verifier in standard-library Python, run on an invented delivery. The manifest uses the coreutils format, so the shell tools can check it too.

```python
import gzip
import hashlib
import shutil
import stat
from pathlib import Path


def file_digest(path: Path, algorithm: str = "sha256") -> str:
    with path.open("rb") as fh:
        return hashlib.file_digest(fh, algorithm).hexdigest()   # reads in chunks


def write_manifest(root: Path, name: str = "SHA256SUMS", algorithm: str = "sha256") -> Path:
    """One line per file, 'digest  relative/path': the format of sha256sum and md5sum."""
    files = sorted(p for p in root.rglob("*") if p.is_file() and p.name != name)
    out = root / name
    out.write_text("".join(f"{file_digest(p, algorithm)}  {p.relative_to(root).as_posix()}\n"
                           for p in files))
    return out


def verify_manifest(root: Path, name: str = "SHA256SUMS", algorithm: str = "sha256") -> dict[str, list[str]]:
    """Compare a directory with its manifest: OK, FAILED, MISSING and UNLISTED files."""
    expected = {}
    for line in (root / name).read_text().splitlines():
        digest, rel = line.split("  ", 1)
        expected[rel] = digest
    present = {p.relative_to(root).as_posix() for p in root.rglob("*") if p.is_file() and p.name != name}
    report = {"OK": [], "FAILED": [], "MISSING": [], "UNLISTED": sorted(present - expected.keys())}
    for rel in sorted(expected):
        if rel not in present:
            report["MISSING"].append(rel)
        else:
            report["OK" if file_digest(root / rel, algorithm) == expected[rel] else "FAILED"].append(rel)
    return report


def set_read_only(root: Path) -> None:
    for p in [*root.rglob("*"), root]:
        p.chmod(p.stat().st_mode & ~(stat.S_IWUSR | stat.S_IWGRP | stat.S_IWOTH))


def remove(root: Path) -> None:
    """Delete a demo directory, restoring write permission first."""
    if root.exists():
        for p in [root, *root.rglob("*")]:
            p.chmod(p.stat().st_mode | stat.S_IWUSR)
        shutil.rmtree(root)


# An invented delivery: two tiny gzipped FASTQ files and a sample sheet.
run = Path("run-2026-12-01")
remove(run)
run.mkdir()
for mate in ("R1", "R2"):
    fastq = f"@S1.1/{mate[1]}\nACGTTGCA\n+\nIIIIHHHG\n".encode()
    (run / f"S1_{mate}.fastq.gz").write_bytes(gzip.compress(fastq, mtime=0))
(run / "samples.tsv").write_text("sample\tcondition\nS1\theat\n")
write_manifest(run)
print((run / "SHA256SUMS").read_text(), end="")
print(verify_manifest(run))
set_read_only(run)
print(stat.filemode(run.stat().st_mode), stat.filemode((run / "samples.tsv").stat().st_mode))
```

```text
8f6aecea7eda3693f7e8fcab3b774ef2362ef7fb0fc8db7624bba21f9f3e1cb8  S1_R1.fastq.gz
03809b56db1678c417d636b0ad6309ae48481cf5c7b536f9fa483ff69d4d93b3  S1_R2.fastq.gz
84401d28f89c86df4c298d056ebce5d901c54f5c29699ce8ffc3f59dcc328e54  samples.tsv
{'OK': ['S1_R1.fastq.gz', 'S1_R2.fastq.gz', 'samples.tsv'], 'FAILED': [], 'MISSING': [], 'UNLISTED': []}
dr-xr-xr-x -r--r--r--
```

`gzip.compress(..., mtime=0)` fixes the timestamp stored in the gzip header, so the same content always gives the same digest. The coreutils tool accepts the Python manifest:

```console
$ cd run-2026-12-01 && sha256sum -c SHA256SUMS; echo "exit=$?"
S1_R1.fastq.gz: OK
S1_R2.fastq.gz: OK
samples.tsv: OK
exit=0
```

## Worked example

> [!example] Three accidents, two verifiers (invented files)
> 1. **Damage the delivery.** One bit flipped in `S1_R1.fastq.gz` (same size, as a disk error would leave it), `samples.tsv` deleted, a stray backup file added. Write permission is restored first: real damage comes from disk or transfer errors, privileged scripts, or an owner who ran `chmod u+w`.
>
> ```python
> # Simulate three accidents. Permissions are restored first: real damage comes from
> # disk or transfer errors, privileged scripts or an owner who ran chmod u+w.
> for p in [run, *run.rglob("*")]:
>     p.chmod(p.stat().st_mode | stat.S_IWUSR)
> target = run / "S1_R1.fastq.gz"
> data = bytearray(target.read_bytes())
> data[20] ^= 0x01                                 # flip one bit, same size
> target.write_bytes(bytes(data))
> (run / "samples.tsv").unlink()                   # lost file
> (run / "S1_R1.fastq.gz.bak").write_bytes(b"")    # stray file nobody listed
> for status, files in verify_manifest(run).items():
>     print(f"{status:8s} {files}")
> ```
>
> ```text
> OK       ['S1_R2.fastq.gz']
> FAILED   ['S1_R1.fastq.gz']
> MISSING  ['samples.tsv']
> UNLISTED ['S1_R1.fastq.gz.bak']
> ```
>
> 2. **The shell check on the same directory:**
>
> ```console
> $ cd run-2026-12-01 && sha256sum -c SHA256SUMS; echo "exit=$?"
> S1_R1.fastq.gz: FAILED
> S1_R2.fastq.gz: OK
> sha256sum: samples.tsv: No such file or directory
> samples.tsv: FAILED open or read
> sha256sum: WARNING: 1 listed file could not be read
> sha256sum: WARNING: 1 computed checksum did NOT match
> exit=1
> ```
>
> 3. **Read the results.** Both find the flipped bit and the lost file, and the non-zero exit status lets a script stop. Only the Python verifier reports the unlisted `.bak` file, which could be an unrecorded edit. Action: restore `S1_R1.fastq.gz` and `samples.tsv` from a verified copy ([[Data Backup]]), find out where the `.bak` came from, rerun the check, and write what happened in the notebook.

## Common misconceptions

> [!warning] "A matching checksum means the data are correct"
> It means the bytes are those recorded in the manifest. If the file was truncated, mislabeled or wrong before its digest was taken, it verifies perfectly. Check against the provider's checksums before writing your own manifest.

> [!warning] "`sha256sum -c` passed, so the directory is complete and clean"
> It checked the listed files only. Extra files, such as a hand-edited copy, are invisible to it; compare the directory listing with the manifest as the verifier above does.

> [!warning] "Data integrity is a regulatory topic, not a research one"
> The vocabulary (ALCOA+) comes from regulated work, but the failures are the same everywhere: corrupted downloads, overwritten inputs and spreadsheet conversions of gene names in published papers.[^ziemann]

## Exercises

> [!question] Exercise 1 (L2)
> For each threat, name the protection that works: (a) a script writes its output over its input; (b) a bit flips during a transfer; (c) a disk dies; (d) someone deletes a raw file by mistake; (e) a colleague replaces a file and regenerates the manifest beside it.

> [!success]- Solution
> (a) Read-only raw data (the write fails) and outputs under `results/`. (b) Checksum verification after the transfer. (c) A backup on other hardware, verified by checksums ([[Data Backup]]). (d) Read-only *directory* plus a backup; the manifest reports it MISSING. (e) The manifest's own digest recorded elsewhere (notebook, Git remote): the regenerated manifest no longer matches it ([[Electronic Lab Notebook]]).

> [!question] Exercise 2 (L2, Python)
> Using `verify_manifest`, `file_digest` and `run` from above, write `renamed(root, report)` that pairs each MISSING file with an UNLISTED file of identical content. Test it after renaming `S1_R2.fastq.gz` to `S1_R2.fq.gz`.

> [!success]- Solution
> ```python
> def renamed(root: Path, report: dict[str, list[str]], name: str = "SHA256SUMS") -> dict[str, str]:
>     """Missing files whose exact content reappears under an unlisted name."""
>     expected = {rel: d for d, rel in (line.split("  ", 1) for line in (root / name).read_text().splitlines())}
>     unlisted = {file_digest(root / rel): rel for rel in report["UNLISTED"]}
>     return {old: unlisted[expected[old]] for old in report["MISSING"] if expected[old] in unlisted}
>
>
> (run / "S1_R2.fastq.gz").rename(run / "S1_R2.fq.gz")
> report = verify_manifest(run)
> print(report["MISSING"], report["UNLISTED"])
> print(renamed(run, report))
> ```
> ```text
> ['S1_R2.fastq.gz', 'samples.tsv'] ['S1_R1.fastq.gz.bak', 'S1_R2.fq.gz']
> {'S1_R2.fastq.gz': 'S1_R2.fq.gz'}
> ```
> The rename is detected because the digest identifies content, not names; `samples.tsv` is still truly missing, and the empty `.bak` file matches nothing.

> [!question] Exercise 3 (L2)
> A facility delivers 96 FASTQ files with an `md5sums.txt`. You want a SHA-256 manifest. Give the commands in the right order, and explain why the order matters.

> [!success]- Solution
> `md5sum -c md5sums.txt` first (all OK, exit 0); then `sha256sum *.fastq.gz > SHA256SUMS`; then `chmod -R a-w` on the directory; then record the digest of `SHA256SUMS` in the notebook. If you wrote your manifest before checking the provider's list, a file damaged in transit would be certified by your own manifest forever: the provider's checksums are the only link to the bytes that left the sequencer.[^coreutils]

> [!question] Exercise 4 (L3)
> A bioinformatician reruns variant calling with a new tool version on half of the samples, overwrites the previous VCF files, fixes a sample label by hand in one VCF header, and keeps no notes. Which ALCOA+ attributes are violated, and what would have prevented each violation?

> [!success]- Solution
> **Original**: the earlier VCFs are gone (write to a new dated results directory). **Consistent**: two tool versions across samples (one version for all, recorded). **Attributable** and **contemporaneous**: no record of who changed what and when (notebook entries, commits). **Accurate**: an unscripted label change may be wrong and cannot be checked (fix the sample sheet and rerun). **Complete**: the history of the analysis is missing. The guidance lists these attributes;[^pics] the remedies are the habits of [[Computational Project Organization]] and [[Electronic Lab Notebook]].

> [!question] Exercise 5 (L3, Python)
> An archive holds 100,000 files, of which 10 are damaged. Checking all of them takes days, so each night a random sample is checked. Compute the probability that a night's sample of 100, 1,000 or 5,000 files contains at least one damaged file, and conclude.

> [!success]- Solution
> Sampling without replacement: $P(\text{detect}) = 1 - \binom{N - k}{n} / \binom{N}{n}$.
> ```python
> from math import comb
>
>
> def p_detect(n_files: int, n_bad: int, n_checked: int) -> float:
>     """P(a random sample of n_checked files contains at least one of n_bad damaged files)."""
>     return 1 - comb(n_files - n_bad, n_checked) / comb(n_files, n_checked)
>
>
> for n_checked in (100, 1000, 5000):
>     print(n_checked, round(p_detect(100_000, 10, n_checked), 3))
> ```
> ```text
> 100 0.01
> 1000 0.096
> 5000 0.401
> ```
> One night's sample rarely catches rare damage, but a rotating schedule that checks a different 5 % each night covers every file in 20 nights. Sampling estimates how much is damaged; only a full pass guarantees that each file was checked.

## Mastery checklist

- [ ] 1 Recognized: I can define data integrity and name its two daily practices and the ALCOA+ attributes.
- [ ] 2 Understood: I can explain what checksums detect and what they cannot (errors before the manifest, unlisted files, a forger who controls both).
- [ ] 3 Practiced: I can write and verify a manifest in Python and with `sha256sum -c`, and make raw data read-only.
- [ ] 4 Applied: in [[10-genomic-pipeline]], downloaded data are verified against published checksums, read-only, and checked again before each analysis.
- [ ] 5 Explained: I can map ALCOA+ onto a pipeline, explain why audit trails complement checksums, and design a fixity schedule for an archive.

## References

[^pics]: [[PICS 2021 - Good Practices for Data Management and Integrity]], PI 041-1: definition of data integrity and the ALCOA+ attributes.
[^coreutils]: [[GNU Coreutils Manual]], "md5sum invocation": digest lists and `--check`.
[^buffalo]: [[Bioinformatics Data Skills (Buffalo)]], checking data integrity with MD5 and SHA checksums.
[^wilson]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], *PLoS Computational Biology*, "What not to put under version control".
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], *PLoS Computational Biology*, Rule 2.
[^part11]: [[FDA 1997 - Electronic Records and Electronic Signatures (21 CFR Part 11)]], § 11.10(e).
[^ziemann]: [[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]], *Genome Biology*.
