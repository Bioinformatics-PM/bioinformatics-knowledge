---
aliases:
  - Basic Local Alignment Search Tool
  - BLAST+
  - blastn
  - blastp
  - blastx
  - tblastn
  - tblastx
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Smith-Waterman Algorithm]]"
  - "[[Substitution Matrix]]"
  - "[[Gap Penalty]]"
  - "[[Seed and Extend]]"
  - "[[Low-Complexity Region]]"
  - "[[Reading Frame]]"
related:
  - "[[E-Value]]"
  - "[[Gotoh Algorithm]]"
  - "[[Inverted Index]]"
  - "[[Sequence Homology]]"
  - "[[PSI-BLAST]]"
  - "[[Spaced Seed]]"
  - "[[FASTA Format]]"
  - "[[Genetic Code]]"
projects:
  - "[[05-sequence-search]]"
  - "[[04-alignment-engine]]"
sources:
  - "[[Altschul 1990 - Basic Local Alignment Search Tool]]"
  - "[[Altschul 1997 - Gapped BLAST and PSI-BLAST - A New Generation of Protein Database Search Programs]]"
  - "[[NCBI BLAST]]"
  - "[[Pearson 2013 - An Introduction to Sequence Similarity Searching]]"
  - "[[Pearson 1988 - Improved Tools for Biological Sequence Comparison]]"
---

# BLAST

> [!abstract]
> BLAST searches a database for sequences locally similar to a query: it seeds on short words that score well against the query, extends them into high-scoring segment pairs, and ranks the hits by E-value; five programs (blastn, blastp, blastx, tblastn, tblastx) cover every combination of nucleotide and protein, translated or not.

## Problem

- **Input**: a query sequence, a database of sequences (or a subject sequence), a program, and a scoring system: [[Substitution Matrix]] (or match and mismatch scores for DNA) and [[Gap Penalty|gap costs]].
- **Output**: a ranked list of hits, each with one or more high-scoring segment pairs (HSPs), their alignments, coordinates, percent identity, raw and bit scores, and [[E-Value|E-values]].
- **Biological use**: the first step of almost every annotation: what is this gene, protein, contig or read similar to, and is the similarity good evidence of shared ancestry ([[Sequence Homology]])? BLAST gives up the guarantee of exact local alignment for speed, and approximates the best ungapped local alignment, the maximal segment pair, whose score statistics make the risk quantifiable.[^blast90] NCBI runs it as a web service and distributes the BLAST+ command-line suite.[^ncbi] [[05-sequence-search]] builds a BLAST-like engine and benchmarks it against BLAST+.

## Intuition

Exact local alignment against a whole database is too slow ([[Smith-Waterman Algorithm]]). But any good local alignment almost always contains a short stretch where query and subject agree strongly. So BLAST looks only for such stretches, **words**, which an index finds instantly, and spends alignment effort only around them ([[Seed and Extend]]). Two ideas make it work for proteins: a word need not match exactly, only score at least $T$ with the query word (so conservative substitutions still seed), and the statistics of local scores tell which extensions are worth reporting ([[E-Value]]).[^blast90]

## Mathematical formulation

- **Words and their neighbourhood.** For a query word $w = q_i \dots q_{i+k-1}$ and a substitution score $\sigma$, the neighbourhood is
$$N_T(w) = \Big\{u \in \Sigma^k : \sum_{l=1}^{k} \sigma(w_l, u_l) \ge T\Big\}.$$
  A database position starting a word in $N_T(w)$ is a **hit**. Raising $T$ shrinks the neighbourhoods (faster, fewer seeds); lowering it does the opposite. A word whose self-score is below $T$ has an empty neighbourhood: it cannot seed, not even on an exact copy.
  > [!tip] In plain words
  > List all the words of length $k$ that resemble $w$ enough: compare them letter by letter, add up the scores (Σ), and keep a word if its total reaches $T$. The search then looks for any word of this list, not only for $w$.
