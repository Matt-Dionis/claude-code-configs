# Section Design Prinzipien

**Konsistente Typografie + Kreatives Layout pro Section = Gutes Webdesign**

---

## Das Grundprinzip

```
WAS KONSISTENT BLEIBT (Global):
- Typografie-System (Größen, Gewichte, Fonts)
- Farb-Hierarchie
- Auszeichnungen (Bold, Italic, Uppercase)
- Abstände und Proportionen

WAS VARIIERT (Pro Section):
- Layout-Struktur
- Spalten-Aufteilung
- Einsatz von Linien, Whitespace, Bildern
- Kreative Anordnung

= Einheitliches System, vielfältige Anwendung
```

---

## 🔒 Typografie-Konsistenz (PRINZIP)

### Definiere einmal, nutze überall

```
HEADLINE:     48-64px, Bold, -0.02em
STATEMENT:    28-40px, Bold (für wichtige Texte)
BODY:         18-20px, Regular
META/LABEL:   14-16px, Regular oder Uppercase

Diese Werte ändern sich NIE.
Egal welche Section, egal welches Layout.
```

### Größen-Kontrast muss sichtbar sein

```
❌ FALSCH:
16px → 18px → 20px → 24px
(Kaum unterscheidbar)

✓ RICHTIG:
16px → 32px → 56px
(Klar unterscheidbar)

Faustregel: Mindestens 1.5x Unterschied zwischen Stufen
```

### Gewicht sparsam einsetzen

```
Bold: NUR für Headlines
Regular: Für ALLES andere

Nicht:
- Bold für Betonung im Text
- Semi-Bold als Zwischenstufe
- Light für Meta

Hierarchie durch GRÖSSE, nicht durch Gewicht.
```

---

## 🔒 Label + Value Pattern (PRINZIP)

### Label IMMER über Value

```
✓ RICHTIG:
About              ← Label (klein)
Beschreibung...    ← Value (größer)

Industry           ← Label
Wirtschaft         ← Value

❌ FALSCH:
About: Beschreibung...    ← Label daneben
Industry — Wirtschaft     ← Label inline
```

### Label-Styling konsistent

```
Einmal definieren:
- Größe: 14px
- Case: Normal oder Uppercase
- Farbe: Grau oder Schwarz
- Spacing: Normal oder 0.1em

Dann ÜBERALL gleich.
```

---

## 🔒 Linien als Struktur (PRINZIP)

### Zwei Typen von Linien

```
SECTION-TRENNER:
- Volle Breite (100%)
- Trennt große Bereiche
- Vor neuer Section

CONTENT-TRENNER:
- Teil-Breite (50-70%)
- Trennt Elemente innerhalb einer Section
- Vor Listen, nach Intro, etc.

Die Unterscheidung muss bewusst sein.
```

### Linie VOR dem Element

```
✓ RICHTIG:
────────────────
[Item 1]
────────────────
[Item 2]
────────────────
[Item 3]

❌ FALSCH:
[Item 1]
────────────────
[Item 2]
────────────────
[Item 3]
```

---

## 🔒 Spalten-Verhältnisse (PRINZIP)

### Asymmetrie schafft Hierarchie

```
NICHT: 50% | 50% (gleichwertig, langweilig)

SONDERN:
30% | 70%  → Meta links, Content rechts
40% | 60%  → Headline links, Body rechts
25% | 75%  → Label links, Value rechts
```

### Verhältnis nach Content-Typ

```
Meta + Content:      30:70
Headline + Body:     40:60 oder 50:50
Label + Value:       25:75
Navigation + Detail: 30:40:30 (drei Zonen)
```

---

## 🔧 Section-Templates (3-5 pro Projekt)

### Template 1: STRUKTUR

```
┌─────────────────────────────────────────────────────┐
│ Section-Titel                                       │
├─────────────────────────────────────────────────────┤
│ [Label]        │ [Content]              │ [Visual]  │
│ Meta-Info      │ Body-Text              │ Bild      │
│                │ ─────────────────      │           │
│                │ [Liste/Grid]           │           │
└─────────────────────────────────────────────────────┘

Für: Services, Features, Case-Details, About
```

### Template 2: STATEMENT

```
┌─────────────────────────────────────────────────────┐
│                                                     │
│                                                     │
│            [Label]                                  │
│            [Großer Statement-Text]                  │
│                                                     │
│                                                     │
└─────────────────────────────────────────────────────┘

Für: Mission, Zitate, Hero-Statements, Intro
Viel Whitespace, zentrierter Block, Text linksbündig im Block
```

### Template 3: REPEATING

```
┌─────────────────────────────────────────────────────┐
│ Section-Intro                                       │
├──────────────────────┬──────────────────────────────┤
│ Headline 1           │ Body 1                       │
├──────────────────────┼──────────────────────────────┤
│ Headline 2           │ Body 2                       │
├──────────────────────┼──────────────────────────────┤
│ Headline 3           │ Body 3                       │
└──────────────────────┴──────────────────────────────┘

Für: Values, Benefits, Process-Steps
Gleiche Items = EXAKT gleiches Layout
Linien als Trenner
```

### Template 4: GRID/PORTFOLIO

