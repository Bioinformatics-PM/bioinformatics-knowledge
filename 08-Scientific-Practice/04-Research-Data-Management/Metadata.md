---
aliases:
  - Data Description
  - Descriptive Metadata
  - Structural Metadata
  - Administrative Metadata
  - Métadonnées
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Biological Database]]"
  - "[[Biological Ontology]]"
  - "[[Data Serialization]]"
  - "[[Tidy Data]]"
related:
  - "[[Persistent Identifier]]"
  - "[[FAIR Principles]]"
  - "[[Data Repository]]"
  - "[[Minimum Information Standard]]"
  - "[[Data Provenance]]"
  - "[[Accession Number]]"
  - "[[Data Management Plan]]"
  - "[[Electronic Lab Notebook]]"
  - "[[Batch Effect]]"
projects:
  - "[[10-genomic-pipeline]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[Understanding Metadata (Riley)]]"
  - "[[DataCite Metadata Schema]]"
  - "[[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]]"
  - "[[ELIXIR RDMkit]]"
  - "[[European Nucleotide Archive]]"
  - "[[NCBI GenBank]]"
  - "[[Gene Ontology]]"
  - "[[Citation File Format]]"
  - "[[JSON Schema]]"
  - "[[Brazma 2001 - Minimum Information About a Microarray Experiment]]"
---

# Metadata

> [!abstract]
> Metadata are data about data: who produced a dataset, what it contains, how and when it was made, and how its files fit together; written with controlled vocabularies, they let people and programs find, understand and reuse the data without asking the author.

## Definition

**Metadata** are structured information that describes, explains or locates a resource so that it can be found, used and managed. Three classical types are distinguished:[^riley]

- **Descriptive** metadata describe the content of a resource, to find or understand it (title, creators, keywords, organism, tissue).
- **Structural** metadata say how the parts of a resource relate to each other (which files form a dataset, which reads are pairs).
- **Administrative** metadata serve to manage a resource and record its creation; they include **technical** metadata needed to decode files, **preservation** metadata and **rights** metadata.

A **controlled vocabulary** fixes the allowed values of a field, so that one concept has one spelling; ontologies add identifiers, definitions and relations to such vocabularies ([[Biological Ontology]]).

## Why it matters

- **Data without metadata are noise.** A count matrix with sample names `S1` to `S8` cannot be reanalyzed unless someone says which samples were treated. Archives such as ENA hold the study and sample metadata behind each dataset precisely for this reason,[^ena] and GenBank submissions go with BioProject and BioSample records.[^genbank]
- **Metadata make data findable and reusable.** Rich metadata, which explicitly include the identifier of the data they describe, are FAIR principles F2 and F3, and rich description with provenance and community standards is principle R1 ([[FAIR Principles]]).[^fair]
- **Metadata catch confounding.** A batch effect can only be detected if the sequencing run, the date and the operator were recorded with each sample ([[Batch Effect]]).
- **In the Lab.** Every [[Bioinformatics Lab]] repository has a README (descriptive and structural metadata for code) and a license (rights metadata); [[10-genomic-pipeline]] records accessions, versions and checksums of its inputs ([[Accession Number]], [[Data Integrity]]).

## Core (L2)

### Who, what, how, when

A useful record answers six questions. The table maps them to the three types on an RNA-seq dataset (invented values):

| Question | Example field | Value | Type |
|---|---|---|---|
| Who? | creators, contact, institution | Doe, Jane | descriptive |
| What? | title, organism, tissue, assay | yeast, RNA-seq | descriptive |
| How? | library protocol, instrument, software and versions | poly-A, paired-end 2 × 100 | administrative (technical), provenance |
| When? | collection date, sequencing date | 2026-03-04 | descriptive / administrative |
| How do the parts fit? | sample → run → files, read 1 / read 2 | `S1_R1.fastq.gz` pairs with `S1_R2.fastq.gz` | structural |
| Under which terms? | license, access conditions | CC BY 4.0 | administrative (rights) |

The types overlap: a sequencing run identifier is technical (how the data were made) and structural (which files belong to which sample). The classification is a checklist, not a partition.

