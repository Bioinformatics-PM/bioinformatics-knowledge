---
aliases:
  - Science Writing
  - Technical Writing
  - Academic Writing
  - Rédaction scientifique
tags:
  - type/technique
  - domain/scientific-practice
  - level/L2
  - level/L3
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Reading a Scientific Paper]]"
  - "[[Review Article]]"
related:
  - "[[Scientific Presentation]]"
  - "[[Science Communication]]"
  - "[[Data Visualization]]"
  - "[[Critical Appraisal]]"
  - "[[Peer Review]]"
  - "[[Publication Process]]"
  - "[[Grant Writing]]"
  - "[[Version Control]]"
projects:
  - "[[Bioinformatics Lab]]"
  - "[[10-genomic-pipeline]]"
sources:
  - "[[Coursera Stanford - Writing in the Sciences]]"
  - "[[Gopen 1990 - The Science of Scientific Writing]]"
  - "[[Mensh 2017 - Ten Simple Rules for Structuring Papers]]"
  - "[[Flesch 1948 - A New Readability Yardstick]]"
  - "[[Rougier 2014 - Ten Simple Rules for Better Figures]]"
---

# Scientific Writing

> [!abstract]
> Scientific writing is the craft of putting each piece of information where the reader expects it: one central message for the paper, one message per paragraph and per figure, and sentences whose verbs carry the action and whose endings carry the news.

## Purpose

A result that readers misunderstand, or do not finish reading, is a result lost. The technique turns an analysis into text that a reader who does not know the work can follow at the first reading, by writing clear, concise sentences, paragraphs with one job, and sections that each answer their question.[^sciwrite][^mensh]

## Why it matters

- A bioinformatician's output is mostly text around figures: pipeline reports, methods sections, READMEs, documentation, reviews of colleagues' drafts.
- Methods text must be exact enough to rerun the analysis (versions, parameters, filters), so ambiguity is a reproducibility bug ([[Reproducibility]]).
- In the [[Bioinformatics Lab]], every README ends with "What I learned" and "Limitations", and the [[10-genomic-pipeline]] report is written like the methods and results of a paper: small, regular writing exercises.

## Principle

Readers do not read words one by one with equal attention: they interpret information more easily and more uniformly when it sits where they expect it.[^gopen] Three expectations do most of the work:

- the grammatical **subject** is followed soon by its **verb**, and the **verb states the action**;[^gopen]
- the start of a sentence (**topic position**) says whose story it is and links back to what came before;[^gopen]
- the end of a sentence (**stress position**) receives the emphasis, so it should hold the new, important information.[^gopen]

The same logic scales up: a paragraph opens with context, delivers content and closes with its conclusion, and a paper communicates one central contribution, stated in its title.[^mensh]

## Protocol overview

```mermaid
flowchart LR
    M["Message<br/>one sentence:<br/>the central contribution"] --> O["Outline<br/>figures first, then<br/>one line per paragraph"]
    O --> D["Draft<br/>fast, without editing"]
    D --> R1["Revise structure<br/>sections and paragraphs"]
    R1 --> R2["Revise sentences<br/>verbs, topic and<br/>stress positions, clutter"]
    R2 --> F["Feedback<br/>a reader who does<br/>not know the work"]
    F --> R1
```

## Core (L2)

### Sentences

**Put the action in the verb.** "An analysis of the expression was performed" hides the action in a noun (*analysis*) and leaves a weak verb (*was performed*); "we analyzed the expression" puts it back in the verb.[^gopen] Nouns ending in *-tion*, *-ment* or *-ance* attached to empty verbs (*perform*, *carry out*, *conduct*) are the usual suspects.

**Keep subject and verb together.** A long clause between them makes the reader hold the subject in memory.[^gopen]

**Old before new.** Start with what the reader already knows, end with what you want them to remember:[^gopen]

```text
 topic position (old, linking)          stress position (new, emphasized)
 |                                      |
 Of the 312 upregulated genes, most are annotated to the oxidative stress response.
 The oxidative stress response        may therefore be how the drug acts.
```

**Cut clutter.** Remove words that carry no information: "it was found that there was a significant upregulation of" becomes "expression increased". Clear, concise sentences are the first principle of the Stanford course.[^sciwrite]

### Paragraphs

