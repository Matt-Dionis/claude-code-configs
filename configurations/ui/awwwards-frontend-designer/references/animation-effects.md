# Animation & Effects

## Die Grundhaltung (2025)

**Moderne Websites sind lebendig, nicht statisch. Aber subtil, nicht überladen.**

Bewegung ist kein Extra mehr – sie ist Erwartung. Eine komplett statische Seite wirkt heute veraltet. Aber: Animation ist Würze, nicht Hauptgericht.

### Was "subtil" bedeutet

```
Subtil:
- Elemente faden sanft ein beim Scrollen
- Bilder bauen sich leicht verzögert auf
- Hover-States haben weiche Übergänge
- Parallax auf einzelnen Elementen, nicht überall

Nicht subtil:
- Alles fliegt von allen Seiten rein
- Jedes Element hat andere Animation
- Bewegung die vom Inhalt ablenkt
- "Wow-Effekte" ohne Funktion
```

### Die Faustregel

```
80% der Seite: Subtile Standard-Animationen (fade, slide, scale)
15% der Seite: Etwas aufwändiger (Parallax, Reveal)
5% der Seite: Ein "Moment" (Statement-Animation, Hero-Effekt)
```

---

## Easing & Bezier-Kurven (Regel)

**Lineare Animationen wirken roboterhaft. Organische Bewegung braucht Beschleunigung.**

### Das Prinzip

Bewegungen in der echten Welt sind nie konstant. Sie beschleunigen und verlangsamen. Das macht Animation lebendig.

```
Langweilig:  ████████████████████  (linear, konstante Geschwindigkeit)
Spannend:    █▄▂▁▁▁▁▁▂▄████████   (ease: langsam → schnell → langsam)
Dynamisch:   ▁▁▂▄██████████████   (ease-out: schnell → langsam)
```

### Standard Easings

| Easing | Bewegung | Wann verwenden |
|--------|----------|----------------|
| `ease` | langsam → schnell → langsam | Default für die meisten Animationen |
| `ease-out` | schnell → langsam | Element kommt an (reveal, slide-in) |
| `ease-in` | langsam → schnell | Element geht weg (fade-out, exit) |
| `ease-in-out` | langsam → schnell → langsam | Längere Bewegungen |
| `linear` | konstant | Nur für Loops (Marquee, Spinner) |

### Custom Bezier-Kurven

Für mehr Charakter – eigene Kurven definieren:

```css
/* Smooth but snappy */
transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1);

/* Bouncy */
transition: transform 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);

/* Elegant slow-out */
transition: transform 0.8s cubic-bezier(0.22, 1, 0.36, 1);

/* Quick start, smooth end */
transition: transform 0.4s cubic-bezier(0.4, 0, 0.2, 1);
```

### Tool für Bezier-Kurven

```
https://cubic-bezier.com/
```

Visualisiert die Kurve und zeigt Vergleich zu Standard-Easings.

### Konsistenz

**Eine Bezier-Kurve für die ganze Website.** Nicht jede Animation anders.

```css
:root {
  --ease-default: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-out: cubic-bezier(0.22, 1, 0.36, 1);
  --duration-fast: 0.3s;
  --duration-normal: 0.5s;
  --duration-slow: 0.8s;
}
```

---

## Page-Load Effekte

**Der erste Eindruck zählt. Eine Seite die "aufgeht" ist spannender als eine die sofort da ist.**

### Das Prinzip

Statt: Seite lädt → alles ist sofort sichtbar
Besser: Seite lädt → kurzer Reveal-Effekt → Content erscheint

### Beispiel: Vorhang-Effekt

Eine Farbfläche schiebt sich von unten nach oben weg und gibt die Seite frei:

```
Schritt 1:          Schritt 2:          Schritt 3:
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│██████████████│    │   Content    │    │   Content    │
│██████████████│    │   visible    │    │              │
│██████████████│    │──────────────│    │   visible    │
│██████████████│    │██████████████│    │              │
│██████████████│    │██████████████│    │   Content    │
└──────────────┘    └──────────────┘    └──────────────┘
   100% bedeckt       50% revealed        100% revealed
```

### Implementierung

