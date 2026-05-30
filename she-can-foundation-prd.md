# Product Requirements Document
## She Can Foundation — Single Webpage (Assignment Submission)

**Version:** 1.0  
**Date:** May 28, 2026  
**Designer:** [Your Name]  
**Scope:** Single-page website for She Can Foundation NGO

---

## 1. Project Overview

### 1.1 Purpose
Design and build a single, polished webpage for **She Can Foundation** — a Government-registered NGO (Indian Society Act, 1860) dedicated to empowering underprivileged women across communities globally. This page serves as an assignment submission and must satisfy all required deliverables while showcasing professional-grade design.

### 1.2 Source Reference
- **Live site:** https://shecanfoundation.org/
- **Founder:** Reeta Mishra (Founder & President)
- **Contact:** president@shecanfoundation.org | +91-8283841830
- **Social:** Instagram `@_shecanfoundation_` | LinkedIn `shecanfoundation`

### 1.3 Design Philosophy
> Warm, empowering, and human. The page should feel like a movement — not a brochure.

Aesthetic direction: **Editorial / Magazine meets Warm Activism**
- Rich earthy tones (terracotta, warm cream, deep rose) that feel feminine yet powerful
- Bold editorial typography — large, expressive headings with elegant body text
- Generous whitespace balanced with full-bleed imagery
- Subtle motion: fade-ins on scroll, smooth hover states
- Fully responsive (mobile-first, since the assignment was sent from a mobile device)

---

## 2. Mandatory Requirements (Assignment Checklist)

| # | Requirement | Implementation Plan |
|---|-------------|---------------------|
| 1 | **NGO Name** | Displayed prominently in the navbar and hero section |
| 2 | **One Heading** | Hero headline: *"Together We Can Change The World"* |
| 3 | **About Section** | Full paragraph about She Can Foundation's mission, vision, and global work |
| 4 | **One Image** | Hero or About section — women empowerment imagery (via placeholder or Unsplash CDN) |
| 5 | **One Button** | Primary CTA: `Donate Now` — styled with brand accent color |
| 6 | **Footer** | Includes NGO name, contact info, social links, copyright |

---

## 3. Advanced / Bonus Features (Experienced Coder)

| Feature | Priority | Notes |
|---------|----------|-------|
| Animations | High | CSS scroll-triggered fade-ins, hero text stagger |
| Responsive Design | High | Mobile-first; fluid grid; hamburger nav |
| Dark Mode | Medium | Toggle via button; stored in `localStorage` |
| Interactive UI | Medium | Smooth scroll, active nav states, hover microinteractions |
| Creative Layouts | High | Asymmetric grid in About section; overlapping text/image |
| JavaScript Features | Medium | Scroll-reveal, donation CTA sticky on mobile, counter animation (stat numbers) |

---

## 4. Page Architecture

### 4.1 Section Breakdown

```
┌─────────────────────────────┐
│  NAVBAR                     │  Logo | Nav Links | Dark Mode Toggle
├─────────────────────────────┤
│  HERO                       │  Full-screen | Headline | Sub-copy | CTA Button
├─────────────────────────────┤
│  IMPACT STATS               │  3 numbers: Women Helped / Volunteers / Years Active
├─────────────────────────────┤
│  ABOUT                      │  Image + Text | Mission | Vision | Govt. Reg. badge
├─────────────────────────────┤
│  QUOTE / FOUNDER            │  Pull quote from Reeta Mishra with photo
├─────────────────────────────┤
│  CTA BANNER                 │  "Join the movement" full-width banner + Donate button
├─────────────────────────────┤
│  FOOTER                     │  Links | Contact | Socials | Copyright
└─────────────────────────────┘
```

### 4.2 Component Details

#### Navbar
- Logo (text-based or SVG wordmark): "She Can Foundation"
- Links: Home · About · Our Story · Donate
- Right side: Dark Mode toggle icon
- Sticky on scroll with subtle shadow drop
- Mobile: Hamburger menu with slide-down drawer

#### Hero Section
- Full-viewport height
- Background: Large image with soft color overlay (warm rose/terracotta)
- Headline (H1): `"Together We Can Change The World"`
- Subheadline: `"Empowering women. Transforming communities. Creating a more equitable society."`
- Primary CTA Button: `Donate Now` → links to `https://shecanfoundation.org/donate`
- Animation: Text elements stagger in with fade + slide-up on page load

#### Impact Stats Bar
- 3 stats displayed horizontally (or stacked on mobile):
  - `500+` Women Empowered
  - `100+` Volunteers
  - `Govt. Registered` NGO since 2023
- Counter animation: numbers count up when section scrolls into view

#### About Section
- Two-column layout (image left, text right) on desktop; stacked on mobile
- Image: Authentic women-centered photograph
- Heading: `"Global Vision, Local Action"`
- Body: Full mission paragraph from the original site
- Two secondary CTAs: `Learn More` + `Our Certificates`
- Government registration badge/chip: "Registered under Indian Society Act, 1860"

