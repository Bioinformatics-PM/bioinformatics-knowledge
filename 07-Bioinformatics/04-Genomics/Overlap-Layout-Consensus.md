---
aliases:
  - OLC
  - OLC Assembly
  - Overlap Graph Assembly
  - Assemblage chevauchement-agencement-consensus
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Genome Assembly]]"
  - "[[Hamiltonian Path]]"
  - "[[Directed Graph]]"
  - "[[K-mer]]"
  - "[[Hash Table]]"
  - "[[Hamming Distance]]"
related:
  - "[[De Bruijn Graph]]"
  - "[[Shortest Common Superstring]]"
  - "[[NP-Completeness]]"
  - "[[Long-Read Assembly]]"
  - "[[Edit Distance]]"
  - "[[Inverted Index]]"
  - "[[Binomial Distribution]]"
  - "[[Graph Traversal]]"
projects: []
sources:
  - "[[Bioinformatics Algorithms (Compeau)]]"
  - "[[Myers 2005 - The Fragment Assembly String Graph]]"
  - "[[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]]"
  - "[[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]]"
  - "[[Introduction to Algorithms (Cormen)]]"
---

# Overlap-Layout-Consensus

> [!abstract]
> Overlap-layout-consensus assembles a genome in three steps: find which reads overlap, order them along the genome by following the overlaps, and vote base by base among the stacked reads; the ordering step is a Hamiltonian path problem in general, which is why practical versions simplify the overlap graph first.

## Problem

- **Input**: reads $r_1, \dots, r_N$ (here all of length $L$, from one strand), a minimum overlap length $\ell_{\min}$ and a maximum mismatch rate $\varepsilon$ tolerated in an overlap.
- **Output**: contigs, each a consensus string with its **layout**, the list of reads and their offsets.
- **Biological use**: de novo assembly when reads are long relative to the repeats, as with Sanger reads and long reads ([[Long-Read Assembly]]). Miller and colleagues review the overlap/layout/consensus approach, with the Newbler and Celera assemblers among their examples, next to the de Bruijn graph approach for short reads.[^miller]

## Intuition

Lay the reads on a table. Two reads that share a long suffix-prefix match probably come from neighbouring places in the genome, so draw an arrow from the first to the second (**overlap**). Following the arrows orders the reads along the genome (**layout**). Stacked at their offsets, the reads form columns, and a majority vote in each column outvotes isolated sequencing errors (**consensus**).[^compeau]

```mermaid
flowchart LR
    R["Reads"] --> O["Overlap<br/>candidate pairs via shared k-mers,<br/>then suffix-prefix check"]
    O --> G["Overlap graph<br/>(reads = nodes)"]
    G --> T["Transitive reduction<br/>(string graph)"]
    T --> L["Layout<br/>unambiguous chains = unitigs"]
    L --> C["Consensus<br/>majority vote per column"]
    C --> K["Contigs"]
```

## Mathematical formulation

**Overlap.** Read $v$ follows read $u$ at offset $d$, $0 < d < L$, if their overlap of length $o = L - d$ satisfies

$$o \ge \ell_{\min} \quad\text{and}\quad \mathrm{Ham}\big(u[d, L),\, v[0, o)\big) \le \varepsilon\, o,$$

where $\mathrm{Ham}$ counts mismatching positions ([[Hamming Distance]]). The **overlap graph** has the reads as vertices and an edge $u \to v$ labelled $d_{uv}$ for each overlap (the smallest $d$, i.e. the longest overlap, if several pass).

> [!tip] In plain words
> Two conditions for $v$ to continue $u$: the common stretch is long enough, and the end of $u$ and the beginning of $v$ disagree on at most a fraction $\varepsilon$ of it. With 40 bases in common and 5 %, up to 2 differences.

**Layout as a Hamiltonian path.** If every read is in the genome once and overlaps are exact, the order of the reads along the genome is a path that visits every vertex exactly once: a [[Hamiltonian Path]].[^compeau] Deciding whether a graph has one is NP-complete,[^clrs] so no efficient exact algorithm is known ([[NP-Completeness]]).

