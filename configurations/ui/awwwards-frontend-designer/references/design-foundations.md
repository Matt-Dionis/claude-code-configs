# Design Foundations

**Diese Prinzipien kommen VOR allen konkreten Entscheidungen.**

Bevor du über Farben, Fonts oder Patterns nachdenkst: Verstehe diese Grundlagen. Sie sind das Fundament, auf dem alles andere aufbaut.

---

## 0. Mut und Kontraste

**Award-würdiges Design ist nicht weichgespült. Es hat Haltung, Selbstbewusstsein, Mut.**

### Das Prinzip

```
Mut zeigt sich durch:
- Kontraste (groß/klein, laut/leise, voll/leer)
- Entschiedenheit (100% statt 70%, schwarz statt dunkelgrau)
- Selbstbewusstsein (Raum nehmen, nicht entschuldigen)

Weichgespült ist:
- Alles mittelgroß
- Pastell-transparent als Default
- Vorsichtige Abstufungen überall
- Angst vor starken Aussagen
```

### Farbe als Mut

```
MUTIG:
- 100% Vollflächenfarbe
- Viewport-füllend, ohne Rand
- Satte, entschiedene Töne
- Große farbige Flächen = vibrant, aktivierend

WEICH:
- Pastell mit 20% Opacity
- Kleine farbige Akzente
- Vorsichtige Farbandeutungen
- Grau statt Schwarz

Wichtig: Weich kann richtig sein!
→ Aber dann bewusst gewählt und begründet
→ Nicht als Angst-Default
```

### Kontraste überall

```
Typografie:
- 6rem neben 1.25rem = Kontrast
- 4rem neben 3rem = kein Kontrast, weich

Flächen:
- Volle Farbe neben Weiß = Kontrast
- 80% Grau neben 90% Grau = kein Kontrast

Rhythm:
- Breathing Section neben Dense Section = Kontrast
- Alles gleich gefüllt = kein Rhythm

Layout:
- Element an Spalte 1, Element an Spalte 10 = Spannung
- Alles zentriert = keine Spannung
```

### Die Fragen

```
Bei jeder Entscheidung:
- Ist das mutig oder vorsichtig?
- Wo ist der Kontrast?
- Nehme ich Raum ein oder entschuldige ich mich?
- Ist "weich" hier bewusst gewählt oder Angst-Default?

Wenn alles mittelgroß, mittelbunt, mittelmutig ist:
→ Das Design hat keine Haltung
→ Wo kann ich lauter werden? Wo leiser?
→ Kontrast erzeugen
```

### Vollflächenfarbe

```
Eine 100% Viewport-Fläche in Farbe:
- Ist eine Aussage
- Nimmt Raum ein
- Zeigt Selbstbewusstsein
- Aktiviert, weckt auf

KRITISCH: Edge to edge bedeutet EDGE TO EDGE

❌ FALSCH (Training-Default):
.section-orange {
  background: #FF5A21;
  padding: 64px;
  max-width: 1400px;
  margin: 0 auto;
}
→ Orange Kasten mit weißem Rand drumherum
→ Eingezwängt, nicht mutig

✓ RICHTIG:
.section-orange {
  background: #FF5A21;
  width: 100vw;
  margin-left: calc(-50vw + 50%);  /* Falls in Container */
}
→ Wirklich edge to edge
→ Kein Rand, kein Padding auf der Farbfläche selbst
→ Content INNERHALB hat Padding, nicht die Fläche

Visuell:
❌ FALSCH:
┌──────────────────────────────────────┐
│  ┌────────────────────────────────┐  │
│  │         ORANGE                 │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘

✓ RICHTIG:
┌──────────────────────────────────────┐
│              ORANGE                  │
│    [Content mit eigenem Padding]     │
│                                      │
└──────────────────────────────────────┘
```

### Die Fragen

