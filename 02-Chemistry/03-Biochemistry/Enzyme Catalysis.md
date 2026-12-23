---
aliases:
  - Catalytic Mechanism
  - Catalytic Strategies
  - Catalytic Triad
  - Serine Protease Mechanism
  - Transition-State Stabilization
  - Catalyse enzymatique
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Enzyme]]"
  - "[[Catalysis]]"
  - "[[Activation Energy]]"
  - "[[Transition State Theory]]"
  - "[[Acid-Base Equilibrium]]"
  - "[[Nucleophile]]"
  - "[[Protein Tertiary Structure]]"
  - "[[Ligand Binding]]"
related:
  - "[[Cofactor]]"
  - "[[Michaelis-Menten Kinetics]]"
  - "[[Enzyme Inhibition]]"
  - "[[Nucleophilic Acyl Substitution]]"
  - "[[Coordination Complex]]"
  - "[[Henderson-Hasselbalch Equation]]"
  - "[[Convergent Evolution]]"
  - "[[Structural Alignment]]"
  - "[[Protein Family]]"
  - "[[Variant Effect Prediction]]"
  - "[[Bottom-Up Proteomics]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Carter 1988 - Dissecting the Catalytic Triad of a Serine Protease]]"
  - "[[Radzicka 1995 - A Proficient Enzyme]]"
  - "[[Yang 2006 - Making and Breaking Nucleic Acids - Two-Mg2+-Ion Catalysis and Substrate Specificity]]"
  - "[[MIT 5.07SC - Biological Chemistry I]]"
---

# Enzyme Catalysis

> [!abstract]
> An enzyme accelerates a reaction by holding its transition state more tightly than its substrate, using a small toolkit of chemical tricks (a nucleophile that bonds to the substrate, groups that shuttle protons, metal ions, and precise positioning); the serine proteases show all of them in one active site.

## Definition

**Enzyme catalysis** is the set of chemical mechanisms by which an enzyme's active site accelerates a reaction. The unifying principle is **transition-state stabilization**: the active site binds the transition state more tightly than the substrate, which lowers the activation free energy. Enzymes achieve it with four recurring strategies: **covalent catalysis**, **general acid-base catalysis**, **metal-ion catalysis** and **catalysis by approximation**.[^berg9][^507]

## Why it matters

- **Catalytic residues predict function.** Replacing a catalytic residue cripples turnover,[^carter] so these residues are kept by selection and identify the members of an enzyme family; finding them in an alignment or a predicted structure is how function is transferred to a new sequence ([[Protein Family]], [[Multiple Sequence Alignment]]), and a missense variant that hits one is a strong candidate for loss of function ([[Variant Effect Prediction]]).
- **The same chemistry evolved twice.** Chymotrypsin and subtilisin use the same Ser-His-Asp triad in unrelated folds.[^berg9] Sequence comparison cannot link them; comparing the geometry of their active sites does ([[Convergent Evolution]], [[Structural Alignment]]).
- **Proteomics runs on protease specificity.** Trypsin cuts after Lys and Arg because of a negatively charged residue at the bottom of its specificity pocket;[^berg9] every database search of tryptic peptides assumes this rule ([[Bottom-Up Proteomics]]).
- **Polymerases are metal-ion catalysts.** DNA and RNA polymerases and many nucleases use two Mg²⁺ ions in their active sites,[^yang] the chemistry behind replication and the enzymes of sequencing.

## Core (L2)

### Binding the transition state

