# Pre-Launch Checklist

**Validate before marking complete.**

---

## ⛔ STOP-REGEL (VOR ALLEM ANDEREN)

```
Hast du Code geschrieben OHNE dass diese Schritte erledigt sind?

1. KREATIVES BRIEFING ERSTELLT?
   □ Elevator-Pitch: "Das ist die Website wo ___"
     → Beschreibt ein ERLEBNIS, nicht den Inhalt?
     → Ist KONKRET, nicht "modern und clean"?
     
   □ Kreative Provokation beantwortet?
     → "Was würde ein Template NIEMALS tun?" → ___
     → "Wo denkt der User 'oh, interessant'?" → Section #___
     
   □ Anti-Briefing ausgefüllt?
   
   □ Mindestens 2 Referenzen mit "Was übernehmen / Was nicht"?
   
   □ DREI Varianten (A/B/C)?
     → Unterscheiden sich WIRKLICH (nicht nur Farben)?
     → Haben unterschiedliche Section-Strukturen?

2. USER HAT VARIANTE GEWÄHLT?
   □ Du hast gewartet, nicht selbst entschieden?

3. _design-decisions.md ALS DATEI EXISTIERT?
   □ Im Projekt, nicht nur im Chat?

4. KREATIVITÄTS-VALIDIERUNG BESTANDEN?
   □ Elevator-Pitch wäre peinlich langweilig zu sagen? → Nochmal!
   □ Drei Varianten könnte man nicht unterscheiden? → Nochmal!
   □ Kein "oh, interessant" Moment? → Nochmal!

→ NEIN bei irgendeinem? → STOPPE SOFORT. Überarbeiten.
→ "Technisch korrekt aber langweilig" ist ein FEHLER.
```

---

## 🎯 KREATIVES BRIEFING CHECK (VOR DEM DESIGN)

```
□ Elevator-Pitch ist KONKRET und ERLEBNIS-BASIERT?
  "Das ist die Website wo ________________."
  
  ❌ SOFORT NOCHMAL:
  - "...wo wir Services zeigen"
  - "...die modern und professionell ist"
  - "...mit gutem UI/UX"
  
  ✓ GUT:
  - "...wo die Headline diagonal über 3 Zeilen stürzt"
  - "...wo mitten auf der Seite horizontal gescrollt wird"
  - "...wo alles schwarz wird bevor ein Wort erscheint"

□ Kreative Provokation beantwortet?
  □ "Was würde ein Template NIEMALS tun?" → ___
  □ "Wo scrollt der User und denkt 'interessant'?" → Section #___
  □ "Was ist DER Screenshot den man machen würde?" → Section #___

□ Anti-Briefing ausgefüllt?
  □ Standard-Landingpage vermeiden?
  □ Template-Look vermeiden?
  □ "Sauber aber langweilig" vermeiden?
  □ Projektspezifische No-Gos definiert?

□ Visuelle Referenzen vorhanden?
  □ Mindestens 2 Referenzen?
  □ "Was übernehmen" KONKRET definiert (nicht "alles")?
  □ "Was NICHT übernehmen" definiert?

□ DREI Varianten erstellt die sich WIRKLICH unterscheiden?
  □ Variante A (Sicher)?
  □ Variante B (Mutig)?
  □ Variante C (Experimentell)?
  □ Jede hat ein anderes kreatives Element?
  □ Jede hat eine andere Section-Struktur?
  □ User hat gewählt (nicht du)?
```

---

## 🎨 KREATIVE PATTERNS CHECK

```
□ Patterns aus Briefing in _design-decisions.md dokumentiert?
  □ Der Überraschungsmoment: _______________
  □ Pattern 1: _______________ → Section [#]
  □ Pattern 2: _______________ → Section [#]
  □ Pattern 3: _______________ → Section [#]

□ Der "Bruch" definiert?
  [Wo bricht das Design aus dem System aus?]
  [Passt zum Elevator-Pitch?]

□ Patterns sind KONKRET, nicht vage?
  ❌ "Interessantes Layout"
  ✓ "Horizontaler Scroll zwischen Section 4 und 5"

→ Siehe: references/creative-patterns.md
```

