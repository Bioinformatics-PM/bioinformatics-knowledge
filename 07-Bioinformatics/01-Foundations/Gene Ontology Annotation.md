---
aliases:
  - GO Annotation
  - GO Term Annotation
  - GAF
  - GO Annotation File
  - GO Evidence Code
  - Annotation Gene Ontology
tags:
  - type/concept
  - domain/bioinformatics
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Biological Ontology]]"
  - "[[Gene]]"
  - "[[Protein]]"
  - "[[Accession Number]]"
related:
  - "[[Over-Representation Analysis]]"
  - "[[Gene Set Enrichment Analysis]]"
  - "[[Functional Annotation]]"
  - "[[Hypergeometric Distribution]]"
  - "[[Fisher's Exact Test]]"
  - "[[Identifier Mapping]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Ortholog]]"
projects: []
sources:
  - "[[Gene Ontology]]"
  - "[[Ashburner 2000 - Gene Ontology - Tool for the Unification of Biology]]"
  - "[[Rivals 2007 - Enrichment or Depletion of a GO Category Within a Class of Genes - Which Test]]"
  - "[[Young 2010 - Gene Ontology Analysis for RNA-Seq - Accounting for Selection Bias]]"
---

# Gene Ontology Annotation

> [!abstract]
> A Gene Ontology annotation is one line of evidence: "this gene product enables / is involved in / is located in this GO term, according to this reference, by this kind of evidence"; read with the ontology's graph, thousands of such lines turn a gene list into biology.

## Definition

A **GO annotation** is an evidence-supported statement that a gene product has a given function, takes part in a process or is found in a location, expressed with a term of the [[Gene Ontology]].[^go] In the GO Annotation File (GAF), each line is one association between a gene product and a GO term, with an **evidence code** and the **reference** that supports the link.[^gaf] Annotations, the ontology itself and the causal models built from them (GO-CAMs) are the three components of the GO knowledgebase.[^go]

## Why it matters

