# Variables
Variables are manipulable storage spaces that can contain a variety of values.

- `String` - A sequence of characters that can contain `''`, `""`, `[[]]`
- `Int` - A integer number
- `Float` - A decimal number
- `Boolean` - A type of variable that has two possible values, `true` and `false`
- `Table Array` - A type of variable and table that can store a `String`, `Boolean`, `Int`, `Float`
- `Table Dictionary` - It's a same as a table array but it's structure as a list, it can even store a `table`

```lua
a = 'string' -- a string
num = 5 -- a int
decNum = 0.5 -- a float
bool = true -- a boolean

multvar1, multvar2 = 'Pop', 'Tart' -- you can even to this to a variable

table1 = {'Psych', 'Engine', 'is', 'Amazing'} -- a table
-- to access a table use debugPrint(table[3]) will print 'Amazing'

table2 = { -- a table dictionary
     vegetable = 'cabbage', -- don't forget to add a comma!
     FavNum = 69,
     table3 = {50, 47, 'Hello'} -- a table inside of table dictionary
} 
--[[ 
to access the table dictionary, you should use debugPrint(table2.FavNum) will print 69
or if it's a table inside of a table dictionary, you should use debugPrint(table2.table3[3]) will print 'Hello'
--]]
```

# Global and Local variables
- `Global variables` - A type of variable that is available everywhere
- `Local variables` - A type of variable that is only available in the function they are made in, you can do this in a `variable`, `table`, and `function`

```lua
fish = 'love' -- global
function onCreate()
     local fish = 'hate' -- keyword local is used
     local thing = 'thing'
     debugPrint(fish) -- will print 'hate' 
end

function onCreatePost()
     debugPrint(thing) -- won't print anything
     debugPrint(fish) -- will print 'love'
end
```

# Operators
An operator is a symbol that tells the interpreter to perform specific mathematical or logical statements

### Arithmetic
- `+` - Addition
- `-` - Subtraction
- `*` - Multiplication
- `/` - Division
- `^` - Exponent / To the power to
- `%` - [Modulus](https://www.calculatorsoup.com/calculators/math/modulo-calculator.php)

### Relational
- `==` - Checks whether the left is equivalent to the right
- `~=` - Checks whether the left IS NOT equivalent to the right
- `>` - Checks whether the left is greater than the right **(MUST BE DONE WITH NUMBERS)**
- `>=` - Checks whether the left is greater than OR EQUAL TO the right **(MUST BE DONE WITH NUMBERS)**
- `<` - Checks whether the left is smaller than the right **(MUST BE DONE WITH NUMBERS)**
- `<=` - Checks whether the left is smaller than OR EQUAL TO the right **(MUST BE DONE WITH NUMBERS)**

### Logical
- `and` - Combines two conditions together; will return true if BOTH sides are true
- `or` - Combines two conditions together; will return true if EITHER left or right are true
- `not` - Reverses the condition; if it is equivalent to false, then the not operator will set it to true, and vice versa

### Miscellaneous
- `..` - Used to concatenate two or more variable's
- `#` - Returns the length of a string or the number of items in a table

# Comments
Comments are used to give context of the line of a code.

And they won't interact with the code

- `--` - A single comment
- `--[[]]--` - A multi comment

# Statements/Keywords/Loops
Note: We are only using the common ones, there are others `Statements/Keywords/Loops` just go research you're self

- `Statements` - Used to perform an action if the specific conditions are met.
- `Keywords` - Used to create statements and are very important to use for coding in lua.
- `Loops` - Used to execute code multiple times

### if-then
A common statement that used for executing a block of code if a specific condition is true

```lua
b = 45 -- a int
function onCreate()
     if 35 < b then -- if below 35
          debugPrint('Greater than 35!') -- will print 'Greater than 45!'
     end
end
```

### else
It is used to execute the opposite statement.

```lua
b = 15 -- a int
function onCreate()
     if 35 < b then -- if above 35
          debugPrint('Greater than 35!') -- will not print
     else -- if below 35
          debugPrint('Lesser than 35!') -- will print 'Lesser than 45!'
     end
end
```

### elseif-then
It works the same way as `if-then`, but it is used to verify alternate conditions.

```lua
b = 55 -- a int
function onCreate()
     if 50 <= b then -- if above than 55
          debugPrint(b..' is Greater than 55!') -- will print '55 is Greater than 55!'
     elseif 35 <= b then -- if above than 35
          debugPrint('Greater than 45!') -- won't print
     else -- lesser than 35
          debugPrint('Lesser than 45!') -- won't print
     end
end
```

### for-do
It enables you to run a collection of commands, primarily used in `setPropertyFromGroup()` and `getPropertyFromGroup()`

```lua
function onCreatePost()
	for i = 0, getProperty('unspawnNotes.length')-1 do -- get's every note in the chart
		setPropertyFromGroup('unspawnNotes', i, 'noAnimation', true); -- when hit it doesn't play an animation
	end
end
```

### return
It must appear below and inside a function and return a value that is primarily used on that function.

```lua
local allowCountdown = false
function onStartCountdown()
     if not allowCountdown then -- if allowCountdown == false then
          runTimer('start', 1) -- starts in 1 second
          allowCountdown = true;
          return Function_Stop; -- will stop the game
     end
     return Function_Continue; -- will continue the game
end

function onTimerCompleted(tag, loops, loopsLeft)
     if tag == 'start' then
          startCountdown() -- will end the cutscene
     end
end
```

### nil
It has no value and it is used to destroy a variable if you're not using it anymore

```lua
a, b = 3, 5 -- a multi varaible that is a Int
function onCreate()
     debugPrint(a, b) -- will print '35'
     a, b = nil, nil -- destroy a and b
end

function onSongStart()
     debugPrint(a, b) -- will print nothing cuz we destroy a and b
end
```

### function(parameter)
A function is a collection of code that cooperates to complete a task.

- `parameter` - They are a named variable that is passed into a function and used to import arguments. Using `,` you can create more of them.

```lua
function onCreatePost()
     setPos('boyfriend', {850, 250})
end

function setPos(obj, pos) -- obj: name of the tag pos: position you want to change
     if pos[1] ~= nil then
         setProperty(obj..'.x', pos[1])
     end
     if pos[2] ~= nil then
         setProperty(obj..'.y', pos[2]) 
     end
end -- this function is made by mayo78
```