One paragraph, one message. Use **context, content, conclusion**: the first sentence sets the question or links to the previous paragraph, the middle gives the evidence, the last sentence states what follows.[^mensh] A reader skimming only first and last sentences should still follow the argument. If a paragraph needs two conclusions, it is two paragraphs.

### Sections and the whole paper

Each IMRaD section answers one question ([[Scientific Paper]]): the introduction moves from what is known to the gap and the question; the results state findings in the order of the figures; the discussion interprets them, with their limits ([[Critical Appraisal]]). Focus the paper on a **single central contribution** and put it in the title: papers that defend several contributions at once are less convincing about each and less memorable.[^mensh] Write for readers who do not know your work.[^mensh]

### Figures

A figure, like a paragraph, carries one message, decided before it is drawn, for a given audience.[^rougier] Its legend states that message in the first sentence. Figure design itself is [[Data Visualization]].

## Data produced

Plain text with light markup (Markdown for READMEs and reports, LaTeX or a word processor for manuscripts), kept under [[Version Control]] so that every revision is recorded and reviewable. Useful numbers to track: words per section against the venue's limits, sentences longer than about 30 words, and the readability score below.

## Analysis

Revision is the analysis step. Read the draft three times, each time for one level: structure (does each section and paragraph have one job, in the right order?), then sentences (verbs, topic and stress positions), then clutter and typos. Feedback from a reader outside the project catches what the author can no longer see.[^mensh]

## Mathematical representation

The **Flesch Reading Ease** score estimates how easy an English text is from two averages:[^flesch]

$$\mathrm{FRE} = 206.835 - 1.015\,\frac{W}{S} - 84.6\,\frac{Y}{W},$$

where $W$ is the number of words, $S$ the number of sentences and $Y$ the number of syllables. Higher is easier, on a scale designed for 0 to 100.[^flesch] Each extra word per sentence costs 1.015 points; each extra 0.1 syllable per word costs 8.46 points. Nothing bounds the formula: a sentence of 74 words gets a negative score. It measures length, not clarity: it cannot see whether old information comes first or whether the verb carries the action.

> [!tip] In plain words
> Start from about 207 and lose points for long sentences, then for long words. With 15 words per sentence and 1.5 syllables per word, the score is about 65.

## Computational representation

A readability report with crude heuristics: syllables counted as vowel groups, passives as a form of *be* followed by a word ending in *-ed* or *-en*, nominalizations by suffix. All three are approximations, good enough to compare two versions of the same text, not to grade a text.

```python
import re

def count_syllables(word: str) -> int:
    """Approximate English syllables: groups of vowels, minus a silent final e (heuristic)."""
    w = word.lower()
    if not w.isalpha():
        return 1                      # numbers and tool names such as DESeq2: count as one
    groups = len(re.findall(r"[aeiouy]+", w))
    if w.endswith("e") and not w.endswith(("le", "ee")) and groups > 1:
        groups -= 1
    return max(groups, 1)

def text_stats(text: str) -> dict[str, float]:
    sentences = [s for s in re.split(r"(?<=[.!?])\s+", text.strip()) if s]
    words = re.findall(r"[A-Za-z0-9']+", text)
    syllables = sum(count_syllables(w) for w in words)
    wps = len(words) / len(sentences)
    spw = syllables / len(words)
    return {
        "sentences": len(sentences),
        "words": len(words),
        "words_per_sentence": round(wps, 1),
        "syllables_per_word": round(spw, 2),
        "flesch_reading_ease": round(206.835 - 1.015 * wps - 84.6 * spw, 1),
        "passives": len(re.findall(r"\b(?:is|are|was|were|be|been|being)\s+\w+(?:ed|en)\b", text)),
        "nominalizations": len(re.findall(r"\b\w{4,}(?:tion|ment|ance|ence)s?\b", text)),
    }

before = ("An analysis of the differential expression of genes between the treated and the "
          "untreated samples was performed by us using DESeq2, and it was found that there was a "
          "significant upregulation of 312 genes, the majority of which, after a careful examination "
          "of their annotation was carried out, were shown to be associated with the response to "
          "oxidative stress, which suggests that oxidative stress could be a mechanism of the action "
          "of the drug.")
after = ("We used DESeq2 to compare gene expression between treated and untreated samples. "
         "Treatment increased the expression of 312 genes. Most of these genes are annotated to the "
         "response to oxidative stress. The drug may therefore act, at least in part, through "
         "oxidative stress.")
for name, text in (("before", before), ("after", after)):
    print(name, text_stats(text))
```

