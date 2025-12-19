# Typography

---

## Design-Basis: 1920x1080px

**Alle Größen werden für einen 1920x1080px Viewport designed.**

```
Warum?
- Konkreter Referenzpunkt statt abstrakter Werte
- Verhindert "10rem für eine Headline" (= 160px = viel zu groß)
- Hero-Screen wird auf diese Size gestaltet
- Responsive danach (clamp, vw, etc.)

Workflow:
1. Design für 1920x1080
2. Prüfen: Passt der Text? Läuft er über?
3. Dann erst responsive machen
```

---

## Das Hierarchie-System (FUNDAMENTALE REGEL)

**Jede Hierarchieebene hat EINE Formatierung UND EINE Layout-Position. Überall. Immer. Keine Ausnahmen.**

### Realistische Größen (bei 1920x1080)

```
❌ FALSCH (was LLMs oft machen):
- H1: 10rem (160px) → viel zu groß, läuft über
- "Statement": 15vw → bei 1920px = 288px = absurd

✓ RICHTIG (realistische Größen):
- STATEMENT (Sonderfall): 6-10rem → NUR für EIN Wort oder eine Zahl
- H1/HEADLINE: 4-6rem (64-96px) → je nach Textlänge
- H2/SUBHEAD: 2-3rem (32-48px)
- BODY: 1.25rem (20px)
- META: 1.25rem + andere Auszeichnung
```

### Wann welche Größe?

```
10rem (160px) – ABSOLUTER SONDERFALL:
- Eine einzelne Zahl: "01"
- Ein einzelnes Wort: "BURIED"
- NICHT für Sätze oder mehrere Wörter

6rem (96px) – STATEMENT:
- Kurze Headlines (3-5 Wörter): "Excavate Your Truth"
- Hero-Statements

4rem (64px) – HEADLINE:
- Standard Section-Headlines
- Längere Headlines (5+ Wörter)

2-3rem (32-48px) – LEAD/BIG BODY:
- Wichtige Texte die keine Headlines sind
- Mission-Statements, About-Texte
- Intro-Absätze, Zitate
- "Der Text der groß genug ist um zu wirken,
   aber zu lang für eine Headline"

1.25rem (20px) – BODY/META:
- Alles andere
```

### Die LEAD-Stufe (oft vergessen!)

```
Zwischen HEADLINE und BODY gibt es eine wichtige Zwischenstufe:

HEADLINE (48-64px):  "Wer wir sind"
LEAD (28-40px):      "Gute Ideen machen Bock – deshalb sind wir 
                      auch seit über acht Jahren extra motiviert,
                      sie für unsere Kund:innen umzusetzen."
BODY (16-20px):      [normaler Fließtext]

LEAD ist für:
- Mission-Statements
- About-Texte auf der Startseite
- Wichtige Zitate
- Intro-Absätze die Gewicht brauchen

LEAD ist NICHT:
- Eine Subheadline (die gehört zur Headline)
- Normaler Body-Text
- Für lange Texte (max 4-5 Zeilen)
```

### Regel 1: Größen müssen sich DEUTLICH unterscheiden

```
❌ FALSCH (kaum sichtbarer Unterschied):
- Body: 1rem (16px)
- Meta: 1.125rem (18px)  
- Subhead: 1.25rem (20px)
→ Das ist KEIN System. Das sind 3x fast dieselbe Größe.

✓ RICHTIG (klare Hierarchie):
- Statement: 6rem (Sonderfall)
- Headline: 4rem
- Subhead: 2rem
- Body/Meta: 1.25rem

Faustregel: Jede Stufe mindestens 1.5x größer als die nächste.
```

### Regel 2: EINE Body-Größe für ALLES

```
ENTSCHEIDE DICH für EINE:
- 1rem (16px)
- 1.125rem (18px)
- 1.25rem (20px)

Diese Größe gilt für:
- Body-Text
- Meta/Labels
- Navigation
- Footer-Text
- ALLES was nicht Headline/Subhead ist

Meta unterscheidet sich durch AUSZEICHNUNG, nicht durch Größe:
- Body: 1.25rem, normal
- Meta: 1.25rem, uppercase, 0.2em spacing, 50% opacity
```

### 🔧 Regel 2b: Auszeichnungen (PROJEKT-SPEZIFISCH)

