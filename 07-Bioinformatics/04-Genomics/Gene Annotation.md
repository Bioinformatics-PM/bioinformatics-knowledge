---
aliases:
  - Structural Annotation
  - Genome Annotation
  - Gene Model Prediction
  - Annotation génomique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Gene]]"
  - "[[GFF Format]]"
  - "[[RNA Processing]]"
  - "[[Open Reading Frame]]"
  - "[[Repeat Masking]]"
  - "[[Assembly Quality Assessment]]"
related:
  - "[[Gene Finding]]"
  - "[[Hidden Markov Model]]"
  - "[[Functional Annotation]]"
  - "[[Spliced Read Alignment]]"
  - "[[Transcriptome Assembly]]"
  - "[[Ortholog]]"
  - "[[Dynamic Programming]]"
  - "[[Genome Browser]]"
  - "[[Variant Annotation]]"
projects:
  - "[[09-genome-browser]]"
sources:
  - "[[Yandell 2012 - A Beginner's Guide to Eukaryotic Genome Annotation]]"
  - "[[Galaxy Training Network - Training Material]]"
  - "[[Sequence Ontology GFF3 Specification]]"
  - "[[Ensembl]]"
  - "[[MIT 6.047 - Computational Biology]]"
  - "[[RepeatMasker]]"
  - "[[Simão 2015 - BUSCO - Assessing Genome Assembly and Annotation Completeness with Single-Copy Orthologs]]"
  - "[[Eilbeck 2009 - Quantitative Measures for the Management and Comparison of Annotated Genomes]]"
---

# Gene Annotation

> [!abstract]
> Gene annotation turns an assembled genome into a list of gene models (where each gene starts and ends, where its exons, introns and coding sequence lie) by reconciling statistical predictions with transcripts and proteins aligned to the genome.

## Definition

**Structural gene annotation** is the identification, on an assembled genome, of gene models: the positions of genes, their transcripts, exons, introns, untranslated regions and coding sequences, written as a hierarchy of features ([[GFF Format]]).[^gff3][^gtnbraker] It combines three kinds of evidence: **ab initio** predictions from a statistical model of the genome sequence alone, alignments of **transcripts** (RNA-seq reads, assembled transcripts, ESTs) and alignments of **proteins** from the same or related organisms; pipelines align as many evidences as possible, then reconcile the signals into probable gene structures.[^gtnfun][^gtnmaker] **Functional annotation**, naming genes and assigning functions, is a separate later step ([[Functional Annotation]]).[^gtnfun] A full annotation also covers transposons, pseudogenes, non-coding RNA genes and regulatory regions.[^yandell]

## Why it matters

