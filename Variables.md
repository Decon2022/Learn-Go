
# ***Declaring a Variable***

- using the var keyword to create a variable 
```
var balance int 

balance = 200
```



## ***Basic Variables***

	int: signed interger
	bool: boolean value (True or False)
	string: a sequence of character
	float64: a floating-point number 
	byte: exactly what it sounds like: 8 bits of data
	 

```
var health int
health = 100

var isAwesome bool 
isAwesome = true 

var greeting string
greeting  = "Hello, World"

var pi float64
pi = 3.14159


var data byte
data = 0xFF 
```



## **Short Variable Declaration**

```
// old way 
var balance int 
balance = 42

// walrus operator 
balance := 42

```


## **Comments**
```
// This is how I made comment two backslashes 


/*
This is how we make multi
line commments
*/ 
```

## **Type Sizes**
```
//Type Casting 
balance := 44.24

balanceInt := int(balance)

```


## **Same  Line Declarations**

```
dog1, dog2 := "papas", "pepe"
```

