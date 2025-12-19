# Usability (30% of Awwwards Score)

**Usability ist die zweitgrößte Gewichtung bei Awwwards. Design ohne Usability gewinnt nicht.**

---

## Die 4 Grundprinzipien

### 1. Der User weiß immer, wo er ist

Orientierung ist fundamental. Zu jedem Zeitpunkt muss klar sein:
- Auf welcher Seite bin ich?
- In welchem Abschnitt der Seite?
- Wo war ich? Wo kann ich hin?

**Umsetzung:**
- Aktiver Menüpunkt visuell markiert
- Scroll-Progress-Indicator (optional)
- Section-Nummern oder -Titel sichtbar
- Breadcrumbs bei tiefen Hierarchien
- URL ist lesbar und beschreibend

### 2. User-Journey durchdenken

**Vor dem Design: Klickwege skizzieren.**

```
Fragen:
- Wie kommt der User auf diese Seite? (Quelle)
- Was will er hier erreichen? (Ziel)
- Was ist sein nächster Schritt? (Aktion)
- Was wenn er nicht findet was er sucht? (Fallback)
```

**Beispiel User-Journey:**

```
Google → Landing Page → Services → Case Study → Contact
                ↓
        Nicht gefunden? → Search / FAQ
```

Jede Seite muss wissen:
- Woher kommt der User wahrscheinlich?
- Wohin will er wahrscheinlich?
- Was ist die primäre Aktion?
- Was ist die sekundäre Aktion?

### 3. Erwartungen des Users beachten

**User haben mentale Modelle. Arbeite damit, nicht dagegen.**

| Element | Erwartung |
|---------|-----------|
| Logo | Klick → Homepage |
| Unterstrichener Text | Ist ein Link |
| Button | Klickbar, führt Aktion aus |
| Hamburger-Icon | Öffnet Navigation |
| × Symbol | Schließt etwas |
| Pfeil rechts → | Weiter / Mehr |
| Formular-Submit | Sendet Daten |

**Erwartungen brechen = Verwirrung.**

```
Falsch:
- Logo führt nicht zur Homepage
- Button sieht aus wie Text
- Link sieht aus wie normaler Text
- Schließen-Button öffnet etwas Neues

Richtig:
- Konventionen respektieren
- Interaktive Elemente erkennbar machen
- Konsistentes Verhalten überall
```

### 4. Aktionen brauchen Feedback

**Jede User-Aktion braucht eine sichtbare Reaktion.**

| Aktion | Feedback | Beispiel |
|--------|----------|----------|
| Hover | Visueller State-Change | Farbe, Unterstrich, Scale |
| Click | Immediate Response | Button-Press-Animation |
| Form Submit | Status-Anzeige | "Sending..." → "Sent!" |
| Loading | Progress-Indicator | Ladebalken mit %, Skeleton |
| Error | Klare Fehlermeldung | Was ist falsch + wie beheben |
| Success | Bestätigung | Checkmark, Erfolgsmeldung |

**Feedback-Timing:**

```
0-100ms:    Instant feedback (hover, click)
100-300ms:  Animation abschließen
300ms-1s:   Loading-Indicator zeigen
1s+:        Progress-Anzeige (%, Fortschritt)
```

**Kein Feedback = User unsicher:**
- "Hat der Klick funktioniert?"
- "Lädt das noch oder ist es kaputt?"
- "Wurde meine Nachricht gesendet?"

---

## Navigation & Orientierung

### Der User weiß immer wo er ist

- Aktiver Menüpunkt ist visuell markiert
- Breadcrumbs bei tiefen Hierarchien
- Logo führt zurück zur Startseite
- URL ist lesbar und beschreibend

### Der User weiß was er tun kann

- Interaktive Elemente sind erkennbar (nicht nur bei Hover)
- Konsistente Hover-States
- Cursor ändert sich bei klickbaren Elementen
- CTAs sind eindeutig

### Navigation ist vorhersehbar

- Hauptnavigation ist immer erreichbar
- Keine versteckten Menüs ohne Indikator
- Zurück-Button funktioniert wie erwartet
- Keine Scroll-Hijacking die Navigation bricht

---

## Interaktive Elemente

### Buttons & Links

| Element | Muss erkennbar sein durch |
|---------|---------------------------|
| Button | Form, Farbe, oder beides |
| Link im Text | Farbe, Unterstrich, oder beides |
| Klickbare Karte | Hover-State, Cursor-Change |
| Icon-Button | Tooltip oder Label |

### Feedback

Jede Aktion braucht Feedback:

