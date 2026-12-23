---
aliases:
  - Software Container
  - Container Image
  - Docker
  - Apptainer
  - Singularity
  - Dockerfile
  - Conteneur logiciel
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Unix Shell]]"
  - "[[File System]]"
  - "[[Process (Computing)]]"
  - "[[Dependency Management]]"
related:
  - "[[Software Environment Management]]"
  - "[[Pipeline Containerization]]"
  - "[[High-Performance Computing]]"
  - "[[Job Scheduler]]"
  - "[[Cloud Computing]]"
  - "[[Compilation and Linking]]"
  - "[[Computational Reproducibility]]"
  - "[[Hash Function]]"
  - "[[Workflow Management System]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Kurtzer 2017 - Singularity - Scientific Containers for Mobility of Compute]]"
  - "[[Apptainer Documentation]]"
  - "[[da Veiga Leprevost 2017 - BioContainers - An Open-Source and Community-Driven Framework for Software Standardization]]"
  - "[[The Turing Way]]"
  - "[[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]]"
---

# Container

> [!abstract]
> A container runs a tool as an ordinary process on the host's kernel, but inside a file system built from an image that ships the tool with all its libraries, so the same image gives the same software on a laptop, a cluster or a cloud machine.

## Definition

A **container image** is a read-only package of a program and everything it needs in user space (libraries, interpreter, configuration files), built from a recipe (a Dockerfile or an Apptainer definition file) and distributed through registries. A **container** is a running instance of an image: an isolated process that sees the image as its root file system while sharing the host's operating-system kernel, which makes it much lighter than a virtual machine.[^kurtzer][^turing] Docker is the most common tool to build and run images; Apptainer, formerly Singularity, runs them on shared clusters without giving users administrator rights.[^kurtzer][^apptainer]

## Why it matters

- **"Works on my machine."** A tool compiled against one version of a C library, or a script that needs Python 3.9 next to a pipeline in 3.12, runs unchanged from an image ([[Compilation and Linking]], [[Dependency Management]]).
- **Community images.** BioContainers publishes standardized images of bioinformatics tools, one per tool version, so a pipeline step names `samtools` at an exact version instead of installing it.[^biocont]
- **Clusters and clouds.** The image is what moves the environment between a workstation, an HPC center and a cloud machine ([[High-Performance Computing]], [[Cloud Computing]]).[^kurtzer]
- **Reproducibility.** Rule 3 of Sandve's ten rules is to archive the exact versions of all external programs used;[^sandve] an image identified by its digest is the most complete form of that archive ([[Computational Reproducibility]]).
- [[10-genomic-pipeline]] runs each step in an image, the subject of [[Pipeline Containerization]] (L3, [[Bioinformatics Engineering]]).

## Core (L2)

### A container is a process with its own view

![[container-vs-virtual-machine-stack.svg]]

To see what isolation means, a 20-line C program, `probe`, prints the kernel release, the host name, its own PID and user ID, and the entries of `/`. It was compiled statically (it needs no library) and packaged in an image that contains nothing else:

```dockerfile
FROM scratch
COPY probe /probe
ENTRYPOINT ["/probe"]
```

Run here with Docker 29.10, on a host called `vm`:

```text
$ uname -r; hostname
6.18.44-fc-v4990
vm
$ docker build -q -t probe:1.0 .
sha256:1229debeda235d6d272537097040d11c746cd6a1c0492117b0ca72a40a65c7d2
$ docker run --rm probe:1.0
kernel 6.18.44-fc-v4990 | hostname ff4bc0b4ff0e | pid 1 | uid 0
/ contains: .dockerenv dev etc probe proc sys
```

- **Same kernel as the host.** There is no guest operating system: the container is a process of the host's kernel ([[Process (Computing)]]).
- **PID 1 and its own host name.** The kernel gives the container its own numbering of processes and its own name.
- **Its own `/`.** Only the image's file, plus what the runtime adds (`dev`, `etc`, `proc`, `sys`); host files are invisible unless mounted.
- **uid 0.** By default the process is root inside the container, so files it writes into a mounted host directory belong to root.

Host directories enter through **bind mounts** (`-v host:container`, `:ro` for read-only):

