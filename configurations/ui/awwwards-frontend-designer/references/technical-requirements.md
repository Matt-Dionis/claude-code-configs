# Technical Requirements

**Awwwards Developer Award bewertet technische Qualität separat. Diese Kriterien machen 100% der technischen Bewertung aus.**

---

## Gewichtung Developer Award

| Kriterium | Gewicht |
|-----------|---------|
| Web Performance (WPO) | 20% |
| Responsive / Mobile | 20% |
| Semantics / SEO | 20% |
| Markup / Metadata | 15% |
| Animations / Transitions | 15% |
| Accessibility | 10% |

---

## 1. Web Performance (20%)

### Core Web Vitals

| Metrik | Gut | Akzeptabel |
|--------|-----|------------|
| LCP (Largest Contentful Paint) | < 2.5s | < 4s |
| FID (First Input Delay) | < 100ms | < 300ms |
| CLS (Cumulative Layout Shift) | < 0.1 | < 0.25 |

### Optimierung Checklist

```
Assets:
□ Bilder komprimiert (WebP, AVIF)
□ Bilder haben width/height (kein CLS)
□ Lazy Loading für Below-the-fold
□ Responsive Images (srcset)
□ SVG für Icons und Logos

Code:
□ CSS/JS minified
□ Critical CSS inline
□ JavaScript deferred oder async
□ Keine ungenutzten CSS/JS
□ Code-Splitting wenn sinnvoll

Server:
□ GZIP/Brotli Compression
□ CDN für Assets
□ Browser Caching Headers
□ HTTP/2 oder HTTP/3
□ Keine Redirects

Fonts:
□ Font-display: swap
□ Subset nur benötigte Zeichen
□ Preload für kritische Fonts
□ Max 2-3 Font-Dateien
```

### Tools

- Lighthouse: `https://developers.google.com/web/tools/lighthouse/`
- PageSpeed Insights: `https://developers.google.com/speed/pagespeed/insights`
- WebPageTest: `https://www.webpagetest.org/`

---

## 2. Responsive / Mobile (20%)

### Breakpoints

```css
/* Beispiel-System */
--mobile: 320px;
--tablet: 768px;
--desktop: 1024px;
--large: 1440px;
```

### Checklist

```
Layout:
□ Fluid Grid (%, vw, fr)
□ Keine horizontalen Scrollbars
□ Content priorisiert für Mobile
□ Touch-Targets mindestens 44x44px

Media:
□ Responsive Images (srcset, sizes)
□ Videos skalieren korrekt
□ Embeds/iframes responsive

Typography:
□ Lesbare Schriftgrößen (min 16px body)
□ Zeilenlänge passt sich an
□ clamp() für fluid typography

Navigation:
□ Mobile Navigation funktioniert
□ Burger-Menü wenn nötig
□ Keine Hover-Only Features

Testing:
□ Getestet auf echten Geräten
□ iOS Safari getestet
□ Android Chrome getestet
□ Tablet-Ansicht geprüft
```

### Viewport Meta

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## 3. Semantics / SEO (20%)

### HTML Struktur

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>Einzigartig pro Seite | Brand</title>
  <meta name="description" content="Einzigartige Beschreibung, 150-160 Zeichen">
</head>
<body>
  <header>
    <nav aria-label="Main Navigation">...</nav>
  </header>
  <main>
    <article>
      <h1>Nur eine H1 pro Seite</h1>
      <section>
        <h2>Logische Hierarchie</h2>
      </section>
    </article>
  </main>
  <footer>...</footer>
</body>
</html>
```

### Checklist

```
Struktur:
□ Semantische HTML5 Elemente (header, nav, main, article, section, footer)
□ Logische Heading-Hierarchie (h1 → h2 → h3)
□ Nur eine H1 pro Seite
□ Lang-Attribut gesetzt

Meta:
□ Einzigartiger Title pro Seite
□ Einzigartige Description pro Seite
□ Canonical URL
□ Open Graph Tags (og:title, og:description, og:image)
□ Twitter Cards

URLs:
□ Lesbare URLs (keine IDs)
□ Lowercase, Hyphens
□ Kurz aber beschreibend

