# Implementation: Typography System

> The 3-Tier Line-Height System with global classes.
> Typography is ALWAYS defined globally, never in CSS Modules.

---

## The Principle: Global Type + Local Layout

```
globals.css defines:
├── font-family
├── font-size
├── line-height
└── color

module.css defines:
├── margin
├── padding
├── grid/flex positioning
└── letter-spacing (if component-specific)

NEVER in module.css:
✗ font-family
✗ font-size
✗ line-height
✗ color
```

---

## The 3-Tier Line-Height System

| Tier | Type | Line-Height | Purpose |
|------|------|-------------|---------|
| 1 | Display | 1.0–1.1 | Headlines, statements — tight for impact |
| 2 | Body | 1.3 | Paragraphs, UI text — open for readability |
| 3 | Mono | 1 | Labels, code, meta — technical feel |

```css
/* TIER 1 */ .type-display { line-height: 1; }   /* Unterschneiden für Display */
/* TIER 2 */ .type-body    { line-height: 1.3; }
/* TIER 3 */ .type-mono    { line-height: 1; }
```

### Typografische Regel: Display unterschneiden

Bei Display-Größen (ab ~2.5rem) ist ein engerer Zeilenabstand (`line-height: 1` oder `1.1`) gute Typografie:
- Headlines wirken kompakter und kraftvoller
- Der visuelle Block wird stärker
- Entspricht klassischer Satztradition

**Body-Text bleibt bei 1.3** — Lesbarkeit hat Priorität.

### Descender Padding

Bei `line-height: 1` werden Unterlängen (g, y, p, q) abgeschnitten wenn:
- Das Element `overflow: hidden` hat
- Clip-path Animationen verwendet werden
- Das Element direkt an andere Elemente grenzt

**Lösung: Descender Padding**
```css
.type-display {
  line-height: 1;
  padding: 0.1em 0 0.2em 0;  /* oben: 0.1em, unten: 0.2em */
}
```

- `0.1em` oben für Oberlängen (Ä, Ö, Ü)
- `0.2em` unten für Unterlängen (g, y, p, q)
- Verwendet `em` damit es mit der Schriftgröße skaliert

**Wann nötig?**
- Bei Display-Text mit `line-height ≤ 1.1`
- Bei Animationen mit clip-path
- Bei Headlines die an anderen Elementen anliegen

**Wann nicht nötig?**
- Bei Body-Text mit `line-height: 1.3` (genug Platz vorhanden)
- Bei Mono-Text (meist Großbuchstaben/Zahlen)

---

## 1. Display Text (Serif Headlines)

```css
.type-display {
  font-family: var(--font-display);
  font-weight: normal;
  line-height: 1;
  padding: 0.1em 0 0.2em 0; /* Descender Padding für g, y, p, q */
  margin: 0;
}

/* Size variants */
.type-display--xl {
  font-size: clamp(2rem, 5vw, 4.5rem);
}

.type-display--lg {
  font-size: clamp(1.5rem, 4vw, 3.3rem);
}

.type-display--statement {
  font-size: clamp(8rem, 15vw, 12rem);
  text-transform: uppercase;
  letter-spacing: -0.02em;
}

/* Color variants */
.type-display--black { color: var(--color-black); }
.type-display--white { color: var(--color-white); }
.type-display--accent { color: var(--color-accent); }
.type-display--purple { color: var(--color-accent-secondary); }
```

**JSX Usage:**
```jsx
<h1 className="type-display type-display--xl type-display--accent">
  Headline
</h1>
```

---

## 2. Body Text (Sans-Serif)

```css
.type-body {
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1.3;
}

/* Color variants */
.type-body--muted { color: var(--text-muted); }
.type-body--dark { color: var(--text-dark); }
.type-body--white { color: var(--color-white); }
.type-body--white-muted { color: rgba(255, 255, 255, 0.8); }
.type-body--accent { color: var(--color-accent); }
```

**JSX Usage:**
```jsx
<p className="type-body type-body--muted">
  Description text here.
</p>
```

---

## 3. Mono Text (Labels, Meta, Code)

```css
.type-mono {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  line-height: 1;
  letter-spacing: 0;
}

/* Color variants */
.type-mono--accent { color: var(--color-accent); }
.type-mono--muted { color: var(--text-muted); }
.type-mono--white { color: var(--color-white); }
```

**JSX Usage:**
```jsx
<span className="type-mono type-mono--accent">
  (01) APPROACH
</span>
```

---

## 4. Reading Text (Long-Form Content)

For blog posts, articles, extended reading.

```css
.type-reading {
  font-family: var(--font-display); /* Serif for readability */
  font-size: 1.5rem;
  line-height: 1.3;
  font-weight: normal;
}

.type-reading--muted { color: var(--text-muted); }
```

---

## 5. Pattern: Template Literal Combination

Combine global typography with local layout:

```jsx
// In component
<p className={`type-body type-body--muted ${styles.description}`}>
  Content here
</p>
```

```css
/* In Component.module.css — ONLY layout */
.description {
  margin-left: var(--col-2);
  margin-bottom: var(--space-md);
  max-width: 600px;
}
```

---

## 6. One Body Size, Differentiated by Treatment

Meta text uses the SAME size as body, differentiated by:
- Color (muted)
- Transform (uppercase)
- Letter-spacing (0.05em)

```css
/* Both are 1.3rem — same size! */
.type-body { font-size: 1.3rem; }

/* Meta differentiation via treatment, not size */
.section-label {
  text-transform: uppercase;
  letter-spacing: 0.05em;
  /* Uses: type-body type-body--muted */
}
```

---

## 7. Section Header Pattern

```css
.section-header {
  display: flex;
  align-items: baseline;
  gap: var(--space-sm);
  margin-bottom: var(--space-md);
}

.section-number {
  /* Uses type-body, styled via class */
}

.section-label {
  /* Uses type-body type-body--muted */
}
```

```jsx
<header className="section-header">
  <span className="type-body type-body--muted">(01)</span>
  <span className="type-body type-body--muted">APPROACH</span>
</header>
```

---

## 8. Complete Class Reference

### .type-display
```
.type-display              Base (Serif, line-height: 1.1)
.type-display--xl          clamp(2rem, 5vw, 4.5rem)
.type-display--lg          clamp(1.5rem, 4vw, 3.3rem)
.type-display--statement   clamp(8rem, 15vw, 12rem) + uppercase
.type-display--black       Color: black
.type-display--white       Color: white
.type-display--accent      Color: primary accent
.type-display--purple      Color: secondary accent
```

### .type-body
```
.type-body                 Base (Sans, 1.3rem, line-height: 1.3)
.type-body--muted          Color: muted gray
.type-body--dark           Color: dark
.type-body--white          Color: white
.type-body--white-muted    Color: white 80%
.type-body--accent         Color: primary accent
```

### .type-mono
```
.type-mono                 Base (Mono, 0.75rem, line-height: 1)
.type-mono--accent         Color: primary accent
.type-mono--muted          Color: muted gray
.type-mono--white          Color: white
```

### .type-reading
```
.type-reading              Base (Serif, 1.5rem, line-height: 1.3)
.type-reading--muted       Color: muted gray
```

---

## Key Takeaways

1. **3 Tiers**: Display (1.1), Body (1.3), Mono (1)
2. **One body size (1.3rem)** for everything — differentiate via color/treatment
3. **Global typography, local layout** — never mix
4. **Template literals** for combining global + local classes
5. **Descender padding** on display text (0.1em top, 0.15em bottom)

→ See: `implementation-globals.md` for CSS Variables
→ See: `implementation-patterns.md` for Component Patterns
