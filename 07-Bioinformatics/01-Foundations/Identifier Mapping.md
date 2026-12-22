---
aliases:
  - ID Mapping
  - ID Conversion
  - Identifier Conversion
  - Gene ID Conversion
  - Cross-Reference
  - Xref
  - Conversion d'identifiants
tags:
  - type/concept
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Accession Number]]"
  - "[[Biological Database]]"
  - "[[Gene]]"
  - "[[Hash Table]]"
related:
  - "[[Binary Relation]]"
  - "[[Bipartite Graph]]"
  - "[[Disjoint-Set Data Structure]]"
  - "[[Relational Algebra]]"
  - "[[Ortholog]]"
  - "[[Gene Ontology Annotation]]"
  - "[[Programmatic Database Access]]"
  - "[[Persistent Identifier]]"
projects:
  - "[[bio-core]]"
sources:
  - "[[HGNC]]"
  - "[[NCBI]]"
  - "[[Ensembl]]"
  - "[[UniProt]]"
  - "[[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]]"
---

# Identifier Mapping

> [!abstract]
> Identifier mapping converts the name of a gene or protein in one database into its names in another (Ensembl to NCBI Gene, symbol to UniProt); because databases cut biology into different entities and releases, the correspondence is a relation with one-to-many and many-to-one cases, and every conversion must say what it did with them.

## Definition

**Identifier mapping** (ID conversion) translates an identifier of an entity in one namespace into the identifiers of the corresponding entities in another, using the cross-references (xrefs) that databases publish. The result is a **relation**, not a function: an identifier can map to one, several or no identifiers on the other side, and several source identifiers can share a target. Identifiers themselves are described in [[Accession Number]]; this note is about moving between them.

## Why it matters

- **Joining data.** An RNA-seq count table keyed by Ensembl gene IDs, a pathway database keyed by NCBI Gene IDs and a proteomics table keyed by UniProt accessions can only be combined after mapping; every unmapped or duplicated row silently changes the result.
- **Enrichment and annotation.** [[Gene Ontology Annotation]] files are keyed by their own database's identifiers: genes lost in mapping are absent from every term, which biases [[Over-Representation Analysis]].
- **Symbols are fragile.** Gene symbols change, have aliases and are mangled by spreadsheets: in supplementary Excel files of 18 journals (2005-2015), 19.6 % of papers with gene lists contained symbols converted to dates or numbers.[^ziemann]

## Core (L2)

### Namespaces and what they name

| Namespace | Identifies | Human *TP53* |
|---|---|---|
| [[HGNC]] | a human gene: approved symbol and stable HGNC ID[^hgnc] | `TP53`, `HGNC:11998` |
| NCBI Gene | a gene, by an integer Gene ID | `7157` |
| [[Ensembl]] | gene, transcript, protein (`ENSG`, `ENST`, `ENSP`), versioned[^ensembl] | `ENSG00000141510` |
| [[UniProt]] | a protein entry (accession)[^uniprot] | `P04637` |

The NCBI Gene record 7157 gives TP53 as the official symbol from HGNC, with cross-references to `HGNC:11998` and `ENSG00000141510`;[^ncbigene] the reviewed UniProt entry `P04637` describes the p53 protein.[^uniprot] Four databases, four identifiers, one gene: and this is the easy case.

### Levels and cardinalities

The entities differ: a gene has several transcripts, a transcript may encode a protein that UniProt describes in one entry with several isoforms. Mapping between levels is one-to-many by construction. For a mapping $M$ from namespace $X$ to $Y$, each source identifier falls into one class:

| Class | Meaning | Typical cause |
|---|---|---|
| 1:1 | one target, used by no other source | the hoped-for case |
| 1:n | several targets | one gene, several protein entries or transcripts |
| n:1 | one target shared with other sources | two gene models for one protein sequence, merged records |
| n:m | both | families of near-identical genes |
| 1:0 | no target | non-coding genes have no protein entry; records missing in the other database's release |

```mermaid
flowchart LR
  A[ENSG_A] --> P1[P0TOY1]
  B[ENSG_B] --> P2[P0TOY2]
  B --> Q3[Q0TOY3]
  G[ENSG_G] --> P6[P0TOY6]
  H[ENSG_H] --> P6
  C[ENSG_C]
```

*Invented mapping: A is 1:1, B is 1:n, G and H are n:1, C is 1:0. The connected components of this bipartite graph are the units a conversion must handle together.*

### Symbols are not identifiers

