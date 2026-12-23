---
aliases:
  - Backup
  - 3-2-1 Rule
  - 3-2-1 Backup Rule
  - Sauvegarde des données
tags:
  - type/concept
  - domain/scientific-practice
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[File System]]"
  - "[[Computational Project Organization]]"
  - "[[Data Integrity]]"
related:
  - "[[Research Data Life Cycle]]"
  - "[[Data Management Plan]]"
  - "[[Data Preservation]]"
  - "[[Data Repository]]"
  - "[[Version Control]]"
  - "[[Cloud Computing]]"
  - "[[Hash Function]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Ruggiero 2012 - Data Backup Options]]"
  - "[[Wilson 2017 - Good Enough Practices in Scientific Computing]]"
  - "[[ELIXIR RDMkit]]"
  - "[[Zenodo]]"
---

# Data Backup

> [!abstract]
> A backup is an extra, separate, dated copy of your data that lets you go back after a disk dies, a laptop is stolen or a file is deleted by mistake; keep three copies on two kinds of media with one off site, and do not confuse a backup with a synchronized folder or an archive.

## Definition

A **backup** is a copy of data made at a point in time and stored separately from the working copy, so that the data can be **restored** after loss, corruption or deletion. The **3-2-1 rule** sets the minimum: at least **3** copies of the data, on **2** different storage media, with **1** copy off site.[^ruggiero] For research projects, raw data in particular should be backed up in more than one location.[^wilson17]

## Why it matters

- **Raw data are irreplaceable.** A sequencing run or a mass spectrometry session cannot be repeated for free, and sometimes not at all (patient samples, field collections). Everything downstream can be regenerated from raw data and code ([[Computational Project Organization]]); raw data cannot.
- **Version control is not a data backup.** Git keeps the history of code and text well, but version control systems are not designed for large files, and raw data, which should not change, need no version tracking.[^wilson17] FASTQ, BAM and raw spectra need a backup plan of their own ([[Version Control]]).
- **A data management plan asks for it.** Storage and backup is a standard section of a [[Data Management Plan]], and the life cycle separates short-term protection during the project from long-term preservation after it ([[Research Data Life Cycle]]).[^rdmkit]
- **In the Lab.** [[10-genomic-pipeline]] downloads public reads by accession and keeps them read-only with checksums ([[Data Integrity]]); its own outputs and notes still need a backup.

## Core (L2)

### Backup, sync and archive

Three operations copy data, for three different purposes. Confusing them is the most common way researchers lose data they thought was safe.

| | Backup | Sync (mirror) | Archive |
|---|---|---|---|
| Goal | recover after loss | the same files in several places **now** | keep one final version for the long term |
| What a change does | nothing to older copies | propagated to every copy, **deletions and corruption included** | nothing: the archived version is frozen |
| History | several dated versions (retention) | only the current state | one version, cited by identifier |
| Protects against accidental deletion | yes, within the retention period | no | only for what was archived |
| Typical tool or place | institutional backup service, versioned off-site storage | a cloud-synchronized folder, a mirroring copy | a repository with a DOI or accession ([[Data Repository]]) |

The archive column is the **preserve** stage of the [[Research Data Life Cycle]], and a generalist repository such as Zenodo archives datasets and assigns them DOIs.[^rdmkit][^zenodo] An archive is the end of a project, with an identifier and metadata; a backup protects the project while it runs and is overwritten by its retention policy ([[Data Preservation]], [[Persistent Identifier]], [[Metadata]]).

```mermaid
flowchart LR
    W["Working copy<br/>laptop or server"] -- "every change, at once<br/>(deletions too)" --> S["Synced folder"]
    W -- "nightly, dated,<br/>older versions kept" --> B1["Backup 1<br/>other medium, same site"]
    W -- "nightly or weekly" --> B2["Backup 2<br/>off site"]
    W -- "once, final version" --> A["Archive<br/>repository + DOI / accession"]
```

### Applying 3-2-1

1. **Count only independent copies.** A copy counts if a mistake on the working copy does not reach it. A synced folder is a second place, not a second copy in this sense: an accidental deletion reaches it within seconds.
2. **Two media** guard against failures that hit one technology (a batch of disks, a cloud account that is closed).[^ruggiero]
3. **One off site** guards against what hits a whole building: fire, flood, theft.[^ruggiero] An institutional backup service in another data centre, or versioned cloud storage, qualifies.
4. **Prioritize by cost of re-creation.** Raw data first; code and notes are small and also live in a remote Git repository; intermediate files that can be regenerated from raw data and scripts need no backup of their own.[^wilson17]
5. **Restore, or it did not happen.** A backup is only proven by restoring a file and checking its checksum against the original ([[Data Integrity]]).

