---
aliases:
  - Cache Hierarchy
  - CPU Cache
  - Locality of Reference
  - Cache Line
  - Hiérarchie mémoire
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Array]]"
  - "[[Python Object Model]]"
  - "[[File System]]"
  - "[[Process (Computing)]]"
related:
  - "[[Virtual Memory]]"
  - "[[Vectorization]]"
  - "[[Array Memory Layout]]"
  - "[[Linked List]]"
  - "[[Hash Table]]"
  - "[[Model of Computation]]"
  - "[[Matrix Multiplication]]"
  - "[[Genomic File Indexing]]"
  - "[[Performance Profiling]]"
  - "[[Benchmarking]]"
  - "[[Out-of-Core Computation]]"
  - "[[Parallel File System]]"
  - "[[Single Instruction Multiple Data]]"
projects:
  - "[[05-sequence-search]]"
sources:
  - "[[Computer Systems - A Programmer's Perspective (Bryant)]]"
  - "[[LAPACK Users' Guide (Anderson)]]"
---

# Memory Hierarchy

> [!abstract]
> Storage comes in layers, from kilobytes of cache that answer in about a nanosecond to disks and networks that answer in micro- to milliseconds; each layer caches the one below, so code that reuses data and reads it in address order (good locality) runs at the speed of the fast layers.

## Definition

The **memory hierarchy** organizes storage devices into levels: smaller, faster and more expensive per byte near the processor, larger, slower and cheaper further away. Each level serves as a **cache** for the next lower level: it holds copies of a subset of that level's data, moved in fixed-size **blocks**.[^csapp6] Programs benefit from the hierarchy through **locality**: **temporal locality** (a location referenced once is likely to be referenced again soon) and **spatial locality** (locations near a referenced one are likely to be referenced soon).[^csapp6] Between the processor caches and main memory, the block is the **cache line**: 64 bytes on the machine used for this note (`/sys/devices/system/cpu/cpu0/cache/index0/coherency_line_size`).

## Why it matters

- **Index lookups are random accesses.** A k-mer [[Hash Table]], an [[FM-Index]] or a [[Suffix Array]] of a genome occupies gigabytes; each lookup can cost a main-memory access, about 200 times an L1 hit on the machine measured below. [[05-sequence-search]] measures exactly this as the database grows.
- **Sorted data is fast data.** Coordinate-sorted alignments or intervals turn per-position updates into near-sequential sweeps: in the worked example below, the same 20 million coverage lookups run 2.7 times faster on sorted positions.
- **Vectorized code is memory-bound.** Once [[Vectorization]] removes interpreter overhead, a pass over a large array costs the bytes it moves; strides and [[Array Memory Layout]] decide the bill.
- **Storage and network are thousands of times slower.** A random 4 KiB read from the SSD-class disk measured below costs 44 µs and a request to a remote server tens of milliseconds, so a pipeline reads files sequentially, reaches regions through an index ([[Genomic File Indexing]]) and keeps hot data in RAM. On clusters, shared storage adds its own latency ([[Parallel File System]]).

## Core (L2)

### Levels and their latencies

Each row was measured on one machine (a 4-vCPU Intel Xeon virtual machine at 2.3 GHz, 15.7 GiB RAM, Python 3.13): the numbers are machine-dependent, the ratios between rows are what transfers.

| Level | Size here | Measured cost | How (code below) |
|---|---|---:|---|
| L1 data cache | 48 KiB per core | 1.4 ns per load | dependent loads, 16 KiB working set |
| L2 cache | 2 MiB per core | 4.5 to 11.6 ns | working sets of 128 KiB to 1 MiB |
| Last-level cache, then DRAM | L3 reported as 504 MiB (virtualized); 15.7 GiB RAM | 55 to 330 ns | working sets of 4 MiB to 2 GiB, random order |
| DRAM, read in address order | | 7.8 ns per 64-byte line | same loads, sequential order |
| File in the page cache (RAM) | | 1.7 µs per 4 KiB read | `os.pread` on a cached file |
| SSD-class virtual disk | 256 GB | 44 µs per random 4 KiB read; 2.2 GB/s sequential | `O_DIRECT` reads, bypassing the cache |
| Loopback TCP round trip | | 32 µs | Python echo server on the same machine |
| Remote HTTPS request | | 31 to 363 ms to first byte | `curl` to pypi.org through this sandbox's proxy |

