# Color Strategy

**Choose ONE strategy. Apply it everywhere.**

---

## Farbe als Mut

**Siehe auch: Design Foundations → Mut und Kontraste**

```
Mutige Farbentscheidungen:
- 100% Vollflächenfarbe, Viewport-füllend
- Satte, entschiedene Töne
- Große farbige Flächen = vibrant, aktivierend
- Schwarz statt Dunkelgrau
- Edge to edge, ohne Rand

Weiche Farbentscheidungen:
- Pastell mit niedriger Opacity
- Kleine farbige Akzente
- Vorsichtige Farbandeutungen
- Grau statt Schwarz
- Farbflächen mit Abstand zum Rand

Wichtig: Weich kann richtig sein!
→ Aber dann bewusst gewählt, aus der Brand abgeleitet
→ Nicht als Angst-Default

Frage: Ist diese Farbentscheidung mutig oder vorsichtig?
       Passt das zur Haltung der Brand?
```

### ⚠️ Vollflächenfarben: Edge to Edge bedeutet EDGE TO EDGE

```
❌ FALSCH (Training-Default):
.section-orange {
  background: #FF5A21;
  padding: 64px;
  max-width: 1400px;
  margin: 0 auto;
}
→ Orange Kasten mit weißem Rand drumherum
→ Das ist NICHT edge to edge

✓ RICHTIG:
.section-orange {
  background: #FF5A21;
  width: 100vw;
  margin-left: calc(-50vw + 50%);  /* Falls in Container */
}
.section-orange .content {
  padding: 64px;
  max-width: 1400px;
  margin: 0 auto;
}
→ Farbfläche ist wirklich edge to edge
→ Content INNERHALB hat Padding

Visuell der Unterschied:

❌ FALSCH:
┌──────────────────────────────────────┐
│  ┌────────────────────────────────┐  │
│  │         ORANGE                 │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘

✓ RICHTIG:
┌──────────────────────────────────────┐
│              ORANGE                  │
│    [Content mit eigenem Padding]     │
└──────────────────────────────────────┘
```

---

## ⚠️ GRUNDREGEL: Farbstrategie aus Brand-Kern ableiten

**Farben werden EINMAL übergeordnet festgelegt. Nicht pro Element.**

Minimalistisch ≠ schwarz-weiß. Minimalistisch = jedes Element hat einen kommunikativen Grund.

### Der Prozess

```
1. Brand-Kern identifizieren → Was steht die Brand für?
2. Farbstrategie ableiten   → Was bedeutet das für Farben?
3. Palette festlegen        → Background, Text, Akzent
4. Konsequent anwenden      → Überall durchziehen
```

### Strategische Farbeinsätze (alle legitim, wenn aus Strategie abgeleitet)

| Einsatz | Wann sinnvoll |
|---------|---------------|
| **Farbige Headline** | Wenn Brand für Energie/Mut steht |
| **Farbiger Section-Background** | Strategy B bewusst gewählt |
| **Page-Load Farbfläche** | Brand-Moment, Wiedererkennung |
| **Farbiger CTA-Button** | Immer – muss auffallen |
| **Farbverlauf durch Sections** | Wenn Narrative Transformation zeigt |
| **Nur schwarz-weiß** | Wenn Brand für Klarheit/Reduktion steht |

### Die Frage ist nicht: "Darf ich Farbe verwenden?"

Die Frage ist: **"Was ist der Kern der Brand? Welche Farben leiten sich daraus ab?"**

### Farbstrategie wird ÜBERGEORDNET festgelegt

```
SCHRITT 1: Brand-Kern identifizieren
→ BrandKernel = Klarheit

SCHRITT 2: Farbstrategie ableiten
→ Klarheit = Weiß. Reduktion. Keine Ablenkung.

SCHRITT 3: Konsequent anwenden
→ Background: Weiß
→ Text: Schwarz
→ Akzent: Ein Farbton für CTAs (damit sie auffallen)
→ Fertig.
```

### Richtige vs. Falsche Denkweise

