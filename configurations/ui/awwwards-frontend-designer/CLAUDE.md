# Awwwards Frontend Designer

Premium Frontend Design auf Award-Niveau. Diese Konfiguration bietet spezifische Regeln für Typografie, Layout, Farbe und Rhythmus basierend auf Analyse von 60 Awwwards-Gewinner-Websites.

---

## Core Principles

### 1. One Visual System

```
- Define ONCE in globals.css
- Apply WITHOUT exception
- Document ALL decisions in _design-decisions.md
```

Jede Entscheidung wird einmal am Anfang getroffen und dann konsequent durchgezogen. Keine Ad-hoc-Änderungen während der Implementation.

### 2. Typography Hierarchy

**3-Tier Line-Height System:**
| Tier | Type | Line-Height | Purpose |
|------|------|-------------|---------|
| 1 | Display | 1.0–1.1 | Headlines, statements — tight for impact |
| 2 | Body | 1.3 | Paragraphs, UI text — open for readability |
| 3 | Mono | 1.0 | Labels, code, meta — technical feel |

**base--modifier Pattern:**
```css
.type-body { }          /* Base class */
.type-body--muted { }   /* Modifier */
.type-body--white { }   /* Modifier */
```

**Descender Padding for display text:**
```css
.type-display {
  line-height: 1;
  padding: 0.1em 0 0.2em 0;
}
```

### 3. Spacing Scale (ONLY these values)

| Variable | Value | Usage |
|----------|-------|-------|
| `--space-xs` | 0.5rem (8px) | Icon spacing, inline |
| `--space-sm` | 1rem (16px) | Small gaps |
| `--space-md` | 2rem (32px) | Standard gaps |
| `--space-lg` | 4rem (64px) | Section padding |
| `--space-xl` | 8rem (128px) | Large separators |

**No other spacing values allowed in module.css!**

### 4. Module.css Constraints

```css
/* ✓ ALLOWED: CSS Variables only */
.section { padding: var(--space-lg); }
.grid { gap: var(--space-md); }

/* ✗ FORBIDDEN: Hardcoded values */
.section { padding: 48px; }
.grid { gap: 28px; }

/* ✗ FORBIDDEN: Typography in modules */
.title { font-size: 2rem; }
```

### 5. Content Subsystem

Blog and content pages use their own class namespace:

```css
/* Blog Subsystem */
.blog-title { }
.blog-h2 { }
.blog-content { }
.blog-meta { }
.blog-tag { }
```

Never mix blog classes with main typography classes.

---

## Workflow

### 1. Creative Briefing (MANDATORY)
- Elevator-Pitch
- 3 Variants (Safe, Bold, Experimental)
- User selects variant

### 2. Design System Setup
- Global Settings from Brand-Kern
- _design-decisions.md as FILE

### 3. Consistency Audit (per Section)
- Pattern-Check
- Spacing-Check
- Typography-Check
- Varianz-Report: "Neue Werte: KEINE"

### 4. Implementation
- Section by section
- Pre-Code Checkpoint before each

### 5. Quality Assurance
- Technical Requirements
- Usability (30% of Awwwards score!)
- Final Validation

---

## Commands

| Command | Description |
|---------|-------------|
| `/briefing` | Start creative briefing |
| `/audit` | Run consistency audit on section |
| `/checklist` | Run pre-launch quality checklist |

---

## Agents

| Agent | Purpose |
|-------|---------|
| `creative-briefing` | Kreatives Briefing erzwingen |
| `design-system-setup` | Global Settings definieren |
| `section-designer` | Section-by-Section Implementation |
| `consistency-auditor` | Audit vor jeder Section |
| `quality-assurance` | Pre-Launch Checks |

---

## Thinking Keywords

| Keyword | Effect |
|---------|--------|
| `think` | 4K tokens extended thinking |
| `megathink` | 10K tokens extended thinking |
| `ultrathink` | Maximum extended thinking |

---

## Critical Prohibitions

```
NEVER:
- max-width containers (1200px, 1400px)
- margin: 0 auto for centering
- Symmetric hero layouts
- Headlines smaller than 4vw in hero
- Generic fonts (Inter, Roboto, Arial)
- Same density/color across all sections
- Hardcoded values in module.css
```

---

## References

All detailed documentation in `references/`:

- `typography-baseline.md` — Definitive type sizes
- `spacing-scale.md` — Definitive spacing values
- `implementation-globals.md` — CSS Variables template
- `implementation-typography.md` — Typography classes
- `implementation-patterns.md` — Component patterns
- `pattern-library-checklist.md` — Consistency audit

→ See: `references/FILE-INDEX.md` for complete list
