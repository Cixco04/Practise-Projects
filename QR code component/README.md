# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://frontendmentor.io). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

![alt text](image.png)(./screenshot.jpg)

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties (design tokens for colors, spacing, and typography)
- Flexbox
- Fluid typography using CSS `clamp()`
- Mobile-first workflow
- Figma (for inspecting spacing, colors, and typography specs)

### What I learned

Working through this project reinforced how to translate a Figma design system into clean, maintainable CSS using custom properties and fluid sizing:

- **Design Tokens in `:root`:** Storing colors, border radii, and spacing scales (`16px`, `24px`, `40px`) as CSS variables kept the stylesheet consistent and easy to update.
- **Fluid Typography with `clamp()`:** Instead of relying solely on fixed pixel sizes or media queries, I used `clamp()` to scale headings and body text smoothly across screen sizes.
- **Shorthand Padding & Flexbox Alignment:** Practicing clockwise CSS shorthand (`padding: 16px 16px 40px 16px`) and centering a card layout vertically and horizontally with Flexbox.

```css
:root {
  --bg-white: hsl(0, 0%, 100%);
  --bg-slate: hsl(212, 45%, 89%);
  --main-text: hsl(218, 44%, 22%);
  --text-small: hsl(216, 15%, 48%);
  --fs-preset-1: clamp(1.125rem, 1.037rem + 0.376vw, 1.375rem);
  --fs-preset-2: clamp(0.875rem, 0.853rem + 0.094vw, 0.9375rem);
}
```

### Continued development

In future projects, I want to continue refining:
- Translating Figma design tokens (spacing, typography, and color scales) into reusable utility classes or CSS variables.
- Writing fluid layouts and responsive typography with `clamp()`, `min()`, and `max()`.
- Improving accessibility and semantic HTML structure across multi-component layouts.

### Useful resources

- [MDN Web Docs - clamp()](https://mozilla.org) - Helped clarify how minimum, preferred, and maximum viewport values work together in CSS.
- [MDN Web Docs - Using CSS custom properties](https://mozilla.org) - Great reference for structuring variables inside `:root`.

### AI Collaboration

I used an AI assistant during this project to:
- Understand how to import and inspect `.fig` design files and translate Figma spacing tokens (`200`, `300`, `500`) into CSS custom properties.
- Calculate fluid `clamp()` font-size formulas for the heading and body presets.
- Debug CSS layout issues, including padding shorthand order, Flexbox centering, and SEO meta descriptions.

## Author

- Frontend Mentor - [@Cixco04](https://frontendmentor.io)
- GitHub - [@Cixco04](https://github.com/Cixco04)
