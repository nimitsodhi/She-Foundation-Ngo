# Technical Requirements Document (TRD)
## She Can Foundation — Single Webpage

**Version:** 1.0  
**Date:** May 28, 2026  
**References:** PRD v1.0 — She Can Foundation Single Webpage  
**Output:** Single self-contained `index.html` file  

---

## 1. Document Purpose

This TRD translates every requirement from the PRD into precise, implementable technical specifications. It serves as the single source of truth for how the She Can Foundation webpage must be built — covering file structure, HTML semantics, CSS architecture, JavaScript logic, performance, accessibility, and browser compatibility.

---

## 2. Deliverable Specification

| Property | Value |
|----------|-------|
| Output format | Single `.html` file |
| Inline assets | `<style>` block + `<script>` block embedded in HTML |
| External dependencies | Google Fonts CDN (fonts only) |
| Image source | Unsplash CDN (no-download URLs) |
| Hosting requirement | Any static file server or direct browser open |
| Estimated file size | < 80KB (excluding CDN-loaded fonts/images) |
| Target browsers | Chrome 110+, Firefox 110+, Safari 16+, Edge 110+ |
| Min screen support | 320px width (iPhone SE) |

---

## 3. File & Code Structure

### 3.1 Single File Layout

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <!-- Meta tags -->
  <!-- Google Fonts link -->
  <style>
    /* === 1. CSS Custom Properties (Design Tokens) === */
    /* === 2. CSS Reset & Base === */
    /* === 3. Layout Utilities === */
    /* === 4. Component Styles (Navbar, Hero, Stats, About, Quote, CTA, Footer) === */
    /* === 5. Dark Mode Overrides === */
    /* === 6. Animations & Keyframes === */
    /* === 7. Responsive Media Queries === */
    /* === 8. Accessibility & Motion Preferences === */
  </style>
</head>
<body>
  <a class="skip-link" href="#main">Skip to main content</a>
  <header>...</header>       <!-- Navbar -->
  <main id="main">
    <section id="hero">...</section>
    <section id="stats">...</section>
    <section id="about">...</section>
    <section id="quote">...</section>
    <section id="cta">...</section>
  </main>
  <footer>...</footer>
  <script>
    // === 1. Dark Mode Logic ===
    // === 2. Hamburger Menu Toggle ===
    // === 3. Scroll-Reveal (IntersectionObserver) ===
    // === 4. Counter Animation ===
    // === 5. Navbar Scroll Shadow ===
    // === 6. Smooth Scroll ===
  </script>
</body>
</html>
```

---

## 4. HTML Specification

### 4.1 Document Head

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="She Can Foundation — Empowering women and transforming lives. A Government-registered NGO under the Indian Society Act, 1860." />
  <meta property="og:title" content="She Can Foundation | GOVT. REG. NGO" />
  <meta property="og:description" content="Empowering women. Transforming communities." />
  <meta name="theme-color" content="#C2185B" />
  <title>She Can Foundation | GOVT. REG. NGO</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;0,900;1,400&family=DM+Sans:wght@400;500;600&display=swap" rel="stylesheet" />
</head>
```

### 4.2 Semantic Structure Map

| HTML Element | Role | ID / Class |
|---|---|---|
| `<header>` | Top navigation bar | `id="navbar"` |
| `<nav>` | Navigation links container | `aria-label="Main navigation"` |
| `<button>` | Hamburger toggle | `id="menu-toggle"` `aria-expanded="false"` |
| `<button>` | Dark mode toggle | `id="theme-toggle"` `aria-label="Toggle dark mode"` |
| `<main>` | Page main content | `id="main"` |
| `<section>` × 5 | Hero, Stats, About, Quote, CTA | `id="hero"` etc. |
| `<article>` | Founder quote block | inside `#quote` |
| `<footer>` | Page footer | `id="footer"` |
| `<a class="skip-link">` | Accessibility skip link | First child of `<body>` |

### 4.3 Required Elements (Assignment Checklist)

