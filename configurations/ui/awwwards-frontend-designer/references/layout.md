# Layout & Spatial Organization

**Layout is built on a grid. The grid is invisible but governs everything.**

---

## The Grid

**Regel:** Jedes Element wird nach einem unterliegenden Grid-System positioniert.

### Setup (Beispiel-Werte)

```
Viewport: 100vw × 100vh
Columns: 8, 10, oder 12 (aus Brand-Kern ableiten)
Gutter: 16–32px zwischen Spalten
Outer margins: 16–64px (können asymmetrisch sein)
```

### Grid-Spalten Entscheidung

```
12 Spalten = Standard, viele Optionen, komplexe Layouts
10 Spalten = Etwas reduzierter, klare Asymmetrie möglich
8 Spalten  = Reduziert, klarere Entscheidungen, weniger Optionen

Frage: Was passt zum Brand-Kern?
- "Clarity" → 8 Spalten (weniger = klarere Entscheidungen)
- "Complexity" → 12 Spalten (mehr Optionen)
- "Editorial" → 10 oder 12 Spalten

Die Spalten-Anzahl wird EINMAL festgelegt, dann durchgezogen.
```

### Excavation Grid Beispiel (8-Spalten)

```css
.grid-excavation {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 2rem;
  padding: 0 clamp(1rem, 4vw, 4rem);
}

/* Column Start Variants */
.col-start-1 { grid-column-start: 1; }
.col-start-2 { grid-column-start: 2; }
.col-start-3 { grid-column-start: 3; }
.col-start-4 { grid-column-start: 4; }
.col-start-5 { grid-column-start: 5; }

/* Column Span Variants */
.col-span-3 { grid-column: span 3; }
.col-span-4 { grid-column: span 4; }
.col-span-5 { grid-column: span 5; }
.col-span-6 { grid-column: span 6; }
.col-span-full { grid-column: 1 / -1; }
```

### Usage (Beispiele)

Elemente spannen Spalten basierend auf Wichtigkeit:
- Statement-Headline: 8–10 Spalten (dominant)
- Fließtext: 5–6 Spalten (lesbare Breite)
- Sekundärer Content: 4–6 Spalten
- Sidebar/Meta: 2–3 Spalten

**Die Zahlen sind Beispiele. Das Prinzip: Grid als Struktur, Wichtigkeit bestimmt Breite.**

---

## Edge-Bleeding (Elemente über Viewport-Rand)

### Das Prinzip

```
Elemente können über den sichtbaren Viewport hinaus gehen.
Das erzeugt Spannung und Dynamik.

┌────────────────────────────────────────┐
│                                        │  ← Viewport
BU                                       │
  RI                                     │
    ED.                                  │
│                                        │
└────────────────────────────────────────┘
↑
Text startet AUSSERHALB des Viewports
```

### CSS für Edge-Bleeding

```css
/* Element blutet links aus */
.bleed-left {
  margin-left: calc(-4vw);
  padding-left: 4vw;
}

/* Element blutet rechts aus */
.bleed-right {
  margin-right: calc(-4vw);
  padding-right: 4vw;
}

/* Element ist volle Viewport-Breite (bricht aus Container) */
.bleed-full {
  width: 100vw;
  margin-left: calc(-50vw + 50%);
}

/* Für Farbflächen: Full Bleed Background */
.section-full-bleed {
  width: 100vw;
  margin-left: calc(-50vw + 50%);
  padding: 0;  /* Kein Padding auf der Fläche! */
}
.section-full-bleed .content {
  max-width: var(--content-width);
  margin: 0 auto;
  padding: 4rem clamp(1rem, 4vw, 4rem);
}
```

### Wann Edge-Bleeding?

```
✓ Statement-Headlines die "ausbeulen"
✓ Farbflächen die edge-to-edge gehen
✓ Bilder die über den Rand laufen
✓ Elemente die "größer als der Rahmen" wirken sollen

✗ Nicht für normalen Fließtext
✗ Nicht für Navigation
✗ Nicht ohne Grund ("weil es cool aussieht")
```

---

## Viewport als 2D-Fläche (Regel)