```
Diese Regeln haben DEFAULTS, können aber projekt-spezifisch
überschrieben werden – wenn begründet und dokumentiert.

→ Siehe: references/regel-hierarchie.md
```

**ITALIC**

```
DEFAULT: Italic nur für einzelne Wörter (Betonung)

Beispiel (Default):
"We ask the questions that matter most."  ← Ein Wort
"Brand identity isn't invented. It's buried."  ← Schlüsselwort

ÜBERSCHREIBEN WENN: Editorial-Stil mit Italic für Zitate/Statements
Beispiel (Editorial):
"We ask the questions that matter most."  ← Ganzes Zitat
→ Passt zu: Magazine, Kunst, Mode, Literatur

DOKUMENTIEREN in _design-decisions.md:
"Italic: [Default/Editorial], weil [Begründung]"
```

**BOLD**

```
DEFAULT: Sparsam, nur für Schlüsselwörter

Beispiel (Default):
"We believe in clarity."  ← Keine Bold nötig
"the only thing that matters"  ← Ein Begriff

ÜBERSCHREIBEN WENN: Brand braucht mehr visuelle Stärke
→ Aber nie ganze Sätze bold

DOKUMENTIEREN in _design-decisions.md:
"Bold: [Sparsam/Prominent], weil [Begründung]"
```

**UPPERCASE**

```
DEFAULT: Für Meta/Labels, nicht für Betonung

Beispiel (Default):
"(01) APPROACH" ← Labels
"Your brand is buried." ← Betonung durch Größe, nicht Case

ÜBERSCHREIBEN WENN: Brand nutzt Uppercase als Stilmittel
→ Passt zu: Tech, Industrial, Brutalist

DOKUMENTIEREN in _design-decisions.md:
"Uppercase: [Nur Meta/Als Stilmittel], weil [Begründung]"
```

### Regel 3: Typo-Stufen haben Layout-Positionen

**Das Layout einer Stufe ist GENAUSO festgelegt wie die Schriftgröße.**

```
STUFE 0 – STATEMENT (Sonderfall)
├─ Größe: 6-10rem (je nach Wortanzahl)
├─ Verwendung: NUR ein Wort oder Zahl
├─ Spalten: variabel
└─ Kommt selten vor!

STUFE 1 – HEADLINE (H1)
├─ Größe: 4-6rem (je nach Textlänge)
├─ Spalten: 1-8
├─ Ausrichtung: linksbündig
└─ IMMER so. Jede Section. Jede Page.

STUFE 2 – SUBHEAD (H2)
├─ Größe: 2-3rem
├─ Spalten: 1-8 (folgt Headline)
├─ Ausrichtung: linksbündig
└─ Unter Headlines, Intro-Texte

STUFE 3 – BODY
├─ Größe: 1.25rem
├─ Spalten: 1-6 (max 65ch)
├─ Ausrichtung: linksbündig
└─ Alle Fließtexte

STUFE 4 – META
├─ Größe: 1.25rem (GLEICH wie Body!)
├─ Auszeichnung: uppercase + 0.2em + 50% opacity
├─ Spalten: variabel
└─ Labels, Nav, Datum
```

### Das vollständige System (Template)

```
| Stufe | Name | Größe | Spalten | Ausrichtung | Case | Spacing | Opacity |
|-------|------|-------|---------|-------------|------|---------|---------|
| 0 | STATEMENT | 6-10rem | variabel | links | [einmal] | -0.03em | 100% |
| 1 | HEADLINE | 4-6rem | 1-8 | links | [gleich] | -0.02em | 100% |
| 2 | SUBHEAD | 2-3rem | 1-8 | links | normal | normal | 100% |
| 3 | BODY | 1.25rem | 1-6 | links | normal | normal | 100% |
| 4 | META | 1.25rem | — | links | upper | 0.2em | 50% |

→ STATEMENT ist Sonderfall, kommt selten vor
→ Standard-Headlines sind 4-6rem, NICHT 10rem
→ Meta = gleiche Größe wie Body, andere Auszeichnung
→ Alle Größen für 1920x1080 designed
```

### Die Layout-Konsistenz-Regel

