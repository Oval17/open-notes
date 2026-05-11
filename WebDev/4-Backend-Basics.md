# Backend with Node.js

---

## What is Node.js?

Browsers have a JS engine to run JavaScript — Chrome uses one called **V8**. Node.js is just that engine, ripped out of the browser and packaged so you can run JavaScript on your own machine (or a server) — outside the browser entirely.

```
Browser:   JS code → V8 engine → runs in browser tab
Node.js:   JS code → V8 engine → runs on your machine / server
```

This lets you use the same language (JavaScript) for both frontend and backend.

---

## NPM — Node Package Manager

npm is the tool that comes with Node. It lets you install and manage **packages** — pre-built libraries that other developers have written so you don't have to.

There are two kinds of packages:

| Type | What it is | Examples |
|------|------------|---------|
| **Built-in** | Come with Node, no install needed | `fs` (file system), `path`, `http`, `os` |
| **Third-party** | Installed via npm | `express`, `axios`, `zod`, `mongoose` |

```js
// built-in — just require it, nothing to install
const fs = require("fs");

// third-party — install first with: npm install express
const express = require("express");
```

---

### Semantic Versioning — What `1.2.3` Means

Every npm package has a version number in the format **MAJOR.MINOR.PATCH**:

```
    1   .   2   .   3
    │       │       │
    │       │       └── PATCH — bug fixes only, nothing breaks
    │       └────────── MINOR — new features added, backwards compatible
    └────────────────── MAJOR — breaking changes, existing code may stop working
```

Examples:
- `1.0.0 → 1.0.1` — someone fixed a bug
- `1.0.0 → 1.2.0` — new features added, your old code still works
- `1.0.0 → 2.0.0` — major rewrite, things may break

### The `^` (Caret) Symbol

In `package.json` you'll see versions like `"express": "^4.18.2"`.

The `^` means: **"install this version or any newer MINOR/PATCH version, but never a new MAJOR"**

```
"^4.18.2"  →  accepts 4.18.2, 4.18.3, 4.19.0, 4.99.0
              rejects 5.0.0  (that's a new major — might break things)
```

So `^` keeps you safe from breaking changes while still getting bug fixes and new features automatically.

---

## Essential Commands

### Setting Up a Project

```bash
npm init -y
```

Creates a `package.json` file — the config file for your project. The `-y` flag skips all the setup questions and uses defaults.

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

### Installing Packages

```bash
npm install express        # installs express and adds it to package.json
npm install                # installs ALL packages listed in package.json (from a fresh clone)
```

When someone else clones your project, they run `npm install` and get all the same packages.

### Running Code

```bash
node index.js              # runs the file directly
npm run start              # runs the "start" script defined in package.json
```

`npm run {script}` — runs whatever command you've put under `"scripts"` in `package.json`. Useful to standardize how you run things.

### `process.argv` — Command Line Arguments

When you run a Node script, `process.argv` holds the arguments you passed in:

```bash
node index.js hello world
```

```js
console.log(process.argv);
// [
//   "/usr/local/bin/node",   ← node itself
//   "/path/to/index.js",     ← your file
//   "hello",                 ← your first argument
//   "world"                  ← your second argument
// ]

const args = process.argv.slice(2);  // ["hello", "world"]
```

---

## HTTP — How the Web Communicates

### How a Domain Name Resolves to an IP

When you type `google.com` in a browser, the internet doesn't know what "google.com" means — every machine has an **IP address** (like `142.250.80.46`). Here's how the translation happens:

```
You type: google.com
         │
         ▼
1. Browser checks its cache — "have I looked this up recently?"
         │
         ▼
2. Asks your OS → checks /etc/hosts, then its own cache
         │
         ▼
3. Asks your ISP's DNS resolver
         │
         ▼
4. DNS resolver asks the Root DNS server → "who handles .com?"
         │
         ▼
5. Root says → ask the .com TLD server
         │
         ▼
6. .com server says → ask Google's DNS server
         │
         ▼
7. Google's DNS returns the IP: 142.250.80.46
         │
         ▼
8. Browser connects to 142.250.80.46 — the page loads
```