```css
.page-loader {
  position: fixed;
  inset: 0;
  background: var(--color-primary);
  transform: translateY(0);
  transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1);
  z-index: 9999;
}

.page-loader.loaded {
  transform: translateY(-100%);
}
```

```javascript
window.addEventListener('load', () => {
  document.querySelector('.page-loader').classList.add('loaded');
});
```

### Varianten

| Effekt | Beschreibung |
|--------|--------------|
| **Vorhang (vertikal)** | Farbfläche schiebt nach oben/unten |
| **Vorhang (horizontal)** | Farbfläche schiebt nach links/rechts |
| **Split** | Zwei Hälften öffnen sich wie Türen |
| **Wipe** | Diagonale Linie wischt über den Screen |
| **Scale** | Farbfläche schrumpft von Mitte nach außen |
| **Fade** | Einfaches Ausblenden (subtilste Variante) |

### Nach dem Loader: Staggered Reveal

Wenn der Vorhang weg ist, Content nicht sofort komplett zeigen:

```javascript
// Hero-Elemente nacheinander einblenden
gsap.from('.hero-title', { 
  y: 50, 
  opacity: 0, 
  duration: 0.8,
  delay: 0.3, // nach Loader
  ease: 'power3.out'
});

gsap.from('.hero-subtitle', { 
  y: 30, 
  opacity: 0, 
  duration: 0.6,
  delay: 0.5,
  ease: 'power3.out'
});

gsap.from('.hero-cta', { 
  y: 20, 
  opacity: 0, 
  duration: 0.5,
  delay: 0.7,
  ease: 'power3.out'
});
```

### Timing

```
Page Load     Loader Reveal    Hero Stagger    Ready
    │              │                │            │
    ├──── 0.3s ────┼──── 0.8s ──────┼── 0.5s ───┤
    │              │                │            │
 Loading      Vorhang geht     Elements fade   Done
              nach oben        in nacheinander
```

**Gesamtzeit: ~1.5s** – lang genug für Effekt, kurz genug um nicht zu nerven.

---

## Das Prinzip

**Inhalt gibt Effekt vor. Niemals umgekehrt.**

Ein Effekt ist kein Selbstzweck. Er verstärkt die Aussage oder verbessert die Orientierung.

Frage vor jedem Effekt:
- Was will ich damit sagen?
- Wird der Inhalt dadurch klarer?
- Oder ist es nur "cool"?

---

## Bei Section-Planung: Animation mitdenken

**Nach der Content-Analyse jeder Section fragen:**

1. Wie kann ich die Informationen gut organisieren?
2. Könnte ein Effekt die Section interessanter machen?
3. Welcher Effekt passt zum Inhalt?

---

## Kreative Content-Organisation

**Nicht alles muss untereinander gestapelt werden.**

Die Frage ist nicht nur "Was zeige ich?" sondern "Wie präsentiere ich es?"

### Beispiel: Bildergalerie

```
Standard (langweilig):
┌────────────────────────────────────┐
│  [Bild 1]                          │
│  [Bild 2]                          │
│  [Bild 3]                          │
│  [Bild 4]                          │
└────────────────────────────────────┘
→ Untereinander gestapelt, User scrollt vertikal durch

Kreativ (Horizontal Scroll Gallery):
┌────────────────────────────────────┐
│                                    │
│  ← [Bild 2] [Bild 3] [Bild 4] →    │
│     ←── scrollt horizontal ──→     │
│                                    │
└────────────────────────────────────┘
→ User scrollt vertikal, Bilder laufen horizontal durch
→ Wenn alle Bilder durch: normaler Scroll geht weiter
```

### Organisations-Optionen nach Content-Typ

| Content | Standard | Kreative Alternative |
|---------|----------|---------------------|
| **Bildergalerie** | Grid oder untereinander | Horizontal Scroll, Parallax Stack, Lightbox Journey |
| **Timeline** | Vertikal mit Linie | Horizontaler Scroll, Kapitel-Sections |
| **Team-Fotos** | Grid 3x3 | Karussell, Hover-Reveal, Staggered Masonry |
| **Testimonials** | Slider oder untereinander | Filmstrip, Marquee, Stack mit Depth |
| **Zahlen/Stats** | Nebeneinander | Count-Up beim Scrollen, Animated Infografik |
| **Features** | Icon + Text Liste | Tabs, Accordion, Scroll-gesteuerte Reveals |
| **Prozess-Schritte** | 1-2-3 untereinander | Horizontale Journey, Sticky Steps |
| **Case Studies** | Cards untereinander | Fullscreen Slides, Horizontal Scroll |

