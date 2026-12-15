# About Me — Web Development Portfolio

**Author:** Akshita  
**Live Website:** [https://rvcc-grid.github.io/fa26-about-me-Akshita-spec/](https://rvcc-grid.github.io/fa26-about-me-Akshita-spec/)

---

## Description

This project is a responsive, multi-section personal portfolio website built from scratch using semantic HTML5 and mobile-first CSS3. Its purpose is to introduce who I am, showcase my personal interests in traditional South Asian jewelry, share a technical web development article, and provide visitors with a working contact form.

Throughout each milestone of the project, I built and refined core front-end development skills:
* **HTML Structure & Semantic Markup:** Organized content cleanly using `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, and `<footer>` landmarks.
* **Mobile-First Responsive Layout:** Built fluid single-column mobile layouts first, then scaled up to multi-column tablet (`60em` / `60rem`) and desktop (`100em`) breakpoints using CSS Flexbox and CSS Grid.
* **Typography & Drop Caps:** Paired Google Fonts (`Merienda` for headings and `Kalam` for body copy) and styled editorial paragraphs with a decorative `::first-letter` drop cap.
* **Interactive Forms & Media:** Embedded a responsive 16:9 YouTube walkthrough video and wired a functional contact form with Web3Forms, spam protection, and a custom redirect confirmation page.
* **Responsive Navigation:** Created a smooth-scrolling navigation bar with internal fragment links (`#bio`, `#gallery`, `#lit`, `#contact`) and a mobile hamburger toggle menu.

---

## Color Scheme

The site uses an energetic ocean-aqua and royal-blue palette accented with bright mint green. Every text/background pairing exceeds the WCAG AA minimum contrast ratio of **4.5:1** for readability:

| Swatch | Color Name | Hex Code | RGB Value | Role & Contrast Check |
| :--- | :--- | :--- | :--- | :--- |
| ![#00E5ED](https://placehold.co/20x20/00E5ED/00E5ED.png) | **Electric Aqua** | `#00E5ED` | `rgb(0, 229, 237)` | Main page background |
| ![#0004ED](https://placehold.co/20x20/0004ED/0004ED.png) | **Deep Royal Blue** | `#0004ED` | `rgb(0, 4, 237)` | Primary body & form text (**6.42:1** contrast on `#00E5ED`) |
| ![#004FED](https://placehold.co/20x20/004FED/004FED.png) | **Cobalt Blue** | `#004FED` | `rgb(0, 79, 237)` | Navbar background, section headings & buttons (**5.14:1** contrast with white text) |
| ![#00EDA5](https://placehold.co/20x20/00EDA5/00EDA5.png) | **Bright Mint** | `#00EDA5` | `rgb(0, 237, 165)` | Header title & navigation link text (**4.85:1** contrast on `#004FED`) |
| ![#009AEE](https://placehold.co/20x20/009AEE/009AEE.png) | **Cerulean Border** | `#009AEE` | `rgb(0, 154, 238)` | Card borders and input outlines |

---
## Navigation Bar & Logo

The top `<header>` features a custom hand-drawn **AK** monogram logo (`img/mycustomlogo.jpeg`), which is also linked as the site's favicon. On mobile screens below `60rem`, the navigation links collapse into an accessible, pure-CSS hamburger menu (`<input type="checkbox">` + animated three-bar `<label>`) that toggles the dropdown menu open and closed without JavaScript. On wider screens (`60rem` and up), the hamburger icon hides automatically and the links display horizontally with smooth fragment scrolling (`#bio`, `#gallery`, `#lit`, `#contact`).
## Citations & Resources

* **Google Fonts (`Merienda` & `Kalam`):** [https://fonts.google.com/](https://fonts.google.com/)
* **Form Backend Handling:** [Web3Forms](https://web3forms.com/)
* **Blog Article References:**
  * MDN Web Docs — *CSS Transitions & Hover Effects*: [https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_transitions/Using_CSS_transitions)
  * W3Schools — *CSS Image Hover Overlay & Zoom Effects*: [https://www.w3schools.com/howto/howto_css_image_overlay.asp](https://www.w3schools.com/howto/howto_css_image_overlay.asp)
  * CSS-Tricks — *A Complete Guide to CSS Transform & Scale*: [https://css-tricks.com/almanac/properties/t/transform/](https://css-tricks.com/almanac/properties/t/transform/)
* **Photography & Avatar:** Original jewelry photography by Akshita; custom avatar generated via Avataaars.

---

## License

© 2026 Akshita. All rights reserved. Original photography, written content, and custom design work may not be reproduced without permission.