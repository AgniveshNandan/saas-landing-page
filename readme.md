# Growth App 🚀

A modern, responsive landing page for a startup growth management tool — built with vanilla HTML, CSS, and JavaScript. Designed to help startups organize, collaborate, and track progress from a single platform.

![Growth App Hero](images/hero-bg.png)

---

## Table of Contents

- [Overview](#overview)
- [Live Demo](#live-demo)
- [Features](#features)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Sections](#sections)
- [JavaScript Functionality](#javascript-functionality)
- [Responsive Design](#responsive-design)
- [CSS Architecture](#css-architecture)
- [Customization](#customization)
- [Known Issues / Improvements](#known-issues--improvements)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Growth App is a static frontend landing page for a SaaS startup tool. It showcases the product through a clean, multi-section layout covering the hero pitch, a video walkthrough, customer testimonials, pricing tiers, an interactive FAQ accordion, and a footer with a newsletter signup form.

The project was built as a hands-on exercise in semantic HTML, responsive CSS layout (Flexbox + CSS Grid), and lightweight vanilla JavaScript interactivity — with no frameworks or build tools required.

---

## Live Demo

> Deploy this project on any static host. Quick options:
> - **GitHub Pages** — push to a `gh-pages` branch or enable Pages from `main` in repository settings
> - **Netlify** — drag and drop the project folder at [netlify.com/drop](https://netlify.com/drop)
> - **Vercel** — run `npx vercel` in the project root

---

## Features

- **Fully Responsive** — adapts from desktop down to small mobile screens (≤500px)
- **Mobile Navigation** — hamburger menu slides in from the right on smaller viewports
- **FAQ Accordion** — click to expand/collapse answers; only one answer open at a time
- **Pricing Section** — side-by-side Free and Premium plan cards
- **Testimonials Grid** — three-column card layout with customer quotes
- **Newsletter Signup** — email input form in the footer
- **Smooth Transitions** — CSS transitions on buttons, links, and the mobile menu
- **Zero Dependencies** — no frameworks, no build step; just open `index.html`

---

## Project Structure

```
growth-app/
│
├── index.html              # Main HTML file
│
├── css/
│   └── style.css           # All styles (global, components, utilities, media queries)
│
├── js/
│   └── main.js             # FAQ accordion + mobile menu toggle
│
└── images/
    ├── logo.png             # Navbar logo (light background)
    ├── logo-white.png       # Footer logo (dark background)
    ├── favicon.ico          # Browser tab icon
    ├── hero-bg.png          # Desktop hero background image
    ├── hero-bg-mobile.png   # Mobile hero background image
    └── video-preview.png    # Video section thumbnail
```

---

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Styling, layout (Flexbox + Grid), animations |
| Vanilla JavaScript (ES6+) | FAQ accordion, mobile menu |
| [Google Fonts – Poppins](https://fonts.google.com/specimen/Poppins) | Typography |
| [Font Awesome 7](https://fontawesome.com/) | Icons (nav, buttons, FAQ, footer) |

No npm, no bundler, no framework — just files a browser can open directly.

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/growth-app.git
cd growth-app
```

### 2. Open in a browser

The simplest way — no server needed:

```bash
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or use the [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) VS Code extension for hot-reloading during development.

### 3. That's it

No `npm install`, no build step. The project is entirely self-contained.

---

## Sections

### Navbar
- Fixed top navigation with logo, links, and a **Log In** button
- Collapses to a hamburger icon on viewports narrower than 670px
- Animated slide-in mobile menu panel

### Hero
- Full-width section with a background illustration (`hero-bg.png`)
- Headline, subtext, and two CTA buttons: **Get Started** and **Book a Demo**
- Switches to a mobile-optimised background image on small screens

### Video
- Dark (`bg-black`) section with a centred video thumbnail
- Acts as a product walkthrough teaser with a **Get Started** CTA below

### Testimonials
- Three-column card grid on a dark background
- Real customer quotes with name and company attribution

### Pricing
- Two-column grid comparing the **Simple (Free)** and **Premium ($49/month)** plans
- Feature lists with checkmark icons and block-level CTA buttons

### FAQ
- Category filter tabs: **All**, **Getting Started**, **Pricing**
- Accordion-style groups — clicking a question expands its answer and collapses any previously open group
- Driven entirely by vanilla JS with no external libraries

### Footer
- Four-column grid: branding + newsletter, Company links, Resources links, Contact
- Social media icons (LinkedIn, Twitter)
- Email subscription input with a submit button

---

## JavaScript Functionality

All interactivity lives in `js/main.js` and is split into two self-contained `DOMContentLoaded` listeners.

### FAQ Accordion

```js
document.addEventListener('DOMContentLoaded', () => {
    const faqContainer = document.querySelector('.faq-content');
    faqContainer.addEventListener('click', (e) => {
        const groupHeader = e.target.closest('.faq-group-header');
        if (!groupHeader) return;
        // Toggle clicked group
        // Close all other open groups
    });
});
```

- Uses **event delegation** on the parent `.faq-content` container — one listener handles all FAQ items
- Toggles the `.open` class on `.faq-group-body` to show/hide answers (controlled via CSS `display`)
- Swaps Font Awesome `fa-plus` / `fa-minus` icons to reflect open/closed state

### Mobile Menu

```js
document.addEventListener('DOMContentLoaded', () => {
    const hamburgerButton = document.querySelector('.hamburger-button');
    const mobileMenu = document.querySelector('.mobile-menu');

    hamburgerButton.addEventListener('click', () =>
        mobileMenu.classList.toggle('active')
    );
});
```

- Toggles the `.active` class on `.mobile-menu`, which triggers a CSS `right: 0` transition to slide the panel into view

---

## Responsive Design

Breakpoints are defined in `style.css` using `@media` queries:

| Breakpoint | Changes |
|---|---|
| `≤ 960px` | Hero heading font size reduced to `2.5rem` |
| `≤ 670px` | Desktop nav hidden; hamburger shown. Hero switches to mobile background and full-width layout. Testimonials, Pricing, and Footer grids collapse to single column. Text sizes scale down. |
| `≤ 500px` | Hero heading reduced further to `2rem` |

---

## CSS Architecture

The stylesheet is organised into clearly commented sections:

```
style.css
│
├── Reset & Root Variables      (:root, *, body)
├── Global Elements             (a, ul, img)
├── Navbar
├── Hero
├── Video Section
├── Testimonials
├── Pricing
├── FAQ
├── Footer
├── Utility Classes
│   ├── .container / .container-sm
│   ├── .card
│   ├── .btn variants           (.btn-primary, .btn-dark, .btn-block)
│   ├── Typography              (.text-xxl → .text-sm, .text-center)
│   └── Background colours      (.bg-primary, .bg-light, .bg-dark, .bg-black)
└── Media Queries
```

**CSS custom properties** (`--primary-color`, `--light-color`, `--dark-color`) are defined on `:root` and used throughout, making global restyling a one-line change.

---

## Customization

### Change the brand colour

In `css/style.css`, update the `--primary-color` variable:

```css
:root {
    --primary-color: #4891ff;  /* ← change this */
}
```

### Add a new FAQ item

In `index.html`, copy an existing `.faq-group` block inside `.faq-content`:

```html
<div class="faq-group">
    <div class="faq-group-header">
        <h4 class="text-md">Your question here?</h4>
        <i class="fas fa-plus"></i>
    </div>
    <div class="faq-group-body">
        <p>Your answer here.</p>
    </div>
</div>
```

The accordion JavaScript will handle it automatically.

### Add a new pricing tier

Duplicate a `.card` block inside `.pricing-grid` in `index.html` and update the heading, subheading, price, and feature list. If adding a third tier, update the CSS grid:

```css
.pricing-grid {
    grid-template-columns: repeat(3, 1fr);
}
```

---

## Known Issues / Improvements

- [ ] **FAQ category filter** — The tab buttons (All / Getting Started / Pricing) are styled but not yet wired to filter FAQ items by category
- [ ] **Newsletter form** — The subscribe form has no backend; submissions currently do nothing
- [ ] **Mobile menu close on outside click** — Clicking outside the menu panel does not currently dismiss it
- [ ] **Pricing section HTML nesting** — There is a mismatched `</div>` in the pricing section that should be audited
- [ ] **Video section** — The video thumbnail links to `#`; a real embed (YouTube, Vimeo, or `<video>` tag) should replace it
- [ ] **Accessibility** — ARIA roles (`aria-expanded`, `aria-controls`) should be added to the FAQ accordion and mobile menu for screen reader support

---

## Contributing

Contributions, bug reports, and feature suggestions are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please keep PRs focused — one feature or fix per PR makes review easier.

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

> Built with HTML, CSS & vanilla JS · Designed for the modern startup