### Horizontal Scroll Gallery (Implementierung)

```css
/* Container pinnt sich während horizontalem Scroll */
.gallery-section {
  height: 300vh; /* 3x Viewport für Scroll-Länge */
  position: relative;
}

.gallery-track {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  overflow: hidden;
}

.gallery-images {
  display: flex;
  gap: 2vw;
  /* Transform wird per JS basierend auf Scroll-Position gesetzt */
}
```

```javascript
// Mit GSAP ScrollTrigger
gsap.to(".gallery-images", {
  x: () => -(galleryWidth - window.innerWidth),
  ease: "none",
  scrollTrigger: {
    trigger: ".gallery-section",
    start: "top top",
    end: "bottom bottom",
    scrub: 1,
    pin: true
  }
});
```

### Wann kreative Organisation?

```
Frage: Ist der Content "gleichwertig und viel"?
├── Ja (z.B. 8 Portfolio-Bilder) → Kreative Organisation erwägen
└── Nein (z.B. 3 Features) → Standard reicht oft

Frage: Würde Standard langweilig wirken?
├── Ja → Kreative Alternative suchen
└── Nein → Standard verwenden

Frage: Passt es zur Marke/Aussage?
├── Innovative Marke → Kreative Organisation unterstützt das
└── Konservative Marke → Subtilere Lösungen
```

### Wichtig

- Kreative Organisation ≠ Selbstzweck
- Der Content muss es rechtfertigen
- User muss trotzdem verstehen was passiert
- Fallback für Mobile/Accessibility bedenken

---

## Standard-Fälle (fast immer verwenden)

Diese Techniken sind bei modernen Award-Websites quasi Standard:

### 1. Smooth Scroll

Natives Browser-Scrollen fühlt sich ruckartig an. Smooth Scroll macht die Bewegung elegant.

```javascript
// Mit Lenis (empfohlen)
const lenis = new Lenis({
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
  smoothWheel: true,
});

function raf(time) {
  lenis.raf(time);
  requestAnimationFrame(raf);
}
requestAnimationFrame(raf);
```

**Wann:** Fast immer, außer bei sehr kurzen Seiten.

### 2. Sticky Navigation

Navigation bleibt beim Scrollen sichtbar – aber subtil.

```css
.nav {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 100;
  transition: transform 0.3s var(--ease-default);
}

/* Optional: verstecken beim Runterscrollen, zeigen beim Hochscrollen */
.nav--hidden {
  transform: translateY(-100%);
}
```

**Varianten:**
- Immer sichtbar (fixed)
- Versteckt beim Runterscrollen, erscheint beim Hochscrollen
- Kompakter werden beim Scrollen (shrink)
- Farbe/Transparenz ändern über farbigen Sections

### 3. Image Loading

Bilder nie "einploppen" lassen. Sanfter Übergang:

```css
/* Blur-up Effekt */
.image {
  filter: blur(20px);
  opacity: 0;
  transition: filter 0.5s ease, opacity 0.5s ease;
}

.image.loaded {
  filter: blur(0);
  opacity: 1;
}
```

```javascript
// Lazy Loading mit Blur-up
const img = document.querySelector('.image');
img.onload = () => img.classList.add('loaded');
```

**Alternativen:**
- Skeleton (graue Placeholder-Form)
- Progressive JPEG (unscharf → scharf)
- Fade-in ohne Blur

### 4. Marquee / Ticker

Laufende Textzeile – sehr häufig bei modernen Sites.

```css
.marquee {
  overflow: hidden;
  white-space: nowrap;
}

.marquee-content {
  display: inline-block;
  animation: marquee 20s linear infinite;
}

@keyframes marquee {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}
```

**Wann:**
- Zwischen Sections als Trenner
- Für Logos/Partner
- Als Statement-Element
- Im Footer

