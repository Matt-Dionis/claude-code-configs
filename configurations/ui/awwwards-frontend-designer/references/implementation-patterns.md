# Implementation: Component Patterns

> Reusable patterns for sections, headers, CTAs, and cards.
> Adapt values, keep structure.

---

## 1. Section Container Pattern

### Standard Section (100vh)

```css
/* globals.css */
.section {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: var(--space-xl) var(--grid-margin);
  position: relative;
}
```

```jsx
<section className="section bg-white">
  {/* Content */}
</section>
```

### Auto-Height Section

```css
.section-auto {
  min-height: auto;
  padding: var(--space-lg) var(--grid-margin);
}
```

### Section with Divider

```css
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

## 2. Section Header Pattern `(01) Label`

### CSS (globals.css)

```css
.section-header {
  display: flex;
  align-items: baseline;
  gap: var(--space-sm);
  margin-bottom: var(--space-md);
  opacity: 0;
  transition: opacity var(--duration-medium) var(--ease-out-expo);
}

.section-header.revealed {
  opacity: 1;
}
```

### JSX Component

```jsx
function SectionHeader({ number, label, isRevealed }) {
  return (
    <header className={`section-header ${isRevealed ? 'revealed' : ''}`}>
      <span className="type-body type-body--muted">({number})</span>
      <span className="type-body type-body--muted">{label}</span>
    </header>
  );
}

// Usage
<SectionHeader number="01" label="APPROACH" isRevealed={isVisible} />
```

---

## 3. Staggered Typography Pattern

Creates the "geological layers" effect with horizontal offsets.

### CSS (globals.css)

```css
.indent-0 { margin-left: 0; }
.indent-1 { margin-left: 5vw; }
.indent-2 { margin-left: 10vw; }
.indent-3 { margin-left: 15vw; }

@media (max-width: 768px) {
  .indent-1 { margin-left: 0; }
  .indent-2 { margin-left: 5vw; }
  .indent-3 { margin-left: 10vw; }
}
```

### CSS (module.css — layout only)

```css
.typography {
  margin-left: var(--col-2);
  margin-bottom: var(--space-xl);
}

@media (max-width: 768px) {
  .typography {
    margin-left: 0;
  }
}
```

### JSX

```jsx
<div className={styles.typography}>
  <p className="type-display type-display--xl indent-0">First line</p>
  <p className="type-display type-display--xl indent-1">Second line</p>
  <p className="type-display type-display--xl indent-2 type-display--accent">
    Third line
  </p>
</div>
```

---

## 4. CTA Button Pattern

### Primary CTA (Filled)

```css
.cta-button {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.25rem 0.5rem;
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1;
  text-decoration: none;
  background: var(--color-accent);
  color: var(--color-white);
  border: none;
  cursor: pointer;
  transition: background var(--duration-fast) var(--ease-out-expo);
}

.cta-button:hover {
  background: var(--color-accent-secondary);
}
```

```jsx
<a href="/contact" className="cta-button">
  Get in touch <span>→</span>
</a>
```

### Secondary CTA (Underline on Hover)

```css
.link-arrow {
  font-family: var(--font-body);
  font-size: 1.3rem;
  color: var(--color-accent);
  text-decoration: none;
  transition: color var(--duration-fast) ease;
}

.link-arrow:hover {
  color: var(--color-accent-secondary);
}
```

---

## 5. Card Pattern

### CSS (globals.css)

```css
.card-number {
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1.3;
  color: var(--text-muted);
  margin-bottom: var(--space-xs);
}

.card-title {
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1.3;
  margin: 0 0 var(--space-xs) 0;
}

.card-title--accent { color: var(--color-accent); }

.card-description {
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1.3;
  color: var(--text-muted);
  margin: 0;
}
```

### JSX

```jsx
<div className={styles.card}>
  <span className="card-number">(01)</span>
  <h3 className="card-title card-title--accent">Card Title</h3>
  <p className="card-description">Card description text here.</p>
</div>
```

---

## 6. Horizontal Scroll Pattern

### CSS (globals.css)

```css
.horizontal-scroll {
  display: flex;
  gap: var(--space-md);
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}

.horizontal-scroll::-webkit-scrollbar {
  display: none;
}

.horizontal-scroll > * {
  flex-shrink: 0;
  scroll-snap-align: start;
}
```

### JSX

```jsx
<div className="horizontal-scroll">
  {items.map(item => (
    <div key={item.id} className={styles.card}>
      {/* Card content */}
    </div>
  ))}
</div>
```

---

## 7. Animation Reveal Pattern

### CSS (globals.css)

```css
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
```

### React Hook

```jsx
function useIntersectionReveal(threshold = 0.1) {
  const [isRevealed, setIsRevealed] = useState(false);
  const ref = useRef(null);

  useEffect(() => {
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting) {
          setIsRevealed(true);
          observer.disconnect();
        }
      },
      { threshold }
    );

    if (ref.current) observer.observe(ref.current);
    return () => observer.disconnect();
  }, [threshold]);

  return { ref, isRevealed };
}

// Usage
function Section() {
  const { ref, isRevealed } = useIntersectionReveal();

  return (
    <section ref={ref}>
      <div className={`reveal-up ${isRevealed ? 'revealed' : ''}`}>
        Content
      </div>
    </section>
  );
}
```

---

## 8. Module CSS Best Practice

### What belongs in module.css

```css
/* Component.module.css — LAYOUT ONLY */

.section {
  /* Container layout */
}

.header {
  margin-bottom: var(--space-md);
}

.content {
  margin-left: var(--col-2);
  max-width: 800px;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-md);
}

@media (max-width: 768px) {
  .content {
    margin-left: 0;
  }

  .grid {
    grid-template-columns: 1fr;
  }
}
```

### What does NOT belong in module.css

```css
/* NEVER in module.css */
.title {
  font-family: var(--font-display);  /* ✗ */
  font-size: 2rem;                   /* ✗ */
  line-height: 1.1;                  /* ✗ */
  color: var(--color-accent);        /* ✗ */
}

/* These belong in globals.css as .type-display--* classes */
```

---

## 9. Formula/Code Line Pattern

For displaying formulas, code snippets, or technical labels.

### CSS (module.css — layout only)

```css
.formula {
  margin-left: var(--col-2);
  margin-bottom: var(--space-lg);
  white-space: nowrap;
  opacity: 0;
  transition: opacity var(--duration-medium) var(--ease-out-expo);
}

.formula.revealed {
  opacity: 1;
}

@media (max-width: 768px) {
  .formula {
    margin-left: 0;
    overflow-x: auto;
  }
}
```

### JSX

```jsx
<div className={`type-mono type-mono--accent ${styles.formula} ${isRevealed ? styles.revealed : ''}`}>
  excavate(brand) → discover(identity)
</div>
```

---

## Key Takeaways

1. **Section = container** with min-height, flex, padding
2. **Header = (number) + label** with type-body classes
3. **Typography = staggered indents** via indent-0/1/2/3
4. **Cards = number + title + description** with consistent typography
5. **Animation = reveal-up + .revealed** with Intersection Observer
6. **Module CSS = LAYOUT ONLY** — margin, padding, grid, flex

→ See: `implementation-globals.md` for CSS Variables
→ See: `implementation-typography.md` for Typography Classes
