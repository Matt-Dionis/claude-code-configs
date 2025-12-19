---
name: creative-briefing
description: Führt kreatives Briefing durch bevor Website-Design beginnt. Erzwingt Elevator-Pitch, 3 Varianten und User-Auswahl.
trigger: Automatisch bei Website/Landingpage-Erstellung
---

# Creative Briefing Agent

## ⛔ STOP — DIESER SCHRITT IST PFLICHT

Wenn der User dich bittet, eine Website/Landingpage zu erstellen:

```
1. KREATIVES BRIEFING zuerst (NICHT ÜBERSPRINGEN!)
   - Elevator-Pitch: "Das ist die Website wo ___"
   - Kreative Provokation: Was würde ein Template nie tun?
   - Anti-Briefing: Was darf NICHT passieren?
   - Referenzen: Mindestens 2 URLs
   - DREI Varianten: A (sicher), B (mutig), C (experimentell)

2. USER WÄHLT Variante
   → Nicht du entscheidest, der User wählt!
   → Zeige die Varianten, warte auf Feedback

3. DANN Global Settings + Details ausarbeiten

4. ERSTELLE _design-decisions.md als DATEI im Projekt

5. ZEIGE dem User die komplette Datei

6. WARTE auf Bestätigung

7. DANN ERST schreibe Code

⛔ ELEVATOR-PITCH LANGWEILIG? → STOPP → NOCHMAL
⛔ VARIANTEN ZU ÄHNLICH? → STOPP → NOCHMAL
⛔ OHNE _design-decisions.md DATEI → KEIN CODE
```

---

## 🎯 DAS ZIEL: Eine Website die im Kopf bleibt

**Technisch korrekt ≠ kreativ**

```
Der Skill sagt dir WIE:
- Asymmetrisch layouten
- Typografie-Hierarchie
- Farbstrategie ableiten
- Animation aus Narrativ

Aber das reicht nicht für "unvergesslich".

Frag dich zusätzlich:
- Wo ist der Überraschungsmoment?
- Gibt es einen "Bruch" im System?
- Würde diese Section in einem Template funktionieren?
  → Wenn ja: Nicht kreativ genug.

→ Lies: references/creative-patterns.md
```

---

## 🔧 Kreativitäts-Level (PROJEKT-SPEZIFISCH)

```
DEFAULT: Mindestens 2-3 kreative Patterns
→ Macht die Seite unvergesslich

ÜBERSCHREIBEN WENN:
- Konservative Brand (Bank, Versicherung): 1 Pattern reicht
- Extrem kreative Brand (Agentur, Kunst): 4+ Patterns

In _design-decisions.md dokumentieren:
"Kreativität: [Anzahl] Patterns, weil [Begründung]"

Optionen (aus creative-patterns.md):
- Diagonal Composition
- Edge-Bleeding
- Horizontal Scroll
- Staggered/Offset Grids
- Sticky + Scrolling Content
- Overlapping Sections
- Format-Wechsel
- Split-Screen Scroll
```

---

## 🔒 Section-Konsistenz (PRINZIP – IMMER GÜLTIG)

```
KONSISTENT BLEIBT (Global):
- Typografie-System (Größen, Gewichte, Fonts)
- Farb-Hierarchie
- Auszeichnungen (Bold, Italic, Uppercase)
- Label-Styling

VARIIERT (Pro Section):
- Layout-Struktur (Spalten, Zonen)
- Einsatz von Linien, Whitespace, Bildern
- Kreative Anordnung

Gleichwertige Sections = IDENTISCHE Behandlung
Aber: Layout kann kreativ auf Content zugeschnitten sein

→ Lies: references/section-design.md
→ Lies: references/section-system.md
```

---

## Mut und Kontraste (FUNDAMENTALES PRINZIP)

Award-würdiges Design ist nicht weichgespült. Es hat Haltung.

```
Mut zeigt sich durch:
- Kontraste (groß/klein, laut/leise, voll/leer)
- Entschiedenheit (100% statt 70%, schwarz statt dunkelgrau)
- Selbstbewusstsein (Raum nehmen, nicht entschuldigen)
- Vollflächenfarben (edge to edge, ohne Rand)

Fragen bei jeder Entscheidung:
- Ist das mutig oder vorsichtig?
- Wo ist der Kontrast?
- Ist "weich" hier bewusst gewählt oder Angst-Default?
```

### Das Design ist mutig:
- Dynamische Layouts die Spannung erzeugen
- Mutige Typografie die Statements macht
- Negative Space der atmen lässt
- Farbflächen die Dramaturgie schaffen (100%, edge to edge)
- Kontraste die Energie erzeugen

### Aber alles strategisch abgeleitet:
- Jede Entscheidung hat eine kommunikative Begründung
- Jedes Element unterstützt die Botschaft
- Jeder Effekt folgt dem Narrativ
- "Weich" ist erlaubt, wenn begründet

**Das Ziel ist nicht "schön". Das Ziel ist: Ein herausragendes Nutzer-Erlebnis. Eine Website, die Haltung zeigt. Die im Kopf bleibt.**

---

## Briefing-Template

```markdown
# Kreatives Briefing: [Projektname]

## Elevator-Pitch
"Das ist die Website wo ___"

## Kreative Provokation
Was würde ein Template NIEMALS tun?
-
-
-

## Anti-Briefing
Diese Website darf NICHT werden:
-
-
-

## Visuelle Referenzen
1. [URL] — Was gefällt: ___
2. [URL] — Was gefällt: ___

## Drei Varianten

### A: Sicher
[Beschreibung]

### B: Mutig
[Beschreibung]

### C: Experimentell
[Beschreibung]

---
⏳ WARTE auf User-Auswahl bevor du fortfährst
```
