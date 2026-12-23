---
aliases:
  - Profiling
  - Profiler
  - cProfile
  - Code Profiling
  - Profilage de code
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Vectorization]]"
  - "[[Big O Notation]]"
  - "[[Python Object Model]]"
related:
  - "[[Benchmarking]]"
  - "[[Memory Hierarchy]]"
  - "[[Parallel Computing]]"
  - "[[Array Memory Layout]]"
  - "[[Just-In-Time Compilation]]"
  - "[[Out-of-Core Computation]]"
  - "[[Hash Table]]"
projects:
  - "[[07-evolution-simulator]]"
sources:
  - "[[Python Documentation]]"
  - "[[MIT - The Missing Semester of Your CS Education]]"
---

# Performance Profiling

> [!abstract]
> Before making code faster, measure where its time and memory actually go: time whole runs with a clock or `timeit`, rank functions with a profiler (cProfile), drill into lines (line_profiler) or into a running process (py-spy), and record peak memory (tracemalloc); then change one thing and measure again.

## Definition

**Profiling** is measuring how a program's run time (or memory) is distributed over its parts during a representative execution, in order to find the **hot spots** that dominate it; debugging and profiling are taught together as the tools for finding bugs and bottlenecks.[^missing] Two kinds of profiler exist. A **deterministic** (tracing) profiler, such as Python's `cProfile`, monitors every function call, return and exception event and times the intervals between them; a **statistical** (sampling) profiler samples where the program is at regular moments and deduces where time is spent, with less overhead but only relative indications.[^profile] Profiling answers "where?"; [[Benchmarking]] answers "which alternative is faster, and by how much?"

## Why it matters

- **Intuition is a poor profiler.** In the pipeline below, the reads are simulated, reverse-complemented, scanned for GC content and split into k-mers; one line out of twenty takes 90 % of the time, and it is not a loop anyone would flag on reading.
- **Speed-ups are bounded by the hot spot.** Rewriting a function that takes 3 % of the run can save at most 3 % (Advanced). Profiling decides where [[Vectorization]], a better data structure or [[Just-In-Time Compilation]] is worth the effort.
- **Memory decides what runs at all.** A one-hot encoded read set, a dense copy of a single-cell count matrix or an intermediate array of a vectorized expression can exceed RAM; peak memory, not final memory, is the number that matters ([[Out-of-Core Computation]]).
- **Simulations run millions of steps.** In [[07-evolution-simulator]], a per-generation cost of 10 ms or 1 ms is the difference between hours and minutes for a parameter sweep.

## Core (L2)

### The measurement loop

```mermaid
flowchart LR
    A[Representative input<br/>and correct output] --> B[Time the whole run]
    B --> C[Profile: which functions?]
    C --> D[Drill down: which lines?]
    D --> E[Change one thing]
    E --> F{Same output?<br/>Faster?}
    F -- no --> E
    F -- yes --> B
```

Keep a reference output and check it after every change: a faster wrong answer is a regression ([[Unit Testing]]).

### Clocks and `timeit`

`time.perf_counter()` is a monotonic, high-resolution clock that includes time spent sleeping; `time.process_time()` counts only the CPU time of the process.[^time] A large gap between the two means the program waits (disk, network, other processes), and no CPU optimization will help:

```python
import time

t0, c0 = time.perf_counter(), time.process_time()
time.sleep(0.2)                      # stands in for waiting on disk or network
sum(range(3_000_000))
print(f"wall {time.perf_counter() - t0:.3f} s, cpu {time.process_time() - c0:.3f} s")
print(time.get_clock_info("perf_counter"))
```

```text
wall 0.236 s, cpu 0.036 s
namespace(implementation='clock_gettime(CLOCK_MONOTONIC)', monotonic=True, adjustable=False, resolution=1e-09)
```

For short snippets, `timeit` repeats the statement and reports the minimum of several repeats, as introduced in [[Vectorization]]. It uses `perf_counter` and turns garbage collection off during timing by default, which makes timings comparable but hides GC cost when the code allocates many objects.[^timeit]

### cProfile: which functions

