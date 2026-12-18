# Variables

## Declaring a Variable

Use the `var` keyword to create a variable.

```go
var balance int

balance = 200
```

## Basic Variable Types

| Type | Description |
| --- | --- |
| `int` | A signed integer |
| `bool` | A boolean value (`true` or `false`) |
| `string` | A sequence of characters |
| `float64` | A floating-point number |
| `byte` | Exactly what it sounds like: 8 bits of data |

```go
var health int
health = 100

var isAwesome bool
isAwesome = true

var greeting string
greeting = "Hello, World"

var pi float64
pi = 3.14159

var data byte
data = 0xFF
```

## Short Variable Declaration

The `:=` operator (the "walrus operator") declares a variable and infers its type in one step.

```go
// Old way
var balance int
balance = 42

// Walrus operator
balance := 42
```

## Comments

```go
// This is how you make a single-line comment: two forward slashes

/*
This is how we make multi-line
comments
*/
```

## Type Casting

Convert a value from one type to another by wrapping it in the target type.

```go
balance := 44.24

balanceInt := int(balance) // 44 (the decimal part is dropped)
```

## Same-Line Declarations

```go
dog1, dog2 := "papas", "pepe"
```

---

[← Back to Table of Contents](README.md)
