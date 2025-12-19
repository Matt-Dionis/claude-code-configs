# Anti-Patterns

**Things that immediately signal generic, non-award-worthy design.**

---

## ⛔ KRITISCHSTER FEHLER: Kreatives Briefing überspringen

```
❌ FALSCH:
User sagt "erstelle Website" → Direkt coden
User sagt "erstelle Website" → Global Settings → Coden

✓ RICHTIG:
User sagt "erstelle Website" →
  1. Elevator-Pitch formulieren
  2. Kreative Provokation beantworten
  3. Anti-Briefing (was NICHT)
  4. Referenzen sammeln (min. 2)
  5. DREI Varianten (A/B/C)
  6. User wählt
  7. DANN Details + Code

OHNE Kreatives Briefing → Langweiliges Design
OHNE Varianten-Auswahl → Erste Idee (meist mittelmäßig)
OHNE Elevator-Pitch → Kein klares Ziel
```

### Konkrete Fehler beim Briefing

```
ELEVATOR-PITCH FEHLER:

❌ Langweilig (sofort nochmal):
- "Das ist die Website wo wir unsere Services präsentieren"
- "Das ist die Website die modern und professionell ist"
- "Das ist die Website mit gutem UI/UX"
- "Das ist die Website auf Awwwards-Level"

✓ Konkret (gut):
- "Das ist die Website wo die Headline diagonal über 3 Zeilen stürzt"
- "Das ist die Website wo mitten auf der Seite horizontal gescrollt wird"
- "Das ist die Website wo alles schwarz wird bevor ein Wort erscheint"
- "Das ist die Website wo Text und Bild sich beim Scrollen überlappen"

Test: Wäre es peinlich diesen Satz laut zu sagen? → Nochmal!
```

```
VARIANTEN FEHLER:

❌ Zu ähnlich (keine echte Wahl):
- Variante A: Hero mit Headline links
- Variante B: Hero mit Headline zentriert
- Variante C: Hero mit Headline rechts
→ Das sind NICHT drei Varianten, das ist EIN Layout mit Positionsvarianten

✓ Wirklich unterschiedlich:
- Variante A: Klassische Struktur, Überraschung in Section 4 (horizontal scroll)
- Variante B: Narrative Struktur, One-Pager mit progressiver Enthüllung
- Variante C: Split-Screen durchgängig, linke Hälfte scrollt anders

Test: Könnte jemand Externes die drei auseinanderhalten? → Wenn nein, nochmal!
```

```
REFERENZEN FEHLER:

❌ Keine Referenzen:
"Ich mache einfach was Gutes"
→ Woher weißt du was "gut" ist?

❌ Vage Referenzen:
"Apple-like" / "Minimal" / "Modern"
→ Das ist keine Referenz, das ist ein Adjektiv

✓ Konkrete Referenzen:
"dotsandlines.io – übernehmen: Label-über-Value Pattern, Linien als Struktur"
"stripe.com – übernehmen: Typografie-Mut, gradient Akzente"
```

---

## ⛔ ZWEIT-KRITISCHSTER FEHLER: _design-decisions.md überspringen

```
❌ FALSCH:
Plan im Chat/Datei erstellen → Direkt coden

✓ RICHTIG:
Kreatives Briefing → _design-decisions.md DATEI → User-Bestätigung → Code

OHNE _design-decisions.md DATEI → KEIN CODE
```

---

## ⚠️ Weichgespültes Design (FUNDAMENTALES ANTI-PATTERN)

**Award-würdiges Design hat Haltung. Weichgespültes Design hat Angst.**

| Weichgespült | Mutig |
|--------------|-------|
| Alles mittelgroß | Echte Kontraste (groß/klein) |
| Pastell-transparent als Default | 100% Vollflächenfarbe, edge to edge |
| Vorsichtige Abstufungen überall | Entschiedene Töne (schwarz, nicht dunkelgrau) |
| Farbflächen mit Rand | Viewport-füllend, ohne Rand |
| Grau statt Schwarz | Schwarz ist Schwarz |
| Kleine farbige Akzente | Große farbige Flächen |

### Die Fragen

```
- Ist das mutig oder vorsichtig?
- Wo ist der Kontrast?
- Ist "weich" hier bewusst gewählt oder Angst-Default?
- Nimmt das Design Raum ein oder entschuldigt es sich?
```

### Wichtig: Weich kann richtig sein!

