# Algorithms — Part 2

---

## Sorting Algorithms

Sorting puts elements in a defined order (ascending or descending). Different algorithms trade off simplicity, speed, and memory.

---

### Bubble Sort

Repeatedly compare **adjacent pairs** and swap them if they're in the wrong order. After each full pass, the largest unsorted element "bubbles up" to its correct position at the end.

```
Pass 1: [5, 3, 8, 1]
         ↑↑
        swap  → [3, 5, 8, 1]
            ↑↑
          no swap → [3, 5, 8, 1]
               ↑↑
             swap  → [3, 5, 1, 8]   ← 8 is now in place

Pass 2: [3, 5, 1, 8]
         ↑↑
        no swap → [3, 5, 1, 8]
            ↑↑
          swap  → [3, 1, 5, 8]   ← 5 is now in place

Pass 3: [3, 1, 5, 8]
         ↑↑
        swap → [1, 3, 5, 8]   ← sorted!
```

```js
function bubbleSort(arr) {
  const n = arr.length;

  for (let i = 0; i < n - 1; i++) {         // n-1 passes
    for (let j = 0; j < n - 1 - i; j++) {   // shrink window each pass
      if (arr[j] > arr[j + 1]) {
        // swap
        let temp = arr[j];
        arr[j] = arr[j + 1];
        arr[j + 1] = temp;
      }
    }
  }
  return arr;
}

bubbleSort([5, 3, 8, 1]);  // [1, 3, 5, 8]
```

| | Complexity |
|---|---|
| **Time (worst/avg)** | O(n²) |
| **Time (best — already sorted)** | O(n) |
| **Space** | O(1) |

**Why it's poor:** Every pass requires comparing nearly every pair. For 1,000 elements, that's ~500,000 comparisons. Almost never used in practice — it exists to teach the concept of sorting.

---

### Insertion Sort

Build a **sorted portion** on the left, one element at a time. Pick the next unsorted element and slide it left into its correct position within the sorted portion.

```
Start:   [5, 3, 8, 1]
          ↑ sorted

Step 1: pick 3 → slide left past 5
         [3, 5, 8, 1]
          ──── sorted

Step 2: pick 8 → 8 > 5, stays put
         [3, 5, 8, 1]
          ──────── sorted

Step 3: pick 1 → slide left past 8, 5, 3
         [1, 3, 5, 8]
          ──────────── sorted!
```

```js
function insertionSort(arr) {
  for (let i = 1; i < arr.length; i++) {
    const current = arr[i];
    let j = i - 1;

    // shift elements right until we find where current belongs
    while (j >= 0 && arr[j] > current) {
      arr[j + 1] = arr[j];
      j--;
    }

    arr[j + 1] = current;  // insert current in its correct spot
  }
  return arr;
}

insertionSort([5, 3, 8, 1]);  // [1, 3, 5, 8]
```

| | Complexity |
|---|---|
| **Time (worst/avg)** | O(n²) |
| **Time (best — already sorted)** | O(n) |
| **Space** | O(1) |

**When it's actually good:** For small arrays (< ~20 elements) or nearly-sorted data, insertion sort is fast and simple. Many real sorting libraries use it as a base case inside more complex algorithms.

---

### Merge Sort

**Divide and conquer.** Recursively split the array in half until you have single elements (which are trivially sorted), then **merge** pairs of sorted halves back together.

```
          [5, 3, 8, 1]
           /          \
      [5, 3]          [8, 1]
       /   \           /   \
     [5]   [3]       [8]   [1]
       \   /           \   /
       [3, 5]          [1, 8]
           \           /
           [1, 3, 5, 8]
```

The merge step: walk two sorted arrays with two pointers, always picking the smaller element.

```js
function mergeSort(arr) {
  if (arr.length <= 1) return arr;   // base case — single element is sorted

  const mid = Math.floor(arr.length / 2);
  const left  = mergeSort(arr.slice(0, mid));   // sort left half
  const right = mergeSort(arr.slice(mid));       // sort right half

  return merge(left, right);
}

function merge(left, right) {
  const result = [];
  let i = 0, j = 0;

  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }

  // one array is exhausted — append the rest of the other
  return result.concat(left.slice(i)).concat(right.slice(j));
}

mergeSort([5, 3, 8, 1]);  // [1, 3, 5, 8]
```

| | Complexity |
|---|---|
| **Time (all cases)** | O(n log n) |
| **Space** | O(n) — needs extra arrays for merging |

**Why it's good:** Guaranteed O(n log n) regardless of input. The extra O(n) space is the trade-off. Used when stability (preserving the original order of equal elements) matters.

---

### Quick Sort

**Divide and conquer.** Pick a **pivot** element, partition the array so everything smaller goes left of it and everything larger goes right, then recursively sort each side.

```
arr = [5, 3, 8, 1, 4]   pivot = 4 (last element)

Partition:
  elements < 4 → [3, 1]
  pivot         → [4]
  elements > 4  → [5, 8]

Result: [3, 1, 4, 5, 8]
         ↑↑      ↑↑
      sort these  sort these

[1, 3] + [4] + [5, 8]  → [1, 3, 4, 5, 8]
```

```js
function quickSort(arr) {
  if (arr.length <= 1) return arr;   // base case

  const pivot = arr[arr.length - 1];
  const left  = [];
  const right = [];

  for (let i = 0; i < arr.length - 1; i++) {
    if (arr[i] < pivot) left.push(arr[i]);
    else                right.push(arr[i]);
  }

  return [...quickSort(left), pivot, ...quickSort(right)];
}

quickSort([5, 3, 8, 1, 4]);  // [1, 3, 4, 5, 8]
```

