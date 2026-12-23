---
aliases:
  - Pathogenicity
  - Virulence
  - Virulence Factor
  - Pathogenicity Island
  - Agent pathogène
tags:
  - type/concept
  - domain/biology
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Bacteria]]"
  - "[[Microorganism]]"
  - "[[Horizontal Gene Transfer]]"
  - "[[Immune System]]"
related:
  - "[[Bacteriophage]]"
  - "[[Plasmid]]"
  - "[[Antibiotic]]"
  - "[[Antimicrobial Resistance]]"
  - "[[Microbiome]]"
  - "[[GC Content]]"
  - "[[Functional Annotation]]"
  - "[[Comparative Genomics]]"
  - "[[Pangenome]]"
  - "[[Virus]]"
projects: []
sources:
  - "[[Microbiology (OpenStax)]]"
  - "[[Hacker 2000 - Pathogenicity Islands and the Evolution of Microbes]]"
  - "[[Ochman 2000 - Lateral Gene Transfer and the Nature of Bacterial Innovation]]"
  - "[[Waldor 1996 - Lysogenic Conversion by a Filamentous Phage Encoding Cholera Toxin]]"
  - "[[Lawrence 1998 - Molecular Archaeology of the Escherichia coli Genome]]"
  - "[[Janeway's Immunobiology (Murphy)]]"
---

# Pathogen

> [!abstract]
> A pathogen is a microbe able to cause disease in a host. Pathogenicity is not a property of a species but of a set of genes, often acquired in blocks from other organisms, that let a microbe attach, enter, survive the immune system and spread.

## Definition

A **pathogen** is a microorganism that can cause disease in a host. **Pathogenicity** is the capacity to cause disease; **virulence** is the degree of that capacity, and a **virulence factor** is a gene product that contributes to it (adhesins, toxins, invasins, protein secretion systems, iron uptake systems and others).[^hacker] An **opportunistic pathogen** causes disease only when host defenses are weakened or when it reaches a site it does not normally occupy. Pathogens are a minority of microbes: no archaeon is currently known to cause an infectious disease.[^m46]

## Why it matters