| Requirement | HTML Implementation |
|---|---|
| NGO Name | `<span class="brand-name">She Can Foundation</span>` in `<header>` and `<h1>` in hero |
| One Heading | `<h1>Together We Can Change<br>The World</h1>` inside `#hero` |
| About Section | `<section id="about">` with `<h2>`, `<p>`, and `<img>` |
| One Image | `<img src="[unsplash-url]" alt="Women at a She Can Foundation community event" loading="lazy" />` inside `#about` |
| One Button | `<a href="https://shecanfoundation.org/donate" class="btn btn-primary">Donate Now</a>` inside `#hero` |
| Footer | `<footer id="footer">` with contact, links, copyright |

### 4.4 Image Implementation

```html
<!-- About section image -->
<img
  src="https://images.unsplash.com/photo-1573497019940-1c28c88b4f3e?w=800&q=80"
  alt="Women gathered at a She Can Foundation empowerment workshop"
  width="800"
  height="600"
  loading="lazy"
  decoding="async"
  class="about-img"
/>
```

- Use `loading="lazy"` on all images except hero (hero uses CSS `background-image`)
- Always provide explicit `width` and `height` to prevent layout shift (CLS)
- Hero background loaded via CSS `background-image` for overlay support

---

## 5. CSS Architecture

### 5.1 CSS Custom Properties (Design Tokens)

```css
:root {
  /* Colors */
  --color-primary:     #C2185B;
  --color-primary-dark:#880E4F;
  --color-secondary:   #E07A5F;
  --color-bg:          #FDF6F0;
  --color-surface:     #FFFFFF;
  --color-text:        #2D1B1B;
  --color-muted:       #7A6060;
  --color-border:      #E8D5CC;

  /* Dark Mode Colors */
  --color-dark-bg:      #1A0F0F;
  --color-dark-surface: #2D1B1B;
  --color-dark-text:    #F5EBE0;
  --color-dark-muted:   #B09090;
  --color-dark-border:  #4A2F2F;

  /* Typography */
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body:    'DM Sans', system-ui, sans-serif;

  /* Font Sizes (fluid using clamp) */
  --fs-hero:   clamp(2.8rem, 7vw, 5rem);
  --fs-h2:     clamp(2rem, 4vw, 3rem);
  --fs-h3:     clamp(1.25rem, 2.5vw, 1.75rem);
  --fs-body:   clamp(1rem, 1.5vw, 1.125rem);
  --fs-small:  0.875rem;
  --fs-label:  0.75rem;

  /* Spacing */
  --space-xs:   0.5rem;   /*  8px */
  --space-sm:   1rem;     /* 16px */
  --space-md:   1.5rem;   /* 24px */
  --space-lg:   2.5rem;   /* 40px */
  --space-xl:   5rem;     /* 80px */
  --space-2xl:  8rem;     /* 128px */

  /* Layout */
  --container-max: 1200px;
  --nav-height: 72px;

  /* Borders */
  --radius-sm:  4px;
  --radius-md:  12px;
  --radius-lg:  24px;
  --radius-full: 9999px;

  /* Shadows */
  --shadow-sm:  0 1px 3px rgba(44, 27, 27, 0.08);
  --shadow-md:  0 4px 16px rgba(44, 27, 27, 0.12);
  --shadow-lg:  0 12px 40px rgba(44, 27, 27, 0.18);

  /* Transitions */
  --transition-fast:   150ms ease-out;
  --transition-normal: 300ms ease-out;
  --transition-slow:   600ms ease-out;
}
```

### 5.2 Dark Mode Token Override

```css
[data-theme="dark"] {
  --color-bg:      var(--color-dark-bg);
  --color-surface: var(--color-dark-surface);
  --color-text:    var(--color-dark-text);
  --color-muted:   var(--color-dark-muted);
  --color-border:  var(--color-dark-border);
}
```