**Der Viewport ist ein Koordinatensystem, nicht nur horizontale Spalten.**

### Das Prinzip

Elemente werden positioniert nach:
- **X-Achse:** Grid-Spalten (horizontal, 1-12)
- **Y-Achse:** Viewport-Position (vertikal, top/center/bottom)
- **Abstände:** Flexibel, screen-abhängig (vh, vw, clamp)

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  top-left         top-center         top-right    │
│                                                    │
│                                                    │
│  center-left      center            center-right  │
│                                                    │
│                                                    │
│  bottom-left      bottom-center     bottom-right  │
│                                                    │
└────────────────────────────────────────────────────┘
```

---

## Block-Zentrierung vs. Text-Zentrierung (WICHTIG)

**Diese zwei Konzepte sind UNABHÄNGIG voneinander.**

### Das Problem

```
❌ Oft verwechselt:
"Zentriert" = Block zentriert UND Text zentriert

✓ Richtig verstehen:
- Block-Position: Wo sitzt der Container?
- Text-Ausrichtung: Wie ist der Text im Container ausgerichtet?
```

### Vier Kombinationen

```
1. Block links, Text links (Standard)
┌────────────────────────────────────────────────────┐
│ Headline hier                                      │
│ Body text starts here and                          │
│ continues to the right.                            │
└────────────────────────────────────────────────────┘

2. Block zentriert, Text links (ELEGANT!)
┌────────────────────────────────────────────────────┐
│           Headline hier                            │
│           Body text starts here and                │
│           continues to the right.                  │
└────────────────────────────────────────────────────┘
↑ Block sitzt mittig, aber Text ist linksbündig im Block

3. Block zentriert, Text zentriert (oft langweilig)
┌────────────────────────────────────────────────────┐
│               Headline hier                        │
│         Body text is centered and                  │
│            hard to read longer.                    │
└────────────────────────────────────────────────────┘

4. Block rechts, Text links (asymmetrisch)
┌────────────────────────────────────────────────────┐
│                            Headline hier           │
│                            Body text starts here   │
│                            and continues right.    │
└────────────────────────────────────────────────────┘
```

### Empfehlung

```
Für STATEMENTS und ABOUT-Texte:
→ Block zentriert + Text linksbündig
→ Wirkt elegant, bleibt lesbar

Für HERO mit kurzer Headline:
→ Beide zentriert kann funktionieren
→ Aber nur bei 1-3 Zeilen

Für BODY-TEXT (länger als 3 Zeilen):
→ IMMER linksbündig
→ Zentrierter Fließtext ist schwer lesbar
```

### CSS-Pattern

```css
/* Block zentriert, Text links */
.statement-block {
  max-width: 800px;
  margin: 0 auto;        /* Block zentriert */
  text-align: left;      /* Text linksbündig */
  padding: 4rem 2rem;
}

/* Nicht verwechseln mit: */
.centered-text {
  text-align: center;    /* NUR Text zentriert */
}
```

---

### Diagonale Kompositionen

Das Auge folgt Diagonalen. Nutze das:

```
Diagonal links→rechts:        Diagonal rechts→links:

┌──────────────────┐          ┌──────────────────┐
│ ○ Element A      │          │           ○ A    │
│                  │          │                  │
│        ○ B       │          │      ○ B         │
│                  │          │                  │
│              ○ C │          │ ○ C              │
└──────────────────┘          └──────────────────┘
```

### Flexible Abstände

Abstände sind nicht fix. Sie passen sich dem Screen an:

```css
/* Nicht: */
margin-top: 120px;

/* Sondern: */
margin-top: 15vh;
/* oder: */
margin-top: clamp(60px, 10vh, 150px);
```

| Abstand | Flexibel mit |
|---------|--------------|
| Horizontal (links/rechts) | vw, % |
| Vertikal (oben/unten) | vh, svh, dvh |
| Responsive Range | clamp(min, preferred, max) |

---

## Grid-Nutzung (Regel)

**Das volle 12-Spalten-Grid nutzen. Nicht alles links pressen.**

### Häufiger Fehler

```
Falsch:
┌────────────────────────────────────────┐
│ ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │  ← Alles in Spalte 1-4
│ ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│ ████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
└────────────────────────────────────────┘

