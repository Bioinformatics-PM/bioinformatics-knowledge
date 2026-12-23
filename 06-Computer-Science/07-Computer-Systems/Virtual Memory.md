---
aliases:
  - Virtual Address Space
  - Paging
  - Page Fault
  - Swapping
  - Memory-Mapped File
  - mmap
  - Out-of-Memory Killer
  - OOM Killer
  - Mémoire virtuelle
tags:
  - type/concept
  - domain/computer-science
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Process (Computing)]]"
  - "[[File System]]"
  - "[[Memory Hierarchy]]"
related:
  - "[[Concurrency]]"
  - "[[Python Object Model]]"
  - "[[Integer Representation]]"
  - "[[Iterator]]"
  - "[[Unix Text Processing]]"
  - "[[Out-of-Core Computation]]"
  - "[[Genomic File Indexing]]"
  - "[[Job Scheduler]]"
  - "[[Container]]"
  - "[[Performance Profiling]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Computer Systems - A Programmer's Perspective (Bryant)]]"
  - "[[Linux man-pages]]"
  - "[[Python Documentation]]"
  - "[[GNU Bash Reference Manual]]"
---

# Virtual Memory

> [!abstract]
> Every process sees its own private address space; the kernel gives its pages physical memory only when they are touched, can back them with files or swap, and, when it has promised more memory than exists, kills a process: knowing this turns "my job died" into a diagnosis.

## Definition

**Virtual memory** gives each process its own **virtual address space**, divided into fixed-size **pages**. The processor's memory-management hardware and the operating system translate each virtual address into a physical address through a **page table**; a reference to a page that is not in physical memory triggers a **page fault**, which the kernel handles by bringing the page in (from disk) or creating it, then restarting the instruction. Main memory thereby acts as a cache for an address space that can be larger than RAM.[^csapp9] **Memory mapping** associates a region of the address space with an object on disk (a file) or with anonymous, zero-filled memory; on Linux the `mmap` system call "creates a new mapping in the virtual address space of the calling process".[^csapp9][^mmap] Pages are 4096 bytes on the machine used here (`os.sysconf("SC_PAGE_SIZE")`).

## Why it matters

- **Jobs killed for memory.** A step that exits with status 137 was killed by `SIGKILL` ([[Process (Computing)]]); on a cluster or in a container, the usual sender is the kernel's out-of-memory killer enforcing a memory limit. Recognizing it, and measuring peak memory, is how a [[10-genomic-pipeline]] step gets the right memory request from the [[Job Scheduler]].
- **Allocated is not used.** Tools report virtual size (`VIRT`, `VmSize`) and resident size (`RES`, `VmRSS`); only the second consumes RAM, and only the peak of the second decides whether a job fits.
- **Big files without big memory.** Memory-mapping a reference genome or an index lets a program address the whole file while only the pages it touches are read, the same economy that [[Genomic File Indexing]] obtains with explicit offsets.
- **Parallel workers.** `fork`-based multiprocessing shares the parent's memory copy-on-write, and Python reference counting quietly breaks that sharing ([[Concurrency]], Advanced section).

## Core (L2)

### Address spaces, pages and translation

![[virtual-memory-page-mapping.svg]]

A virtual address splits into a **virtual page number** and an **offset** within the page. The page table maps virtual page numbers to physical page frames or marks them absent; a small hardware cache of recent translations (the translation lookaside buffer, TLB) makes most translations free.[^csapp9] Each process has its own page table, which gives **isolation** (the same virtual address in two processes refers to different data) and allows **sharing** (the code of a shared library is mapped by many processes onto the same frames, [[Compilation and Linking]]).[^csapp9]

### Demand paging: allocation is not use

`VmSize` is the virtual memory size and `VmRSS` the resident set size, the part held in RAM.[^status] `ru_minflt` counts page faults serviced without I/O, `ru_majflt` those that required I/O.[^getrusage] Allocating 1 GiB with NumPy and then writing one value per 4 KiB page:

```text
page size: 4096 bytes
start      VmSize   245004 kB  VmRSS    30088 kB
allocated  VmSize  1293584 kB  VmRSS    30100 kB
touched    VmSize  1293584 kB  VmRSS  1078736 kB  minor faults +1022
```

Allocation added 1 GiB of address space and no RAM; the first write to each page made it resident. Writing to 262,144 pages of 4 KiB cost only 1,022 minor faults because the kernel backed the array with 2 MiB **huge pages** (`AnonHugePages 1046528 kB` in `/proc/self/smaps_rollup`; transparent huge pages are in `madvise` mode on this machine).

### Overcommit

Because untouched pages cost nothing, Linux lets the total virtual memory promised exceed RAM plus swap. `/proc/sys/vm/overcommit_memory` selects the policy: 0, heuristic overcommit (the default); 1, always overcommit; 2, never overcommit, with a commit limit computed from RAM and swap. In mode 0 the check is weak, "leading to the risk of getting a process OOM-killed"; mode 1 exists for applications such as scientific codes with large sparse arrays.[^vm] On this machine (mode 0, 15.7 GiB RAM, no swap), `np.empty` of 12 GiB was accepted and `np.empty` of 64 GiB refused with `MemoryError`. A successful allocation is therefore a promise, not a reservation: the failure, if any, comes later, as a kill when pages are written.

### Swapping and the page cache

When RAM runs short, the kernel evicts pages. A clean page backed by a file can simply be dropped and read again later; an anonymous page (heap, stack) must first be written to a **swap area** on disk.[^csapp9] If the pages a program actively uses (its working set) exceed RAM, the system spends its time moving pages (thrashing): each access then costs a disk access, tens of microseconds instead of a hundred nanoseconds ([[Memory Hierarchy]]). The machine used here has no swap (`free -m` shows `Swap: 0`), so anonymous memory cannot be evicted at all and memory pressure ends in a kill rather than a slowdown. Conversely, RAM not used by processes holds recently read file pages (the page cache, the `buff/cache` column of `free`); it is given back on demand, which is why `free` reports an `available` figure larger than `free`.

### Memory-mapped files

A **shared** file mapping makes updates visible to other processes and carries them through to the file; a **private** mapping is copy-on-write and never modifies the file.[^mmap] Python's `mmap` objects behave both like a `bytearray` and like a file object.[^pymmap] Mapping a 400 MB toy genome (random bases, one byte each), slicing a 1 kb region and searching for a 12-mer from position 100,000,000:

```text
mapped 400 MB; GC(region) = 0.512; first hit at 145,079,571; RSS +43 MiB; major faults +2
```

The search scanned 45 MB of the file and the resident set grew by 43 MiB: the pages read, not the file size. Only two major faults were counted for those 43 MiB, so each fault brought in far more than one page.

### Diagnosing an out-of-memory kill

```mermaid
flowchart TD
    A["step failed"] --> B{"exit status 137<br/>or 'Killed'?"}
    B -- no --> Z["other failure:<br/>read stderr"]
    B -- yes --> C["kernel log: dmesg or journalctl -k<br/>'Out of memory' / 'Memory cgroup out of memory'"]
    C --> D["measure peak RSS<br/>(ru_maxrss, scheduler accounting)"]
    D --> E{"peak needed<br/>by the method?"}
    E -- yes --> F["request more memory<br/>or a bigger node"]
    E -- no --> G["reduce it: stream, chunk,<br/>smaller dtypes, mmap"]
```

The **OOM killer** picks its victim with a "badness" score from 0 to 1000, roughly the share of the allowed memory a process uses, adjustable per process through `/proc/PID/oom_score_adj`; when the trigger is a memory limit, the allowed memory is that limit.[^oomadj] Limits are set with control groups (cgroups), which organize processes into hierarchical groups whose resource usage can be limited and monitored; the memory controller limits process memory and swap.[^cgroups] How batch jobs and containers receive such limits is the subject of [[Job Scheduler]] and [[Container]]. Two experiments on the same script, `hog.py`:

```python
import numpy as np
chunks = []
for i in range(1, 9):
    chunks.append(np.ones(2**26 // 8))      # 64 MiB, written, so resident
    print(f"allocated {64 * i} MiB", flush=True)
```