A rotating hard disk, not present here, adds mechanical delays (seeking the arm and waiting for the platter to turn) of the order of milliseconds per random access.[^csapp6] Three regularities matter more than any single number: each step down costs one to three orders of magnitude; **latency** (time to the first byte) and **bandwidth** (bytes per second once data flows) are different properties, and sequential access converts the second into the first; and the operating system keeps recently read file blocks in RAM (the page cache), so the second read of a file is a memory read ([[Virtual Memory]]).

### The staircase

Latency per load was measured by **pointer chasing**: an array of 64-byte nodes is linked into one random cycle, so each load depends on the previous one and the processor cannot overlap them.

```c
/* Pointer chasing: average latency of one dependent load, by working-set size. */
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

typedef struct node { struct node *next; char pad[56]; } node;   /* 64 bytes = one cache line */

static double now(void) { struct timespec t; clock_gettime(CLOCK_MONOTONIC, &t); return t.tv_sec + t.tv_nsec * 1e-9; }

int main(void) {
    size_t sizes_kib[] = {16, 32, 128, 1024, 4096, 32768, 131072, 524288, 2097152};
    srand(1);
    for (int s = 0; s < 9; s++) {
        size_t n = sizes_kib[s] * 1024 / sizeof(node);
        node *a = malloc(n * sizeof(node));
        size_t *perm = malloc(n * sizeof(size_t));
        for (size_t i = 0; i < n; i++) perm[i] = i;
        for (size_t i = n - 1; i > 0; i--) { size_t j = getenv("SEQ") ? i : ((size_t)rand() * RAND_MAX + rand()) % (i + 1); size_t t = perm[i]; perm[i] = perm[j]; perm[j] = t; }
        for (size_t i = 0; i < n; i++) a[perm[i]].next = &a[perm[(i + 1) % n]];   /* one random cycle */
        node *p = &a[perm[0]];
        long steps = 50000000;
        for (long i = 0; i < n; i++) p = p->next;                                /* warm up */
        double t0 = now();
        for (long i = 0; i < steps; i++) p = p->next;
        double dt = now() - t0;
        printf("%8zu KiB  %6.1f ns/load  (%p)\n", sizes_kib[s], dt / steps * 1e9, (void *)p);
        free(a); free(perm);
    }
    return 0;
}
```

```console
$ gcc -O2 -o chase chase.c && ./chase | sed 's/  (0x[0-9a-f]*)//'
      16 KiB     1.4 ns/load
      32 KiB     1.9 ns/load
     128 KiB     4.5 ns/load
    1024 KiB    11.6 ns/load
    4096 KiB    55.4 ns/load
   32768 KiB   171.1 ns/load
  131072 KiB   206.5 ns/load
  524288 KiB   246.7 ns/load
 2097152 KiB   328.5 ns/load
$ SEQ=1 ./chase | sed 's/  (0x[0-9a-f]*)//' | tail -2
  524288 KiB     8.1 ns/load
 2097152 KiB     7.8 ns/load
```

![[memory-latency-staircase.svg]]

Latency jumps each time the working set outgrows a level. The same 2 GiB of loads costs 7.8 ns each in address order and 328.5 ns in random order, a factor of 42: in address order the hardware can fetch the next lines before they are requested, while a random chain reveals each address only when the previous load returns.[^csapp6] Random accesses over gigabytes also miss the processor's cache of address translations, which adds to the last rows ([[Virtual Memory]]).

### Locality in Python and NumPy

Python does not hide the hierarchy; the snippets in the computational section show three effects.

- **Strides.** Summing the same number of float64 values with stride 1, 2, 4, 8 or 16 costs 0.67, 1.44, 2.64, 5.99 and 10.98 ns per element: time follows the bytes the loop sweeps through, about 11 to 12 GB/s here, not the number of values used. With stride 8 (64 bytes), each value used costs a whole cache line.
- **Object scattering.** A `list` holds references to float objects stored elsewhere ([[Python Object Model]]). Summing 10 million floats took 0.071 s in allocation order and 0.284 s after `random.shuffle`, which only permutes the references: the objects are now visited in random memory order.
- **Traversal order.** A C-ordered (row-major) matrix summed row by row took 0.063 s; column by column, 1.882 s (Exercise 3).

