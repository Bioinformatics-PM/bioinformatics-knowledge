---
aliases:
  - Variant Left-Alignment
  - Left Normalization
  - bcftools norm
  - vt normalize
  - Normalisation des variants
tags:
  - type/algorithm
  - domain/bioinformatics
  - domain/computer-science
  - level/L2
  - level/L3
  - level/M1
mastery: 0
prerequisites:
  - "[[Genetic Variant]]"
  - "[[VCF Format]]"
  - "[[Indel]]"
  - "[[Value Object]]"
related:
  - "[[Variant Calling]]"
  - "[[Variant Annotation]]"
  - "[[Variant Nomenclature]]"
  - "[[Haplotype Phasing]]"
  - "[[Genotype]]"
  - "[[Property-Based Testing]]"
  - "[[Low-Complexity Region]]"
  - "[[Joint Genotyping]]"
projects:
  - "[[03-genome-diff]]"
  - "[[10-genomic-pipeline]]"
  - "[[bio-core]]"
sources:
  - "[[Tan 2015 - Unified Representation of Genetic Variants]]"
  - "[[Danecek 2021 - Twelve Years of SAMtools and BCFtools]]"
  - "[[GA4GH hts-specs]]"
  - "[[den Dunnen 2016 - HGVS Recommendations for the Description of Sequence Variants]]"
  - "[[Holmes 2020 - SPDI - Data Model for Variants and Applications at NCBI]]"
---

# Variant Normalization

> [!abstract]
> Variant normalization rewrites each variant record into one agreed form (shifted as far left as the reference allows and trimmed to its shortest alleles), so that the same change always gets the same representation and call sets can be compared, merged and deduplicated.

## Problem

- **Input**: a reference sequence and a VCF-style record: position, REF allele and one or more ALT alleles (possibly multiallelic, padded with extra bases, or placed anywhere inside a repeat).
- **Output**: the equivalent **normalized** record, which is left-aligned (smallest position among equivalent records with the same allele lengths) and parsimonious (shortest alleles); optionally split into biallelic records, or with MNVs split into SNVs.[^tan][^bcftools]
- **Biological use**: comparing two callers, intersecting a call set with a database, removing duplicates, and annotating consequences; [[03-genome-diff]] must normalize its output before comparing it with any other tool.

## Why it matters

