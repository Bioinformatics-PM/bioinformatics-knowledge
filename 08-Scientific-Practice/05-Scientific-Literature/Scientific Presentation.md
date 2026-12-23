---
aliases:
  - Scientific Talk
  - Oral Presentation
  - Poster Presentation
  - Conference Poster
  - Présentation scientifique
tags:
  - type/concept
  - domain/scientific-practice
  - level/L2
mastery: 0
prerequisites:
  - "[[Scientific Paper]]"
  - "[[Scientific Writing]]"
  - "[[Data Visualization]]"
related:
  - "[[Science Communication]]"
  - "[[Reading a Scientific Paper]]"
  - "[[Peer Review]]"
  - "[[Heatmap]]"
projects: []
sources:
  - "[[Bourne 2007 - Ten Simple Rules for Making Good Oral Presentations]]"
  - "[[Erren 2007 - Ten Simple Rules for a Good Poster Presentation]]"
  - "[[Rougier 2014 - Ten Simple Rules for Better Figures]]"
---

# Scientific Presentation

> [!abstract]
> A talk or a poster is not a paper read aloud or pinned on a wall: it carries one message to a given audience, in a few points they will remember, with figures redrawn to be read from the back of the room.

## Definition

A **scientific presentation** communicates a piece of research to an audience in real time: an **oral presentation** (a talk with slides, from a five-minute flash talk to an hour-long seminar) or a **poster** (a single large sheet presented in a session where visitors walk by). Both are built around the audience and one purpose: who is listening, what they already know, and what they should take away.[^bourne][^erren]

## Why it matters

- Lab meetings, journal clubs, thesis defenses, conference talks and poster sessions are where results are first discussed, challenged and remembered.
- Bioinformatics results are figure-heavy (heatmaps, genome tracks, networks): a [[Heatmap]] with 200 gene names that works in a PDF is unreadable on a projector.
- Explaining a pipeline in ten minutes forces you to know which step matters, which is also a test of your understanding.

## Core (L2)

### One message, three points

Start from the audience: their background, their knowledge of the material and what they hope to get from the talk.[^bourne] Then say less: the common mistake of inexperienced presenters is to say too much, and a listener asked a week later should be able to recall three points.[^bourne] Write those three points before opening the slide software; every slide either supports one of them or goes.

### The talk

```mermaid
flowchart LR
    Q["Question<br/>why it matters<br/>to this audience"] --> P1["Point 1<br/>one figure"]
    P1 --> P2["Point 2<br/>one figure"]
    P2 --> P3["Point 3<br/>one figure"]
    P3 --> T["Take-home<br/>the three points again,<br/>limits, thanks"]
```

- **One slide, one message.** Write the message as the slide title ("Batch, not treatment, separates the samples"), not a topic ("PCA results").
- **Show, then say.** Each figure is introduced by what its axes are, then by what to look at.
- **Methods in proportion.** For a biology audience, one diagram of the pipeline; for a methods audience, the step that is new.

### The poster

Erren and Bourne's rules start with the purpose: the poster answers the question the study poses, clearly and concisely.[^erren] Visitors walk past hundreds of posters, so the work must sell itself in about ten seconds, which makes the title critical.[^erren] Paper-writing rules still apply: distill the work without losing the message or the logical flow.[^erren] Layout and format are critical, the content must stay concise, and the impact continues after the session: a sign-up sheet lets you follow up with visitors, who will remember you more than your poster.[^erren]

| Zone | Content | Read from |
|---|---|---|
| Title band | the message as a sentence, authors | 5 m and more |
| Central figure | the one result that proves the message | 2-3 m |
| Side columns | question, methods diagram, two supporting figures, conclusion | 1-2 m |
| Bottom | references, data and code links, QR code, contact | 1 m |

### From a paper figure to a slide

A figure is designed for an audience and a message, identified early; a figure for a broad audience must convey everything relevant without the author's help.[^rougier] A paper figure was designed for a reader holding the page close, with time to read the legend; a slide is seen for a minute, in a large room from up to 15 m away. Redraw it: keep the panel that carries the message, enlarge every label, remove what the talk does not mention, and keep colors readable by color-blind viewers ([[Data Visualization]]).

### Readable from a distance

![[legibility-viewing-distance.svg]]

Legibility depends on the angle a letter subtends at the eye, not on its size alone. Text twice as far away must be twice as tall to look the same (Mathematical representation).

## Mathematical representation

A letter of height $h$ seen from distance $d$ subtends the angle

