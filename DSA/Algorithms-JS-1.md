# Algorithms — Part 1

---

## What is an Algorithm?

An algorithm is a **finite set of well-defined instructions** that takes some input, processes it through a sequence of steps, and produces an output. The key word is *well-defined* — every step must be unambiguous and lead deterministically toward the result.

```
Input → [Step 1 → Step 2 → Step 3 → ...] → Output
```

Think of it like a recipe: given ingredients (input), follow exact steps, get a dish (output).

---

## Algorithm Analysis

When you solve a problem, there are usually many ways to do it. Analysis helps you pick the *best* one.

We evaluate algorithms based on **input size** (called `n`). The question we ask: as `n` grows, how does the algorithm's resource usage grow?

Two things we measure:

| | What it asks | What it measures |
|---|---|---|
| **Time Complexity** | How long does it take? | Number of operations as a function of `n` |
| **Space Complexity** | How much memory does it use? | Memory consumed as a function of `n` |

---

## Asymptotic Notation

We use mathematical notation to describe how complexity *behaves at scale* — we don't care about exact milliseconds, we care about the shape of growth.

| Notation | Name | Describes |
|----------|------|-----------|
| **O (Big O)** | Worst case | Upper bound — the algorithm will never be *worse* than this |
| **Ω (Omega)** | Best case | Lower bound — the algorithm will never be *better* than this |
| **Θ (Theta)** | Average case | Tight bound — algorithm is exactly this in typical cases |

In practice, **Big O is what matters most** — you design for the worst case.

---

## Big O Notation

Big O focuses on the **dominant term** and ignores constants and smaller terms. The reasoning: at large `n`, only the fastest-growing part matters.

```
O(2n + 50)  →  O(n)      (constants dropped)
O(n² + n)   →  O(n²)     (smaller term dropped)
```

### Common Complexities (from fastest to slowest)

```
O(1)       Constant     ████
O(log n)   Logarithmic  ████░
O(n)       Linear       ████████
O(n log n) Linearithmic ██████████░
O(n²)      Quadratic    ██████████████████
O(2ⁿ)      Exponential  ████████████████████████████████
```

---

### O(1) — Constant

No matter how large the input, the same number of operations always run.

```js
function getFirst(arr) {
  return arr[0];  // always 1 operation, doesn't matter if arr has 1 or 1 million items
}
```

---

### O(n) — Linear

Operations grow directly proportional to input size.

```js
function sumAll(arr) {
  let total = 0;
  for (let i = 0; i < arr.length; i++) {  // runs n times
    total += arr[i];
  }
  return total;
}
```

Double the input → double the work.

---

### O(n²) — Quadratic

A loop inside a loop — each element is paired with every other element.

```js
function printAllPairs(arr) {
  for (let i = 0; i < arr.length; i++) {        // n times
    for (let j = 0; j < arr.length; j++) {      // n times for each i
      console.log(arr[i], arr[j]);
    }
  }
}
// Total: n × n = n² operations
```

10 items → 100 operations. 100 items → 10,000 operations. Grows fast.

---

### O(n³) — Cubic

Three nested loops. Rare, but exists (e.g. naive matrix multiplication).

```js
for (let i = 0; i < n; i++)
  for (let j = 0; j < n; j++)
    for (let k = 0; k < n; k++)
      // n × n × n = n³ operations
```

---

### O(log n) — Logarithmic

The input is **halved** with each step. This is the hallmark of divide-and-conquer algorithms.

**Why halving = log n:**

Imagine searching for a word in a dictionary (binary search):
- Open to the middle → your word is in the left half or right half
- Discard the other half → repeat

```
n = 16 items:
Step 1: 16 → 8  (discard half)
Step 2:  8 → 4
Step 3:  4 → 2
Step 4:  2 → 1  ← found it
```

Only 4 steps for 16 items. For 1,024 items → only 10 steps. For 1,048,576 items → only 20 steps.