Output:

```text
before {'sentences': 1, 'words': 74, 'words_per_sentence': 74.0, 'syllables_per_word': 1.72, 'flesch_reading_ease': -13.5, 'passives': 3, 'nominalizations': 3}
after {'sentences': 4, 'words': 43, 'words_per_sentence': 10.8, 'syllables_per_word': 1.65, 'flesch_reading_ease': 56.2, 'passives': 1, 'nominalizations': 1}
```

The revision barely changed word length (1.72 to 1.65 syllables): technical vocabulary stays. Almost all the gain comes from sentence length, and the passives and hidden verbs are gone.

## Worked example

> [!example] Revising a results paragraph (invented report)
> **Before** (one sentence, 74 words): the `before` text above.
>
> 1. **Find the actions.** *analysis*, *upregulation*, *examination*, *suggests*: the real verbs are *compare*, *increase*, *annotate*, *act*.
> 2. **Find the messages.** Three facts (method, 312 genes, oxidative stress annotation) and one interpretation: four sentences.
> 3. **Order old to new.** Each sentence starts with something already introduced (*treatment*, *these genes*, *the drug*) and ends on the new item (*312 genes*, *oxidative stress*).
> 4. **Calibrate.** "Suggests that oxidative stress could be a mechanism" becomes "may therefore act, at least in part, through": still hedged, because annotation enrichment is not proof of mechanism ([[Causality]]).
>
> **After**: the `after` text above. 43 words instead of 74, Flesch score from −13.5 to 56.2, and the conclusion now sits in the stress position of the last sentence.

## Limitations and biases

> [!warning] What the technique and its metrics miss
> - Readability formulas were calibrated on general English prose, not on scientific text, where long technical terms are unavoidable;[^flesch] a high score can hide a false or vague claim.
> - Style rules serve the reader, not the other way round: a rule that makes a sentence harder to follow should lose.
> - Clear writing makes weak results easier to see. That is a feature: a vague text that hides a weak result fails at review or, worse, later.

## Common misconceptions

> [!warning] "The passive voice is forbidden"
> What matters is where information lands. A passive is the right choice when it puts the old information in the topic position and the new in the stress position ("these genes were annotated by…" after a sentence about the genes); it is wrong when it hides who did what for no reason.[^gopen]

> [!warning] "Scientific style means long words and long sentences"
> Long sentences and hidden verbs make the reader work, not the science more serious. The Stanford course's first principle is clear, concise sentences.[^sciwrite]

> [!warning] "Write the paper in order, starting with the introduction"
> The order of reading is not the order of writing. Start from the central message (the contribution the title must state[^mensh]) and the figures, which fix what the results say; the introduction is easier once you know what it must lead to.

> [!warning] "Revising means proofreading"
> Proofreading fixes typos at the end. Revising changes structure first: moving, merging or deleting paragraphs, before polishing any sentence.

## History and variants

- **Gopen and Swan (1990)** derived sentence-level rules from reader expectations, in *American Scientist*.[^gopen]
- **Flesch (1948)** proposed the Reading Ease formula, still built into word processors.[^flesch]
- **Writing in the Sciences** (Stanford, Kristin Sainani) teaches the principles, the manuscript, publication and writing for other audiences.[^sciwrite]
- **Mensh and Kording (2017)** gave ten rules for structuring papers, from the whole paper down to the paragraph.[^mensh]
- Variants by genre: [[Review Article]], [[Grant Writing]], [[Science Communication]] for general readers, and code documentation, where the reader is the next user of the tool.

## Advanced (L3)

At L3 the unit grows from the paragraph to the manuscript. The central contribution, written as one sentence, decides the title, the last sentence of the abstract, the order of the figures and what goes to the supplement.[^mensh] Writing then becomes iterative with co-authors and reviewers: tracked revisions under version control, a response letter that quotes each reviewer comment and the change it caused ([[Peer Review]], [[Publication Process]]). The same reader-expectation logic applies to the specific aims of a proposal ([[Grant Writing]]).

## Exercises

> [!question] Exercise 1 (L2)
> Rewrite with the action in a verb and the new information at the end: "The identification of 18 novel splice junctions was achieved through the alignment of the reads to the reference genome."

> [!success]- Solution
> "Aligning the reads to the reference genome revealed 18 novel splice junctions." The action is now *revealed*, the known element (aligning reads) comes first and the news (18 novel junctions) lands in the stress position.[^gopen]