$$\theta = 2 \arctan\frac{h}{2d} \approx \frac{h}{d} \quad (h \ll d,\ \theta \text{ in radians}).$$

> [!tip] In plain words
> What counts for the eye is size compared with distance: a letter twice as tall seen from twice as far looks the same size. A 5 mm letter seen from 1 m covers 0.005 radian, about 0.3 degree.

Take as reference a text you read comfortably on a printed page: letter height $h_0$ at distance $d_0$. The same comfort at distance $d$ requires $h/d \ge h_0/d_0$, that is

$$h \ge h_0\,\frac{d}{d_0}.$$

> [!tip] In plain words
> Letters must grow in proportion to the distance. If 2 mm letters are comfortable at 40 cm, a poster read from 2 m, five times farther, needs letters of at least 10 mm.

**Projected slides.** If the slide is projected $H$ meters high and the back row sits at $D$ meters, a letter occupying a fraction $f$ of the slide height has physical height $fH$, so the condition becomes

$$f \ge \frac{h_0}{d_0}\,\frac{D}{H}.$$

> [!tip] In plain words
> This gives the smallest share of the slide height that a letter may take. With 2 mm letters comfortable at 40 cm, an image 2 m high and a back row at 12 m, letters must fill at least 3 % of the height.

The slide's size in pixels does not appear: only the fraction of its height counts. A laptop preview (screen height $H_\ell$ at distance $D_\ell$) looks larger than in the room by the factor $(H_\ell / D_\ell) / (H / D)$.

## Computational representation

The reference text (2 mm letters at 40 cm) is an assumption for the example: measure your own on a printout.

```python
import math

# Reference: text you read comfortably on a printed page (measure your own printout)
H0_MM, D0_M = 2.0, 0.4          # letter height 2 mm at 40 cm (an assumption, not a norm)

def min_letter_height_mm(distance_m: float) -> float:
    """Smallest letter height subtending the same angle as the reference text."""
    return H0_MM * distance_m / D0_M

def min_slide_fraction(screen_height_m: float, back_row_m: float) -> float:
    """Smallest letter height, as a fraction of the projected slide height, for the back row."""
    return (H0_MM / 1000 / D0_M) * back_row_m / screen_height_m

def angle_arcmin(height_m: float, distance_m: float) -> float:
    return math.degrees(2 * math.atan(height_m / (2 * distance_m))) * 60

print(f"reference angle: {angle_arcmin(H0_MM / 1000, D0_M):.1f} arcmin")
for element, d in [("poster body text", 2), ("poster title", 5)]:
    print(f"{element:<17} read at {d} m: letters >= {min_letter_height_mm(d):.0f} mm")

f = min_slide_fraction(screen_height_m=2.0, back_row_m=15)
print(f"slide, 2 m screen, back row 15 m: letters >= {f:.2%} of slide height "
      f"= {f * 1080:.0f} px on a 1080 px slide")

# Previewing on a laptop: screen 0.2 m high at 0.6 m, versus a 2 m screen seen from 15 m
print(f"laptop preview looks {(0.2 / 0.6) / (2.0 / 15):.1f} times larger than the back row sees it")
```

Output:

```text
reference angle: 17.2 arcmin
poster body text  read at 2 m: letters >= 10 mm
poster title      read at 5 m: letters >= 25 mm
slide, 2 m screen, back row 15 m: letters >= 3.75% of slide height = 40 px on a 1080 px slide
laptop preview looks 2.5 times larger than the back row sees it
```

## Worked example

> [!example] Turning a paper figure into a slide (invented)
> A paper figure has six panels: a PCA, a volcano plot, a heatmap of 80 genes, two boxplots and a pathway bar chart, with 8-point labels on an A4 page. The talk's second point is "the drug response is driven by oxidative stress genes", in a room with a 2 m screen and a back row at 15 m.
>
> 1. **Message.** Only the heatmap and the pathway chart support point 2. The PCA belongs to point 1 (quality control); the rest goes to backup slides.
> 2. **Legibility.** Letters must reach 3.75 % of the slide height, about 40 px of 1080 (code above). 80 gene names cannot: show the 10 top genes, or the heatmap without names and a label on the cluster.
> 3. **Title.** "Oxidative stress genes rise first after treatment" instead of "Figure 3".
> 4. **Check.** Look at the slide on a laptop from 1.5 m, not 0.6 m: the laptop preview flatters the slide 2.5 times.

## Common misconceptions

> [!warning] "More results show more work"
> Saying too much is the classic mistake; listeners keep about three points.[^bourne] The unused results are still in the paper and in the backup slides.