```text
$ docker run --rm -v "$PWD/data:/data:ro" probe:1.0 /data/reads.fq
kernel 6.18.44-fc-v4990 | hostname bd966bf69e6e | pid 1 | uid 0
/ contains: .dockerenv data dev etc probe proc sys
/data/reads.fq: 8 lines
```

Without `-v`, the same command failed with `/data/reads.fq: No such file or directory` (exit status 2). Each `docker run` creates a new container (a new host name each time); `--rm` deletes it when the process exits.

### Images: recipe, layers, tags and digests

A Dockerfile is a recipe read top to bottom; each step that changes files adds a read-only **layer**, and the container's root file system is the stack of layers.[^turing]

| Instruction | Effect |
|---|---|
| `FROM image` | start from a base image (its layers come first) |
| `RUN command` | run a command at build time; the files it changed become a layer |
| `COPY src dst` | add files from the build directory |
| `ENV NAME=value`, `WORKDIR /path` | environment variable and working directory of later steps and of the container |
| `ENTRYPOINT [...]`, `CMD [...]` | program started by `docker run`, and its default arguments |

```text
$ docker history --format '{{.CreatedBy}} | {{.Size}}' probe:1.0
ENTRYPOINT ["/probe"] | 0B
COPY probe /probe # buildkit | 827kB
```

