---
aliases:
  - Data Archive
  - Research Data Repository
  - Domain Repository
  - Generalist Repository
  - Entrepôt de données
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
  - "[[Persistent Identifier]]"
  - "[[Metadata]]"
  - "[[FAIR Principles]]"
related:
  - "[[Data Submission]]"
  - "[[Controlled-Access Data]]"
  - "[[Data License]]"
  - "[[Data Preservation]]"
  - "[[Data Backup]]"
  - "[[Open Science]]"
  - "[[Minimum Information Standard]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Tandem Mass Spectrometry]]"
  - "[[PDB Format]]"
  - "[[Cloud Computing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[European Nucleotide Archive]]"
  - "[[NCBI GenBank]]"
  - "[[Katz 2022 - The Sequence Read Archive - A Decade More of Explosive Growth]]"
  - "[[Gene Expression Omnibus]]"
  - "[[PRIDE Database]]"
  - "[[Worldwide Protein Data Bank]]"
  - "[[RCSB Protein Data Bank]]"
  - "[[Zenodo]]"
  - "[[DataCite Metadata Schema]]"
  - "[[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]]"
  - "[[ELIXIR RDMkit]]"
---

# Data Repository

> [!abstract]
> A data repository is a service that takes your data and metadata, gives them a persistent identifier and keeps them accessible for others; use the domain archive built for your data type (SRA or ENA for reads, GEO for expression, PRIDE for proteomics, PDB for structures) and a generalist repository such as Zenodo for everything else.

## Definition

A **data repository** accepts deposits of data with their metadata, assigns each deposit a persistent identifier, and keeps data and metadata retrievable under stated access and reuse terms. **Domain (discipline-specific) repositories**, often called archives, accept one data type and require the metadata its community needs; **generalist repositories** accept any research output.[^rdmkit] A repository is the infrastructure behind several FAIR principles: identifiers (F1), indexing (F4), retrieval by a standard protocol (A1) and persistent metadata (A2).[^fair]

## Why it matters

- **Journals and funders require deposition.** A paper's data availability statement points to accessions and DOIs in repositories; a reviewer or reader starts there ([[Persistent Identifier]]).
- **Reuse happens where the community looks.** Read archives, expression archives and structure archives are queried by tools and pipelines by accession; a FASTQ file on a lab web page is invisible to them ([[Biological Database]]).
- **Archives are where bioinformatics data come from.** [[10-genomic-pipeline]] downloads its inputs from SRA or ENA by accession; knowing what each archive holds, and how it is organized, decides what a reanalysis can do.
- **A repository is not a backup.** It holds the final, deposited version; the project's working data need their own backups until then ([[Data Backup]]).

## Core (L2)

### The main repositories by data type

| Data type | Repository | What it holds | Identifiers |
|---|---|---|---|
| Raw sequencing reads | **SRA** (NCBI), **ENA** (EMBL-EBI) | SRA is the largest public repository of raw sequencing reads;[^sra] ENA holds open sequencing data from raw reads to annotated sequences, with study and sample metadata[^ena] | run, sample and study accessions |
| Annotated nucleotide sequences | **GenBank**, ENA, DDBJ | the three INSDC partners exchange data daily[^genbank][^ena] | accession.version ([[Accession Number]]) |
| Functional genomics (expression, epigenomics; arrays and sequencing) | **GEO** (NCBI) | Platform, Sample and Series records; raw reads of sequencing submissions are brokered to SRA[^geo] | `GPL`, `GSM`, `GSE` |
| Mass spectrometry proteomics | **PRIDE** (EMBL-EBI) | raw files, processed results and metadata; a founding member of ProteomeXchange[^pride] | `PXD` + 6 digits[^pride] |
| Macromolecular structures | **PDB**, run by the wwPDB | the single global archive of 3D structures; RCSB PDB is one of its data centers[^wwpdb] | 4-character IDs, extended `pdb_` IDs ([[Accession Number]]) |
| Anything else: code, processed tables, figures, models, notebooks | **Zenodo** (generalist) | datasets, software and documents with DOIs; archives each GitHub release of an enabled repository[^zenodo] | DOI (version and concept) |

### Choosing a repository

```mermaid
flowchart TD
    A["One component of the dataset"] --> H{"Human data with<br/>privacy restrictions?"}
    H -- yes --> C["Controlled-access archive<br/>(see Controlled-Access Data)"]
    H -- no --> D{"A domain archive exists<br/>for this data type?"}
    D -- yes --> E["Domain archive:<br/>SRA/ENA, GEO, PRIDE, PDB..."]
    D -- no --> G["Generalist repository:<br/>Zenodo"]
    E --> L["Link all components by<br/>accession and DOI (FAIR I3)"]
    G --> L
    C --> L
```

