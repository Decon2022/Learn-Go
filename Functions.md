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

## Named Return Values 

Return value may be given names, and if they are, then they are treated the same as if they were new variable defined at the top of the function

```go
func getCoords() (x, y int){
// x and y are initialized with zero values

return // automatically return x and y
}
```
is the same 

```go 
func getCoords() (int, int){
	var x int 
	var y int 
	return x, y

}
```

---

## Explicit Return

```go 
func getCoords() (x,y int) {
	return 
	// return x, y  this is explicit 
}
```

using this explicit pattern we can even overwrite the return values

```go 
func getCoords() (x, y int ){
	return 5, 6 // this is explicit, x and y are NOT returned
}
```

Otherwise, if we want to return the values defined in the function signature we can just use a naked `return` 
```go 
func getCoords() (x, y int) {
	return // implicitly return x and y 
}
```

---
### Early Return









---
[← Back to Table of Contents](README.md)