**Transitive reduction.** If $u \to v$, $v \to w$ and $u \to w$ with $d_{uw} = d_{uv} + d_{vw}$, the edge $u \to w$ adds no layout information: it is **transitive**. Removing all transitive edges gives Myers's **string graph**, computable in expected linear time.[^myers]

**Unitigs.** After reduction, an edge $u \to v$ is **unambiguous** when it is the only edge leaving $u$ and the only edge entering $v$. A maximal chain of unambiguous edges is a unitig: its layout is certain. Contigs are unitigs.

**Consensus.** For a layout $\{(r, p_r)\}$ (read $r$ at offset $p_r$), column $j$ receives the bases $r[j - p_r]$ of the reads covering it, and the consensus is

$$c_j = \arg\max_{b \in \{A, C, G, T\}} \big|\{ r : p_r \le j < p_r + L,\ r[j - p_r] = b \}\big|.$$

> [!tip] In plain words
> A vote. In each column, look at all the reads that cover it, count each base (that is what the bars do), and keep the most frequent one. With G, G, T, G, G, the consensus is G and the isolated error disappears.

## Algorithm

```text
OLC(reads, k, l_min, eps):
  # Overlap
  index <- map from each k-mer to the (read, position) pairs containing it
  for each k-mer, for each pair of hits (u, i), (v, j) with i >= j:
      candidate (u, v, d = i - j)
  for each candidate: keep u -> v (offset d) if overlap >= l_min and mismatches <= eps * overlap
  drop duplicate reads (d = 0)
  # Layout
  remove every u -> w explained by u -> v -> w with matching offsets
  start a chain at each read not reached by an unambiguous edge
  extend while the current read has one successor that has one predecessor
  # Consensus
  for each chain: stack reads at cumulative offsets, take the majority base per column
```

## Complexity

| Step | Naive | As implemented here, or in practice |
|---|---|---|
| Overlap | all $N(N-1)$ ordered pairs, $O(N^2 L)$ with Hamming (more with alignment) | index $O(NL)$, then $O(PL)$ for $P$ candidate pairs |
| Transitive reduction | $O\big(\sum_u \sum_{v \in \mathrm{succ}(u)} \deg^+(v)\big)$ | expected linear time[^myers] |
| Layout | exact Hamiltonian path, $O(2^N N^2)$ by dynamic programming | unitigs, $O(N + \lvert E \rvert)$ |
| Consensus | $O(NL)$ | $O(NL)$ |
| Best known alternative | [[De Bruijn Graph]]: no pairwise overlaps; $O(NL)$ to build from k-mers[^pevzner] | |

## Implementation

Standard library only. The simulation keeps the true read starts to evaluate the result, never to assemble.

