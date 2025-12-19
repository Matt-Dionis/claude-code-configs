# Content Analysis

**This is Step 0. Do not skip this step.**

Before writing any code, analyze the content to understand what you are staging.

---

## 1. Identify the Statement-Word

Every page has ONE word or ONE short phrase that becomes the visual center.

**Ask yourself:**
- What is the emotional core message?
- What word would someone remember after 3 seconds?
- What is the metaphor, promise, or provocation?

**Examples:**

| Content | Statement-Word | Why |
|---------|----------------|-----|
| "We help brands discover their buried identity" | BURIED | Metaphor, emotional, visually translatable |
| "Design & Code are only Tools of Expression" | Expression | The actual message |
| "Helping future-focused businesses stand out" | STAND OUT | The promise |
| "We design independent brands" | independent | The differentiator |
| "From strategy to launch" | → | The journey (use arrow as visual) |

**This word becomes:**
- 15–20vw font-size
- Viewport-filling
- An architectural element, not just text

---

## 2. Find the Narrative Arc

If the content has a sequence, it must be visually experienceable.

**Look for:**
- Process steps (Discovery → Strategy → Design → Launch)
- Transformation (Before → After)
- Journey metaphors (Buried → Excavated)
- Timeline (Past → Present → Future)

**Visual translation:**

| Narrative Type | Visual Treatment |
|----------------|------------------|
| Process steps | Numbered sections, each with own color |
| Transformation | Color shift from dark to light (or vice versa) |
| Journey | Horizontal scroll or vertical descent |
| Timeline | Left-to-right flow, year markers |

**Example: "Buried → Obscured → Flooded → Excavated"**
```
Buried = Black/Dark brown (underground)
Obscured = Gray/Fog (unclear)
Flooded = Deep blue (submerged)
Excavated = White/Gold (brought to light)

Each phase = full-viewport section
Transitions = hard cuts, no gradients
Final phase = brightest, most open
```

---

## 3. Narrativ → Effekt-Ableitung (Konzeptionelle Animation)

**Animationen werden nicht aus einem Katalog gepickt. Sie werden aus dem Narrativ abgeleitet.**

Das Narrativ / die Metapher gibt vor, WIE sich Dinge bewegen, erscheinen und transformieren.

### Das Prinzip

```
Narrativ / Metapher
       ↓
Visuelles Konzept (Was bedeutet das visuell?)
       ↓
Konkrete Effekte (Wie setze ich das technisch um?)
```

### Beispiel: BrandKernel (Brand Archaeology)

```
Narrativ: Brand Archaeology
├── Metaphern: Ausgrabung, Schichten, Artefakte, Code, Buried → Excavated
│
├── Was bedeutet das visuell?
│   ├── Typografie: Code wird "geschrieben" (Typewriter)
│   ├── Bilder: Werden von unten "freigelegt"
│   ├── Page-Load: Terminal bootet hoch
│   ├── Farben: Dunkel → Hell (Tiefe → Oberfläche)
│   ├── Sections: Schichten die sich "abheben"
│   └── Texte: Artefakte die "entdeckt" werden
│
└── Konkrete Effekte:
    ├── Text-Reveal: char-by-char mit Cursor-Blink
    ├── Image-Load: clip-path von unten nach oben
    ├── Page-Loader: Grüner Text auf Schwarz → Fade to white
    ├── Scroll: Parallax-Schichten mit Tiefenwirkung
    └── Headlines: "Ausgraben" aus dem Viewport-Rand
```

### Beispiel: Architektur-Studio

```
Narrativ: Räume schaffen, Strukturen bauen
├── Metaphern: Konstruktion, Linien, Präzision, Materialität
│
├── Was bedeutet das visuell?
│   ├── Typografie: Präzise, geometrisch, technisch
│   ├── Layout: Klare Linien, Blueprint-Ästhetik
│   ├── Animationen: Linien die sich "zeichnen"
│   ├── Bilder: Architektonische Rahmung, harte Kanten
│   └── Übergänge: Strukturiert, nicht organisch
│
└── Konkrete Effekte:
    ├── Text-Reveal: Horizontale Linie → Text erscheint
    ├── Image-Load: Wipe von links nach rechts (wie Bauplan)
    ├── Page-Loader: Linien zeichnen ein Raster
    ├── Hover: Präzise, schnelle Reaktion
    └── Scroll: Reveal mit harten Kanten, kein Blur
```

