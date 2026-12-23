---
aliases:
  - MeSH
  - MeSH Terms
  - MeSH Thesaurus
  - Thésaurus MeSH
tags:
  - type/concept
  - domain/scientific-practice
  - domain/bioinformatics
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Literature Search]]"
  - "[[Primary Literature]]"
  - "[[Set]]"
  - "[[Tree (Data Structure)]]"
related:
  - "[[Biological Ontology]]"
  - "[[Systematic Review]]"
  - "[[Directed Acyclic Graph]]"
  - "[[Metadata]]"
  - "[[Over-Representation Analysis]]"
  - "[[String]]"
projects: []
sources:
  - "[[NLM MeSH]]"
  - "[[PubMed]]"
---

# Medical Subject Headings

> [!abstract]
> MeSH is the controlled vocabulary of the National Library of Medicine: every MEDLINE article is tagged with headings from a set of hierarchical trees, so one search on a heading finds the papers that say "tumor", "cancer" or "neoplasm", and, by default, those indexed with any narrower heading too.

## Definition

**Medical Subject Headings (MeSH)** is the thesaurus that the US National Library of Medicine (NLM) uses to index the biomedical literature. Its main records are **descriptors** (main headings), arranged in hierarchies called **trees**; each descriptor has a preferred term, **entry terms** (synonyms treated as equivalent for indexing and retrieval) and one or more **tree numbers** giving its positions in the trees. **Qualifiers** (subheadings) narrow a descriptor to one aspect, such as its genetics, and **Supplementary Concept Records** cover specific chemicals and other substances.[^mesh] MEDLINE, the largest component of [[PubMed]], is the part indexed with MeSH.[^pubmed]

## Why it matters