Richtig:
┌────────────────────────────────────────┐
│ ██░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░██ │  ← Verteilt
│ ░░░░░░████████████░░░░░░░░░░░░░░░░░░░░ │
│ ░░░░░░░░░░░░░░░░░░░░░░░░████████████░░ │
└────────────────────────────────────────┘
```

---

## Mutige Layout-Techniken (AKTIV NUTZEN!)

**Diese Techniken machen den Unterschied zwischen "gut" und "Award-würdig".**

### 1. Diagonale Komposition

Das Auge folgt der Diagonale. Nutze das für Spannung:

```
Hero mit Diagonale:
┌────────────────────────────────────────┐
│ LOGO                           NAV     │ ← top-left / top-right
│                                        │
│                                        │
│ HEADLINE                               │ ← center-left
│ HEADLINE                               │
│                                        │
│                                        │
│                              [CTA]     │ ← bottom-right
└────────────────────────────────────────┘

→ Auge wandert: Logo → Headline → CTA (diagonal)
```

### 2. Asymmetrische Startpositionen

**Nicht alles bei Spalte 1 beginnen.** Elemente bei Spalte 3, 5, 7 starten lassen:

```
Standard (langweilig):           Asymmetrisch (spannend):
┌──────────────────────┐        ┌──────────────────────┐
│ ████████████         │        │       ████████████   │  ← Start Spalte 4
│ ████████             │        │ ████████             │  ← Start Spalte 1
│ ████████████████     │        │          ████████████│  ← Start Spalte 6
└──────────────────────┘        └──────────────────────┘
```

### 3. Breathing Space (100vh für ein Element)

**Manchmal braucht ein Statement den ganzen Screen:**

```
┌────────────────────────────────────────┐
│                                        │
│                                        │
│                                        │
│           "EXCAVATE YOUR               │
│            BURIED TRUTH"               │
│                                        │
│                                        │
│                                        │
└────────────────────────────────────────┘

→ 100vh, nur dieses Statement, nichts anderes
→ Für: Kernaussage, Wendepunkt, wichtiges Zitat
```

### 4. Edge-Bleeding

**Elemente die über den Viewport hinausragen erzeugen Spannung:**

```
┌────────────────────────────────────────┐
│                                        │
│ BRAND                                  │
│ ARCHA──────────────────────────────────│→ Text geht weiter
│ EOLOGY                                 │
│                                        │
└────────────────────────────────────────┘

→ Headline ragt rechts raus (overflow: visible)
→ Signalisiert: "Da ist mehr"
```

### 5. Vertikale Variation

**Nicht alle Elemente auf gleicher Höhe. Y-Achse aktiv nutzen:**

```
Section A:                  Section B:                  Section C:
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│ ██████           │       │                  │       │                  │
│                  │       │                  │       │                  │
│                  │       │      ██████      │       │                  │
│                  │       │                  │       │                  │
│                  │       │                  │       │           ██████ │
└──────────────────┘       └──────────────────┘       └──────────────────┘
  Headline top               Headline center            Headline bottom