- **From gene lists to biology.** Enrichment analyses ask whether the genes annotated to a term are over-represented in a list ([[Over-Representation Analysis]], [[Fisher's Exact Test]]);[^rivals] every result depends on which annotations were used.
- **Comparable across species.** GO was created so that databases of different organisms describe gene products with the same vocabulary;[^ashburner] a fly gene and a human gene annotated to the same term can be compared directly.
- **Annotation of new genomes.** Most annotations of a newly sequenced genome are transferred from other genes by similarity, phylogeny or automatic pipelines ([[Functional Annotation]]); the evidence code says which.[^evidence]
- **Evidence filtering.** Automatically generated annotations are not experimental evidence: analyses that need experimental support must filter by evidence code.[^go]

## Core (L2)

### Three aspects

| Aspect (GAF column 9) | Describes | Example term |
|---|---|---|
| Molecular function (`F`) | an activity of the gene product | protein kinase activity |
| Biological process (`P`) | a series of events accomplished by ordered molecular functions | a metabolic process |
| Cellular component (`C`) | where the function takes place | mitochondrion, membrane |

The three were built as independent ontologies;[^ashburner] the aspect descriptions follow the GO documentation.[^go]

### Anatomy of a GAF 2.2 line

A GAF file has 17 tab-delimited columns, after header lines starting with `!`.[^gaf] The ones read most often:

| Column | Name | Invented example | Note |
|---|---|---|---|
| 1-3 | DB, DB Object ID, DB Object Symbol | `TOYDB`, `TG02`, `geneB` | the gene product and its database ([[Identifier Mapping]]) |
| 4 | Relation (formerly Qualifier) | `NOT\|enables` | mandatory in 2.2; `NOT\|` negates |
| 5 | GO ID | `TOY:0203` | the most specific term possible |
| 6 | DB:Reference | `TOYREF:4` | the paper or method |
| 7 | Evidence Code | `IDA` | see below |
| 8 | With (or) From | `TOYDB:TG03` | e.g. the similar gene for `ISS` |
| 9 | Aspect | `F` | `P`, `F` or `C` |
| 13-15 | Taxon, Date, Assigned By | `taxon:9999`, `20240101`, `TOYDB` | provenance |

Column 4 takes relations from the Relation Ontology: `enables` and `contributes_to` (the latter for molecular functions only) for functions, `involved_in` for processes, `located_in`, `part_of` or `is_active_in` for components.[^gaf][^annot]

### Evidence codes

The GO documentation sorts evidence codes into six categories:[^evidence]

| Category | Codes | Basis |
|---|---|---|
| Experimental | `EXP`, `IDA`, `IPI`, `IMP`, `IGI`, `IEP`; high-throughput counterparts `HTP`, `HDA`, `HMP`, `HGI`, `HEP` | an experiment on the gene product (direct assay, physical interaction, mutant phenotype, genetic interaction, expression pattern) |
| Phylogenetic | `IBA`, `IBD`, `IKR`, `IRD` | an explicit model of gain and loss of function on a phylogenetic tree (`IBA` from the PAINT tool) |
| Computational | `ISS` (parent of `ISO`, `ISA`, `ISM`), `IGC`, `RCA` | sequence or structural similarity (`ISO`: to an [[Ortholog]]), genomic context, reviewed computational analysis |
| Author statement | `TAS`, `NAS` | traceable or non-traceable author statement |
| Curator statement | `IC`, `ND` | inferred by a curator; no biological data available |
| Electronic | `IEA` | automatic pipelines, not manually reviewed (though the methods are quality-checked) |

An evidence code says **how** a statement was supported, not **how reliable** it is: the GO documentation states that evidence codes are not statements of annotation quality.[^evidence]

### Reading annotations through the graph

- **Propagation.** An annotation to a term holds for its ancestors through `is_a` and `part_of` edges, not through `regulates` ([[Biological Ontology]]).[^go-rel] Files list the most specific term;[^gaf] tools add the ancestors.
- **Negation.** `NOT` means the gene product was shown *not* to have the property one might expect, and it is not used for inconclusive results.[^annot] Logically, "not $t$" implies "not any subtype or part of $t$": negations propagate **down** the graph, positives **up**.
- **Open world.** No annotation is not a negative result. Only a `NOT` line says "no"; an unannotated gene may simply be unstudied, and knowledge is concentrated on model organisms.[^go]

```mermaid
flowchart BT
  PK[protein kinase activity] -->|is_a| K[kinase activity]
  K -->|is_a| CA[catalytic activity]
  B1([geneB: enables, IEA]) -. annotates .-> K
  B2([geneB: NOT enables, IDA]) -. annotates .-> PK
```

*Invented example: geneB's positive annotation propagates up to catalytic activity; its `NOT` stays on protein kinase activity and its descendants. The two statements are consistent: a kinase that is not a protein kinase.*

## Advanced (L3)

- **Enrichment depends on four choices**: the evidence filter, propagation, the universe and the ontology release. The worked example moves a p-value from 0.033 to 0.40 by changing only the evidence filter. Hypergeometric and one-sided Fisher tests are the same test,[^rivals] so the arithmetic is settled; the choices are where analyses differ ([[Hypergeometric Distribution#Choosing the universe]]).
- **Nested, correlated tests.** Propagation makes the gene set of a parent contain those of its children (Mathematical representation), so thousands of tested terms are strongly dependent; [[Multiple Testing Correction]] must be read with that in mind.
- **Selection bias.** In RNA-seq, differential expression is detected more easily in long and highly expressed transcripts, which biases standard GO tests; GOseq weights each gene by a length-dependent probability of selection, and the correction changes which categories come out.[^young]
- **Circularity.** `ISS`, `IBA` and `IEA` annotations are themselves predictions from other genes' annotations. Using them to validate a function-prediction method, or to "confirm" a homology-based hypothesis, tests the method against its own assumptions; restrict to experimental codes for validation.
- **Beyond one line.** GO-CAMs connect several annotations into causal models of a process,[^go] and the annotation extension column (16) qualifies some statements further.[^gaf]

## Mathematical representation

- An annotation is $a = (g, \rho, t, e, \text{ref})$: gene product $g$, relation $\rho$, term $t$, evidence code $e$. Split the file into positive annotations $A^+$ and negated ones $A^-$, after an evidence filter $E$ (keep $a$ if $e \in E$).
- With $\mathrm{up}(t)$ the term and its ancestors through `is_a`/`part_of`, and $\mathrm{down}(t)$ the term and its descendants, the gene set of a term is
$$G(u) = \{g : \exists (g, t) \in A^+,\ u \in \mathrm{up}(t)\} \;\setminus\; \{g : \exists (g, t) \in A^-,\ u \in \mathrm{down}(t)\}.$$
  > [!tip] In plain words
  > The genes of a term $u$ are those annotated to it or to a more specific term below it. From these, remove ($\setminus$) the genes explicitly declared "not" for $u$ or for a more general term above it.
- **Nesting.** If $c$ is a child of $p$, then $\mathrm{up}(t) \ni c \Rightarrow \mathrm{up}(t) \ni p$, so the positive part grows from $c$ to $p$, and $\mathrm{down}(t) \ni p \Rightarrow \mathrm{down}(t) \ni c$, so the negative part shrinks. Hence $G(c) \subseteq G(p)$.
- **Enrichment.** For a universe $U$ ($N = |U|$), a list $L \subseteq U$ ($n = |L|$) and a term $u$ with $K = |G(u) \cap U|$, the overlap $X = |G(u) \cap L|$ is $\mathrm{Hypergeometric}(N, K, n)$ under the null, and the enrichment p-value is $P(X \ge k)$ ([[Hypergeometric Distribution]]).[^rivals]

## Computational representation

A reader for GAF 2.2 lines, propagation with negation, and an enrichment test, on an invented annotation file and an invented toy ontology (the cellular-component fragment of [[Biological Ontology]] plus small function and process branches).

```python
from collections import defaultdict, deque
from math import comb

# Invented toy ontology: term -> [(relation, parent)]; names for printing.
PARENTS = {
    "TOY:0002": [("is_a", "TOY:0001")], "TOY:0003": [("is_a", "TOY:0001")],
    "TOY:0004": [("is_a", "TOY:0002"), ("part_of", "TOY:0003")],
    "TOY:0005": [("part_of", "TOY:0004")], "TOY:0007": [("is_a", "TOY:0001")],
    "TOY:0006": [("is_a", "TOY:0007"), ("part_of", "TOY:0004")],
    "TOY:0101": [("is_a", "TOY:0100")], "TOY:0103": [("is_a", "TOY:0100")],
    "TOY:0102": [("is_a", "TOY:0103"), ("regulates", "TOY:0101")],
    "TOY:0201": [("is_a", "TOY:0200")], "TOY:0202": [("is_a", "TOY:0201")],
    "TOY:0203": [("is_a", "TOY:0202")],
}
NAME = {"TOY:0001": "cellular_component", "TOY:0002": "organelle", "TOY:0003": "cytoplasm",
        "TOY:0004": "mitochondrion", "TOY:0005": "mitochondrial matrix", "TOY:0006": "inner membrane",
        "TOY:0007": "membrane", "TOY:0100": "biological_process", "TOY:0101": "metabolic process",
        "TOY:0102": "regulation of metabolic process", "TOY:0103": "biological regulation",
        "TOY:0200": "molecular_function", "TOY:0201": "catalytic activity",
        "TOY:0202": "kinase activity", "TOY:0203": "protein kinase activity"}

def up(term, follow=("is_a", "part_of")):
    """The term and its ancestors through propagating relations."""
    seen, queue = {term}, deque([term])
    while queue:
        for rel, p in PARENTS.get(queue.popleft(), []):
            if rel in follow and p not in seen:
                seen.add(p); queue.append(p)
    return seen

def down(term):
    """The term and its descendants through is_a and part_of."""
    return {t for t in NAME if term in up(t)}

GAF = """!gaf-version: 2.2
TOYDB\tTG01\tgeneA\tenables\tTOY:0203\tTOYREF:1\tIDA\t\tF\tgene A\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG01\tgeneA\tlocated_in\tTOY:0006\tTOYREF:2\tIEA\t\tC\tgene A\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG01\tgeneA\tinvolved_in\tTOY:0102\tTOYREF:3\tIMP\t\tP\tgene A\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG02\tgeneB\tenables\tTOY:0202\tTOYREF:2\tIEA\t\tF\tgene B\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG02\tgeneB\tNOT|enables\tTOY:0203\tTOYREF:4\tIDA\t\tF\tgene B\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG03\tgeneC\tlocated_in\tTOY:0005\tTOYREF:5\tIDA\t\tC\tgene C\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG04\tgeneD\tlocated_in\tTOY:0006\tTOYREF:6\tISS\tTOYDB:TG03\tC\tgene D\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG05\tgeneE\tenables\tTOY:0203\tTOYREF:7\tIBA\t\tF\tgene E\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG06\tgeneF\tinvolved_in\tTOY:0101\tTOYREF:8\tEXP\t\tP\tgene F\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG07\tgeneG\tlocated_in\tTOY:0003\tTOYREF:9\tHDA\t\tC\tgene G\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG08\tgeneH\tlocated_in\tTOY:0007\tTOYREF:10\tTAS\t\tC\tgene H\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
TOYDB\tTG09\tgeneI\tenables\tTOY:0200\tTOYREF:11\tND\t\tF\tgene I\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t
"""  # invented annotation file in GAF 2.2 layout (17 tab-separated columns)

COLS = ["db", "id", "symbol", "relation", "term", "ref", "evidence", "with", "aspect", "name",
        "synonym", "type", "taxon", "date", "assigned_by", "extension", "form"]
EXPERIMENTAL = {"EXP", "IDA", "IPI", "IMP", "IGI", "IEP", "HTP", "HDA", "HMP", "HGI", "HEP"}

def read_gaf(text):
    rows = []
    for line in text.splitlines():
        if line and not line.startswith("!"):
            f = line.split("\t")
            assert len(f) == 17, f"expected 17 columns, got {len(f)}"
            r = dict(zip(COLS, f))
            r["negated"] = r["relation"].startswith("NOT|")
            rows.append(r)
    return rows

def gene_sets(rows, keep=lambda r: True):
    """term -> genes after propagation; NOT statements remove the gene from the term and its descendants."""
    pos, neg = defaultdict(set), defaultdict(set)
    for r in filter(keep, rows):
        if r["evidence"] == "ND":
            continue                                      # "no data": not a functional statement
        for t in (down(r["term"]) if r["negated"] else up(r["term"])):
            (neg if r["negated"] else pos)[t].add(r["symbol"])
    return {t: pos[t] - neg[t] for t in NAME}

rows = read_gaf(GAF)
print(len(rows), "annotations;", "by aspect:", {a: sum(r["aspect"] == a for r in rows) for a in "PFC"})
for r in rows:
    if r["symbol"] == "geneA":
        print(f"  geneA {r['aspect']} {r['relation']:11s} {NAME[r['term']]:32s} {r['evidence']}")
G = gene_sets(rows)
for t in ("TOY:0202", "TOY:0203", "TOY:0004", "TOY:0101", "TOY:0103"):
    print(f"{NAME[t]:28s} {sorted(G[t])}")
```

```text
12 annotations; by aspect: {'P': 2, 'F': 5, 'C': 5}
  geneA F enables     protein kinase activity          IDA
  geneA C located_in  inner membrane                   IEA
  geneA P involved_in regulation of metabolic process  IMP
kinase activity              ['geneA', 'geneB', 'geneE']
protein kinase activity      ['geneA', 'geneE']
mitochondrion                ['geneA', 'geneC', 'geneD']
metabolic process            ['geneF']
biological regulation        ['geneA']
```

geneB is in "kinase activity" (from its `IEA` line) but not in "protein kinase activity" (its `NOT`). geneA is in "biological regulation" but not in "metabolic process": the `regulates` edge does not propagate. `ND` lines record that curators found no data, so they add no gene to any set. Real GAF files are large: stream them line by line, and map their identifiers to the ones of your data first ([[Identifier Mapping]]).

## Worked example

> [!example] Is "mitochondrion" enriched? It depends on the evidence (invented data)
> Universe: the 10 genes `geneA` to `geneJ` (geneJ has no annotation). List: geneA, geneC, geneD, geneE. With the code above:
> ```python
> def hyper_sf(k, N, K, n):
>     """P(X >= k) for X ~ Hypergeometric(N, K, n)."""
>     return sum(comb(K, i) * comb(N - K, n - i) for i in range(k, min(K, n) + 1)) / comb(N, n)
>
> universe = {f"gene{c}" for c in "ABCDEFGHIJ"}        # 10 tested genes (geneJ has no annotation)
> hits = {"geneA", "geneC", "geneD", "geneE"}          # invented gene list
> for label, keep in [("all evidence", lambda r: True),
>                     ("no IEA", lambda r: r["evidence"] != "IEA"),
>                     ("experimental only", lambda r: r["evidence"] in EXPERIMENTAL)]:
>     S = gene_sets(rows, keep)["TOY:0004"] & universe
>     k, K, n, N = len(S & hits), len(S), len(hits), len(universe)
>     print(f"mitochondrion, {label:17s}: K={K} k={k} expected={n*K/N:.1f} P(X>=k)={hyper_sf(k, N, K, n):.4f}")
> ```
> ```text
> mitochondrion, all evidence     : K=3 k=3 expected=1.2 P(X>=k)=0.0333
> mitochondrion, no IEA           : K=2 k=2 expected=0.8 P(X>=k)=0.1333
> mitochondrion, experimental only: K=1 k=1 expected=0.4 P(X>=k)=0.4000
> ```
> 1. **Which genes reach the term.** geneC (matrix, `IDA`), geneD (inner membrane, `ISS`) and geneA (inner membrane, `IEA`), all through `part_of` edges: none is annotated to "mitochondrion" directly.
> 2. **All evidence.** All three are in the list: $P(X \ge 3) = \binom{3}{3}\binom{7}{1}/\binom{10}{4} = 7/210 = 0.033$.
> 3. **Without `IEA`.** geneA leaves the term: $P(X \ge 2) = \binom{2}{2}\binom{8}{2}/210 = 28/210 = 0.133$. **Experimental only**: geneD (`ISS`) leaves too, $p = 0.4$.
> 4. **Reading.** Same genes, same list: the conclusion follows the evidence policy, which must therefore be fixed before looking at results and reported with them.

## Common misconceptions

> [!warning] "IEA annotations are wrong and experimental ones are right"
> Evidence codes record how a statement was supported, not its quality.[^evidence] `IEA` lines are not reviewed one by one but come from quality-checked methods; experimental annotations can be contradicted by later work. Choose the filter for the question (validation needs experimental codes; broad exploration can use all).

> [!warning] "A gene with no annotation to a term does not have that function"
> Annotation is open-world: absence means "not known", and coverage is concentrated on model organisms.[^go] Only a `NOT` annotation states that a gene product lacks a property.[^annot]

> [!warning] "NOT lines are annotations like the others"
> Counting a `NOT|enables` line as a positive annotation inverts its meaning, and propagating it upwards is wrong: "not a protein kinase" says nothing against "kinase". Negations propagate to descendants only.

> [!warning] "Count the terms listed in the file"
> Files give the most specific term;[^gaf] a gene in the mitochondrial matrix is not listed under "mitochondrion". Without propagation, general terms look empty and enrichment loses most genes.

## Exercises

> [!question] Exercise 1 (L2)
> Translate into one English sentence the invented line `TOYDB TG04 geneD located_in TOY:0006 TOYREF:6 ISS TOYDB:TG03 C ...` (TOY:0006 is the mitochondrial inner membrane). Which evidence category is it, and what does column 8 add?

> [!success]- Solution
> "geneD's product is located in the mitochondrial inner membrane, inferred from sequence or structural similarity (reference TOYREF:6)." `ISS` is in the computational category;[^evidence] column 8 names the gene it is similar to, `TOYDB:TG03`, whose own annotation should be experimental for the inference to rest on data.

> [!question] Exercise 2 (L2)
> In the toy ontology, geneB has `enables kinase activity (IEA)` and `NOT|enables protein kinase activity (IDA)`. List the function terms whose gene set contains geneB, and say whether the two lines contradict each other.

> [!success]- Solution
> Positive propagation from kinase activity: kinase activity, catalytic activity, molecular_function. The `NOT` removes geneB from protein kinase activity and its descendants (none here), which did not contain it anyway. No contradiction: the product has a kinase activity that is not a protein kinase activity. A contradiction would be "enables protein kinase activity" with "NOT enables kinase activity" (Exercise 4).

> [!question] Exercise 3 (L3)
> Prove $G(c) \subseteq G(p)$ for a child $c$ of $p$ when both positive and `NOT` annotations are present. What does this imply for the p-values of a term and its parent when the list contains all genes of the child?

> [!success]- Solution
> See the nesting argument in the Mathematical representation: the positive part can only gain genes going up, the negative part can only lose genes going up. If the list contains all $K_c$ genes of the child, the parent's overlap is at least $K_c$ as well: the two tests share their evidence, so a significant child tends to make its ancestors significant. Results arrive in correlated clusters along paths of the graph, which a simple count of "significant terms" overstates.

> [!question] Exercise 4 (L3, Python)
> Write `conflicts(rows)` that reports, for each gene, a positive annotation to $t$ together with a `NOT` annotation to $t$ or one of its ancestors. Test it after adding the invented line `geneE NOT|enables kinase activity (IMP)`.

> [!success]- Solution
> With the code of the Computational representation:
> ```python
> extra = "TOYDB\tTG05\tgeneE\tNOT|enables\tTOY:0202\tTOYREF:12\tIMP\t\tF\tgene E\t\tprotein\ttaxon:9999\t20240101\tTOYDB\t\t"
> rows2 = rows + read_gaf(extra)
>
> def conflicts(rows):
>     """(gene, positive term, NOT term) where the NOT term is the positive term or one of its ancestors."""
>     out = []
>     for p in (r for r in rows if not r["negated"]):
>         for n in (r for r in rows if r["negated"] and r["symbol"] == p["symbol"]):
>             if n["term"] in up(p["term"]):
>                 out.append((p["symbol"], NAME[p["term"]], p["evidence"], NAME[n["term"]], n["evidence"]))
>     return out
>
> print(conflicts(rows2))
> ```
> ```text
> [('geneE', 'protein kinase activity', 'IBA', 'kinase activity', 'IMP')]
> ```
> geneB is not reported (its `NOT` is below its positive term). geneE is: a protein kinase activity is a kinase activity, so `NOT kinase activity` contradicts it. Here a phylogenetic inference meets a mutant phenotype; a curator would revisit the `IBA` line, or the interpretation of the mutant.

> [!question] Exercise 5 (L3)
> In an RNA-seq experiment, genes of a term are on average three times longer than other genes. Explain why a standard hypergeometric test can call the term enriched without any biological link to the experiment, and what GOseq changes.

> [!success]- Solution
> Longer (and more highly expressed) transcripts collect more reads, so the same fold change is detected as significant more often: the list over-samples long genes.[^young] The hypergeometric null assumes every gene of the universe is equally likely to enter the list, so a term rich in long genes shows an excess overlap by construction. GOseq estimates each gene's probability of selection as a function of its length and computes the null distribution of the overlap under those unequal probabilities (approximated by Wallenius' noncentral hypergeometric distribution),[^young] removing the excess due to length alone.

## Mastery checklist

- [ ] 1 Recognized: I can name the three GO aspects and read the main columns of a GAF line.
- [ ] 2 Understood: I can explain evidence categories, `NOT`, the relation column, propagation and the open-world reading.
- [ ] 3 Practiced: I parsed a GAF file, built propagated gene sets with negations, filtered by evidence and checked for conflicts.
- [ ] 4 Applied: I ran an enrichment on a real gene list with a real GO release and reported the evidence filter, universe and release used.
- [ ] 5 Explained: I can explain why evidence codes are not quality scores, why enrichment results are correlated and policy-dependent, and how selection bias and circular inference arise.

## References

[^go]: [[Gene Ontology]], "The Gene Ontology knowledgebase in 2023", *Genetics* 224(1), and the GO documentation: ontology, annotations and GO-CAMs; the three aspects; automatic annotations are not experimental evidence; knowledge concentrated on model organisms.
[^gaf]: [[Gene Ontology]], documentation page "GO Annotation File (GAF) 2.2": one association per line with evidence code and reference; 17 tab-delimited fields; column 4 (relation, formerly qualifier) mandatory, Relation Ontology terms, negation written `NOT|relation`; the GO ID is the most specific term possible; field names as in the GAF 2.1 field table (including Aspect, Assigned By, Annotation Extension, Gene Product Form ID).
[^evidence]: [[Gene Ontology]], "Guide to GO evidence codes": six categories (experimental with high-throughput counterparts, phylogenetic, computational, author statement, curator statement, electronic); `IBA` from PAINT; `ISS` as parent of `ISA`, `ISO`, `ISM`; `IEA` not manually reviewed but methods quality-checked; evidence codes are not statements of annotation quality.
[^annot]: [[Gene Ontology]], "Introduction to GO annotations": meaning of `NOT` (not used for inconclusive results); `contributes_to` for molecular functions only.
[^go-rel]: [[Gene Ontology]], "Relations in the Gene Ontology": propagation over `is_a` and `part_of`; `regulates` relations do not support the true path rule.
[^ashburner]: [[Ashburner 2000 - Gene Ontology - Tool for the Unification of Biology]], *Nature Genetics* 25(1):25-29.
[^rivals]: [[Rivals 2007 - Enrichment or Depletion of a GO Category Within a Class of Genes - Which Test]], *Bioinformatics* 23(4):401-407: hypergeometric and Fisher's exact tests are equivalent.
[^young]: [[Young 2010 - Gene Ontology Analysis for RNA-Seq - Accounting for Selection Bias]], *Genome Biology* 11(2):R14.