```console
$ (ulimit -v 400000; python3 hog.py 2>&1 | grep -E "allocated|Error"; echo "exit status: ${PIPESTATUS[0]}")
allocated 64 MiB
allocated 128 MiB
numpy._core._exceptions._ArrayMemoryError: Unable to allocate 64.0 MiB for an array with shape (8388608,) and data type float64
exit status: 1
$ CG=/sys/fs/cgroup/memory/demo; mkdir -p $CG; echo $((256*1024*1024)) > $CG/memory.limit_in_bytes   # cgroup v1, as root
$ sh -c "echo \$\$ > $CG/cgroup.procs; exec python3 hog.py"; echo "exit status: $?"
allocated 64 MiB
allocated 128 MiB
allocated 192 MiB
/bin/bash: line 146: 24563 Killed                  sh -c "echo \$\$ > $CG/cgroup.procs; exec python3 hog.py"
exit status: 137
$ dmesg | grep "Killed process" | tail -1
[  304.718479] Memory cgroup out of memory: Killed process 24563 (python3) total-vm:506984kB, anon-rss:261200kB, file-rss:16608kB, shmem-rss:0kB, UID:0 pgtables:688kB oom_score_adj:0
```

`ulimit -v` caps the virtual memory available to the process[^bashulimit]: the allocation fails, Python raises an exception the program could catch, and the exit status is 1. The cgroup caps resident memory: allocation succeeds, the kill arrives later as `SIGKILL`, no Python code runs, and the status is $128 + 9 = 137$.

## Advanced (L3)

**Copy-on-write after `fork`.** Linux implements `fork` with copy-on-write pages: parent and child share frames until one of them writes, and only then is the page copied.[^fork] This is what makes `multiprocessing` with the `fork` start method cheap ([[Concurrency]]). CPython, however, stores a reference count in every object and updates it whenever the object is used ([[Python Object Model]]): a child that merely reads a list of 3 million small strings wrote to the pages holding them, and its private dirty memory rose from 1 MiB to 139 MiB (Exercise 5). A NumPy array is one object whose data buffer is not written by reading, so it stays shared.

**Huge pages and the TLB.** With 4 KiB pages, a random walk over gigabytes misses the TLB on most accesses, which adds a page-table walk to the memory latency measured in [[Memory Hierarchy]]. Huge pages (2 MiB here, `/sys/kernel/mm/transparent_hugepage/hpage_pmd_size`) cover 512 times more memory per translation and cut page faults, as the 1,022 faults above show.

**When to choose `mmap`.** Mapping helps for random access into large read-only files (indexes, reference sequences) and lets several processes share one copy through the page cache; it does not help a single sequential pass, which streaming reads already serve, and mapped access hides I/O errors and latency behind ordinary memory loads. Arrays larger than RAM are better processed in explicit chunks ([[Out-of-Core Computation]]).

## Mathematical representation

With page size $P = 2^p$ bytes, a virtual address $v$ splits into the virtual page number and the offset

$$\mathrm{VPN} = \left\lfloor v / P \right\rfloor, \qquad \mathrm{off} = v \bmod P,$$

and translation replaces the page number: $a_{\text{phys}} = \mathrm{PFN}(\mathrm{VPN}) \cdot P + \mathrm{off}$, where $\mathrm{PFN}$ is the page-table map from virtual page to physical frame (undefined for absent pages, which fault). With $P = 4096$, $p = 12$: the low 12 bits are the offset.

> [!tip] In plain words
> Like finding a line in a book by its page: divide the address by the page size; the whole part is the page number, the remainder is the place inside the page. With pages of 4,096 bytes, address 10,000 is on page 2, offset 1,808.

For a process at any time, $\text{RSS} \leq \text{VmSize}$, and the memory a job must be granted is $\max_t \text{RSS}(t)$, the **peak** resident set, not its average and not its virtual size.

## Computational representation

Demand paging and overcommit (Linux; reads `/proc/self`):