→ Jede Section anders → Rhythmus → Interesse
```

### 6. Split mit ungleicher Verteilung

**Nie 50/50. Immer 60/40 oder 70/30:**

```
50/50 (langweilig):          60/40 (spannend):
┌──────────┬──────────┐     ┌────────────┬────────┐
│          │          │     │            │        │
│   TEXT   │   BILD   │     │    TEXT    │  BILD  │
│          │          │     │            │        │
└──────────┴──────────┘     └────────────┴────────┘
```

### Der Mut-Check

**Bei JEDER Section fragen:**

```
□ Ist die Positionierung vorhersehbar? → Variieren
□ Starten alle Elemente bei Spalte 1? → Asymmetrisch machen
□ Ist alles mittig oder oben? → Vertikale Variation
□ Gibt es einen Breathing Moment? → Section mit nur einem Element
□ Ragt etwas über den Rand? → Edge-Bleeding erwägen
□ Sind alle Splits 50/50? → Ungleich verteilen
```

---

## Sections interessant machen (mit wenigen Mitteln)

**Die Kunst: Variation innerhalb des Systems. Kreativ OHNE das System zu brechen.**

### Die 8 Hebel für Section-Variation

Du hast nur wenige Mittel. Aber die reichen:

| Hebel | Was du ändern kannst | Beispiel |
|-------|---------------------|----------|
| **1. Spalten-Start** | Wo beginnt der Content? | Section A: Spalte 1 / Section B: Spalte 4 |
| **2. Vertikale Position** | Top, Center, Bottom | Section A: oben / Section B: unten |
| **3. Textmenge** | Viel vs. Wenig | Section A: Statement only / Section B: 3 Absätze |
| **4. Whitespace-Verteilung** | Wo ist der Leerraum? | Section A: rechts leer / Section B: links leer |
| **5. Rhythmus** | LOUD vs. quiet | Section A: 12vw Headline / Section B: 2rem Headline |
| **6. Split-Richtung** | Text links/rechts | Section A: Text links / Section B: Text rechts |
| **7. Dichte** | Elemente pro Section | Section A: 1 Element / Section B: 4 Elemente |
| **8. Ausrichtung** | Vertikal/Horizontal | Section A: vertikal gestapelt / Section B: horizontal |

### Die Regel: Variation durch EINEN Hebel

```
NICHT: Alles auf einmal ändern
→ Section A: links, oben, viel Text, eng
→ Section B: rechts, unten, wenig Text, weit
= Kein System mehr

SONDERN: Einen Hebel pro Section ändern
→ Section A: Spalte 1, top, Statement
→ Section B: Spalte 1, top, 3 Absätze (nur Textmenge anders)
→ Section C: Spalte 4, top, Statement (nur Spalten-Start anders)
= System bleibt, Variation entsteht
```

### Praktische Patterns für Section-Abfolgen

```
PATTERN 1: Spalten-Tanz
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ ████             │  │       ████       │  │             ████ │
│ Section 1        │  │ Section 2        │  │ Section 3        │
│ Start: Spalte 1  │  │ Start: Spalte 5  │  │ Start: Spalte 9  │
└──────────────────┘  └──────────────────┘  └──────────────────┘

PATTERN 2: Ping-Pong (Text wechselt Seite)
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ TEXT      [IMG]  │  │ [IMG]      TEXT  │  │ TEXT      [IMG]  │
│ Section 1        │  │ Section 2        │  │ Section 3        │
└──────────────────┘  └──────────────────┘  └──────────────────┘

PATTERN 3: Breathing Rhythm
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│                  │  │ ████████████████ │  │                  │
│      ████        │  │ ████████████████ │  │      ████        │
│                  │  │ ████████████████ │  │                  │
│ BREATHING        │  │ DENSE            │  │ BREATHING        │
└──────────────────┘  └──────────────────┘  └──────────────────┘

PATTERN 4: Vertikaler Shift
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ ████             │  │                  │  │                  │
│ top              │  │      ████        │  │                  │
│                  │  │ center           │  │             ████ │
│                  │  │                  │  │ bottom           │
└──────────────────┘  └──────────────────┘  └──────────────────┘
```

### Gleichwertige Elemente = Exakt gleiche Behandlung

```
3 Features? → 3x identisch:
┌────────┐ ┌────────┐ ┌────────┐
│ Icon   │ │ Icon   │ │ Icon   │
│ Title  │ │ Title  │ │ Title  │
│ Text   │ │ Text   │ │ Text   │
└────────┘ └────────┘ └────────┘
Gleiche Breite, gleiche Höhe, gleiche Typo, gleiche Abstände.

NICHT:
┌──────────┐ ┌────┐ ┌────────┐
│ Feature 1│ │ F2 │ │ Feat 3 │
│ groß     │ │    │ │ mittel │
└──────────┘ └────┘ └────────┘
→ Signalisiert Hierarchie wo keine ist
```

### Der Kreativitäts-Test

Für jede Section fragen:

```
1. Was macht diese Section ANDERS als die vorherige?
   → Muss mindestens 1 Hebel sein

