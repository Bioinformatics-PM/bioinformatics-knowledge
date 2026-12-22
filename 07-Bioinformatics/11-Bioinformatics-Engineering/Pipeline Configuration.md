---
aliases:
  - Sample Sheet
  - Config File
  - Workflow Configuration
  - Configuration de pipeline
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bioinformatics Pipeline]]"
  - "[[Snakemake Workflow]]"
  - "[[Data Serialization]]"
  - "[[Delimited Text Format]]"
related:
  - "[[Workflow Management System]]"
  - "[[Software Environment Management]]"
  - "[[Reference Data Management]]"
  - "[[Metadata]]"
  - "[[Layered Architecture]]"
  - "[[Data Provenance]]"
  - "[[Pipeline Testing]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Snakemake Documentation]]"
  - "[[YAML Specification]]"
  - "[[JSON Schema]]"
  - "[[Mölder 2021 - Sustainable Data Analysis with Snakemake]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Roy 2018 - Standards and Guidelines for Validating Next-Generation Sequencing Bioinformatics Pipelines]]"
---

# Pipeline Configuration

> [!abstract]
> Pipeline configuration is everything that changes from one run of a pipeline to the next (which samples, which parameters, which reference files, which computer), kept in small declarative files outside the code, so that the same versioned pipeline serves many projects and each run states exactly what it was given.

## Definition

The **configuration** of a pipeline run is the set of inputs to the pipeline that are not code: a **sample sheet** (one row per sample, with its identifier, metadata and raw file paths), **parameters** (thresholds and tool options), **reference paths** (genome, index and annotation files with their versions) and **execution settings** (cores, memory, cluster). The code reads them and never hard-codes them. In Snakemake, a config file in YAML or JSON fills the global `config` dictionary, later files and command-line values overwrite earlier ones, and execution settings live in a separate profile.[^smk]

## Why it matters

- **One pipeline, many projects.** A lab runs the same variant-calling pipeline on dozens of cohorts. If each copy is edited by hand, the copies drift and none is the validated one; with configuration, the code is identical and only a few files differ.
- **Adaptability** is one of the three properties of a sustainable analysis, with reproducibility and transparency.[^molder] Configuration is where it lives.
- **The run explains itself.** Parameters and samples written in files, rather than typed into scripts, support keeping track of how every result was produced and avoiding manual steps.[^sandve]
- **Sample identity.** Clinical guidelines require that the identity of each sample be preserved through the pipeline;[^roy] the sample sheet is where identifiers are defined once and checked.

## Core (L2)

### Four kinds of configuration

| Kind | Typical file | Example content | Changes when |
|---|---|---|---|
| Samples | `samples.tsv` | `sample`, `condition`, `fastq_1`, `fastq_2` | every project |
| Parameters | `config.yaml` | `min_length: 30`, caller thresholds | per analysis design |
| References | `config.yaml` (section) | genome FASTA, index, annotation, build name | per organism or release |
| Execution | `profiles/<site>/config.yaml` | executor, job limit, default memory | per computer |