```python
import os, resource
import numpy as np

def mem():
    d = dict(line.split(":", 1) for line in open("/proc/self/status"))
    return f"VmSize {d['VmSize'].strip():>11}  VmRSS {d['VmRSS'].strip():>11}"

def minflt():
    return resource.getrusage(resource.RUSAGE_SELF).ru_minflt

print("page size:", os.sysconf("SC_PAGE_SIZE"), "bytes")
print("start     ", mem())
a = np.zeros(2**30 // 8)                    # 1 GiB of float64
print("allocated ", mem())
f0 = minflt()
a[::512] = 1.0                              # write one value in every 4 KiB page
print("touched   ", mem(), f" minor faults +{minflt() - f0}")
print([l.split(":")[0] + l.split(":")[1].rstrip() for l in open("/proc/self/smaps_rollup") if l.startswith("AnonHugePages")])
del a
print("freed     ", mem())
for gib in (12, 64):                        # this machine: 15.7 GiB of RAM, no swap
    try:
        b = np.empty(gib * 2**30, dtype=np.uint8)
        print(f"np.empty({gib} GiB) accepted:", mem()); del b
    except MemoryError as e:
        print(f"np.empty({gib} GiB) refused: {e}")
```

```text
page size: 4096 bytes
start      VmSize   245004 kB  VmRSS    30088 kB
allocated  VmSize  1293584 kB  VmRSS    30100 kB
touched    VmSize  1293584 kB  VmRSS  1078736 kB  minor faults +1022
['AnonHugePages   1046528 kB']
freed      VmSize   245004 kB  VmRSS    30160 kB
np.empty(12 GiB) accepted: VmSize 12827920 kB  VmRSS    30164 kB
np.empty(64 GiB) refused: Unable to allocate 64.0 GiB for an array with shape (68719476736,) and data type uint8
```

A memory-mapped toy genome, with the file evicted from the page cache first so that faults are real:

```python
import mmap
path = "/var/tmp/toy_genome.seq"            # 400 MB of random ACGT, one byte per base (toy)
rng = np.random.default_rng(1)
rng.choice(np.frombuffer(b"ACGT", dtype=np.uint8), size=400_000_000).tofile(path)
fd = os.open(path, os.O_RDONLY); os.fsync(fd)
os.posix_fadvise(fd, 0, 0, os.POSIX_FADV_DONTNEED); os.close(fd)   # drop it from the page cache

def rss_kb():
    return int(dict(l.split(":", 1) for l in open("/proc/self/status"))["VmRSS"].split()[0])

with open(path, "rb") as fh, mmap.mmap(fh.fileno(), 0, access=mmap.ACCESS_READ) as mm:
    r0, maj0 = rss_kb(), resource.getrusage(resource.RUSAGE_SELF).ru_majflt
    region = mm[250_000_000:250_001_000]    # a 1 kb "region query": a slice of the file
    gc = (region.count(b"G") + region.count(b"C")) / len(region)
    hit = mm.find(b"GAATTCGAATTC", 100_000_000)
    maj = resource.getrusage(resource.RUSAGE_SELF).ru_majflt - maj0
    print(f"mapped {len(mm) / 1e6:.0f} MB; GC(region) = {gc:.3f}; first hit at {hit:,};"
          f" RSS +{(rss_kb() - r0) / 1024:.0f} MiB; major faults +{maj}")
os.remove(path)
```

```text
mapped 400 MB; GC(region) = 0.512; first hit at 145,079,571; RSS +43 MiB; major faults +2
```

## Worked example

> [!example] Reading the kernel's verdict
> A pipeline step exits with status 137 and the kernel log holds the line shown in the Core section: `Memory cgroup out of memory: Killed process 24563 (python3) total-vm:506984kB, anon-rss:261200kB, file-rss:16608kB`.
>
> 1. **Who killed it.** 137 is $128 + 9$, `SIGKILL`; "Memory cgroup out of memory" says a group limit was reached, not the whole machine's RAM.
> 2. **How much it held.** `anon-rss` 261,200 kB is 255 MiB of heap: the 256 MiB limit. `total-vm` (495 MiB) is address space and irrelevant.
> 3. **What it needed.** The script was filling its fourth 64 MiB block when it died: it needs at least 256 MiB plus the interpreter, so about 300 MiB. Requesting 512 MiB fixes this run; but if the size grows with the input (a whole FASTQ in a list), the request will keep growing with it.
> 4. **Fix the method when possible.** Stream records instead of loading them (Exercise 4: 222 MiB versus 14 MiB peak for a 106 MB FASTQ), use compact dtypes ([[Integer Representation]]), process by chromosome or by chunk, or map read-only files.