### 5.3 CSS Reset

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; font-size: 16px; }
body { font-family: var(--font-body); background: var(--color-bg); color: var(--color-text); line-height: 1.6; transition: background var(--transition-normal), color var(--transition-normal); }
img, video { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
button { cursor: pointer; border: none; background: none; font: inherit; }
ul { list-style: none; }
```

### 5.4 Component CSS Specs

#### Navbar
```css
/* Sticky, full-width, transitions shadow on scroll */
#navbar {
  position: fixed; top: 0; left: 0; right: 0;
  height: var(--nav-height);
  display: flex; align-items: center; justify-content: space-between;
  padding: 0 var(--space-lg);
  background: var(--color-bg);
  z-index: 1000;
  transition: box-shadow var(--transition-normal), background var(--transition-normal);
}
#navbar.scrolled { box-shadow: var(--shadow-md); }
```

#### Hero Section
```css
#hero {
  min-height: 100vh;
  display: flex; flex-direction: column; justify-content: center;
  background-image: linear-gradient(
    135deg,
    rgba(194, 24, 91, 0.72) 0%,
    rgba(224, 122, 95, 0.60) 100%
  ), url('[unsplash-hero-url]');
  background-size: cover;
  background-position: center;
  padding: calc(var(--nav-height) + var(--space-xl)) var(--space-lg) var(--space-xl);
  color: #fff;
}
```

#### Button Spec
```css
.btn {
  display: inline-flex; align-items: center; gap: var(--space-xs);
  padding: 0.875rem 2rem;
  border-radius: var(--radius-sm);
  font-family: var(--font-body);
  font-size: var(--fs-small);
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  transition: transform var(--transition-fast), box-shadow var(--transition-fast);
}
.btn-primary {
  background: var(--color-primary);
  color: #fff;
}
.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(194, 24, 91, 0.4);
}
.btn-primary:active { transform: translateY(0); }
```

#### Stats Bar
```css
#stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--color-border);
}
.stat-item {
  background: var(--color-surface);
  padding: var(--space-lg);
  text-align: center;
}
.stat-number {
  font-family: var(--font-display);
  font-size: clamp(2.5rem, 5vw, 4rem);
  color: var(--color-secondary);
  line-height: 1;
}
```

#### About Section
```css
#about .about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-2xl);
  align-items: center;
}
.about-img {
  border-radius: var(--radius-md);
  object-fit: cover;
  height: 560px;
  width: 100%;
}
```

### 5.5 Animation Keyframes

```css
@keyframes fadeSlideUp {
  from { opacity: 0; transform: translateY(32px); }
  to   { opacity: 1; transform: translateY(0); }
}
@keyframes fadeIn {
  from { opacity: 0; }
  to   { opacity: 1; }
}
@keyframes fadeSlideLeft {
  from { opacity: 0; transform: translateX(-32px); }
  to   { opacity: 1; transform: translateX(0); }
}
@keyframes fadeSlideRight {
  from { opacity: 0; transform: translateX(32px); }
  to   { opacity: 1; transform: translateX(0); }
}
@keyframes scaleIn {
  from { opacity: 0; transform: scale(0.92); }
  to   { opacity: 1; transform: scale(1); }
}
```

#### Hero Stagger (CSS, on page load)
```css
/* Applied with animation-delay to each child */
.hero-label   { animation: fadeSlideUp 0.7s ease-out 0.1s both; }
.hero-title   { animation: fadeSlideUp 0.8s ease-out 0.3s both; }
.hero-sub     { animation: fadeSlideUp 0.7s ease-out 0.55s both; }
.hero-cta     { animation: fadeSlideUp 0.7s ease-out 0.75s both; }
```

#### Scroll-Reveal (JS-driven)
```css
/* Default hidden state — JS adds .revealed class via IntersectionObserver */
.reveal        { opacity: 0; transform: translateY(28px); transition: opacity 0.7s ease-out, transform 0.7s ease-out; }
.reveal-left   { opacity: 0; transform: translateX(-28px); transition: opacity 0.7s ease-out, transform 0.7s ease-out; }
.reveal-right  { opacity: 0; transform: translateX(28px); transition: opacity 0.7s ease-out, transform 0.7s ease-out; }
.revealed      { opacity: 1; transform: translate(0, 0) !important; }
```

### 5.6 Responsive Breakpoints

```css
/* Tablet */
@media (max-width: 1024px) {
  #about .about-grid { grid-template-columns: 1fr; }
  .about-img { height: 400px; }
}

