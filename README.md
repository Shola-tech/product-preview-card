# Frontend Mentor - Product Preview Card Component

This is a solution to the [Product Preview Card Component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.  

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### Screenshot

![Preview](preview.jpg)

### Links

- Solution URL: [GitHub Repo](https://github.com/Shola-tech/product-preview-card.git)
- Live Site URL: [Live Demo](https://your-live-demo.netlify.app)

## My process

### Built with

- Semantic **HTML5 markup**
- **CSS Grid** & **Flexbox**
- **Responsive images** (`<picture>`)
- **Fluid typography** (`clamp()`)
- Mobile-first workflow

### What I learned

While working on this project, I learned how to:

- Use the `<picture>` element to serve different images for desktop and mobile without loading unnecessary files.
- Apply **fluid typography** with `clamp()` to make text scale smoothly across screen sizes:
  ```css
  h1 {
    font-size: clamp(1.5rem, 1rem + 1vw, 2rem);
  }