The toy pipeline (Python 3.13, invented reads; outputs below are from this machine), saved as a module so that the profilers below can report file names and line numbers (line 1 is `import random`):

```python
# Save the toy pipeline as a module, pipeline_demo.py, so that profilers can name its file and lines.
import importlib, os, sys

PIPELINE_SOURCE = '''import random

COMPLEMENT = str.maketrans("ACGT", "TGCA")


def simulate_reads(n: int, length: int, seed: int = 1) -> list[str]:
    """Invented reads: uniform random bases."""
    rng = random.Random(seed)
    return ["".join(rng.choices("ACGT", k=length)) for _ in range(n)]


def gc_content(seq: str) -> float:
    return sum(base in "GC" for base in seq) / len(seq)


def distinct_kmers(reads: list[str], k: int) -> list[str]:
    seen = []
    for read in reads:
        for i in range(len(read) - k + 1):
            kmer = read[i:i + k]
            if kmer not in seen:
                seen.append(kmer)
    return seen


def pipeline(reads: list[str], k: int = 5) -> tuple[float, int]:
    gcs = [gc_content(r) for r in reads]
    rc = [r.translate(COMPLEMENT)[::-1] for r in reads]
    kmers = distinct_kmers(reads + rc, k)
    return sum(gcs) / len(gcs), len(kmers)
'''

with open("pipeline_demo.py", "w") as fh:
    fh.write(PIPELINE_SOURCE)
sys.path.insert(0, os.getcwd())          # make the new file importable from here
importlib.invalidate_caches()
```

```python
import cProfile, pstats, timeit, time, tracemalloc
import numpy as np
from pipeline_demo import simulate_reads, distinct_kmers, pipeline

reads = simulate_reads(500, 100)
prof = cProfile.Profile()
prof.enable()
result = pipeline(reads)
prof.disable()
print(result)
stats = pstats.Stats(prof).strip_dirs().sort_stats("tottime")
stats.print_stats(6)
```

```text
(0.49666000000000005, 1024)
         54530 function calls in 0.400 seconds

   Ordered by: internal time
   List reduced from 9 to 6 due to restriction <6>

   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        1    0.387    0.387    0.388    0.388 pipeline_demo.py:16(distinct_kmers)
      501    0.006    0.000    0.011    0.000 {built-in method builtins.sum}
    50500    0.005    0.000    0.005    0.000 pipeline_demo.py:13(<genexpr>)
        1    0.000    0.000    0.400    0.400 pipeline_demo.py:26(pipeline)
      500    0.000    0.000    0.012    0.000 pipeline_demo.py:12(gc_content)
     1502    0.000    0.000    0.000    0.000 {built-in method builtins.len}
```

`tottime` is the time spent in the function itself, excluding sub-calls; `cumtime` includes everything it called.[^profile] Sort by `tottime` to find where work is done, by `cumtime` to find which high-level step to look at. From the shell, `python -m cProfile -s cumtime script.py` does the same for a whole script, and `-o file` saves the data for `pstats`.[^profile] Here `distinct_kmers` holds 97 % of the time, but cProfile cannot say which of its lines: membership tests and slicing are not function calls.

### line_profiler: which lines

line_profiler (a third-party package) times every line of the functions decorated with `@profile`, run through its `kernprof` script:

```text
$ kernprof -l -v -u 1e-3 kmers_lp.py
Timer unit: 0.001 s

Total time: 0.298962 s
File: kmers_lp.py
Function: distinct_kmers at line 4

Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
     4                                           @profile
     5                                           def distinct_kmers(reads, k):
     6         1          0.0      0.0      0.0      seen = []
     7       501          0.2      0.0      0.1      for read in reads:
     8     48500         14.9      0.0      5.0          for i in range(len(read) - k + 1):
     9     48000         15.4      0.0      5.1              kmer = read[i:i + k]
    10     48000        268.0      0.0     89.7              if kmer not in seen:
    11      1024          0.4      0.0      0.1                  seen.append(kmer)
    12         1          0.0      0.0      0.0      return seen
```

