# JavaScript — In Depth

---

## What is JavaScript?

JavaScript is an **interpreted language** — meaning the code runs line by line directly, without a separate compile step (unlike C++ or Java where you compile first, then run).

Similar to Python in that sense — you write it, it runs immediately.

---

## Dynamically Typed

In a **statically typed** language (like Java or C++), you must declare the type of a variable upfront and it can never change:

```java
// Java — you must say "this is an int"
int age = 25;
age = "hello"; // ERROR — can't do this
```

In a **dynamically typed** language (like JS or Python), the variable just holds whatever you give it — the type is figured out at runtime:

```js
// JavaScript — no type declaration needed
let age = 25;       // age is a number
age = "hello";      // now age is a string — totally fine
age = true;         // now it's a boolean — still fine
```

**Why does this matter?**
- Faster to write, more flexible
- But easier to introduce bugs because you can accidentally mix types
- JS won't warn you — it'll just do something unexpected (e.g. `"5" + 3 = "53"` not `8`)

---

## Single Threaded — But Not Blocking

JavaScript runs on **one thread** — meaning it can only do one thing at a time. There's no true parallelism like other languages.

But here's the thing — if JS is single threaded, how does a website:
- Fetch data from a server
- Run a timer
- Handle a button click
- ...all at the same time without freezing?

### The Event Loop + Web APIs

The answer is that the browser gives JS access to **Web APIs** — these run *outside* the JS thread, handled by the browser itself (written in C++).

Here's what happens step by step:

```
Your JS Code
    │
    ├── setTimeout(fn, 2000)  ──→  handed off to Browser Timer API
    │                               (browser counts 2 seconds separately)
    │
    ├── fetch(url)            ──→  handed off to Browser Network API
    │                               (browser makes HTTP request separately)
    │
    └── keeps running...
```

When the browser finishes (timer done, data fetched), it puts the **callback function** into a **queue**. The **Event Loop** constantly checks: "Is the main JS thread free? Is there something in the queue?" — if yes, it picks up the callback and runs it.

**Visual:**

```
┌─────────────────────┐       ┌─────────────────┐
│   Call Stack (JS)   │       │   Web APIs      │
│                     │       │  (browser does  │
│   main code runs    │──────▶│  the heavy work)│
│                     │       │                 │
└─────────────────────┘       └────────┬────────┘
         ▲                             │ done!
         │                             ▼
         │                    ┌─────────────────┐
         └────────────────────│  Callback Queue │
           Event Loop picks   │  [fn, fn, fn]   │
           up when stack empty└─────────────────┘
```

**Key insight:** JS itself never waits. It hands off slow work (network, timers, file reads) to the browser, continues doing other things, and picks up the result later via callbacks.

---

## Asynchronous JS — Callbacks, Promises, Async/Await

Because of the above, JS has three ways to handle "do this later" code:

### 1. Callbacks (old way)
```js
setTimeout(function() {
  console.log("runs after 2 seconds");
}, 2000);

console.log("this runs first");
```
Output:
```
this runs first
runs after 2 seconds
```

Problem: when you nest many callbacks it becomes "callback hell" — deeply nested, hard to read.

### 2. Promises (cleaner)
```js
fetch("https://api.example.com/data")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.log("Error:", error));
```
A Promise is an object that says: "I'll give you a value — eventually. Either it resolves (success) or rejects (failure)."

### 3. Async/Await (modern, cleanest)
```js
async function getData() {
  try {
    const response = await fetch("https://api.example.com/data");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.log("Error:", error);
  }
}
```
`await` pauses *that function* until the promise resolves — but does NOT block the main thread. Everything else keeps running. This is just cleaner syntax on top of Promises.

---

## Memory Management — Garbage Collection

In languages like C, you manually allocate and free memory. Forget to free it → memory leak.

JavaScript handles this **automatically** via a **Garbage Collector (GC)**.

### How it works — Mark and Sweep

The GC periodically scans all objects in memory and asks: "Can this object be reached from the program?" 

