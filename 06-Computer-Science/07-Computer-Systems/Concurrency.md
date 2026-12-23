---
aliases:
  - Thread
  - Multithreading
  - Multiprocessing
  - Race Condition
  - Lock
  - Mutex
  - Deadlock
  - Global Interpreter Lock
  - GIL
  - Concurrence
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Process (Computing)]]"
  - "[[Virtual Memory]]"
  - "[[Python Programming]]"
related:
  - "[[Parallel Computing]]"
  - "[[Python Object Model]]"
  - "[[Memory Hierarchy]]"
  - "[[Workflow Management System]]"
  - "[[Job Scheduler]]"
  - "[[Database Transaction]]"
  - "[[File Input and Output]]"
  - "[[Performance Profiling]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Computer Systems - A Programmer's Perspective (Bryant)]]"
  - "[[Python Documentation]]"
  - "[[Linux man-pages]]"
---

# Concurrency

> [!abstract]
> A program is concurrent when several flows of control are in progress at once, as processes (separate memory) or threads (shared memory); shared state then needs locks or, better, no sharing at all, and in CPython the global interpreter lock decides whether threads can use several cores.

## Definition

A **concurrent program** has several logical flows of control whose executions overlap in time; it is **parallel** when those flows run at the same moment on different cores.[^csapp12] The operating system offers two kinds of flow. A **process** has its own virtual address space ([[Process (Computing)]], [[Virtual Memory]]). A **thread** runs inside a process: it has its own stack, registers and program counter, but shares the process's entire address space (code, global data, heap, shared libraries, open files) with the other threads of that process.[^csapp12] A **race** occurs when the correctness of a program depends on one flow reaching a point before another; a **deadlock** occurs when a set of flows are blocked, each waiting for an event that only another blocked flow could cause.[^csapp12]

## Why it matters

- **Choosing threads or processes in Python.** Downloading 200 FASTQ files, running external aligners through `subprocess`, parsing records in pure Python and hashing large files behave differently under the global interpreter lock; the right pool gives a 3-fold speed-up on 4 cores, the wrong one none (measured below).
- **Silent wrong answers.** A race does not crash: it loses counts, interleaves lines of an output file or computes a step twice. Pipelines run many steps at once ([[Workflow Management System]]), so two steps writing the same file is a real hazard.
- **Workers and memory.** Process pools duplicate data or share it copy-on-write; reading Python objects in workers silently copies them ([[Virtual Memory]]).
- **Foundation for scaling.** [[Parallel Computing]] builds on these mechanisms to split work across cores and nodes.

## Core (L2)

### Processes and threads

| | Processes | Threads (one process) |
|---|---|---|
| Memory | separate address spaces; data passed by messages, pipes, files or explicit shared memory | one shared address space: any thread can read and write any object |
| Cost | more expensive to create and to switch between[^csapp12] | cheaper |
| Failure | a crash ends one process | a crash ends all threads |
| CPython | one interpreter and one GIL per process | one GIL for all threads |
| Python API | `multiprocessing`, `ProcessPoolExecutor`, `subprocess` | `threading`, `ThreadPoolExecutor` |

Measured on the 4-vCPU machine used for this note (Python 3.13.18), dispatching 20,000 trivial tasks cost 8 µs per task in a thread pool and 80 µs in a process pool, where each task and its result are pickled and sent between processes; batching tasks with `chunksize=500` brought the process pool to 1.0 µs per task (Worked example).

### The global interpreter lock

In CPython, the **global interpreter lock** (GIL) lets only one thread execute Python bytecode at a time. Extension modules can release it during long computations (compression, hashing), and it is always released during I/O.[^pyglossary] The threading documentation therefore recommends `multiprocessing` or `ProcessPoolExecutor` to use several cores for computation, and threads for running several I/O-bound tasks simultaneously.[^pythreading] `multiprocessing` side-steps the GIL by using subprocesses instead of threads.[^pymp] `hashlib` releases the GIL while hashing data larger than 2047 bytes.[^pyhashlib] Measured (best of 3 runs; the machine was shared with other jobs):