/* Mobile */
@media (max-width: 640px) {
  #stats { grid-template-columns: 1fr; background: none; gap: 0; }
  .stat-item { border-bottom: 1px solid var(--color-border); }
  #navbar { padding: 0 var(--space-sm); }
  .nav-links { display: none; flex-direction: column; position: absolute; top: var(--nav-height); left: 0; right: 0; background: var(--color-bg); padding: var(--space-md); border-top: 1px solid var(--color-border); }
  .nav-links.open { display: flex; }
  #menu-toggle { display: flex; }
}

/* Hide hamburger on desktop */
@media (min-width: 641px) {
  #menu-toggle { display: none; }
}
```

### 5.7 Reduced Motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 6. JavaScript Specification

### 6.1 Module Breakdown

| Module | Function | Trigger |
|---|---|---|
| Dark Mode | Toggle `data-theme` on `<html>`, persist to `localStorage` | Click `#theme-toggle` |
| Hamburger Menu | Toggle `.open` on `.nav-links`, update `aria-expanded` | Click `#menu-toggle` |
| Navbar Shadow | Add/remove `.scrolled` on `#navbar` | `window.scroll` |
| Scroll Reveal | Add `.revealed` to `.reveal*` elements when in viewport | `IntersectionObserver` |
| Counter Animation | Animate stat numbers from 0 to target value | `IntersectionObserver` on `#stats` |
| Smooth Scroll | Scroll to section on nav link click | Click `<a href="#...">` |

### 6.2 Dark Mode

```javascript
const themeToggle = document.getElementById('theme-toggle');
const html = document.documentElement;

// Restore saved preference
const saved = localStorage.getItem('scf-theme');
if (saved) html.setAttribute('data-theme', saved);

themeToggle.addEventListener('click', () => {
  const current = html.getAttribute('data-theme');
  const next = current === 'dark' ? 'light' : 'dark';
  html.setAttribute('data-theme', next);
  localStorage.setItem('scf-theme', next);
  themeToggle.setAttribute('aria-label', `Switch to ${current} mode`);
});
```

### 6.3 Hamburger Menu

```javascript
const menuToggle = document.getElementById('menu-toggle');
const navLinks = document.querySelector('.nav-links');

menuToggle.addEventListener('click', () => {
  const isOpen = navLinks.classList.toggle('open');
  menuToggle.setAttribute('aria-expanded', isOpen);
});

// Close on nav link click (mobile)
navLinks.querySelectorAll('a').forEach(link => {
  link.addEventListener('click', () => {
    navLinks.classList.remove('open');
    menuToggle.setAttribute('aria-expanded', 'false');
  });
});
```

### 6.4 Navbar Scroll Shadow

```javascript
const navbar = document.getElementById('navbar');
window.addEventListener('scroll', () => {
  navbar.classList.toggle('scrolled', window.scrollY > 80);
}, { passive: true });
```

### 6.5 Scroll Reveal (IntersectionObserver)

```javascript
const revealEls = document.querySelectorAll('.reveal, .reveal-left, .reveal-right');

const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('revealed');
      revealObserver.unobserve(entry.target); // fire once
    }
  });
}, { threshold: 0.15 });

revealEls.forEach(el => revealObserver.observe(el));
```

### 6.6 Counter Animation

