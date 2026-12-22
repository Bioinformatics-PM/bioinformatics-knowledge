---
aliases:
  - Repeat Annotation
  - Soft-Masking
  - Hard-Masking
  - Masquage des répétitions
tags:
  - type/technique
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Transposable Element]]"
  - "[[Smith-Waterman Algorithm]]"
  - "[[FASTA Format]]"
  - "[[Genome Assembly]]"
related:
  - "[[Low-Complexity Region]]"
  - "[[Gene Annotation]]"
  - "[[Assembly Quality Assessment]]"
  - "[[Profile Hidden Markov Model]]"
  - "[[BED Format]]"
  - "[[Genomic Coordinate System]]"
  - "[[Reference Genome]]"
  - "[[Jukes-Cantor Model]]"
projects: []
sources:
  - "[[RepeatMasker]]"
  - "[[Galaxy Training Network - Training Material]]"
---

# Repeat Masking

> [!abstract]
> Repeat masking finds the transposable elements, simple repeats and low-complexity stretches of a genome by comparing it with a library of known repeats, then marks them (in lowercase or as `N`) so that gene finders and similarity searches do not mistake them for genes or matches.

## Purpose

Eukaryotic assemblies contain a large, variable fraction of repeated sequence ([[Transposable Element]]). Repeat masking answers two questions at once: **where are the repeats and what are they** (an annotation of families, classes and divergences), and **which bases should downstream tools treat with suspicion** (a masked copy of the sequence).[^rm][^gtnrm]

## Why it matters

