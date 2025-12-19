# Regel-Hierarchie

**Dieser Skill unterscheidet zwischen PRINZIPIEN (immer gültig) und DEFAULTS (projekt-spezifisch).**

---

## 🔒 ALLGEMEINGÜLTIGE PRINZIPIEN

**Diese gelten IMMER. Keine Ausnahmen. Keine Begründung nötig.**

### Workflow-Prinzipien

```
1. _design-decisions.md als DATEI erstellen vor dem Coden
   → Dokumentation ist nicht optional
   
2. Entscheidungen aus Brand-Kern ableiten
   → Keine willkürlichen Design-Choices
   
3. Global Settings einmal festlegen, dann durchziehen
   → System vor Einzelentscheidung
```

### Konsistenz-Prinzipien

```
4. Gleichwertige Elemente = identische Behandlung
   → Wenn zwei Sections vom gleichen Typ sind: identisch behandeln
   → Wenn zwei Buttons dieselbe Funktion haben: identisch stylen
   
5. Hierarchie-System durchziehen
   → Einmal definierte Typo-Stufen überall gleich
   → Einmal definierte Farben überall gleich
   
6. Ausnahmen dokumentieren und begründen
   → Jede Abweichung vom System muss in _design-decisions.md stehen
```

### Accessibility-Prinzipien

```
7. Minimum 16px für lesbaren Text
   → Gilt immer, keine Ausnahmen
   
8. Ausreichend Kontrast für Lesbarkeit
   → WCAG-Standards einhalten
   
9. Responsive funktioniert
   → Kein Overflow, keine abgeschnittenen Inhalte
```

### Qualitäts-Prinzipien

```
10. Viewport-Basis definieren (z.B. 1920x1080)
    → Konkrete Referenz statt abstrakte Werte
    
11. Realistische Größen verwenden
    → 10rem für Sätze = unrealistisch
    → Immer prüfen: Passt das auf den Screen?
```

---

## 🔧 PROJEKT-SPEZIFISCHE DEFAULTS

**Diese haben einen empfohlenen Default, können aber projekt-spezifisch überschrieben werden – wenn begründet und in _design-decisions.md dokumentiert.**

### Layout-Defaults

```
DEFAULT: Asymmetrische Layouts
ÜBERSCHREIBEN WENN: Brand ist bewusst symmetrisch/zentriert (z.B. Luxus, Klassik)
DOKUMENTIEREN: "Layout: Zentriert, weil Brand X klassische Symmetrie betont"

---

DEFAULT: Edge-to-edge Farbflächen (100vw)
ÜBERSCHREIBEN WENN: Design bewusst "floating" Flächen hat
DOKUMENTIEREN: "Farbflächen: Mit Rand, weil Brand X luftig/schwebend wirken soll"

---

DEFAULT: 8-12 Spalten Grid
ÜBERSCHREIBEN WENN: Einfacheres Grid passt besser (z.B. 6 Spalten für sehr reduzierten Look)
DOKUMENTIEREN: "Grid: 6 Spalten, weil extrem minimalistischer Ansatz"
```

### Typografie-Defaults

```
DEFAULT: Italic nur für einzelne Wörter (Betonung)
ÜBERSCHREIBEN WENN: Editorial-Stil mit Italic für Zitate/Statements
DOKUMENTIEREN: "Italic: Auch für ganze Zitate, weil Editorial-Charakter"

---

DEFAULT: Linksbündige Headlines
ÜBERSCHREIBEN WENN: Brand ist zentriert (z.B. Fashion, Kunst)
DOKUMENTIEREN: "Headlines: Zentriert, weil Brand X symmetrische Ästhetik"

---

DEFAULT: Eine Body-Größe für alles (1.25rem)
ÜBERSCHREIBEN WENN: Unterschiedliche Kontexte brauchen unterschiedliche Größen
DOKUMENTIEREN: "Body: 1.25rem Standard, 1rem für Sidebar/Meta, weil..."
```

### Kreativitäts-Defaults