```
Bei Farbflächen:
- Ist die Fläche wirklich edge to edge?
- Oder hat sie verstecktes Padding/Margin?
- Berührt die Farbe den Viewport-Rand?

Bei jeder Entscheidung:
- Ist das mutig oder vorsichtig?
- Wo ist der Kontrast?
- Ist "weich" hier bewusst gewählt oder Angst-Default?
```

---

## 1. Design-Basis: 1920x1080px

**Alle Designs werden für einen 1920x1080px Viewport erstellt.**

```
Warum diese Größe?
- Standard Desktop-Auflösung
- Konkreter Referenzpunkt statt abstrakter Werte
- Verhindert unrealistische Größenangaben
- Responsive danach (clamp, vw, Breakpoints)

Workflow:
1. Design für 1920x1080
2. Prüfen: Passt alles? Läuft Text über?
3. Responsive Anpassungen definieren
4. Mobile Breakpoints planen

Praktische Konsequenz:
- H1: 10rem (160px) für einen Satz → läuft über → FALSCH
- H1: 5rem (80px) → passt → RICHTIG
- 10rem nur für EIN Wort oder eine Zahl
```

---

## 1. Das Raster

**Jedes gute Design basiert auf einem unsichtbaren Raster.**

Das Grid ist nicht Dekoration. Es ist die Struktur, die alles organisiert – Text, Bilder, Weißraum. Du siehst es nicht, aber du spürst es.

### Wie es funktioniert

- Das Raster teilt den Viewport in Spalten (typisch: 12 Spalten)
- Alle Elemente richten sich an diesem Raster aus
- Die Spaltenbreiten sind relativ (%, vw), nicht absolut (px)
- Der Zwischenraum (Gutter) ist konsistent

### Dynamische Nutzung

Das Raster ist kein Gefängnis. Es wird bewusst genutzt:

- Ein Element kann 4 Spalten breit sein
- Ein anderes 7 Spalten
- Ein drittes bricht das Raster bewusst (Spannung)

**Der Bruch funktioniert nur, wenn das Raster vorher etabliert ist.**

### In der Praxis

```
Viewport: 100vw
Grid: 12 Spalten
Gutter: 16–32px
Außenränder: 16–64px (können asymmetrisch sein)

Headline: Spalte 1–8 (nimmt 2/3)
Content: Spalte 1–6 (nimmt 1/2)
Bild: Spalte 7–12 (andere Hälfte)
Akzent-Element: Bricht aus, ragt über Spalte 12 hinaus
```

Das Raster gibt Ordnung. Die bewussten Brüche geben Spannung.

---

## 2. Inhaltsbezogene Typografie

**Nicht "H1 = 64px". Sondern: Was ist wichtig? Das wird groß.**

Die Hierarchie entsteht aus dem Inhalt, nicht aus einer vordefinierten Skala.

### Das Prinzip

Frage dich bei jedem Text-Element:
- Wie wichtig ist diese Information?
- Was soll der User zuerst sehen?
- Was ist Kontext, was ist Kernaussage?

Die Antwort bestimmt die Behandlung.

### Das typografische System

Ein System verwendet so wenig Größen und Auszeichnungen wie möglich.

**Schriftgrößen: Maximal 5**

```
3 Kerngrößen:
- LAUT: Statements, Headlines (z.B. 4rem)
- Normal: Fließtext (z.B. 1.125rem)  
- Klein: Meta, Labels (z.B. 0.875rem)

2 Sonderfälle (wenn nötig):
- Statement-Wort: Viewport-füllend (z.B. 15vw)
- Subheadline: Zwischen LAUT und Normal
```

**Nicht:** 0.875rem, 1rem, 1.125rem, 1.25rem, 1.5rem...
**Sondern:** Klare Sprünge, klare Unterscheidung.

### Auszeichnungen

| Werkzeug | Wirkung | Einsatz |
|----------|---------|---------|
| Größe | Wichtigkeit | Hierarchie-Ebenen |
| *italic* | Leise Auszeichnung | Zitate, Betonung im Fließtext |
| **bold** | Laute Auszeichnung | Wichtige Begriffe |
| UPPERCASE | Formalisierung | Eigennamen, Meta-Labels, Headlines |
| Opacity | Primär/sekundär | Aktiv vs. inaktiv |
| Farbe | Funktion/Kategorie | Links, Kategorien |

