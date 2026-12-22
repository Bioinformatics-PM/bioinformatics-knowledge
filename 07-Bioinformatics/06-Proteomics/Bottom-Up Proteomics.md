---
aliases:
  - Shotgun Proteomics
  - Bottom-Up
  - Shotgun
  - Protéomique bottom-up
tags:
  - type/technique
  - domain/bioinformatics
  - domain/biology
  - domain/chemistry
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Proteome]]"
  - "[[Protein]]"
  - "[[Peptide Bond]]"
  - "[[Amino Acid]]"
  - "[[Hydrolysis]]"
  - "[[Enzyme]]"
  - "[[Mass Spectrometry]]"
related:
  - "[[Monoisotopic Mass]]"
  - "[[Mass Spectrum]]"
  - "[[Tandem Mass Spectrometry]]"
  - "[[Peptide Mass Fingerprinting]]"
  - "[[Theoretical Spectrum]]"
  - "[[Peptide-Spectrum Match]]"
  - "[[Target-Decoy Approach]]"
  - "[[Protein Inference]]"
  - "[[Label-Free Quantification]]"
  - "[[Data-Independent Acquisition]]"
  - "[[Proteogenomics]]"
projects: []
sources:
  - "[[Zhang 2013 - Protein Analysis by Shotgun-Bottom-Up Proteomics]]"
  - "[[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]]"
  - "[[Aebersold 2003 - Mass Spectrometry-Based Proteomics]]"
  - "[[Olsen 2004 - Trypsin Cleaves Exclusively C-Terminal to Arginine and Lysine Residues]]"
  - "[[PeptideCutter]]"
  - "[[Biochemistry (Berg)]]"
  - "[[Martens 2011 - mzML - A Community Standard for Mass Spectrometry Data]]"
  - "[[Galaxy Training Network - Training Material]]"
---

# Bottom-Up Proteomics

> [!abstract]
> Bottom-up proteomics identifies and quantifies proteins indirectly: it digests them into peptides with trypsin, separates the peptides by liquid chromatography, weighs and fragments them by tandem mass spectrometry, and reasons back from peptides to proteins.

## Purpose

Which proteins are in a sample, and how much of each? Bottom-up proteomics studies proteins through the peptides produced by proteolysis; applied to a whole protein mixture it is called **shotgun proteomics**.[^zhang] It is the standard way to survey a [[Proteome]] by [[Mass Spectrometry]].[^aebersold]

## Why it matters

