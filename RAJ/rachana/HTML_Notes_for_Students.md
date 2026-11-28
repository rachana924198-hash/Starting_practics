# HTML Notes for Students
### A Complete Step-by-Step Guide from Basics to Advanced

---

## Table of Contents

1. [Introduction to HTML](#1-introduction-to-html)
2. [Basic Structure of an HTML Document](#2-basic-structure-of-an-html-document)
3. [HTML Tags, Elements and Attributes](#3-html-tags-elements-and-attributes)
4. [Headings and Paragraphs](#4-headings-and-paragraphs)
5. [Text Formatting Tags](#5-text-formatting-tags)
6. [Comments in HTML](#6-comments-in-html)
7. [Links (Anchor Tag)](#7-links-anchor-tag)
8. [Images](#8-images)
9. [Lists](#9-lists)
10. [Tables](#10-tables)
11. [Div and Span](#11-div-and-span)
12. [Forms and Input Elements](#12-forms-and-input-elements)
13. [Semantic HTML5 Elements](#13-semantic-html5-elements)
14. [Multimedia: Audio and Video](#14-multimedia-audio-and-video)
15. [Iframes](#15-iframes)
16. [Meta Tags and SEO Basics](#16-meta-tags-and-seo-basics)
17. [HTML Entities](#17-html-entities)
18. [Best Practices](#18-best-practices)
19. [Practice Exercise](#19-practice-exercise)
20. [Quick Reference Cheat Sheet](#20-quick-reference-cheat-sheet)

---

## 1. Introduction to HTML

**HTML** stands for **HyperText Markup Language**. It is the standard language used to create web pages.

- **HyperText** means text that contains links to other pages.
- **Markup Language** means it uses "tags" to structure and describe content — it is not a programming language (there is no logic, loops, or calculations in plain HTML).

### What HTML Does
- Defines the **structure** of a webpage (headings, paragraphs, images, links, etc.)
- Works together with **CSS** (for styling/design) and **JavaScript** (for behavior/interactivity).

### Where Do You Write HTML?
You can write HTML in any text editor:
- Notepad / Notepad++
- VS Code (recommended)
- Sublime Text

Save the file with a **`.html`** extension (e.g., `index.html`) and open it in any web browser (Chrome, Firefox, Edge) to view the result.

---

## 2. Basic Structure of an HTML Document

Every HTML page follows a basic skeleton. Let's understand it step by step.

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Web Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is my first paragraph.</p>
</body>
</html>
```

### Explanation of Each Line

| Tag | Purpose |
|---|---|
| `<!DOCTYPE html>` | Tells the browser this is an HTML5 document. Always the first line. |
| `<html>...</html>` | The root element — wraps all content on the page. |
| `<head>...</head>` | Contains meta information (title, links to CSS, character set) — **not visible** on the page. |
| `<title>...</title>` | Sets the text shown on the browser tab. |
| `<body>...</body>` | Contains everything **visible** to the user — text, images, links, etc. |

> **Step-by-step tip:** Always start a new HTML file with this skeleton, then add content inside `<body>`.

---

## 3. HTML Tags, Elements and Attributes

### Tags
Tags are keywords surrounded by angle brackets, e.g., `<p>`. Most tags come in **pairs**:
- **Opening tag:** `<p>`
- **Closing tag:** `</p>` (notice the forward slash `/`)

```html
<p>This is a paragraph.</p>
```

Some tags are **self-closing** (no separate closing tag needed) because they don't wrap content:

```html
<br>
<img src="photo.jpg">
<hr>
```

### Elements
An **element** = opening tag + content + closing tag.

```
<h1>This is an element</h1>
 ^tag        ^content     ^closing tag
```

### Attributes
Attributes give **extra information** about an element. They are written inside the opening tag as `name="value"` pairs.

```html
<a href="https://www.google.com" target="_blank">Visit Google</a>
```

- `href` — attribute name (destination link)
- `"https://www.google.com"` — attribute value
- `target="_blank"` — opens the link in a new tab

**Common attributes:** `id`, `class`, `style`, `title`, `src`, `href`, `alt`

---

## 4. Headings and Paragraphs

### Headings
HTML has 6 levels of headings, `<h1>` (largest/most important) to `<h6>` (smallest).

```html
<h1>Heading Level 1</h1>
<h2>Heading Level 2</h2>
<h3>Heading Level 3</h3>
<h4>Heading Level 4</h4>
<h5>Heading Level 5</h5>
<h6>Heading Level 6</h6>
```

> **Rule of thumb:** Use only **one `<h1>`** per page (usually the main title), then use `<h2>`, `<h3>`... for subsections in order.

### Paragraphs

```html
<p>HTML is easy to learn. Anyone can create a simple web page in a few minutes.</p>
```

### Line Break and Horizontal Rule

```html
<p>Roses are red <br> Violets are blue</p>
<hr>
```
- `<br>` — inserts a single line break.
- `<hr>` — draws a horizontal line (used to separate content).

---

## 5. Text Formatting Tags

| Tag | Effect | Example |
|---|---|---|
| `<b>` | **Bold** text (visual only) | `<b>Bold</b>` |
| `<strong>` | **Bold** + tells the browser it's important | `<strong>Important</strong>` |
| `<i>` | *Italic* text (visual only) | `<i>Italic</i>` |
| `<em>` | *Italic* + emphasis (semantic meaning) | `<em>Emphasized</em>` |
| `<u>` | <u>Underline</u> | `<u>Underlined</u>` |
| `<mark>` | Highlighted text | `<mark>Highlighted</mark>` |
| `<small>` | Smaller text | `<small>Fine print</small>` |
| `<del>` | ~~Strikethrough~~ (deleted text) | `<del>Old price</del>` |
| `<sub>` | Subscript | `H<sub>2</sub>O` |
| `<sup>` | Superscript | `x<sup>2</sup>` |

**Example combining several tags:**

```html
<p>
  This product is <strong>on sale</strong>! 
  The old price was <del>$50</del>, now only <mark>$35</mark>.
  Formula: H<sub>2</sub>O and E = mc<sup>2</sup>
</p>
```

> **Tip:** Prefer `<strong>` over `<b>` and `<em>` over `<i>` in modern HTML — they carry meaning, not just style.

---

## 6. Comments in HTML

Comments are notes in the code that are **not displayed** in the browser. Useful for explaining code or temporarily disabling a section.

```html
<!-- This is a comment. It won't show on the webpage. -->
<p>This text will show.</p>
<!-- <p>This paragraph is commented out and hidden.</p> -->
```

---

## 7. Links (Anchor Tag)

The `<a>` (anchor) tag is used to create hyperlinks.

```html
<!-- Link to another website -->
<a href="https://www.wikipedia.org">Visit Wikipedia</a>

<!-- Link that opens in a new browser tab -->
<a href="https://www.wikipedia.org" target="_blank">Open in new tab</a>

<!-- Link to another page in the same website -->
<a href="about.html">About Us</a>

<!-- Link to an email address -->
<a href="mailto:someone@example.com">Send Email</a>

<!-- Link to a phone number -->
<a href="tel:+911234567890">Call Us</a>

<!-- Link to a section within the same page -->
<a href="#section2">Jump to Section 2</a>
...
<h2 id="section2">Section 2</h2>
```

### Key Points
- `href` = "hypertext reference" — the destination URL.
- Use `target="_blank"` carefully; combine with `rel="noopener noreferrer"` for security in real projects.

---

## 8. Images

The `<img>` tag embeds an image. It is a **self-closing** tag and **requires** the `src` attribute.

```html
<img src="cat.jpg" alt="A cute cat" width="300" height="200">
```

| Attribute | Purpose |
|---|---|
| `src` | Path or URL of the image file (**required**) |
| `alt` | Alternate text shown if the image fails to load; also used by screen readers (**required for accessibility**) |
| `width` / `height` | Sets image dimensions (in pixels) |

**Using an image as a link:**

```html
<a href="https://www.example.com">
    <img src="logo.png" alt="Company Logo" width="150">
</a>
```

> **Tip:** Use relative paths (`images/cat.jpg`) when the image is stored in your own project folder, and full URLs when linking to an image hosted elsewhere.

---

## 9. Lists

### Unordered List (bullets)

```html
<ul>
    <li>Tea</li>
    <li>Coffee</li>
    <li>Juice</li>
</ul>
```

### Ordered List (numbered)

```html
<ol>
    <li>Wake up</li>
    <li>Brush your teeth</li>
    <li>Eat breakfast</li>
</ol>
```

You can change the numbering style using the `type` attribute: `type="1"`, `type="A"`, `type="a"`, `type="I"`, `type="i"`.

```html
<ol type="A">
    <li>Apple</li>
    <li>Banana</li>
</ol>
```

### Nested List

```html
<ul>
    <li>Fruits
        <ul>
            <li>Apple</li>
            <li>Banana</li>
        </ul>
    </li>
    <li>Vegetables</li>
</ul>
```

### Description List

```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
</dl>
```

---

## 10. Tables

Tables display data in rows and columns.

```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>City</th>
    </tr>
    <tr>
        <td>Ravi</td>
        <td>21</td>
        <td>Patna</td>
    </tr>
    <tr>
        <td>Anjali</td>
        <td>22</td>
        <td>Delhi</td>
    </tr>
</table>
```

### Table Tag Reference

| Tag | Purpose |
|---|---|
| `<table>` | Wraps the whole table |
| `<tr>` | Table row |
| `<th>` | Table header cell (bold, centered by default) |
| `<td>` | Table data cell |

### Merging Cells

```html
<table border="1">
    <tr>
        <th colspan="2">Student Info</th>
    </tr>
    <tr>
        <td>Name</td>
        <td>Ravi</td>
    </tr>
    <tr>
        <td rowspan="2">Subjects</td>
        <td>Math</td>
    </tr>
    <tr>
        <td>Science</td>
    </tr>
</table>
```
- `colspan` — merges cells **across columns**.
- `rowspan` — merges cells **across rows**.
