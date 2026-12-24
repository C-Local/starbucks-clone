# Starbucks Clone

A recreation of a Starbucks web page, built with HTML and CSS by working from an image of the design.

This is one of my early projects, completed as guided coursework in Front End Now (FEN), taught by Harry Ashton. The goal was to practice turning a finished design into code. The page design and written content belong to Starbucks, not to me.

> This is a practice project. It is not affiliated with or endorsed by Starbucks. The Starbucks name, logo, and related images belong to their owner, and the offers shown may not be accurate.

## Overview

- **Header:** a logo, navigation links, and store, sign-in, and join buttons
- **Hero:** a headline with a call-to-action button and a large image
- **Getting started:** three steps that explain how the program works
- **Rewards levels:** a row of Star amounts with one marked as selected
- **Endless Extras:** three cards that describe member benefits
- **Ways to earn:** a comparison of payment methods and the Stars they earn

This is a front-end layout exercise. The links and buttons are placeholders, and the page does not collect any information.

## Built with

- HTML5
- CSS3 (Flexbox, media queries, and transitions)
- [Font Awesome 7.0.1](https://fontawesome.com/) for icons, loaded from a CDN
- [Meyer CSS Reset 2.0](https://meyerweb.com/eric/tools/css/reset/)

There is no JavaScript, framework, or build step.

## Project structure

```
starbucks-clone/
├── images/        # Logo, photos, and illustrations
├── index.html     # Page content and structure
└── styles.css     # All styles for the page
```

## Getting started

1. Clone or download this repository.
2. Open the project folder in a code editor.
3. Start a local web server from that folder, such as the Live Server extension for Visual Studio Code.

A local server is recommended because some image paths start from the site root, so those images will not load if `index.html` is opened directly. An internet connection is needed for the icons to load.

## How it works

### From image to code

An image shows how a design looks, but not how it is built. Recreating it meant breaking the page into sections, choosing a layout for each one, and estimating the sizes, spacing, fonts, and colors by eye.

### HTML

`index.html` has a `header` and a `main` area divided into five `section` elements. Repeated items, such as the three steps and three benefit cards, share the same markup pattern so that one set of styles covers each group.

### CSS

- **Reset:** The stylesheet begins with a CSS reset, which removes the browser's default spacing and text styles. This makes it easier to match a specific design.
- **Naming:** Classes follow a BEM-inspired pattern, such as `reward-step__title`, which shows the section each style belongs to.
- **Layout:** Flexbox arranges the header, steps, cards, and payment methods. Wrapping lets items move to new rows as the screen narrows.
- **Button states:** Hover and active styles change the color or size of the buttons to give visual feedback.

## What I practiced

- Translating a visual design into HTML and CSS
- Dividing a page into sections and reusable patterns
- Building layouts with Flexbox
- Matching spacing, type, and color by eye
- Adding hover and active states

## Possible improvements

Looking back at this project, I would:

- Use heading elements for titles instead of paragraphs, so screen readers can navigate the page
- Let sections grow with their content instead of using fixed heights
- Mark selected items with borders instead of separately positioned shapes
- Improve the layout on phones
- Add a footer