```
HEADLINE ist IMMER:
- Spalte 1-8
- Linksbündig

Auf der Startseite: Spalte 1-8, links
Auf der About-Page: Spalte 1-8, links
In Section 5: Spalte 1-8, links
In Section 12: Spalte 1-8, links

NICHT:
- Section 1: Headline links
- Section 5: Headline zentriert
- About-Page: Headline rechts

→ Layout ist nicht "Dekoration". Layout ist SYSTEM.
```

### Häufigste Fehler

```
❌ H1: 10rem für einen ganzen Satz
→ Läuft bei 1920px über den Viewport

❌ Body: 1rem, Meta: 1.125rem
→ Kein sichtbarer Unterschied. Sinnlos.

❌ Headline Section 1: links, Headline Section 3: zentriert
→ Kein System. Chaos.

✓ H1: 4-6rem (passt in 1920px)
✓ Statement (10rem): nur für EIN Wort
✓ Eine Body-Größe (1.25rem), überall
✓ Alle Headlines = gleiche Spalten + Ausrichtung
```

### Farb-Hierarchie

```
Prinzip: Farbe = Information
- Gleiche Hierarchie → gleiche Farbe
- Unterschiedliche Hierarchie → kann durch Opacity differenziert werden

Typisch:
- Headlines: volle Opacity
- Body: volle Opacity
- Meta: reduzierte Opacity (z.B. 50%)

Frage: Warum hat diese Headline eine andere Farbe als die anderen?
→ Wenn keine gute Antwort → angleichen
```

---

## Prinzip: Mut braucht Raum

**Wenn du typografisch mutig sein willst, gib dem Element den Raum.**

```
Das Problem:
Große Headline auf 6 Spalten = eingezwängte "Mut"-Typografie
→ Das ist ein Widerspruch

Die Fragen:
- Ist die Headline mutig? Hat sie genug Raum dafür?
- Wenn eingezwängt: Ist das Absicht oder Versehen?
- Passt die Größe zur verfügbaren Breite?

Mögliche Lösungen:
- Mehr Spalten geben (8-12)
- Oder: Kleinere, aber passende Größe
- Oder: Bewusst brechen (Edge-Bleeding)
```

---

## Prinzip: Lesbarkeit ist funktional

**Mehrzeilige Texte sind linksbündig besser lesbar. Das ist Lesepsychologie, nicht Geschmack.**

```
Die Fragen:
- Ist der Text zum Lesen gedacht oder rein dekorativ?
- Wie viele Zeilen hat er?
- Funktioniert die Lesbarkeit?

Orientierung:
- 1-Zeiler: Zentriert kann funktionieren
- 2-3 Zeilen: Grauzone, testen
- 4+ Zeilen: Linksbündig meist besser lesbar

Bei Zitaten fragen:
- Soll das Zitat gelesen werden? → Lesbarkeit priorisieren
- Ist es eher atmosphärisch? → Mehr Spielraum
```

---

## Prinzip: Textlänge informiert Behandlung

**Die Funktion des Textes bestimmt seine Behandlung.**

```
KURZTEXT (1-3 Sätze):
Funktion: Statement, Teaser, Hook
→ Kann auffälliger, größer sein
→ Display-Font funktioniert gut
→ Breitere Spalten möglich

LANGTEXT (4+ Sätze):
Funktion: Information, Erklärung
→ Muss lesbar sein
→ Serif-Font kann Lesbarkeit verbessern
→ Schmaler für bessere Zeilenführung (max 65ch)

Die Fragen:
- Was ist die Funktion: Statement oder Information?
- Passt die typografische Behandlung zur Funktion?
- Kurztext in Body-Size: Verschenkt das Potenzial?
- Langtext in Display-Font: Leidet die Lesbarkeit?
```

---

## Prinzip: Form folgt Funktion

**Was soll der Text TUN?**

```
Statement machen?
→ Groß, Raum, Präsenz
→ Display-Font
→ Kann experimenteller sein

Gelesen werden?
→ Lesbar, angenehm
→ Serif erwägen
→ Angemessene Zeilenlänge

Scanbar sein?
→ Kürzer, größer
→ Klare Hierarchie
→ Sans funktioniert gut

Atmosphäre schaffen?
→ Mehr Spielraum
→ Kann dekorativer sein
```

---

## Statt Regeln: Fragen stellen

```
Bei jeder typografischen Entscheidung:

1. Was ist die Funktion dieses Textes?
2. Passt die Behandlung zur Funktion?
3. Wenn mutig: Hat das Element genug Raum?
4. Wenn mehrzeilig: Ist es gut lesbar?
5. Ist die Entscheidung konsistent mit dem System?
```

