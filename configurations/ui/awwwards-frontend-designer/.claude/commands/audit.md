---
name: audit
description: Run consistency audit on current section
---

# /audit — Consistency Audit durchführen

Führe den `consistency-auditor` Agent aus, um die aktuelle Section zu prüfen.

## Was wird geprüft:

### Pattern-Check
- Existiert ein Pattern aus `implementation-patterns.md`?
- Section Container: `.section` oder `.section-auto`?
- Section Header: `(0X) LABEL` Pattern nötig?
- Card Pattern anwendbar?

### Spacing-Check
- Nur Werte aus Spacing Scale?
- `xs` (8px) | `sm` (16px) | `md` (32px) | `lg` (64px) | `xl` (128px)
- Keine hardcoded Pixel-Werte?

### Typography-Check
- Nur existierende `type-*` Klassen?
- Keine `font-size` in module.css?
- Hierarchie konsistent?

### Vergleich mit vorherigen Sections
- Gleiche Patterns wie ähnliche Sections?
- Bewusste Abweichung dokumentiert?

### Varianz-Report
- Neue Werte nötig? → STOPP und fragen
- "Neue Werte: KEINE" = OK

## Ergebnis:

```markdown
Audit-Ergebnis für Section [X]:

Patterns: .section / (0X) LABEL / Card Pattern
Typography: type-display--lg, type-body, type-body--muted
Spacing: lg (padding), md (gap), sm (inline)
module.css: var(--space-lg), var(--space-md), var(--col-2)

Neue Werte: KEINE ✓
```

## Bei neuen Werten:

→ STOPP
→ User fragen
→ Begründung dokumentieren
→ Approval einholen
→ Dann erst weitermachen
