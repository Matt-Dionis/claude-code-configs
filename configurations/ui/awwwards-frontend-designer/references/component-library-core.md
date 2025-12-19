# Component Library: Core Components

> **Zweck**: Die fehlenden Kern-Komponenten für vollständige Websites.
> **Audit-Lücke**: Navigation, Forms, Links, Images waren nicht definiert.

---

## 1. Navigation Pattern

### Desktop Navigation

```css
/* globals.css */
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: var(--space-md) var(--grid-margin);
  display: flex;
  justify-content: space-between;
  align-items: center;
  mix-blend-mode: difference;
}

.nav-logo {
  font-family: var(--font-body);
  font-size: 1.3rem;
  color: var(--color-white);
  text-decoration: none;
}

.nav-links {
  display: flex;
  gap: var(--space-md);
}

.nav-link {
  font-family: var(--font-body);
  font-size: 1.3rem;
  color: var(--color-white);
  text-decoration: none;
  opacity: 0.6;
  transition: opacity var(--duration-fast) var(--ease-out-expo);
}

.nav-link:hover,
.nav-link.active {
  opacity: 1;
}
```

### JSX Navigation

```jsx
<nav className="nav">
  <a href="/" className="nav-logo">BRANDNAME</a>
  <div className="nav-links">
    <a href="/work" className="nav-link">Work</a>
    <a href="/about" className="nav-link">About</a>
    <a href="/contact" className="nav-link">Contact</a>
  </div>
</nav>
```

### Mobile Navigation (Hamburger)

```css
/* globals.css */
.nav-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: var(--space-xs);
}

.nav-toggle-line {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--color-white);
  margin: 6px 0;
  transition: transform var(--duration-fast) var(--ease-out-expo);
}

@media (max-width: 768px) {
  .nav-toggle {
    display: block;
  }

  .nav-links {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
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

  .nav-link {
    font-size: clamp(2rem, 8vw, 4rem);
  }
}
```

---

## 2. Link Patterns

### Text Link (Inline)

```css
/* globals.css */
.link-inline {
  color: inherit;
  text-decoration: underline;
  text-underline-offset: 0.2em;
  transition: color var(--duration-fast) var(--ease-out-expo);
}

.link-inline:hover {
  color: var(--color-accent);
}
```

### Arrow Link (CTA)

```css
/* globals.css */
.link-arrow {
  display: inline-flex;
  align-items: center;
  gap: var(--space-xs);
  font-family: var(--font-body);
  font-size: 1.3rem;
  color: var(--color-accent);
  text-decoration: none;
  transition: gap var(--duration-fast) var(--ease-out-expo);
}

.link-arrow:hover {
  gap: var(--space-sm);
}

.link-arrow::after {
  content: '→';
  transition: transform var(--duration-fast) var(--ease-out-expo);
}

.link-arrow:hover::after {
  transform: translateX(4px);
}
```

### CTA Button (Filled)

```css
/* globals.css */
.cta-button {
  display: inline-flex;
  align-items: center;
  gap: var(--space-xs);
  padding: var(--space-xs) var(--space-sm);
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1;
  background: var(--color-accent);
  color: var(--color-white);
  text-decoration: none;
  border: none;
  cursor: pointer;
  transition: background var(--duration-fast) var(--ease-out-expo);
}

.cta-button:hover {
  background: var(--color-accent-secondary);
}
```

### JSX Link Examples

```jsx
{/* Inline Link */}
<p className="type-body">
  Read more about <a href="/about" className="link-inline">our approach</a>.
</p>

{/* Arrow Link */}
<a href="/work" className="link-arrow">View all projects</a>

{/* CTA Button */}
<a href="/contact" className="cta-button">Get in touch</a>
```

---

## 3. Form Components

### Text Input

```css
/* globals.css */
.input {
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1.3;
  padding: var(--space-sm);
  background: transparent;
  border: 1px solid var(--text-muted);
  color: var(--color-black);
  width: 100%;
  transition: border-color var(--duration-fast) var(--ease-out-expo);
}

.input:focus {
  outline: none;
  border-color: var(--color-accent);
}

.input::placeholder {
  color: var(--text-muted);
}

/* Dark variant */
.input--dark {
  border-color: rgba(255, 255, 255, 0.3);
  color: var(--color-white);
}

.input--dark:focus {
  border-color: var(--color-white);
}
```

### Textarea

```css
/* globals.css */
.textarea {
  font-family: var(--font-body);
  font-size: 1.3rem;
  line-height: 1.3;
  padding: var(--space-sm);
  background: transparent;
  border: 1px solid var(--text-muted);
  color: var(--color-black);
  width: 100%;
  min-height: 150px;
  resize: vertical;
  transition: border-color var(--duration-fast) var(--ease-out-expo);
}

.textarea:focus {
  outline: none;
  border-color: var(--color-accent);
}
```

### Label

```css
/* globals.css */
.label {
  display: block;
  font-family: var(--font-body);
  font-size: 1.3rem;
  color: var(--text-muted);
  margin-bottom: var(--space-xs);
}
```

### Form Group

```css
/* globals.css */
.form-group {
  margin-bottom: var(--space-md);
}
```

### JSX Form Example

```jsx
<form className={styles.contactForm}>
  <div className="form-group">
    <label className="label">Name</label>
    <input type="text" className="input" placeholder="Your name" />
  </div>

  <div className="form-group">
    <label className="label">Email</label>
    <input type="email" className="input" placeholder="your@email.com" />
  </div>

  <div className="form-group">
    <label className="label">Message</label>
    <textarea className="textarea" placeholder="Tell us about your project"></textarea>
  </div>

  <button type="submit" className="cta-button">Send message</button>
</form>
```