Separating execution from the rest matters: moving to another cluster must not touch scientific parameters, and a new threshold must not depend on the cluster ([[Snakemake Workflow#Running on a cluster]]).

### The sample sheet

A sample sheet is a table ([[Delimited Text Format|TSV]]), one row per sample (or per sequencing unit: a sample sequenced on two lanes has two rows), with a header. Rules:

- **Identifiers are safe strings**: letters, digits, `_` and `-` only, because they become file names and wildcard values; no spaces, no dots (a dot confuses patterns like `{sample}.bam`, see [[Snakemake Workflow#Exercises]]).
- **Identifiers are unique**, and the sheet is the only place where a sample's raw files are named.
- **Metadata columns** (condition, batch, sex, library type) live in the sheet, not in file names; the statistics downstream read them from there ([[Metadata]]).

### Layers and precedence

Values come in layers: defaults shipped with the pipeline, then the project's file, then command-line overrides for one run. In Snakemake, multiple config files overwrite each other in order (missing keys are extended by later files), the workflow's own `configfile` comes first, and `--config KEY=VALUE` sets or overwrites single values.[^smk] A real run of the toy workflow of [[Snakemake Workflow]] (Snakemake 9.27.2) for a second, invented project, without touching the Snakefile:

```text
$ cat projects/b/config.yaml
samples: projects/b/samples.tsv
min_length: 8
$ snakemake -n --configfile projects/b/config.yaml
Config file config/config.yaml is extended by additional config specified via the command line.
    wildcards: sample=b1
    wildcards: sample=b2
    wildcards: sample=b3
total               8
$ snakemake --cores 2 --configfile projects/b/config.yaml   # then:
$ cat results/summary.tsv logs/filter_reads/b1.log
b1	2
b2	0
b3	1
kept 2 of 3 reads (min_len=8)
```

(Excerpts.) Three samples from another sheet and another threshold, the same code: $2 \cdot 3 + 2 = 8$ jobs. In a real setup each project also gets its own output directory.

### A layout that keeps them apart

```text
variant-pipeline/            versioned, tagged, reused (code)
  workflow/Snakefile
  workflow/scripts/
  workflow/envs/             one environment file per step
  config/defaults.yaml       documented default parameters
cohort-2026/                 one per project (configuration)
  config.yaml                parameters and reference paths
  samples.tsv
  profiles/cluster/config.yaml
```

The project folder names a pipeline version (a tag), and together they define the run: code version + configuration + environments + raw data ([[Bioinformatics Pipeline#Advanced (L3)]]).

## Advanced (L3)

- **Validate before running.** A schema states the expected keys, types and ranges: JSON Schema expresses them with keywords such as `type`, `required`, `minimum` and `enum`.[^jsonschema] Checking the config and the sample sheet at startup turns a typo found after six hours of mapping into an error in the first second (Computational representation).
- **Typed values, not strings that look right.** YAML parsers differ: PyYAML follows YAML 1.1 resolution rules, in which unquoted `no`, `yes` or `on` are booleans, whereas the YAML 1.2 Core schema resolves only `true` and `false` as booleans.[^yaml] The real effect in a Snakemake config is shown in Common misconceptions; quote every identifier and version string.
- **Configuration is provenance.** Store the effective, merged configuration and the sample sheet with the outputs of each run; together with the environment lock they let a reviewer rerun exactly what you ran ([[Data Provenance]], [[Workflow Provenance]]).
- **References are configuration with versions.** A path like `refs/genome.fa` says nothing about the build; name the build and release in the config and check a checksum at startup ([[Reference Data Management]]).

## Mathematical representation

- A pipeline is a function of two arguments, $\text{results} = P_v(c)$: the code at version $v$ and the configuration $c$. Reuse means one $P_v$ for many $c$; reproducibility means that $(v, c, \text{environment}, \text{raw data})$ determines the results.
- A configuration is a finite map from keys to values, nested maps allowed. **Layering** is the right-biased merge $c = d \oplus p \oplus o$ (defaults, project, overrides), defined by $(a \oplus b)(k) = a(k) \oplus b(k)$ if both are maps, $b(k)$ if $k \in \mathrm{dom}(b)$, and $a(k)$ otherwise. It is associative, not commutative: the order of layers is part of the run.
- A sample sheet is a relation with key $\text{sample}$: the map $\text{sample} \mapsto \text{row}$ must be injective (no duplicate identifiers), and the set of identifiers $S$ determines the job set (for the toy workflow $|J| = 2|S| + 2$).
- A **schema** is a predicate $\phi$ on configurations; a run is admissible only if $\phi(c)$ holds, checked before any job runs.

## Computational representation

Layering and validation need only the standard library. First the merge, with invented values:

```python
import csv
import io
import re

DEFAULTS = {"min_length": 30, "threads": 4,
            "reference": {"build": "GRCh38", "fasta": None}}


def merge(base: dict, override: dict) -> dict:
    """Later layers win; nested dictionaries are merged key by key."""
    out = dict(base)
    for key, value in override.items():
        if isinstance(value, dict) and isinstance(out.get(key), dict):
            out[key] = merge(out[key], value)
        else:
            out[key] = value
    return out


project = {"min_length": 25, "reference": {"fasta": "refs/GRCh38/genome.fa"}}  # invented
command_line = {"min_length": 20}
config = merge(merge(DEFAULTS, project), command_line)
print(config)
```

```text
{'min_length': 20, 'threads': 4, 'reference': {'build': 'GRCh38', 'fasta': 'refs/GRCh38/genome.fa'}}
```

The project set the FASTA path without erasing the build (nested merge), and the command line won for `min_length`. Then a sample-sheet check on an invented sheet with four deliberate errors:

```python
SHEET = """sample\tcondition\tfastq_1\tfastq_2
ctrl_1\tcontrol\traw/ctrl_1_R1.fq.gz\traw/ctrl_1_R2.fq.gz
ctrl 2\tcontrol\traw/ctrl_2_R1.fq.gz\traw/ctrl_2_R2.fq.gz
trt_1\ttreated\traw/trt_1_R1.fq.gz\t
ctrl_1\tTreated\traw/trt_2_R1.fq.gz\traw/trt_2_R2.fq.gz
"""  # invented sample sheet with four deliberate errors
REQUIRED = ("sample", "condition", "fastq_1", "fastq_2")
SAFE_ID = re.compile(r"[A-Za-z0-9_-]+")


def validate_sheet(text: str, conditions: set[str]) -> tuple[list[dict], list[str]]:
    reader = csv.DictReader(io.StringIO(text), delimiter="\t")
    missing = [c for c in REQUIRED if c not in (reader.fieldnames or [])]
    if missing:
        return [], [f"missing columns: {missing}"]
    rows, errors, seen = list(reader), [], set()
    for line, row in enumerate(rows, start=2):
        sid = row["sample"]
        if not SAFE_ID.fullmatch(sid):
            errors.append(f"line {line}: sample {sid!r}: use letters, digits, _ or -")
        if sid in seen:
            errors.append(f"line {line}: duplicate sample {sid!r}")
        seen.add(sid)
        if row["condition"] not in conditions:
            errors.append(f"line {line}: unknown condition {row['condition']!r}")
        if not (row["fastq_1"] and row["fastq_2"]):
            errors.append(f"line {line}: {sid}: both FASTQ paths are required")
    return rows, errors


rows, errors = validate_sheet(SHEET, {"control", "treated"})
print(len(rows), "rows")
print("\n".join(errors))
```

```text
4 rows
line 3: sample 'ctrl 2': use letters, digits, _ or -
line 4: trt_1: both FASTQ paths are required
line 5: duplicate sample 'ctrl_1'
line 5: unknown condition 'Treated'
```

Each error would otherwise surface later and worse: a file name with a space, a single-end run treated as paired, a sample silently overwritten by its duplicate, a treated sample missing from the treated group.

## Worked example

> [!example] Turning a copied script into a configured pipeline
> Invented situation: a student copied `call_variants.sh` for a second cohort and edited eight lines (paths, a threshold, the sample list).
> 1. **Diff the two copies.** Every differing line is configuration: 5 paths (raw data, reference, output), 1 threshold, 1 sample list, 1 thread count.
> 2. **Classify.** Sample list → `samples.tsv`; threshold → `config.yaml` (`min_qual`); reference path → `config.yaml` (`reference.fasta`, plus `reference.build`); thread count → profile; output root → `config.yaml` (`outdir`).
> 3. **Replace in the code.** Each edited line now reads `config["min_qual"]`, a sheet column, or a profile value; the two scripts become one identical file.
> 4. **Add defaults and a check.** `config/defaults.yaml` documents each parameter; a startup check rejects a missing reference or an unknown sample column.
> 5. **Result.** Cohort two is `--configfile cohort2/config.yaml`; a third cohort costs two small files, not a third copy.

## Common misconceptions

> [!warning] "YAML values are what they look like"
> Real Snakemake run (PyYAML 6.0.5) on an invented config, printing each value and its Python type (the comments, added here, show what the file said):
> ```text
> paired: False (bool)              # written: paired: no
> gencode_release: 1.1 (float)      # written: gencode_release: 1.10
> chromosomes: [1, 2, 'X'] (list)   # written: chromosomes: [1, 2, X]
> run_id: 83 (int)                  # written: run_id: 0123
> build: 'GRCh38' (str)             # written: build: "GRCh38"
> ```
> `no` became a boolean (YAML 1.1 rules, which PyYAML follows),[^yaml] release `1.10` lost its zero, chromosome names mixed integers and strings, and `0123` was read as an octal number. Quote identifiers, versions and chromosome names, and validate types at startup.

> [!warning] "Hard-coding a path is fine for now"
> "For now" becomes the version that produced a figure. A hard-coded path is configuration hidden in code: the next project edits the code, and from then on two pipelines exist.

> [!warning] "The sample sheet is just a list of files"
> It is the definition of the experiment: identifiers, groups and batches that statistics depend on. A wrong condition label in the sheet is a wrong result, not a cosmetic error.

## Exercises

> [!question] Exercise 1 (L2)
> Classify as samples, parameters, references or execution: (a) adapter sequence, (b) `--mem 16G`, (c) GENCODE release, (d) the batch of each library, (e) minimum mapping quality, (f) path of the BWA index.

> [!success]- Solution
> (a) parameter (it may also depend on the library kit, in which case it becomes a sheet column); (b) execution; (c) reference; (d) sample sheet; (e) parameter; (f) reference. Rule of thumb: whatever describes the biology of a sample goes in the sheet, whatever changes the computation goes in the config, whatever only changes speed goes in the profile.

> [!question] Exercise 2 (L2)
> With layers defaults `{min_length: 30, threads: 4}`, project `{min_length: 25}` and command line `{threads: 8}`, give the effective configuration. What changes if the project and command-line layers are applied in the other order?

> [!success]- Solution
> `{min_length: 25, threads: 8}`. Here the two layers set different keys, so swapping them gives the same result; it would differ if both set the same key, because the merge is right-biased. Record the order of layers with the run (Snakemake prints the config files it used).

> [!question] Exercise 3 (L3, Python)
> Write `validate_config(cfg, schema)` for a tiny schema with `required` keys and per-key `type` and `minimum`, in the spirit of JSON Schema. Test it on the merged config, on `{"min_length": "30", "threads": 0, "reference": {}}`, and on `{"min_length": True, "reference": {}}`.

> [!success]- Solution
> ```python
> SCHEMA = {"required": ["min_length", "reference"],
>           "properties": {"min_length": {"type": int, "minimum": 0},
>                          "threads": {"type": int, "minimum": 1},
>                          "reference": {"type": dict}}}
>
>
> def validate_config(cfg: dict, schema: dict) -> list[str]:
>     errors = [f"missing key {k!r}" for k in schema["required"] if k not in cfg]
>     for key, rule in schema["properties"].items():
>         if key not in cfg:
>             continue
>         value = cfg[key]
>         if type(value) is not rule["type"]:
>             errors.append(f"{key}: expected {rule['type'].__name__}, got {value!r}")
>         elif "minimum" in rule and value < rule["minimum"]:
>             errors.append(f"{key}: {value} < {rule['minimum']}")
>     return errors
>
>
> print(validate_config(config, SCHEMA))
> print(validate_config({"min_length": "30", "threads": 0, "reference": {}}, SCHEMA))
> print(validate_config({"min_length": True, "reference": {}}, SCHEMA))
> ```
> ```text
> []
> ["min_length: expected int, got '30'", 'threads: 0 < 1']
> ['min_length: expected int, got True']
> ```
> `type(value) is int` rather than `isinstance` matters: in Python `True` is an instance of `int`, so a YAML `yes` would otherwise pass as the number 1. A real pipeline would use a JSON Schema validator library with a schema file shipped next to the defaults.[^jsonschema]

> [!question] Exercise 4 (L3)
> A clinical laboratory runs one validated pipeline version on every batch. Which configuration items may change between batches without revalidation, and which should be locked with the pipeline version? Argue from the definition $P_v(c)$.

> [!success]- Solution
> Batch-specific items are inputs the validation must cover by design: the sample sheet (identifiers, raw files) and execution settings (they change speed, not results, if tools are deterministic). Parameters and references change the function computed, so they belong with the validated version: ship them as locked defaults of $P_v$ and reject overrides at startup. Changing them defines a new $P_{v'}$ to validate. Sample identity must be preserved through the pipeline,[^roy] which starts with a validated sample sheet.

## Mastery checklist

- [ ] 1 Recognized: I can name the four kinds of configuration and where each lives.
- [ ] 2 Understood: I can explain layering and precedence, and why identifiers must be safe and unique.
- [ ] 3 Practiced: I can write a sample sheet, a config with defaults and a validator, and spot YAML typing traps.
- [ ] 4 Applied: [[10-genomic-pipeline]] runs on two invented projects from the same code with different config folders, storing the merged config with each run.
- [ ] 5 Explained: I can argue which settings belong to the validated pipeline and which to the run.

## References

[^smk]: [[Snakemake Documentation]], command line interface (`--configfile`, `--config`, `--profile`), checked against `snakemake --help` of version 9.27.2; terminal output from a run in December 2026.
[^molder]: [[Mölder 2021 - Sustainable Data Analysis with Snakemake]], *F1000Research*.
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], rules 1 and 2.
[^roy]: [[Roy 2018 - Standards and Guidelines for Validating Next-Generation Sequencing Bioinformatics Pipelines]], *The Journal of Molecular Diagnostics*.
[^jsonschema]: [[JSON Schema]], 2020-12 Core and Validation documents.
[^yaml]: [[YAML Specification]], version 1.2.2, Core schema and the "YAML Specification Changes" page (YAML 1.1 booleans); PyYAML behavior from the source note's caveats and the run above.
