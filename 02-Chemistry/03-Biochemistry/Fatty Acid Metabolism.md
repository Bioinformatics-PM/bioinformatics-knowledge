---
aliases:
  - Beta-Oxidation
  - β-Oxidation
  - Fatty Acid Oxidation
  - Fatty Acid Synthesis
  - Lipogenesis
  - Ketone Bodies
  - Métabolisme des acides gras
tags:
  - type/concept
  - domain/chemistry
  - domain/biology
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Lipid]]"
  - "[[Metabolism]]"
  - "[[ATP]]"
  - "[[Cofactor]]"
  - "[[Citric Acid Cycle]]"
  - "[[Oxidative Phosphorylation]]"
related:
  - "[[Mitochondrion]]"
  - "[[Pentose Phosphate Pathway]]"
  - "[[Gluconeogenesis]]"
  - "[[Glycolysis]]"
  - "[[Allosteric Regulation]]"
  - "[[Metabolic Regulation]]"
  - "[[Cell Signaling]]"
  - "[[Newborn Screening]]"
  - "[[Tandem Mass Spectrometry]]"
  - "[[Stoichiometric Matrix]]"
  - "[[Flux Balance Analysis]]"
projects: []
sources:
  - "[[Biochemistry (Berg)]]"
  - "[[Lehninger Principles of Biochemistry (Nelson)]]"
  - "[[MIT 5.07SC - Biological Chemistry I]]"
  - "[[Chace 2003 - Use of Tandem Mass Spectrometry for Multianalyte Screening of Dried Blood Specimens from Newborns]]"
  - "[[KEGG]]"
  - "[[Orth 2010 - What Is Flux Balance Analysis]]"
---

# Fatty Acid Metabolism

> [!abstract]
> Fatty acids are broken down two carbons at a time by β-oxidation in the mitochondrial matrix, which feeds acetyl-CoA, NADH and FADH₂ to respiration, and built two carbons at a time in the cytosol by fatty acid synthase, which spends ATP and NADPH. The two pathways look like mirror images but differ in compartment, carriers, cofactors and regulation, which lets the cell run one without undoing the other.

## Definition

**Fatty acid metabolism** comprises two separate pathways:[^berg][^lehninger]

- **β-oxidation**: the degradation of fatty acyl-CoA in the mitochondrial matrix by repeated four-step rounds, each removing one acetyl-CoA and producing one FADH₂ and one NADH;
- **fatty acid synthesis**: the assembly of fatty acids in the cytosol from acetyl-CoA, through malonyl-CoA, by the fatty acid synthase complex, using ATP and NADPH; the main product in animals is palmitate (16:0).

Both are taught together in the lipid module of MIT 5.07SC.[^507]

## Why it matters