## Common misconceptions

> [!warning] "`VIRT` or `VmSize` is the memory my program uses"
> It is the size of the address space, including untouched allocations and mapped files. Above, `VmSize` reached 12.8 GB while `VmRSS` stayed at 30 MB. Size memory requests on peak RSS.

> [!warning] "If the allocation succeeded, the memory is mine"
> Under the default heuristic overcommit, the kernel promises memory it may not have; the failure appears when the pages are written, as an OOM kill that no `try`/`except` can catch.

> [!warning] "`MemoryError` and 'Killed' are the same problem"
> `MemoryError` is a refused allocation (address-space limit, or an obviously impossible request): the program can report it and exit cleanly. "Killed" with status 137 is `SIGKILL` from the OOM killer: no cleanup runs, and partial output files may remain ([[Process (Computing)]]).

> [!warning] "Forked workers share the parent's data for free"
> Pages are shared until written, and in CPython reading an object writes its reference count. Large lists or dictionaries of Python objects are gradually copied into every worker; NumPy arrays and memory-mapped files stay shared.

## Exercises

> [!question] Exercise 1 (L2)
> A human reference of 3.1 Gb is stored one byte per base. How many 4 KiB pages does it occupy, how many 2 MiB pages, and how much memory would a 2-bit encoding save?

> [!success]- Solution
> $3.1 \times 10^9 / 4096 \approx 756\,836$ pages of 4 KiB, against $3.1 \times 10^9 / 2\,097\,152 \approx 1\,479$ huge pages: 512 times fewer translations to cache, which matters for random access. At 2 bits per base the sequence takes $3.1 \times 10^9 / 4 \approx 775$ MB instead of 3.1 GB, a factor of 4 ([[Integer Representation]]), at the cost of bit manipulation on every access and of a separate record for N runs.

> [!question] Exercise 2 (L2)
> After `b = np.empty(12 * 2**30, dtype=np.uint8)` the process shows `VmSize 12827920 kB`, `VmRSS 30164 kB`. Why was this not refused on a 15.7 GiB machine, and what happens if the program then executes `b[:] = 1`?