---

## 📐 SECTION-DESIGN CHECK (🔒 PRINZIP)

```
⛔ DIESES PRINZIP GILT IMMER – KEINE AUSNAHMEN

KONSISTENZ-CHECK:
□ Typografie-System definiert und durchgezogen?
  □ Headline-Größe überall gleich?
  □ Body-Größe überall gleich?
  □ Label-Styling überall gleich?
  □ Nur Regular + Bold (keine Zwischenstufen)?

□ Größen-Kontrast sichtbar?
  □ Mindestens 1.5x Unterschied zwischen Stufen?
  □ Nicht 16px → 18px → 20px (zu nah)?

□ Label + Value Pattern konsistent?
  □ Label IMMER über Value (nie daneben)?
  □ Label-Styling überall identisch?

TEMPLATE-CHECK:
□ Section-Templates gewählt? (3-5 pro Projekt)
  □ STRUKTUR (Spalten, Listen, Linien)
  □ STATEMENT (Whitespace, zentriert)
  □ REPEATING (gleiche Items, Linien-Trenner)
  □ GRID (Bilder, Portfolio)
  □ INTERAKTIV (Navigation + Detail)

□ Gleichwertige Sections = Identisches Template?

→ Siehe: references/section-design.md (WICHTIG!)
→ Siehe: references/section-system.md
```

---

## ✏️ TYPOGRAPHY-AUSZEICHNUNGEN CHECK (🔧 DEFAULTS)

```
Diese haben Defaults, können aber überschrieben werden.

□ Italic-Verwendung festgelegt?
  - [ ] Default: Einzelne Wörter
  - [ ] Editorial: Ganze Zitate → Begründung: ___________

□ Bold-Verwendung festgelegt?
  - [ ] Default: Sparsam
  - [ ] Prominent → Begründung: ___________

□ Uppercase-Verwendung festgelegt?
  - [ ] Default: Nur Meta/Labels
  - [ ] Als Stilmittel → Begründung: ___________

□ Alle Abweichungen in _design-decisions.md dokumentiert?

→ Siehe: references/typography.md
→ Siehe: references/regel-hierarchie.md
```

---

## 📄 ERSTE FRAGE: Existiert _design-decisions.md als DATEI?

```
□ _design-decisions.md existiert als Datei im Projekt
  → NICHT nur im Chat gezeigt
  → Liegt in Projekt-Root oder /.claude/
  
□ Datei enthält:
  → Brand-Kern
  → Global Settings (Grid, Typo, Farben, Animation)
  → Section Rhythm Map (BREATHING/LOUD/DENSE/SPLIT)
  → ASCII-Layouts für jede Section
  → Kreativitäts-Entscheidung (Überraschungsmoment, Pattern, Bruch)
  → Projektspezifische Anti-Patterns

□ User hat die DATEI reviewed (nicht nur Chat-Output)

WENN NEIN → STOP → Datei erstellen → Dann erst weiter
```

---

## 📊 SECTION RHYTHM CHECK

```
□ Section Rhythm Map erstellt?
□ Nie mehr als 2x gleicher Rhythm hintereinander?
  → BREATHING BREATHING BREATHING = ❌
  → BREATHING LOUD DENSE BREATHING = ✓

□ Mindestens 1x BREATHING Section?
□ Mindestens 1x LOUD Section?
□ Variation begründet (nicht zufällig)?

Rhythm-Typen:
- BREATHING = viel Whitespace, Statement
- LOUD = dominantes Element, edge-to-edge
- DENSE = viele Elemente, Information
- SPLIT = zwei Hälften, Kontrast
```

---

## 📐 ASCII-LAYOUT CHECK

```
□ Jede Section hat ein ASCII-Layout VOR dem Coden?
□ ASCII zeigt Grid-Positionen (col-start, col-span)?
□ ASCII zeigt kreative Technik (Offset, Bleed, Diagonal)?
□ Animation ist notiert?

Beispiel:
┌────────────────────────────────────────┐
│   Headline Zeile 1                     │
│          Headline Zeile 2              │  ← Diagonal!
│                 Headline Zeile 3       │
│   [CTA]                                │
└────────────────────────────────────────┘
Grid: col-2, col-3, col-4 (staggered)
Animation: Zeilen staggered reveal
```