**Wichtig:** Marquee ist eine der wenigen Animationen die `linear` sein darf (konstante Geschwindigkeit).

### 5. Text-Reveal

Headlines die Zeile für Zeile oder Wort für Wort erscheinen:

```javascript
// Mit GSAP + SplitType
const split = new SplitType('.headline', { types: 'lines' });

gsap.from(split.lines, {
  y: '100%',
  opacity: 0,
  duration: 0.8,
  stagger: 0.1,
  ease: 'power3.out',
  scrollTrigger: {
    trigger: '.headline',
    start: 'top 80%',
  }
});
```

**Wann:** Für wichtige Headlines, Statement-Sections. Nicht für jeden Text.

### 6. Parallax (subtil)

Unterschiedliche Scroll-Geschwindigkeiten für Tiefe:

```javascript
// Mit GSAP
gsap.to('.parallax-element', {
  y: -100, // bewegt sich langsamer als Scroll
  ease: 'none',
  scrollTrigger: {
    trigger: '.parallax-section',
    start: 'top bottom',
    end: 'bottom top',
    scrub: 1, // an Scroll gebunden
  }
});
```

**Wann:** Sparsam. Auf 1-2 Elementen pro Seite. Nicht überall.

### 7. Variable Fonts (Kinetische Typografie)

Schrift die auf Scroll oder Hover reagiert – ein Signature-Move moderner Award-Sites.

```css
/* Variable Font laden */
@font-face {
  font-family: 'Display';
  src: url('font.woff2') format('woff2-variations');
  font-weight: 100 900;
}

.headline {
  font-family: 'Display';
  font-weight: 300;
  transition: font-weight 0.3s var(--ease-default);
}

.headline:hover {
  font-weight: 700; /* Schrift wird fetter bei Hover */
}
```

```javascript
// Font-Weight reagiert auf Scroll-Position
window.addEventListener('scroll', () => {
  const scrollProgress = window.scrollY / (document.body.scrollHeight - window.innerHeight);
  const weight = 300 + (scrollProgress * 600); // 300 → 900
  document.querySelector('.kinetic-text').style.fontWeight = weight;
});
```

**Achsen die animiert werden können:**
- `wght` (Weight): dünn ↔ fett
- `wdth` (Width): condensed ↔ extended
- `slnt` (Slant): aufrecht ↔ kursiv
- `opsz` (Optical Size): klein ↔ groß

**Wann:** Für Hero-Headlines, Statement-Texte. Nicht für Fließtext.

**Ressourcen:**
- Google Fonts Variable: `https://fonts.google.com/?vfonly=true`
- Variable Fonts Showcase: `https://v-fonts.com/`

### 8. Custom Cursor

Der Mauszeiger als Design-Element und Interaktions-Hinweis.

```css
/* Nativen Cursor verstecken */
body {
  cursor: none;
}

/* Custom Cursor */
.cursor {
  position: fixed;
  width: 20px;
  height: 20px;
  background: var(--color-accent);
  border-radius: 50%;
  pointer-events: none;
  z-index: 9999;
  transition: transform 0.15s var(--ease-default);
}

/* Cursor wächst über Links */
.cursor.hovering {
  transform: scale(3);
  mix-blend-mode: difference;
}
```

```javascript
const cursor = document.querySelector('.cursor');

document.addEventListener('mousemove', (e) => {
  cursor.style.left = e.clientX + 'px';
  cursor.style.top = e.clientY + 'px';
});

// Hover-State auf interaktiven Elementen
document.querySelectorAll('a, button').forEach(el => {
  el.addEventListener('mouseenter', () => cursor.classList.add('hovering'));
  el.addEventListener('mouseleave', () => cursor.classList.remove('hovering'));
});
```

**Varianten:**
| Typ | Beschreibung |
|-----|--------------|
| Dot | Kleiner Punkt, wächst bei Hover |
| Ring | Umrandung, füllt sich bei Hover |
| Text-Cursor | Zeigt "View", "Play", "Drag" bei Hover |
| Blend-Mode | `mix-blend-mode: difference` für Kontrast |
| Trailing | Zweiter Cursor folgt mit Verzögerung |

**Wann:** Bei Portfolio-Sites, kreativen Projekten. Nicht bei Utility-Sites.