### Writing code with good locality

1. **Traverse data in storage order**: rows of a C-ordered array, records of a file from start to end ([[Array Memory Layout]]).
2. **Sort or bucket accesses by address**: process reads by coordinate, k-mers by prefix, queries by chromosome.
3. **Use compact, contiguous representations**: NumPy arrays of a small dtype instead of lists of objects, one byte per base or less ([[Integer Representation]]); a [[Linked List]] walk is the anti-pattern.
4. **Reuse data while it is in cache**: fuse passes over a large array instead of making several ([[Vectorization]]), and work on tiles that fit in cache (Advanced section).
5. **Read storage sequentially and in large blocks**; reach random regions through an index; never assume a second, warm run measures the disk.
6. **Measure before and after** ([[Performance Profiling]], [[Benchmarking]]).

## Advanced (L3)

**Why misses happen.** Cache misses are classified as **compulsory** (cold: the block was never loaded), **conflict** (blocks compete for the same cache location although the cache is not full) and **capacity** (the working set is larger than the cache).[^csapp6] Sorting and bucketing reduce capacity misses; padding arrays whose rows are a large power of two in bytes can remove conflict misses.

**Blocking.** An algorithm that sweeps a large matrix several times has poor temporal locality. **Blocking** (tiling) restructures it to work on sub-blocks small enough to stay in cache and to reuse each block many times before moving on; block [[Matrix Multiplication]] is the classic case, and LAPACK obtains its speed from block algorithms that do most of their work in matrix-matrix (Level 3 BLAS) operations.[^lapack] The same idea applies to [[Dynamic Programming]] tables in alignment: computing an anti-diagonal band or a tile at a time keeps the active cells in cache, and the [[Single Instruction Multiple Data]] implementations of [[Smith-Waterman Algorithm|Smith-Waterman]] depend on it.

**Translation and huge pages.** Every load also translates a virtual address; random access over gigabytes misses the translation cache as well as the data caches. Larger pages (2 MiB instead of 4 KiB) cover more memory per translation ([[Virtual Memory]], where a NumPy array was observed backed by huge pages).

**Beyond one machine.** On a cluster the hierarchy continues: node-local SSD, then a shared network file system, then archival storage, each slower and larger ([[Parallel File System]], [[High-Performance Computing]]). A GPU adds a separate memory with its own transfer cost ([[GPU Computing]]).

## Mathematical representation

**Average access time.** Let a level answer in time $t_h$ on a hit, let $h \in [0, 1]$ be its hit rate and $t_m$ the extra time a miss costs (the miss penalty, served by the level below). The expected time per access is

$$\bar t = h\, t_h + (1 - h)(t_h + t_m) = t_h + (1 - h)\, t_m.$$

> [!tip] In plain words
> Every access pays the quick time $t_h$, and only the misses pay the extra $t_m$. With 1 for a hit and 100 more for a miss, 2 % of misses are enough to triple the average time.

With $t_h = 1.4$ ns and $t_m = 200$ ns, a hit rate of 0.99 gives $\bar t = 3.4$ ns and a hit rate of 0.90 gives $21.4$ ns: a 9-point drop in hit rate makes memory six times slower. Miss rates, not hit rates, drive performance.

**Spatial locality.** With cache lines of $L$ bytes and elements of $b$ bytes read with stride $k$, the fraction of each fetched line that the program uses is

$$u = \frac{b}{\min(k b, L)},$$

which is 1 for $k = 1$ and falls to $b / L = 1/8$ for float64 once $k b \geq 64$.

> [!tip] In plain words
> Memory arrives in whole lines. A program that takes one element and skips the next ones pays for bytes that it never uses. Reading one float64 out of 4, with 64-byte lines, uses 25 % of each line.

