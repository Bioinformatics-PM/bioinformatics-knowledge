---
aliases:
  - Benchmark
  - Performance Benchmarking
  - Scaling Experiment
  - Performance Regression Testing
  - Banc d'essai
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Performance Profiling]]"
  - "[[Big O Notation]]"
  - "[[Logarithm]]"
  - "[[Unit Testing]]"
related:
  - "[[Power Law]]"
  - "[[Least Squares]]"
  - "[[Hash Table]]"
  - "[[Space Complexity]]"
  - "[[Numerical Testing]]"
  - "[[Continuous Integration]]"
  - "[[Bioinformatics Tool Benchmarking]]"
  - "[[Memory Hierarchy]]"
projects:
  - "[[05-sequence-search]]"
  - "[[Bioinformatics Lab]]"
sources:
  - "[[Python Documentation]]"
  - "[[Wilson 2014 - Best Practices for Scientific Computing]]"
  - "[[MIT - The Missing Semester of Your CS Education]]"
---

# Benchmarking

> [!abstract]
> A benchmark measures how long your code takes (and how much memory it uses) on controlled inputs, repeated enough times to separate the code's cost from the machine's noise; plotted against input size on log-log axes, the measurements reveal the empirical exponent of the algorithm, and stored as a baseline they catch performance regressions.

## Definition

**Benchmarking** is the reproducible measurement of the runtime or memory of a piece of code on specified inputs, to compare alternatives, to characterize how the cost grows with input size, or to detect that a change made the code slower. It is the quantitative complement of [[Performance Profiling]]: profiling locates where time goes, a benchmark says how much, for which input size, and compared with what. Optimization comes after correctness, guided by measurement.[^wilson][^missing]

A useful benchmark states five things: the code (function and commit), the input (size, content, how it was generated), the environment (Python and library versions, machine), the protocol (warm-up, repetitions, statistic) and the result with its spread.

## Why it matters

- [[05-sequence-search]] must run from 100 to 1,000,000 sequences. An algorithm that takes 0.8 s on 16,000 reads and scales as $n^2$ needs about 50 minutes on a million (Exercise 5): only a scaling experiment tells you before the real run.
- A refactoring or a new feature can make a pipeline step three times slower without changing any result; tests stay green ([[Unit Testing]]). A stored baseline turns that slowdown into a visible failure.
- Timings on a shared machine (a laptop with a browser open, a cluster node, a CI runner) vary by tens of percent from run to run. Without repetitions and a stated statistic, a "20 % speed-up" may be noise.

## Core (L2)

### A measurement protocol

1. **Check correctness first.** Every alternative must give the same result as the reference on the benchmark input; a fast wrong answer is not a speed-up.
2. **Fix the input.** Generate it from a seed and record how; keep realistic sizes and content (read length, duplicate rate, alphabet).
3. **Warm up.** The first call pays one-off costs: imports, caches, memory allocation. After `re.purge()` clears Python's cache of compiled regular expressions,[^re] the first `re.findall("GAATTC", ...)` took 81 µs and the second under 1 µs, because the pattern is compiled only once. Discard the first runs, or time enough repetitions that they do not matter.
4. **Repeat, and choose the statistic.** `timeit.Timer.autorange` picks a loop count so that one measurement lasts at least 0.2 s, and `repeat` returns one total per repetition. Its documentation advises reporting the minimum: the lowest value bounds how fast the machine can run the snippet, and higher values are typically caused by other processes interfering, not by variability in Python's speed.[^timeit] Report the median and spread as well when comparing runs or machines.
5. **Record the environment** with the numbers (Python version, library versions, CPU, commit).

Two functions that remove duplicate reads, the second with a [[Hash Table]]:

```python
import random
import timeit


def make_reads(n: int, length: int = 100, dup_fraction: float = 0.1, seed: int = 1) -> list[str]:
    """Invented reads: random ACGT strings, a fraction of them duplicated."""
    rng = random.Random(seed)
    unique = ["".join(rng.choices("ACGT", k=length)) for _ in range(n - int(n * dup_fraction))]
    return unique + rng.choices(unique, k=n - len(unique))


def dedup_list(reads: list[str]) -> list[str]:
    seen: list[str] = []
    for r in reads:
        if r not in seen:          # linear scan: O(n) per read
            seen.append(r)
    return seen


def dedup_set(reads: list[str]) -> list[str]:
    seen: set[str] = set()
    out = []
    for r in reads:
        if r not in seen:          # hash lookup: O(1) on average
            seen.add(r)
            out.append(r)
    return out


def measure(f, data, repeat: int = 7) -> list[float]:
    """Seconds per call, one value per repetition."""
    t = timeit.Timer(lambda: f(data))
    number, _ = t.autorange()
    return [x / number for x in t.repeat(repeat=repeat, number=number)]
```