---

## Grundregeln (IMMER beachten)

### 1. Uppercase braucht IMMER Letter-Spacing

```css
/* NIEMALS Uppercase ohne Letter-Spacing */
.uppercase {
  text-transform: uppercase;
  letter-spacing: 0.2em; /* ca. 0.2-0.25em */
}
```

Ohne Letter-Spacing wirkt Uppercase gequetscht und unprofessionell.

### 2. Maximum 2 Schriftgrößen pro Section

```
Standard: 2 Größen pro Section
- LAUT (Headline/Statement)
- Normal (Body/Content)

Ausnahme: 3 Größen WENN:
- Inhaltlich begründet (z.B. Headline + Subline + Body)
- Klar differenzierte Hierarchie
- Nicht beliebig, sondern aus Content abgeleitet

NIEMALS: 4+ Größen in einer Section → Chaos
```

### 3. Konsistente Textausrichtung

```
REGEL: Eine Ausrichtung pro Page, durchgezogen.

✓ Linksbündig überall (Standard für Award-Design)
✓ Zentriert NUR für spezielle Momente (Quote, Statement-Section)

✗ Section 1 linksbündig → Section 2 zentriert → Section 3 linksbündig
  → Das ist kein System, das ist Chaos

Wenn zentriert, dann bewusst für:
- Standalone-Statements (Quote-Sections)
- Symmetrische Hero-Layouts (selten)
- NICHT weil "es hier besser aussieht"
```

### 4. Gleichwertige Elemente = Gleiche Behandlung

```
Wenn du 3 Features hast → alle 3 gleich behandeln:
- Gleiche Headline-Größe
- Gleiche Body-Größe
- Gleiche Spaltenbreite
- Gleicher Abstand

Wenn du 4 Testimonials hast → alle 4 identisch:
- Gleiche Card-Struktur
- Gleiche Typografie
- Gleiche Farben

NIEMALS: Feature 1 groß, Feature 2 klein, Feature 3 mittel
→ Das signalisiert Hierarchie wo keine ist
```

---

## Statement-Word Treatment

The word identified in Content Analysis becomes architectural:

```
font-size: clamp(4rem, 18vw, 25rem)
line-height: 0.85
letter-spacing: -0.03em
width: 100vw (or larger, bleeding off screen)
```

**Positioning:**
- NOT centered
- Starting at left edge, extending beyond right
- Or: In bottom third of viewport

---

## Konsistenz innerhalb einer Ebene (Regel)

**Alle Zeilen einer typografischen Ebene haben die gleiche Größe.**

```
Richtig:
EXCAVATE
YOUR BRAND'S
BURIED TRUTH
→ Alle drei Zeilen: gleiche Größe (z.B. 12vw)

Falsch:
EXCAVATE          ← 15vw
YOUR BRAND'S      ← 10vw
BURIED TRUTH      ← 8vw
→ Warum unterschiedlich? Keine inhaltliche Begründung.
```

### Wann unterschiedliche Größen?

Nur wenn es **verschiedene inhaltliche Ebenen** sind:

```
Richtig:
EXCAVATE YOUR BRAND'S     ← Statement (12vw)
BURIED TRUTH

A methodology for          ← Subline (1.5rem)
discovering identity

→ Zwei verschiedene Inhaltstypen = zwei Größen
```

**Die Frage:** Sind das inhaltlich verschiedene Dinge? Dann verschiedene Größen. Ist es ein zusammenhängender Gedanke? Dann gleiche Größe.

---

## Variable Fonts (Kinetische Typografie)

**Schrift die auf Nutzer-Interaktion reagiert.**

Variable Fonts haben animierbare Achsen:
- `wght` (Weight): dünn ↔ fett
- `wdth` (Width): schmal ↔ breit
- `slnt` (Slant): aufrecht ↔ kursiv

### Anwendung

```css
.kinetic-headline {
  font-variation-settings: 'wght' 300;
  transition: font-variation-settings 0.3s ease;
}

.kinetic-headline:hover {
  font-variation-settings: 'wght' 700;
}
```

### Wann verwenden

- Hero-Headlines die auf Hover reagieren
- Text der sich beim Scrollen verändert
- Statement-Sektionen als "Moment"

