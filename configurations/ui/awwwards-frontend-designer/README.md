# Awwwards Frontend Designer Claude Code Configuration 🏆

A comprehensive Claude Code configuration for building award-winning frontend designs. Based on analysis of 60 Awwwards-winner websites, this configuration provides specific rules for typography, layout, color, and rhythm that distinguish premium web experiences.

## ✨ Features

This configuration provides premium frontend design support:

- **5 Specialized AI Agents** for different aspects of design workflow
- **3 Powerful Commands** for design briefing and quality assurance
- **1 Pre-Code Hook** for consistency validation
- **24 Reference Documents** covering all aspects of award-winning design
- **Strict Design System** with defined typography, spacing, and patterns
- **Anti-Pattern Detection** to avoid common design mistakes

## 📦 Installation

1. Copy the configuration to your project:

```bash
# Copy the entire configuration
cp -r awwwards-frontend-designer/.claude your-project/
cp awwwards-frontend-designer/CLAUDE.md your-project/

# Optionally copy references for detailed documentation
cp -r awwwards-frontend-designer/references your-project/.claude/
```

2. The configuration will be automatically loaded when you start Claude Code.

## 📁 Configuration Structure

```text
.claude/
├── settings.json           # Main configuration with permissions and hooks
├── agents/                 # Specialized AI subagents
│   ├── creative-briefing.md       # Elevator-pitch and variant generation
│   ├── design-system-setup.md     # Global settings from brand core
│   ├── section-designer.md        # Section-by-section implementation
│   ├── consistency-auditor.md     # Pattern and spacing validation
│   └── quality-assurance.md       # Pre-launch quality checks
├── commands/               # Custom slash commands
│   ├── briefing.md               # Start creative briefing
│   ├── audit.md                  # Run consistency audit
│   └── checklist.md              # Pre-launch quality checklist
├── hooks/                  # Automation scripts
│   └── pre-code-checkpoint.md    # Consistency check before coding
└── references/             # 24 detailed reference documents
    ├── typography-baseline.md
    ├── spacing-scale.md
    ├── implementation-globals.md
    ├── implementation-typography.md
    ├── implementation-patterns.md
    ├── anti-patterns.md
    └── ... (18 more)

CLAUDE.md                   # Main expertise instructions
README.md                   # This file
```

## 🤖 Specialized Agents (5 Expert Agents)

| Agent | Description | Use Cases |
|-------|-------------|-----------|
| `creative-briefing` | Elevator-pitch and variant generator | Project kickoff, design direction, 3 variants (Safe/Bold/Experimental) |
| `design-system-setup` | Global settings architect | CSS variables, typography scale, spacing system, color palette |
| `section-designer` | Section implementation specialist | Hero sections, feature grids, testimonials, CTAs |
| `consistency-auditor` | Pattern and spacing validator | Pre-implementation checks, spacing compliance, typography consistency |
| `quality-assurance` | Pre-launch quality expert | Technical requirements, usability (30% of Awwwards score!), accessibility |

## 🛠️ Commands (3 Powerful Commands)

| Command | Description | Usage |
|---------|-------------|-------|
| `/briefing` | Start creative briefing session | `/briefing` - generates elevator-pitch and 3 design variants |
| `/audit` | Run consistency audit on section | `/audit [section-name]` - validates patterns, spacing, typography |
| `/checklist` | Run pre-launch quality checklist | `/checklist` - comprehensive quality validation |

## 🪝 Automation Hook

### Pre-Code Checkpoint

- **Consistency Validator** (`pre-code-checkpoint.md`)
  - Validates spacing uses only defined scale (xs/sm/md/lg/xl)
  - Checks typography follows 3-tier line-height system
  - Ensures CSS variables are used (no hardcoded values)
  - Reports any new values introduced

## 🎨 Core Design Principles

### 1. One Visual System

```css
/* Define ONCE in globals.css */
:root {
  --space-xs: 0.5rem;   /* 8px */
  --space-sm: 1rem;     /* 16px */
  --space-md: 2rem;     /* 32px */
  --space-lg: 4rem;     /* 64px */
  --space-xl: 8rem;     /* 128px */
}
```

### 2. Typography Hierarchy (3-Tier Line-Height)

| Tier | Type | Line-Height | Purpose |
|------|------|-------------|---------|
| 1 | Display | 1.0-1.1 | Headlines, statements - tight for impact |
| 2 | Body | 1.3 | Paragraphs, UI text - open for readability |
| 3 | Mono | 1.0 | Labels, code, meta - technical feel |