> [!warning] "My poster was accepted, so the work has been validated"
> Acceptance of a poster is not an endorsement of the work.[^erren] Accepting an abstract is not [[Peer Review]] of the full study.

> [!warning] "If it is readable on my screen, it is readable in the room"
> A laptop at 60 cm shows the slide much larger, in angle, than a projector shows it to the back row (2.5 times in the example). Check at the right angle, not on your desk.

> [!warning] "The paper figure can be pasted on the slide"
> The audience, the medium and the reading time changed, so the figure must change: redraw it for the message of that slide.[^rougier]

## Exercises

> [!question] Exercise 1 (L2)
> With a reference of 2 mm letters read at 40 cm, compute the minimum letter height for poster body text read at 1.5 m and for a section heading read at 3 m.

> [!success]- Solution
> $h = h_0\,d/d_0$: body $2 \times 1.5/0.4 = 7.5$ mm; heading $2 \times 3/0.4 = 15$ mm. The ratio $d/d_0$ does all the work: the same formula gives any element from its reading distance.

> [!question] Exercise 2 (L2)
> Rewrite these slide titles as messages, for an invented RNA-seq study: "Mapping statistics", "Differential expression", "Enrichment analysis".

> [!success]- Solution
> "95 % of reads map, evenly across samples"; "Treatment changes 312 genes, mostly upward"; "Upregulated genes are enriched in oxidative stress response". Each title can be checked against its figure, and the three together tell the story without the speaker.

> [!question] Exercise 3 (L2)
> Write a poster title and one-sentence message that pass the ten-second test, for an invented study comparing two variant callers on the same reference sample.

> [!success]- Solution
> Title: "Caller B finds 8 % more true indels than caller A, at the same precision". Message: "On a benchmark sample with known variants, B's gain is concentrated in homopolymers, where A loses sensitivity." The title states the result, not the topic, so a passer-by learns it without stopping.[^erren]

> [!question] Exercise 4 (L2, Python)
> With `min_slide_fraction` from the code above, check which elements of this invented slide (1080 px high) are readable from the back row of a room with a 2 m screen and a 15 m back row: title 60 px, axis labels 28 px, tick labels 18 px, legend 22 px.

> [!success]- Solution
> ```python
> slide_elements = {"title": 60, "axis labels": 28, "tick labels": 18, "legend": 22}   # px, invented
> needed_px = min_slide_fraction(2.0, 15) * 1080
> print({name: ("ok" if px >= needed_px else "too small") for name, px in slide_elements.items()})
> # {'title': 'ok', 'axis labels': 'too small', 'tick labels': 'too small', 'legend': 'too small'}
> ```
>
> Only the title passes the 40 px threshold. Typical plotting defaults, made for print, are far too small on a projector: set the font sizes explicitly when exporting figures for slides ([[Data Visualization]]).

> [!question] Exercise 5 (L2)
> You present the same variant-calling pipeline to your bioinformatics group and to a clinical genetics team. Write the three points for each audience.

> [!success]- Solution
> Bioinformatics group: (1) which step is new (for example the filtering model); (2) its accuracy against the benchmark; (3) its runtime and limits. Clinical team: (1) which variants it reliably finds and which it misses; (2) how often a reported variant is wrong; (3) what they must still confirm by another method. Same work, different questions: the talk starts from the audience.[^bourne]

## Mastery checklist

- [ ] 1 Recognized: I can state the core rules of a talk (audience, less is more, three points) and of a poster (purpose, ten seconds, title).
- [ ] 2 Understood: I can explain why legibility depends on angle and derive the letter height for a viewing distance.
- [ ] 3 Practiced: I can turn a multi-panel paper figure into a one-message slide that passes the back-row check.
- [ ] 4 Applied: I have presented a Lab project in a ten-minute talk or a poster built from its three points.
- [ ] 5 Explained: I can coach a classmate on their slides with specific, audience-based feedback.

## References

[^bourne]: [[Bourne 2007 - Ten Simple Rules for Making Good Oral Presentations]], *PLoS Computational Biology* 3(4):e77, rules 1 "Talk to the audience" and 2 "Less is more".
[^erren]: [[Erren 2007 - Ten Simple Rules for a Good Poster Presentation]], *PLoS Computational Biology* 3(5):e102, rules 1-5, 7, 8 and 10.
[^rougier]: [[Rougier 2014 - Ten Simple Rules for Better Figures]], *PLoS Computational Biology* 10(9):e1003833, rule 1 "Know your audience".