**Working set.** If the data a loop touches repeatedly (its working set $W$) fits in a level of capacity $C$ ($W \leq C$), only compulsory misses remain after the first pass; if $W > C$, a cyclic sweep can miss on every line.

## Computational representation

Locality effects in NumPy and plain Python (the 1 GiB array needs about 2 GiB of RAM free):

```python
import random, time
import numpy as np

def best(f, r=3):
    ts = []
    for _ in range(r):
        t = time.perf_counter(); f(); ts.append(time.perf_counter() - t)
    return min(ts)

x = np.ones(2**27)                          # 1 GiB of float64
n = 2**27 // 16                             # same number of elements for every stride
for k in (1, 2, 4, 8, 16):
    v = x[: n * k : k]                      # a strided view, no copy
    print(f"stride {k:2d} ({8 * k:3d} B): {best(v.sum) / n * 1e9:5.2f} ns/element")
del x

rng = np.random.default_rng(0)
cov = rng.integers(0, 60, size=250_000_000, dtype=np.uint16)   # toy per-base coverage, 500 MB
pos = rng.integers(0, cov.size, size=20_000_000)               # toy read positions
spos = np.sort(pos)
tr, ts = best(lambda: cov[pos].sum()), best(lambda: cov[spos].sum())
print(f"gather at 20M positions: random order {tr:.3f} s, sorted {ts:.3f} s")
del cov

vals = [float(i) for i in range(10_000_000)]
t1 = best(lambda: sum(vals))
random.seed(0); random.shuffle(vals)        # same objects, visited in random memory order
t2 = best(lambda: sum(vals))
print(f"sum of 10M floats: allocation order {t1:.3f} s, shuffled {t2:.3f} s")
del vals
```

```text
stride  1 (  8 B):  0.67 ns/element
stride  2 ( 16 B):  1.44 ns/element
stride  4 ( 32 B):  2.64 ns/element
stride  8 ( 64 B):  5.99 ns/element
stride 16 (128 B): 10.98 ns/element
gather at 20M positions: random order 0.247 s, sorted 0.090 s
sum of 10M floats: allocation order 0.071 s, shuffled 0.284 s
```

Storage and network latencies (Linux: `O_DIRECT` bypasses the page cache and needs a page-aligned buffer, which an anonymous `mmap` provides):

```python
import mmap, os, random, socket, statistics, threading, time

path, size = "/var/tmp/blob.bin", 2 * 2**30             # 2 GiB scratch file
with open(path, "wb") as f:
    block = os.urandom(2**20)
    for _ in range(size // 2**20): f.write(block)
    f.flush(); os.fsync(f.fileno())
offsets = [random.randrange(size // 4096) * 4096 for _ in range(3000)]

def median_us(read):
    lat = []
    for o in offsets:
        t = time.perf_counter(); read(o); lat.append(time.perf_counter() - t)
    return statistics.median(lat) * 1e6

buf = mmap.mmap(-1, 2**20)                              # page-aligned, as O_DIRECT requires
small = memoryview(buf)[:4096]
fd = os.open(path, os.O_RDONLY | os.O_DIRECT)            # bypass the page cache
print(f"device, random 4 KiB read:     {median_us(lambda o: os.preadv(fd, [small], o)):7.1f} us")
t = time.perf_counter()
for o in range(0, size, 2**20): os.preadv(fd, [buf], o)
print(f"device, sequential read:       {size / (time.perf_counter() - t) / 1e6:7.0f} MB/s")
os.close(fd)
fd = os.open(path, os.O_RDONLY)
for o in range(0, size, 2**20): os.pread(fd, 2**20, o)  # the file is now in RAM (page cache)
print(f"page cache, random 4 KiB read: {median_us(lambda o: os.pread(fd, 4096, o)):7.1f} us")
os.close(fd); os.remove(path)

srv = socket.create_server(("127.0.0.1", 0))
def echo():
    c, _ = srv.accept()
    while d := c.recv(1): c.sendall(d)
threading.Thread(target=echo, daemon=True).start()
cl = socket.create_connection(srv.getsockname())
cl.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
lat = []
for _ in range(5000):
    t = time.perf_counter(); cl.sendall(b"x"); cl.recv(1); lat.append(time.perf_counter() - t)
print(f"loopback TCP round trip:       {statistics.median(lat) * 1e6:7.1f} us")
```

