# Current Functions
And how they... should work...

### [PRINT,[$VAR,String]]
Return:
Prints the fucking string. You can concatenate shit by just adding to the list.

Example: `["Print ", $this_var, " with this string"]`

### [ADD,[],$VAR]
Return:
Adds the numbers in the list and stores them into a variable.

Example: `[ADD, [2,2], $total]`

### [SUBTRACT,[],$VAR]
Look above, except it... wait for it... subtracts the last number from the first number. Fucking magical.

Example: `[SUBTRACT, [2,2], $total]`

### [IF,$VAR/Number,EQ/LT/GT/GTEQ/LTEQ,$VAR/Number,[FUNCTIONS]]
Return:
Standard IF function that compares a number or variable to another and performs functions if its true.

> THIS ONLY WORKS WITH NUMBERS FOR NOW. SOMEDAY ILL ADD STRING COMPARISONS BUT TODAY IS NOT THAT DAY.

Example: 
```yaml
- [IF, 9.4, LTEQ, $total, [
    [PRINT, ["It's less than ", $total]]
  ]]
```