> [!question] Exercise 2 (L2)
> Cut the clutter: "It is important to note that, in order to perform the quality control of the reads, a total of three different tools were used by us."

> [!success]- Solution
> "We checked read quality with three tools." *It is important to note that*, *in order to*, *a total of* and *different* carry no information; *perform the quality control of* hides the verb *check*.

> [!question] Exercise 3 (L2)
> The sentences of a paragraph (invented) are shuffled: (a) "Our pipeline therefore filters reads with MAPQ below 20 before calling variants." (b) "Reads that map equally well to several locations receive a low mapping quality (MAPQ)." (c) "Variant callers count reads supporting each allele." (d) "Counting such reads would create false variants in repeats." Order them as context, content, conclusion.

> [!success]- Solution
> (c) context: what callers do. (b) and (d) content: the problem with multi-mapping reads and its consequence. (a) conclusion: the decision that follows ("therefore"). Each sentence starts with an element of the previous one (reads, MAPQ, such reads), so the chain of old-to-new is unbroken.[^mensh][^gopen]

> [!question] Exercise 4 (L3, Python)
> With `text_stats` from the code above, compute the words per sentence, syllables per word and Flesch score of this invented abstract: "Batch effects are systematic differences between groups of samples processed at different times. We show that they can mimic biological signal. Randomizing samples across batches removes this risk." Why is the score low although the sentences are short? Then compute how many points one extra word per sentence and 0.1 extra syllable per word cost.

> [!success]- Solution
> ```python
> abstract = ("Batch effects are systematic differences between groups of samples processed at "
>             "different times. We show that they can mimic biological signal. Randomizing samples "
>             "across batches removes this risk.")
> s = text_stats(abstract)
> print(s["words_per_sentence"], s["syllables_per_word"], s["flesch_reading_ease"])
> print(round(1.015 * 10, 2), round(84.6 * 0.1, 2))
> # 9.3 1.96 31.2
> # 10.15 8.46
> ```
>
> Sentences average 9.3 words, but words average almost 2 syllables (*systematic*, *differences*, *biological*, *randomizing*). The syllable term dominates: 0.1 extra syllable per word costs 8.46 points, like 8 extra words per sentence. For scientific text, compare versions with the score, never chase a target.[^flesch]

> [!question] Exercise 5 (L3)
> For one Lab project, write the central contribution in one sentence, derive a title from it, and list the figures in the order the results will present them.

> [!success]- Solution
> Example for a variant pipeline: contribution "A reproducible pipeline calls small variants from raw reads with documented filters and reaches the published concordance on a reference sample"; title "A reproducible small-variant pipeline from raw reads to annotated calls"; figures: workflow diagram, read quality, mapping statistics, concordance with the reference calls. If a figure does not serve the contribution, it goes to the supplement or out.[^mensh]

## Mastery checklist

- [ ] 1 Recognized: I can name the topic and stress positions and the context-content-conclusion structure.
- [ ] 2 Understood: I can explain why readers expect the action in the verb and the news at the end, and what a readability score does and does not measure.
- [ ] 3 Practiced: I can revise a paragraph at the three levels (structure, sentences, clutter) and show the before and after.
- [ ] 4 Applied: my Lab READMEs and the pipeline report state one central message, with one message per paragraph and per figure.
- [ ] 5 Explained: I can review a colleague's draft with specific, reader-based comments instead of "unclear".

## References

[^sciwrite]: [[Coursera Stanford - Writing in the Sciences]], module "Principles of good writing" (clear, concise sentences; the writing process).
[^gopen]: [[Gopen 1990 - The Science of Scientific Writing]], *American Scientist* 78(6):550-558: reader expectations, subject-verb proximity, action in the verb, topic and stress positions.
[^mensh]: [[Mensh 2017 - Ten Simple Rules for Structuring Papers]], *PLoS Computational Biology* 13(9):e1005619: single central contribution and title, readers who do not know the work, context-content-conclusion, section goals, feedback.
[^flesch]: [[Flesch 1948 - A New Readability Yardstick]], *Journal of Applied Psychology* 32(3):221-233: the Reading Ease formula.
[^rougier]: [[Rougier 2014 - Ten Simple Rules for Better Figures]], *PLoS Computational Biology* 10(9):e1003833, rule 1 (audience and message).