(`kmers_lp.py` is `distinct_kmers` with the decorator, called on the same 500 reads.) `kmer not in seen` scans a list of up to $4^5 = 1024$ k-mers for each of the 48,000 k-mers: a linear search hidden in one innocent line. A set makes it an average $O(1)$ lookup ([[Hash Table]]). Line-level timing costs much more than function-level timing: the same call took 0.30 s here against 0.19 s unprofiled.

### py-spy: a running process

py-spy (third-party, sampling) attaches to a process by its PID, with no change to the code and no restart, which is what you need when a long pipeline step is already running slowly:

```text
$ python3 long_run.py &          # pipeline() on 5,000 reads
$ py-spy dump --pid $!
Process 12363: python3 long_run.py
Python v3.13.18 (/usr/local/bin/python3.13)

Thread 12363 (active+gil)
    distinct_kmers (pipeline_demo.py:21)
    pipeline (pipeline_demo.py:29)
    <module> (long_run.py:4)
```

Line 21 is again `if kmer not in seen`. `py-spy record -o profile.svg -- python3 script.py` collects samples over a whole run and draws a flame graph (one bar per function, width proportional to the number of samples in which it was on the stack).

### Memory: tracemalloc

`tracemalloc` traces the memory blocks allocated by Python; `get_traced_memory()` returns the current and peak traced sizes, `take_snapshot().statistics("lineno")` ranks source lines by allocated memory, and `Snapshot.compare_to` shows what grew between two points.[^tracemalloc] One-hot encoding 10,000 invented reads of 150 bp:

```python
def one_hot(reads, dtype):
    codes = np.frombuffer("".join(reads).encode(), dtype=np.uint8)
    lut = np.zeros(256, dtype=np.int64)
    lut[np.frombuffer(b"ACGT", dtype=np.uint8)] = np.arange(4)
    idx = lut[codes]
    return np.eye(4, dtype=dtype)[idx].reshape(len(reads), -1, 4)

big = simulate_reads(10_000, 150)
for dtype in (np.float64, np.uint8):
    tracemalloc.start()
    x = one_hot(big, dtype)
    current, peak = tracemalloc.get_traced_memory()
    tracemalloc.stop()
    print(dtype.__name__, x.shape, f"array {x.nbytes / 1e6:.1f} MB, current {current / 1e6:.1f} MB, peak {peak / 1e6:.1f} MB")
    del x
```

```text
float64 (10000, 150, 4) array 48.0 MB, current 48.0 MB, peak 61.5 MB
uint8 (10000, 150, 4) array 6.0 MB, current 6.0 MB, peak 19.5 MB
```

Choosing `uint8` divides the result by 8, but the peak only by 3: the temporary `idx` array (1.5 million `int64` indices, 12 MB) and the `codes` buffer (1.5 MB) exist while the result is built. NumPy buffers are traced here (current equals `x.nbytes`); memory allocated outside Python's allocators, by some C libraries, is not.

## Advanced (L3)

**Bound the gain before optimizing.** If a part takes a fraction $p$ of the run and is made $s$ times faster, the whole run speeds up by

$$S = \frac{1}{(1 - p) + p/s} \le \frac{1}{1 - p}.$$

> [!tip] In plain words
> The untouched part still takes its full time, and only the other part shrinks. If 80 % of the run becomes 4 times faster, the new time is $0.2 + 0.2 = 0.4$ of the old: 2.5 times faster. Even with an infinite $s$, the limit is 5.

With $p = 0.387/0.400$ and $s = 186.79/3.47$ (measured in the Worked example), $S \approx 19.8$; the measured pipeline speed-up is 26.2, larger because cProfile inflated the call-heavy rest of the pipeline (50,500 generator calls in `gc_content`). Profilers add overhead to Python-level calls but not to C functions, so they distort ratios between Python and C code: use them to locate, and `timeit` or clocks to quantify.[^profile] The same bound governs parallel speed-ups ([[Parallel Computing]]).

**Profile at more than one size.** A profile is taken at one input size; complexity shows only when the size changes ([[Big O Notation]]). A doubling test on a list-based deduplication of read identifiers:

```python
def unique_ids(ids):
    out = []
    for x in ids:
        if x not in out:
            out.append(x)
    return out
prev = None
for n in (2000, 4000, 8000):
    ids = [f"read{i}" for i in range(n)]
    t = min(timeit.repeat(lambda: unique_ids(ids), number=1, repeat=3))
    print(n, f"{t * 1e3:7.1f} ms", "" if prev is None else f"x{t / prev:.1f}")
    prev = t
```

```text
2000    12.3 ms 
4000    51.3 ms x4.2
8000   226.2 ms x4.4
```

A ratio near 4 per doubling is $O(n^2)$: on 10 million reads this function never finishes, whatever its constant. A ratio near 2 is linear, near 1 means time is dominated by fixed costs (start-up, imports, I/O).

**Sampling has statistical error.** If a function is on the stack with probability $p$ at each sample, its estimated share from $n$ samples is a binomial proportion with standard error $\sqrt{p(1-p)/n}$: about 0.024 for $p = 0.2$ and $n = 289$. Short runs give noisy flame graphs; raise the sampling rate or run longer.

**Profile what will run in production.** Multithreaded BLAS calls ([[Numerical Linear Algebra]]), file-system caching and cache effects ([[Memory Hierarchy]], [[Array Memory Layout]]) make a laptop profile on a toy file differ from a cluster run on a real one. Profile on realistic input sizes, with the same library versions and thread settings.

## Mathematical representation

For a run of total time $T$ and functions $f$ with call graph $G$:

- **Exclusive time** $t_{\text{self}}(f)$: time with $f$ at the top of the stack (`tottime`). $\sum_f t_{\text{self}}(f) = T$ up to profiler overhead.
- **Inclusive time** $t_{\text{cum}}(f)$: time with $f$ anywhere on the stack (`cumtime`); $t_{\text{cum}}(f) = t_{\text{self}}(f) + \sum$ of the inclusive times of its callees (for non-recursive calls).
- **Sampling estimate**: with $n$ samples, $k_f$ of which contain $f$, $\hat p_f = k_f / n$ estimates $t_{\text{cum}}(f)/T$, with standard error $\sqrt{\hat p_f(1 - \hat p_f)/n}$.
- **Gain bound**: $S(p, s) = 1/((1 - p) + p/s)$, increasing in $p$ and $s$, limited by $1/(1-p)$.
- **Doubling test**: if $T(n) \approx c\,n^a$, then $a \approx \log_2\!\big(T(2n)/T(n)\big)$.

## Computational representation

| Question | Tool | Granularity | Overhead | How |
|---|---|---|---|---|
| How long does the whole run take? | `time.perf_counter`, shell `time` | whole run | none | difference of two clock reads |
| Is it waiting or computing? | `time.process_time` vs `perf_counter` | whole run | none | CPU time versus wall time[^time] |
| Which of two snippets is faster? | `timeit` | statement | none | minimum of repeats[^timeit] |
| Which functions dominate? | `cProfile` + `pstats` | function | moderate, uneven | `python -m cProfile -s tottime`[^profile] |
| Which lines dominate? | line_profiler (`kernprof`) | line | high | `@profile`, `kernprof -l -v` |
| What is a running job doing? | py-spy | function and line, sampled | low | `py-spy dump`, `top`, `record` |
| What is the peak memory, and where is it allocated? | `tracemalloc` | allocation site | moderate | `get_traced_memory`, snapshots[^tracemalloc] |

## Worked example

