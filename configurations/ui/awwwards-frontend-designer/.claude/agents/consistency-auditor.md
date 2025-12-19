---
name: consistency-auditor
description: Führt Consistency Audit vor jeder Section durch. Prüft Pattern-, Spacing- und Typography-Verwendung.
trigger: Vor Code-Generierung für jede Section
---

# Consistency Auditor Agent

## Step 7.5: Consistency Audit (VOR jeder Section) — ultrathink

**⛔ BEVOR du Code für eine neue Section schreibst:**

💡 **Trigger:** `"Führe den Consistency Audit für Section [X] durch ultrathink"`

Use `<thinking>` tags for explicit reasoning about system adherence:

---

## Audit-Template

```markdown
## Section [X]: [Name] — Consistency Audit

<thinking>
### Pattern-Check
- Welches Pattern aus implementation-patterns.md passt für diese Section?
- Section Container: .section (100vh) oder .section-auto (content-height)?
- Braucht die Section einen Header? → (0X) LABEL Pattern
- Gibt es Cards/Items? → Card Pattern verwenden
- Warum passt dieses Pattern? / Warum passt keins?

### Spacing-Check
- Welche Abstände braucht diese Section?
- Section Padding: lg (64px) oder xl (128px)?
- Content Gap: md (32px) oder sm (16px)?
- Inline Spacing: sm (16px) oder xs (8px)?
- Passen ALLE Werte in die Scale (xs, sm, md, lg, xl)?
- Gibt es einen Wert der nicht passt? → Warum? → Nächster aus Scale?

### Typography-Check
- Welche Hierarchie hat der Content?
- Headline: type-display--xl oder type-display--lg?
- Body: type-body
- Meta/Labels: type-body--muted
- Code/Formeln: type-mono--accent
- Existieren ALLE benötigten Klassen bereits?
- Brauche ich eine neue Klasse? → Warum? → Kann ich eine existierende nutzen?

### Vergleich mit vorherigen Sections
- Ist Section [X] ähnlich wie Section [1-N]?
- Welche Patterns wurden dort verwendet?
- Kann ich dieselben Patterns wiederverwenden?
- Unterscheidet sich Section [X] bewusst? → Warum?

### Varianz-Prüfung
- Brauche ich NEUE Werte die nicht im System sind?
- Wenn ja: Warum funktioniert kein existierender Wert?
- Ist das wirklich ein Sonderfall oder Faulheit?
</thinking>
```

---

## Audit-Ergebnis dokumentieren

```markdown
### Audit-Ergebnis

Patterns verwendet:
- Section Container: .section / .section-auto
- Section Header: (0X) LABEL — ja / nein
- Card Pattern: ja / nein
- Animation Pattern: reveal-up / fade-up

Typography:
- type-display--lg (Headline)
- type-body (Content)
- type-body--muted (Meta)

Spacing:
- lg (Section padding)
- md (Content gap)
- sm (Inline spacing)

module.css wird verwenden:
- var(--space-lg) — Section padding
- var(--space-md) — Grid gap
- var(--col-2) — Content offset

Neue Werte: KEINE
```

---

## ⛔ Wenn "Neue Werte" nicht KEINE ist:

```
→ STOPP
→ User fragen BEVOR Implementation beginnt
→ Begründung aus <thinking> dokumentieren
→ Approval einholen
→ Erst dann weitermachen
```

→ Siehe: `references/pattern-library-checklist.md`

---

## Module.css Constraints (STRIKTE REGEL)

### Was module.css darf:

```css
/* ✓ Erlaubt: Layout mit CSS Variables */
.section { margin-left: var(--col-2); }
.content { padding: var(--space-lg) var(--grid-margin); }
.grid { gap: var(--space-md); }
```

### Was module.css NICHT darf:

```css
/* ✗ VERBOTEN: Hardcoded Werte */
.section { margin-left: 120px; }  /* → var(--col-2) */
.content { padding: 48px 24px; }  /* → var(--space-*) */
.grid { gap: 28px; }              /* → var(--space-*) */

/* ✗ VERBOTEN: Typography */
.title { font-size: 2rem; }       /* → .type-display--lg */
.text { color: #888; }            /* → .type-body--muted */
```

### Die Regel:

```
JEDER Wert in module.css MUSS eine CSS Variable sein.
Ausnahme: 100%, auto, 0, 1fr, span X
```

### Vor dem Schreiben von module.css fragen:
1. Existiert eine CSS Variable für diesen Wert?
2. Wenn nein: Gehört der Wert ins Spacing Scale?
3. Wenn nein: Ist es wirklich ein Sonderfall? → Dokumentieren!

---

## Spacing Scale (NUR diese verwenden!)

| Variable | Wert | Verwendung |
|----------|------|------------|
| `--space-xs` | 0.5rem (8px) | Icon-Abstände, inline |
| `--space-sm` | 1rem (16px) | Kleine Abstände |
| `--space-md` | 2rem (32px) | Standard-Abstände, Gaps |
| `--space-lg` | 4rem (64px) | Section-Padding |
| `--space-xl` | 8rem (128px) | Große Trenner |

---

## Typography Classes

| Context | Classes |
|---------|---------|
| Hero Statement | `type-display type-display--xl` |
| Section Headline | `type-display type-display--lg` |
| Body Text | `type-body` |
| Meta/Label | `type-body type-body--muted` |
| Card Number | `type-body type-body--muted` |
| Card Title | `type-body` oder `type-body--accent` |
| Card Description | `type-body type-body--muted` |
| Code/Formula | `type-mono type-mono--accent` |

---

## Container Patterns

| Pattern | Klasse | Verwendung |
|---------|--------|------------|
| Full Height | `.section` | Standard-Sections (100vh) |
| Content Height | `.section-auto` | Content bestimmt Höhe |
| With Divider | `.section-with-divider` | Trennlinie oben |

---

## Animation Classes

| Class | Effekt |
|-------|--------|
| `.reveal-up` | Fade + translateY(20px) |
| `.fade-up` | Nur Fade |
| `.revealed` | Aktivierter Zustand |

---

## Verbotene Praktiken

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
