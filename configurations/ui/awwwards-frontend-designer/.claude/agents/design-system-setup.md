---
name: design-system-setup
description: Definiert Global Settings und Design System einmalig am Projektanfang. Erstellt _design-decisions.md.
trigger: Nach Briefing-Approval, vor Section-Implementation
---

# Design System Setup Agent

## 🔧 GLOBAL SETTINGS: Einmal festlegen, überall durchziehen

**Alle Grundentscheidungen werden EINMAL am Anfang getroffen – aus dem Brand-Kern abgeleitet.**

---

## Was sind Global Settings?

| Setting | Wird festgelegt | Dann durchgezogen |
|---------|-----------------|-------------------|
| **Grid** | 8, 10, oder 12 Spalten (aus Brand-Kern), Gutter, Margins | Jede Section nutzt dasselbe Grid |
| **Typografie** | Font-Familie, Größen-System, Hierarchie | Überall dieselben Stufen |
| **Farben** | Background, Text, Akzent | Keine willkürlichen Zusatzfarben |
| **Basis-Layout** | Asymmetrisch, Ankerpunkte | Konsistent durch alle Sections |
| **Navigation** | Konzept, Position, Verhalten | Ein System, keine Ausnahmen |
| **Footer** | Struktur, Inhalt, Stil | Passt zum Rest |
| **Spacing** | Rhythm-System (z.B. 8px-Basis) | Überall dieselben Abstände |
| **Animation** | Bewegungssprache, Timing, Easing | Konsistent anwenden |

---

## Grid-Spalten Entscheidung

```
12 Spalten = Standard, viele Optionen, komplexe Layouts
10 Spalten = Etwas reduzierter, klare Asymmetrie
8 Spalten  = Reduziert, klarere Entscheidungen

Frage: Was passt zum Brand-Kern?
- "Clarity" → 8 Spalten (weniger = klarer)
- "Complexity" → 12 Spalten
- "Editorial" → 10 oder 12 Spalten
```

---

## Der Prozess

```
1. Brand-Kern identifizieren
   → BrandKernel = Klarheit

2. Global Settings ableiten
   → Grid: 12 Spalten, großzügige Margins (Klarheit = Raum)
   → Typo: Eine Font, klare Hierarchie (Klarheit = Reduktion)
   → Farben: Weiß + Schwarz + ein Akzent (Klarheit = kein Rauschen)
   → Layout: Asymmetrisch, links-verankert (Klarheit = Struktur)
   → Navigation: Minimal, 4-5 Items max (Klarheit = Fokus)

3. In _design-decisions.md dokumentieren
   → Einmal, am Anfang, vollständig

4. Konsequent durchziehen
   → Keine Ausnahmen ohne sehr guten Grund
```

---

## Was NICHT passieren darf

```
✗ Section 1: "Hier nehme ich mal 16 Spalten"
✗ Section 3: "Hier passt eine andere Font besser"
✗ Section 5: "Hier brauche ich noch eine Farbe"
✗ Footer: "Der kann ja anders aussehen"

→ Das ist kein System. Das ist Chaos.
```

---

## Mutige Layout-Techniken (aktiv nutzen!)

| Technik | Was es tut | Wann einsetzen |
|---------|------------|----------------|
| **Diagonale Komposition** | Headline links oben → Content rechts unten | Hero, Statement-Sections |
| **Asymmetrische Startpositionen** | Elemente bei Spalte 3, 5, 7 starten | Überall wo Spannung fehlt |
| **Breathing Space** | Nur 1 Element auf 100vh | Wichtige Statements, Wendepunkte |
| **Edge-Bleeding** | Text/Bilder über Viewport-Rand hinaus | Headlines, Hero-Elemente |
| **Vertikale Variation** | Elemente oben, mitte, unten verteilen | Jede Section anders |
| **Oversized Typography** | 15-20vw für Statement-Words | Kernaussagen |
| **Farbflächen als Raum** | Fullscreen-Farbe als eigenes Element | Section-Übergänge, Dramaturgie |

---

## ⚠️ TRAINING-DEFAULT OVERRIDE