**Wichtig:** Touch-Devices erkennen und Cursor dort deaktivieren.

### 9. Magnetische Buttons

Buttons die den Cursor "anziehen" – subtil aber spürbar.

```javascript
const buttons = document.querySelectorAll('.magnetic-btn');

buttons.forEach(btn => {
  btn.addEventListener('mousemove', (e) => {
    const rect = btn.getBoundingClientRect();
    const x = e.clientX - rect.left - rect.width / 2;
    const y = e.clientY - rect.top - rect.height / 2;
    
    // Button bewegt sich Richtung Cursor (gedämpft)
    btn.style.transform = `translate(${x * 0.3}px, ${y * 0.3}px)`;
  });
  
  btn.addEventListener('mouseleave', () => {
    btn.style.transform = 'translate(0, 0)';
  });
});
```

```css
.magnetic-btn {
  transition: transform 0.3s var(--ease-default);
}
```

**Der Effekt:** Button bewegt sich leicht Richtung Maus, springt zurück wenn Maus weg.

**Wann:** Für CTAs, wichtige Buttons. Nicht für jeden Link.

### 10. Page Transitions (SPA-Feeling)

Nahtlose Übergänge zwischen Seiten statt hartem Laden.

**Das Problem:** Bei Multi-Page-Sites (MPA) bricht der Ladevorgang das Erlebnis.

**Die Lösung:** Page Transitions – die alte Seite animiert raus, die neue rein.

```javascript
// Mit Barba.js
import barba from '@barba/core';
import gsap from 'gsap';

barba.init({
  transitions: [{
    name: 'fade',
    leave(data) {
      return gsap.to(data.current.container, {
        opacity: 0,
        duration: 0.5,
        ease: 'power2.inOut'
      });
    },
    enter(data) {
      return gsap.from(data.next.container, {
        opacity: 0,
        duration: 0.5,
        ease: 'power2.inOut'
      });
    }
  }]
});
```

**Transition-Typen:**

| Typ | Beschreibung |
|-----|--------------|
| Fade | Alte Seite blendet aus, neue ein |
| Slide | Seiten schieben horizontal |
| Cover | Farbfläche deckt ab, gibt neue Seite frei |
| Reveal | Neue Seite "schiebt" alte weg |
| Shared Element | Ein Element (z.B. Bild) bleibt, Rest wechselt |

**Libraries:**
- Barba.js: `https://barba.js.org/`
- Swup: `https://swup.js.org/`
- Native View Transitions API (Chrome): `https://developer.chrome.com/docs/web-platform/view-transitions/`

**Wichtig:**
- Scroll-Position resetten bei Seitenwechsel
- Analytics-Events bei virtuellen Page Views
- Accessibility: Fokus-Management beachten

---

## Standard-Fälle Übersicht

| Technik | Häufigkeit | Schwierigkeit |
|---------|------------|---------------|
| Smooth Scroll | 95% der Award-Sites | Einfach (Library) |
| Sticky Nav | 90% | Einfach |
| Image Loading | 90% | Einfach |
| Scroll Reveal | 85% | Einfach |
| Page-Load Effekt | 80% | Mittel |
| Page Transitions | 70% | Mittel |
| Text-Reveal | 60% | Mittel |
| Custom Cursor | 60% | Mittel |
| Marquee | 50% | Einfach |
| Variable Fonts | 40% | Mittel |
| Parallax | 40% | Mittel |
| Magnetische Buttons | 30% | Einfach |
| Horizontal Scroll | 30% | Komplex |

---

## Entscheidungsbaum

```
Frage 1: Hat die Section viel oder wenig Content?
├── Viel Content → Animation sparsam (lenkt ab)
└── Wenig Content → Animation kann Interesse erzeugen

Frage 2: Ist der Inhalt selbst stark?
├── Ja (Starkes Bild, Statement) → Subtil oder gar nicht
└── Nein (Text, Liste, Info) → Animation kann aufwerten

Frage 3: Gibt es eine Reihenfolge/Hierarchie?
├── Ja → Staggered Reveal (eins nach dem anderen)
└── Nein → Gemeinsames Fade-In

Frage 4: Ist es ein "Moment" in der User-Journey?
├── Ja (Hero, Statement, CTA) → Aufwändigere Animation erlaubt
└── Nein (Content-Section) → Standard-Animation reicht
```