DNS is essentially a phone book for the internet — it translates human-readable names to machine-readable IP addresses.

### Request & Response

Every HTTP interaction has two sides:

```
Client (browser)                    Server
     │                                 │
     │──── REQUEST ──────────────────▶ │  "give me /products"
     │                                 │  server processes it
     │◀─── RESPONSE ─────────────────  │  "here's the data"
```

**A request contains:**
- Method (GET, POST, etc.)
- URL/path (`/products`)
- Headers (extra info like auth token, content type)
- Body (data you're sending — only in POST/PUT)

**A response contains:**
- Status code (200, 404, etc.)
- Headers
- Body (the actual data: JSON, HTML, etc.)

### Ports

A server is a computer — it can run many processes at once, each listening on a different **port**. A port is just a number that acts like a door number.

```
Same IP address: 192.168.1.1
     │
     ├── :3000  →  your Node/Express app
     ├── :5432  →  PostgreSQL database
     ├── :27017 →  MongoDB
     └── :80    →  default HTTP (what browsers use)
```

When you visit `http://localhost:3000`, you're connecting to IP `127.0.0.1` on port `3000`.

---

## HTTP Methods & CRUD

Every action on the web maps to a **method** — and every method maps to a **CRUD operation**:

| HTTP Method | CRUD | What it does |
|-------------|------|--------------|
| `GET` | Read | Fetch data — no body sent |
| `POST` | Create | Send data to create something new |
| `PUT` | Update | Replace an existing resource entirely |
| `PATCH` | Update | Update part of an existing resource |
| `DELETE` | Delete | Remove a resource |

```
GET    /users        → get all users
GET    /users/1      → get user with id 1
POST   /users        → create a new user (data in body)
PUT    /users/1      → replace user 1 entirely
PATCH  /users/1      → update only some fields of user 1
DELETE /users/1      → delete user 1
```

---

## Status Codes

The server tells you what happened via a 3-digit status code:

### 2xx — Success
| Code | Meaning |
|------|---------|
| `200` | OK — request succeeded |
| `201` | Created — new resource was created (used with POST) |
| `204` | No Content — success, but nothing to return (used with DELETE) |

### 3xx — Redirection
| Code | Meaning |
|------|---------|
| `301` | Moved Permanently — resource has a new URL forever |
| `302` | Found — temporary redirect |
| `304` | Not Modified — cached version is still valid |

### 4xx — Client Errors (you did something wrong)
| Code | Meaning |
|------|---------|
| `400` | Bad Request — malformed syntax or invalid data |
| `401` | Unauthorized — not logged in / no token |
| `403` | Forbidden — logged in but no permission |
| `404` | Not Found — resource doesn't exist |
| `409` | Conflict — e.g. trying to register with an email that already exists |
| `422` | Unprocessable Entity — data format is right but values are invalid |
| `429` | Too Many Requests — rate limited |

### 5xx — Server Errors (server did something wrong)
| Code | Meaning |
|------|---------|
| `500` | Internal Server Error — something crashed on the server |
| `502` | Bad Gateway — server got a bad response from another server |
| `503` | Service Unavailable — server is down or overloaded |

---

## Express — HTTP Server in JS

Express is the most popular npm package for building HTTP servers in Node.

```bash
npm install express
```

### Basic Setup

```js
const express = require("express");
const app = express();

app.use(express.json());  // middleware to parse JSON bodies (explained later)

// Route: GET /
app.get("/", (req, res) => {
  res.send("Hello World");
});

// Route: GET /users
app.get("/users", (req, res) => {
  res.status(200).json({ users: ["Anurag", "Alice"] });
});

// Route: POST /users
app.post("/users", (req, res) => {
  const { name } = req.body;  // data sent by client
  res.status(201).json({ message: `User ${name} created` });
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### Routes

A **route** is a combination of a method + a path. It's the endpoint where something actually happens.

```js
app.get("/products", handler)       // GET  /products
app.post("/products", handler)      // POST /products
app.delete("/products/:id", handler) // DELETE /products/42
```

### Route Params vs Query Params

**Route Params** — part of the URL path, used to identify a resource:

```js
app.get("/users/:id", (req, res) => {
  console.log(req.params.id);  // from URL: /users/42 → "42"
});
```

**Query Params** — optional key-value pairs after `?`, used for filtering/sorting:

```js
app.get("/users", (req, res) => {
  console.log(req.query);  // from URL: /users?age=25&city=Delhi
                           // → { age: "25", city: "Delhi" }
});
```

```
/users/42          ← route param  (who)
/users?age=25      ← query param  (filter)
```

### Headers

Headers are key-value pairs sent alongside a request or response — for metadata you don't want to put in the body.

```js
// Reading headers from a request
app.get("/dashboard", (req, res) => {
  const token = req.headers["authorization"];  // "Bearer eyJhbG..."
  const contentType = req.headers["content-type"];
});

// Setting headers on a response
res.setHeader("Content-Type", "application/json");
res.setHeader("X-Custom-Header", "my-value");
```

Common headers: `Authorization` (auth token), `Content-Type` (format of body), `Accept` (what format client wants back).

---

## Fetch API & Axios

To make HTTP requests *from* your code (not a browser form):

```js
// Native fetch (built into browsers, and Node 18+)
const response = await fetch("https://api.example.com/users");
const data = await response.json();

// POST with fetch
await fetch("https://api.example.com/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "Anurag" })
});
```

```js
// Axios — third party, cleaner API
const axios = require("axios");