1. **Split the dataset by data type.** One study typically has several components (reads, processed matrices, spectra, code), and each goes where it fits best.
2. **Domain archive first.** It enforces the metadata the community needs (FAIR R1.3, community standards),[^fair] its records are what domain tools query, and it may add value (GEO computes count matrices for thousands of RNA-seq studies;[^geo] SRA data are replicated on two commercial clouds[^sra]).
3. **Generalist for the rest.** Code, notebooks, supplementary tables and anything without a domain archive go to a generalist repository, which mints a DOI with a DataCite record whose general type is `Dataset`, `Software`, `ComputationalNotebook`...[^zenodo][^datacite]
4. **Link everything.** Cite the run accessions in the GEO record, the GEO and PXD accessions and the Zenodo DOI in the paper: qualified references by identifier make the pieces one dataset again (FAIR I3).[^fair]

### What to check before depositing

| Question | Why |
|---|---|
| Does it assign persistent identifiers? | Citation and resolution (F1) |
| Which metadata does it require, in which standard? | Reusability (R1.3); preparation time ([[Metadata]]) |
| Which licenses and access levels does it offer? | Reuse terms (R1.1), human data ([[Data License]], [[Controlled-Access Data]]) |
| Who runs it, and what is its commitment to long-term access? | Persistence is an organizational promise ([[Persistent Identifier]]) |
| Can files be updated, and how are versions identified? | Corrections without breaking citations |

## Advanced (L3)

- **Brokering and exchange.** Repositories pass data to each other: a GEO submission sends its original reads to SRA and its study description to BioProject,[^geo] and the INSDC partners exchange sequences daily,[^genbank] so one deposit appears under linked accessions in several places. Cite the accession you deposited, and keep the cross-references.
- **Archive versus added-value database.** The PDB archive stores what depositors submitted; RCSB.org adds views such as groups of similar proteins and computed models next to experimental ones.[^rcsb] GEO's computed count matrices are a reprocessing, not the authors' data:[^geo] know which one a reanalysis uses ([[Biological Database]]).
- **Formats are part of the contract.** The wwPDB made PDBx/mmCIF the archive format in 2014 and, in 2019, the only format accepted for crystallographic depositions ([[PDB Format]]);[^wwpdb] PRIDE supports the SDRF-Proteomics format for sample metadata and Universal Spectrum Identifiers.[^pride] A repository's accepted formats define what can be reused automatically.
- **Scale moves computation to the data.** SRA data are replicated on Google Cloud Platform and Amazon Web Services, with metadata queryable in the cloud, so a large reanalysis can run next to the data instead of downloading it ([[Cloud Computing]]).[^sra]
- **Growth.** PRIDE received on average about 534 datasets per month over the three years before its 2025 update;[^pride] archive sizes must always be quoted with a date.

## Mathematical representation

- A dataset is a set of **components** $C = \{c_1, \dots, c_m\}$ with a type function $\tau : C \to T$. Let $\delta : T \rightharpoonup R$ be the partial map from data types to domain archives, and $g \in R$ a generalist repository. The routing rule is
$$r(c) = \begin{cases} \delta(\tau(c)) & \text{if } \tau(c) \in \mathrm{dom}(\delta) \\ g & \text{otherwise.} \end{cases}$$
  > [!tip] In plain words
  > If a specialized archive exists for this type of data, send the component there; otherwise, send it to the general repository. Here $\tau(c)$ is the type of the component, and $\mathrm{dom}(\delta)$ the types that have their own archive.
- After deposition each component has an identifier $\iota(c)$. Let $G$ be the graph whose vertices are the paper and the components, with an edge when one record cites another's identifier. The dataset is **reassemblable** iff every component is reachable from the paper in $G$; an unlinked component is deposited but, for practical purposes, lost.

## Computational representation

The routing rule as a lookup with a fallback, on an invented project:

```python
# Domain archives for the data types of this note; everything else goes to a generalist one.
DOMAIN_ARCHIVE = {
    "raw sequencing reads": "SRA or ENA (INSDC)",
    "assembled sequence": "GenBank or ENA (INSDC)",
    "expression / epigenomics, processed": "GEO",
    "mass spectrometry proteomics": "PRIDE (ProteomeXchange)",
    "macromolecular structure": "PDB (wwPDB)",
}
GENERALIST = "Zenodo"


def route(components: list[tuple[str, str]]) -> dict[str, str]:
    """Map each (name, data type) to a repository: domain archive first."""
    return {name: DOMAIN_ARCHIVE.get(dtype, GENERALIST) for name, dtype in components}


project = [("FASTQ, 12 samples", "raw sequencing reads"),          # invented project
           ("gene count matrix", "expression / epigenomics, processed"),
           ("label-free MS runs", "mass spectrometry proteomics"),
           ("analysis code v1.0", "software"),
           ("figure source tables", "tabular results")]
for name, repo in route(project).items():
    print(f"{name:22} -> {repo}")
```

