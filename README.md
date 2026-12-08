# CUBESTER
## About Cubester (the language)
The Cubester Programming Language Repository should contain the following things:
- the official .sb3 file for the interpreter.
- an XML file that you can upload as a User Defined Language if you choose to code .cubester files in Notepad++.
- a folder with a few example .cubester programs you can run in the interpreter.


## Data Types
- str: string value
- int: integer value
- float: decimal value. can store integer
- bool: true or false
- Bolt: function
- Cube: list
- Niche: grouping of variables
- binary: a special kind of string, containing only 1s and 0s.
- counter: like an int variable, but you can't set values directly.

## Storage Commands
### Regular Commands
- new [type] [name]: creates a new variable [name] with type [type].
-- Default values are assigned based on [type].
--- str variables are automatically assigned their own name.
--- number variables (including binary and counter ) are assigned 0.
--- Cube, Bolt, and Niche variables are assigned blank arrays.
--- bool variables are assigned false.
-- If the new variable has the same name as an already existing variable, it will overwrite the old one, even if they're different types.
- value [type] [value]: stores [value] with type [type] to value RAM. If the given [value] does not suit the given [type], it just stores "".
- store [name]: stores value to variable with name [name] if the types match.
- final [name]: permanently makes the variable [name] unchangeable.
- nuke [name: optional]: if a variable [name] is given, destroys the instance of that variable. else, nuke EVERY variable. ha ha ha!!!

### Special Storage Commands
- Cubes 
-- addto [Cube name]: adds value to Cube [Cube name].
-- value item [item] [Cube name]: sets value to item [item] of [Cube name].
-- nuke item [item] [Cube name]: deletes item [item] of [Cube name].
- Bolts
-- define [Bolt name] {[commands]}: overwrites the definition of [Bolt name] to run [commands].
- Niches
-- [Niche name] meet [name2]: adds variable [name2] to the registry of [Niche name].
-- [Niche name] nuke [name2: optional]: if [name2] is given, nuke the first instance of it. Else, nuke all variables in [Niche name].
-- [Niche name] setAll [type] [value]: sets all variables in [Niche name] to be of type [type] and value [value].
-- [Niche name] set [name2] [value]: if [value] matches type of [name2], set [name2] in [Niche name] to [value].
- counters
-- plus [Counter name]: increments counter [Counter name] by one.
-- minus [Counter name]: decrements counter [Counter name] by one.
-- reset [Counter name]: sets counter [Counter name] to 0.
-- twentyfive [Counter name]: sets counter [Counter name] to 25. don't ask why this is here.
- binary
-- bin [binary1: var] AND [binary2: var]: performs AND on [binary1] and [binary2], if they are both binary types. then stores to value.
-- bin [binary1: var] OR [binary2: var]: performs OR on [binary1] and [binary2], if they are both binary types. then stores to value.
-- bin [binary1: var] XOR [binary2: var]: performs XOR on [binary1] and [binary2], if they are both binary types. then stores to value.
-- bin NOT [binary: var]: performs NOT on [binary], if it's a binary type. then stores to value.

### Casting
- toInt [m: bool, binary, counter, float]: turns [m] into a base 10 number, rounds, then stores to value.
- toBinary [m: int, counter, float, bool]: rounds, turns [m] into a base 2 number, then stores to value.
- toString [m]: turns [m] into a string.
- toBoolean [m: string, counter, int, float, binary]: turns [m] into a boolean.
-- If [m] is 0, "False", or "false", sets value to false.
-- Else, sets value to true.

## Input
- Keys that Cubester supports:
-- a-z, 0-9, `, -, =, ,, ., /, shift, space, control, arrows, \[, \], \\, ;, '
- getKeys: sets value to a Cube of current keys held down that Cubester supports.
- waitKey: pauses the program until a key is pressed, then sets value to the last key that was pressed.
- getMouse: sets value to a bool that says whether the mouse is down or not.
- waitClick: pauses the program until the mouse clicks.

## Control 
