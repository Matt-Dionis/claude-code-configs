# Mobile Strategy: Breakpoints & Responsive Patterns

> **Zweck**: Definitive Breakpoints und Responsive-Regeln für konsistentes Verhalten.
> **Audit-Lücke**: Breakpoints waren nicht explizit definiert.

---

## Die 3 Breakpoints (DEFINITIV)

| Name | Wert | Geräte | Anwendung |
|------|------|--------|-----------|
| Desktop | > 1024px | Desktop, Laptop | 12-Column Grid, volle Typografie |
| Tablet | 768px - 1024px | Tablets | 8-Column Grid, reduzierte Abstände |
| Mobile | < 768px | Smartphones | 4-Column Grid, gestapelte Layouts |

---

## CSS Custom Properties

```css
:root {
  /* BREAKPOINTS — als Reference (nicht als CSS-Variable nutzbar) */
  /* Desktop: > 1024px */
  /* Tablet: 768px - 1024px */
  /* Mobile: < 768px */

  /* GRID-MARGIN — responsive */
  --grid-margin: 48px;
}

@media (max-width: 1024px) {
  :root {
    --grid-margin: 32px;
  }
}

@media (max-width: 768px) {
  :root {
    --grid-margin: 24px;
  }
}

@media (max-width: 480px) {
  :root {
    --grid-margin: 16px;
  }
}
```

---

## Media Query Patterns

### Standard Pattern (Mobile-First NICHT empfohlen)

Wir verwenden **Desktop-First** weil:
- Award-Websites werden primär auf Desktop beurteilt
- Komplexe Layouts werden für Desktop designed
- Mobile ist die Vereinfachung, nicht die Basis

```css
/* Desktop (Standard) */
.component {
  /* Full layout */
}

/* Tablet */
@media (max-width: 1024px) {
  .component {
    /* Reduziertes Layout */
  }
}

/* Mobile */
@media (max-width: 768px) {
  .component {
    /* Gestapeltes Layout */
  }
}

/* Small Mobile */
@media (max-width: 480px) {
  .component {
    /* Minimales Layout */
  }
}
```

---

## Grid-Anpassungen

### Desktop (> 1024px)

```css
.grid-container {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-md);
}
```

### Tablet (768px - 1024px)

```css
@media (max-width: 1024px) {
  .grid-container {
    grid-template-columns: repeat(8, 1fr);
  }
}
```

### Mobile (< 768px)

```css
@media (max-width: 768px) {
  .grid-container {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

---

## Typography-Anpassungen

### Headline Sizes

```css
/* Desktop */
.type-display--xl {
  font-size: clamp(2rem, 5vw, 4.5rem);
}

/* Die clamp()-Funktion macht zusätzliche Media Queries unnötig */
/* Bei 768px: 5vw = 38px → passt */
/* Bei 375px: 5vw = 19px → Minimum 2rem (32px) greift */
```

### Statement (Sonderfall)

```css
.type-display--statement {
  font-size: clamp(4rem, 10vw, 12rem);
}

/* Bei 768px: 10vw = 77px ✓ */
/* Bei 375px: 10vw = 37.5px → Minimum 4rem (64px) greift */
```

---

## Layout-Patterns: Desktop → Mobile

### Two-Column to Stack

```css
.two-column {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-md);
}

@media (max-width: 768px) {
  .two-column {
    grid-template-columns: 1fr;
  }
}
```

### Sidebar to Top

```css
.with-sidebar {
  display: grid;
  grid-template-columns: 300px 1fr;
  gap: var(--space-lg);
}

@media (max-width: 1024px) {
  .with-sidebar {
    grid-template-columns: 1fr;
  }

  .sidebar {
    order: -1; /* Sidebar nach oben */
  }
}
```

### Offset Content

```css
.offset-content {
  margin-left: var(--col-2);
}

@media (max-width: 768px) {
  .offset-content {
    margin-left: 0;
  }
}
```

### Horizontal Scroll (Mobile)

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-md);
}

@media (max-width: 768px) {
  .card-grid {
    display: flex;
    overflow-x: auto;
    scroll-snap-type: x mandatory;
    -webkit-overflow-scrolling: touch;
    gap: var(--space-sm);
    padding-bottom: var(--space-sm);
  }

  .card-grid > * {
    flex: 0 0 85vw;
    scroll-snap-align: start;
  }
}
```

