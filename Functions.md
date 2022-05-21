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