#### Founder Quote
- Full-width section with soft background texture
- Large typographic quotation mark
- Quote text from Reeta Mishra
- Attribution: Name + Title

#### CTA Banner
- Bold full-width section
- Heading: `"Be The Change — Donate, Volunteer, or Share"`
- Single large button: `Join Us`

#### Footer
- NGO Name + tagline
- Quick links (Home, About, Donate, Certificates)
- Contact info: email + phone
- Social icons: Instagram, LinkedIn
- Copyright: `© 2026 She Can Foundation. All Rights Reserved.`

---

## 5. Design Tokens

### 5.1 Color Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--color-primary` | `#C2185B` (Deep Rose) | Buttons, accents, links |
| `--color-secondary` | `#E07A5F` (Terracotta) | Highlights, stat numbers |
| `--color-bg` | `#FDF6F0` (Warm Cream) | Page background |
| `--color-surface` | `#FFFFFF` | Cards, sections |
| `--color-text` | `#2D1B1B` (Deep Brown) | Body copy |
| `--color-muted` | `#7A6060` | Captions, secondary text |
| `--color-dark-bg` | `#1A0F0F` | Dark mode background |
| `--color-dark-surface` | `#2D1B1B` | Dark mode cards |

### 5.2 Typography

| Role | Font | Weight | Size |
|------|------|--------|------|
| Display (Hero H1) | `Playfair Display` | 700–900 | 56–80px |
| Headings (H2, H3) | `Playfair Display` | 600 | 32–48px |
| Body | `DM Sans` | 400 | 16–18px |
| UI Labels / Caps | `DM Sans` | 600 | 11–13px |
| Quote | `Playfair Display Italic` | 400 | 22–28px |

*Fonts loaded via Google Fonts CDN.*

### 5.3 Spacing Scale
- Base unit: `8px`
- Section padding: `80px` vertical (desktop) / `48px` (mobile)
- Container max-width: `1200px`, centered

### 5.4 Border Radius
- Buttons: `4px` (slightly rounded, not pill)
- Cards: `12px`
- Images: `16px` or `0` (full bleed)

---

## 6. Animations & Interactions

| Element | Animation | Trigger |
|---------|-----------|---------|
| Hero text (H1, p, button) | Fade + slide-up, staggered | Page load |
| Stat numbers | Count-up from 0 | Scroll into view |
| About section | Fade in from left (image) + right (text) | Scroll into view |
| Navbar | Shadow appears | On scroll past 80px |
| CTA Button | Scale + shadow on hover | Hover |
| Dark Mode toggle | Icon spin + color transition | Click |
| Founder quote | Fade in with slight scale | Scroll into view |

All animations: `ease-out`, duration `0.6s–1.0s`. Respect `prefers-reduced-motion`.

---

## 7. Responsiveness

| Breakpoint | Width | Layout Changes |
|------------|-------|----------------|
| Mobile | < 640px | Single column, hamburger nav, stacked stats |
| Tablet | 640–1024px | 2-col About, condensed hero text |
| Desktop | > 1024px | Full layout, all columns, sticky nav |

---

## 8. Accessibility

- All images have descriptive `alt` text
- Color contrast ratio ≥ 4.5:1 for all text
- All interactive elements keyboard-navigable
- Semantic HTML5 tags: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`
- `aria-label` on icon-only buttons
- Skip-to-content link for screen readers

---

## 9. Technical Stack

| Layer | Choice | Reason |
|-------|--------|--------|
| Markup | Semantic HTML5 | Clean, accessible structure |
| Styling | CSS3 with custom properties | Variables for theming/dark mode |
| Scripting | Vanilla JavaScript (ES6+) | No dependencies, fast load |
| Fonts | Google Fonts CDN | Playfair Display + DM Sans |
| Images | Unsplash CDN / placeholder | No local assets required |
| Hosting | Any static host | Single `.html` file output |

**Output:** A single self-contained `.html` file (HTML + `<style>` + `<script>` inline).

---

## 10. Deliverable

- [ ] Single `.html` file — opens directly in browser
- [ ] All 6 required elements present and clearly visible
- [ ] Fully responsive at 320px, 768px, and 1440px widths
- [ ] Animations working on page load and scroll
- [ ] Dark mode toggle functional
- [ ] No external dependencies beyond CDN fonts and images
- [ ] Passes basic accessibility check (alt text, semantic HTML, contrast)

---

## 11. Success Criteria

The page succeeds if a reviewer can:
1. Immediately identify the NGO name and mission within 5 seconds
2. Find and click the Donate button without scrolling (on desktop)
3. Read the About section and understand what She Can Foundation does
4. See a relevant image that evokes the NGO's cause
5. Find contact/social information in the footer
6. Experience smooth, professional-feeling interactions

---

*PRD prepared for She Can Foundation webpage assignment submission.*  
*All content sourced from shecanfoundation.org — used for educational purposes only.*
