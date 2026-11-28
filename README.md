# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![Mobile layout screenshot](./assets/images/Mobile.png)
![Desktop layout screenshot](./assets/images/Pc.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/Lueslin/recipe-page)
- Live Site URL: [Live Site](https://lueslin.github.io/recipe-page/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<section>`, `<ul>`, `<ol>`, `<table>`)
- CSS custom properties (`:root` variables)
- CSS Flexbox
- Mobile-first & responsive media queries
- [Google Fonts](https://fonts.google.com/) - Young Serif (400) & Outfit (400, 600, 700)

### What I learned

In this fourth Frontend Mentor challenge, I stepped up from small UI cards to a full editorial recipe layout, combining dual font families, structured lists, semantic HTML tables, and responsive full-bleed mobile imagery. Key takeaways include:

- **Editorial Dual-Font Pairing:** Combining a serif display font (`Young Serif`) for headings with a clean sans-serif font (`Outfit`) for body copy, lists, and nutritional data using `:root` variables.
- **Structured Lists & Spacing:** Controlling bullet and numbered list indentation and text spacing cleanly using `padding-left` on `<ul>`/`<ol>` and individual `<li>` elements.
- **Semantic HTML Tables (`<table>`):** Structuring the Nutrition section with a real `<table>`, using `border-collapse: collapse`, and `tr:last-child td { border-bottom: none; }` to remove the final divider line cleanly.
- **Full-Bleed Mobile Image & Card Transition:** Using negative margins (`margin: -32px -32px 0 -32px;`) inside `@media (max-width: 600px)` so the omelette photo stretches edge-to-edge on mobile screens while staying framed with rounded corners inside the padded desktop card.

```css
.Nutrition table {
  margin-top: 20px;
  border-collapse: collapse;
  width: 100%;
}

.Nutrition tr:last-child td {
  border-bottom: none;
}

@media (max-width: 600px) {
  .omelete-image {
    width: auto;
    margin: -32px -32px 0 -32px;
  }
}

### Continued development

Moving forward, I plan to explore CSS Grid for two-dimensional page layouts, practice fluid typography with clamp(), and begin introducing vanilla JavaScript for interactive UI states and dynamic DOM manipulation.

Useful resources
MDN Web Docs - ::marker - Helped me style the color and font-weight of list bullets and numbers natively without extra HTML elements.

MDN Web Docs - Styling tables - Great reference for using border-collapse: collapse and clean row dividers in the Nutrition table.

A Complete Guide to Flexbox (CSS-Tricks) - Essential guide for centering the editorial card and organizing vertical section spacing.

### Useful resources

MDN Web Docs - Styling tables - Great reference for using border-collapse: collapse and clean row dividers in the Nutrition table.
MDN Web Docs - Using CSS custom properties (variables) - Helped me organize dual font families and the Stone/Brown/Rose color palette inside :root.
A Complete Guide to Flexbox (CSS-Tricks) - Essential guide for centering the editorial card and organizing vertical section spacing.

### AI Collaboration

I worked with Gemini as a code reviewer throughout this challenge. I built the HTML structure, tables, lists, and responsive CSS independently, then used AI feedback to catch syntax typos, review mobile negative-margin behavior, and organize this project documentation.

## Author

- [Lueslin](https://www.behance.net/logicbylueslin)
- [@lueslin](https://www.frontendmentor.io/profile/lueslin)