### Three levels of description

```mermaid
flowchart TB
    D["Dataset / study<br/>title, creators, publisher, year, license, identifier"] --> S1["Sample S1<br/>organism, tissue, condition, date"]
    D --> S2["Sample S2<br/>..."]
    S1 --> R["Sequencing run<br/>instrument, layout, library"]
    R --> F1["S1_R1.fastq.gz<br/>format, size, checksum"]
    R --> F2["S1_R2.fastq.gz<br/>format, size, checksum"]
```

- **Dataset level.** A citation-style record. The DataCite schema, used for every DOI DataCite registers, makes six properties mandatory: Identifier (with its type), Creator, Title, Publisher, PublicationYear and ResourceType (with a general type taken from a controlled list).[^datacite] Software has its own citation metadata, such as the `CITATION.cff` file whose schema requires `cff-version`, `message`, `title` and `authors` ([[Software Release]]).[^cff]
- **Sample level.** A table with one row per sample and one column per attribute: the shape of [[Tidy Data]]. This is where controlled vocabularies matter most.
- **File level.** Technical metadata: format, size, checksum ([[Data Integrity]]), and the structural links between files.

### Controlled vocabularies

Free text multiplies spellings: `Liver`, `liver `, `hepatic tissue` are three strings for one tissue, and a program grouping by tissue will see three groups. Three remedies, in increasing strength:

1. **A local list of allowed values**, with documented synonyms mapped to one term.
2. **A community vocabulary** shared by everyone who submits to an archive.
3. **An ontology term** with a stable identifier, such as `GO:0005739` for mitochondrion in the Gene Ontology:[^go] files store the identifier, and the label can change without breaking anything ([[Biological Ontology]]).

Rules that make values machine-readable: dates in ISO 8601 (`2026-03-04`, never `04/03/2026`, which is ambiguous), units in the column name or a dedicated field, an explicit code for "not collected" instead of an empty cell, and one value per cell.

## Advanced (L3)

- **Metadata are validated, not just written.** A schema states required fields, types and allowed values, and a validator checks every record before submission. JSON Schema is a standard way to express such a contract (`required`, `type`, `enum`, `properties`, `additionalProperties`).[^jsonschema]
- **Minimum information standards.** MIAME (2001) listed the information needed to interpret a microarray experiment and verify its results (design, arrays, samples, hybridizations, measurements, normalization), and became the model for later checklists; it specifies content, not a file format.[^miame] See [[Minimum Information Standard]].
- **Quality depends on submitters.** Archive metadata are only as good as what was submitted; check sample descriptions before combining datasets from different studies.[^ena]
- **Provenance is metadata about processes.** Which inputs, code, parameters and versions produced a file is the subject of [[Data Provenance]]; an [[Electronic Lab Notebook]] is where much of it is first written down.
- **Machine-actionable metadata.** FAIR asks that metadata use a formal, shared language and vocabularies that are themselves FAIR, and that they stay available even when the data are not ([[FAIR Principles]]).[^fair]

## Mathematical representation

- Let $P$ be a set of **properties**. A metadata record is a partial function $r : P \rightharpoonup V$ assigning values to some properties; $\mathrm{dom}(r) \subseteq P$ is the set of properties it fills.
- A **schema** is a pair $(R, \{D_p\}_{p \in P})$ with required properties $R \subseteq P$ and a domain $D_p$ of allowed values for each property. A record is **valid** iff
$$R \subseteq \mathrm{dom}(r) \quad \text{and} \quad \forall p \in \mathrm{dom}(r),\ r(p) \in D_p.$$
  > [!tip] In plain words
  > Two checks: every required property is filled in, and every value filled in is an allowed one. If a date is required, leaving it out fails the first check, and writing "last spring" fails the second.
- A **controlled vocabulary** is a finite domain $D_p = V_p$. Normalization is a map $\nu : \Sigma^* \to V_p \cup \{\bot\}$ from free text to a term, with $\bot$ for "unknown, needs curation".
- **Completeness** of a record with respect to recommended properties $Q \subseteq P$: $c(r) = |\mathrm{dom}(r) \cap Q| / |Q| \in [0, 1]$. Validity is binary; completeness measures how far a valid record is from a rich one.

