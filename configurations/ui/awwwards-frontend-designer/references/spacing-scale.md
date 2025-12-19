# Spacing Scale: Definitive Values

> **Zweck**: Ein konsistentes Spacing-System mit klaren Entscheidungsregeln.
> **Regel**: NUR diese Werte verwenden. Keine Ausnahmen.

---

## Die 5 Spacing-Stufen

| Variable | Wert | Pixel | Verwendung |
|----------|------|-------|------------|
| `--space-xs` | 0.5rem | 8px | Icon-Abstände, inline-Elemente |
| `--space-sm` | 1rem | 16px | Kleine Abstände, Text-Gaps |
| `--space-md` | 2rem | 32px | Standard-Abstände, Grid-Gaps |
| `--space-lg` | 4rem | 64px | Section-Padding, große Abstände |
| `--space-xl` | 8rem | 128px | Hero-Padding, Section-Trenner |

---

## CSS Custom Properties

```css
:root {
  /* SPACING SCALE — NUR diese 5 Werte */
  --space-xs: 0.5rem;  /*  8px */
  --space-sm: 1rem;    /* 16px */
  --space-md: 2rem;    /* 32px */
  --space-lg: 4rem;    /* 64px */
  --space-xl: 8rem;    /* 128px */
}
```

---

## Entscheidungsbaum: Welcher Abstand?

```
Was ist der Kontext?

INNERHALB eines Elements:
├─ Icon neben Text → --space-xs (8px)
├─ Zeilen in einer Card → --space-xs (8px)
└─ Absätze im Text → --space-sm (16px)

ZWISCHEN Elementen:
├─ Cards in einem Grid → --space-md (32px)
├─ Headline zu Body → --space-sm (16px)
└─ Card-Gruppen → --space-md (32px)

ZWISCHEN Sections:
├─ Standard-Padding → --space-lg (64px)
├─ Hero-Padding → --space-xl (128px)
└─ Section-Trenner → --space-xl (128px)

GRID-MARGIN:
└─ Viewport-Rand → var(--grid-margin) (48px)
```

---

## Konkrete Anwendungsfälle

### 1. Section Container

```css
.section {
  padding: var(--space-xl) var(--grid-margin);
  /* 128px oben/unten, 48px links/rechts */
}

.section-auto {
  padding: var(--space-lg) var(--grid-margin);
  /* 64px oben/unten, 48px links/rechts */
}
```

### 2. Section Header

```css
.section-header {
  gap: var(--space-sm);
  /* 16px zwischen (01) und LABEL */
  margin-bottom: var(--space-md);
  /* 32px zum nächsten Element */
}
```

### 3. Card Grid

```css
.card-grid {
  gap: var(--space-md);
  /* 32px zwischen Cards */
}
```

### 4. Card intern

```css
.card {
  padding: var(--space-md);
  /* 32px Innenabstand */
}

.card-title {
  margin-bottom: var(--space-xs);
  /* 8px zum Description-Text */
}
```

### 5. Text-Abstände

```css
.headline {
  margin-bottom: var(--space-sm);
  /* 16px zum nächsten Text */
}

.paragraph + .paragraph {
  margin-top: var(--space-sm);
  /* 16px zwischen Absätzen */
}
```

### 6. CTA Buttons

```css
.cta-button {
  padding: var(--space-xs) var(--space-sm);
  /* 8px oben/unten, 16px links/rechts */
}
```

---

## Verbotene Werte

Die folgenden Werte dürfen NIEMALS direkt verwendet werden:

```css
/* ❌ VERBOTEN — verwende stattdessen */
padding: 48px;      /* → var(--space-lg) oder --grid-margin */
gap: 28px;          /* → var(--space-md) */
margin: 120px;      /* → var(--space-xl) oder var(--col-2) */
padding: 24px;      /* → var(--space-md) */
gap: 12px;          /* → var(--space-sm) */
margin: 6px;        /* → var(--space-xs) */
```

---

## Erlaubte Ausnahmen

Diese Werte sind erlaubt, da sie kein Spacing-System betreffen:

```css
/* ✓ ERLAUBT */
width: 100%;
height: auto;
flex: 1;
grid-column: span 2;
border-width: 1px;
border-radius: var(--radius);
opacity: 0.5;
```

---

## Responsive Anpassung

```css
@media (max-width: 768px) {
  :root {
    /* Spacing bleibt gleich, Grid-Margin reduziert */
    --grid-margin: 24px;
  }
}

@media (max-width: 480px) {
  :root {
    --grid-margin: 16px;
  }
}
```

**Regel:** Die Spacing-Scale bleibt konsistent. Nur `--grid-margin` wird responsive angepasst.

---

## Übersicht: Was verwendet was?

| Komponente | Property | Wert |
|------------|----------|------|
| Section | padding | `--space-xl` (y), `--grid-margin` (x) |
| Section-auto | padding | `--space-lg` (y), `--grid-margin` (x) |
| Section-header | gap | `--space-sm` |
| Section-header | margin-bottom | `--space-md` |
| Card-Grid | gap | `--space-md` |
| Card | padding | `--space-md` |
| Card-title | margin-bottom | `--space-xs` |
| Paragraph | margin | `--space-sm` |
| CTA-Button | padding | `--space-xs` (y), `--space-sm` (x) |
| Inline-Icon | gap | `--space-xs` |

---

## Multiplikator-Regel

Alle Werte sind **Vielfache von 8px**:

| Variable | Multiplikator |
|----------|---------------|
| --space-xs | 1× (8px) |
| --space-sm | 2× (16px) |
| --space-md | 4× (32px) |
| --space-lg | 8× (64px) |
| --space-xl | 16× (128px) |

**Warum 8px?** Konsistent mit dem 8-Point Grid System, das in modernem UI-Design Standard ist.

---

⛔ **Bei Unsicherheit: Den Entscheidungsbaum durchgehen.**

→ See: `implementation-globals.md` für die CSS-Variable-Definition
→ See: `pattern-library-checklist.md` für den Consistency Audit