```python
import math
import random
from collections import Counter, defaultdict


def simulate_reads(genome, n_reads, read_len, error_rate, rng):
    """Reads at random positions with substitution errors; starts are kept only to evaluate the result."""
    reads, starts = [], []
    for _ in range(n_reads):
        s = rng.randrange(len(genome) - read_len + 1)
        read = [b if rng.random() >= error_rate else rng.choice([x for x in "ACGT" if x != b])
                for b in genome[s:s + read_len]]
        reads.append("".join(read))
        starts.append(s)
    return reads, starts


def find_overlaps(reads, k, min_overlap, max_mismatch_rate):
    """Overlap step for reads of equal length: k-mer index -> candidate offsets -> Hamming check.
    Returns edges {(u, v): offset of v in u}, duplicate reads, and the number of candidate pairs."""
    index = defaultdict(list)
    for rid, r in enumerate(reads):
        for i in range(len(r) - k + 1):
            index[r[i:i + k]].append((rid, i))
    candidates = set()
    for hits in index.values():
        for u, i in hits:
            for v, j in hits:
                if u != v and i >= j:
                    candidates.add((u, v, i - j))
    edges, contained = {}, set()
    for u, v, d in candidates:
        olap = len(reads[u]) - d
        if olap < min_overlap:
            continue
        mismatches = sum(a != b for a, b in zip(reads[u][d:], reads[v]))
        if mismatches > max_mismatch_rate * olap:
            continue
        if d == 0:                                   # same start: v is contained in u (a duplicate)
            contained.add(max(u, v))
        elif (u, v) not in edges or d < edges[(u, v)]:
            edges[(u, v)] = d
    edges = {(u, v): d for (u, v), d in edges.items() if u not in contained and v not in contained}
    return edges, contained, len({(u, v) for u, v, _ in candidates})


def transitive_reduction(edges):
    """Remove u -> w whenever u -> v -> w exists with consistent offsets (string graph idea)."""
    succ = defaultdict(dict)
    for (u, v), d in edges.items():
        succ[u][v] = d
    removed = {(u, w) for u in succ for v, d_uv in succ[u].items()
               for w, d_vw in succ.get(v, {}).items() if succ[u].get(w) == d_uv + d_vw}
    return {e: d for e, d in edges.items() if e not in removed}


def layout(edges, read_ids):
    """Layout step: follow unambiguous edges (one out, one in) into chains of (read, offset)."""
    succ, pred = defaultdict(list), defaultdict(list)
    for (u, v), d in edges.items():
        succ[u].append((v, d))
        pred[v].append(u)

    def continues(u):
        return len(succ[u]) == 1 and len(pred[succ[u][0][0]]) == 1

    chains = []
    for s in read_ids:
        if len(pred[s]) == 1 and continues(pred[s][0]):
            continue                                   # s is inside a chain, not its first read
        chain, pos, u = [(s, 0)], 0, s
        while continues(u):
            v, d = succ[u][0]
            pos += d
            chain.append((v, pos))
            u = v
        chains.append(chain)
    return chains


def consensus(chain, reads):
    """Consensus step: majority vote in each column of the layout."""
    length = max(pos + len(reads[r]) for r, pos in chain)
    columns = [Counter() for _ in range(length)]
    for r, pos in chain:
        for i, b in enumerate(reads[r]):
            columns[pos + i][b] += 1
    return "".join(col.most_common(1)[0][0] for col in columns)


def assemble(reads, k=15, min_overlap=30, max_mismatch_rate=0.1):
    edges, contained, n_cand = find_overlaps(reads, k, min_overlap, max_mismatch_rate)
    reduced = transitive_reduction(edges)
    kept = [r for r in range(len(reads)) if r not in contained]
    chains = layout(reduced, kept)
    return [consensus(c, reads) for c in chains], chains, edges, reduced, contained, n_cand


rng = random.Random(5)
genome = "".join(rng.choices("ACGT", k=2000))      # invented genome
reads, starts = simulate_reads(genome, 200, 100, 0.01, rng)
contigs, chains, edges, reduced, contained, n_cand = assemble(reads)
n = len(reads)
raw_errors = sum(sum(a != b for a, b in zip(r, genome[s:s + 100])) for r, s in zip(reads, starts))
print(f"reads {n}, ordered pairs {n * (n - 1):,}, candidate pairs {n_cand:,}, "
      f"overlaps {len(edges)}, after reduction {len(reduced)}, contained {len(contained)}")
for contig, chain in zip(contigs, chains):
    s0 = starts[chain[0][0]]
    errs = sum(a != b for a, b in zip(contig, genome[s0:s0 + len(contig)]))
    print(f"contig: {len(chain)} reads, {len(contig)} bp, genome {s0}-{s0 + len(contig)}, mismatches {errs}")
print(f"errors in raw reads: {raw_errors} in {n * 100:,} bases")
print(f"orders of {n} reads: a number with {len(str(math.factorial(n)))} digits")
```