- **Gene annotation.** Many annotation tools have trouble locating genes in unmasked genomes; masking is described as an essential first step before structural annotation pipelines, which take a soft-masked genome as input ([[Gene Annotation]]).[^gtnrm] Without it, old ORFs of LINE-1 elements and endogenous retroviruses end up inside predicted genes.[^rm]
- **Similarity searches.** Low-complexity DNA (poly-purine or poly-pyrimidine stretches, very AT- or GC-rich regions) produces spurious database matches, especially in ungapped BLASTN searches; RepeatMasker masks it by default ([[Low-Complexity Region]]).[^rm]
- **Files you already use.** Reference FASTA files often carry repeats in lowercase, and genome browsers display the repeat annotation as a track; knowing how it was made tells you what lowercase means ([[Reference Genome]]).
- **Biology.** The annotation itself is data: repeat content, families and divergence from the consensus date transposon activity ([[Transposable Element#Dating copies]]).

## Principle

**Search against a library.** RepeatMasker aligns the query sequence against a library of repeat consensus sequences, or of profile HMMs, and reports every match above a score threshold.[^rm] Several search engines can do the comparison: RMBlast (a BLASTN variant with substitution matrices and complexity-adjusted scoring, the recommended default), crossmatch (an implementation of the Smith-Waterman-Gotoh algorithm), ABBLAST, and NHMMER (profile HMM search against Dfam).[^rm] The alignments are local alignments in the sense of [[Smith-Waterman Algorithm|Smith-Waterman]]; with profile HMMs they become searches with a [[Profile Hidden Markov Model]].

**Conservative thresholds.** The default cutoff score for interspersed repeats is 225 (300 for one low-complexity LINE-1 search, 180 for very old families such as MIR and LINE2), because masking one short interesting region is judged more harmful than missing a few hard-to-find matches; false matches cluster near the cutoff.[^rm]

**Best matches only.** Overlapping hits are resolved: a match is not reported if its region of the query is over 80 % or 90 % contained in a higher-scoring match.[^rm]

**Libraries.** RepeatMasker is distributed without a repeat library: it uses the Dfam database through the FamDB tool for species-specific libraries, RepBase data under licence, or any user-supplied FASTA or HMM file.[^rm] A generic library misses lineage-specific families: in the Galaxy tutorial on a fungal genome, masking with a generic (human) library missed at least about 28 % of the repeated content found by the de novo tool Red; a library tailored to the species, built with tools such as RepeatModeler, takes from hours to days to compute.[^gtnrm]

**Simple repeats and low complexity.** Alongside interspersed repeats, RepeatMasker masks microsatellites (di- to pentameric and some hexameric units, ignoring runs shorter than 20 bp) and low-complexity DNA; for example a 100 bp stretch is masked when it is more than 87 % AT or more than 89 % GC.[^rm] Satellites and other tandem repeats are the domain of Tandem Repeats Finder, which RepeatMasker requires as a dependency.[^rm]

**Three ways to mark.** By default repeats are replaced by `N` (**hard-masking**); options give `X`, or lowercase with the rest in capitals (**soft-masking**).[^rm] Hard-masking is destructive, since the bases are lost; for annotation, soft-masking is the right choice, because annotation tools mostly ignore lowercase regions but tolerate genes that partly overlap them.[^gtnrm]

## Protocol overview

```mermaid
flowchart LR
    A["assembly<br/>FASTA"] --> L1["de novo repeat library<br/>(e.g. RepeatModeler)"]
    D["curated library<br/>Dfam / RepBase"] --> L["species library"]
    L1 --> L
    A --> RM["RepeatMasker search<br/>RMBlast, crossmatch or nhmmer"]
    L --> RM
    RM --> P["resolve overlaps,<br/>join fragments (IDs)"]
    P --> O[".out annotation<br/>.tbl summary"]
    P --> M[".masked FASTA<br/>N or lowercase"]
    M --> G["gene annotation<br/>(soft-masked input)"]
```

## Data produced

- **`.masked`**: the input sequence with repeats masked.[^rm]
- **`.out`**: one line per match, ordered by query and start: Smith-Waterman score (usually complexity adjusted), percent divergence (mismatches/(matches + mismatches)), percent deleted and inserted bases, query name, begin and end (1-based), bases left in the query after the match, strand (`C` for a match to the reverse complement of the consensus), repeat name, class/family, the matched positions in the consensus, and an ID that links fragments of the same insertion. For `C` matches the three consensus columns are written in the order (left), end, begin. An asterisk flags a match partly overlapped by a higher-scoring one.[^rm]
- **`.tbl`**: a summary of the number of elements, bases and percentage of the sequence per class (SINEs, LINEs, LTR elements, DNA elements, unclassified, simple repeats, low complexity).[^rm]

## Analysis

1. Convert `.out` coordinates to 0-based half-open intervals for interval tools ([[BED Format]], [[Genomic Coordinate System]]).
2. Merge overlapping intervals before summing: the masked fraction is a union, not a sum.
3. Summarize by class and family; plot the divergence of copies from their consensus to see waves of transposition ([[Transposable Element#Dating copies]]).
4. Decide what to mask for each downstream use: everything for primer design or BLAST, interspersed repeats only (no low-complexity masking) for gene prediction.[^rm]

## Advanced (L3)

**Masking and gene prediction pull in opposite directions.** The RepeatMasker manual lists the problems of predicting genes in masked DNA: low-complexity masking can hide trinucleotide repeats in coding regions (use `-nolow`), the tail ends of some coding regions derive from transposable elements, genuine polyadenylation signals often lie in repeats so 3' UTRs get overestimated, and the polypyrimidine tract of an acceptor splice site can sit inside a repeat. It recommends running predictions on unmasked DNA as well and comparing.[^rm] Soft-masking is the practical compromise: predictors avoid seeding genes in lowercase but may extend into it.[^gtnrm]

**Over-masking is an error too.** Masking more is not always better: some tools or libraries classify large gene families as repeats, and only manual curation of the library corrects that.[^gtnrm] Conversely, an unmasked region is not proven unique: low-copy repeats absent from the library stay unmasked.[^rm]

**Nested insertions.** Transposable elements insert into older ones, so one ancestral element is often split into fragments; RepeatMasker's ProcessRepeats step defragments them and gives the pieces a shared ID, from which the order of insertions can be read (Worked example).[^rm] The `-div` option restricts masking to repeats below a divergence from their consensus, that is, to younger copies; for example, during assembly of Alu-rich regions the manual suggests masking only Alus less than 15 % diverged.[^rm]

## Mathematical representation

Let a query sequence of length $n$ contain $r$ runs of `N` (unknown bases) of total length $n_N$, and let the reported matches occupy 0-based half-open intervals $[a_j, b_j)$, $j = 1, \dots, m$.

- **Masked bases**: $M = \left| \bigcup_j [a_j, b_j) \right| \le \sum_j (b_j - a_j)$, with equality only if no two matches overlap. The masked fraction reported per sequence is $M / n$, or $M / (n - n_N)$ when long `N` runs are excluded.[^rm]
- **Divergence**: for an aligned copy with $x$ mismatches and $y$ matching aligned bases, $p = x / (x + y)$; indels are reported separately and do not enter $p$.[^rm] The [[Jukes-Cantor Model]] turns $p$ into an estimated number of substitutions per site, $K = -\tfrac{3}{4} \ln\!\left(1 - \tfrac{4}{3} p\right)$, from which [[Transposable Element]] derives copy ages.
- **Masking functions**: for a base $s_i$ inside a masked interval, soft-masking maps $s_i \mapsto \operatorname{lower}(s_i)$ and is invertible (uppercase recovers the sequence); hard-masking maps $s_i \mapsto \mathtt{N}$ and is not.

## Computational representation

Parse the first `.out` example of the RepeatMasker manual (seven real lines from the documentation of a human region), convert to 0-based intervals, compute the masked length and the divergence-derived $K$, then mask an invented toy sequence both ways.

```python
import math
from collections import defaultdict

# The first example of the RepeatMasker manual (section 3.1), seven .out lines
OUT = """\
  207 18.4 18.4  0.0  Human     75437 75485 (924515) C L2c    LINE/L2        (48) 3339  3282 101
 1264 28.1 13.8  1.8  Human     75513 76236 (923764) + L2a    LINE/L2        2401 3210 (216) 102
  354 15.8  2.2  4.8  Human     76278 76399 (923601) + MER67A LTR/ERV1          1  119 (347) 103
 1039 19.6  9.4  3.7  Human     76411 76779 (923221) C MSTC   LTR/ERVL-MaLR   (1)  427     1 104
 1321 19.2  1.8  1.8  Human     76804 77089 (922911) + MER31A LTR/ERV1        200  485   (0) 105
  369 26.4  9.1  2.0  Human     77098 77240 (922760) + L2a    LINE/L2        3235 3387   (0) 102
  190 37.9  4.8  1.3  Human     77340 77486 (922514) C L2c    LINE/L2       (252) 3212  3061 101"""

def parse_out_line(line):
    f = line.split()
    strand = "-" if f[8] == "C" else "+"
    # consensus columns: '+' -> begin end (left); 'C' -> (left) end begin
    r_begin, r_end = (f[11], f[12]) if strand == "+" else (f[13], f[12])
    return {"score": int(f[0]), "div": float(f[1]), "query": f[4],
            "start0": int(f[5]) - 1, "end": int(f[6]),          # 1-based closed -> 0-based half-open
            "qlen": int(f[6]) + int(f[7].strip("()")),
            "strand": strand, "repeat": f[9], "cls": f[10].split("/")[0],
            "rep_begin": int(r_begin), "rep_end": int(r_end), "id": int(f[14])}

hits = [parse_out_line(l) for l in OUT.splitlines()]

def union_length(intervals):
    total, end = 0, -1
    for s, e in sorted(intervals):
        s = max(s, end)
        if e > s:
            total, end = total + e - s, e
    return total

masked = union_length([(h["start0"], h["end"]) for h in hits])
by_class = defaultdict(int)
for h in hits:
    by_class[h["cls"]] += h["end"] - h["start0"]
print("masked bp:", masked, "of", hits[0]["qlen"], "| by class:", dict(by_class))

def jukes_cantor(p):
    return -0.75 * math.log(1 - 4 * p / 3)

for h in hits:
    print(f'{h["id"]} {h["repeat"]:7s} {h["strand"]} query [{h["start0"]}, {h["end"]}) '
          f'consensus {h["rep_begin"]}-{h["rep_end"]} div {h["div"]}% K={jukes_cantor(h["div"] / 100):.3f}')

def mask(seq, intervals, soft=True):
    """Soft-mask (lowercase) or hard-mask (N) 0-based half-open intervals."""
    s = list(seq)
    for a, b in intervals:
        for i in range(a, b):
            s[i] = s[i].lower() if soft else "N"
    return "".join(s)

toy = "ATGCCGTAGGCTAAAAAAAAAAAAAAAAAAAAGGCATCGATCG"     # invented, poly-A stretch at [12, 32)
print(mask(toy, [(12, 32)]))
print(mask(toy, [(12, 32)], soft=False))
```

Output:

```text
masked bp: 1840 of 1000000 | by class: {'LINE': 1063, 'LTR': 777}
101 L2c     - query [75436, 75485) consensus 3282-3339 div 18.4% K=0.211
102 L2a     + query [75512, 76236) consensus 2401-3210 div 28.1% K=0.352
103 MER67A  + query [76277, 76399) consensus 1-119 div 15.8% K=0.177
104 MSTC    - query [76410, 76779) consensus 1-427 div 19.6% K=0.227
105 MER31A  + query [76803, 77089) consensus 200-485 div 19.2% K=0.222
102 L2a     + query [77097, 77240) consensus 3235-3387 div 26.4% K=0.325
101 L2c     - query [77339, 77486) consensus 3061-3212 div 37.9% K=0.528
ATGCCGTAGGCTaaaaaaaaaaaaaaaaaaaaGGCATCGATCG
ATGCCGTAGGCTNNNNNNNNNNNNNNNNNNNNGGCATCGATCG
```

The query length comes from `end + (left)`: 1,000,000 bp for every line, a consistency check worth running on any parser. The soft-masked string still uppercases back to the original; the hard-masked one cannot be recovered.

## Worked example

> [!example] Reading nested insertions from the `.out` example
> The manual interprets these seven lines as an L2a LINE inserted into an L2c LINE, after which MER67A, MSTC and MER31A LTR retrotransposons inserted into the L2a.[^rm] The columns show how:
> 1. **IDs pair the fragments.** ID 101 (L2c) appears at query 75,437 and 77,340, ID 102 (L2a) at 75,513 and 77,098: each element was cut in two by something inserted later.
> 2. **The consensus positions agree.** The two L2a pieces cover consensus 2401-3210 and 3235-3387 in increasing order on the `+` strand: one copy, interrupted. The two L2c pieces are on the `C` strand, so the consensus runs backwards along the query: 3282-3339 first, then 3061-3212.
> 3. **Containment gives the order.** The L2a lies inside the L2c, so it came later; MER67A, MSTC and MER31A lie between the two L2a pieces, so they came after the L2a.
> 4. **Divergence agrees in part.** The host L2 pieces are more diverged (26-38 %) than the LTR elements (16-20 %), as expected for older insertions; the 18.4 % of the short first L2c piece shows that divergence of short fragments is noisy.

## Limitations and biases

> [!warning] What masking cannot do
> - **It finds only what the library contains.** Families missing from the library stay unmasked; species-specific libraries change the result substantially.[^gtnrm]
> - **Scores are not comparable across runs.** Matrices depend on repeat age and GC level, and complexity adjustment is sometimes off, so Smith-Waterman scores are not directly comparable.[^rm]
> - **Old and short copies are hard.** Highly diverged fragments fall below the cutoff; simple repeats inside interspersed repeats are hidden in their annotation, such as poly-A tails of Alu and LINE-1.[^rm]
> - **Masking changes biology downstream.** Coding exons, UTRs and splice signals can overlap repeats, so masking can truncate or hide gene structures.[^rm]

## Common misconceptions

> [!warning] "Masked bases are removed from the genome"
> Soft-masked bases are still there, in lowercase, and many tools ignore case; hard-masked ones are replaced by `N`, which keeps the coordinates but loses the sequence. Know which one your FASTA uses.[^rm][^gtnrm]

> [!warning] "Unmasked means unique"
> Low-copy repeats absent from the library are unmasked; design primers and probes as if no repeat filtering had been done.[^rm]

> [!warning] "The more of the genome is masked, the better the masking"
> Over-masking hides genes, for example members of large gene families classified as repeats.[^gtnrm] Masking is tuned to the next analysis.

> [!warning] "Repeat masking and low-complexity filtering are the same thing"
> Interspersed repeats are found by similarity to a library of known families; low-complexity regions are found from composition alone ([[Low-Complexity Region]]). RepeatMasker does both by default, and `-nolow` or `-noint` keeps only one of them.[^rm]

## History and variants

RepeatMasker was developed by Arian Smit and Robert Hubley (cited as Smit, Hubley and Green) and is now open source; version 4.2.6 works with Dfam 4.0 through FamDB.[^rm] Its developers maintained the RepeatMasker edition of the RepBase libraries, as co-editors of RepBase Update, until 2019; RepBase now requires a licence, and RepeatMasker is distributed for use with the open Dfam database of consensus sequences and profile HMMs.[^rm] De novo tools build libraries for new species without prior knowledge: RepeatModeler, REPET, or Red, which detects repeats from the sequence alone without classifying them.[^gtnrm]

## Exercises

> [!question] Exercise 1 (L2)
> Choose hard-masking, soft-masking or no masking for (a) gene prediction with an annotation pipeline, (b) a BLASTN search of contigs against a nucleotide database, (c) designing PCR primers, and justify each choice.

> [!success]- Solution
> (a) Soft-masking: the pipeline avoids starting genes in repeats but can still extend exons into lowercase; hard-masking would delete exon pieces that overlap repeats.[^gtnrm] (b) Masked (hard or soft with the search's lowercase filtering on): repeats and low-complexity DNA produce spurious hits.[^rm] (c) Masked, then pick primers in uppercase regions, while remembering that unmasked does not mean unique.[^rm]

> [!question] Exercise 2 (L2)
> In the `.out` line `207 18.4 18.4 0.0 Human 75437 75485 (924515) C L2c LINE/L2 (48) 3339 3282 101`, give the 0-based half-open interval, the length, the strand, the consensus positions matched, and what 18.4 in the third column means.

> [!success]- Solution
> `[75436, 75485)`, 49 bp, minus strand (`C`: match to the reverse complement of the consensus). For a `C` line the consensus columns read (left), end, begin: consensus positions 3282 to 3339 matched, with 48 consensus bases beyond the match. The third column is the percentage of bases opposite a gap in the query (deleted bp): 18.4 % of this short alignment is deletion.[^rm]

> [!question] Exercise 3 (L2, Python)
> Two masking runs report intervals `[(100, 400), (350, 600), (900, 1000)]` on a 2,000 bp sequence (invented). Compute the masked fraction correctly, then show what summing the lengths would give.

> [!success]- Solution
> ```python
> runs = [(100, 400), (350, 600), (900, 1000)]
> print(union_length(runs) / 2000, sum(e - s for s, e in runs) / 2000)
> # 0.3 0.325
> ```
> The first two intervals overlap by 50 bp; summing counts them twice. Merge before you count, as the `.tbl` summary does with the masked bases.[^rm]

> [!question] Exercise 4 (L3, Python)
> Using `hits` from the code above, emulate `-div 20`: keep only matches less than 20 % diverged from their consensus. Which elements remain, how many bases are masked, and why would one restrict masking to young repeats?

> [!success]- Solution
> ```python
> young = [h for h in hits if h["div"] < 20]
> print([h["repeat"] for h in young], union_length([(h["start0"], h["end"]) for h in young]))
> # ['L2c', 'MER67A', 'MSTC', 'MER31A'] 826
> ```
> The three LTR elements and the short first L2c fragment remain, 826 of 1,840 bp. Young copies are the most similar to each other, so they cause most read-mapping and assembly ambiguity; old diverged copies are effectively unique sequence. The manual recommends this kind of restriction (only Alus below 15 % divergence) when masking for assembly of Alu-rich regions.[^rm]

> [!question] Exercise 5 (L3)
> You annotate a newly assembled insect genome. Masking with the Dfam library of a distant model insect covers 18 % of the assembly; Red, a de novo tool, flags 41 % (invented numbers). Explain the gap and propose a masking strategy before annotation.

> [!success]- Solution
> The library lacks the lineage-specific families of this species, so many copies go undetected, as in the Galaxy fungal example where a generic library missed at least about 28 % of the repeat content.[^gtnrm] Build a species library de novo (for example with RepeatModeler), remove from it families that match known protein-coding gene families to avoid over-masking, combine it with curated Dfam families, run RepeatMasker with soft-masking, and inspect the annotation of a few well-known genes for masked exons.[^gtnrm][^rm]

## Mastery checklist

- [ ] 1 Recognized: I can say what repeat masking produces and the difference between soft- and hard-masking.
- [ ] 2 Understood: I can explain library-based detection, score cutoffs, overlap resolution and why gene annotation wants a soft-masked genome.
- [ ] 3 Practiced: I can parse `.out` lines, convert coordinates, merge intervals and compute masked fractions and divergences in Python.
- [ ] 4 Applied: I soft-masked a real assembly (for example in the Galaxy tutorial), with a generic and a species-specific library, and compared the masked fractions.
- [ ] 5 Explained: I can teach the trade-off between under- and over-masking, the masking pitfalls for gene prediction, and how nested insertions are read from the output.

## References

[^rm]: [[RepeatMasker]], program manual (`repeatmasker.help`, version 4.2.6): 0 "Basic input and output", 1.2 options effecting which repeats get masked (`-nolow`, `-noint`, `-div`, `-cutoff`), 1.4 "Output and formatting" (`-xsmall`, `-x`), 2.3 "Repeat databases", 2.5 "Selectivity and matches to coding sequences", 2.6 "Simple repeats and low complexity DNA", 3.1 "The annotation (.out) file", 3.3 "The summary (.tbl) file", 4.4 "Use in gene prediction and other applications"; README (search engines, libraries).
[^gtnrm]: [[Galaxy Training Network - Training Material]], topic "Genome Annotation", tutorial "Masking repeats with RepeatMasker" (why mask before annotation, hard versus soft-masking, Red versus RepeatMasker with a generic library, tailored libraries, over-masking of gene families).