### Typische Entscheidungen

| Section-Typ | Content | Animation-Empfehlung |
|-------------|---------|---------------------|
| Hero | Statement + CTA | Staggered Reveal, evtl. Parallax auf Bild |
| Intro-Text | 2-3 Absätze | Subtiles Fade-In beim Scrollen |
| Bild-Grid | 4-8 Bilder | Staggered Load (Bilder nacheinander) |
| Statement/Quote | Ein Satz | Wort-für-Wort oder Zeile-für-Zeile Reveal |
| Zahlen/Stats | 3-4 Kennzahlen | Count-Up Animation |
| Feature-Liste | 3-6 Punkte | Staggered Reveal von oben nach unten |
| Case Study Teaser | Bild + Text | Bild zuerst, Text verzögert |
| CTA-Section | Headline + Button | Fade-In, Button mit Hover-Effekt |
| Footer | Links + Legal | Minimal oder keine Animation |

### Standard-Animationen (für 80% der Sections)

```css
/* Fade + Slide Up (der Klassiker) */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

/* Staggered Children */
.stagger > * {
  opacity: 0;
  transform: translateY(20px);
}
.stagger.visible > *:nth-child(1) { transition-delay: 0ms; }
.stagger.visible > *:nth-child(2) { transition-delay: 100ms; }
.stagger.visible > *:nth-child(3) { transition-delay: 200ms; }
/* ... */
```

---

## Wann welcher Effekt

| Inhalt / Situation | Effekt | Beispiel-Library |
|--------------------|--------|------------------|
| Lange Scroll-Seite | Smooth Scroll + Parallax | Locomotive Scroll, Lenis |
| Portfolio / Case Studies | Reveal on Scroll | GSAP ScrollTrigger |
| Statement-Headline | Text Split / Typewriter | SplitType, Typed.js |
| Interaktive Elemente | Magnetic Cursor | Custom / GSAP |
| Bildergalerie | Lightbox mit Transition | GLightbox |
| Sektionswechsel | Page Reveal | Custom CSS |

---

## Empfohlene Libraries

### Locomotive Scroll
Smooth scrolling + viewport detection + parallax.
```
https://github.com/locomotivemtl/locomotive-scroll
```

### GSAP + ScrollTrigger
Professionelle Animation mit Scroll-Bindung.
```
https://greensock.com/scrolltrigger/
```

### Lenis
Lightweight smooth scroll (Alternative zu Locomotive).
```
https://github.com/darkroomengineering/lenis
```

---

## Collection für weitere Effekte

**Eine kuratierte Sammlung von Page-Effekten:**

```
https://github.com/lindelof/awesome-web-effect
```

Kategorien: Parallax, Cursor, Text, Hover, Transitions, Background, Image Effects.

Durchsuchen, wenn ein spezifischer Effekt gebraucht wird.

---

## 🎬 Jitter Animation Templates (PFLICHT-RECHERCHE)

**Jitter ist eine kuratierte Sammlung von 300+ professionellen Animation-Templates.**

```
https://jitter.video/templates/
```

### ⛔ WORKFLOW-INTEGRATION (NICHT ÜBERSPRINGEN!)

```
BEVOR du Code schreibst:

1. Öffne Jitter Templates: https://jitter.video/templates/
2. Durchsuche JEDE relevante Kategorie für dein Projekt
3. Dokumentiere passende Animationen in _design-decisions.md
4. Leite Animation-Konzept aus dem Narrativ ab
5. DANN ERST implementieren

Jitter ist nicht optional. Es ist Teil der Recherche.
```

### Warum Jitter?

```
Problem: Animation-Entscheidungen sind oft:
- Aus dem Bauch ("ich mach mal fade-in")
- Template-Standard ("was andere machen")
- Technisch getrieben ("was ich kann")

Lösung: Jitter gibt dir:
- Konzeptionelle Inspiration (WAS könnte hier passieren?)
- Umsetzungs-Referenz (WIE sieht das konkret aus?)
- Timing-Vorlagen (WIE LANGE dauert das?)
- Export als Lottie (direkt implementierbar)
```

