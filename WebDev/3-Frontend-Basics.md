# Frontend Basics

---

## The DOM — Document Object Model

When the browser loads your HTML file, it doesn't just display text — it builds a **tree of objects in memory**, one object per HTML element. That tree is called the **DOM**.

```
HTML File                         DOM Tree (in memory)
─────────────                     ──────────────────────
<html>                            document
  <body>                            └── <html>
    <h1>Hello</h1>                        └── <body>
    <p>World</p>                                ├── <h1> "Hello"
  </body>                                       └── <p>  "World"
</html>
```

JavaScript can read and change this tree — add elements, remove them, change their text, change their style. That's how static HTML becomes a dynamic website.

---

## Selecting Elements

Before you can change something, you need to grab it.

### `document`

`document` is the root object — the entry point to the entire DOM. All other methods live on it.

```js
console.log(document.title);   // the page title
console.log(document.body);    // the <body> element
```

### `querySelector`

Selects **the first** element that matches a CSS selector.

```js
// HTML: <h1 class="title">Hello</h1>

document.querySelector("h1")          // grabs by tag name
document.querySelector(".title")      // grabs by class (use dot like CSS)
document.querySelector("#main-btn")   // grabs by ID (use # like CSS)
```

### `querySelectorAll`

Selects **all** matching elements — returns a list (NodeList), not just one.

```js
// HTML: <p>One</p> <p>Two</p> <p>Three</p>

const paras = document.querySelectorAll("p");
// paras is like an array: [<p>, <p>, <p>]

paras.forEach(p => console.log(p.textContent));
// One
// Two
// Three
```

### `getElementById`

Grabs a single element by its `id` attribute — faster than querySelector for IDs.

```js
// HTML: <button id="submit-btn">Submit</button>

const btn = document.getElementById("submit-btn");
// note: no # here — just the id string
```

### `getElementsByClassName`

Returns a live collection of all elements with that class.

```js
// HTML: <div class="card">...</div> <div class="card">...</div>

const cards = document.getElementsByClassName("card");
// cards[0], cards[1], etc.
```

> **Rule of thumb:** Prefer `querySelector` / `querySelectorAll` for everything — they're more flexible and consistent. Use `getElementById` when you need speed on a known ID.

---

## Changing Elements

Once you've selected an element, you can change it.

### `innerHTML`

Gets or sets the **HTML content** inside an element.

```js
// HTML: <div id="box"><p>Old text</p></div>

const box = document.getElementById("box");

console.log(box.innerHTML);    // "<p>Old text</p>"
box.innerHTML = "<h2>New!</h2>";   // replaces the content entirely
```

> Warning: Setting `innerHTML` with user-provided content can be a security risk (XSS). For plain text, use `textContent` instead.

```js
box.textContent = "Safe plain text";  // safer, treats everything as text
```

### `setAttribute`

Sets an attribute on an element (like `src`, `href`, `class`, `disabled`).

```js
// HTML: <img id="photo" src="old.jpg">

const img = document.getElementById("photo");
img.setAttribute("src", "new.jpg");   // changes the image source

// HTML: <a id="link">Click</a>
const link = document.getElementById("link");
link.setAttribute("href", "https://google.com");
link.setAttribute("class", "active");
```

---

## Creating & Removing Elements

### `createElement` + `appendChild`

```js
// creates a new <p> element (not in the DOM yet)
const newPara = document.createElement("p");
newPara.textContent = "I was added by JavaScript!";

// now attach it to the DOM
const container = document.getElementById("container");
container.appendChild(newPara);
// the <p> now appears on the page, at the end of #container
```

### `removeChild` + `parentNode`

To remove an element, you call `removeChild` on its **parent**.

```js
// HTML: <ul id="list"><li id="item1">First</li></ul>

const item = document.getElementById("item1");
item.parentNode.removeChild(item);
// item1 is now gone from the page
```