### Beispiel: Naturkosmetik-Brand

```
Narrativ: Natürlichkeit, Wachstum, Reinheit
├── Metaphern: Pflanzen, Wasser, Erde, Organisch
│
├── Was bedeutet das visuell?
│   ├── Typografie: Weich, organische Formen
│   ├── Farben: Erdtöne, Grün, warmes Weiß
│   ├── Animationen: Fließend, langsam, organisch
│   ├── Bilder: Soft, natürliches Licht, Unschärfe
│   └── Formen: Rund, keine harten Kanten
│
└── Konkrete Effekte:
    ├── Text-Reveal: Sanftes Fade, wie Nebel der sich lichtet
    ├── Image-Load: Blur-up (organisch, nicht technisch)
    ├── Page-Loader: Wachsende Form / Blüte
    ├── Hover: Langsam, weiche Ease-Kurven
    └── Scroll: Parallax mit Tiefe wie in der Natur
```

### Die Fragen

Für jedes Projekt fragen:

1. **Was ist die zentrale Metapher?**
   - Ausgrabung? Konstruktion? Wachstum? Reise? Transformation?

2. **Was bedeutet das für Bewegung?**
   - Schnell/langsam? Organisch/mechanisch? Sanft/abrupt?

3. **Woher kommen Elemente?**
   - Von unten (vergraben)? Von der Seite (Reise)? Aus dem Nichts (Erschaffung)?

4. **Wie transformieren sich Dinge?**
   - Scharf/weich? Sofort/graduell? Linear/exponentiell?

5. **Was wäre FALSCH für dieses Narrativ?**
   - BrandKernel mit Blur-Fades? → Nein, zu weich für "Code"
   - Naturkosmetik mit Typewriter? → Nein, zu technisch

### Output für Animation Concept

```
NARRATIV: [Zentrale Metapher]
BEWEGUNGS-CHARAKTER: [organisch/mechanisch/präzise/fließend]

EFFEKT-ABLEITUNG:
- Page-Load: [Effekt] weil [Begründung aus Narrativ]
- Text-Reveal: [Effekt] weil [Begründung aus Narrativ]
- Image-Load: [Effekt] weil [Begründung aus Narrativ]
- Scroll-Verhalten: [Effekt] weil [Begründung aus Narrativ]
- Hover/Interaction: [Effekt] weil [Begründung aus Narrativ]

ANTI-EFFEKTE (was passt NICHT):
- [Effekt] weil [widerspricht Narrativ]
```

---

## 4. Mark Loud/Quiet Moments

Go through the content and mark:

**LOUD** (big type, lots of whitespace):
- Main headline/claim
- Section transitions
- Key statements
- The Statement-Word

**quiet** (small type, dense layout):
- Explanatory paragraphs
- Service lists
- Project details
- Meta information

**PAUSE** (visual break):
- Between major sections
- Before the finale
- After dense information

---

## 5. Identify Visual Opportunities

| Content Pattern | Visual Opportunity |
|-----------------|-------------------|
| A single powerful word | 15–20vw, viewport-filling |
| A numbered list (3-5 items) | Large colored numbers (01, 02, 03) |
| Before/After or Old/New | ~~strikethrough~~ → new |
| Categories or types | Color coding |
| Quote or testimonial | Huge quotation marks, indented |
| Statistics or numbers | Oversized, monospace |
| Location/time | Coordinates format, small caps |

---

## 6. Output Format

After analysis, document:

```
STATEMENT-WORD: [word]
NARRATIVE: [none / linear / transformation / journey]
COLOR LOGIC: [if narrative suggests color progression]

ANIMATION CONCEPT:
- Metapher: [zentrale Metapher]
- Bewegungs-Charakter: [organisch/mechanisch/präzise/fließend]
- Page-Load: [Effekt] ← [Begründung]
- Text-Reveal: [Effekt] ← [Begründung]
- Image-Load: [Effekt] ← [Begründung]
- Anti-Effekte: [was passt NICHT und warum]

SECTION PLAN:
1. [LOUD/quiet/PAUSE] - [content] - [visual treatment]
2. ...

VISUAL OPPORTUNITIES:
- [content element] → [treatment]
```

This analysis drives all subsequent design decisions.