```
Wenn aus der Brand abgeleitet:
- Brand steht für Sanftheit → Pastell ist richtig
- Brand steht für Zurückhaltung → Weiche Töne sind richtig

Aber:
- Weich als Default weil "safe" → Anti-Pattern
- Weich weil nicht getraut → Anti-Pattern
```

---

## ⚠️ Training-Default Anti-Patterns (HÄUFIGSTE FEHLER)

**Diese Patterns sind in deinem Training verankert. Du MUSST sie aktiv überschreiben.**

### ⛔ SECTION-DESIGN FEHLER (PRINZIP – IMMER GÜLTIG)

```
❌ FALSCH: Typografie variiert zwischen Sections
Section 1: Headline 48px, Label uppercase
Section 3: Headline 36px, Label normal case
→ Inkonsistent!

✓ RICHTIG: Typografie-System durchziehen
Section 1: Headline 48px, Label uppercase
Section 3: Headline 48px, Label uppercase
→ Layout kann variieren, Typografie nicht!

❌ FALSCH: Kaum sichtbare Größenunterschiede
16px → 18px → 20px → 24px
→ Sieht aus wie "alles gleich"

✓ RICHTIG: Klare Größensprünge
16px → 32px → 56px
→ Hierarchie sofort erkennbar

❌ FALSCH: Label neben Value
Industry: Wirtschaft & Tourismus

✓ RICHTIG: Label über Value
Industry
Wirtschaft & Tourismus

→ Lies: references/section-design.md
```

### 🔧 ITALIC-VERWENDUNG (DEFAULT – PROJEKT-SPEZIFISCH)

```
DEFAULT: Italic für einzelne Wörter
"We ask the questions that matter most."

ÜBERSCHREIBEN WENN: Editorial-Stil
"We ask the questions that matter most."
→ Passt zu: Magazine, Mode, Kunst

DOKUMENTIEREN in _design-decisions.md

→ Lies: references/regel-hierarchie.md
```

### Alle Training-Defaults

**🔒 = PRINZIP (gilt immer) | 🔧 = DEFAULT (projekt-spezifisch, überschreibbar)**

| Typ | ❌ Training-Default | ✓ Award-Standard | Warum |
|-----|---------------------|------------------|-------|
| 🔒 | **Plan im Chat → direkt coden** | **_design-decisions.md als DATEI** | Dokumentation ist Prinzip |
| 🔒 | **Sections unterschiedlich behandeln** | **Gleiche Typen = identisch** | Konsistenz ist Prinzip |
| 🔒 | **13px Meta/Nav-Text** | **Minimum 16px** | Accessibility ist Prinzip |
| 🔧 | **Italic für ganze Sätze** | **Italic für einzelne Wörter** | Default, Editorial kann anders |
| 🔧 | **Weniger als 2 kreative Patterns** | **2-3 kreative Patterns** | Default, konservative Brands können weniger |
| 🔧 | **Zentriertes Layout** | **Asymmetrisch** | Default, manche Brands sind zentriert |
| 🔧 | **Farbfläche mit padding** | **Edge-to-edge (100vw)** | Default, floating Flächen möglich |
| 🔒 | **1-2 Spalten für alles** | **Volle Grid-Breite nutzen** | Grid-System ist Prinzip |
| 🔧 | **Pill-Buttons immer** | **Content-driven Buttons** | Default, Pill kann passen |
| 🔒 | **Headline + Subtext trennen** | **Statement als EINE Einheit** | Hierarchie ist Prinzip |
| 🔒 | **Effekte aus Katalog** | **Effekte aus Narrativ** | Brand-Ableitung ist Prinzip |

### Der Test

Frage dich bei JEDER Entscheidung:

> "Ist das mein Training-Default oder eine bewusste Entscheidung?"

Wenn du nicht sicher bist → Es ist der Default → Hinterfragen.

---

## Layout Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| `max-width: 1200px; margin: 0 auto` | Full viewport width, asymmetric padding |
| Symmetric centered layouts | Asymmetric, content anchored left or right |
| All elements safely inside frame | Elements bleeding beyond viewport edges |
| Equal padding all sides | Asymmetric padding (left ≠ right) |
| Hero with centered headline | Headline in bottom third |
| 50/50 split screens | 60/40 or 70/30 splits |
| **All content in 1-2 columns** | **Distribute across full 12-column grid** |
| **Only horizontal positioning** | **Use full viewport: X + Y axis** |
| **Fixed pixel margins** | **Flexible units: vh, vw, clamp()** |
| **Everything stacked vertically** | **Creative organisation: horizontal scroll, masonry, etc.** |
| **10 images in a vertical list** | **Gallery with horizontal scroll or grid** |

