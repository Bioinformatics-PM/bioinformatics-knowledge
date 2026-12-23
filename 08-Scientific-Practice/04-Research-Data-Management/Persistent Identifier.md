---
aliases:
  - PID
  - Digital Object Identifier
  - ORCID iD
  - Identifiant pérenne
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Accession Number]]"
  - "[[Reference Management]]"
  - "[[Metadata]]"
  - "[[Modular Arithmetic]]"
related:
  - "[[FAIR Principles]]"
  - "[[Data Repository]]"
  - "[[Software Release]]"
  - "[[Biological Database]]"
  - "[[Identifier Mapping]]"
  - "[[Data Provenance]]"
  - "[[Hash Function]]"
  - "[[Regular Expression]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[DOI Handbook]]"
  - "[[ORCID]]"
  - "[[DataCite Metadata Schema]]"
  - "[[Zenodo]]"
  - "[[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]]"
  - "[[McMurry 2017 - Identifiers for the 21st Century]]"
  - "[[NCBI GenBank]]"
---

# Persistent Identifier

> [!abstract]
> A persistent identifier is a name for a paper, a dataset, a piece of software or a person that never changes and can always be resolved to where the thing currently lives: DOIs for publications, data and software, ORCID iDs for people, accessions for database records.

## Definition

A **persistent identifier (PID)** is a globally unique, never-reassigned identifier for a digital object or an entity, maintained by an organization that keeps it **resolvable**: a resolver maps the identifier to the object's current location, which may change while the identifier does not. The first FAIR principle asks that data and metadata be assigned a globally unique and persistent identifier.[^fair] Three families matter to a bioinformatician:

- the **DOI** (Digital Object Identifier), a prefix and a suffix separated by a slash, resolved through the DOI system;[^doi]
- the **ORCID iD**, a 16-character identifier for a researcher, written as an https URI, whose last character is a check character;[^orcid]
- the **accession number** of a database record, persistent within its database and versioned ([[Accession Number]]).

## Why it matters

- **Citation of data and software.** A dataset or a software release with a DOI can be cited like a paper; DataCite requires a minimal metadata record (identifier, creator, title, publisher, year, resource type) for every DOI it registers ([[Metadata]]).[^datacite]
- **Links that do not rot.** A URL names a location; when a server is reorganized, it breaks. A PID names the object and is redirected by its resolver, so a paper's data availability statement still works years later.
- **People are ambiguous, iDs are not.** Two "J. Smith" in one field, or one person under two spellings, are told apart by their ORCID iDs.[^orcid]
- **Integration.** Life-science data are spread across thousands of databases; identifiers are what lets them be linked at scale.[^mcmurry] Joining records from different databases starts from their identifiers ([[Identifier Mapping]]).
- **In the Lab.** [[10-genomic-pipeline]] stores input accessions with versions, and its release can carry a DOI ([[Software Release]]).

## Core (L2)

### Three families

| Identifies | PID | Example | Issued by | Resolver |
|---|---|---|---|---|
| papers, datasets, software | DOI | `10.1038/sdata.2016.18` (the FAIR paper)[^fair] | registration agencies, such as DataCite for data,[^datacite] via repositories such as Zenodo[^zenodo] | `https://doi.org/` + DOI |
| researchers | ORCID iD | `0000-0002-1234-5677` (invented) | ORCID | `https://orcid.org/` + iD[^orcid] |
| database records | accession(.version) | `NM_000546.6` | the database | the database's web site and APIs |

**DOI.** The anatomy (`10.` + registrant code, `/`, suffix) and case-insensitive matching are covered in [[Reference Management]]; the syntax contains no check character, so a mistyped DOI can only be caught by trying to resolve it.[^doi] A repository mints the DOI when the object is deposited; Zenodo, for instance, gives each archived software release a **version DOI** and a **concept DOI** that stands for all versions ([[Software Release]]).[^zenodo]