Both return the same 1,800 reads for $n = 2000$. Twenty repetitions of `dedup_set` on 100,000 reads (CPython 3.13, one shared x86-64 machine) gave, in two runs of the same script:

| Run | min | median | max | IQR |
|---|---:|---:|---:|---:|
| 1 | 7.60 ms | 9.16 ms | 11.74 ms | 2.62 ms |
| 2 | 7.40 ms | 11.88 ms | 15.31 ms | 4.65 ms |

The minimum moved by 3 %, the median by 30 %: on a noisy machine the minimum is the stable estimate of the code's cost, and the spread tells you how much to trust a comparison.

### Scaling on log-log axes

If $T(n) \approx c\,n^k$, then $\log T = \log c + k \log n$: on log-log axes the points fall on a line whose **slope is the exponent** ([[Power Law]]). Measure at sizes spaced by a constant factor (doubling or $\times 10$), take the best of 5 repetitions at each, and fit a line by [[Least Squares]] on the logs:

```python
import numpy as np

sizes = [500, 1000, 2000, 4000, 8000, 16000]
times = [0.00071, 0.00286, 0.0206, 0.0580, 0.264, 0.797]   # dedup_list, seconds (table below)
slope, intercept = np.polyfit(np.log10(sizes), np.log10(times), 1)
print(round(slope, 2))   # 2.05
```

![[benchmark-log-log-scaling.svg]]

| $n$ | 500 | 1,000 | 2,000 | 4,000 | 8,000 | 16,000 |
|---|---:|---:|---:|---:|---:|---:|
| `dedup_list` (s) | 0.00071 | 0.00286 | 0.0206 | 0.0580 | 0.264 | 0.797 |

| $n$ | 1,000 | 10,000 | 100,000 | 1,000,000 |
|---|---:|---:|---:|---:|
| `dedup_set` (s) | 0.000035 | 0.00048 | 0.0086 | 0.193 |

The list version has slope 2.05 (1.95 in the other run): the quadratic cost predicted by [[Big O Notation]], since each of $n$ reads scans a list of up to $n$ items. The set version has slope 1.25 (1.29): average $O(1)$ lookups predict 1, and the gap is itself a finding. Big O describes growth for large $n$ under an idealized cost model; real machines add costs that grow with the data, for instance when the working set (900,000 distinct reads of 141 bytes each, about 130 MB, at $n = 10^6$) no longer fits in the processor's caches ([[Memory Hierarchy]]). Use the fitted slope to extrapolate only within, or close to, the measured range.

### Memory

Peak memory is benchmarked the same way, with `tracemalloc` ([[Performance Profiling]]): the peak traced during `dedup_set` was 6.9, 13.9 and 27.8 MB for 100,000, 200,000 and 400,000 reads, slope 1 as expected for a set holding up to $n$ references ([[Space Complexity]]). The reads themselves were allocated before tracing started and are not counted.

## Advanced (L3)

### Tracking regressions

The [[Bioinformatics Lab]] keeps benchmark scripts in `benchmarks/`. To catch regressions, store a baseline with its environment and compare each new measurement with a threshold above the noise:

```python
import json
import platform
import sys
from pathlib import Path


def best_time(f, data, repeat: int = 7) -> float:
    t = timeit.Timer(lambda: f(data))
    number, _ = t.autorange()
    return min(t.repeat(repeat=repeat, number=number)) / number


def check(baseline: float, current: float, threshold: float = 1.25) -> str:
    ratio = current / baseline
    status = "REGRESSION" if ratio > threshold else "ok"
    return f"{status}: {current * 1e3:.2f} ms vs {baseline * 1e3:.2f} ms (x{ratio:.2f})"


data = make_reads(100_000)
record = {"python": sys.version.split()[0], "machine": platform.machine(),
          "benchmark": "dedup 100k reads", "seconds": best_time(dedup_set, data)}
Path("benchmarks").mkdir(exist_ok=True)
Path("benchmarks/baseline.json").write_text(json.dumps(record, indent=1))
```

A later version makes duplicate detection case-insensitive by looking up `r.upper()`. Same results on uppercase reads, and the check (same machine, same job):

```text
ok: 7.87 ms vs 8.37 ms (x0.94)
REGRESSION: 26.89 ms vs 8.37 ms (x3.21)
```