```
✗ FALSCH (pseudo-tief, Element für Element):
"Der Hero ist dunkelblau weil buried..."
"Die Headline ist gold weil Artefakt..."
"Section 3 ist anders weil Wendepunkt..."
→ Das ist nachträgliche Rationalisierung, kein System

✓ RICHTIG (übergeordnet, aus Brand-Kern):
"BrandKernel steht für Klarheit."
"Klarheit = Weiß, Reduktion, Fokus."
"Also: Weiße Backgrounds, schwarze Typo, ein Akzent."
→ Das ist eine Strategie, die sich durchzieht
```

### Beispiele für übergeordnete Ableitung

| Brand-Kern | Farb-Ableitung | Anwendung |
|------------|----------------|-----------|
| **Klarheit** (SaaS) | Weiß, reduziert | Weiß + Schwarz + 1 Akzent |
| **Premium** (Luxury) | Dunkel, Gold-Akzente | Schwarz + Gold |
| **Energie** (Sport) | Kontrast, Signal | Schwarz + Neon |
| **Vertrauen** (Finance) | Blau, seriös | Weiß + Dunkelblau |
| **Natur** (Organic) | Erdtöne, gedämpft | Beige + Grün (muted) |

### Der Test

```
FRAGE: "Warum ist der Background weiß?"

✗ Falsch: "Weil diese Section Reinheit symbolisiert"
✓ Richtig: "Weil die Brand für Klarheit steht, und Klarheit = Weiß"

FRAGE: "Warum ist der CTA orange?"

✗ Falsch: "Weil Orange Energie und Handlung symbolisiert"
✓ Richtig: "Weil er auffallen muss, und Orange kontrastiert mit Weiß"
```

### Im _design-decisions.md dokumentieren

```markdown
## Color Strategy

Brand-Kern: Klarheit
Ableitung: Klarheit = Reduktion, Fokus, keine Ablenkung

Palette:
- Background: #FFFFFF (weiß) ← Klarheit
- Text: #1A1A1A (schwarz) ← Lesbarkeit, Kontrast
- Akzent: #0066FF (blau) ← CTA-Sichtbarkeit

Keine weiteren Farben. Fertig.
```

---

## Was "Minimalistisch" WIRKLICH bedeutet

**Minimalistisch ≠ schwarz-weiß, leer, langweilig.**

**Minimalistisch = reduziert, aber jedes Element hat einen Grund.**

| ❌ Falsches Verständnis | ✓ Richtiges Verständnis |
|------------------------|-------------------------|
| Nur schwarz und weiß | Farben mit kommunikativer Begründung |
| Keine visuellen Elemente | Jedes Element unterstützt die Kommunikation |
| Leer und steril | Weißraum als aktives Gestaltungsmittel |
| Langweilig und "safe" | Mutig, aber fokussiert |
| Wenig = besser | Das Richtige = besser |

### Das Prinzip

```
Nicht: "Wie wenig kann ich verwenden?"
Sondern: "Was brauche ich, um die Botschaft optimal zu vermitteln?"

Das kann sein:
- Eine einzige Farbe, perfekt eingesetzt
- Fünf Farben, alle mit Bedeutung
- Volle Farbflächen als dramaturgisches Mittel
- Schwarz-weiß weil es zum Inhalt passt

Alles ist erlaubt, wenn es begründet ist.
```

### Reduktion bedeutet:

1. **Konzeptionelle Ableitung** – Jedes Element folgt aus dem Inhalt
2. **Kommunikative Funktion** – Jedes Element hilft dem User
3. **Keine Dekoration ohne Grund** – Aber Dekoration MIT Grund ist ok
4. **Fokus** – Der User weiß, was wichtig ist

---

## Default-Empfehlung: Starte mit Weiß

**Im Zweifel: Starte mit weißem Background. Dann füge Farbe hinzu wo sie kommuniziert.**

Farbe ist Akzent, nicht automatisch Fläche. Bevor du einen farbigen Background wählst, frage:
- Was kommuniziert diese Farbe hier?
- Unterstützt sie die Botschaft?
- Oder ist es Dekoration ohne Grund?