2. Was macht diese Section GLEICH wie alle anderen?
   → Grid, Typo-System, Farben, Ausrichtung

3. Ist die Variation BEGRÜNDET?
   → "Diese Section braucht mehr Raum weil Statement"
   → "Diese Section ist dichter weil viel Content"

4. Könnte ich die Sections tauschen und es fällt auf?
   → JA = gut (jede Section hat Charakter)
   → NEIN = zu uniform, mehr Variation nötig
```

---

## Layout-Beispiele (Illustrationen)

**Diese zeigen WIE Prinzipien umgesetzt werden können. Nicht kopieren, sondern verstehen.**

### Hero – Beispiel A (Diagonal, links-schwer)

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  LOGO (1-2)                           NAV (10-12) │
│                                                    │
│                                                    │
│     HEADLINE THAT                                  │
│     MAKES A STATEMENT (2-9)                        │
│                            vertikal: center        │
│                                                    │
│                                                    │
│                                       CTA (10-12) │
│                                       bottom       │
└────────────────────────────────────────────────────┘

Grid:
- Logo: start-1 span-2, top
- Nav: start-10 span-3, top
- Headline: start-2 span-8, vertical-center
- CTA: start-10 span-3, bottom

→ Diagonale: Logo (oben-links) → CTA (unten-rechts)
→ Headline dominiert die Mitte
```

### Hero – Beispiel B (Headline ragt raus)

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  META (1-2)                                        │
│  Info                                              │
│  Year                                              │
│                                                    │
│           STATEMENT WORD THAT EXTENDS BEYO████████ │
│           (4-12+)                                  │
│                            vertikal: center        │
│                                                    │
│                                                    │
│  SCROLL (1-2)                                      │
│  ↓                                         bottom  │
└────────────────────────────────────────────────────┘

Grid:
- Meta: start-1 span-2, top (vertikal gestapelt)
- Headline: start-4 span-12+ (ragt über Viewport)
- Scroll-Indicator: start-1, bottom

→ Headline ist der Star, bricht aus dem Grid
→ Meta und Scroll rahmen ein
```

### Content-Section – Beispiel (Drei Ebenen, diagonal)

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  01 (1)                                            │
│                                                    │
│        SECTION                                     │
│        TITLE (3-5)                                 │
│                                                    │
│                      Body text that explains       │
│                      the concept in more detail.   │
│                      Can span multiple lines.      │
│                      (7-11)                        │
│                                                    │
│                                                    │
└────────────────────────────────────────────────────┘

Grid:
- Nummer: start-1 span-1, top
- Titel: start-3 span-3, top (etwas tiefer als Nummer)
- Text: start-7 span-5, center

→ Drei Ebenen, diagonal von links-oben nach rechts-mitte
→ Weißraum links-unten und rechts-oben erzeugt Spannung
```

### Split-Section – Beispiel (Bild + Text)

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  ████████████████                                  │
│  ████████████████                   TITLE (8-11)  │
│  ████████████████                                  │
│  ████ IMAGE █████                   Body text     │
│  ████ (1-6) █████                   here (8-11)   │
│  ████████████████                                  │
│  ████████████████                   → CTA         │
│  ████████████████                                  │
│                                                    │
└────────────────────────────────────────────────────┘

Grid:
- Image: start-1 span-6, vertikal gestreckt
- Title: start-8 span-4, top-third
- Text: start-8 span-4, nach Title
- CTA: start-8, nach Text

→ Asymmetrie: Bild links (60%), Text rechts (40%)
→ Text-Block vertikal zentriert zum Bild
```

### Statement-Section – Beispiel (Ein Satz, viel Raum)

```
┌────────────────────────────────────────────────────┐
│                                                    │
│                                                    │
│                                                    │
│                                                    │
│     "We believe brands are                         │
│      discovered, not invented." (2-10)             │
│                                                    │
│                                 — Attribution (9-11)│
│                                                    │
│                                                    │
│                                                    │
└────────────────────────────────────────────────────┘