```javascript
function animateCounter(el, target, duration = 1800) {
  let start = null;
  const isNumeric = /^\d+$/.test(String(target));
  if (!isNumeric) { el.textContent = target; return; }

  function step(timestamp) {
    if (!start) start = timestamp;
    const progress = Math.min((timestamp - start) / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3); // ease-out cubic
    el.textContent = Math.floor(eased * target);
    if (progress < 1) requestAnimationFrame(step);
    else el.textContent = target;
  }
  requestAnimationFrame(step);
}

const statsSection = document.getElementById('stats');
let counted = false;

const statsObserver = new IntersectionObserver((entries) => {
  if (entries[0].isIntersecting && !counted) {
    counted = true;
    document.querySelectorAll('.stat-number[data-target]').forEach(el => {
      animateCounter(el, parseInt(el.dataset.target, 10));
    });
  }
}, { threshold: 0.4 });

statsObserver.observe(statsSection);
```

**HTML usage for stats:**
```html
<span class="stat-number" data-target="500">0</span>
```

### 6.7 Smooth Scroll

```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', e => {
    const target = document.querySelector(anchor.getAttribute('href'));
    if (target) {
      e.preventDefault();
      target.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
  });
});
```

---

## 7. Performance Requirements

| Metric | Target | Technique |
|---|---|---|
| First Contentful Paint | < 1.5s | Inline CSS, font `display=swap` |
| Largest Contentful Paint | < 2.5s | Hero via CSS background, lazy images |
| Cumulative Layout Shift | < 0.1 | Explicit `width`/`height` on `<img>` |
| Total Blocking Time | < 200ms | No render-blocking JS (all at end of `<body>`) |
| File size | < 80KB | No frameworks, no external JS |
| Font loading | Non-blocking | `rel="preconnect"` + `display=swap` |

---

## 8. Accessibility Requirements

| Requirement | Implementation |
|---|---|
| Skip link | `<a class="skip-link" href="#main">Skip to main content</a>` — visually hidden until focused |
| Landmark roles | `<header>`, `<nav>`, `<main>`, `<footer>` — all present |
| Heading hierarchy | One `<h1>` in hero; `<h2>` for section headings; `<h3>` for sub-sections |
| Image alt text | Every `<img>` has descriptive alt; decorative images use `alt=""` |
| Button labels | All icon-only buttons have `aria-label` |
| Hamburger state | `aria-expanded="true/false"` updated on toggle |
| Color contrast | Text on colored backgrounds: minimum 4.5:1 (AA) |
| Focus styles | Visible `:focus-visible` ring on all interactive elements |
| Keyboard nav | Full tab-order: skip link → nav → hero CTA → sections → footer |
| Reduced motion | All animations disabled with `prefers-reduced-motion: reduce` |

---

## 9. Browser & Device Compatibility

| Browser | Version | Support Level |
|---|---|---|
| Chrome | 110+ | Full |
| Firefox | 110+ | Full |
| Safari | 16+ | Full |
| Edge | 110+ | Full |
| Samsung Internet | 20+ | Full |
| iOS Safari | 16+ | Full |

**CSS features used and their support:**
- CSS Custom Properties → 96%+ global support ✅
- CSS Grid → 97%+ ✅
- `clamp()` → 96%+ ✅
- `IntersectionObserver` → 97%+ ✅
- `localStorage` → 98%+ ✅
- `data-theme` attribute selector → universal ✅

---

## 10. Security Considerations

| Item | Requirement |
|---|---|
| External links | All external `<a>` tags use `rel="noopener noreferrer"` |
| CSP-safe | No inline event handlers (`onclick="..."`) — all JS via `addEventListener` |
| No sensitive data | No API keys, credentials, or user data collected |
| HTTPS assets | All CDN URLs (fonts, images) use `https://` |

---

## 11. HTML Section Templates

### 11.1 Navbar Template

```html
<header id="navbar">
  <a href="#" class="nav-brand" aria-label="She Can Foundation home">
    <span class="brand-name">She Can Foundation</span>
    <span class="brand-badge">GOVT. REG. NGO</span>
  </a>
  <nav aria-label="Main navigation">
    <ul class="nav-links" id="nav-links">
      <li><a href="#hero">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#quote">Our Story</a></li>
      <li><a href="https://shecanfoundation.org/donate" class="btn btn-primary btn-sm" target="_blank" rel="noopener noreferrer">Donate</a></li>
    </ul>
  </nav>
  <div class="nav-actions">
    <button id="theme-toggle" aria-label="Toggle dark mode">🌙</button>
    <button id="menu-toggle" aria-expanded="false" aria-controls="nav-links" aria-label="Open menu">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>
```