HGNC approves one symbol per human gene and records each gene's **previous** symbols (replaced) and **alias** symbols (in use elsewhere); its checker tests input symbols against approved, previous, withdrawn and alias symbols, and HGNC asks large resources to cite genes by HGNC ID.[^hgnc] Previous and alias symbols can collide with another gene's symbol, so resolving a symbol can return several genes. Spreadsheets add their own errors: `SEPT2` becomes `2-Sep` and `MARCH1` becomes `1-Mar`;[^ziemann] such genes now carry new approved symbols (`MARCH1` is a previous symbol of `MARCHF1`).[^hgnc]

### Policies, stated and counted

No policy is right for every question; the error is to apply one silently.

| Policy | 1:n | n:1 | Effect on a table of counts |
|---|---|---|---|
| Unique only | drop | keep, sum | totals shrink; ambiguous genes vanish |
| Explode | copy to every target | keep, sum | totals inflate; the same reads are counted twice |
| Representative | pick one target by a documented rule (e.g. a reviewed entry) | keep, sum | totals kept, choice must be reported |
| Aggregate by component | merge the component into one feature | same | no double counting, coarser features |

Whatever the policy, report how many inputs fell in each class and how many were lost.

## Advanced (L3)

- **Mapping graphs.** Sources and targets form a [[Bipartite Graph]]; its connected components, found with a [[Disjoint-Set Data Structure]], are the many-to-many clusters. A component, not an identifier, is the unit that can be converted without arbitrary choices.
- **Composition creates false pairs.** Mapping Ensembl → NCBI → UniProt through an intermediate namespace adds every combination inside an n:m intermediate (Mathematical representation; the code finds two false pairs). Use direct cross-references from one authoritative source when they exist, and never chain through gene symbols.
- **Releases.** Records are created, merged, split and retired; Ensembl versions count model changes,[^ensembl] and one UniProt entry can carry several accessions.[^uniprot] Join on unversioned stable identifiers, keep versions for provenance, and record the release of every mapping table ([[Persistent Identifier]]).
- **Not orthology.** Mapping a mouse gene to "its" human gene is an evolutionary inference with its own one-to-many cases ([[Ortholog]]), not an identifier conversion.
- **Services.** Mapping tables can be downloaded or queried: UniProt runs an ID mapping service and Ensembl exposes cross-references through its REST API ([[Programmatic Database Access]]).[^uniprot][^ensembl]

## Mathematical representation