const { data } = await axios.get("https://api.example.com/users");

await axios.post("https://api.example.com/users", { name: "Anurag" });
// axios automatically sets Content-Type and parses JSON for you
```

---

## Middleware

Middleware is a function that runs **between** the request arriving and the route handler running. It has access to `req`, `res`, and a `next` function.

```
Request → [middleware 1] → [middleware 2] → [route handler] → Response
```

```js
// A custom middleware
function logger(req, res, next) {
  console.log(`${req.method} ${req.path}`);
  next();  // call next() to pass control to the next middleware/route
           // if you don't call next(), the request just hangs
}

app.use(logger);  // applies globally to all routes

// Or apply to a specific route only
app.get("/admin", authMiddleware, (req, res) => {
  res.send("Admin panel");
});
```

**Real example — auth middleware:**

```js
function authMiddleware(req, res, next) {
  const token = req.headers["authorization"];

  if (!token) {
    return res.status(401).json({ error: "No token provided" });
    // request is stopped here — next() is never called
  }

  // verify token... (JWT verification)
  req.user = decodedUser;  // attach user info to req for the next handler
  next();  // allow request to continue
}

app.get("/profile", authMiddleware, (req, res) => {
  res.json({ user: req.user });
});
```

`app.use(express.json())` is a built-in middleware — it reads the raw request body, parses it as JSON, and puts the result in `req.body`. Without it, `req.body` is `undefined`.

---

## CORS — Cross-Origin Resource Sharing

By default, browsers block JS from making requests to a **different origin** (different domain/port). This is a security feature.

```
Your frontend:   http://localhost:5173    (React app)
Your backend:    http://localhost:3000    (Express server)

→ These are different origins → browser BLOCKS the request
```

**CORS** is the mechanism that lets a server say "I trust requests from this other origin."

```bash
npm install cors
```

```js
const cors = require("cors");

app.use(cors());  // allows ALL origins (fine for development)

