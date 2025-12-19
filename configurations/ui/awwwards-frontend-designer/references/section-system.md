# Section System

**Dieses Dokument definiert Section-Types. Für Layout-Prinzipien siehe section-design.md.**

---

## ⛔ KRITISCHE REGEL

```
Wenn zwei Sections vom gleichen TEMPLATE sind:
→ Sie MÜSSEN identisch behandelt werden
→ Gleiche Headline-Größe
→ Gleiche Label-Position
→ Gleiche Abstände
→ Gleiche Farben

Das Layout kann kreativ sein, aber die TYPOGRAFIE bleibt konsistent.
```

---

## Section-Templates (wähle 3-5 pro Projekt)

### STRUKTUR-Template
```
Zweck: Information vermitteln mit klarer Struktur
Elemente: Label, Headline, Body, Liste/Grid, optional Bild
Layout: Asymmetrische Spalten (30:70, 40:60)
Linien: Als Content-Trenner

┌────────────────────────────────────────┐
│ Section-Titel                          │
├─────────────┬──────────────────────────┤
│ Label       │ Body-Text                │
│ Meta-Info   │ ─────────────────        │
│             │ [Liste/Grid]             │
└─────────────┴──────────────────────────┘

Beispiele: Services, About, Features, Case-Details
```

### STATEMENT-Template
```
Zweck: Ein Statement machen, Aufmerksamkeit
Elemente: Optional Label, großer Text
Layout: Zentrierter Block, Text linksbündig im Block
Whitespace: Viel oben und unten

┌────────────────────────────────────────┐
│                                        │
│                                        │
│         [Label]                        │
│         [Großer Statement-Text]        │
│                                        │
│                                        │
└────────────────────────────────────────┘

Beispiele: Hero, Mission, Zitate, Intro
```

### REPEATING-Template
```
Zweck: Gleichwertige Items auflisten
Elemente: Section-Intro, wiederholende Items (Headline + Body)
Layout: Gleiche Spalten pro Item, Linien als Trenner
Regel: EXAKT gleiches Layout für jedes Item

┌────────────────────────────────────────┐
│ Section-Intro                          │
├──────────────────┬─────────────────────┤
│ Headline 1       │ Body 1              │
├──────────────────┼─────────────────────┤
│ Headline 2       │ Body 2              │
├──────────────────┼─────────────────────┤
│ Headline 3       │ Body 3              │
└──────────────────┴─────────────────────┘

Beispiele: Values, Benefits, Process-Steps, FAQ
```

### GRID-Template
```
Zweck: Visuelle Items zeigen
Elemente: Titel + Action-Link, Bilder-Grid
Layout: Gleiche Größe für alle Items, edge-to-edge möglich
Regel: Alle Items identische Dimensionen

┌────────────────────────────────────────┐
│ Titel                    [Action ↗]    │
├────────────┬────────────┬──────────────┤
│   [Bild]   │   [Bild]   │   [Bild]     │
└────────────┴────────────┴──────────────┘

Beispiele: Portfolio, Cases, Team, Galerie
```

### INTERAKTIV-Template
```
Zweck: Viel Content mit Navigation
Elemente: Navigation, Detail-Bereich, Visual
Layout: Drei Zonen (30:40:30 oder ähnlich)
Interaktion: Klick auf Nav ändert Detail + Visual

┌────────────────────────────────────────┐
│ Section-Titel                          │
├──────────┬──────────────┬──────────────┤
│ Nav 1    │ Detail-Liste │              │
│ Nav 2    │ - Item       │   [Visual]   │
│ Nav 3 ●  │ - Item       │              │
│ Nav 4    │ - Item       │              │
├──────────┴──────────────┴──────────────┤
│ [CTA]  Erklärender Text                │
└────────────────────────────────────────┘

Beispiele: Services mit Sub-Items, Features mit Details
```

---

## Template-Zuweisung (in _design-decisions.md)

```markdown
## Section-Templates

| # | Name | Template | Spalten |
|---|------|----------|---------|
| 1 | Hero | STATEMENT | zentriert |
| 2 | Problem | STRUKTUR | 30:70 |
| 3 | Values | REPEATING | 50:50 |
| 4 | Services | INTERAKTIV | 30:40:30 |
| 5 | Cases | GRID | 3 Spalten |
| 6 | Contact | STRUKTUR | 40:60 |
```

---

## Konsistenz-Check

```
□ Typografie-System durchgezogen?
  □ Headline-Größe überall gleich?
  □ Label-Styling überall gleich?
  □ Body-Größe überall gleich?

□ Template-Regeln eingehalten?
  □ REPEATING: Alle Items exakt gleich?
  □ GRID: Alle Bilder gleiche Größe?
  □ STRUKTUR: Spalten-Verhältnis konsistent?

□ Nur Layout variiert, nicht Typografie?
```

---

→ Für detaillierte Layout-Prinzipien siehe: **section-design.md**