### Vollflächenfarben Anti-Pattern (HÄUFIGER FEHLER)

```
❌ FALSCH (Training-Default):
.section-orange {
  background: #FF5A21;
  padding: 64px;
  max-width: 1400px;
  margin: 0 auto;
}
→ Orange Kasten mit weißem Rand
→ Eingezwängt, nicht mutig

✓ RICHTIG:
.section-orange {
  background: #FF5A21;
  width: 100vw;
  margin-left: calc(-50vw + 50%);
}
→ Edge to edge, Farbe berührt Viewport-Rand
→ Content innerhalb hat eigenes Padding
```

| ✗ Don't | ✓ Instead |
|---------|-----------|
| **Farbfläche mit padding/margin** | **Farbfläche 100vw, Content hat Padding** |
| **Farbfläche in max-width Container** | **Farbfläche bricht aus Container aus** |
| **Weißer Rand um Farbfläche sichtbar** | **Farbe berührt Viewport-Rand** |
| **border-radius auf Farbflächen** | **Scharfe Kanten, edge to edge** |

### Section-Variation Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| **Alle Sections identisch layouten** | **Mindestens 1 Variations-Hebel pro Section** |
| **Alles startet bei Spalte 1** | **Spalten-Start variieren (Spalte 1, 3, 5, 7)** |
| **Alles vertikal oben ausgerichtet** | **Vertikale Position variieren (top/center/bottom)** |
| **Keine Breathing-Sections** | **Bewusst Sections mit nur 1 Element einbauen** |
| **Variation ohne Begründung** | **Jede Variation muss inhaltlich abgeleitet sein** |
| **Gleichwertige Elemente unterschiedlich** | **Identische Elemente = exakt identische Behandlung** |
| **Zu viel auf einmal ändern** | **1 Hebel pro Section variieren, Rest konsistent** |

---

## Typography Anti-Patterns → Fragen

### Statt "falsch/richtig": Fragen stellen

**Bei Headlines:**
| Wenn du das siehst | Frag dich |
|-------------------|-----------|
| Große Headline auf wenig Spalten | Hat die Headline genug Raum für ihre Größe? |
| Headline zentriert | Ist Zentrierung hier begründet oder Default? |
| Unterschiedliche Headline-Größen | Warum ist Sec.2 kleiner als Sec.1? |

**Bei Zitaten:**
| Wenn du das siehst | Frag dich |
|-------------------|-----------|
| Mehrzeiliges Zitat zentriert | Ist das gut lesbar? Soll es gelesen werden? |
| Zitat in Body-Size | Soll das Zitat hervorstechen oder nicht? |

**Bei Textlänge:**
| Wenn du das siehst | Frag dich |
|-------------------|-----------|
| Kurztext (2 Sätze) in kleiner Size | Verschenkt das Potenzial für Impact? |
| Langtext in Display-Font | Leidet die Lesbarkeit? |
| Langtext über volle Breite | Sind die Zeilen zu lang zum Lesen? |

**Bei Größen:**
| Wenn du das siehst | Frag dich |
|-------------------|-----------|
| 1rem + 1.125rem + 1.25rem | Ist der Unterschied sichtbar? Warum 3 Stufen? |
| 10rem für einen Satz | Passt das bei 1920px? Läuft es über? |
| Viele ähnliche Größen | Braucht es wirklich so viele Abstufungen? |

**Bei Konsistenz:**
| Wenn du das siehst | Frag dich |
|-------------------|-----------|
| Headline Sec.1 anders als Sec.3 | Ist der Unterschied begründet? |
| Uppercase ohne letter-spacing | Sieht das gequetscht aus? |
| Gleiche Elemente, andere Behandlung | Warum unterschiedlich? |

### Das Prinzip hinter den Fragen

```
Nicht: "Das ist falsch"
Sondern: "Ist das die beste Lösung für die Funktion?"

Nicht: "Mach es so"
Sondern: "Was soll dieser Text tun? Unterstützt die Behandlung das?"
```

---