```text
reads 200, ordered pairs 39,800, candidate pairs 1,638, overlaps 1296, after reduction 193, contained 6
contig: 194 reads, 1996 bp, genome 1-1997, mismatches 0
errors in raw reads: 191 in 20,000 bases
orders of 200 reads: a number with 375 digits
```

Two hundred reads with 191 sequencing errors become one 1,996 bp contig with no error. The k-mer index tested 1,638 candidate pairs instead of 39,800; 1,296 overlaps passed, and transitive reduction left 193 edges for 194 distinct reads: exactly a chain. Six reads with the same start as another were dropped as duplicates. With a strict tolerance, `assemble(reads, max_mismatch_rate=0.05)`, the same data fragment into 15 contigs: overlaps missed because of errors leave transitive edges in place, and every leftover edge is a branch.

## Worked example

> [!example] Five reads, one sequencing error (invented)
> Genome `ATGGCGTGCAATGCCTAGGCTTACGATC` (28 bp). Reads of 12 bp start at 0, 4, 8, 12 and 16; read 1 carries an error, A → T at genome position 10. Parameters $k = 4$, $\ell_{\min} = 4$, $\varepsilon = 0.15$ (at most 1 mismatch in an 8 bp overlap).
>
> ```python
> g = "ATGGCGTGCAATGCCTAGGCTTACGATC"        # invented, 28 bp
> tiny = [g[p:p + 12] for p in (0, 4, 8, 12, 16)]
> tiny[1] = tiny[1][:6] + "T" + tiny[1][7:]  # sequencing error at genome position 10 (A -> T)
> contigs, chains, edges, reduced, _, _ = assemble(tiny, k=4, min_overlap=4, max_mismatch_rate=0.15)
> print("edges:", sorted(edges.items()))
> print("after reduction:", sorted(reduced.items()))
> for r, pos in chains[0]:
>     print(" " * pos + tiny[r])
> print(contigs[0], contigs[0] == g)
> ```
>
> ```text
> edges: [((0, 1), 4), ((0, 2), 8), ((1, 2), 4), ((1, 3), 8), ((2, 3), 4), ((2, 4), 8), ((3, 4), 4)]
> after reduction: [((0, 1), 4), ((1, 2), 4), ((2, 3), 4), ((3, 4), 4)]
> ATGGCGTGCAAT
>     CGTGCATTGCCT
>         CAATGCCTAGGC
>             GCCTAGGCTTAC
>                 AGGCTTACGATC
> ATGGCGTGCAATGCCTAGGCTTACGATC True
> ```
>
> 1. **Overlap.** Seven edges: each read overlaps the next by 8 bp (offset 4) and the one after by 4 bp (offset 8). The edge $0 \to 1$ passes with one mismatch (the error) in 8 bases.
> 2. **Transitive reduction.** $0 \to 2$ (offset 8) equals $0 \to 1 \to 2$ ($4 + 4$), so it is removed; likewise $1 \to 3$ and $2 \to 4$. Four edges remain, a single chain.
> 3. **Layout.** Offsets accumulate: 0, 4, 8, 12, 16.
> 4. **Consensus.** Column 10 holds `A` (read 0), `T` (read 1) and `A` (read 2): the vote gives `A`, and the contig equals the genome. With only two reads in that column the vote would tie: consensus needs depth.

## Limitations

> [!warning] Repeats longer than the reads
> Reads inside a repeat overlap reads from every copy, so the reads at repeat borders get two successors or two predecessors and chains stop there (Exercise 4). OLC cannot resolve a repeat that no read spans; it can only refuse to guess.

> [!warning] What this implementation leaves out
> - **Both strands.** Real reads come from either strand ([[Shotgun Sequencing]]); each read must also be compared as its reverse complement, and the graph records which end of each read overlaps which (Exercise 6).
> - **Containment.** Reads of different lengths can lie entirely inside others; contained reads are removed before layout and used only in the consensus.
> - **Indels.** Long reads have insertion and deletion errors, so overlaps must be found by alignment ([[Edit Distance]], [[Sequence Alignment]]), not by Hamming distance at a fixed offset.
> - **Scale.** Even with an index, the number of candidate pairs grows with the square of the local depth, and short reads give many reads per base: the motivation for the de Bruijn reformulation.[^pevzner]

