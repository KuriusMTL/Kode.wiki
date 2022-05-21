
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