---

## 4. Image Patterns

### Responsive Image

```css
/* globals.css */
.img-responsive {
  width: 100%;
  height: auto;
  display: block;
}
```

### Cover Image (Fills Container)

```css
/* globals.css */
.img-cover {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

### Aspect Ratio Container

```css
/* globals.css */
.aspect-16-9 {
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.aspect-4-3 {
  aspect-ratio: 4 / 3;
  overflow: hidden;
}

.aspect-1-1 {
  aspect-ratio: 1 / 1;
  overflow: hidden;
}

.aspect-3-4 {
  aspect-ratio: 3 / 4;
  overflow: hidden;
}
```

### Image with Reveal Animation

```css
/* globals.css */
.img-reveal {
  opacity: 0;
  transform: scale(1.05);
  transition:
    opacity var(--duration-medium) var(--ease-out-expo),
    transform var(--duration-slow) var(--ease-out-expo);
}

.img-reveal.revealed {
  opacity: 1;
  transform: scale(1);
}
```

### JSX Image Examples

```jsx
{/* Standard responsive image */}
<img
  src="/images/project.jpg"
  alt="Project description"
  className="img-responsive"
/>

{/* Image in aspect ratio container */}
<div className="aspect-16-9">
  <img
    src="/images/hero.jpg"
    alt="Hero image"
    className="img-cover"
  />
</div>

{/* Image with reveal animation */}
<img
  src="/images/work.jpg"
  alt="Work sample"
  className={`img-responsive img-reveal ${isRevealed ? 'revealed' : ''}`}
/>
```

---

## 5. Footer Pattern

```css
/* globals.css */
.footer {
  padding: var(--space-xl) var(--grid-margin) var(--space-lg);
  background: var(--color-black);
}

.footer-grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-md);
}

.footer-info {
  grid-column: span 4;
}

.footer-nav {
  grid-column: span 4;
}

.footer-contact {
  grid-column: span 4;
}

.footer-bottom {
  grid-column: span 12;
  margin-top: var(--space-xl);
  padding-top: var(--space-md);
  border-top: 1px solid rgba(255, 255, 255, 0.2);
  display: flex;
  justify-content: space-between;
}

@media (max-width: 768px) {
  .footer-info,
  .footer-nav,
  .footer-contact {
    grid-column: span 12;
  }
}
```

### JSX Footer Example

```jsx
<footer className="footer">
  <div className="footer-grid">
    <div className="footer-info">
      <p className="type-body type-body--white">BRANDNAME</p>
      <p className="type-body type-body--white-muted">
        Brief description of what you do.
      </p>
    </div>

    <nav className="footer-nav">
      <a href="/work" className="type-body type-body--white-muted">Work</a>
      <a href="/about" className="type-body type-body--white-muted">About</a>
      <a href="/contact" className="type-body type-body--white-muted">Contact</a>
    </nav>

    <div className="footer-contact">
      <a href="mailto:hello@brand.com" className="type-body type-body--white">
        hello@brand.com
      </a>
    </div>

    <div className="footer-bottom">
      <span className="type-body type-body--white-muted">
        © 2024 BRANDNAME
      </span>
      <span className="type-body type-body--white-muted">
        All rights reserved
      </span>
    </div>
  </div>
</footer>
```

---

## 6. Card Patterns

### Standard Card

```css
/* globals.css */
.card {
  padding: var(--space-md);
  background: var(--color-white);
  border: 1px solid var(--text-muted);
}

.card-number {
  /* Uses: type-body type-body--muted */
  margin-bottom: var(--space-xs);
}

.card-title {
  /* Uses: type-body or type-body--accent */
  margin-bottom: var(--space-xs);
}

.card-description {
  /* Uses: type-body type-body--muted */
}
```

### Hover Card

```css
/* globals.css */
.card-hover {
  transition:
    transform var(--duration-fast) var(--ease-out-expo),
    box-shadow var(--duration-fast) var(--ease-out-expo);
}

.card-hover:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
}
```

---

## Übersicht: Alle Core Components

| Kategorie | Komponente | Globale Klasse |
|-----------|------------|----------------|
| Navigation | Desktop Nav | `.nav`, `.nav-logo`, `.nav-links`, `.nav-link` |
| Navigation | Mobile Nav | `.nav-toggle`, `.nav-links.open` |
| Links | Inline | `.link-inline` |
| Links | Arrow | `.link-arrow` |
| Links | CTA | `.cta-button` |
| Forms | Input | `.input`, `.input--dark` |
| Forms | Textarea | `.textarea` |
| Forms | Label | `.label` |
| Forms | Group | `.form-group` |
| Images | Responsive | `.img-responsive` |
| Images | Cover | `.img-cover` |
| Images | Aspect | `.aspect-16-9`, `.aspect-4-3`, `.aspect-1-1` |
| Images | Reveal | `.img-reveal` |
| Footer | Container | `.footer`, `.footer-grid` |
| Cards | Standard | `.card`, `.card-number`, `.card-title` |
| Cards | Hover | `.card-hover` |

---

⛔ **Diese Komponenten sind PFLICHT für vollständige Websites.**

→ See: `implementation-patterns.md` für Section-Patterns
→ See: `pattern-library-checklist.md` für den Consistency Audit