| Workload (4 equal pieces) | Serial | 4 threads | 4 processes |
|---|---:|---:|---:|
| GC count, pure-Python loop over 4 × 5 Mb (toy sequences) | 0.90 s | 0.93 s | 0.34 s |
| SHA-256 of 4 × 200 MB | 0.68 s | 0.23 s | |

Threads gave nothing on pure-Python work and a 3-fold speed-up on hashing, exactly as the GIL predicts. Python 3.13 adds an experimental free-threaded build in which the GIL can be disabled (PEP 703); `sys._is_gil_enabled()` reports `True` on the standard build used here.[^pywhatsnew]

**Rule of thumb.** Waiting (network, disk, `subprocess.run` of an external tool) or C code that releases the GIL (NumPy on large arrays, `zlib`, `hashlib`): threads. Python-level computation: processes, in batches large enough to amortize the dispatch cost.

### Race conditions

```mermaid
sequenceDiagram
    participant A as thread A
    participant M as shared count
    participant B as thread B
    A->>M: read count (5)
    B->>M: read count (5)
    A->>M: write 5 + 1
    B->>M: write 5 + 1
    Note over M: count = 6, one increment lost
```

A **read-modify-write** on shared data is a critical section: if another flow runs between the read and the write, an update is lost. In the code below, four threads each add 1 ten thousand times, with a `time.sleep(0)` between read and write standing for any I/O (a log line, a file write), which releases the GIL. Without a lock the total was 10,000 instead of 40,000; with a `threading.Lock` around the critical section, 40,000. The same happens across processes: `multiprocessing.Value` lives in shared memory, and the documentation warns that `+=` on it is a read and a write, not atomic, and must be wrapped in `with counter.get_lock():`.[^pymp] Four processes doing 100,000 unlocked increments each ended at 171,373 instead of 400,000.

A tight `total += 1` loop in four threads gave the right answer in every run tried on this CPython 3.13 build: the GIL switches threads only at certain points of the bytecode, so this race is rare, not absent. Passing tests prove nothing about a race; the free-threaded build will expose such code.

**Avoiding races, in order of preference:**

1. **Do not share.** Give each worker its own input and let it return its result; combine results in one place (Exercise 4). This is also the fastest option: no lock, no contention.
2. **Pass messages.** `queue.Queue` is a multi-producer, multi-consumer queue designed for exchanging data safely between threads.[^pyqueue]
3. **Lock the critical section**, and keep it short: a lock serializes whatever it protects.
4. **Make file outputs atomic.** Each worker writes a temporary file and renames it with `os.replace`, an atomic operation on POSIX; `open(path, "x")` creates a file only if it does not exist yet, so "check, then create" cannot race.[^pyos]

### Deadlock

Two threads take two locks in opposite orders: T1 holds `a` and waits for `b`, T2 holds `b` and waits for `a`. With a plain `acquire()` both wait forever; in the demonstration, timeouts make the deadlock visible (T1 gives up after 1 s and releases `a`, then T2 finishes). The classic prevention is a global lock order: if every thread that holds two locks acquired them in the same order, no cycle of waiting can form.[^csapp12]

## Advanced (L3)

**`fork` in a threaded process.** On Linux the child of `fork` contains a single thread, the one that called `fork`, but a copy of the whole address space, including the state of every mutex.[^fork] A lock held by another thread at the moment of the fork stays locked forever in the child. Since Python 3.12, `os.fork()` raises a `DeprecationWarning` when it detects several threads (Exercise 6).[^pyos] `multiprocessing` offers the start methods `fork`, `spawn` (a fresh interpreter) and `forkserver`; `fork` is the default on Linux in Python 3.13, and Python 3.14 changes the POSIX default (macOS excepted) to `forkserver`.[^pymp] Code that relies on workers inheriting module-level data by `fork` (as in [[Parallel Computing]]) must say so with `mp.get_context("fork")` or pass the data explicitly.

