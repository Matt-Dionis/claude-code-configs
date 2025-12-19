# Rhythm & Staging

---

## Section Rhythm Types

**Vier Grundtypen für Section-Rhythm:**

### BREATHING Sections
```
40–60% whitespace
1-2 Elemente, Statement
Statement-sized typography (6-10rem)
Wenig UI-Elemente

Verwendung: Hero, Transitions, Key Statements, Finale
Gefühl: Ruhe, Wichtigkeit, Raum zum Atmen
```

### LOUD Sections
```
Ein dominantes Element
Edge-to-edge Farbflächen möglich
Übergroße Typografie (8-10rem+)
Keine Ablenkung

Verwendung: Kernaussagen, Wendepunkte, Unterbrechungen
Gefühl: Aufmerksamkeit, Unterbrechung, Statement
```

### DENSE Sections
```
10–20% whitespace
Grids, Listen, viele Elemente
Body-Typografie
Funktionaler Content

Verwendung: Features, Prozesse, Details, Information
Gefühl: Substanz, Information, Tiefe
```

### SPLIT Sections
```
Zwei Hälften (50/50 oder 30/70 oder 60/40)
Vergleich oder Kontrast
Oft mit vertikaler Trennlinie
Zwei Welten nebeneinander

Verwendung: Vorher/Nachher, PDF/JSON, Alt/Neu
Gefühl: Gegenüberstellung, Entscheidung, Kontrast
```

---

## Section Rhythm Map (Planungstool)

**Erstelle VOR dem Coden eine Rhythm Map:**

```
| # | Name        | Rhythm    | Background | Warum?                    |
|---|-------------|-----------|------------|---------------------------|
| 1 | Hero        | BREATHING | White      | Erster Eindruck, Raum     |
| 2 | Problem     | LOUD      | Black      | Unterbrechung, Aufmerksamkeit |
| 3 | Details     | DENSE     | White      | Information               |
| 4 | Comparison  | SPLIT     | White      | Gegenüberstellung         |
| 5 | Outcome     | BREATHING | Orange     | Belohnung, Pause          |
| 6 | Features    | DENSE     | White      | Details                   |
| 7 | CTA         | LOUD      | Black      | Finale, Aktion            |
```

---

## The Variation Rule

**Nie mehr als 2x derselbe Rhythm hintereinander!**

```
❌ FALSCH:
BREATHING → BREATHING → BREATHING → DENSE
(zu monoton, keine Spannung)

✓ RICHTIG:
BREATHING → LOUD → DENSE → SPLIT → BREATHING → DENSE → LOUD
(Variation, Rhythmus, Dramaturgie)
```

**Zusätzlich: Jede Section MUSS sich von der vorherigen durch mindestens 2 von 3 Eigenschaften unterscheiden:**

1. **Density:** Breathing ↔ Dense
2. **Color:** Light ↔ Dark ↔ Colored
3. **Type Scale:** Huge (statement) ↔ Normal (content)

---

## Example Sequences

**Portfolio Site:**
```
1. Hero: BREATHING + LIGHT + HUGE
2. Intro: BREATHING + LIGHT + NORMAL
3. Projects: DENSE + DARK + NORMAL
4. Statement: BREATHING + COLORED + HUGE
5. Services: DENSE + LIGHT + NORMAL
6. Footer: BREATHING + DARK + HUGE
```

**Methodology Landing Page (Buried → Excavated):**
```
1. Hero: BREATHING + DARK + HUGE ("BURIED")
2. Explain: DENSE + DARK + NORMAL
3. Phase 2: BREATHING + GRAY + HUGE ("OBSCURED")
4. Explain: DENSE + GRAY + NORMAL
5. Phase 3: BREATHING + BLUE + HUGE ("FLOODED")
6. Explain: DENSE + BLUE + NORMAL
7. Finale: BREATHING + LIGHT + HUGE ("EXCAVATED")
```

**Agency Site:**
```
1. Hero: BREATHING + LIGHT + HUGE (statement)
2. Work: DENSE + LIGHT + NORMAL (project grid)
3. Philosophy: BREATHING + DARK + HUGE (quote)
4. Services: DENSE + DARK + NORMAL (list)
5. Team: DENSE + COLORED + NORMAL (grid)
6. Contact: BREATHING + LIGHT + HUGE (CTA)
```

---

## Statement Sections

**Every page needs at least 1–2 statement sections.**

Recognizable by:
- Only 1 sentence or 1 word
- Huge typography (8–20vw)
- 50%+ whitespace
- Own color world (optional)
- Full viewport height (optional)

**These create rhythm peaks. Without them, the page feels monotonous.**

---

## Transition Techniques

**Between sections:**

1. **Hard color cut** (primary): Background color changes instantly, no transition
2. **Whitespace gap**: Large vertical space (100–200px)
3. **Full-bleed image**: Image spans viewport as divider
4. **Horizontal line**: Thin line across full width

### Dark/Light Alternation

Alternating dark and light sections creates automatic rhythm:

```
Section 1: Dark background
Section 2: Light background (hard cut)
Section 3: Dark background (hard cut)
Section 4: Light background
```

**No gradients. No fades. Hard cuts.**

The abrupt change signals: "New topic. New energy."

**Avoid:**
- Gradient fades between sections
- Diagonal slices (dated)
- Wave shapes (overused)
- Soft blending

---

## Scroll Rhythm

**Alternate content reveals:**

```
Odd sections: Content enters from left
Even sections: Content enters from right

Or:

Odd sections: Fade up
Even sections: Fade from side
```

Consistent scroll animation pattern creates professional feel.

---

## Rhythm Checklist

```
□ No two adjacent sections have same density
□ At least 1–2 statement sections per page
□ Color changes between major sections
□ Type scale varies (not all same size)
□ Hero is BREATHING, not DENSE
□ Finale has visual weight (not just fading out)
```
