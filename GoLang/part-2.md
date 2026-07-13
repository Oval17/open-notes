# Go Lang — Part 2

## Pointers

A pointer holds the memory address of a value.

```go
var x int = 10
var p *int = &x   // p points to x

fmt.Println(p)    // 0xc0000b2000 (memory address)
fmt.Println(*p)   // 10 (dereference — get the value)
```

| Operator | Meaning |
|---|---|
| `&x` | Address of `x` (returns a pointer) |
| `*p` | Dereference `p` (returns the value at that address) |

### Why use pointers?

- **Modify a variable inside a function** (since Go is pass-by-value)

```go
func increment(n *int) {
	*n++
}

x := 5
increment(&x)
fmt.Println(x) // 6
```

- **Avoid copying large structs** — passing a pointer is cheaper than copying the whole value.

### Zero value

The zero value of a pointer is `nil`. Dereferencing a nil pointer causes a panic.

```go
var p *int
fmt.Println(p)  // <nil>
// fmt.Println(*p) // panic: runtime error
```

---

## Arrays

Arrays have a **fixed length** set at compile time.

```go
var nums [3]int = [3]int{1, 2, 3}
short := [3]int{1, 2, 3}
inferred := [...]int{1, 2, 3}  // compiler counts elements

fmt.Println(nums[0]) // 1
```

> Arrays are rarely used directly in Go — **slices** are preferred.

---

## Slices

Slices are dynamically-sized, flexible views into arrays. They're the most common data structure in Go.

### Creating slices

```go
// literal
s := []int{1, 2, 3}

// make — specify length and capacity
s := make([]int, 3)       // [0, 0, 0], len=3, cap=3
s := make([]int, 3, 5)    // [0, 0, 0], len=3, cap=5

// from an array
arr := [5]int{1, 2, 3, 4, 5}
slice := arr[1:4]          // [2, 3, 4]
```

### Append

```go
s := []int{1, 2, 3}
s = append(s, 4, 5)        // [1, 2, 3, 4, 5]
```

> `append` returns a new slice — always assign the result back to the variable.

### Slice internals

A slice is a descriptor of a contiguous segment: **pointer to the underlying array**, **length**, and **capacity**.

```
slice := make([]int, 3, 5)
len(slice) // 3  — number of elements accessible
cap(slice) // 5  — number of elements allocated
```

### Nil slice

```go
var s []int       // nil slice, len=0, cap=0
s == nil          // true
```

---

## Maps

Maps are key-value stores (hash tables).

```go
// create
ages := make(map[string]int)
ages["Alice"] = 30

// literal
ages := map[string]int{
	"Alice": 30,
	"Bob":   25,
}
```

### Accessing and deleting

```go
age := ages["Alice"]       // 30
delete(ages, "Bob")        // removes Bob from map
```

### Comma-ok idiom

```go
age, ok := ages["Charlie"]
if ok {
	fmt.Println("Age:", age)
} else {
	fmt.Println("Key not found")
}
```

### Zero value of maps

```go
var m map[string]int   // nil map
m["key"] = 1           // panic: assignment to entry in nil map
```

> Always initialize maps with `make` or a literal before writing to them.

---

## Loops

Go has only one loop keyword: `for`.

### Classic for

```go
for i := 0; i < 10; i++ {
	fmt.Println(i)
}
```

### While-style

```go
n := 1
for n < 100 {
	n *= 2
}
```

### Infinite loop

```go
for {
	// runs forever — use break to exit
}
```

### Range loops

```go
// slices / arrays
nums := []int{10, 20, 30}
for i, v := range nums {
	fmt.Printf("index: %d, value: %d\n", i, v)
}

// maps
for key, value := range ages {
	fmt.Printf("%s is %d years old\n", key, value)
}

// strings (iterates runes)
for i, r := range "hello" {
	fmt.Printf("%d → %c\n", i, r)
}
```

> Use `_` to ignore the index or the value: `for _, v := range nums`

---

## Defer

