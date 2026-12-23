---
aliases:
  - Slurm
  - Workload Manager
  - Batch Job
  - Job Array
  - sbatch
  - Ordonnanceur de tâches
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[High-Performance Computing]]"
  - "[[Shell Script]]"
  - "[[Process (Computing)]]"
related:
  - "[[Parallel Computing]]"
  - "[[Container]]"
  - "[[Workflow Management System]]"
  - "[[Virtual Memory]]"
  - "[[Memory Hierarchy]]"
  - "[[Cloud Computing]]"
  - "[[Performance Profiling]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Slurm Documentation]]"
  - "[[Yoo 2003 - SLURM - Simple Linux Utility for Resource Management]]"
  - "[[HPC Carpentry - Introduction to High-Performance Computing]]"
---

# Job Scheduler

> [!abstract]
> A job scheduler takes your script and its resource request (cores, memory, time), queues it, starts it on a compute node when those resources are free, enforces the limits, and records what the job used; with job arrays, one script processes hundreds of samples as independent tasks.

## Definition

A **job scheduler** (workload manager, resource manager) runs **batch jobs** on a cluster: a job is a script plus a resource request. The scheduler keeps a queue of pending jobs, decides when and on which nodes each one runs, allocates those resources to it exclusively, starts and monitors it, terminates it if it exceeds its limits, and keeps accounting records.[^yoo][^hpcsched] **Slurm**, presented in 2003 as an open-source, fault-tolerant cluster manager and job scheduler,[^yoo] is the scheduler of the HPC Carpentry lesson and of this note.[^hpcsched]

## Why it matters

- Every analysis on a cluster beyond a quick test runs as a job; the login node is not for computing ([[High-Performance Computing]]).
- A **job array** turns "map 96 samples" into one submission with 96 indexed tasks, the natural shape of per-sample bioinformatics ([[Parallel Computing]]).[^slarray]
- The request decides both success and waiting time: too little memory or time and the job is killed (`OUT_OF_MEMORY`, `TIMEOUT`);[^slstates] too much and it waits longer and blocks resources others could use.
- Workflow managers submit each pipeline step as a scheduler job; reading their failures means reading job states and accounting ([[Workflow Management System]], [[10-genomic-pipeline]]).

## Core (L2)

### A batch script

A job script is a [[Shell Script]] whose `#SBATCH` comment lines carry the request; `sbatch` reads them, and bash ignores them as comments.[^hpcsched][^slurm]

```bash
#!/usr/bin/env bash
#SBATCH --job-name=map-S01
#SBATCH --cpus-per-task=8          # cores for one multi-threaded process
#SBATCH --mem=16G                  # memory for the job on its node
#SBATCH --time=02:30:00            # walltime limit, hours:minutes:seconds
#SBATCH --output=logs/%x-%j.out    # %x job name, %j job ID
set -euo pipefail
module purge
module load bwa/<version> samtools/<version>
bwa mem -t "$SLURM_CPUS_PER_TASK" ref.fa S01_R1.fq.gz S01_R2.fq.gz \
    | samtools sort -o S01.bam -
```

| Option | Meaning | Pitfall |
|---|---|---|
| `--cpus-per-task=8` (`-c`) | cores for one task; exported as `SLURM_CPUS_PER_TASK` | pass it to the tool (`-t`, `--threads`), or the cores sit idle |
| `--mem=16G` | memory per node | the job is killed above it, not slowed down |
| `--time=02:30:00` (`-t`) | walltime limit; also `minutes`, `days-hours:minutes` | the job is ended when it is reached |
| `--partition=NAME` (`-p`) | which group of nodes (queue) | partitions have their own maximum times |
| `--output=FILE` (`-o`) | where stdout goes; `%j`, `%x`, `%A`, `%a` are expanded | the `logs/` directory must exist |
| `--array=1-96%10` | job array (next section) | indices are not line numbers by default |

The script runs on the compute node, in the directory it was submitted from, and by default inherits the environment variables of the shell that submitted it, including whatever modules were loaded there: hence `module purge` and explicit loads ([[High-Performance Computing]]). Scheduler variables such as `SLURM_CPUS_PER_TASK` are how the script learns what it was given ([[Process (Computing)]]).[^slurm]

### Submit, watch, cancel, account