```text
device, random 4 KiB read:        44.1 us
device, sequential read:          2234 MB/s
page cache, random 4 KiB read:     1.7 us
loopback TCP round trip:          32.1 us
```

```console
$ for i in 1 2 3 4 5; do curl -s -o /dev/null -w '%{time_starttransfer}\n' https://pypi.org/simple/pip/; done | tr '\n' ' '
0.054194 0.057138 0.030526 0.362952 0.057412
```

The loopback figure includes Python's own overhead and a thread switch; the HTTPS figure includes connection setup and the TLS handshake (several round trips) and shows how variable remote latency is (one request took 363 ms).

## Worked example

> [!example] Coverage lookups: random versus sorted positions
> A per-base coverage track for a 250 Mb chromosome stored as `uint16` takes 500 MB, far beyond the caches. Looking up the coverage at 20 million read positions (toy data, generated above) took 0.247 s in random order and 0.090 s after sorting the positions, 2.7 times faster, for the same arithmetic.
>
> 1. **Random order.** Consecutive positions are anywhere in 500 MB, so nearly every lookup touches a different cache line: about $2 \times 10^7$ line transfers, each a main-memory access.
> 2. **Sorted order.** 20 million positions over 250 million bases are on average 12.5 bases, or 25 bytes, apart: about $64 / 25 \approx 2.6$ lookups share each 64-byte line, and the lines are visited in address order, which the hardware streams.
> 3. **Cost of sorting.** Sorting 20 million integers is itself a pass over memory; it pays when the positions are reused or arrive sorted, which is why tools work on coordinate-sorted alignments ([[SAM Format]]) and why [[Sorting]] is a pipeline step, not a cosmetic one.

## Common misconceptions

> [!warning] "Array access is $O(1)$, so every access costs the same"
> The RAM model of [[Big O Notation|complexity analysis]] counts accesses, not their cost ([[Model of Computation]]). Measured here, one random load ranged from 1.4 ns to 330 ns depending on the working set: two $O(n)$ loops can differ by a factor of 30 (Exercise 3).

> [!warning] "In Python, memory layout is irrelevant"
> Interpreter overhead dominates small loops, but not all of them: shuffling a list of floats made `sum` four times slower without changing a single value, and a column-wise NumPy traversal was 30 times slower than a row-wise one.

> [!warning] "A faster disk or a bigger machine fixes slow random access"
> More bandwidth does not reduce latency. An SSD read here takes 44 µs whatever its 2.2 GB/s sequential rate; a million random reads cost 44 s. The fix is access order (sort, batch, index), not hardware.

> [!warning] "The second run shows the real speed"
> After the first read, a file sits in the page cache: a 4 KiB read dropped from 44 µs (device) to 1.7 µs (RAM). Benchmarks of I/O-heavy tools must state whether the cache was cold or warm ([[Benchmarking]]).

## Exercises

> [!question] Exercise 1 (L2)
> Using the measured table, how many L1 hits cost as much as (a) one random DRAM access at 2 GiB working set, (b) one random SSD read, (c) one remote request of 55 ms?

> [!success]- Solution
> (a) $328.5 / 1.4 \approx 235$. (b) $44\,100 / 1.4 \approx 31\,500$. (c) $55 \times 10^6 / 1.4 \approx 3.9 \times 10^7$. Each step down the hierarchy costs two to four orders of magnitude, which is why a single misplaced random access per record (a database query per read, a network call per variant) dominates a pipeline's run time.

> [!question] Exercise 2 (L2)
> A k-mer lookup loop hits the cache 95 % of the time ($t_h = 1.4$ ns) and otherwise pays $t_m = 250$ ns. By how much does the average access time improve if reordering the queries raises the hit rate to 99 %?

> [!success]- Solution
> $\bar t = t_h + (1 - h) t_m$: at $h = 0.95$, $1.4 + 0.05 \times 250 = 13.9$ ns; at $h = 0.99$, $1.4 + 0.01 \times 250 = 3.9$ ns. Removing four out of five misses makes the loop about 3.6 times faster. The miss rate fell from 5 % to 1 %, which is the number to reason about.