## Advanced (L3)

- **Full, incremental, snapshot.** A full backup copies everything; an incremental one copies only what changed since the previous backup, so a restore needs the full copy plus the chain of increments. A **snapshot** gives a complete view at each date while storing unchanged files once, for instance as hard links to the previous snapshot ([[File System]]) or by content hash ([[Hash Function]]).
- **Retention policy.** Snapshots cannot be kept forever. Keeping the last few daily snapshots plus older weekly ones, for example, bounds how late a silent corruption can be detected and still be repaired (Exercise 3).
- **Independence beyond hardware.** If the account that can delete the working copy can also delete every backup, the copies are not independent against a compromised account or a mistyped command. Off-site copies that the working machine can write but not delete or overwrite (append-only or offline) restore that independence.

## Mathematical representation

Let each copy be lost in a year with probability $p$ (disk failure, theft), independently of the others, and each **site** be destroyed with probability $d$ (fire, flood), which destroys every copy on it. With $n_k$ copies on site $k$ and sites independent, all copies are lost with probability

$$P_{\text{loss}} = \prod_{k} \left[ d + (1 - d)\, p^{\,n_k} \right].$$

> [!tip] In plain words
> A site loses everything if the building is destroyed, or if it survives but every copy on it fails. Multiply these risks over the sites (this is what $\prod$ does): 1 % at each of two sites gives 1 chance in 10,000.

- **One site.** $P_{\text{loss}} = d + (1-d)p^n > d$ for every $n$: adding copies in the same building cannot push the risk below the risk of losing the building.
- **3-2-1 layout** $(n_1, n_2) = (2, 1)$: $P_{\text{loss}} = [d + (1-d)p^2]\,[d + (1-d)p]$, a product of two small factors.
- **Sync.** If an accidental deletion happens with probability $u$ and propagates to every synced copy, the probability of losing the file by deletion is $u$, whatever the number of synced copies; versioned backups remove this term as long as the deletion is noticed within the retention period.

![[data-backup-loss-probability.svg]]

The values $p = 0.05$ and $d = 0.01$ in the figure are invented to show the shape: real failure rates depend on hardware and site.

## Computational representation

A 3-2-1 checker that counts only independent copies (a copy with `synced_from` set mirrors another one):

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Copy:
    name: str
    medium: str          # "ssd", "hdd", "tape", "cloud"...
    site: str            # physical location
    synced_from: str | None = None   # name of the copy it mirrors, if any


def check_321(copies: list[Copy], home_site: str) -> list[str]:
    """Return the 3-2-1 conditions that fail (empty list = rule met)."""
    problems = []
    # A mirror of another copy is not independent: a deletion reaches both.
    independent = [c for c in copies if c.synced_from is None]
    if len(independent) < 3:
        problems.append(f"only {len(independent)} independent copies (need 3)")
    if len({c.medium for c in independent}) < 2:
        problems.append("fewer than 2 media")
    if not any(c.site != home_site for c in independent):
        problems.append("no independent copy off site")
    return problems


setup = [Copy("laptop", "ssd", "office"),
         Copy("usb-drive", "hdd", "office"),
         Copy("cloud-folder", "cloud", "provider", synced_from="laptop")]
print(check_321(setup, home_site="office"))
setup[2] = Copy("institute-backup", "tape", "data-centre")
print(check_321(setup, home_site="office"))
```

```text
['only 2 independent copies (need 3)', 'no independent copy off site']
[]
```

Sync versus backup on a toy project (invented files, in a temporary directory): a mirror is overwritten to match the source, a snapshot is added next to the older ones.

```python
import hashlib
import shutil
import tempfile
from pathlib import Path


