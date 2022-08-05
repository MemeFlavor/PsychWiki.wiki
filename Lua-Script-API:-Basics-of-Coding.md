# Variables
Variables are storage area that you can manipulate, it can hold a different types of value
- `String` - A sequence of characters that can contain `''`, `""`, `[[]]`
- `Int` - A rounded number
- `Float` - A decimal number
- `Boolean` - A type of variable that has two possible values, `true` and `false`
- `Table` - A type of variable that can store a `string`, `boolean`, `Int`, `Float`
- `Table Dictionary` - It's a same as a table but it's structure as a list, it can even store a `table`!

```lua
a = 'string' -- a string
num = 5 -- a int
decNum = 0.5 -- a float
bool = true -- a boolean

multvar1, multvar2 = 'Pop', 'Tart' -- you can even to this to a variable

table1 = {'Psych', 'Engine', 'is', 'Amazing'} -- a table
-- to access a table use debugPrint(table[3]) will print 'Amazing'

table2 = { -- a table dictionary
     vegetable = 'cabbage'
     FavNum = 69
     table3 = {50, 47, 'Hello'} -- a table inside of table dictionary
} 
--[[ 
to access the table dictionary, you should use debugPrint(table2.FavNum) will print 69
or if it's a table inside of a table dictionary, you should use debugPrint(table2.table3[3]) will print 'Hello'
--]]
```

# Global and Local variables
- `Global variables` - are accessible anywhere
- `local variables` - are only accessible in the function they are made in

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
- `+` - addition
- `-` - subtraction
- `*` - multiplication
- `/` - division
- `^` - to the power to
- `%` - [modulus](https://www.calculatorsoup.com/calculators/math/modulo-calculator.php)

### Relational
- `==` - checks whether the left is equivalent to the right
- `~=` - checks whether the left IS NOT equivalent to the right
- `>` - checks whether the left is greater than the right **(MUST BE DONE WITH NUMBERS)**
- `>=` - checks whether the left is greater than OR EQUAL TO the right **(MUST BE DONE WITH NUMBERS)**
- `<` - checks whether the left is smaller than the right **(MUST BE DONE WITH NUMBERS)**
- `<=` - checks whether the left is smaller than OR EQUAL TO the right **(MUST BE DONE WITH NUMBERS)**

### Logical
- `and` - combines two conditions together; will return true if BOTH sides are true
- `or` - combines two conditions together; will return true if EITHER left or right are true
- `not` - reverses the condition; if it is equivalent to false, then the not operator will set it to true, and vice versa

### Miscellaneous
- `..` - used to concatenate two or more variable's
- `#` - returns the length of a string or the number of items in a table

# Comments
Comments are used to give context of the line of a code.

And they won't interact with the code

- `--` - a single comment
- `--[[]]--` a multi comment