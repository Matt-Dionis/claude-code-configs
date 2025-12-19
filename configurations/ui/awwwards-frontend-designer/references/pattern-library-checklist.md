# Pattern Library Checklist

> Schnelle Referenz für den Consistency Audit.
> Vor JEDER neuen Section/Page durchgehen.

---

## 1. Container Patterns

| Pattern | Klasse | Verwendung |
|---------|--------|------------|
| Full Height | `.section` | Standard-Sections (100vh) |
| Content Height | `.section-auto` | Content bestimmt Höhe |
| With Divider | `.section-with-divider` | Trennlinie oben |

---

## 2. Section Header Pattern

```jsx
<header className="section-header">
  <span className="type-body type-body--muted">(01)</span>
  <span className="type-body type-body--muted">LABEL</span>
</header>
```

---

## 3. Typography Combinations

| Context | Classes |
|---------|---------|
| Hero Statement | `type-display type-display--xl` + `type-body type-body--muted` |
| Section Headline | `type-display type-display--lg` |
| Body Text | `type-body` |
| Meta/Label | `type-body type-body--muted` |
| Card Number | `type-body type-body--muted` |
| Card Title | `type-body` oder `type-body--accent` |
| Card Description | `type-body type-body--muted` |
| Code/Formula | `type-mono type-mono--accent` |

---

## 4. Spacing Scale (NUR diese verwenden!)

| Variable | Wert | Verwendung |
|----------|------|------------|
| `--space-xs` | 0.5rem | Icon-Abstände, inline |
| `--space-sm` | 1rem | Kleine Abstände |
| `--space-md` | 2rem | Standard-Abstände, Gaps |
| `--space-lg` | 4rem | Section-Padding |
| `--space-xl` | 8rem | Große Trenner |

---

## 5. Layout Utilities

| Utility | Verwendung |
|---------|------------|
| `.offset-col-2` | Content 2 Spalten einrücken |
| `.indent-0` bis `.indent-4` | Staggered Typography |
| `.bleed-full` | Edge-to-edge (100vw) |
| `.bleed-left` / `.bleed-right` | Einseitiges Bleeding |

---

## 6. Animation Classes

| Class | Effekt |
|-------|--------|
| `.reveal-up` | Fade + translateY(20px) |
| `.fade-up` | Nur Fade |
| `.revealed` | Aktivierter Zustand |

---

## 7. Consistency Audit Template

Kopieren und ausfüllen vor jeder Section:

```
Section [X]: [Name]

Container: [ ] .section / [ ] .section-auto / [ ] .section-with-divider
Header: [ ] Ja (01) LABEL / [ ] Nein

Typography verwendet:
- [ ] type-display--xl
- [ ] type-display--lg
- [ ] type-body
- [ ] type-body--muted
- [ ] type-mono--accent

Spacing verwendet:
- [ ] xs
- [ ] sm
- [ ] md
- [ ] lg
- [ ] xl

Animation: [ ] reveal-up / [ ] fade-up / [ ] custom: ______

Neue Werte: [ ] KEINE / [ ] Begründung: ______
```

---

## 8. Verbotene Praktiken

```css
/* ✗ NIEMALS in module.css */
.element {
  font-size: 2rem;      /* → type-display--lg */
  color: #888;          /* → type-body--muted */
  padding: 48px;        /* → var(--space-lg) oder var(--space-xl) */
  gap: 28px;            /* → var(--space-md) */
  margin-left: 120px;   /* → var(--col-2) */
}
```

---

⛔ **Wenn etwas nicht in dieser Checklist steht → Zuerst fragen!**

---

→ See: `implementation-globals.md` for CSS Variables
→ See: `implementation-typography.md` for Typography Classes
→ See: `implementation-patterns.md` for Component Patterns