def sha256(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def mirror(src: Path, dst: Path) -> None:
    """Sync: make dst identical to src, deletions included."""
    if dst.exists():
        shutil.rmtree(dst)
    shutil.copytree(src, dst)


def snapshot(src: Path, store: Path, label: str) -> Path:
    """Backup: add a new dated copy, never touch the older ones."""
    target = store / label
    shutil.copytree(src, target)
    return target


root = Path(tempfile.mkdtemp())
work, sync_dir, store = root / "work", root / "sync", root / "backups"
work.mkdir()
store.mkdir()
(work / "sample_A.fastq").write_text("@r1\nACGT\n+\nIIII\n")   # invented reads
(work / "notes.md").write_text("day 1: sequenced sample A\n")

mirror(work, sync_dir)
snapshot(work, store, "2026-12-01")
(work / "sample_A.fastq").unlink()                  # accidental deletion
mirror(work, sync_dir)                              # the sync runs at night...
snapshot(work, store, "2026-12-02")                 # ...and so does the backup

print("sync has file:  ", (sync_dir / "sample_A.fastq").exists())
print("backups holding it:", [p.parent.name for p in sorted(store.glob("*/sample_A.fastq"))])
restored = work / "sample_A.fastq"
shutil.copy2(store / "2026-12-01" / "sample_A.fastq", restored)
print("restored intact:", sha256(restored) == sha256(store / "2026-12-01" / "sample_A.fastq"))
shutil.rmtree(root)
```

```text
sync has file:   False
backups holding it: ['2026-12-01']
restored intact: True
```

Real tools add deduplication, compression and encryption, but keep these two semantics: a mirror converges to the source, a backup accumulates dated states.

## Worked example

> [!example] Auditing a thesis project
> A student keeps an RNA-seq project (invented: 180 GB of FASTQ, 40 MB of scripts and notes) on a laptop SSD, copies it every Friday to a USB hard drive kept in the same office, and works inside a cloud-synchronized folder.
> 1. **Copies:** laptop, USB drive, cloud folder. Three places, but the cloud folder mirrors the laptop: **2 independent copies**.
> 2. **Media:** SSD and HDD: 2 media. Off site: only the cloud folder, which is not independent. `check_321` reports two failures (first output above).
> 3. **Failure scenario:** a script with a wrong path deletes `raw/` on Tuesday. The cloud folder deletes it within seconds; the USB copy from Friday survives, but anything added since Friday is lost, and a fire in the office would take both remaining copies.
> 4. **Fix:** ask for the institute's backup service (off site, tape, versioned), keep the USB drive as the second medium, and push scripts and notes to a remote Git repository. The audit now passes (second output above), and the FASTQ files are submitted to ENA at publication, which is the archive, not the backup ([[Data Repository]]).
> 5. **Proof:** restore one FASTQ file from the institute backup and compare its SHA-256 with the checksum recorded in the project ([[Data Integrity]]).

## Common misconceptions

> [!warning] "My files are in the cloud, so they are backed up"
> A synchronized folder makes every copy equal to the working copy, deletions and corruption included. Unless the service keeps dated versions that a deletion cannot reach, it is a sync, not a backup.

> [!warning] "GitHub is my backup"
> A remote Git repository is a good off-site copy of **code and text**. It is not meant for raw data: version control systems are not designed for large files, and raw data, which should never change, gain nothing from version tracking.[^wilson17]

> [!warning] "Three copies is enough, wherever they are"
> Copies in the same room share its fate: in the model above, no number of on-site copies brings the risk below the probability of losing the site. The "1 off site" is what makes the rule work.[^ruggiero]

## Exercises

> [!question] Exercise 1 (L2)
> Classify each as backup, sync or archive: (a) a folder mirrored to a second disk every hour with deletions; (b) nightly dated copies to the institute's data centre kept for 30 days; (c) a final dataset deposited in Zenodo with a DOI; (d) a cloud folder that keeps every deleted file for 30 days.

> [!success]- Solution
> (a) Sync: the mirror follows the source, deletions included. (b) Backup: dated, separate, with retention. (c) Archive: one frozen version with an identifier. (d) A sync with a backup feature: the version history is what makes deleted files recoverable, within 30 days; it is still on the same provider account as the synced copy, so it does not count as an independent off-site copy if that account is lost.

> [!question] Exercise 2 (L2, Python)
> With the toy model of the Mathematical representation ($p = 0.05$, $d = 0.01$), compute $P_{\text{loss}}$ for 1 to 5 copies on a single site, then for the layouts $(2, 1)$ and $(1, 1, 1)$. How many on-site copies would match the $(2, 1)$ layout?

> [!success]- Solution
> ```python
> def p_all_lost(p: float, d: float, sites: list[int]) -> float:
>     """Copies grouped by site: sites[k] copies on site k."""
>     prob = 1.0
>     for n in sites:
>         prob *= d + (1 - d) * p ** n
>     return prob
>
>
> p, d = 0.05, 0.01          # invented yearly probabilities
> print([f"{p_all_lost(p, d, [n]):.2e}" for n in range(1, 6)])
> print(f"{p_all_lost(p, d, [2, 1]):.2e} {p_all_lost(p, d, [1, 1, 1]):.2e}")
> ```
> ```text
> ['5.95e-02', '1.25e-02', '1.01e-02', '1.00e-02', '1.00e-02']
> 7.42e-04 2.11e-04
> ```
> None: on one site the risk tends to $d = 10^{-2}$ from above, while $(2, 1)$ gives $7.4 \times 10^{-4}$, about 14 times lower. Spreading copies over sites matters more than multiplying them.

> [!question] Exercise 3 (L3, Python)
> A server takes one snapshot per night (day $s$) and keeps the last 7 daily snapshots plus the snapshots of days divisible by 7 from the last 4 weeks. A file is silently corrupted during day $c$ and the corruption is detected on day $t$. Write `recoverable(c, t)` (true if a kept snapshot predates the corruption) and find the longest detection delay $t - c$ that is always recoverable, with and without the weekly snapshots.

> [!success]- Solution
> ```python
> def retained(day: int, daily: int = 7, weekly: int = 4) -> set[int]:
>     """Snapshot days kept after the snapshot of `day`."""
>     keep = {s for s in range(day - daily + 1, day + 1) if s >= 0}
>     keep |= {s for s in range(0, day + 1) if s % 7 == 0 and s > day - 7 * weekly}
>     return keep
>
>
> def recoverable(corrupted_on: int, detected_on: int, **policy) -> bool:
>     return any(s < corrupted_on for s in retained(detected_on, **policy))
>
>
> def max_delay(corrupted_on: int, **policy) -> int:
>     t = corrupted_on
>     while recoverable(corrupted_on, t + 1, **policy):
>         t += 1
>     return t - corrupted_on
>
>
> print("daily only:", min(max_delay(c, weekly=0) for c in range(100, 107)))
> print("7 daily + 4 weekly:", min(max_delay(c) for c in range(100, 107)),
>       "to", max(max_delay(c) for c in range(100, 107)), "days")
> ```
> ```text
> daily only: 5
> 7 daily + 4 weekly: 20 to 26 days
> ```
> With daily snapshots only, the clean snapshot of day $c - 1$ survives while $t - 7 + 1 \le c - 1$, i.e. $t - c \le 5$. The weekly snapshots extend the guaranteed window to 20 days (26 when the corruption happens just after a weekly snapshot): retention, not the number of copies, decides how late an error can be found.

> [!question] Exercise 4 (L3)
> Write the backup section of the plan for [[10-genomic-pipeline]]: inputs are public reads downloaded by accession, outputs are BAM and VCF files, plus code and a notebook. Say what is backed up, where, how often, and what is deliberately not backed up.

> [!success]- Solution
> One reasonable plan: (1) code, configuration and notebook in a remote Git repository, pushed daily (off site, versioned); (2) the list of accessions with versions and checksums in the repository, so the public reads can be downloaded again instead of backed up, since the archive already holds them ([[Accession Number]], [[Data Integrity]]); (3) final VCFs and summary tables in nightly versioned backups on the institute service, a second medium off site; (4) BAM files and other intermediates not backed up, because the pipeline regenerates them from reads and code,[^wilson17] with a note of how long regeneration takes; (5) a restore test each term, checked by checksum. At publication, deposit the outputs in a repository ([[Data Repository]]).

## Mastery checklist

- [ ] 1 Recognized: I can state the 3-2-1 rule and say what a backup is for.
- [ ] 2 Understood: I can explain why a synced folder is not a backup and why an archive is neither, with the table above.
- [ ] 3 Practiced: I can audit a setup with `check_321` and compute loss probabilities and retention windows in the toy model.
- [ ] 4 Applied: my own project data meet 3-2-1, and I restored one file from backup and checked its checksum.
- [ ] 5 Explained: I can teach what to back up and what to regenerate, and explain correlated failures and retention to a lab.

## References

[^ruggiero]: [[Ruggiero 2012 - Data Backup Options]], 3-2-1 rule; also listed as a basic step in CISA's current backup guidance (see the source note).
[^wilson17]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], *PLoS Computational Biology*, data management and "What not to put under version control".
[^rdmkit]: [[ELIXIR RDMkit]], data life cycle.
[^zenodo]: [[Zenodo]].