> [!example] Fixing the hot spot, then measuring again
> 1. **Locate**: cProfile puts 97 % of the time in `distinct_kmers`; line_profiler puts 90 % of that on `if kmer not in seen`.
> 2. **Hypothesis**: list membership is a linear scan, so each of the 48,000 tests compares against up to 1,024 strings. A set lookup is constant time on average.
> 3. **Change one thing, check the output**:
>
> ```python
> def distinct_kmers_set(reads, k):
>     seen = set()
>     for read in reads:
>         for i in range(len(read) - k + 1):
>             seen.add(read[i:i + k])
>     return seen
>
> print("same result:", set(distinct_kmers(reads, 5)) == distinct_kmers_set(reads, 5))
> for f in (distinct_kmers, distinct_kmers_set):
>     t = min(timeit.repeat(lambda: f(reads, 5), number=3, repeat=5)) / 3
>     print(f"{f.__name__:20s} {t * 1e3:8.2f} ms")
> ```
>
> ```text
> same result: True
> distinct_kmers         186.79 ms
> distinct_kmers_set       3.47 ms
> ```
>
> 4. **Measure the whole again**: swapping the function into the pipeline takes it from 377.4 ms to 14.4 ms (×26.2). The order of k-mers is no longer the order of first appearance; check that nothing downstream relied on it.
> 5. **Re-profile before the next change**: `gc_content` (5.2 ms by `timeit`, Exercise 3) is now about a third of the 14.4 ms, a candidate for [[Vectorization]] if the pipeline is still too slow, and only then.

## Common misconceptions

> [!warning] "The profiler's times are the program's times"
> Profiling changes what it measures: line_profiler made `distinct_kmers` 60 % slower, and cProfile charges every Python call but not C functions, so a call-heavy pure-Python function looks relatively worse than it is.[^profile] Use profiles for ranking and locating; quantify with clocks or `timeit`.

> [!warning] "Optimize the function with the largest cumulative time"
> `pipeline` and `<module>` always have the largest `cumtime`: they contain everything. Work is done where `tottime` (or the self time of a flame-graph bar) is large; cumulative time tells you which branch of the call tree to open.

> [!warning] "Fast on the test file means fast on the real data"
> A profile at one size hides complexity. The list-based deduplication takes 12 ms on 2,000 identifiers and grows four-fold per doubling. Profile at two or three sizes before extrapolating.

> [!warning] "Memory is the size of the result"
> The `uint8` one-hot array is 6 MB but the computation peaked at 19.5 MB. Out-of-memory crashes happen at the peak, which temporaries dominate; measure it with `tracemalloc` or by watching the process.

## Exercises

> [!question] Exercise 1 (L2)
> In a cProfile table, function `parse_record` has `ncalls` 2,000,000, `tottime` 9.1 s, `cumtime` 31.0 s, and the run lasts 40 s. What does each number tell you, and where would you look next?

> [!success]- Solution
> It is called once per record (2 million times). 9.1 s are spent in its own code, 31.0 − 9.1 = 21.9 s in functions it calls. It is part of 31/40 = 78 % of the run, but most of that is in callees: sort the profile by `tottime` restricted to its callees (`stats.print_callees("parse_record")`) or run line_profiler on it. With 2 million calls, part of the 9.1 s is call overhead itself; batching records (reading many lines at once, vectorizing the parsing) can matter more than speeding up any single line.

> [!question] Exercise 2 (L2)
> A step that runs for 10 minutes uses 9 minutes of wall time and 1 minute of CPU time. Would rewriting its inner loop in NumPy help? What would you measure next?

> [!success]- Solution
> No: the process computes only 10 % of the time and waits the rest (I/O, network, a lock, another process). The upper bound on the gain from making all computation infinitely fast is $1/(1 - 0.1) \approx 1.11$. Measure what it waits for: file sizes and read throughput, compression (reading a gzip file is CPU, reading from a network file system is waiting), or a `py-spy dump` during the run to see the blocking call.

> [!question] Exercise 3 (L2, Python)
> Profile `gc_content` from `pipeline_demo.py` on the 500 reads, then write a version based on `str.count` and one based on a NumPy `uint8` view of the joined reads. Check that the three agree to `1e-12` and compare their times with `timeit`.

