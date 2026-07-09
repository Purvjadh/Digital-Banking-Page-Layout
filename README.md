# 🏦 Digital Banking Page Layout
A responsive digital banking landing page built with HTML and CSS. Features a hero banner, feature highlights, an articles section, and a footer.

🔗 **Live Site:** [View Project](https://digital-bank-123.netlify.app/)

---

## Table of Contents
- [Overview](#overview)
- [Screenshot](#screenshot)
- [Built With](#built-with)
- [What I Learned](#what-i-learned)
- [Author](#author)

---

## Overview
A clean, responsive fintech landing page for **Digitalbank**, where the layout includes:
- A hero section with layered background artwork and phone mockups
- A "Why choose Digitalbank?" feature grid (Online Banking, Simple Budgeting, Fast Onboarding, Open API)
- A "Latest Articles" card section with author labels and preview text
- A footer with social icons and quick links

The layout is mobile-first and scales up to desktop using Flexbox and media queries — no CSS framework, no JavaScript.

---

## Screenshot
![Digital Banking Page Layout](./digitalbank-landing-page-master/design/screenshot.png)

---

## Built With
- Semantic HTML5
- CSS Custom Properties
- **Flexbox** for layout (nav, hero, feature grid, cards, footer)
- Media queries for desktop breakpoints (`largeScreen.css`)
- `picture` + `source` for responsive hero background art
- Variable font — Public Sans

---

## What I Learned

### 🟣 CSS Custom Properties for a Scalable Design System
The first thing I did was move all colors, spacing, and typography values into variables inside `root.css`, so the same values could be reused across every stylesheet:

```css
:root {
  --clr-blue-950: hsl(233, 26%, 24%);
  --clr-green-500: hsl(136, 64%, 51%);
  --clr-cyan-400: hsl(192, 69%, 51%);
  --ff-base: "Public Sans", sans-serif;
  --fs-base: 18px;
}
```

| Part | What it does |
|---|---|
| `:root` variables | Define once, use everywhere in the project |
| `--clr-*` | Changing a color means editing a single line |
| `--ff-base` / `--fs-base` | Keeps typography consistent across every section |

---

### 🖼️ `picture` + `source` for Responsive Art Direction
The hero section shows a **completely different image** on mobile vs. desktop — not just a resize, but full art direction:

```html
<picture>
  <source media="(min-width: 968px)" srcset="images/bg-intro-desktop.svg">
  <img class="backgound__hero__design" src="images/bg-intro-mobile.svg" alt="hero background design">
</picture>
```

| Value | Result |
|---|---|
| `min-width: 968px` matches | The desktop-specific SVG is loaded |
| No match (mobile) | Falls back to the `<img src>` |
| Benefit | Smaller screens never download the larger desktop asset — better performance |

---

### 🧩 Flexbox for Every Section Layout
Every section on the page — nav, hero, feature cards, article cards, footer — is structured with Flexbox, backed by reusable utility classes:

```css
.flex {
  display: flex;
}
.align--items {
  align-items: center;
}
.large--gap {
  gap: 2rem;
}
```

This means any section can be quickly aligned in the HTML just by writing `class="flex align--items large--gap"`, without writing new CSS each time.

---

### 📱 Mobile-First Media Queries
Base styles were written for mobile first, then overridden for desktop in `largeScreen.css` using a `min-width` media query:

```css
@media (min-width: 968px) {
  .hero {
    flex-direction: row;
  }
}
```

| Approach | Result |
|---|---|
| Mobile-first | Small screens are the default, fewer overrides needed |
| `min-width` query | Extra rules only apply for larger screens |

---

## Author
- **GitHub** — [Digital-Banking-Page-Layout](https://github.com/Purvjadh/Digital-Banking-Page-Layout)
- **Live Site** — [digital-bank-123.netlify.app](https://digital-bank-123.netlify.app/)