---

## 🖥️ Claude Code Reminder

```
PLAN MODE für Planung:
□ Shift+Tab+Tab → Plan Mode aktiviert
□ ultrathink für Global Settings genutzt
□ Plan reviewed und approved
□ _design-decisions.md DATEI erstellt (nicht nur Chat!)
□ Shift+Tab → Plan Mode verlassen vor Implementierung

THINKING KEYWORDS:
□ ultrathink für Brand-Kern → Global Settings
□ megathink für komplexe Sections
□ think für einfache Entscheidungen
```

---

## ⛔ PRE-CODE GATE (VOR JEDER SECTION)

**STOP. Bevor du codest, prüfe:**

```
□ _design-decisions.md existiert als DATEI und ist KOMPLETT
□ <thinking> für diese Section ist dokumentiert
□ Kleinstes Text-Element ≥ 16px / 1rem
□ Mehr als 2 Grid-Spalten genutzt
□ Layout ist ASYMMETRISCH (nicht zentriert)
□ Animation aus NARRATIV abgeleitet (nicht aus Katalog)
□ Button-Style ist CONTENT-DRIVEN (nicht Default)
□ Hero-Statement als EINE Einheit (nicht Headline + Subtext)
□ Farbstrategie ist aus Brand-Kern abgeleitet
```

**Wenn NEIN → STOP → Korrigieren → Dann erst coden.**

---

## ⚠️ Training-Default Check

**Erwischst du dich bei einem dieser Defaults?**

```
□ Zentriertes Layout? → STOP → Asymmetrisch machen
□ Alles in 1-2 Spalten? → STOP → Grid nutzen
□ Meta-Text < 16px? → STOP → Vergrößern
□ Pill-Buttons ohne Grund? → STOP → Content-driven entscheiden
□ Headline + Subtext getrennt? → STOP → Als Einheit behandeln
□ Blur-Fade ohne Narrativ-Bezug? → STOP → Passenden Effekt wählen
□ Farben ohne übergeordnete Strategie? → STOP → Erst Brand-Kern → Farbableitung
```

---

## 🔧 Global Settings Check

**Alle Global Settings EINMAL festgelegt und durchgezogen?**

```
□ Brand-Kern definiert (ein Wort/Satz)
□ Grid: Spalten, Gutter, Margins → aus Brand-Kern abgeleitet
□ Typografie: Fonts, Größen-System → aus Brand-Kern abgeleitet
□ Farben: Palette → aus Brand-Kern abgeleitet
□ Layout-Prinzipien: Asymmetrie, Verankerung → aus Brand-Kern abgeleitet
□ Navigation: Konzept, Position, Items → aus Brand-Kern abgeleitet
□ Footer: Struktur, Stil → folgt Global Settings
□ Spacing: Basis-Einheit, Section-Spacing → konsistent
□ Animation: Charakter, Easing, Durations → aus Brand-Kern abgeleitet

WICHTIG:
□ Keine Section weicht von Global Settings ab
□ Keine willkürlichen Zusatzfarben
□ Keine abweichenden Fonts/Größen
□ Footer nutzt dasselbe System wie Rest
```

---

## Awwwards Scoring Reminder

| Criterion | Weight |
|-----------|--------|
| Design | 40% |
| **Usability** | **30%** |
| Creativity | 20% |
| Content | 10% |

---

## Content Analysis

```
□ Statement-word identified
□ Narrative arc understood (if applicable)
□ Loud/quiet moments marked
□ Visual opportunities identified
```

---

## Layout

```
Grundstruktur:
□ NO max-width containers
□ Asymmetric positioning
□ At least one element bleeds beyond viewport
□ Headlines in bottom third (not centered)
□ Split-screens are 60/40 or 70/30 (not 50/50)
□ Generous section spacing (80–200px)

Section-Variation:
□ Jede Section nutzt mindestens 1 Variations-Hebel
□ Spalten-Start variiert (nicht alles bei Spalte 1)
□ Vertikale Position variiert (top/center/bottom)
□ Breathing-Sections vorhanden (nur 1 Element)
□ Gleichwertige Elemente exakt gleich behandelt
□ Variation ist BEGRÜNDET (nicht willkürlich)
```