### 11.2 Stats Template

```html
<section id="stats" aria-label="Impact statistics">
  <div class="stat-item reveal">
    <span class="stat-number" data-target="500">0</span>
    <span class="stat-suffix">+</span>
    <p class="stat-label">Women Empowered</p>
  </div>
  <div class="stat-item reveal">
    <span class="stat-number" data-target="100">0</span>
    <span class="stat-suffix">+</span>
    <p class="stat-label">Volunteers Worldwide</p>
  </div>
  <div class="stat-item reveal">
    <span class="stat-number stat-text">Govt.</span>
    <p class="stat-label">Registered NGO</p>
    <p class="stat-sub">Indian Society Act, 1860</p>
  </div>
</section>
```

### 11.3 Footer Template

```html
<footer id="footer">
  <div class="footer-grid">
    <div class="footer-brand">
      <span class="brand-name">She Can Foundation</span>
      <p>Empowering women. Transforming communities.</p>
    </div>
    <nav aria-label="Footer navigation">
      <ul>
        <li><a href="#hero">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="https://shecanfoundation.org/our-story" target="_blank" rel="noopener noreferrer">Our Story</a></li>
        <li><a href="https://shecanfoundation.org/donate" target="_blank" rel="noopener noreferrer">Donate</a></li>
      </ul>
    </nav>
    <div class="footer-contact">
      <a href="mailto:president@shecanfoundation.org">president@shecanfoundation.org</a>
      <a href="tel:+918283841830">+91-8283841830</a>
      <div class="social-links">
        <a href="https://www.instagram.com/_shecanfoundation_" target="_blank" rel="noopener noreferrer" aria-label="She Can Foundation on Instagram">Instagram</a>
        <a href="https://www.linkedin.com/company/shecanfoundation" target="_blank" rel="noopener noreferrer" aria-label="She Can Foundation on LinkedIn">LinkedIn</a>
      </div>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2026 She Can Foundation. All Rights Reserved.</p>
    <p>Registered under the Indian Society Act, 1860</p>
  </div>
</footer>
```

---

## 12. Testing Checklist

### Functional
- [ ] Page loads without errors in Chrome, Firefox, Safari
- [ ] `Donate Now` button opens correct URL in new tab
- [ ] Dark mode toggles correctly and persists on refresh
- [ ] Hamburger menu opens/closes on mobile (< 640px)
- [ ] Hamburger menu closes when a nav link is clicked
- [ ] Stat counters animate when scrolled into view (only once)
- [ ] All scroll-reveal elements animate correctly
- [ ] Smooth scroll works on all anchor links
- [ ] Navbar shadow appears after scrolling 80px

### Responsive
- [ ] Layout correct at 320px (iPhone SE)
- [ ] Layout correct at 375px (iPhone 14)
- [ ] Layout correct at 768px (iPad)
- [ ] Layout correct at 1024px (iPad landscape)
- [ ] Layout correct at 1440px (Desktop)

### Accessibility
- [ ] Skip link appears on focus and jumps to `#main`
- [ ] All images have alt text
- [ ] Tab order is logical (top to bottom, left to right)
- [ ] Hamburger `aria-expanded` updates correctly
- [ ] No contrast failures (test with browser DevTools or axe)
- [ ] All animations stop with `prefers-reduced-motion: reduce`

### Performance
- [ ] File size < 80KB
- [ ] No console errors or warnings
- [ ] Fonts load without FOUT flash
- [ ] Images do not cause layout shift

---

*TRD prepared to accompany PRD v1.0 for She Can Foundation webpage assignment.*  
*All code specifications are implementable in a single `.html` file.*