Mathematically: log₂(n) = how many times you can halve n before reaching 1.

```js
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);

    if (arr[mid] === target) return mid;
    else if (arr[mid] < target) left = mid + 1;   // discard left half
    else right = mid - 1;                          // discard right half
  }

  return -1;
}
```

O(log n) is extremely efficient — doubling the input only adds *one* more step.

---

## Space Complexity

Space complexity measures how much **extra memory** your algorithm uses as input grows. We don't count the input itself — only the *additional* memory the algorithm allocates.

### O(1) — Constant Space

No matter how big the input, the algorithm always uses the same amount of extra memory.

```js
function sum(arr) {
  let total = 0;        // one variable — always just one number in memory
  for (let i = 0; i < arr.length; i++) {
    total += arr[i];
  }
  return total;
}
// extra memory used: just `total` and `i` — doesn't grow with n
```

### O(n) — Linear Space

Extra memory grows proportionally to input size.

```js
function double(arr) {
  const result = [];              // new array that grows with input
  for (let i = 0; i < arr.length; i++) {
    result.push(arr[i] * 2);
  }
  return result;
}
// n inputs → n items in result → O(n) space
```

### O(log n) — Logarithmic Space

The call stack of a recursive algorithm that halves its input at each step.

```js
function binarySearchRecursive(arr, target, left, right) {
  if (left > right) return -1;
  const mid = Math.floor((left + right) / 2);
  if (arr[mid] === target) return mid;
  if (arr[mid] < target) return binarySearchRecursive(arr, target, mid + 1, right);
  return binarySearchRecursive(arr, target, left, mid - 1);
}
// each recursive call halves the problem
// max depth of call stack = log n → O(log n) space
```

### Quick Reference

| Space | Means | Example |
|-------|-------|---------|
| O(1) | Fixed extra memory | A few variables |
| O(log n) | Stack grows with recursion depth | Recursive binary search |
| O(n) | Memory grows with input | Copying an array |
| O(n²) | 2D grid/matrix grows with input | Adjacency matrix |

---

## Big O — Objects `{}`

An object is a hash map under the hood — keys are hashed to find their slot directly.

| Operation | Big O | Why |
|-----------|-------|-----|
| Insert | O(1) | Hash the key, put value at that slot |
| Remove | O(1) | Hash the key, delete that slot |
| Access | O(1) | Hash the key, go directly to that slot |
| Search (by value) | O(n) | Must check every key's value one by one |
| `Object.keys()` | O(n) | Must collect all n keys |
| `Object.values()` | O(n) | Must collect all n values |
| `Object.entries()` | O(n) | Must collect all n pairs |

```js
const obj = { a: 1, b: 2, c: 3 };

obj["d"] = 4;           // O(1) — insert
obj["a"];               // O(1) — access
delete obj["b"];        // O(1) — remove
Object.keys(obj);       // O(n) — ["a", "c", "d"]
```

---

## Big O — Arrays `[]`

Arrays are ordered — every element has an index. The cost of operations depends on *where* in the array you're working.

| Operation | Big O | Why |
|-----------|-------|-----|
| Access by index | O(1) | Direct lookup: `arr[5]` goes straight there |
| Search | O(n) | May need to check every element |
| Insert/remove at **end** | O(1) | Just update the last slot — nothing shifts |
| Insert/remove at **beginning** | O(n) | Every element must shift one position |
| `push` / `pop` | O(1) | End of array — no shifting |
| `shift` / `unshift` | O(n) | Beginning of array — all elements shift |
| `concat` / `slice` / `splice` | O(n) | Must process/copy elements |
| `forEach` / `map` / `filter` / `reduce` | O(n) | Visits every element |

```
Insert at beginning: [X, A, B, C, D]
                          ↑  ↑  ↑  ↑
                          each of these must move one spot right = O(n)

Insert at end:       [A, B, C, D, X]
                                   ↑
                                   just add here = O(1)
```

