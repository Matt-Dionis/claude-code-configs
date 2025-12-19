# Implementation: CSS Globals

> Copy-paste starter for `globals.css`. Adapt values per project, keep the system.

---

## The Principle

```
globals.css contains:
├── CSS Custom Properties (design tokens)
├── Base Reset
├── Typography Classes (font, size, line-height, color)
├── Layout Utilities (section, bleed, offset)
└── Animation Base Classes

[Component].module.css contains:
├── Layout ONLY (margin, padding, grid, flex)
├── Component-specific positioning
└── Animation states (.revealed)

NEVER put typography in module.css!
```

---

## 1. CSS Custom Properties Template

Adapt the VALUES, keep the NAMES.

```css
:root {
  /* ========================================
     COLORS (adapt per project)
     ======================================== */
  --color-black: #21201F;
  --color-white: #FFFFFF;
  --color-grey: #F6F4F3;
  --color-accent: #FF7546;           /* Primary brand color */
  --color-accent-secondary: #9856E8; /* Secondary accent */

  /* Text Colors */
  --text-light: var(--color-white);
  --text-dark: var(--color-black);
  --text-muted: #A8A5A3;             /* 60% opacity feel */

  /* ========================================
     TYPOGRAPHY (adapt fonts per project)
     ======================================== */
  --font-display: 'Signifier', Georgia, serif;
  --font-body: 'Soehne', -apple-system, sans-serif;
  --font-mono: 'Soehne Mono', 'SF Mono', monospace;

  /* Type Scale — 3 core sizes */
  --text-display: clamp(2rem, 5vw, 4.5rem);
  --text-body: 1.3rem;
  --text-mono: 0.75rem;

  /* ========================================
     SPACING SCALE
     ======================================== */
  --space-xs: 0.5rem;   /* 8px */
  --space-sm: 1rem;     /* 16px */
  --space-md: 2rem;     /* 32px */
  --space-lg: 4rem;     /* 64px */
  --space-xl: 8rem;     /* 128px */

  /* ========================================
     GRID
     ======================================== */
  --grid-columns: 12;
  --grid-gutter: 32px;
  --grid-margin: 1.25rem;

  /* Column offset helper: 2 columns = ~16.67% */
  --col-2: calc((100vw - 2.5rem) / 12 * 2);

  /* ========================================
     ANIMATION
     ======================================== */
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-out-quad: cubic-bezier(0.25, 0.46, 0.45, 0.94);
  --duration-fast: 0.3s;
  --duration-medium: 0.6s;
  --duration-slow: 1s;

  /* ========================================
     Z-INDEX
     ======================================== */
  --z-navigation: 100;
  --z-loader: 200;
  --z-modal: 300;
}
```

---

## 2. Base Reset

```css
*, *::before, *::after {
  box-sizing: border-box;
}

html {
  font-size: 16px;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

body {
  margin: 0;
  padding: 0;
  font-family: var(--font-body);
  font-size: var(--text-body);
  line-height: 1.3;
  color: var(--text-dark);
  background: var(--color-white);
  overflow-x: hidden;
}
```

---

## 3. Section Containers

```css
/* Standard section: full viewport height, centered content */
.section {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: var(--space-xl) var(--grid-margin);
  position: relative;
}

/* Auto-height section: content determines height */
.section-auto {
  min-height: auto;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  padding: var(--space-lg) var(--grid-margin);
}

/* Section with top divider line */
.section-with-divider {
  padding-top: calc(var(--space-xl) + 1px);
}

.section-with-divider::before {
  content: '';
  position: absolute;
  top: 0;
  left: var(--grid-margin);
  right: var(--grid-margin);
  height: 1px;
  background: var(--text-muted);
  opacity: 0.3;
}
```

---

## 4. Background Utilities

```css
.bg-white { background-color: var(--color-white); }
.bg-black { background-color: var(--color-black); }
.bg-grey { background-color: var(--color-grey); }
.bg-accent { background-color: var(--color-accent); }
```

---

## 5. Bleed Utilities (Edge-to-Edge)

