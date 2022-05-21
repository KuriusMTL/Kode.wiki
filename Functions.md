**Important: Functions must always be defined before they are called.**

## Syntax
The basic syntax for creating a function in code is like so:
```
func functionName(type nameOfArg1, type nameOfArg2) returnType
    # Function logic here
end functionName
```
Here is an example of a simple function that adds two integers:
```
func add(int num1, int num2) int
    return num1 + num2
end add
```
Here is another example of a function that doesn't have a return type:
```
func printString(string strToPrint)
    print(strToPrint)
end printString
```

## Scope
### Default
By default, the scope of a function, i.e. all the variables it can access, is everything that was defined before it's called. For example, this would not cause errors:
```
val a = "hello"

func add() int
    return len(a)
end add

print(add())
```
And neither would this:
```
func add() int
    return len(a)
end add

val a = "hello"

print(add())
```
However, this will cause an undefined variable error:
```
func add() int
    return len(a)
end add

print(add())

val a = "hello"
```
### Using the `new` keyword
If the user wants to have a function only have itself as scope, they can add the `new` keyword in front of the call. For example, this would now cause an error:
```
val a = "hello"

func add() int
    return len(a)
end add

print(new add())
```

## Sub-functions and pseudo-classes
A function can have other functions inside of it. 