---

## Mut und Kontraste (FUNDAMENTALES PRINZIP)

```
Haltung:
□ Hat das Design Mut, Haltung, Selbstbewusstsein?
□ Oder ist es weichgespült, vorsichtig, mittelmutig?

Kontraste:
□ Typografie: Gibt es echte Größenunterschiede?
□ Farbe: Gibt es echte Farbkontraste?
□ Rhythm: Gibt es Breathing vs. Dense?
□ Layout: Gibt es Spannung durch Positionierung?

Vollflächenfarben (HÄUFIGER FEHLER):
□ Ist die Farbfläche wirklich edge to edge (100vw)?
□ Oder hat sie padding/margin die weißen Rand erzeugen?
□ Berührt die Farbe den Viewport-Rand?
□ Content hat eigenes Padding, nicht die Fläche selbst?

Farbe allgemein:
□ Wenn Pastell/transparent: Bewusst gewählt und begründet?
□ Ist "weich" hier Absicht oder Angst-Default?

Check:
□ Wo ist das Design mutig?
□ Wo könnte es mutiger sein?
□ Ist "weich" an jeder Stelle begründet?
```

## Typography

```
Design-Basis:
□ Für 1920x1080px designed und geprüft
□ Text läuft nicht über, passt in den Viewport

Prinzip: Mut braucht Raum
□ Große Headlines: Haben sie genug Spalten?
□ Eingezwängte Typografie: Ist das Absicht?

Prinzip: Lesbarkeit ist funktional
□ Mehrzeilige Texte: Gut lesbar?
□ Lange Zitate: Linksbündig erwogen?
□ Zentriert: Nur bei 1-2 Zeilen?

Prinzip: Textlänge informiert Behandlung
□ Kurztext (1-3 Sätze): Größer behandelt?
□ Langtext (4+ Sätze): Lesbar? Serif erwogen?
□ Funktion bestimmt Behandlung?

Prinzip: Form folgt Funktion
□ Was soll der Text tun?
□ Passt die Behandlung zur Funktion?

Größen-System:
□ Größen-Unterschiede sichtbar?
□ Nicht zu viele ähnliche Stufen?
□ Passt 10rem bei 1920px? (Nur für kurze Wörter?)

Konsistenz:
□ Gleiche Elemente = gleiche Behandlung?
□ Unterschiede begründet?
□ Uppercase mit letter-spacing?

Grundregeln:
□ Minimum text size: 16px / 1rem
□ Langtext max-width: ~65ch
□ Max 2 font families
```

---

## Color

```
Strategie:
□ Brand-Kern identifiziert
□ Farbstrategie aus Brand-Kern abgeleitet
□ Palette festgelegt (Background, Text, Akzent)
□ Keine willkürlichen Zusatzfarben

Anwendung:
□ ONE strategy, überall durchgezogen
□ Akzent nur für CTAs/Interaktion
□ State colors konsistent (●/○ oder filled/outline)
□ Section-Übergänge sind hard cuts (keine Gradients)
```

---

## Rhythm

```
□ Sections alternate density (breathing ↔ dense)
□ At least 1–2 statement sections
□ Color changes between major sections
□ Hero is BREATHING, not DENSE
□ Footer has visual weight
□ No two adjacent sections identical in treatment
```

---

## UI Consistency

```
□ ONE border-radius value everywhere
□ ONE animation curve everywhere
□ ONE animation duration (or consistent set)
□ Consistent hover states
□ Max 4–5 nav items
□ Button style consistent (typically pill)
```

---

## Usability (30% of Score!)