- **The densest fuel.** Complete oxidation of palmitate yields 106 ATP, against about 30 for glucose;[^berg] per carbon, fat beats sugar because its carbons are more reduced ([[Metabolism#Advanced (L3)]], [[Lipid]]).
- **Newborn screening by mass spectrometry.** Inherited defects of β-oxidation, the most common being medium-chain acyl-CoA dehydrogenase (MCAD) deficiency, cause disease when fasting forces the body onto fat.[^lehninger] Screening programs measure acylcarnitines (and amino acids) in dried blood spots by tandem mass spectrometry, a multianalyte metabolite profile from a few drops of blood ([[Newborn Screening]], [[Tandem Mass Spectrometry]]).[^chace]
- **Pathway maps and annotation.** KEGG has separate reference maps for fatty acid degradation and fatty acid biosynthesis;[^kegg] whether a genome encodes a multidomain animal-type synthase or separate bacterial-type enzymes is read from its gene and [[Protein Domain|domain]] content (Advanced).
- **Costs in models.** A model that must make membrane lipids pays 7 ATP and 14 NADPH per palmitate (from acetyl-CoA), which ties lipid synthesis to the cell's NADPH sources ([[Pentose Phosphate Pathway]], malic enzyme) in any $Sv = 0$ model ([[Flux Balance Analysis]]).[^berg][^orth]

## Core (L2)

### Getting fatty acids into the matrix

1. **Mobilization.** In adipose tissue, lipases hydrolyze triacylglycerols to fatty acids and glycerol; hormones of fasting and stress (glucagon, epinephrine) activate the lipase through cAMP and protein kinase A ([[Cell Signaling]]). Glycerol goes to the liver ([[Gluconeogenesis]]); fatty acids travel in the blood bound to albumin.[^berg]
2. **Activation.** On the outer mitochondrial membrane, acyl-CoA synthetase forms a thioester: fatty acid + CoA + ATP → acyl-CoA + AMP + PPᵢ. Hydrolysis of PPᵢ makes the reaction irreversible; it costs two phosphoanhydride bonds.[^berg]
3. **Carnitine shuttle.** Long-chain acyl-CoA cannot cross the inner membrane. Carnitine acyltransferase I (on the outer membrane) transfers the acyl group to carnitine, a translocase carries acylcarnitine in, and carnitine acyltransferase II rebuilds acyl-CoA in the matrix.[^berg] Acyltransferase I is the control point of entry: **malonyl-CoA**, the first intermediate of synthesis, inhibits it.[^berg]

### β-Oxidation: four steps, two carbons per round

| Step | Enzyme | Reaction | Carrier |
|---|---|---|---|
| 1. Oxidation | acyl-CoA dehydrogenase | acyl-CoA → *trans*-Δ²-enoyl-CoA | FAD → FADH₂ |
| 2. Hydration | enoyl-CoA hydratase | → L-3-hydroxyacyl-CoA | |
| 3. Oxidation | L-3-hydroxyacyl-CoA dehydrogenase | → 3-ketoacyl-CoA | NAD⁺ → NADH |
| 4. Thiolysis | β-ketothiolase | + CoA → acetyl-CoA + acyl-CoA (2 C shorter) | |

Reactions from Berg.[^berg] The oxidation happens at C-3, the β carbon, hence the name. Acyl-CoA dehydrogenases come as isozymes specific for very long, medium and short chains, so a chain is handed from one to the next as it shortens.[^lehninger] For palmitoyl-CoA, seven rounds give:[^berg]

$$\mathrm{palmitoyl\text{-}CoA + 7\,FAD + 7\,NAD^+ + 7\,CoA + 7\,H_2O \to 8\,acetyl\text{-}CoA + 7\,FADH_2 + 7\,NADH + 7\,H^+}$$

> [!tip] In plain words
> The 16-carbon chain is cut seven times, which leaves eight two-carbon pieces, the acetyl-CoA. Every cut uses one water and one CoA, and hands electrons to one FAD and one NAD⁺. That is why the number 7 keeps coming back.

With 10 ATP per acetyl-CoA through the [[Citric Acid Cycle]] and [[Oxidative Phosphorylation]], 1.5 per FADH₂ and 2.5 per NADH: $80 + 10.5 + 17.5 = 108$, minus 2 for activation, **106 ATP**.[^berg]

**Special cases.**[^berg] An unsaturated fatty acid needs an isomerase (a *cis*-Δ³ double bond becomes *trans*-Δ²) and, for some double bonds, a reductase that uses NADPH. An odd-chain fatty acid ends with propionyl-CoA, which is carboxylated (biotin) and rearranged (vitamin B₁₂) to succinyl-CoA, a citric acid cycle intermediate. Very long chains are first shortened in **peroxisomes**, where the first oxidation passes electrons directly to O₂, forming H₂O₂, with no ATP made at that step.

### Ketone bodies

When acetyl-CoA from β-oxidation exceeds what the citric acid cycle can take up, because oxaloacetate is drawn into gluconeogenesis (fasting, untreated diabetes), the liver converts acetyl-CoA into **acetoacetate** and **3-hydroxybutyrate** (and some acetone). These water-soluble fuels are exported to heart, muscle and, in prolonged starvation, the brain, which converts them back to acetyl-CoA.[^berg] Excessive production in untreated diabetes acidifies the blood (ketoacidosis).[^berg]

### Synthesis: a different pathway in another compartment

1. **Acetyl-CoA out of the mitochondrion.** Acetyl-CoA is made in the matrix but used in the cytosol. It leaves as **citrate**, which ATP-citrate lyase cleaves back to acetyl-CoA and oxaloacetate (one ATP); oxaloacetate returns via malate and pyruvate, and the malic enzyme step makes NADPH.[^berg] The rest of the NADPH comes from the [[Pentose Phosphate Pathway]].[^berg]
2. **Committed step.** **Acetyl-CoA carboxylase**, a biotin enzyme ([[Cofactor]]), makes **malonyl-CoA**: acetyl-CoA + ATP + HCO₃⁻ → malonyl-CoA + ADP + Pᵢ + H⁺.[^berg]
3. **Fatty acid synthase.** Intermediates stay attached to the **acyl carrier protein** (ACP), whose phosphopantetheine arm carries them between active sites. Each cycle condenses an acyl group with malonyl-ACP (releasing the CO₂ added in step 2), reduces the keto group (NADPH), dehydrates, and reduces the double bond (NADPH): two carbons added per cycle. After seven cycles a thioesterase releases **palmitate**.[^berg]

Overall, from acetyl-CoA in the cytosol:[^berg]

$$\mathrm{8\,acetyl\text{-}CoA + 7\,ATP + 14\,NADPH + 6\,H^+ \to palmitate + 14\,NADP^+ + 8\,CoA + 6\,H_2O + 7\,ADP + 7\,P_i}$$

> [!tip] In plain words
> Eight two-carbon pieces are joined into one 16-carbon chain, which takes seven joins. Each join costs one ATP and two NADPH, hence the 7 and the 14. The NADPH supply the electrons, and the eight CoA carriers are set free.

Longer and unsaturated fatty acids are made from palmitate by elongation and desaturation systems of the endoplasmic reticulum. Mammals cannot introduce double bonds beyond C-9, so linoleate and linolenate are essential in the diet.[^berg]

### Side by side

| | β-Oxidation | Synthesis |
|---|---|---|
| Compartment | mitochondrial matrix (very long chains: peroxisome first) | cytosol |
| Acyl carrier | coenzyme A | acyl carrier protein (ACP) |
| Two-carbon unit | released as acetyl-CoA | added from malonyl-ACP (3 C, one lost as CO₂) |
| Redox cofactors | FAD and NAD⁺ (oxidations) | NADPH (reductions) |
| 3-Hydroxyacyl intermediate | L isomer | D isomer |
| Enzymes (animals) | separate enzymes | one multifunctional synthase |
| Control point | carnitine acyltransferase I (inhibited by malonyl-CoA) | acetyl-CoA carboxylase |
| Favored by | glucagon, epinephrine, low energy | insulin, abundant citrate |

From Berg and Lehninger.[^berg][^lehninger]

### Reciprocal regulation

Acetyl-CoA carboxylase decides:[^berg]

- **Allosteric**: citrate (a sign of abundant acetyl-CoA and ATP) activates it by promoting its polymerization into active filaments; palmitoyl-CoA (end product) inhibits it.
- **Covalent**: AMP-activated protein kinase phosphorylates and inactivates it when energy is low; glucagon and epinephrine keep it phosphorylated (inactive), insulin promotes its dephosphorylation (active).

Its product, malonyl-CoA, then shuts the door of the mitochondrion: by inhibiting carnitine acyltransferase I it prevents newly made fatty acids from being oxidized at once.[^berg]

```mermaid
flowchart LR
  subgraph CYT["Cytosol: synthesis (insulin, citrate)"]
    AC["Acetyl-CoA"] -->|"acetyl-CoA carboxylase<br/>(ATP, biotin)"| MAL["Malonyl-CoA"]
    MAL -->|"fatty acid synthase<br/>(14 NADPH per palmitate)"| PAL["Palmitate"]
  end
  subgraph MITO["Mitochondrial matrix: beta-oxidation (glucagon, low energy)"]
    ACYL["Acyl-CoA"] -->|"7 rounds: FADH2, NADH"| ACM["Acetyl-CoA"]
    ACM -->|"citric acid cycle"| CO2["CO2, NADH, FADH2"]
  end
  FA["Fatty acid + CoA<br/>(acyl-CoA synthetase, ATP)"] -->|"carnitine acyltransferase I"| ACYL
  ACM -->|"exported as citrate"| AC
  MAL -.->|"inhibits"| FA
```

## Advanced (L3)

- **MCAD deficiency as a data problem.** When an acyl-CoA dehydrogenase of a given chain-length range is missing, acyl-CoAs of that range accumulate and are transferred to carnitine; in MCAD deficiency the medium-chain species expected from the enzyme's specificity are those to look for in the acylcarnitine profile.[^lehninger][^chace] Interpreting such a profile combines biochemistry (which enzyme, which chain lengths) with the measurement ([[Mass Spectrometry]]) and the genetics ([[Newborn Screening]]).
- **Fat does not become glucose in animals.** Acetyl-CoA has no net route to oxaloacetate in animals; only the glycerol of triacylglycerols and the propionyl-CoA of odd chains are glucogenic ([[Gluconeogenesis]]).[^berg] This is why prolonged fasting consumes protein for gluconeogenesis and why the brain switches partly to ketone bodies.[^berg]
- **Two architectures of fatty acid synthase.** In animals, the enzymatic activities are domains of one large multifunctional polypeptide (a dimer); in bacteria and plants, they are separate proteins.[^berg] Annotating a genome therefore means finding either one multidomain gene or a set of single-function genes ([[Protein Domain]], [[Gene Annotation]]).
- **Integration across organs.** Fatty acid synthesis in liver and adipose tissue after a meal, β-oxidation and ketogenesis in fasting, and their hormonal switches are a main topic of [[Metabolic Regulation]].

## Mathematical representation

**Yield of an even-chain saturated fatty acid** with $n$ carbons. There are $n/2$ acetyl-CoA and $n/2 - 1$ rounds, each giving one FADH₂ and one NADH. With $a = 10$ ATP per acetyl-CoA, $f = 1.5$ and $h = 2.5$, and 2 for activation:

$$Y(n) = a\,\frac{n}{2} + (f + h)\left(\frac{n}{2} - 1\right) - 2 = 7n - 6.$$

> [!tip] In plain words
> Count the two-carbon pieces and the cuts, one fewer than the pieces. Multiply each count by its value in ATP, add, and take away the 2 spent at the start. With 10 carbons, 5 pieces give 50 and 4 cuts give 16: 64 ATP remain.

$Y(16) = 106$. Each double bond at an odd position skips one FADH₂ step: $-f$ per such bond. As $n$ grows, ATP per carbon $Y(n)/n \to 7$; for glucose it is $30/6 = 5$.

**Synthesis cost** of the same fatty acid from cytosolic acetyl-CoA: $n/2 - 1$ malonyl-CoA, hence $n/2 - 1$ ATP and $2(n/2 - 1) = n - 2$ NADPH. For palmitate, 7 ATP and 14 NADPH, the coefficients of the overall equation.

**Electron check.** Each round moves 4 electrons to carriers and each acetyl-CoA gives 8 more in the citric acid cycle (3 NADH and 1 FADH₂). For palmitate, $4 \times 7 + 8 \times 8 = 92$ electrons, exactly the number released when its carbons, at average oxidation state $-1.75$, are oxidized to CO₂ ([[Metabolism#Computational representation]]).

## Computational representation

```python
P_O = {"NADH": 2.5, "FADH2": 1.5}
ATP_PER_ACETYL_COA = 3 * P_O["NADH"] + P_O["FADH2"] + 1      # citric acid cycle: 3 NADH, 1 FADH2, 1 GTP

def beta_oxidation(n_carbons: int, odd_double_bonds: int = 0) -> dict:
    """Products of oxidizing an even-chain fatty acid (as acyl-CoA) to acetyl-CoA.
    Each double bond at an odd position skips one acyl-CoA dehydrogenase step (one FADH2 less)."""
    assert n_carbons % 2 == 0, "odd chains end in propionyl-CoA (not modeled)"
    rounds = n_carbons // 2 - 1
    return {"rounds": rounds, "acetyl-CoA": n_carbons // 2,
            "FADH2": rounds - odd_double_bonds, "NADH": rounds}

def atp_yield(n_carbons: int, odd_double_bonds: int = 0) -> float:
    p = beta_oxidation(n_carbons, odd_double_bonds)
    activation = 2                                             # ATP -> AMP + PPi = 2 ATP equivalents
    return (p["acetyl-CoA"] * ATP_PER_ACETYL_COA + p["FADH2"] * P_O["FADH2"]
            + p["NADH"] * P_O["NADH"] - activation)

def synthesis_cost(n_carbons: int) -> dict:
    """Cytosolic cost of an even-chain saturated fatty acid from acetyl-CoA (fatty acid synthase)."""
    malonyl = n_carbons // 2 - 1                                # one ATP each (acetyl-CoA carboxylase)
    return {"acetyl-CoA": n_carbons // 2, "ATP": malonyl, "NADPH": 2 * malonyl}

for name, n, db in [("palmitate 16:0", 16, 0), ("stearate 18:0", 18, 0), ("oleate 18:1(9)", 18, 1)]:
    print(f"{name:15s} {beta_oxidation(n, db)}  {atp_yield(n, db):6.1f} ATP  {atp_yield(n, db) / n:.2f} per C")
print("glucose (for comparison) 30 ATP,", 30 / 6, "per C")
print("synthesis of palmitate:", synthesis_cost(16))
```

```text
palmitate 16:0  {'rounds': 7, 'acetyl-CoA': 8, 'FADH2': 7, 'NADH': 7}   106.0 ATP  6.62 per C
stearate 18:0   {'rounds': 8, 'acetyl-CoA': 9, 'FADH2': 8, 'NADH': 8}   120.0 ATP  6.67 per C
oleate 18:1(9)  {'rounds': 8, 'acetyl-CoA': 9, 'FADH2': 7, 'NADH': 8}   118.5 ATP  6.58 per C
glucose (for comparison) 30 ATP, 5.0 per C
synthesis of palmitate: {'acetyl-CoA': 8, 'ATP': 7, 'NADPH': 14}
```

These functions are a bookkeeping layer over the textbook P/O ratios; changing `P_O` (for example to the values derived from the c-ring in [[Oxidative Phosphorylation#Computational representation]]) propagates to every yield, which is how stoichiometric models treat them ([[Stoichiometric Matrix]]).

## Worked example

> [!example] Palmitate from triacylglycerol to CO₂
> 1. **Activation and entry**: palmitate + CoA + ATP → palmitoyl-CoA + AMP + PPᵢ (2 ATP equivalents); carnitine shuttle into the matrix.
> 2. **β-Oxidation**: 7 rounds → 8 acetyl-CoA + 7 FADH₂ + 7 NADH.
> 3. **Citric acid cycle**: 8 acetyl-CoA → 16 CO₂ + 24 NADH + 8 FADH₂ + 8 GTP.
> 4. **ATP**: NADH $(7 + 24) \times 2.5 = 77.5$; FADH₂ $(7 + 8) \times 1.5 = 22.5$; GTP 8; total 108, minus 2: **106**.
> 5. **Electrons**: $2 \times (31 + 15) = 92$, matching the 92 electrons predicted from palmitate's formula ([[Metabolism#Computational representation]]); they reduce 23 O₂.
> 6. **Comparison**: 106/16 = 6.6 ATP per carbon versus 5 for glucose, and fat is stored without water ([[Lipid]]).

## Common misconceptions

> [!warning] "Fatty acid synthesis is β-oxidation run backward"
> The chemistry is similar (two-carbon steps, the same four types of reaction), but synthesis runs in the cytosol on ACP, uses NADPH and a D-hydroxyacyl intermediate, and is driven by the decarboxylation of malonyl-CoA; β-oxidation runs in the matrix on CoA with FAD and NAD⁺. Separate pathways can each be favorable and regulated independently.[^berg]

> [!warning] "Malonyl-CoA is only an intermediate"
> It is also the signal that keeps the two pathways apart: by inhibiting carnitine acyltransferase I, it blocks the oxidation of fatty acids while they are being made.[^berg]

> [!warning] "Ketone bodies are a sign of disease"
> They are a normal fuel in fasting, exported by the liver to heart, muscle and brain; only their uncontrolled overproduction in untreated diabetes is pathological.[^berg]

## Exercises

> [!question] Exercise 1 (L2)
> For β-oxidation and synthesis, give: the compartment; the acyl carrier; the electron carrier; the enzyme that controls the pathway; one hormone that favors it.

> [!success]- Solution
> β-Oxidation: mitochondrial matrix; CoA; FAD and NAD⁺; carnitine acyltransferase I (entry); glucagon (or epinephrine). Synthesis: cytosol; ACP; NADPH; acetyl-CoA carboxylase; insulin.

> [!question] Exercise 2 (L2)
> Compute by hand the ATP yield of stearate (18:0) and of palmitoleate (16:1 with a *cis*-Δ⁹ double bond), using 2.5 and 1.5 for NADH and FADH₂.

> [!success]- Solution
> Stearate: 9 acetyl-CoA (90) + 8 FADH₂ (12) + 8 NADH (20) − 2 = 120. Palmitoleate: as palmitate (106) minus one FADH₂ (the double bond at C-9 is already there, so the isomerase replaces one acyl-CoA dehydrogenase step): 104.5. Check with `atp_yield(18)` and `atp_yield(16, 1)`.

> [!question] Exercise 3 (L2)
> After a carbohydrate-rich meal, insulin is high. Predict the state of acetyl-CoA carboxylase, the level of malonyl-CoA, the activity of carnitine acyltransferase I and the fate of fatty acids in the liver. Then do the same for a long fast.

> [!success]- Solution
> Meal: insulin promotes dephosphorylation of acetyl-CoA carboxylase, and citrate from abundant acetyl-CoA activates it; malonyl-CoA rises; it inhibits carnitine acyltransferase I; fatty acids are made and esterified, not oxidized. Fast: glucagon keeps the carboxylase phosphorylated and inactive, malonyl-CoA falls, carnitine acyltransferase I is released, fatty acids are oxidized and, as oxaloacetate is drawn into gluconeogenesis, ketone bodies are made.

> [!question] Exercise 4 (L3, Python)
> Use `atp_yield` for chain lengths 4 to 24 and check the formula $Y(n) = 7n - 6$. Why does ATP per carbon increase with chain length?

> [!success]- Solution
> ```python
> for n in (4, 8, 12, 16, 20, 24):
>     print(n, atp_yield(n), round(atp_yield(n) / n, 2))
> ```
> ```text
> 4 22.0 5.5
> 8 50.0 6.25
> 12 78.0 6.5
> 16 106.0 6.62
> 20 134.0 6.7
> 24 162.0 6.75
> ```
> Every value equals $7n - 6$. Two fixed costs are spread over more carbons: the activation (2 ATP) and the last round, which releases two acetyl-CoA at once without a further FADH₂ and NADH. Per carbon the yield tends to 7.

> [!question] Exercise 5 (L3, Python)
> Suppose carnitine acyltransferase I were not inhibited, and palmitate made from 8 mitochondrial acetyl-CoA (exported as citrate, one ATP each at ATP-citrate lyase) were immediately oxidized back to 8 acetyl-CoA. Valuing NADPH like NADH (2.5 ATP, an assumption), compute the ATP equivalents lost per turn of this cycle.

> [!success]- Solution
> ```python
> cost = synthesis_cost(16)
> citrate_shuttle_atp = cost["acetyl-CoA"]          # ATP-citrate lyase: one ATP per acetyl-CoA exported
> nadph_as_atp = cost["NADPH"] * P_O["NADH"]        # assumption: value NADPH like NADH
> spent = cost["ATP"] + citrate_shuttle_atp + nadph_as_atp
> p = beta_oxidation(16)
> returned = p["FADH2"] * P_O["FADH2"] + p["NADH"] * P_O["NADH"] - 2
> print(f"spent {spent} ATP-eq to make palmitate from 8 mitochondrial acetyl-CoA; "
>       f"beta-oxidation back to 8 acetyl-CoA returns {returned}; loss {spent - returned} per turn")
> ```
> ```text
> spent 50.0 ATP-eq to make palmitate from 8 mitochondrial acetyl-CoA; beta-oxidation back to 8 acetyl-CoA returns 26.0; loss 24.0 per turn
> ```
> About half of what synthesis spends would be lost at each turn. Malonyl-CoA inhibition of carnitine acyltransferase I prevents this futile cycle; in a flux balance model, the same cycle is a loop that only hydrolyzes ATP and NADPH, which an objective that values them will avoid ([[Flux Balance Analysis]]).

> [!question] Exercise 6 (L3)
> A newborn screening profile shows elevated medium-chain acylcarnitines. Which enzyme do you suspect, why do acyl groups end up on carnitine, and why is the infant at risk during fasting rather than after feeding?

> [!success]- Solution
> MCAD, the acyl-CoA dehydrogenase for medium chains:[^lehninger] long chains are shortened normally until they reach the medium-chain range, where oxidation stops, so medium-chain acyl-CoAs accumulate and are transferred to carnitine, giving the acylcarnitines measured by tandem mass spectrometry.[^chace] After feeding, glucose covers energy needs. During fasting the liver must oxidize fat to fuel gluconeogenesis and to make ketone bodies; with β-oxidation blocked, both fail, and blood glucose can fall.

## Mastery checklist

- [ ] 1 Recognized: I can name the four steps of β-oxidation, the committed step of synthesis and the compartments of both.
- [ ] 2 Understood: I can explain the carnitine shuttle, the citrate shuttle, why synthesis uses NADPH and ACP, and how malonyl-CoA keeps the pathways apart.
- [ ] 3 Practiced: I can compute ATP yields and synthesis costs for any even-chain fatty acid, by hand and in Python, and check them against electron counts.
- [ ] 4 Applied: I located the fatty acid degradation and biosynthesis maps for two organisms in KEGG, or interpreted an acylcarnitine profile with the enzyme specificities.
- [ ] 5 Explained: I can teach the side-by-side comparison, hormonal and allosteric control, ketogenesis, and why animals cannot make glucose from fat.

## References

[^berg]: [[Biochemistry (Berg)]], 5th ed. (2002), treatment of fatty acid metabolism (lipolysis and its hormonal control, glycerol to gluconeogenesis, acyl-CoA synthetase and the cost of activation, the carnitine shuttle and its inhibition by malonyl-CoA, the four reactions of β-oxidation and the net equation for palmitoyl-CoA, the yield of 106 ATP, unsaturated and odd-chain fatty acids, peroxisomal oxidation, ketone bodies and diabetic ketoacidosis, no net glucose from fatty acids in animals; citrate shuttle, ATP-citrate lyase, malic enzyme and the pentose phosphate pathway as NADPH sources, acetyl-CoA carboxylase, acyl carrier protein and fatty acid synthase in animals versus bacteria and plants, the overall equation of palmitate synthesis, elongation, desaturation and essential fatty acids; regulation of acetyl-CoA carboxylase by citrate, palmitoyl-CoA, AMP-activated protein kinase and hormones), and of the glucose and ketone needs of the brain in starvation.
[^lehninger]: [[Lehninger Principles of Biochemistry (Nelson)]], 8th ed. (2021), treatment of fatty acid catabolism and biosynthesis (comparison of the two pathways; acyl-CoA dehydrogenase isozymes of different chain-length specificity; MCAD deficiency as the most common inherited defect of β-oxidation) (chapter numbers not verified).
[^507]: [[MIT 5.07SC - Biological Chemistry I]], module on fatty acid synthesis and degradation.
[^chace]: [[Chace 2003 - Use of Tandem Mass Spectrometry for Multianalyte Screening of Dried Blood Specimens from Newborns]], *Clinical Chemistry* 49:1797-1817 (MS/MS analysis of amino acids and acylcarnitines in dried blood spots for newborn screening).
[^kegg]: [[KEGG]], reference pathway maps for fatty acid degradation and fatty acid biosynthesis, with enzymes linked to genes per organism.
[^orth]: [[Orth 2010 - What Is Flux Balance Analysis]], *Nature Biotechnology* (stoichiometric matrix, $Sv = 0$, optimization of an objective).