**Nutze nicht alle gleichzeitig. Oft reicht EINES.**

### Zeilenlänge

**Maximal 80 Zeichen pro Zeile.**

Längerer Fließtext wird mehrspaltig gesetzt:
- 2 Spalten für lange Texte
- Oder: Text links (2 Spalten), rechts nur Weißraum → Spannung

### Beispiel

```
"What we do"              → Klein, UPPERCASE, reduzierte Opacity (Meta)
"We work with brands..."  → LAUT, 4rem (Kernaussage)
"Branding"                → Normal, volle Opacity (Kategorie)
"Brand architecture"      → Normal, reduzierte Opacity (Detail)
```

Keine mehrfache Differenzierung nötig. Ein Werkzeug reicht.

---

## 3. Blickführung

**Das Auge liest von links oben nach rechts unten.**

Das ist keine Konvention, das ist Neurologie (für westliche Leserichtung). Design arbeitet damit, nicht dagegen.

### Die natürliche Hierarchie

```
1. Oben links     → Erste Aufmerksamkeit
2. Großes Element → Zieht das Auge an
3. Kontrastreiches → Fällt auf
4. Dann: Leserichtung nach rechts/unten
```

### In der Praxis

- Wichtigstes Element: Oben links ODER so groß, dass es dominiert
- Sekundäres: Darunter oder rechts davon
- Meta-Information: Kann oben links klein sein (wird trotzdem zuerst gesehen)
- CTA: Oft unten rechts (Ende der Blickbahn)

### Spannung durch Position

Asymmetrische Platzierung erzeugt Dynamik:

```
Nicht: Alles zentriert (statisch, langweilig)
Sondern: Headline links, Bild rechts (Spannung)

Nicht: Gleichmäßig verteilt
Sondern: Gewichtung auf einer Seite
```

Die Blickführung ist Informationsarchitektur, nicht Dekoration.

---

## 4. Weißraum als aktives Element

**Weißraum ist nicht "Platz der übrig bleibt". Er ist genauso wichtig wie der Content.**

### Die Funktion

Weißraum:
- Beruhigt das Auge
- Gruppiert zusammengehörige Elemente
- Trennt unterschiedliche Bereiche
- Gibt wichtigen Elementen Raum zum Atmen
- Signalisiert Wertigkeit (Luxus = viel Raum)

### Aktiv gesetzt, nicht übrig gelassen

```
Falsch: Content platzieren, Lücken akzeptieren
Richtig: Weißraum bewusst planen wie jedes andere Element
```

### In der Praxis

- Zwischen Elementen die zusammengehören: Wenig Raum
- Zwischen Elementen die getrennt sind: Viel Raum
- Um wichtige Elemente: Viel Raum (sie bekommen "Bühne")
- Ränder zum Viewport: Bewusst gewählt (eng = Spannung, weit = Ruhe)

**Faustregel:** Wenn es sich "zu leer" anfühlt, ist es wahrscheinlich richtig.

---

## 5. Reduktion

**Die Kunst ist, mit weniger mehr zu sagen – aber "weniger" heißt nicht "nichts".**

### Das Prinzip

Spannung entsteht durch:
- Layout (Position, Raster, Asymmetrie)
- Typografie (Größe, Hierarchie)
- Farbe (oder deren Abwesenheit)

Das ist alles. Keine Effekte, keine Schatten, keine Gradients, keine Animationen NÖTIG – aber sie sind ERLAUBT wenn sie kommunizieren.

### Was Reduktion WIRKLICH bedeutet

```
Reduktion = Jedes Element hat einen kommunikativen Grund

Das kann sein:
- Viel Weißraum (weil Fokus)
- Fünf Farben (weil jede etwas kommuniziert)
- Aufwändige Animation (weil sie das Narrativ unterstützt)
- Nur schwarz-weiß (weil es zum Inhalt passt)

Alles ist erlaubt, wenn es begründet ist.
```