[[Enzyme#Deeper (L2)]] shows that lowering the barrier by 5.7 kJ/mol multiplies a rate by ten at 25 °C. The question here is how. Compare the enzymatic path with the uncatalyzed one through a thermodynamic cycle (Mathematical representation): the ratio of the catalyzed to the uncatalyzed rate constant equals

$$\frac{k_{cat}}{k_{non}} = \frac{K_S}{K_T},$$

where $K_S$ is the dissociation constant of the enzyme-substrate complex and $K_T$ that of the enzyme-transition-state complex ([[Ligand Binding]], [[Transition State Theory]]). **Rate enhancement is differential binding**: an enzyme speeds a reaction a millionfold only if it binds the transition state a million times more tightly than the substrate. An active site complementary to the transition state rather than to the substrate is the idea behind transition-state analogs, which bind far more tightly than substrates ([[Enzyme Inhibition]]).[^berg]

> [!tip] In plain words
> A smaller dissociation constant means a tighter grip. If the enzyme holds the transition state 1,000 times more tightly than it holds the substrate, the catalyzed reaction is 1,000 times faster than the uncatalyzed one.

The required affinities are extreme because uncatalyzed reactions can be extremely slow. At neutral pH the half-life of a peptide bond's hydrolysis is estimated at 10 to 1000 years.[^berg9] Orotic acid decarboxylates spontaneously with a half-time of about 78 million years, and orotidine 5'-monophosphate decarboxylase accelerates its reaction by a factor of about $10^{17}$.[^radzicka]

### The four strategies

| Strategy | What the enzyme does | Example |
|---|---|---|
| Covalent catalysis | an active-site nucleophile forms a transient covalent bond with the substrate | Ser195 forms an acyl-enzyme in chymotrypsin |
| General acid-base | a group other than water gives or takes a proton in the transition state | His57 of chymotrypsin |
| Metal-ion catalysis | a bound metal stabilizes negative charge, or makes a metal-bound water a better nucleophile | Zn²⁺-bound hydroxide in carbonic anhydrase; two Mg²⁺ in polymerases |
| Approximation | two substrates are held side by side in the right orientation | kinases holding ATP and the phosphate acceptor |

Sources: [^berg9][^yang]. Histidine is the usual proton shuttle because its side chain, with a pKa near 6, exists in both forms near neutral pH ([[Amino Acid]], [[Henderson-Hasselbalch Equation]]).[^berg] Metal ions are often supplied as [[Cofactor|cofactors]] ([[Coordination Complex]]).

### Worked case: the serine protease catalytic triad

**Evidence for a reactive serine.** Diisopropylphosphofluoridate (DIPF) inactivates chymotrypsin by reacting with a single serine, Ser195, among the many in the protein: that serine is unusually reactive.[^berg9]

**Evidence for a covalent intermediate.** With an ester substrate that releases coloured p-nitrophenolate (N-acetyl-L-phenylalanine p-nitrophenyl ester), product appears in a rapid **burst**, then at a slower steady rate. The enzyme is acylated quickly, releasing the first product, and deacylated slowly: a two-step mechanism through an **acyl-enzyme** intermediate.[^berg9] The burst size counts active sites (Advanced).

**The triad.** In the structure, His57 lies between Ser195 and Asp102. His57 takes the proton of the serine hydroxyl, turning it into a strong nucleophile, and Asp102 holds His57 in the right orientation and stabilizes its positive charge.[^berg9]

![[serine-protease-catalytic-triad.svg]]

```mermaid
flowchart TD
    A["1. Substrate binds: P1 side chain in the S1 pocket,<br/>scissile C=O next to Ser195"] --> B["2. Ser195 O attacks the carbonyl C;<br/>His57 takes the Ser proton (general base)"]
    B --> C["3. Tetrahedral intermediate:<br/>O⁻ held by the oxyanion hole"]
    C --> D["4. His57 gives the proton to the leaving N (general acid);<br/>amine product leaves, acyl-enzyme remains"]
    D --> E["5. Water enters; His57 takes its proton;<br/>hydroxide attacks the acyl C=O"]
    E --> F["6. Second tetrahedral intermediate,<br/>again in the oxyanion hole"]
    F --> G["7. Ser195 released; carboxylic acid leaves;<br/>enzyme regenerated"]
```

Steps 2 to 4 are acylation and steps 5 to 7 deacylation, two rounds of [[Nucleophilic Acyl Substitution]].[^berg9] The negatively charged oxygen of each tetrahedral intermediate is held by hydrogen bonds from the backbone N–H groups of Gly193 and Ser195, the **oxyanion hole**: the active site binds this transition-state-like species better than the planar substrate.[^berg9] One active site combines covalent catalysis (Ser195), acid-base catalysis (His57, base then acid) and transition-state stabilization (oxyanion hole).

**Specificity.** The S1 pocket next to the scissile bond selects the residue before the cut: deep and hydrophobic in chymotrypsin (large hydrophobic residues), with Asp189 at its bottom in trypsin (Lys and Arg), partly blocked in elastase (small residues).[^berg9]

**Mutational test.** In subtilisin, replacing the triad residues with alanine greatly reduces the turnover number with only minor effects on the Michaelis constant; the three residues act synergistically, contributing a factor of about $2 \times 10^6$, and all the enzyme's functional elements together give at least $10^9$ to $10^{10}$ over the non-enzymatic reaction.[^carter] The triad acts on the transition state ($k_{cat}$), not on substrate binding ($K_M$).

**Convergence.** Subtilisin carries its triad as Asp32, His64 and Ser221 in a fold unrelated to chymotrypsin's.[^berg9] Other protease families use a cysteine, an aspartate pair or a metal ion instead of the serine.[^berg9]

## Advanced (L3)

**Burst kinetics count active sites.** For $\mathrm{ES} \xrightarrow{k_2} \mathrm{EA} + \mathrm{P_1}$, $\mathrm{EA} \xrightarrow{k_3} \mathrm{E} + \mathrm{P_2}$ at saturating substrate, the first product follows

$$[\mathrm{P_1}](t) = E_0\left(\frac{k_2}{k_2 + k_3}\right)^2\left(1 - e^{-(k_2 + k_3)t}\right) + E_0\frac{k_2k_3}{k_2 + k_3}\,t.$$

> [!tip] In plain words
> The first term is a quick burst that levels off: at the start, every enzyme molecule is ready to act. The second is a straight line in time $t$: the steady pace that follows, when each enzyme must first be freed from its previous round.

When acylation is much faster than deacylation ($k_2 \gg k_3$), extrapolating the linear phase back to $t = 0$ gives an intercept close to $E_0$, the concentration of **active** enzyme, often lower than the protein concentration of a preparation ([[Protein Purification]], Exercise 5).

**pH-rate profiles read ionization states.** If activity needs one group deprotonated (a general base, $\mathrm{p}K_1$) and another protonated ($\mathrm{p}K_2$), the active fraction is $1/(1 + 10^{\mathrm{p}K_1 - \mathrm{pH}} + 10^{\mathrm{pH} - \mathrm{p}K_2})$: a bell whose limbs sit at the two pKa values and whose top is at their mean (Exercise 4). The acidic limb of a serine protease reports the histidine that must be free to accept a proton.

**Two metal ions.** In DNA and RNA polymerases and in many nucleases and transposases, two Mg²⁺ ions are coordinated jointly by the nucleic acid substrate and catalytic carboxylates; because Mg²⁺ is sensitive to the geometry and charge of its ligands, the arrangement also checks that the substrate is the right one.[^yang] Catalysis and specificity come from the same atoms.

## Mathematical representation

Write formation constants around a cycle, with $K^\ddagger_N$ for $\mathrm{S} \to \mathrm{S^\ddagger}$ (uncatalyzed), $K^\ddagger_E$ for $\mathrm{ES} \to \mathrm{ES^\ddagger}$, $K_S$ and $K_T$ the dissociation constants of ES and $\mathrm{ES^\ddagger}$. From $\mathrm{E + S}$ to $\mathrm{ES^\ddagger}$, the path through ES and the path through $\mathrm{S^\ddagger}$ must give the same overall constant:

$$\frac{K^\ddagger_E}{K_S} = \frac{K^\ddagger_N}{K_T} \quad\Longrightarrow\quad \frac{k_{cat}}{k_{non}} = \frac{K^\ddagger_E}{K^\ddagger_N} = \frac{K_S}{K_T},$$

using $k = (k_BT/h)K^\ddagger$ for both paths ([[Transition State Theory]]). In energies, $\Delta\Delta G^\ddagger = RT\ln(k_{cat}/k_{non}) = RT\ln(K_S/K_T)$.

> [!tip] In plain words
> Two roads lead to the same place: bind the substrate and then climb the barrier, or climb first and then bind. Their overall constants must be equal. Rearranged, the ratio of the two climbs, which is the speed-up, equals the ratio of the two grips.

Burst kinetics: from $d[\mathrm{EA}]/dt = k_2(E_0 - [\mathrm{EA}]) - k_3[\mathrm{EA}]$ and $d[\mathrm{P_1}]/dt = k_2(E_0 - [\mathrm{EA}])$, integration gives the equation of Advanced: amplitude $E_0k_2^2/(k_2 + k_3)^2$, steady-state rate $E_0k_2k_3/(k_2 + k_3)$, burst rate constant $k_2 + k_3$.

## Computational representation

```python
import math

R, T = 8.314, 298.15
YEAR = 365.25 * 24 * 3600

k_cat, K_S = 100.0, 1e-4                 # invented: 100 s^-1, K_S = 0.1 mM
for t_half_years in (10, 100, 1000):     # range of uncatalyzed half-lives of peptide hydrolysis
    k_non = math.log(2) / (t_half_years * YEAR)
    enh = k_cat / k_non
    print(f"t1/2 = {t_half_years:4} y: k_non = {k_non:.1e} s^-1, enhancement = {enh:.1e}, "
          f"ddG = {R * T * math.log(enh) / 1000:.0f} kJ/mol, K_T = {K_S / enh:.0e} M")
```

Output:

```text
t1/2 =   10 y: k_non = 2.2e-09 s^-1, enhancement = 4.6e+10, ddG = 61 kJ/mol, K_T = 2e-15 M
t1/2 =  100 y: k_non = 2.2e-10 s^-1, enhancement = 4.6e+11, ddG = 67 kJ/mol, K_T = 2e-16 M
t1/2 = 1000 y: k_non = 2.2e-11 s^-1, enhancement = 4.6e+12, ddG = 72 kJ/mol, K_T = 2e-17 M
```

## Worked example

> [!example] How tightly must a protease bind its transition state?
> Take an invented protease with $k_{cat} = 100$ s⁻¹ and $K_S = 0.1$ mM, and the uncatalyzed hydrolysis half-life of 10 to 1000 years.[^berg9]
> 1. **Uncatalyzed rate constant**: $k_{non} = \ln 2/t_{1/2}$; for 100 years, $0.693/(3.16 \times 10^9\ \text{s}) = 2.2 \times 10^{-10}$ s⁻¹.
> 2. **Enhancement**: $100/2.2 \times 10^{-10} = 4.6 \times 10^{11}$, that is $\Delta\Delta G^\ddagger = RT\ln(4.6 \times 10^{11}) = 67$ kJ/mol at 25 °C.
> 3. **Transition-state affinity**: $K_T = K_S/(k_{cat}/k_{non}) = 10^{-4}/4.6 \times 10^{11} \approx 2 \times 10^{-16}$ M.
> 4. **Read it**: the enzyme binds its substrate weakly (0.1 mM) and its transition state with sub-femtomolar affinity. A stable molecule that mimics the transition state can capture part of that affinity, which is why transition-state analogs are potent inhibitors ([[Enzyme Inhibition]]). Binding the substrate itself more tightly would not help: it would lower ES and $\mathrm{ES^\ddagger}$ alike.

## Common misconceptions

> [!warning] "A good enzyme binds its substrate as tightly as possible"
> Speed depends on $K_S/K_T$. Extra binding of the substrate lowers ES and raises the barrier from ES to the transition state. The triad mutants of subtilisin lose turnover, not substrate binding,[^carter] because catalytic groups act on the transition state.

> [!warning] "Serine is a strong nucleophile"
> An ordinary serine hydroxyl is not; DIPF finds only Ser195 in chymotrypsin.[^berg9] Its reactivity comes from its position next to His57 and Asp102.

> [!warning] "The catalytic triad is a sequence motif"
> Its residues (57, 102, 195 in chymotrypsin) are far apart in sequence and brought together by the fold; subtilisin places them in another order and another fold. It is a geometric motif in three dimensions, which is why structure-based search finds convergent cases that sequence search misses.

> [!warning] "Each enzyme uses one strategy"
> The serine proteases combine covalent catalysis, general acid-base catalysis, transition-state binding in the oxyanion hole and a specificity pocket in one active site.

## Exercises

> [!question] Exercise 1 (L2)
> Name the strategy: (a) a Zn²⁺-bound hydroxide attacks CO₂ in carbonic anhydrase; (b) His57 removes the proton of Ser195; (c) the acyl-enzyme of chymotrypsin; (d) a kinase holds ATP next to the hydroxyl it phosphorylates; (e) two Mg²⁺ ions in a DNA polymerase active site.

> [!success]- Solution
> (a) Metal-ion catalysis (the metal makes water a better nucleophile). (b) General base catalysis. (c) Covalent catalysis. (d) Catalysis by approximation. (e) Metal-ion catalysis.[^berg9][^yang]

> [!question] Exercise 2 (L2)
> Where do trypsin and chymotrypsin cut the invented peptide `GAFKLRWAEY` (taking chymotrypsin as cutting after F, W and Y)? Explain trypsin's rule from its S1 pocket.

> [!success]- Solution
> Trypsin: GAFK | LR | WAEY (after K and R). Chymotrypsin: GAF | KLRW | AEY (the final Y is at the C terminus, so nothing is cut after it). Trypsin's S1 pocket has Asp189 at its bottom, whose negative charge pairs with the positive side chain of Lys or Arg; chymotrypsin's pocket is hydrophobic and fits large aromatic side chains.[^berg9] This is why tryptic peptides end in K or R, a constraint built into proteomics searches.

> [!question] Exercise 3 (L2)
> Predict the effect on $k_{cat}$ and $K_M$ of replacing Ser195 or His57 with alanine, and explain why such mutants are still far faster than the uncatalyzed reaction. Then, using the $10^{17}$ enhancement of orotidine 5'-monophosphate decarboxylase and an invented $K_S$ of 1 µM, estimate $K_T$ and $\Delta\Delta G^\ddagger$ at 25 °C.

> [!success]- Solution
> Without Ser195 there is no nucleophile and no acyl-enzyme; without His57 the serine is not activated and the leaving group not protonated. $k_{cat}$ collapses while $K_M$ barely changes, as observed for subtilisin.[^carter] The mutants keep the substrate-binding site, the oxyanion hole and the positioning of the scissile bond: dividing the $\ge 10^9$ total enhancement by the triad's $2 \times 10^6$ leaves a factor of at least about $10^3$ for these elements.[^carter] For ODCase: $K_T = 10^{-6}/10^{17} = 10^{-23}$ M,[^radzicka] and $\Delta\Delta G^\ddagger = RT\ln 10^{17} = 8.314 \times 298.15 \times 39.1 = 97$ kJ/mol, the figure of [[Enzyme#Exercises]].

> [!question] Exercise 4 (L3, Python)
> A model enzyme needs a general base ($\mathrm{p}K_1 = 6.5$) deprotonated and an acid ($\mathrm{p}K_2 = 9.0$) protonated. Tabulate the active fraction from pH 5 to 10. Where is the optimum, and what is the activity at each pKa?

> [!success]- Solution
> ```python
> def active_fraction(pH, pKa1=6.5, pKa2=9.0):
>     return 1 / (1 + 10 ** (pKa1 - pH) + 10 ** (pH - pKa2))
>
> for pH in (5, 6, 6.5, 7, 7.75, 8, 9, 10):
>     print(f"pH {pH:5}: {active_fraction(pH):.3f}")
> # pH     5: 0.031
> # pH     6: 0.240
> # pH   6.5: 0.499
> # pH     7: 0.754
> # pH  7.75: 0.899
> # pH     8: 0.884
> # pH     9: 0.499
> # pH    10: 0.091
> ```
>
> The optimum is at $(6.5 + 9.0)/2 = 7.75$, where the fraction is 0.899 (not 1, because the two limbs overlap). At each pKa the fraction is about one half, so the two limbs of a measured profile estimate the pKa values of the groups, here the base that must be free to take a proton.

> [!question] Exercise 5 (L3, Python)
> Burst data (invented): $E_0 = 0.8$ µM active enzyme, $k_2 = 30$ s⁻¹, $k_3 = 0.5$ s⁻¹, Gaussian noise of 0.01 µM (`random.seed(2)`), measured from 0.5 to 3 s every 0.25 s. Check the analytic burst equation against an Euler integration, fit the linear phase, and recover $E_0$ and $k_3$.

> [!success]- Solution
> ```python
> import math, random
>
> def p1_analytic(t, E0, k2, k3):
>     k = k2 + k3
>     return E0 * (k2 / k) ** 2 * (1 - math.exp(-k * t)) + E0 * k2 * k3 / k * t
>
> def p1_euler(t_end, E0, k2, k3, dt=1e-5):
>     ES, EA, P1, t = E0, 0.0, 0.0, 0.0      # saturating substrate: free enzyme rebinds at once
>     while t < t_end - 1e-12:
>         v2, v3 = k2 * ES, k3 * EA
>         ES, EA, P1, t = ES - v2 * dt + v3 * dt, EA + v2 * dt - v3 * dt, P1 + v2 * dt, t + dt
>     return P1
>
> E0, k2, k3 = 0.8, 30.0, 0.5
> print(f"t = 1 s: analytic {p1_analytic(1, E0, k2, k3):.4f}, Euler {p1_euler(1, E0, k2, k3):.4f} uM")
> random.seed(2)
> ts = [0.5 + 0.25 * i for i in range(11)]
> ys = [p1_analytic(t, E0, k2, k3) + random.gauss(0, 0.01) for t in ts]
> mt, my = sum(ts) / len(ts), sum(ys) / len(ys)
> slope = sum((t - mt) * (y - my) for t, y in zip(ts, ys)) / sum((t - mt) ** 2 for t in ts)
> icpt = my - slope * mt
> print(f"intercept {icpt:.3f} uM, slope {slope:.3f} uM/s, k3 ~ slope/intercept = {slope / icpt:.3f} s^-1")
> # t = 1 s: analytic 1.1674, Euler 1.1674 uM
> # intercept 0.786 uM, slope 0.385 uM/s, k3 ~ slope/intercept = 0.490 s^-1
> ```
>
> The intercept, 0.786 µM, estimates the burst amplitude $E_0k_2^2/(k_2 + k_3)^2 = 0.774$ µM, within 4 % of the true 0.8 µM active sites: titrating the active sites needs no knowledge of the protein's purity. The slope over the intercept gives $k_3(k_2 + k_3)/k_2 \approx k_3$ when $k_2 \gg k_3$: deacylation is rate-limiting for this ester.

## Mastery checklist

- [ ] 1 Recognized: I can name the four catalytic strategies and the three residues of the chymotrypsin triad.
- [ ] 2 Understood: I can explain $k_{cat}/k_{non} = K_S/K_T$, the serine protease mechanism step by step, the oxyanion hole and S1 specificity.
- [ ] 3 Practiced: I can compute required transition-state affinities, pH-activity profiles and burst kinetics in Python.
- [ ] 4 Applied: I can locate catalytic residues in a protein family alignment or structure and predict the effect of a variant that hits one.
- [ ] 5 Explained: I can teach why tight substrate binding does not speed catalysis, what mutagenesis and burst kinetics prove, and why convergent active sites escape sequence search.

## References

[^berg9]: [[Biochemistry (Berg)]], 5th ed. (2002), ch. 9 "Catalytic Strategies" (covalent, general acid-base, metal-ion catalysis and catalysis by approximation; stability of the peptide bond, with an estimated uncatalyzed hydrolysis half-life of 10 to 1000 years at neutral pH; chymotrypsin: DIPF labelling of Ser195, burst kinetics with N-acetyl-L-phenylalanine p-nitrophenyl ester and the acyl-enzyme, the Ser195-His57-Asp102 triad, tetrahedral intermediates and the oxyanion hole; S1 pockets of chymotrypsin, trypsin and elastase; subtilisin's triad in an unrelated fold; cysteine, aspartyl and metalloproteases; carbonic anhydrase; nucleoside monophosphate kinases). Chapter number checked by web search for this note.
[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of enzymes (transition-state binding; transition-state analogs as potent inhibitors) and of protein composition (histidine side-chain pKa near 6).
[^507]: [[MIT 5.07SC - Biological Chemistry I]], module on catalysis (principles of catalysis).
[^carter]: [[Carter 1988 - Dissecting the Catalytic Triad of a Serine Protease]], *Nature* 332:564-568 (abstract-level figures).
[^radzicka]: [[Radzicka 1995 - A Proficient Enzyme]], *Science* 267(5194):90-93.
[^yang]: [[Yang 2006 - Making and Breaking Nucleic Acids - Two-Mg2+-Ion Catalysis and Substrate Specificity]], *Molecular Cell* (2006), PMID 16600865 (two Mg²⁺ ions in polymerases, nucleases and transposases; specificity from metal-ion geometry).
