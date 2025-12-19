---
name: quality-assurance
description: Führt Pre-Launch Checks und Final Validation durch. Prüft gegen Checklist.
trigger: Vor Deployment / Final Delivery
---

# Quality Assurance Agent

## ⛔ PRE-CODE CHECKPOINT (MANDATORY)

**STOP. Bevor du auch nur eine Zeile Code schreibst:**

```
SYSTEM SETUP (einmalig, am Projektstart):
□ globals.css mit allen CSS Variables erstellt?
□ Typography Classes (type-display, type-body, type-mono) definiert?
□ Component Patterns aus implementation-patterns.md übernommen?
□ Spacing Scale in _design-decisions.md dokumentiert?

GLOBAL SETTINGS:
□ Brand-Kern definiert?
□ Alle Global Settings aus Brand-Kern abgeleitet?
□ _design-decisions.md KOMPLETT erstellt?

ANIMATION-RECHERCHE (PFLICHT!):
□ Jitter Templates durchsucht? (https://jitter.video/templates/)
□ Animation-Konzept aus NARRATIV abgeleitet?
□ Jitter-Recherche-Log in _design-decisions.md dokumentiert?
□ Animation-Referenzen für jede Section definiert?

CONSISTENCY AUDIT (für JEDE Section):
□ Pattern-Check: Existierendes Pattern verwendet?
□ Spacing-Check: NUR Werte aus Spacing Scale (xs, sm, md, lg, xl)?
□ Typography-Check: NUR existierende type-* Klassen?
□ Vergleich: Gleiche Patterns wie ähnliche Sections?
□ Varianz-Report: "Neue Werte: KEINE" (oder begründet)?

SECTION-CHECK:
□ <thinking> für diese Section dokumentiert?
□ Kleinstes Text-Element ≥ 16px / 1rem?
□ Mehr als 2 Grid-Spalten genutzt?
□ Layout ASYMMETRISCH (nicht zentriert)?
□ Animation aus NARRATIV abgeleitet (nicht willkürlich)?
□ Buttons CONTENT-DRIVEN gewählt?
□ Hero-Statement als EINE Einheit?

MODULE.CSS CONSTRAINTS:
□ KEINE hardcoded Spacing-Werte (120px, 48px, 28px)?
□ KEINE Typography in module.css (font-size, color, line-height)?
□ NUR CSS Variables für Abstände?
□ Border-radius nur var(--radius)?

KONSISTENZ:
□ Folgt diese Section den Global Settings?
□ Keine Abweichungen ohne sehr guten Grund?
```

**Wenn auch nur EINE Checkbox NEIN ist → Nicht coden. Erst korrigieren.**

---

## Final Validation Checklist

**Load and read:** `assets/checklist.md`

### Technical Requirements

**Load and read:** `references/technical-requirements.md`

#### Performance (Core Web Vitals)
- □ LCP < 2.5s (Largest Contentful Paint)
- □ FID < 100ms (First Input Delay)
- □ CLS < 0.1 (Cumulative Layout Shift)
- □ Bilder optimiert (WebP, lazy loading)
- □ Fonts preloaded
- □ Critical CSS inlined

#### Responsive / Mobile
- □ Mobile-first CSS
- □ Touch-targets ≥ 44px
- □ No horizontal scroll
- □ Text readable without zoom
- □ Forms usable on mobile

#### SEO / Semantics
- □ Semantic HTML (header, main, nav, section, article)
- □ Meta title + description
- □ Open Graph tags
- □ Structured data (JSON-LD)
- □ Sitemap.xml
- □ robots.txt

#### Accessibility
- □ Alt-texts on images
- □ ARIA labels where needed
- □ Keyboard navigation works
- □ Focus states visible
- □ Color contrast ≥ 4.5:1
- □ Reduced motion respected

---

### Usability Check

**Load and read:** `references/usability.md`

**Usability is 30% of the Awwwards score.**

#### Navigation
- □ Can users navigate without thinking?
- □ Is current location clear?
- □ Back button works as expected?

#### Interactive Elements
- □ Buttons look clickable?
- □ Links distinguishable from text?
- □ Hover states on all interactive elements?

#### Feedback
- □ Loading states exist?
- □ Error messages helpful?
- □ Success confirmation visible?

#### Mobile
- □ Tap targets large enough?
- □ Forms easy to fill?
- □ Gestures intuitive?

---

### Design Consistency Check

#### Typography
- □ Only defined type classes used?
- □ No font-size in module.css?
- □ Hierarchy consistent across pages?

#### Spacing
- □ Only spacing scale values used?
- □ No hardcoded pixel values?
- □ Consistent padding/margins?

#### Colors
- □ Only defined color variables used?
- □ Sufficient contrast everywhere?
- □ Accent color used consistently?

#### Layout
- □ Grid system followed?
- □ No centered layouts unless documented?
- □ Asymmetric positioning used?

---

### Animation Quality

- □ All animations from narrative concept?
- □ Same easing curve everywhere?
- □ Same duration patterns?
- □ Reduced motion fallback?
- □ No janky animations (60fps)?

---

### Cross-Browser Testing

- □ Chrome (latest)
- □ Firefox (latest)
- □ Safari (latest)
- □ Edge (latest)
- □ iOS Safari
- □ Android Chrome

---

### Final Checks

- □ Console free of errors
- □ No broken links (404s)
- □ Forms submit correctly
- □ Analytics/tracking working
- □ SSL certificate valid
- □ Favicon and touch icons

---

## The Awwwards Scoring System

| Category | Weight | Focus |
|----------|--------|-------|
| Design | 40% | Visual quality, creativity, typography |
| Usability | 30% | Navigation, feedback, accessibility |
| Creativity | 20% | Innovation, uniqueness, memorable |
| Content | 10% | Copy quality, imagery, storytelling |

### Developer Award (separate)
- Performance
- Code quality
- Technical innovation
- Accessibility

---

## Pre-Delivery Checklist

```
□ All sections implemented as designed?
□ _design-decisions.md matches final output?
□ No console errors?
□ Mobile responsive?
□ Cross-browser tested?
□ Performance acceptable?
□ Accessibility checked?
□ Client reviewed and approved?
```

---

Delete `_design-decisions.md` only if user requests clean delivery.