> [!question] Exercise 3 (L2, computational)
> For a C-ordered `np.ones((8192, 8192))`, predict which loop is faster and by roughly how much, then measure: `[a[i, :].sum() for i in range(8192)]` or `[a[:, j].sum() for j in range(8192)]`.

> [!success]- Solution
> A row is 8192 contiguous float64 (64 KiB); a column takes one value from each row, 64 KiB apart, so every element costs a separate cache line and only 8 of its 64 bytes are used ($u = 1/8$). With the `best` helper of the computational section:
> ```python
> a = np.ones((8192, 8192))                   # 512 MiB, C order (row-major)
> tr = best(lambda: [a[i, :].sum() for i in range(a.shape[0])])
> tc = best(lambda: [a[:, j].sum() for j in range(a.shape[1])])
> print(f"row by row {tr:.3f} s, column by column {tc:.3f} s, ratio {tc / tr:.1f}")
> ```
> ```text
> row by row 0.063 s, column by column 1.882 s, ratio 30.0
> ```
> The ratio exceeds the factor 8 predicted by line usage alone, because strided accesses also defeat streaming and address translation. If column operations are needed, transpose once into Fortran order (`np.asfortranarray`) or use `a.sum(axis=0)`, which NumPy evaluates in an order suited to the layout ([[Array Memory Layout]]).

> [!question] Exercise 4 (L3)
> A blocked algorithm multiplies float64 matrices tile by tile, keeping one $b \times b$ tile of each of $A$, $B$ and $C$ in a 2 MiB L2 cache. What is the largest power-of-two $b$, and why choose a size below the bound in practice?

> [!success]- Solution
> Three tiles take $3 \times 8 \times b^2$ bytes $\leq 2^{21}$, so $b \leq \sqrt{2^{21} / 24} \approx 295$; the largest power of two is $b = 256$ (1.5 MiB). In practice the cache also holds other data (the loop's indices, other processes on a shared cache) and conflict misses appear before the cache is full, so one tunes around $b = 128$ to $256$ by measurement. Library BLAS does this tuning for you, which is why calling it beats any hand-written triple loop.[^lapack]

> [!question] Exercise 5 (L3)
> A tool counts canonical 31-mers in a hash table of $2^{31}$ slots of 8 bytes, and performs $10^9$ random insertions. Estimate the time if each insertion is a dependent DRAM access at 300 ns, then propose a restructuring with better locality and estimate its gain.

> [!success]- Solution
> The table takes $2^{31} \times 8 = 16$ GiB, so almost every insertion misses all caches: $10^9 \times 300$ ns $= 300$ s. Partitioning: first stream the k-mers once and write each to one of $P$ buckets by its leading bits (a sequential pass, bandwidth-bound), then count each bucket in a table of $16 \text{ GiB} / P$. With $P = 8192$ a table is 2 MiB and fits in L2, so insertions cost about 5 to 12 ns: roughly $10^9 \times 10$ ns $= 10$ s, plus the partitioning pass (writing and reading the k-mers once, a few seconds at GB/s). The total gain is of the order of 10 to 20. This bucket-then-count structure is a standard way to make hashing cache-friendly; its price is temporary storage for the buckets.

## Mastery checklist

- [ ] 1 Recognized: I can name the levels from registers to network and state their order of magnitude of latency.
- [ ] 2 Understood: I can explain temporal and spatial locality, cache lines, and why sequential access beats random access at every level.
- [ ] 3 Practiced: I can measure strided, random and sequential access in Python or C and compute average access time from hit rates.
- [ ] 4 Applied: I have made a real analysis faster by changing access order or data layout (sorting by coordinate, bucketing, compact dtypes) and measured the gain.
- [ ] 5 Explained: I can teach miss types, blocking and the interplay with virtual memory, and say when a measured speed-up comes from the page cache rather than the code.

## References

[^csapp6]: [[Computer Systems - A Programmer's Perspective (Bryant)]], 3rd ed., ch. 6 "The Memory Hierarchy".
[^lapack]: [[LAPACK Users' Guide (Anderson)]]: block algorithms built on Level 3 BLAS.