The first line is the unchanged function measured again: 6 % faster than the baseline by chance, well inside the threshold. The second is a real cost, 3.2 times slower; whether to accept it is a design decision, but it is now a decision rather than a surprise. Choices that make such checks trustworthy:

- **Compare within one job.** Absolute timings differ between machines and between CI runs; measure baseline and candidate commits in the same job, or keep a dedicated quiet machine.
- **Set the threshold from the noise.** If repeated minima vary by a few percent, a 25 % threshold rarely fires falsely; tighter thresholds need more repetitions or a quieter machine.
- **Benchmark at realistic sizes.** Below 1,000 reads both deduplication functions take under 3 ms (table), and a 10-fold difference is invisible in a pipeline; the regressions that matter appear at production sizes.
- **Automate the bookkeeping.** Dedicated tools (pytest-benchmark, airspeed velocity) automate storing and comparing results; the protocol stays the one above.

### Comparing tools

Benchmarks of whole programs against each other (aligners, assemblers) add questions of accuracy, parameters and fairness on shared datasets: see [[Bioinformatics Tool Benchmarking]].

## Mathematical representation

Let $t_1, \dots, t_r$ be the repeated times of one configuration. The reported value is $\hat T = \min_i t_i$ (with the median and the interquartile range as spread). For a power-law model $T(n) = c\,n^k$, the measurements $(n_j, \hat T_j)$ give $y_j = \log_{10}\hat T_j$, $x_j = \log_{10} n_j$, and the least-squares slope

$$\hat k = \frac{\sum_j (x_j - \bar x)(y_j - \bar y)}{\sum_j (x_j - \bar x)^2},$$

the empirical exponent. With two sizes, $\hat k = \log(T_2/T_1) / \log(n_2/n_1)$; doubling $n$ multiplies the time by $2^{\hat k}$. A regression check flags a candidate when $\hat T_{\text{new}} / \hat T_{\text{base}} > \tau$ for a threshold $\tau > 1$ set from the observed run-to-run variation.

> [!tip] In plain words
> On axes where each step multiplies by 10, a power law becomes a straight line whose slope is the exponent. This finds the slope that best fits the points: how much $x$ and $y$ move together, divided by how much $x$ moves.

## Computational representation

| Question | Tool | Note |
|---|---|---|
| Time of a small function | `timeit.Timer(...).autorange()` then `.repeat()` | minimum of repetitions[^timeit] |
| Time of a whole run | `time.perf_counter()` around the call | see [[Performance Profiling]] |
| Peak memory | `tracemalloc.get_traced_memory()` | see [[Performance Profiling]] |
| Scaling exponent | `np.polyfit(np.log10(n), np.log10(t), 1)` | sizes spaced by a constant factor |
| Regression | baseline JSON in `benchmarks/`, ratio test | same machine, same job |

## Worked example

> [!example] Predicting a million reads before running it
> 1. Measure `dedup_list` at 500 to 16,000 reads: slope 2.05.
> 2. Measure `dedup_set` at 1,000 to 1,000,000 reads: slope 1.25, 0.19 s at $10^6$ (measured).
> 3. Extrapolate the list version from its largest measurement: $0.797\ \text{s} \times (10^6 / 16{,}000)^2 \approx 3100$ s, about 52 minutes.
> 4. Decision: the set version, 16,000 times faster at that size by this estimate. The extrapolation uses exponent 2 rather than 2.05: over a factor 62.5 in $n$, the difference is $62.5^{0.05} \approx 1.23$, small next to the gap between the two methods.

## Common misconceptions

> [!warning] "Report the mean and standard deviation of the timings"
> Timing noise is one-sided (interference only adds time) and heavy-tailed, so the mean is pulled up by outliers. The minimum estimates the code's cost; the median and spread describe the conditions.[^timeit]

> [!warning] "A Big O class predicts the measured slope"
> It predicts growth under an idealized cost model for large $n$. The hash-based version measured 1.25, not 1, and constant factors decide between algorithms of the same class. Measure at the sizes you will use.

> [!warning] "One run on my laptop is a benchmark"
> Without repetitions, warm-up, a fixed input and a recorded environment, a number cannot be reproduced or compared. Two runs of the same script on the same machine above differed by 30 % in median.

## Exercises

> [!question] Exercise 1 (L2)
> A colleague reports `dedup_set` at "9.16 ms ± 1.1 ms (mean ± sd)" and claims a new version at 8.5 ms is faster. What do you ask for?