`parentNode` is just a reference to the element's parent — it lets you "go up" one level in the tree.

### Full Example — Dynamic List

```js
// Add an item to a list when button is clicked

const btn = document.querySelector("#add-btn");
const list = document.querySelector("#my-list");

btn.addEventListener("click", function() {
  const li = document.createElement("li");
  li.textContent = "New Item";
  list.appendChild(li);
});
```

---

## State-Driven Frontend

As websites got more complex, developers noticed a pattern: the UI is always just a reflection of some **data**. Change the data → change the UI.

This idea has two parts:

| Concept | What it means |
|---------|---------------|
| **State** | The dynamic data — things that change (user input, fetched data, toggles, counters) |
| **Component** | A reusable UI block that describes how state should *look* on screen |

```
State (data)  +  Component (template)  =  UI on screen

{ count: 3 }  +  <Counter />  =  "Count: 3" rendered in the DOM
```

When state changes, the UI re-renders automatically. You don't manually touch the DOM — you just update state and let the framework handle the rest.

**This is exactly why React was created.**

---

## React — State + Components in Practice

React is a JavaScript library built around this mental model. You write components (functions that return UI), and React handles rendering and re-rendering when data changes.

### A Basic React Component

```jsx
function Greeting() {
  return <h1>Hello, Anurag!</h1>;
}
```

This is just a JavaScript function that returns HTML-like syntax (called **JSX**). React turns it into real DOM elements.

---

## useState — Reactive Data

`useState` is a **hook** — a special function React gives you to add state inside a component.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);  // initial value is 0

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

**Breaking it down:**
- `count` — the current value (read it to display)
- `setCount` — the function to change it (never modify `count` directly)
- `useState(0)` — starts at 0

Every time `setCount` is called, React re-runs the component and updates only what changed in the DOM. This is called **re-rendering**.

```
User clicks button
  → setCount(count + 1) is called
    → React re-renders the component
      → DOM updates to show new count
```

---

## useEffect — Side Effects

Some things don't fit inside the render: fetching data, setting up timers, subscribing to events. These are **side effects**.

`useEffect` runs code *after* the component renders.

```jsx
import { useState, useEffect } from "react";

function UserProfile() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    fetch("https://api.example.com/user/1")
      .then(res => res.json())
      .then(data => setUser(data));
  }, []);  // the [] means "run this only once, when the component first loads"

  if (!user) return <p>Loading...</p>;
  return <h1>{user.name}</h1>;
}
```

### The Dependency Array

The second argument to `useEffect` controls *when* it runs:

```js
useEffect(() => { ... });           // runs after every render
useEffect(() => { ... }, []);       // runs once — on first render only
useEffect(() => { ... }, [userId]); // runs whenever userId changes
```

Think of it as: "re-run this effect whenever these values change."

---

## Other Common Hooks

### `useRef` — a value that doesn't cause re-renders

```jsx
const inputRef = useRef(null);

// attach to a DOM element
<input ref={inputRef} />

// now you can access the real DOM element directly
inputRef.current.focus();
```

Useful when you need to read a DOM element (like focusing an input) without going through state.

### `useContext` — share data without passing props down

When you need the same data (e.g. logged-in user, theme) across many components, `useContext` lets you share it without threading props through every level.

```jsx
const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Page />
    </ThemeContext.Provider>
  );
}

function Page() {
  const theme = useContext(ThemeContext);
  return <p>Theme is: {theme}</p>;  // "dark" — without any prop passing
}
```

---

## The Full Picture

```
React App
│
├── State (useState)          — holds the data that can change
│
├── Components                — functions that say "given this state, show this UI"
│   ├── App
│   ├── Header
│   ├── ProductList
│   └── Footer
│
├── Effects (useEffect)       — run after render: fetch data, set up listeners
│
└── Context (useContext)      — share state globally without prop drilling
```

**Core rule:** Never modify the DOM directly in React. Always go through state — update state → React updates the DOM.

---
