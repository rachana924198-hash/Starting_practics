# CSS Notes for Students
### A Complete Step-by-Step Guide from Basics to Advanced

---

## Table of Contents

1. [Introduction to CSS](#1-introduction-to-css)
2. [Ways to Add CSS to HTML](#2-ways-to-add-css-to-html)
3. [CSS Syntax](#3-css-syntax)
4. [CSS Selectors](#4-css-selectors)
5. [Colors in CSS](#5-colors-in-css)
6. [CSS Units](#6-css-units)
7. [The Box Model](#7-the-box-model)
8. [Typography (Text & Font)](#8-typography-text--font)
9. [Backgrounds](#9-backgrounds)
10. [Borders and Border-Radius](#10-borders-and-border-radius)
11. [Display Property](#11-display-property)
12. [Position Property](#12-position-property)
13. [Flexbox](#13-flexbox)
14. [CSS Grid](#14-css-grid)
15. [Pseudo-classes and Pseudo-elements](#15-pseudo-classes-and-pseudo-elements)
16. [CSS Combinators](#16-css-combinators)
17. [Opacity, Shadows and Cursors](#17-opacity-shadows-and-cursors)
18. [Transitions and Animations](#18-transitions-and-animations)
19. [Transform](#19-transform)
20. [CSS Variables (Custom Properties)](#20-css-variables-custom-properties)
21. [Specificity and the Cascade](#21-specificity-and-the-cascade)
22. [Responsive Design & Media Queries](#22-responsive-design--media-queries)
23. [Best Practices](#23-best-practices)
24. [Practice Exercise](#24-practice-exercise)
25. [Quick Reference Cheat Sheet](#25-quick-reference-cheat-sheet)

---

## 1. Introduction to CSS

**CSS** stands for **Cascading Style Sheets**. It is the language used to **style and design** HTML web pages.

- **HTML** = the structure/skeleton of a webpage (headings, paragraphs, images).
- **CSS** = the design/appearance of that structure (colors, fonts, spacing, layout).
- **Cascading** means styles can come from multiple places (browser, external file, internal, inline), and rules "cascade" down based on priority.

### Why Use CSS?
- Makes websites visually attractive.
- Separates content (HTML) from design (CSS) — easier to maintain.
- One CSS file can style hundreds of HTML pages at once.
- Enables responsive design (websites that adapt to phone, tablet, desktop).

### Analogy
> If HTML is the **skeleton** of a body, CSS is the **skin, clothes, and makeup** — it decides how everything looks.

---

## 2. Ways to Add CSS to HTML

There are **three ways** to apply CSS:

### A) Inline CSS
Written directly inside an HTML tag using the `style` attribute. Best for quick one-off tests only.

```html
<p style="color: blue; font-size: 18px;">This is a blue paragraph.</p>
```

### B) Internal CSS
Written inside a `<style>` tag in the `<head>` section. Good for single-page styling.

```html
<head>
    <style>
        p {
            color: green;
            font-size: 18px;
        }
    </style>
</head>
```

### C) External CSS (Best Practice)
Written in a **separate `.css` file** and linked using `<link>`. Best for real projects — one file can style your entire website.

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

```css
/* style.css */
p {
    color: purple;
    font-size: 18px;
}
```

> **Tip:** Always prefer **External CSS** for real projects. It keeps your HTML clean and lets you reuse the same styles across many pages.

---

## 3. CSS Syntax

Every CSS rule has the same basic structure:

```css
selector {
    property: value;
    property: value;
}
```

```css
p {
    color: red;
    font-size: 16px;
}
```

| Part | Meaning |
|---|---|
| `p` | **Selector** — which HTML element(s) to style |
| `{ }` | **Declaration block** — holds all the styles |
| `color` | **Property** — what aspect you're styling |
| `red` | **Value** — the setting for that property |
| `;` | Separates each property-value pair (**always required**) |

### Comments in CSS

```css
/* This is a comment — it will not be applied as a style */
p {
    color: blue; /* This changes text color */
}
```

---

## 4. CSS Selectors

Selectors decide **which elements** your styles apply to.

### Universal Selector
Selects **everything** on the page.

```css
* {
    margin: 0;
    padding: 0;
}
```

### Element (Tag) Selector
Selects all elements of a given tag.

```css
p {
    color: gray;
}
```

### Class Selector
Selects elements with a specific `class` attribute. Written with a **dot (.)**. Reusable on multiple elements.

```html
<p class="highlight">Important text</p>
```
```css
.highlight {
    background-color: yellow;
}
```

### ID Selector
Selects the element with a specific `id` attribute. Written with a **hash (#)**. Should be **unique** — used only once per page.

```html
<div id="header">Welcome</div>
```
```css
#header {
    background-color: navy;
    color: white;
}
```

### Group Selector
Apply the same styles to multiple selectors at once using commas.

```css
h1, h2, h3 {
    font-family: Arial, sans-serif;
    color: darkblue;
}
```

### Attribute Selector
Selects elements that have a specific attribute or attribute value.

```css
input[type="text"] {
    border: 1px solid gray;
}
```

> **Tip:** Use **classes** for styles you'll reuse on many elements, and **IDs** only for a single unique element (like a page header or footer).

---

## 5. Colors in CSS

CSS colors can be written in several formats:

| Format | Example | Notes |
|---|---|---|
| Named colors | `color: red;` | 140+ predefined names |
| HEX code | `color: #ff0000;` | Most common; 6-digit hex |
| RGB | `color: rgb(255, 0, 0);` | Red, Green, Blue (0–255 each) |
| RGBA | `color: rgba(255, 0, 0, 0.5);` | RGB + Alpha (transparency, 0–1) |
| HSL | `color: hsl(0, 100%, 50%);` | Hue, Saturation, Lightness |

```css
h1 {
    color: #333333;              /* dark gray text */
    background-color: rgba(0, 128, 0, 0.2); /* light transparent green */
}
```

> **Tip:** Use RGBA or HSL when you need **transparency** — plain HEX and named colors are always fully opaque.

---

## 6. CSS Units

Units define **sizes** — for width, height, font-size, margin, etc.

### Absolute Units
| Unit | Meaning |
|---|---|
| `px` | Pixels — fixed size, most commonly used |

### Relative Units
| Unit | Meaning |
|---|---|
| `%` | Percentage relative to the parent element |
| `em` | Relative to the **parent's** font-size |
| `rem` | Relative to the **root (`html`)** font-size — more predictable than `em` |
| `vw` | 1% of the **viewport width** (browser window width) |
| `vh` | 1% of the **viewport height** (browser window height) |

```css
h1 {
    font-size: 2rem;     /* 2 x root font-size (usually 32px) */
}
.container {
    width: 80%;          /* 80% of parent width */
}
.banner {
    height: 50vh;        /* half of the visible screen height */
}
```

> **Tip:** Use `rem` for font sizes and spacing in modern projects — it scales consistently across the whole page.

---

## 7. The Box Model

Every HTML element is treated as a **rectangular box**. The box model describes how size is calculated.

```
┌─────────────────────────────┐
│           margin             │
│  ┌─────────────────────┐    │
│  │        border         │  │
│  │  ┌─────────────────┐ │  │
│  │  │     padding      │ │  │
│  │  │  ┌───────────┐   │ │  │
│  │  │  │  content  │   │ │  │
│  │  │  └───────────┘   │ │  │
│  │  └─────────────────┘ │  │
│  └─────────────────────┘    │
└─────────────────────────────┘
```

| Part | Meaning |
|---|---|
| **Content** | The actual text/image inside the element |
| **Padding** | Space **between content and border** (inside the box) |
| **Border** | The line **around the padding** |
| **Margin** | Space **outside the border**, separating it from other elements |

```css
div {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
    margin: 15px;
}
```

### Box-sizing (Very Important!)

By default, `width`/`height` apply only to **content**, so padding and border make the box bigger than expected. Fix this with:

```css
* {
    box-sizing: border-box;
}
```

With `border-box`, padding and border are now **included inside** the specified width/height, making sizing far more predictable.

> **Tip:** Add `box-sizing: border-box;` to `*` at the start of every project — nearly all developers do this.

### Shorthand for Margin & Padding

```css
margin: 10px;                 /* all 4 sides */
margin: 10px 20px;            /* top-bottom | left-right */
margin: 10px 20px 15px 5px;   /* top | right | bottom | left (clockwise) */
```

---

## 8. Typography (Text & Font)

```css
p {
    font-family: 'Segoe UI', Arial, sans-serif;
    font-size: 16px;
    font-weight: bold;
    font-style: italic;
    line-height: 1.6;
    text-align: center;
    text-decoration: underline;
    text-transform: uppercase;
    letter-spacing: 1px;
    color: #333;
}
```

| Property | Purpose |
|---|---|
| `font-family` | Sets the typeface (always list a fallback like `sans-serif`) |
| `font-size` | Size of the text |
| `font-weight` | Boldness (`normal`, `bold`, or `100`–`900`) |
| `font-style` | `normal` or `italic` |
| `line-height` | Space between lines of text (improves readability) |
| `text-align` | `left`, `right`, `center`, `justify` |
| `text-decoration` | `underline`, `line-through`, `none` |
| `text-transform` | `uppercase`, `lowercase`, `capitalize` |
| `letter-spacing` | Space between letters |

> **Tip:** Always set a **fallback font** (e.g., `sans-serif`) in case the first font isn't available on the user's device.

---

## 9. Backgrounds

```css
div {
    background-color: lightblue;
    background-image: url('bg.jpg');
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
```

| Property | Purpose |
|---|---|
| `background-color` | Solid background color |
| `background-image` | Sets an image as the background |
| `background-repeat` | `repeat`, `no-repeat`, `repeat-x`, `repeat-y` |
| `background-position` | Where the image is placed (`center`, `top left`, etc.) |
| `background-size` | `cover` (fill the box), `contain` (fit inside box) |

**Shorthand:**
```css
div {
    background: lightblue url('bg.jpg') no-repeat center/cover;
}
```

---

## 10. Borders and Border-Radius

```css
div {
    border-width: 2px;
    border-style: solid;
    border-color: black;
    border-radius: 10px;    /* rounded corners */
}

/* Shorthand */
div {
    border: 2px solid black;
    border-radius: 50%;     /* makes a perfect circle on a square box */
}
```

| `border-style` values | Look |
|---|---|
| `solid` | ─────── |
| `dashed` | – – – – |
| `dotted` | · · · · |
| `double` | ═══════ |

> **Tip:** `border-radius: 50%;` on a square element (equal width/height) creates a perfect circle — useful for profile pictures.

---

## 11. Display Property

The `display` property controls **how an element behaves in the layout**.

| Value | Behavior |
|---|---|
| `block` | Takes the **full width** available; starts on a new line (e.g., `<div>`, `<p>`) |
| `inline` | Takes **only as much width as needed**; stays in the flow of text (e.g., `<span>`, `<a>`) |
| `inline-block` | Like `inline`, but you **can** set width/height on it |
| `none` | **Hides** the element completely (removed from layout) |
| `flex` | Turns the element into a **flex container** (see Section 13) |
| `grid` | Turns the element into a **grid container** (see Section 14) |

```css
.hidden {
    display: none;      /* completely removes the element visually */
}
.icon {
    display: inline-block;
    width: 30px;
    height: 30px;
}
```

---

## 12. Position Property

Controls **how an element is positioned** on the page.

| Value | Behavior |
|---|---|
| `static` | Default. Follows the normal document flow. |
| `relative` | Positioned relative to **its own normal position**. |
| `absolute` | Positioned relative to its **nearest positioned ancestor** (an ancestor with `position` other than `static`). |
| `fixed` | Positioned relative to the **browser window** — stays in place even when scrolling. |
| `sticky` | Acts like `relative` until a scroll point, then "sticks" like `fixed`. |

```css
.box {
    position: relative;
    top: 10px;
    left: 20px;
}

.modal {
    position: fixed;
    top: 0;
    right: 0;
}
```

**Example — a badge on the corner of a card:**

```css
.card {
    position: relative;   /* becomes the reference point */
}
.badge {
    position: absolute;
    top: -10px;
    right: -10px;
}
```

> **Tip:** `absolute` only works predictably when a **parent** has `position: relative` — otherwise it positions relative to the whole page.

---

## 13. Flexbox

**Flexbox** is a one-dimensional layout system — perfect for arranging items in a **row or column**.

### Step 1: Make the parent a flex container

```css
.container {
    display: flex;
}
```

### Container Properties

```css
.container {
    display: flex;
    flex-direction: row;        /* row | row-reverse | column | column-reverse */
    justify-content: center;    /* main-axis alignment */
    align-items: center;        /* cross-axis alignment */
    flex-wrap: wrap;            /* allow items to wrap to next line */
    gap: 15px;                  /* space between items */
}
```

| Property | Common Values | Effect |
|---|---|---|
| `flex-direction` | `row`, `column` | Direction items are laid out |
| `justify-content` | `flex-start`, `center`, `space-between`, `space-around` | Aligns items along the main axis |
| `align-items` | `flex-start`, `center`, `flex-end`, `stretch` | Aligns items along the cross axis |
| `flex-wrap` | `nowrap`, `wrap` | Whether items wrap onto new lines |
| `gap` | any length | Space between flex items |

### Child (Item) Properties

```css
.item {
    flex: 1;          /* item grows to fill available space equally */
    order: 2;         /* changes visual order without changing HTML */
}
```

**Full Example — a 3-box navbar centered and spaced:**

```html
<div class="navbar">
    <div class="logo">MySite</div>
    <div class="links">Home | About | Contact</div>
    <div class="btn">Sign Up</div>
</div>
```

```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 20px;
    background: #222;
}
```

> **Tip:** Flexbox is perfect for navbars, centering content, and equally spacing a row/column of items.

---

## 14. CSS Grid

**CSS Grid** is a two-dimensional layout system — for arranging items in **rows AND columns** together.

### Step 1: Make the parent a grid container

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;  /* 3 equal columns */
    grid-template-rows: auto auto;
    gap: 20px;
}
```

| Property | Purpose |
|---|---|
| `grid-template-columns` | Defines number & size of columns |
| `grid-template-rows` | Defines number & size of rows |
| `gap` | Space between grid cells (row and column) |
| `fr` unit | "Fraction" of available space (e.g., `1fr 2fr` = second column is twice as wide) |

**Example — a simple photo gallery layout:**

```css
.gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);  /* 3 equal columns, repeated */
    gap: 10px;
}
```

### Placing an item across multiple cells

```css
.featured {
    grid-column: span 2;   /* this item takes up 2 columns */
}
```

> **Tip:** Use **Flexbox** for simple 1D layouts (like a navbar), and **Grid** for full page layouts or 2D structures (like a photo gallery or dashboard).

---

## 15. Pseudo-classes and Pseudo-elements

### Pseudo-classes
Style an element based on its **state** or **position**. Written with a single colon `:`.

```css
a:hover {
    color: red;             /* when mouse hovers over the link */
}
button:active {
    transform: scale(0.95); /* while being clicked */
}
input:focus {
    border-color: blue;     /* when the input is selected */
}
li:first-child {
    font-weight: bold;      /* the first item in a list */
}
li:nth-child(2) {
    color: green;           /* the 2nd item specifically */
}
```

### Pseudo-elements
Style a **specific part** of an element. Written with a double colon `::`.

```css
p::first-line {
    font-weight: bold;
}
p::before {
    content: "→ ";      /* inserts content before the element */
}
::selection {
    background: yellow; /* styles text the user highlights/selects */
}
```

| Selector | Meaning |
|---|---|
| `:hover` | Mouse is over the element |
| `:active` | Element is being clicked |
| `:focus` | Element is selected/focused (e.g. input field) |
| `:first-child` / `:last-child` | First / last element among siblings |
| `:nth-child(n)` | The nth element among siblings |
| `::before` / `::after` | Insert content before/after an element |

---

## 16. CSS Combinators

Combinators define relationships **between selectors**.

```css
div p       { color: blue; }   /* Descendant: any <p> inside a <div> */
div > p     { color: red; }    /* Child: only direct <p> children of <div> */
h1 + p      { color: green; }  /* Adjacent sibling: <p> immediately after <h1> */
h1 ~ p      { color: orange; } /* General sibling: any <p> after <h1> (same parent) */
```

| Combinator | Symbol | Meaning |
|---|---|---|
| Descendant | (space) | Selects all matching descendants at any depth |
| Child | `>` | Selects only **direct** children |
| Adjacent Sibling | `+` | Selects the element **immediately after** |
| General Sibling | `~` | Selects **all** matching siblings after it |

---

## 17. Opacity, Shadows and Cursors

```css
.box {
    opacity: 0.7;                                   /* 0 = invisible, 1 = fully visible */
    box-shadow: 4px 4px 10px rgba(0,0,0,0.3);        /* x-offset y-offset blur color */
    cursor: pointer;                                 /* shows a hand icon on hover */
}

h1 {
    text-shadow: 2px 2px 4px gray;
}
```

| Property | Purpose |
|---|---|
| `opacity` | Controls transparency of the **whole element** |
| `box-shadow` | Adds a shadow around an element's box |
| `text-shadow` | Adds a shadow behind text |
| `cursor` | Changes the mouse pointer icon (`pointer`, `not-allowed`, `default`) |

---

## 18. Transitions and Animations

### Transitions
Smoothly animate a property change **over time** (e.g., on hover).

```css
button {
    background-color: blue;
    transition: background-color 0.3s ease;
}
button:hover {
    background-color: darkblue;   /* smoothly transitions instead of snapping */
}
```

`transition: property duration timing-function;`

### Animations (Keyframes)
For more complex, multi-step animations that can run automatically or repeat.

```css
@keyframes slideIn {
    from { transform: translateX(-100%); opacity: 0; }
    to   { transform: translateX(0);     opacity: 1; }
}

.box {
    animation: slideIn 1s ease-in-out;
}
```

| Property | Purpose |
|---|---|
| `animation-name` | Which `@keyframes` to use |
| `animation-duration` | How long one cycle takes |
| `animation-iteration-count` | `1`, `3`, or `infinite` |
| `animation-direction` | `normal`, `reverse`, `alternate` |

> **Tip:** Use **transitions** for simple hover/state changes, and **animations (`@keyframes`)** for more complex, multi-step, or looping effects.

---

## 19. Transform

Changes an element's shape, size, or position **without affecting the layout** of surrounding elements.

```css
.box {
    transform: translateX(20px);   /* move right by 20px */
    transform: rotate(45deg);      /* rotate 45 degrees */
    transform: scale(1.2);         /* enlarge by 20% */
    transform: skew(10deg);        /* slant the element */
}

.card:hover {
    transform: scale(1.05);        /* pop-out effect on hover */
}
```

| Function | Effect |
|---|---|
| `translate(x, y)` | Moves the element |
| `rotate(deg)` | Rotates the element |
| `scale(n)` | Resizes the element |
| `skew(deg)` | Slants/distorts the element |

---

## 20. CSS Variables (Custom Properties)

Store reusable values in one place and reference them throughout your CSS.

```css
:root {
    --main-color: #2c3e50;
    --spacing: 16px;
    --font-main: 'Segoe UI', sans-serif;
}

h1 {
    color: var(--main-color);
    margin-bottom: var(--spacing);
    font-family: var(--font-main);
}

button {
    background-color: var(--main-color);
}
```

> **Why use them?** If you need to change your theme color later, you only update it in **one place** (`:root`) instead of every single rule.

---

## 21. Specificity and the Cascade

When multiple rules target the same element, CSS decides which one "wins" using **specificity**.

### Specificity Order (lowest to highest priority)
1. Element selectors (`p`, `div`) — lowest
2. Class selectors (`.box`), attribute selectors, pseudo-classes
3. ID selectors (`#header`)
4. Inline styles (`style="..."`)
5. `!important` — overrides everything (use sparingly!)

```css
p { color: blue; }                 /* specificity: 1 */
.text { color: green; }            /* specificity: 10 */
#main { color: red; }              /* specificity: 100 */
p { color: orange !important; }    /* wins over everything above */
```

### The Cascade
If specificity is **equal**, the rule that appears **later** in the CSS file wins.

```css
p { color: blue; }
p { color: red; }   /* This wins — it comes later with equal specificity */
```

> **Tip:** Avoid `!important` where possible — it makes debugging CSS much harder. Instead, write more specific selectors.

---

## 22. Responsive Design & Media Queries

**Responsive design** means your website automatically adapts to different screen sizes (mobile, tablet, desktop).

### Media Queries

```css
/* Default styles (for all screens) */
.container {
    width: 100%;
    padding: 20px;
}

/* Applies only when screen width is 768px or less (tablets/phones) */
@media (max-width: 768px) {
    .container {
        padding: 10px;
        flex-direction: column;
    }
}

/* Applies only when screen width is 480px or less (phones) */
@media (max-width: 480px) {
    h1 {
        font-size: 20px;
    }
}
```

### Common Breakpoints
| Device | Typical max-width |
|---|---|
| Mobile phones | 480px |
| Tablets | 768px |
| Small laptops | 1024px |
| Desktops | 1200px+ |

### The Viewport Meta Tag
Always include this in your HTML `<head>` for responsive design to work correctly on mobile:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

> **Tip:** Design **mobile-first** — write your base styles for small screens, then use `min-width` media queries to add styles for larger screens.

---

## 23. Best Practices

1. **Use external CSS files** for real projects, not inline styles.
2. **Add `box-sizing: border-box;`** globally at the start of every project.
3. **Use classes over IDs** for styling (IDs are better reserved for JavaScript/unique anchors).
4. **Keep a consistent naming convention** (e.g., `.card-title`, `.btn-primary`).
5. **Use CSS variables** for colors and spacing to keep your theme consistent.
6. **Avoid `!important`** — write specific selectors instead.
7. **Use shorthand properties** (`margin`, `padding`, `background`) to keep code concise.
8. **Test responsiveness** on multiple screen sizes using media queries.
9. **Comment your code** for sections that might confuse future readers (including yourself!).
10. **Validate your CSS** using the [W3C CSS Validator](https://jigsaw.w3.org/css-validator/).

---

## 24. Practice Exercise

Try building this simple styled profile card using everything you've learned:

```html
<!DOCTYPE html>
<html>
<head>
<style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
        font-family: 'Segoe UI', sans-serif;
        background: #f0f2f5;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
    }

    .card {
        background: white;
        width: 280px;
        border-radius: 12px;
        box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        text-align: center;
        padding: 25px;
        transition: transform 0.3s ease;
    }

    .card:hover {
        transform: translateY(-5px);
    }

    .card img {
        width: 90px;
        height: 90px;
        border-radius: 50%;
        object-fit: cover;
        margin-bottom: 15px;
    }

    .card h2 {
        color: #2c3e50;
        margin-bottom: 5px;
    }

    .card p {
        color: gray;
        font-size: 14px;
        margin-bottom: 15px;
    }

    .card button {
        background: #2c3e50;
        color: white;
        border: none;
        padding: 10px 20px;
        border-radius: 6px;
        cursor: pointer;
        transition: background 0.3s ease;
    }

    .card button:hover {
        background: #1a252f;
    }
</style>
</head>
<body>

    <div class="card">
        <img src="profile.jpg" alt="Profile Picture">
        <h2>Ravi Kumar</h2>
        <p>Web Development Student</p>
        <button>Follow</button>
    </div>

</body>
</html>
```

**Challenge:** Add a Flexbox-based navbar above the card, and use CSS variables for the color theme.

---

## 25. Quick Reference Cheat Sheet

| Category | Properties |
|---|---|
| Text | `color`, `font-family`, `font-size`, `font-weight`, `text-align`, `line-height` |
| Box Model | `width`, `height`, `padding`, `border`, `margin`, `box-sizing` |
| Background | `background-color`, `background-image`, `background-size` |
| Layout | `display`, `position`, `float`, `z-index` |
| Flexbox | `display: flex`, `justify-content`, `align-items`, `flex-direction`, `gap` |
| Grid | `display: grid`, `grid-template-columns`, `grid-template-rows`, `gap` |
| Effects | `opacity`, `box-shadow`, `text-shadow`, `transform`, `transition`, `animation` |
| Responsive | `@media`, `max-width`, `min-width`, viewport units (`vw`, `vh`) |
| Selectors | `.class`, `#id`, `element`, `:hover`, `::before`, `>`, `+`, `~` |

---

*End of Notes — The best way to learn CSS is to keep experimenting: change one property at a time and see what happens in the browser!*
