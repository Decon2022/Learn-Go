# Functions

A function can take zero or more arguments. The return type comes after the parameter list.

```go
func sub(x int, y int) int {
	return x - y
}
```

## Multiple Parameters

When consecutive parameters share a type, you only need to write the type once.

```go
func addToDatabase(hp, damage int) {
	// ...
}
```

```go
func addToDatabase(hp, damage int, name string) {
	// ...
}
```

```go
func addToDatabase(hp, damage int, name string, level int) {
	// ...
}
```

---

## Passing Variables by Value

Go passes arguments **by value**, so a function receives a copy. Changing the copy does not change the original.

```go
func main() {
	x := 5
	increment(x)
	fmt.Println(x) // still 5
}

func increment(x int) {
	x++
}
```

---

## Ignoring Return Values

A function can return a value that the caller doesn't care about. We can explicitly ignore it with the blank identifier `_`.

```go
func getPoint() (x int, y int) {
	return 3, 4
}

// Ignore y
x, _ := getPoint()
```

---

[← Back to Table of Contents](README.md)
