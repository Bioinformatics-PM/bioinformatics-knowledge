---
aliases:
  - Parallelism
  - Data Parallelism
  - Task Parallelism
  - Speed-up
  - Parallel Efficiency
  - Amdahl's Law
  - Gustafson's Law
  - Strong Scaling
  - Weak Scaling
  - Embarrassingly Parallel
  - Scatter-Gather
  - Calcul parallèle
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Concurrency]]"
  - "[[Process (Computing)]]"
  - "[[Shell Script]]"
  - "[[Big O Notation]]"
related:
  - "[[Job Scheduler]]"
  - "[[High-Performance Computing]]"
  - "[[Workflow Management System]]"
  - "[[Cloud Computing]]"
  - "[[Memory Hierarchy]]"
  - "[[Virtual Memory]]"
  - "[[Vectorization]]"
  - "[[Single Instruction Multiple Data]]"
  - "[[Message Passing Interface]]"
  - "[[GPU Computing]]"
  - "[[Variant Calling]]"
  - "[[Performance Profiling]]"
  - "[[Benchmarking]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Amdahl 1967 - Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities]]"
  - "[[Gustafson 1988 - Reevaluating Amdahl's Law]]"
  - "[[Computer Systems - A Programmer's Perspective (Bryant)]]"
  - "[[HPC Carpentry - Introduction to High-Performance Computing]]"
  - "[[Bioinformatics Data Skills (Buffalo)]]"
  - "[[Python Documentation]]"
---

# Parallel Computing