**Event loops.** `asyncio` runs many I/O-bound tasks concurrently in one thread with `async`/`await`; it suits clients that keep hundreds of network requests in flight (fetching from a sequence archive, querying a web API).[^pyasyncio] It does not use more cores.

**Free-threaded Python.** With the GIL disabled, Python threads can run bytecode in parallel; the price is that every data structure shared between threads must be thread-safe, and C extensions must be built for it.[^pywhatsnew] For CPU-bound bioinformatics code today, processes or compiled libraries remain the default.

## Mathematical representation

Model each thread as a sequence of atomic steps and an execution as an **interleaving** that preserves each thread's order. Two threads with $m$ and $n$ steps have

$$\binom{m + n}{m}$$

interleavings. For two unlocked increments, thread A performs $r_A, w_A$ (read, write) and thread B performs $r_B, w_B$: $\binom{4}{2} = 6$ interleavings. The result is correct (2) only if one thread's read follows the other's write, that is for $r_A w_A r_B w_B$ and $r_B w_B r_A w_A$; the four others give 1. A lock makes $(r, w)$ a single atomic step, leaving $\binom{2}{1} = 2$ interleavings, both correct. Testing samples a few interleavings out of a number that grows exponentially with program length, which is why races escape tests.

> [!tip] In plain words
> Shuffle two decks together without changing the order inside either one: choose which of the $m + n$ places go to the first deck, and the rest is forced. With 10 steps each, there are already 184,756 possibilities.

## Computational representation

Threads versus processes under the GIL:

```python
import hashlib, multiprocessing as mp, os, random, sys, threading, time
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor

def gc_count(seq):                          # pure-Python loop: holds the GIL while it runs
    n = 0
    for c in seq:
        if c == "G" or c == "C": n += 1
    return n

def sha(blob):                              # hashlib releases the GIL while hashing large buffers
    return hashlib.sha256(blob).hexdigest()

if __name__ == "__main__":
    print(sys.version.split()[0], "| GIL enabled:", sys._is_gil_enabled(), "| CPUs:", os.cpu_count(),
          "| start method:", mp.get_start_method())
    random.seed(0)
    seqs = ["".join(random.choices("ACGT", k=5_000_000)) for _ in range(4)]     # toy sequences
    blobs = [random.randbytes(200_000_000) for _ in range(4)]
    with ThreadPoolExecutor(4) as tpool, ProcessPoolExecutor(4) as ppool:
        list(ppool.map(abs, range(4)))      # start the worker processes before timing
        cases = {"GC count, serial": lambda: [gc_count(s) for s in seqs],
                 "GC count, 4 threads": lambda: list(tpool.map(gc_count, seqs)),
                 "GC count, 4 processes": lambda: list(ppool.map(gc_count, seqs)),
                 "SHA-256, serial": lambda: [sha(b) for b in blobs],
                 "SHA-256, 4 threads": lambda: list(tpool.map(sha, blobs))}
        best = {}
        for _ in range(3):                  # repeat, keep the best run
            for name, f in cases.items():
                t = time.perf_counter(); f(); best[name] = min(best.get(name, 1e9), time.perf_counter() - t)
    for name, t in best.items():
        print(f"{name:24s} {t:5.2f} s")
```

```text
3.13.18 | GIL enabled: True | CPUs: 4 | start method: fork
GC count, serial          0.90 s
GC count, 4 threads       0.93 s
GC count, 4 processes     0.34 s
SHA-256, serial           0.68 s
SHA-256, 4 threads        0.23 s
```

Lost updates, with threads and with processes, and their fix:

```python
count = 0
def tally(n, lock=None):
    global count
    for _ in range(n):
        if lock: lock.acquire()
        v = count                           # read
        time.sleep(0)                       # stands for any I/O: a log line, a file write
        count = v + 1                       # write back
        if lock: lock.release()

def run_threads(lock=None):
    global count
    count = 0
    ts = [threading.Thread(target=tally, args=(10_000, lock)) for _ in range(4)]
    for t in ts: t.start()
    for t in ts: t.join()
    return count

def bump(counter, n, locked):
    for _ in range(n):
        if locked:
            with counter.get_lock(): counter.value += 1
        else:
            counter.value += 1               # read and write: not atomic

if __name__ == "__main__":
    print("threads, no lock:", run_threads(), "| with a Lock:", run_threads(threading.Lock()), "| expected 40000")
    for locked in (False, True):
        c = mp.Value("i", 0)                 # an int in shared memory
        ps = [mp.Process(target=bump, args=(c, 100_000, locked)) for _ in range(4)]
        for p in ps: p.start()
        for p in ps: p.join()
        print(f"processes, shared Value, lock={locked}: {c.value} (expected 400000)")
```

```text
threads, no lock: 10000 | with a Lock: 40000 | expected 40000
processes, shared Value, lock=False: 171373 (expected 400000)
processes, shared Value, lock=True: 400000 (expected 400000)
```

A deadlock made visible by timeouts:

```python
if __name__ == "__main__":
    a, b = threading.Lock(), threading.Lock()
    both_hold_one = threading.Barrier(2)
    def worker(name, first, second, timeout):
        with first:
            both_hold_one.wait()
            if second.acquire(timeout=timeout):   # a plain acquire() would wait forever
                second.release(); print(f"{name}: finished")
            else:
                print(f"{name}: gave up after {timeout} s, releasing its lock")
    ts = [threading.Thread(target=worker, args=("T1 (a, then b)", a, b, 1)),
          threading.Thread(target=worker, args=("T2 (b, then a)", b, a, 3))]
    for t in ts: t.start()
    for t in ts: t.join()
```

```text
T1 (a, then b): gave up after 1 s, releasing its lock
T2 (b, then a): finished
```

## Worked example

> [!example] How big should a task be?
> A script computes a statistic for each of 2 million reads in a pure-Python function taking about 10 µs per read, and dispatches one task per read to a `ProcessPoolExecutor` on 4 cores. Measured dispatch costs:
> ```python
> with ThreadPoolExecutor(4) as ex:
>     t = time.perf_counter(); list(ex.map(abs, range(20_000))); tt = time.perf_counter() - t
> with ProcessPoolExecutor(4) as ex:
>     list(ex.map(abs, range(4)))             # workers started
>     t = time.perf_counter(); list(ex.map(abs, range(20_000))); tp = time.perf_counter() - t
>     t = time.perf_counter(); list(ex.map(abs, range(20_000), chunksize=500)); tc = time.perf_counter() - t
> print(f"per trivial task: threads {tt / 2e4 * 1e6:.0f} us, processes {tp / 2e4 * 1e6:.0f} us,"
>       f" processes with chunksize=500 {tc / 2e4 * 1e6:.1f} us")
> ```
> ```text
> per trivial task: threads 8 us, processes 80 us, processes with chunksize=500 1.0 us
> ```
> 1. **Work.** $2 \times 10^6 \times 10$ µs $= 20$ s serial, ideally 5 s on 4 cores.
> 2. **One task per read.** The dispatch alone costs about $2 \times 10^6 \times 80$ µs $= 160$ s, mostly in the parent process: eight times slower than not parallelizing.
> 3. **Batched.** With `chunksize=500` (the documented remedy for long iterables[^pyfutures]) the overhead falls to about $2 \times 10^6 \times 1$ µs $= 2$ s, and the run approaches $5 + 2 = 7$ s.
> 4. **Threads?** Cheap to dispatch, but the work is pure Python: the GIL keeps it at 20 s.
>
> Tasks must carry enough work to amortize their dispatch, a point [[Parallel Computing]] formalizes as granularity.