```bash
sbatch map.sh                        # prints the job ID
squeue -u "$USER"                    # your pending (PD) and running (R) jobs
scancel 123456                       # cancel a job (an array: all its tasks)
sacct -j 123456 --format=JobID,State,Elapsed,TotalCPU,MaxRSS,ExitCode   # after the end
```

`sacct` is the measurement tool: `Elapsed` is the wall-clock duration, `TotalCPU` the CPU time used, `MaxRSS` the peak resident memory, `State` and `ExitCode` how it ended.[^slurm] A job moves through states:[^slstates]

```mermaid
stateDiagram-v2
    [*] --> PENDING: sbatch
    PENDING --> RUNNING: resources allocated
    PENDING --> CANCELLED: scancel
    RUNNING --> CANCELLED: scancel
    RUNNING --> COMPLETED: script exits with 0
    RUNNING --> FAILED: nonzero exit status
    RUNNING --> TIMEOUT: time limit reached
    RUNNING --> OUT_OF_MEMORY: memory limit exceeded
```

(`COMPLETING`, shown as `CG` by `squeue`, is the brief clean-up between running and the final state.) `FAILED` means your script returned a nonzero status, which `set -euo pipefail` makes happen at the first error ([[Process (Computing)]]); `TIMEOUT` and `OUT_OF_MEMORY` mean the scheduler or the kernel ended a job that exceeded its request ([[Virtual Memory]]).[^slstates][^hpcsched]

### Job arrays

`--array=1-96` submits one job with 96 tasks; each task runs the same script with its own index in `SLURM_ARRAY_TASK_ID`. A `%` suffix caps how many run at once (`--array=1-96%10`), and `%A` (array job ID) and `%a` (task index) name per-task log files. The minimum index is 0, the maximum is set by the site (`MaxArraySize` minus one).[^slarray]

```bash
#SBATCH --array=1-96%10
#SBATCH --output=logs/map-%A_%a.out
```

The task body maps its index to a sample, one name per line of `samples.txt`. Because the variable is only an environment variable, the logic can be tested before submitting, on a 3-line `samples.txt` (`S01`, `S02`, `S03`):

```bash
set -euo pipefail
SAMPLE=$(sed -n "${SLURM_ARRAY_TASK_ID:?not an array task}p" samples.txt)
[[ -n "$SAMPLE" ]] || { echo "task $SLURM_ARRAY_TASK_ID: no sample on that line" >&2; exit 3; }
echo "task $SLURM_ARRAY_TASK_ID -> ${SAMPLE}_R1.fq.gz ${SAMPLE}_R2.fq.gz"
```

```text
$ for i in 1 3 0 4; do SLURM_ARRAY_TASK_ID=$i bash task.sh; echo "exit=$?"; done
task 1 -> S01_R1.fq.gz S01_R2.fq.gz
exit=0
task 3 -> S03_R1.fq.gz S03_R2.fq.gz
exit=0
sed: -e expression #1, char 2: invalid usage of line address 0
exit=1
task 4: no sample on that line
exit=3
$ bash task.sh; echo "exit=$?"
task.sh: line 4: SLURM_ARRAY_TASK_ID: not an array task
exit=1
```

Line numbers start at 1, array indices may start at 0: `--array=0-95` with this script fails on task 0, and an array longer than the list fails loudly instead of silently processing nothing. Make the array range `1-$(wc -l < samples.txt)`. For many samples under a per-user core limit, many narrow tasks usually finish the batch sooner than a few wide ones ([[High-Performance Computing]]).

### Sizing a request

1. Run one representative task (or two or three input sizes) with a generous request.
2. Read `Elapsed`, `TotalCPU` and `MaxRSS` from `sacct`.
3. Request the measured peak memory plus a margin, and a walltime of the measured time plus a margin for slower nodes and inputs.
4. Check efficiency after the full run, and adjust for the next one.

The worked example sizes a job this way from measured pilot runs.

## Advanced (L3)

**Priorities and fair share.** The queue is not first come, first served: Slurm can compute a priority from factors such as waiting time, the user's recent usage relative to their share, job size and partition, so heavy recent users wait longer.[^slurm]

**Backfill.** A backfill scheduler starts lower-priority jobs early in gaps of idle resources, provided they do not delay the expected start of higher-priority jobs; it can only do that for jobs whose time limit fits in the gap.[^slurm] An honest `--time` therefore shortens your own wait: a 1-hour job declared as 48 hours cannot fill a 3-hour gap.

