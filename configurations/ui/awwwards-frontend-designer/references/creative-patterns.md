# Creative Patterns

**Der Skill sagt dir WIE. Diese Datei sagt dir WAS.**

Technisch korrekt ≠ kreativ. Eine asymmetrische, typografisch saubere Seite kann trotzdem langweilig sein. Hier sind konkrete Ideen für echte Kreativität.

---

## Das Problem: Die Standard-Landingpage

```
Was LLMs bauen (technisch korrekt, aber langweilig):

Section 1: Hero
Section 2: Features
Section 3: How it works
Section 4: Testimonials
Section 5: Pricing
Section 6: FAQ
Section 7: CTA
Footer

→ Vertikal gestapelt
→ Vorhersehbar
→ Austauschbar
→ Vergessbar
```

**Die Frage ist nicht: Ist es korrekt? Sondern: Ist es unvergesslich?**

---

## 1. Unkonventionelle Layouts

### Horizontaler Scroll mitten auf der Seite

```
Statt: 8 Features vertikal gestapelt
Machen: Horizontaler Scroll-Container

┌────────────────────────────────────────┐
│                                        │
│  ← [Feature 1] [Feature 2] [Feature 3] [Feature 4] →
│                                        │
└────────────────────────────────────────┘

Wann: Gleichwertige Elemente, Galerie-Charakter
Wie: overflow-x: scroll, scroll-snap
Effekt: Unterbricht den vertikalen Flow, Überraschung
```

### Overlapping Sections

```
Statt: Section endet, nächste beginnt
Machen: Sections greifen ineinander

┌────────────────────────────────────────┐
│         SECTION A                      │
│                                        │
│    ┌───────────────────────────────────┤
│    │      SECTION B                    │
└────┤                                   │
     │                                   │
     └───────────────────────────────────┘

Wann: Inhaltliche Verbindung zwischen Sections
Wie: Negative margins, z-index
Effekt: Kontinuität, weniger "Block-Denken"
```

### Offset/Staggered Grids

```
Statt: Alle Cards auf einer Linie
Machen: Cards mit Y-Offset (Wasserfall)

┌────────────────────────────────────────┐
│   ┌─────────┐                          │
│   │ Card 1  │                          │
│   └─────────┘  ┌─────────┐             │
│                │ Card 2  │             │
│                └─────────┘  ┌─────────┐│
│                             │ Card 3  ││
│                             └─────────┘│
└────────────────────────────────────────┘

CSS:
.stagger-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
}
.stagger-grid > :nth-child(2) { transform: translateY(3rem); }
.stagger-grid > :nth-child(3) { transform: translateY(6rem); }

Wann: Gleichwertige Elemente die Dynamik brauchen
Effekt: Bewegung, weniger statisch
```

### Alternating Row-Offsets

```
Statt: Alle Rows starten bei Spalte 1
Machen: Rows alternieren zwischen Startpositionen

┌────────────────────────────────────────┐
│  ┌──────┐  ┌──────┐                    │
│  │ 01   │  │ 02   │     ← Row 1: col-1 │
│  └──────┘  └──────┘                    │
│       ┌──────┐  ┌──────┐               │
│       │ 03   │  │ 04   │ ← Row 2: col-2│
│       └──────┘  └──────┘               │
│  ┌──────┐  ┌──────┐                    │
│  │ 05   │  │ 06   │     ← Row 3: col-1 │
│  └──────┘  └──────┘                    │
│       ┌──────┐  ┌──────┐               │
│       │ 07   │  │ 08   │ ← Row 4: col-2│
│       └──────┘  └──────┘               │
└────────────────────────────────────────┘

Wann: Viele gleichwertige Elemente (z.B. 8 Features)
Wie: grid-column-start alternieren
Effekt: Diagonale Energie, "Schichten freilegen"
```

### Sticky + Scrolling Content

```
Statt: 4 Steps vertikal
Machen: Sticky-Element links, Content scrollt rechts

┌──────────┬─────────────────────────────┐
│          │  Step 1 Content             │
│  STICKY  │                             │
│  VISUAL  ├─────────────────────────────┤
│          │  Step 2 Content             │
│ (bleibt) │                             │
│          ├─────────────────────────────┤
│          │  Step 3 Content             │
└──────────┴─────────────────────────────┘

Wann: Prozess-Darstellung, Vorher/Nachher
Wie: position: sticky
Effekt: Visual bleibt präsent während Content wechselt
```

