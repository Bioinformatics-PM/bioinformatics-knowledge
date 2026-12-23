---
aliases:
  - DMP
  - Data Management and Sharing Plan
  - DMSP
  - Plan de gestion des données
  - PGD
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Research Data Life Cycle]]"
  - "[[FASTQ Format]]"
  - "[[Experimental Design]]"
related:
  - "[[Computational Project Organization]]"
  - "[[Data Backup]]"
  - "[[Metadata]]"
  - "[[Data Repository]]"
  - "[[Data License]]"
  - "[[Data Preservation]]"
  - "[[Controlled-Access Data]]"
  - "[[FAIR Principles]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Michener 2015 - Ten Simple Rules for Creating a Good Data Management Plan]]"
  - "[[NIH 2020 - Final NIH Policy for Data Management and Sharing]]"
  - "[[ELIXIR RDMkit]]"
  - "[[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]]"
  - "[[Wilson 2017 - Good Enough Practices in Scientific Computing]]"
---

# Data Management Plan

> [!abstract]
> A data management plan (DMP) is a short document, usually written with a grant proposal, that states what data a project will produce, how much, in which formats, where they will be stored and backed up, how they will be shared and preserved, who is responsible, and what it will cost.

## Definition

A **data management plan** is the written outcome of the plan stage of the [[Research Data Life Cycle]].[^rdmkit] It identifies the data to be collected (types, sources, volume, data and file formats), describes how they will be disseminated, assigns roles and responsibilities, and comes with a realistic budget.[^michener] Funders increasingly require one: since 25 January 2023 the US National Institutes of Health (NIH) asks every applicant whose research generates scientific data for a **Data Management and Sharing Plan**.[^nih]

## Why it matters

- **Sequencing turns data into a budget line.** A modest RNA-seq study produces hundreds of gigabytes once alignments are counted; the plan is where you discover this before the money is allocated (Worked example).
- **Funders check it.** Under the NIH policy, data must be shared no later than the associated publication or the end of the award, and the costs of managing and sharing them can be requested in the budget.[^nih]
- **It forces early decisions** (formats, consent, repository) at the stage where they are still cheap ([[Research Data Life Cycle]]).
- In the Lab, a one-page plan is the first file of [[10-genomic-pipeline]]: it fixes where raw data live and what will be deposited.

## Core (L2)

**Before writing, read the sponsor's requirements**: they are not always labeled as plan requirements, and they decide the template, length and deadlines.[^michener] Then answer, specifically, the questions of each section. The seven sections below are a structure used in this vault; real templates group them differently but ask the same questions.

| Section | Questions to answer | Example (invented RNA-seq study) |
|---|---|---|
| 1. Data description | Which types, sources, volumes and formats?[^michener] New data or reused data? | 24 paired-end libraries, FASTQ.gz (about 95 GB), BAM, count matrix (TSV), sample sheet (TSV) |
| 2. Documentation and metadata | How will others understand the data? Which standards and vocabularies? | Sample sheet with controlled terms ([[Metadata]], [[Minimum Information Standard]]); one README per directory |
| 3. Storage and backup | Where do data live during the project, how many copies, who has access, how is integrity checked? | Institute server; raw data read-only with a checksum manifest; second copy at another site ([[Data Backup]], [[Data Integrity]]) |
| 4. Legal and ethical | Personal data? Consent scope? Who owns the data? | Human blood: consent covers controlled-access deposit ([[Informed Consent]], [[General Data Protection Regulation]]) |
| 5. Sharing and preservation | Which repository, when, under which license and access level? What is kept, for how long?[^michener] | Reads to a controlled-access archive, counts to a generalist repository at publication ([[Data Repository]], [[Data License]], [[Data Preservation]]) |
| 6. Responsibilities | Who does each task?[^michener] | Bioinformatician: processing and deposit; PI: approval; data steward: preservation |
| 7. Costs | Storage, curation, deposit fees, personnel time[^michener] | Computed below |

**Estimate volumes, do not guess them.** Every [[FASTQ Format|FASTQ]] record has four lines: header, sequence, `+`, qualities. Its uncompressed size follows from the read length and the header length (Mathematical representation); the compression ratio must be measured on the first delivered files, and intermediate files (alignments) must be added.

**Be specific.** "Data will be stored securely and shared when appropriate" commits to nothing. "Raw reads are stored read-only on the institute server with a SHA-256 manifest, backed up nightly to a second site, and deposited at publication" can be checked, budgeted and followed. Treat the plan as a living document: update it when the design changes.