- A mapping is a relation $M \subseteq X \times Y$. Write $M(x) = \{y : (x, y) \in M\}$ and $M^{-1}(y) = \{x : (x, y) \in M\}$.
- $M$ is a function iff $|M(x)| \le 1$ for all $x$, injective iff $|M^{-1}(y)| \le 1$ for all $y$. The class of $x$ is 1:0 if $M(x) = \emptyset$; otherwise "1" or "n" on each side according to $|M(x)| > 1$ and $\exists y \in M(x): |M^{-1}(y)| > 1$.
- **Composition** through $Z$: $(N \circ M)(x) = \bigcup_{z \in M(x)} N(z)$. If the three namespaces come from rows $(x, z, y)$ of one table, every direct pair $(x, y)$ is in the composition, but the composition also contains $(x, y')$ whenever $x$ and $x'$ share $z$ and $(x', z, y')$ is a row: false pairs come from n:1 steps followed by 1:n steps.
- **Totals.** For values $v_x$, the explode policy gives $\sum_x v_x |M(x)|$ and the unique policy $\sum_{x : |M(x)| = 1} v_x$; the total is preserved for all inputs only if every $x$ has exactly one target.

## Computational representation

A cross-reference table as rows of three namespaces (invented identifiers), relations as dictionaries of sets ([[Hash Table]]), classification, two policies, components by union-find, composition, and symbol resolution against invented HGNC-like tables.

```python
import re
from collections import defaultdict

# Invented cross-reference table: (Ensembl-like gene, NCBI-like gene, UniProt-like entry); None = no counterpart.
XREF = [("ENSG_A", "1001", "P0TOY1"), ("ENSG_B", "1002", "P0TOY2"), ("ENSG_B", "1002", "Q0TOY3"),
        ("ENSG_C", "1003", None), ("ENSG_D", "1004", "P0TOY4"), ("ENSG_E", "1004", "P0TOY5"),
        ("ENSG_F", None, None), ("ENSG_G", "1005", "P0TOY6"), ("ENSG_H", "1006", "P0TOY6")]
COL = {"ensembl": 0, "ncbi": 1, "uniprot": 2}

def relation(src, dst):
    """Forward and reverse maps between two namespaces, as dicts of sets."""
    fwd, rev = defaultdict(set), defaultdict(set)
    for row in XREF:
        x, y = row[COL[src]], row[COL[dst]]
        if x is None:
            continue
        fwd[x]                                        # register x even when unmapped
        if y is not None:
            fwd[x].add(y); rev[y].add(x)
    return fwd, rev

def classify(x, fwd, rev):
    """1:0 (unmapped), 1:1, 1:n, n:1 or n:m, seen from source identifier x."""
    ys = fwd[x]
    if not ys:
        return "1:0"
    many_src = any(len(rev[y]) > 1 for y in ys)
    return {(False, False): "1:1", (True, False): "1:n", (False, True): "n:1", (True, True): "n:m"}[
        (len(ys) > 1, many_src)]

fwd, rev = relation("ensembl", "uniprot")
print({x: (sorted(fwd[x]), classify(x, fwd, rev)) for x in sorted(fwd)})

counts = {"ENSG_A": 10, "ENSG_B": 20, "ENSG_C": 5, "ENSG_D": 7, "ENSG_E": 3, "ENSG_F": 1,
          "ENSG_G": 4, "ENSG_H": 6}                   # invented read counts per gene
def map_counts(counts, fwd, policy):
    out = defaultdict(int)
    for x, v in counts.items():
        ys = sorted(fwd[x])
        if policy == "unique" and len(ys) == 1:
            out[ys[0]] += v                           # n:1 sources are summed
        elif policy == "explode":
            for y in ys:
                out[y] += v                           # value copied to every target
    return dict(out)
for policy in ("unique", "explode"):
    m = map_counts(counts, fwd, policy)
    print(f"{policy:8s} {m} total={sum(m.values())} (input total {sum(counts.values())})")

def components(pairs):
    """Connected components of the bipartite mapping graph (union-find with path halving)."""
    parent = {}
    def find(a):
        parent.setdefault(a, a)
        while parent[a] != a:
            parent[a] = parent[parent[a]]; a = parent[a]
        return a
    for a, b in pairs:
        parent[find(a)] = find(b)
    groups = defaultdict(set)
    for a in list(parent):
        groups[find(a)].add(a)
    return sorted(sorted(g) for g in groups.values())
print(components((x, y) for x in fwd for y in fwd[x]))

# Composition through an intermediate namespace versus the direct table
e2n, _ = relation("ensembl", "ncbi")
n2u, _ = relation("ncbi", "uniprot")
composed = {(x, u) for x in e2n for n in e2n[x] for u in n2u[n]}
direct = {(x, u) for x in fwd for u in fwd[x]}
print("composed - direct:", sorted(composed - direct), "| direct - composed:", sorted(direct - composed))

# Symbol resolution against invented HGNC-like tables
APPROVED = {"GENE1", "GENE2", "GENE3", "MARCHF1"}
PREVIOUS = {"OLD1": {"GENE1"}, "MARCH1": {"MARCHF1"}}
ALIAS = {"ALT1": {"GENE1", "GENE3"}, "ALT2": {"GENE2"}}
DATE_LIKE = re.compile(r"^\d{1,2}-(Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec)$")

def resolve_symbol(s):
    if DATE_LIKE.match(s):
        return ("error", "looks like a spreadsheet date")
    if s in APPROVED:
        return ("approved", s)
    for kind, table in (("previous", PREVIOUS), ("alias", ALIAS)):
        if s in table:
            hits = table[s]
            return (kind, next(iter(hits))) if len(hits) == 1 else ("ambiguous", sorted(hits))
    return ("unknown", None)
for s in ["GENE2", "OLD1", "ALT2", "ALT1", "MARCH1", "1-Mar", "GENE9"]:
    print(f"{s:7s} -> {resolve_symbol(s)}")
```

```text
{'ENSG_A': (['P0TOY1'], '1:1'), 'ENSG_B': (['P0TOY2', 'Q0TOY3'], '1:n'), 'ENSG_C': ([], '1:0'), 'ENSG_D': (['P0TOY4'], '1:1'), 'ENSG_E': (['P0TOY5'], '1:1'), 'ENSG_F': ([], '1:0'), 'ENSG_G': (['P0TOY6'], 'n:1'), 'ENSG_H': (['P0TOY6'], 'n:1')}
unique   {'P0TOY1': 10, 'P0TOY4': 7, 'P0TOY5': 3, 'P0TOY6': 10} total=30 (input total 56)
explode  {'P0TOY1': 10, 'P0TOY2': 20, 'Q0TOY3': 20, 'P0TOY4': 7, 'P0TOY5': 3, 'P0TOY6': 10} total=70 (input total 56)
[['ENSG_A', 'P0TOY1'], ['ENSG_B', 'P0TOY2', 'Q0TOY3'], ['ENSG_D', 'P0TOY4'], ['ENSG_E', 'P0TOY5'], ['ENSG_G', 'ENSG_H', 'P0TOY6']]
composed - direct: [('ENSG_D', 'P0TOY5'), ('ENSG_E', 'P0TOY4')] | direct - composed: []
GENE2   -> ('approved', 'GENE2')
OLD1    -> ('previous', 'GENE1')
ALT2    -> ('alias', 'GENE2')
ALT1    -> ('ambiguous', ['GENE1', 'GENE3'])
MARCH1  -> ('previous', 'MARCHF1')
1-Mar   -> ('error', 'looks like a spreadsheet date')
GENE9   -> ('unknown', None)
```

The resolution order (approved, then previous, then alias) matters: a string can be one gene's alias and another gene's approved symbol, and the approved meaning wins. In [[bio-core]], store the result as a typed value with its namespace and the release of the table used.

## Worked example

> [!example] Converting a count table, two ways (invented data)
> Gene-level read counts keyed by Ensembl-like IDs must be attached to protein entries (output above).
> 1. **Classify.** A, D, E are 1:1; B is 1:n (two entries); G and H are n:1 (one shared entry); C and F are 1:0. Report: 3 + 1 + 2 + 2 = 8 inputs.
> 2. **Unique only.** B (20 reads) is dropped as ambiguous, C and F (6 reads) have no target, G and H are summed into `P0TOY6`: total 30 of 56 reads, 46 % lost.
> 3. **Explode.** B's 20 reads are copied to both entries: total 70, 14 reads that never existed. A downstream normalization by library size would now be wrong for every sample.
> 4. **Component view.** The components show that `ENSG_G`, `ENSG_H` and `P0TOY6` must be treated as one feature; `ENSG_B` with its two entries is another. Reporting at the level of components keeps the total and makes the ambiguity visible.

## Common misconceptions

> [!warning] "Identifier mapping is a lookup table: one ID in, one ID out"
> Databases model different entities (gene, transcript, protein entry) and different releases; one-to-many and many-to-one cases are normal, and dropping or copying them changes totals (worked example).

> [!warning] "Gene symbols are identifiers"
> Symbols are renamed, have aliases shared between genes, and are not unique across species. Store a stable identifier (an HGNC ID for human genes[^hgnc]) and keep the symbol only as a label.

> [!warning] "Taking the first match is a harmless default"
> The first element of a set depends on the order of a file or a hash; the chosen target can change between runs or releases without any warning. Choose by a documented rule, or keep the ambiguity explicit.

> [!warning] "A spreadsheet is a safe place for a gene list"
> Spreadsheet software converts some symbols to dates, and the errors reach published supplementary data.[^ziemann] Validate identifiers after every manual step, or exchange lists as plain text with stable identifiers.

## Exercises

> [!question] Exercise 1 (L2)
> Rows (invented): `(g1, p1)`, `(g2, p2)`, `(g2, p3)`, `(g3, p4)`, `(g4, p4)`, `(g5, p5)`, `(g5, p6)`, `(g6, p6)`, `g7` with no target. Give the class of each gene $g_i$.

> [!success]- Solution
> g1 1:1; g2 1:n; g3 and g4 n:1 (share p4); g5 n:m (two targets, and p6 is shared with g6); g6 n:1 (its only target p6 is shared); g7 1:0. Note that g6 is n:1 while its neighbour g5 is n:m: classes are per identifier, components (here {g5, g6, p5, p6}) are per cluster.

> [!question] Exercise 2 (L2)
> Choose and justify a policy: (a) RNA-seq gene counts from Ensembl to NCBI Gene IDs before an enrichment analysis; (b) UniProt protein abundances to genes for comparison with RNA levels.

> [!success]- Solution
> (a) Enrichment uses gene membership, not counts: keep 1:1 and n:1 (any source makes the target "present"), report 1:n and 1:0 counts, and drop ambiguous genes from both the list and the universe so that the test stays fair ([[Hypergeometric Distribution]]). (b) Abundances are quantities: summing several entries of one gene (n:1) is legitimate if they are distinct products; an entry mapping to several genes (1:n) cannot be split without a model, so report it separately rather than copying its value.

> [!question] Exercise 3 (L2, Python)
> Write `mapping_report(xs, fwd, rev)` returning the number of source identifiers in each class and the number of rows the explode policy produces. Run it on Ensembl → UniProt and NCBI → UniProt.

> [!success]- Solution
> With the code above:
> ```python
> from collections import Counter
>
> def mapping_report(xs, fwd, rev):
>     """Count source identifiers per mapping class, and rows produced by the explode policy."""
>     classes = Counter(classify(x, fwd, rev) for x in xs)
>     return dict(sorted(classes.items())), sum(len(fwd[x]) for x in xs)
>
> print(mapping_report(sorted(fwd), fwd, rev))
> n_fwd, n_rev = relation("ncbi", "uniprot")
> print(mapping_report(sorted(n_fwd), n_fwd, n_rev))
> ```
> ```text
> ({'1:0': 2, '1:1': 3, '1:n': 1, 'n:1': 2}, 7)
> ({'1:0': 1, '1:1': 1, '1:n': 2, 'n:1': 2}, 7)
> ```
> From NCBI, `1004` is 1:n because the two Ensembl genes D and E were collapsed into it: the same table looks different from each namespace, so report classes for the direction you actually use.

> [!question] Exercise 4 (L3)
> Prove that composing $M$ (Ensembl → NCBI) and $N$ (NCBI → UniProt) built from the same rows contains every direct pair, and that it contains a false pair exactly when some intermediate $z$ has two sources $x \ne x'$ whose rows reach different targets. Check on the output above.

> [!success]- Solution
> If $(x, z, y)$ is a row, then $z \in M(x)$ and $y \in N(z)$, so $(x, y)$ is in the composition. Conversely, $(x, y)$ is in the composition iff some $z \in M(x)$ has a row $(x', z, y)$; it is false iff no row $(x, \cdot, y)$ exists, which requires $x' \ne x$ sharing $z$ with a target that $x$ does not reach. In the table, `ENSG_D` and `ENSG_E` share `1004` with targets `P0TOY4` and `P0TOY5`: exactly the two false pairs printed.

> [!question] Exercise 5 (L3, Python)
> An invented column read from a collaborator's spreadsheet: `GENE1, 2-Sep, OLD1, ALT1, GENE2, 1-Mar, ALT2, FOO`. Count the resolution outcomes and say what to do with each class.

> [!success]- Solution
> ```python
> symbols = ["GENE1", "2-Sep", "OLD1", "ALT1", "GENE2", "1-Mar", "ALT2", "FOO"]   # invented column
> print(Counter(resolve_symbol(s)[0] for s in symbols))
> ```
> ```text
> Counter({'approved': 2, 'error': 2, 'previous': 1, 'ambiguous': 1, 'alias': 1, 'unknown': 1})
> ```
> Approved: keep. Previous and unique alias: convert and log the change. Ambiguous: ask, or drop with a report. Date-like: the original symbol cannot be recovered reliably from the date alone (`1-Mar` could have been `MARCH1` or another symbol), so go back to the source file. Unknown: check species and spelling. Report the counts with the result.

## Mastery checklist

- [ ] 1 Recognized: I can name the main gene and protein namespaces (HGNC, NCBI Gene, Ensembl, UniProt) and what each identifies.
- [ ] 2 Understood: I can explain why mappings are relations, classify identifiers as 1:1, 1:n, n:1, n:m or 1:0, and explain why symbols are poor keys.
- [ ] 3 Practiced: I implemented classification, two policies with totals, components and symbol resolution, and proved where composition creates false pairs.
- [ ] 4 Applied: I converted a real count table or gene list between namespaces with a stated policy and a report of losses, in [[bio-core]] or a Lab pipeline.
- [ ] 5 Explained: I can explain level differences (gene, transcript, protein), release effects, why identifier mapping is not orthology, and the spreadsheet problem.

## References

[^hgnc]: [[HGNC]], "Genenames.org: the HGNC resources in 2023", *Nucleic Acids Research* 51(D1), and the symbol reports: approved symbols and HGNC IDs; previous, withdrawn and alias symbols checked by the Multi-Symbol Checker; recommendation to cite genes by HGNC ID.
[^ncbigene]: [[NCBI]], Gene record 7157 (*TP53*, *Homo sapiens*): official symbol provided by HGNC, cross-references `HGNC:11998` and Ensembl `ENSG00000141510`.
[^ensembl]: [[Ensembl]], help page "Stable IDs" (feature-type prefixes, versions counting model changes) and REST API documentation (cross-reference endpoints).
[^uniprot]: [[UniProt]], entry `P04637` (cellular tumor antigen p53), the help page on accession numbers (several accessions per entry) and the REST API documentation (ID mapping service).
[^ziemann]: [[Ziemann 2016 - Gene Name Errors Are Widespread in the Scientific Literature]], *Genome Biology* 17:177.