## Computational representation

A simplified, DataCite-inspired record for an invented dataset (placeholder DOI and invented ORCID iD), stored as JSON ([[Data Serialization]]) and checked against the six mandatory properties, their types and part of the `resourceTypeGeneral` controlled list:[^datacite]

```python
import json

# Simplified, DataCite-inspired record for an invented dataset.
record_text = """{
  "identifier": {"identifier": "10.99999/toy-rnaseq.v1", "identifierType": "DOI"},
  "creators": [{"name": "Doe, Jane", "nameIdentifier": "0000-0002-1234-5677"}],
  "titles": [{"title": "RNA-seq of toy yeast strains under heat stress"}],
  "publisher": "Zenodo",
  "publicationYear": 2026,
  "resourceType": {"resourceTypeGeneral": "Dataset", "resourceType": "RNA-seq counts"}
}"""

REQUIRED = {                     # property -> expected JSON type
    "identifier": dict, "creators": list, "titles": list,
    "publisher": str, "publicationYear": int, "resourceType": dict,
}
RESOURCE_TYPES = {"Audiovisual", "ComputationalNotebook", "Dataset",
                  "Software", "Text", "Award", "Project"}   # part of the controlled list


def validate(rec: dict) -> list[str]:
    errors = [f"missing: {k}" for k in REQUIRED if k not in rec]
    errors += [f"wrong type: {k}" for k, t in REQUIRED.items()
               if k in rec and not isinstance(rec[k], t)]
    if isinstance(rec.get("identifier"), dict) and "identifierType" not in rec["identifier"]:
        errors.append("identifier needs identifierType")
    rtype = rec.get("resourceType", {})
    if isinstance(rtype, dict) and rtype.get("resourceTypeGeneral") not in RESOURCE_TYPES:
        errors.append(f"resourceTypeGeneral not in controlled list: {rtype.get('resourceTypeGeneral')!r}")
    if isinstance(rec.get("creators"), list) and not all("name" in c for c in rec["creators"]):
        errors.append("every creator needs a name")
    return errors


good = json.loads(record_text)
print(validate(good))
bad = dict(good, publicationYear="2026", resourceType={"resourceTypeGeneral": "data"})
del bad["publisher"]
print(validate(bad))
```

```text
[]
['missing: publisher', 'wrong type: publicationYear', "resourceTypeGeneral not in controlled list: 'data'"]
```

Sample-level metadata as a CSV sample sheet (invented), normalized with two controlled vocabularies and an ISO 8601 date check:

```python
import csv
import io
from datetime import date

sheet = """sample,tissue,sex,collected,run
S1,Liver,F,2026-03-04,run1
S2,liver ,female,04/03/2026,run1
S3,hepatic tissue,M,2026-03-05,run2
S4,kidney,unknown,2026-03-05,run2
"""

TISSUE = {"liver": "liver", "hepatic tissue": "liver", "kidney": "kidney"}   # synonym -> term
SEX = {"f": "female", "female": "female", "m": "male", "male": "male",
       "unknown": "not collected"}


def normalize(row: dict) -> tuple[dict, list[str]]:
    clean, issues = dict(row), []
    for field, vocab in (("tissue", TISSUE), ("sex", SEX)):
        key = row[field].strip().lower()
        if key in vocab:
            clean[field] = vocab[key]
        else:
            issues.append(f"{row['sample']}: {field} {row[field]!r} not in vocabulary")
    try:
        date.fromisoformat(row["collected"])
    except ValueError:
        issues.append(f"{row['sample']}: date {row['collected']!r} is not ISO 8601")
    return clean, issues


rows = list(csv.DictReader(io.StringIO(sheet)))
for row in rows:
    clean, issues = normalize(row)
    print(clean["sample"], clean["tissue"], clean["sex"], issues)
```

```text
S1 liver female []
S2 liver female ["S2: date '04/03/2026' is not ISO 8601"]
S3 liver male []
S4 kidney not collected []
```

The date of S2 is flagged, not guessed: `04/03/2026` is 4 March or 3 April depending on the country, and only the person who wrote it can say which.