## Advanced (L3)

- **The NIH policy as a case study.** Notice NOT-OD-21-013 (released 29 October 2020) replaced the 2003 NIH data sharing policy. Its plan elements include the data type and the access, distribution, reuse and oversight considerations; data should be shared as soon as possible and no later than publication or the end of the award, whichever comes first; costs are requested in the budget with a justification; FAIR practices are encouraged.[^nih] NIH has since updated the list of plan elements (NOT-OD-26-046): always write from the current notice, not from a copy of an old plan.[^nih]
- **Human genomic data.** Sections 4 and 5 must agree: the consent decides whether data can be open, controlled-access or not shared at the individual level ([[Controlled-Access Data]], [[Genomic Data Privacy]]). A plan that promises open deposit of identifiable genomes contradicts its own ethics section.
- **Sharing is more than availability.** FAIR data have persistent identifiers, rich metadata, a clear license and provenance.[^fair] "Available on request" meets none of these.
- **Plans as structured data.** A plan written as fields rather than prose can be checked by software for missing sections (Computational representation), compared across projects and updated automatically; the RDMkit links to data management plan services that support this kind of writing.[^rdmkit]
- **Keep or regenerate.** Intermediate files that can be regenerated need no version tracking,[^wilson] and often need no long-term storage either: the plan should compare the cost of storing them with the cost of recomputing them (Exercise 6).

## Mathematical representation

**Volume.** For a FASTQ file of $N$ reads of length $L$ with header lines of $h$ bytes, each record has four lines ending in a newline:
$$b = (h + 1) + (L + 1) + 2 + (L + 1) = h + 2L + 5 \text{ bytes per read},$$
the 2 being the line `+\n`. With $n$ samples, $m$ files per sample ($m = 2$ for paired-end) and a compression ratio $r$ (uncompressed size / compressed size, measured),
$$V_{\text{raw}} = \frac{n\, m\, N\, (h + 2L + 5)}{r}.$$

> [!tip] In plain words
> A read has a header, its bases, a plus sign, and one quality character per base, which is why $L$ counts twice. Each of the four lines ends with one invisible character. With 150 bases and a 60-byte header: 365 bytes.
>
> Multiply samples, files per sample, reads per file and bytes per read, then divide by the compression ratio. With 10 samples, 2 files each, 20 million reads of 365 bytes and fourfold compression: 36.5 GB.

**Cost.** For data categories $k$ (raw, intermediate, results) of volume $V_k$ in TB, kept in $c_k$ copies for $t_k$ months at a price $p$ per TB per month,
$$C = p \sum_k V_k\, c_k\, t_k.$$

> [!tip] In plain words
> For each category, multiply terabytes by copies by months; add up the categories (Σ), and multiply by the price. For instance, 2 TB in 3 copies for 12 months make 72 units; at a price of 5, the cost is 360.

Irreplaceable categories get $c_k \ge 2$; regenerable ones may get $c_k = 1$ or $t_k$ shorter than the project.

## Computational representation