- If **yes** → keep it (it's still "in use")
- If **no** → delete it, free the memory

```js
function doSomething() {
  let user = { name: "Anurag" };  // object created in memory
  // ... use user
}  // function ends — user is no longer reachable
   // GC will clean it up automatically
```

**What causes memory leaks in JS even with GC?**
When you accidentally keep a reference alive longer than needed:

```js
// global variable — never gets cleaned up
window.bigData = fetchHugeDataset();

// event listeners not removed
button.addEventListener("click", heavyFunction);
// if button is removed from DOM but listener not removed → leak
```

---

## Variables — var vs let vs const

```js
var x = 1;    // old way — avoid it. Function scoped, gets "hoisted" (confusing behavior)
let y = 2;    // modern — block scoped, can be reassigned
const z = 3;  // block scoped, cannot be reassigned (use this by default)
```

**Rule:** Always use `const`. Use `let` only when you know the value will change. Never use `var`.

---

## Data Types

```js
// Primitives
let name = "Anurag";     // String
let age  = 25;           // Number (JS has only one number type — no int/float split)
let active = true;       // Boolean
let nothing = null;      // Null — intentional empty value
let undef = undefined;   // Undefined — variable declared but not assigned
let id = Symbol();       // Symbol — unique identifier (advanced)

// Objects
let person = { name: "Anurag", age: 25 };  // Object
let nums   = [1, 2, 3, 4];                 // Array (also an object under the hood)
```

---

## Common Built-in Methods

### String Methods

```js
let str = "Hello World";

str.toLowerCase()        // "hello world"
str.toUpperCase()        // "HELLO WORLD"
str.split(" ")           // ["Hello", "World"]  — splits string into array by separator
str.includes("World")    // true
str.trim()               // removes whitespace from both ends: "  hi  " → "hi"
str.replace("Hello", "Hey")  // "Hey World"
```

**`split` — string → array**
```js
"a,b,c".split(",")      // ["a", "b", "c"]
"hello".split("")        // ["h", "e", "l", "l", "o"]
```

---

### Array Methods

**`join` — array → string** (opposite of split)
```js
["a", "b", "c"].join(",")   // "a,b,c"
["Hello", "World"].join(" ") // "Hello World"
```

**`sort` — sorts in place**
```js
[3, 1, 2].sort()             // [1, 2, 3]  — works for strings by default
[10, 9, 2].sort((a, b) => a - b)  // [2, 9, 10]  — for numbers, always pass a comparator
["banana", "apple", "cherry"].sort()  // ["apple", "banana", "cherry"]
```

> Warning: `[10, 9, 2].sort()` without a comparator gives `[10, 2, 9]` — JS sorts numbers as strings by default. Always use `(a, b) => a - b` for numbers.

**`map` — transforms every item, returns a new array**
```js
let nums = [1, 2, 3, 4];

let doubled = nums.map(n => n * 2);
// [2, 4, 6, 8]

let users = [{ name: "Anurag" }, { name: "Alice" }];
let names = users.map(user => user.name);
// ["Anurag", "Alice"]
```

Key point: `map` never changes the original array — it always gives you a **new** one.

**`filter` — keeps only items that pass a condition**
```js
let nums = [1, 2, 3, 4, 5];
let evens = nums.filter(n => n % 2 === 0);
// [2, 4]
```

**`find` — returns the first match (not an array)**
```js
let users = [{ name: "Anurag", age: 25 }, { name: "Alice", age: 22 }];
let user = users.find(u => u.name === "Alice");
// { name: "Alice", age: 22 }
```

**`forEach` — like map but just runs a side effect, returns nothing**
```js
[1, 2, 3].forEach(n => console.log(n));
// 1
// 2
// 3
```

### Quick Reference

| Method | Input | Output | Mutates original? |
|--------|-------|--------|-------------------|
| `split` | string | array | — (strings are immutable) |
| `join` | array | string | No |
| `sort` | array | array | **Yes** — sorts in place |
| `map` | array | new array | No |
| `filter` | array | new array | No |
| `find` | array | single item or `undefined` | No |
| `forEach` | array | `undefined` | No |

---

