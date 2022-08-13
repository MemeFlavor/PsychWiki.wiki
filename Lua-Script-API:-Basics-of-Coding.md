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

### function(parameter)
A function is a collection of code that cooperates to complete a task.

- `parameter` - They are a named variable that is passed into a function and used to import arguments. Using `,` you can create more of them.

```lua
function onCreatePost()
     ezTimer('tag', 3, function() -- waits for 3 seconds
          setProperty('health', 0.1) -- sets the health to near death
     end)
end

-- mayo78 made this function
timers = {}
function ezTimer(tag, timer, callback) -- tag: the tag, timer: seconds, callback: put function()
     table.insert(timers,{tag, callback})
     runTimer(tag, timer)
end

function onTimerCompleted(tag)
     for k,v in pairs(timers) do
          if v[1] == tag then
               v[2]()
          end
     end
end
```

### return
It must appear below and inside a function and return a value that is primarily used on that function.

```lua
function onCreate()
     debugPrint(onThingy(5, 6, 7)) -- will print 5.83
end

function onThingy(num1, num2, num3)
     local divide = num1 / num2 -- divide
     local answer = divide * num3 -- multply
     return round(answer, 2) -- returns the answer and rounds it
end

function round(num, dp) -- round function
     local mult = 10^(dp or 0);
     return math.floor(num * mult + 0.5)/mult;
end
```

### nil
It has no value and it is used to destroy a variable if you're not using it anymore

```lua
function onCreate()
     local Str1 = 'Dad' -- local variable
end

Str2 = 'Mom' -- global variable
function onCreatePost()
     onDetectNil(Str1) -- will print 'Nil! Nil! Nil!'
     onDetectNil(Str2) -- will print 'Mom'
end

function onDetectNil(name)
     if name == nil then -- if it detects a nil then it will print 'Nil! Nil! Nil!'
          debugPrint('Nil! Nil! Nil!')
     else -- if not then nothing happens
          debugPrint(name)
     end
end
```