- **Synonyms and spelling.** Free text misses papers that use another word for the same concept; a descriptor gathers them, because entry terms map to it.[^mesh]
- **Recall in systematic searches.** A [[Systematic Review]] combines MeSH headings with free-text words to approach complete recall ([[Literature Search#Deeper (L2)]]).
- **Metadata for text mining.** Each MEDLINE record carries its headings, so a set of PMIDs can be described, compared or tested for over-represented headings, like genes and GO terms ([[Over-Representation Analysis]]).
- **The same idea as GO.** MeSH is a controlled vocabulary of the same family as the [[Biological Ontology|biological ontologies]] used to annotate genes; learning one prepares for the other.

## Core (L2)

### The four record types

| Record | Role | Example |
|---|---|---|
| Descriptor | the concept used to index and search | `Breast Neoplasms` |
| Entry term | synonym pointing to a descriptor | "breast cancer" points to `Breast Neoplasms` |
| Qualifier | one aspect of a descriptor, written `Descriptor/qualifier` | `Breast Neoplasms/genetics` |
| Supplementary Concept Record | specific substances and other narrow concepts, linked to descriptors | a newly described drug |

Not every descriptor accepts every qualifier: the MeSH Browser lists the allowable ones for each descriptor.[^mesh]

### Trees and tree numbers

Descriptors sit in trees that run from broad to specific, so a search can be made at any level of specificity. A tree number encodes a path (each dotted block is one level), and a descriptor can have **several tree numbers**, one per branch where it belongs.[^mesh]

```mermaid
flowchart TD
    C["Diseases [C]"] --> N["Neoplasms"]
    N --> NS["Neoplasms by Site"]
    C --> SK["Skin and Connective Tissue Diseases"]
    SK --> SD["Skin Diseases"]
    SD --> BD["Breast Diseases"]
    NS --> BN["Breast Neoplasms"]
    BD --> BN
    BN --> BNM["Breast Neoplasms, Male"]
```

*Simplified fragment: intermediate levels and siblings are omitted; check current positions in the MeSH Browser.* `Breast Neoplasms` has two parents, hence two tree numbers, and the narrower `Breast Neoplasms, Male` below it.

### Searching with MeSH in PubMed

PubMed field tags for MeSH:[^pmguide]

| Tag | Meaning | Example |
|---|---|---|
| `[mh]` | heading, **exploded**: also retrieves records indexed with any narrower heading | `"Breast Neoplasms"[mh]` |
| `[mh:noexp]` | this heading only, no narrower ones | `"Breast Neoplasms"[mh:noexp]` |
| `[majr]` | heading marked as a major topic of the article | `"Breast Neoplasms"[majr]` |
| `Descriptor/qualifier[mh]` | descriptor restricted to one aspect | `"Breast Neoplasms/genetics"[mh]` |
| `[sh]` | qualifier attached to any descriptor | `genetics[sh]` |

Untagged words also reach MeSH: automatic term mapping translates them to matching headings and adds them to the search.[^pmguide]

**Who assigns the headings.** Indexers assign the most specific heading available; since April 2022 all MEDLINE journals are indexed automatically, with human review for part of the output, and since 2024 the algorithm is MTIX, a neural network trained on earlier MEDLINE indexing.[^mesh] Records outside MEDLINE, and new records not yet indexed, have **no MeSH headings**,[^pubmed] which is why a robust concept block is always `MeSH OR free text`.

## Advanced (L3)

- **Explosion is subtree retrieval.** Exploding a heading returns the union of the records indexed with every descriptor in the subtrees under all its tree numbers. Because indexing uses the most specific heading, `[mh:noexp]` silently drops papers indexed only with narrower terms (Worked example).
- **A poly-hierarchy.** Each tree is a [[Tree (Data Structure)|tree]] of tree numbers, but a descriptor with several tree numbers has several parents, so the descriptors form a [[Directed Acyclic Graph]]. MeSH is less formal than an OBO ontology: its links mean "broader/narrower" without typed relations such as `is_a` and `part_of` ([[Biological Ontology]]).
- **The vocabulary changes.** Descriptors and qualifiers are revised every year,[^mesh] so a query reruns identically only if you also record the MeSH year. A heading introduced recently has been applied only to papers indexed after its introduction: older papers on the topic sit under its former, broader heading.
- **Automated indexing is a model.** With machine indexing, headings are predictions with errors; treat MeSH as high-recall metadata to combine with text, not as ground truth.

## Mathematical representation

Let $\mathcal{D}$ be the set of descriptors, $T(d)$ the set of tree numbers of $d \in \mathcal{D}$ (strings of dot-separated blocks), and $I(d)$ the set of records indexed with $d$. For tree numbers $t, u$, write $t \preceq u$ when the blocks of $t$ are a prefix of the blocks of $u$ (so `C04.588` $\preceq$ `C04.588.180` but not `C04.5880`). The **explosion** of $d$ is

$$E(d) = \{ d' \in \mathcal{D} : \exists\, t \in T(d),\ u \in T(d'),\ t \preceq u \},$$

and the result sets of the field tags are

$$R(d[\mathrm{mh}]) = \bigcup_{d' \in E(d)} I(d'), \qquad R(d[\mathrm{mh{:}noexp}]) = I(d) \subseteq R(d[\mathrm{mh}]).$$

> [!tip] In plain words
> Take a heading and collect everything filed below it in the tree, itself included, like opening a folder with all its subfolders. A heading filed in several places brings along what is below it in each place.
>
> The normal search gathers the records tagged with the heading or with any narrower heading below it. With noexp, only the records tagged with the heading itself remain, so the result is never larger.

The lowest common ancestor of two tree numbers is their longest common block prefix. A concept block $c$ with headings $h_i$ and text words $w_j$ retrieves $R(c) = \bigcup_i R(h_i) \cup \bigcup_j R(w_j)$, and the query is $\bigcap_c R(c)$ ([[Set]]).

## Computational representation

Tree numbers are [[String|strings]], and "is below" is a prefix test at a dot boundary. The thesaurus below is **invented** (letters `X`, invented names) to show the mechanics without claiming real tree numbers:

```python
# Invented mini-thesaurus shaped like MeSH: descriptor -> its tree numbers.
TREE = {
    "Disorders": ["X01"],
    "Growths": ["X01.100"],
    "Growths by Site": ["X01.100.200"],
    "Skin Growths": ["X01.100.200.700"],
    "Gland Disorders": ["X01.300"],
    "Gland Growths": ["X01.100.200.050", "X01.300.400"],  # two branches
    "Gland Growths, Male": ["X01.100.200.050.010", "X01.300.400.010"],
}


def is_under(number: str, ancestor: str) -> bool:
    """True if tree number `number` equals `ancestor` or lies below it."""
    return number == ancestor or number.startswith(ancestor + ".")


def explode(descriptor: str, tree: dict[str, list[str]] = TREE) -> list[str]:
    """The descriptor and every descriptor below any of its tree numbers."""
    roots = tree[descriptor]
    return sorted(d for d, numbers in tree.items()
                  if any(is_under(n, r) for n in numbers for r in roots))


print(explode("Growths by Site"))
print(explode("Gland Disorders"))
print(is_under("X01.100.2000", "X01.100.200"), "X01.100.2000".startswith("X01.100.200"))
```

```text
['Gland Growths', 'Gland Growths, Male', 'Growths by Site', 'Skin Growths']
['Gland Disorders', 'Gland Growths', 'Gland Growths, Male']
False True
```

`Gland Growths` is reached from both branches; a bare `startswith` would wrongly put `X01.100.2000` under `X01.100.200`.

A query builder that writes one block per concept, MeSH headings OR free text, then joins blocks with AND. The headings are real descriptor names, but check each in the MeSH Browser before use; no search is run here:

```python
from dataclasses import dataclass, field


@dataclass
class Concept:
    """One concept of the question: MeSH headings plus free-text synonyms."""
    mesh: list[str]
    text: list[str] = field(default_factory=list)
    major: bool = False             # [majr]: heading is a main point of the paper
    exploded: bool = True           # False -> [mh:noexp]
    qualifier: str | None = None    # "genetics" -> "Heading/genetics"

    def clause(self) -> str:
        tag = ("majr" if self.major else "mh") + ("" if self.exploded else ":noexp")
        heads = [f"{h}/{self.qualifier}" if self.qualifier else h for h in self.mesh]
        terms = [f'"{h}"[{tag}]' for h in heads]
        terms += [f'"{t}"[tiab]' if " " in t else f"{t}[tiab]" for t in self.text]
        return terms[0] if len(terms) == 1 else "(" + " OR ".join(terms) + ")"


def build_query(*concepts: Concept) -> str:
    """OR within each concept, AND across concepts."""
    return " AND ".join(c.clause() for c in concepts)


male_bc = Concept(["Breast Neoplasms, Male"], ["male breast cancer"], qualifier="genetics")
ngs = Concept(["High-Throughput Nucleotide Sequencing"],
              ["next-generation sequencing", "exome sequencing"])
print(build_query(male_bc, ngs))
print(build_query(Concept(["Saccharomyces cerevisiae"], major=True),
                  Concept(["Gene Expression Profiling"], exploded=False)))
```

```text
("Breast Neoplasms, Male/genetics"[mh] OR "male breast cancer"[tiab]) AND ("High-Throughput Nucleotide Sequencing"[mh] OR "next-generation sequencing"[tiab] OR "exome sequencing"[tiab])
"Saccharomyces cerevisiae"[majr] AND "Gene Expression Profiling"[mh:noexp]
```

Pass the string as the `term` of an ESearch call to script it ([[Literature Search#Advanced (L3)]]).

## Worked example

> [!example] Explode, no-explode and free text on toy result sets (invented PMIDs)
> Seven relevant papers: 11 to 13 indexed with `Breast Neoplasms` itself, 14 and 15 with the narrower `Breast Neoplasms, Male`, 16 and 17 too recent to be indexed. A title/abstract phrase search finds 12, 15, 16, 17 and one off-topic paper, 18.
> ```python
> parent_only = {11, 12, 13}        # indexed with "Breast Neoplasms" itself
> child = {14, 15}                  # indexed with the narrower "Breast Neoplasms, Male"
> not_indexed = {16, 17}            # recent records, no MeSH yet
> tiab_hits = {12, 15, 16, 17, 18}  # contain the phrase in title/abstract (18: off-topic)
> relevant = parent_only | child | not_indexed
> for name, found in [("[mh]", parent_only | child), ("[mh:noexp]", parent_only),
>                     ("[tiab]", tiab_hits), ("[mh] OR [tiab]", parent_only | child | tiab_hits)]:
>     hit = found & relevant
>     print(f"{name:15} found={len(found)} recall={len(hit)/len(relevant):.2f} "
>           f"precision={len(hit)/len(found):.2f}")
> ```
> ```text
> [mh]            found=5 recall=0.71 precision=1.00
> [mh:noexp]      found=3 recall=0.43 precision=1.00
> [tiab]          found=5 recall=0.57 precision=0.80
> [mh] OR [tiab]  found=8 recall=1.00 precision=0.88
> ```
> 1. Explosion adds the two papers indexed with the narrower heading: `[mh:noexp]` loses them.
> 2. MeSH alone misses the two unindexed papers; free text alone misses three papers that use other words.
> 3. The union reaches full recall for a small loss of precision, which hand screening removes.

## Common misconceptions

> [!warning] "A MeSH search finds every paper on the topic"
> Only MEDLINE records carry MeSH, and new records are searchable before they are indexed.[^pubmed] Always OR the heading with free-text synonyms.

> [!warning] "No-explode is just a more precise search"
> Indexers pick the most specific heading, so papers on a narrower concept are indexed only with the narrower heading: `[mh:noexp]` excludes them, often by mistake.

> [!warning] "Entry terms are separate concepts"
> Entry terms are synonyms of one descriptor, equivalent to it for indexing and retrieval.[^mesh] Searching "breast cancer" and "breast neoplasms" as two concepts joined by AND is a mistake.

> [!warning] "MeSH is fixed"
> Descriptors and qualifiers are revised every year.[^mesh] Save the MeSH year with the query, as you save the date ([[Reference Management]]).

## Exercises

> [!question] Exercise 1 (L2)
> Write a PubMed query for papers whose **main topic** is *Saccharomyces cerevisiae* and that are about the **genetics** of `Cell Cycle`, then the same query robust to unindexed records.

> [!success]- Solution
> `"Saccharomyces cerevisiae"[majr] AND "Cell Cycle/genetics"[mh]`. Robust version: `("Saccharomyces cerevisiae"[majr] OR "Saccharomyces cerevisiae"[tiab] OR yeast[tiab]) AND ("Cell Cycle/genetics"[mh] OR "cell cycle"[tiab])`. Free text cannot express "major topic" or a qualifier, so the robust version trades precision for recall.[^pmguide]

> [!question] Exercise 2 (L2)
> A heading returns 1,240 records with `[mh]` and 910 with `[mh:noexp]`. How many records are indexed only with narrower headings? Can `[mh:noexp]` ever return more records than `[mh]`?

> [!success]- Solution
> $1240 - 910 = 330$, since $R(d[\mathrm{mh{:}noexp}]) = I(d) \subseteq R(d[\mathrm{mh}])$ and the difference is the set of records indexed with descendants but not with $d$ itself. No: the no-explode set is always a subset.

> [!question] Exercise 3 (L2, Python)
> With `Concept` and `build_query`, write the query for "RNA-seq in *Arabidopsis*", using the headings `Arabidopsis` and `Sequence Analysis, RNA` and the free-text words `arabidopsis` and `RNA-seq`.

> [!success]- Solution
> ```python
> plant = Concept(["Arabidopsis"], ["arabidopsis"])
> rnaseq = Concept(["Sequence Analysis, RNA"], ["RNA-seq"])
> print(build_query(plant, rnaseq))
> # ("Arabidopsis"[mh] OR arabidopsis[tiab]) AND ("Sequence Analysis, RNA"[mh] OR RNA-seq[tiab])
> ```
> One block per concept, synonyms ORed inside, blocks ANDed: the structure of [[Literature Search]], with MeSH added to each block.

> [!question] Exercise 4 (L3, Python)
> Write `lowest_common_ancestor(a, b)` for two tree numbers, and use `TREE` to name the narrowest common heading of `Gland Growths` (first tree number) and `Skin Growths`.

> [!success]- Solution
> ```python
> def lowest_common_ancestor(a: str, b: str) -> str:
>     """Longest shared prefix of two tree numbers, cut at a dot boundary."""
>     shared = []
>     for x, y in zip(a.split("."), b.split(".")):
>         if x != y:
>             break
>         shared.append(x)
>     return ".".join(shared)
>
> by_number = {n: d for d, ns in TREE.items() for n in ns}
> print(lowest_common_ancestor("X01.100.200.050", "X01.100.200.700"))
> print(by_number[lowest_common_ancestor("X01.100.200.050", "X01.100.200.700")])
> print(lowest_common_ancestor("X01.300.400.010", "X01.100.200.700"))
> ```
> Output: `X01.100.200`, `Growths by Site`, then `X01`. Comparing blocks, not characters, avoids the `X01.100.2000` trap. With several tree numbers per descriptor, take the deepest result over all pairs.

> [!question] Exercise 5 (L3)
> A review protocol searches MeSH headings only, without free text, and is run once in 2026. Give three reasons why it may miss relevant papers, and what to record so that another team can rerun it.

> [!success]- Solution
> (1) Records not yet indexed, or outside MEDLINE, have no headings;[^pubmed] (2) papers from before a heading was introduced are indexed under an older, broader heading; (3) automated indexing makes errors.[^mesh] Record the full query, the date, the database, the MeSH year and the number of hits, and pair each heading with free-text synonyms ([[Systematic Review]]).

## Mastery checklist

- [ ] 1 Recognized: I can say what MeSH is, who maintains it and which part of PubMed it indexes.
- [ ] 2 Understood: I can explain descriptors, entry terms, qualifiers, tree numbers and what explosion does.
- [ ] 3 Practiced: I can write `[mh]`, `[mh:noexp]`, `[majr]` and qualifier queries, and build MeSH OR free-text blocks in code.
- [ ] 4 Applied: I searched a real Lab topic with MeSH plus free text and saved the query, date and MeSH year.
- [ ] 5 Explained: I can explain why MeSH-only searches miss recent papers and why no-explode loses records.

## References

[^mesh]: [[NLM MeSH]], "Introduction to MeSH" (structure, trees and tree numbers, qualifiers, entry terms, annual update), MEDLINE indexing FAQ (automation from April 2022) and NLM Technical Bulletin 2024 (MTIX).
[^pubmed]: [[PubMed]], About page: MEDLINE is the component indexed with MeSH.
[^pmguide]: [[PubMed]], PubMed User Guide: MeSH search field tags (`[mh]`, `[mh:noexp]`, `[majr]`, `[sh]`) and automatic term mapping.