```text
FASTQ, 12 samples      -> SRA or ENA (INSDC)
gene count matrix      -> GEO
label-free MS runs     -> PRIDE (ProteomeXchange)
analysis code v1.0     -> Zenodo
figure source tables   -> Zenodo
```

Recognizing repository identifiers in a data availability statement (format examples with invented numbers; the patterns are loose):

```python
import re

PATTERNS = {                                  # loose patterns, for recognition only
    "GEO series": r"GSE\d+", "GEO sample": r"GSM\d+", "GEO platform": r"GPL\d+",
    "ProteomeXchange": r"PXD\d{6}",
    "PDB": r"[A-Za-z0-9]{4}", "PDB extended": r"pdb_[A-Za-z0-9]{8}",
    "DOI": r"10\.\d+(?:\.\d+)*/\S+",
}


def recognize(identifier: str) -> list[str]:
    return [ns for ns, pat in PATTERNS.items() if re.fullmatch(pat, identifier)]


for x in ["GSE123456", "PXD012345", "pdb_00001abc", "1abc", "GSE1", "10.99999/toy-rnaseq.v1"]:
    print(f"{x:24} {recognize(x)}")
```

```text
GSE123456                ['GEO series']
PXD012345                ['ProteomeXchange']
pdb_00001abc             ['PDB extended']
1abc                     ['PDB']
GSE1                     ['GEO series', 'PDB']
10.99999/toy-rnaseq.v1   ['DOI']
```