```
Ausgangspunkt:
- Background: Weiß (#FFFFFF, #FAFAFA, #F5F5F5)
- Text: Schwarz (#000000, #1A1A1A)
- Dann: Farbe gezielt hinzufügen wo sie kommuniziert

Farbiger Background wenn:
- Er etwas kommuniziert (Stimmung, Phase, Wendepunkt)
- Strategy B (Monochromatic Sections) bewusst gewählt
- Die Dramaturgie es erfordert
```

---

## Strategy A: Radical Colorlessness (Default)

**Palette:** Black, White, Grays only.

**When color appears:** As singular accent with maximum impact.

**Accent options:** Lime (#B4FF00), Electric Blue, Signal Red, Coral

**Application:**
- 95% of page: Only black, white, gray
- 5%: One color accent
- Accent ONLY for: CTAs, active states, one highlight element

**Critical rule:** The accent is functional, not decorative.

```
Accent appears on:
✓ Primary CTA button
✓ Active/hover states
✓ Current navigation item
✓ One key highlight per section (if needed)

Accent does NOT appear on:
✗ Decorative elements
✗ Borders or dividers
✗ Background areas
✗ Multiple elements competing for attention
```

**Signals:** Seriousness, reduction, confidence in the work itself.

---

## Strategy B: Monochromatic Sections

**Bewusste Entscheidung: Jede Section bekommt eigene Farbwelt.**

⚠️ **Nicht der Default.** Nur wählen wenn:
- Narrative mit Transformation (z.B. Dark → Light)
- Starke Markenfarben die inszeniert werden sollen
- Bewusste Abgrenzung zwischen Phasen/Kapiteln

**Example sequence:**
```
Hero: White
Section 2: Deep blue (text becomes white)
Section 3: Terracotta
Section 4: Black
Footer: Return to white
```

**Rules:**
- Transitions are HARD, no gradients between sections
- Text color automatically contrasts with background
- Section padding is generous: 15–25vh top/bottom
- Children inherit the color world

**Effect:** Immersive, memorable, cinematic.

**Warnung:** Wenn du Strategy B wählst aber nicht sicher bist, ist Strategy A (weiß + Akzent) wahrscheinlich besser.

---

## Strategy C: Systematic Color Coding

**Colors have functional meaning.**

```
Category A: Blue
Category B: Green  
Category C: Orange
Category D: Purple
```

**Applied consistently across:**
- Navigation items
- Card backgrounds
- Labels and tags
- Hover states

**Effect:** Informative, systematic, wayfinding through color.

---

## Accent Colors That Work

**On both black AND white backgrounds:**

```
Lime: #B4FF00
Electric Blue: #0066FF
Coral: #FF6B6B
Signal Orange: #FF4D00
Mint: #00D9A5
```

**Avoid:**
- Purple gradients on white (cliché)
- Naive saturated pastels
- Rainbow gradients

---

## Muted Tones

**Pastels should be desaturated (with gray component):**

```
Not: #FFB6C1 (naive pink)
But: #D4A5A5 (sophisticated dusty rose)

Not: #90EE90 (naive green)
But: #A8C5A8 (muted sage)
```

---

## State Colors

**Consistent across all interactive elements:**

```
Active: ● (filled circle)
Inactive: ○ (empty circle)

Or:

Active: Filled background
Inactive: Outline only
```

---

## Dark Mode

**If implementing dark mode:**

```
- Invert backgrounds (white → near-black #0A0A0A)
- Maintain contrast ratios
- Accent colors may need slight adjustment
- Images: Consider slight dimming or invert for logos
```

---

## Color Application Checklist

```
□ JEDE Farbe hat eine kommunikative Begründung
□ "Sieht gut aus" ist KEINE Begründung
□ ONE strategy chosen
□ Strategy applied to ALL sections
□ Accent color works on both light and dark
□ State colors consistent (active/inactive)
□ No gradients between sections (hard cuts)
□ Text always has sufficient contrast
□ Not using purple gradient on white
```
