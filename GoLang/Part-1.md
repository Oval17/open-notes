# Go Lang — Part 1

## Key Characteristics

- **Compiled language** — faster than interpreted languages (Python, JS) because code is compiled directly to machine code via a linker, producing a standalone binary.
- **Go Runtime** — handles memory management (garbage collection), goroutine scheduling, and reflection. The binary is self-contained: no external VM or runtime dependency is needed (unlike Java which needs JRE / JVM or C# which needs .NET runtime).
- **Memory Management** — Go's garbage collector is concurrent and low-latency, designed for modern multi-core systems. While Java/C# also have mature GCs, Go compiles to native code ahead-of-time (no JIT warm-up), giving it faster startup times and simpler deployment (single binary).

---

## Hello World

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, world!")
}
```

### Explanation

| Part | Purpose |
|---|---|
| `package main` | Declares the package. `main` is special: it produces an executable (not a reusable library). |
| `import "fmt"` | Imports the `fmt` (format) package for I/O. |
| `func main()` | Entry point of the program. Execution starts here. |
| `fmt.Println(...)` | Prints a line to stdout. |

> **Common mistakes:**
> - Use `func` not `function`.
> - Strings must be wrapped in double quotes `"..."`.
> - `Println` is capital-P (exported name) — Go is case-sensitive.
> - Unused imports are a **compile error**.

---

## Running Go Code

| Command | Description |
|---|---|
| `go run main.go` | Compile and run in one step (no binary saved). |
| `go build main.go` | Compile to a standalone binary (`./main`). |
| `go fmt` | Auto-format code to standard style. |
| `go vet` | Static analysis for suspicious constructs. |

---

## Static Typing

Go is **statically typed** — variable types are known at compile time. This enables better performance and early error detection.

### Basic Types

```
bool

string

int  int8  int16  int32  int64
uint uint8 uint16 uint32 uint64 uintptr

byte    (alias for uint8)
rune    (alias for int32, represents a Unicode code point)

float32 float64

complex64  complex128
```

---

## Variables

### Declaration

```go
var name string          // explicit type, zero value ""
var age int              // zero value 0
var temp float64         // zero value 0.0
```

### Short declaration (`:=`)

```go
name := "Alice"          // type inferred as string
age := 30                // type inferred as int
temp := 98.6             // type inferred as float64
```

### Multiple variables on one line

```go
name, age, temp := "Alice", 30, 98.6
```

### Constants

```go
const pi = 3.14          // `:=` would be a regular (mutable) variable
const maxRetries int = 3
```

> `const` values are fixed at compile time. Use `const` not `:=` for constants.

---

## Formatting Strings

| Verb | Purpose |
|---|---|
| `%v` | Default format |
| `%s` | String |
| `%d` | Decimal integer |
| `%f` | Floating point |

```go
name := "Alice"
age := 30
fmt.Printf("Name: %s, Age: %d\n", name, age)

greeting := fmt.Sprintf("Hello, %s!", name)   // returns formatted string, doesn't print
```

`fmt.Sprintf` works like `Printf` but **returns** the formatted string instead of printing it.

---

## Conditionals

```go
if age >= 18 {
	fmt.Println("Adult")
} else if age >= 13 {
	fmt.Println("Teen")
} else {
	fmt.Println("Child")
}
```

### If with initial statement

A common Go pattern — declare a variable scoped to the if/else block:

```go
if err := doSomething(); err != nil {
	fmt.Println("Error:", err)
}
```

The `err` variable is only accessible inside the `if` and `else` branches.

---

## Functions

### Basic syntax

```go
func sum(x int, y int) int {
	return x + y
}
```

If parameters share the same type, you can省略 the type on all but the last:

```go
func sum(x, y int) int {
	return x + y
}
```

### Pass by value

Go passes arguments **by value** — the function receives a copy, not the original.

### Multiple return values

```go
func divide(a, b int) (int, error) {
	if b == 0 {
		return 0, fmt.Errorf("cannot divide by zero")
	}
	return a / b, nil
}
```

### Named return values

```go
func split(sum int) (x, y int) {
	x = sum * 4 / 9
	y = sum - x
	return   // naked return — returns x, y
}
```

> Explicit returns (`return x, y`) are preferred for readability.

### Guard clauses

Guard clauses handle edge cases early, keeping the main path linear:

```go
func process(user *User) error {
	if user == nil {
		return fmt.Errorf("user is nil")
	}
	if !user.Active {
		return fmt.Errorf("user is inactive")
	}
	// main logic here
	return nil
}
```

---

## Structs

### Defining and using structs

```go
type Car struct {
	Make  string
	Model string
	Year  int
}

myCar := Car{Make: "Toyota", Model: "Camry", Year: 2020}
fmt.Println(myCar.Make)
```

### Nested structs

```go
type Engine struct {
	Horsepower int
	Electric   bool
}

type Car struct {
	Make   string
	Engine Engine
}
```

### Anonymous structs

Useful when a struct is needed only once:

```go
car := struct {
	Make string
	Year int
}{
	Make: "Honda",
	Year: 2021,
}
```

### Embedded structs

Go uses **embedding** (not inheritance) to reuse fields:

```go
type Vehicle struct {
	Make string
}

type Car struct {
	Vehicle        // embedded — fields of Vehicle are promoted to Car
	Model string
}

c := Car{Vehicle: Vehicle{Make: "Tesla"}, Model: "Model 3"}
fmt.Println(c.Make)   // promoted from Vehicle
```

### Functions with struct parameters

```go
func printCar(c Car) {
	fmt.Printf("%s %s (%d)\n", c.Make, c.Model, c.Year)
}
```

---

## Interfaces

Interfaces define **behaviour** via method signatures. Types satisfy an interface implicitly — no explicit `implements` keyword.

```go
type Greeter interface {
	Greet() string
}

type Person struct {
	Name string
}

func (p Person) Greet() string {
	return "Hello, " + p.Name
}

func printGreeting(g Greeter) {
	fmt.Println(g.Greet())
}
```

### Multiple interfaces

A type can satisfy multiple interfaces:

```go
type Reader interface {
	Read() string
}

type Writer interface {
	Write(data string)
}

type Device struct{}

func (d Device) Read() string  { return "data" }
func (d Device) Write(s string) { fmt.Println(s) }

// Device satisfies both Reader and Writer
```

---

## What's Next (Part 2)

- Pointers
- Arrays, slices, maps
- Loops (`for` — the only loop keyword)
- Defer, panic, recover
- Goroutines and channels
- Error handling patterns
- Packages and modules
