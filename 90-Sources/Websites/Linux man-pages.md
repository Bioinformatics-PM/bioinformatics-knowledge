---
aliases:
  - man-pages
  - Linux manual pages
tags:
  - type/source
  - domain/computer-science
  - level/L1
  - level/L2
  - level/L3
kind: website
tier: A
authors:
  - Linux man-pages project contributors
institution: The Linux man-pages project
year: 2024
edition: "6.7"
url: "https://www.kernel.org/doc/man-pages/"
access: free
---

# Linux man-pages

> [!abstract]
> The manual pages of the Linux kernel's user-space interface and of the GNU C library: system calls (section 2), library functions (3), file formats and `/proc` files (5), overviews (7) and administration commands such as the dynamic loader (8).

## Why this source

When a job is killed for memory, a tool fails to find a shared library or a process forks, the precise behavior is defined by the kernel and the C library, and these pages are where it is documented, page by page, with the kernel version in which each feature appeared. Distributions ship them (Debian and Ubuntu package them as `manpages` and `manpages-dev`), so the version installed on a server matches what `man` shows there.

## Coverage

Pages checked in this pass, in release 6.7 (read from the Ubuntu 24.04 `manpages` and `manpages-dev` packages; the search order of `ld.so(8)` also checked by web search against the Debian, Ubuntu and Arch copies):

| Page | Content | Vault notes |
|---|---|---|
| `ld.so(8)` | Dynamic linker: search order for a dependency without a slash (`DT_RPATH` if no `DT_RUNPATH`, then `LD_LIBRARY_PATH`, `DT_RUNPATH`, `/etc/ld.so.cache`, default directories), the `$ORIGIN` token, secure-execution mode | [[Compilation and Linking]] |
| `mmap(2)` | Creating a mapping in the virtual address space; `MAP_SHARED` and `MAP_PRIVATE` (copy-on-write) | [[Virtual Memory]] |
| `fork(2)` | Copy-on-write implementation of `fork` | [[Virtual Memory]], [[Concurrency]] |
| `getrusage(2)` | `ru_maxrss` (maximum resident set size, in kilobytes), `ru_minflt` and `ru_majflt` (page faults without and with I/O) | [[Virtual Memory]] |
| `proc_sys_vm(5)` | `overcommit_memory` modes 0 (heuristic, default), 1 (always overcommit) and 2 (never overcommit, `CommitLimit`); `panic_on_oom`; `drop_caches` | [[Virtual Memory]] |
| `proc_pid_oom_score_adj(5)`, `proc_pid_status(5)` | OOM-killer badness score from 0 to 1000 and its adjustment; `VmSize` and `VmRSS` | [[Virtual Memory]] |
| `cgroups(7)` | Control groups: hierarchical groups of processes whose resource usage can be limited and monitored; the memory controller (v1 and v2) | [[Virtual Memory]], [[Container]], [[Job Scheduler]] |

Cited in [[Virtual Memory]], [[Concurrency]] and [[Compilation and Linking]].

## How to use it

- L1 to L2: `man 5 proc`, `man 2 mmap` and `man 8 ld.so` on any Linux machine, or the online copies; read the DESCRIPTION and NOTES sections first.
- Check the release: man-pages 6.x split the long `proc(5)` page into one page per file (`proc_sys_vm(5)`, `proc_pid_status(5)`).

## Caveats

- Documents Linux and glibc; other Unix systems (macOS) behave differently on several of these points.
- Minimized server images (containers, some cloud images) omit the pages: read them online or install the packages.
- The project home URL was not opened in this pass (web fetching blocked); the release number and the page contents above come from the distribution packages.