### 3. Module.css Constraints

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

## 🚫 Critical Prohibitions

These patterns are explicitly forbidden:

- `max-width` containers (1200px, 1400px)
- `margin: 0 auto` for centering
- Symmetric hero layouts
- Headlines smaller than 4vw in hero
- Generic fonts (Inter, Roboto, Arial)
- Same density/color across all sections
- Hardcoded values in module.css

## 📊 Workflow

### 1. Creative Briefing (MANDATORY)

```bash
/briefing
# → Elevator-Pitch generation
# → 3 Variants: Safe, Bold, Experimental
# → User selects variant
```

### 2. Design System Setup

```bash
"Create the design system"
# → Agent: design-system-setup
# → Creates _design-decisions.md
# → Generates globals.css with CSS Variables
```

### 3. Section-by-Section Implementation

```bash
"Implement Hero section"
# → Agent: consistency-auditor (check first!)
# → Agent: section-designer (then implement)
# → Pre-code checkpoint validates compliance
```

### 4. Final Validation

```bash
/checklist
# → Agent: quality-assurance
# → Technical requirements check
# → Usability validation (30% of Awwwards score!)
# → Accessibility audit
```

## 🎯 Thinking Keywords

Extended thinking for complex design decisions:

| Keyword | Effect |
|---------|--------|
| `think` | 4K tokens extended thinking |
| `megathink` | 10K tokens extended thinking |
| `ultrathink` | Maximum extended thinking |

## 🔧 Framework Support

Designed for use with:

- **Next.js 13-15** (App Router preferred)
- **React 18/19** with modern patterns
- **Tailwind CSS** (optional, with constraints)
- **shadcn/ui** (optional integration)
- **Vanilla CSS** with CSS Variables

## 📚 Reference Documents

All detailed documentation in `references/`:

| Category | Files |
|----------|-------|
| Core | typography-baseline.md, spacing-scale.md |
| Implementation | implementation-globals.md, implementation-typography.md |
| Patterns | implementation-patterns.md, pattern-library-checklist.md |
| Quality | anti-patterns.md, usability.md, technical-requirements.md |
| Design | color.md, layout.md, rhythm.md, section-design.md |

→ Complete list in: `references/FILE-INDEX.md`

## 🚀 Quick Start Example

```bash
# 1. Initialize a new Next.js project
npx create-next-app@latest my-award-site --typescript --tailwind

# 2. Copy Claude configuration
cd my-award-site
cp -r path/to/awwwards-frontend-designer/.claude .
cp path/to/awwwards-frontend-designer/CLAUDE.md .

# 3. Start creative briefing
# In Claude Code:
/briefing

# 4. Select variant and implement
# Claude now has full Awwwards-level design expertise!
```

## 🎯 What Makes This Configuration Special

### Based on Real Analysis

- **60 Awwwards winners analyzed** for patterns and principles
- **Strict rules** that distinguish award-winning from generic design
- **Anti-patterns documented** to avoid common mistakes
- **Usability focus** (30% of Awwwards scoring!)

### Key Capabilities

1. **Creative Briefing** - Generate 3 distinct design variants
2. **Design System Setup** - Consistent CSS variables and typography
3. **Section Design** - Award-winning patterns for every section type
4. **Consistency Auditing** - Validate before implementation
5. **Quality Assurance** - Pre-launch validation

### Perfect For

- Building portfolio and agency websites
- Creating landing pages with visual impact
- Implementing design systems from scratch
- Learning award-winning design principles
- Avoiding generic "template" aesthetics

## 🐛 Troubleshooting

### Common Issues

**Design feels generic:**
```bash
# Check if you're using forbidden patterns
/audit

# Ensure you started with briefing
/briefing
```

**Spacing inconsistent:**
```bash
# Verify only scale values are used
# Check module.css for hardcoded values
grep -r "px\|rem\|em" *.module.css
```

**Typography issues:**
```bash
# Ensure 3-tier line-height system
# Check typography classes are used, not inline styles
```

---

**Build award-winning websites** 🏆

*Transform Claude Code into a premium frontend designer with deep knowledge of what makes websites stand out.*

**Configuration Version:** 1.0.0 | **Based on:** Analysis of 60 Awwwards winners