## Common misconceptions

> [!warning] "Threads make Python code use all cores"
> In standard CPython only one thread runs bytecode at a time: four threads took 0.93 s for work that took 0.90 s serially. Threads help when the work waits or runs in C code that releases the GIL.

> [!warning] "The GIL makes my code thread-safe"
> The GIL protects the interpreter's internal state, not your invariants. A read-modify-write split by any blocking call lost three quarters of the updates above.

> [!warning] "My tests pass, so there is no race"
> Tests sample few interleavings out of exponentially many; a race may need a rare timing, a loaded machine or a different interpreter build to appear. Reason about shared state instead of testing for its absence.

> [!warning] "Processes are always the better choice"
> Each task and result crosses a process boundary by pickling (80 µs per trivial task here), and large Python data structures are copied into workers. For I/O-bound work or GIL-releasing libraries, threads are simpler and faster.

## Exercises

> [!question] Exercise 1 (L2)
> Threads or processes? (a) downloading 200 FASTQ files from an archive; (b) parsing a VCF with a pure-Python loop; (c) compressing large blocks with `zlib`; (d) running an external aligner on 8 samples with `subprocess.run`; (e) a NumPy matrix product.

> [!success]- Solution
> (a) Threads (or `asyncio`): the time is spent waiting for the network, with the GIL released. (b) Processes, in batches of many records: pure-Python computation holds the GIL. (c) Threads can work: the GIL is released during compression of large buffers;[^pyglossary] measure. (d) Threads: each thread only waits for its child process, and the aligner runs in its own process anyway; the real constraint is cores and memory per aligner. (e) Neither by default: NumPy hands the product to a BLAS library that may already use several threads, so adding your own pool can oversubscribe the cores.

> [!question] Exercise 2 (L2)
> Two threads each execute `x = x + 1` once, compiled to a read and a write, starting from `x = 0`. List the interleavings, the final values, and the probability of a lost update if all interleavings were equally likely. What changes with three threads?

> [!success]- Solution
> The 6 interleavings of $r_A w_A$ and $r_B w_B$: $r_A w_A r_B w_B$ and $r_B w_B r_A w_A$ give 2; $r_A r_B w_A w_B$, $r_A r_B w_B w_A$, $r_B r_A w_A w_B$, $r_B r_A w_B w_A$ give 1. Under a uniform model a loss has probability $4/6$. With three threads there are $6!/(2!\,2!\,2!) = 90$ interleavings and final values 1, 2 or 3; only those where the three read-write pairs do not overlap give 3, namely $3! = 6$ of them. Real schedulers are far from uniform, which is why the loss is frequent in some programs and rare in others.

> [!question] Exercise 3 (L2)
> Each worker of a pipeline runs `if not os.path.exists(out): write_index(out)`. Explain the race and give two fixes.

> [!success]- Solution
> It is a check-then-act race: two workers can both see "missing" and both write the index; the file may be corrupt (interleaved writes) or the work done twice. Fixes: open with `open(out, "x")`, which fails if the file already exists, so exactly one worker creates it;[^pyos] or have each worker write to a private temporary file and `os.replace` it onto `out`, an atomic rename, so readers see either no file or a complete one. Better still, make one step of the workflow own the index so no worker competes for it ([[Workflow Management System]]).

> [!question] Exercise 4 (L2, computational)
> Rewrite the shared-counter computation so that no lock is needed: four workers each count G and C in 25,000 toy reads of 100 bases and the results are combined at the end.

> [!success]- Solution
> ```python
> def count_gc_reads(n_reads, seed):
>     rng = random.Random(seed)               # each worker makes its own toy reads
>     return sum(rng.choice("ACGT") in "GC" for _ in range(n_reads * 100))
>
> with ProcessPoolExecutor(4) as ex:
>     parts = list(ex.map(count_gc_reads, [25_000] * 4, range(4)))   # no shared state at all
> print(parts, "total:", sum(parts))
> ```
> ```text
> [1248999, 1249643, 1251147, 1250675] total: 5000464
> ```
> Each worker owns its data and its counter; the only combination happens in the parent, after all workers finish. Seeding by worker makes the result reproducible. This scatter-gather (map-reduce) shape is the default design for per-sample and per-chromosome work ([[Parallel Computing]]).

