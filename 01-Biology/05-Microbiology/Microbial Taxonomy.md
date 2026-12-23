---
aliases:
  - Prokaryotic Taxonomy
  - Bacterial Species
  - Average Nucleotide Identity
  - ANI
  - Taxonomie microbienne
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bacteria]]"
  - "[[Archaea]]"
  - "[[16S Ribosomal RNA]]"
  - "[[Tree of Life]]"
  - "[[Speciation]]"
related:
  - "[[Microbial Ecology]]"
  - "[[Horizontal Gene Transfer]]"
  - "[[Phylogenetic Tree]]"
  - "[[Phylogenomics]]"
  - "[[Taxonomic Classification]]"
  - "[[Metagenomic Binning]]"
  - "[[Pangenome]]"
  - "[[Comparative Genomics]]"
  - "[[Microorganism]]"
  - "[[Sequence Alignment]]"
projects: []
sources:
  - "[[Woese 1977 - Phylogenetic Structure of the Prokaryotic Domain]]"
  - "[[Biology 2e (OpenStax)]]"
  - "[[Goris 2007 - DNA-DNA Hybridization Values and Their Relationship to Whole-Genome Sequence Similarities]]"
  - "[[Konstantinidis 2005 - Genomic Insights That Advance the Species Definition for Prokaryotes]]"
  - "[[Kim 2014 - Towards a Taxonomic Coherence Between Average Nucleotide Identity and 16S rRNA Gene Sequence Similarity]]"
  - "[[Parks 2018 - A Standardized Bacterial Taxonomy Based on Genome Phylogeny Substantially Revises the Tree of Life]]"
  - "[[Hedlund 2022 - SeqCode, a Nomenclatural Code for Prokaryotes Described from Sequence Data]]"
  - "[[Hug 2016 - A New View of the Tree of Life]]"
  - "[[Lloyd 2018 - Phylogenetically Novel Uncultured Microbial Cells Dominate Earth Microbiomes]]"
---

# Microbial Taxonomy

> [!abstract]
> Prokaryotes do not interbreed, so their species cannot be defined by reproduction: microbial taxonomy draws its boundaries with numbers measured on sequences, and since genomes became cheap it has been rebuilding the whole classification from them.

## Definition

**Microbial taxonomy** is the classification, naming and identification of microorganisms. For prokaryotes it rests on operational criteria rather than on interbreeding: two strains belong to the same **species** when their genomes are similar enough by an agreed measure, in practice at least about **95 % average nucleotide identity (ANI)**, the genomic equivalent of the historical 70 % DNA-DNA hybridization standard.[^goris][^kim] Above the species, ranks (genus, family, order, class, phylum, domain) are assigned from phylogeny.[^os20][^parks]

## Why it matters

- **Every taxonomic label in your results comes from one of these rules.** A classifier's output ([[Taxonomic Classification]]) is the name of a reference genome's taxon plus a similarity threshold, nothing more.
- **Names change under you.** Rebuilding taxonomy from genomes changed the classification of about 58 % of the genomes in one widely used reference taxonomy.[^parks] Results from two database versions are not comparable unless the version is recorded.
- **You will compute ANI.** Deciding whether two assemblies are the same species, dereplicating metagenome-assembled genomes ([[Metagenomic Binning]]) and defining a [[Pangenome]] all reduce to the same genome-against-genome identity computation.
- **The organisms you classify are mostly uncultured.** Most microbial cells belong to genera with no cultured representative,[^lloyd] which is both why genome-based taxonomy exists and why naming rules had to change.[^hedlund]

## Core (L2)

### Why the biological species concept fails here

[[Speciation]] defines a species as populations that interbreed and are reproductively isolated from others. Prokaryotes reproduce clonally by binary fission, so there is no interbreeding to interrupt, and [[Horizontal Gene Transfer]] moves genes between distant lineages, so gene flow is neither tied to reproduction nor confined to a species.[^os20] A prokaryotic species is therefore defined by **similarity**, not by reproductive isolation, and the threshold is a convention agreed by a community.

### Three generations of criteria

| Generation | Criterion | Species boundary | Limit |
|---|---|---|---|
| Phenotypic | Shape, Gram stain, metabolism, growth conditions | no number | needs a culture; convergent phenotypes mislead |
| Molecular | DNA-DNA hybridization (DDH); 16S rRNA identity | 70 % DDH;[^goris] about 98.65 % 16S[^kim] | DDH is laborious and lab-specific; 16S saturates among close relatives |
| Genomic | Average nucleotide identity (ANI); whole-genome phylogeny | 95-96 % ANI[^goris][^kim] | needs a genome; the threshold is still a convention[^konst] |