**Dependencies.** `sbatch --dependency=afterok:123456 merge.sh` starts `merge.sh` only after job 123456 succeeded; with arrays, a merge step can wait for all tasks.[^slurm] Chains of dependencies are a hand-made pipeline; beyond two or three steps, a [[Workflow Management System]] builds them, resubmits failures and runs each step in its [[Container]].

## Mathematical representation

**Index mapping.** With $N$ items and an array of $K$ tasks indexed $i = 0, \dots, K-1$, task $i$ handles the half-open range

$$R_i = \left[\left\lfloor \frac{iN}{K} \right\rfloor, \left\lfloor \frac{(i+1)N}{K} \right\rfloor\right).$$

> [!tip] In plain words
> Cut the list into $K$ pieces as equal as possible, each starting where the previous one stops. With 10 items and 3 tasks: items 0 to 2, 3 to 5, and 6 to 9. The brackets round down.

The ranges are disjoint, cover $\{0, \dots, N-1\}$ (the bounds telescope from 0 to $N$), and have sizes $\lfloor N/K \rfloor$ or $\lceil N/K \rceil$. This is how arrays handle more items than the site's maximum array size, or items too small to deserve one task each.

**Efficiency.** For a job with $c$ cores, elapsed time $T$, CPU time $T_{\text{cpu}}$, memory request $m$ and peak memory $r$:

$$E_{\text{cpu}} = \frac{T_{\text{cpu}}}{c\,T}, \qquad E_{\text{mem}} = \frac{r}{m}.$$

> [!tip] In plain words
> What was used, divided by what was reserved. With 8 cores for 10 hours and 20 hours of CPU time, the CPU efficiency is 20 out of 80, 25 %. With 64 GB requested and a peak of 16 GB, the memory efficiency is also 25 %.

$E_{\text{cpu}} \approx 1$ means every core was busy; $E_{\text{cpu}} = 1/c$ is a single-threaded program given $c$ cores.

**Sizing.** From pilot runs $(n_j, t_j, r_j)$ on inputs of size $n_j$, fit $t(n) = a n + b$ and $r(n) = a' n + b'$ by least squares and request, for the real size $n^*$, $\lceil s_t\, t(n^*) \rceil$ and $\lceil s_m\, r(n^*) \rceil$ with safety factors $s_t, s_m > 1$. The linear model is an assumption: check it on a larger pilot before extrapolating far.

## Computational representation

```python
def chunk(task: int, n_items: int, n_tasks: int) -> range:
    """Items handled by array task `task` (0-based): contiguous, sizes differ by at most 1."""
    return range(task * n_items // n_tasks, (task + 1) * n_items // n_tasks)


def efficiency(cpu_seconds: float, cores: int, elapsed_seconds: float, max_rss_gb: float, mem_gb: float):
    """CPU and memory efficiency of a finished job, from accounting values."""
    return round(cpu_seconds / (cores * elapsed_seconds), 2), round(max_rss_gb / mem_gb, 2)


print([list(chunk(t, 10, 4)) for t in range(4)])
print(efficiency(cpu_seconds=7200, cores=8, elapsed_seconds=3600, max_rss_gb=11.5, mem_gb=64))
```

Output:

```text
[[0, 1], [2, 3, 4], [5, 6], [7, 8, 9]]
(0.25, 0.18)
```

In a task script, `i = int(os.environ["SLURM_ARRAY_TASK_ID"])` gives the index. The second line reads accounting values (invented here) of a job that asked for 8 cores and 64 GB: it kept 2 cores busy on average and used 18 % of its memory request.

## Worked example