## Color Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| **Farben pro Element einzeln begründen** | **Farbstrategie einmal aus Brand-Kern ableiten** |
| **"Diese Section ist blau weil Tiefe"** | **"Brand = Klarheit = Weiß + ein Akzent"** |
| **Pseudo-tiefe Symbolik erfinden** | **Pragmatische Ableitung aus Brand-Kern** |
| Purple gradient on white | Solid colors, strategic accents |
| Naive saturated pastels | Desaturated, sophisticated tones |
| Same color scheme all sections | Color strategy (monochromatic sections or coding) |
| Gradient transitions between sections | Hard color cuts |
| Random accent colors | One accent, used consistently |
| Different colors for same states | Consistent active/inactive (●/○) |
| **Inventing colors not in brief** | **Only use defined brand colors** |
| **Colored backgrounds by default** | **White background, color only as accent** |
| **Every section different background** | **Strategy B only if consciously chosen** |

---

## Navigation Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| 6+ navigation items | Max 4–5 items |
| Dropdown menus | Flat hierarchy, separate pages |
| Mega-menus | Simple, focused navigation |
| Generic hamburger (three equal lines) | Stylized menu indicator |
| Nav items without hover states | Clear interaction feedback |

---

## Rhythm Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| All sections same density | Alternate breathing/dense |
| No statement sections | At least 1–2 big-typography moments |
| Monotonous flow | Color changes between sections |
| Gradual fade-out at bottom | Strong footer with visual weight |
| Hero immediately followed by dense content | Breathing intro section |

---

## Animation Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| **Effekte aus Katalog picken** | **Effekte aus Narrativ ableiten** |
| **Animationen ohne konzeptionelle Begründung** | **Jeder Effekt erzählt dieselbe Geschichte** |
| **Soft blurs für technisches Narrativ** | **Bewegung passt zum Charakter (Code = präzise)** |
| **Mechanische Effekte für organisches Narrativ** | **Bewegung passt zum Charakter (Natur = fließend)** |
| Different easing curves throughout | ONE curve, everywhere |
| Scroll hijacking | Natural scroll with reveal animations |
| Aggressive parallax | Subtle or none |
| Animations on scroll + hover + load all different | Consistent animation language |
| Decorative animations without purpose | Meaningful transitions |
| **Linear animations (constant speed)** | **Bezier-Kurven (ease, ease-out, custom)** |
| **Page appears instantly complete** | **Page-load reveal effect (vorhang, fade, split)** |
| **All elements appear simultaneously** | **Staggered reveal (one after another)** |
| **No page-load animation** | **Loader → Reveal → Staggered hero** |
| **Robotic, mechanical movement** | **Organic: accelerate → decelerate** |
| **Native browser scroll** | **Smooth scroll (Lenis, Locomotive)** |
| **Images pop in abruptly** | **Blur-up, fade, or skeleton loading** |
| **Navigation disappears completely** | **Sticky nav (fixed or hide/show)** |
| **Hard page reloads** | **Page transitions (Barba, Swup)** |
| **Static typography** | **Variable fonts for kinetic headlines** |
| **Default system cursor** | **Custom cursor (on creative sites)** |
| **Flat, unresponsive buttons** | **Magnetic effect on important CTAs** |

---

## Content Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| Stock photos as filler | Meaningful imagery or no images |
| Lorem ipsum | Real content or clearly marked placeholder |
| Generic taglines ("We create digital experiences") | Specific, ownable statements |
| Decorative elements without function | Every element serves purpose |
| All content treated same | Hierarchy: some content LOUD, some quiet |

---

## UX Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| **No active state in navigation** | **User always knows where they are** |
| **Logo doesn't link to home** | **Logo → Homepage (convention)** |
| **No hover states** | **Every interactive element has hover feedback** |
| **Click without feedback** | **Immediate visual response on click** |
| **Loading without indicator** | **Show progress (spinner, bar, skeleton)** |
| **Form submit without confirmation** | **Success message or redirect** |
| **Error without explanation** | **What's wrong + how to fix** |
| **User-journey not considered** | **Design for: where from → what here → where next** |
| **Breaking conventions** | **Respect mental models (underline=link, ×=close)** |
| **Mystery meat navigation** | **Clear labels, predictable destinations** |

---

## Technical Anti-Patterns

| ✗ Don't | ✓ Instead |
|---------|-----------|
| Inconsistent border-radius | ONE value everywhere |
| Inconsistent spacing values | Spacing scale (8, 16, 24, 32, 48, 64, 80) |
| Inconsistent animation timing | ONE duration + ONE curve |
| Different hover effects per element | Consistent hover language |
| Mixed button styles | ONE button style (typically pill) |

---

## The Ultimate Test

**Ask: "Could this have been generated by a template or AI without specific direction?"**

If yes → It's an anti-pattern.

Award-worthy design has specific, intentional choices that couldn't have been made without understanding the specific content and context.
