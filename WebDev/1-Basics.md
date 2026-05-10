# Web Development Basics

## HTML — Structure of a Website

HTML is the skeleton/building block of a website. It defines *what* content exists on the page.

- Uses **tags** to organize content: `<div>`, `<span>`, `<p>`, `<h1>`, etc.
- `<head>` — contains metadata (title, links to CSS/JS, SEO info)
- `<body>` — contains everything visible on the page

---

## CSS — Styling/Design of a Website

CSS controls *how* the page looks: colors, fonts, layout, spacing.

**3 ways to add CSS:**
1. **Inline** — directly on the element: `<p style="color: red;">`
2. **Internal** — inside a `<style>` tag in `<head>`
3. **External** — a separate `.css` file linked via `<link>`

---

## Flexbox — Layout System

Flexbox is a CSS layout model that lets you arrange items inside a container easily — in a row or column — with full control over spacing, alignment, and order.

### The Core Idea

You make a parent element a **flex container**, and all its direct children become **flex items**.

```css
.container {
  display: flex;
}
```

That's it — the children now line up in a row automatically.

### Key Properties on the Container

| Property | What it does |
|---|---|
| `flex-direction` | `row` (default, left→right) or `column` (top→bottom) |
| `justify-content` | Aligns items along the **main axis** (horizontal in row) |
| `align-items` | Aligns items along the **cross axis** (vertical in row) |
| `flex-wrap` | `wrap` allows items to jump to next line if they don't fit |
| `gap` | Space between items |

### Common `justify-content` values

```
flex-start   → [ A  B  C          ]
center       → [     A  B  C      ]
flex-end     → [          A  B  C ]
space-between→ [ A       B       C]
space-around →  [  A    B    C   ]
```

### Quick Mental Model

Think of flexbox like a **shelf**:
- `flex-direction` = is the shelf horizontal or vertical?
- `justify-content` = how are items spread along the shelf?
- `align-items` = are items sitting at the top, middle, or bottom of the shelf?

### Example

```css
.navbar {
  display: flex;
  flex-direction: row;
  justify-content: space-between; /* logo on left, links on right */
  align-items: center;            /* vertically centered */
}
```

---