An image has a human name, `repository:tag`, and a **digest**, the SHA-256 hash of its content ([[Hash Function]]). A tag is a movable label; a digest names one content forever. `probe:1.0` was rebuilt once without changes (which already gave it a new ID, see [[#Advanced (L3)]]) and tagged `probe:latest`; then `probe.c` was edited and `probe:1.0` rebuilt:

```text
$ docker image ls --format '{{.Repository}}:{{.Tag}} {{.ID}}' probe
probe:1.0 efdf01c5c872
probe:latest 80a9c2cf6933
```

Before the edit both tags showed `80a9c2cf6933`. The same name `probe:1.0` now means other bytes, and `latest` points to the older image: neither tag says which content ran.

### Using a community image

BioContainers provides an image per tool and version, with shared build guidelines.[^biocont] A typical step (not run here: this sandbox cannot reach the registry; `<tag>` stands for the exact version tag found on the registry page):

```bash
IMG=quay.io/biocontainers/samtools:<tag>
docker pull "$IMG"
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/data -w /data "$IMG" \
    samtools flagstat sample.bam > sample.flagstat.txt
```

`-u` runs the tool as you, so outputs are not owned by root; `-w /data` makes the mounted directory the working directory; the redirection is done by your shell, outside the container.

### Apptainer on a shared cluster

Docker's engine is a daemon running as root, and access to it amounts to root on the machine, which a shared HPC center cannot grant. Singularity, now Apptainer, was designed so that the user inside the container is the same user as outside, without a root daemon, and it can run images taken from Docker registries.[^kurtzer] An image is a single file (SIF) built from a **definition file**: a header naming the base image, then optional sections such as `%post` (commands run at build time), `%environment` (variables set at run time) and `%runscript` (what `apptainer run` does).[^apptainer]

```text
Bootstrap: docker
From: python:3.12-slim

%post
    pip install --no-cache-dir "pysam==<version>"

%runscript
    exec python "$@"
```

```bash
apptainer build pysam.sif pysam.def          # recipe -> one SIF file
apptainer pull samtools.sif docker://quay.io/biocontainers/samtools:<tag>
apptainer exec samtools.sif samtools --version
apptainer run pysam.sif count_reads.py sample.bam
```

Apptainer bind-mounts your home directory by default, so a SIF reads and writes your files with your permissions; check what is mounted before assuming a path exists inside.[^apptainer]

## Advanced (L3)

### What an image freezes, and what it does not

**Rebuilding is not reproducing.** Two builds of the unchanged probe recipe, seconds apart (`docker image inspect` output, hashes shortened):

```text
rebuild-a id=sha256:2566330681c9...  layers=[sha256:2b1bef051a4d...]
rebuild-b id=sha256:d7ff2b1fd7e4...  layers=[sha256:2b1bef051a4d...]
```

Same file layer, different image IDs: the ID covers build metadata, not only files. With `FROM python:3.12-slim` or `apt-get install samtools` unpinned, the files themselves also change as upstream moves. So pin the base image by digest (`FROM python:3.12-slim@sha256:<digest>`), and keep the image that produced the results (pushed to a registry, or the SIF next to the results) rather than its recipe alone.

**Deleting does not shrink.** A layer is immutable; a later step can only hide a file:

```text
$ docker history --format '{{.CreatedBy}} | {{.Size}}' rmdemo
ENTRYPOINT ["/probe"] | 0B
RUN /probe --rm /big.bin # buildkit | 16.4kB
COPY big.bin /big.bin # buildkit | 10MB
COPY probe /probe # buildkit | 827kB
```

`/big.bin` is absent from the running container, but its 10 MB are still shipped. Download, install and clean up in the same `RUN` step.

**Outside the image:** the kernel (shared), the CPU architecture (an x86-64 image does not run natively on ARM), hardware drivers (GPUs), data or models a tool downloads at run time, and nondeterminism such as thread scheduling. A container fixes the software, not the computation.

**Registries are a shared service.** Pulling `alpine:3.20` from Docker Hub in this sandbox failed with `429 Too Many Requests`. Two hundred array tasks each pulling the same image hit such limits: pull once, store the SIF on project storage, and run every job from that file ([[Job Scheduler]]).

### Containers in pipelines

A [[Workflow Management System]] can run each step in its own image, one BioContainers image per tool; steps that need several tools in one process need a combined image. Choosing, pinning and caching these images per step is [[Pipeline Containerization]]. Conda environments ([[Software Environment Management]]) are the lighter alternative when the host's system libraries suffice.

## Mathematical representation

A model of the behavior shown above. An image is a sequence of layers $L_1, \dots, L_k$; each layer is a partial map from paths to contents, where the value $\bot$ (a "whiteout") marks a deletion. The visible file system is built left to right:

$$F_0 = \varnothing, \qquad F_i(p) = \begin{cases} L_i(p) & \text{if } L_i(p) \text{ is defined and } \neq \bot \\ \text{undefined} & \text{if } L_i(p) = \bot \\ F_{i-1}(p) & \text{otherwise} \end{cases}$$

> [!tip] In plain words
> Stack the layers like transparent sheets and look from above. For each path, the highest sheet that mentions it wins: it shows a file, or it hides the path. Where a sheet says nothing, the one below shows through.

Stored bytes $S = \sum_i \sum_{p : L_i(p) \neq \bot} |L_i(p)|$ and visible bytes $V = \sum_{p \in \operatorname{dom} F_k} |F_k(p)|$ satisfy $S \ge V$, with equality only if no layer overwrites or deletes earlier content.

Each layer is addressed by its content, $\operatorname{id}(L_i) = H(L_i)$ with $H$ = SHA-256. The build cache gives step $i$ (instruction $s_i$, reading input files $X_i$) the key

$$\kappa_i = H\big(\kappa_{i-1},\ s_i,\ H(X_i)\big), \qquad \kappa_0 = \text{empty},$$

and reuses the stored layer when $\kappa_i$ is unchanged. Editing an input of step $j$ changes $\kappa_j$ and therefore every $\kappa_i$ with $i \ge j$: rebuild cost is everything after the first changed step, so a recipe should order steps from the least to the most frequently changed.

> [!tip] In plain words
> The key of a step is a fingerprint of three things: the previous key, the instruction, and the content of the files it reads. Because each key contains the previous one, one change runs down the chain like falling dominoes.

## Computational representation

A dictionary per layer and `None` as whiteout reproduce the file-system rule; layer identifiers would be `hashlib.sha256` digests of their bytes ([[Hash Function]]). The cache-key rule is checked on a real build in the worked example.

```python
WHITEOUT = None  # a layer that maps a path to None deletes it


def flatten(layers: list[dict]) -> dict:
    """Root file system seen by the container: later layers win, None deletes."""
    fs = {}
    for layer in layers:
        for path, content in layer.items():
            if content is WHITEOUT:
                fs.pop(path, None)
            else:
                fs[path] = content
    return fs


# Invented toy image: a base layer, a tool installation, a deleted cache, a script
base = {"/bin/sh": "shell", "/etc/os-release": "debian 12"}
install = {"/usr/bin/samtools": "samtools 1.21", "/var/cache/pkg.tar": "downloaded archive"}
cleanup = {"/var/cache/pkg.tar": WHITEOUT}
script = {"/app/count.sh": "samtools view -c $1"}
layers = [base, install, cleanup, script]
print(sorted(flatten(layers)))
print("archive stored:", "/var/cache/pkg.tar" in install, "| visible:", "/var/cache/pkg.tar" in flatten(layers))
```

Output:

```text
['/app/count.sh', '/bin/sh', '/etc/os-release', '/usr/bin/samtools']
archive stored: True | visible: False
```

## Worked example

> [!example] Checking the cache rule on a real build
> Recipe A copies the static `probe` binary, then a small `config.txt`; recipe B copies them in the opposite order. Each was built, `config.txt` was edited, and each was rebuilt (Docker 29.10, `--progress=plain`, step lines kept).
>
> 1. **Recipe A after the edit:**
>    ```text
>    #4 [1/2] COPY probe /probe
>    #4 CACHED
>    #5 [2/2] COPY config.txt /config.txt
>    #5 DONE 0.0s
>    ```
>    The binary's layer is reused; only the changed file is copied.
> 2. **Recipe B after the edit:**
>    ```text
>    #4 [1/2] COPY config.txt /config.txt
>    #4 DONE 0.0s
>    #5 [2/2] COPY probe /probe
>    #5 DONE 0.0s
>    ```
>    The unchanged binary is copied again, because its key depends on the step before it.
> 3. **Transfer to a real step.** Copy the lock file and install dependencies first (slow, rarely changed), then the source code (often changed) ([[Dependency Management]]); next to the results, record the digest of the image used (`docker image inspect --format '{{.RepoDigests}}' IMAGE`) or the SIF file's checksum, not only its tag.

## Common misconceptions

> [!warning] "A container is a lightweight virtual machine"
> It has no kernel of its own: the probe printed the host's kernel release. Kernel version, CPU architecture and drivers come from the host, and a container escape is an attack on the shared kernel.

> [!warning] "The same Dockerfile always builds the same image"
> Unpinned base images and package installs fetch whatever is current, and even an unchanged rebuild produced a new image ID above. Pin bases by digest and archive the image itself.

> [!warning] "`latest` is the newest version"
> It is only the default tag name, moved by whoever pushes. Above, `probe:latest` kept pointing at the older image after a rebuild.

> [!warning] "Removing files in a later step makes the image smaller"
> The earlier layer still holds them (10 MB shipped for an invisible file). Clean up in the step that created the files.

## Exercises

> [!question] Exercise 1 (L2)
> Write the `docker run` command that runs `seqkit stats reads.fq.gz` from an image `$IMG` on a file in the current directory, with the output file `stats.tsv` owned by you and the input mounted read-only.

> [!success]- Solution
> ```bash
> docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/data:ro -w /data "$IMG" \
>     seqkit stats reads.fq.gz > stats.tsv
> ```
> The mount is read-only, so the tool cannot write next to the input; the redirection is done by the host shell, which creates `stats.tsv` as you. Without `-u`, any file the tool wrote into a writable mount would belong to root.

> [!question] Exercise 2 (L2)
> A Dockerfile reads `FROM python:3.12-slim`, `COPY . /app`, `RUN pip install -r /app/requirements.txt`, `ENTRYPOINT ["python", "/app/count.py"]`. Every edit of `count.py` triggers a ten-minute rebuild. Fix it and justify with the cache key rule.

> [!success]- Solution
> ```dockerfile
> FROM python:3.12-slim@sha256:<digest>
> COPY requirements.txt /app/requirements.txt
> RUN pip install --no-cache-dir -r /app/requirements.txt
> COPY count.py /app/count.py
> ENTRYPOINT ["python", "/app/count.py"]
> ```
> `COPY . /app` hashes the whole directory, so any edit changes $\kappa_2$ and every later key, including the install. Copying only `requirements.txt` before the install keeps its key unchanged when `count.py` changes; only the last `COPY` reruns. Pinning the base by digest removes the other source of silent change. Pinned versions in `requirements.txt` (or a lock file) are still needed: the image freezes whatever the install fetched on that day.

> [!question] Exercise 3 (L3, Python)
> With `flatten` and the toy layers of the code above, write `image_bytes(layers, sizes)` returning (stored, visible) bytes, for the invented sizes `/bin/sh` 1, `/etc/os-release` 1, `/usr/bin/samtools` 5, `/var/cache/pkg.tar` 40 and `/app/count.sh` 1 MB. Compare with an image where installation and cleanup happen in one step.

> [!success]- Solution
> ```python
> def image_bytes(layers: list[dict], sizes: dict) -> tuple[int, int]:
>     """(bytes stored in all layers, bytes visible in the container)."""
>     stored = sum(sizes[p] for layer in layers for p, c in layer.items() if c is not WHITEOUT)
>     visible = sum(sizes[p] for p in flatten(layers))
>     return stored, visible
>
> sizes = {"/bin/sh": 1, "/etc/os-release": 1, "/usr/bin/samtools": 5,
>          "/var/cache/pkg.tar": 40, "/app/count.sh": 1}          # invented sizes, MB
> print(image_bytes(layers, sizes))                              # (48, 8)
> one_run = {"/usr/bin/samtools": "samtools 1.21"}                 # install and clean in one RUN
> print(image_bytes([base, one_run, script], sizes))             # (8, 8)
> ```
> The whiteout hides the 40 MB archive ($V = 8$) but the install layer still stores it ($S = 48$), the $S \ge V$ inequality of the model. Doing download and cleanup in one `RUN` means the archive never enters a layer: $S = V$.

> [!question] Exercise 4 (L3)
> A pipeline on a cluster runs 200 array tasks, each starting with `apptainer exec docker://quay.io/biocontainers/samtools:latest ...`. Six months later a rerun gives slightly different counts. List what went wrong and redesign the setup.

> [!success]- Solution
> Problems: `latest` moves, so the rerun may have used another samtools; nothing recorded which image ran; 200 tasks each contacted the registry (rate limits, and compute nodes may lack network access; the conversion is repeated 200 times). Redesign: pull once, on the login node or in a setup job, an exact version tag to `samtools-<version>.sif` on project storage; record the tag, the registry digest and the SIF's checksum in the results; make every task run `apptainer exec /project/images/samtools-<version>.sif ...`; archive the SIF with the results (Sandve rule 3).[^sandve] If results still differ, look outside the image: inputs (checksums), parameters, reference files, and thread-dependent nondeterminism.

## Mastery checklist

- [ ] 1 Recognized: I can define image, container, layer, tag, digest and registry, and name Docker and Apptainer.
- [ ] 2 Understood: I can explain why a container shares the host kernel, why HPC centers use Apptainer, and why a tag is not a version guarantee.
- [ ] 3 Practiced: I can write a cache-friendly Dockerfile and an Apptainer definition file, run a BioContainers image with mounts and my user ID, and model layers in Python.
- [ ] 4 Applied: each step of [[10-genomic-pipeline]] runs from a pinned image whose digest or SIF checksum is recorded with the results.
- [ ] 5 Explained: I can teach what an image freezes and what it does not (kernel, architecture, drivers, runtime downloads, nondeterminism).

## References

[^kurtzer]: [[Kurtzer 2017 - Singularity - Scientific Containers for Mobility of Compute]], *PLoS ONE* 12(5):e0177459 (containers versus virtual machines, limits of Docker on shared HPC systems, design of Singularity).
[^apptainer]: [[Apptainer Documentation]], user guide, "Definition Files" and the guide's pages on building and running containers.
[^biocont]: [[da Veiga Leprevost 2017 - BioContainers - An Open-Source and Community-Driven Framework for Software Standardization]], *Bioinformatics* 33(16):2580-2582.
[^turing]: [[The Turing Way]], guide for reproducible research (reproducible computational environments, containers).
[^sandve]: [[Sandve 2013 - Ten Simple Rules for Reproducible Computational Research]], rule 3 (archive the exact versions of all external programs used).
