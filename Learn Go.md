# Learn Go

## Program Structure

Every standalone Go program starts with `package main` and a `main` function.

```go
// Tell the Go compiler that this is a standalone program
package main

// Pull in the fmt package from the standard library
import "fmt"

// main is the entry point of the program
func main() {
	fmt.Println("Hello World")
}
```

## Topics

- [Declaring Variables in Go](Variables.md)
- [Constants and Formatting](Constants%20and%20Formatting.md)
- [Conditionals](Conditional.md)
- [Functions](Functions.md)