### Was Reduktion NICHT bedeutet

| ❌ Falsches Verständnis | ✓ Richtiges Verständnis |
|------------------------|-------------------------|
| Leer, steril, langweilig | Fokussiert, jedes Element hat Funktion |
| Nur schwarz-weiß | Farben mit kommunikativer Begründung |
| Keine Animationen | Animationen die das Narrativ unterstützen |
| So wenig wie möglich | Das Richtige, perfekt eingesetzt |
| "Safe" und generisch | Mutig, aber begründet |

### Der Test

Für jedes Element fragen:

1. Was kommuniziert es?
2. Hilft es dem User?
3. Unterstützt es die Botschaft?

Wenn NEIN → Entfernen.
Wenn JA → Behalten, auch wenn es "viel" ist.

### In der Praxis

```
Nicht: Box-Shadow + Border + Radius + Hover-Animation (ohne Grund)
Sondern: Position allein erzeugt die Gruppierung

Aber auch:
Nicht: Alles entfernen bis nur Text übrig ist
Sondern: Das hinzufügen was kommuniziert

Nicht: 5 verschiedene Farben weil "bunt ist schön"
Sondern: 5 Farben weil jede eine Phase der Journey markiert
```

**Less is more. Aber "less" bedeutet "das Richtige", nicht "das Wenigste".**

---

## 6. Konsistenz (Global Settings)

**Ein System, ohne Ausnahme durchgehalten.**

### Das Prinzip: Global Settings

Alle Grundentscheidungen werden EINMAL am Anfang getroffen – aus dem Brand-Kern abgeleitet:

| Global Setting | Wird einmal festgelegt | Dann überall durchgezogen |
|----------------|------------------------|---------------------------|
| Grid | Spalten, Gutter, Margins | Jede Section, jede Page |
| Typografie | Fonts, Größen-System | Keine Ausnahmen |
| Farben | Background, Text, Akzent | Keine willkürlichen Zusatzfarben |
| Layout | Asymmetrie, Verankerung | Konsistent durch alles |
| Navigation | Konzept, Position | Eine Lösung für alles |
| Footer | Struktur, Stil | Folgt dem System |
| Spacing | Basis-Einheit | Überall dieselben Werte |
| Animation | Easing, Timing | Eine Bewegungssprache |

### Warum es wichtig ist

Inkonsistenz = Unprofessionell, auch wenn der User es nicht benennen kann.

Konsistenz = Vertrauen, Qualität, "das fühlt sich richtig an".

### Der häufigste Fehler

Ad-hoc-Entscheidungen während der Implementierung:
- "Hier brauche ich etwas mehr Abstand" → Neuer Wert
- "Diese Headline sollte etwas kleiner sein" → Neuer Wert
- "Dieser Button braucht einen anderen Radius" → Neuer Wert
- "Der Footer kann ja anders aussehen" → Systembruch

Nach 10 solchen Entscheidungen: Chaos.

**Lösung:** Alle Global Settings VOR dem Code treffen. In `_design-decisions.md` dokumentieren. Dann nur noch anwenden.

---

## 7. Elemente in Beziehung

**Nicht: "Wo platziere ich dieses Element?" Sondern: "Welche Beziehung hat es zu den anderen?"**

### Das Prinzip

Jedes Element steht in Beziehung zu anderen:
- Text zu Bild
- Headline zu Subheadline
- Content zu Weißraum
- Sektion zu Sektion

Die Platzierung drückt diese Beziehung aus.

### Bilder: Nur 2 Formate

**16:9 (Landscape) oder 9:16 (Portrait). Keine Ausnahmen.**

```
16:9 → Breite Shots, Überblick, Environment
9:16 → Detail, Portrait, Fokus
```

Warum nur zwei?
- Konsistenz über alle Bilder
- Klare Entscheidung: Quer oder Hoch
- Kein 4:3, kein 1:1, kein 3:2 – das erzeugt nur Unruhe