```
┌─────────────────────────────────────────────────────┐
│ Titel                              [Action-Link ↗]  │
├─────────────┬─────────────┬─────────────────────────┤
│             │             │             │           │
│   [Bild]    │   [Bild]    │   [Bild]    │  edge    │
│             │             │             │   to     │
│             │             │             │  edge    │
└─────────────┴─────────────┴─────────────┴───────────┘

Für: Portfolio, Cases, Team, Galerie
Edge-to-edge Bilder, gleiche Größen
```

### Template 5: INTERAKTIV

```
┌─────────────────────────────────────────────────────┐
│ Section-Titel                                       │
├─────────────┬───────────────────┬───────────────────┤
│ Nav-Item 1  │ Detail-Liste      │                   │
│ Nav-Item 2  │ - Sub-Item        │    [Visual]       │
│ Nav-Item 3● │ - Sub-Item        │                   │
│ Nav-Item 4  │ - Sub-Item        │                   │
│ Nav-Item 5  │                   │                   │
├─────────────┴───────────────────┴───────────────────┤
│ [CTA Button]  Erklärender Text                      │
└─────────────────────────────────────────────────────┘

Für: Services mit Sub-Items, Features mit Details
Drei Zonen: Navigation + Detail + Visual
```

---

## 🔒 Nummern-Pattern (PRINZIP)

### Zwei Varianten

```
VERSETZT (für Section-Titel):
    01
         strategy
         
Nummer klein oben, Wort riesig darunter
= Statement, Aufmerksamkeit

INLINE (für Listen/Navigation):
01 strategy
02 identity
03 experience

Nummer und Wort auf gleicher Zeile
= Übersicht, Scanbarkeit
```

---

## 🔒 Aktive States (PRINZIP)

### Nicht nur Farbe

```
Aktiver State kann markiert werden durch:
- Grafisches Element (●)
- Unterstreichung
- Farbwechsel
- Gewichtswechsel

Aber: Konsistent! Ein Pattern für alle aktiven States.
```

---

## 🔒 CTA-Pattern (PRINZIP)

### Button + Kontext

```
┌─────────────────┐
│ Action  ↗       │  Erklärender Text der
└─────────────────┘  mehr Kontext gibt.

Button muss nicht alles erklären.
Zusätzlicher Text daneben erlaubt.
```

### Titel + Action auf gleicher Zeile

```
Section-Titel                    [mehr anzeigen ↗]

Wenn Section einen "Mehr"-Link hat:
→ Rechts auf Titel-Höhe
→ Nicht unter dem Content
```

---

## 🔒 Bild-Integration (PRINZIP)

### Bilder haben eigene Logik

```
- Müssen nicht am Section-Anfang starten
- Können versetzt zum Text sein
- Können über Trennlinien hinweggehen
- Können edge-to-edge sein (ohne Margins)

Text braucht Margins. Bilder nicht unbedingt.
```

### Gleiche Größe für gleichwertige Items

```
Portfolio-Grid: Alle Bilder gleich groß
Team-Grid: Alle Bilder gleich groß
Case-Grid: Alle Bilder gleich groß

Keine "Featured"-Items größer machen.
Grid schafft Ordnung.
```

---

## 🔒 Whitespace als Struktur (PRINZIP)

### Statement-Sections brauchen Luft

```
┌─────────────────────────────────────────┐
│                                         │
│                                         │  ← Viel Whitespace
│         [Statement-Text]                │
│                                         │
│                                         │  ← Viel Whitespace
└─────────────────────────────────────────┘

Keine Linien, keine Boxen, keine Bilder.
Whitespace IST die Struktur.
```

---

## 🔧 Text-Breite nach Größe (DEFAULT)

```
Body (16-20px):      max 65ch (~600px)
Statement (28-40px): max 800-900px
Headline (48px+):    kann breiter sein

Größere Schrift = breitere Spalte erlaubt
```

---

## Zusammenfassung: Was macht gutes Section-Design?

```
1. TYPOGRAFIE-SYSTEM einmal definieren
   → Größen, Gewichte, Auszeichnungen
   → Dann ÜBERALL konsistent

2. 3-5 SECTION-TEMPLATES entwickeln
   → Struktur, Statement, Repeating, Grid, Interaktiv
   → Passend zum Content wählen

3. LAYOUT KREATIV auf Content zuschneiden
   → Asymmetrische Spalten
   → Linien als Struktur
   → Whitespace als Gestaltungsmittel

4. GLEICHWERTIGE ITEMS identisch behandeln
   → Gleiche Values = Gleiches Layout
   → Gleiche Portfolio-Items = Gleiche Größe

5. MUT bei Typografie
   → Große Größenunterschiede
   → Enger Zeilenabstand bei Headlines
   → Regular/Bold statt viele Gewichte
```

---

## Checkliste vor dem Coden

```
□ Typografie-System definiert?
  □ Headline-Größe
  □ Statement-Größe (optional)
  □ Body-Größe
  □ Meta/Label-Größe
  □ Nur Regular + Bold?

□ Section-Templates gewählt?
  □ Welche 3-5 Templates braucht dieses Projekt?
  □ Welche Section bekommt welches Template?

□ Konsistenz geprüft?
  □ Gleiche Labels = Gleiche Formatierung?
  □ Gleiche Linien-Typen = Gleiche Breite?
  □ Gleichwertige Items = Identisches Layout?

□ Kreativität vorhanden?
  □ Interessante Spalten-Verhältnisse?
  □ Mutige Größenkontraste?
  □ Mindestens 1 "Bruch" im System?
```
