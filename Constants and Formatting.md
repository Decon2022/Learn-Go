
## Constants 

```
const pi := 3.14159
```

	constants can be primitive types like strings, integer, booleans and floats 

## Computed Constants ##
```
// must be known at compile time 
const myInt = 15

// valid 
const firstname = "danny"
const middlename = "gabriel"

const fullName = firstname + " " + middleName

```

---------

## Formatting Strings in GO

	fmt.Printf() - print a formatted strign to standard out
	fmt.Sprintf() - Return the formatted string

### Default Representation 
	the %v print any value in a default format. can be used as a catch all
	```
		s := fmt.Sprintf(" I am %v years old", 31)
		// I am 31 years old
		
		s := fmt.Sprintf("I am %v year old", "way too many")
		// I am way too many year old
	```

### String 
```
s := fmt.Sprintf("I am %s years old", "way too many")
// I am way too many years old
```

### Integer
```
s := fmt.Sprintf("I am %d years old", 31)
// I am 31 years old
```


## Float 
```
s := fmt.Sprintf("I am %f years old", 10.253)
// I am 10.253 years old
```

----