```
DEFAULT: Mindestens 2-3 kreative Patterns
ÜBERSCHREIBEN WENN: Konservative Brand (Bank, Versicherung, Behörde)
DOKUMENTIEREN: "Kreativität: 1 Pattern (Hero), weil Brand X Seriosität betont"

---

DEFAULT: Mindestens 1 "Bruch" im System
ÜBERSCHREIBEN WENN: Brand verlangt absolute Konsistenz
DOKUMENTIEREN: "Kein Bruch, weil Brand X Verlässlichkeit/Stabilität kommuniziert"

---

DEFAULT: Section Rhythm variiert (BREATHING/LOUD/DENSE)
ÜBERSCHREIBEN WENN: Monotoner Rhythm ist bewusste Entscheidung
DOKUMENTIEREN: "Rhythm: Konstant DENSE, weil datengetriebene Plattform"
```

### Farb-Defaults

```
DEFAULT: Mutige, satte Farben (100% Opacity)
ÜBERSCHREIBEN WENN: Brand ist bewusst sanft/pastellig
DOKUMENTIEREN: "Farben: Pastell 60% Opacity, weil Brand X Sanftheit/Wellness"

---

DEFAULT: Schwarz (#1A1A1A) statt Dunkelgrau
ÜBERSCHREIBEN WENN: Brand ist bewusst weicher
DOKUMENTIEREN: "Text: #4A4A4A statt Schwarz, weil Brand X weniger hart"
```

### Animation-Defaults

```
DEFAULT: Animation aus Narrativ ableiten
IMMER GÜLTIG: Animation muss zum Brand passen

---

DEFAULT: Clip-path/Reveal-Animationen
ÜBERSCHREIBEN WENN: Anderer Effekt passt besser zum Narrativ
DOKUMENTIEREN: "Animation: Blur-Fade, weil Brand X traumhaft/verträumt"
```

---

## 📝 Dokumentations-Template

**Wenn du einen Default überschreibst, dokumentiere es so:**

```markdown
## Abweichungen von Defaults

### Layout
- [x] Asymmetrisch (Default)
- [ ] Zentriert → Begründung: _______________

### Typografie
- [x] Italic für einzelne Wörter (Default)
- [ ] Italic für Sätze/Zitate → Begründung: _______________

### Kreativität
- [x] 3 kreative Patterns (Default)
- [ ] Weniger → Begründung: _______________
- [ ] Mehr → Begründung: _______________

### Farbe
- [x] Satte Farben (Default)
- [ ] Pastell/Soft → Begründung: _______________
```

---

## ⚠️ Die Unterscheidung merken

```
PRINZIP (🔒):
"Muss ich das machen?"
→ JA, immer.

DEFAULT (🔧):
"Sollte ich das machen?"
→ JA, außer du hast einen guten Grund UND dokumentierst ihn.

FAUSTREGEL:
- Wenn es um KONSISTENZ geht → Prinzip (immer)
- Wenn es um STIL geht → Default (projekt-spezifisch)
- Wenn es um ACCESSIBILITY geht → Prinzip (immer)
- Wenn es um ÄSTHETIK geht → Default (projekt-spezifisch)
```

---

## Beispiele

### Beispiel 1: Fashion Brand

```
Brand: Luxuriös, klassisch, symmetrisch

Defaults überschrieben:
- Layout: Zentriert (statt asymmetrisch)
- Headlines: Zentriert (statt linksbündig)
- Kreativität: 1 Pattern (statt 3) – subtiler Eleganz
- Farben: Schwarz/Weiß/Gold – keine bunten Akzente

Prinzipien eingehalten:
- Konsistenz: Alle Headlines gleich behandelt ✓
- Accessibility: 16px minimum ✓
- Dokumentation: _design-decisions.md erstellt ✓
```

### Beispiel 2: Tech Startup

```
Brand: Mutig, innovativ, disruptiv

Defaults beibehalten:
- Layout: Asymmetrisch ✓
- Kreativität: 4 Patterns (mehr als Default)
- Farben: Satt, 100% ✓

Defaults überschrieben:
- Italic: Für ganze Statements (Editorial-Stil)

Prinzipien eingehalten:
- Konsistenz: Alle PROCESS-Sections identisch ✓
- Accessibility: 16px minimum ✓
```

### Beispiel 3: Bank/Versicherung

```
Brand: Seriös, vertrauenswürdig, konservativ

Defaults überschrieben:
- Layout: Symmetrisch/Zentriert
- Kreativität: 1 Pattern (nur Hero)
- Farben: Gedeckt, wenig Kontrast
- Rhythm: Konstant (keine LOUD-Sections)

Prinzipien eingehalten:
- Konsistenz: Strikt durchgezogen ✓
- Accessibility: 16px minimum ✓
- Dokumentation: Alle Abweichungen begründet ✓
```
