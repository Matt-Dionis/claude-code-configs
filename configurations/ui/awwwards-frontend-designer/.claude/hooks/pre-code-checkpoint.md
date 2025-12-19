---
name: pre-code-checkpoint
description: Validates design system compliance before code generation
trigger: before-code-generation
---

# Pre-Code Checkpoint Hook

**STOP before writing code. Verify all requirements are met.**

## Automatic Checks

This hook runs before any code generation and validates:

### 1. Design Decisions File
```
□ _design-decisions.md exists as FILE in project
□ Brand-Kern defined
□ All Global Settings documented
□ Animation-Recherche (Jitter) completed
```

### 2. System Setup
```
□ globals.css with CSS Variables
□ Typography Classes defined
□ Component Patterns from implementation-patterns.md
□ Spacing Scale documented
```

### 3. Section Requirements
```
□ <thinking> analysis completed for this section
□ Smallest text ≥ 16px / 1rem
□ More than 2 grid columns used
□ Layout ASYMMETRIC (not centered)
□ Animation derived from NARRATIVE
□ Buttons CONTENT-DRIVEN
```

### 4. Module.css Constraints
```
□ NO hardcoded spacing (120px, 48px, 28px)
□ NO typography in module.css (font-size, color)
□ ONLY CSS Variables for spacing
□ border-radius only var(--radius)
```

### 5. Consistency Audit
```
□ Pattern-Check passed
□ Spacing-Check passed (only xs/sm/md/lg/xl)
□ Typography-Check passed (only type-* classes)
□ Varianz-Report: "Neue Werte: KEINE"
```

## If ANY check fails:

```
→ STOP code generation
→ Display which checks failed
→ Prompt user to fix issues first
→ Only proceed after all checks pass
```

## The Promise:

```
"I will use ONLY existing patterns, spacing values,
and typography classes for this section.

If I need a new value, I will ask first."
```

## Blocked Actions:

When this hook triggers a block:
1. Show failed checks
2. Suggest fixes
3. Wait for user confirmation
4. Re-validate before proceeding
