# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ).

## Table of contents

- [Overview](#overview)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<ul>`, `<li>`)
- CSS custom properties (`:root`)
- Flexbox
- Mobile-first workflow

### What I learned

In this challenge, I focused on understanding *why* specific HTML tags and CSS properties are chosen rather than just copying code.

Specifically, I learned how to:
- Group navigation links semantically using `<ul>`, `<li>`, and `<a>` instead of `<button>`.
- Turn inline `<a>` elements into full-width, non-overflowing buttons using `display: block;`.
- Add interactive `:hover` and `:focus-visible` states for better keyboard and mouse accessibility.

```css
.card__link {
  display: block;
  padding: 0.75rem;
  background-color: var(--color-grey-700);
  color: var(--color-white);
  border-radius: 0.5rem;
  transition: background-color 0.2s ease, color 0.2s ease;
}