### Split-Screen Scroll

```
Statt: Normaler vertikaler Scroll
Machen: Zwei Hälften scrollen unterschiedlich schnell

┌───────────────────┬────────────────────┐
│                   │                    │
│   LINKS           │      RECHTS        │
│   scrollt         │      scrollt       │
│   langsam         │      schnell       │
│                   │                    │
└───────────────────┴────────────────────┘

Wann: Kontrast zeigen, Spannung erzeugen
Wie: Parallax oder separate Scroll-Container
Effekt: Dynamik, Tiefe
```

---

## 2. Elemente die "durchlaufen"

### Persistentes Element

```
Ein Element das durch mehrere Sections "mitläuft":

Section 1:  [Logo klein, links oben]
Section 2:  [Logo wandert zur Mitte]
Section 3:  [Logo wird groß, Hintergrund]
Section 4:  [Logo wieder klein, rechts]

Wann: Wenn ein Element zentrale Bedeutung hat
Wie: GSAP ScrollTrigger, position: fixed + transform
Effekt: Roter Faden, Wiedererkennung
```

### Progress-Indicator der transformiert

```
Statt: Statische Section-Nummer
Machen: Element das sich verwandelt

Section 1:  (01) ————————————
Section 2:  ——— (02) —————————
Section 3:  —————— (03) ——————
...
Section 8:  ——————————————— (08)

Oder: Fortschrittsbalken der zur Form wird
Oder: Zahl die in Headline integriert ist
```

### Scroll-gebundene Illustration

```
Eine Illustration die beim Scrollen "erzählt":

Scroll 0%:   Samen in der Erde
Scroll 25%:  Keimling bricht durch
Scroll 50%:  Pflanze wächst
Scroll 75%:  Blüte öffnet sich
Scroll 100%: Volle Blüte

Wann: Transformations-Narrativ
Wie: SVG + GSAP ScrollTrigger
Effekt: Geschichte wird erlebbar
```

---

## 3. Überraschungsmomente

### Format-Wechsel

```
Statt: Alles im gleichen Format
Machen: Unerwarteter Wechsel

Sections 1-5: Normale Sections, viel Text
Section 6:    PLÖTZLICH: Vollbild-Video, kein Text
Sections 7-10: Zurück zu Text

Oder:
Sections 1-4: Weiß, clean
Section 5:    PLÖTZLICH: Schwarzer Hintergrund, nur ein Wort
Sections 6+:  Wieder weiß

Wann: Wendepunkt in der Geschichte
Effekt: Aufmerksamkeit zurückholen, Dramaturgie
```

### Interaktions-Überraschung

```
Statt: Hover = Farbe ändert sich
Machen: Hover = etwas Unerwartetes

- Cursor wird zum Element (Kreis folgt, zeigt Preview)
- Hover auf Wort → ganzer Absatz erscheint
- Hover auf Bild → Bild "atmet" (leichte Scale-Pulse)
- Klick → Element "explodiert" in Teile

Wann: Wenn Interaktion belohnt werden soll
Effekt: Entdeckerfreude, Verweildauer
```

### Versteckte Details

```
Statt: Alles sofort sichtbar
Machen: Details die man entdecken muss

- Easter Egg bei bestimmter Scroll-Position
- Versteckter Text der nur bei Selektion sichtbar wird
- Micro-Animation die erst beim 2. Besuch auffällt
- Konami-Code für Special Mode

Wann: Marke hat Humor/Spielfreude
Effekt: Teilen, Word-of-mouth
```

---

## 4. Räumliche Experimente

### Echte Tiefe (nicht nur Schatten)

```
Statt: Flache Layer mit box-shadow
Machen: Perspektivische Tiefe

┌────────────────────────────────────────┐
│                                        │
│     [Element vorne, groß]              │
│                                        │
│           [Element mitte]              │
│                                        │
│                 [Element hinten, klein]│
│                                        │
└────────────────────────────────────────┘

Wie: transform: perspective() + translateZ()
Wann: Hero, Statement-Sections
Effekt: Räumlichkeit, Immersion
```

### Scroll-Zoom

