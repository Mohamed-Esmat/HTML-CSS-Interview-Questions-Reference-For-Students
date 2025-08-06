# Frontend HTML & CSS Interview Questions (Beginner to Intermediate)

This document contains a **comprehensive and deeply explained collection of frontend interview questions** designed for junior developers and students who have completed foundational HTML and CSS, including **Flexbox**, **Responsive Design**, **Semantic Elements**, and **Animations**.

As a mentor, you can use this as:

* A revision and self-evaluation tool
* A quiz or oral interview reference
* A checklist before moving to JavaScript or frameworks

---

## ✨ Table of Contents

1. [HTML Basics](#1-html-basics)
2. [HTML Structure & Elements](#2-html-structure--elements)
3. [CSS Fundamentals](#3-css-fundamentals)
4. [Display & Layout](#4-display--layout)
5. [Flexbox](#5-flexbox)
6. [Responsive Design & Media Queries](#6-responsive-design--media-queries)
7. [CSS Units & Sizing](#7-css-units--sizing)
8. [Semantic HTML Tags](#8-semantic-html-tags)
9. [CSS Selectors](#9-css-selectors)
10. [Transitions & Animations](#10-transitions--animations)
11. [Bonus Expert Knowledge](#11-bonus-expert-knowledge)

---

## 1. HTML Basics

### ❓ What is `<!DOCTYPE html>`?

Declares HTML5. It tells the browser to render the page in **standards mode** for consistent behavior.

---

### ❓ Difference between `<div>` and `<span>`?

* `<div>`: block-level (new line, full width)
* `<span>`: inline (flows with text)

---

### ❓ What is semantic HTML?

Tags that **describe content meaning** like `<article>`, `<header>`, `<footer>`. Improves accessibility, SEO, and maintainability.

---

### ❓ `<strong>` vs `<b>`, `<em>` vs `<i>`?

* `<strong>` and `<em>`: convey **meaning and importance**
* `<b>` and `<i>`: visual styling only

---

## 2. HTML Structure & Elements

### ❓ Basic HTML document structure?

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Title</title>
  </head>
  <body>
    <!-- Content -->
  </body>
</html>
```

---

### ❓ How do HTML forms work?

Wrap inputs in a `<form>` with `action` and `method`. Example:

```html
<form action="/submit" method="POST">
  <input type="text" name="username">
</form>
```

---

### ❓ What are self-closing tags?

Tags that do not need a closing tag. Example: `<img>`, `<br>`, `<input>`

---

## 3. CSS Fundamentals

### ❓ Ways to apply CSS?

* Inline: `style="color: red"`
* Internal: `<style> h1 { color: red; } </style>`
* External: `<link rel="stylesheet" href="styles.css">`

---

### ❓ `class` vs `id`?

* `class`: reusable, prefixed with `.`
* `id`: unique, prefixed with `#`, higher specificity

---

### ❓ Explain the Box Model.

Each element consists of:

* Content
* Padding
* Border
* Margin

---

### ❓ CSS Positioning: `relative`, `absolute`, `fixed`?

* `relative`: offset from its normal position
* `absolute`: positioned relative to the nearest positioned ancestor
* `fixed`: fixed to the viewport

---

### ❓ Pseudo-classes? (`:hover`, `:focus`, etc.)

Used to style an element based on state.

```css
a:hover { color: red; }
input:focus { border: 1px solid blue; }
```

---

## 4. Display & Layout

### ❓ Difference between `block`, `inline`, `inline-block`?

* `block`: full width, new line
* `inline`: no line break, no width/height
* `inline-block`: inline but allows dimensions

---

### ❓ `display: none` vs `visibility: hidden`?

* `none`: removes from flow
* `hidden`: hidden but occupies space

---

### ❓ What is float in CSS?

`float` is used to place elements to the left or right of their container, allowing text to wrap around. Example:

```css
img {
  float: right;
  margin-left: 1rem;
}
```

Floated elements are removed from normal document flow, so their parent may collapse in height unless cleared.

---

## 5. Flexbox

### ❓ What is Flexbox used for?

Modern layout system for aligning items, distributing space, and making responsive UIs.

---

### ❓ Flex container setup?

```css
.container {
  display: flex;
}
```

---

### ❓ `justify-content` values?

* `flex-start`, `flex-end`, `center`
* `space-between`, `space-around`, `space-evenly`

---

### ❓ `align-items`?

Controls vertical alignment: `stretch`, `center`, `flex-start`, etc.

---

### ❓ `align-items` vs `align-self`?

* `align-items`: applies to all items
* `align-self`: applies to one item

---

### ❓ `flex: 1` shorthand?

```css
flex: 1; /* grow: 1, shrink: 1, basis: 0 */
```

---

### ❓ `flex-wrap`?

Controls whether items wrap or stay on one line.

---

### ❓ `flex-direction` values?

* `row`, `row-reverse`, `column`, `column-reverse`

---

## 6. Responsive Design & Media Queries

### ❓ What is responsive design?

A technique to adapt UI to different screen sizes using media queries, flexible layouts, and units.

---

### ❓ Media query syntax?

```css
@media (max-width: 768px) {
  .box { flex-direction: column; }
}
```

---

### ❓ `min-width` vs `max-width`?

* `min-width`: applies from that width and up (mobile-first)
* `max-width`: applies up to that width

---

## 7. CSS Units & Sizing

### ❓ CSS units explained:

* `px`: fixed
* `em`: relative to parent
* `rem`: relative to root
* `%`: relative to parent
* `vw/vh`: viewport width/height

---

## 8. Semantic HTML Tags

### ❓ `<section>` vs `<article>` vs `<div>`?

* `<section>`: thematic grouping
* `<article>`: self-contained content like blog post or news article. It is meant to be reusable and shareable.
* `<div>`: generic container

---

### ❓ `<picture>` tag usage?

Used for responsive images with different resolutions or formats.

```html
<picture>
  <source srcset="large.webp" type="image/webp" media="(min-width: 768px)">
  <img src="fallback.jpg" alt="Responsive image">
</picture>
```

The browser picks the best matching `<source>` based on device characteristics.

---

### ❓ `<main>`, `<aside>`, `<nav>`?

* `<main>`: main content
* `<aside>`: side content
* `<nav>`: navigation links

---

## 9. CSS Selectors

### ❓ Attribute selectors?

```css
input[type="text"] {
  border: 1px solid #000;
}
```

---

### ❓ Descendant vs child selectors?

* `div p`: all `<p>` inside `<div>`
* `div > p`: direct children only

---

### ❓ `:nth-child()` vs `:nth-of-type()`?

* `:nth-child(2)`: second child
* `:nth-of-type(2)`: second of that tag

---

### ❓ Universal and grouping selectors?

* `* {}`: all elements
* `h1, h2 {}`: group multiple tags

---

### ❓ What is specificity in CSS?

Specificity determines which CSS rule is applied when multiple rules match the same element. Calculated based on:

* Inline styles: `1000`
* ID selectors: `0100`
* Classes, attributes, pseudo-classes: `0010`
* Elements and pseudo-elements: `0001`

Example:

```css
/* Less specific */
p { color: black; }
/* More specific */
div p.special { color: red; }
```

---

### ❓ What is the `!important` declaration?

Overrides all other declarations regardless of specificity. It should be used sparingly as it makes debugging harder.

---

## 10. Transitions & Animations

### ❓ Transition vs animation?

* **Transition**: on state change (hover/focus)
* **Animation**: defined keyframes, auto-run

---

### ❓ Example: Smooth hover transition?

```css
button {
  background: blue;
  transition: background 0.3s ease;
}
button:hover {
  background: green;
}
```

---

### ❓ Keyframes example?

```css
@keyframes slideIn {
  from { transform: translateX(-100%); }
  to { transform: translateX(0); }
}
.box {
  animation: slideIn 1s ease-in-out forwards;
}
```

---

## 11. Bonus Expert Knowledge

### ❓ Mobile-first design?

Start from small screens with `min-width` media queries. Ensures performance and accessibility.

---

### ❓ `display: none` vs `visibility: hidden` vs `opacity: 0`?

* `none`: not rendered
* `hidden`: invisible but occupies space
* `opacity: 0`: transparent but still interactive

---

### ❓ Maintain aspect ratio responsively?

```css
.box {
  width: 100%;
  aspect-ratio: 16 / 9;
}
```

---

> End of Document — Maintained by Mohamed Esmat, Frontend Mentor & Engineer