Grid:
- Quote: start-2 span-9, vertical-center
- Attribution: start-9 span-3, unter Quote, rechts

→ 70% Weißraum
→ Quote ist der einzige Content
→ Attribution klein, versetzt
```

---

## Vertikale Ausrichtung

### Optionen

| Position | CSS | Wann |
|----------|-----|------|
| Top | `align-items: start` | Meta-Info, Navigation |
| Center | `align-items: center` | Headlines, Statements |
| Bottom | `align-items: end` | CTAs, Scroll-Indicator |
| Baseline | `align-items: baseline` | Text-Zeilen zueinander |

### Innerhalb einer Section

```css
.section {
  min-height: 100vh; /* oder 100svh */
  display: grid;
  align-content: center; /* Content vertikal zentriert */
}
```

Oder explizit positionieren:

```css
.section {
  display: grid;
  grid-template-rows: auto 1fr auto;
  /* Top | Flexible Middle | Bottom */
}
```

### Breaking the Grid

The grid establishes order. Breaking it creates tension:
- An image bleeding past the last column
- A headline starting before the first column
- An element spanning "too many" columns

**The break only works if the grid is established first.**

---

## Critical Prohibitions

```
NEVER:
✗ max-width: 1200px / 1400px / any fixed container
✗ margin: 0 auto for content centering
✗ Symmetric hero layouts
✗ All elements safely inside the frame
✗ Equal padding on all sides
```

---

## Edge-to-Edge Canvas

**The viewport is the canvas. Use 100vw.**

| INSTEAD OF | DO THIS |
|------------|---------|
| `max-width: 1400px; margin: 0 auto` | `width: 100vw` or `width: 100%` |
| `padding: 80px` (all sides equal) | `padding: 20px 16px 120px 64px` (asymmetric) |
| Content centered | Content anchored left or right |
| Everything inside frame | Elements extending beyond viewport (negative margins, overflow visible) |

---

## Positioning

### Headlines: Bottom Third (Example)

Eine Option:

```
NOT: align-items: center; justify-content: center
BUT: align-items: end; padding-bottom: 8vh
```

Headlines im unteren Drittel des Viewports erzeugen Schwere und führen das Auge nach unten.

**Das ist eine Möglichkeit, keine Regel. Manchmal funktioniert auch oben oder mittig.**

### Asymmetry

**Create tension through imbalance:**

```
Left-heavy, right-light:
- Headline left, 70% width
- Subtext right, 30% width, offset downward

Diagonal tension:
- Logo top-left
- CTA bottom-right
- Content between, not centered
```

### Breaking the Frame

**Elements should suggest "there's more beyond":**

- Images: `margin-right: -10vw` (extends past viewport)
- Headlines: Large text can be "cut off" at edge
- Cards: Partially visible at screen edge

---

## Split-Screen (Example Pattern)

Wenn Split-Screen, dann asymmetrisch:

```
Statt: grid-template-columns: 1fr 1fr (50/50)
Besser: grid-template-columns: 1.4fr 1fr (60/40)