The two formulas, applied to the invented study (prices are invented; replace them with your institution's):

```python
def fastq_bytes(n_reads: int, read_len: int, header_len: int) -> int:
    """Uncompressed size of one FASTQ file: 4 lines per read, each ending in a newline."""
    per_read = (header_len + 1) + (read_len + 1) + 2 + (read_len + 1)   # @header, sequence, '+', qualities
    return n_reads * per_read


def storage_cost(volume: float, copies: int, months: int, price_tb_month: float) -> float:
    """Cost of keeping `copies` copies of `volume` bytes for `months` months."""
    return volume / 1e12 * copies * months * price_tb_month


# Invented project: 24 samples, 30 million read pairs of 2 x 100 bp, 60-byte headers.
RATIO = 4.0      # assumed gzip compression ratio: measure it on the first delivered files
PRICE = 10.0     # invented price, euros per TB per month
raw = 24 * 2 * fastq_bytes(30_000_000, 100, 60) / RATIO
plan = [  # (item, bytes, copies, months)
    ("raw FASTQ.gz", raw, 2, 36),              # irreplaceable: primary copy plus backup
    ("BAM, assumed same size as raw", raw, 1, 36),  # regenerable from raw + code: no backup
    ("counts, figures, code", 5e9, 2, 36),
]
total = 0.0
for item, volume, copies, months in plan:
    cost = storage_cost(volume, copies, months, PRICE)
    total += cost
    print(f"{item:30s} {volume / 1e9:7.1f} GB  x{copies}  {cost:7.0f} EUR")
print(f"{'total':30s} {sum(v for _, v, _, _ in plan) / 1e9:7.1f} GB      {total:7.0f} EUR")
```

```text
raw FASTQ.gz                      95.4 GB  x2       69 EUR
BAM, assumed same size as raw     95.4 GB  x1       34 EUR
counts, figures, code              5.0 GB  x2        4 EUR
total                            195.8 GB          107 EUR
```

A plan kept as structured data can be checked mechanically for empty sections:

```python
SECTIONS = ["data description", "documentation and metadata", "storage and backup",
            "legal and ethical", "sharing and preservation", "responsibilities", "costs"]


def missing_sections(dmp: dict[str, str]) -> list[str]:
    """Sections that are absent or empty."""
    return [s for s in SECTIONS if not dmp.get(s, "").strip()]


draft = {
    "data description": "RNA-seq, 24 samples, FASTQ.gz (~95 GB), BAM, count matrix (TSV).",
    "storage and backup": "Institute storage, nightly backup of data/ to a second site.",
    "sharing and preservation": "Raw reads to ENA, counts to a generalist repository, at publication.",
    "costs": "",
}
print(missing_sections(draft))
```

```text
['documentation and metadata', 'legal and ethical', 'responsibilities', 'costs']
```

## Worked example

> [!example] The data description and cost sections of the invented study
> 1. **Inputs.** $n = 24$ samples, paired-end ($m = 2$), $N = 3 \times 10^7$ reads per file, $L = 100$, $h = 60$.
> 2. **Per read.** $b = 60 + 200 + 5 = 265$ bytes, so one file is $3 \times 10^7 \times 265 = 7.95$ GB uncompressed, and the study $24 \times 2 \times 7.95 = 381.6$ GB.
> 3. **Compressed.** With an assumed $r = 4$, $V_{\text{raw}} = 95.4$ GB. The plan states the assumption and when it will be checked (first delivery).
> 4. **Intermediates.** Assuming alignments the size of the compressed reads doubles the volume: 195.8 GB in all, with counts and figures.
> 5. **Costs.** At an invented 10 EUR per TB per month over 36 months: raw data in two copies 69 EUR, alignments in one copy 34 EUR, results 4 EUR, 107 EUR in total.
> 6. **What the reviewer reads** (section 1): "24 paired-end RNA-seq libraries (2 x 100 bp, 30 M pairs each), delivered as FASTQ.gz (about 95 GB); derived BAM (about 95 GB, regenerable, not backed up); count matrix and sample sheet as TSV (< 1 GB). Raw reads deposited in a controlled-access archive at publication."
>
> The storage bill is small next to the sequencing; the plan's real value is the decisions it records (two copies of raw data, none of BAM, deposit at publication).

## Common misconceptions

> [!warning] "A DMP is a formality copied from a template"
> Generic sentences commit to nothing and cannot be followed. A useful plan names systems, numbers, people and dates, and is reread when the project changes.

> [!warning] "The volume is the size of the raw data"
> Alignments, indexes and temporary files can equal or exceed the raw data during the project. Estimate each category and decide which ones are regenerable.

> [!warning] "Shared means available on request"
> Funders such as NIH expect data to be shared, with a timeline;[^nih] FAIR sharing requires a persistent identifier, metadata and a license.[^fair] A promise to answer emails meets none of these.

> [!warning] "An open-data policy means human genomes must be public"
> Plans weigh access, distribution and reuse considerations;[^nih] identifiable human data are usually shared under controlled access, as the consent allows ([[Controlled-Access Data]]).

## Exercises

> [!question] Exercise 1 (L2)
> A single-end run gives 12 samples of 40 million reads of 75 bp, with 50-byte headers. Compute the uncompressed size, then the compressed size for a measured ratio of 3.5.

> [!success]- Solution
> $b = 50 + 150 + 5 = 205$ bytes per read; per file $4 \times 10^7 \times 205 = 8.2$ GB; total $12 \times 8.2 = 98.4$ GB uncompressed ($m = 1$). Compressed: $98.4 / 3.5 \approx 28.1$ GB.

> [!question] Exercise 2 (L2, Python)
> Using `fastq_bytes`, `storage_cost`, `RATIO` and `PRICE` from above, recompute the raw volume for 48 samples with 2 x 150 bp reads (30 million pairs, 60-byte headers), and the 36-month cost of raw data in two copies plus alignments of the same size in one copy.

> [!success]- Solution
> ```python
> raw150 = 48 * 2 * fastq_bytes(30_000_000, 150, 60) / RATIO
> print(round(raw150 / 1e9, 1), "GB of FASTQ.gz")
> print(round(storage_cost(raw150, 2, 36, PRICE) + storage_cost(raw150, 1, 36, PRICE)), "EUR for raw + BAM")
> ```
> ```text
> 262.8 GB of FASTQ.gz
> 284 EUR for raw + BAM
> ```
> Doubling the samples and lengthening reads from 100 to 150 bp multiplies the volume by $2 \times 365/265 \approx 2.75$.

> [!question] Exercise 3 (L2)
> Rewrite into checkable statements: (a) "Data will be backed up regularly." (b) "Metadata will follow community standards." (c) "Data will be made available upon publication."

> [!success]- Solution
> (a) "Raw data and metadata are copied nightly to the institute's backup system at a second site; restores are tested once per quarter." (b) "Sample metadata use the checklist of the target archive and controlled terms from a named ontology; each directory has a README." (c) "Raw reads are deposited in [named archive] with sample metadata before submission of the manuscript; accessions are cited in the paper; counts are deposited in a generalist repository under CC BY." Each names a system, a frequency or a person.

> [!question] Exercise 4 (L2)
> The draft above misses four sections. For each, write one sentence for the invented study, and say which section is the most dangerous to leave empty.

> [!success]- Solution
> Documentation: "Sample sheet in TSV with one row per library, README per directory." Legal and ethical: "Participants consented to controlled-access deposit of sequence data; data are pseudonymized before analysis." Responsibilities: "The bioinformatician processes and deposits; the PI approves releases." Costs: "107 EUR of storage over 36 months (computed), plus personnel time for deposit." The most dangerous gap is **legal and ethical**: it is the only one that can make section 5 impossible, and it cannot be fixed after collection.

> [!question] Exercise 5 (L3)
> Write the sharing section (five sentences at most) of a plan for whole-genome sequencing of 300 patients, funded by NIH, consistent with the timing rule of the 2020 policy.

> [!success]- Solution
> One possible answer: "Individual-level sequence data and phenotypes will be deposited in a controlled-access genomic archive, as covered by the participants' consent. Access will be granted by the archive's data access committee to qualified researchers. Summary statistics will be deposited in an open repository with a DOI. Data will be shared as soon as possible and no later than the first publication or the end of the award, whichever comes first.[^nih] Deposition costs are included in the budget." It names the archive type, access route, timing and cost; the current NIH element list must still be checked before submission.

> [!question] Exercise 6 (L3)
> After the project, keeping the 95.4 GB of alignments for 10 more years costs 10 EUR per TB per month (invented); regenerating them takes 8 core-hours per sample at 0.05 EUR per core-hour (invented). Which is cheaper, and what must be preserved for regeneration to be possible?

> [!success]- Solution
> Storage: $0.0954 \times 120 \times 10 \approx 114$ EUR. Regeneration: $24 \times 8 \times 0.05 = 9.6$ EUR, paid only if someone needs the BAM files. Regeneration wins, provided that the raw reads, the exact reference genome, the scripts and the software versions are preserved ([[Data Preservation]], [[Computational Reproducibility]]). A plan states this trade-off explicitly rather than keeping everything by default.

## Mastery checklist

- [ ] 1 Recognized: I can say what a DMP is and name its sections.
- [ ] 2 Understood: I can explain why each section matters and how the legal section constrains the sharing section.
- [ ] 3 Practiced: I can estimate data volumes and storage costs from sequencing parameters, by hand and in code.
- [ ] 4 Applied: I wrote a complete one-page plan for [[10-genomic-pipeline]], with numbers, names and a repository.
- [ ] 5 Explained: I can review someone else's plan, point out generic statements and contradictions, and check it against a funder's current requirements.

## References

[^michener]: [[Michener 2015 - Ten Simple Rules for Creating a Good Data Management Plan]], *PLoS Computational Biology*, Rules 1 (sponsor requirements), 2 (data to be collected: types, sources, volume, formats), 8 (dissemination), 9 (roles and responsibilities) and 10 (realistic budget).
[^nih]: [[NIH 2020 - Final NIH Policy for Data Management and Sharing]], notice NOT-OD-21-013; the updated element list is in NOT-OD-26-046.
[^rdmkit]: [[ELIXIR RDMkit]], plan stage of the data life cycle.
[^fair]: [[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]], *Scientific Data*.
[^wilson]: [[Wilson 2017 - Good Enough Practices in Scientific Computing]], *PLoS Computational Biology*, "What not to put under version control".