### Jitter Template-Kategorien

| Kategorie | URL | Wann durchsuchen |
|-----------|-----|------------------|
| **Websites** | `/templates/websites/` | Hero, Landing Page, Scroll-Konzepte |
| **UI Elements** | `/templates/ui-elements/` | Buttons, Toggles, Loading, Feedback |
| **Buttons** | `/templates/buttons/` | CTAs, Hover-States, Interaktionen |
| **Text** | `/templates/text/` | Headlines, Reveals, Kinetic Typography |
| **Devices** | `/templates/devices/` | Mockups, Screen-Transitions, Scroll-in-Device |
| **Community** | `/community/` | Kreative Konzepte von Top-Designern |
| **New** | `/templates/new/` | Aktuelle Trends, frische Ideen |

### Kategorie-Details & Anwendung

#### 1. Website Templates (`/templates/websites/`)

**Für:** Hero-Sections, Landing Pages, Scroll-Animationen

```
Beispiele:
- "Mountains: Animated Website" → Parallax-Schichten
- "Gallery: Scroll" → Horizontal Scroll Gallery
- "Sliding Title Reveal" → Hero-Headline Animation

Anwendung:
→ Durchsuchen bei Hero-Planung
→ Durchsuchen bei Section-Übergängen
→ Durchsuchen bei Scroll-Konzepten
```

#### 2. UI Elements (`/templates/ui-elements/`)

**Für:** Buttons, Toggles, Loading-States, Feedback-Animationen

```
Beispiele:
- "Button Hover Interaction" → CTA Hover-States
- "Toggle Switch Button" → Einstellungen, Filter
- "Loading Spinner: Infinite Loop" → Lade-Zustände
- "Loading Spinner: Success Animation" → Erfolgreiches Absenden
- "Progress Pie / Progress Donut" → Fortschrittsanzeigen

Anwendung:
→ Durchsuchen bei CTA-Gestaltung
→ Durchsuchen bei Form-Feedback
→ Durchsuchen bei Lade-Zuständen
```

#### 3. Button Templates (`/templates/buttons/`)

**Für:** Hover-Effekte, Click-Feedback, Magnetische Buttons

```
Beispiele:
- "Continue Button Interaction" → Multi-State Button
- "3 Toggle Switch Buttons" → Toggle-Varianten

Anwendung:
→ Jeder Button braucht einen Hover-State
→ Wichtige CTAs brauchen mehr als nur Farbwechsel
→ Konsistenz: Ein Button-Stil pro Projekt
```

#### 4. Text Templates (`/templates/text/`)

**Für:** Headlines, Reveals, Kinetic Typography

```
Beispiele:
- "Sliding Text Reveal" → Text schiebt sich rein
- "Glitch 01/02: Text Reveal" → Glitch-Effekt für Tech/Edgy
- "Morph" → Text-Morphing zwischen Wörtern

Animations-Modi:
- By Letter: Buchstabe für Buchstabe
- By Word: Wort für Wort
- By Line: Zeile für Zeile

Anwendung:
→ Hero-Headlines = IMMER animiert
→ Section-Headlines = Scroll-triggered Reveal
→ Statement-Words = Besondere Behandlung
```

#### 5. Device Mockups (`/templates/devices/`)

**Für:** App-Präsentationen, Screen-Transitions, Scroll-Demos

```
Beispiele:
- Screen-Transitions innerhalb Device
- Button-Press Animationen
- Scrolling-Effekte in Mockup

Anwendung:
→ Portfolio mit App-Projekten
→ SaaS Landing Pages
→ Case Studies
```

#### 6. Community Templates (`/community/`)

**Für:** Kreative Inspiration, unkonventionelle Konzepte

```
Beispiele:
- "Project Reveal" → Portfolio-Hover
- "Sliding Squares" → Grid-Animation
- Top Designer Studios' Kreationen

Anwendung:
→ Wenn Standard nicht reicht
→ Für den "Überraschungsmoment"
→ Kreative Briefing-Phase
```

### Jitter → Code: Übersetzung

**Jitter zeigt das Konzept. Du implementierst mit Web-Technologien:**