`defer` schedules a function call to run **after** the surrounding function returns. It's commonly used for cleanup (closing files, releasing locks).

```go
func readFile(filename string) error {
	f, err := os.Open(filename)
	if err != nil {
		return err
	}
	defer f.Close()  // runs when readFile returns

	// ... read the file
	return nil
}
```

### Deferred functions are LIFO

```go
defer fmt.Println("first")   // prints third
defer fmt.Println("second")  // prints second
fmt.Println("third")         // prints first
// Output: third second first
```

### Deferred functions can read named returns

```go
func double(x int) (result int) {
	defer func() { result *= 2 }()
	return x
}
// double(5) → 10
```

---

## Panic and Recover

### Panic

`panic` stops normal execution and unwinds the stack, running deferred calls along the way.

```go
func main() {
	panic("something went wrong")
}
```

### Recover

`recover` catches a panic inside a deferred function, allowing the program to continue.

```go
func safeDivide(a, b int) (result int) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("Recovered:", r)
			result = 0
		}
	}()

	if b == 0 {
		panic("division by zero")
	}
	return a / b
}
```

> Recover only works inside a deferred function. Use it sparingly — prefer returning errors.

---

## Goroutines

A goroutine is a lightweight thread managed by the Go runtime.

```go
func sayHello() {
	fmt.Println("Hello from goroutine!")
}

go sayHello()             // runs concurrently
time.Sleep(time.Second)   // wait for goroutine (hacky — don't do this in real code)
```

### Anonymous goroutines

```go
go func() {
	fmt.Println("Running in a goroutine")
}()
```

---

## Channels

Channels are typed conduits for communication between goroutines.

### Basic channel operations

```go
ch := make(chan int)   // unbuffered channel

ch <- 42               // send
value := <-ch          // receive
close(ch)              // close (sender only)
```

### Example: goroutine communication

```go
ch := make(chan string)

go func() {
	ch <- "Hello from goroutine!"
}()

msg := <-ch
fmt.Println(msg) // Hello from goroutine!
```

### Buffered channels

```go
ch := make(chan int, 3)   // buffer size 3
ch <- 1
ch <- 2
ch <- 3
// no blocking until buffer is full
```

### Range over channel

```go
ch := make(chan int)
go func() {
	for i := 0; i < 5; i++ {
		ch <- i
	}
	close(ch)
}()

for v := range ch {
	fmt.Println(v) // 0 1 2 3 4
}
```

### Select

`select` waits on multiple channel operations:

```go
select {
case msg := <-ch1:
	fmt.Println("received:", msg)
case ch2 <- 42:
	fmt.Println("sent 42")
case <-time.After(1 * time.Second):
	fmt.Println("timeout")
default:
	fmt.Println("no channels ready")
}
```

---

## Common Error Handling Patterns

### Idiomatic error handling

```go
f, err := os.Open("file.txt")
if err != nil {
	return fmt.Errorf("opening file: %w", err)
}
defer f.Close()
```

### Custom errors

```go
type ValidationError struct {
	Field string
	Value any
}

func (e ValidationError) Error() string {
	return fmt.Sprintf("invalid %s: %v", e.Field, e.Value)
}
```

### Sentinel errors

```go
var ErrNotFound = errors.New("not found")

if err == ErrNotFound {
	// handle not found
}
```

---

## Packages and Modules

### Package naming

- A package is a collection of Go files in the same directory.
- Package name should be short and lowercase.
- `package main` produces an executable; any other name produces a reusable package.

### Exporting names

- **Exported** (public): starts with uppercase — `Println`, `Make`
- **Unexported** (private): starts with lowercase — `privateHelper`, `counter`

### Modules

A module is a collection of packages with a `go.mod` file.

```bash
go mod init example.com/myproject   # create a module
go get example.com/somepackage      # add dependency
go mod tidy                         # clean up dependencies
```

### Importing packages

```go
import (
	"fmt"
	"os"
	"example.com/myproject/mypackage"
)
```

---

