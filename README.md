# Learn Go

My personal notes from learning the [Go programming language](https://go.dev/).

## Table of Contents

| Topic | Description |
| --- | --- |
| [Getting Started](Learn%20Go.md) | Program structure, `package main`, and Hello World |
| [Variables](Variables.md) | Declaring variables, basic types, short declarations, type casting |
| [Constants and Formatting](Constants%20and%20Formatting.md) | Constants, computed constants, and `fmt` formatting verbs |
| [Conditionals](Conditional.md) | `if` / `else`, initial statements, and `switch` |
| [Functions](Functions.md) | Parameters, pass-by-value, and ignoring return values |

## Hello World

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello World")
}
```

Run it with:

```bash
go run main.go
```