> [!abstract]
> Parallel computing splits a job into parts that run at the same time on several cores or machines; the serial part, the overheads and the largest task set how much faster it gets (Amdahl's law), and genomics is often embarrassingly parallel, per sample or per chromosome.

## Definition

**Parallel computing** runs parts of one computation simultaneously on several processing units (cores of one machine, or nodes of a cluster) to finish sooner or to handle a larger problem. **Data parallelism** applies the same operation to different parts of the data (each sample, each chromosome, each block of reads); **task parallelism** runs different, independent operations at the same time (quality control while another sample aligns). A problem is **embarrassingly parallel** when its parts need no communication until their results are combined. With $T_1$ the run time on one unit and $T_p$ on $p$ units, the **speed-up** is $S_p = T_1 / T_p$ and the **efficiency** $E_p = S_p / p$.[^csapp12] Amdahl argued in 1967 that the part of a workload that must run sequentially limits what added parallel processors can achieve;[^amdahl] Gustafson replied in 1988 that, in practice, problems grow with the machine, so the relevant measure is how much more work $p$ units do in the same time.[^gustafson]

## Why it matters

- **Per sample and per chromosome.** Aligning 200 samples is 200 independent jobs; calling variants can be split by chromosome or region and merged ([[Variant Calling]]). [[10-genomic-pipeline]] parallelizes per sample.
- **Sizing requests.** On a cluster, the [[Job Scheduler]] runs jobs on compute nodes with the cores and memory requested;[^hpc] asking 32 cores for a tool that stops scaling at 8 wastes the allocation and the queue time.
- **Cost.** In the cloud, efficiency is money: a run at $E = 0.5$ pays for twice the core-hours of a run at $E = 1$ ([[Cloud Computing]]).
- **Tool options.** Most aligners, sorters and compressors take a `--threads` option; knowing where speed-up flattens tells how to split cores between concurrent jobs.

## Core (L2)

### Two ways to split work

```mermaid
flowchart LR
    subgraph data["data parallelism: scatter, map, gather"]
        G["genome or sample list"] --> C1["chr1 / sample 1"]
        G --> C2["chr2 / sample 2"]
        G --> C3["... / ..."]
        C1 --> M["merge results"]
        C2 --> M
        C3 --> M
    end
    subgraph task["task parallelism: independent steps of a DAG"]
        R["reads"] --> QC["quality report"]
        R --> AL["align"] --> SO["sort and index"]
    end
```

Data parallelism scales with the data (more samples, more parts); task parallelism is limited by the number of independent steps in the workflow and is what a [[Workflow Management System]] extracts automatically. Within one core, [[Vectorization]] and [[Single Instruction Multiple Data]] are data parallelism at the instruction level.

### Speed-up, efficiency and Amdahl's law

Split the one-unit run time into a part that can be parallelized, a fraction $f$ of $T_1$, and a serial rest $1 - f$ (reading input, setup, the final merge). On $p$ units the parallel part takes at best $f T_1 / p$, hence **Amdahl's law** (derived in the mathematical section):

$$S_p \leq \frac{1}{(1 - f) + f / p} \xrightarrow[p \to \infty]{} \frac{1}{1 - f}.$$

> [!tip] In plain words
> The serial part never shrinks, so it sets a ceiling, however many units are added. With 90 % of the work parallel, 10 units give at most 5.3 times faster, and even an endless number of units at most 10 times.

![[amdahl-speedup-curves.svg]]

With 5 % serial work ($f = 0.95$) no number of cores gives more than a 20-fold speed-up, and 16 cores give 9.1, an efficiency of 0.57. The serial fraction, not the core count, is the first thing to measure.

### Embarrassingly parallel genomics, measured

**Per sample, from the shell.** `xargs -P` runs several commands at once ([[Shell Script]]).[^buffalo] Compressing four toy FASTQ files of 78 MB (250,000 random reads of 150 bases each) one at a time or four at a time, twice each:

```console
$ for P in 1 4 1 4; do rm -f sample*.fq.gz; s=$(date +%s.%N); printf '%s\n' sample*.fq | xargs -P $P -n 1 gzip -k; e=$(date +%s.%N); echo "xargs -P $P: $(echo "$e - $s" | bc) s"; done
xargs -P 1: 61.383042900 s
xargs -P 4: 25.076847100 s
xargs -P 1: 64.109210763 s
xargs -P 4: 25.599612517 s
```

$S_4 \approx 2.5$, $E_4 \approx 0.62$, on a 4-vCPU virtual machine that other jobs were also using: perfect independence of the tasks does not guarantee perfect speed-up when the cores, the disk and the memory bus are shared.

**Per chromosome versus per window.** The computational section counts CG dinucleotides in a toy genome with one 16 Mb chromosome and four of 6 Mb (invented sizes), with a pure-Python loop in a process pool. Best of three runs:

| Tasks | $p = 1$ | $p = 2$ | $p = 3$ | $p = 4$ |
|---|---:|---:|---:|---:|
| 5 chromosomes | 1.32 s | 0.75 s ($S$ 1.75) | 0.54 s ($S$ 2.45) | 0.73 s ($S$ 1.81) |
| 20 windows of 2 Mb | 1.50 s | 0.83 s ($S$ 1.80) | 0.67 s ($S$ 2.24) | 0.56 s ($S$ 2.69) |

Per chromosome, no schedule can finish before the 16 Mb chromosome does, 40 % of the work: $S \leq 40/16 = 2.5$ whatever $p$, and the run at $p = 3$ reached 2.45. Cut into 2 Mb windows, the same work can be balanced and the ceiling at $p = 4$ rises to 4 (Exercise 4). The measured 2.69 falls short of it because of the pool start-up and the serial merge, and because $p = 4$ used every core of a machine shared with other processes (load average about 2), which also explains the poor chromosome run at $p = 4$. Real genomes are similar: chromosomes differ several-fold in length, so per-chromosome jobs finish at very different times, and splitting the largest into regions (or processing the longest first) recovers the balance.

### A practical checklist

1. **Measure $T_1$ and the serial part first** ([[Performance Profiling]]): input parsing and the final merge are often serial.
2. **Make tasks independent**: each writes its own output, results are combined once ([[Concurrency]]).
3. **Balance**: split the largest tasks, sort tasks largest first, prefer many medium tasks to a few large ones.
4. **Make tasks large enough** to amortize dispatch (tens of microseconds per process task in Python, seconds to minutes per scheduler job).
5. **Do not oversubscribe**: processes × threads per process should not exceed the cores allocated; a multithreaded tool inside a process pool multiplies them.
6. **Budget memory per worker**: $p$ workers need $p$ times the per-task peak ([[Virtual Memory]]).
7. **Repeat measurements** and report the machine and its load ([[Benchmarking]]).

## Advanced (L3)

**Strong and weak scaling.** Amdahl's law describes **strong scaling**: a fixed problem on more units. Gustafson's **scaled speed-up** describes **weak scaling**: the problem grows with the machine so that the run time stays fixed.[^gustafson] If a run on $p$ units spends a fraction $s$ of its time in serial work, the same work would take $s + p(1 - s)$ times as long on one unit:

$$S^{\text{scaled}}_p = s + p\,(1 - s).$$

> [!tip] In plain words
> How long would the same big job take on a single unit? The serial part once, plus the parallel part $p$ times over. With 10 % of serial time on 10 units: $0.1 + 10 \times 0.9 = 9.1$ times longer.

The two laws are one relation seen from two problem sizes (Exercise 5). Bioinformatics usually scales weakly: a bigger cluster processes more samples in the same night, rather than one sample faster.

**Load balancing.** For independent tasks of durations $t_1, \dots, t_n$ on $p$ identical workers, any schedule needs at least $\max\left(\max_i t_i, \sum_i t_i / p\right)$. Assigning tasks largest first to the least-loaded worker comes close to this bound in practice and reaches it for the toy cases above (Exercise 4); dynamic pools (`ProcessPoolExecutor`, a scheduler's job array) do this implicitly by handing the next task to whichever worker is free.

**Shared resources.** Cores of one machine share the last-level cache and the memory system,[^csapp6] so a memory-bound loop can stop scaling before a compute-bound one ([[Memory Hierarchy]]). Beyond one machine, processes exchange messages over the network ([[Message Passing Interface]]); accelerators add a host-to-device transfer cost ([[GPU Computing]]); cluster storage becomes a shared bottleneck when many jobs read at once ([[Parallel File System]]).

## Mathematical representation

Let $T_1 = T_s + T_\parallel$, with serial time $T_s$ and parallelizable time $T_\parallel$, and $f = T_\parallel / T_1$. With perfect division and no overhead, $T_p = T_s + T_\parallel / p$, so

$$S_p = \frac{T_1}{T_p} = \frac{1}{(1 - f) + f/p}, \qquad E_p = \frac{S_p}{p} = \frac{1}{p(1 - f) + f}.$$

> [!tip] In plain words
> $S_p$ is the time on one unit divided by the time on $p$ units. $E_p$ shares that gain among the units: how much of each one is really useful. With $f = 0.9$ and 10 units: 5.3 times faster, and 53 % efficiency.

Overheads (starting workers, sending data, merging) only increase $T_p$, so these are upper bounds. Conversely, a measured $S_p$ gives the **apparent serial fraction**: solving $1/S_p = s + (1 - s)/p$ for $s$,

$$s = \frac{p / S_p - 1}{p - 1},$$

which lumps true serial work and overheads together. With several measurements, $1/S_p - 1/p = s\,(1 - 1/p)$ is linear in $x = 1 - 1/p$, and least squares through the origin gives $\hat s = \sum_k x_k y_k / \sum_k x_k^2$ with $y_k = 1/S_{p_k} - 1/p_k$. A value of $\hat s$ that grows with $p$ signals overheads that grow with $p$, not a fixed serial part.

> [!tip] In plain words
> Work backward from the measured speed-up to the part that did not get faster. With 8 units and a job only 4 times faster: $(8/4 - 1)/7$, about 0.14. The run behaves as if 14 % of the work were serial.

## Computational representation

Amdahl's law for a few parallel fractions:

```python
def amdahl(f, p):
    """Speed-up on p processors when a fraction f of the serial run time is parallelizable."""
    return 1 / ((1 - f) + f / p)

for f in (0.5, 0.9, 0.95, 0.99):
    row = "  ".join(f"p={p}: {amdahl(f, p):6.2f}" for p in (4, 16, 64, 1024))
    print(f"f={f:4}: {row}   limit {1 / (1 - f):6.1f}")
```

```text
f= 0.5: p=4:   1.60  p=16:   1.88  p=64:   1.97  p=1024:   2.00   limit    2.0
f= 0.9: p=4:   3.08  p=16:   6.40  p=64:   8.77  p=1024:   9.91   limit   10.0
f=0.95: p=4:   3.48  p=16:   9.14  p=64:  15.42  p=1024:  19.64   limit   20.0
f=0.99: p=4:   3.88  p=16:  13.91  p=64:  39.26  p=1024:  91.18   limit  100.0
```

Per chromosome versus per window, with a process pool (Linux `fork` start method: workers inherit `GENOME` without copying it, [[Concurrency]]):

```python
import os, random, time
from concurrent.futures import ProcessPoolExecutor

def make_genome():                       # toy genome, invented lengths: one large, four small
    rng = random.Random(42)
    sizes_mb = {"chrA": 16, "chrB": 6, "chrC": 6, "chrD": 6, "chrE": 6}
    return {c: "".join(rng.choices("ACGT", k=m * 1_000_000)) for c, m in sizes_mb.items()}

t0 = time.perf_counter()
GENOME = make_genome()                   # module level: forked workers inherit it, nothing is copied
T_LOAD = time.perf_counter() - t0

def cpg(task):                           # count CG dinucleotides starting in [start, end)
    chrom, start, end = task
    s, n = GENOME[chrom], 0
    for i in range(start, min(end, len(s) - 1)):
        if s[i] == "C" and s[i + 1] == "G": n += 1
    return chrom, n

per_chrom = [(c, 0, len(s)) for c, s in GENOME.items()]
W = 2_000_000
per_window = [(c, a, a + W) for c, s in GENOME.items() for a in range(0, len(s), W)]

def run(tasks, p):
    t = time.perf_counter()
    if p == 1:
        parts = [cpg(x) for x in tasks]
    else:
        with ProcessPoolExecutor(p) as ex:           # scatter
            parts = list(ex.map(cpg, tasks))
    total = {}
    for c, n in parts: total[c] = total.get(c, 0) + n  # gather
    return time.perf_counter() - t, total

if __name__ == "__main__":
    print(f"serial generation of the toy genome: {T_LOAD:.2f} s;"
          f" {len(per_chrom)} chromosome tasks, {len(per_window)} window tasks")
    best = {}
    for _ in range(3):                               # repeat, keep the best run
        for name, tasks in (("chromosome", per_chrom), ("window", per_window)):
            for p in (1, 2, 3, 4):
                dt, total = run(tasks, p)
                best[name, p] = min(dt, best.get((name, p), 1e9))
    print("CpG per chromosome:", total)
    for name in ("chromosome", "window"):
        print(name, "  ".join(f"p={p}: {best[name, p]:.2f} s S={best[name, 1] / best[name, p]:.2f}"
                              f" E={best[name, 1] / best[name, p] / p:.2f}" for p in (1, 2, 3, 4)))

    # exercise: least-squares serial fraction s from 1/S - 1/p = s (1 - 1/p)
    xs = [1 - 1 / p for p in (2, 3, 4)]
    ys = [best["window", p] / best["window", 1] - 1 / p for p in (2, 3, 4)]
    s = sum(x * y for x, y in zip(xs, ys)) / sum(x * x for x in xs)
    print(f"fitted serial fraction s = {s:.3f}; predicted S(16) = {1 / (s + (1 - s) / 16):.1f}, limit {1 / s:.0f}")
    print("load average:", os.getloadavg())
```

```text
serial generation of the toy genome: 1.80 s; 5 chromosome tasks, 20 window tasks
CpG per chromosome: {'chrA': 999199, 'chrB': 374829, 'chrC': 375144, 'chrD': 374827, 'chrE': 376001}
chromosome p=1: 1.32 s S=1.00 E=1.00  p=2: 0.75 s S=1.75 E=0.88  p=3: 0.54 s S=2.45 E=0.82  p=4: 0.73 s S=1.81 E=0.45
window p=1: 1.50 s S=1.00 E=1.00  p=2: 0.83 s S=1.80 E=0.90  p=3: 0.67 s S=2.24 E=0.75  p=4: 0.56 s S=2.69 E=0.67
fitted serial fraction s = 0.155; predicted S(16) = 4.8, limit 6
load average: (2.208984375, 1.35791015625, 0.63427734375)
```

## Worked example

> [!example] Where the time goes in the whole program
> The script above also spends 1.80 s generating the toy genome, serially, before any counting (in a real pipeline: reading and decompressing the input). The windowed count took 1.50 s on one core and 0.56 s on four.
>
> 1. **Serial fraction of the whole program.** $T_1 = 1.80 + 1.50 = 3.30$ s and $f = 1.50 / 3.30 = 0.45$.
> 2. **Amdahl's ceiling.** $S_4 \leq 1 / (0.545 + 0.455/4) = 1.52$, and even infinitely many cores give at most $1/0.545 = 1.8$.
> 3. **Measured.** $T_4 = 1.80 + 0.56 = 2.36$ s, so $S_4 = 3.30 / 2.36 = 1.40$, close to the ceiling.
> 4. **Lesson.** Parallelizing the counting further is pointless; the next gain is in the serial part: read inputs in parallel (one file per worker), use an index to read only what is needed ([[Genomic File Indexing]]), or overlap reading with computing.

## Common misconceptions

> [!warning] "Twice the cores, half the time"
> Only for the parallel part, with no overhead and perfect balance. Here, 4 cores gave between 1.8 and 2.7 times the speed of one, and the whole program 1.4.

> [!warning] "Always use every core you have"
> On a shared machine, the last core is the one other processes need: the per-chromosome run was slower on 4 workers than on 3. Memory per worker and multithreaded tools inside each worker also cap useful $p$. Choose $p$ for an efficiency target, not for the maximum.

> [!warning] "Splitting by chromosome balances the work"
> Chromosomes differ in size, and work often depends on content (coverage, variant density). The largest task bounds the run: with one chromosome holding 40 % of the toy genome, the speed-up could never exceed 2.5.

> [!warning] "One timing is a result"
> Parallel timings vary with load, caches and the page cache; the single-worker runs of the chromosome and window splits, identical work, differed by 14 %. Repeat, keep the best or the median, and report the machine.

## Exercises

> [!question] Exercise 1 (L2)
> A pipeline step is 95 % parallelizable. What speed-up does Amdahl's law allow on 16 cores, and how many cores are needed to reach a 15-fold speed-up?

> [!success]- Solution
> $S_{16} = 1 / (0.05 + 0.95/16) = 1/0.109375 = 9.14$ (as in the table of the computational section). For $S = 15$: $0.05 + 0.95/p = 1/15 = 0.0667$, so $0.95/p = 0.0167$ and $p = 57$. Going from 9-fold to 15-fold needs 3.6 times more cores; the limit is 20.

> [!question] Exercise 2 (L2)
> A multithreaded aligner (invented timings) processes one sample in 120 min with 1 thread, 33 min with 4, 19 min with 8 and 14 min with 16. Compute speed-up and efficiency, and decide how to use a 16-core node to align 16 samples.

> [!success]- Solution
> $S = 3.64, 6.32, 8.57$ and $E = 0.91, 0.79, 0.54$ for 4, 8 and 16 threads. For 16 samples: four jobs of 4 threads finish four samples every 33 min, so 16 samples take $4 \times 33 = 132$ min; one job of 16 threads takes $16 \times 14 = 224$ min. Running several moderately threaded jobs side by side wins whenever efficiency drops with threads, provided memory allows four simultaneous aligners.

> [!question] Exercise 3 (L2)
> From the measured window run ($T_1 = 1.50$ s, $T_2 = 0.83$ s, $T_3 = 0.67$ s, $T_4 = 0.56$ s), compute the apparent serial fraction at each $p$ from the printed speed-ups. What does the least-squares value printed by the code predict for 16 cores?

> [!success]- Solution
> $s = (p/S - 1)/(p - 1)$ with the printed speed-ups: $p = 2$, $S = 1.80$, $s = 0.111$; $p = 3$, $S = 2.24$, $s = 0.170$; $p = 4$, $S = 2.69$, $s = 0.162$. The fitted $\hat s = 0.155$ predicts $S_{16} = 1/(0.155 + 0.845/16) \approx 4.8$, with a ceiling of $1/0.155 \approx 6$. The apparent serial fraction rises from 2 to 3 workers: part of it is overhead that grows with $p$ (process start-up, contention on a shared machine), so the prediction for 16 cores is optimistic.

> [!question] Exercise 4 (L2, computational)
> Simulate "largest task first, to the least-loaded worker" for the toy genome, as whole chromosomes (16, 6, 6, 6, 6 Mb) and as twenty 2 Mb windows, for $p = 2, 3, 4, 8$. Compare the makespan with the lower bound $\max(t_{\max}, \sum t / p)$.

> [!success]- Solution
> ```python
> import heapq
>
> def makespan(tasks, p):
>     """Largest task first, each to the least-loaded worker; return the finishing time."""
>     loads = [0.0] * p                                 # a list of zeros is a valid heap
>     for t in sorted(tasks, reverse=True):
>         heapq.heapreplace(loads, loads[0] + t)
>     return max(loads)
>
> chrom_mb = [16, 6, 6, 6, 6]                           # the toy genome of the computational section
> windows = [2] * 20                                    # the same genome in 2 Mb windows
> for p in (2, 3, 4, 8):
>     for name, tasks in (("chromosomes", chrom_mb), ("2 Mb windows", windows)):
>         T = makespan(tasks, p)
>         print(f"p={p} {name:12s}: makespan {T:4.0f} Mb, speed-up bound {sum(tasks) / T:4.2f},"
>               f" max(t_max, total/p) = {max(max(tasks), sum(tasks) / p):4.1f}")
> ```
> ```text
> p=2 chromosomes : makespan   22 Mb, speed-up bound 1.82, max(t_max, total/p) = 20.0
> p=2 2 Mb windows: makespan   20 Mb, speed-up bound 2.00, max(t_max, total/p) = 20.0
> p=3 chromosomes : makespan   16 Mb, speed-up bound 2.50, max(t_max, total/p) = 16.0
> p=3 2 Mb windows: makespan   14 Mb, speed-up bound 2.86, max(t_max, total/p) = 13.3
> p=4 chromosomes : makespan   16 Mb, speed-up bound 2.50, max(t_max, total/p) = 16.0
> p=4 2 Mb windows: makespan   10 Mb, speed-up bound 4.00, max(t_max, total/p) = 10.0
> p=8 chromosomes : makespan   16 Mb, speed-up bound 2.50, max(t_max, total/p) = 16.0
> p=8 2 Mb windows: makespan    6 Mb, speed-up bound 6.67, max(t_max, total/p) =  5.0
> ```
> Per chromosome, the 16 Mb task fixes the makespan from $p = 3$ on: extra workers idle. Windows reach the lower bound $\sum t / p$ whenever 20 tasks divide evenly; at $p = 8$ the granularity shows (20 windows on 8 workers: some do 3, others 2, so 6 Mb instead of 5). Smaller windows would balance better, at the price of more task overhead.

> [!question] Exercise 5 (L3)
> A cohort pipeline has 10 min of serial setup and 60 min of independent work per sample. (a) With 100 samples on 100 nodes, compute the run time and the speed-up over one node. (b) For a single sample whose 60 min could be split perfectly over 100 nodes, compute Amdahl's speed-up. (c) Relate (a) to Gustafson's formula.

> [!success]- Solution
> (a) One node: $10 + 100 \times 60 = 6010$ min; 100 nodes: $10 + 60 = 70$ min; $S = 6010/70 = 85.9$. (b) $f = 60/70$, $S_{100} = 1/(1/7 + 6/700) = 6.6$. (c) In the parallel run the serial fraction is $s = 10/70 = 1/7$, and $s + p(1 - s) = 1/7 + 100 \times 6/7 = 85.9$: Gustafson's scaled speed-up is (a). The same serial 10 minutes cost little when the work grows with the machine (weak scaling) and dominate when it does not (strong scaling), which is why cohorts parallelize across samples first.

## Mastery checklist

- [ ] 1 Recognized: I can define data and task parallelism, speed-up, efficiency and embarrassingly parallel work.
- [ ] 2 Understood: I can derive Amdahl's law and explain why the serial fraction and the largest task bound the speed-up.
- [ ] 3 Practiced: I can parallelize a per-sample or per-region computation with `xargs -P` or a process pool, and compute $S$, $E$ and the apparent serial fraction from measurements.
- [ ] 4 Applied: I have chosen the number of cores and the split of a real pipeline step from a scaling measurement.
- [ ] 5 Explained: I can teach strong versus weak scaling, load balancing bounds, and the shared-resource limits of a multi-core node.

## References

[^amdahl]: [[Amdahl 1967 - Validity of the Single Processor Approach to Achieving Large Scale Computing Capabilities]].
[^gustafson]: [[Gustafson 1988 - Reevaluating Amdahl's Law]].
[^csapp12]: [[Computer Systems - A Programmer's Perspective (Bryant)]], 3rd ed., ch. 12 "Concurrent Programming" (thread-level parallelism).
[^csapp6]: [[Computer Systems - A Programmer's Perspective (Bryant)]], 3rd ed., ch. 6 "The Memory Hierarchy".
[^hpc]: [[HPC Carpentry - Introduction to High-Performance Computing]], "Why use a cluster?" and "Scheduler fundamentals".
[^buffalo]: [[Bioinformatics Data Skills (Buffalo)]], `find` and `xargs`.
