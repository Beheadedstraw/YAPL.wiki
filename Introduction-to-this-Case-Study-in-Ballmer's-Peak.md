# Here... we... go!

Don't expect me to go over things here like Bill Nye. I always hated writing documentation, but we'll get through this. Together! Forever!


## Code Format
The code "format" is basic YAML with some **_special sauce_**. The starting block is named, you guessed it **START**. The START collection is where the interpreter looks for the initial runtime instructions. It's no different than int main() in C.

Most functions are called with a YAML array/list. I'm not entirely sure what the fuck they're called so I'm sticking with that. Each comma delimited token means separate things. so for example:
```yaml
START:
  - [PRINT, ["Hello World"]]
```
Would be your stereo typical "Hello World" example. Each statement is a YAML array in single line format. PRINT is the function you're calling, ["Hello World"] is the argument being passed to it. Pretty fucking simple right?

Any function that can only take one parameter will typically not be wrapped in an array. for example:
```yaml
- [INPUT, $total_sub]
```
Only takes one argument, the name of the variable you're storing the input into, so it's not wrapped, but for this example:
```yaml
- [PRINT, [$total_add," this is the total"]]
```

The argument for print is presented as an array. A variable we want to print along with a string to be concatenated on the end. Variables themselves are pretty easy to work with so this takes us to....

## Variables
Variables have the telltale, all-knowing, hard to miss $ sign. If it has $ at the beginning, you can bet your ass it's probably a variable.

Variables currently have 2 types, numbers and strings. The language itself handles the differences on it's own for the most part so you don't have to worry about it much, _you're welcome_.

## A Note about Integers and Floats
I'm too damn lazy to have Int and Float types. So everything's a fucking float. Deal with it.

## Loops
LOOP is your basic foreach loop in YAPL. It's pretty simple to use, as seen in this example:
```yaml
- [LOOP, $test, [
      [PRINT, [$line]],
      [ADD, [2,5], total_add2],
      [PRINT, [$total_add2]]
  ]]
```
We call the LOOP function, and tell it to LOOP through the variable $test. Then an argument as an array, we give it instruction arrays to run on each iteration of $test. As of this writing the only way to get the iteration data is by using the $line variable. I'm too fucking lazy to code custom iterators, so if someone wants to grab that, have at it my thirsty friend.

## IF/ELSE
IF is your conditional function that's in basically every language known to mankind. ~~Right now we only handle the IF part, still working on that ELSE bit~~ ELSE is based on the 6th argument in the IF condition. If there's a 6th argument then it will run those tokens if the initial condition is False. This currently works with numbers and boolean logic right now as well with CONTAIN and NOTCONTAIN for text/number searching. An example of this is:
```yaml
- [IF, 10, LTEQ, 20, [
    [PRINT, ["It's less than or equal to 20"]]
  ],
  [
    [PRINT, ["It's greater than 20"]]
  ]]
```
Here we check if $total_sub is LT (less than) the number 20, if so, we PRINT the statement. The IF/ELSE code is something I'll be working on in somewhat earnest because it's sort of fucking important for any programming language. Right now you can use `GT, LT, EQ, LTEQ, GTEQ` to compare with. They should be self explanatory, so you don't need to have worked at IBM with their 10,000 stupid ass acronyms to understand it. Keep an eye out for that merge coming in the coming days, weeks, months... or as Blizzard Games likes to say Soon™ to get that ELSE bit working.

## Functions
Yea we got functions, kinda, sorta. Functions can be added as another collection in your YAML file. So just like the `START` collection you can have something like:
```yaml
FUNCTION1:
  - [PRINT, ["This Function method is working"]]
  - [PRINT, ["And another one"]]
```
Then to call it you'd simply use:
```yaml
- [FUNC, FUNCTION1]
```
You can even call functions in `LOOP` and `IF`, an example of that would be:
```yaml
  - [LOOP, $test, [
      [PRINT, [$line]],
      [FUNC, FUNCTION1]
    ]]
```
Currently `FUNC`s don't have private variables. Sharing is caring, but now that I think about it I'll probably need to do something about that since larger codesets would become a shitshow with dodging already used variable names. Maybe I'll do that this next month or something.