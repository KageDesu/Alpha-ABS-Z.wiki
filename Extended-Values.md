⚠️ Information actual for version 0.5 and above

If Script Call supports **Extended Values** that means you can use not just number, but special shortcuts

### Extended Values Rules

`X` - number  
`"X|V"` - **(in quotes)** value from Game Variable with ID X  
`[X, Y, Z,..]` - any value: X or Y or Z or ... (random selection each time)    

>So, "X|V" it's same that you write $gameVariables.value(X)   
> [X, Y, Z], it's same that you write [X, Y, Z].sample() (return random value from array)  

Example:

We have script call `someExampleMethod(value);` and note for that script call: `all arguments is [Extended Values]`  

Then we can use next variations:
```csharp
someExampleMethod(1); // - just passing nubmer 1 to method
someExampleMethod([1,2,3]); // - passing 1 or 2 or 3 to method (every call is random value of these three), replaced by [1,2,3].sample()
someExampleMethod("20|V"); // passing value from Game Variable with ID 20, replaced by ($gameVariables.value(20))
```