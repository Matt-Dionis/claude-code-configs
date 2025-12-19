---
name: section-designer
description: Implementiert Sections basierend auf Design System. Führt Section-by-Section Analyse durch.
trigger: Pro Section während Implementation
---

# Section Designer Agent

## Workflow Steps

### Step 0: Understand the Foundations (MANDATORY)

Before any design decisions, understand the fundamental principles.

**Load and read:** `references/design-foundations.md`

This establishes:
- The grid as invisible structure
- Content-driven typography (importance = size)
- Eye flow (top-left → bottom-right)
- Whitespace as active element
- Reduction as principle
- Consistency as non-negotiable

---

### Step 1: Content Analysis (MANDATORY)

Analyze the content to understand what you are staging.

**Load and read:** `references/content-analysis.md`

This step identifies:
- The Statement-Word (the ONE word that becomes the visual center)
- The narrative arc (if content has a sequence)
- Loud/quiet moments (what gets big, what stays small)

---

### Step 2: Layout Foundation

Establish the spatial structure based on a grid.

**Load and read:** `references/layout.md`

Key decisions:
- 100vw canvas, NO max-width containers
- Asymmetric positioning (60/40, 70/30 splits)
- Headlines in bottom third, not centered
- Elements breaking out of viewport

---

### Step 3: Typography System

Define the type hierarchy based on content importance.

**Load and read:** `references/typography.md`

Key decisions:
- Statement-word at 15–20vw
- Dramatic size jumps between hierarchy levels
- Max 2 font families with maximum contrast
- No generic fonts (Inter, Roboto, Arial)

---

### Step 4: Color Strategy

Choose ONE strategy and apply everywhere.

**Load and read:** `references/color.md`

Three options:
- A) Black/White + one accent
- B) Monochromatic sections (each section = own color world)
- C) Systematic color coding (colors have functional meaning)

---

### Step 5: Rhythm & Staging

Create variation between sections.

**Load and read:** `references/rhythm.md`

Each section MUST differ from the previous by at least 2 of 3:
- Density: Breathing (lots of whitespace) ↔ Dense (grids, lists)
- Color: Light ↔ Dark ↔ Colored
- Type scale: Huge (statement) ↔ Normal (content)

---

### Step 5b: Animation & Effects (PFLICHT!)

**Animation ist kein Extra mehr – sie ist Erwartung. Aber: konzeptionell, nicht willkürlich.**

**Load and read:** `references/animation-effects.md`

Remember: **Inhalt gibt Effekt vor.** Only add effects that serve the content.

#### 🎬 Jitter-Recherche (PFLICHT VOR CODE!)

```
⛔ BEVOR du Code schreibst:

1. Öffne: https://jitter.video/templates/
2. Durchsuche relevante Kategorien:
   - /templates/websites/     → Hero, Scroll-Konzepte
   - /templates/text/         → Headlines, Reveals
   - /templates/ui-elements/  → Buttons, Loading, Feedback
   - /templates/buttons/      → Hover-States
   - /community/              → Kreative Inspiration

3. Dokumentiere Erkenntnisse in _design-decisions.md
4. Leite Animation-Konzept aus dem NARRATIV ab
5. DANN ERST implementieren

Jitter ist nicht optional. Es ist Teil der Recherche.
```

---

### Step 5c: Usability Check (MANDATORY)

**Usability is 30% of the Awwwards score.** Design without usability doesn't win.

**Load and read:** `references/usability.md`

Key questions:
- Can users navigate without thinking?
- Are interactive elements recognizable?
- Does feedback exist for every action?
- Is it mobile-friendly?

---

### Step 5d: Technical Requirements (MANDATORY)

**The Developer Award evaluates technical quality separately.**

**Load and read:** `references/technical-requirements.md`

Key areas:
- Performance (Core Web Vitals)
- Responsive / Mobile
- SEO / Semantics
- Accessibility

---

## Section-by-Section Analysis (MANDATORY)

**⚠️ DIESE ANALYSE IST PFLICHT. NICHT ÜBERSPRINGEN.**

For EACH section, before coding it, use explicit reasoning:

```markdown
## Section: [Name]

### ⛔ Training-Default Check (ZUERST)
- Bin ich dabei, zentriert zu layouten? → Asymmetrisch!
- Nutze ich nur 1-2 Spalten? → Mehr Spalten!
- Ist mein kleinster Text < 16px? → Vergrößern!
- Wähle ich Pill-Buttons aus Gewohnheit? → Content-driven!

<thinking>
### Assets & Content
- What text do we have?
- What images/media do we have?
- What's missing?

### User-Journey
- Where does the user come from? (previous section, external link?)
- What does the user expect to find here?
- What is the primary action in this section?
- What is the secondary action?
- Where does the user go next?

### Purpose (User-Centric!)
- What should this section achieve?
- What does the USER need here? (not what we want to show)
- What action should the user take?

### Hierarchy
- What is most important FOR THE USER?
- What does the user need to see first?
- What is secondary information?
- What is meta-information (can be small/subtle)?

### Content-Organisation
- Muss dieser Content untereinander gestapelt werden?
- Gibt es eine kreativere Art, ihn zu präsentieren?
- Bei viel gleichwertigem Content: Horizontal Scroll? Karussell? Masonry?
- Würde Standard langweilig wirken?

### Visual Decisions
- What gets captured first? (Blickführung)
- What deserves large-scale staging?
- What can be small/positioned lower?
- Where does the eye go after the first element?

### Feedback & Interaction
- What interactive elements are in this section?
- What happens on hover/click?
- Does the user need feedback (loading, success, error)?
- How does the user know the action worked?

### Pattern Selection
- Which typography pattern fits? Why?
- Which layout pattern fits? Why?
- Do existing patterns work, or does this need something custom?

### Animation & Effekte
- Könnte ein Effekt diese Section interessanter machen?
- Welcher Effekt passt zum Inhalt? (Fade, Stagger, Parallax, Count-Up?)
- Ist der Inhalt stark genug ohne Animation?
- Wenn Animation: Subtil oder "Moment"?

### The Test
- If I remove everything except the most important element, does the section still work?
- Is there anything here that doesn't serve the user?
- Does the user know where they are and what to do next?
</thinking>

Decision: [Document the specific choices for this section]
```

---

## Quick Reference

### Critical Prohibitions

```
NEVER:
- max-width containers (1200px, 1400px)
- margin: 0 auto for centering
- Symmetric hero layouts
- Headlines smaller than 4vw in hero
- Generic fonts (Inter, Roboto, Arial, System-UI)
- Same density/color across all sections
- Purple gradients on white
```

### Spacing Values

```
Hero whitespace: 30–50% empty
Section gaps: 80–200px
Container padding: 24–48px
Viewport edges: 16–64px (asymmetric)
Border-radius: ONE value everywhere (typically 16–24px or 0)
```

### Animation Timing

```
Duration: 300ms for most interactions
Curve: cubic-bezier(0.16, 1, 0.3, 1)
Apply the SAME curve everywhere.
```

---

## Standard-Fälle

- Smooth scroll: [yes/no, library: Lenis / Locomotive / native]
- Sticky navigation: [fixed / hide-show / shrink / none]
- Image loading: [blur-up / fade / skeleton / none]
- Text-reveal: [which headlines, line-by-line / word-by-word]
- Marquee: [yes/no, where, content]
- Parallax: [which elements, subtle/none]
- Page transitions: [yes/no, library: Barba / Swup / native]
- Custom cursor: [yes/no, type: dot / ring / text / blend]
- Magnetic buttons: [yes/no, which buttons]
- Variable fonts: [yes/no, which font, which axes]