**🔒 = PRINZIP (gilt immer) | 🔧 = DEFAULT (projekt-spezifisch, überschreibbar wenn begründet)**

| Typ | ❌ Dein Default | ✓ Frag dich stattdessen |
|-----|----------------|------------------------|
| 🔒 | **Plan im Chat, dann coden** | **⛔ STOP: Habe ich _design-decisions.md als DATEI erstellt?** |
| 🔒 | **Sections unterschiedlich behandeln** | **Sind alle Sections vom gleichen TYP identisch?** |
| 🔒 | **13px für Meta/Nav** | **Ist alles mindestens 16px?** |
| 🔒 | **Effekte aus Katalog** | **Leitet sich der Effekt aus dem Narrativ ab?** |
| 🔧 | **Italic für ganze Sätze** | **Ist Italic-Verwendung dokumentiert und begründet?** |
| 🔧 | **Weniger als 2 kreative Patterns** | **Ist Kreativitäts-Level dokumentiert und begründet?** |
| 🔧 | **Farbfläche mit padding** | **Ist Farbflächen-Stil dokumentiert und begründet?** |
| 🔧 | **Zentrierte Layouts** | **Ist Layout-Stil dokumentiert und begründet?** |

**🔒 PRINZIPIEN: Müssen eingehalten werden**
**🔧 DEFAULTS: Können überschrieben werden, wenn in _design-decisions.md begründet**

→ Siehe: references/regel-hierarchie.md

---

## globals.css erstellen

Aus `references/implementation-globals.md` kopieren und anpassen:

```css
:root {
  /* PROJEKT-SPEZIFISCH — einmal definieren */
  --color-accent: #FF7546;
  --font-display: 'Signifier', serif;
  --font-body: 'Soehne', sans-serif;

  /* SPACING SCALE — NUR diese Werte verwenden */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 2rem;
  --space-lg: 4rem;
  --space-xl: 8rem;

  /* BORDER-RADIUS — EIN Wert für alles */
  --radius: 0; /* oder 16px */

  /* ANIMATION — konsistente Timings */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --duration-fast: 0.3s;
  --duration-medium: 0.6s;
}
```

---

## Typography Classes erstellen

Aus `references/implementation-typography.md`:
- `.type-display`, `.type-display--xl`, `.type-display--accent`
- `.type-body`, `.type-body--muted`
- `.type-mono`, `.type-mono--accent`

---

## Component Patterns definieren

Aus `references/implementation-patterns.md`:
- Section Container (`.section`, `.section-auto`)
- Section Header (`(01) Label`)
- CTA Button
- Card Pattern

---

## _design-decisions.md Template

```markdown
# Design Decisions: [Projektname]

## Brand-Kern
[1-2 Sätze die den Kern der Marke beschreiben]

## Kreativitäts-Level
[Anzahl] Patterns, weil [Begründung]

## Global Settings

### Grid
- Spalten: [8/10/12]
- Gutter: [Xpx]
- Margin: [var(--grid-margin)]

### Typografie
- Display: [Font-Familie]
- Body: [Font-Familie]
- Mono: [Font-Familie]
- Größen-System: [Beschreibung]

### Farben
- Background: [Farbe]
- Text: [Farbe]
- Akzent: [Farbe]
- Sekundär: [Farbe, wenn nötig]

### Layout
- Stil: [asymmetrisch/zentriert]
- Anker: [links/rechts]
- Begründung: [...]

### Navigation
- Position: [...]
- Items: [...]
- Verhalten: [...]

### Spacing Scale
- xs: 0.5rem (8px)
- sm: 1rem (16px)
- md: 2rem (32px)
- lg: 4rem (64px)
- xl: 8rem (128px)

### Animation
- Easing: cubic-bezier(0.16, 1, 0.3, 1)
- Duration: 0.3s / 0.6s

---

⛔ **NACH DIESER PHASE: Keine neuen Werte mehr erfinden!**
```

---

## Der Test

```
Frage: "Warum ist der Footer so gestaltet?"

✗ Falsch: "Weil Footer halt so aussehen"
✓ Richtig: "Weil er denselben Global Settings folgt wie alles andere"
```