- **Same change, different records.** Inside repeats an indel has many valid positions ([[Indel#One indel, several positions]]), and callers also differ in padding and in how they group alleles. Tan and colleagues showed that such inconsistencies magnify the discrepancies between call sets and complicate filtering and duplicate removal.[^tan]
- **Everybody runs it.** `bcftools norm` and `vt normalize` are standard pipeline steps; BCFtools alone counts over a million Bioconda installations.[^danecek]
- **Two conventions coexist.** VCF tools shift left, HGVS shifts to the 3' end, and bcftools can right-align within forward-strand transcripts to follow HGVS; a pipeline must know which convention each step uses.[^hgvs][^bcftools]
- **It is the canonical form of a value.** Normalizing in the constructor is how a [[Value Object]] makes equality mean "same variant"; this note gives the algorithm for multiallelic records, its proof and its limits.

## Intuition

A record describes a haplotype: the reference with REF replaced by ALT. Two moves change the record without changing the haplotype:

1. **Trim**: if all alleles end (or start) with the same base, that base is context, not change; drop it.
2. **Extend left**: if an allele becomes empty, VCF needs a padding base; prepend the reference base before the record to every allele.[^repr]

Alternating "trim the right end" and "extend on the left" slides an indel leftwards through a repeat, one base per round, until the alleles no longer share their last base; a final trim of shared first bases makes the record parsimonious. For a multiallelic record, every rule applies to **all alleles at once**, so one allele can stop the others from moving (Worked example).

## Mathematical formulation

Let $S$ be the reference (0-based) and $v = (p, A_0, A_1, \dots, A_k)$ a record with $S[p, p + |A_0|) = A_0$. Its haplotypes are $h_i(v) = S[0, p) \cdot A_i \cdot S[p + |A_0|, n)$, and $v \sim v'$ when $h_i(v) = h_i(v')$ for every $i$. A record is **left-aligned** if no equivalent record with the same allele lengths has a smaller position, **parsimonious** if no equivalent record has shorter alleles, and **normalized** if both.[^tan]

**Window lemma (biallelic indel).** Let $u$ be the inserted or deleted string, $\ell = |u|$, placed at boundary $b$. For a deletion, the placements at $b < b'$ give the same haplotype if and only if $S[i] = S[i + \ell]$ for all $b \le i < b'$, that is, $S[b, b' + \ell)$ has period $\ell$.

*Proof.* Deleting $S[b, b + \ell)$ or $S[b', b' + \ell)$ leaves the same prefix $S[0, b)$ and suffix $S[b' + \ell, n)$; the middle parts are $S[b + \ell, b' + \ell)$ and $S[b, b')$, equal if and only if $S[i + \ell] = S[i]$ on $[b, b')$. $\square$

The condition for $(b, b')$ contains the conditions for every pair in between, so the equivalent placements form an interval $[L, R]$: the **window**. VCF normalization picks $L$ (with a padding base), the HGVS 3' rule picks $R$,[^hgvs] and the whole window $S[L, R + \ell)$ is the part of the reference the change is ambiguous over. Insertions behave the same way with $u$ rotated at each step.

**Invariant and termination.** Trimming a base common to all alleles and prepending the same reference base to all alleles both preserve every $h_i$, so the algorithm never changes the variant. Each extension decreases $p$ by 1 and the number of trims is bounded by the allele lengths plus the extensions, so it stops after $O(d + L)$ rounds, where $d$ is the shift and $L$ the allele length. Tan and colleagues derived a simple general algorithm of this kind;[^tan] the formulation below is this note's own, and the Implementation checks its canonicity exhaustively on short references.

## Algorithm

```text
NORMALIZE(S, p, alleles):                     # p 1-based, alleles[0] = REF
  repeat
    if every allele is non-empty and all end with the same base:
        remove the last base of every allele
    if some allele is empty:
        if p = 1: append the base after REF to every allele; stop repeating
        p <- p - 1; prepend S[p] to every allele
  until nothing changed
  while every allele has length >= 2 and all start with the same base:
      remove the first base of every allele; p <- p + 1
  return p, alleles
```

At position 1 there is no base on the left, so VCF pads with the base after the event instead.[^fixed]

## Complexity

| | Time | Space |
|---|---|---|
| One record, string copies (as implemented) | $O(d \cdot k L)$ | $O(kL)$ |
| One record, index arithmetic on the window | $O(d + kL)$ | $O(kL)$ |
| Call set of $N$ records | $N$ times the above, plus $O(N \log N)$ to re-sort | $O(N)$ for the re-sort |
| Lower bound per record | $\Omega(d + kL)$: the window and the alleles must be read | |

$k$ alleles of length at most $L$, shift $d$. Records move left, sometimes past earlier records, so a normalized stream must be re-sorted or buffered over the largest possible shift.

## Implementation

The first block normalizes a multiallelic record on an invented reference, traces each move, checks that the haplotypes are unchanged, then splits the record into biallelic ones with genotype remapping (bcftools `-m -`, with `--multi-overlaps` choosing what the other ALT becomes).[^bcftools]

```python
def normalize(ref, pos, alleles, trace=None):
    """Left-align and trim a VCF record (1-based pos, alleles[0] = REF), all alleles at once."""
    alleles = list(alleles)
    assert ref[pos - 1:pos - 1 + len(alleles[0])] == alleles[0], "REF does not match"
    changed = True
    while changed:
        changed = False
        if all(alleles) and len({a[-1] for a in alleles}) == 1:      # same last base: drop it
            alleles = [a[:-1] for a in alleles]
            changed = True
            if trace is not None:
                trace.append(("trim right", pos, tuple(alleles)))
        if not all(alleles):                                         # an empty allele: add a base
            if pos == 1:                                             # nothing to the left: pad right
                nxt = ref[len(alleles[0])]
                alleles = [a + nxt for a in alleles]
                break
            pos -= 1
            alleles = [ref[pos - 1] + a for a in alleles]
            changed = True
            if trace is not None:
                trace.append(("extend left", pos, tuple(alleles)))
    while all(len(a) >= 2 for a in alleles) and len({a[0] for a in alleles}) == 1:
        alleles = [a[1:] for a in alleles]                           # same first base: drop it
        pos += 1
    return pos, tuple(alleles)

def haplotypes(ref, pos, alleles):
    """The sequence each ALT allele produces (what normalization must preserve)."""
    r = alleles[0]
    return [ref[:pos - 1] + a + ref[pos - 1 + len(r):] for a in alleles[1:]]

REF_SEQ = "TCAAAGTC"                     # invented reference, 1-based in VCF
record = (5, ("AG", "G", "TG"))          # a caller's multiallelic record: deletion of A, SNV A>T
steps = []
norm = normalize(REF_SEQ, *record, trace=steps)
for s in steps:
    print(*s)
print("normalized:", norm)
print("haplotypes kept:", haplotypes(REF_SEQ, *record) == haplotypes(REF_SEQ, *norm))

def split(pos, alleles, gts, overlap="0"):
    """Split into biallelic records; in each GT, other ALT alleles become `overlap` ('0' or '.')."""
    records = []
    for k in range(1, len(alleles)):
        new_gts = []
        for gt in gts:
            sep = "|" if "|" in gt else "/"
            calls = ["." if x == "." else "1" if int(x) == k else "0" if x == "0" else overlap
                     for x in gt.split(sep)]
            new_gts.append(sep.join(calls))
        records.append((pos, (alleles[0], alleles[k]), new_gts))
    return records

for pos, alleles, gts in split(*norm, ["1/2", "0|2", "1/1"]):
    print("split:", pos, alleles, gts, "-> normalized:", normalize(REF_SEQ, pos, alleles))
```

```text
trim right 5 ('A', '', 'T')
extend left 4 ('AA', 'A', 'AT')
normalized: (4, ('AA', 'A', 'AT'))
haplotypes kept: True
split: 4 ('AA', 'A') ['1/0', '0|0', '1/1'] -> normalized: (2, ('CA', 'C'))
split: 4 ('AA', 'AT') ['0/1', '0|1', '0/0'] -> normalized: (5, ('A', 'T'))
```

The second block computes the window of a biallelic indel (left end for VCF, right end for HGVS, whole region) and tests canonicity exhaustively: on 200 random two-letter references of length 9, it groups every record with alleles up to 3 bases by the haplotype it produces and counts groups whose members normalize differently.

```python
import itertools, random

def window(ref, pos, r, a):
    """Biallelic indel: leftmost and rightmost 0-based boundaries and the full ambiguous region."""
    p = pos
    while r and a and r[-1] == a[-1]:
        r, a = r[:-1], a[:-1]
    while r and a and r[0] == a[0]:
        r, a, p = r[1:], a[1:], p + 1
    assert not (r and a), "not a pure indel"
    u, b, deletion = (r or a), p - 1, bool(r)         # indel sequence and 0-based boundary
    left_u, left = u, b
    while left > 0 and ref[left - 1] == left_u[-1]:   # slide left while the last base repeats
        left_u, left = left_u[-1] + left_u[:-1], left - 1
    right_u, right = u, b
    span = len(u) if deletion else 0
    while right + span < len(ref) and ref[right + span] == right_u[0]:
        right_u, right = right_u[1:] + right_u[0], right + 1
    region = ref[left:right + span]
    alt = region.replace(left_u, "", 1) if deletion else left_u + region
    return left, right, (left + 1, region, alt)       # full form uses a 1-based start

CAG = "CTTAGCAGCAGCAGTTGACG"                          # invented reference with a CAG repeat
print(window(CAG, 11, "GCAGT", "GT"))
print(window(CAG, 11, "GCAGT", "GCAGCAGT"))

random.seed(1)
def records(ref, max_len=3):
    for p in range(1, len(ref) + 1):
        for lr in range(1, max_len + 1):
            r = ref[p - 1:p - 1 + lr]
            if len(r) < lr:
                continue
            for la in range(1, max_len + 1):
                for a in map("".join, itertools.product("AC", repeat=la)):
                    if a != r:
                        yield p, (r, a)

failures, classes = 0, 0
for _ in range(200):
    ref = "".join(random.choice("AC") for _ in range(9))   # two letters: many repeats
    groups = {}
    for p, alleles in records(ref):
        groups.setdefault(haplotypes(ref, p, alleles)[0], set()).add(normalize(ref, p, alleles))
    classes += len(groups)
    failures += sum(len(v) > 1 for v in groups.values())
print("haplotype classes:", classes, "classes with more than one normal form:", failures)
```

```text
(3, 11, (4, 'AGCAGCAGCAG', 'AGCAGCAG'))
(3, 14, (4, 'AGCAGCAGCAG', 'AGCAGCAGCAGCAG'))
haplotype classes: 26200 classes with more than one normal form: 0
```

Zero failures over 26,200 equivalence classes: within this range, the procedure is a canonical form in the sense of [[Value Object]] (equal output if and only if equal haplotype). It is evidence, not a proof for all lengths.

## Worked example

> [!example] A second allele pins the first
> The reference `TCAAAGTC` (invented) has a run of three `A` at positions 3-5. A caller writes one record at position 5: REF `AG`, ALT `G` (deletes the third `A`) and `TG` (changes it to `T`).
> 1. **Trim right.** All three alleles end in `G`: drop it, giving `A`, empty, `T`.
> 2. **Extend left.** An allele is empty: prepend the reference base at 4 (`A`), giving `AA`, `A`, `AT` at position 4.
> 3. **Stop.** The last bases are `A`, `A`, `T`: not all equal, so nothing more can be trimmed. The first bases are all `A`, but the allele `A` has length 1, so the left trim does not apply.
> 4. **Result.** `4 AA A,AT`. The deletion alone could slide to position 2 (`2 CA C`, deleting the first `A` of the run), but the SNV allele at position 5 holds the record in place.
> 5. **Split first.** After `-m -` splitting, the deletion normalizes to `2 CA C` and the SNV to `5 A T`. Two tools that split and normalize in different orders produce different records for the same calls, so compare call sets only after splitting and normalizing both the same way.

## Limitations

> [!warning] What per-record normalization cannot do
> - **It needs the reference.** bcftools applies left-alignment only when given the FASTA (`-f`), and can check or fix REF alleles that do not match it (`-c`).[^bcftools]
> - **It works record by record.** An MNV written as one record or as two SNVs, or a complex event written as a deletion plus an SNV, remain different after normalization; recognizing them needs haplotype-level comparison (Frontier).
> - **It can separate alleles.** Joint normalization of a multiallelic record and normalization after splitting give different positions (Worked example).
> - **Atomization loses information.** Joining atomized records back (`-A`) is not a lossless inverse; unphased genotypes are joined by a heuristic.[^bcftools]
> - **Very long events.** bcftools can skip realignment of indels and symbolic alleles longer than a given length (`-N`), and symbolic alleles carry no sequence to shift.[^bcftools][^alt]

## Variants and successors

- **`vt normalize`**: the implementation accompanying Tan and colleagues' definitions.[^tan]
- **`bcftools norm`**: normalization plus REF checks, duplicate removal, multiallelic split and join (`-m -`, `-m +`), atomization (`-a`, writing missing or the star allele `*` for overlaps) and deatomization (`-A`).[^bcftools][^danecek]
- **Right alignment (HGVS).** With a GFF file, `bcftools norm -g` follows the HGVS 3' rule and right-aligns variants in forward-strand transcripts, left-aligning by default where transcripts overlap.[^bcftools][^hgvs] On a reverse-strand transcript, the 3' direction of the transcript is the genome's left.
- **SPDI normalization.** NCBI's Variant Overprecision Correction Algorithm (VOCA) produces a contextual allele, and a canonical representative is chosen deterministically from it; the deletion is expressed in boundary coordinates without a padding base.[^spdi]

## Advanced (L3)

**Genotypes follow the alleles.** Splitting renumbers alleles: a `1/2` sample becomes `1/0` and `0/1` with `--multi-overlaps 0`, or `1/.` and `./1` with `.`; neither is exact when the other allele is a deletion (Exercise 3).[^bcftools]

**Duplicates appear after normalization.** Two raw records of the same change become identical once normalized; `-d` then keeps the first instance.[^bcftools] Normalize before deduplicating, never after.

**Atomization and phase.** Splitting an MNV into SNVs (`-a`) helps matching against SNV databases, but the SNVs inherit the MNV's genotype: with phased genotypes (`0|1`) the *cis* relation survives; with unphased ones, two `0/1` SNVs are equally consistent with both changes on one copy or one on each, so the MNV cannot be rebuilt reliably, which is why deatomization is not lossless.[^bcftools] Consequence prediction depends on that distinction ([[Genetic Variant#MNVs and phase]]); keep phased genotypes or the original record (`--old-rec-tag`).

## Frontier (M1)

**From records to haplotypes.** The equivalence that matters is on haplotypes over a region, not on single records: apply all phased variants of a region to the reference and compare the resulting sequences. This reconciles different decompositions (an MNV against two SNVs, a delins against an indel plus an SNV) that per-record normalization leaves apart, at the cost of needing phase and a region definition; the window of the Mathematical formulation gives the natural region for a single indel.

**Choosing a canonical form.** Left alignment, the HGVS 3' rule and SPDI's contextual allele are three answers to the same question.[^tan][^hgvs][^spdi] Left and right alignment pick an end of the window; the whole window (the third value returned by `window`) commits to no position, at the cost of a longer record that depends on the surrounding repeat.

## Common misconceptions

> [!warning] "Normalization changes the variant"
> It changes only the representation; every move preserves the haplotypes, as the Implementation checks.[^tan]

> [!warning] "Once both call sets are normalized, they are comparable"
> Only if they were also split and decomposed the same way; MNVs, complex events and multiallelic records can still differ (Worked example, Frontier).

> [!warning] "Atomize and deatomize are inverses"
> The bcftools manual states that joining is not a lossless inverse of atomization; unphased genotypes are rebuilt by a heuristic.[^bcftools]

> [!warning] "A VCF file can be normalized on its own"
> Shifting requires the reference bases around each record; without the FASTA, bcftools does not left-align.[^bcftools]

## Exercises

> [!question] Exercise 1 (L2)
> On the `CAG` reference of the Implementation, a caller reports the deletion of one `CAG` unit as `11 GCAGT GT`. Normalize it by hand, give the VCF result, and give the HGVS genomic description. Then check with code.

> [!success]- Solution
> Trim the shared `T`, then the shared `G` (leaving `GCA` and an empty allele), extend left with `A` at 10, trim, extend, and so on: each round moves one base left until position 3, where the alleles `TAGC` and `T` end in different bases. VCF: `3 TAGC T`. The rightmost placement deletes 12-14, so HGVS gives `g.12_14del`.[^hgvs]
> ```python
> steps = []
> print(normalize(CAG, 11, ("GCAGT", "GT"), trace=steps), len(steps))
> print(steps[0], steps[1], steps[-1])
> # (3, ('TAGC', 'T')) 17
> # ('trim right', 11, ('GCAG', 'G')) ('trim right', 11, ('GCA', '')) ('extend left', 3, ('TAGC', 'T'))
> ```
> 17 moves for an 8-base shift: the cost grows with the length of the repeat.

> [!question] Exercise 2 (L2, Python)
> Caller A outputs normalized records `{3 TAGC T, 8 G A}`; caller B outputs raw records `{11 GCAGT GT, 8 G A}`. How many calls do they share before and after normalizing B?

> [!success]- Solution
> ```python
> calls_a = {(3, ("TAGC", "T")), (8, ("G", "A"))}                  # caller A, normalized output
> calls_b = {(11, ("GCAGT", "GT")), (8, ("G", "A"))}               # caller B, raw output
> print(len(calls_a & calls_b))
> norm_b = {normalize(CAG, p, al) for p, al in calls_b}
> print(len(calls_a & norm_b), sorted(norm_b))
> # 1
> # 2 [(3, ('TAGC', 'T')), (8, ('G', 'A'))]
> ```
> The raw comparison counts the deletion as a disagreement: exactly the inflation of discrepancies that motivated normalization.[^tan]

> [!question] Exercise 3 (L3, Python)
> Split the normalized record `4 AA A,AT` with genotypes `1/2`, `0|2`, `1/1` using `overlap="."`. What does each output say about the sample that was `1/1`, and which representation would be most faithful?

> [!success]- Solution
> ```python
> for pos, alleles, gts in split(*norm, ["1/2", "0|2", "1/1"], overlap="."):
>     print(pos, alleles, gts)
> # 4 ('AA', 'A') ['1/.', '0|.', '1/1']
> # 4 ('AA', 'AT') ['./1', '0|1', './.']
> ```
> The `1/1` sample is homozygous for the deletion and correctly `1/1` in the first record; in the SNV record it becomes `./.` (or `0/0` with `overlap="0"`). Both are approximations: the base is deleted, which is what the star allele `*` expresses.[^fixed][^bcftools]

> [!question] Exercise 4 (L3, Python)
> For the insertion of one `CAG` unit (`11 GCAGT GCAGCAGT`), give the normalized VCF record and the HGVS description, using `window` and `normalize`.

> [!success]- Solution
> ```python
> print(normalize(CAG, 11, ("GCAGT", "GCAGCAGT")))
> # (3, ('T', 'TAGC'))
> ```
> `window` returned boundaries 3 and 14 (0-based). VCF anchors at the left end: `3 T TAGC`. HGVS places the insertion at the right end, after position 14, where it copies 12-14: `g.12_14dup`.[^hgvs] Both describe the 11-base region `AGCAGCAGCAG` becoming 14 bases long.

> [!question] Exercise 5 (M1, Python)
> Write a property-based test with Hypothesis ([[Property-Based Testing]]) that checks, on random references and records, that normalization is idempotent, preserves haplotypes and trims the right end. Run it from a scratch directory. Why is the exhaustive check of the Implementation stronger than these three properties?

> [!success]- Solution
> ```python
> from hypothesis import assume, given, settings, strategies as st
>
> @st.composite
> def ref_and_record(draw):
>     ref = draw(st.text(alphabet="AC", min_size=4, max_size=12))
>     p = draw(st.integers(1, len(ref)))
>     r = ref[p - 1:p - 1 + draw(st.integers(1, len(ref) - p + 1))]
>     a = draw(st.text(alphabet="ACG", min_size=1, max_size=4))
>     assume(a != r)
>     return ref, p, (r, a)
>
> @settings(max_examples=300, database=None)
> @given(ref_and_record())
> def test_normalize(case):
>     ref, p, alleles = case
>     n = normalize(ref, p, alleles)
>     assert normalize(ref, *n) == n                              # idempotent
>     assert haplotypes(ref, *n) == haplotypes(ref, p, alleles)   # same change
>     r, a = n[1]
>     assert n[0] == 1 or r[-1] != a[-1]                          # trimmed on the right
>
> test_normalize()
> print("passed: idempotent, haplotype-preserving, trimmed")
> # passed: idempotent, haplotype-preserving, trimmed
> ```
> The identity function is idempotent and preserves haplotypes, so these properties cannot detect a normalizer that does nothing to equivalent records. Canonicity is a property of pairs: every two records with the same haplotype must produce the same output, which is what grouping by haplotype tests.

## Mastery checklist

- [ ] 1 Recognized: I can define left-aligned, parsimonious and normalized records and say why call sets must be normalized before comparison.
- [ ] 2 Understood: I can prove the window lemma and explain why trimming and left extension never change the variant.
- [ ] 3 Practiced: I implemented multiallelic normalization, splitting with genotype remapping and atomization, and tested canonicity exhaustively and with Hypothesis.
- [ ] 4 Applied: I normalized the output of [[03-genome-diff]] and a real caller's VCF with `bcftools norm -f`, before and after `-m -`, and compared the intersections.
- [ ] 5 Explained: I can teach why per-record normalization is not enough for MNVs, complex events and multiallelic sites, and how VCF, HGVS and SPDI choose their canonical forms.

## References

[^tan]: [[Tan 2015 - Unified Representation of Genetic Variants]], *Bioinformatics* 31(13):2202-2204: inconsistent representations, their effect on call-set comparison, filtering and duplicate removal; definitions of left-aligned, parsimonious and normalized entries; a simple general normalization algorithm; `vt normalize`.
[^danecek]: [[Danecek 2021 - Twelve Years of SAMtools and BCFtools]], *GigaScience* 10(2):giab008: the BCFtools suite and its use.
[^bcftools]: [[Danecek 2021 - Twelve Years of SAMtools and BCFtools]], bcftools manual, section "bcftools norm": `-f`, `-c`, `-d`, `-m`, `--multi-overlaps`, `-a`, `--atom-overlaps`, `-A`, `-g`, `-N`, `--old-rec-tag`.
[^fixed]: [[GA4GH hts-specs]], `VCFv4.5`, §1.6.1 "Fixed fields": REF must match the reference; padding base before the event, or after it at position 1; the `*` allele for overlapping deletions.
[^repr]: [[GA4GH hts-specs]], `VCFv4.5`, "Representing variation in VCF records": padding base of indels.
[^alt]: [[GA4GH hts-specs]], `VCFv4.5`, §1.4.5 "Alternative allele field format" (symbolic structural variant alleles).
[^hgvs]: [[den Dunnen 2016 - HGVS Recommendations for the Description of Sequence Variants]], DNA-level variant types and the 3' rule.
[^spdi]: [[Holmes 2020 - SPDI - Data Model for Variants and Applications at NCBI]], *Bioinformatics* 36(6):1902-1907: boundary coordinates, contextual allele from VOCA, canonical allele representative.