---

## Navigation: Desktop → Mobile

### Desktop

```css
.nav-links {
  display: flex;
  gap: var(--space-md);
}

.nav-toggle {
  display: none;
}
```

### Mobile

```css
@media (max-width: 768px) {
  .nav-toggle {
    display: block;
  }

  .nav-links {
    position: fixed;
    inset: 0;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    background: var(--color-black);
    opacity: 0;
    pointer-events: none;
    transition: opacity var(--duration-medium) var(--ease-out-expo);
  }

  .nav-links.open {
    opacity: 1;
    pointer-events: auto;
  }
}
```

---

## Section-Anpassungen

### Standard Section

```css
.section {
  min-height: 100vh;
  padding: var(--space-xl) var(--grid-margin);
}

@media (max-width: 768px) {
  .section {
    min-height: auto;
    padding: var(--space-lg) var(--grid-margin);
  }
}
```

### Hero Section

```css
.hero {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: var(--space-xl) var(--grid-margin);
}

@media (max-width: 768px) {
  .hero {
    min-height: 100svh; /* Safe viewport height für Mobile */
    justify-content: center;
  }
}
```

---

## Touch-Optimierung

### Touch Targets

```css
/* Minimum Touch Target: 44px × 44px (Apple HIG) */
.button,
.nav-link,
.link-arrow {
  min-height: 44px;
  display: inline-flex;
  align-items: center;
}

@media (max-width: 768px) {
  .nav-link {
    padding: var(--space-sm) 0;
  }
}
```

### Hover States → Touch States

```css
/* Desktop: Hover */
.card-hover:hover {
  transform: translateY(-4px);
}

/* Mobile: Active (touch feedback) */
@media (max-width: 768px) {
  .card-hover:hover {
    transform: none;
  }

  .card-hover:active {
    transform: scale(0.98);
  }
}
```

---

## Bildgrößen-Strategie

### srcset für Responsive Images

```jsx
<img
  src="/images/hero-1920.jpg"
  srcSet="
    /images/hero-480.jpg 480w,
    /images/hero-768.jpg 768w,
    /images/hero-1024.jpg 1024w,
    /images/hero-1920.jpg 1920w
  "
  sizes="
    (max-width: 480px) 100vw,
    (max-width: 768px) 100vw,
    (max-width: 1024px) 100vw,
    100vw
  "
  alt="Hero image"
  className="img-cover"
/>
```

### Bild-Größen Referenz

| Breakpoint | Bildbreite | Empfohlene Größe |
|------------|------------|------------------|
| Mobile | 100vw | 480px - 768px |
| Tablet | 100vw | 768px - 1024px |
| Desktop | 100vw | 1920px |
| Grid-Element (1/2) | 50vw | 960px |
| Grid-Element (1/3) | 33vw | 640px |

---

## Checkliste: Responsive Audit

Vor dem Launch für jede Page prüfen:

```
□ Navigation funktioniert auf Mobile (Hamburger + Overlay)
□ Hero-Text ist auf 375px lesbar
□ Keine horizontalen Scrollbars
□ Touch-Targets sind mindestens 44px
□ Bilder haben srcset für Performance
□ Grid stacked korrekt auf Mobile
□ Abstände passen (--grid-margin responsive)
□ Kein Content wird abgeschnitten
□ Footer ist vollständig sichtbar
□ Formulare sind auf Mobile bedienbar
```

---

## Übersicht: Was ändert sich wo?

| Eigenschaft | Desktop | Tablet | Mobile |
|-------------|---------|--------|--------|
| Grid Columns | 12 | 8 | 4 |
| Grid Margin | 48px | 32px | 24px |
| Section Height | 100vh | 100vh | auto |
| Section Padding | xl | xl | lg |
| Navigation | Inline | Inline | Hamburger |
| Card Grid | 3-col | 2-col | Horizontal Scroll |
| Offset Content | var(--col-2) | var(--col-1) | 0 |

---

⛔ **Desktop-First entwickeln, dann Mobile testen.**

→ See: `implementation-globals.md` für CSS-Variablen
→ See: `component-library-core.md` für responsive Komponenten