```css
/* Full bleed: escapes container, spans viewport */
.bleed-full {
  width: 100vw;
  margin-left: calc(-50vw + 50%);
}

/* Left bleed: extends to left edge */
.bleed-left {
  margin-left: calc(-1 * var(--grid-margin));
  padding-left: var(--grid-margin);
}

/* Right bleed: extends to right edge */
.bleed-right {
  margin-right: calc(-1 * var(--grid-margin));
  padding-right: var(--grid-margin);
}
```

---

## 6. Offset Utilities

```css
/* 2-column offset: standard content indent */
.offset-col-2 {
  margin-left: var(--col-2);
}

/* Staggered line indents for typography */
.indent-0 { margin-left: 0; }
.indent-1 { margin-left: 5vw; }
.indent-2 { margin-left: 10vw; }
.indent-3 { margin-left: 15vw; }
.indent-4 { margin-left: 20vw; }

@media (max-width: 768px) {
  .offset-col-2 { margin-left: 0; }
  .indent-1 { margin-left: 0; }
  .indent-2 { margin-left: 5vw; }
  .indent-3 { margin-left: 10vw; }
  .indent-4 { margin-left: 15vw; }
}
```

---

## 7. Animation Base Classes

```css
/* Reveal from bottom */
.reveal-up {
  opacity: 0;
  transform: translateY(20px);
  transition:
    opacity var(--duration-medium) var(--ease-out-expo),
    transform var(--duration-medium) var(--ease-out-expo);
}

.reveal-up.revealed {
  opacity: 1;
  transform: translateY(0);
}

/* Fade only */
.fade-up {
  opacity: 0;
  transition: opacity var(--duration-medium) var(--ease-out-expo);
}

.fade-up.revealed {
  opacity: 1;
}

/* Stagger children: automatic delays */
.stagger-children.revealed > *:nth-child(1) { transition-delay: 0.1s; }
.stagger-children.revealed > *:nth-child(2) { transition-delay: 0.2s; }
.stagger-children.revealed > *:nth-child(3) { transition-delay: 0.3s; }
.stagger-children.revealed > *:nth-child(4) { transition-delay: 0.4s; }
.stagger-children.revealed > *:nth-child(5) { transition-delay: 0.5s; }
```

---

## 8. Responsive Breakpoints

```css
/* Tablet: 1024px */
@media (max-width: 1024px) {
  :root {
    --grid-columns: 6;
    --grid-gutter: 24px;
  }
}

/* Mobile: 768px */
@media (max-width: 768px) {
  :root {
    --grid-columns: 4;
    --grid-gutter: 16px;
  }

  .section {
    min-height: auto;
    padding-top: var(--space-lg);
    padding-bottom: var(--space-lg);
  }
}
```

---

## 9. Accessibility: Reduced Motion

Respektiert System-Einstellungen für Bewegungsempfindliche User.

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

**Was passiert:**
- Alle Animationen laufen instant (0.01ms)
- User sehen sofort den Endzustand
- Die Seite funktioniert komplett, nur ohne Bewegung

**Warum wichtig:**
- WCAG 2.1 Empfehlung (Accessibility-Standard)
- User mit Bewegungsempfindlichkeit (Schwindel, Übelkeit)
- User die Animationen als ablenkend empfinden

---

## 10. Selection Styling

Anpassung der Text-Markierung an Brand-Farben.

```css
::selection {
  background: var(--color-accent);
  color: var(--color-black);
}
```

**Hinweis**: Die Farben müssen zum Farbsystem passen:
- Hintergrund: Accent-Farbe (z.B. Orange)
- Text: Kontrastreiche Farbe (meist Schwarz oder Weiß)

---

## 11. Focus States (Accessibility)

Sichtbare Focus-Indikatoren für Keyboard-Navigation.

```css
:focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 4px;
}
```

**Wichtig**: Niemals `outline: none` ohne Alternative!

---

## Usage Notes

1. **Colors**: Replace `--color-accent` with your brand color
2. **Fonts**: Replace font families, keep the variable names
3. **Spacing**: The scale (xs→xl) rarely needs changing
4. **Grid**: 12 columns is standard; 8 or 10 for simpler layouts

→ See: `implementation-typography.md` for Typography Classes
→ See: `implementation-patterns.md` for Component Patterns