```
Statt: Section wird sichtbar
Machen: Section kommt "auf dich zu"

Scroll → Element zoomt von klein (hinten) nach groß (vorne)
Oder: Text-Buchstaben "fliegen" aus der Tiefe heran

Wann: Dramatischer Moment, Kernaussage
Wie: scale() + ScrollTrigger
Effekt: Kinetische Energie
```

### Canvas/WebGL Background

```
Statt: Statische Farbe oder Bild
Machen: Generativer, reaktiver Hintergrund

- Partikel die auf Maus reagieren
- Morphende Formen
- Noise-Texturen die sich bewegen
- 3D-Objekt das rotiert

Wann: Tech-Marke, Kunst, Innovation
Wie: Three.js, Canvas API
Effekt: Lebendigkeit, Premium-Gefühl
```

---

## 5. Kreative Provokationen

**Frag dich bei jedem Projekt:**

### "Was wäre wenn...?"

```
- Was wäre wenn die Navigation UNTEN wäre?
- Was wäre wenn es keinen Hero gäbe?
- Was wäre wenn die Seite rückwärts erzählt?
- Was wäre wenn Text und Bild die Rollen tauschen?
- Was wäre wenn eine Section komplett leer wäre?
- Was wäre wenn der User die Reihenfolge wählt?
- Was wäre wenn die Seite nur aus einem Scroll besteht?
- Was wäre wenn Farbe nur an EINER Stelle vorkommt?
```

### "Was würde [X] niemals tun?"

```
- Was würde eine Bank-Website niemals tun? → Das tun.
- Was würde ein Template niemals haben? → Das einbauen.
- Was erwartet der User? → Das Gegenteil liefern (und es besser machen).
```

### "Wo ist der Bruch?"

```
Jede unvergessliche Seite hat mindestens einen "Bruch":

- Ein Moment der aus dem Muster fällt
- Ein Element das "falsch" scheint, aber funktioniert
- Eine Erwartung die gebrochen wird

Frage: Wo ist der Bruch in meinem Design?
Wenn die Antwort "nirgends" ist → einbauen.
```

---

## 6. Pattern-Kombinationen

### Narrative Journey

```
Hero: Statement, viel Weißraum
↓ Scroll
Horizontaler Scroll: Die Probleme
↓ Scroll
Sticky + Content: Die Lösung (3 Steps)
↓ Scroll
Format-Wechsel: Vollbild-Zitat
↓ Scroll
Overlapping Sections: Features fließen ineinander
↓ Scroll
Split-Screen: Vorher/Nachher
↓ Scroll
CTA mit Canvas-Background
```

### Minimal aber überraschend

```
Gesamte Seite: Weiß, schwarz, eine Akzentfarbe
ABER: Ein einziges Element hat Bewegung (Morphing Logo)
ABER: Ein einziger Hover-Effekt ist "over the top"
ABER: Eine einzige Section bricht das Format

= Reduktion + punktuelle Überraschung
```

---

## 7. Checkliste: Ist es kreativ?

```
□ Gibt es einen Moment der überrascht?
□ Gibt es etwas das man nicht erwartet?
□ Würde diese Section auch in einem Template funktionieren?
  → Wenn ja: Nicht kreativ genug
□ Gibt es einen "Bruch" im System?
□ Kann man die Seite in einem Satz beschreiben?
  → "Die Seite wo [unerwartetes Element]"
□ Würde ich diese Seite jemandem zeigen?
□ Bleibt etwas im Kopf?
```

---

## 8. Warnung: Kreativität ≠ Chaos

```
Kreativ sein heißt NICHT:
- Alle Patterns auf einmal verwenden
- Regeln ignorieren weil "kreativ"
- User verwirren
- Accessibility opfern

Kreativ sein heißt:
- EIN überraschendes Element, perfekt ausgeführt
- Das System brechen, aber begründet
- Erwartungen brechen, aber besser liefern
- Unvergesslich sein UND funktionieren
```

---

## Anwendung im Workflow

```
1. _design-decisions.md erstellen (wie immer)

2. ZUSÄTZLICH fragen:
   - Wo ist der Überraschungsmoment?
   - Welches kreative Pattern passt zum Narrativ?
   - Was würde diese Seite unvergesslich machen?

3. EIN kreatives Pattern wählen, nicht fünf

4. Dieses Pattern perfekt ausführen

5. Rest kann "normal" sein – der Kontrast macht's
```