## Variants and successors

- **Greedy assembly.** Repeatedly merge the pair of reads (or contigs) with the best overlap. Miller and colleagues review greedy short-read assemblers such as SSAKE, SHARCGS and VCAKE.[^miller] It is fast but merges wrong pairs at repeats.
- **String graph.** Myers's overlap graph without transitive edges, the cleaned layout graph used above.[^myers]
- **De Bruijn graph.** Replace reads by their k-mers and overlaps by $(k-1)$-letter shifts: the genome becomes an Eulerian path, found in linear time, and no pairwise overlaps are computed ([[De Bruijn Graph]], [[Eulerian Path]]).[^pevzner]
- **Long-read assembly.** With reads of tens of kilobases, overlap graphs return, because each read spans most repeats and there are relatively few reads ([[Long-Read Assembly]]).

## Exercises

> [!question] Exercise 1 (L2)
> Find the longest suffix-prefix overlap of `GTACCGATTC` followed by `GATTCAAGTC`, first exactly, then allowing at most 20% mismatches with $\ell_{\min} = 4$.

> [!success]- Solution
> Exact: the suffix `GATTC` equals the prefix `GATTC`, overlap 5, offset $d = 10 - 5 = 5$. Allowing mismatches changes nothing here: for overlap lengths 6 to 9 the suffix and prefix differ in 5, 7, 8 and 7 positions, far above 20%. The overlap graph gets one edge, with $d = 5$.

> [!question] Exercise 2 (L2)
> The simulation had 200 reads. How many layouts would brute force examine, and how many states the $O(2^N N)$ dynamic program? Scale both to $10^6$ reads, and compare with the all-pairs overlap count.

> [!success]- Solution
> Brute force: $200!$, a number with 375 digits (code output). The dynamic program over subsets has $2^{200} \times 200 \approx 3 \times 10^{62}$ states. For $10^6$ reads both are astronomical ($2^{10^6}$ has about 301,030 digits), whereas all-pairs overlap testing is "only" $10^{12}$ pairs. So the exponential layout is the real wall: practical OLC never solves the Hamiltonian path; it reduces the graph until the layout is forced (unitigs) and leaves the rest as contig ends.

> [!question] Exercise 3 (L2)
> Reads $a, b, c, d$ have overlaps $a \to b$ (offset 3), $b \to c$ (4), $a \to c$ (7), $c \to d$ (2), $b \to d$ (6) and $a \to d$ (10). Perform the transitive reduction and give the layout offsets.

> [!success]- Solution
> $a \to c$: $3 + 4 = 7$, transitive. $b \to d$: $4 + 2 = 6$, transitive. $a \to d$: $3 + 4 + 2 = 9 \neq 10$, and no two-step path gives 10 ($a \to b \to d = 9$, $a \to c \to d = 9$), so it is **not** removed: an inconsistent offset signals an error or a repeat and leaves $a$ with two successors. If the offset were 9, $a \to d$ would be removed (via $a \to c \to d$ once $a \to c$ is considered), the chain would be $a, b, c, d$ at offsets 0, 3, 7, 9.

> [!question] Exercise 4 (L3, Python)
> Insert a 150 bp repeat twice into an invented genome (three unique 600 bp segments), sequence it with 210 reads of 100 bp at 1% error, assemble, and count contigs and branching reads.

