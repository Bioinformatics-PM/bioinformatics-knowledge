---
aliases:
  - Conda Environment
  - Bioconda Environment
  - environment.yml
  - Conda Lock File
  - Explicit Spec File
  - Gestion des environnements logiciels
tags:
  - type/technique
  - domain/bioinformatics
  - domain/computer-science
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Dependency Management]]"
  - "[[Unix Shell]]"
  - "[[Bioinformatics Pipeline]]"
related:
  - "[[Container]]"
  - "[[Python Packaging]]"
  - "[[Software Release]]"
  - "[[Continuous Integration]]"
  - "[[Snakemake Workflow]]"
  - "[[Pipeline Containerization]]"
  - "[[Computational Reproducibility]]"
projects:
  - "[[10-genomic-pipeline]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences]]"
  - "[[conda Documentation]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
  - "[[Snakemake Documentation]]"
  - "[[da Veiga Leprevost 2017 - BioContainers - An Open-Source and Community-Driven Framework for Software Standardization]]"
---

# Software Environment Management

> [!abstract]
> Software environment management gives each project its own isolated set of command-line tools and libraries, declared in a small file, resolved to exact package builds, recorded in a lock or explicit file and rebuilt from that record on another machine.

## Purpose

Which exact programs and libraries produced this result, and can the same software stack be recreated on another machine, or in two years? Archiving the exact versions of external programs is rule 3 of Sandve et al.[^sandve] For bioinformatics the question is harder than for Python code alone: most tools are compiled programs (samtools, fastp, BWA) linked against native libraries, which a Python lock file does not cover ([[Dependency Management#Deeper (L2)]]). Bioconda answers it with a distribution of bioinformatics software built on the conda package manager, in which users define isolated environments with pinned versions.[^gruning]

## Why it matters

- Two projects on one cluster often need incompatible versions of the same tool or library; one environment per project (or per pipeline step) removes the conflict.
- A pipeline step's contract includes its tool version ([[Bioinformatics Pipeline]]); the environment is where that version is enforced, together with everything the tool links.
- Workflow engines can build one environment per rule: Snakemake runs a job in the conda environment named by the rule's `conda` directive when asked to (`--use-conda`, or `--software-deployment-method conda`), and ignores the directive otherwise.[^smk]
- [[10-genomic-pipeline]] commits its environment files and lock next to the code, and records them with every result.

## Principle

- **Packages are built binaries.** A conda package is an archive for one platform (`linux-64`, `osx-arm64`, or `noarch` for platform-independent content), identified by name, version and **build string**; channels (here `conda-forge` and `bioconda`) are the repositories that serve them. The same version has different builds on different platforms.
- **Three levels of record**, from intent to bytes:

| Level | File | Contains | Rebuilds |
|---|---|---|---|
| Request | `environment.yml` | channels and the packages you asked for, with constraints | a new solve, today's versions |
| Explicit spec | `qc-linux-64.txt` | one URL and md5 per package, for one platform | the same packages, on that platform only[^conda] |
| Lock | `conda-lock.yml` | exact packages with hashes for several platforms | the same packages on each listed platform[^conda] |

- **Solving.** Turning a request into an environment is the same constraint problem as for Python packages ([[Dependency Management#Mathematical representation]]), over far larger package sets, and its answer depends on the platform and on what the channels contain on the day of the solve.

## Protocol overview

```mermaid
flowchart LR
  A["write environment.yml<br/>(request)"] --> B["solve per platform"]
  B --> C["create env<br/>and run tools"]
  B --> D["export explicit file<br/>or conda-lock.yml"]
  D --> E["commit with the code"]
  E --> F["rebuild elsewhere<br/>from the record"]
  F --> G["check versions<br/>(tool --version)"]
```

## Core (L2)

### A real session

Run on `linux-64` with micromamba 2.10.0, a stand-alone conda-compatible client (conda itself was not installed here); the conda commands are given in comments. The request:

```yaml
name: qc
channels:
  - conda-forge
  - bioconda
dependencies:
  - samtools=1.21
  - fastp=0.24
```

```text
$ micromamba create -y -f environment.yml        # conda env create -f environment.yml
Resolving Environment                                     ✔ Done (0.3 sec)
  Summary:
  Total download: 34MB
$ micromamba run -n qc samtools --version | head -2
samtools 1.21
Using htslib 1.24
```

(Transaction table and progress lines omitted.) Two packages were requested; the environment holds 26. `samtools=1.21` pinned samtools, but **htslib**, the library that reads and writes its files, was free and resolved to 1.24. Exporting shows the full resolution, every package with its build:

```text
$ micromamba env export -n qc                       # conda env export
name: qc
...
dependencies:
  - _openmp_mutex=4.5=20_gnu
  ...
  - htslib=1.24=ha79157c_0
  ...
  - samtools=1.21=h96c455f_1
  - zstd=1.6.0=h5c3369b_0

prefix: "/…/envs/qc"
$ micromamba env export -n qc --from-history
name: qc
...
dependencies:
  - fastp=0.24
  - samtools=1.21
```

(Lines elided, local path shortened.) `--from-history` returns only the request; the full export returns the decision, with build strings valid for this platform only.

### Explicit file: exact rebuild on the same platform

```text
$ micromamba env export -n qc --explicit --md5 > qc-linux-64.txt   # conda list --explicit
$ head -5 qc-linux-64.txt
# This file may be used to create an environment using:
# $ conda create --name <env> --file <this file>
# platform: linux-64
@EXPLICIT
https://conda.anaconda.org/conda-forge/linux-64/libgomp-16.2.0-he0feb66_10.conda#bf4c46a4dd4a9451faa0829433aa37ca
$ micromamba create -y -n qc-copy -f qc-linux-64.txt
$ micromamba run -n qc-copy samtools --version | head -2
samtools 1.21
Using htslib 1.24
```

The file lists the 26 package URLs with their md5 checksums; no solving happens on rebuild, and the package lists of `qc` and `qc-copy` were identical. conda does not check architecture or dependencies when installing from such a file, so it is only valid on the platform written in its `# platform:` line.[^conda]

### Lock file: several platforms at once

`conda-lock` 4.1.0 (installed with pip), using micromamba as solver, resolved the same `environment.yml` for two platforms:

```text
$ conda-lock lock -f environment.yml -p linux-64 -p osx-arm64 --conda micromamba
Locking dependencies for ['linux-64', 'osx-arm64']...
 - Install lock using: conda-lock install --name YOURENV conda-lock.yml
```

The resulting `conda-lock.yml` holds 48 entries (26 for `linux-64`, 22 for `osx-arm64`), each with md5 and sha256 hashes. Its header states the intent: the environment "will not change as new package versions become available, unless you explicitly update the lock file". The two halves differ (Worked example).

## Data produced

| File | Size here | Human-edited | Platform |
|---|---|---|---|
| `environment.yml` | 7 lines | yes | any |
| explicit spec | 26 package lines | no | one (`linux-64`) |
| `conda-lock.yml` | 48 package entries | no (regenerated) | each listed |
| environment directory | 34 MB downloaded; `bin/`, `lib/`, and `conda-meta/` with one JSON record per installed package | never | the one it was built on |

Commit the first three, never the environment directory: it is rebuilt from the record, like `.venv/` for [[Python Packaging|Python projects]].

## Analysis

What to do with the record once it exists:

- **Report it with results.** Store the lock (or explicit file) and the output of `tool --version` for the main tools in the result folder of each run ([[Data Provenance]]).
- **Check it in CI.** Rebuild the environment from the lock in [[Continuous Integration]] and run a smoke test, so that a lock that can no longer be installed fails early.
- **Update on purpose.** Regenerate the lock when you decide to change versions, commit the diff with a message, and rerun the tests ([[Software Release]]); never let a re-solve happen silently on a cluster.

## Mathematical representation

- A **request** $\Sigma$ is a set of constraints (name and version range); a **platform** $p$ is one subdir; a **channel snapshot** $C_t$ is the set of packages the channels serve at time $t$.
- **Solving** is a function $E = \mathrm{solve}(\Sigma, p, C_t)$, where an environment $E$ maps each package name to one record (version, build, URL, hash), satisfying all constraints of $\Sigma$ and of every record's own dependencies.
- An `environment.yml` fixes only $\Sigma$: rebuilding it later computes $\mathrm{solve}(\Sigma, p', C_{t'})$, which may differ in $p$ and $t$. An explicit file fixes $E_p$ for one $p$; a lock fixes the family $\{E_p\}_{p \in P}$ for a set of platforms $P$.
- **Exactness by hashes.** Installing from $E_p$ downloads each URL and accepts it only if its hash matches, so two installs from one record contain the same archives.
- In the session, $|\Sigma| = 2$, $|E_{\text{linux-64}}| = 26$, $|E_{\text{osx-arm64}}| = 22$: most of an environment is packages nobody asked for.

## Computational representation

An explicit file is plain text: a platform line, an `@EXPLICIT` marker, then one `URL#md5` per package, the file name encoding `name-version-build`. Parsing it needs only string methods:

```python
from collections import Counter

# Six of the 26 lines of the explicit file exported above (real URLs and md5).
EXPLICIT_LINUX = """\
# platform: linux-64
@EXPLICIT
https://conda.anaconda.org/conda-forge/linux-64/libzlib-1.3.2-hc0fcb76_4.conda#81a4f5e446f547da7bdf1f5317e48c1b
https://conda.anaconda.org/conda-forge/linux-64/libdeflate-1.26-h351257e_0.conda#d0c17fc12939a990f0865b7a14b49cfe
https://conda.anaconda.org/conda-forge/linux-64/openssl-3.6.5-h781a0a9_0.conda#5a51a2ea653f120240b1a9bf76e0aae9
https://conda.anaconda.org/bioconda/linux-64/htslib-1.24-ha79157c_0.conda#232775112c6fea38e9e7c25d2a58d7d2
https://conda.anaconda.org/bioconda/linux-64/samtools-1.21-h96c455f_1.tar.bz2#0ff9d5d48561198378ad3cb34ce830bf
https://conda.anaconda.org/bioconda/linux-64/fastp-0.24.3-heae3180_0.tar.bz2#b3c8b0239bdc91c7aa739f3025c511df
"""


def parse_explicit(text: str) -> tuple[str | None, dict[str, dict]]:
    """Return (platform, {name: record}) from a conda explicit spec file."""
    platform, records = None, {}
    for line in text.splitlines():
        if line.startswith("# platform:"):
            platform = line.split(":", 1)[1].strip()
        elif line.startswith("https://"):
            url, md5 = line.split("#")
            channel, subdir, filename = url.split("/")[-3:]
            stem = filename.removesuffix(".conda").removesuffix(".tar.bz2")
            name, version, build = stem.rsplit("-", 2)  # names may contain "-"
            records[name] = {"version": version, "build": build,
                             "channel": channel, "subdir": subdir, "md5": md5}
    return platform, records


platform, linux = parse_explicit(EXPLICIT_LINUX)
print(platform, Counter(r["channel"] for r in linux.values()))
print(linux["samtools"]["version"], linux["samtools"]["build"], linux["htslib"]["version"])
```

```text
linux-64 Counter({'conda-forge': 3, 'bioconda': 3})
1.21 h96c455f_1 1.24
```

Splitting from the right (`rsplit("-", 2)`) matters: package names such as `ca-certificates` contain hyphens, versions and builds do not.

## Worked example

> [!example] One request, two platforms
> The `conda-lock.yml` of the session, compared platform by platform (all values from the file):
>
> | | `linux-64` | `osx-arm64` |
> |---|---|---|
> | packages | 26 | 22 |
> | samtools | 1.21, build `h96c455f_1` | 1.21, build `h267f7b9_1` |
> | htslib | **1.24** | **1.21** |
> | libdeflate | 1.26 | 1.22 |
> | openssl | 3.6.5 | 4.1.1 |
> | isa-l | 2.32.1 | 2.31.1 |
> | platform-only packages | `_openmp_mutex`, `keyutils`, `libgcc`, `libgomp`, `libstdcxx` | `libcxx` |
>
> 1. **What the request fixed.** samtools and fastp versions, identical on both platforms.
> 2. **What it did not.** The I/O library of samtools differs by three minor versions; compression and TLS libraries differ too; even identical versions have different builds (compiled for each platform).
> 3. **Consequence.** "We used samtools 1.21" describes two different software stacks. The lock records both; a result should name the platform half it ran on.
> 4. **Choice for a pipeline.** If results must match bit for bit across laptops and the cluster, run everything on one platform (`linux-64`, possibly inside a [[Container]]) rather than trusting a cross-platform request.

## Limitations and biases

> [!warning] What an environment does not capture
> - **The host system.** Packages declare a minimum C library version as a virtual package: the Linux htslib, libdeflate and openssl packages of this session require `__glibc >=2.17,<3.0.a0` (reported by a solve that was not told the host's C library), a property of the machine, not something installed in the environment. The kernel, drivers and system configuration also stay outside; a [[Container]] captures more of the stack.
> - **Time.** A request re-solved later gives newer versions; a lock only helps while its package archives remain downloadable, so archive them (or a container image) for long-term reproducibility.
> - **Other installers.** Packages added afterwards with another tool (for example `pip install` inside the environment) are not in an explicit file of conda packages; declare everything in the environment file instead.
> - **Platform-bound records.** An explicit file is valid on one platform only.[^conda]

## Common misconceptions

> [!warning] "An environment.yml with versions is a lock file"
> It pins what you listed (2 packages here) and leaves the rest (24 here) to the solver, which picked htslib 1.24 on one platform and 1.21 on another. A lock or explicit file records the whole resolution.

> [!warning] "The output of `conda env export` can be shared with anyone"
> It contains build strings valid for the exporting platform and the local `prefix` path. For a colleague on another platform, share the request (`--from-history`) for intent and a multi-platform lock for exactness.

> [!warning] "One big base environment for all my projects is simpler"
> Every new tool then has to be compatible with every old one, upgrades break other projects, and no result can name its environment. One environment per project, or per pipeline step, keeps solves small and records meaningful.

> [!warning] "Same environment, same results, everywhere"
> The session shows different library versions and builds per platform, and the host C library is outside the environment. Expect identical tool versions, not bit-identical outputs, unless platform and system are fixed too ([[Numerical Testing]] for tolerant comparison).

## History and variants

- **conda** manages packages and environments for any language; its documentation describes explicit spec files and lockfiles.[^conda] **Bioconda** (2018 paper) is the community channel of bioinformatics software built on it.[^gruning]
- **Clients and locking tools.** micromamba (used above) is a compatible client; `conda-lock` produces multi-platform locks; uv covers Python-only projects ([[Dependency Management]]).
- **Containers from packages.** BioContainers provides infrastructure and guidelines to build, manage and distribute bioinformatics containers,[^biocontainers] the next layer when the operating system must be fixed too ([[Pipeline Containerization]]).

## Advanced (L3)

- **Per-step environments.** In a workflow each rule can name its own environment file, and the engine runs each job in the environment its rule names.[^smk] Small per-step environments solve quickly and isolate conflicts (two aligners needing different library versions); the cost is more environments to lock and update.
- **Locks as reviewed artifacts.** Regenerating a lock is a code change: its diff shows exactly which libraries moved. Combined with CI that rebuilds from the lock, it turns "it worked on my machine" into a checked statement.
- **Choosing the layer.** Python packages only: uv lock. Command-line tools on a known platform: conda environment with a lock. Exact operating system on any host: a container image built from that environment ([[Container]]).

## Exercises

> [!question] Exercise 1 (L2)
> A project's `environment.yml` lists `samtools` without a version. In the session, `env export` lists 26 packages and `env export --from-history` lists 2. What should the project commit, and why?

> [!success]- Solution
> A version for each tool it calls (`samtools=1.21`), then both records, for different roles. The request (2 packages) documents intent and is what you edit when upgrading. The full record (explicit file or lock with 26 entries per platform) documents what ran and allows an exact rebuild. Committing only the request loses the htslib version; committing only the full export loses which packages were chosen on purpose.

> [!question] Exercise 2 (L2, Python)
> Using `parse_explicit`, list the packages of `EXPLICIT_LINUX` that come from Bioconda, and check that every md5 is 32 hexadecimal characters.

> [!success]- Solution
> ```python
> import string
>
> bioconda = sorted(n for n, r in linux.items() if r["channel"] == "bioconda")
> ok = all(len(r["md5"]) == 32 and set(r["md5"]) <= set(string.hexdigits) for r in linux.values())
> print(bioconda, ok)
> ```
> ```text
> ['fastp', 'htslib', 'samtools'] True
> ```
> The tools come from Bioconda, the general libraries (compression, TLS) from conda-forge.

> [!question] Exercise 3 (L3, Python)
> Write `compare(a, b)` that reports packages present on one platform only, packages with different versions, and packages with the same version but a different build. Apply it to the Linux entries and the corresponding `osx-arm64` entries of the lock.

> [!success]- Solution
> ```python
> # The same packages from the osx-arm64 half of conda-lock.yml, in explicit format.
> EXPLICIT_OSX = """\
> # platform: osx-arm64
> @EXPLICIT
> https://conda.anaconda.org/conda-forge/osx-arm64/libzlib-1.3.2-hd9a3630_4.conda#87e9d8590f17813936953658ccbaa72d
> https://conda.anaconda.org/conda-forge/osx-arm64/libdeflate-1.22-hd74edd7_0.conda#2d3e3f3d8ab315748420ef58d5a3ae0f
> https://conda.anaconda.org/conda-forge/osx-arm64/openssl-4.1.1-hbc83236_0.conda#e09e213f4d848b6cb70a721251bbf06c
> https://conda.anaconda.org/bioconda/osx-arm64/htslib-1.21-hfcd771d_1.tar.bz2#263b60769fefe493647c7490d814fce1
> https://conda.anaconda.org/bioconda/osx-arm64/samtools-1.21-h267f7b9_1.tar.bz2#3160af55371e4b6d89c284efc5eb6c2b
> https://conda.anaconda.org/bioconda/osx-arm64/fastp-0.24.3-hee05c9d_0.tar.bz2#f07c58424cda4fe9b696e7655d29216b
> """
>
>
> def compare(a: dict[str, dict], b: dict[str, dict]) -> dict[str, list]:
>     shared = a.keys() & b.keys()
>     return {
>         "only_a": sorted(a.keys() - b.keys()),
>         "only_b": sorted(b.keys() - a.keys()),
>         "version": sorted((n, a[n]["version"], b[n]["version"])
>                           for n in shared if a[n]["version"] != b[n]["version"]),
>         "build_only": sorted(n for n in shared if a[n]["version"] == b[n]["version"]
>                              and a[n]["build"] != b[n]["build"]),
>     }
>
>
> _, osx = parse_explicit(EXPLICIT_OSX)
> for key, value in compare(linux, osx).items():
>     print(key, value)
> ```
> ```text
> only_a []
> only_b []
> version [('htslib', '1.24', '1.21'), ('libdeflate', '1.26', '1.22'), ('openssl', '3.6.5', '4.1.1')]
> build_only ['fastp', 'libzlib', 'samtools']
> ```
> On this subset, three libraries differ in version and the three others in build only; on the full lock, six packages also exist on one platform only (Worked example).

> [!question] Exercise 4 (L3)
> A colleague on an ARM laptop reruns your variant-calling pipeline from the same `environment.yml` and gets 3 more variants out of 40,000. List the environment-related causes to check, in order, and a setup that removes them.

> [!success]- Solution
> (1) Different tool versions: was the request re-solved later? Compare `tool --version` outputs. (2) Same tools, different libraries (htslib, compression): compare the two platform halves of a lock. (3) Same versions, different builds or host libraries: compilers and system libraries differ by platform. (4) Non-environment causes: threads or seeds in nondeterministic steps, different reference files (compare checksums). Setup: run the pipeline on one platform from a lock (or a container image built from it), record versions with every result, and compare outputs with tolerances where exact equality is not required.

## Mastery checklist

- [ ] 1 Recognized: I can name the three records (request, explicit file, lock) and what each fixes.
- [ ] 2 Understood: I can explain why pinning a tool does not pin its libraries, and why records are platform-bound.
- [ ] 3 Practiced: I can create, export, lock and rebuild a Bioconda environment, and parse and compare its records.
- [ ] 4 Applied: [[10-genomic-pipeline]] commits per-step environment files and a lock, CI rebuilds them, and each run stores its versions.
- [ ] 5 Explained: I can teach what an environment captures, what it leaves to the host and when to move to a container.

## References

[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], rule 3.
[^gruning]: [[Grüning 2018 - Bioconda - Sustainable and Comprehensive Software Distribution for the Life Sciences]], *Nature Methods*.
[^conda]: [[conda Documentation]], user guide "Managing environments" (explicit spec files, platform restriction, lockfiles). Session outputs above from micromamba 2.10.0 and conda-lock 4.1.0, December 2026.
[^smk]: [[Snakemake Documentation]], command line interface (`--use-conda`, `--software-deployment-method`), checked against Snakemake 9.27.2.
[^biocontainers]: [[da Veiga Leprevost 2017 - BioContainers - An Open-Source and Community-Driven Framework for Software Standardization]], *Bioinformatics*.
