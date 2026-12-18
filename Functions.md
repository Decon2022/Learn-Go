
	function can take zero or more arguements

```
func sub(x int, y int) int {
	return x-y
}
```

## Multiple Parameter

```=
func addToDatabase(hp, damage int) {
//..
}
```

```
func addToDatabase(hp, damage int, name string) {
//..
}
```

```
func addToDatabase(hp, damage int, name string, level int ){
//
}
```


----

## Passing Variable by Value

```
func main() {
	x:= 5
	increment(x)
}


func increment (x int) {
	x++
}
```


---------------------
### Ignoring Return Values

A function can return a vlaue that the caller doesnt care about. We can explicity ignore variables