## Worked example

> [!example] From a spreadsheet to a submittable description
> A student wants to deposit the four samples of the sample sheet above (invented) with a processed count matrix.
> 1. **Classify the columns.** `sample` and `run` are structural (they link rows to files); `tissue`, `sex`, `collected` are descriptive; the run also carries technical information (instrument, layout) that belongs in a run table.
> 2. **Normalize.** Map `Liver`, `liver `, `hepatic tissue` to one term; replace `unknown` by an explicit "not collected"; ask the author for the date of S2 and store it as ISO 8601. In a real submission, use the ontology terms requested by the archive rather than a local list.
> 3. **Check the design in the metadata.** The two liver samples S1 and S2 were sequenced in `run1`, S3 in `run2`: if S1, S2 were controls and S3 treated, run and treatment would be confounded, a problem visible only because `run` was recorded ([[Batch Effect]]).
> 4. **Dataset record.** Write the six mandatory DataCite properties (identifier assigned by the repository, creators with ORCID iDs, title, publisher, year, `resourceTypeGeneral` = `Dataset`) and validate them as above.[^datacite]
> 5. **File level.** List each file with format, size and SHA-256 checksum, and state which files are read 1 and read 2.

## Common misconceptions

> [!warning] "Metadata is the title and the abstract"
> That is only descriptive metadata. Without structural metadata nobody knows which files are pairs or which run belongs to which sample, and without technical and rights metadata the files cannot be decoded or legally reused.[^riley]

> [!warning] "Free text is more flexible, so it is better"
> Free text is flexible for the writer and costly for every reader: each spelling becomes a separate category in code. Controlled values, ideally ontology identifiers, are what make metadata interoperable (FAIR principle I2: vocabularies that follow FAIR principles).[^fair]

> [!warning] "The paper's methods section is enough metadata"
> A methods section is prose for humans, written once for all samples. Reanalysis needs per-sample, machine-readable attributes, which is why archives ask for study and sample records and not just a citation.[^ena][^genbank]

> [!warning] "Metadata can be added at the end, at submission"
> Details not recorded at collection (date, operator, run, kit lot) are often impossible to recover months later. Metadata are written during the project, in the sample sheet and the [[Electronic Lab Notebook]], and only assembled at submission ([[Research Data Life Cycle]]).[^rdmkit]

## Exercises

> [!question] Exercise 1 (L2)
> Classify as descriptive, structural or administrative (with subtype): (a) `organism = Saccharomyces cerevisiae`; (b) `license = CC BY 4.0`; (c) `file_format = FASTQ, gzip-compressed`; (d) `mate_file = S1_R2.fastq.gz`; (e) `md5 = 3f2a...`; (f) `keywords = heat stress`.

> [!success]- Solution
> (a) Descriptive. (b) Administrative, rights. (c) Administrative, technical (needed to decode the file). (d) Structural (relation between two files). (e) Administrative: technical, and preservation, since it lets future users check that the file is unchanged. (f) Descriptive. Some fields serve two roles; the classification is used to check that nothing is missing.[^riley]

> [!question] Exercise 2 (L2)
> List the problems in this sample sheet row and fix them: `S7, Mouse, 8 wk, liver/kidney, treated?, 12-05-26, `.

> [!success]- Solution
> `Mouse` should be a controlled organism name or identifier; `8 wk` mixes a value and a unit (use `age_weeks = 8`); `liver/kidney` puts two values in one cell (two samples, or a pooled-sample field); `treated?` is uncertain free text (use a controlled condition and resolve the doubt); `12-05-26` is ambiguous (ISO 8601: `2026-05-12` or whatever the author confirms); the empty last cell should say "not collected" or "not applicable".

> [!question] Exercise 3 (L2, Python)
> Extend `normalize` so that it also flags any `run` value that does not match `run` followed by digits, and test it on a row with `run = Run 3`. Then compute the completeness of the `good` record with respect to the recommended set `{"subjects", "descriptions", "rightsList", "relatedIdentifiers"}`.

