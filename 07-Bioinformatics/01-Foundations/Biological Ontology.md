---
aliases:
  - Bio-Ontology
  - Ontology (Bioinformatics)
  - OBO Ontology
  - Ontologie biologique
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Directed Acyclic Graph]]"
  - "[[Biological Database]]"
  - "[[Graph Traversal]]"
related:
  - "[[Gene Ontology Annotation]]"
  - "[[Medical Subject Headings]]"
  - "[[Metadata]]"
  - "[[GFF Format]]"
  - "[[Binary Relation]]"
  - "[[Functional Annotation]]"
  - "[[Over-Representation Analysis]]"
projects: []
sources:
  - "[[Gene Ontology]]"
  - "[[Ashburner 2000 - Gene Ontology - Tool for the Unification of Biology]]"
  - "[[Smith 2007 - The OBO Foundry - Coordinated Evolution of Ontologies to Support Biomedical Data Integration]]"
  - "[[Sequence Ontology GFF3 Specification]]"
  - "[[PubMed]]"
---

# Biological Ontology

> [!abstract]
> A biological ontology is a controlled vocabulary whose terms have stable identifiers and definitions and are linked by typed relations such as `is_a` and `part_of` into a directed acyclic graph, so that a computer can conclude that a protein of the mitochondrial inner membrane is also in a membrane, in a mitochondrion and in the cytoplasm.

## Definition

A **biological ontology** is a set of **terms**, each with a stable identifier, a name and a definition, connected by **typed relations** into a directed acyclic graph. In the [[Gene Ontology]], terms are the nodes and relations (`is_a`, `part_of`, `has_part`, `regulates`) are the edges; each edge points from a more specific term (the child) to a more general one (the parent), closer to the root; a term may have several parents, but the graph has no cycles.[^go-rel] The structure, not the word list, is what lets software reason over statements made with the terms ([[Directed Acyclic Graph]]).

## Why it matters

- **Interoperability.** Databases that describe the same biology in their own words cannot be queried together; the Gene Ontology Consortium was formed by model-organism databases to remove that obstacle with shared vocabularies.[^ashburner]
- **Everywhere in files.** Gene function ([[Gene Ontology Annotation]]), feature types in the third column of [[GFF Format|GFF3]], which must be Sequence Ontology terms,[^so] and the indexing of MEDLINE articles with MeSH ([[Medical Subject Headings]])[^pubmed] all rest on controlled vocabularies.
- **Computation.** Enrichment analysis ([[Over-Representation Analysis]]), annotation propagation and similarity between genes are graph computations on the ontology.
- **Versioning.** Ontologies change between releases; an analysis must record the release it used.[^go]

## Core (L2)

### From word lists to ontologies

| Structure | What it fixes | Example of what it cannot say |
|---|---|---|
| Free text | nothing | "mitochondrial", "mitochondrion", "mito" are three strings |
| Controlled vocabulary | one approved term per concept | that a mitochondrion is an organelle |
| Taxonomy (tree) | one `is_a` parent per term | that a mitochondrion is also part of the cytoplasm |
| Ontology (DAG) | typed relations, several parents, definitions | (formal logic beyond the graph, see Advanced) |

### Anatomy of a term

- **Identifier**: the stable key, in GO a prefix and seven digits, such as `GO:0005739` (mitochondrion).[^go] Names can be reworded; identifiers are what files and analyses store.
- **Name, definition, namespace**: the label, a textual definition, and which sub-ontology the term belongs to. GO has three, biological process, molecular function and cellular component, built as independent ontologies.[^ashburner]
- **Relations** to parents, each typed.
- **Obsolescence**: a term can leave the ontology in a later release; old annotations then point to a term that should no longer be used.

Ontologies are distributed as files in which each term is a block of tag-value lines; GO's native format is the OBO flat file.[^go] The toy ontology of this note is written in that style in the Computational representation (invented identifiers, structure modelled on the GO documentation's mitochondrion example[^go-rel]): a `[Term]` header, then `id`, `name`, one `is_a` line per subtype parent and one `relationship: part_of ...` line per whole.

```mermaid
flowchart BT
  MM[mitochondrial matrix] -->|part_of| M[mitochondrion]
  IM[mitochondrial inner membrane] -->|part_of| M
  IM -->|is_a| MEM[membrane]
  M -->|is_a| O[organelle]
  M -->|part_of| C[cytoplasm]
  O -->|is_a| CC[cellular_component]
  C -->|is_a| CC
  MEM -->|is_a| CC
```