Die Beschränkung zwingt zur Entscheidung: Was ist dieses Bild? Überblick oder Fokus?

### Inhalt bestimmt Hierarchie

Was ist der Star?

| Seitentyp | Star | Konsequenz |
|-----------|------|------------|
| Case Study | Das Projekt | Bilder dominant, große Flächen |
| About | Das Team | Portraits prominent |
| Service | Das Angebot | Text dominant, klare Struktur |
| Landing | Die Botschaft | Statement-Typografie |

Der Rest ordnet sich unter.

### Spannung durch Position

```
Text links oben, Bild rechts unten → Diagonale Spannung
Text 2 Spalten links, rechts Weißraum → Asymmetrische Spannung
Zwei Bilder nebeneinander → Bewusst statisch (Vergleich)
Bild full-width zwischen Texten → Atempause
```

Die Frage ist immer: Was soll dem User vermittelt werden?

### Informationstypen trennen

Verschiedene Informationstypen brauchen verschiedene Behandlung:

```
Fakten (Jahr, Ort, Kategorie) → Meta-Bereich, scanbar, kompakt
Erzählung (Was wir gemacht haben) → Fließtext, Spalten
Emotion (Das Ergebnis) → Bilder, groß, Raum
Statement (Die Kernaussage) → LAUT, eigene Sektion
```

---

## 8. Bewusster Regelbruch

**Wir kennen alle Regeln. Und brechen sie gezielt.**

### Das Prinzip

Generisches Design: Befolgt alle Regeln brav.
Award-würdiges Design: Kennt alle Regeln, bricht sie gezielt.

Der Bruch erzeugt Spannung, Aufmerksamkeit, Charakter.

### Voraussetzung

**Der Bruch funktioniert nur, wenn die Regel vorher etabliert ist.**

```
Wenn alles im Raster sitzt → Ein Element bricht aus → Spannung
Wenn alles chaotisch ist → Kein Bruch erkennbar → Chaos
```

### Beispiele für bewussten Bruch

| Regel | Bruch | Wirkung |
|-------|-------|---------|
| Alles im Raster | Ein Bild ragt über den Viewport | Aufmerksamkeit |
| Hierarchie durch Größe | Wichtiges Element klein, aber isoliert | Raffinesse |
| Leserichtung links→rechts | CTA links statt rechts | Überraschung |
| Konsistente Abstände | Eine Sektion mit viel mehr Raum | Betonung |
| Farbreduktion | Ein einziger Farbakzent | Fokus |

### Mut

Das unterscheidet Craft von Template:

- Template: Sicher, vorhersehbar, austauschbar
- Craft: Entscheidungen, die jemand getroffen hat

**Sei mutig. Triff Entscheidungen. Steh dazu.**

## 9. Farbe als Raum

**Farbe kann so dominant werden, dass sie zum Raum wird.**

### Fullscreen Background

Eine Farbe füllt den gesamten Viewport. Keine Abstufungen, keine Verläufe. 100%.

```
background: #E63B2E (Rot)
Alles andere: Schwarz oder Weiß darauf
```

Die Farbfläche IST der Content. Sie ist nicht Hintergrund für Content.

### Wann einsetzen

- Starke Markenidentität (die Farbe = die Marke)
- Abgrenzung zwischen Sektionen (harter Schnitt)
- Statement-Sektionen (Farbe verstärkt die Aussage)

### Die Konsequenz

Wenn Fullscreen-Farbe, dann:
- EINE Farbe, keine Variationen
- Text nur in Schwarz oder Weiß (maximaler Kontrast)
- Bilder werden zu Akzenten auf der Farbfläche
- Die "Leere" ist die Farbe – sie IST Content

---

## 10. Interaktion als Enthüllung

**Reduzierte Oberfläche, Tiefe bei Interesse.**

### Das Prinzip

Nicht alles muss sofort sichtbar sein. Hover, Click, Scroll können zusätzliche Ebenen enthüllen.

### Beispiele

