# Frontend Mentor - Recipe page solution

[![Netlify Status](https://api.netlify.com/api/v1/badges/7da5ca42-9951-41be-b079-76309ccfdf00/deploy-status)](https://app.netlify.com/projects/recipe-landing-pag/deploys)
This is my solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). The goal was to recreate the provided recipe page design using semantic HTML, responsive CSS, and local font files from the starter assets.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Build a responsive recipe page that matches the provided desktop and mobile designs. The finished page includes:

- a large hero image for the recipe
- a recipe title and introduction
- a preparation time section
- an ingredients list
- numbered cooking instructions
- a nutrition facts table

This project uses the `/design` assets and local font files from the `/assets` folder.

### Screenshot

![](./screenshot.JPG)

### Links

- Solution URL: [Github Repository](https://github.com/jessecharles123/recipe-page)
- Live Site URL: [Netlify](https://recipe-landing-pag.netlify.app/)

## My process

### Built with

- HTML5 semantic markup
- CSS custom properties for colors and spacing
- `@font-face` local web fonts
- Flexbox-based responsive layout
- Mobile-first workflow
- Accessible lists, sections, and tables

### What I learned

I used this project to practice converting a static design into a responsive recipe detail page. Key takeaways include:

- Using `@font-face` to load local fonts from `/assets/fonts`
- Building a mobile-first page layout that adapts cleanly across small and larger screens
- Structuring content with semantic sections like ingredients, instructions, and nutrition facts
- Styling list markers and tables consistently using CSS variables

Example of local font usage in `style.css`:

```css
@font-face {
  font-family: "Outfit";
  src: url(/assets/fonts/outfit/Outfit-VariableFont_wght.ttf);
}
```

### Continued development

In future iterations I would like to:

- add a desktop-specific grid layout for the recipe details and image
- improve accessibility with better keyboard focus and ARIA landmarks
- add interactive JavaScript for adjustable servings or collapsible sections
- refine the spacing and typography for a closer match to the design

### Useful resources

- [Frontend Mentor challenge page](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm)
- [MDN Web Docs: CSS Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox)
- [MDN Web Docs: @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face)

### AI Collaboration

I used an AI assistant to help review the project files and write a clear, project-specific README for this challenge.

## Author

- Frontend Mentor - [@jessecharles123](https://www.frontendmentor.io/profile/jessecharles123)

- GitHub - [jessecharles123](https://github.com/jessecharles123)

## Acknowledgments

- Thanks to Frontend Mentor for the recipe page challenge, the design assets, and the starter files.
- Built independently with a focus on responsive layout and local font loading.