**Rule:** When you need fast inserts/removes at both ends, consider a different data structure (like a linked list). Arrays are best when you mainly read by index.

---

## Math Algorithms

### Fibonacci Sequence

Each number is the sum of the two before it: `0, 1, 1, 2, 3, 5, 8, 13, 21, ...`

```js
// Iterative — O(n) time, O(1) space
function fibonacci(n) {
  if (n <= 1) return n;

  let prev = 0, curr = 1;
  for (let i = 2; i <= n; i++) {
    let next = prev + curr;
    prev = curr;
    curr = next;
  }
  return curr;
}

fibonacci(6);  // 8
```

```js
// Recursive — O(2ⁿ) time — very slow, shown for concept only
function fibRecursive(n) {
  if (n <= 1) return n;
  return fibRecursive(n - 1) + fibRecursive(n - 2);
}
// Each call branches into 2 more → exponential growth
```

---

### Factorial

`n! = n × (n-1) × (n-2) × ... × 1`

```js
// Iterative — O(n) time, O(1) space
function factorial(n) {
  let result = 1;
  for (let i = 2; i <= n; i++) {
    result *= i;
  }
  return result;
}

factorial(5);  // 120  (5 × 4 × 3 × 2 × 1)
factorial(0);  // 1    (by definition)
```

```js
// Recursive — O(n) time, O(n) space (call stack depth = n)
function factorialRecursive(n) {
  if (n <= 1) return 1;
  return n * factorialRecursive(n - 1);
}
```

---

### isPrime

A prime number is only divisible by 1 and itself.

```js
// O(√n) — you only need to check up to the square root
function isPrime(n) {
  if (n < 2) return false;

  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) return false;  // found a divisor — not prime
  }
  return true;
}

isPrime(7);   // true
isPrime(10);  // false  (10 = 2 × 5)
```

**Why only up to √n?**
If `n` has a factor larger than `√n`, the other factor in that pair must be *smaller* than `√n` — so we'd have already found it. No need to check further.

---

### Power of Two

Check if a number is a power of 2 (1, 2, 4, 8, 16, 32, ...).

```js
// O(log n) — keep halving
function isPowerOfTwo(n) {
  if (n < 1) return false;
  while (n > 1) {
    if (n % 2 !== 0) return false;
    n = n / 2;
  }
  return true;
}

isPowerOfTwo(8);   // true   (8 → 4 → 2 → 1)
isPowerOfTwo(10);  // false  (10 → 5 — odd, not divisible by 2)
```

```js
// O(1) — bit manipulation trick
function isPowerOfTwoBitwise(n) {
  return n > 0 && (n & (n - 1)) === 0;
}
// Powers of 2 in binary: 8 = 1000, so 8-1 = 0111
// 1000 & 0111 = 0000 — always zero for powers of 2
```

---

## Complexity Cheat Sheet

| Algorithm | Time | Space |
|-----------|------|-------|
| Fibonacci (iterative) | O(n) | O(1) |
| Fibonacci (recursive) | O(2ⁿ) | O(n) |
| Factorial (iterative) | O(n) | O(1) |
| Factorial (recursive) | O(n) | O(n) |
| isPrime | O(√n) | O(1) |
| isPowerOfTwo | O(log n) | O(1) |
| isPowerOfTwo (bitwise) | O(1) | O(1) |
| Binary Search | O(log n) | O(1) |

---

## Recursion

Recursion is when a function **calls itself** to solve a smaller version of the same problem — until it hits a condition where it can answer directly without calling itself again.

Every recursive function has two parts:

| Part | What it does |
|------|-------------|
| **Base case** | The condition where the function stops and returns a direct answer |
| **Recursive case** | Where the function calls itself with a smaller input |

Without a base case, the function calls itself forever → stack overflow.

```js
function countdown(n) {
  if (n <= 0) {          // base case — stop here
    console.log("Done!");
    return;
  }
  console.log(n);
  countdown(n - 1);      // recursive case — smaller problem
}

countdown(3);
// 3
// 2
// 1
// Done!
```