- **It defines the computational problems of proteomics.** In silico digestion builds the search space, spectra are matched to peptides ([[Peptide-Spectrum Match]]), errors are controlled with decoys ([[Target-Decoy Approach]]), and peptides are assembled into proteins ([[Protein Inference]]).
- **Digestion rules are search parameters.** The enzyme rule, the number of missed cleavages and the modifications decide which peptides a search can find; set them wrong and true peptides are not even candidates.
- **Its blind spots are built in.** Proteins are seen through a subset of their peptides, so coverage is partial and proteoforms are lost ([[Proteome#Advanced (L3)]]).

## Principle

1. **Peptides instead of proteins.** Peptides are easier to handle, sequence and detect than whole proteins.[^steen] Proteins are denatured, their disulfide bonds reduced and the cysteines alkylated so they stay reduced ([[Redox Reaction]]), then digested.[^zhang]
2. **A predictable protease.** Trypsin hydrolyzes the peptide bond on the carboxyl side of Lys and Arg ([[Hydrolysis]], [[Peptide Bond]]);[^berg] in high-accuracy data it cleaved exclusively there.[^olsen] The local context modulates the rate: with the cut between positions P1 and P1', a Pro in P1' normally has a strong negative influence, and R or K in P1', or acidic residues in P2 and P1', inhibit cleavage.[^cutter] Every tryptic peptide except the protein's C-terminal one therefore ends in K or R.
3. **Separation in time.** On-line liquid chromatography feeds thousands of peptides into the mass spectrometer over a run.[^steen]
4. **Tandem MS.** For each survey (MS1) scan the instrument selects peptide ions one after the other and records a fragment (MS2) spectrum for each: data-dependent acquisition.[^aebersold] Fragment ladders encode sequence ([[Tandem Mass Spectrometry]]).
5. **Database search.** Each MS2 spectrum is compared with the spectra predicted for candidate peptides of the right mass, digested in silico from a protein sequence database ([[Theoretical Spectrum]]).[^aebersold]

## Protocol overview

```mermaid
flowchart LR
    A["Cells or tissue"] --> B["Lysis, denaturation"]
    B --> C["Reduction and<br/>alkylation of Cys"]
    C --> D["Trypsin digestion<br/>(cuts after K, R)"]
    D --> E["LC separation<br/>of peptides"]
    E --> F["ESI, MS1 survey scan"]
    F --> G["Select precursor,<br/>fragment: MS2"]
    G --> F
    G --> H["Database search:<br/>PSMs, FDR"]
    H --> I["Protein inference,<br/>quantification"]
```

## Core (L2)

### In silico digestion

The digestion rule turns a protein sequence into the list of peptides a search will consider. On an invented 57-residue protein (cleavage sites marked `|`, the protected `K|P`-type sites marked `*`):

```text
MSGR|LEDAVK|TWCHEMPK|GQSLFDNYR*PEVTAAGLK|DGSWIEQHMK|K|FLNECPTVAR
```

- **Proline rule.** `R` before `P` at position 27 is not cut under the strict rule, giving the 18-residue `GQSLFDNYRPEVTAAGLK`; without it, `GQSLFDNYR` and `PEVTAAGLK` (Computational representation).
- **Ragged ends.** `...HMKK...` gives the one-residue peptide `K`; since a K or R in P1' inhibits cleavage,[^cutter] the missed-cleavage peptide `DGSWIEQHMKK` is a likely alternative.
- **Missed cleavages.** Digestion is not complete. Searches therefore allow up to $m$ internal K/R sites per peptide; each allowed missed cleavage adds peptides (Exercise 2).
- **Fixed modifications.** Alkylation adds the same group to every cysteine,[^zhang] so its mass is added to every C before searching ([[Monoisotopic Mass]]).

### Which peptides are seen

Very short peptides carry little information: `K` occurs in almost every protein, and a 4-residue peptide like `MSGR` in many. Keeping a length window (6 to 25 residues, a toy choice) leaves 5 of the 7 peptides, covering 91 % of the toy sequence; real coverage depends on detectability and on which precursors the instrument chose to fragment.[^aebersold]

### From peptides back to proteins

Proteins are never measured, only inferred. If an invented second isoform skips residues 15 to 30, the two isoforms share five peptides, isoform 1 has two peptides of its own, and isoform 2 one: the junction peptide `TWCHTAAGLK`. Only the unique peptides discriminate the isoforms; shared peptides support both ([[Protein Inference]], [[Alternative Splicing]]).

## Advanced (L3)

**Search space.** With $c$ cleavage sites there are $c + 1$ fully cleaved peptides, and allowing up to $m$ missed cleavages gives $\sum_{k=0}^{m} (c + 1 - k)$ peptides. A semi-specific search, which keeps only one tryptic end, adds $2(L - 1)$ truncated forms for each tryptic peptide of length $L$ (Exercise 5). Larger spaces cost time and raise the score needed to keep the false discovery rate fixed ([[Target-Decoy Approach]]). Olsen and colleagues found non-tryptic peptides only at protein C-termini and as breakup products of tryptic peptides on the N-terminal side of an internal proline, and recommended strict trypsin specificity in searches.[^olsen]

**Length statistics.** If each residue were a cleavage site independently with probability $p$, peptide lengths would follow a [[Geometric Distribution]] with mean $1/p$. With an assumed $p = 0.11$, the mean is about 9 residues, 44 % of peptides have 5 residues or fewer and 5 % have 26 or more (Exercise 4): a large share of every protein falls outside the useful window, one reason coverage is incomplete. Real sequences are not random, so this is an order of magnitude, not a prediction.

**Sampling.** Data-dependent acquisition fragments the ions it ranks first,[^aebersold] so low-abundance peptides are fragmented less often and differently from run to run; this is the motivation for [[Data-Independent Acquisition]] and the source of missing values in [[Label-Free Quantification]].

**Lost proteoforms.** Digestion separates modifications that sat on one molecule, so bottom-up reports site occupancies, not proteoforms ([[Proteome#Advanced (L3)]], [[Modification Site Localization]]).

## Data produced

- **Raw runs**, converted to the open mzML format, which stores all the spectra of a run with their metadata in one file ([[Mass Spectrum]]).[^martens]
- **Scale:** each run contains survey scans and thousands of MS2 spectra, from the thousands of peptides that elute over the gradient.[^steen]
- **Results:** a table of peptide-spectrum matches with scores, then peptide and protein lists filtered at a chosen false discovery rate, with quantities per sample.
- **Error profile:** unidentified spectra, wrong charge or monoisotopic assignment, missed cleavages, peptides absent from the database, run-to-run sampling differences.

## Analysis

Peak picking and charge assignment ([[Mass Spectrum]], [[Monoisotopic Mass]]), database search against a protein FASTA file, usually from [[UniProt]] ([[FASTA Format]], [[Peptide-Spectrum Match]]), decoy-based error control ([[Target-Decoy Approach]]), protein inference ([[Protein Inference]]), quantification and differential testing ([[Label-Free Quantification]], [[Label-Based Quantification]], [[Differential Abundance Analysis]]). The Galaxy Training Network teaches this chain on public data, from protein database handling to peptide and protein identification with SearchGUI and PeptideShaker.[^gtn]

## Mathematical representation

- **Cleavage sites.** For a protein $a_1 a_2 \dots a_n$, trypsin cuts after position $i$ ($1 \le i < n$) if $a_i \in \{\mathrm{K}, \mathrm{R}\}$ and, under the proline rule, $a_{i+1} \ne \mathrm{P}$. Write the sorted sites $b_1 < \dots < b_c$ and set $b_0 = 0$, $b_{c+1} = n$.
- **Peptides.** The peptides with at most $m$ missed cleavages are the segments $a_{b_j+1} \dots a_{b_k}$ with $0 \le j < k \le c + 1$ and $k - j - 1 \le m$. Their number is $N(c, m) = \sum_{k=0}^{\min(m, c)} (c + 1 - k)$.
- **Coverage.** For identified peptides $\{[s_t, e_t)\}$, coverage $= \left|\bigcup_t [s_t, e_t)\right| / n$.
- **Random-sequence model.** With cleavage probability $p$ per residue, the length $L$ of an internal peptide satisfies $P(L = \ell) = (1-p)^{\ell-1} p$, $E[L] = 1/p$ and $P(L \ge \ell) = (1-p)^{\ell-1}$.

## Computational representation

```python
def cleavage_sites(protein: str, proline_rule: bool = True) -> list[int]:
    """Indices i where trypsin cuts the bond between protein[i-1] and protein[i] (after K or R)."""
    return [i + 1 for i, aa in enumerate(protein[:-1])
            if aa in "KR" and not (proline_rule and protein[i + 1] == "P")]


def digest(protein: str, missed: int = 0, proline_rule: bool = True) -> list[tuple[int, int, str, int]]:
    """In silico tryptic digest: (start, end, peptide, missed cleavages), 0-based half-open."""
    bounds = [0] + cleavage_sites(protein, proline_rule) + [len(protein)]
    out = []
    for i in range(len(bounds) - 1):
        for j in range(i + 1, min(i + 2 + missed, len(bounds))):
            out.append((bounds[i], bounds[j], protein[bounds[i]:bounds[j]], j - i - 1))
    return out


def coverage(protein: str, peptides) -> float:
    """Fraction of residues covered by at least one peptide."""
    covered = set()
    for start, end, *_ in peptides:
        covered.update(range(start, end))
    return len(covered) / len(protein)


ISO1 = "MSGRLEDAVKTWCHEMPKGQSLFDNYRPEVTAAGLKDGSWIEQHMKKFLNECPTVAR"   # invented isoform 1
ISO2 = ISO1[:14] + ISO1[30:]                                        # invented isoform 2: residues 15-30 skipped

for start, end, pep, _ in digest(ISO1):
    print(f"{start + 1:>2}-{end:<2} {pep}")
print("without the proline rule:", [p for *_, p, _ in digest(ISO1, proline_rule=False)])
window = [p for p in digest(ISO1) if 6 <= len(p[2]) <= 25]      # toy detectable-length window
print("6-25 residues:", [p[2] for p in window], f"coverage {coverage(ISO1, window):.0%}")
print("with 1 missed cleavage:", [p[2] for p in digest(ISO1, missed=1) if p[3] == 1])
pep1 = {p for *_, p, _ in digest(ISO1)}
pep2 = {p for *_, p, _ in digest(ISO2)}
print("shared:", sorted(pep1 & pep2))
print("isoform 1 only:", sorted(pep1 - pep2), "| isoform 2 only:", sorted(pep2 - pep1))
```

```text
 1-4  MSGR
 5-10 LEDAVK
11-18 TWCHEMPK
19-36 GQSLFDNYRPEVTAAGLK
37-46 DGSWIEQHMK
47-47 K
48-57 FLNECPTVAR
without the proline rule: ['MSGR', 'LEDAVK', 'TWCHEMPK', 'GQSLFDNYR', 'PEVTAAGLK', 'DGSWIEQHMK', 'K', 'FLNECPTVAR']
6-25 residues: ['LEDAVK', 'TWCHEMPK', 'GQSLFDNYRPEVTAAGLK', 'DGSWIEQHMK', 'FLNECPTVAR'] coverage 91%
with 1 missed cleavage: ['MSGRLEDAVK', 'LEDAVKTWCHEMPK', 'TWCHEMPKGQSLFDNYRPEVTAAGLK', 'GQSLFDNYRPEVTAAGLKDGSWIEQHMK', 'DGSWIEQHMKK', 'KFLNECPTVAR']
shared: ['DGSWIEQHMK', 'FLNECPTVAR', 'K', 'LEDAVK', 'MSGR']
isoform 1 only: ['GQSLFDNYRPEVTAAGLK', 'TWCHEMPK'] | isoform 2 only: ['TWCHTAAGLK']
```

Production tools add context rules, semi-specific modes and other enzymes, but the logic is this one: the rule generates the candidates, and nothing outside them can be identified. The peptide masses of this digest are computed in [[Monoisotopic Mass]], and three of its peptides appear in the spectrum of [[Mass Spectrum]].

## Worked example

> [!example] Planning the identification of two isoforms (invented sequences)
> 1. **Digest** both isoforms with the strict rule (output above): 7 peptides for isoform 1, 6 for isoform 2.
> 2. **Keep detectable peptides**: in the 6-25 window, `MSGR` and `K` drop out.
> 3. **Find discriminating peptides**: isoform 1 is supported alone by `TWCHEMPK` and `GQSLFDNYRPEVTAAGLK`, isoform 2 by the junction peptide `TWCHTAAGLK`. `LEDAVK`, `DGSWIEQHMK` and `FLNECPTVAR` are shared.
> 4. **Interpret**: if a run identifies only shared peptides, the data say "this gene's product is present" but not which isoform. If `TWCHTAAGLK` is identified, isoform 2 is present; whether isoform 1 is present too needs one of its own peptides ([[Protein Inference]]).

## Limitations and biases

> [!warning] What bottom-up proteomics does not tell you directly
> - **Partial coverage:** proteins are seen through the peptides that are cut, retained, ionized and selected for fragmentation; the rest of the sequence is invisible.
> - **Undersampling:** data-dependent acquisition favours abundant peptides, which makes low-abundance identifications stochastic between runs.[^aebersold]
> - **Database dependence:** only sequences in the search database, with the modifications searched for, can be found ([[Proteogenomics]]).
> - **Proteoforms are cut apart:** combinations of modifications on one molecule cannot be recovered from peptides ([[Proteome]]).
> - **Shared peptides:** isoforms and protein families share peptides, so protein lists are inferences, often reported as protein groups ([[Protein Inference]]).

## Common misconceptions

> [!warning] "Trypsin cuts after every K and R"
> The cut is on the carboxyl side of K and R,[^berg] but its rate depends on the neighbours: a following proline, a following K or R, or nearby acidic residues reduce it.[^cutter] Digestion rules and missed cleavages are modelling choices, stated in every search.

> [!warning] "A non-tryptic peptide shows that trypsin is not specific"
> In Olsen's high-accuracy data, non-tryptic peptides came from protein C-termini and from breakup of tryptic peptides at internal prolines, not from unspecific cleavage.[^olsen] A non-tryptic identification deserves extra scrutiny.

> [!warning] "An identified peptide identifies a protein"
> Only if no other protein in the database contains it. Shared peptides support several proteins at once (Worked example).

> [!warning] "Peptide intensities tell which protein is most abundant"
> Peptides ionize with different efficiencies, so intensities compare the same peptide across samples, not different peptides ([[Mass Spectrum]]).[^aebersold]

## History and variants

- **Shotgun proteomics** was named by the Yates laboratory by analogy with shotgun genome sequencing.[^zhang]
- **Middle-down** proteomics analyzes larger peptides than the standard bottom-up workflow, and **top-down** proteomics analyzes intact proteins, keeping proteoform information.[^zhang]
- **Other proteases** have their own rules (for chymotrypsin, a Pro in P1' blocks almost all cleavage);[^cutter] an enzyme that cuts elsewhere produces different peptides, including junction peptides trypsin misses (Exercise 3).
- **Data-independent acquisition** is the main alternative to selecting precursors one at a time ([[Data-Independent Acquisition]]).

## Exercises

> [!question] Exercise 1 (L2)
> Digest `AKPLRGEKDR` by hand with the strict rule (no cut before P) and without it. Check with `digest`.

> [!success]- Solution
> Strict rule: K2 is followed by P, so no cut; R5, K8 are cut: `AKPLR`, `GEK`, `DR`. Without the proline rule: `AK`, `PLR`, `GEK`, `DR`.
>
> ```python
> print([p for *_, p, _ in digest("AKPLRGEKDR")], [p for *_, p, _ in digest("AKPLRGEKDR", proline_rule=False)])
> ```
>
> ```text
> ['AKPLR', 'GEK', 'DR'] ['AK', 'PLR', 'GEK', 'DR']
> ```

> [!question] Exercise 2 (L2, Python)
> Show that a protein with $c$ cleavage sites yields $\sum_{k=0}^{m} (c+1-k)$ peptides with at most $m$ missed cleavages, and check it on the invented protein for $m = 0$ to 3.

> [!success]- Solution
> There are $c + 1$ segments between consecutive boundaries. A peptide with exactly $k$ missed cleavages spans $k + 1$ consecutive segments, and there are $c + 1 - k$ such runs. Summing over $k \le m$ gives the formula.
>
> ```python
> def n_peptides(c, m):
>     """Peptides from c cleavage sites with at most m missed cleavages."""
>     return sum(c + 1 - k for k in range(m + 1) if c + 1 - k > 0)
>
>
> c = len(cleavage_sites(ISO1))
> print("sites", c, [n_peptides(c, m) for m in range(4)], [len(digest(ISO1, m)) for m in range(4)])
> ```
>
> ```text
> sites 6 [7, 13, 18, 22] [7, 13, 18, 22]
> ```

> [!question] Exercise 3 (L3, Python)
> An invented isoform 3 skips residues 19 to 36 of isoform 1. Which peptides are unique to it? What does this imply for its identification?

> [!success]- Solution
> ```python
> ISO3 = ISO1[:18] + ISO1[36:]          # skip residues 19-36
> pep3 = {p for *_, p, _ in digest(ISO3)}
> print("isoform 3 only:", sorted(pep3 - pep1), "| isoform 1 only:", sorted(pep1 - pep3))
> ```
>
> ```text
> isoform 3 only: [] | isoform 1 only: ['GQSLFDNYRPEVTAAGLK']
> ```
>
> The skipped segment is exactly one tryptic peptide, so the junction creates no new peptide: every peptide of isoform 3 is also in isoform 1. Isoform 3 can never be identified on its own by its tryptic peptides; at best "isoform 1 or 3" is reported, and parsimony-based inference keeps only isoform 1 ([[Protein Inference]]). Another protease would cut elsewhere and might create a junction peptide.

> [!question] Exercise 4 (L3)
> Under the random model with cleavage probability $p = 0.11$ per residue (an assumed value), compute the mean peptide length, the fraction of peptides of 5 residues or fewer and the fraction of 26 or more.

> [!success]- Solution
> $E[L] = 1/0.11 = 9.1$. $P(L \le 5) = 1 - (1 - p)^5 = 0.442$ and $P(L \ge 26) = (1 - p)^{25} = 0.054$.
>
> ```python
> p = 0.11
> print("mean length", round(1 / p, 1), "P(length >= 26)", round((1 - p) ** 25, 3), "P(length <= 5)", round(1 - (1 - p) ** 5, 3))
> ```
>
> ```text
> mean length 9.1 P(length >= 26) 0.054 P(length <= 5) 0.442
> ```
>
> About half of the peptides fall outside a 6-25 window, though short peptides hold few residues: in residues, the loss is smaller. Coverage is incomplete by construction.

> [!question] Exercise 5 (L3)
> A semi-specific search accepts peptides with one tryptic end. For a tryptic peptide of length $L$, how many extra candidates does it add (no minimum length)? For the 18-residue peptide of the invented protein? Why did Olsen and colleagues argue against such searches?

> [!success]- Solution
> Keeping the N-terminal end, the C-terminal end can stop at $L - 1$ earlier positions; symmetrically for the other end: $2(L - 1)$ extra candidates, 34 for $L = 18$, against 1 fully tryptic peptide. The candidate space grows by an order of magnitude or more, so random high-scoring matches become more frequent and the score threshold at a fixed false discovery rate rises. Since their data showed trypsin to be strictly specific, the authors recommended strict specificity.[^olsen]

## Mastery checklist

- [ ] 1 Recognized: I can name the steps from protein extraction to database search and say what trypsin does.
- [ ] 2 Understood: I can explain why proteins are digested, the trypsin context rules, missed cleavages, and why protein identification is an inference.
- [ ] 3 Practiced: I can digest sequences in silico with options, count search-space sizes and find isoform-specific peptides in Python.
- [ ] 4 Applied: I ran the Galaxy SearchGUI and PeptideShaker tutorial on public data and explained the digestion and modification parameters I chose.
- [ ] 5 Explained: I can teach the biases of bottom-up proteomics (coverage, undersampling, shared peptides, lost proteoforms) and when top-down or DIA is the better choice.

## References

[^zhang]: [[Zhang 2013 - Protein Analysis by Shotgun-Bottom-Up Proteomics]], *Chemical Reviews* 113:2343-2394 (definitions of bottom-up and shotgun, origin of the term, middle-down and top-down; sample preparation with reduction and alkylation).
[^steen]: [[Steen 2004 - The ABC's and XYZ's of Peptide Sequencing]], *Nature Reviews Molecular Cell Biology* 5:699-711 (why peptides rather than proteins; on-line chromatography feeding thousands of peptides into the instrument).
[^aebersold]: [[Aebersold 2003 - Mass Spectrometry-Based Proteomics]], *Nature* 422:198-207 (data-dependent MS/MS, database identification, limits of quantification).
[^olsen]: [[Olsen 2004 - Trypsin Cleaves Exclusively C-Terminal to Arginine and Lysine Residues]], *Molecular & Cellular Proteomics* 3:608-614.
[^cutter]: [[PeptideCutter]], Expasy documentation "Special cleavage rules for trypsin and chymotrypsin" (after Keil 1992).
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of primary structure and of the specificity of trypsin.
[^martens]: [[Martens 2011 - mzML - A Community Standard for Mass Spectrometry Data]], *Molecular & Cellular Proteomics* 10:R110.000133.
[^gtn]: [[Galaxy Training Network - Training Material]], topic "Proteomics" ("Protein FASTA Database Handling", "Peptide and Protein ID using SearchGUI and PeptideShaker").