> [!success]- Solution
> ```python
> import re
>
> RUN_RE = re.compile(r"^run\d+$")
>
>
> def normalize_with_run(row: dict) -> tuple[dict, list[str]]:
>     clean, issues = normalize(row)
>     if not RUN_RE.match(row["run"]):
>         issues.append(f"{row['sample']}: run {row['run']!r} does not match run<digits>")
>     return clean, issues
>
>
> print(normalize_with_run(dict(rows[0], run="Run 3"))[1])
> recommended = {"subjects", "descriptions", "rightsList", "relatedIdentifiers"}
> print(len(recommended & good.keys()) / len(recommended))
> ```
> ```text
> ["S1: run 'Run 3' does not match run<digits>"]
> 0.0
> ```
> The record is valid but has completeness 0 for these fields: valid means "acceptable", not "rich". Adding a description, a license and a link to the paper raises it.

> [!question] Exercise 4 (L3)
> Write a JSON Schema (2020-12) for one row of the sample sheet: all five fields required, `tissue` and `sex` restricted to the controlled values, `collected` a string matching `YYYY-MM-DD`, no other fields allowed.

> [!success]- Solution
> ```json
> {
>   "$schema": "https://json-schema.org/draft/2020-12/schema",
>   "type": "object",
>   "required": ["sample", "tissue", "sex", "collected", "run"],
>   "properties": {
>     "sample": {"type": "string"},
>     "tissue": {"enum": ["liver", "kidney"]},
>     "sex": {"enum": ["female", "male", "not collected"]},
>     "collected": {"type": "string", "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}$"},
>     "run": {"type": "string", "pattern": "^run[0-9]+$"}
>   },
>   "additionalProperties": false
> }
> ```
> `enum` encodes the controlled vocabulary, `required` the mandatory fields, `additionalProperties: false` closes the record.[^jsonschema] The pattern only checks the shape of the date (it accepts `2026-13-45`), and `format: date` is not asserted by default in 2020-12,[^jsonschema] so a real pipeline still parses the date, as `normalize` does.

> [!question] Exercise 5 (L3)
> For the outputs of [[10-genomic-pipeline]] (VCF files from public reads), draft the metadata at the three levels, and say which FAIR principles each part serves.

> [!success]- Solution
> Dataset: DataCite mandatory properties, plus a license, a description and related identifiers pointing to the input accessions and the pipeline's software release (F2, F3, R1.1, I3).[^datacite][^fair] Samples: the input accessions with versions, organism and sample attributes copied from the archive records, in controlled terms (I2, R1.3). Files: format and version of the VCF specification, reference genome assembly, size, checksum; provenance: pipeline version, parameters, run date (R1.2, [[Data Provenance]]).

## Mastery checklist

- [ ] 1 Recognized: I can define metadata and name the descriptive, structural and administrative types.
- [ ] 2 Understood: I can explain why controlled vocabularies, ISO dates and explicit missing values matter, and classify any field of a sample sheet.
- [ ] 3 Practiced: I can write and validate a dataset record and normalize a sample sheet in code.
- [ ] 4 Applied: I wrote the metadata of a real dataset (sample sheet, dataset record, file manifest) and it passed an archive's or repository's validation.
- [ ] 5 Explained: I can teach how metadata serve FAIR, how minimum information standards and schemas enforce them, and why they must be written during the project.

## References

[^riley]: [[Understanding Metadata (Riley)]], NISO Primer (2017), types of metadata.
[^datacite]: [[DataCite Metadata Schema]], version 4.6, mandatory properties and `resourceTypeGeneral` list.
[^fair]: [[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]], *Scientific Data*.
[^rdmkit]: [[ELIXIR RDMkit]], data life cycle.
[^ena]: [[European Nucleotide Archive]], study and sample metadata.
[^genbank]: [[NCBI GenBank]], submission (BioProject and BioSample records).
[^go]: [[Gene Ontology]].
[^cff]: [[Citation File Format]], schema 1.2.0.
[^jsonschema]: [[JSON Schema]], 2020-12 Validation.
[^miame]: [[Brazma 2001 - Minimum Information About a Microarray Experiment]], *Nature Genetics*.