// In production, restrict it:
app.use(cors({ origin: "https://yourfrontend.com" }));
```

The browser sends a preflight `OPTIONS` request first to ask "are you ok with this?" — the server responds with `Access-Control-Allow-Origin` headers — then the real request is allowed through.

---

## Authentication

### The Flow

```
1. User sends username + password
2. Server checks credentials against DB
3. If valid → server creates a token and sends it back
4. Client stores token (localStorage or cookie)
5. Every future request includes the token in the Authorization header
6. Server verifies the token on each request
```

### Stateful vs Stateless Tokens

**Stateful (session-based):**
```
Client sends token → Server looks it up in the database → "is this valid?" → DB responds
```
Every request hits the DB to verify. At scale, millions of requests = millions of DB hits. Slow and expensive.

**Stateless (JWT):**
```
Client sends token → Server checks the signature math — no DB needed
```
The token itself contains all the info the server needs. No DB lookup required. That's the "round trip saved."

---

## JWT — JSON Web Token

A JWT looks like this:

```
eyJhbGciOiJIUzI1NiJ9.eyJ1c2VySWQiOjF9.abc123xyz
       │                     │                │
    Header               Payload           Signature
  (algorithm)           (your data)       (tamper-proof)
```

Each part is just **Base64 encoded** (not encrypted — anyone can decode it).

```js
// Header decoded:
{ "alg": "HS256" }  // algorithm used to sign

// Payload decoded:
{ "userId": 1, "email": "anurag@example.com", "exp": 1720000000 }

// Signature:
HMACSHA256(base64(header) + "." + base64(payload), SECRET_KEY)
```

**Why can't someone forge a token even if they can read it?**

The signature is computed using your **secret key** (only you have it). If someone changes the payload (e.g. changes `userId` from 1 to 2), the signature no longer matches. The server recomputes the signature and compares — mismatch = rejected.

They can *read* the payload, but they can't *change* it without knowing your secret. So don't put passwords or sensitive data in the payload — treat it as public.

### JWT in Code

```bash
npm install jsonwebtoken
```

```js
const jwt = require("jsonwebtoken");

const SECRET = "your-secret-key-keep-this-safe";

// On login — create and send token
app.post("/login", async (req, res) => {
  const { email, password } = req.body;
  const user = await findUserByEmail(email);

  if (!user || !bcrypt.compareSync(password, user.passwordHash)) {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  const token = jwt.sign(
    { userId: user.id, email: user.email },  // payload
    SECRET,                                   // secret
    { expiresIn: "7d" }                       // token expires in 7 days
  );

  res.json({ token });
});

// On protected routes — verify token
function authMiddleware(req, res, next) {
  const token = req.headers["authorization"]?.replace("Bearer ", "");

  if (!token) return res.status(401).json({ error: "No token" });

  try {
    const decoded = jwt.verify(token, SECRET);
    req.user = decoded;  // { userId: 1, email: "..." }
    next();
  } catch (err) {
    res.status(401).json({ error: "Invalid token" });
  }
}
```

---

## Password Hashing & Salting

You never store a plain password in a database. If your DB is leaked, all your users' passwords are exposed.

**Hashing** — run the password through a one-way function. You can't reverse it.

```
"mypassword123" → hash → "a3f5b8c2d..."
```

**Salting** — add a random string to the password *before* hashing. This defeats precomputed "rainbow table" attacks (where hackers have a giant table of common password hashes).

```
"mypassword123" + random salt "x9Kp" → hash → "z8q2m1..."
```

`bcrypt` handles all of this for you:

```bash
npm install bcrypt
```

```js
const bcrypt = require("bcrypt");

// On registration — hash before storing
const plainPassword = "mypassword123";
const saltRounds = 10;  // higher = slower = more secure
const hash = await bcrypt.hash(plainPassword, saltRounds);
// store hash in DB, never the plain password

// On login — compare
const isMatch = await bcrypt.compare(plainPassword, hash);
// true or false — bcrypt handles salt extraction internally
```

---

## Zod — Input Validation

Zod lets you define a **schema** (shape and rules for data) and validate incoming data against it. If it doesn't match, Zod gives you clear error messages.

```bash
npm install zod
```

```js
const { z } = require("zod");

// Define the expected shape
const registerSchema = z.object({
  name:     z.string().min(2),
  email:    z.string().email(),
  password: z.string().min(8),
  age:      z.number().min(18).optional(),
});

// Use it in a route
app.post("/register", (req, res) => {
  const result = registerSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({ errors: result.error.errors });
    // returns exactly which field failed and why
  }

  const { name, email, password } = result.data;  // clean, validated data
  // now create the user...
});
```

Without Zod, you'd write a dozen `if` statements manually. Zod gives you a clean declarative way to say "this is exactly what I expect."

---

## MongoDB & Mongoose

MongoDB is a **NoSQL database** — instead of tables and rows (like SQL), it stores **documents** (JSON-like objects) in **collections**.

```
SQL                          MongoDB
──────────────────────────────────────
Database        →            Database
Table           →            Collection
Row             →            Document
Column          →            Field