> [!success]- Solution
> ```python
> rng = random.Random(5)
> rep = "".join(rng.choices("ACGT", k=150))
> parts = ["".join(rng.choices("ACGT", k=600)) for _ in range(3)]
> genome_r = parts[0] + rep + parts[1] + rep + parts[2]
> reads_r, starts_r = simulate_reads(genome_r, 210, 100, 0.01, rng)
> contigs_r, chains_r, _, reduced_r, _, _ = assemble(reads_r)
> succ = Counter(u for u, _ in reduced_r)
> pred = Counter(v for _, v in reduced_r)
> print(f"repeat genome {len(genome_r)} bp: {len(contigs_r)} contigs, lengths {sorted(len(c) for c in contigs_r)}, "
>       f"reads with 2+ successors {sum(1 for c in succ.values() if c > 1)}, with 2+ predecessors {sum(1 for c in pred.values() if c > 1)}")
> ```
> Output: `repeat genome 2100 bp: 4 contigs, lengths [160, 664, 677, 769], reads with 2+ successors 1, with 2+ predecessors 1`. The repeat (150 bp) is longer than the reads (100 bp): the reads entering it from the two copies converge on the same repeat reads (a read with two predecessors) and leave it towards two different flanks (a read with two successors). Layout stops at both branch points, leaving three unique contigs and one collapsed repeat contig of 160 bp.

> [!question] Exercise 5 (L3, Python)
> With a per-base error rate of 1%, what is the probability that at least half the reads in a column are wrong, at depths 3, 5 and 10? Why is this an upper bound on the consensus error?

> [!success]- Solution
> ```python
> eps = 0.01
> for d in (3, 5, 10):
>     p_wrong = sum(math.comb(d, j) * eps**j * (1 - eps)**(d - j) for j in range((d + 1) // 2, d + 1))
>     print(f"depth {d}: P(at least half the reads wrong) = {p_wrong:.1e}")
> ```
> Output: `3.0e-04`, `9.9e-06`, `2.4e-08` for depths 3, 5 and 10 ([[Binomial Distribution]]). It is an upper bound because wrong bases must also agree to outvote the correct one: substitution errors spread over three other bases. Consensus error falls exponentially with depth, which is how 191 read errors became 0 contig errors in the simulation.

> [!question] Exercise 6 (L3)
> Explain how to extend the algorithm to reads from both strands, and why each contig then appears twice.

> [!success]- Solution
> Add the reverse complement of every read to the read set (or test each pair in both relative orientations) and record, for each overlap, which end of each read is involved: a read can be followed by another read or by that read's reverse complement. The graph is then symmetric: every path has a mirror path through the reverse complements, spelling the reverse complement of its contig. Assemblers either keep one of each mirrored pair or use a bidirected graph with one node per read.

## Mastery checklist

- [ ] 1 Recognized: I can state the three steps of OLC and the graph they work on.
- [ ] 2 Understood: I can explain why the exact layout is a Hamiltonian path, why it does not scale, and how transitive reduction and unitigs avoid it.
- [ ] 3 Practiced: I can implement overlap finding with a k-mer index, transitive reduction, unitig layout and majority consensus, and test it on simulated reads.
- [ ] 4 Applied: I assembled a real small genome (or a long-read data set) with an overlap-based assembler and inspected where its contigs end.
- [ ] 5 Explained: I can compare OLC with de Bruijn assembly for short and long reads, including errors, strands, containment and repeats.

## References

[^compeau]: [[Bioinformatics Algorithms (Compeau)]], chapter "How Do We Assemble Genomes?".
[^miller]: [[Miller 2010 - Assembly Algorithms for Next-Generation Sequencing Data]], *Genomics* 95(6):315-327 (overlap/layout/consensus versus de Bruijn graphs; SSAKE, SHARCGS, VCAKE, Newbler, Celera Assembler).
[^clrs]: [[Introduction to Algorithms (Cormen)]], NP-completeness of the Hamiltonian cycle problem.
[^myers]: [[Myers 2005 - The Fragment Assembly String Graph]], *Bioinformatics* 21(Suppl 2):ii79-ii85.
[^pevzner]: [[Pevzner 2001 - An Eulerian Path Approach to DNA Fragment Assembly]], *PNAS* 98(17):9748-9753.