### How the Call Stack Works

Each recursive call is pushed onto the call stack and waits until the inner calls return.

```js
function factorial(n) {
  if (n <= 1) return 1;            // base case
  return n * factorial(n - 1);    // recursive case
}

factorial(4);
```

```
factorial(4)  →  4 * factorial(3)
                      3 * factorial(2)
                              2 * factorial(1)
                                      1         ← base case, start returning
                              2 * 1 = 2
                      3 * 2 = 6
              4 * 6 = 24   ← final answer
```

Each call waits on the stack until the one below it resolves.

### When to Use Recursion

Recursion simplifies problems that are naturally **tree-shaped or self-similar** — where the same logic applies at every level.

```
Good use cases:          Bad use cases:
─────────────────        ─────────────────────────────
Tree traversal           Simple loops (just use a for loop)
File system walking      Fibonacci (O(2ⁿ) — exponential blowup)
Divide-and-conquer       Deep recursion on large inputs (stack overflow risk)
```

> Recursion can make code cleaner, but it doesn't automatically make it faster. A recursive Fibonacci blows up to O(2ⁿ) while the iterative version is O(n). Always consider whether a loop would do just as well.

---

## Search Algorithms

### Linear Search

Check every element one by one from left to right until you find the target — or reach the end.

```js
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;   // return the index where found
  }
  return -1;                           // not found
}

linearSearch([10, 3, 7, 2, 9], 7);   // 2  (index of 7)
linearSearch([10, 3, 7, 2, 9], 5);   // -1 (not in array)
```

**Time complexity: O(n)**
In the worst case (target is last or not present), you check every element.

**When to use:** Works on **any array** — sorted or unsorted. For small arrays or one-off searches, it's perfectly fine.

---

### Binary Search

Split the sorted array in half each time — if the middle element is too big, search left; too small, search right.

**Requirement: the array must be sorted.**

```js
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;

  while (left <= right) {
    const mid = Math.floor((left + right) / 2);

    if (arr[mid] === target) return mid;        // found it
    if (arr[mid] < target)   left = mid + 1;   // target is in right half
    else                     right = mid - 1;  // target is in left half
  }

  return -1;  // not found
}

binarySearch([2, 5, 8, 12, 16, 23, 38], 23);  // 5  (index of 23)
binarySearch([2, 5, 8, 12, 16, 23, 38], 10);  // -1
```

**Walkthrough for target = 23:**
```
arr = [2, 5, 8, 12, 16, 23, 38]
       0  1  2   3   4   5   6

Step 1: left=0, right=6, mid=3 → arr[3]=12 < 23 → search right half
Step 2: left=4, right=6, mid=5 → arr[5]=23 = 23 → found! return 5
```

**Time complexity: O(log n)**
Each step cuts the search space in half — 7 items found in 2 steps, 1 million items found in ~20 steps.

**When to use:** When the array is sorted and you need repeated searches — far faster than linear at scale.

---

### Linear vs Binary Search

| | Linear Search | Binary Search |
|---|---|---|
| **Time** | O(n) | O(log n) |
| **Requires sorted array?** | No | Yes |
| **Best for** | Small arrays, unsorted data | Large sorted arrays |
| **Worst case (n=1M)** | 1,000,000 checks | ~20 checks |

---

## Complexity Cheat Sheet

| Algorithm | Time | Space |
|-----------|------|-------|
| Fibonacci (iterative) | O(n) | O(1) |
| Fibonacci (recursive) | O(2ⁿ) | O(n) |
| Factorial (iterative) | O(n) | O(1) |
| Factorial (recursive) | O(n) | O(n) |
| isPrime | O(√n) | O(1) |
| isPowerOfTwo | O(log n) | O(1) |
| isPowerOfTwo (bitwise) | O(1) | O(1) |
| Linear Search | O(n) | O(1) |
| Binary Search | O(log n) | O(1) |