> [!example] Sizing a k-mer counting job from pilot runs
> A Python script counts the 21-mers of $n$ reads; the real sample has 2,000,000 reads (invented scenario, random reads). Before writing `--mem` and `--time`, run pilots on 5,000, 10,000 and 20,000 reads, each in its own process (the script `kmer_pilot.py`), which reports its elapsed time and peak memory (`ru_maxrss`, the same quantity as `MaxRSS`):
>
> ```python
> from pathlib import Path
>
> # The pilot job script, saved as kmer_pilot.py and run once per input size
> PILOT = '''\
> import random, resource, sys, time
>
> n, k = int(sys.argv[1]), 21
> rng = random.Random(42)
> start = time.perf_counter()
> counts: dict[str, int] = {}
> for _ in range(n):
>     read = "".join(rng.choices("ACGT", k=100))
>     for i in range(len(read) - k + 1):
>         kmer = read[i:i + k]
>         counts[kmer] = counts.get(kmer, 0) + 1
> elapsed = time.perf_counter() - start
> peak_mb = resource.getrusage(resource.RUSAGE_SELF).ru_maxrss / 1024   # Linux reports KiB
> print(f"{n} {elapsed:.2f} {peak_mb:.0f}")
> '''
> Path("kmer_pilot.py").write_text(PILOT)
> ```
>
> ```python
> import math, subprocess, sys
>
> def fit(xs, ys):
>     """Least-squares line y = a x + b."""
>     mx, my = sum(xs) / len(xs), sum(ys) / len(ys)
>     a = sum((x - mx) * (y - my) for x, y in zip(xs, ys)) / sum((x - mx) ** 2 for x in xs)
>     return a, my - a * mx
>
> def pilot(n):
>     out = subprocess.run([sys.executable, "kmer_pilot.py", str(n)], capture_output=True, text=True, check=True)
>     print(out.stdout.strip())
>     n_, t, mb = out.stdout.split()
>     return float(t), float(mb)
>
> ns = [5_000, 10_000, 20_000]
> runs = [pilot(n) for n in ns]
> a_t, b_t = fit(ns, [t for t, _ in runs])
> a_m, b_m = fit(ns, [mb for _, mb in runs])
> check = 80_000
> print(f"predicted for {check}: {a_t * check + b_t:.2f} s, {a_m * check + b_m:.0f} MB")
> pilot(check)
> target = 2_000_000
> t_pred, mem_pred = a_t * target + b_t, a_m * target + b_m
> print(f"predicted for {target} reads: {t_pred / 60:.0f} min, {mem_pred / 1024:.1f} GB")
> print(f"request: --time={math.ceil(1.5 * t_pred / 60)} --mem={math.ceil(1.25 * mem_pred / 1024)}G")
> ```
>
> Output on the machine used to write this note (timings vary between runs):
>
> ```text
> 5000 0.18 56
> 10000 0.39 99
> 20000 0.91 186
> predicted for 80000: 3.85 s, 706 MB
> 80000 4.35 707
> predicted for 2000000 reads: 2 min, 16.9 GB
> request: --time=3 --mem=22G
> ```
>
> 1. **Memory is the binding resource.** It grows linearly (about 8.7 MB per 1,000 reads, since almost every random 21-mer is new), and the check at 80,000 reads matched the prediction (707 against 706 MB) before extrapolating 25 times further.
> 2. **Time is noisy at this scale.** Here the 80,000-read check ran 13 % slower than predicted; in other runs it was faster, because small pilots vary from run to run. A factor 1.5 on time absorbs such errors and slower nodes.
> 3. **The request.** `--mem=22G` (16.9 GB plus 25 %) and `--time=3`, which Slurm reads as 3 minutes.[^slurm] One core: the script is single-threaded, so `--cpus-per-task` stays 1.
> 4. **The lesson for the tool.** 17 GB of Python dictionary for 2 million reads is the signal to use a dedicated k-mer counter, not a bigger node ([[Hash Table]], [[Memory Hierarchy]]).

## Common misconceptions

> [!warning] "If I ask for more memory, my job runs faster"
> Memory beyond the peak is unused; the job runs at the same speed but waits longer for a node with that much free memory, and blocks it for others.

> [!warning] "`--cpus-per-task=16` makes the tool use 16 cores"
> Slurm reserves the cores; the program must be told to use them (`-t "$SLURM_CPUS_PER_TASK"`). A single-threaded program uses one, whatever the request.

> [!warning] "A generous `--time` costs nothing"
> It lowers your chances of backfilling into gaps, so the job may start later (Advanced).

> [!warning] "Array index = line number"
> Only if the array starts at 1. Task 0 crashed `sed` above; check the range against the sample list.

## Exercises

> [!question] Exercise 1 (L2)
> `sacct` reports, for a mapping job, `State OUT_OF_MEMORY`, `MaxRSS` close to the 16 GB requested, `Elapsed 00:41:12` for a 2-hour limit. Another sample shows `State TIMEOUT` with `Elapsed 02:00:0x`. What do you change in each case, and what do you check first?

> [!success]- Solution
> The first job was killed for exceeding its memory request: raise `--mem` above the real peak, after checking whether this sample is unusually large or whether a tool option (buffer size, thread count) sets its memory use. The second reached its time limit: raise `--time`, but first check that the job was progressing (log timestamps) rather than stuck, and that the cores it asked for were used (`TotalCPU` against cores × `Elapsed`). In both cases rerun only the failed tasks, for instance with `--array` listing their indices.