| Jitter-Element | Web-Implementation |
|----------------|-------------------|
| Text Reveal (Letter) | SplitType + GSAP |
| Text Reveal (Line) | SplitType + GSAP |
| Button Hover | CSS Transitions / GSAP |
| Loading Spinner | CSS Keyframes / Lottie |
| Scroll Animation | GSAP ScrollTrigger |
| Parallax | GSAP / Locomotive |
| Device Scroll | ScrollTrigger + Pin |
| Morph | GSAP MorphSVG |

### Lottie-Export (Direkte Nutzung)

**Jitter exportiert als Lottie-Files – direkt nutzbar im Web!**

```javascript
// Mit lottie-web
import lottie from 'lottie-web';

lottie.loadAnimation({
  container: document.getElementById('animation'),
  renderer: 'svg',
  loop: true,
  autoplay: true,
  path: '/animations/loading.json' // Jitter Export
});
```

**Wann Lottie nutzen:**
- Komplexe Animationen (Loading, Success, Icons)
- Wiederkehrende UI-Elemente
- Performance-kritisch (besser als GIF)

**Wann Code:**
- Scroll-gebundene Animationen
- Interaktive Animationen (Hover, Click)
- Layout-Animationen (Position, Size)

### Workflow: Animation in _design-decisions.md

```markdown
## Animation Decisions

### Recherche-Log (PFLICHT!)

□ Jitter Websites durchsucht: [ja/nein] → Erkenntnisse: ___
□ Jitter UI Elements durchsucht: [ja/nein] → Erkenntnisse: ___
□ Jitter Text durchsucht: [ja/nein] → Erkenntnisse: ___
□ Jitter Community durchsucht: [ja/nein] → Erkenntnisse: ___

### Ausgewählte Referenzen

| Section | Jitter-Template | Adaptation |
|---------|-----------------|------------|
| Hero | "Sliding Title Reveal" | Line-by-line mit GSAP |
| CTA | "Button Hover Interaction" | Scale + Background-Shift |
| Loading | "Loading Spinner: Success" | Lottie-Export |
| Gallery | "Gallery: Scroll" | Horizontal Scroll mit Pin |

### Animation-Konzept (aus Narrativ)

Narrativ: [z.B. "Archäologie – Freilegen"]
→ Animation-Metapher: [z.B. "Von unten nach oben, wie ausgegraben"]
→ Konsistente Richtung: [z.B. "Alles revealed von unten"]
→ Timing-Charakter: [z.B. "Langsam, bedächtig, präzise"]
```

### Checkliste: Animation-Recherche

Vor JEDER Section-Implementation:

```
□ Jitter für diese Section-Art durchsucht?
□ Mindestens 3 Templates angeschaut?
□ Passendes Template/Konzept identifiziert?
□ In _design-decisions.md dokumentiert?
□ Aus Narrativ abgeleitet (nicht willkürlich)?

Wenn NEIN → Recherche nachholen, DANN coden.
```

### Quick-Links

```
Alle Templates:     https://jitter.video/templates/
Websites:           https://jitter.video/templates/websites/
UI Elements:        https://jitter.video/templates/ui-elements/
Buttons:            https://jitter.video/templates/buttons/
Text:               https://jitter.video/templates/text/
Devices:            https://jitter.video/templates/devices/
Community:          https://jitter.video/community/
Neue Templates:     https://jitter.video/templates/new/
```

---

## Anti-Patterns

| Fehler | Warum schlecht |
|--------|----------------|
| Effekt ohne Grund | Lenkt ab, wirkt beliebig |
| Mehrere konkurrierende Animationen | Chaos, keine Hierarchie |
| Animation die Content verzögert | User wartet = User geht |
| Parallax auf allem | Wird schnell anstrengend |
| Effekt der Accessibility bricht | Ausschluss von Nutzern |

---

## Entscheidungs-Checkliste

Vor Implementation:

- [ ] Verstärkt der Effekt die Aussage?
- [ ] Ist er subtil genug, um nicht zu stören?
- [ ] Funktioniert die Seite auch ohne den Effekt?
- [ ] Ist er performant (60fps)?
- [ ] Respektiert er `prefers-reduced-motion`?

Wenn nicht alle Ja: Weglassen.
