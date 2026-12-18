# Constants and Formatting

## Constants

```go
const pi = 3.14159
```

> Constants can be primitive types such as strings, integers, booleans, and floats.
> Note that constants use `=`, **not** `:=`.

## Computed Constants

Constants can be computed from other constants, as long as the value is known at compile time.

```go
// Must be known at compile time
const myInt = 15

// Valid
const firstName = "danny"
const middleName = "gabriel"

const fullName = firstName + " " + middleName
```

---

## Formatting Strings in Go

| Function | Description |
| --- | --- |
| `fmt.Printf()` | Prints a formatted string to standard out |
| `fmt.Sprintf()` | Returns the formatted string |

### Default Representation — `%v`

`%v` prints any value in a default format, so it can be used as a catch-all.

```go
s := fmt.Sprintf("I am %v years old", 31)
// I am 31 years old

s := fmt.Sprintf("I am %v years old", "way too many")
// I am way too many years old
```

### String — `%s`

```go
s := fmt.Sprintf("I am %s years old", "way too many")
// I am way too many years old
```

### Integer — `%d`

```go
s := fmt.Sprintf("I am %d years old", 31)
// I am 31 years old
```

### Float — `%f`

```go
s := fmt.Sprintf("I am %f years old", 10.253)
// I am 10.253000 years old

s := fmt.Sprintf("I am %.2f years old", 10.253)
// I am 10.25 years old
```

---

[← Back to Table of Contents](README.md)
