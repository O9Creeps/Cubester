# CUBESTER

## About Cubester (the language)
NOTE: NOT ALL THE COMMANDS THAT WILL BE ADDED ARE LISTED HERE. IF YOU THINK A DEFINITION OR A SECTION IS CUT OFF, THAT MEANS IT'S STILL A WORK IN PROGRESS.

Cubester is an unofficial esolang that requires a very weird interpreter that was made using NitroBolt.
Most esolangs have a general theme or pattern, and if anything, this one is variables, variABLES, VARIABLES. You absolutely NEED them!

This Programming language is so complex, it turns THIS:
```python
if True:
print("fantastic!")
```
into THIS:
```
new bool ifthen;
new str fanta;
value str "fantastic!";
store fanta;
value bool true;
store ifthen;
if ifthen;
print fanta;
end;
```
Cool, right? It's just like Java! It makes everything way too complex for no reason at all and has you do all these niche things that most other languages don't!
Also, you have to end every intended line with ;. 

If you don't follow these very strict rules, the interpreter trips up in ways that I'm too lazy to fix right now.

The Cubester Programming Language Repository should contain the following things:
- the official .sb3 file for the interpreter, made in NitroBolt, for use in NitroBolt, because NitroBolt is awesome.
- an XML file that you can upload as a User Defined Language if you choose to code .cubester files in Notepad++.
- a folder with a few example .cubester programs you can run in the interpreter.


## About Cubester (the user)
[Cubester](https://github.com/CubesterYT) (aka [CubesterYT](https://github.com/CubesterYT)) is one of the lead developers of the NitroBolt website, found at [this link](https://nitrobolt.org)! But he didn't help develop the interpreter for the language, because I'm making it all by myself! Fun!

## Data Types
Cubester only has a few data types, with NO functionality to add classes/new types. Maybe in the future, but I'm not sure how to pull that off yet.
These are the type names and what they are:
- str: string value
- int: integer value
- float: decimal value. can store integer but MUST have exactly ONE period and have at least one number on each side of the period
- bool: true or false
- Bolt: function
- Cube: list
- Niche: grouping of variables
- binary: a special kind of string, containing only 1s and 0s.
- counter: like an int variable, but you can't set values directly.

## Loop Syntax
Cubester is more like a BASIC language, meaning it strays away from {} blocks.

terms that start a loop or a fold:
- if
- repeat
- define
- while
and you MUST signal the end of the loop/fold with this:
- end


# All Commands

## Storage Commands
### Regular Storage Commands
- new [type] [name]: creates a new variable [name] with type [type].

  - Default values are assigned based on [type].

    - str variables are automatically assigned their own name.

    - number variables (including binary and counter ) are assigned 0.

    - Cube, Bolt, and Niche variables are assigned blank arrays.

    - bool variables are assigned false.

  - If the new variable has the same name as an already existing variable, it will overwrite the old one, even if they're different types.

- value [type] [value]: stores [value] with type [type] to value RAM. If the given [value] does not suit the given [type], it just stores "".

- store [name]: stores value to variable with name [name] if the types match.

- final [name]: permanently makes the variable [name] unchangeable.

- nuke [name: optional]: if a variable [name] is given, destroys the instance of that variable. else, nuke EVERY variable. ha ha ha!!!

### Special Storage Commands
- Cubes 

  - addto [Cube name]: adds value to Cube [Cube name].

  - value item [item] [Cube name]: sets value to item [item] of [Cube name].

  - nuke item [item] [Cube name]: deletes item [item] of [Cube name].

- Bolts

  - define [Bolt name] {[commands]}: overwrites the definition of [Bolt name] to run [commands].

- Niches

  - [Niche name] meet [name2]: adds variable [name2] to the registry of [Niche name].

  - [Niche name] nuke [name2: optional]: if [name2] is given, nuke the first instance of it. Else, nuke all variables in [Niche name].

  - [Niche name] setAll [type] [value]: sets all variables in [Niche name] to be of type [type] and value [value].

  - [Niche name] set [name2] [value]: if [value] matches type of [name2], set [name2] in [Niche name] to [value].

- counters

  - plus [Counter name]: increments counter [Counter name] by one.

  - minus [Counter name]: decrements counter [Counter name] by one.

  - reset [Counter name]: sets counter [Counter name] to 0.

  - twentyfive [Counter name]: sets counter [Counter name] to 25. don't ask why this is here.

- binary

  - bin [binary1: var] AND [binary2: var]: performs AND on [binary1] and [binary2], if they are both binary types. then stores to value.

  - bin [binary1: var] OR [binary2: var]: performs OR on [binary1] and [binary2], if they are both binary types. then stores to value.

  - bin [binary1: var] XOR [binary2: var]: performs XOR on [binary1] and [binary2], if they are both binary types. then stores to value.

  - bin NOT [binary: var]: performs NOT on [binary], if it's a binary type. then stores to value.



### Casting
the following commands cast the variable/value, and then stores it to value.

as always, you can't put a raw value, you have to put a variable.

- toInt [m: bool, binary, counter, float, str]: turns [m] into a base 10 number and rounds

- toBinary [m: int, counter, float, bool, str]: rounds, turns [m] into a base 2 number

- toStr [m: not Bolt, not Niche]: turns [m] into a string. if [m] is a Cube, it joins all the items together with NO spaces.

- toBool [m: string, counter, int, float, binary]: turns [m] into a boolean.

  - If [m] is 0, "0", "False", or "false", sets value to false.

  - Else, sets value to true.



## Input

- Keys that Cubester supports:

  - a-z, 0-9, `, -, =, ,, ., /, shift, space, control, arrows, \[, \], \\, ;, '

- getKeys: sets value to a Cube of current keys held down that Cubester supports.

- waitKey: pauses the program until a key is pressed, then sets value to the last key that was pressed.

- getMouse: sets value to a bool that says whether the mouse is down or not.

- waitClick: pauses the program until the mouse clicks.



## Flow Control

- if [bool condition: variable]: marks the start of an if condition.