- **Pathogen genomics is a standard analysis.** Given an isolate's assembly, the questions are: which species, which lineage in an outbreak, which virulence genes, which resistance genes ([[Antimicrobial Resistance]], [[Microbial Taxonomy]]).
- **The answers are mostly accessory genes.** Virulence genes cluster in blocks acquired horizontally, so they sit in the accessory part of a [[Pangenome]] and are absent from the reference genome you mapped against.
- **Those blocks have sequence signatures.** Atypical base composition, direct repeats at the ends and insertion next to tRNA genes are what an annotation pipeline scans for.[^hacker] This turns "is this strain dangerous" into a string-processing problem ([[GC Content]], [[Functional Annotation]]).
- **Attribution needs evidence.** Linking a microbe, or one of its genes, to a disease follows explicit criteria rather than correlation ([[Microbiology (OpenStax)|Koch's postulates and their molecular version]]).[^m152]

## Core (L2)

### Pathogenicity is relative to a host

The same organism can be harmless in one site and dangerous in another, or harmless in a healthy host and dangerous in an immunocompromised one. Disease is an outcome of the pair (microbe, host), which is why "pathogen" is shorthand rather than a taxonomic category ([[Microbiome]]).

### The steps of an infection

OpenStax organizes pathogenesis into five stages: **exposure**, **adhesion**, **invasion**, **infection** and **transmission**, with pathogens entering through portals of entry and leaving through portals of exit.[^m152]

```mermaid
flowchart LR
    E["Exposure<br/>portal of entry"] --> A["Adhesion<br/>adhesins bind host receptors"]
    A --> I["Invasion<br/>cross barriers, reach tissue"]
    I --> F["Infection<br/>multiply, evade immunity,<br/>damage via toxins"]
    F --> T["Transmission<br/>portal of exit, next host"]
```

Each stage needs its own gene products, which is why virulence is **multifactorial**: a single factor is rarely enough, and losing any one of them can abolish disease while the organism still grows perfectly well in culture.

### Classes of virulence factor

| Class | Job in the infection | Where the genes often sit |
|---|---|---|
| Adhesins (pili, surface proteins) | attach to host receptors | chromosome or pathogenicity island[^hacker] |
| Invasins | enter cells or cross barriers | pathogenicity island[^hacker] |
| Protein secretion systems | inject effector proteins into host cells | pathogenicity island[^hacker] |
| Toxins | damage host cells and tissues | island, prophage or plasmid[^hacker][^waldor] |
| Iron uptake systems (siderophores) | capture iron the host withholds | pathogenicity island[^hacker] |
| Immune evasion (capsules, surface variation) | resist phagocytosis and recognition | chromosome or island[^hacker][^janeway] |

The host side of this list is [[Immune System]]: barriers, innate recognition and adaptive memory are exactly what these factors must overcome.[^janeway]

### Pathogenicity islands

Virulence genes are often **clustered** in chromosomal regions called **pathogenicity islands**, a subclass of genomic islands.[^hacker] Three features betray their horizontal origin:[^hacker]

1. **Composition.** G+C content (and codon usage) differs from the rest of the genome, because the donor lineage had a different composition ([[GC Content]], [[Horizontal Gene Transfer#Advanced (L3)]]).
2. **Direct repeats** at the ends, the footprint of site-specific integration.
3. **Association with tRNA genes**, which are frequent integration sites.

Islands are not the only route: toxin genes can arrive on a prophage, as the cholera toxin genes of *Vibrio cholerae* do on the filamentous phage CTXφ,[^waldor] or on a [[Plasmid]]. Acquiring such a block in one step can turn a harmless lineage into a pathogen, which is why lateral transfer is said to have changed the ecological and pathogenic character of bacterial species.[^ochman]

### Proving that a microbe, or a gene, causes a disease

**Koch's postulates** test whether an organism is the agent of a disease.[^m152] They assume what is often false: that pathogens appear only in sick hosts, that all hosts are equally susceptible, and that every pathogen can be grown in pure culture.[^m152] **Molecular Koch's postulates**, proposed by Falkow, shift the question from the organism to its genes: the gene should be present in virulent strains, inactivating it should reduce virulence, and restoring it should restore virulence.[^m152] This is the logic behind every claim that a candidate gene found in a genome is a virulence factor.

## Advanced (L3)

- **Finding islands in practice.** Compositional scans flag regions whose k-mer or G+C profile departs from the genome's own ([[K-mer]]), the same machinery used to date transferred genes: in *E. coli*, compositional analysis attributed 755 of 4,288 ORFs to lateral transfer.[^lawrence] Composition misses transfers from donors of similar composition and old transfers whose composition has converged on the host's, so a negative result is weak evidence.[^lawrence]
- **Structural evidence beats composition.** Direct repeats flanking a region, an integrase gene, and insertion next to a tRNA gene together are much stronger than a G+C anomaly alone.[^hacker] A ribosomal RNA operon or a recently acquired highly expressed gene can also deviate in composition without being an island.
- **Comparative genomics is the cleanest method.** Align the candidate genome with a closely related non-pathogenic strain: islands appear as blocks present in one and absent in the other ([[Comparative Genomics]], [[Pangenome]]). This is why outbreak investigations sequence both patient isolates and background strains.
- **Prophages carry virulence genes.** Scanning for prophage regions is part of annotating a pathogen genome, because a toxin gene can be phage-borne, as with CTXφ.[^waldor] A phage can also use a virulence factor as its receptor, coupling phage susceptibility to pathogenicity.[^waldor]
- **Gene presence is not expression.** Many virulence genes are tightly regulated, induced only at host temperature, pH or iron limitation. A genome tells you the repertoire, not the behaviour, so predictions from sequence are hypotheses to be tested ([[Gene Regulation]]).
- **Quantitative virulence.** The dose needed to infect half the exposed hosts (ID50) or to kill half of them (LD50) summarizes virulence in one number, and differs by orders of magnitude between organisms. It is estimated by fitting a dose-response model (below), not read off a genome.

## Mathematical representation

A simple, standard model of infection assumes each organism in the inoculum acts **independently** and has probability $r$ of surviving the host's defenses and establishing an infection. With a dose of $d$ organisms, the probability that none succeeds is $(1-r)^d \approx e^{-rd}$ for small $r$, so

$$P(\text{infection} \mid d) = 1 - e^{-r d}.$$

> [!tip] In plain words
> The chance that at least one organism gets through is 1 minus the chance that all fail. When $r d$ equals 1, that is about 63 %. For small doses the risk is nearly proportional to the dose; for large ones it levels off near 100 %.

This is the exponential dose-response model. Two consequences:

- **There is no threshold.** Any dose has a non-zero probability of infecting, which is why "a few organisms" can suffice for a highly virulent agent.
- **The median infectious dose** follows from $P = 1/2$:
$$\mathrm{ID}_{50} = \frac{\ln 2}{r},$$
so virulence in this model is one parameter, and comparing two organisms means comparing their $r$.
  > [!tip] In plain words
  > The dose that infects half of the exposed hosts. As ln 2 is about 0.69, a 1 in 1,000 chance per organism gives a dose of about 690 organisms. An organism ten times better at establishing itself needs ten times fewer.

Given $k_i$ infected hosts out of $n_i$ exposed at dose $d_i$, the log-likelihood of $r$ is, up to a constant that does not depend on $r$,

$$\ell(r) = \sum_i \left[ k_i \ln\!\left(1 - e^{-r d_i}\right) - (n_i - k_i)\, r d_i \right],$$

maximized numerically (Computational representation). The model is deliberately minimal: it ignores interaction between organisms, host heterogeneity and the route of entry, all of which real data show to matter.

> [!tip] In plain words
> A score for how well a given $r$ explains the experiment. Each infected host adds the logarithm of its chance of infection, each spared host the logarithm of its chance of escape, which is $-r d_i$. The best $r$ has the highest total.

## Computational representation

Two computations recur: estimating virulence from dose-response data, and scanning an assembly for the structural signature of an acquired island.

```python
import math
import random

doses = [10, 30, 100, 300, 1000, 3000]   # organisms per host (invented)
infected = [0, 2, 3, 7, 10, 10]          # out of 10 hosts per dose (invented)
n = 10


def log_lik(r: float) -> float:
    ll = 0.0
    for d, k in zip(doses, infected):
        p = min(max(1 - math.exp(-r * d), 1e-12), 1 - 1e-12)
        ll += k * math.log(p) + (n - k) * math.log(1 - p)
    return ll


def argmax(f, lo, hi, iters=100):
    """Golden-section search for the maximum of a unimodal f on [lo, hi]."""
    g = (math.sqrt(5) - 1) / 2
    a, b = lo, hi
    for _ in range(iters):
        c, d = b - g * (b - a), a + g * (b - a)
        if f(c) > f(d):
            b = d
        else:
            a = c
    return (a + b) / 2


r = math.exp(argmax(lambda x: log_lik(math.exp(x)), math.log(1e-5), math.log(1e-1)))
print(f"r = {r:.5f} per organism, ID50 = {math.log(2) / r:.0f} organisms")

rng = random.Random(7)


def random_seq(n: int, gc: float) -> str:
    return "".join(rng.choice("GC") if rng.random() < gc else rng.choice("AT") for _ in range(n))


DR = "TTCGATCCGTAGCA"                     # invented 14-nt direct repeat
host_left = random_seq(6000, 0.52)        # invented toy chromosome, host GC 52 %
island = random_seq(4000, 0.36)           # invented acquired block, GC 36 %
host_right = random_seq(6000, 0.52)
genome = host_left + DR + island + DR + host_right


def direct_repeats(seq: str, k: int, min_gap: int, max_gap: int):
    """Pairs of identical k-mers (same strand) whose starts are min_gap..max_gap apart."""
    seen: dict[str, list[int]] = {}
    hits = []
    for i in range(len(seq) - k + 1):
        kmer = seq[i:i + k]
        for j in seen.get(kmer, []):
            if min_gap <= i - j <= max_gap:
                hits.append((j, i, kmer))
        seen.setdefault(kmer, []).append(i)
    return hits


def gc(s: str) -> float:
    return (s.count("G") + s.count("C")) / len(s)


def maximal(hits):
    """Merge runs of hits shifted by one base into maximal repeats (start1, start2, length)."""
    out = []
    for j, i, _ in sorted(hits):
        if out and j == out[-1][0] + out[-1][2] - 13 and i - j == out[-1][1] - out[-1][0]:
            out[-1] = (out[-1][0], out[-1][1], out[-1][2] + 1)
        else:
            out.append((j, i, 14))
    return out


for s1, s2, length in maximal(direct_repeats(genome, 14, 1000, 100000)):
    inside = genome[s1:s2 + length]
    flanks = genome[max(0, s1 - 3000):s1] + genome[s2 + length:s2 + length + 3000]
    print(s1, s2, length, len(inside), round(gc(inside), 3), round(gc(flanks), 3))
```

```text
r = 0.00429 per organism, ID50 = 162 organisms
5999 10013 15 4029 0.377 0.525
12232 14863 14 2645 0.528 0.489
```

The first candidate is the planted island: a 4,029 bp region between 15 bp direct repeats, at 37.7 % GC against 52.5 % in the flanks. The second is a **false positive**, a 14-mer repeated by chance in a 16 kb sequence, and its interior has the same composition as its flanks. Two signals agreeing (repeat structure **and** composition) is the minimum; in real work a third, the presence of an integrase and of virulence genes, decides.[^hacker]

## Worked example

> [!example] Triaging an assembly of an outbreak isolate
> An assembly of a Gram-negative isolate, compared with a non-pathogenic relative. Invented but typical reasoning.
>
> 1. **Identify.** ANI against reference genomes puts it at 98.7 % to a known species: same species, so the question is which lineage and what it carries ([[Microbial Taxonomy]]).
> 2. **Find the differences.** Aligning with the harmless relative shows four blocks present only in the isolate, 12 to 45 kb each, together about 110 kb.
> 3. **Check the signatures.** Three blocks have G+C 6 to 9 points below the genome mean, direct repeats at their ends and one sits immediately next to a tRNA gene: the profile of pathogenicity islands.[^hacker] The fourth has genome-average composition and phage structural genes: a prophage, which may still carry a toxin gene.[^waldor]
> 4. **Annotate the contents.** The islands encode an iron uptake system, a secretion system with effectors, and adhesins, the classic categories.[^hacker]
> 5. **State the limit.** Presence of the genes does not establish that they cause this outbreak's disease; that claim needs the molecular Koch's postulates (knock out, lose virulence; restore, regain it) or at least epidemiological association.[^m152]

## Common misconceptions

> [!warning] "Some species are pathogens, the rest are harmless"
> Pathogenicity is carried by genes, not by a species name: within one species, lineages with and without the relevant islands differ in what they can do,[^hacker] and whether disease follows also depends on the host and the site ([[Microbiome]]).

> [!warning] "Virulence genes evolved gradually in the pathogen's lineage"
> Many arrived in one step from another organism, on islands, prophages or plasmids, which is why pathogens can appear abruptly in a lineage.[^hacker][^ochman] The cholera toxin genes are carried by a phage.[^waldor]

> [!warning] "A low G+C region is a pathogenicity island"
> Composition alone has both false positives (ribosomal operons, highly expressed genes, chance repeats) and false negatives (donors of similar composition, old transfers whose composition has converged).[^lawrence] Island calls combine composition, flanking repeats, integrases and gene content.[^hacker]

> [!warning] "The genome tells you how dangerous the strain is"
> It gives a gene repertoire. Expression is regulated by host conditions, virulence is multifactorial, and the quantitative dose needed to cause disease comes from experiment, not from sequence.

## Exercises

> [!question] Exercise 1 (L2)
> Place these events in the order of the five stages of pathogenesis, and name the stage each belongs to: a toxin damages epithelial cells; bacteria in a droplet reach a new host; a pilus binds a receptor on the gut epithelium; the population multiplies while evading phagocytes; bacteria cross the epithelial barrier.

> [!success]- Solution
> Exposure (droplet reaching a host), adhesion (pilus binding a receptor), invasion (crossing the barrier), infection (multiplying, evading phagocytes, toxin damage), transmission (exit towards the next host).[^m152] The toxin acts during infection; damage is a consequence of the established infection, not its first step.

> [!question] Exercise 2 (L2)
> A strain carries an intact toxin gene but causes no disease in an animal model. Give three explanations that are all compatible with the genome data.

> [!success]- Solution
> (1) The gene is not expressed under the conditions of the experiment (regulation by temperature, iron or pH). (2) Virulence is multifactorial and the strain lacks another required factor, for instance an adhesin or a secretion system to deliver the toxin.[^hacker] (3) The model host is not susceptible: pathogenicity is a property of the pair (microbe, host), an assumption Koch's postulates make explicit.[^m152]

> [!question] Exercise 3 (L2)
> Using the exponential dose-response model with $r = 0.00429$ per organism (from the code above), compute the probability of infection at doses of 50 and 500 organisms, and the ID50. Why is "the infectious dose" a misleading phrase?

> [!success]- Solution
> $P(50) = 1 - e^{-0.2145} = 0.193$, $P(500) = 1 - e^{-2.145} = 0.883$, and $\mathrm{ID}_{50} = \ln 2 / 0.00429 \approx 162$ organisms. The model has no threshold: every dose carries a risk, and ID50 is the dose at which half the hosts are infected, not a minimum. "The infectious dose" suggests a sharp cut-off that the data do not show.

> [!question] Exercise 4 (L3, Python)
> Modify the island scan so that it also reports, for each candidate, the difference between the interior G+C and the genome mean. Run it and explain why the second candidate should be rejected.

> [!success]- Solution
> ```python
> mean_gc = gc(genome)
> for s1, s2, length in maximal(direct_repeats(genome, 14, 1000, 100000)):
>     inside = genome[s1:s2 + length]
>     print(s1, s2 + length, len(inside), round(gc(inside) - mean_gc, 3))
> ```
> Output: `5999 10028 4029 -0.111` and `12232 14877 2645 0.04`. The first candidate is about 11 points below the genome mean, consistent with acquisition from a donor of different composition; the second is close to the mean and its repeat is a chance 14-mer, expected in a 16 kb sequence (the probability that a given 14-mer recurs is small, but there are many 14-mers). Requiring both signals, and ideally an integrase and virulence genes, removes it.[^hacker]

> [!question] Exercise 5 (L3)
> A candidate virulence gene is found in 95 % of isolates from patients and 10 % of environmental isolates. Design the argument that would let you call it a virulence factor, and name what the association alone cannot exclude.

> [!success]- Solution
> The association is a starting point, not a conclusion: the gene could be a marker of a clonal lineage that is epidemic for other reasons (linkage within an island, host or geographic structure). The molecular Koch's postulates give the causal test: the gene is present in virulent strains, inactivating it reduces virulence, and restoring it restores virulence, in an appropriate model.[^m152] A comparison between closely related isolates differing only at that locus (same genomic background) strengthens the genomic side.

> [!question] Exercise 6 (L3)
> Two hospital isolates share 99.99 % ANI but differ by one 38 kb block present in only one of them. Describe what you would check before reporting "a new virulent lineage", and which single observation would most change your interpretation.

> [!success]- Solution
> Check that the block is real (coverage even across it, not a misassembly or contamination), that it is chromosomal rather than a plasmid contig, and whether it carries an integrase with flanking direct repeats next to a tRNA gene, the island profile.[^hacker] Annotate its genes: a secretion system or toxin supports the claim; metabolic genes do not. Then check whether the block exists in public genomes of the same species, which would make it a known mobile element rather than a new lineage. The single most informative observation is phage structural genes plus a toxin gene inside the block, which would make it a prophage-borne conversion, a known route for sudden gains of virulence.[^waldor]

## Mastery checklist

- [ ] 1 Recognized: I can define pathogen, pathogenicity, virulence and virulence factor, and say that pathogenicity depends on the host.
- [ ] 2 Understood: I can describe the five stages of an infection and the main classes of virulence factor with their roles.
- [ ] 3 Practiced: I can fit a dose-response model to infection data and scan a toy genome for island signatures.
- [ ] 4 Applied: I annotated a real pathogen assembly, called candidate islands and prophages, and stated the evidence level of each call.
- [ ] 5 Explained: I can teach why virulence is multifactorial and horizontally acquired, and why gene presence is weaker evidence than a knock-out experiment.

## References

[^m152]: [[Microbiology (OpenStax)]], section 15.2 "How Pathogens Cause Disease" (Koch's postulates and their false assumptions; molecular Koch's postulates, proposed by Falkow in 1988; the stages of pathogenesis: exposure, adhesion, invasion, infection, transmission; portals of entry and exit).
[^m46]: [[Microbiology (OpenStax)]], section 4.6 "Archaea" (no archaea currently known to be associated with infectious diseases).
[^hacker]: [[Hacker 2000 - Pathogenicity Islands and the Evolution of Microbes]], *Annual Review of Microbiology* 54:641-679 (virulence factors, including adhesins, toxins, invasins, protein secretion systems and iron uptake systems, encoded in pathogenicity islands; G+C content differing from the rest of the genome, direct repeats at their ends, association with tRNA genes; islands as a subclass of genomic islands).
[^ochman]: [[Ochman 2000 - Lateral Gene Transfer and the Nature of Bacterial Innovation]], *Nature* 405(6784):299-304 (lateral transfers changed the ecological and pathogenic character of bacterial species).
[^waldor]: [[Waldor 1996 - Lysogenic Conversion by a Filamentous Phage Encoding Cholera Toxin]], *Science* 272(5270):1910-1914 (cholera toxin genes carried by the filamentous phage CTXφ; the phage enters through a colonization factor).
[^lawrence]: [[Lawrence 1998 - Molecular Archaeology of the Escherichia coli Genome]], *PNAS* 95:9413-9417 (755 of 4,288 ORFs attributed to lateral transfer by composition; the method's blind spots).
[^janeway]: [[Janeway's Immunobiology (Murphy)]] (barriers, innate recognition and adaptive responses that a pathogen must overcome; coverage by topic, chapter numbers not verified).
