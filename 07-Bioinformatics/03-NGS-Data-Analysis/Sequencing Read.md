---
aliases:
  - Read
  - Sequence Read
  - NGS Read
  - Lecture de séquençage
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[DNA Sequencing]]"
  - "[[Next-Generation Sequencing]]"
  - "[[Sequencing Library Preparation]]"
  - "[[FASTQ Format]]"
  - "[[Reverse Complement]]"
related:
  - "[[Base Calling]]"
  - "[[Phred Quality Score]]"
  - "[[Paired-End Read]]"
  - "[[Demultiplexing]]"
  - "[[Read Quality Control]]"
  - "[[Read Trimming]]"
  - "[[Read Mapping]]"
  - "[[Long-Read Sequencing]]"
  - "[[SAM Format]]"
  - "[[Reverse Transcription]]"
projects:
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Shendure 2008 - Next-Generation DNA Sequencing]]"
  - "[[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]]"
  - "[[Goodwin 2016 - Coming of Age - Ten Years of Next-Generation Sequencing Technologies]]"
  - "[[Wenger 2019 - Accurate Circular Consensus Long-Read Sequencing Improves Variant Detection and Assembly of a Human Genome]]"
  - "[[Cock 2010 - The Sanger FASTQ File Format]]"
  - "[[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]]"
  - "[[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]]"
  - "[[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]]"
  - "[[GA4GH hts-specs]]"
  - "[[Galaxy Training Network - Training Material]]"
---

# Sequencing Read

> [!abstract]
> A sequencing read is the string of bases, with one quality per base, that a sequencer reports for one stretch of one library molecule; its length, the strand it copies and whether it comes alone or in a pair are set by the platform and the library, and every later analysis step relies on them.

## Definition

A **sequencing read** is the base sequence a sequencer infers for one template: on cyclic short-read platforms, a cluster of identical copies of one library fragment read over a series of cycles; on single-molecule platforms, one molecule.[^shendure][^goodwin] It is stored with one estimated error probability per base, as one record of a [[FASTQ Format|FASTQ]] file.[^cock] Three attributes describe it: its **length**, its **orientation** (the strand of the template, hence of the genome, that it copies, always written 5' → 3'), and its **layout** (a single read, or one of the two reads of a [[Paired-End Read|pair]]).

## Why it matters

- **It is the unit of NGS data.** Quality control, trimming, mapping, duplicate marking and counting all work read by read ([[Read Quality Control]], [[Read Mapping]]). A 30-fold human genome in 2 × 150 reads is about $3 \times 10^8$ pairs ([[Next-Generation Sequencing]], Exercise 4), so per-read code must stream.
- **Length decides what can be resolved.** A read lying inside a repeat longer than itself cannot be placed uniquely; long reads span repeats that short reads cannot ([[DNA Sequencing]], [[Long-Read Sequencing]]).[^goodwin]
- **Orientation is noise or information.** In a DNA library the strand a read copies is random; in a stranded RNA library it says which strand was transcribed.[^levin] Mappers try both orientations and record the strand (SAM flag 0x10).[^sam]
- **Read type sets the parameters of every tool** in [[10-genomic-pipeline]]: single or paired mode, expected insert size, strandedness, adapter sequence to trim.

## Core (L2)

![[sequencing-read-layouts.svg]]

### Length

- **Cyclic short reads** (Illumina): one base per cycle, so the read length is the number of cycles, the same for every read of a run: tens to a few hundred bases.[^shendure][^goodwin] The first human genome sequenced this way used paired 35-base reads.[^bentley] Reads become shorter only through processing, when adapters or low-quality ends are trimmed ([[Read Trimming]]).
- **Single-molecule long reads** (PacBio, Oxford Nanopore): the read follows the molecule, so lengths vary from read to read and are summarized by a distribution (mean, N50, see Mathematical representation).[^goodwin] PacBio circular consensus reads averaged 13.5 kb at 99.8 % accuracy in 2019.[^wenger]

### Insert and read

A short read starts at the boundary between adapter and insert, where the sequencing primer anneals ([[Sequencing Library Preparation]]). Comparing the insert size $I$ with the read length $L$ gives two cases (panels A and B):