The generations agree by construction: ANI was calibrated so that 95 % ANI reproduces the 70 % DDH cut-off,[^goris] and the 16S threshold of 98.65 % was then chosen to agree with 95-96 % ANI.[^kim] Each generation kept the previous boundary and measured it more cheaply.

### Deciding whether two strains are one species

```mermaid
flowchart TD
    A["Two isolates or MAGs"] --> B{"16S identity<br/>< 98.65 % ?"}
    B -- yes --> C["Different species<br/>(16S is already decisive)"]
    B -- no --> D{"ANI ≥ 95 % ?"}
    D -- yes --> E["Same species"]
    D -- no --> F["Different species<br/>(16S could not separate them)"]
    E --> G["Compare gene content:<br/>strains, pangenome"]
```

The asymmetry matters: low 16S identity settles the question, high 16S identity does not.[^kim] That is why genome-based criteria replaced marker-based ones as soon as sequencing allowed it.

### Ranks above the species

Genus, family, order, class and phylum are clades in a phylogeny, chosen by tradition rather than by any measurement, which makes ranks incomparable: one author's family can be as old as another's order. The genome-based taxonomy of Parks and colleagues attacks both problems at once: it builds one tree from 120 concatenated proteins conserved across Bacteria, removes groups that the tree shows to be polyphyletic, and normalizes each rank by **relative evolutionary divergence**, a measure of how deep a node sits between the root and the tips.[^parks] Applied to 94,759 genomes, it changed the classification of about 58 % of them and described 99 new phyla.[^parks]

## Advanced (L3)

- **A threshold is not a natural boundary.** Comparing 70 closely related genomes, Konstantinidis and Tiedje found diagnostic genetic boundaries between groups of strains of the same named species, groups sharing 98-99 % ANI, which is far above the species cut-off.[^konst] Whether those groups are "species" is a question about the definition, not about the data, and the 95 % line is a useful convention sitting inside a continuum.
- **Thresholds are not transitive.** If A-B and B-C are above 95 % ANI but A-C is below it, single-linkage clustering puts all three in one species while the pair A-C violates the rule (Exercise 4). Real genomic clusters are usually well separated, which is why the convention works, but borderline genera are a known source of unstable names.
- **Naming what nobody has grown.** Under the traditional code a validly published species name needs a pure culture deposited in two culture collections, so lineages known only from metagenomes carried provisional *Candidatus* names; the SeqCode now allows valid publication with a genome sequence as the nomenclatural type.[^hedlund] This is taxonomy adapting to the fact that its objects arrive as assemblies ([[Metagenomic Binning]]).
- **The shape of the tree changed too.** Including genomes reconstructed from environmental DNA made the bacterial part of the tree dominate, with a large radiation of uncultivated lineages;[^hug] the genome-based taxonomy later amalgamated that radiation into a single phylum.[^parks] Classification follows the data that are available, and metagenomics changed what is available.
- **Which genes to trust.** Horizontally transferred genes give the wrong tree for the organism, so genome-scale taxonomies concatenate markers that are universal, single-copy and rarely transferred, typically ribosomal and other informational proteins.[^parks][^hug] The three-domain structure those markers recover is the one Woese and Fox first saw in rRNA.[^woese]

## Mathematical representation

**Average nucleotide identity.** Cut genome $Q$ into consecutive fragments $f_1, \dots, f_m$ of fixed length (1,020 bp in the original method, 300 bp to 1 kb in common tools). Let $H \subseteq \{1, \dots, m\}$ be the fragments with an acceptable alignment in genome $R$, and $\mathrm{id}(f_i)$ the identity of that alignment. Then

$$\mathrm{ANI}(Q \to R) = \frac{100}{|H|} \sum_{i \in H} \mathrm{id}(f_i), \qquad \text{coverage} = \frac{|H|}{m}.$$

> [!tip] In plain words
> The first number averages the similarity of the fragments that found a match; the second says what share of the fragments found one. Read them together: 99 % similar over a tenth of the genome is not the same as 99 % over nearly all of it.

Three properties to keep in mind:

1. **It is not symmetric.** $\mathrm{ANI}(Q \to R) \neq \mathrm{ANI}(R \to Q)$ in general, because the fragments come from different genomes; tools report the mean of the two directions or state the direction.
2. **It measures only the shared part.** Fragments without a hit are dropped, so a genome and a close relative with a large extra island can have high ANI and low coverage. ANI is therefore always read together with the aligned fraction ([[Pangenome]]).
3. **It is an identity, not a distance.** As in [[16S Ribosomal RNA#Mathematical representation]], multiple substitutions hide each other, so the evolutionary distance is $d = -\frac34 \ln\!\left(1 - \frac43 p\right)$ with $p = 1 - \mathrm{ANI}/100$: 95 % ANI corresponds to $d \approx 0.052$ substitutions per site, 80 % ANI to $d \approx 0.233$.

**Species as a graph.** Take genomes as vertices and join two when $\mathrm{ANI} \ge t$. A species is a connected component of this graph. Since the relation "$\mathrm{ANI} \ge t$" is reflexive and (roughly) symmetric but not transitive, components depend on the linkage rule, and single linkage can chain two genomes that do not satisfy the criterion with each other.

## Computational representation

Real ANI tools map genome fragments with fast aligners. A toy version makes the definition concrete on invented genomes short enough for an exhaustive search.

```python
import random


def random_genome(n: int, seed: int) -> str:
    rng = random.Random(seed)
    return "".join(rng.choice("ACGT") for _ in range(n))


def diverge(genome: str, rate: float, seed: int) -> str:
    """Substitute each base with probability `rate` (no indels)."""
    rng = random.Random(seed)
    return "".join(rng.choice([b for b in "ACGT" if b != x]) if rng.random() < rate else x
                   for x in genome)


def best_hit(fragment: str, genome: str) -> float:
    """Highest ungapped identity of fragment over all placements in genome."""
    L, best = len(fragment), 0.0
    for i in range(len(genome) - L + 1):
        same = sum(a == b for a, b in zip(fragment, genome[i:i + L]))
        best = max(best, same / L)
    return best


def ani(query: str, ref: str, frag: int = 300, min_id: float = 0.7) -> tuple[float, float]:
    """One-way ANI: mean identity of query fragments that hit ref, and the fraction that hit."""
    ids = [best_hit(query[i:i + frag], ref) for i in range(0, len(query) - frag + 1, frag)]
    kept = [x for x in ids if x >= min_id]
    return 100 * sum(kept) / len(kept), len(kept) / len(ids)


core = random_genome(2400, seed=1)                   # invented ancestral genome
g1 = core + random_genome(600, seed=2)               # strain 1: core + accessory island
g2 = diverge(core, 0.03, seed=3)                     # strain 2: diverged core only
g3 = diverge(core, 0.10, seed=4)                     # a more distant relative
for name, g in (("g2", g2), ("g3", g3)):
    value, fraction = ani(g1, g)
    print(name, round(value, 2), round(fraction, 2))


def species_call(ani_value: float, s16: float | None = None) -> str:
    """Rule of thumb: ANI >= 95 same species; 16S < 98.65 already suggests different species."""
    if s16 is not None and s16 < 98.65:
        return "different species (16S)"
    return "same species" if ani_value >= 95 else "different species (ANI)"


print(species_call(97.1, 99.6), species_call(90.4, 99.1), species_call(99.0, 97.9))
```

```text
g2 96.92 0.8
g3 89.58 0.8
same species different species (ANI) different species (16S)
```

Both comparisons have coverage 0.8, not 1.0: the 600 bp accessory island of `g1` has no counterpart, exactly the situation where ANI alone would mislead. `g2` is the same species as `g1` (96.9 %), `g3` is not (89.6 %), and 3 % divergence of the core gives roughly 97 % ANI, as expected.

## Worked example

> [!example] Two assemblies from a sequencing run
> You assemble two isolates and want to know whether to report one species or two. Invented numbers.
>
> 1. **16S first** (cheap, and decisive when low): the two 16S genes are 99.4 % identical. Above 98.65 %, so the test does not separate them.[^kim] No conclusion yet.
> 2. **ANI**: 93.8 %, with 86 % of fragments aligned. Below 95 %: **different species**, despite the near-identical 16S.[^goris][^kim] This is the ordinary case where a marker gene saturates and the genome does not.
> 3. **Coverage check**: 14 % of one genome has no counterpart in the other, about 0.6 Mb of accessory genes. Consistent with two species sharing a core ([[Pangenome]]).
> 4. **Naming**: if one assembly matches a described species above 95 % ANI, it takes that name; if neither does, you have a candidate new species, nameable from the genome alone under the SeqCode, and provisionally labelled *Candidatus* under the older rules.[^hedlund]
> 5. **Record the version** of the reference taxonomy used: the same genome can change genus between releases.[^parks]

## Common misconceptions

> [!warning] "Bacterial species are the same kind of thing as animal species"
> They are not defined by interbreeding (there is none) but by a similarity threshold agreed between microbiologists.[^goris][^konst] The boundary is useful and stable in practice, not a law of nature.

> [!warning] "Same 16S means same species"
> 16S identity above the threshold is uninformative: it saturates among close relatives. Only the genome decides.[^kim] The converse is stronger: 16S identity clearly below 98.65 % does mean different species.

> [!warning] "ANI is a distance, so 95 % ANI means 5 % of the genome differs"
> ANI is the mean identity of the **aligned** parts, so it says nothing about the unaligned ones; and because of multiple hits per site, 5 % observed difference corresponds to about 5.2 % substitutions per site after correction. Always read ANI with its aligned fraction.

> [!warning] "Taxonomy is settled, only discovery adds to it"
> A genome-based rebuild changed the classification of about 58 % of the genomes in one reference taxonomy and described 99 new phyla.[^parks] Taxonomy is a moving reference database, and analyses must pin its version.

## Exercises

> [!question] Exercise 1 (L2)
> Why can the biological species concept not be applied to *E. coli*, and which two properties of bacterial life make the operational definition necessary?

> [!success]- Solution
> *E. coli* reproduces clonally, so there is no interbreeding whose interruption could define a boundary; and horizontal gene transfer moves genes across lineages, so gene flow does not respect species limits.[^os20] A similarity criterion measured on sequences replaces reproduction, with a threshold fixed by convention.[^goris]

> [!question] Exercise 2 (L2)
> Two genomes have 97.2 % ANI over 62 % of their length. What do you conclude, and what further check would you run?

> [!success]- Solution
> The identity is above the species threshold, but the aligned fraction is low: 38 % of each genome has no counterpart. Either the assemblies are incomplete or contaminated, or the two strains share a conserved core with very different accessory content. Check assembly completeness and contamination first, then compare gene content ([[Pangenome]]) before claiming one species.

> [!question] Exercise 3 (L2)
> Order these criteria from oldest to newest and say what each needs as input: 16S identity, DNA-DNA hybridization, phenotype, ANI. Why do they give consistent species boundaries?

> [!success]- Solution
> Phenotype (a culture), DDH (DNA from two strains in the lab), 16S identity (one gene sequence), ANI (two genomes). They agree because each new criterion was calibrated on the previous one: 95 % ANI was set to match the 70 % DDH cut-off,[^goris] and the 98.65 % 16S threshold was chosen to match 95-96 % ANI.[^kim]

> [!question] Exercise 4 (L3, Python)
> Three genomes have invented pairwise ANI values A-B 95.6, B-C 95.4, A-C 93.1. Cluster them at a 95 % threshold with single linkage and show which pair violates the criterion inside the resulting cluster. What does this say about reporting "species" from thresholds?

> [!success]- Solution
> ```python
> pairs = {("A", "B"): 95.6, ("B", "C"): 95.4, ("A", "C"): 93.1}  # invented ANI values
>
>
> def clusters_single_linkage(names, pairs, t):
>     parent = {n: n for n in names}
>
>     def find(x):
>         while parent[x] != x:
>             x = parent[x]
>         return x
>
>     for (x, y), v in pairs.items():
>         if v >= t:
>             parent[find(x)] = find(y)
>     groups = {}
>     for n in names:
>         groups.setdefault(find(n), []).append(n)
>     return sorted(groups.values())
>
>
> print(clusters_single_linkage("ABC", pairs, 95.0))
> print([p for p, v in pairs.items() if v < 95.0])
> ```
> Output: `[['A', 'B', 'C']]` and `[('A', 'C')]`. B chains A to C although A and C fail the criterion. Thresholds are not transitive, so a "species" produced by single-linkage clustering may contain pairs that do not satisfy the definition; complete linkage or an explicit reference genome avoids the chain, at the cost of splitting real species.

> [!question] Exercise 5 (L3)
> A paper from 2015 and a reanalysis from 2023 report different phylum names for the same organism, with no new data. Give the likely cause and the two pieces of information the reanalysis must state for the comparison to be meaningful.

> [!success]- Solution
> The reference taxonomy was rebuilt from genome phylogeny in between, which renamed or re-ranked a large share of taxa, removed polyphyletic groups and normalized ranks by relative evolutionary divergence.[^parks] The reanalysis must state the taxonomy source and its version, and ideally the genome accession, which is stable while names are not.

> [!question] Exercise 6 (L3)
> You classify 400 metagenome-assembled genomes. 180 fall below 95 % ANI to any described species. Describe how you would turn that number into a defensible claim, and what the naming of these lineages requires.

> [!success]- Solution
> First remove artefacts: check completeness and contamination of each bin, since a chimeric bin also fails to match anything. Then dereplicate at 95 % ANI among the bins themselves, so that several bins of the same novel species count once. Place the remaining ones in the reference phylogeny to see at which rank they are novel (new species inside a known genus is routine, a new phylum is an extraordinary claim).[^parks] Only then is "novel species" defensible. Naming them is possible from the genome alone under the SeqCode; under the older code they stay provisional *Candidatus* names for want of a cultured type strain.[^hedlund]

## Mastery checklist

- [ ] 1 Recognized: I can say that prokaryotic species are defined by sequence similarity thresholds, not by interbreeding.
- [ ] 2 Understood: I can explain the 70 % DDH, 95 % ANI and 98.65 % 16S criteria and how they were calibrated on each other.
- [ ] 3 Practiced: I can compute a toy ANI with its aligned fraction and show why threshold clustering is not transitive.
- [ ] 4 Applied: I classified real assemblies or MAGs against a versioned reference taxonomy and reported novelty at the right rank.
- [ ] 5 Explained: I can teach why genome-based taxonomy renamed much of the tree, what relative evolutionary divergence normalizes, and why naming uncultivated lineages needed a new code.

## References

[^woese]: [[Woese 1977 - Phylogenetic Structure of the Prokaryotic Domain]], *PNAS* 74:5088-5090 (three primary lines of descent from small-subunit rRNA).
[^os20]: [[Biology 2e (OpenStax)]], ch. 20 "Phylogenies and the History of Life" (taxonomic ranks and the three domains; horizontal gene transfer in prokaryotes and its effect on tree-like classification).
[^goris]: [[Goris 2007 - DNA-DNA Hybridization Values and Their Relationship to Whole-Genome Sequence Similarities]], *IJSEM* (the 70 % DDH species cut-off corresponds to 95 % ANI and 69 % conserved DNA; ANI can replace DDH).
[^konst]: [[Konstantinidis 2005 - Genomic Insights That Advance the Species Definition for Prokaryotes]], *PNAS* 102(7):2567-2572 (ANI and gene content across 70 closely related genomes; diagnostic boundaries between groups sharing 98-99 % ANI).
[^kim]: [[Kim 2014 - Towards a Taxonomic Coherence Between Average Nucleotide Identity and 16S rRNA Gene Sequence Similarity]], *IJSEM* 64:346-351 (95-96 % ANI boundary over 6,787 genomes; 98.65 % 16S identity as the matching species threshold).
[^parks]: [[Parks 2018 - A Standardized Bacterial Taxonomy Based on Genome Phylogeny Substantially Revises the Tree of Life]], *Nature Biotechnology* 36(10):996-1004 (120 conserved proteins, 94,759 genomes, ranks normalized by relative evolutionary divergence, about 58 % of genomes reclassified, 99 new phyla, candidate phyla radiation amalgamated).
[^hedlund]: [[Hedlund 2022 - SeqCode, a Nomenclatural Code for Prokaryotes Described from Sequence Data]], *Nature Microbiology* 7(10):1702-1708 (culture-deposit requirement of the ICNP, *Candidatus* status, naming from genome sequences).
[^hug]: [[Hug 2016 - A New View of the Tree of Life]], *Nature Microbiology* 1:16048 (genomes from uncultivated lineages dominate the bacterial tree).
[^lloyd]: [[Lloyd 2018 - Phylogenetically Novel Uncultured Microbial Cells Dominate Earth Microbiomes]], *mSystems* 3(5):e00055-18 (uncultured genera hold about 81 % of microbial cells).