| Oberfläche | Bei Hover/Interaktion |
|------------|----------------------|
| Name + Rolle | Portrait erscheint |
| Projekttitel | Vorschaubild |
| Akkordeon geschlossen | Details |
| Zahl | Aufschlüsselung |

### Warum das funktioniert

- Erste Ebene: Klar, scanbar, reduziert
- Zweite Ebene: Detail für Interessierte
- Der User entdeckt – das erzeugt Engagement

**Das ist nicht "verstecken". Das ist Respekt vor der Aufmerksamkeit.**

---

## 11. Funktionale Elemente sind Design-Momente

**Jedes UI-Element verdient gestalterische Aufmerksamkeit.**

### Das Prinzip

Nicht nur "Content-Bereiche" werden gestaltet. Auch funktionale Elemente verstärken (oder schwächen) die Gesamtaussage.

### Diese Elemente verdienen Aufmerksamkeit

- Navigation / Menü
- Footer
- 404-Seiten
- Ladeanimationen
- Formulare
- Cookie-Banner
- Fehlermeldungen

### Die Frage

Für jedes funktionale Element:
- Verstärkt es die Markenidentität?
- Ist es eine eigene Sektion – oder nur "da"?
- Was sagt es über die Marke aus?

**Ein lieblos gestaltetes Cookie-Banner untergräbt ein ansonsten perfektes Design.**

---

## 12. User-Orientierung

**Der User muss immer wissen: Wo bin ich? Was kann ich tun? Was passiert als nächstes?**

### Orientierung

Zu jedem Zeitpunkt klar:
- Welche Seite ist das?
- Welcher Abschnitt?
- Wie komme ich zurück?

### User-Journey

Vor dem Design durchdenken:
- Woher kommt der User?
- Was will er hier?
- Was ist sein nächster Schritt?

### Erwartungen

Konventionen respektieren:
- Logo → Homepage
- Unterstrich → Link
- Button → Klickbar
- × → Schließen

### Feedback

Jede Aktion braucht Reaktion:
- Hover → State-Change
- Click → Immediate Response
- Loading → Progress-Indicator
- Submit → Success/Error Message

**Schönes Design ohne Orientierung ist Verwirrung.**

---

## 13. Lebendigkeit durch Bewegung

**Modernes Webdesign ist lebendig, nicht statisch. Aber subtil, nicht überladen.**

### Das Prinzip

Eine komplett statische Seite wirkt 2025 veraltet. Bewegung ist Erwartung. Aber: Animation ist Würze, nicht Hauptgericht.

### Die Balance

```
80% der Seite: Subtile Standard-Animationen (fade, slide)
15% der Seite: Etwas aufwändiger (Parallax, Stagger)
5% der Seite: Ein "Moment" (Hero-Effekt, Statement-Reveal)
```

### Bei jeder Section fragen

- Könnte ein Effekt die Section interessanter machen?
- Welcher Effekt passt zum Inhalt?
- Ist der Inhalt stark genug ohne Animation?

### Subtil bedeutet

- Elemente faden sanft ein beim Scrollen
- Bilder bauen sich leicht verzögert auf
- Hover-States haben weiche Übergänge
- Bewegung unterstützt, lenkt nicht ab

**Eine Seite ohne Bewegung ist tot. Eine Seite mit zu viel Bewegung ist anstrengend.**

---

## 14. Kreative Content-Organisation

**Nicht alles muss untereinander gestapelt werden.**

### Das Prinzip

Die Frage ist nicht nur "Was zeige ich?" sondern "Wie präsentiere ich es?"

Bei viel gleichwertigem Content (Bilder, Testimonials, Cases) kann eine kreative Organisation die Section interessanter machen.

### Beispiele

| Statt | Kreativ |
|-------|---------|
| Bilder untereinander | Horizontal Scroll Gallery |
| Team-Grid | Karussell mit Hover-Details |
| Timeline vertikal | Horizontale Journey |
| Features als Liste | Scroll-gesteuerte Reveals |

