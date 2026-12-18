# Conditionals

## If Statements

`if` statements in Go do **not** use parentheses around the condition.

```go
if height > 4 {
	fmt.Println("You are tall enough!")
}
```

### If / Else If / Else

```go
if height > 6 {
	fmt.Println("You are super tall!")
} else if height > 4 {
	fmt.Println("You are tall enough!")
} else {
	fmt.Println("You are not tall enough!")
}
```

## The Initial Statement of an If Block

An `if` conditional can have an "initial" statement that runs before the condition is checked.

```go
if INITIAL_STATEMENT; CONDITION {
}
```

### Why would I use this?

1. It's a bit shorter.
2. It limits the scope of the initialized variables to the `if` statement.

**Instead of:**

```go
length := getLength(email)
if length < 10 {
	fmt.Printf("Email must be at least 10 characters, is %d\n", length)
}
```

**We can do:**

```go
if length := getLength(email); length < 10 {
	fmt.Printf("Email must be at least 10 characters, is %d\n", length)
}
```

## Switch

```go
func getCreator(os string) string {
	var creator string
	switch os {
	case "linux":
		creator = "Linus Torvalds"
	case "windows":
		creator = "Bill Gates"
	default:
		creator = "unknown"
	}

	return creator
}
```

> Go's `switch` cases do not fall through by default. If you want a case to fall through to the next case, use the `fallthrough` keyword.

---

[← Back to Table of Contents](README.md)