`GSE1` also has the shape of a four-character PDB ID: a bare identifier is ambiguous, so a data availability statement names the repository next to each identifier ([[Accession Number#Deeper (L2)]]).

## Worked example

> [!example] Where does each part of a multi-omics study go?
> An invented study measures heat-stress responses in yeast by RNA-seq and by label-free proteomics, solves one protein structure by X-ray crystallography, and analyzes everything with a Python package.
> 1. **Reads** (FASTQ): SRA or ENA, with study, sample and run metadata.[^sra][^ena] If processed expression data go to GEO, a GEO submission brokers the reads to SRA itself.[^geo]
> 2. **Processed expression** (count matrix, sample annotations): GEO, as one Series with one Sample record per library.[^geo]
> 3. **Proteomics**: raw MS files, identification and quantification results, and sample metadata (in SDRF-Proteomics) to PRIDE, which returns a PXD accession.[^pride]
> 4. **Structure**: coordinates and experimental data to the PDB through the wwPDB, in PDBx/mmCIF.[^wwpdb]
> 5. **Code and figure tables**: a tagged release archived in Zenodo with a version DOI ([[Software Release]]); figure source tables in the same or a separate Zenodo record.[^zenodo]
> 6. **Data availability statement**: "Reads: SRA/ENA accession; expression: GEO GSE...; proteomics: PRIDE PXD...; structure: PDB ID; code: Zenodo DOI", each with its repository name. Every component is reachable from the paper, and the GEO record links to its reads, so the dataset is reassemblable.

## Common misconceptions

> [!warning] "Supplementary files are a repository"
> A journal supplement has no record-level identifier, rarely has structured metadata or a license, and is invisible to the tools that query archives; it fails most FAIR principles (see [[FAIR Principles#Worked example]]).[^fair]

> [!warning] "A generalist repository is fine for everything"
> It is fine for what has no domain home. For reads, expression data, proteomics or structures, the domain archive enforces the community's metadata (R1.3) and is where reusers look; a FASTQ deposited only in a generalist repository is harder to find and to reuse.[^fair]

> [!warning] "GEO stores the reads"
> For sequencing submissions, GEO keeps the processed data and the sample descriptions, and the original reads go to SRA.[^geo] A reanalysis from raw data starts from the SRA runs linked to the GSE.

> [!warning] "Once deposited, the data are the archive's problem"
> The archive keeps what you gave it. Wrong sample labels, missing units or an absent license stay wrong until the submitter corrects them: the quality of the deposit is decided before submission ([[Metadata]], [[Data Submission]]).

## Exercises

> [!question] Exercise 1 (L2)
> Choose a repository for each: (a) Illumina reads from mouse liver; (b) a cryo-EM structure of a protein complex; (c) Orbitrap raw files of a phosphoproteomics study; (d) the Snakemake workflow of the analysis; (e) whole-genome sequences of cancer patients; (f) a table of growth curves with no domain archive.

> [!success]- Solution
> (a) SRA or ENA.[^sra][^ena] (b) PDB through the wwPDB.[^wwpdb] (c) PRIDE, or another ProteomeXchange member.[^pride] (d) Zenodo, as an archived release with a DOI.[^zenodo] (e) A controlled-access archive, because of patient privacy ([[Controlled-Access Data]]); the study description can still be public (FAIR A1.2). (f) A generalist repository such as Zenodo, with good metadata, since no domain archive applies.

> [!question] Exercise 2 (L2)
> A colleague proposes to put 2 TB of FASTQ files on Zenodo "because it gives a DOI". Give three reasons to use SRA or ENA instead.

> [!success]- Solution
> (1) Community metadata: the read archives require study, sample and run descriptions that reusers need (R1.3).[^ena][^fair] (2) Discoverability: read archives are what pipelines and reanalysis tools query by accession ([[Biological Database]]). (3) Added value at scale: SRA data are replicated in the cloud for computation next to the data.[^sra] The DOI argument does not hold either: archive accessions are persistent identifiers too ([[Persistent Identifier]]).

> [!question] Exercise 3 (L2, Python)
> Extend the routing rule with an access level: any component marked `"controlled"` goes to a controlled-access archive, whatever its type. Test it on tumour WGS reads (controlled), mouse RNA-seq reads (open) and plasmid maps (open).

> [!success]- Solution
> ```python
> def route_v2(components: list[tuple[str, str, str]]) -> dict[str, str]:
>     """(name, data type, access): human data with restrictions go to controlled access."""
>     out = {}
>     for name, dtype, access in components:
>         if access == "controlled":
>             out[name] = "controlled-access archive"
>         else:
>             out[name] = DOMAIN_ARCHIVE.get(dtype, GENERALIST)
>     return out
>
>
> print(route_v2([("tumour WGS reads", "raw sequencing reads", "controlled"),
>                 ("mouse RNA-seq reads", "raw sequencing reads", "open"),
>                 ("plasmid maps", "plasmid map", "open")]))
> ```
> ```text
> {'tumour WGS reads': 'controlled-access archive', 'mouse RNA-seq reads': 'SRA or ENA (INSDC)', 'plasmid maps': 'Zenodo'}
> ```
> The access test comes first because privacy constraints override the data-type rule (the first branch of the flowchart).

> [!question] Exercise 4 (L3)
> For each FAIR letter, say which principles a good repository guarantees by itself and which depend on the submitter.

> [!success]- Solution
> Guaranteed by the repository: F1 (it mints identifiers), F4 (it indexes records), A1, A1.1, A1.2 (standard protocols, authentication where needed) and A2 (it keeps metadata, for example for withdrawn records), plus F3 if its records embed their own identifier.[^fair] Dependent on the submitter: F2 and R1 (rich metadata), I1-I3 (using the requested formats, ontology terms and links to other records), R1.1 (choosing a license), R1.2 (provenance) and R1.3 (filling the community checklist). A repository makes data findable and accessible; interoperability and reusability are written by the submitter.

> [!question] Exercise 5 (L3)
> Model the worked example as a citation graph: vertices paper, reads, GEO series, PXD dataset, PDB entry, Zenodo release; edges as described in step 6, plus GEO → reads. Which component becomes unreachable if the paper forgets the Zenodo DOI, and which edge makes the reads reachable even if the paper cites only the GEO series?

> [!success]- Solution
> Without the DOI in the paper, the Zenodo release has no incoming edge (nothing else cites it) and is unreachable: deposited but lost to readers. The reads stay reachable through the edge GEO → reads, created by GEO's brokering of the reads to SRA and the link between the records.[^geo] Hence the rule: every component cited from the paper, and cross-references kept between records.

## Mastery checklist

- [ ] 1 Recognized: I can name the repository for reads, expression data, proteomics, structures and code.
- [ ] 2 Understood: I can explain domain versus generalist repositories, the domain-first rule, and what a repository guarantees for FAIR.
- [ ] 3 Practiced: I can route the components of a study, recognize repository identifiers, and check that the citation graph is connected.
- [ ] 4 Applied: I deposited a real dataset or software release and cited its identifiers in a data availability statement.
- [ ] 5 Explained: I can teach brokering, added-value reprocessing, format policies and controlled access, with the archives' current documentation.

## References

[^rdmkit]: [[ELIXIR RDMkit]], domain pages and data life cycle.
[^fair]: [[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]], *Scientific Data*.
[^sra]: [[Katz 2022 - The Sequence Read Archive - A Decade More of Explosive Growth]], *Nucleic Acids Research*, cloud section.
[^ena]: [[European Nucleotide Archive]].
[^genbank]: [[NCBI GenBank]], exchange and submission.
[^geo]: [[Gene Expression Omnibus]], overview page, NCBI Handbook GEO chapter and 2024 update.
[^pride]: [[PRIDE Database]], 2025 update and submission documentation.
[^wwpdb]: [[Worldwide Protein Data Bank]], file-format policy.
[^rcsb]: [[RCSB Protein Data Bank]].
[^zenodo]: [[Zenodo]].
[^datacite]: [[DataCite Metadata Schema]], `resourceTypeGeneral` list.