Content:
□ Alt-Texte für alle Bilder
□ Beschreibende Link-Texte (nicht "hier klicken")
□ Strukturierte Daten (Schema.org) wo sinnvoll
```

### Robots & Sitemap

```
□ robots.txt vorhanden
□ XML Sitemap vorhanden
□ Keine wichtigen Seiten blockiert
```

---

## 4. Markup / Metadata (15%)

### Valid HTML

```
□ W3C Validator ohne Fehler
□ Kein Div-Suppe (semantic elements)
□ Korrekte Verschachtelung
□ Keine deprecated Elemente
```

### Metadata

```html
<!-- Essential -->
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Page Title | Brand</title>
<meta name="description" content="...">

<!-- Open Graph -->
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta property="og:image" content="...">
<meta property="og:url" content="...">
<meta property="og:type" content="website">

<!-- Twitter -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="...">
<meta name="twitter:description" content="...">
<meta name="twitter:image" content="...">

<!-- Favicon -->
<link rel="icon" href="/favicon.ico">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

### Checklist

```
□ DOCTYPE html
□ Lang Attribut
□ Charset UTF-8
□ Viewport meta
□ Title einzigartig
□ Description einzigartig
□ Open Graph komplett
□ Favicon in mehreren Größen
□ Keine Console Errors
□ Keine 404 auf Assets
```

---

## 5. Animations / Transitions (15%)

### Performance

```
□ Nur transform und opacity animieren
□ will-change sparsam einsetzen
□ 60fps stabil
□ Keine Layout Thrashing
□ GPU-beschleunigte Properties
```

### Best Practices

```
□ Konsistente Timing-Funktion
□ Konsistente Dauer (300-500ms für die meisten)
□ prefers-reduced-motion respektieren
□ Keine Animation die Content blockiert
□ Animations haben Zweck (nicht nur Dekoration)
```

### Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 6. Accessibility (10%)

### WCAG 2.1 Level AA Minimum

```
Perceivable:
□ Kontrast mindestens 4.5:1 (Text)
□ Kontrast mindestens 3:1 (große Text, UI)
□ Alt-Texte für Bilder
□ Captions für Videos
□ Nicht nur Farbe für Information

Operable:
□ Keyboard-navigierbar
□ Focus-States sichtbar
□ Keine Keyboard-Traps
□ Skip-Links vorhanden
□ Genug Zeit für Aktionen

Understandable:
□ Sprache deklariert
□ Konsistente Navigation
□ Labels für Formularfelder
□ Fehlermeldungen hilfreich

Robust:
□ Valid HTML
□ ARIA korrekt eingesetzt
□ Name, Role, Value für Custom Controls
```

### ARIA

```html
<!-- Landmarks -->
<nav aria-label="Main">...</nav>
<main role="main">...</main>
<aside aria-label="Related">...</aside>

<!-- States -->
<button aria-expanded="false">Menu</button>
<div aria-hidden="true">Decorative</div>

<!-- Live Regions -->
<div role="alert">Error message</div>
<div aria-live="polite">Updated content</div>
```

### Testing Tools

- WAVE: `https://wave.webaim.org/`
- axe DevTools: Browser Extension
- Lighthouse Accessibility Audit
- Screen Reader Testing (VoiceOver, NVDA)

---

## Zusammenfassung Checklist

### Vor Launch prüfen:

```
Performance (20%):
□ Lighthouse Score > 90
□ Core Web Vitals grün
□ Assets optimiert

Mobile (20%):
□ Responsive auf allen Breakpoints
□ Touch-friendly
□ Auf echten Geräten getestet

SEO (20%):
□ Semantische Struktur
□ Meta Tags komplett
□ Keine Crawler-Fehler

Markup (15%):
□ Valid HTML
□ Structured Data
□ Keine Console Errors

Animation (15%):
□ 60fps
□ prefers-reduced-motion
□ Konsistentes Timing

Accessibility (10%):
□ Keyboard Navigation
□ Kontrast OK
□ Screen Reader kompatibel
```

---

## Empfohlene Scores für Awwwards

| Tool | Minimum | Ideal |
|------|---------|-------|
| Lighthouse Performance | 80 | 90+ |
| Lighthouse Accessibility | 90 | 100 |
| Lighthouse SEO | 90 | 100 |
| Lighthouse Best Practices | 90 | 100 |
| PageSpeed Mobile | 70 | 85+ |
| PageSpeed Desktop | 85 | 95+ |