Oder: 70/30, oder Golden Ratio (1.618:1)
```

Mögliche Aufteilung:
- Links: Dynamischer Content (wechselt)
- Rechts: Statischer Anker (Logo, Navigation, Markenzeichen)

**Die Ratios sind Beispiele. Das Prinzip: Asymmetrie statt Gleichverteilung.**

---

## Consistent Asymmetry (Example Pattern)

**Eine Option: Links leicht, rechts schwer. Durchgängig.**

Ein Ansatz für content-reiche Seiten:

```
| Nummer | Titel      | Content                    |
| ~5%    | ~15%       | ~50-60%                    |
```

Die linke Seite (~40-50%) bleibt leicht:
- Sektionsnummer
- Kurzer Titel oder Label
- Weißraum

Die rechte Seite trägt das Gewicht:
- Fließtext
- Bilder
- Detaillierter Content

**Warum es funktionieren kann:**
- Auge startet links (leicht) → bewegt sich nach rechts (schwer)
- Konsistenter Rhythmus über alle Sektionen
- Schafft Atemraum ohne leere Seiten

**Das ist ein Ansatz, keine Regel. Manchmal passt rechts-leicht oder zentriert besser.**

---

## Three-Column Asymmetric (Example Pattern)

**One approach: Short | Long | Medium. Each column has a role.**

```
| BIO              | SELECTED CLIENTS           | AWARDS        |
| ~20%             | ~50%                       | ~30%          |
| Personal, static | The work, dynamic          | Proof, scannable |
```

Structure:
- **Left column:** Brief, personal, contextual (Bio, Location, Status)
- **Middle column:** Main content, the meat (Projects, Clients, Work)
- **Right column:** Credentials, metadata, proof (Awards, Stats, Links)

Characteristics:
- Middle column gets most space (40-50%) and is horizontally centered
- Left and right are narrower but not equal
- Each column has distinct content type
- Labels (UPPERCASE, gray) above each column

When to consider:
- About pages
- Team profiles
- Company overviews
- Any page combining personal info + work + credentials

**This is one layout option. The content determines the structure.**

---

## Layout Patterns

### Bento Grid
- Asymmetric cells (1 large + 2 small, not equal)
- Consistent gap (16–24px)
- Consistent border-radius

### Horizontal Slider / Filmstrip

**Items in horizontal row, extending beyond viewport.**

```
LABEL                                               ← →

[Item 1]  [Item 2]  [Item 3]  [Item 4]  [Ite...
```

Structure:
- Label top-left (UPPERCASE, small)
- Navigation arrows top-right (optional)
- Items overflow viewport edge
- Last item intentionally cut off

**The Cut-Off Principle:**

The last item is partially visible. This is intentional:
- Signals: "There's more"
- Invites horizontal scroll/swipe
- No artificial boundaries
- More honest than "View all" button

Implementation:
```css
.slider {
  display: flex;
  gap: 24px;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  /* Hide scrollbar but keep functionality */
  scrollbar-width: none;
}
.slider::-webkit-scrollbar { display: none; }
```

### Visible Grid
- Fine vertical lines as structure element
- Content aligns to grid
- Grid itself becomes design element

---

## Whitespace Zones

| Zone Type | Whitespace | Typical Content |
|-----------|------------|-----------------|
| Hero | 40–60% empty | One statement, nothing else |
| Statement section | 50%+ empty | One sentence, lots of air |
| Portfolio grid | 10–20% empty | Densely packed projects |
| Footer | 30% empty | Contact + large brand elements |

---

## Spacing Values

```
Section gaps: 80–200px
Container padding: 24–48px
Viewport edges: 16–64px (often asymmetric: left ≠ right)
Border-radius: ONE value everywhere (16–24px or 0)
```

---

## Responsive Behavior

- Split-screen → stacks vertically on mobile
- Edge-bleeding elements → full-width on mobile
- Asymmetric padding → tighter but still asymmetric
- Statement typography scales with `clamp()`

---

## Data Display Without Tables

**Lists and tables need no UI elements. Grid position + lines are enough.**

### The Principle

```
No borders, no zebra-stripes, no cell backgrounds.
Only: Position in grid + horizontal lines as separators.
```

### Team List Example

```
Name                  Role                    Year
─────────────────────────────────────────────────────
Frédéric Marchand     Co-founder - President  2008
Dust Leblanc          Creative Director       2014
```

Differentiation through column position alone – not bold, not color, not size.

### Awards List Example

```
Award Source    Count    Category
─────────────────────────────────────────────────────
Awwwards        74       Site of the Day
                59       Developer Award
```

Group header on first row, sub-items below without repeating the source.

### Numbers as Graphic Element

```
Awards & Recognitions                    (278)
```

Large number in parentheses. The parentheses make it lighter, almost casual.
"Oh by the way, 278." – Understatement as style.

---

## Implementation Reference

**For copy-paste-ready code implementing these layout principles:**

→ See: `implementation-globals.md` — CSS Custom Properties, Grid, Section containers, Bleed utilities
→ See: `implementation-patterns.md` — Section, Header, Card, and Animation patterns
→ See: `implementation-typography.md` — Typography classes to use with these layouts