```
Die 4 Grundprinzipien:
□ User weiß immer wo er ist (aktiver State, Breadcrumbs)
□ User-Journey durchdacht (Woher? Wohin? Primäre Aktion?)
□ Erwartungen respektiert (Logo→Home, Konventionen)
□ Feedback auf jede Aktion (Hover, Click, Loading, Success/Error)

Navigation:
□ User knows where they are (active state)
□ User knows what's clickable
□ Logo → Home
□ Navigation always reachable

Interaction:
□ All hover states defined
□ Click feedback (button press, state change)
□ Loading states für async Aktionen
□ Forms have labels (not just placeholders)
□ Error messages are helpful (was + wie beheben)
□ Success messages bestätigen Aktion

Readability:
□ Contrast at least 4.5:1
□ Line length max 80 characters
□ Body text at least 16px
□ Clear heading hierarchy

Mobile:
□ Touch targets at least 44px
□ No hover-dependent features
□ No layout shift after load
```

---

## Technical (Developer Award)

```
Performance:
□ Lighthouse Performance > 80 (ideal: 90+)
□ Images optimized (WebP, lazy loading)
□ CSS/JS minified
□ No render-blocking resources

Mobile/RWD:
□ Works on all breakpoints
□ Tested on real devices
□ Viewport meta correct

SEO/Semantics:
□ Semantic HTML5 elements
□ Unique title per page
□ Meta description per page
□ Alt texts for images
□ Open Graph tags

Accessibility:
□ Keyboard navigable
□ Focus states visible
□ prefers-reduced-motion respected
□ ARIA where needed
□ Lighthouse Accessibility > 90
```

---

## Content-Organisation

```
□ Nicht alles untereinander gestapelt
□ Bei viel gleichwertigem Content: kreative Präsentation erwogen
□ Horizontal Scroll, Karussell, Masonry wo sinnvoll
□ Organisation unterstützt die Aussage
□ Mobile Fallback bedacht
```

---

## Animation

```
Animation Concept (Narrativ → Effekt):
□ Zentrale Metapher identifiziert
□ Bewegungs-Charakter definiert (organisch/mechanisch/präzise/fließend)
□ Effekte aus Narrativ abgeleitet, nicht aus Katalog gepickt
□ Anti-Effekte definiert (was passt NICHT zum Narrativ)
□ Alle Animationen erzählen dieselbe Geschichte

Grundhaltung:
□ Seite ist lebendig, nicht statisch
□ Aber subtil, nicht überladen
□ 80% Standard-Animation, 15% aufwändiger, 5% "Moment"

Easing:
□ Keine linearen Animationen (außer Marquee)
□ Custom Bezier-Kurve definiert
□ EINE Kurve konsistent für ganze Seite
□ Bewegung fühlt sich organisch an

Page-Load:
□ Seite hat Reveal-Effekt (nicht sofort alles sichtbar)
□ Nach Reveal: Staggered Hero-Animation
□ Timing insgesamt < 2 Sekunden

Standard-Fälle:
□ Smooth Scroll implementiert (Lenis o.ä.)
□ Sticky Navigation (fixed oder hide/show)
□ Image Loading (blur-up, fade-in, skeleton)
□ Scroll Reveal auf Sections (fade, slide)
□ Page Transitions (Barba.js, Swup, oder native)
□ Custom Cursor (wenn passend zur Marke)
□ Magnetische Buttons (für wichtige CTAs)
□ Variable Fonts (für Hero/Statement, wenn vorhanden)
□ Marquee/Ticker wenn passend
□ Text-Reveal für wichtige Headlines
□ Parallax sparsam (max 1-2 Elemente)

Spezifisch:
□ Hero hat staggered reveal
□ Statement-Sections haben besonderen Moment
□ Bilder haben Load-Animation
□ Zahlen haben Count-Up (wenn passend)

Technisch:
□ Only transform and opacity animated
□ 60fps stable
□ prefers-reduced-motion respected
□ Timing feels cohesive (gleiche Dauer, gleiche Easing)
```

---

## Final Check

```
□ Every design choice is intentional
□ Nothing decorative without function
□ Couldn't be mistaken for a template
□ Statement-word is memorable
□ Rhythm creates visual journey
□ Consistent from first pixel to last
□ Usability tested (can someone navigate without instructions?)
□ Technical requirements met (Lighthouse scores)
```

---

## The Question

**"Would this win an Awwwards Site of the Day?"**

If you hesitate → Review anti-patterns and iterate.

**Remember:** Design is 40%, but Usability is 30%. Both must be excellent.