**ORCID iD.** Sixteen characters in four hyphen-separated blocks of four, compatible with the ISNI standard (ISO 27729); the last character is computed with ISO/IEC 7064 MOD 11-2 and is a digit or `X`, which stands for 10.[^orcid] A check character catches typing errors; it does not prove the iD is registered.

**Accessions.** An accession is persistent within its database, and `accession.version` pins one exact sequence; the version increases when the sequence changes.[^genbank] An accession alone is ambiguous across databases: store it with its namespace ([[Accession Number#Deeper (L2)]]).

```mermaid
flowchart LR
    P["Paper or data availability<br/>statement cites<br/>doi:10.xxxx/abc"] --> R["Resolver<br/>doi.org"]
    R -- "current record" --> L1["Landing page<br/>metadata + files"]
    M["Repository migrates<br/>the files"] -. "updates the<br/>resolver record" .-> R
    R -. "after migration" .-> L2["New landing page"]
```

The identifier in the paper never changes; the resolver record does.

### Using PIDs well

1. **Cite the identifier, not the URL of the day**: `https://doi.org/...`, `https://orcid.org/...`, `accession.version`.
2. **Cite the version you used**: a version DOI or `accession.version` in a methods section, the concept DOI or unversioned accession for "this resource in general".[^zenodo]
3. **Validate before storing**: check formats (and the ORCID check character) when identifiers enter a pipeline, not when a reviewer finds the error.
4. **Put PIDs in metadata**: creators with ORCID iDs, related papers and inputs with DOIs and accessions ([[Metadata]], FAIR principle F3: metadata include the identifier of the data they describe).[^fair]

## Advanced (L3)

- **Persistence is an organizational commitment.** Nothing in the string guarantees persistence: it lasts as long as the issuing organization keeps the records and the resolver running. Choosing a repository is partly choosing who keeps that promise ([[Data Repository]]).
- **Opaque identifiers.** An identifier that encodes meaning (a gene name, a lab, a date) must change when the meaning changes, which breaks persistence; opaque identifiers carry no meaning, and the meaning lives in the metadata attached to them.
- **Version and concept.** Every identifier scheme must decide what a new version gets: Zenodo uses two DOI levels,[^zenodo] sequence archives a `.version` suffix,[^genbank] and a pipeline needs both levels too (Exercise 4).
- **Design lessons.** McMurry and colleagues distilled ten lessons for identifier providers (database maintainers) and for everyone who references identifiers, focused on web-based identifiers in the life sciences;[^mcmurry] read them before designing identifiers for a Lab database.
- **Registered versus content identifiers.** A PID is assigned by a registry; a checksum is computed from the content ([[Hash Function]]). The first survives a format conversion, the second detects any change of bytes: provenance records keep both ([[Data Provenance]]).

## Mathematical representation

**Persistence.** Let $O$ be the objects and $I$ the identifiers. An assignment $\iota : O \to I$ is **injective** (unique) and, once made, never redone (no reassignment). Resolution is a time-dependent map $\rho_t : I \to U$ to locations $U$; persistence means $\rho_t(\iota(o))$ always leads to $o$ even though $\rho_t$ changes with $t$.

**MOD 11-2 check character.** For the first 15 digits $d_1, \dots, d_{15}$ of an ORCID iD, the procedure $s_0 = 0$, $s_i = 2\,(s_{i-1} + d_i)$ gives $s_{15} = \sum_{i=1}^{15} d_i\, 2^{16-i}$, and the check value is $c = (12 - s_{15} \bmod 11) \bmod 11$, written `X` when $c = 10$. Hence every valid iD satisfies

$$\sum_{i=1}^{15} d_i\, 2^{16-i} + c \equiv 1 \pmod{11}.$$

> [!tip] In plain words
> Each digit is multiplied by its own power of 2, and the last character is chosen so that the total leaves a remainder of 1 when divided by 11. If a digit is mistyped, the remainder is no longer 1.

**What it detects.** Changing $d_k$ into $d_k'$ changes the left side by $(d_k' - d_k)\, 2^{16-k}$. Since 11 is prime, $0 < |d_k' - d_k| \le 9$ and $2^{16-k} \not\equiv 0 \pmod{11}$, the product is not $0 \bmod 11$: **every single-digit error is detected**. Swapping adjacent $d_k \neq d_{k+1}$ changes it by $(d_{k+1} - d_k)(2^{16-k} - 2^{15-k}) = (d_{k+1} - d_k)\, 2^{15-k} \not\equiv 0$: **every adjacent transposition is detected**. This is why the modulus is the prime 11, at the price of an eleventh symbol, `X` ([[Modular Arithmetic]]).

## Computational representation

ORCID iD validation from the format description:[^orcid] a [[Regular Expression|regular expression]] for the shape, then the check character.

```python
import re

ORCID_RE = re.compile(r"^(?:https://orcid\.org/)?(\d{4})-(\d{4})-(\d{4})-(\d{3}[\dX])$")


def orcid_check_char(base15: str) -> str:
    """ISO/IEC 7064 MOD 11-2 check character of the first 15 digits."""
    total = 0
    for ch in base15:
        total = (total + int(ch)) * 2
    result = (12 - total % 11) % 11
    return "X" if result == 10 else str(result)


def is_valid_orcid(text: str) -> bool:
    m = ORCID_RE.match(text.strip())
    if not m:
        return False
    digits = "".join(m.groups())
    return orcid_check_char(digits[:15]) == digits[15]


for s in ["0000-0002-1234-5677",                 # invented, valid
          "https://orcid.org/0000-0003-4567-890X",  # invented, valid, ends in X
          "0000-0002-1243-5677",                 # adjacent digits swapped
          "0000-0002-1234-5577",                 # one digit changed
          "0000-0002-1234-567"]:                 # too short
    print(f"{s:40} {is_valid_orcid(s)}")
```

```text
0000-0002-1234-5677                      True
https://orcid.org/0000-0003-4567-890X    True
0000-0002-1243-5677                      False
0000-0002-1234-5577                      False
0000-0002-1234-567                       False
```

The two theorems above, checked by brute force on 2,000 random 15-digit bases: the congruence holds, and no single substitution or adjacent swap goes undetected.

```python
import random


def congruence_ok(base15: str) -> bool:
    """Defining property: sum d_i * 2^(16-i) + c = 1 (mod 11), with X = 10."""
    c = orcid_check_char(base15)
    weighted = sum(int(d) * 2 ** (16 - i) for i, d in enumerate(base15, start=1))
    return (weighted + (10 if c == "X" else int(c))) % 11 == 1


rng = random.Random(1)
bases = ["".join(rng.choice("0123456789") for _ in range(15)) for _ in range(2000)]
print("congruence holds:", all(congruence_ok(b) for b in bases))

missed_single = missed_swap = 0
for b in bases:
    full = b + orcid_check_char(b)
    for i in range(15):                               # every single substitution
        for d in "0123456789":
            if d != b[i]:
                typo = b[:i] + d + b[i + 1:]
                missed_single += orcid_check_char(typo) == full[15]
    for i in range(14):                               # every adjacent swap
        if b[i] != b[i + 1]:
            typo = b[:i] + b[i + 1] + b[i] + b[i + 2:]
            missed_swap += orcid_check_char(typo) == full[15]
print("undetected single errors:", missed_single, "| undetected adjacent swaps:", missed_swap)
```

```text
congruence holds: True
undetected single errors: 0 | undetected adjacent swaps: 0
```

Sorting the identifiers of a data availability statement into DOIs, ORCID iDs and versioned RefSeq accessions, and producing their citable forms (the DOI and RefSeq patterns are loose, practical subsets):

```python
DOI_RE = re.compile(r"^10\.\d+(?:\.\d+)*/\S+$")          # practical subset of the syntax
REFSEQ_RE = re.compile(r"^[NX][CGMRPTW]_\d+\.\d+$")     # versioned RefSeq accession


def classify(pid: str) -> tuple[str, str]:
    """Return (kind, resolvable or citable form)."""
    p = pid.strip()
    for prefix in ("https://doi.org/", "doi:"):
        if p.lower().startswith(prefix):
            p = p[len(prefix):]
    if DOI_RE.match(p):
        return "doi", "https://doi.org/" + p.lower()        # DOIs are case-insensitive
    if is_valid_orcid(p):
        return "orcid", "https://orcid.org/" + p.removeprefix("https://orcid.org/")
    if ORCID_RE.match(p):
        return "invalid orcid", p
    if REFSEQ_RE.match(p):
        return "refseq accession.version", p
    return "unknown", p


statement = ["doi:10.1038/SDATA.2016.18", "0000-0002-1234-5677", "0000-0002-1234-5676",
             "NM_000546.6", "NM_000546", "https://lab.example.org/run3.zip"]
for pid in statement:
    print(f"{pid:35} -> {classify(pid)}")
```

```text
doi:10.1038/SDATA.2016.18           -> ('doi', 'https://doi.org/10.1038/sdata.2016.18')
0000-0002-1234-5677                 -> ('orcid', 'https://orcid.org/0000-0002-1234-5677')
0000-0002-1234-5676                 -> ('invalid orcid', '0000-0002-1234-5676')
NM_000546.6                         -> ('refseq accession.version', 'NM_000546.6')
NM_000546                           -> ('unknown', 'NM_000546')
https://lab.example.org/run3.zip    -> ('unknown', 'https://lab.example.org/run3.zip')
```

The unversioned `NM_000546` is rejected on purpose: a pipeline that needs exact inputs should demand the version ([[Accession Number]]).

## Worked example

> [!example] Checking an ORCID iD by hand
> Invented iD `0000-0002-1234-5677`; base digits $d_1 \dots d_{15}$ = `000000021234567`.
> 1. Run $s_i = 2(s_{i-1} + d_i)$ from $s_0 = 0$. The seven leading zeros keep $s = 0$. Then:
> ```text
> d:  2    1    2    3    4    5    6     7
> s:  4   10   24   54  116  242  496  1006
> ```
> 2. $1006 = 11 \times 91 + 5$, so $s_{15} \bmod 11 = 5$ and $c = (12 - 5) \bmod 11 = 7$.
> 3. The last character is `7`: the iD is well formed. Swap the adjacent `3` and `4` (`...-1243-...`): the sequence becomes 4, 10, 24, 56, 118, 246, 504, 1022, and $1022 = 11 \times 92 + 10$ gives $c = (12 - 10) \bmod 11 = 2 \neq 7$: the typo is caught.
> 4. The check proves nothing about the owner: resolve `https://orcid.org/0000-0002-1234-5677` and compare the name before putting the iD in a metadata record.

## Common misconceptions

> [!warning] "A URL is a persistent identifier"
> A URL points to a location that its owner can move or delete. A PID is maintained by an organization that updates where it resolves; the URL form `https://doi.org/...` is persistent because of the DOI system behind it, not because it is a URL.[^doi]

> [!warning] "A valid check digit means a valid identifier"
> The MOD 11-2 character catches typing errors only.[^orcid] An iD can be well formed and unassigned, or belong to someone else; only a registry lookup settles it. DOIs have no check character at all.[^doi]

> [!warning] "An accession is enough to cite a sequence"
> The unversioned accession follows the record as it changes; only `accession.version` names one sequence.[^genbank] The same holds for DOIs: the concept DOI resolves to the latest release, so a methods section cites the version DOI.[^zenodo]

## Exercises

> [!question] Exercise 1 (L2)
> Which of these are persistent identifiers, and for what? (a) `https://lab.example.org/data/run3.zip`; (b) `10.1038/sdata.2016.18`; (c) `NM_000546` and `NM_000546.6`; (d) the gene symbol *TP53*; (e) `0000-0003-4567-890X`.

> [!success]- Solution
> (a) No: a location on a lab server, with no resolver or commitment. (b) Yes, a DOI (of the FAIR paper).[^fair] (c) Both are persistent within RefSeq, but only the versioned form names one sequence. (d) No: a human-readable label that can be renamed; the accession is the stable key ([[Accession Number]]). (e) Well formed as an ORCID iD (the check character `X` = 10 is correct, see the code), but invented: well formed is not registered.

> [!question] Exercise 2 (L2)
> Compute by hand the check character of an ORCID iD whose first 15 digits are `000000019876543`, then confirm with `orcid_check_char`.

> [!success]- Solution
> From $s = 0$ after seven zeros: $d = 1 \to 2$; $9 \to 22$; $8 \to 60$; $7 \to 134$; $6 \to 280$; $5 \to 570$; $4 \to 1148$; $3 \to 2302$. $2302 = 11 \times 209 + 3$, so $c = (12 - 3) \bmod 11 = 9$: the iD is `0000-0001-9876-5439`.
> ```python
> print(orcid_check_char("000000019876543"))
> ```
> ```text
> 9
> ```

> [!question] Exercise 3 (L3, Python)
> Two independent digit errors can cancel. Estimate by simulation the fraction of random double substitutions that MOD 11-2 does not detect, and compare with $1/11$.

> [!success]- Solution
> ```python
> undetected = trials = 0
> for b in bases[:500]:
>     full = b + orcid_check_char(b)
>     for _ in range(20):
>         i, j = rng.sample(range(15), 2)
>         typo = list(b)
>         typo[i] = rng.choice([d for d in "0123456789" if d != b[i]])
>         typo[j] = rng.choice([d for d in "0123456789" if d != b[j]])
>         trials += 1
>         undetected += orcid_check_char("".join(typo)) == full[15]
> print(f"undetected double substitutions: {undetected}/{trials} = {undetected / trials:.3f}")
> ```
> ```text
> undetected double substitutions: 955/10000 = 0.096
> ```
> About $1/11 \approx 0.091$: after two random changes the weighted sum is roughly uniform modulo 11, so it lands on the right residue about once in eleven. A single check character guarantees single errors and adjacent swaps, not everything.

> [!question] Exercise 4 (L3)
> [[10-genomic-pipeline]] is released as version 1.2.0 with a Zenodo DOI and analyses reads from two ENA runs. Write the identifiers that belong (a) in the methods section of a paper using it, (b) in the README badge of the repository, (c) in the pipeline's output metadata.

> [!success]- Solution
> (a) The **version** DOI of 1.2.0 (the exact code run) and the run accessions of the inputs, with the reference genome's versioned accession;[^zenodo] (b) the **concept** DOI, which always resolves to the latest release ([[Software Release]]); (c) all of them, plus the authors' ORCID iDs and the checksum of each input file, so that the output can be traced to exactly what produced it ([[Data Provenance]], [[Metadata]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the DOI, the ORCID iD and the accession number, and what each identifies.
- [ ] 2 Understood: I can explain what makes an identifier persistent (uniqueness, no reassignment, resolution, an organization) and why a URL is not enough.
- [ ] 3 Practiced: I can validate ORCID iDs, prove what MOD 11-2 detects, and classify identifiers in code.
- [ ] 4 Applied: my own datasets and software carry DOIs, my ORCID iD is in their metadata, and my pipeline stores versioned accessions.
- [ ] 5 Explained: I can teach version versus concept identifiers, opaque design, and the difference between registered and content-based identifiers.

## References

[^fair]: [[Wilkinson 2016 - The FAIR Guiding Principles for Scientific Data Management and Stewardship]], *Scientific Data*.
[^doi]: [[DOI Handbook]], section 2.2 (DOI name syntax).
[^orcid]: [[ORCID]], support article "Format of the ORCID iD".
[^datacite]: [[DataCite Metadata Schema]], version 4.6, mandatory properties.
[^zenodo]: [[Zenodo]], help on the GitHub integration (version and concept DOIs).
[^genbank]: [[NCBI GenBank]].
[^mcmurry]: [[McMurry 2017 - Identifiers for the 21st Century]], *PLoS Biology*.