**Nicht für:** Fließtext, Navigation, Meta-Informationen.

**Details:** Siehe `animation-effects.md` → Standard-Fälle → Variable Fonts

---

## Hierarchy Through Size Jump

**Regel: Maximum 5 Größen. 3 Kern-Größen, 2 für Sonderfälle.**

### Kern-Größen (Beispiel-Werte)

| Level | Zweck | Beispiel |
|-------|-------|----------|
| LAUT | Statements, Headlines | clamp(3rem, 8vw, 6rem) |
| Normal | Fließtext | 1.125rem |
| Klein | Meta, Labels | 0.875rem |

### Sonderfälle (nur wenn nötig)

| Level | Zweck | Beispiel |
|-------|-------|----------|
| Statement-Word | Viewport-füllendes Wort | 15–20vw |
| Subheadline | Zwischen LAUT und Normal | 1.5–2rem |

**Regel:** Nicht viele ähnliche Größen (0.875, 1, 1.125, 1.25, 1.5, 1.75, 2rem...) sondern klare Sprünge, klare Unterscheidung.

Die konkreten Werte sind Beispiele – die Regel ist: wenige Größen, deutliche Unterschiede.

### Auszeichnungen (Emphasis)

| Tool | Effect | Use |
|------|--------|-----|
| *italic* | Quiet emphasis | **Einzelne Wörter** im Fließtext |
| **bold** | Loud emphasis | Key terms, wichtige Begriffe |
| UPPERCASE | Formalization | Meta labels, proper nouns |
| Opacity | Primary/secondary | Active vs. inactive states |

**Use ONE tool per distinction. Not multiple.**

### Italic: Nur für einzelne Wörter (Regel)

```
Richtig:
"We believe brands are *discovered*, not invented."
→ Ein Wort hervorgehoben

Falsch:
*"We believe brands are discovered, not invented."*
→ Ganzer Satz in Italic

Falsch:
*We believe brands are discovered, not invented.*
→ Ganze Zeile in Italic
```

**Italic ist eine leise Auszeichnung für Betonung innerhalb von Text, nicht für ganze Blöcke.**

Für Zitate: Größe, Position, Anführungszeichen – nicht Italic.

---

## Font Selection

### Beispiele für charakterstarke Fonts

```
Display (Serif): Editorial New, GT Sectra, Freight Display, Canela, Romie
Display (Sans): Monument Extended, Neue Machina, GT America Extended
Body (Sans): Söhne, Neue Haas Unica, GT America, Graphik
Body (Serif): Freight Text, GT Sectra Fine
Monospace: JetBrains Mono, Space Mono, IBM Plex Mono
```

### Zu vermeiden (zu generisch)

```
Inter, Roboto, Arial, Helvetica, System-UI
Open Sans, Lato, Montserrat, Poppins
Source Sans, Nunito, Raleway
```

Das Problem ist nicht, dass diese Fonts "schlecht" sind – sie sind nur austauschbar. Sie sagen nichts aus.

**Die Frage:** Hat die Font Charakter? Sagt sie etwas über die Marke?

### Pairing Rule

**Maximum 2 families. Maximum contrast.**

```
Good: Serif Display + Sans Body
Good: Extended Sans Display + Neutral Sans Body
Bad: Two similar sans-serifs
Bad: Three or more families
```

---

## Opacity as Hierarchy

When multiple headlines have the same size, differentiate by opacity:

```
Active/Focus: opacity: 1
Secondary: opacity: 0.4
Tertiary: opacity: 0.2
Background: opacity: 0.1
```

User knows immediately what's important—no size change needed.

---

## Special Typographic Forms

| Situation | Technique |
|-----------|-----------|
| Separator between concepts | ✶ symbol inline |
| Brand name | Postfixed ® or ™ |
| Alternative contact methods | Superscript numbers ¹email ²DM |
| Evolution/Repositioning | ~~strikethrough~~ new |
| Categories/Meta | ( in parentheses ) |
| Addresses/Coordinates | Interspersed symbols ← → ⌘ |
| Numbered lists | Large display numbers (01, 02, 03) in accent color |
| Service + Price | Dotted fill line: "STRATEGY . . . . . . 01" |
| Large counts | Number in parentheses: (278) |
| Footer claims | Trademark symbols: Digital-first Design™ |
| Footer icons | Platform symbols: ⌘ □ © |
| Counts in navigation | Superscript: Collection⁵⁰ |