users table:                 users collection:
| id | name  | age |        { _id: "...", name: "Anurag", age: 25 }
| 1  | Anurag| 25  |        { _id: "...", name: "Alice",  age: 22 }
```

### Mongoose — ODM for MongoDB

Mongoose lets you define a **schema** (structure for documents) and interact with MongoDB using clean JS code.

```bash
npm install mongoose
```

### Connect

```js
const mongoose = require("mongoose");

mongoose.connect("mongodb://localhost:27017/myapp")
  .then(() => console.log("Connected to MongoDB"))
  .catch(err => console.error(err));
```

### Define a Schema + Model

```js
const userSchema = new mongoose.Schema({
  name:      { type: String, required: true },
  email:     { type: String, required: true, unique: true },
  password:  { type: String, required: true },
  createdAt: { type: Date, default: Date.now },
});

const User = mongoose.model("User", userSchema);
// Mongoose will store documents in the "users" collection (lowercased, pluralized)
```

### CRUD with Mongoose

```js
// CREATE
const user = new User({ name: "Anurag", email: "a@a.com", password: hash });
await user.save();
// or shorthand:
await User.create({ name: "Anurag", email: "a@a.com", password: hash });

// READ
const all  = await User.find();                       // all users
const one  = await User.findById("64abc123...");       // by ID
const byEmail = await User.findOne({ email: "a@a.com" });  // first match

// UPDATE
await User.findByIdAndUpdate("64abc...", { name: "Anurag S" }, { new: true });
// { new: true } returns the updated document, not the old one

// DELETE
await User.findByIdAndDelete("64abc...");
```

### Putting It All Together — User Registration Route

```js
app.post("/register", async (req, res) => {
  // 1. Validate input
  const result = registerSchema.safeParse(req.body);
  if (!result.success) return res.status(400).json({ errors: result.error.errors });

  const { name, email, password } = result.data;

  // 2. Check if user already exists
  const existing = await User.findOne({ email });
  if (existing) return res.status(409).json({ error: "Email already in use" });

  // 3. Hash the password
  const hash = await bcrypt.hash(password, 10);

  // 4. Save to DB
  const user = await User.create({ name, email, password: hash });

  // 5. Return success
  res.status(201).json({ message: "User created", userId: user._id });
});
```

---

## The Full Stack Picture

```
Browser / Client
     │  fetch("POST /register", { body: userData })
     ▼
Express Server
     │
     ├── CORS middleware     — allow this origin?
     ├── express.json()      — parse the request body
     ├── authMiddleware      — is this user logged in?
     ├── Route handler       — POST /register
     │     ├── Zod           — is the input valid?
     │     ├── bcrypt        — hash the password
     │     └── Mongoose      — save to MongoDB
     ▼
MongoDB
```

Each piece has one job. Middleware handles cross-cutting concerns. Routes handle business logic. Mongoose talks to the DB.