| Aktion | Feedback |
|--------|----------|
| Hover | Visueller State-Change |
| Click | Immediate Response (auch wenn Ladezeit) |
| Form Submit | Success/Error Message |
| Loading | Progress Indicator |

### Formulare

- Labels über oder neben Inputs (nicht nur Placeholder)
- Fehlermeldungen bei den Feldern, nicht nur oben
- Pflichtfelder markiert
- Auto-Complete wo sinnvoll
- Tab-Reihenfolge logisch

---

## Lesbarkeit & Scanbarkeit

### Text ist lesbar

- Kontrast mindestens 4.5:1 (WCAG AA)
- Zeilenlänge max 80 Zeichen
- Zeilenhöhe mindestens 1.5
- Schriftgröße mindestens 16px für Body

### Content ist scanbar

- Klare Überschriften-Hierarchie
- Absätze, nicht Textwände
- Wichtiges zuerst (Inverted Pyramid)
- Visuelle Anker (Bilder, Zahlen, Zitate)

### Informations-Hierarchie

```
1. Was ist das? (Headline)
2. Warum interessiert mich das? (Subheadline/Intro)
3. Details (Body)
4. Was soll ich tun? (CTA)
```

---

## Ladezeit & Performance (User-Perspektive)

### Perceived Performance

Wichtiger als tatsächliche Ladezeit ist gefühlte Ladezeit:

- Above-the-fold Content lädt zuerst
- Skeleton Screens statt leerer Flächen
- Progressive Image Loading (blur → sharp)
- Animations während Ladezeit (aber nicht zu lang)

### Keine Überraschungen

- Content springt nicht nach (Cumulative Layout Shift)
- Bilder haben definierte Dimensionen
- Fonts laden ohne Flash of Unstyled Text
- Lazy Loading für Below-the-fold Content

---

## Mobile Usability

### Touch-Targets

- Mindestens 44x44px für klickbare Elemente
- Genug Abstand zwischen Touch-Targets
- Wichtige Aktionen im Daumen-Bereich

### Mobile-First Denken

- Wichtigster Content zuerst
- Keine Hover-abhängigen Funktionen
- Formulare sind mobile-optimiert
- Keine horizontalen Scrolls (außer bewusst)

---

## Fehlertoleranz

### Der User macht Fehler

- Bestätigung bei destruktiven Aktionen
- Undo-Möglichkeit wo sinnvoll
- Klare Fehlermeldungen (was ist falsch, wie beheben)
- Keine Sackgassen (immer ein Weg weiter)

### 404 & Leere Zustände

- 404-Seite mit Suchfunktion oder Navigation
- Leere Listen erklären warum leer + was tun
- Fehlerseiten haben Persönlichkeit (aber bleiben hilfreich)

---

## Accessibility Basics

**10% der Awwwards Developer-Bewertung, aber fundamental für Usability.**

### Keyboard Navigation

- Alle interaktiven Elemente per Tab erreichbar
- Focus-States sichtbar
- Logische Tab-Reihenfolge
- Skip-Links für Screen Reader

### Visuelle Accessibility

- Nicht nur Farbe für Information (auch Icons/Text)
- Ausreichender Kontrast
- Text skalierbar ohne Layout-Bruch
- Reduzierte Bewegung respektieren (`prefers-reduced-motion`)

---

## Usability Checklist

```
Navigation:
□ User weiß wo er ist (aktiver State)
□ User weiß was klickbar ist
□ Logo → Home
□ Navigation immer erreichbar

Interaktion:
□ Alle Hover-States definiert
□ Feedback auf jede Aktion
□ Formulare haben Labels
□ Fehlermeldungen sind hilfreich

Lesbarkeit:
□ Kontrast mindestens 4.5:1
□ Zeilenlänge max 80 Zeichen
□ Body-Text mindestens 16px
□ Klare Überschriften-Hierarchie

Mobile:
□ Touch-Targets mindestens 44px
□ Keine Hover-abhängigen Features
□ Content springt nicht nach

Accessibility:
□ Tab-Navigation funktioniert
□ Focus-States sichtbar
□ prefers-reduced-motion respektiert
□ Alt-Texte für Bilder
```

---

## Der Test

**Kann jemand, der die Seite zum ersten Mal sieht:**
1. In 5 Sekunden verstehen, worum es geht?
2. Die wichtigste Aktion finden?
3. Ohne Anleitung navigieren?
4. Auf dem Handy genauso gut arbeiten?

Wenn nein → Usability verbessern, bevor Design verfeinern.