> [!success]- Solution
> The minimum (and median) of repetitions for both versions, measured in the same session on the same input; the input definition; the versions and machine. Here the same unchanged function gave minima of 7.40 and 7.60 ms and medians of 9.16 and 11.88 ms in two runs: a 0.7 ms difference in means proves nothing.

> [!question] Exercise 2 (L2)
> From the table, compute the empirical exponent of `dedup_list` between 4,000 and 16,000 reads, and of `dedup_set` between 100,000 and 1,000,000.

> [!success]- Solution
> List: $\log(0.797/0.0580)/\log(4) = \log 13.74 / \log 4 = 1.89$. Set: $\log(0.193/0.0086)/\log 10 = \log_{10} 22.4 = 1.35$. Two-point slopes are noisier than the fit over all sizes (2.05 and 1.25): use all points.

> [!question] Exercise 3 (L2, Python)
> Benchmark k-mer counting with a plain `dict` against `collections.Counter` on a seeded random 1 Mb sequence for $k = 11$, using `measure`; check that both give the same counts before timing.

> [!success]- Solution
> ```python
> from collections import Counter
>
> def count_dict(seq, k=11):
>     counts = {}
>     for i in range(len(seq) - k + 1):
>         kmer = seq[i:i + k]
>         counts[kmer] = counts.get(kmer, 0) + 1
>     return counts
>
> def count_counter(seq, k=11):
>     return Counter(seq[i:i + k] for i in range(len(seq) - k + 1))
>
> seq = "".join(random.Random(2).choices("ACGT", k=1_000_000))
> assert count_dict(seq) == count_counter(seq)
> for f in (count_dict, count_counter):
>     print(f.__name__, f"{min(measure(f, seq, repeat=5)):.3f} s")
> ```
>
> One run (CPython 3.13.18) printed `count_dict 0.447 s` and `count_counter 0.343 s`. Report your minima with your Python version: the ranking can depend on the version and on $k$ (the number of distinct k-mers changes the dictionary size), which is the point of measuring rather than guessing.

> [!question] Exercise 4 (L3)
> Your regression check fires at $\tau = 1.10$ about once a week on unchanged code. Give two fixes, and say what each costs.

> [!success]- Solution
> Raise $\tau$ (for instance to 1.25): fewer false alarms, but slowdowns of 10 to 25 % pass unnoticed. Or reduce the noise: more repetitions, measuring baseline and candidate in the same job, a dedicated runner: more CI time or infrastructure. The threshold must sit above the run-to-run variation of the minimum, which you measure first.

> [!question] Exercise 5 (L3)
> [[05-sequence-search]] must handle $10^6$ sequences. Using the table, estimate the time of `dedup_list` at $10^6$ and the size at which it would take one hour. Why is the estimate uncertain?

> [!success]- Solution
> $0.797 \times (10^6/16{,}000)^2 \approx 3.1 \times 10^3$ s, about 52 min. One hour (3,600 s): $n = 16{,}000 \sqrt{3600/0.797} \approx 1.08 \times 10^6$. Uncertain because it extrapolates 60-fold beyond the measured range: the exponent (1.95 to 2.05 between runs) and memory effects at large $n$ may change, so measure at least one larger size before relying on it.

## Mastery checklist

- [ ] 1 Recognized: I can say what a benchmark measures and how it differs from profiling.
- [ ] 2 Understood: I can explain warm-up, repetitions, why the minimum is reported, and why a log-log slope estimates the exponent.
- [ ] 3 Practiced: I can benchmark two implementations reproducibly with `timeit` and `tracemalloc` and fit a scaling exponent.
- [ ] 4 Applied: [[05-sequence-search]] has a `benchmarks/` folder with scaling runs from 100 to $10^6$ sequences and a regression check against a stored baseline.
- [ ] 5 Explained: I can teach how noise, caches and input choice distort benchmarks, and how to set a regression threshold.

## References

[^wilson]: [[Wilson 2014 - Best Practices for Scientific Computing]], "Optimize software only after it works correctly": use a profiler to identify bottlenecks.
[^missing]: [[MIT - The Missing Semester of Your CS Education]], 2026 lecture "Debugging and Profiling": finding bottlenecks by measurement.
[^timeit]: [[Python Documentation]], 3.13, Library Reference, `timeit`: `Timer.autorange` (loop counts 1, 2, 5, 10, 20, 50, ... until a measurement takes at least 0.2 s) and `Timer.repeat`, whose note advises using the minimum of the result rather than mean and standard deviation.
[^re]: [[Python Documentation]], 3.13, Library Reference, `re`: compiled versions of recent patterns are cached; `re.purge()` clears the caches.