> [!question] Exercise 5 (L3)
> Show that the deadlock demonstration cannot occur if both threads acquire `a` before `b`, and explain why this rule extends to any number of locks.

> [!success]- Solution
> A deadlock needs a cycle: T1 holds $a$ and waits for $b$ while T2 holds $b$ and waits for $a$. If both take $a$ first, the thread that gets $a$ is the only one that can try for $b$; the other blocks on $a$, holding nothing. With locks totally ordered $\ell_1 < \ell_2 < \dots$, a thread waiting for $\ell_j$ holds only locks $\ell_i$ with $i < j$; along a cycle of waiting threads the indices would strictly increase and return to their start, which is impossible.[^csapp12]

> [!question] Exercise 6 (L3, computational)
> Trigger and capture the warning Python 3.12+ emits when `fork` is called while another thread runs, and explain the danger it signals.

> [!success]- Solution
> ```python
> import warnings
> with warnings.catch_warnings(record=True) as caught:
>     warnings.simplefilter("always")
>     sleeper = threading.Thread(target=time.sleep, args=(0.5,)); sleeper.start()
>     pid = os.fork()                         # a second thread is running at this moment
>     if pid == 0:
>         os._exit(0)
>     os.waitpid(pid, 0); sleeper.join()
> print([f"{w.category.__name__}: {w.message}" for w in caught])
> ```
> ```text
> ['DeprecationWarning: This process (pid=1183) is multi-threaded, use of fork() may lead to deadlocks in the child.']
> ```
> The child inherits memory, including locks, but only the forking thread.[^fork] If the sleeping thread had held a lock (inside `logging`, an allocator, a library), that lock would be held forever in the child, and the child's first attempt to take it would hang. Use `spawn` or `forkserver` start methods when the parent has threads.[^pymp]

## Mastery checklist

- [ ] 1 Recognized: I can define process, thread, race condition, deadlock and the GIL.
- [ ] 2 Understood: I can predict whether threads or processes speed up a given Python workload, and explain why.
- [ ] 3 Practiced: I can reproduce a lost update, fix it with a lock or by removing sharing, and size tasks with `chunksize`.
- [ ] 4 Applied: I have parallelized a real per-sample or per-file script with the right pool and made its outputs race-free.
- [ ] 5 Explained: I can teach interleavings, lock ordering, `fork` with threads and the consequences of free-threaded Python.

## References

[^csapp12]: [[Computer Systems - A Programmer's Perspective (Bryant)]], 3rd ed., ch. 12 "Concurrent Programming".
[^pyglossary]: [[Python Documentation]], Glossary, "global interpreter lock".
[^pythreading]: [[Python Documentation]], Library Reference, `threading`.
[^pymp]: [[Python Documentation]], Library Reference, `multiprocessing` (start methods; shared `Value` and its lock).
[^pyhashlib]: [[Python Documentation]], Library Reference, `hashlib`.
[^pywhatsnew]: [[Python Documentation]], "What's New in Python 3.13": experimental free-threaded build (PEP 703).
[^pyqueue]: [[Python Documentation]], Library Reference, `queue`.
[^pyos]: [[Python Documentation]], Library Reference, `os` (`os.replace`, `os.fork`) and built-in `open` (mode `"x"`).
[^pyasyncio]: [[Python Documentation]], Library Reference, `asyncio`.
[^pyfutures]: [[Python Documentation]], Library Reference, `concurrent.futures` (`Executor.map`, `chunksize`).
[^fork]: [[Linux man-pages]], `fork(2)`.