> [!success]- Solution
> In overcommit mode 0 only obvious overcommits are refused; 12 GiB is less than RAM, so the address space was granted without any page being allocated (RSS unchanged). `b[:] = 1` writes every page: RSS climbs towards 12 GiB. If the machine (or the job's cgroup) has less free memory than that, and there is no swap, the OOM killer ends a process, most likely this one, with `SIGKILL`. Had the request been 64 GiB, the heuristic would have refused it immediately with `MemoryError`.

> [!question] Exercise 3 (L2)
> A colleague reports: "my job runs for 3 hours, then dies with status 137; nothing in my log". List, in order, what you check and two fixes that do not involve more memory.

> [!success]- Solution
> (1) Decode 137 as $128 + 9$, `SIGKILL`. (2) Look for the kernel's OOM line (`dmesg`, `journalctl -k`) or the scheduler's job state, which tells whether a job limit or the node ran out. (3) Measure peak RSS on a smaller input (`resource.getrusage(...).ru_maxrss`, in kilobytes on Linux[^getrusage]) and see how it scales with input size. (4) A death after 3 hours suggests memory growing with the data processed: an accumulating list or dictionary, or a sort done in memory. Fixes: stream records and aggregate on the fly ([[Iterator]]); sort or join with external tools that spill to disk (`sort` in [[Unix Text Processing]]); process per chromosome; store numbers in typed arrays instead of Python objects.

> [!question] Exercise 4 (L3, computational)
> Measure the peak resident memory of counting the bases of a 106 MB toy FASTQ by (a) `readlines()` and (b) iterating over the file, each in a fresh interpreter.

> [!success]- Solution
> ```python
> import random, subprocess, sys
>
> random.seed(1)
> with open("reads.fq", "w") as f:                       # toy FASTQ: 500,000 reads of 100 bases
>     for i in range(500_000):
>         seq = "".join(random.choices("ACGT", k=100))
>         f.write(f"@r{i}\n{seq}\n+\n{'I' * 100}\n")
>
> peak = "import resource; print(f'{n} bases, peak RSS {resource.getrusage(resource.RUSAGE_SELF).ru_maxrss / 1024:.0f} MiB')"
> load = "lines = open('reads.fq').readlines(); n = sum(len(l) - 1 for l in lines[1::4]); " + peak
> stream = "n = sum(len(l) - 1 for i, l in enumerate(open('reads.fq')) if i % 4 == 1); " + peak
> for name, code in (("load all lines", load), ("stream lines  ", stream)):
>     out = subprocess.run([sys.executable, "-c", code], capture_output=True, text=True).stdout.strip()
>     print(name, "->", out)
> ```
> ```text
> load all lines -> 50000000 bases, peak RSS 222 MiB
> stream lines   -> 50000000 bases, peak RSS 14 MiB
> ```
> Same answer, 16 times less memory. Loading holds 2 million `str` objects (each with its header and reference, [[Python Object Model]]) and the list of references, about twice the file size; streaming holds one line at a time, so its peak is the interpreter's baseline whatever the file size. A fresh interpreter per measurement matters: `ru_maxrss` is a high-water mark and never decreases.

> [!question] Exercise 5 (L3)
> A parent process builds `data = [str(i) for i in range(3_000_000)]` and forks. The child only computes `sum(len(s) for s in data)`, yet its `Private_Dirty` memory (from `/proc/self/smaps_rollup`) goes from 1 MiB to 139 MiB. Explain, and propose two ways to keep the data shared.

> [!success]- Solution
> After `fork` the child shares all pages copy-on-write.[^fork] Iterating over the list increments and decrements the reference count stored inside every string object, which is a write; each page holding such an object is copied into the child, so the private memory grows by about the size of the objects touched (3 million small strings, about 50 bytes each). Ways to stay shared: store the data in a NumPy array (or `array`), a single object whose buffer is only read; or put it in a memory-mapped file that every worker maps read-only. With many workers the difference is multiplied: 8 workers would copy over 1 GiB here.

## Mastery checklist

- [ ] 1 Recognized: I can define page, page table, page fault, resident set, swap and memory mapping.
- [ ] 2 Understood: I can explain demand paging and overcommit, and why `VmSize` and `VmRSS` differ.
- [ ] 3 Practiced: I can measure RSS, page faults and peak memory from Python, and use `mmap` for random access to a large file.
- [ ] 4 Applied: I have diagnosed a real out-of-memory kill from its exit status and kernel log, and fixed it by sizing the request or changing the method.
- [ ] 5 Explained: I can teach copy-on-write and its interaction with reference counting, huge pages and the TLB, and when memory mapping does or does not help.

## References

[^csapp9]: [[Computer Systems - A Programmer's Perspective (Bryant)]], 3rd ed., ch. 9 "Virtual Memory".
[^mmap]: [[Linux man-pages]], `mmap(2)` (release 6.7).
[^status]: [[Linux man-pages]], `proc_pid_status(5)`.
[^getrusage]: [[Linux man-pages]], `getrusage(2)`.
[^vm]: [[Linux man-pages]], `proc_sys_vm(5)`, `/proc/sys/vm/overcommit_memory`.
[^oomadj]: [[Linux man-pages]], `proc_pid_oom_score_adj(5)`.
[^cgroups]: [[Linux man-pages]], `cgroups(7)`.
[^fork]: [[Linux man-pages]], `fork(2)`.
[^pymmap]: [[Python Documentation]], Library Reference, `mmap`.
[^bashulimit]: [[GNU Bash Reference Manual]], builtin `ulimit`.
