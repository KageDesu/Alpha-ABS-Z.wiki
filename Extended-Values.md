⚠️ Information actual for version 0.6 and above

If Script Call supports **Extended Values** that means you can use not just number, but special shortcuts

### Extended Values Rules

`X` - number  
`"X|V"` - **(in quotes)** value from Game Variable with ID X  
`[X, Y, Z,..]` - any value: X or Y or Z or ... (random selection each time)    
`["X|V", Z, "Y|V", ...]` - combined

>So, "X|V" it's same that you write $gameVariables.value(X)   
> [X, Y, Z], it's same that you write [X, Y, Z].sample() (return random value from array)  


### Usage Examples

We have script call `someExampleMethod(value);` and note for that script call: `all arguments is [Extended Values]`  

Then we can use next variations:
```csharp
someExampleMethod(1); // - just passing nubmer 1 to method
someExampleMethod([1,2]); // - passing 1 or 2 to method (every call is random value), replaced by [1,2].sample()
someExampleMethod("20|V"); // - passing value from Game Variable with ID 20, replaced by ($gameVariables.value(20))
someExampleMethod([2, "20|V"]); // - passing 2 or value from variable (combined)  

someExampleMethod("1"); // -same as someExampleMethod(1); (converted to number)
someExampleMethod("1,2"); // - same as someExampleMethod([1,2]) (converted to array)
someExampleMethod("[1,2]"); // - also same as someExampleMethod([1,2]) (converted to array)

```