**Important:** These are typographic symbols (®, ™, ✶, ←, ⌘), NOT emojis.

**Emojis are never acceptable.** No 🚀, no 👋, no ✨. Never.

---

## Numbered Sections (Example Pattern)

**Eine Option: Große Zahlen als Orientierung UND Design-Element.**

```
2    Learning       [Content rechts...]
3    Our goal       [Content rechts...]
```

Mögliche Struktur:
- Große Zahl: Linke Spalte (~5%), Display-Größe
- Sektions-Titel: Zweite Spalte (~15%), mittlere Größe
- Content: Rechte Spalten (~50%), Body-Größe

Was es bewirken kann:
- Klare Orientierung (User weiß wo er ist)
- Visueller Rhythmus durch Wiederholung
- Typografie als grafisches Element

**Das ist eine Option für minimalistische, typografie-getriebene Websites.**

---

## Labels as Meta-Layer (Example Pattern)

**Eine Option: Klein, UPPERCASE, letter-spacing.**

```
100%  CUSTOMIZABLE
ABOUT  US
```

Mögliche Charakteristiken:
- Größe: Klein (0.75–0.875rem)
- Transform: UPPERCASE
- Letter-spacing: +0.1em bis +0.2em
- Oft mit extra Spacing zwischen Worten
- Reduzierte Opacity oder hellere Farbe

Labels können Content kontextualisieren ohne zu konkurrieren. **Eine von vielen Möglichkeiten.**

---

## Inline Numbering (Example Pattern)

**An alternative to bullet lists: numbers in running text.**

Instead of:
```
• ORAGE - creative post production studio
• QUECHUA - hiking collection
• THIBAUD FELLAY - swiss director
```

Consider:
```
(01) ORAGE is a creative post production studio based in Paris, 
blending technical precision with artistic creativity. (02) QUECHUA 
SS25 is a new hiking collection that blends technical performance 
with aesthetic appeal. (03) THIBAUD FELLAY is a swiss director...
```

Structure:
- Number in parentheses: (01), (02), (03)
- Key term in **BOLD** immediately after number
- Rest of description in normal weight
- No line breaks between items – continuous flow

Why it can work:
- Feels like narrative, not a list
- Numbers provide structure without breaking flow
- More elegant than bullet points for portfolios
- Bold terms create scan-able anchors

When to consider:
- Client lists with descriptions
- Project overviews
- Timeline events
- Any enumeration that should feel connected, not separated

**This is one option, not a rule. Choose based on content.**

---

## Diagonal Headlines

**Create visual tension through staggered alignment.**

```
STRATEGIC
                    CREATIVITY
```

Line 1: Left-aligned
Line 2: Right-aligned (or heavily indented)

Together they form a diagonal that guides the eye from top-left to bottom-right.

Variations:
```
Left → Right:           Right → Left:
WORD ONE                        WORD ONE
        WORD TWO        WORD TWO
```

```
With indent:
STRATEGIC
    CREATIVITY
        STUDIO
```

Why it works:
- Creates movement without animation
- Uses natural eye flow (top-left → bottom-right)
- More dynamic than centered or left-aligned blocks
- Works especially well with large display type

When to use:
- Hero statements
- Section headlines
- Footer signatures
- Any 2-3 word statement that benefits from tension

---

## Kinetic Typography

Text can build fragmentarily:

```
"De" → "Design" → "Design & Code"
```

This is narrative, not decoration. Use sparingly for key moments.

---

## Vertical Text

- Navigation items rotated 90°
- "Scroll" indicators
- Section labels at edge
- Always readable (not too small)

---

## Text Width

**Maximum 80 characters per line.**

```
Body text: max-width: 75–80ch (or ~600–700px)
Never let body text span full viewport width
Headlines: Can span full width or beyond
```

For longer text, use multiple columns:
- 2 columns side by side
- Or: Text in 2 columns left, whitespace right → Tension

---

## Implementation Reference

**For copy-paste-ready code implementing this typography system:**

→ See: `implementation-typography.md` — The 3-Tier Line-Height System with global classes
→ See: `implementation-globals.md` — CSS Custom Properties and base setup
→ See: `implementation-patterns.md` — Component patterns using this typography
