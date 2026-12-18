
	if state in GO does not use parentheses around the condition


```
if height > 4 {
			fmt.Println("You are tall enough!" )
	}
```



```
if height > 6 { 
	fmt.Println("You are super tall!")
} else if height > 4 {
	fmt.Println("You are tall enough!")
} else {
	fmt.Println("You are not tall enough!")
}

```

## The Initial Statement of an IF block 
	if conditional can have an "initial" statement

```
if INITIAL_STATEMENT; CONDITION {
}
```

## Why would I use this? 

1.  It's a bit shorter
2. It limits the scope of the initialized variables to the if statement

Example
```
lenght := getLength(email)
if length < 10 {
	fmt.Printf("Email must be at least 10 characters, is %d\n", length)
}
```

We can do:
```
if length := getLength(email); length < 10 {
	fmt.Printf("Email must be at least 10 characters, is %d, length)
}
```



## Switch 

```
func getCreator(os string) string {
	var creator string 
	switch os {
	case: "linux":
		creator = "Linus Torvalds"
	case "windows":
		creator = "Bill Gates"
	default:
		creator = "unknown"
	}
	
	return creator 

}
```

	if you want a case to fall through the next case then you cand used the **fallthrough** keywork