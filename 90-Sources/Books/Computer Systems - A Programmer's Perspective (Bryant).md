---
aliases:
  - CS:APP
  - CSAPP
  - Bryant and O'Hallaron
tags:
  - type/source
  - domain/computer-science
  - level/L2
  - level/L3
kind: book
tier: S
authors:
  - Randal E. Bryant
  - David R. O'Hallaron
institution: Carnegie Mellon University
year: 2016
edition: "3rd"
url: "https://csapp.cs.cmu.edu/3e/about.html"
access: paid
---

# Computer Systems - A Programmer's Perspective (Bryant)

> [!abstract]
> The reference textbook on how a computer system looks from the programmer's side: data representation, machine code, the memory hierarchy, linking, processes, virtual memory, system I/O, networking and concurrency, written for Carnegie Mellon's introductory systems course.

## Why this source

Most operating-systems books are written for people who will build an operating system; this one is written for people who write programs on top of one, which is the bioinformatician's position. It explains why a program is fast or slow (caches and locality), why it runs out of memory (virtual memory), why it fails to start (linking and shared libraries) and why its threads give wrong answers (concurrency), with measured examples and many exercises with solutions. Its companion site gives the table of contents, labs and errata.

## Coverage

Citation: Bryant RE, O'Hallaron DR. *Computer Systems: A Programmer's Perspective*, 3rd ed. Pearson (ISBN 9780134092669). Chapters verified in this pass (web search: publisher pages and companion site):

| Part | Content | Vault notes |
|---|---|---|
| Ch. 6 "The Memory Hierarchy" | Storage technologies, locality, cache memories, writing cache-friendly code | [[Memory Hierarchy]] |
| Ch. 7 "Linking" | Compiler drivers, object files, symbol resolution, static and shared libraries, dynamic linking | [[Compilation and Linking]] |
| Ch. 9 "Virtual Memory" | Address spaces, pages and page tables, page faults, memory mapping, dynamic memory allocation | [[Virtual Memory]] |
| Ch. 12 "Concurrent Programming" | Concurrency with processes, I/O multiplexing and threads; shared variables, synchronization, races and deadlocks; thread-level parallelism on multi-core machines | [[Concurrency]], [[Parallel Computing]] |

The book has 12 chapters in three parts; the other chapters (data representation, machine-level programs, processor architecture, optimization, exceptional control flow, system I/O, network programming) were not checked in detail.

Cited in [[Memory Hierarchy]], [[Virtual Memory]], [[Concurrency]], [[Parallel Computing]] and [[Compilation and Linking]].

## How to use it

- L2: read chapters 6, 7 and 9 alongside [[Memory Hierarchy]], [[Compilation and Linking]] and [[Virtual Memory]]; do the practice problems, whose solutions are at the end of each chapter.
- L2 to L3: chapter 12 with [[Concurrency]] and [[Parallel Computing]].
- The examples are in C on x86-64 Linux: read them with a compiler at hand and rerun them.

## Caveats

- Paid textbook; the companion site offers labs and errata, not the text.
- Year given is the copyright year of the 3rd edition as listed by Pearson; a Global Edition with a different ISBN exists, and its section numbering may differ.
- Verified in this pass: authors, edition, ISBN, the companion site URL, the chapter titles and topics listed above. Section numbers were not verified, so the vault cites chapters only.