- **Every gene-level analysis reads it.** RNA-seq quantification, variant consequence prediction ([[Variant Annotation]]), CDS extraction and genome browsers ([[09-genome-browser]]) all start from the exon and CDS coordinates of an annotation, such as Ensembl's evidence-based gene models.[^ensembl]
- **A new genome is useless without it.** Biodiversity and agricultural genomes are annotated by their producers, usually with pipelines such as MAKER, Funannotate or BRAKER3 run on a soft-masked assembly.[^gtnfun][^gtnbraker]
- **Its errors propagate.** A missed exon changes the predicted protein; a gene split in two or two genes merged into one distorts gene counts, orthology and expression analyses ([[Ortholog]]).
- **Counts depend on it.** Gene numbers change between annotation releases ([[Gene#How many genes?]]), so a gene count is a property of an annotation, not only of a genome.

## Core (L2)

### What a gene model contains

A protein-coding model is a `gene` with one or more `mRNA` children, each with `exon` and `CDS` children; UTRs are the exon parts outside the CDS, and each CDS line carries a phase ([[GFF Format#Phase in practice]]).[^gff3] The biology behind exons, introns and splicing is in [[Gene]] and [[RNA Processing]].

### Three kinds of evidence

| Evidence | What it is | Gives | Typical weakness |
|---|---|---|---|
| Ab initio prediction | A statistical model (often an HMM) scans the genome alone: AUGUSTUS, SNAP, GlimmerHMM, GeneMark[^gtnfun] | Complete gene structures everywhere, including unexpressed genes | Must be trained per species; predicts ORFs of transposable elements as genes |
| Transcript alignments | RNA-seq reads or assembled transcripts, ESTs, aligned to the genome ([[Spliced Read Alignment]])[^gtnfun] | Exact exon-intron boundaries, UTRs, alternative isoforms | Only genes expressed in the sampled tissues; noisy at low coverage |
| Protein alignments | Curated proteins (for example UniProt/SwissProt) from related species aligned to the genome[^gtnfun] | Coding exons conserved across species | Misses fast-evolving and lineage-specific genes; boundaries approximate |

Ab initio predictors use hidden Markov models whose states represent exons, introns and intergenic sequence; the algorithmic side is [[Gene Finding]] and [[Hidden Markov Model]].[^mit] Training them on the target species is an important step: MAKER requires it, Funannotate automates it, and BRAKER3 trains GeneMark-ETP and AUGUSTUS from RNA-seq and protein data, keeping gene models with strong extrinsic support.[^gtnmaker][^gtnfun][^gtnbraker]

### The pipeline

```mermaid
flowchart LR
    A["assembly<br/>(QC passed)"] --> M["repeat masking<br/>(soft)"]
    M --> E["align evidence<br/>RNA-seq, proteins"]
    E --> T["train ab initio<br/>predictors"]
    T --> P["ab initio<br/>predictions"]
    E & P --> C["reconcile into<br/>consensus models"]
    C --> Q["quality control<br/>BUSCO, statistics,<br/>evidence agreement"]
    Q -- "retrain, rerun" --> T
    Q --> F["functional annotation<br/>(names, GO terms)"]
```

The input should be an assembly that passed [[Assembly Quality Assessment]] and was soft-masked ([[Repeat Masking]]); the Galaxy annotation tutorials state both requirements.[^gtnfun][^gtnbraker] MAKER is typically run in rounds, a first draft from evidence alignments alone and then rounds with trained predictors, and returns the final models, the evidence alignments, and both together as GFF3.[^gtnmaker]

**Prokaryotes are simpler.** Bacterial genes have no introns and genomes are gene-dense: Prokka annotates bacterial, archaeal and viral genomes quickly, finding protein-coding genes with Prodigal, then predicting functions by similarity, and also finds tRNA and rRNA genes.[^gtnprokka] Eukaryotic annotation is harder because genomes are larger, genes more numerous and interrupted by introns.[^gtnbraker]

### Judging an annotation

- **Completeness**: BUSCO on the predicted proteins, the same conserved single-copy genes used for assemblies.[^busco][^gtnmaker]
- **Statistics**: number of genes, mean gene and exon lengths, compared with related species.[^gtnmaker]
- **Agreement with evidence**: Annotation Edit Distance (AED) was introduced to quantify how individual annotations change between releases; it resembles the sensitivity and specificity measures of gene prediction but accounts for alternative splicing.[^eilbeck]
- **Eyes**: inspect loci in a genome browser with the evidence tracks ([[Genome Browser]]).[^gtnfun]

## Advanced (L3)

### Reconciling evidence is an optimization

A consensus gene model is a choice among candidate exons, which can be framed as finding the highest-scoring chain of compatible exons: ordered, separated by introns of plausible length, and with a total coding length that is a multiple of 3. This is a longest-path problem on a directed acyclic graph of exons, solved by [[Dynamic Programming]] with the reading frame (length modulo 3) in the state (Computational representation). Weights express how much each source is trusted; repeats lower them.

### Characteristic errors

- **Transposon genes.** Old ORFs of LINE-1 elements and endogenous retroviruses get included in predicted genes when repeats are not masked; RepeatMasker's manual also warns that masking can overextend 3' UTRs and hide splice-site signals, and advises comparing predictions on masked and unmasked DNA.[^rm]
- **Split genes.** A gene longer than the contig it sits on cannot be complete: with a fragmented assembly, long genes are split or truncated (Exercise 6).
- **Merged genes.** Without transcript evidence between two neighbours, a predictor can fuse them into one chimeric model; transcripts and proteins that end between them correct it.
- **Shifting targets.** Annotations are revised release after release, which is why per-annotation change measures such as AED were proposed.[^eilbeck]

## Mathematical representation

**A gene model.** A transcript on the `+` strand is an ordered list of exons $[s_1, e_1), \dots, [s_k, e_k)$ (0-based, half-open) with $e_i < s_{i+1}$; introns are $[e_i, s_{i+1})$. Its CDS is a sub-list of exon pieces of total length $L_{\mathrm{CDS}} \equiv 0 \pmod 3$ (stop codon included, as in GFF3). The phase of CDS piece $j$ is $\phi_j = (3 - (\sum_{i<j} \ell_i) \bmod 3) \bmod 3$.[^gff3]

**Consensus by dynamic programming.** Candidate exons $x_1, \dots, x_m$ sorted by end, with weights $w_j$ and lengths $\ell_j$. Let $S(j, r)$ be the best score of a chain ending with $x_j$ whose total length is $\equiv r \pmod 3$. Then

$$S(j, r) = w_j + \max\Bigl(B_j(r),\; \max_{i:\, e_i + d_{\min} \le s_j} S\bigl(i, (r - \ell_j) \bmod 3\bigr)\Bigr),$$

where $B_j(r) = 0$ if $\ell_j \equiv r \pmod 3$ (start a new chain at $x_j$) and $-\infty$ otherwise, and $d_{\min}$ is the minimum intron length; the answer is $\max_j S(j, 0)$. Time $O(m^2)$, or $O(m \log m)$ with sorted prefix maxima.

> [!tip] In plain words
> The best chain that ends with exon $x_j$ is worth its own weight plus the best chain that can come before it, if any. The remainder $r$ keeps track of the total length by threes: at the end, only whole numbers of codons are accepted.

**Comparing a prediction with a reference.** With $P$ and $R$ the sets of predicted and reference coding bases, base-level sensitivity is $\mathrm{SN} = |P \cap R| / |R|$ and specificity, in the gene-finding sense (a precision), is $\mathrm{SP} = |P \cap R| / |P|$. A simple disagreement score between 0 (identical) and 1 (disjoint) is $D = 1 - (\mathrm{SN} + \mathrm{SP})/2$, the kind of measure that AED generalizes to transcripts and isoforms.[^eilbeck]

## Computational representation

The code reconciles invented evidence on a toy locus: candidate exons with ab initio scores, RNA-seq and protein support, one candidate inside a soft-masked repeat; then it writes GFF3 and compares the model with an invented curated one.

```python
# Invented toy locus on contig "ctg1": candidate coding exons, 0-based half-open.
# Evidence per exon: ab initio score (0-1), RNA-seq support, protein support (0/1).
CANDIDATES = [
    # name,  start, end,  ab_initio, rnaseq, protein
    ("c1",    100,  250,  0.9,       1,      1),
    ("c2",    400,  521,  0.8,       1,      1),
    ("c3",    700,  861,  0.7,       0,      1),
    ("c3alt", 700,  880,  0.0,       1,      0),   # RNA-seq exon with another end
    ("c5",    950, 1011,  0.3,       0,      0),
    ("c4",   1300, 1600,  0.95,      0,      0),   # long ORF inside a transposable element
]
MASKED = [(1250, 1650)]          # soft-masked repeat from repeat masking
MIN_INTRON = 50

def masked_fraction(start, end):
    hit = sum(max(0, min(end, b) - max(start, a)) for a, b in MASKED)
    return hit / (end - start)

def weights(penalty=5.0):
    """Exon weight: evidence agreement minus a penalty for lying in a repeat."""
    return {n: ab + 2 * rna + 2 * prot - penalty * masked_fraction(s, e)
            for n, s, e, ab, rna, prot in CANDIDATES}

def best_chain(penalty=5.0):
    """Highest-weight chain of non-overlapping exons whose total length is a multiple of 3."""
    w = weights(penalty)
    ex = sorted(CANDIDATES, key=lambda c: c[2])
    best = {}                                    # (exon index, length mod 3) -> (score, previous key)
    for j, (n, s, e, *_) in enumerate(ex):
        L = e - s
        options = {L % 3: (w[n], None)}          # start a new chain at exon j
        for (i, r), (score, _) in list(best.items()):
            if ex[i][2] + MIN_INTRON <= s:       # exon i ends before exon j starts (with an intron)
                r2 = (r + L) % 3
                if r2 not in options or score + w[n] > options[r2][0]:
                    options[r2] = (score + w[n], (i, r))
        for r, val in options.items():
            best[(j, r)] = val
    key = max((k for k in best if k[1] == 0), key=lambda k: best[k][0])
    score, chain = best[key][0], []
    while key is not None:
        chain.append(ex[key[0]])
        key = best[key][1]
    return round(score, 2), chain[::-1]

score, model = best_chain()
print("weights:", {k: round(v, 2) for k, v in weights().items()})
print("best model:", [c[0] for c in model], "score", score)

def to_gff3(model, seqid="ctg1", gene="g1"):
    """GFF3 lines (1-based, closed) for a + strand model whose exons are all coding."""
    start, end = model[0][1] + 1, model[-1][2]
    lines = [f"{seqid}\ttoy\tgene\t{start}\t{end}\t.\t+\t.\tID={gene}",
             f"{seqid}\ttoy\tmRNA\t{start}\t{end}\t.\t+\t.\tID={gene}.t1;Parent={gene}"]
    done = 0
    for k, (_, s, e, *_) in enumerate(model, 1):
        phase = (3 - done % 3) % 3
        lines.append(f"{seqid}\ttoy\texon\t{s + 1}\t{e}\t.\t+\t.\tID={gene}.t1.e{k};Parent={gene}.t1")
        lines.append(f"{seqid}\ttoy\tCDS\t{s + 1}\t{e}\t.\t+\t{phase}\tID={gene}.t1.cds;Parent={gene}.t1")
        done += e - s
    return lines

print("\n".join(to_gff3(model)))

def bases(exons):
    return {i for s, e in exons for i in range(s, e)}

def compare(predicted, reference):
    """Base-level sensitivity, specificity (gene-finding sense: precision) and 1 - (SN + SP) / 2."""
    p, r = bases(predicted), bases(reference)
    sn, sp = len(p & r) / len(r), len(p & r) / len(p)
    return round(sn, 4), round(sp, 4), round(1 - (sn + sp) / 2, 4)

curated = [(130, 250), (400, 521), (700, 861)]       # invented curated model (later start codon)
print("SN, SP, D =", compare([(c[1], c[2]) for c in model], curated))
```

Output:

```text
weights: {'c1': 4.9, 'c2': 4.8, 'c3': 2.7, 'c3alt': 2.0, 'c5': 0.3, 'c4': -4.05}
best model: ['c1', 'c2', 'c3'] score 12.4
ctg1	toy	gene	101	861	.	+	.	ID=g1
ctg1	toy	mRNA	101	861	.	+	.	ID=g1.t1;Parent=g1
ctg1	toy	exon	101	250	.	+	.	ID=g1.t1.e1;Parent=g1.t1
ctg1	toy	CDS	101	250	.	+	0	ID=g1.t1.cds;Parent=g1.t1
ctg1	toy	exon	401	521	.	+	.	ID=g1.t1.e2;Parent=g1.t1
ctg1	toy	CDS	401	521	.	+	0	ID=g1.t1.cds;Parent=g1.t1
ctg1	toy	exon	701	861	.	+	.	ID=g1.t1.e3;Parent=g1.t1
ctg1	toy	CDS	701	861	.	+	2	ID=g1.t1.cds;Parent=g1.t1
SN, SP, D = (1.0, 0.9306, 0.0347)
```

The three CDS lines share one `ID`, the GFF3 convention for a CDS split across exons.[^gff3] UTRs are omitted: here every exon is coding.

## Worked example

> [!example] Reconciling the toy locus
> ![[gene-annotation-evidence-tracks.svg]]
>
> 1. **Evidence.** The ab initio predictor proposes three exons (c1, c2, c3), a weak extra exon (c5) and a strong 300 bp ORF (c4) inside a soft-masked transposable element. RNA-seq supports c1, c2 and an exon c3alt that ends 19 bp after c3; proteins support c1, c2, c3.
> 2. **Weights.** Agreement raises weights (c1: 0.9 + 2 + 2 = 4.9); c4 has no evidence and lies entirely in the repeat: 0.95 − 5 = −4.05.
> 3. **Frame.** c1 + c2 + c3 = 150 + 121 + 161 = 432 bp, a multiple of 3; replacing c3 by c3alt gives 451 bp, which is not, so c3alt can only be a non-coding (UTR) extension or a different isoform.
> 4. **Model.** The best chain is c1-c2-c3 (score 12.4); the GFF3 phases are 0, 0 and 2 because 150 + 121 = 271 leaves one base of an incomplete codon, and the next CDS piece must skip 2 bases to reach a codon start.
> 5. **Check.** Against the curated model, which starts 30 bp later at another ATG, SN = 1 and SP = 0.93: the prediction includes 30 extra coding bases at the 5' end, a typical start-codon disagreement.

## Common misconceptions

> [!warning] "Ab initio predictions are the annotation"
> They are one input. Without training and evidence they mispredict boundaries and include transposon ORFs; pipelines keep models supported by transcripts and proteins.[^gtnmaker][^rm]

> [!warning] "An annotation is a fixed fact about a genome"
> It is a model, revised from release to release; measures such as AED exist to track those changes.[^eilbeck] Always record which annotation release you used.

> [!warning] "More predicted genes means a more complete annotation"
> Split genes and TE-derived ORFs inflate counts. Completeness is judged with conserved genes (BUSCO) and agreement with evidence, not with the gene count.[^busco]

> [!warning] "RNA-seq evidence makes ab initio prediction unnecessary"
> Transcripts only reveal genes expressed in the sampled conditions; ab initio predictions and protein homology fill the gaps.

## Exercises

> [!question] Exercise 1 (L2)
> For each situation, say which evidence will carry the annotation and what you will miss: (a) a new plant genome with RNA-seq from leaves only; (b) a fungus with no RNA-seq but many sequenced relatives; (c) a parasite from a lineage with no close sequenced relative and no transcriptome.

> [!success]- Solution
> (a) RNA-seq gives exact structures for leaf-expressed genes; root, flower and stress-specific genes rely on ab initio and protein evidence, with less precise boundaries. (b) Protein alignments from relatives plus ab initio predictors trained on those alignments; UTRs and isoforms will be poorly annotated. (c) Only ab initio predictions, hard to train without evidence, and distant protein homology: expect many errors, and a BUSCO score that may also be biased by the lineage's poor representation.

> [!question] Exercise 2 (L2)
> From the GFF3 output above, give the intron coordinates (1-based), the CDS length and the protein length in amino acids.

> [!success]- Solution
> Introns: 251-400 and 522-700 (150 and 179 bp). CDS: 150 + 121 + 161 = 432 bp, i.e. 144 codons; the GFF3 CDS includes the stop codon,[^gff3] so the protein has 143 amino acids.

> [!question] Exercise 3 (L2, Python)
> Using `compare` from the code above, score the RNA-seq-only model `[(100, 250), (400, 521), (700, 880)]` against the curated model. Why is it worse than the consensus?

> [!success]- Solution
> ```python
> print(compare([(100, 250), (400, 521), (700, 880)], curated))
> # (1.0, 0.8914, 0.0543)
> ```
> It contains all curated coding bases but adds 30 bases at the start and 19 at the end that the curated model calls non-coding: SP drops to 0.89. Its last exon is right as a transcript exon but wrong as a CDS (451 bp is not a multiple of 3): transcripts give exons, not coding frames.

> [!question] Exercise 4 (L3, Python)
> Rerun `best_chain` with `penalty=0.0`, as if the genome had not been masked. What happens and why?

> [!success]- Solution
> ```python
> score0, model0 = best_chain(penalty=0.0)
> print(score0, [c[0] for c in model0])
> # 13.35 ['c1', 'c2', 'c3', 'c4']
> ```
> The transposon ORF c4 now has a positive weight (0.95) and keeps the frame (432 + 300 = 732), so it is appended as a fourth exon: a chimeric gene that gains 300 coding bases and ends 739 bp downstream of the real stop, inside a transposable element. This is the failure the RepeatMasker manual describes for unmasked LINE-1 and retroviral ORFs.[^rm] The real fix combines masking with the requirement of evidence for every exon.

> [!question] Exercise 5 (L3)
> You run BUSCO on the predicted proteome of a diploid insect and get C:97.5%[S:70.1%,D:27.4%] (invented). The assembly-level BUSCO had D = 1.2 %. What happened?

> [!success]- Solution
> The genome itself is not duplicated (assembly D = 1.2 %), so the duplication comes from the protein file: it probably contains several isoforms per gene, each matching the same single-copy ortholog, which BUSCO then counts as duplicated.[^busco] Rerun on one representative protein per gene (for example the longest isoform). If D stays high, look for genes split across two models or a pipeline that kept redundant overlapping predictions.

> [!question] Exercise 6 (L3, Python)
> A fragmented assembly has contigs of 40, 25, 15, 10, 8, 5, 3, 2, 1.5 and 1 kb (invented). If a gene of length $g$ starts at a uniformly random assembled position, what is the probability that it lies entirely inside one contig, for $g$ = 2, 10 and 30 kb? What does this imply for annotating long genes?

> [!success]- Solution
> A gene fits in a contig of length $\ell$ for $\max(0, \ell - g + 1)$ start positions, so the probability is $\sum_i \max(0, \ell_i - g + 1) / \sum_i \ell_i$.
> ```python
> contigs = [40_000, 25_000, 15_000, 10_000, 8_000, 5_000, 3_000, 2_000, 1_500, 1_000]
>
> def fraction_contained(g, lengths):
>     return sum(max(0, l - g + 1) for l in lengths) / sum(lengths)
>
> for g in (2_000, 10_000, 30_000):
>     print(g, round(fraction_contained(g, contigs), 3))
> # 2000 0.833
> # 10000 0.453
> # 30000 0.091
> ```
> Most 2 kb genes fit, but fewer than half of 10 kb genes and under 10 % of 30 kb genes do. In genomes with long introns, many genes will be split across contigs and annotated as fragments: improve contiguity before annotation ([[Assembly Quality Assessment]]).

## Mastery checklist

- [ ] 1 Recognized: I can define a gene model and name the three kinds of evidence used to build it.
- [ ] 2 Understood: I can explain why the genome must be soft-masked first, what each evidence type contributes and misses, and how an annotation is evaluated.
- [ ] 3 Practiced: I can reconcile candidate exons under a frame constraint, write valid GFF3 with phases, and compute base-level SN, SP and a disagreement score in Python.
- [ ] 4 Applied: I annotated a small real genome in a Galaxy tutorial (Maker, Funannotate or BRAKER3), ran BUSCO on the proteome, and inspected loci in a browser ([[09-genome-browser]]).
- [ ] 5 Explained: I can teach the characteristic errors (TE genes, split and merged genes, UTR and start-codon disagreements) and how evidence weighting, masking and assembly quality cause or prevent them.

## References

[^yandell]: [[Yandell 2012 - A Beginner's Guide to Eukaryotic Genome Annotation]], *Nature Reviews Genetics* 13:329-342: scope of eukaryotic genome annotation beyond protein-coding genes.
[^gtnmaker]: [[Galaxy Training Network - Training Material]], topic "Genome Annotation", tutorial "Genome annotation with Maker" (evidence alignment and reconciliation, training of AUGUSTUS and SNAP, annotation rounds, outputs, BUSCO and statistics).
[^gtnfun]: [[Galaxy Training Network - Training Material]], topic "Genome Annotation", tutorial "Genome annotation with Funannotate" (evidence types, ab initio predictors, automatic training, soft-masked input, functional annotation with EggNOG-mapper and InterProScan, JBrowse).
[^gtnbraker]: [[Galaxy Training Network - Training Material]], topic "Genome Annotation", tutorial "Genome annotation with Braker3" (levels of annotation, GeneMark-ETP and AUGUSTUS with RNA-seq and protein evidence, eukaryotic versus prokaryotic difficulty).
[^gtnprokka]: [[Galaxy Training Network - Training Material]], topic "Genome Annotation", tutorial "Genome annotation with Prokka" (Prodigal then similarity search; protein-coding and RNA genes).
[^gff3]: [[Sequence Ontology GFF3 Specification]], version 1.26: feature hierarchy through `Parent`, discontinuous CDS sharing one `ID`, phase, stop codon included in the CDS.
[^ensembl]: [[Ensembl]], genes and transcripts: evidence-based gene models.
[^mit]: [[MIT 6.047 - Computational Biology]], "Genomes" part: hidden Markov models and gene finding.
[^rm]: [[RepeatMasker]], program manual (version 4.2.6), 4.4 "Use in gene prediction and other applications".
[^busco]: [[Simão 2015 - BUSCO - Assessing Genome Assembly and Annotation Completeness with Single-Copy Orthologs]], *Bioinformatics* 31(19):3210-3212: completeness of assemblies and annotations, C, D, F, M notation.
[^eilbeck]: [[Eilbeck 2009 - Quantitative Measures for the Management and Comparison of Annotated Genomes]], *BMC Bioinformatics* 10:67: Annotation Edit Distance and its relation to sensitivity and specificity.