| | Complexity |
|---|---|
| **Time (average)** | O(n log n) |
| **Time (worst — already sorted, bad pivot)** | O(n²) |
| **Space** | O(log n) — call stack depth |

**Why it's fast in practice:** Even though worst case is O(n²), with a good pivot choice it averages O(n log n) with very low constants. Most standard library sort functions are based on quick sort.

---

### Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Space | Notes |
|-----------|------|---------|-------|-------|-------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Never use — educational only |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Good for small/nearly-sorted arrays |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Guaranteed performance, stable |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | Fastest in practice |

---

## Miscellaneous Algorithms

### Cartesian Product

Given two sets, return **all possible pairs** — one element from each set.

```
A = [1, 2]
B = ['a', 'b', 'c']

Cartesian Product A × B:
[ [1,'a'], [1,'b'], [1,'c'], [2,'a'], [2,'b'], [2,'c'] ]
```

```js
function cartesianProduct(A, B) {
  const result = [];

  for (let i = 0; i < A.length; i++) {
    for (let j = 0; j < B.length; j++) {
      result.push([A[i], B[j]]);
    }
  }

  return result;
}

cartesianProduct([1, 2], ['a', 'b', 'c']);
// [[1,'a'], [1,'b'], [1,'c'], [2,'a'], [2,'b'], [2,'c']]
```

| | Complexity |
|---|---|
| **Time** | O(m × n) — one iteration per pair |
| **Space** | O(m × n) — storing all pairs |

Where `m` = length of A, `n` = length of B.

---

### Climbing Staircase

You're climbing a staircase with `n` steps. You can climb **1 or 2 steps** at a time. How many distinct ways can you reach the top?

```
n=1: [1]                          → 1 way
n=2: [1,1] [2]                    → 2 ways
n=3: [1,1,1] [1,2] [2,1]         → 3 ways
n=4: [1,1,1,1] [1,1,2] [1,2,1]
     [2,1,1] [2,2]               → 5 ways
```

Notice: `ways(n) = ways(n-1) + ways(n-2)` — exactly the Fibonacci pattern.

**Why?** To reach step `n`, you either came from step `n-1` (took 1 step) or from step `n-2` (took 2 steps). So the number of ways to reach `n` is the sum of ways to reach those two previous steps.

```js
function climbingStaircase(n) {
  if (n <= 2) return n;

  let prev = 1;   // ways(1)
  let curr = 2;   // ways(2)

  for (let i = 3; i <= n; i++) {
    let next = prev + curr;
    prev = curr;
    curr = next;
  }

  return curr;
}

climbingStaircase(1);  // 1
climbingStaircase(2);  // 2
climbingStaircase(3);  // 3
climbingStaircase(4);  // 5
climbingStaircase(5);  // 8
```

| | Complexity |
|---|---|
| **Time** | O(n) |
| **Space** | O(1) — only two variables needed |

---

### Tower of Hanoi

Move `n` disks from a **source** peg to a **destination** peg using an **auxiliary** peg, following these rules:
1. Move only one disk at a time
2. Never place a larger disk on top of a smaller one

```
n=2:
        |           |           |
       ===          |           |
      =====         |           |
   Source(A)    Auxiliary(B)  Destination(C)

Step 1: Move disk 1 from A → B
Step 2: Move disk 2 from A → C
Step 3: Move disk 1 from B → C   ← done!
```

The key insight: to move `n` disks from A to C, you:
1. Move the top `n-1` disks from A to B (using C as auxiliary)
2. Move the bottom (largest) disk from A to C
3. Move the `n-1` disks from B to C (using A as auxiliary)

This is a perfect recursive structure — the same problem, just one size smaller each time.

```js
function towerOfHanoi(n, source, destination, auxiliary) {
  if (n === 1) {
    console.log(`Move disk 1 from ${source} to ${destination}`);
    return;
  }

  // Step 1: move n-1 disks out of the way
  towerOfHanoi(n - 1, source, auxiliary, destination);

  // Step 2: move the largest disk to destination
  console.log(`Move disk ${n} from ${source} to ${destination}`);

  // Step 3: move the n-1 disks from auxiliary to destination
  towerOfHanoi(n - 1, auxiliary, destination, source);
}

towerOfHanoi(3, 'A', 'C', 'B');
// Move disk 1 from A to C
// Move disk 2 from A to B
// Move disk 1 from C to B
// Move disk 3 from A to C
// Move disk 1 from B to A
// Move disk 2 from B to C
// Move disk 1 from A to C
```

| | Complexity |
|---|---|
| **Time** | O(2ⁿ) — minimum moves needed is 2ⁿ - 1 |
| **Space** | O(n) — call stack depth |

For 3 disks → 7 moves. For 10 disks → 1,023 moves. For 64 disks → over 18 quintillion moves. Exponential growth in action.

---

## Complexity Cheat Sheet

| Algorithm | Time (avg) | Time (worst) | Space |
|-----------|------------|--------------|-------|
| Bubble Sort | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n²) | O(log n) |
| Cartesian Product | O(m×n) | O(m×n) | O(m×n) |
| Climbing Staircase | O(n) | O(n) | O(1) |
| Tower of Hanoi | O(2ⁿ) | O(2ⁿ) | O(n) |