- **Segment pairs.** An HSP is an ungapped (or, since gapped BLAST, gapped) local alignment whose score $S = \sum \sigma(\cdot,\cdot) + \text{gap costs}$ is high; BLAST approximates the maximal segment pair, the best ungapped local alignment, instead of computing it.[^blast90]
- **Extension rule.** Extend while the running score has not fallen more than $X$ below its maximum ([[Seed and Extend#Core (L2)]]).
- **Significance.** Under a random model, the expected number of chance HSPs with score at least $S$ is $E = Kmn\,e^{-\lambda S}$, reported via the bit score $S'$ as $E = mn\,2^{-S'}$ ([[E-Value]]).

## Algorithm

```text
BLAST(query, database, program, scoring)
  1. if the program translates the query: make its 6 reading-frame translations
  2. mask low-complexity regions of the query (DUST or SEG)
  3. for each query word w (length k): put every u in N_T(w) into a lookup table → query positions
  4. scan the database (translated in 6 frames if the program says so):
       each database word found in the table is a hit (query position, database position)
  5. trigger: keep a hit if another hit lies on the same diagonal within the window A (two-hit rule)
  6. ungapped extension in both directions, X-drop stop → HSP
  7. HSPs above a score cut-off: gapped extension (affine gap costs), X-drop stop
  8. compute bit score and E-value; keep E ≤ threshold; sort; print alignments
```

Steps 5 and 7 are the gapped BLAST refinements: a new criterion for triggering extensions and a gapped-alignment heuristic, about three times faster than the original program.[^blast97] Step 1 or 4 is what distinguishes the programs:

| Program | Query | Database | Translation | Typical use |
|---|---|---|---|---|
| `blastn` | nucleotide | nucleotide | none | same gene or genome region, close species, primers |
| `blastp` | protein | protein | none | protein homologs |
| `blastx` | nucleotide | protein | query, 6 frames | what protein might this transcript or contig encode? |
| `tblastn` | protein | nucleotide | database, 6 frames | find a protein's gene in an unannotated genome or reads |
| `tblastx` | nucleotide | nucleotide | both, 6 frames each | compare unannotated nucleotide sequences at the protein level |

The descriptions match BLAST+'s own: "Translated Query-Protein Subject BLAST" for blastx, "Protein Query-Translated Subject BLAST" for tblastn, "Translated Query-Translated Subject BLAST" for tblastx.[^ncbi] Translations use the [[Genetic Code]] chosen with `-query_gencode` or `-db_gencode` (default 1, the standard code) in each of the three [[Reading Frame|reading frames]] of both strands.

```mermaid
flowchart TD
    A{"Query type?"} -->|protein| B{"Database type?"}
    A -->|nucleotide| C{"Compare at which level?"}
    B -->|protein| P["blastp"]
    B -->|nucleotide| TN["tblastn"]
    C -->|"DNA, close sequences"| N["blastn<br/>(megablast, dc-megablast, blastn, blastn-short)"]
    C -->|"protein, against proteins"| X["blastx"]
    C -->|"protein, against nucleotides"| TX["tblastx"]
```

## Complexity

| | Time | Space |
|---|---|---|
| Lookup table for a query of length $m$ | $O(m \cdot \bar{|N_T|})$ | same |
| Database scan, $N$ residues | $O(N)$ lookups | database streamed |
| Extensions | proportional to the number of triggered hits, each short | $O(1)$ per ungapped extension |
| [[Smith-Waterman Algorithm]], same search | $O(mN)$ | $O(m)$ |

There is no worst-case guarantee better than exhaustive search; the speed comes from the expected rarity of triggered hits on random sequence, which is why masking and the two-hit rule matter ([[Low-Complexity Region]], [[Seed and Extend]]). Gapped BLAST ran at about three times the speed of the original.[^blast97]

## Implementation

### Neighbourhood words

Standard library only, with BLOSUM62 written out. The code builds the neighbourhood $N_T(w)$ by depth-first search with pruning, and measures how much the lookup table grows with $T$ for an invented query.

```python
BLOSUM62_TEXT = """
   A  R  N  D  C  Q  E  G  H  I  L  K  M  F  P  S  T  W  Y  V
A  4 -1 -2 -2  0 -1 -1  0 -2 -1 -1 -1 -1 -2 -1  1  0 -3 -2  0
R -1  5  0 -2 -3  1  0 -2  0 -3 -2  2 -1 -3 -2 -1 -1 -3 -2 -3
N -2  0  6  1 -3  0  0  0  1 -3 -3  0 -2 -3 -2  1  0 -4 -2 -3
D -2 -2  1  6 -3  0  2 -1 -1 -3 -4 -1 -3 -3 -1  0 -1 -4 -3 -3
C  0 -3 -3 -3  9 -3 -4 -3 -3 -1 -1 -3 -1 -2 -3 -1 -1 -2 -2 -1
Q -1  1  0  0 -3  5  2 -2  0 -3 -2  1  0 -3 -1  0 -1 -2 -1 -2
E -1  0  0  2 -4  2  5 -2  0 -3 -3  1 -2 -3 -1  0 -1 -3 -2 -2
G  0 -2  0 -1 -3 -2 -2  6 -2 -4 -4 -2 -3 -3 -2  0 -2 -2 -3 -3
H -2  0  1 -1 -3  0  0 -2  8 -3 -3 -1 -2 -1 -2 -1 -2 -2  2 -3
I -1 -3 -3 -3 -1 -3 -3 -4 -3  4  2 -3  1  0 -3 -2 -1 -3 -1  3
L -1 -2 -3 -4 -1 -2 -3 -4 -3  2  4 -2  2  0 -3 -2 -1 -2 -1  1
K -1  2  0 -1 -3  1  1 -2 -1 -3 -2  5 -1 -3 -1  0 -1 -3 -2 -2
M -1 -1 -2 -3 -1  0 -2 -3 -2  1  2 -1  5  0 -2 -1 -1 -1 -1  1
F -2 -3 -3 -3 -2 -3 -3 -3 -1  0  0 -3  0  6 -4 -2 -2  1  3 -1
P -1 -2 -2 -1 -3 -1 -1 -2 -2 -3 -3 -1 -2 -4  7 -1 -1 -4 -3 -2
S  1 -1  1  0 -1  0  0  0 -1 -2 -2  0 -1 -2 -1  4  1 -3 -2 -2
T  0 -1  0 -1 -1 -1 -1 -2 -2 -1 -1 -1 -1 -2 -1  1  5 -2 -2  0
W -3 -3 -4 -4 -2 -2 -3 -2 -2 -3 -2 -3 -1  1 -4 -3 -2 11  2 -3
Y -2 -2 -2 -3 -2 -1 -2 -3  2 -1 -1 -2 -1  3 -3 -2 -2  2  7 -1
V  0 -3 -3 -3 -1 -2 -2 -3 -3  3  1 -2  1 -1 -2 -2  0 -3 -1  4
"""
rows = BLOSUM62_TEXT.strip().splitlines()
AA = rows[0].split()
B62 = {r.split()[0]: dict(zip(AA, map(int, r.split()[1:]))) for r in rows[1:]}


def neighborhood(word: str, T: int):
    """Every word u with sum_i B62[word_i][u_i] >= T: the lookup-table entries for this query word."""
    best_rest = [sum(max(B62[c].values()) for c in word[i:]) for i in range(len(word) + 1)]
    out = []

    def grow(prefix, score):
        i = len(prefix)
        if i == len(word):
            out.append(("".join(prefix), score))
            return
        for a in AA:
            s2 = score + B62[word[i]][a]
            if s2 + best_rest[i + 1] >= T:            # prune: cannot reach T any more
                grow(prefix + [a], s2)

    grow([], 0)
    return sorted(out, key=lambda x: -x[1])


# Invented 200-residue query (the one used in the BLAST+ runs of this note)
query = ("FSTLGGKGCQSWEHLVFESDMNSDSGAINLAVNVRQPLPKANLEILCHANEDYMAPYQALNVHDRQAETQ"
         "NTSDMDQRPPNYCTSNITDCPRMHGQQTFNKGHKRIPFDIDYMSLFVMGRPWSLIEDHKNTWCYGFLCMK"
         "QLPQIPCAEHRFAFLDYCSNEDIKAQTAPKCTHEVTTSNFEHELTQHCHFMPARDIQSPY")
for w in ("WCH", "LIV", query[:3]):
    self_score = sum(B62[c][c] for c in w)
    sizes = {T: len(neighborhood(w, T)) for T in (11, 13)}
    print(f"{w}: self-score {self_score:>3}, neighbours T=11: {sizes[11]:>3}, T=13: {sizes[13]:>3}",
          neighborhood(w, 13)[:4])
words = [query[i:i + 3] for i in range(len(query) - 2)]
for T in (11, 13):
    total = sum(len(neighborhood(w, T)) for w in words)
    print(f"T={T}: {total} lookup-table entries for {len(words)} query words "
          f"(mean {total / len(words):.1f}); exact words only would give {len(words)}")
```

```text
WCH: self-score  28, neighbours T=11:  85, T=13:  60 [('WCH', 28), ('WCY', 22), ('WCN', 21), ('WCR', 20)]
LIV: self-score  12, neighbours T=11:   3, T=13:   0 []
FST: self-score  15, neighbours T=11:  11, T=13:   1 [('FST', 15)]
T=11: 5235 lookup-table entries for 198 query words (mean 26.4); exact words only would give 198
T=13: 2046 lookup-table entries for 198 query words (mean 10.3); exact words only would give 198
```

Rare, high-scoring residues (W, C, H) have large neighbourhoods; a word of common hydrophobic residues such as `LIV` can seed only at low $T$. BLAST+ blastp reports "Neighboring words threshold: 11" for its default run with BLOSUM62.[^ncbi]

### Running BLAST+

BLAST cannot reach NCBI's databases from this vault's environment, so the runs below use BLAST+ 2.12.0 installed locally and **invented** sequences: a 200-residue random query, a database of 300 random proteins plus `homolog1` (the query with 35 % of residues substituted and a 3-residue deletion, inside random flanks) and `remote2` (part of the query with 72 % substituted), and a database of 100 random 2-kb contigs, one of which (`contig042`) carries a gene encoding `homolog1` on the minus strand.

```bash
makeblastdb -in toyprot.faa -dbtype prot -out toyprot
makeblastdb -in toynuc.fna -dbtype nucl -out toynuc
blastp -query query.faa -db toyprot -max_target_seqs 5 \
  -outfmt "7 qseqid sseqid pident length mismatch gapopen qstart qend sstart send evalue bitscore"
```

The hit lines of the report (BLAST+ adds comment lines naming the program, query, database and fields) are the `REPORT` literal below; tabular output is the one to parse in a pipeline:

```python
# Real blastp output (BLAST+ 2.12.0, -outfmt 7 with the columns below) on invented sequences
REPORT = """\
# Fields: query id, subject id, % identity, alignment length, mismatches, gap opens, q. start, q. end, s. start, s. end, evalue, bit score
query	homolog1	65.000	200	67	1	1	200	61	257	8.12e-83	242
query	remote2	33.621	116	77	0	48	163	88	203	3.74e-07	42.7
query	rand023	34.483	29	19	0	108	136	245	273	0.18	25.4
query	rand036	25.000	64	47	1	136	199	89	151	1.2	23.1
query	rand085	39.286	28	15	1	79	106	239	264	4.8	21.2
"""
COLS = ["qseqid", "sseqid", "pident", "length", "mismatch", "gapopen",
        "qstart", "qend", "sstart", "send", "evalue", "bitscore"]


def parse_tabular(text: str):
    for line in text.splitlines():
        if line and not line.startswith("#"):
            row = dict(zip(COLS, line.split("\t")))
            for c in ("pident", "evalue", "bitscore"):
                row[c] = float(row[c])
            for c in ("length", "mismatch", "gapopen", "qstart", "qend", "sstart", "send"):
                row[c] = int(row[c])
            yield row


qlen = len(query)
for h in parse_tabular(REPORT):
    cover = (h["qend"] - h["qstart"] + 1) / qlen
    verdict = "homolog" if h["evalue"] < 1e-3 else "chance-level"
    print(f"{h['sseqid']:9} id {h['pident']:5.1f}%  query cover {cover:4.0%}  "
          f"E {h['evalue']:<9.3g} bits {h['bitscore']:<5} -> {verdict}")
```

```text
homolog1  id  65.0%  query cover 100%  E 8.12e-83  bits 242.0 -> homolog
remote2   id  33.6%  query cover  58%  E 3.74e-07  bits 42.7  -> homolog
rand023   id  34.5%  query cover  14%  E 0.18      bits 25.4  -> chance-level
rand036   id  25.0%  query cover  32%  E 1.2       bits 23.1  -> chance-level
rand085   id  39.3%  query cover  14%  E 4.8       bits 21.2  -> chance-level
```

### Parameters that matter

Defaults as printed by BLAST+ 2.12.0 (`-help`, report footers and exported search strategies); check them for your version.[^ncbi]

| Option | Meaning | Default |
|---|---|---|
| `-task` | preset for blastn: `megablast`, `dc-megablast`, `blastn`, `blastn-short`; for blastp: `blastp`, `blastp-fast`, `blastp-short` | `megablast` for blastn, `blastp` for blastp |
| `-word_size` | word length $k$ | per task: 11 for dc-megablast, 7 for blastn-short |
| `-threshold` | neighbourhood score $T$ (protein programs) | 11 in a default blastp run |
| `-matrix`, `-gapopen`, `-gapextend` | scoring | BLOSUM62, existence 11, extension 1 for blastp; blastn task: +2/−3, existence 5, extension 2 |
| `-evalue` | report hits with $E$ at most this | 10 |
| `-dust`, `-seg` | low-complexity masking | blastn `20 64 1`; blastp `no`; blastx, tblastn, tblastx `12 2.2 2.5` |
| `-comp_based_stats` | composition-based statistics | 2 for blastp, blastx, tblastn |
| `-window_size` | two-hit window, 0 for one hit | 40 in a default blastp run |
| `-max_target_seqs` | number of subjects kept | (BLAST+ warns when set below 5) |
| `-dbsize`, `-searchsp` | effective database length and search space for E-values | from the database |

## Worked example

> [!example] Reading three BLAST+ runs (invented data, BLAST+ 2.12.0)
> 1. **blastp** (table above). `homolog1`: 65 % identity over all 200 query residues, 1 gap opening (the 3-residue deletion), E = $8.12 \times 10^{-83}$: unambiguous. `remote2`: 33.6 % identity over 116 residues, E = $3.74 \times 10^{-7}$: still clearly beyond chance for a protein search.[^pearson] The three `rand` hits are chance: E between 0.18 and 4.8, about what is expected when $E \le 10$ is the reporting threshold. Note `rand085` with 39.3 % identity over 28 residues: higher identity than `remote2`, yet chance-level, because a short alignment cannot accumulate a high score.
> 2. **tblastn**, the protein query against the nucleotide contigs:
> ```text
> query	contig042	65.000	200	1	200	1291	701	-2	2.33e-79	243
> query	contig098	37.500	24	51	74	1995	1924	-3	0.93	23.1
> ```
> (columns: qseqid sseqid pident length qstart qend sstart send sframe evalue bitscore). The gene is found in frame −2: on the minus strand, so the subject coordinates run downwards (1291 to 701), 591 nt = 197 codons for 200 query residues aligned with a 3-residue gap.
> 3. **blastx**, a 550-nt piece of that contig (reverse-complemented) against the proteins:
> ```text
> gene_query	homolog1	100.000	166	3	500	3	92	257	5.17e-127	353
> ```
> (qframe 3: translation starts at query base 3). The translated query is identical to residues 92 to 257 of `homolog1`. A `blastn` of the same piece against the contigs finds its source at 100 % over 550 nt, but only blastx says which protein it encodes.

## Limitations

> [!warning] A heuristic can miss real homologs
> A homolog that contains no seed is never extended. With long words, divergent sequences are missed: an invented 600-nt pair at 75 % identity was missed by the default `megablast` task and found by `dc-megablast` and `blastn` ([[Seed and Extend#The trade-off, in numbers]]).[^ncbi]

> [!warning] E-values depend on the database
> The same alignment has a larger E-value in a larger database; record the database, its version and date with every result.[^ncbi] See [[E-Value]].

> [!warning] DNA searches see less far back than protein searches
> DNA:DNA alignments have a 5 to 10-fold shorter evolutionary look-back time than protein:protein or translated comparisons; for coding sequences, search at the protein level (blastp, blastx, tblastn).[^pearson]

> [!warning] Similarity is not function
> A significant hit means probable homology, not the same function ([[Paralog]], [[Sequence Homology]]); a hit to one domain says nothing about the rest of the protein.

## Variants and successors

- **Predecessor**: the FASTA programs, an earlier heuristic for protein and DNA database search, which also compared a protein with a DNA database by translating it.[^fasta]
- **Gapped BLAST** (two-hit trigger, gapped extension) and **PSI-BLAST** (iterated searches with a position-specific score matrix), both from the 1997 paper.[^blast97] See [[PSI-BLAST]].
- **Remote homologs**: profile methods ([[PSI-BLAST]], [[Profile Hidden Markov Model]]); **better seeds and indexes**: [[Spaced Seed]], [[Minimizer]], [[Read Mapping]]; **exact search**: [[Smith-Waterman Algorithm]] when sensitivity matters more than time.

## Advanced (L3)

- **How many hits to keep.** `-max_target_seqs` sets how many subjects are kept; BLAST+ warns "Examining 5 or more matches is recommended" when it is set below 5.[^ncbi] Set it generously and filter the tabular output afterwards.
- **Composition-based statistics.** With `-comp_based_stats 0`, the same blastp run reports E = $1.57 \times 10^{-86}$ for `homolog1` and $9.51 \times 10^{-9}$ for `remote2`, instead of $8.12 \times 10^{-83}$ and $3.74 \times 10^{-7}$: the default adjusts the statistics to the composition of each query-subject pair, and here it makes both E-values larger, that is more conservative ([[E-Value#Advanced (L3)]]).[^ncbi]
- **Effective search space.** BLAST+ reports the search space used for E-values ("Effective search space used: 10154784" in the blastp run), smaller than query length times database length ($200 \times 91{,}478 = 18{,}295{,}600$ here); `-searchsp` and `-dbsize` override it, for instance to make E-values comparable across databases.[^ncbi]

## Exercises

> [!question] Exercise 1 (L2)
> Which program? (a) A newly assembled transcript, to find protein homologs. (b) A protein, against a draft genome assembly without annotation. (c) A 20-nt primer, against a genome. (d) Two unannotated viral genomes, compared at the protein level. (e) A protein against UniProt.

> [!success]- Solution
> (a) blastx. (b) tblastn. (c) blastn with the `blastn-short` task (word size 7[^ncbi]), since short queries cannot reach large words or low E-values. (d) tblastx. (e) blastp.

> [!question] Exercise 2 (L2)
> In the tblastn line `query contig042 65.000 200 1 200 1291 701 -2 2.33e-79 243`, explain why `sstart > send`, and check that 591 nt is consistent with the alignment.

> [!success]- Solution
> Frame −2 is on the minus strand: the gene reads from position 1291 down to 701 of the contig as stored. $1291 - 701 + 1 = 591$ nt $= 197$ codons. The alignment covers 200 query residues with one 3-residue gap in the subject, so $200 - 3 = 197$ subject residues: consistent.

> [!question] Exercise 3 (L3, Python)
> How many words of the invented query can never seed, even against an exact copy of the query, at $T = 11, 13, 15$?

> [!success]- Solution
> ```python
> self_scores = [sum(B62[c][c] for c in w) for w in words]
> for T in (11, 13, 15):
>     blind = sum(s < T for s in self_scores)
>     print(f"T={T}: {blind} of {len(words)} query words ({blind / len(words):.0%}) cannot seed even on an exact copy")
> print("lowest and highest self-scores:", min(self_scores), max(self_scores))
> ```
> ```text
> T=11: 0 of 198 query words (0%) cannot seed even on an exact copy
> T=13: 2 of 198 query words (1%) cannot seed even on an exact copy
> T=15: 40 of 198 query words (20%) cannot seed even on an exact copy
> lowest and highest self-scores: 12 27
> ```
> A word seeds only if some database word scores at least $T$ against it, and no word scores higher than the word's own self-score (BLOSUM62 diagonals are the row maxima). At high $T$, regions made of common residues become blind spots: sensitivity is lost before any extension is tried.

> [!question] Exercise 4 (L3)
> A coding sequence from a newly sequenced fungus finds no blastn hit in a vertebrate database, but blastx finds a protein homolog in vertebrates with E = $10^{-30}$. Is this contradictory?

> [!success]- Solution
> No. Synonymous changes and codon bias erase DNA similarity long before protein similarity: DNA:DNA comparisons look 5 to 10 times less far back in evolution than protein comparisons.[^pearson] Fungi and vertebrates are separated by enough time for DNA similarity to vanish while the protein remains clearly detectable.

> [!question] Exercise 5 (M1)
> Explain why the default blastn task missed the 75 %-identity homolog while `dc-megablast` and `blastn` found it, and how you would choose the task for a cross-species search of non-coding DNA.

> [!success]- Solution
> Each task is a preset of word size and scores. A region of 600 columns at 75 % identity contains an exact run of 11 matches with probability 0.999, of 20 with 0.375, of 28 with 0.045 ([[Seed and Extend#Computational representation]]); the run with explicit word sizes found the homolog at 16, 11 and 7, not at 20 or 28. Whatever megablast's preset, it did not seed this region, while dc-megablast (word size 11) and blastn did, as these probabilities predict.[^ncbi] Non-contiguous seeds push sensitivity further at the same speed ([[Spaced Seed]]). For cross-species non-coding DNA, use dc-megablast or blastn, accept the slower search, mask low-complexity regions, and judge hits with the stricter DNA E-value thresholds ([[E-Value]]).

## Mastery checklist

- [ ] 1 Recognized: I can name the five programs with their query and database types and say what BLAST reports.
- [ ] 2 Understood: I can explain words, neighbourhoods, two-hit triggering, X-drop extension and gapped extension, and why BLAST is a heuristic.
- [ ] 3 Practiced: I computed neighbourhood words and parsed tabular output, and ran BLAST+ locally on my own sequences with several tasks and word sizes.
- [ ] 4 Applied: in [[05-sequence-search]], I compared my seed-and-extend engine with BLAST+ on the same database for sensitivity and speed.
- [ ] 5 Explained: I can choose the program and parameters for a biological question, explain misses, and read E-values and coverage critically.

## References

[^blast90]: [[Altschul 1990 - Basic Local Alignment Search Tool]], *Journal of Molecular Biology* 215(3):403-410: words scoring at least $T$ with the query, extension into high-scoring segment pairs, significance of maximal segment pair scores; the 1990 version found ungapped alignments.
[^blast97]: [[Altschul 1997 - Gapped BLAST and PSI-BLAST - A New Generation of Protein Database Search Programs]], *Nucleic Acids Research* 25(17):3389-3402: new trigger criterion, gapped-alignment heuristic, about three times faster; PSI-BLAST.
[^ncbi]: [[NCBI BLAST]], BLAST+ 2.12.0 command-line programs, run locally on invented sequences: program descriptions and option defaults from `-help`, report footers (matrix, gap penalties, neighbouring words threshold, window for multiple hits, effective search space), exported search strategies (word sizes of dc-megablast and blastn-short), and the outputs quoted in this note.
[^pearson]: [[Pearson 2013 - An Introduction to Sequence Similarity Searching]], *Current Protocols in Bioinformatics* 42:3.1.1-3.1.8: look-back time of DNA:DNA versus protein comparisons, E-value thresholds.
[^fasta]: [[Pearson 1988 - Improved Tools for Biological Sequence Comparison]], *PNAS* 85:2444-2448.