- $I \ge L$: the read holds the first $L$ bases of the insert; the rest is not read, unless the mate reads it from the other end (panel C).
- $I < L$: after $I$ bases the polymerase continues into the adapter, so the last $L - I$ bases are adapter (**read-through**). Such a read matches the genome only once the adapter is removed.

The insert size distribution is fixed during library preparation, by fragmentation and size selection, not by the sequencer.[^head]

### Orientation

A read is written 5' → 3' along the strand it copies. Which genomic strand that is depends on the library:

- **Unstranded libraries** (most DNA-seq, unstranded RNA-seq): a fragment can be captured in either orientation, so read 1 matches the `+` or the `-` strand of the reference with probability 1/2 each.
- **Stranded RNA libraries**: the protocol fixes which cDNA strand is read; with the dUTP method, read 1 is antisense to the transcript ([[Reverse Transcription#Stranded and unstranded libraries]]).[^levin]
- **Amplicon libraries**: every read of an amplicon starts at one of its two primers, so reads pile up at identical start positions by construction ([[Amplicon Sequencing]]).

In a [[SAM Format|SAM]] file every alignment is written on the forward genomic strand: a read that matched the `-` strand is stored reverse-complemented, with flag 0x10.[^sam] The FASTQ record keeps the read as sequenced.

### Layout

| Layout | Reads per fragment | Files | What it adds |
|---|---|---|---|
| Single-end | 1 | one FASTQ | one window on each fragment |
| Paired-end | 2, from opposite ends and strands | two FASTQ files, records in the same order (R1, R2) | two windows at a roughly known distance: mapping in repeats, structural variants ([[Paired-End Read]])[^bentley][^gtn] |
| Index reads | 1 or 2 short extra reads | separate reads | the sample of origin, one index per adapter in double indexing ([[Demultiplexing]])[^kircher] |

### Platform and library, together

| | Cyclic short reads | Single-molecule long reads |
|---|---|---|
| Template of one read | a clonal cluster grown from one fragment[^bentley] | one molecule[^goodwin] |
| Length set by | the number of cycles, equal for all reads[^shendure] | the molecule, variable[^goodwin] |
| Second look at the molecule | read 2 from the other end[^bentley] | repeated passes of a circular molecule, combined into a consensus read[^wenger] |
| Per-base accuracy | high[^goodwin] | lower per pass; consensus reads comparable to short reads[^goodwin][^wenger] |
| Error types | why they differ: [[Base Calling]] | |

## Advanced (L3)

- **Read, template, molecule.** The SAM specification calls the sequenced molecule a *template* and each read of it a *segment*; a pair is a template with two segments (flag 0x1).[^sam] A read is therefore not a molecule: several reads can come from copies of one molecule ([[Duplicate Read]]), and one molecule can give several reads (a pair, or the passes of a circular consensus).[^wenger] Counting assays assume one read per molecule; [[Library Complexity]] measures how far that holds.
- **Reads as a sample of the genome.** With an ideal library, read start positions are a random sample of genome positions, and the depth at a position follows a Poisson model ([[Sequencing Coverage]]). Departures from this model (GC bias, amplicon pile-ups, duplicates) are what [[Read Quality Control]] looks for.
- **Strand at the pair level.** For paired reads the informative unit is the fragment: read 1 and read 2 copy opposite strands, so "the strand of the read" means the strand of read 1 by convention, which is how stranded counting tools state their setting ([[Reverse Transcription]]).
- **Length statistics of long reads.** Long-read yield is dominated by the longest reads, so a length-weighted statistic (N50) describes it better than the mean; filtering short reads removes many reads but few bases (Exercise 4).

## Mathematical representation

- **Fragment and read.** Let $g \in \Sigma^G$ be the genome, $\Sigma = \{A, C, G, T\}$. A fragment is the interval $[a, a + I)$ with strand $\sigma \in \{+, -\}$; its template is $t = g[a, a + I)$ if $\sigma = +$ and $t = \mathrm{rc}(g[a, a + I))$ if $\sigma = -$, with $\mathrm{rc}$ the [[Reverse Complement]]. With adapter $\alpha$, the read of length $L$ is
$$r = (t\,\alpha)[0, L),$$
which holds $\min(I, L)$ insert bases and $\max(0, L - I)$ adapter bases.
  > [!tip] In plain words
  > Put the adapter right after the fragment and read the first $L$ letters. With a fragment of 100 bases and a read of 150, the last 50 letters come from the adapter, not from the genome.
- **Placement.** For an error-free read with $I \ge L$: if $\sigma = +$, $r = g[a, a + L)$; if $\sigma = -$, $\mathrm{rc}(r) = g[a + I - L, a + I)$. A minus-strand read therefore maps to the **right** end of its fragment, with leftmost mapped coordinate $a + I - L$.
- **Strand.** Unstranded library: $P(\sigma = +) = 1/2$. Stranded library: read 1 antisense to the transcript with probability $s$, close to 1 for a good dUTP library ([[Reverse Transcription#Mathematical representation]]).
- **Yield and length.** For $n$ reads of lengths $L_1, \dots, L_n$: yield $Y = \sum_k L_k$, mean $\bar{L} = Y / n$. The **N50** is the largest $\ell$ such that reads of length $\ge \ell$ hold at least half the yield: $\sum_{k : L_k \ge \ell} L_k \ge Y/2$. It weights each read by its bases.

## Computational representation

A simulator of single-end reads from an invented genome, with random strands and 10 % short inserts, and a placer that tries the read and its reverse complement (exact matching only, as a stand-in for [[Read Mapping]]):

```python
import random

COMPLEMENT = str.maketrans("ACGT", "TGCA")
ADAPTER = "GGGCCCAAATTTGGGCCCAA"          # invented adapter, not a real kit sequence


def reverse_complement(seq):
    return seq.translate(COMPLEMENT)[::-1]


def sequence_read(genome, start, insert_size, strand, length, adapter=ADAPTER):
    """Read of the fragment genome[start:start + insert_size], primed at the 5' end of `strand`.

    Past the end of a short insert the polymerase copies the adapter (read-through)."""
    insert = genome[start:start + insert_size]
    if strand == "-":
        insert = reverse_complement(insert)
    return (insert + adapter)[:length]


def place(read, genome):
    """Exact placement of a read: 0-based position on the + strand, and the strand it matches."""
    i = genome.find(read)
    if i >= 0:
        return i, "+"
    j = genome.find(reverse_complement(read))
    return (j, "-") if j >= 0 else (None, None)


def n50(lengths):
    """Largest L such that reads of length >= L hold at least half of all bases."""
    total, acc = sum(lengths), 0
    for length in sorted(lengths, reverse=True):
        acc += length
        if 2 * acc >= total:
            return length


rng = random.Random(1)
genome = "".join(rng.choice("ACGT") for _ in range(20_000))     # invented genome
counts = {"+": 0, "-": 0, "unplaced": 0}
for _ in range(1_000):
    insert = rng.randint(60, 99) if rng.random() < 0.1 else rng.randint(250, 350)
    start = rng.randrange(len(genome) - insert)
    strand = rng.choice("+-")                  # unstranded DNA library
    read = sequence_read(genome, start, insert, strand, 100)
    pos, s = place(read, genome)
    counts[s if s else "unplaced"] += 1
print(counts)

read = sequence_read(genome, 500, 70, "-", 100)
print(read[:70] == reverse_complement(genome[500:570]), read[70:])
print(place(read, genome), place(read[:70], genome))

long_reads = [2_100, 35_000, 8_700, 15_400, 950, 22_800, 4_300, 11_200]   # invented lengths (bp)
print(sum(long_reads) / len(long_reads), n50(long_reads))
```

```text
{'+': 450, '-': 455, 'unplaced': 95}
True GGGCCCAAATTTGGGCCCAA
(None, None) (500, '-')
12556.25 22800
```

The placed reads split evenly between strands, as an unstranded library predicts. The 95 unplaced reads are the read-through reads (inserts of 60 to 99 bp, drawn 10 % of the time): the 70-bp insert read carries 30 adapter bases and matches nowhere until the adapter is cut, after which it maps to the minus strand at position 500. Real mappers tolerate mismatches and clip read ends, but adapter left in reads still costs mapping rate and creates false mismatches ([[Read Trimming]]).

## Worked example

> [!example] Placing reads from both strands (invented sequences)
> Genome, positions 1 to 20: `TTACGGATCCAGTTGCAAGT`. Fragment: positions 3 to 14, $I = 12$: `ACGGATCCAGTT`. Read length $L = 8$.
> 1. **Fragment captured on `+`.** Read = first 8 bases = `ACGGATCC`. It occurs in the genome at position 3: plus strand, leftmost coordinate 3.
> 2. **Fragment captured on `-`.** Template = $\mathrm{rc}$(`ACGGATCCAGTT`) = `AACTGGATCCGT`; read = `AACTGGAT`. It does not occur in the genome as written; its reverse complement `ATCCAGTT` occurs at positions 7 to 14: minus strand, leftmost coordinate $a + I - L = 3 + 12 - 8 = 7$, the right end of the fragment.
> 3. **In SAM**, the second read would be stored as `ATCCAGTT` with POS 7 and flag 0x10; in FASTQ it stays `AACTGGAT`.
> 4. **Short insert.** With $I = 5$ (`ACGGA`) and $L = 8$, the read is `ACGGA` followed by the first 3 adapter bases: `ACGGAGGG` with the toy adapter, and only its first 5 bases come from the genome.

## Common misconceptions

> [!warning] "A read is a piece of the reference's `+` strand"
> In an unstranded library about half the reads copy the `-` strand. The FASTQ keeps them as sequenced; a SAM file shows them reverse-complemented, flagged 0x10.[^sam] Code that searches only the read as written misses half of the data.

> [!warning] "The read length is the fragment length"
> For cyclic short reads the length is the number of cycles:[^shendure] the fragment is usually longer (its middle is not read) or, for short inserts, shorter (the read runs into the adapter). Only single-molecule reads follow the molecule length.[^goodwin]

> [!warning] "One read is one molecule"
> Amplification copies molecules before sequencing, so several reads can come from one molecule ([[Duplicate Read]]); a pair is two reads of one molecule, and a circular consensus read combines many passes of one molecule.[^wenger]

> [!warning] "In RNA-seq, read 1 has the sequence of the transcript"
> Only for some stranded protocols. With the dUTP method read 1 is antisense; in an unstranded library its orientation is random.[^levin]

## Exercises

> [!question] Exercise 1 (L2)
> With the genome of the worked example, `TTACGGATCCAGTTGCAAGT`, place the read `GCAACTGG`: strand, leftmost coordinate, and the coordinates of the fragment end it was read from.

> [!success]- Solution
> `GCAACTGG` does not occur as written. Its reverse complement is `CCAGTTGC`, found at positions 9 to 16. The read copies the `-` strand; leftmost coordinate 9. A minus-strand read starts at the right end of its fragment, so the fragment ends at position 16 and extends leftward from there.

> [!question] Exercise 2 (L2)
> Run A gives 400 million read pairs of 2 × 150; run B gives 3 million long reads with a mean length of 15 kb. Compute the yield of each and the mean depth on a genome of $3.1 \times 10^9$ bp (data given for the exercise). Which run would you choose to call single-nucleotide variants in unique sequence, and which to resolve a 20-kb segmental duplication?

> [!success]- Solution
> A: $4 \times 10^8 \times 300 = 1.2 \times 10^{11}$ bases (120 Gb), depth about 38.7×. B: $3 \times 10^6 \times 1.5 \times 10^4 = 4.5 \times 10^{10}$ bases (45 Gb), depth about 14.5×. For SNVs in unique sequence, A: more depth of accurate reads.[^goodwin] For the duplication, B: a short read or pair inside a 20-kb repeat cannot be placed, a 15-kb read anchored in unique flanking sequence often can ([[DNA Sequencing]]).

> [!question] Exercise 3 (L2)
> In a dUTP stranded RNA-seq library, a gene lies on the `-` strand of the reference. On which strand do read 1 and read 2 of its fragments map? What would you see in an unstranded library?

> [!success]- Solution
> Read 1 is antisense to the transcript.[^levin] The transcript has the sequence of the `-` strand, so read 1 maps to `+`; read 2, from the opposite strand of the fragment, maps to `-`. In an unstranded library both orientations appear in equal proportions, and the strand of the gene cannot be read from the reads.

> [!question] Exercise 4 (L3, Python)
> With the invented long-read lengths of the code above, compute the number of reads, yield, mean and N50 before and after discarding reads shorter than 5 kb. Then find a set of read lengths whose N50 is smaller than its mean.

> [!success]- Solution
> ```python
> long_reads = [2_100, 35_000, 8_700, 15_400, 950, 22_800, 4_300, 11_200]
> kept = [x for x in long_reads if x >= 5_000]
> for name, reads in (("all", long_reads), (">= 5 kb", kept)):
>     print(name, len(reads), sum(reads), sum(reads) / len(reads), n50(reads))
> print(n50([1] * 1000 + [2]), (1000 + 2) / 1001)
> ```
> Output: `all 8 100450 12556.25 22800`, `>= 5 kb 5 93100 18620.0 22800`, `1 1.000999000999001`. The filter removes 3 of 8 reads but only 7.3 % of the bases; the mean jumps from 12.6 to 18.6 kb while the N50 does not move, because it depends on the long reads that hold the yield. N50 is usually above the mean, but not always: 1,000 reads of length 1 and one of length 2 give N50 = 1 below the mean 1.001.

> [!question] Exercise 5 (L3)
> In the simulation above, predict how many reads stay unplaced if the read length is 50 instead of 100, and if 20 % of inserts are drawn between 60 and 99 bp. What does the result say about choosing the read length for a library with short inserts?

> [!success]- Solution
> With $L = 50$, every insert (at least 60 bp) is longer than the read: no read-through, and all error-free reads are placed. With 20 % short inserts and $L = 100$, about 200 of 1,000 reads carry adapter. Read cycles beyond the insert size buy adapter, not genome: the read length should match the insert size distribution of the library ([[Sequencing Library Preparation]]), and any read-through must be trimmed ([[Read Trimming]]).

## Mastery checklist

- [ ] 1 Recognized: I can define a read and name its length, orientation and layout.
- [ ] 2 Understood: I can explain why short-read length is fixed and long-read length varies, what read-through is, and how the library sets the strand of read 1.
- [ ] 3 Practiced: I can place reads from both strands by hand and in Python, and compute yield, depth, mean length and N50.
- [ ] 4 Applied: in [[10-genomic-pipeline]], I record the read layout, length and strandedness of a real dataset and set the tools' parameters from them.
- [ ] 5 Explained: I can explain the difference between read, template and molecule, and choose a read type for a given biological question.

## References

[^shendure]: [[Shendure 2008 - Next-Generation DNA Sequencing]], *Nature Biotechnology* 26(10):1135-1145 (cyclic sequencing of immobilized, amplified fragments; read lengths of the platforms).
[^bentley]: [[Bentley 2008 - Accurate Whole Human Genome Sequencing Using Reversible Terminator Chemistry]], *Nature* 456:53-59 (clusters, paired 35-base reads).
[^goodwin]: [[Goodwin 2016 - Coming of Age - Ten Years of Next-Generation Sequencing Technologies]], *Nature Reviews Genetics* 17:333-351 (short reads cheaper and more accurate, long reads for repeats and assembly; single-molecule platforms).
[^wenger]: [[Wenger 2019 - Accurate Circular Consensus Long-Read Sequencing Improves Variant Detection and Assembly of a Human Genome]], *Nature Biotechnology* 37:1155-1162 (circular consensus reads of 13.5 kb at 99.8 %).
[^cock]: [[Cock 2010 - The Sanger FASTQ File Format]], *Nucleic Acids Research* 38(6):1767-1771 (one FASTQ record per read, one quality per base).
[^head]: [[Head 2014 - Library Construction for Next-Generation Sequencing - Overviews and Challenges]], *BioTechniques* 56(2):61-77 (fragmentation, insert size set by size selection).
[^levin]: [[Levin 2010 - Comprehensive Comparative Analysis of Strand-Specific RNA Sequencing Methods]], *Nature Methods* 7(9):709-715 (strand-specific protocols; dUTP).
[^kircher]: [[Kircher 2012 - Double Indexing Overcomes Inaccuracies in Multiplex Sequencing on the Illumina Platform]], *Nucleic Acids Research* 40(1):e3 (an index in each adapter).
[^sam]: [[GA4GH hts-specs]], `SAMv1`: terminology (template, segment) and §1.4 "The alignment section: mandatory fields" (FLAG 0x1 and 0x10, forward-strand representation of reverse-strand reads).
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Sequence analysis", tutorial "Quality Control" (paired-end data as two FASTQ files).