### Die Frage

Für Sections mit viel Content:
- Würde Standard (untereinander) langweilig wirken?
- Gibt es eine Präsentationsform die zum Inhalt passt?
- Unterstützt die Organisation die Aussage?

**Eine Bildergalerie die horizontal scrollt während der User vertikal scrollt ist keine Spielerei – sie macht den Content zum Erlebnis.**

---

## 15. Konzeptionelle Animation (Narrativ → Effekt)

**Animationen werden nicht aus einem Katalog gepickt. Sie werden aus dem Narrativ abgeleitet.**

### Das Prinzip

Jedes Projekt hat eine zentrale Metapher, ein Narrativ. Dieses Narrativ gibt vor, WIE sich Dinge bewegen, erscheinen und transformieren.

```
Narrativ / Metapher
       ↓
Visuelles Konzept
       ↓
Konkrete Effekte
```

### Beispiele

| Narrativ | Bewegungs-Charakter | Passende Effekte |
|----------|---------------------|------------------|
| Archäologie / Ausgrabung | Präzise, von unten | Clip-path reveal, Typewriter, Terminal |
| Architektur / Konstruktion | Geometrisch, Linien | Line-draw, Wipe, Blueprint-Ästhetik |
| Natur / Wachstum | Organisch, fließend | Blur-up, sanfte Fades, langsame Kurven |
| Technologie / Code | Mechanisch, schnell | Glitch, Type-on, harte Cuts |
| Luxus / Premium | Elegant, langsam | Slow reveals, viel Raum, zurückhaltend |

### Die Frage

> "Welche Bewegung würde diese Metapher machen, wenn sie lebendig wäre?"

- Archäologie gräbt aus → Elemente kommen von unten
- Code wird geschrieben → Text erscheint Zeichen für Zeichen
- Natur wächst → Elemente entfalten sich langsam
- Architektur baut → Linien zeichnen sich

### Anti-Effekte

Genauso wichtig: Was passt NICHT?

- Brand Archaeology mit weichen Blur-Fades? → Nein, zu organisch für "Code"
- Naturkosmetik mit Typewriter-Effekt? → Nein, zu technisch für "Natur"
- Luxus-Brand mit Glitch-Effekten? → Nein, zu chaotisch für "Eleganz"

### In der Praxis

Vor der Animation-Entscheidung:
1. Was ist die zentrale Metapher?
2. Welcher Bewegungs-Charakter passt?
3. Welche konkreten Effekte leiten sich ab?
4. Was wäre FALSCH für dieses Narrativ?

**Alle Animationen auf der Seite erzählen dann dieselbe Geschichte.**

---

## Zusammenfassung

| Prinzip | Kernaussage |
|---------|-------------|
| Raster | Unsichtbare Struktur, die alles organisiert |
| Typografie | Minimal: Max 5 Größen, ein Werkzeug reicht |
| Blickführung | Links oben → rechts unten, arbeite damit |
| Weißraum | Aktives Element, nicht Restfläche |
| Reduktion | Spannung durch Layout + Typo + Farbe allein |
| Konsistenz | Ein System, ohne Ausnahme |
| Beziehungen | Elemente stehen zueinander, Inhalt bestimmt den Star |
| Regelbruch | Regeln kennen, gezielt brechen, mutig sein |
| Farbe als Raum | Fullscreen-Farbe wird selbst zum Content |
| Interaktion | Reduzierte Oberfläche, Tiefe bei Hover/Click |
| Funktionale Elemente | Auch Navigation, Footer, 404 sind Design-Momente |
| User-Orientierung | User weiß immer wo er ist, was er tun kann, was passiert |
| Lebendigkeit | Moderne Seiten sind bewegt – aber subtil, nicht überladen |
| Content-Organisation | Nicht alles untereinander stapeln – kreative Präsentation |
| Konzeptionelle Animation | Effekte aus Narrativ ableiten, nicht aus Katalog picken |

**Diese 15 Prinzipien sind die Basis. Alles andere baut darauf auf.**
