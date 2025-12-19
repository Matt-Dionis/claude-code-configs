# Typography Baseline: Definitive Values

> **Zweck**: Auflösung aller Widersprüche. DIESE Werte sind die Quelle der Wahrheit.
> **Viewport-Referenz**: Alle Werte sind für 1920x1080 optimiert.

---

## Die 5 Hierarchie-Stufen (DEFINITIV)

| Stufe | Name | Größe (Desktop) | Größe (Clamp) | Verwendung |
|-------|------|-----------------|---------------|------------|
| 0 | STATEMENT | 8-12rem | `clamp(4rem, 10vw, 12rem)` | Ein einzelnes Wort oder Zahl |
| 1 | HEADLINE | 3-4.5rem | `clamp(2rem, 5vw, 4.5rem)` | Section Headlines |
| 2 | SUBHEAD | 2-3rem | `clamp(1.5rem, 4vw, 3.3rem)` | Subheadlines, Intro-Texte |
| 3 | BODY | 1.3rem | `1.3rem` | Alle Fließtexte |
| 4 | META | 1.3rem | `1.3rem` | Labels, Nav (gleiche Größe, andere Behandlung) |

---

## Widersprüche aufgelöst

### ❌ Alter Widerspruch: "10rem vs 15-20vw"

In `typography.md` stehen unterschiedliche Werte:
- Zeile 46: `10rem (160px)` für einzelnes Wort
- Zeile 481: `clamp(4rem, 18vw, 25rem)` für Statement
- Zeile 580: `15–20vw` für Statement-Word

### ✅ Die definitive Entscheidung:

```css
/* STATEMENT (Stufe 0) — für EIN Wort oder Zahl */
.type-display--statement {
  font-size: clamp(4rem, 10vw, 12rem);
  /* Bei 1920px: 10vw = 192px = 12rem ✓ */
}
```

**Begründung:**
- `10vw` bei 1920px = 192px → Passt auf Screen ohne Overflow
- `15-20vw` bei 1920px = 288-384px → Zu groß, läuft über
- `clamp(4rem, 10vw, 12rem)` = sicher innerhalb des Viewports

---

## Die CSS-Klassen (DEFINITIV)

### Stufe 0: Statement

```css
.type-display--statement {
  font-family: var(--font-display);
  font-size: clamp(4rem, 10vw, 12rem);
  line-height: 0.9;
  letter-spacing: -0.03em;
  text-transform: uppercase;
}
```

**Wann verwenden:**
- Ein einzelnes Wort: `BURIED`, `TRUTH`
- Eine Zahl: `01`, `2024`
- NIEMALS für Sätze oder mehrere Wörter

---

### Stufe 1: Headline (type-display--xl)

```css
.type-display--xl {
  font-family: var(--font-display);
  font-size: clamp(2rem, 5vw, 4.5rem);
  line-height: 1.1;
  letter-spacing: -0.02em;
}
```

**Wann verwenden:**
- Hero Headlines (3-5 Wörter)
- Section Headlines
- Jede "Haupt-Überschrift"

---

### Stufe 2: Subhead (type-display--lg)

```css
.type-display--lg {
  font-family: var(--font-display);
  font-size: clamp(1.5rem, 4vw, 3.3rem);
  line-height: 1.1;
  letter-spacing: -0.01em;
}
```

**Wann verwenden:**
- Intro-Absätze unter Headlines
- Wichtige Zitate
- "Lead"-Texte

---

### Stufe 3 & 4: Body & Meta (type-body)

```css
.type-body {
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1.3;
}

/* Meta = gleiche Größe, andere Behandlung */
.type-body--muted {
  color: var(--text-muted);
  /* Optional: uppercase + letter-spacing für Labels */
}
```

**Wann verwenden:**
- Body: Alle Fließtexte
- Meta: Labels `(01)`, Navigation, Footer-Text

---

## Die Line-Height-Regel (DEFINITIV)

| Typ | Line-Height | CSS-Klasse |
|-----|-------------|------------|
| Display | 1.1 | `.type-display` |
| Statement | 0.9 | `.type-display--statement` |
| Body | 1.3 | `.type-body` |
| Mono | 1.0 | `.type-mono` |

---

## Viewport-Berechnungen (Referenz)

| vw-Wert | Bei 1920px | Bei 1440px | Bei 768px |
|---------|------------|------------|-----------|
| 5vw | 96px | 72px | 38px |
| 8vw | 154px | 115px | 61px |
| 10vw | 192px | 144px | 77px |
| 15vw | 288px | 216px | 115px |
| 20vw | 384px | 288px | 154px |

**Regel:** Nicht mehr als `10vw` für Headlines, da sonst Overflow-Risiko.

---

## Entscheidungsbaum: Welche Größe?

```
Ist es EIN Wort/Zahl?
├─ JA → type-display--statement (Stufe 0)
└─ NEIN → Wie lang ist der Text?
           ├─ 1-5 Wörter → type-display--xl (Stufe 1)
           ├─ 1-2 Sätze → type-display--lg (Stufe 2)
           └─ 3+ Sätze → type-body (Stufe 3)
```

---

## Verbotene Werte

Die folgenden Werte dürfen NIEMALS verwendet werden:

```css
/* ❌ VERBOTEN */
font-size: 15vw;    /* → Zu groß für 1920px */
font-size: 20vw;    /* → Viel zu groß */
font-size: 10rem;   /* → Nur in clamp() mit Max-Wert */
font-size: 25rem;   /* → Läuft über jeden Viewport */
```

---

## Übersicht: Was kommt woher?

| Klasse | Definiert in | Verwendet für |
|--------|--------------|---------------|
| `.type-display--statement` | globals.css | Ein-Wort Headlines |
| `.type-display--xl` | globals.css | Section Headlines |
| `.type-display--lg` | globals.css | Subheadlines |
| `.type-body` | globals.css | Alle Fließtexte |
| `.type-body--muted` | globals.css | Meta, Labels |
| `.type-mono` | globals.css | Code, Formeln |

---

⛔ **Bei Unsicherheit: Diese Datei ist die Quelle der Wahrheit.**

→ See: `implementation-typography.md` für die vollständige CSS-Implementierung
→ See: `pattern-library-checklist.md` für den Consistency Audit