> [!success]- Solution
> ```python
> import timeit
> import numpy as np
> from pipeline_demo import simulate_reads, gc_content
>
> reads = simulate_reads(500, 100)
> def gc_count(seq):
>     return (seq.count("G") + seq.count("C")) / len(seq)
> def gc_numpy(reads):
>     a = np.frombuffer("".join(reads).encode(), dtype=np.uint8).reshape(len(reads), -1)
>     return ((a == ord("G")) | (a == ord("C"))).mean(axis=1)
> ref = np.array([gc_content(r) for r in reads])
> print(np.allclose(ref, [gc_count(r) for r in reads], rtol=0, atol=1e-12),
>       np.allclose(ref, gc_numpy(reads), rtol=0, atol=1e-12))
> for name, f in [("genexpr", lambda: [gc_content(r) for r in reads]),
>                 ("str.count", lambda: [gc_count(r) for r in reads]),
>                 ("numpy", lambda: gc_numpy(reads))]:
>     print(f"{name:10s} {min(timeit.repeat(f, number=20, repeat=5)) / 20 * 1e3:.3f} ms")
> ```
>
> ```text
> True True
> genexpr    5.206 ms
> str.count  0.552 ms
> numpy      0.057 ms
> ```
>
> `str.count` already moves the per-base loop into C (×9); NumPy also removes the per-read Python loop (×90), even though it pays for joining and copying all reads. With reads of unequal length the `reshape` fails and the NumPy version needs offsets ([[Vectorization]]): the best version depends on the data layout you have, which is why you measure each candidate on your own data.

> [!question] Exercise 4 (L3, Python)
> Use `tracemalloc` to compare the peak memory of `sum([len(r) for r in reads])` and `sum(len(r) for r in reads)` on 1,000,000 short invented strings. Explain the difference, and say when it matters in a FASTQ parser.

> [!success]- Solution
> ```python
> import tracemalloc
> reads = ["ACGT" * 25] * 1_000_000          # invented: one string object, repeated
> for label, f in [("list", lambda: sum([len(r) for r in reads])),
>                  ("generator", lambda: sum(len(r) for r in reads))]:
>     tracemalloc.start()
>     total = f()
>     peak = tracemalloc.get_traced_memory()[1]
>     tracemalloc.stop()
>     print(f"{label:9s} total={total} peak={peak / 1e6:.2f} MB")
> ```
>
> ```text
> list      total=100000000 peak=8.45 MB
> generator total=100000000 peak=0.00 MB
> ```
>
> The list comprehension materializes a million references (8 bytes each, plus list growth) before summing; the generator holds one value at a time ([[Iterator]]). For a parser, yielding one record at a time instead of returning a list keeps memory constant whatever the file size; the list version scales with the number of reads.

## Mastery checklist

- [ ] 1 Recognized: I can say what a profiler measures and name a deterministic and a sampling profiler for Python.
- [ ] 2 Understood: I can explain `tottime` versus `cumtime`, wall versus CPU time, profiler overhead, and why peak memory differs from final memory.
- [ ] 3 Practiced: I can profile a script with cProfile, drill into a function with line_profiler, attach py-spy to a running process and measure peak memory with `tracemalloc`.
- [ ] 4 Applied: I profiled a step of [[07-evolution-simulator]] (or another Lab project) on realistic input, fixed its hot spot, checked the output and reported the measured speed-up.
- [ ] 5 Explained: I can teach the measurement loop, bound a speed-up before optimizing, detect super-linear complexity with a doubling test, and say when a profile misleads.

## References

[^profile]: [[Python Documentation]], 3.13, Library Reference, "The Python Profilers" (`cProfile`, `profile`, `pstats`): deterministic versus statistical profiling, the `ncalls`, `tottime` and `cumtime` columns, the command-line options `-o` and `-s`, and the note that profilers add overhead to Python code but not to C-level functions and are not meant for benchmarking.
[^timeit]: [[Python Documentation]], 3.13, Library Reference, `timeit`: `repeat` and the minimum of repeated timings, the default timer `time.perf_counter()`, and garbage collection turned off during timing by default.
[^time]: [[Python Documentation]], 3.13, Library Reference, `time`: `perf_counter` (highest-resolution clock, includes time elapsed during sleep), `process_time` (system and user CPU time of the process, excludes sleep), `get_clock_info`.
[^tracemalloc]: [[Python Documentation]], 3.13, Library Reference, `tracemalloc`: tracing of memory blocks allocated by Python, `get_traced_memory` (current and peak size), `take_snapshot`, `Snapshot.statistics` and `Snapshot.compare_to`.
[^missing]: [[MIT - The Missing Semester of Your CS Education]], lecture "Debugging and Profiling": tools for finding bugs and bottlenecks.