> [!question] Exercise 2 (L2)
> Turn the single-sample script of the Core section into an array job for the 96 samples of `samples.txt`, at most 10 at a time, with per-task logs.

> [!success]- Solution
> ```bash
> #!/usr/bin/env bash
> #SBATCH --job-name=map
> #SBATCH --array=1-96%10
> #SBATCH --cpus-per-task=8
> #SBATCH --mem=16G
> #SBATCH --time=02:30:00
> #SBATCH --output=logs/map-%A_%a.out
> set -euo pipefail
> SAMPLE=$(sed -n "${SLURM_ARRAY_TASK_ID}p" samples.txt)
> [[ -n "$SAMPLE" ]] || { echo "no sample for task $SLURM_ARRAY_TASK_ID" >&2; exit 3; }
> module purge
> module load bwa/<version> samtools/<version>
> bwa mem -t "$SLURM_CPUS_PER_TASK" ref.fa "${SAMPLE}_R1.fq.gz" "${SAMPLE}_R2.fq.gz" \
>     | samtools sort -o "${SAMPLE}.bam" -
> ```
> Every task writes its own output file named after its sample, so tasks never collide.

> [!question] Exercise 3 (L3, Python)
> A site limits arrays to 1,000 tasks. Process 25,000 small files with `chunk`: how many files per task, does every file get processed exactly once, and what happens with 25,013 files?

> [!success]- Solution
> ```python
> n_files, n_tasks = 25_000, 1_000
> sizes = {len(chunk(t, n_files, n_tasks)) for t in range(n_tasks)}
> covered = sorted(i for t in range(n_tasks) for i in chunk(t, n_files, n_tasks))
> print(sizes, covered == list(range(n_files)), list(chunk(999, n_files, n_tasks))[:2])
> # {25} True [24975, 24976]
> print(sorted({len(chunk(t, 25_013, 1_000)) for t in range(1_000)}))
> # [25, 26]
> ```
> 25 files per task, each file exactly once (the ranges telescope). With 25,013 files, 13 tasks get 26 files and the others 25: sizes differ by at most one. Submit with `--array=0-999`, since `chunk` is 0-based; one task per file would have exceeded the limit 25 times over, and 25 small files per task also amortizes the job start-up cost.

> [!question] Exercise 4 (L3)
> Two users submit at the same moment into a partition where a 3-hour gap is free before a large high-priority job starts. User A's job takes 1 h and requests `--time=48:00:00`; user B's takes 2.5 h and requests `--time=03:00:00`. Under backfill, which starts in the gap, and what should A change?

> [!success]- Solution
> Only B: the scheduler plans with requested limits, not actual durations; A's 48-hour reservation would overlap the high-priority job's planned start, so A waits until resources are free without delaying it. A should request the measured time plus a margin (for instance `--time=01:30:00`) and would then fit the gap too.[^slurm]

## Mastery checklist

- [ ] 1 Recognized: I can name what a job scheduler does and the Slurm commands `sbatch`, `squeue`, `scancel`, `sacct`.
- [ ] 2 Understood: I can explain each resource option, the job states, why exceeding a limit kills a job, and why accurate requests start sooner.
- [ ] 3 Practiced: I can write and test an array job locally, map indices to samples or chunks, and compute efficiency from accounting values.
- [ ] 4 Applied: I run [[10-genomic-pipeline]] as an array on a real cluster with requests sized from pilot runs, and rerun only failed tasks.
- [ ] 5 Explained: I can teach sizing, arrays, priorities and backfill, and when to move from hand-written job chains to a workflow manager.

## References

[^yoo]: [[Yoo 2003 - SLURM - Simple Linux Utility for Resource Management]], in *Job Scheduling Strategies for Parallel Processing*, LNCS 2862.
[^hpcsched]: [[HPC Carpentry - Introduction to High-Performance Computing]], episode "Scheduler fundamentals".
[^slarray]: [[Slurm Documentation]], "Job Array Support".
[^slstates]: [[Slurm Documentation]], "Job State Codes".
[^slurm]: [[Slurm Documentation]], man pages of `sbatch`, `squeue`, `scancel` and `sacct`, and the scheduling documentation (priority, backfill).