*The invented toy ontology of this note: edges point from child to parent.*

### Relations and what follows from them

- `is_a` is subtyping: every instance of the child is an instance of the parent (inner membrane is a membrane).
- `part_of` is parthood: every instance of the child is part of an instance of the parent (matrix is part of a mitochondrion).
- `regulates` links a regulatory process to the process it controls.[^go-rel]

An annotation to a term implicitly holds for all its ancestors reached through `is_a` and `part_of` edges: a protein of the inner membrane is in a mitochondrion, in the cytoplasm, in a membrane. This rule (the "true path rule") is what makes the graph useful; `regulates` edges do not carry it, since regulating a process is not taking part in it.[^go-rel] Chains compose: `is_a` then `part_of`, or `part_of` then `is_a`, give `part_of` (Exercise 3). Computing ancestors is a reachability search restricted to the propagating relation types ([[Graph Traversal]]).

## Advanced (L3)

- **Coordinated ontologies.** Success brought proliferation: many overlapping ontologies again blocked integration. The OBO Foundry answered with a coordinated reform of existing ontologies, GO included, under a shared, evolving set of principles.[^smith] The visible result for a bioinformatician is reuse: GFF3 does not invent feature types but takes them from the Sequence Ontology.[^so]
- **Depth is not specificity.** A term can be reached from the root by paths of different lengths ([[Directed Acyclic Graph#Depth in an ontology is ill-defined]]). A data-driven measure is the **information content** of a term, from the fraction of annotated genes it covers after propagation; the similarity of two terms can then be scored by the most informative common ancestor (Mathematical representation, Exercise 4). Both inherit the annotation biases of the corpus: GO knowledge is concentrated on a few model organisms.[^go]
- **Beyond single statements.** GO now links several annotations into causal activity models (GO-CAM) of biological processes,[^go] a step from a vocabulary towards a knowledge graph ([[Graph Database]]).
- **Releases.** Because terms are added, reworded, moved and made obsolete,[^go] results computed with two releases are not directly comparable. A robust pipeline pins the release, maps obsolete identifiers to their replacements, and reports the identifiers it could not map.

## Mathematical representation

- An ontology is $O = (T, R, E)$: a finite set of terms $T$, relation types $R$ (e.g. $\{\text{is\_a}, \text{part\_of}, \text{regulates}\}$) and typed edges $E \subseteq T \times R \times T$, where $(t, r, u) \in E$ reads "$t$ $r$ $u$" (child to parent). The graph $(T, \{(t, u)\})$ is acyclic.
- For a set $P \subseteq R$ of propagating relations, the ancestors $\mathrm{anc}_P(t)$ are the terms reachable from $t$ by a path of length $\ge 1$ using only edges with types in $P$; with $P = \{\text{is\_a}, \text{part\_of}\}$ this is the true-path closure.
- Composition (derivable from the readings of the relations): $\text{is\_a} \circ \text{is\_a} = \text{is\_a}$, and any chain of `is_a` and `part_of` edges containing at least one `part_of` implies `part_of`.
- Annotations $A \subseteq G \times T$ (genes, terms) propagate to $A^* = \{(g, u) : (g, t) \in A,\ u \in \{t\} \cup \mathrm{anc}_P(t)\}$. With $n(u) = |\{g : (g, u) \in A^*\}|$ and $N = n(\text{root})$, the information content is $\mathrm{IC}(u) = \log_2 \frac{N}{n(u)}$, zero at the root and growing towards specific terms. A similarity of terms is $\mathrm{sim}(t_1, t_2) = \max \{\mathrm{IC}(u) : u \in (\{t_1\} \cup \mathrm{anc}_P(t_1)) \cap (\{t_2\} \cup \mathrm{anc}_P(t_2))\}$.

## Computational representation

A parser for the OBO-style toy file (the seven terms of the figure plus an obsolete term, `TOY:0008` "mitochondrial lumen", pointing to the matrix), an acyclicity check with the standard library's `graphlib`, ancestors restricted to chosen relations, and replacement of obsolete identifiers.

```python
from collections import deque
from graphlib import TopologicalSorter, CycleError

OBO = """\
[Term]
id: TOY:0001
name: cellular_component

[Term]
id: TOY:0002
name: organelle
is_a: TOY:0001 ! cellular_component

[Term]
id: TOY:0003
name: cytoplasm
is_a: TOY:0001 ! cellular_component

[Term]
id: TOY:0004
name: mitochondrion
is_a: TOY:0002 ! organelle
relationship: part_of TOY:0003 ! cytoplasm

[Term]
id: TOY:0005
name: mitochondrial matrix
relationship: part_of TOY:0004 ! mitochondrion

[Term]
id: TOY:0006
name: mitochondrial inner membrane
is_a: TOY:0007 ! membrane
relationship: part_of TOY:0004 ! mitochondrion

[Term]
id: TOY:0007
name: membrane
is_a: TOY:0001 ! cellular_component

[Term]
id: TOY:0008
name: mitochondrial lumen
is_obsolete: true
replaced_by: TOY:0005
"""  # invented ontology in OBO-style syntax

def parse_obo(text):
    """id -> {'name', 'parents': [(relation, id)], 'obsolete', 'replaced_by'} for [Term] stanzas."""
    terms = {}
    for stanza in text.strip().split("\n\n"):
        lines = stanza.splitlines()
        if lines[0] != "[Term]":
            continue
        t = {"parents": [], "obsolete": False, "replaced_by": None}
        for line in lines[1:]:
            tag, value = line.split(": ", 1)
            value = value.split(" ! ")[0]          # drop the human-readable comment
            if tag == "is_a":
                t["parents"].append(("is_a", value))
            elif tag == "relationship":
                rel, target = value.split()
                t["parents"].append((rel, target))
            elif tag == "is_obsolete":
                t["obsolete"] = value == "true"
            else:
                t[tag] = value
        terms[t["id"]] = t
    return terms

def check_dag(terms):
    """A topological order (parents first); raises CycleError if the graph has a cycle."""
    graph = {tid: {p for _, p in t["parents"]} for tid, t in terms.items()}
    return list(TopologicalSorter(graph).static_order())

def ancestors(terms, tid, follow=("is_a", "part_of")):
    """All terms reachable from tid through the given relations (breadth-first)."""
    seen, queue = set(), deque([tid])
    while queue:
        for rel, p in terms[queue.popleft()]["parents"]:
            if rel in follow and p not in seen:
                seen.add(p); queue.append(p)
    return seen

def resolve(terms, tid):
    """Follow replacement pointers of obsolete terms."""
    while terms[tid]["obsolete"]:
        tid = terms[tid]["replaced_by"]
    return tid

T = parse_obo(OBO)
name = lambda tid: T[tid]["name"]
print(len(T), "terms; order:", [name(t) for t in check_dag(T)][:4], "...")
for tid in ("TOY:0006", "TOY:0005"):
    print(name(tid), "->", sorted(name(a) for a in ancestors(T, tid)),
          "| is_a only:", sorted(name(a) for a in ancestors(T, tid, ("is_a",))))
print("TOY:0008 ->", resolve(T, "TOY:0008"), name(resolve(T, "TOY:0008")))
```

```text
8 terms; order: ['cellular_component', 'mitochondrial lumen', 'organelle', 'cytoplasm'] ...
mitochondrial inner membrane -> ['cellular_component', 'cytoplasm', 'membrane', 'mitochondrion', 'organelle'] | is_a only: ['cellular_component', 'membrane']
mitochondrial matrix -> ['cellular_component', 'cytoplasm', 'mitochondrion', 'organelle'] | is_a only: []
TOY:0008 -> TOY:0005 mitochondrial matrix
```

A real ontology file has more tags (definitions, synonyms, cross-references) and stanza types; for the full GO, use a maintained parser and keep this one as a model of what it does. Topological sorting itself is covered in [[Topological Sort]].

## Worked example

> [!example] What does one annotation say? (toy ontology)
> A protein is annotated to "mitochondrial inner membrane" (`TOY:0006`).
> 1. **Direct parents.** `is_a` membrane, `part_of` mitochondrion.
> 2. **Follow `is_a` and `part_of`.** From mitochondrion: `is_a` organelle, `part_of` cytoplasm; all three branches end at the root cellular_component. The output above lists five ancestors.
> 3. **Read the conclusions.** The protein is in a membrane, in a mitochondrion, in the cytoplasm, and (through parthood) in an organelle: it is *not* itself an organelle. The relation chain inner membrane `part_of` mitochondrion `is_a` organelle composes to `part_of`.
> 4. **Restrict to `is_a`.** Only membrane and the root remain: a tool that ignores `part_of` loses the mitochondrial and cytoplasmic localization, and a gene set built for "mitochondrion" would miss this protein.

## Common misconceptions

> [!warning] "An ontology is a tree of categories"
> Terms have several parents (mitochondrion is an organelle and part of the cytoplasm),[^go-rel] so "the" path to the root and "the" depth of a term do not exist. Code that stores one parent per term silently drops relations.

> [!warning] "Term names are good keys"
> Names are reworded and terms become obsolete between releases.[^go] Store identifiers, record the release, and resolve obsolete identifiers before comparing results.

> [!warning] "Every edge propagates annotations"
> Propagation follows `is_a` and `part_of`; `regulates` does not carry an annotation to the regulated process.[^go-rel] A gene annotated to "regulation of a metabolic process" is not thereby annotated to the metabolic process.

> [!warning] "A controlled vocabulary is already an ontology"
> A list of approved terms removes synonyms, but without typed relations and definitions nothing can be inferred: the reasoning in the worked example needs the edges.

## Exercises

> [!question] Exercise 1 (L2)
> Give the relation type of each statement and say whether an annotation to the first term carries over to the second: (a) nucleus / organelle; (b) nuclear envelope / nucleus; (c) regulation of cell division / cell division; (d) protein kinase activity / kinase activity.

> [!success]- Solution
> (a) `is_a`: yes. (b) `part_of`: yes. (c) `regulates`: no, regulating is not doing. (d) `is_a` (a protein kinase activity is a kind of kinase activity): yes.

> [!question] Exercise 2 (L2, Python)
> A curator error adds `organelle part_of mitochondrial inner membrane`. Show that the validator rejects the file and print the cycle.

> [!success]- Solution
> With the functions above:
> ```python
> bad = parse_obo(OBO)
> bad["TOY:0002"]["parents"].append(("part_of", "TOY:0006"))
> try:
>     check_dag(bad)
> except CycleError as err:
>     print("CycleError:", [name(t) for t in err.args[1]])
> ```
> ```text
> CycleError: ['organelle', 'mitochondrion', 'mitochondrial inner membrane', 'organelle']
> ```
> The cycle reads: organelle has inner membrane as parent, inner membrane has mitochondrion, mitochondrion has organelle. On a cyclic graph every term of the loop would be its own ancestor and "more general than" would no longer be a partial order ([[Binary Relation]]), so ontology releases are checked for acyclicity.

> [!question] Exercise 3 (L3)
> Using the readings "every $X$ is a $Y$" for $X$ `is_a` $Y$ and "every $X$ is part of some $Y$" for $X$ `part_of` $Y$, prove that $X$ `is_a` $Y$, $Y$ `part_of` $Z$ implies $X$ `part_of` $Z$, and that $X$ `part_of` $Y$, $Y$ `is_a` $Z$ also implies $X$ `part_of` $Z$. Why does $X$ `part_of` $Y$, $Y$ `regulates` $Z$ not give $X$ `part_of` $Z$?

> [!success]- Solution
> First: take an instance $x$ of $X$; it is a $Y$, and every $Y$ is part of some $Z$, so $x$ is part of some $Z$. Second: $x$ is part of some $y \in Y$, and $y$ is a $Z$, so $x$ is part of some $Z$. Third: $x$ is part of some $y$, and $y$ regulates some $z$; nothing makes $x$ a part of $z$. A subprocess of a regulatory process regulates (or helps regulate), it does not take part in the regulated process; this is why propagation is restricted to `is_a` and `part_of`.

> [!question] Exercise 4 (L3, Python)
> Invented annotations: g1 matrix; g2, g3 inner membrane; g4 cytoplasm; g5 membrane; g6 organelle; g7 the obsolete "mitochondrial lumen". Propagate (after resolving obsolete terms), compute the information content of six terms, and the similarity of matrix vs inner membrane, inner membrane vs membrane, matrix vs cytoplasm.

> [!success]- Solution
> ```python
> from math import log2
>
> direct = {"g1": ["TOY:0005"], "g2": ["TOY:0006"], "g3": ["TOY:0006"], "g4": ["TOY:0003"],
>           "g5": ["TOY:0007"], "g6": ["TOY:0002"], "g7": ["TOY:0008"]}   # invented
> genes_of = {tid: set() for tid in T}
> for g, tids in direct.items():
>     for tid in tids:
>         tid = resolve(T, tid)
>         for u in {tid} | ancestors(T, tid):
>             genes_of[u].add(g)
> N = len(genes_of["TOY:0001"])
> ic = {tid: log2(N / len(gs)) for tid, gs in genes_of.items() if gs}
> for tid in ("TOY:0001", "TOY:0003", "TOY:0004", "TOY:0005", "TOY:0006", "TOY:0007"):
>     print(f"{name(tid):30s} genes={len(genes_of[tid])} IC={ic[tid]:.3f}")
>
> def resnik(t1, t2):
>     common = ({t1} | ancestors(T, t1)) & ({t2} | ancestors(T, t2))
>     best = max(common, key=lambda u: ic[u])
>     return name(best), round(ic[best], 3)
>
> print("sim(matrix, inner membrane):", resnik("TOY:0005", "TOY:0006"))
> print("sim(inner membrane, membrane):", resnik("TOY:0006", "TOY:0007"))
> print("sim(matrix, cytoplasm):", resnik("TOY:0005", "TOY:0003"))
> ```
> ```text
> cellular_component             genes=7 IC=0.000
> cytoplasm                      genes=5 IC=0.485
> mitochondrion                  genes=4 IC=0.807
> mitochondrial matrix           genes=2 IC=1.807
> mitochondrial inner membrane   genes=2 IC=1.807
> membrane                       genes=3 IC=1.222
> sim(matrix, inner membrane): ('mitochondrion', 0.807)
> sim(inner membrane, membrane): ('membrane', 1.222)
> sim(matrix, cytoplasm): ('cytoplasm', 0.485)
> ```
> g7 counts for the matrix after resolution (2 genes). Matrix and inner membrane share mitochondrion as their most informative common ancestor; membrane is more informative than mitochondrion here only because fewer toy genes reach it. IC depends on the annotation corpus, not on the graph alone.

> [!question] Exercise 5 (L3)
> An enrichment result computed in 2022 reports `TOY:0008`; you rerun with a 2026 release where it is obsolete. List the decisions your pipeline must make and log, and explain why comparing the two runs' p-values term by term can mislead even after mapping.

> [!success]- Solution
> Decisions: map obsolete identifiers to their replacement when one is given; report those with no replacement as unmapped; deduplicate genes that now reach the same term twice; record both releases. Even after mapping, the term's gene set has changed (merged terms gain genes, new terms and edges move genes between sets, annotations are added), so its size, its expected overlap and its p-value change for reasons unrelated to the experiment. Compare runs only with the same release, or rerun both.

## Mastery checklist

- [ ] 1 Recognized: I can define an ontology and distinguish it from a controlled vocabulary and a taxonomy.
- [ ] 2 Understood: I can explain identifiers, namespaces, `is_a`, `part_of` and `regulates`, and which relations propagate annotations, and why.
- [ ] 3 Practiced: I parsed an OBO-style file, checked acyclicity, computed ancestors restricted to relation types, and resolved obsolete terms.
- [ ] 4 Applied: I computed ancestors of real GO terms from a GO release and used Sequence Ontology types when validating a GFF3 file.
- [ ] 5 Explained: I can explain the OBO Foundry's coordination problem, why depth is a poor specificity measure, how information content depends on the annotation corpus, and why releases must be pinned.

## References

[^go-rel]: [[Gene Ontology]], documentation page "Relations in the Gene Ontology": terms as nodes and relations as edges (`is_a`, `part_of`, `has_part`, `regulates`); parent closer to the root; several parents (mitochondrion `is_a` organelle and `part_of` cytoplasm); no cycles; annotations propagate over `is_a` and `part_of`, while `regulates` relations do not support the true path rule.
[^go]: [[Gene Ontology]], "The Gene Ontology knowledgebase in 2023", *Genetics* 224(1), and the GO documentation: ontology, annotations and GO-CAMs; GO identifiers; OBO flat-file distribution; knowledge biased toward model organisms; the ontology changes between releases.
[^ashburner]: [[Ashburner 2000 - Gene Ontology - Tool for the Unification of Biology]], *Nature Genetics* 25(1):25-29: limited interoperability of genomic databases as the motivation; biological process, molecular function and cellular component as independent ontologies; founding model-organism databases.
[^smith]: [[Smith 2007 - The OBO Foundry - Coordinated Evolution of Ontologies to Support Biomedical Data Integration]], *Nature Biotechnology* 25(11):1251-1255: proliferation of ontologies as an obstacle to integration; coordinated reform under shared, evolving principles.
[^so]: [[Sequence Ontology GFF3 Specification]], column 3: the feature type is a Sequence Ontology term.
[^pubmed]: [[PubMed]], About page: MEDLINE citations are indexed with MeSH (Medical Subject Headings).
