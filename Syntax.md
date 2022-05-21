## No Semicolons
Contrary to many other programming languages, in Kode, commands must never end with a semicolon.

## Hello world
Printing hello world in Kode is very straightforward: `print("Hello world!")`

## Comments
Comments are bits of text embedded to code with the function of describing the code and/or annotating remarks. Comments must be written on an empty line or at the end of a line. To indicate the beginning of a comment, a pound sign `#` must be used first. For example,
```
# This is a comment in Kode
val myVariable = "Hello World!" # this is another comment
```

## Variables
Any type of variable can be initialized with the keyword `val`. It is also possible to specify the type of the variable at its initialization, for example with `int`, `float`, `bool` or `string`.
```
int myInteger = 5
float myFloat = 2.5
bool myBoolean = true
string myString = "Kode is the best!"
```
### Type errors
When creating or modifying a variable, its new value must be the same type as the variable's type at initialization. In order to override a variable's type, you can use the `:=` operator.
```
val myVariable = 100 # Variable is initialized with type int

myVariable = "I love Kode" # This will cause an error

myVariable := "I love Kode" # Replacing the line above with this one will have the desired behavior
```
If a variable will change type, it is better practice to initialize it with `val`, even if type overriding is possible with type specification at initialization.
```
int myInt = 50

myInt := "This isn't an integer" # Even though this will not cause an error, it should be avoided
```

### Arrays
Just like variables, arrays can be created with the keyword `val`, or with specific type. If an array will only contain one type of values, it is possible to initialize it with `int[]`, `float[]`, `bool[]` or `string[]`.
```
val arrayOfValues = [1, "Kode", true, 0.2]
int[] arrayOfInts = [1, 2, 3, 4]
```
```
# These will cause errors
float[] arrayOfFloats = [1.4, 1.5, "hello"]
string[] arrayOfStrings = "my string is not in an array"
```
To add values to an array, the `append(array, element)` function can be used. **Append returns the new array and does not modify the original, it must be assigned to it instead.**
```
val myArray = [1, 2, "Fred", "Eduard"]
myArray = append(myArray, "Kode")
```
After this, myArray contains `[1, 2, "Fred", "Eduard", "Kode"]`
```
val myArray = [1, 2, "Fred", "Eduard"]
append(myArray, "Kode")
```
After this, myArray contains `[1, 2, "Fred", "Eduard"]`

To remove values from an array, the `truncate(array, index)` function can be used. **Just like append, truncate returns the modified array.**
```
val myArray = [1, 2, "Fred", "Eduard"]
myArray = truncate(myArray, 0)
```
After this, myArray contains `[2, "Fred", "Eduard"]`

## Conditions
```
if myCondition
    print("myCondition is true")
else
    print("myCondition is false")
end if
```

### Boolean Operators
```
if condition1 and condition2
    print("Both conditions are true")
else if not condition1
    print("condition1 is false")
else if condition1 or condition2
    print("At least one condition is true")
else
    print("This is getting confusing")
end if
```

## Loops
### For loops
In Kode, for loops do not have a built in counting variable. Instead, the user must set it up themselves. Here is an example of a for loop in Kode:
```
int i = 0
for i < 10
    print(i)
    i = i + 1
end for
```